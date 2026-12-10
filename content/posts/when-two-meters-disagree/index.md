---
title: "When Two Meters Disagree: Building One Grid Meter From P1 and a CT Meter"
date: 2026-11-13
draft: false
tags: ["metering", "modbus", "energy", "debugging"]
summary: "At two battery sites the CT meter's total read about 0 kW while the utility's P1 meter said 17 and 36 kW. This is how Blixt fuses the two into one Modbus meter that never serves a stale value, and how per-phase angles against the P1 meter found two wiring errors and a 0.89 gain error caused by thin cable."
math: false
---

Two battery sites running Blixt, Sourceful's on-site gateway, each had two grid meters, and the meters did not agree.

The gateway needs one grid meter per site. `l1`, its control loop, uses it for the main-fuse limit and as the frequency input for frequency reserves. An external aggregator's controller reads the same meter to deliver those reserves on Svenska kraftnät's market. Our cloud, NovaCore, stores it. Two meters were available:

| | Utility P1 meter (HAN port) | Acuvim II with current transformers |
| --- | --- | --- |
| Values | per-phase P, Q, U, I, energy counters | the same, plus grid frequency |
| Update | one telegram every 10 s | a 100 ms register block |
| Installed by | the grid operator | the installer on site |
| Frequency | no | yes |

One evening, side by side, site A's CT meter read a total of −0.3 kW while P1 said 17.4 kW. Site B's read −2.1 kW against 36.0 kW. This post covers the service that turns the two into one meter, and how the P1 meter was used to find what was wrong with the other one.

## One virtual meter, one source per value

`meter-fusion` serves a virtual Acuvim II over Modbus TCP. The unmodified `acuvim` Lua driver reads it as if it were one meter, and so does the external controller. Some sites have no room for current transformers; there the Acuvim is wired to one phase and used only for frequency.

```mermaid
flowchart LR
    P1["P1 meter"] -->|"telegram every 10 s"| MF["meter-fusion<br>virtual Acuvim II"]
    ACU["real Acuvim II"] -->|"frequency, read<br>per request"| MF
    MF --> FAC["the gateway's<br>Modbus proxy"]
    FAC --> L1["l1 acuvim driver"]
    FAC --> EXT["external controller"]
```

*The fused meter. Both clients read it through the gateway's Modbus proxy.*

Every register has exactly one source:

| Registers | Content | Source |
| --- | --- | --- |
| `0x4000` (+ `0x3000` mirror) | frequency | real Acuvim, read on demand |
| `0x4002`–`0x4006`, `0x4012`–`0x4016` | U and I per phase | P1 |
| `0x401C`–`0x402A` | P and Q per phase and total | P1 |
| `0x402C`–`0x403A` | S and PF | derived from P1 |
| `0x401A`, `0x403C`, `0x403E`, `0x4042`–`0x4046` | neutral current, unbalance, demand | not measured: NaN |
| `0x4058` | apparent energy (u32) | not measured: exception 04 |

Power is + import, − export: P1's import minus its export, per phase and in total. The same one-source rule holds above the meter: a hybrid inverter with its own CT used to flip between −4,000 W and 700 W from poll to poll in the dashboard, because two writers shared one key, and since #365 the site grid value has exactly one.

## A stale value is an exception, not a zero

The first version served 0 W when P1 had been silent for 90 s. That looked like a real reading, so `l1`'s own rule (a meter reading older than 2 s is stale) never tripped, and the fuse math ran on a zero. Since PR #380, a read that touches any stale or unknown value gets **Modbus exception 04** (slave device failure) for the whole request:

```rust
pub fn check(&self, addr: u16, qty: u16, now: Instant, max_age: Duration) -> Result<(), Refusal> {
    for (i, f) in FIELDS.iter().enumerate() {
        if !spans(f).any(|b| overlaps(addr, qty, b, 2)) {
            continue;
        }
        match f.source {
            Source::P1 | Source::P1Derived => {}
            Source::NotMeasured if f.enc != Enc::F32 => return Err(Refusal::NotMeasured(f.name)),
            _ => continue,
        }
        match self.state(i, now, max_age) {
            State::Fresh => {}
            State::Stale(age) => return Err(Refusal::Stale { field: f.name, age }),
            _ => return Err(Refusal::Unknown(f.name)),
        }
    }
    // ...
    Ok(())
}
```

Modbus cannot fail half a read, so one stale register fails the request. P1 values are stale 25 s after the last valid telegram (#381): a Swedish HAN port [pushes its list every 10 seconds](https://aidon.com/wp-content/uploads/2023/06/AIDONFD_RJ45_HAN_Interface_EN.pdf), so that is two missed telegrams plus jitter. Values the P1 meter never measures need a different answer, because exception 04 on them would fail the driver's 36-register read forever. Floats carry IEEE-754 quiet NaN (`0x7FC0 0x0000`), which a client decodes as "no value". The one integer that is never measured, apparent energy at `0x4058`, has no NaN, so any read covering it answers 04 (#382). Why an exception rather than a "no value" marker in each register, as SMA's inverters answer a mixed block read, is in [null, never zero](/posts/null-never-zero/).

## Frequency is read per request, never cached in the image

The frequency is the value a frequency reserve depends on, so it is never stored in the register image and never taken from the P1 telegram. Each request that covers it reads the real Acuvim (FC03 `0x3000`, 2 registers), with a 50 ms window so that many clients polling flat out share one upstream read:

```rust
pub fn refresh(&self) -> Result<f32, String> {
    let mut g = self.inner.lock().unwrap_or_else(|e| e.into_inner());
    if let (Some(hz), Some(at)) = (g.hz, g.fetched_at) {
        if at.elapsed() < self.max_age {   // 50 ms
            g.cache_hits += 1;
            return Ok(hz);
        }
    }
    // ...
    let unit = self.unit;
    let res = self.with_client(&mut g, |c| c.read_holding_registers(unit, FAST_BLOCK, 2)).and_then(|w| {
        let hz = f32_be(&w);
        if (40.0..=70.0).contains(&hz) { Ok(hz) } else { Err(format!("implausible frequency {hz}")) }
    });
    // ...
}
```

Two lines in that excerpt matter in the field. The plausibility check turns the 0 Hz that a booting Acuvim answers into an exception instead of a reading. The `unwrap_or_else(|e| e.into_inner())` came from #438: the Modbus read runs under that lock, so a single panic during a read used to poison the mutex, and every later frequency read would panic and answer 04 until a restart.

The design has a consequence for clients. A request that spans the frequency and any P1 register fails as a whole while P1 is stale, and the frequency in it is lost too. A controller that must keep frequency through a P1 outage has to read it in its own request. So the next check was what the external controller actually reads: frequency and total power, each in a request of its own. Already split.

The dependency on the real Acuvim is deliberate, and it showed on 2026-11-09. At site A the Acuvim dropped off the LAN (ARP incomplete, no ping) for 64 minutes. Its last answer before that was 0 Hz, which points to a supply loss. Every read covering the frequency failed, first with exception 04 and then with timeouts. `l1` and the controller went into reconnect storms until meter-fusion refused new connections at its cap (#434). NovaCore lost every meter series, and the external controller stopped writing within seconds. The Acuvim came back by itself and the controller resumed in the same second. A gateway restart would not have helped. A fabricated frequency would have been worse than none.

## Reading the wiring from the data

The P1 meter is the grid operator's billing meter, so it became the reference. The comparison uses three numbers per phase from each meter: voltage, current, and the phase angle φ = atan2(Q, P). The Acuvim's channel settings are holding registers, read once per check: CT primary and secondary at `0x1008`/`0x1009`, and Basic Parameter Mode at `0x101D` (1 = values in primary units).

**The first error was a setting.** At site A, Modbus currents were about 200 times too small: 0.251 A on channel 1. The CTs are 1000/5, and Basic Parameter Mode was 0, secondary, so Modbus reported the CT secondary current. The meter's display was unaffected, which is why nobody had noticed. It was set to primary on site.

**The next two were wires.** For each site, three hypotheses were tested: wired as labelled, current clamps of L1 and L3 swapped, voltage leads of L1 and L3 swapped. Under each one, the Acuvim's channels are re-mapped to the P1 phases they would then measure, including the 120° rotation a swapped lead adds, and compared:

| Site | Hypothesis | Worst current error | Mean voltage difference | Worst angle error |
| --- | --- | --- | --- | --- |
| A | as labelled | 42 % | 0.30 V | 127° |
| A | **current clamps L1/L3 swapped** | **4 %** | 0.30 V | **2°** |
| A | voltage leads L1/L3 swapped | 42 % | 0.30 V | 115° |
| B | as labelled | 11 % | 0.35 V | 122° |
| B | current clamps L1/L3 swapped | 11 % | 0.35 V | 118° |
| B | **voltage leads L1/L3 swapped** | 11 % | 0.24 V | **4°** |

Voltage magnitude cannot tell the phases apart; all three sit near 231 to 241 V. The angle can. A channel that pairs one phase's voltage with another phase's current sees that current 120° away. Across the two swapped channels, cos(φ − 120°) + cos(φ + 120°) = −cos φ, so on a roughly balanced site they cancel the one correct channel. That is why both totals were near zero.

![Per-phase angle difference between the CT meter and the P1 meter, before and after the wiring fixes at both sites](phase-angles.svg)
*Measured on site: site A before at 08:40 and after at 08:42 UTC on 2026-11-11, site B before on 2026-11-11 and after (60 s average) on 2026-11-13.*

At site A the clamps were swapped back between 08:40:38 and 08:42:03 UTC. The next reading had every phase within 5° of P1, currents within 1 %, and 69.7 kW against P1's 70.8 kW. At site B the voltage leads were fixed within two days: every phase within 0.2 V and a few degrees of P1.

Site B's 11 % current error in every row of the table was a separate problem.

## The 0.89 that was not a setting

After the voltage fix, site B's Acuvim still read 49.1 kW against P1's 54.9 kW. Comparing a 10 s telegram with 100 ms samples needs alignment first. Over an 11-minute capture (614 Acuvim samples, 66 telegrams), the correlation of total power was 0.971 with no lag and 0.993 with a 1 s shift between the two series, so the fit used that shift. Forced through the origin, the ratios were 0.899, 0.895 and 0.914 for the three phase currents. A 20-minute fit of total power gave Acuvim = 0.89 × P1 + 0.8 kW, with a correlation of 0.995.

That shape rules out most causes. The shortfall was the same on the night of 10 to 11 November (0.90), and it scales with load, so it is a gain, not an offset. It is the same on all three phases. A wrong CT ratio in the meter's settings gives factors like 0.5 or 2, never 0.89, and the settings read back as 500/5, primary mode. The cause had to be in the current path.

These clamps are Rogowski coils with an integrator that turns their signal into a 5 A current output for the meter. The integrator's outputs ran to the meter over thin network-cable pairs. Its datasheet allows a [burden of 1.8 VA per channel and at most 50 mΩ on the output](https://www.accuenergy.com/wp-content/uploads/rik-5a-rogowski-integrator-kit-datasheet.pdf), and another maker of the same kind of integrator says to mount it [as close to the meter as possible, "because the lead resistance increases the impedance"](https://res.cloudinary.com/fastron-electronics/image/upload/v1571621445/Magnelab/RCS-5A-Spec-Sheet-1.pdf), with 18 AWG wire or heavier. Thin network-cable pairs are far from that. The site team rewired L3 with thicker cable, and a 3-minute fit afterwards moved L3 from 0.914 to 1.045 × P1, with a correlation of 0.998. L2, still on the thin pair, stayed at 0.91.

1.045 is not exact either, and the datasheet says why. The integrator is specified at ±1 % of full scale. On its 500 A range that is ±5 A: at most ±5 % of the 98 to 146 A on L1 during the 11-minute capture, so 0.89 was well outside it, but about ±9 % of the 55 A flowing during the L3 test. At light load "within tolerance" is all this current path can promise.

## How installers usually check CT wiring

Wrong-phase and reversed clamps are common enough that meter and battery vendors build checks for them, and most of those checks compare a meter with itself. Accuenergy's AcuRev meters run a [wiring check](https://support.accuenergy.com/portal/en/kb/articles/acurev-1310-how-to-use-wiring-check) that flags a phase when "the difference in voltage and current phase angle is greater than 30°", and only with sufficient load. Tesla's Powerwall guide says a power factor near 0.5 on a three-phase site ["may be a sign of a CT being on a different phase than its voltage reference"](https://energylibrary.tesla.com/docs/Public/EnergyStorage/Powerwall/3/DeviceSetupGuide/en-us/GUID-3436468C-A253-49AE-94EE-A0287958EC8E.html).

A self-check like that assumes the load's own power factor is close to 1. It finds a lead that is 120° off, which both of our errors were, but it cannot see a gain error at all: site B's 0.89 had perfect angles. That took an independent reference. Tesla's field-test procedure for its own meter asks the installer to ["verify the on-screen values for the CT against the applicable meter (such as the utility meter)"](https://energylibrary.tesla.com/docs/Public/Solar/Inverter/InstallManual/en-us/GUID-454B0E99-BB5C-41C5-9A2B-3BFD32EAD38A.html) with at least 1 kW flowing. That is the check we ran, made repeatable: per phase, by angle as well as magnitude, with the two time series aligned before fitting.

## Switching one site to the real meter

Once site A's clamps were right, its Acuvim was a better meter than the fusion: live values instead of a P1 snapshot that changes every 10 s. On 2026-11-11 site A's proxy switched to serving the real Acuvim, read-only, and PR #508 made that a meter-source setting in the dashboard. The swap took the meter away for 0.84 s, and the controller kept writing through it. NovaCore's meter series went from 10 s steps to 45 unique values out of 45 samples.

The real meter is not a drop-in replacement for the virtual one, and the differences are the useful part:

- The real Acuvim answers unit 1 only; the virtual one answers any unit.
- It refuses `0x3000` with a quantity of 72 (exception 02) and takes 36.
- Its energy counters still carried garbage from the period the clamps were crossed.
- It answered the controller's exact read pattern 60 times out of 60, at 2.1 ms on average.

The meter rebooted on 2026-12-07, when the firmware of its communication module at site A was updated. Modbus was gone for 3 min 32 s while ping was gone for only 50 s, so a ping check would have under-reported the outage by a factor of four. After the reboot `l1` flagged missing phase data for 4 s before readings were normal. Updating that firmware is now a step in our commissioning checklist, done before go-live rather than on a site that is delivering reserves.

## The same idea on a serial bus

On RS-485, a pair with A and B swapped is silent with the polarity set to normal, and a correct pair is silent with it set to inverted. One serial-equipment vendor calls swapped lines ["by far the most common initial error"](https://www.advantech.com/resources/white-papers/2fde048f-f42c-439b-b0a9-485cd548f172), partly because chip makers' A and B labels run opposite to the standard's. The Modbus proxy's serial upstream now finds out which (#512). When nothing on a bus has answered for 30 s and at least three reads got no reply, the bus thread reopens the port with the other polarity, sends the last unanswered **read** once, and reopens it as configured. A write is never sent that way. If a unit answers, the mapping's status gets a `polarity_hint`, and the dashboard offers a button that opens the edit form with that polarity filled in. The proxy never changes the setting itself. On a gateway at a solar park, with two inverters on a swapped pair, the hint appeared 38 s after the mapping was set to normal. Some transceivers do this in hardware: TI's SN65HVD888 [corrects the bus polarity within 76 ms of bus idling](https://www.ti.com/product/SN65HVD888). It has to be designed in, and our boards have what they have.

## What transfers

- Check a CT meter against the utility meter per phase, by angle as well as magnitude. Voltage magnitudes cannot tell phases apart.
- Test named wiring hypotheses against the reference; the right one fits within a few degrees and the wrong ones by about 120°.
- A ratio that is not 1, 0.5 or 2 is not a setting. Align the time series, fit through the origin, and look at the current path.
- Serve "unknown" as an error the client must handle, never as 0, and keep the values a safety function depends on in requests of their own.
