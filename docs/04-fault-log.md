# 04 Fault log (true and false positives)

A running log of every time a rule fired, or should have, with the verdict and what was done. This is the evidence that the rules are worth keeping: a rule that only produces false positives gets fixed or retired; a fault found without a rule firing becomes a new rule. Data: [`data/fdd-log.csv`](../data/fdd-log.csv). Started 2 Dec 2026, back-filled from the plant monitoring records.

| Opened | Rule (alarm) | What fired | Verdict | Root cause | Action | Closed |
|---|---|---|---|---|---|---|
| 2 Nov | F1 | 4-8 min cycles at low load | ✅ True | Load below the boiler's 6.1 kW minimum; 48 s underfloor pulses; low pump flow | Pump minimum speed P1: one burn per radiator call; starts per degree-day 6.8 → 3.6-3.8 ([doc 16](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/16-boiler-states-short-cycling-and-v3.md), [doc 20](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/20-gas-use-vs-weather-and-condensing.md)) | 29 Nov |
| 12 Nov | F5 (A002) | Pressure falling 0.05-0.07 bar/day at a fixed water temperature | ✅ True | Leak on the underfloor side (isolation test, 30 Nov-2 Dec) | Hall loop test from 3 Dec; plumber to pressure-test and repair ([doc 04](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/04-pressure-and-leak-diagnosis.md)) | Open |
| 16 Nov | F5 (A034) | Cold minimum 0.99, then 0.0 bar | ❌ False | A pump start dips the pressure ~0.1 bar for ~14 min | Count the minimum only while the boiler is off | 18 Nov |
| 22 Nov | F19 (A003) | Right tundish wet, cylinder idle (8 events) | ✅ True | Right expansion relief valve seat passing at ~3.7-4.0 bar; hammer and condensation ruled out | Cartridge on the plumber's list ([doc 05](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/05-dhw-cylinders-expansion-and-tundish.md)) | Open |
| 22 Nov | F10 | Control-room board drops, ~2.3/h | ✅ True | Home Assistant freezing 10-11 s every ~10 min (Android TV integration) plus the board's message rate | Integration disabled; traffic-cut build, ~96 % fewer drops ([doc 19](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/19-control-room-esp-api-drops.md)) | 1 Dec |
| 1 Dec | F20 (A002) | Boiler pressure 0 bar for ~5 min | ❌ False (sensor) | Junction box disturbed; the low-pressure alert fired on a disconnected sensor | Low-pressure alert suppressed when the pin is < 0.2 V; reported as a sensor fault instead | 1 Dec |

## What the log says so far

- **Four true positives out of six.** Both false positives came from the measurement, not the plant (a pump transient, a disconnected sensor), and each was fixed in the rule, not by raising a threshold.
- **F20 (implausible sensor) earns its place by gating other rules:** a low-pressure alarm on a disconnected sensor is a sensor fault, not an empty system.
- **F5 found a real fault but can't locate it.** Location needed a physical test (circuit isolation), which is a diagnosis step, not a rule.

## How entries are added

Every alert in the daily digest that maps to a rule gets a line: the date, the rule and alarm ID from the [alarm register](https://github.com/the-control-cabinet/alarm-and-trend-strategy/blob/main/data/alarm-register.csv), the verdict once known, the root cause and the action. An entry closes when the fix is confirmed in the data.
