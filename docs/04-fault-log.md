# 04 Fault log (true and false positives)

A running log of every time a rule fired, or should have, with the verdict and what was done. This is the evidence that the rules are worth keeping: a rule that only produces false positives gets fixed or retired; a fault found without a rule firing becomes a new rule. Data: [`data/fdd-log.csv`](../data/fdd-log.csv). Started 2 Dec 2026, back-filled from the plant monitoring records.

| Opened | Rule (alarm) | What fired | Verdict | Root cause | Action | Closed |
|---|---|---|---|---|---|---|
| 2 Nov | F1 | 4-8 min cycles at low load | ✅ True | Load below the boiler's 6.1 kW minimum; 48 s underfloor pulses; low pump flow | Pump minimum speed P1: one burn per radiator call; starts per degree-day 6.8 → 3.6-3.8 ([doc 16](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/16-boiler-states-short-cycling-and-v3.md), [doc 20](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/20-gas-use-vs-weather-and-condensing.md)) | 29 Nov |
| 12 Nov | F5 (A002) | Pressure falling 0.05-0.07 bar/day at a fixed water temperature | ✅ True | Leak on the underfloor side (isolation test, 30 Nov-2 Dec); Hall loop open ~2× shut, not heat-driven (blocks and dose, 3-10 Dec; compare on a 1.2 bar basis) | Hall loop test from 3 Dec; sealed manifold test with a transducer next; plumber to pressure-test and repair ([doc 04](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/04-pressure-and-leak-diagnosis.md)) | Open |
| 16 Nov | F5 (A034) | Cold minimum 0.99, then 0.0 bar | ❌ False | A pump start dips the pressure ~0.1 bar for ~14 min | Count the minimum only while the boiler is off | 18 Nov |
| 22 Nov | F19 (A003) | Right tundish wet, cylinder idle (8 events) | ✅ True | Right expansion relief valve lifting at ~3.6 bar against its 6 bar rating (reheat-pressure data, 6 Dec); check valve holds; hammer and condensation ruled out | Cartridge on the plumber's list ([doc 05](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/05-dhw-cylinders-expansion-and-tundish.md)) | Open |
| 22 Nov | F10 | Control-room board drops, ~2.3/h | ✅ True | Home Assistant freezing 10-11 s every ~10 min (Android TV integration) plus the board's message rate | Integration disabled; traffic-cut build, ~96 % fewer drops ([doc 19](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/19-control-room-esp-api-drops.md)) | 1 Dec |
| 1 Dec | F20 (A002) | Boiler pressure 0 bar for ~5 min | ❌ False (sensor) | Junction box disturbed; the low-pressure alert fired on a disconnected sensor | Low-pressure alert suppressed when the pin is < 0.2 V; reported as a sensor fault instead | 1 Dec |
| 5 Dec | F22 (manifold too-hot alert) | Manifold flow 60-66 °C, 9-21 events a day | ✅ True | Single-zone flow through a thermostatic mixer with no bypass; Dining alone 54-153 min every morning via optimum start | Manifold bypass (plumber); single-zone starts on the decision list ([plant doc 10](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/10-understairs-ufh-and-circuits.md)) | open |
| 9 Dec | F21 (found by analysis; first live firing 16:26) | Left cylinder +0.4-1.8 K on 9 of 12 nights; live: +1.0 K/h during radiator heating | ✅ True | Left 2-port zone valve **body** passing (head-off test 10 Dec: +3.7 K in 1.5 h with the spindle at its closed stop) | Valve replacement (plumber), isolating valves, magnetite clean ([plant doc 05](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/05-dhw-cylinders-expansion-and-tundish.md)) | open |
| 10 Dec | F21 (live, 06:48) | Left +1.8 K 06:00-07:00 while the right cylinder reheated | ✅ True | Same fault | As above (one push a day by design) | open |
| 14 Dec | Data quality (monitor, first evening) | "ufh_primary_change_30min missing" | ✅ True (configuration) | F25 read an entity id Home Assistant never created (`_30min`; HA made `_30_min` from the sensor's name), so F25 could never fire | Fixed the same evening (fdd_f24_f25 v1.2); lesson: check entity ids against a listing, never write them from the name | 14 Dec |

## What the log says so far

- **Eleven true positives out of thirteen** (to 15 Dec). The new data-quality monitor's first catch was in the FDD itself: an F25 input that could never fire.
- **Ten true positives out of twelve** (to 13 Dec). F23 (phantom underfloor call) became a rule the day it was found in the data; F21 kept firing truthfully (12 and 13 Dec) and a history check showed the left valve had passed since at least 2 Dec, not since the head work.

- **Seven true positives out of nine.** F21's first two live firings were both true; the rule then guided a head-off test that located the fault in the valve body, not the head.
- **Six true positives out of eight** (to 9 Dec). Two of the true faults (F21, F22) were found by analysis before a rule existed, and became rules.
- **Four true positives out of the first six.** Both false positives came from the measurement, not the plant (a pump transient, a disconnected sensor), and each was fixed in the rule, not by raising a threshold.
- **F20 (implausible sensor) earns its place by gating other rules:** a low-pressure alarm on a disconnected sensor is a sensor fault, not an empty system.
- **F5 found a real fault but can't locate it.** Location needed a physical test (circuit isolation), which is a diagnosis step, not a rule.

## How entries are added

Every alert in the daily digest that maps to a rule gets a line: the date, the rule and alarm ID from the [alarm register](https://github.com/the-control-cabinet/alarm-and-trend-strategy/blob/main/data/alarm-register.csv), the verdict once known, the root cause and the action. An entry closes when the fix is confirmed in the data.
