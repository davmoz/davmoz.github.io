---
title: "Modbus in the Field: Nine Failures and the Fix Each Needed"
date: 2026-12-08
draft: false
tags: ["modbus", "inverters", "debugging", "firmware"]
summary: "A frozen battery SoC caused by a reply meant for an earlier request, registers numbered from 1 in the manual and from 0 on the wire, a read that ran past the end of a SunSpec map, -4.29e9 W from a 'value unavailable' marker, and an RS-485 link that went silent for reasons no firmware could see. A field guide: symptom, cause, fix, evidence."
math: false
---

Sometimes a Zap (Sourceful's ESP32 gateway for a meter or an inverter) or a Blixt gateway (its Linux gateway on battery sites) in the field reports a number that is wrong, frozen or missing. This post collects the Modbus failures from 2026 that took more than an afternoon, in the order you would meet them: a reply you should not trust, a register you are reading wrong, a register that is not there, a value that is not a value, and a wire that is not carrying anything.

The [discovery post](/posts/modbus-device-discovery/) covered the first trap, devices that accept only one TCP client. Everything here comes after the connection works.

## 1. A battery SoC that stopped moving

**Symptom.** On two Zaps with Solis inverters in October, the battery's state of charge stopped changing. The Zap kept publishing it with fresh timestamps, and battery control kept acting on it.

**Cause.** A chain of two reasonable changes.

In February, some Sungrow grid-tie inverters answered parts of the hybrid profile's register map with exceptions, which caused protocol desync and reconnect loops. (A profile is the firmware's register map for one device family; a harvest is one read of all its blocks.) The fix was to remember a register block that answered with an exception and skip it in later harvests. The same change made a transaction-ID mismatch return an error, where before it had only logged a warning. It also removed the code that drained the socket, as "no longer needed".

That left a hole. After a timeout or a mismatch, the TCP stream could still hold the tail of an old reply. The next request then read that leftover as its own answer. In October, a leftover frame with another unit ID and a byte with bit `0x80` set was parsed as exception 02, illegal data address. The battery block was marked unsupported until the next reboot, and its last values kept going out as if they were new.

**Fix** (a colleague's #346, ported to the field release as #365). Classify every reply before trusting its exception bit, and close the socket on anything that is not an answer to this request:

```cpp
// A reply that is not this request's leaves the stream out of step: close
// the socket so its leftover bytes cannot answer the next request.
if (mbap.transactionId != transaction_id_) {
    LOG_TW(TAG, "Transaction ID mismatch: exp %u, got %u", transaction_id_, mbap.transactionId);
    disconnect();
    return fail(ModbusFault::Framing, ModbusError::PROTOCOL_ERROR);
}
// ...
const ModbusPduKind kind = classifyModbusResponsePdu(
    pdu, mbap.length, slave_addr_, functionCode, /*allowTcpUnitAlias=*/true);
```

```mermaid
flowchart TD
    R[reply] --> U{unit and function match?}
    U -- no --> P[protocol error: close socket]
    U -- yes --> E{exception bit set?}
    E -- no --> OK[decode registers]
    E -- yes --> A{exact unit, code 01 or 02?}
    A -- yes --> X[block unsupported, re-probe in 60 s]
    A -- no --> T[skip block this harvest only]
```

Three more rules came with it:

- Only a matched exception 01 or 02 marks a block unsupported, and only until a re-probe 60 s later. Every connect starts with all blocks supported.
- Some TCP devices echo unit 0 or `0xFF` instead of the unit you asked for. Such a reply is accepted, but an exception in it never disables a block.
- A block that was not read decodes as missing (null), never as its last value.

**Evidence.** The fault-injecting proxy test that came with #346 (`test_modbus_desync.py`) reproduced the field signature on the old release: only 1 of its 5 cases passed, and the battery block at `13000` was never read again. With the fix all 5 passed.

**Another way.** libmodbus, the common C library, keeps the connection and cleans the stream instead. In its protocol recovery mode, a wrong transaction ID, a bad length or an unexpected function code triggers "a sleep and flush sequence", where the sleep lasts one response timeout ([libmodbus docs](https://libmodbus.org/reference/modbus_set_error_recovery/)). The default is no recovery at all, and the application handles the error. Flushing avoids a reconnect, which matters for devices that are slow to accept one (see the next section). Closing the socket makes sure that a reply arriving after the flush cannot answer the next request. We chose to close.

## 2. A Huawei that reported 0.41 kW all night

**Symptom.** Around the turn of February and March, at least two users with Huawei inverters saw values freeze. One saw 0.41 kW from the inverter after dark, for more than 24 hours, while the inverter's own display said 0.22 kW. Restarting the Zap fixed it at once. Removing and re-adding the device fixed it for about a day.

**Cause.** The bug report (#220) first blamed a stale TCP socket. A later triage pointed at a likely cause in the mechanism above: Huawei's dongle sometimes answers exception 06, server device busy, and the February code marked a block unsupported on any exception. A block skipped for good, whose last values keep going out, looks exactly like a frozen inverter. The October rules cover that case too: only 01 and 02 disable a block, and any other code only skips that harvest.

The Modbus spec supports reading 06 as temporary: the server is busy, and "the client (or master) should retransmit the message later" ([Modbus Application Protocol V1.1b](https://www.support.aceautomation.eu/wp-content/uploads/Modbus_Application_Protocol_V1_1b.pdf), section 7).

**Related fix.** The same week added a 1 s pause between connecting and the first read. It went into the ad-hoc read endpoint first, then into `ModbusClient::connect()` for every TCP and RTU connection. At the time it was noted as the fix for Huawei connection problems. It is still there. It costs one second per connect and nothing per read.

The community [Huawei Solar integration](https://github.com/wlcrs/huawei_solar) warns that "Modbus devices only support one connection at a time", and that a second client keeps interrupting the first. In an [openHAB thread](https://community.openhab.org/t/reading-data-from-huawei-inverter-sun-2000-3ktl-10ktl-via-modbus-tcp-and-rtu/87670?page=13), a user traces transaction-ID mismatches to the dongle confusing requests when several connections are open. openHAB's Modbus binding has the post-connect pause as a setting, `afterConnectionDelayMillis`, a "connection warm-up time", 0 by default ([binding docs](https://www.openhab.org/addons/bindings/modbus/)). Theirs is per device, ours is one second for all. And one user built a [caching proxy](https://community.home-assistant.io/t/modbus-tcp-cache-proxy-for-huawei-sun2000-one-connection-unlimited-clients/1018578) that holds the one connection and serves many clients, the same shape as the Modbus proxy on our Blixt gateway.

## 3. Registers numbered from 1 in the manual

**Symptom.** A Solis grid-tied inverter answered, but not with the values the protocol document promised at those addresses.

**Cause.** The Solis RS-485 protocol document numbers each register one higher than the address on the wire. The note from the session that found it was short: all registers are −1, so 3043 is 3042. The profile header now keeps both numbers, so nobody has to redo the subtraction:

```cpp
// NOTE: All addresses are doc_address - 1 per protocol spec ("offset one bit")
constexpr uint16_t serial_number_register = 3060;      ///< SN (4×U16 hex) [doc: 3061-3064]
constexpr uint16_t pv_active_power_W_register = 3004;  ///< AC active power (S32, 1W) [doc: 3005]
constexpr uint16_t pv_grid_frequency_register = 3042;  ///< Grid frequency (U16, 0.01Hz) [doc: 3043]
```

Sungrow's document does it for at least one register: the profile names its alarm word "protocol 13050, PDU 13049".

The spec itself is the root of it: "In a MODBUS PDU each data is addressed from 0 to 65535", while "each element within a data block is numbered from 1 to n" ([Modbus Application Protocol V1.1b](https://www.support.aceautomation.eu/wp-content/uploads/Modbus_Application_Protocol_V1_1b.pdf), section 4.4). Vendors pick one or the other, sometimes inconsistently. A widely copied [2018 translation of Solis's hybrid protocol](https://www.scss.tcd.ie/brian.coghlan/Elios4you/RS485_MODBUS-Hybrid-BACoghlan-201811228-1854.pdf) says its addresses are "the same as the address in the actual information frame", with no offset. The grid-tied document from the same vendor counts from 1. A community [openHAB write-up](https://community.openhab.org/t/sungrow-hybrid-inverter-target-battery-soc-optimized-exporting-using-modbus/159761) for Sungrow lists "13049 (zero indexed 13050)", with the labels the other way round from the usual convention. The address it actually writes is 13049, the same as ours. The only reliable test is a read of a register whose value you know.

The same profile had three more mistakes, found in May on real Solis dataloggers:

- **Wrong bank.** It read with function code 03 (holding), but these registers are in the input bank (function code 04). FC03 returned unrelated data, such as −12.4 MW of active power.
- **Frame too long.** It read 60 registers in one request. The Solis document caps a frame at 50 registers (100 bytes), and the datalogger corrupted the tail, where the serial number was. It is now two reads: 4 registers for the serial, 39 for the rest.
- **Serial digits reversed.** Each serial register holds four hex digits in reverse order. After the fix, the serials of three inverters on a customer site matched their stickers.

## 4. A read that ran off the end of the map

**Symptom.** Adding a SolarEdge SE25K failed with HTTP 503: the Zap could not read its serial number.

**Cause.** The first read block was 40020–40141, and the serial number came from it. SolarEdge serves SunSpec models one after another, and the map ends where the models end. An inverter without a meter or an MPPT model ends at 40121, so a read past it gets an exception, and the serial is lost with the rest of the block. Where the following blocks sit also varies: on a Synergy three-phase inverter (firmware 4.13+), the multiple-MPPT model 160 sits at 40121 and moves meter 1 by 50 or 70 registers, for 2 or 3 units.

**Fix** (#416). The first block stops at 40120: identity plus the inverter model, which every SolarEdge has. 40121–40141 is a block of its own, and the optional blocks may fail without taking the device down. The total number of registers is the same, in one more read. The decoder reads the word at 40121 to decide the layout. A colleague's pull request earlier in the year read SolarEdge as input registers instead. It was declined: SolarEdge serves SunSpec as holding registers, and the failures it tried to fix came from inverters on older firmware.

The spec predicts the original failure exactly. Its own example of exception 02 is a 100-register device asked for 5 registers starting at 96: the request fails as a whole, because register 100 does not exist ([Modbus Application Protocol V1.1b](https://www.support.aceautomation.eu/wp-content/uploads/Modbus_Application_Protocol_V1_1b.pdf), section 7). One missing register at the end costs every register in the block.

**Another way.** SunSpec is built to be discovered, not assumed. The SunSpec Alliance's reference client looks for the `SunS` marker at base address 40000, 0 or 50000, then reads each model's ID and length and jumps to the next model until it finds the end ID `0xFFFF` ([pysunspec2](https://github.com/sunspec/pysunspec2/blob/master/sunspec2/modbus/client.py)). That finds the meter wherever a given firmware put it, at the cost of a few more small reads at connect. Our profile reads fixed blocks and checks one word to pick among the layouts SolarEdge's technical note describes. It costs fewer reads per connect, and it is right only for layouts we know about.

## 5. −4.29 × 10⁹ W from "value unavailable"

**Symptom.** A Sungrow published PV power of −4.29497e+09 W.

**Cause.** Many devices fill a register they cannot measure with the type's extreme value. Sungrow's PV power at 5016 is a U32, and `0xFFFFFFFF` means "no value". The profile decoded it as 4,294,967,295 and then negated it, because generation is negative in our convention. Only four profiles (SMA, Pixii, SolarEdge, Fronius) filtered markers, each through a per-profile flag. None treated the signed maximum as a marker, which is what Huawei uses.

**Fix** (#347). One rule for every profile: a register holding its type's marker is null. That covers I16 `0x8000`/`0x7FFF`, U16 `0xFFFF`, I32 `0x80000000`/`0x7FFFFFFF`, U32 `0xFFFFFFFF`, and the same for 64-bit. It is safe for SunSpec because every SunSpec scale factor is declared I16, so a scale factor of −1 (`0xFFFF`) is not lost as a "U16 marker". The [null, never zero](/posts/null-never-zero/) post follows the same idea through the rest of the stack.

SunSpec disagrees with part of this rule. Its reference client defines "not implemented" as `0x8000` for int16, `0xFFFF` for uint16, `0x80000000` for int32, `0xFFFFFFFF` for uint32, and 0 for the accumulator types ([pysunspec2](https://github.com/sunspec/pysunspec2/blob/master/sunspec2/mb.py)). The signed maximum, `0x7FFF`, is not on that list. The shared rule nulls it because Huawei uses it as a marker, so on a SunSpec device decoded through that rule a genuine raw reading of exactly 32767 becomes null. Markers per profile would avoid that, but before #347 we had a per-profile switch, and most profiles never turned it on, which is how the −4.29e9 W got out. An accumulator at 0 is a marker under SunSpec, and no generic rule can tell it apart from a counter that is really 0. The SolarEdge profile, which decodes its own words, has since followed SunSpec's list exactly, the accumulator 0 included (#400).

**Evidence.** On the Sungrow simulator: `5016 = 0xFFFFFFFF` gave `solar.W_dc: null`, `5600 = 0x7FFFFFFF` and `0x80000000` gave `meter.W_ac: null`, and the neighboring fields kept their values.

## 6. Three RTU devices on one RS-485 pair

**Problem.** The target was a P1 meter plus three Modbus devices in any mix of TCP and RTU, on a Zap with one RS-485 port. Each RTU device installed and deleted the UART driver as if it owned the port, so one device could delete the driver in the middle of another device's read.

**Fix** (#307). The driver is installed once. Each transaction takes a bus mutex and changes only the baud rate or parity that differs from the last one. Two RTU devices conflict only if they use the same unit ID. The simulator firmware now answers as SDM630 units 1–3, and a matrix test runs every mix of three TCP and RTU devices, with a soak and a reboot. A P1 meter plus three TCP and three RTU devices, seven in all, harvested together.

## 7. An RTU link that went silent, and was not the firmware

**Symptom.** On the test rig, a simulated SDM630 on RS-485 went offline for minutes or hours, then came back by itself. Once, a reboot of the Zap seemed to fix it.

**Cause, first guess:** a latched UART state in the Zap. To check that before changing anything, #354 added one log line for when a slave stops replying. It records whether the request finished sending, the RS-485 collision flag, the bytes waiting in RX, and the RS-485 module's two sense pins. The simulator got the same instrumentation.

Every silence then looked the same. The Zap logged `tx_done=ESP_OK collision=0 rx_buffered=0 rs485_sense=1,1`: the request went out cleanly. The simulator received no bytes and no line errors: the line sat idle. Zap restarts did not clear it, and the silences ended on their own. From October 24 the link got much worse:

| Day | Simulator requests answered | Zap timeouts |
|---|---|---|
| Oct 19–23 (each) | 180k–222k | 7–88 |
| Oct 24 | 196k | 2,014 |
| Oct 25 | 28k | 15,649 |
| Oct 26 (to 12:20) | 5.7k | 8,700 |

**Conclusion:** the rig's hardware, the RS-485 link between the two boards, not the firmware. The reboot that "fixed" it had coincided with a recovery. The old rig was retired in November and replaced by one where each Zap has its own simulator.

## 8. A pair wired the other way

**Symptom.** A serial bus on a Blixt gateway is completely silent.

**Cause.** RS-485 A and B are swapped somewhere. A swapped pair is silent with the polarity set to `normal`, and a correct pair is silent with it set to `inverted`. The slave cannot read the request either way, so it cannot answer with an error. This is common because the labels are not reliable. Transceiver makers have traditionally called the inverting pin B and the non-inverting pin A, and those labels do not necessarily match the A and B of the RS-422/485 standard ([Advantech white paper](https://www.advantech.com/resources/white-papers/2fde048f-f42c-439b-b0a9-485cd548f172)). One integrator's note says RS-485 has a reputation for being polarity-insensitive, because most devices work out which wire is which by themselves ([Chipkin](https://store.chipkin.com/articles/rs485-what-are-possible-rs485-polarity-issues)). The devices on that bus did not: wired the other way, they were silent.

**Fix** (blixt-gateway #512). Blixt's Modbus proxy owns the serial buses. When nothing on a bus has answered for 30 s and at least three reads got no reply, it opens the port with the other polarity and sends the last unanswered read once more. If a unit answers, the proxy records a polarity hint and logs it once. The dashboard shows the hint with a button that fills in the other polarity, and saving it is the operator's decision. The probe never sends a write, never probes a bus where any unit answers, and comes back every 5 minutes while the silence lasts. The proxy never changes the setting by itself.

## 9. The debug tool that reported success

**Symptom.** The Zap's ad-hoc Modbus read endpoint, the tool for checking a register by hand, answered `200 OK` to reads that had failed.

**Cause.** The web server's status-text table did not list 502, 504 or 413, and for an unlisted code it fell back to "200 OK".

**Fix** (#425). One debug API for reads, `POST /api/modbus/read`, with the function code always given: no default, no fallback. Errors have their own status codes: 502 for a Modbus exception or protocol error, with `exception_code` when the device answered one, 504 for a timeout, 503 when busy. Unlisted status codes are now a 500, never a 200. The target is either a configured device, read on that device's own connection under its lock, or an ad-hoc TCP or RTU address. The first matters for devices that accept a single TCP client: a second connection can be refused or get corrupted answers, as the discovery post describes.

## Nine symptoms, nine different causes

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | value frozen, fresh timestamps | leftover reply read as exception 02, block disabled for good | classify the reply first, close the socket on mismatch, re-probe after 60 s, unread = null |
| 2 | Huawei PV frozen until a restart | exception 06 (busy) disabled a block | only 01/02 disable; 1 s pause after connect |
| 3 | values not where the document says | manual numbers from 1; wrong bank; frame over 50 registers; serial digits reversed | address = doc − 1, FC04, split reads, reverse the digits |
| 4 | device add fails with 503 | first block read past the end of the SunSpec map | first block stops at 40120, optional blocks may fail |
| 5 | −4.29e9 W | "value unavailable" marker decoded as a number | marker = null in every profile |
| 6 | RTU devices drop each other | each device reinstalled the UART driver | one driver, bus mutex, per-transaction baud/parity |
| 7 | RTU silent for minutes to hours | the rig's RS-485 link | instrument both ends first; rebuild the rig |
| 8 | serial bus totally silent | A/B swapped | probe the other polarity with a read, suggest, never switch |
| 9 | failed reads reported as 200 | status-text table fell back to 200 | explicit error codes, unlisted = 500 |

## What transfers

- A cache of "unsupported" needs an expiry and proof that the reply belonged to the request.
- Never fill a missing value with the last one. Null is the honest answer.
- Write the documented register number next to the wire address, every time.
- Before fixing a silent bus, log the line state at both ends. A reboot that coincides with a recovery proves nothing.
