---
title: "Tests That Run on the Chip"
date: 2026-12-08
draft: false
tags: ["esp32", "testing", "embedded"]
summary: "How the Zap's firmware is tested against real hardware: a pytest suite that drives a live ESP32 over its REST API and detects crashes by uptime, a second Zap flashed to play the meters, a five-board rig, and a memory gate for pull requests. Plus the bugs it caught that no unit test would have."
math: false
---

In February, while tests were being added for a Modbus RTU meter, the Zap, Sourceful's ESP32 gateway, crashed: a P1 meter configured at 9,600 baud instead of 115,200 received a frame it could not decode, and the firmware went down with it. The bigger problem was what the test run did afterwards: nothing. A suite that talks to a device over HTTP does not notice a reboot between two tests. The next test simply talks to a fresh Zap, and may pass.

*Part 3 of the "Zap in the field" series. Part 1: [The number that matters is the largest free block](/posts/esp32-largest-free-block/). Part 2: [OTA on a device with almost no free memory](/posts/ota-on-a-memory-starved-device/).*

## Rule one: watch uptime between tests

Since then the pytest suite reads `GET /api/system` after every test and compares `uptimeSeconds` with the previous value. If uptime went down, the firmware restarted, and every following test fails with the name of the test after which it happened. Later the check also asks the firmware why the last boot ended:

```python
# GET /api/debug resetReasonName values that mean the firmware crashed, not
# restarted on purpose (ESP-IDF esp_reset_reason_t).
CRASH_RESET_REASONS = frozenset({
    "panic", "interrupt_watchdog", "task_watchdog", "watchdog", "brownout", "cpu_lockup",
})
```

That matters for tests that reboot the Zap on purpose, a backend switch or an MQTT config change. They reset the uptime baseline, so uptime alone cannot see a crash during them. A new boot whose reset reason is `panic` still fails the run.

The change that went in the same evening bounded the debug report the firmware builds for an undecodable frame: its hex dump stops at 512 bytes, and the `sprintf` per byte became a lookup table (the commit puts `sprintf` at about 256 bytes of stack per call). The crash detection went in that evening too, and it is the part that kept paying.

## Four layers, and what each one can see

| Layer | Runs on | Catches |
|---|---|---|
| `fw_linux_test` (Catch2, ctest) | the Mac | pure logic: heap gates, version rules, parsers, the TLS gate under four threads |
| `fw_component_test` (Unity) | an ESP32-C3 | components on the chip: JSON, P1 decoders, crypto, the message pool, Modbus frames, MQTT, OTA check |
| `fw_controller/tests` (pytest) | the Mac, against a Zap | the whole firmware through its REST API and MQTT, with real simulators |
| `tools/hil` suites | the Mac, against a Zap | memory per pull request, OTA end to end, TLS edge cases, broker faults, add/remove heap cycles |

The host tests run in seconds and are where every decision helper lives. Most of the firmware's memory and boot rules are header-only functions like `otaHttpsCheckReady(...)` or `otaCheckRestartDue(...)`, written that way so the host tests can build them without ESP-IDF.

The pytest suite is the one that finds things. A full run is about 420 tests; the last timed full run took 1 h 08 min.

## The suite owns its world

A test that depends on whatever happens to be on the network tests the network. So the session starts its own:

- **Modbus TCP simulators** on the test Mac: a Sungrow on ports 502 and 503, a Pixii on 506, plus Solis and SAJ servers for their tests. The Zap connects to them like to any inverter.
- **A local mosquitto** on port 18830. MQTT tests point the Zap at it (that reboots the Zap), subscribe to its control acks and restore the original broker at the end.
- **Response schemas** for the contract tests, the gateway-status ones taken from the data-model repository, so a response that drifts from the published model fails.

Without `--skip-setup` the session deletes every device and the MQTT config on the Zap before the first test, so each run starts from the same state. `--skip-setup` exists for a Zap that someone else is also using: it protects the existing devices and removes only what the tests added. Markers select hardware: `pytest -m p1` needs a P1 meter, `-m rtu` an RS-485 bus, `-m ble` the Mac's Bluetooth adapter.

Faults get their own tools. A colleague wrote `tools/hil/misbroker.py`, a TCP proxy in front of mosquitto that logs both directions as MQTT packets and can reset a connection a random 10 to 40 ms after the broker's CONNACK, when the Zap is still writing its first publishes and subscribes. With it they reproduced a field bug where a Zap reported `MQTT Status - Connected` for 2.5 hours while dropping every publish: on the old firmware one reset produced that state, with 1,266 publishes dropped and no reconnect in 200 seconds. With their fix the race hit 22 times in 81 sessions, and every time the Zap logged the failure and opened a new session.

## A second Zap that plays the meters

A P1 meter cannot be run in Docker. It is a serial line from the electricity meter, inverted TTL at 115,200 baud, and the bugs live in that wire. So `fw_simulator` is firmware for a second Zap board that plays the meters:

- **P1:** a fixed DSMR telegram every 10 s on the pin the Zap under test reads, with an optional HAN mode that sends DLMS/HDLC frames at 2,400 baud.
- **Modbus RTU:** an Eastron SDM630 on RS-485 at 38,400 8N1, with real values (230.1 V, 5.21 A, 50.02 Hz) in the real register map. A register count of 0 or over 125 gets exception 03, another function code gets exception 01, a bad CRC gets silence.

Each simulator answers on one Modbus unit only and reports its own serial number, because the cloud's hardware ids are unique across all devices and two simulators with the same serial would collide there. Off the rig, a board answers units 1 to 3, and each further unit scales currents, powers and energy by a quarter, so a gateway that mixes up two meters shows it in the numbers. The board blinks its simulator number on its blue LED.

## Five Zaps on one USB hub

Since November the test target is a rig on one USB hub: five Zap boards (P1, HAN, an Ethernet P1 adapter, and two ESP32-S3 models), each fed by its own simulator board.

```mermaid
flowchart LR
  subgraph host["Test Mac"]
    RUN["run_pr.sh<br/>build, flash, verify"]
    PY["pytest suite<br/>REST + MQTT"]
    TCP["Modbus TCP simulators<br/>Sungrow, Pixii, Solis"]
    MQ["mosquitto<br/>+ misbroker proxy"]
    IMG["image server<br/>for ota_e2e"]
  end
  ZAP["Zap under test<br/>one of five boards"]
  SIM["fw_simulator board<br/>P1 meter + SDM630"]
  CLOUD["test backend"]
  RUN -- "USB flash" --> ZAP
  PY -- "HTTP: /api/system, /api/devices" --> ZAP
  ZAP -- "Modbus TCP" --> TCP
  ZAP -- "MQTT" --> MQ
  ZAP -- "HTTP Range" --> IMG
  SIM -- "P1 UART, RS-485" --> ZAP
  ZAP -- "MQTT over TLS, OTA check" --> CLOUD
```

A Zap installs the build its update server names whenever the version differs from its own ([part 2](/posts/ota-on-a-memory-starved-device/)), and its first OTA check comes 5 seconds after boot, so a Zap that the server offered a build would replace the build under test before the first test ran. The development Zap that pull requests run on is offered none, and pull-request builds reach it over USB.

The rig is hardware, and hardware has its own failure modes:

- Without its power adapter the hub could not enumerate the two S3 boards at all, even after a full power cycle.
- A Zap powered through its P1 cable from the simulator does not recover from a USB lock when only the USB cable is replugged; it needs both cables out.
- The HAN board's RS-485 link did not work until it was rewired: its terminal order differs from the P1 board's in every position.
- On the Mac, a Homebrew Python may be kept off the local network by macOS, and then the Zap "does not answer" while `curl` reaches it fine.

TinyUSB's HIL documentation reads like the same lessons learned at larger scale: one 7-port hub per USB root port and never chained, debug probes on a separate hub from the boards, and a warning that many "7-port" hubs are two cascaded 4-port hubs and that undersized supplies brown out boards ([TinyUSB HIL](https://pigweed.googlesource.com/third_party/github/hathach/tinyusb/+/565263ef1c8744232561ce297dabbdff3e3d284c/docs/reference/hardware-in-the-loop.md)).

## A pull request, start to finish

`tools/hil/run_pr.sh <PR>` checks out the ref in its own worktree, builds it, flashes the development Zap over USB, and waits until `GET /api/system` reports the build it just flashed (the serial boot banner is no proof; the logger reopens the port after the banner). It refuses to run when the Zap is not connected to the test backend. Then it samples the idle heap at 90 s of uptime, best of three, runs a pytest tier, puts the Zap's devices back and writes a summary with a memory gate:

| Check | Fails when |
|---|---|
| App size | more than 16 KB over the baseline |
| Free heap after boot | more than 8 KB under the baseline |
| Idle minimum heap | more than 4 KB under the baseline |
| `heap_min` in the serial log | under 8 KB |
| Largest free block | under 40 KB |

The baseline is a measured file in the repository, today from the rig's development Zap: app 1,576,960 B, idle minimum 85.95 KB. The README has one rule about it: do not lower the baseline to hide a drop.

That rule earned its place in September. A pull request that only bumped the version string failed the gate: minimum heap after the suite 49.3 KB against 53.8 KB, and 6.4 KB at the worst moment of the run. The version string was innocent. The cause was a Deye control feature merged the same day, whose writes could hold the device mutex for up to 25 s while everything else kept allocating ([part 1](/posts/esp32-largest-free-block/) has the mechanism). Refreshing the baseline would have turned the run green and shipped the trough. The opposite also happens: in December no run could pass because the app had grown 28,896 B through merged features since a four-month-old baseline. That was refreshed, with the old numbers kept in the file's history.

## What it caught

| Bug | How it was reproduced | Fix |
|---|---|---|
| Crash on an undecodable P1 frame at the wrong baud rate | Zap rebooted mid-suite | bounded hex dump; uptime crash detection in the suite |
| HDLC telegrams cut in two when the meter's data held 0x7E | simulator injecting 0x7E into 5 % of telegrams | frame ends where its length field says |
| ESP32-S3 boards stalled or panicked in `mdns_init` after Wi-Fi came up | 0 of 10 good boots on an S3 board | `sys_evt` stack 2,304 → 4,096 B on S3 |
| Zap kept a dead MQTT session for hours | misbroker reset after CONNACK | session state from the client's events only (a colleague's fix) |
| Largest block 16 to 20 KB lower after the first MQTT device | add/remove cycle test after a fresh boot | arrays reserved at boot ([part 1](/posts/esp32-largest-free-block/)) |

Two of these are worth the detail.

**The 0x7E byte.** HDLC frames, used by many HAN meters, start and end with the flag byte `0x7E`. The frame detector ended a frame at the first `0x7E` it saw, but a meter's data can contain that byte. Two field Zaps showed it daily, with 91 % and 77 % of their frames whole. On the test Zap, a simulator sent 581-byte telegrams every 10 s and put a `0x7E` at offset 172 or 511 in about 5 % of them:

| Build | Telegrams | Whole | P1 reconnects |
|---|---|---|---|
| 7.0.3 | 360 | 222 | 11 |
| 7.0.4 | 360 | 220 | 11 |
| fix | 180 | 180 | 0 |
| fix, 2,400 baud | 90 | 90 | 0 |

Generic HDLC escapes a `0x7E` inside a frame, so a reader can trust the flag. The meter profile does not: DLMS's HDLC layer (IEC 62056-46) carries the frame length so that "no control octet transparency (octet insertion) is used", as the standard is quoted in [this DLMS forum thread](https://www.gurux.fi/node/15035), where another developer reports `0x7E` in the data and CRC of real meters. The length is the only reliable end. The fix reads the 11-bit length after the opening flag and ends the frame there. Its tests fail on the old detector, and turning off each rule in the new code makes one of them fail.

**The S3 boot.** The old bench had one ESP32-C3. The day the rig went up with two S3 boards, both failed right after Wi-Fi got an IP: one panicked, the other stalled, and on those boots neither loaded its saved devices nor checked for updates. On the S3 the system event task overflowed its default 2,304-byte stack while a Wi-Fi handler logged after Got IP, and the overflow damaged the event loop's memory. The next `esp_event_handler_register` call, inside `mdns_init`, fell over it. The C3 runs the same handlers on the same 2,304-byte stack and has not overflowed there; its margin is not measured. Without the fix, 0 of 10 restarts on one S3 board came back with its devices; with 4,096 bytes, 10 of 10 on both.

## How others handle this

Espressif tests ESP-IDF itself with [pytest-embedded](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/contribute/esp-idf-tests-with-pytest.html): the host flashes an app to the chip, triggers the test and reads the serial console, and a test fails when `dut.expect()` does not see a pattern in time. That sees what the Zap's suite cannot, every boot banner and panic as it happens, and needs no network. The Zap's suite talks to the firmware the way the app and the cloud do, over HTTP and MQTT, so it tests the API and the network stack along the way, and pays for that with the uptime check. Serial capture is the part worth adding: the rig already logs the console for the memory gate, and a test that also asserted on it would see a panic before the next test runs.

The closest published setup is Golioth's. A Raspberry Pi acts as a self-hosted GitHub Actions runner with the boards attached, and hardware tests must pass before a pull request can merge ([part 1](https://blog.golioth.io/golioth-hil-testing-part1/)). By December 2024 that was 541 hardware tests on each pull request, on three ESP-IDF and five Zephyr boards plus simulators ([Golioth](https://blog.golioth.io/how-we-use-allure-report-to-understand-continuous-integration-tests/)). TinyUSB does the same on two self-hosted rigs: every pull request that touches code runs on real silicon before it can merge, limited to the boards the diff can affect ([TinyUSB HIL](https://pigweed.googlesource.com/third_party/github/hathach/tinyusb/+/565263ef1c8744232561ce297dabbdff3e3d284c/docs/reference/hardware-in-the-loop.md)).

## Tests of the tests

A test that checks a copy of the code checks the copy. In February `GET /api/devices` returned invalid JSON, a trailing comma when a config slot was empty. The fix came with a host test that reimplemented the array-building logic, so it would have passed against the next bug in the real handler. When the handler was rewritten in October, the test was changed to run the real body writer.

The harness has bugs too, and they look like firmware bugs. After a change made the Zap reboot a few seconds after answering, the clean-state setup slept 2 s, got an answer from the old boot, and the next request hit the reboot. The OTA end-to-end test once reported that the Zap had "booted the same partition as before the update" because it read the starting partition from an older boot in the serial log. Both were fixed in the harness, not the firmware, and the HIL tools now have unit tests of their own that run without a device.

## What transfers

- Check the device's uptime and reset reason between tests; a test over a network API cannot see a reboot otherwise.
- Simulate peripherals on a second board on the real wire, so the bus, the baud rate and the framing are under test too.
- Gate every change on measured memory against a stored baseline, and never move the baseline to make a run pass.
- Test the real code path, not a reimplementation of it.
