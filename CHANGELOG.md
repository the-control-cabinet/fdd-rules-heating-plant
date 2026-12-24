# Changelog

## [0.11.0] - 2026-12-24 (batch 42)
- Fault log: F23 (true), a false top-up and a false inlet drift from a supply sag; 20 entries, 14 true. F23 verdict now from zone demands. README status.

## [0.10.0] - 2026-12-18 (batch 41)
- Fault log: F1 short-cycling (true, F23 cause now named in the push); F5 cold-point false positive from the drained boiler (fixed: readings < 0.3 bar ignored); inlet floor-trend false positive on a held-up mains night (fixed: live inlet must be within 0.5 bar of expected); F20 manifold probe fault during rewiring (true, expected). Log 17 entries, 13 true. README status 18 Dec.

## [0.9.0] - 2026-12-15 (batch 40)
- F24 and F25 live (14 Dec) with their thresholds from data; F23 cause traced to the TPI cycle; F26 assessed and not made a rule (13 min/day); data quality as a rule. Fault log: monitor catch (13 entries, 11 true); validation row F24-F25. README status.

## [0.8.0] - 2026-12-13 (batch 38)
- F23 phantom underfloor call (live 11 Dec, A051; package `plant_fdd_f23.yaml` in the plant monitoring repo); F24 mixing valve not mixing and F25 underfloor zone valve passing (planned, from the primary probe).
- Fault log: F23 11 Dec; F21 12 and 13 Dec (true). Validation row for F23. README status; About text (F1-F23).

## [0.7.1] - 2026-12-10 (batch 35)
- Fault log: F21 first live firings (9 Dec 16:26, 10 Dec 06:48), both true; root cause narrowed to the valve body by a head-off test; log 9 entries, 7 true.

## [0.7.0] - 2026-12-09 (batch 34)
- **Rules F21 (zone valve letting by) and F22 (single-zone manifold overshoot)**, both found by analysis before a rule existed; doc 01 origin note; **live** as HA package `plant_fdd_f21_f22.yaml` (heating repo), alarms A048/A049.
- **Fault log:** F22 (5 Dec) and F21 (9 Dec) added; F5 and F19 root causes updated (Hall share not heat-driven; right expansion relief valve lifting at ~3.6 bar). valve abbreviations replaced with full names. README status.
- README: dated "Where it stands (9 Dec 2026)" line added.

## [0.6.0] - 2026-12-02 (batch 23)
- **New doc 04 fault log** and `data/fdd-log.csv`: six entries back-filled from the plant records (F1 short cycling, F5 leak and a pump-start false positive, F19 right relief valve, F10 board drops, F20 disconnected-sensor false positive), each with verdict, root cause and action.
- README status table: fault log row.

## [0.5.1] - 2026-12-01 (batch 22)
- Status: F2, F15 and F16 live since the opto board was commissioned (17 Nov) and F5 live on the boiler gauge box; '(Design Stage)' removed from the title.

## [0.5.0] - 2026-11-11 (evening)
- First rules live as HA alerts (F1/F17, F7, F9, F10, F18, F19, F20), F2/F5/F15/F16 written and gated until their inputs are commissioned; doc 02 mapping and the heat-demand vs relay-demand lesson; F18/F19 wording; README status.

## [0.4.0] - 2026-11-11
- Rules F17-F20: low flow / no bypass, cylinder not warming while called (data-only F15), inlet overpressure on reheat, implausible sensor; November evidence for F1/F17 and an F18 candidate.

## [0.3.1] - 2026-11-03
- README expanded: status, why FDD, input-rule-action diagram, rule status table F1-F16, first F1 evidence and actions, validation method.

## [0.3.0] - 2026-11-02
- F1 short-cycling confirmed from filtered flow/return data (4-8 min cycles at low load); validation row and the two mechanisms to separate with RAMSES relay states; overrun observations noted against F13.

## [0.2.1] - 2026-10-31
- F5: heat-up pressure rise signature and the known leak baseline (fault history F1 ×2).

## [0.2.0] - 2026-10-29
- F15 cylinder relay calling with the stat not passing (stat set low or cut-out tripped) and F16 hot water disabled by the timer, both from the junction box survey.
- F13 tightened with the Ideal Logic+ System S30 bypass requirement and L1 lockout evidence; validation rows added.

## [0.1.0] - 2026-10-28 (design stage)
- Initial design: 01 Rule catalogue, 02 Implementation, 03 Validation. Includes: F11 simultaneous heating/cooling and F12 outdoor-sensor validation. Also F13 overrun with no flow path and F14 restricted radiator circuit.
