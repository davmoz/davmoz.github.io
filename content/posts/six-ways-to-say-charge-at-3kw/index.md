---
title: "Six Ways to Say \"Charge at 3 kW\""
date: 2026-12-08
draft: false
tags: ["modbus", "mqtt", "batteries", "inverters", "control-systems", "firmware"]
summary: "One cloud command, +3000 W, becomes a mode bit field on Solis, a hex opcode on Sungrow, a per-mille of rating on Deye, a negative int32 plus a heartbeat on Pixii, a percentage of current on Ferroamp V2X and a sign flip on Ambibox. A brand-by-brand comparison, and the session, SoC-window, write-function and ack rules it took to make them behave the same."
math: false
---

The control paths in the firmware of the Zap, Sourceful's ESP32 gateway, turn one cloud command, "charge this battery at 3,000 W", into whatever a given inverter or charger wants to hear.

The command is the same for every device: a JSON message on MQTT with `power_W_dc: 3000`, positive for charge, and an optional duration. What a Solis, a Sungrow, a Deye, a Pixii, a Ferroamp and an Ambibox need to receive for that is not the same at all. This post puts them side by side and then goes through the five rules that made the differences manageable. Every one of those rules came from a bug.

## The same command, six encodings

This is what the Zap sends to each device for "charge at 3 kW". The two V2X devices are bidirectional EV chargers. Register numbers are as the firmware addresses them on the wire.

| Brand | Transport | What "charge at 3 kW" becomes | Sign |
|---|---|---|---|
| **Solis** hybrid | Modbus TCP/RTU | `43110 = 96`, `43129 = 300`, `43136 = 300`, `43135 = 1` | the mode register: 1 charge, 2 discharge; power in 10 W units |
| **Sungrow** hybrid | Modbus TCP | `13051 = 3000`, `13050 = 0xAA`, `13049 = 2` | an opcode: `0xAA` charge, `0xBB` discharge, `0xCC` stop |
| **Deye** | Modbus | `1109 = 3000 / rated × 1000` (300 on a 10 kW unit), `1101 = 120` | + charge, in 0.1 % of rated power, clamped to ±120 % |
| **Pixii** PowerShaper | Modbus TCP | `39905–39906 = −3000` (int32), `39903 = counter + 1` | generator convention: + discharge |
| **Ferroamp** EnergyHub | MQTT | `extapi/control/request`: `{"cmd":{"name":"charge","arg":"3000"}}` | the command name |
| **Ferroamp** V2X | MQTT | `dc2/ui/control/controller = "MQTT"`, then `dc2/ui/control/power = 15` | ± percent, −100 to 100 |
| **Ambibox** V2X | MQTT | `device/ess/0/targetPower = −3000` | inverted, but only in `CONTROLLABLE` mode |

**Solis** puts the battery under remote control with a bit field. `43110 = 96` is bits 5 and 6, grid charging allowed plus feed-in priority. 33 is bits 0 and 5, self-consumption, which is the default the Zap hands back. The power goes into both the charge (`43136`) and discharge (`43129`) registers, and `43135` picks which one applies. The community [Home Assistant Solis integration](https://solis-modbus.readthedocs.io/en/latest/sensors.html) lists `43135` the same way, as remote-control force charge/discharge, and maps the `43110` bits.

**Sungrow** wants the magnitude, an opcode and mode 2 (forced) in its energy management system (EMS) mode register. A discharge first writes `31204 = 1000`, an active-power limit of 100.0 %, so a limit left at zero cannot block it, and runs the battery-limit init again. An [openHAB write-up](https://community.openhab.org/t/sungrow-hybrid-inverter-target-battery-soc-optimized-exporting-using-modbus/159761) drives the same three registers, EMS mode at 13049, `0xCC` to stop, and the power register, and goes back to self-consumption at the end.

**Deye** has a Remote Mode block at 1100+. Entering it is three FC16 bursts: `1100–1101 = {1, 120}` (on, 120 s watchdog), `1104–1105 = {1, 2}` (battery side, power control), and `1109 = 0`. After that a setpoint is a single per-mille in `1109`, plus a write to `1101` to renew the watchdog. This replaced an older method that drove the battery through 13+ registers of charge currents and time-of-use schedules.

**Pixii** takes a signed 32-bit power in watts, positive for discharge, and a heartbeat counter in `39903` that must change at least every 10 s. The Zap bumps it every 5 s from its own task. To stop, the Zap writes 0 W and stops the heartbeat, and the Pixii returns to its own mode when the heartbeat times out.

**Ferroamp V2X** takes a percentage of the effective maximum current, min(50 A, 20 kW / V), where V is the battery voltage the charger reports. At 400 V that is 50 A, or 20 kW, so 3 kW is 15 %. With no voltage reading from the last 30 s, the command fails. The Ferroamp EnergyHub, by contrast, takes watts as a string argument.

**Ambibox** has two modes, and the charger reports which one it is in. In `CONTROLLABLE` (bidirectional) the Zap publishes the negated setpoint on `targetPower`. In `LIMITABLE` (charge only) it publishes the setpoint on `limitChargePower`, which is a cap, not a setpoint. The mode comes from `device/evCharger/0/controlMode`. On 2026-03-11 it moved to `device/ess/0/controlMode` and back again the next day. The charger also signs its own telemetry by mode: negative while charging in `CONTROLLABLE`, positive in `LIMITABLE`. Until October the Zap always negated, so a `LIMITABLE` charger was reported as discharging while it charged. Outside its charge loop the charger takes no power at all: a non-zero command then publishes `wakeUp` and is acked as failed, and a later command goes through once the charger is in its loop.

## Rule 1: a session has a start and an end, and the gateway owns both

The first version treated every command alone. A "revert" at the end of a session was a 0 W setpoint, and every connect wrote local defaults. Each of these was a bug, found in the field or on the test rig:

- **Connect wrote defaults.** Every connect set self-consumption, then a forced 0 W, then "curtailment removed". Every battery without an energy management system sat idle after each reboot or firmware update. On Sungrow the connect also turned off the owner's export limitation (`13086 = 0x55`).
- **0 W is not "done".** A 0 W revert left Solis in forced mode (`43110 = 96`) and Sungrow in forced/stop. The battery stood still instead of going back to self-consumption.
- **Init never ran over MQTT.** The control object started with `controlInitialized = true`, so the first command after a boot skipped the battery limits.
- **Init overwrote the owner's settings,** and nothing put them back: Solis battery limits, Sungrow max charge/discharge and active power limit, Deye max sell power.
- **Solis kept discharging after the end.** The end wrote `43110` only. That does not end remote control: the inverter kept the last command until its own remote timeout in `43282` (5 min by default). In the field, a session that ended in a discharge kept discharging into the grid for about 4 minutes, until someone wrote `43135 = 0` by hand.

The decision on 2026-10-15 was one sentence: the gateway writes to a device only to start control, while it controls it, and to end control. Ending control hands the device back to its own mode.

```mermaid
stateDiagram-v2
    direction LR
    Own: device in its own mode
    Ctl: under Zap control
    Own --> Ctl: first command (keep settings, init, setpoint)
    Ctl --> Ctl: setpoint, renews 60 s watchdog
    Ctl --> Own: watchdog or duration end (restore settings)
```

The command layer runs it, and the profiles only say what each step writes:

```cpp
case CommandType::BATTERY_POWER:
    if (cmd.startsSession) {
        control.captureOwnSettings(kind);
        if (kind == Kind::Battery && control.needsInit() && !control.initializeControl()) {
            return Result::WriteError;
        }
    }
    ok = control.setBatteryPowerSetpoint(cmd.powerWatts);
    break;
// ...
case CommandType::DEFAULT_SELF_CONSUMPTION: {
    bool restored = false;
    if (!control.restoreOwnSettings(kind, restored)) {
        return Result::WriteError;
    }
    ok = restored || control.applyDefaultSelfConsumptionMode();
    break;
}
```

Three details took more than one attempt.

- **The snapshot has to come before the first write, not before init.** A Sungrow discharge writes `31204 = 1000` inside the setpoint, before `initializeControl()` ran. So the snapshot recorded 1000 instead of the owner's 800. Now both entry points take it, and the first snapshot of a session wins.
- **Some kept values are not the owner's.** If the snapshot reads Solis `43110 = 96` or Sungrow EMS mode 2, the battery was already under control when the session started. Those go back as 33 and 0. An owner who really chose 96 also gets 33; the register cannot tell the two apart.
- **A reboot in the middle of a session must still end it.** The session is recorded in NVS, the ESP32's non-volatile key-value storage, with its snapshot, before the first write. A Zap that reboots during a session hands the device back once, at its next connect.

On Solis the end now starts with the release writes, `43135 = 0`, then `43129 = 0` and `43136 = 0`, and only then restores the kept values. Every Solis setpoint also writes `43135`, at 0 W too. Without that, a session that started at 0 W never took control, and a run of 0 W setpoints lost control after the 5-minute timeout. The battery then followed the house while the ack said 0 W.

The tests for this use a negative control: the same hardware-in-the-loop (HIL) cases run on the previous release, where they must fail for the reason in the bug report. On 2.3.26 they did. `43130` stayed 3000, `43110` was 96 after a heartbeat timeout, and Sungrow `33046` stayed 500.

### How others handle the end of control

The standard answer is to put the timer in the device. SunSpec's storage model 124 takes charge and discharge rates as percentages of the maximum, plus `InOutWRte_RvrtTms`, a "timeout period for charge/discharge rate" ([model definition](https://github.com/sunspec/models/blob/master/json/model_124.json)). When the controller goes quiet, the device reverts by itself. Three of the six expose such a timer in the registers the Zap uses: the Deye watchdog in `1101`, the Pixii heartbeat, and the Solis remote timeout in `43282`. Newer Solis firmware also offers a "remote dispatch" mode with an inverter-side failsafe that reverts if the controller goes silent, per the [Home Assistant Solis integration](https://solis-modbus.readthedocs.io/en/latest/). A device-side timer protects against a dead gateway. It does not put the owner's settings back, and five minutes, the Solis default, is a long time to keep discharging. So the Zap keeps its own 60 s watchdog and session end even where the device has a timer.

Open-source energy managers mostly avoid the problem by asking for less. [evcc](https://docs.evcc.io/integrations/rest-api/operations/disableexternalbatterycontrol) drives home batteries with a handful of modes (normal, charge, discharge and two hold modes) rather than arbitrary watts, and turning external control off restores its default behavior. For OpenEMS-based systems it writes a power limit with a 60 s watchdog ([evcc docs](https://docs.evcc.io/en/meters/openems-modbus-api)). Modes are easier to make safe across brands. A grid service that needs an exact power needs a setpoint, and with it everything in this section.

## Rule 2: the SoC window comes from the device, or from one documented default

Each battery has one state-of-charge window, used both for control limits and for the energy it reports as available. Where it comes from varies:

| Device | SoC window source |
|---|---|
| Solis | holding registers `43010` (max) and `43011` (min), 1 % |
| Sungrow | holding registers `13057` (max) and `13058` (min), 0.1 % |
| Pixii | SunSpec `SoCRsvMax`/`SoCRsvMin` at `40130`/`40131`, with the scale factor at `40177` |
| Deye, Ferroamp | not reported: default 5–100 % |
| Ambibox, Ferroamp V2X | vehicle window: 20–80 % bidirectional, 20–100 % Ambibox `LIMITABLE` |

Solis took three tries. In January the profile read only a minimum from `43024`. Then it moved to `43010`/`43011`, but the start-up read used function code 04, as if they were input registers. They are holding registers. Our simulator mirrors its register blocks, so FC04 worked there and failed on a real Solis. The firmware line that field units ran then fell back to its default, 20–100 %. A customer had set 10 % on the inverter (`43011 = 10`, read live), while the app and the optimizer showed 20 %. The fix (#368) reads FC03 and accepts the pair only if max is 1–100 % and min is below max.

A device reporting 0/0 has no window set. That gets the data-model default of 5–100 % (decided 2026-10-12, #359). The 20 % floor on V2X is not a battery default, it is a device limit: the charger errors when a car is discharged below 20 % in bidirectional mode.

## Rule 3: say what the battery can take, with 0 at the edges

The Zap does not just obey. With every reading it tells the cloud what the battery can do right now, as `upper_limit_W` (charge) and `lower_limit_W` (discharge). At the window's edges these go to 0:

```cpp
inline BatteryLimitResult calculateBatteryLimits(float soc, float minSocFract, float maxSocFract) {
    BatteryLimitResult result;
    if (soc <= minSocFract) {
        result.lower_limit_W = 0;  // Can't discharge
    }
    if (soc >= maxSocFract) {
        result.upper_limit_W = 0;  // Can't charge
    }
    return result;
}
```

The comparisons were `<` and `>` until January. A battery at exactly its floor, say 5 %, was still advertised as able to discharge, and one at exactly its ceiling as able to charge. Inclusive comparisons fixed that.

V2X chargers report three intervals, `[discharge, idle, charge]`. For an Ambibox, `lower_limit_W` is `[−dischargePowerMax, 0, chargePowerMin]` and `upper_limit_W` is `[−dischargePowerMin, 0, chargePowerMax]`, because a charger reports a minimum power for each direction.

## Rule 4: the profile chooses the write function code

Modbus has two ways to write one register: function code 06 (Write Single Register) and 16 (Write Multiple Registers, with a count of 1). Most devices accept both, and a widely copied [2018 English translation](https://www.scss.tcd.ie/brian.coghlan/Elios4you/RS485_MODBUS-Hybrid-BACoghlan-201811228-1854.pdf) of Solis's hybrid protocol says its holding registers support 03, 06 and 10 (hex). In the field that was not true for every model. One Solis hybrid model answers exception 01, illegal function, to every FC16 write of `43110` and accepts FC06. Another Solis model in the field had taken FC16 for 26,485 successful commands in 7 days. A 2018 document does not bind newer firmware. The device decides.

The first fix retried with FC06 on exception 01. It missed a path. The restore at the end of a session (deinit) wrote FC16 only, so on that model the end of a session failed and the inverter stayed in forced mode, `43110 = 96`.

The fix that stuck (#422) makes it a property of the profile, `single_write_function_code`. Every one-register write follows it: control, the restore at deinit, and the register endpoints. Solis hybrid says FC06, everything else FC16. Writes of several registers in one request, a Ferroamp float or the Deye Remote Mode bursts, stay FC16. The debug write API takes the function code explicitly, with no default and no fallback, and returns the Modbus exception code when the device refuses (#424, #425).

## Rule 5: an ack says what happened, and why not

Every command gets exactly one ack on MQTT. Until October every refusal was `failed` with reason `hardware_error`. In our test environment the controller sent a Solis solar curtailment every 20 s, and each came back `hardware_error`. The real reason was that the Solis profile has no solar curtailment. The cloud could not tell "this device cannot do that" from a broken cable. The reasons now match what the Blixt gateway's control loop sends (#351):

| Case | Status, reason | Written? |
|---|---|---|
| a meter, an inverter without control, or a control that does neither battery power nor curtailment | `nack`, `not_controllable` | nothing |
| the control cannot do this command, e.g. curtailment on Solis, Pixii, Ferroamp, Ambibox | `failed`, `not_supported` | nothing |
| a write was attempted and failed | `failed`, `write_error` | attempted |
| the device was removed before the command ran | `failed`, `device_not_found` | nothing |

`executed` carries `actual_power_W_dc`: the power actually commanded, not the power requested. That is a Solis value in 10 W steps, a Deye value after the ±120 % clamp and the 0.1 % rounding, or the percentage a Ferroamp V2X was given, converted back to watts. For an Ambibox in `LIMITABLE` mode it is null, because a cap is not a setpoint. The local REST control endpoint only queues: it answers `202` with `"status": "queued"`, and the result is not returned.

## What transfers

- Model a control session explicitly: start, during, end. A 0 W setpoint is not an end.
- Snapshot what you overwrite before your first write, and restore it on every path that ends a session, reboots included.
- Make protocol quirks, like the write function code, a property of the device profile. A retry in one call site misses the others.
- Report limits and results as what the device will actually do, with reasons that tell "cannot" apart from "failed".
