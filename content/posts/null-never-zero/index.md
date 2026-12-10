---
title: "Null, Never Zero: Unknown Values in a Battery Control Stack"
date: 2026-10-12
draft: false
tags: ["energy", "data-quality", "rust", "modbus", "embedded", "control-systems"]
summary: "A value that was not measured, is too old, or is out of range is unknown. Across our gateway, firmware and cloud we had turned such values into 0 W, 50 Hz, 0 % SoC and 0 Hz, and each one misled a controller or a grid test. This post lists where the fake zeros came from and what replaced them."
math: false
---

A reading passes several layers between a device and the grid: the Lua drivers and the Rust control loop on Sourceful's Blixt gateway, the ESP32 firmware on the Zap, and the data models both of them send to the cloud. Each layer can turn a missing value into a zero.

In September a site view showed a battery at 38 % state of charge. The battery's own energy management system (EMS) said about 76 %. The power conversion system (PCS) in front of the same battery has no BMS connection and reported no SoC at all, and the control loop `l1` filled the gap with `.unwrap_or(0)`. The average of 76 and a made-up 0 is 38 (#249).

That one was only a display bug. The same pattern sat in front of the controller in a dozen places, and in the controller a made-up number is not cosmetic.

## Why 0 is the worst default

A zero passes every plausibility check. It is a legal power, a legal SoC, a legal headroom, and close to a legal frequency. Nothing downstream can tell it from a measurement, so every consumer acts on it:

| Made-up value | Who believes it | What it does |
|---|---|---|
| 0 W grid import | fuse and export-limit math | the whole fuse looks free; the rule for a missing meter never fires |
| 50.000 Hz | droop for FCR and FFR | the grid looks balanced, so there is no response while the meter is broken |
| 0 Hz | droop for FCR and FFR | below the full-activation edge, so full under-frequency response |
| 0 % SoC | the SoC window check | a false "battery empty": discharge blocked |
| 0 Wh headroom | the aggregator | the battery looks unable to deliver |
| 0 W measured power | the SvK test scorer | a working battery fails its prequalification test |

Each of these was in our code or on a site. l1 filled a missing frequency with a nominal 50.000 Hz (`unwrap_or(50_000)`, #317). The driver host converted a driver's NaN to 0 Hz (#384), and l1's droop curve returns full power for any frequency at or below its full-activation edge. A meter we use reports 0 Hz while it boots. And an FCR-D test on a real site failed with measured power about 0 W, steady state 0 and linearity −100 %, while the battery's SoC moved exactly with the commanded energy: the test runner had read a null grid channel as `int(snapshot.get("grid_w") or 0)` (#296).

A stale value is the same lie in another form. Before #318 a meter that stopped answering kept its last reading in l1's shared state for as long as l1 ran. A meter that died at 49.80 Hz would have kept FCR discharging on that frequency, and the fuse math used the last grid import.

## Where null enters

The rule since October, after finding these: **a value is sent as read when it is valid, and as null when it is not. It is never changed into another value.** The shared data models had said since v2.0.0: "Never send 0 for a value that was not read." The work was finding every place that did.

| Where | What arrives | What went out | What goes out now |
|---|---|---|---|
| Zap firmware, Modbus profiles | a register holding its type's "unavailable" marker (U16 `0xFFFF`, I32 `0x7FFFFFFF`, U32 `0xFFFFFFFF` …) | the marker as a number: a Sungrow PV register `0xFFFFFFFF` became `W_dc = -4.29497e+09` | null (Zap #347) |
| Zap firmware, P1/HAN | a kW reading out of range | `static_cast<int>(value * 1000)`, overflowing near 2.147e9 | null (Zap #347) |
| l1 driver host | a field the driver did not emit | 0 W, or 50.000 Hz | `None` (#317) |
| l1 driver host | NaN or ±inf from Lua | 0 W, 0 Hz, or ±2.1 GW | `None` (#384) |
| l1 shared state | a reading older than 2 s, or 3 failed reads in a row | the last value, indefinitely | `None`, age kept (#318) |
| Virtual meter service | no smart-meter telegram | after 90 s, V, I, P = 0 as a normal Modbus answer | after 25 s, Modbus exception 04 (#380, #381) |
| Cloud uplink and Zap | a value outside the data model's bounds | clamped or made absolute | null (#413, Zap #403) |
| Cloud uplink and Zap | a phase current without its own phase's power | signed by the total power | null (#416, Zap #405) |
| SvK report files | no measured frequency | `0.000`, or the injected test signal | an empty cell (#319) |

The rest of this post is how each kind of hole was closed.

## Make unknown a type

In l1, the meter's frequency and import, and the inverter's power and energy headroom, became `Option` (#317). Every wire carries null: the dashboard snapshot, the ZMQ frames, the run CSV. The one fixed-size binary record, an audit datagram the loop sends each cycle, uses a documented `i32::MIN` for "not measured".

Age is part of the type too. Every reading carries its timestamp, and the RT loop only sees it through `as_of`:

```rust
pub fn as_of(self, now_ns: i64) -> MeterReading {
    if is_current(self.ts_ns, now_ns) {      // age <= READING_MAX_AGE_NS (2 s)
        self
    } else {
        self.unknown_readings()               // every value None, ts_ns kept
    }
}
```

The 2 s bound is shared with the rule for a stale meter: charge 0, discharge at most half the rating. Before #318 that rule never fired, because the meter's age was hard-coded to `0` in every safety context. One bound matters: with two limits, values would go unknown at 2 s while the rule waited longer, and between 2 and 5 s of age the fuse math would run on an unknown grid counted as 0 W. Three failed reads in a row also make a source's values null, the same rule for every device.

## Every cast is a place where null becomes 0

The NaN bug came out of a Modbus question. When our virtual meter (below) started sending NaN for registers it never measures, the question was how l1 would read them. The driver host had this:

```rust
w.round() as i32              // meter W
(h * 1000.0).round() as i32   // meter Hz, in mHz
```

In Rust, `NaN as i32` is **0**, and ±inf saturates to `i32::MAX` or `i32::MIN`: about ±2.1 GW. This is defined behavior, not a bug: [since Rust 1.45 `as` is a saturating cast](https://doc.rust-lang.org/rust-by-example/types/cast.html), and `nan as u8` is 0 is in the docs. It is safe, and it is exactly the wrong value for a meter. The integer fields were worse. mlua reads a Lua number as an integer through LuaJIT's `lua_tointegerx`, a plain C cast, and in C a conversion whose integral part ["cannot be represented by the integer type" is undefined behavior](https://cmu-sei.github.io/secure-coding-standards/sei-cert-c-coding-standard/rules/floating-point-flp/flp34-c). In practice each CPU does its own thing. On aarch64, the gateways' CPU, NaN reads as 0. On x86-64, where the tests ran, it reads as `i64::MIN`. So the tests saw a different number from the one the gateways saw. The same cast decoded the arguments of host functions, so a driver calling `host.write(addr, 0/0)` wrote **0** to the register on a Pi.

The fix (#384) is one module, `finite.rs`, that every conversion from a driver number goes through:

```rust
fn to_whole(w: f64, lo: f64, hi_excl: f64) -> Option<f64> {
    // NaN fails both comparisons; ±inf fails one.
    (w >= lo && w < hi_excl).then_some(w)
}
whole!(round_i32, round, "rounded to the nearest", i32, -TWO_31, TWO_31);
```

Not finite is `None`. Finite but outside the target type is also `None`, never clamped: a value l1 cannot represent is as unknown as a NaN. Register arguments that are not finite are a Lua error, so nothing reaches the bus. Each unknown field is logged once per device: `driver meter.Hz = NaN is not a finite number: unknown (null), never 0.`

The Zap firmware had the same holes in C++. Modbus devices do have a convention for "no value": SunSpec and SMA define a NaN marker per data type, for example `0x8000` for int16, `0xFFFF` for uint16 and `0xFFFF FFFF` for uint32 ([SMA's Modbus documentation](https://files.sma.de/downloads/SMA-Modbus-general-TI-en-10.pdf), section 3.5.6). One entry cuts against our rule: for accumulated counters (`acc32`, `acc64`) the marker is `0x0000 0000`, so on a SunSpec energy counter a zero *is* the null. Six of our profiles (Sungrow, Solis, Huawei, Deye, GARO, SDM630) published such markers as numbers. Huawei uses the signed maximum as a marker, and no profile treated that as one. Since Zap #347 every profile treats every marker of its type as missing, and the DLMS decoder stopped reading u16 as int16, which had turned 40 000 into −25 536.

## Valid or null, never adjusted

Clamping looks safer than a raw out-of-range value. It is still a value nobody read.

- **Solar power and apparent power.** Generation is negative in our sign convention, and the Zap serializer turned a positive solar reading into 0 with `std::fmin(W, 0)`. Most positive readings came from wrong register mappings, fixed at the source; the rest was real standby draw, such as about 4 W at night. Two profiles applied `fabs()` to apparent power. Both now go out as null (Zap #403, bridge-host #413).
- **Bounds from the schema.** The uplink checks every v2 payload against the numeric bounds in the data model: SoC 0 to 1, energy counters and VA ≥ 0, solar power ≤ 0, ratings > 0. A test extracts the bounds from the vendored JSON schemas and fails if the table in code differs, so a schema change cannot leave the check behind (#413).
- **Phase current sign.** We used to sign a phase current with the sign of the device's total power. A live site's grid meter showed L1 at +63 W, L2 at −63 W, total 0, so the total says nothing about one phase. A phase current now takes its sign from its own phase's power, or is null (Zap #405, bridge-host #416).

That rule blanks the phase currents of devices that report no per-phase power, such as inverters read through SunSpec, whose inverter models carry only total power. For one hybrid inverter, Zap #405 started reading its phase-power registers instead. A blank where a wrong-signed number used to be is the right outcome.

## Null on a wire that has no null

Modbus has no null. One of our services is a virtual meter: it serves an Acuvim II register map built from a smart meter's P1/HAN telegrams (power, voltage, current) and the real Acuvim's frequency. l1 reads it like any meter, and so does an external aggregator's controller, through our Modbus proxy. [When two meters disagree](/posts/when-two-meters-disagree/) tells the rest of its story.

Until mid-October, when the smart meter had sent nothing for 90 s, the service served V, I and P as 0 in a normal Modbus answer. Before the first telegram the whole register image was zeros. l1 saw 0 W import, a valid reading, and its stale-meter rule never tripped. The service now has three answers, depending on the register:

| Register | Unknown because | Answer |
|---|---|---|
| Anything from the telegram (power, voltage, current, energy) | no valid telegram within 25 s, or the field missing from it | exception 04, slave device failure, for the whole request (#380) |
| Floats it never measures: neutral current, unbalance, demand | no source | IEEE-754 quiet NaN, `0x7FC0 0x0000` (#381) |
| Integers it never measures: apparent energy, a u32 | no source, and an integer has no NaN | exception 04 (#382) |

Why not exception 04 everywhere: l1's driver reads 36 registers from `0x4000` in one request, which spans the neutral current. A refusal there would fail every read, permanently. A NaN in a field the driver does not decode harms nothing, and #384 makes sure a NaN in a field it does decode becomes null.

Exception 04 is a stretch of the protocol. The [Modbus specification](https://www.support.aceautomation.eu/wp-content/uploads/Modbus_Application_Protocol_V1_1b.pdf) defines it as "an unrecoverable error occurred while the server was attempting to perform the requested action", a failure, not "this value is unknown". Modbus has no code for the second. 04 is the nearest one, and every client already treats an exception as a failed read. SMA does it differently: a block read that touches at least one defined register is answered, with NaN in the registers that have no value, and only a block with no defined register gets an exception ([SMA's Modbus documentation](https://files.sma.de/downloads/SMA-Modbus-general-TI-en-10.pdf), section 3.5.5). That keeps the good values of a mixed read alive. We chose the exception for measured values because a failed read is the one signal every Modbus client handles, while a NaN only works if the client checks for it, and our own driver host did not until #384.

Exception 04 has a cost too. It fails the whole request, so a client that reads frequency and power in one request loses the frequency while the power is stale. The external controller reads them in separate requests. The staleness bound went from 90 s to 25 s, two missed telegrams at the 10 s push interval of Swedish HAN meters plus jitter (#381). The frequency itself is read from the real meter per request, as the [other post](/posts/when-two-meters-disagree/) describes.

## The controller still needs a number

Fuse math needs a number, so in l1 there is exactly one function where an unknown grid import becomes one. Its comment says when that is allowed:

```rust
/// Grid import for the fuse / export-limit math, which needs a
/// number. Only a site with no meter at all (lean SvK drivers emit
/// none) reaches the limits with an unknown grid as 0 W. A meter
/// whose active power was not read is stale ([`crate::meter::current`]):
/// the arbitrator takes the meter-stale path (charge → 0, discharge
/// ≤ ½ rating) before this number is used. Only the limit math may
/// call this; anything published uses `import_w` and shows null.
pub fn import_for_limits(&self) -> i32 {
    self.import_w.unwrap_or(0)
}
```

Everywhere else, unknown has its own behavior, chosen on purpose:

| Unknown | What l1 does |
|---|---|
| Grid power, or the whole meter | charge 0, discharge at most ½ rating, veto `meter_stale` |
| One phase's current or voltage | the same, veto `phase_data_missing`, and a site alarm (#402) |
| Frequency | no droop activation; the energy-reservoir state for FCR does not advance on a sample that was never measured |
| SoC | the SoC window check is skipped; the fuse guard will not command that battery |
| Energy headroom | falls back to the SoC estimate, not 0 |

How the fuse side handles missing phase data is in [the fuse protection post](/posts/per-phase-fuse-protection/).

## What reaches the grid operator

The SvK test runner writes the files a prequalification submission is built from ([how the suite works](/posts/testing-batteries-against-svenska-kraftnat/)). Before #319 a missing frequency was written as `GridFreq` `0.000`, and in ramp and sine tests it was replaced by the injected test signal, so the file claimed the grid did exactly what the test asked. Now a missing value is an empty cell and a gap in the plot, 2 s after the last reading. Test method 2b, which uses the natural grid frequency, refuses to start without a current reading, because a dead meter would look like a quiet grid.

## How others handle this

Three other approaches, each with a different tradeoff:

- **Keep the value, flag its quality.** IEC 61850, the substation automation standard, sends a quality word with every measurement: a validity (`good`, `questionable` or `invalid`) plus [detail flags](https://acs.pages.rwth-aachen.de/public/cim/cimpy/cimpy.cgmes_v2_4_15.Quality61850.html) such as `oldData` ("[not successfully updated during a specified time interval](https://ontology.tno.nl/IEC_CIM/cim_Quality61850.oldData.html)"), `outOfRange` and `failure`. The receiver keeps the last value and decides whether to use it. That carries more information than our null, at the price that every consumer must read the flags. Our values pass through JSON, dashboards, aggregators and CSV files that would drop a flag, so we put the unknown into the value itself.
- **Default to zero on purpose.** Home Assistant's template docs give the opposite rule of thumb: ["whenever you do math or number comparisons on a sensor state, add `| float(0)`"](https://www.home-assistant.io/docs/templating/states/), so that an offline sensor yields 0 instead of an error. For a display template that is a reasonable trade. In a controller it is exactly the fake zero of the first table.
- **Fail safe on a lost meter.** Inverters that limit grid export depend on a meter the same way l1 does. Solis's fail-safe makes the inverter [stop producing when meter communication fails](https://usservice.solisinverters.com/support/solutions/articles/73000639217-meter-comms-met-comm-fail-ct-fail-fail-safe). Huawei's dongle sends a preset fail-safe power limit [when it sees no meter data within a set time](https://manualslib.com/manual/1737490/Huawei-Sun2000-Series.html?page=92). Our stale-meter rule is the same idea with a 2 s bound: charge 0, discharge at most half the rating.

The pattern is old. In the 2003 North American blackout, the alarm processor at one control center stopped without anyone noticing, and operators took the silence as a quiet grid: ["no new alarms were received by the operators after 14:14. A period of more than 90 minutes elapsed before the operators began to suspect a loss of the alarm processor"](https://www.solarstorms.org/NERC2003report.pdf) (NERC final report, section V). A dead meter read as 0 W, or as 50.000 Hz, is the same failure at the scale of one site.

## One source per value

The same rule covers mixing two sources (#369). We fixed a site SoC that was the mean of two batteries, a site total that skipped a silent device and showed the partial sum, a grid-frequency column that fell back to the test device's own meter, and two devices with the same hardware serial published under one cloud device, with their readings interleaved. Each is now one value from one source, or null.

## What transfers

- A default is a measurement nobody took. Make "unknown" a type at the first boundary (`Option`, null, NaN, a Modbus exception), not a number.
- Every numeric conversion is a place where unknown becomes 0: `as i32`, a C cast, `or 0`. Route them through one helper and test NaN, ±inf and out-of-range values on the target architecture.
- Stale is unknown. Age each reading where it is used, with one bound shared by every rule that depends on it.
- Decide what the controller does when it does not know, and write it down. Don't let a fallback value decide for you.
