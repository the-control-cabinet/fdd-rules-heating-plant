# Fault Detection and Diagnostics (FDD) Rules for a Heating Plant
**Rule-based fault detection on data the plant already produces, as modern BMS analytics platforms do: short-cycling, firing without demand, low delta-T, pressure decay, sensor drift and disagreement, stuck zones and comfort complaints, each with explicit logic, persistence, a likely cause and a recommended action, feeding the alarm strategy.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-FDD%20analytics-blue)
![Status](https://img.shields.io/badge/Status-First%20rules%20live-yellowgreen)

> **The short version:**
> - **Inputs:** plant monitoring (flow/return, pressure, current-based boiler states, demands), RAMSES-II zones, water metering, later OpenTherm data.
> - **Rules:** each one has a condition, a persistence time, a severity, a probable cause and an action, so it isn't just an alarm, it's a diagnosis.
> - **Implementation:** HA template sensors or Node-RED (on the supervisory layer); results feed the alarm register at P3/P4.
> - **Validation:** each rule tested against historical data (true and false positives).
>
> **Where it stands (24 Dec 2026):** fault log 20 entries, 14 true; the F23 phantom verdict corrected (pump state replaced by zone demands, because the pump lags the burner on real calls); two new false positives, both from inputs rather than plant: a top-up inferred from a pressure rebound, and an inlet drift caused by a sagging 5 V supply. Both now have a cross-check or a fix planned.
>
> **Where it stands (15 Dec 2026):** F1-F25 written, most live as HA alerts; **F24 (mixing valve not mixing) and F25 (underfloor zone valve passing) live 14 Dec** from the primary probe; F23 phantom calls traced to the TPI cycle; F26 (zones asking at setpoint) sized at 13 min/day and not made a rule; a data-quality monitor checks the rules' inputs; fault log 13 entries, 11 true.

**Portfolio position:** Management level · analytics. Inputs from: [plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) · [Evohome/RAMSES](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration) · [water metering](https://github.com/the-control-cabinet/mains-water-metering-modbus-rtu). Outputs to: [alarm strategy](https://github.com/the-control-cabinet/alarm-and-trend-strategy)

---

## Status at a glance

| Item | Status |
|---|---|
| Rule catalogue F1-F22 (logic, persistence, cause, action) | ✅ Written ([doc 01](docs/01-rules.md)); F21 zone valve let-by and F22 single-zone overshoot added 9 Dec, both found by analysis first |
| Implementation approach (HA templates / Node-RED, alarm routing) | 📐 Designed ([doc 02](docs/02-implementation.md)) |
| **F1 short-cycling: confirmed on real data** (4-8 min cycles at low load) | ✅ Evidence recorded ([doc 03](docs/03-validation.md)) |
| F5 pressure-decay baseline (top-up about every two weeks) | ✅ Recorded |
| F13, F15, F16 from the junction box survey | ✅ Written; need opto inputs to run |
| **Rules running live as HA alerts** (F1/F17, F2, F5, F7, F9, F10, F15, F16, F18, F19, F20; the opto gates came off when the board was commissioned on 17 Nov) | ✅ Live 11 Nov, opto rules from 17 Nov ([doc 02](docs/02-implementation.md#live-alerts-11-nov-2026)) |
| **Fault log** (true and false positives, root cause, action) | ✅ Started 2 Dec; 20 entries to 24 Dec, 14 true; every false positive fixed in the rule, not by a threshold ([doc 04](docs/04-fault-log.md)) |

## Why FDD, not just alarms

An alarm says *something is wrong*; a fault-detection rule says *what is probably wrong and what to do*. Each rule here has a condition, a persistence time (so transients don't trigger it), a probable cause and an action, the way commercial FDD tools work. They're written against real plant: a system boiler, two unvented cylinders, five zone valves, two Evohome controllers and a monitoring layer that is being built point by point.

## Inputs → rules → actions

```mermaid
flowchart LR
    PM["Plant monitoring<br/>flow / return · pressure ·<br/>boiler current · opto demands"] --> R["FDD rules<br/>F1-F16"]
    RA["RAMSES-II<br/>zone temps · relay states"] --> R
    WM["Water metering"] --> R
    OT["OpenTherm (later)"] -.-> R
    R --> AR["Alarm register<br/>P3 / P4"]
    R --> DG["Diagnosis + action<br/>on the dashboard"]
```

## The rules at a glance

| # | Fault | Needs | Status |
|---|---|---|---|
| F1 | Short-cycling | Flow/return (or current) + demand | **Evidence on real data** |
| F2 | Firing without demand | Current + opto demand | Waits for clamp + opto |
| F3 | Low ΔT | Flow/return + firing | Inputs live |
| F4 | High return (not condensing) | Return temperature | Inputs live; returns > 55 °C seen late in long runs |
| F5 | Pressure decay | Pressure | Baseline recorded |
| F6 | Sensor disagreement | NTC + OpenTherm | Waits for OpenTherm |
| F7 | Stuck zone | RAMSES-II | **Live alert** (2 h at ≥ 95% demand, > 1 °C short) |
| F8 | Comfort complaint | RAMSES-II | Inputs live |
| F9 | DHW priority overrun | RAMSES-II | **Live alert** (90 min, on heat demand) |
| F10 | Stale sensor | Any | **Live** for the control-room board (offline 5 min) |
| F11 | Simultaneous heating and cooling | RAMSES-II + aircon | Inputs live |
| F12 | Outdoor sensor disagreement | Weather station + online | Inputs live |
| F13 | Overrun with no flow path (no bypass) | Flow temp + switched live | Bypass required regardless |
| F14 | Restricted radiator circuit | ΔT + zones | Inputs live |
| F15 | Cylinder relay calling, stat not passing | Opto + RAMSES-II | ✅ Live (opto commissioned 17 Nov) |
| F16 | Hot water disabled by the timer | Opto + RAMSES-II | ✅ Live (opto commissioned 17 Nov) |
| F17-F20 | Low flow, cylinder not warming, inlet overpressure, implausible sensor | Plant monitoring | **Live alerts** (F18 on heat demand) |
| F24-F25 | Mixing valve not mixing, underfloor zone valve passing | Plant monitoring (primary probe) | **Live 14 Dec** ([`fdd_f24_f25.yaml`](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/config/homeassistant/packages/fdd_f24_f25.yaml)); F26 (zones asking at setpoint) sized, not a rule |
| F21-F22 | Zone valve letting by, single-zone manifold overshoot | Plant monitoring + RAMSES zone demand | **Live 9 Dec** ([`plant_fdd_f21_f22.yaml`](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/config/homeassistant/packages/plant_fdd_f21_f22.yaml); alarms A048, A049) |

Full logic, persistence, causes and actions: [doc 01](docs/01-rules.md).

## First real evidence: F1 short-cycling

With filtered flow and return temperatures, the cycles are unmistakable: at **low heating load** (early morning and the start of the evening period) the boiler fires every **4-8 minutes**, above the rule's threshold of 6 firings an hour. When more zones call later in the evening, burns lengthen and the flow holds at 65-72 °C. The likely cause is load below the boiler's minimum output; RAMSES-II relay states will separate the boiler cycling on its own thermostat from several relays switching it in turn ([validation](docs/03-validation.md)).

**Actions under consideration:** lower the boiler's flow temperature (fewer cycles at low load, more condensing), then weather compensation and anti-cycling in the [OpenTherm design](https://github.com/the-control-cabinet/opentherm-boiler-control-esphome) (clauses 3.3 and 3.6 of the [sequence of operation](https://github.com/the-control-cabinet/heating-sequence-of-operation)).

## Rules running live (11 Nov 2026)

The first rules run as Home Assistant automations in the plant monitoring [alerts package](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/15-alerts.md): F1/F17 (> 6 starts an hour), F7 (zone at full demand but > 1 °C short for 2 h), F9 (a reheat over 90 min), F10 (board offline), F18 (hot water calling, boiler not firing), F19 (inlet > 4.5 bar) and F20 (implausible probe or pin). F2, F5, F15 and F16 are written but **gated** until their inputs are commissioned, so they can't raise false alarms.

**First lessons:** choose the input that really means "calling" (for the RAMSES hot water zones, `heat_demand`, not `relay_demand`, which gave false alerts); and check an alert against a sensor that reflects the condition, not one that lags (an outlet NTC at rest).

## How rules are validated

Each rule is run against history and scored on **true and false positives** before it's allowed to raise an alarm ([data/rule-validation.csv](data/rule-validation.csv)). A rule that can't be validated yet stays in "observed" status.

## Documents

| Doc | Contents |
|---|---|
| [01 Rule catalogue](docs/01-rules.md) | Logic, persistence, cause, action |
| [02 Implementation](docs/02-implementation.md) | Where rules run; outputs; severity |
| [03 Validation](docs/03-validation.md) | Testing rules against history |
| [04 Fault log](docs/04-fault-log.md) | Every firing: verdict, root cause, action |

## Roadmap
- [x] First rules live as HA alerts: F1/F17, F7, F9, F10, F18, F19, F20 (11 Nov) ([doc 02](docs/02-implementation.md#live-alerts-11-nov-2026))
- [x] F2, F15, F16 live since the opto board was commissioned (17 Nov); F5 live on the boiler gauge box
- [ ] F3/F4 as alerts (inputs live)
- [ ] F13 validated against the boiler fault history and overrun data
- [ ] Validation against history
- [ ] FDD summary dashboard

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| FDD | Rule catalogue with cause and action |
| Data analysis | Persistence, thresholds, validation against history |
| Integration with alarms | Severity-mapped outputs; rules running live with commissioning gates |
| Plant knowledge | Rules reflect boiler, hydronic and zone behaviour |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*
