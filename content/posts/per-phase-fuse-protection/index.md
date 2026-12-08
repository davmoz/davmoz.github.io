---
title: "Per-Phase Fuse Protection for a Battery That Takes Orders"
date: 2026-12-08
draft: false
tags: ["energy", "batteries", "control-systems", "rust", "grid"]
summary: "A battery that follows an aggregator's setpoints shares the site's main fuse with a building it cannot see. How Blixt's control loop turns per-phase meter readings into a legal power range, why the range has to be built on the battery power the meter actually saw, and the one case where it overrides the request to save the fuse."
math: true
---

`l1`, the control loop in Sourceful's Blixt gateway, decides every 20 ms how hard each battery on a site may charge or discharge. The part with the least room for error is the one that keeps the battery from blowing the site's main fuse.

The battery takes its setpoint from someone who cannot see the site: an aggregator trading it on a grid market, an operator, or an SvK prequalification test. The building behind the same fuse draws whatever it draws. Only the gateway sees both, through the site meter, so the gateway has to hold the line.

In September, on a commercial battery site configured with a 63 A main fuse and the default 0.85 safety margin (a cap of 53.55 A per phase), the battery was discharging at about 82 kW while phase L1 read 75.2 A. `l1` logged a per-phase derate and went on writing a setpoint of −82 149 W. The check had found the problem and then held the battery exactly where it was.

## A fuse trips on current, per phase

The original design spec had a watts budget, with $m$ the safety margin:

$$P_{\text{fuse}} = I_{\text{fuse}} \cdot V_{\text{nom}} \cdot N \cdot m$$

For a 63 A three-phase service that is 63 × 230 × 3 × 0.85 = 36 949 W. (The spec's derate formula next to it also had its sign inverted: as written, a 50 kW charge request on a site importing 5 kW came out as a 32 kW discharge.) A colleague's log of spec bugs flagged both on the repository's first day, with three reasons the budget is wrong:

- **Voltage.** EN 50160 allows the supply voltage ±10 % for 95 % of 10-minute means over a week, and down to −15 % for the rest ([summary of the compliance test](https://www.productinfo.schneider-electric.com/pm8000/59834d6446e0fb0001420311/Technical%20note/BM_TechnicalNoteEN50160_0000153756.ditamap/$/C_PQ_EN50160SupplyVoltageVariations_0000153762)). At 207 V instead of 230 V, a watts budget overstates the current headroom by about 11 %.
- **Power factor.** A fuse sees RMS current, reactive part and harmonics included. A watts budget does not.
- **Imbalance.** A three-phase 63 A fuse is three 63 A fuses. With L1 at 50 A and L2 and L3 at 30 A, the site carries 110 A of the 160.65 A its three caps allow, which looks fine. L1 has 3.55 A left before its cap. For a balanced battery that is 2 449 W of charge, and at 207 V only 2 204 W.

So l1 works in amperes per phase, with each phase's measured current and voltage. The first version came in May (#24), with the repository's first CI. Until then the fuse math had no executed tests at all: l1 does not build on macOS, and the release build never compiles `#[cfg(test)]`.

## From a meter reading to a legal range

For each phase the site meter reports RMS current $I$, voltage $V$ and the phase's own active power $P_a$ (+ import). A balanced battery that changes its power by $\Delta P$ moves each phase's active current by $\Delta P / (N V)$. Everything else in the RMS reading, the reactive current and harmonics, stays:

$$I_{\text{rest}}^2 = I^2 - (P_a / V)^2$$

$$I_{\text{room}} = \sqrt{\max\left(0,\ I_{\max}^2 - I_{\text{rest}}^2\right)}$$

$$c = P_{\text{seen}} - N P_a$$

$$P_{\text{battery}} \in \left[ c - N V I_{\text{room}}, c + N V I_{\text{room}} \right]$$

$I_{\max}$ is the cap, the fuse rating times the margin; a rest current at or over the cap leaves no room. $c$ is the battery power at which this phase's active power would be zero, and $P_{\text{seen}}$ is the battery power the reading was taken with (#515, below). The battery's sign is + charge.

A worked example with the house drawing 50 A on L1 at 230 V and unity power factor, and the battery idle: $P_a$ = 11 500 W, $I_{\text{rest}}$ = 0, $I_{\text{room}}$ = 53.55 A, $c$ = −34 500 W. The range is −71 449 W to +2 449 W. A charge may go up to 2 449 W. A discharge may go to 71 kW before L1 hits the cap on the export side; a 30 kW discharge takes L1 down to 6.5 A.

The site allows what every phase allows, and always 0 W. The request is then held to that range by one function:

```rust
fn hold_to_range(req_w: i64, lo_w: i64, hi_w: i64) -> i64 {
    if req_w >= 0 {
        req_w.min(hi_w.max(0))
    } else {
        req_w.max(lo_w.min(0))
    }
}
```

A charge is bound by the upper end only, a discharge by the lower end only, and the result always lies between 0 and the request. l1 trims toward 0 and never reverses through it. If the building alone holds a phase over the cap, the range ends below 0 and l1 holds a charge request at 0 W:

![Illustrative two-panel chart: phase currents with the 63 A fuse and 53.55 A cap above; below, a 15 kW charge request, the upper end of the legal range, and the setpoint l1 writes, which follows the range down to 2 449 W and holds 0 W while the house alone is over the cap](phase-spike.svg)
*Illustrative, computed with l1's per-phase range formula: 230 V, unity power factor, a meter with no delay. L1's house load rises from 25 A to 50 A, briefly to 58 A, and back; L2 and L3 stay at 22 A.*

Two refinements keep the formula honest. A phase whose meter reports no power is held on $|I|$ alone: every change is assumed to add current, $P_{\text{seen}} \pm (I_{\max} - I) N V$, which holds for any direction and power factor. And a phase whose active current reads more than 200 mA plus 2 % above its RMS current is held the same way, on the larger of the two, because those two numbers cannot describe the same current.

## Three bugs that shaped the formula

**An illegal point was held, not left (#256).** The September case above. The old clamp read zero headroom as "allowed change = 0" and kept the result on the `p_now` side of the request, so a battery already past the cap stayed there. The allocator also skipped the fuse when the setpoint equalled the current power. Since September an illegal operating point retracts toward 0 until every phase is at or under the cap.

**The check could not tell which way a phase flowed (#484).** A colleague's closed-loop comparison found that l1 added the battery's change to every phase's current magnitude: right when the battery loads the phase, wrong when it unloads it:

1. A discharge that would relieve an importing phase was cut. With L1 importing 50 A, a 30 kW discharge was allowed 2 449 W, and in a closed loop it climbed one battery response at a time: 2.4, 7.3, 17.1 kW.
2. The same function computes the headroom we advertise to the aggregator. A site importing near its cap therefore offered almost no upward capacity in its peak hours. An 18-day simulation of a battery pool in the issue was short of sold reserve on 10 days, against none with a direction-aware check. That is one seed, so indicative only.
3. A discharge that held an overloaded phase down was taken back. House at 84 A a phase, a 20 kW discharge holding it at 55 A, just over the 53.55 A cap: l1 trimmed the discharge by the overshoot, which raised the import, and in five cycles the battery was at 0 W with the house's full 84 A on a 63 A fuse.

The fix is the formula above: the phase's own active power says which way it flows. On the lab gateway a discharge on importing phases was then delivered in one step, in 0.25 s instead of 4.7 s.

**The range moved with the battery (#515).** The lab test of the #484 fix found the next bug. The range was built on the battery's power *now* and a meter reading that is older. l1 reads a battery every 10 to 200 ms, the meter may be up to 2 s old, a meter averages over its own window, and an inverter reports its power after it changed. So each watt the battery moved toward the limit moved the limit with it, until the next reading showed the truth. On a 63 A site with the house at 50 A a phase, a meter read once a second and a 30 kW charge requested (2 449 W fits), the setpoint climbed 2 449, 5 753, … 16 468 W, dropped to 0, and repeated every 2 s. The highest phase reached about 70 A, and the phases were over the 63 A fuse about 17 % of the time.

A range is a statement about one meter reading, so it now uses the battery power that reading was taken with: $P_{\text{seen}} = P_{\text{now}} - P_{\text{unseen}}$. `meter_sight.rs` keeps the batteries' total power for the last 2 s, lowest and highest per 100 ms, in a fixed ring with no allocation. For each new reading it finds the candidate battery powers that explain it with the rest of the site unchanged. If none does, the rest of the site changed too, and `unseen` becomes a span; each end of the range takes the end of the span that gives the smaller range. With steady batteries `unseen` is zero and the math is the old one, to the watt.

In 300 simulated minutes of load steps and requests against meters with different delays, the setpoint was past the true limit for 14 s of 18 000 (worst 2.9 kW). Built on the power now, it was past for 200 s (worst 48 kW). On the lab, with a request held at the cap, the phase stayed within 0.74 A (1.4 %) of the cap while the house load was rising.

## Direction needs a meter wired right

Direction comes from the sign of each phase's power, so the range is only as right as the meter's wiring. A current transformer turned the wrong way, or crossed voltage leads, gives a sign that still fits the current. Miswiring is common: two of our battery sites had it, crossed current transformers on one and swapped voltage leads on the other, and both were found by comparing the meter with the utility's and corrected on site ([how](/posts/when-two-meters-disagree/)).

Inverter vendors depend on the same wiring in their own export control: SolaX notes that [a wrong CT direction can "break control behaviour"](https://www.solaxpower.com/blogs/export-limiting-after-firmware-updates-uk-solar-owners.html). Working on $|I|$ alone avoids the dependency, but it cannot let a relieving discharge through. We chose direction, check the signs at commissioning, and made the one component that acts against the request check its own effect.

## When 0 W is not enough: the fuse guard

"Never reverse" covers every move l1 makes on its own. It does nothing for a site whose building alone holds a phase over the fuse: at 0 W the phase is still over, and l1 would watch the fuse blow with a battery beside it that could take the load. A fixed cap is also the wrong model of a fuse. A fuse melts on heat, so time matters as much as current. IEC 60269 sets gates for gG fuses: a 25 A fuse must survive 52 A, about twice its rating, for at least 10 s, and a gG fuse must carry 1.25 times its rating without blowing for the conventional time of 1 to 4 hours, and blow at 1.6 times within it ([Mersen's IEC 60269 training material](https://www.mersen.com/sites/mersen_ca/files/2018-11/TM-104-Mersen-EduPack-IEC60269-gG-aM-Standard-Low-Voltage-Fuses.pdf)). Our internal notes said 1.3 times the rating "for some minutes blows it". The standard does not support that: between 1.25 and 1.6 times the rating a gG fuse may hold for an hour or more. The model below is deliberately more pessimistic than the fuse.

Since November (#517) l1 keeps a heat model of each phase's fuse, in units of "steady at the rating". It is the first-order thermal model with memory that protection relays use, standardized for thermal relays in [IEC 60255-149](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_iec60255-149%7Bed1.0%7Db.pdf) (Annex A):

$$\frac{d\theta}{dt} = \frac{(I / I_n)^2 - \theta}{\tau}$$

with $I_n$ the fuse rating and two time constants: 60 s for the risk of blowing (it "blows" at $\theta = 1.25^2$, the steady heat of the current a gG fuse must carry for an hour or more) and 600 s for sustained load. A real fuse at high multiples is closer to a pure energy limit ($I^2 t$) than to a first-order element, and a breaker with a magnetic trip opens faster still; the guard is not a substitute for selectivity at the site.

When a phase is over the cap and the fast model would blow within 60 s, or the slow model reaches 1, l1 commands the batteries it controls, against the request if needed, to the power that brings every phase 1 % under the cap (3 % while a fuse is hot):

| Phase current, after sitting at the cap of a 63 A fuse | The guard steps in after |
|---|---|
| 1.5 × rating (94.5 A) and above | at once |
| 1.3 × rating (81.9 A) | about 1 min |
| 1.25 × rating (78.8 A) | about 4 min |
| 1.1 × rating (69.3 A) | about 8.5 min |
| the rating (63 A) or under | never |

```mermaid
stateDiagram-v2
    [*] --> Watching
    Watching --> Protecting: over the cap, and would blow within 60 s or slow heat at 1
    Protecting --> Watching: held 30 s, then 15 s safe with 3 percent spare
    Protecting --> OutUntilUnder: phase answers the wrong way, or not in 20 s
    Protecting --> OutUntilRestart: a second wrong answer in a row
    OutUntilUnder --> Watching: every phase under the cap
```

Because the guard acts against the request, it checks the answer. Current has no sign, so it compares the phase's RMS current after the command with what the meter's per-phase power promised. With $I_0$ and $a_0$ the phase's RMS and active current before, and $\Delta$ the active current the command should take off:

$$I^2 = I_0^2 + \Delta^2 - 2 |a_0| \Delta \quad \text{(meter wired right)}$$

$$I^2 = I_0^2 + \Delta^2 + 2 |a_0| \Delta \quad \text{(phase wired the wrong way)}$$

Until the phase answers, the command stays at what the first reading asked for. A wrong-way phase therefore costs one push for about 3 s (in the loop test, 84 A becomes 116 A, then back), not a run to the battery's full power. The guard then lets go and logs `[fuse] PROTECTION STOPPED`.

On the lab gateway (a 63 A site, a meter read once a second, a 50 kW battery against our inverter simulator), the house load rose from 50 A to 84 A a phase, 1.33 times the fuse, over 150 s, held for 300 s and fell back. Without the guard, L1 sat at 84.0 A for the full 300 s and over the fuse for 391 s of 470. With it, the guard stepped in as the house reached 84 A, commanded −22 120 W and then −21 381 W, held the phases between 51.97 and 52.99 A, and let go after 432 s; the loop model had predicted 432.5 s. With no command at all, in manual or aggregator mode, l1 armed the inverter itself, ran the same discharge, and handed the battery back when the guard let go.

The guard has a price: the energy it discharges may be energy a market commitment counted on. A site that sells capacity should not sit where its building can overload the fuse.

## How others do it

Per-phase fuse protection is not unusual, but products differ in what they measure and what they do when the meter goes quiet:

| Product | Limit | On a lost meter |
|---|---|---|
| Tesla Powerwall site controller | [per phase ("Conductor limit") or on the sum of phases ("Site limit")](https://energylibrary.tesla.com/docs/Public/EnergyStorage/Powerwall/General/Compliance/PowerControlSystemFeatures/en-us/GUID-FBF13A19-2F79-496B-9E65-245EC489B286.html), "best effort" | "all controlled power production sources are curtailed" |
| SolaX phase protection (community integration) | [95 % of the main breaker per phase, import only](https://homeassistant-solax-modbus.readthedocs.io/en/latest/solax-phase-protection/), house load per phase estimated from the phase imbalance | not described |
| gridX home energy manager | [total or per phase; to stay under, it can also increase battery discharge](https://gridx.ai/blog/how-fuse-protection-helps-pv-installers-in-the-netherlands) | not described |
| EV chargers with load balancing | per phase from a meter | a preset safe current: Alfen's [TotalSafeCurrent](https://aceservice.alfen.com/en-US/knowledgebase/article/KA-01143), Teltonika's [failsafe current, 6 A by default, after a 30 s communication watchdog](https://wiki.teltonika-energy.com/view/Dynamic_Load_Balancing_EVC2) |
| l1 | per phase in amperes, both directions, 85 % of the fuse by default | charge 0, discharge at most ½ rating, the meter reported unreachable |

Two differences are worth stating plainly. Our default margin (85 %) is wider than the SolaX integration's 95 %, and it costs headroom we could otherwise offer. It is a site setting, and with ranges built on the power the meter saw the lab held the phase within 0.74 A of the cap, so a narrower margin is an option we have not taken. And on a lost meter Tesla curtails every source it controls, which is stricter than our half-rating discharge. gridX's "increase battery discharge" is the same exception as our fuse guard: a home energy manager that sits on the fuse uses the battery as one of its levers, not only as a load to trim.

## Advertise what you deliver; missing data is an alarm

The headroom l1 publishes for the aggregator used to be the watts formula with balanced phases, so on an unbalanced site l1 promised more than the fuse allowed and trimmed at delivery. Since #402 the headroom calls the control path's own allocation, `allocate_site_limits`. On the imbalance example above (L1 at 50 A, L2 and L3 at 30 A, 25.3 kW of import at 230 V and unity power factor), the watts formula advertised 11 649 W of charge headroom; the allocation advertises 2 449 W, which is what control delivers.

The same change made missing phase data an alarm instead of a silent fallback. A site meter that reads but does not report current and voltage on every phase the site has gets the stale-meter rule: charge 0, discharge at most half the rating, veto `phase_data_missing`, and a site alarm. Before, l1 quietly dropped to the watts budget. Why an unknown value must never become a number is its own post: [Null, never zero](/posts/null-never-zero/).

One alarm needed adjusting: once l1 held requests exactly at the cap, an inverter that rounded its setpoint up by a few watts put a phase at 53.551 A, and l1 warned about its own work. The cap warning now starts 2 % above the cap (#516).

The rules are pinned by a property test as well as by examples: 20 000 randomly drawn sites, and on none does the setpoint load a phase past the cap or past what it carries at 0 W, the setpoint always lies between 0 and the request, and the fuse is used up to the cap.

## What transfers

- A fuse is per phase and in amperes. Budget in measured current and voltage, not in nominal watts.
- A limit is a statement about one measurement. Build it on the actuator state that measurement saw, or the limit will move with the actuator.
- Trim toward zero by default. Make the one exception explicit, model it on the physics (heat, not a fixed cap), and have it check its own effect.
- Advertise exactly what control will deliver, using the same function for both.
