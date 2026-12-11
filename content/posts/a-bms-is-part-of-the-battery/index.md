---
title: "Seventeen Hours at Zero: Making a Battery's BMS Visible"
date: 2026-11-17
draft: false
tags: ["energy", "battery", "bms", "data-models", "rust"]
summary: "A battery's management system stopped it for 17 hours because the temperature spread between its cells was too large, and the cloud saw only two limits at 0. Why the BMS's readings now travel on the battery's own telemetry rather than as a device of their own, how readings from several sources are merged, and why a missing cell reading has to stay unknown."
math: false
---

On 2026-11-13 the battery management system (BMS) of a battery cabinet stopped the battery for 17 hours. Its alarm was "cell temperature difference too high": the BMS judged the spread between its warmest and coolest cells too large, and blocked the battery.

The cloud platform saw almost none of this. The battery's telemetry came from the inverter in front of it, and it showed a charge limit of 0 and a discharge limit of 0. Nothing said which cell was hot, how large the spread was, or that the BMS had raised an alarm at all. From the outside, a battery that refuses for a thermal reason looked the same as one that refuses for any other reason.

This post follows the change to Sourceful's data model and to `l1`, the control loop on the Blixt gateway, that makes the cause visible, including a first design that lasted less than a day.

## What the BMS knew and nobody else saw

A BMS is the controller inside a battery that watches every cell. It knows each cell's voltage and temperature, the current it will allow in each direction, and which of its alarms are active. In this cabinet the telemetry came through the inverter, which converts the battery's DC to the grid's AC, and it carried only the outcome: how much the battery may charge or discharge. When the BMS blocks, that outcome is 0, and the reason stays inside the cabinet.

To tell a thermal stop from any other, an operator needs four things:

- the coolest and warmest cell temperature, and so the spread between them;
- which sensor reads each extreme, to find the module that is out of line;
- the alarm, in a form that says how serious it is;
- the limits the BMS sets, with a block shown as a limit of 0.

Sourceful's gateways describe a site in a shared JSON Schema data model, `srcful-data-models`, as distributed energy resources (DERs): battery, solar, meter, inverter and EV charger port. Until November the battery in that model carried limits, but no cell data and no alarms.

## First design: the BMS as a device of its own

The first change added a new DER type, `bms`, carrying what a BMS reports about itself: pack voltage and current, its own state of charge and state of health, the lowest, highest and average cell voltage and temperature with the number of the cell or sensor at each extreme, the allowed currents, and the alarms. It was the first DER type with no power of its own. The gateway side followed the same day, and drivers could publish a `bms` DER next to the battery.

It was taken out the next morning, before it reached production. A BMS is not a separate energy resource. Everything it reports describes the battery it sits in, or concerns the inverter in front of it. As its own DER, the explanation for a battery's 0 W limit would have lived in a different record from the battery, and anyone reading the battery would have had to know to look for it and join the two. The type was removed outright rather than deprecated, since nothing depended on it yet.

## The design that stuck: the BMS reading rides on the battery

In the model, the cell fields moved onto the battery's telemetry. The alarm fields moved to the part every DER type shares, so a battery's alarms come from its BMS and an inverter's from the inverter. The BMS's allowed currents stopped being fields of their own: they become the battery's existing limits, current × pack voltage, and 0 in a direction the BMS blocks, even if its current-limit register still shows a value. The cell temperatures and the alarm, on the same record, say why a limit is 0.

On the gateway, the BMS and the battery are often read by different drivers at different times. A small module in `l1`, `bms_fusion`, joins them:

```mermaid
flowchart LR
    S1[BMS source 1] --> P[latest reading per source]
    S2[BMS source 2] --> P
    P --> A{older than 30 s?}
    A -- yes --> X[dropped]
    A -- no --> M[merged field by field]
    M --> F[next battery frame, once]
    D[battery driver] --> F
```

Each rule closes a way the result could mislead:

- **A reading goes on the next battery frame, once.** The frames in between carry no BMS fields, so a value is never repeated as if it had been read again.
- **The battery driver wins.** Where the battery's own driver and the BMS both give voltage, current, state of charge, temperature or allowed power, the driver's value is sent, and the BMS fills only what the driver leaves unknown.
- **Stale is dropped, not sent late.** A reading older than 30 seconds when the battery frame comes belongs to a battery that is not being read.
- **Several sources merge per field.** One battery turned out to have two BMS sources: the inverter's link to the BMS gave state of health, and a second source gave the cells. The first version kept one pending reading per battery, so each source would have wiped out the other's fields. Now the latest reading of every source is kept, the fresh ones are merged field by field with the newer value winning a field both give, and each source is dropped on its own age.

The merge is written so that a new field cannot be forgotten. The struct is destructured without `..`, so adding a field to the BMS reading without handling it here does not compile:

```rust
// l1/src/bms_fusion.rs
/// Every field `newer` has a value for replaces `into`'s; a field it
/// leaves unknown keeps `into`'s value. The destructuring is exhaustive,
/// so a new BMS field cannot be forgotten here.
fn merge_newer(into: &mut BmsEmit, newer: BmsEmit) {
    let BmsEmit {
        v_dc, a_dc, soc_nom_fract, soh_fract,
        // ...
        alarm_level, alarms,
    } = newer;
```

## A missing cell reading is not 0 °C

Cell data makes one old rule stricter. As [Null, Never Zero](/posts/null-never-zero/) describes, a value that was not read is unknown, never 0. For cells the cost of breaking it is direct. A cell at 0 °C is a reading a battery can produce, so a missing minimum filled with 0 would show a spread that does not exist. A minimum cell voltage of 0 V would read as a dead cell.

Three places keep unknown unknown:

- In `bms_fusion`, a field the newer reading leaves unknown keeps the older source's value instead of overwriting it with nothing.
- The model treats a field that is left out the same as `null`. Only the type, the timestamp and the required power must be present. The gateway leaves every unknown field out, which also keeps the new cell fields off the wire for batteries without a BMS link.
- The spread is no longer sent as a field of its own. A receiver computes it as the maximum minus the minimum, and the model's rule for derived values is that a result with a null input is null.

## Which cell, and how serious

Two smaller decisions make the data usable across brands.

**Cells are numbered across the whole battery.** With n cells per module, cell k sits in module ⌈k / n⌉, and sensors are numbered the same way. Some BMSs already number like this. A BMS that numbers within each module has its driver convert to (module − 1) × n + number, so a receiver needs no per-brand rule to find the module.

**Alarm severity has one scale.** `alarm_level` is 0 for none, 1 for a warning with no limit, 2 for limiting and 3 for a fault or shutdown. Vendors number their levels differently, and on at least one brand level 1 is the most severe, so the driver maps the vendor's level to this scale. The alarm names themselves stay as the BMS reports them.

## What a blocked battery reports now

When a battery's driver reads its BMS, the explanation now travels next to the limit. The fragment below is illustrative, with invented values, using the model's field names:

```json
{
  "type": "battery",
  "W_dc": 0,
  "upper_limit_W_dc": 0,
  "lower_limit_W_dc": 0,
  "cell_min_temperature_C": 18.4,
  "cell_max_temperature_C": 31.9,
  "cell_min_temperature_index": 12,
  "cell_max_temperature_index": 87,
  "alarm_level": 3,
  "alarms": ["Cell temperature difference too high"]
}
```

Both limits at 0 say the battery is blocked. The two temperatures give a 13.5 °C spread, the indexes give the sensors and so the modules, and the alarm says why and how serious it is.

## What it still does not do

**Alarm names are vendor text.** SunSpec's battery model (802) has a fixed alarm bitfield with named bits such as `TemperatureImbalanceAlarm` ([sunspec crate, model 802](https://docs.rs/sunspec/latest/sunspec/models/model802/struct.Evt1.html)). With it, "every battery with a temperature imbalance" is one query across brands. With vendor text it needs a list of each vendor's strings, and the shared 0–3 level says how serious an alarm is, not what it is about.

**Only the extremes are sent.** SunSpec's lithium-ion bank, string and module models (803–805 in the [sunspec crate](https://docs.rs/sunspec/latest/sunspec/models/index.html)) expose values per string and per module. The battery here carries the minimum, maximum and average with the position of each extreme, which finds the outlier but not the shape of the spread across modules. Per-module arrays were left open as a possible later, additive change.

## What transfers

- When a device reports only an outcome, such as a limit of 0, carry the cause on the same record as the outcome.
- Before adding a device type, ask whether the thing has a quantity of its own. A component that only describes another belongs on that other one.
- Remove a wrong type while nothing depends on it, rather than deprecating it for a major version.
- When two sources describe one object, merge per source and per field, and age out each source on its own.
- A missing reading must stay missing all the way to the receiver, including in values derived from it.

## Sources

Data model: srcful-data-models #39 (the `bms` type, and the 2026-11-13 incident: 17 hours, "cell temperature difference too high", limits at 0), #40 (cells and limits on the battery, alarms on every type, block = 0), #41 (`bms` removed), #42 (absent reads as null). Gateway: blixt-gateway #519 (first design), #520 (`bms_fusion`: once, driver wins, 30 s), #525 (merge per source and field), #523 (unknown fields left out on the wire). Code: `l1/src/bms_fusion.rs`.
