# NOVA-C EcoCore v0.5 — Validation Report

**Status:** Experimental prototype; not a validated production scheduler.  
**Scope:** Synthetic simulator only. No physical energy, temperature, or wall-clock measurements were collected.

## 1. Change from v0.4

The v0.4 candidate score used only weighted symmetric relative changes in energy, virtual completion time, and thermal index. Since the latter two are global maximum metrics, their marginal changes can be zero for many placements. In some cases, activation overhead then dominated the decision and the scheduler concentrated all tasks on one machine.

v0.5 adds two placement controls:

1. **Projected-finish band.** For each candidate machine, calculate `finish_i = (load_i + task.work) / speed_i`. Keep candidates whose projected finish is no more than the best candidate plus `max(0.15 × task.work / fastestSpeed, 0.15 × bestFinish)`.
2. **Load-balance term.** Add the normalized marginal change in the sum of squared projected machine completion loads, `sum((load_i / speed_i)^2)`, to the weighted symmetric relative energy/time/thermal score. The balance term has fixed weight 1.0.

This is a local placement guardrail. It is **not** a guarantee that final job completion time or thermal index will remain within a fixed percentage of a baseline.

## 2. Paired benchmark design

- 2,100 paired scenarios.
- Workloads: `uniform`, `mixed`, and `heavyFirst`.
- Seven task/server/intensity configurations: (20,1,1), (20,2,1), (120,4,5), (500,16,10), (20,16,1), (500,2,10), and (100,8,3).
- Seeds 1–100 for every workload/configuration pair.
- Each strategy received the same generated task list and machine configuration within each scenario.
- Compared Round Robin, Least Load, v0.4, and v0.5.
- Default weights: energy 0.5, time 0.8, thermal 0.9.

All values below are averages of synthetic model outputs, not real-world units.

## 3. Mean results across 2,100 scenarios

| Strategy | Energy units | Virtual time | Thermal index | Active machines |
|---|---:|---:|---:|---:|
| Round Robin | 104,268.808 | 893.553 | 19,607.124 | 7.000 |
| Least Load | 102,657.377 | 772.740 | 19,287.628 | 7.000 |
| NOVA-C v0.4 | 102,953.445 | 819.548 | 17,541.277 | 5.871 |
| NOVA-C v0.5 | 102,918.572 | 812.696 | 17,561.271 | 6.901 |

Relative to Least Load, v0.5 averaged approximately:
- **0.25% higher** modeled energy.
- **5.17% higher** virtual completion time.
- **8.95% lower** thermal index.

Relative to v0.4, v0.5 averaged approximately:
- **0.03% lower** modeled energy.
- **0.84% lower** virtual time.
- **0.11% higher** thermal index.

The means do not establish universal superiority. The principal improvement is a reduction in severe time regressions while retaining a lower average thermal index than Least Load.

## 4. Regression checks against Least Load

A regression is counted when the NOVA-C result is more than 10% worse than Least Load for the same scenario.

| Version | Time regressions | Thermal regressions |
|---|---:|---:|
| v0.4 | 396 / 2,100 | 13 / 2,100 |
| v0.5 | 20 / 2,100 | 2 / 2,100 |

Worst observed relative regression:
- Virtual time: v0.4 **188.3%**; v0.5 **24.0%**.
- Thermal index: v0.4 **15.1%**; v0.5 **15.2%**.

v0.5 substantially reduces the frequency and severity of time regressions in this test set, but does not eliminate them. Worst-case thermal regression is not improved.

## 5. Previously identified concentration edge case

Workload `mixed`, 20 tasks, 16 machines, intensity 1, seed 63:

| Strategy | Energy | Virtual time | Thermal index | Active machines |
|---|---:|---:|---:|---:|
| Round Robin | 144.345 | 5.797 | 23.362 | 16 |
| Least Load | 144.312 | 5.297 | 23.236 | 16 |
| NOVA-C v0.4 | 30.519 | 15.270 | 26.756 | 1 |
| NOVA-C v0.5 | 144.518 | 4.360 | 23.037 | 16 |

v0.5 avoids the single-machine concentration in this case. Compared with Least Load, it uses approximately 0.14% more modeled energy, while reducing virtual time by approximately 17.7% and thermal index by approximately 0.86%.

## 6. Boundary and weight-range checks

- One-machine configurations behaved consistently across all strategies; no division-by-zero or non-finite result was observed.
- Configurations with more machines than tasks were included in the paired benchmark set.
- An additional 1,500 scenarios tested five weight presets: all weights at 0.1, all at 2.0, and each individual metric weight emphasized in turn. All reported metrics were finite.
- These weight-range checks are stability checks, not proof that every weight combination is optimal.

## 7. Limitations and next work

- Machine speeds, efficiency, activation overhead, congestion, and thermal response are synthetic assumptions.
- No hardware telemetry, real energy measurements, real temperatures, or external workload traces were used.
- The 15% projected-finish band is local to each placement decision; it does not guarantee a final global bound.
- The current model does not represent task dependencies, migration, network costs, failures, or time-varying machine speeds.
- The browser interface has not been manually exercised in a real browser as part of this validation.
- Do not claim real energy savings, commercial readiness, or universal performance superiority.

**Conclusion:** v0.5 is a defensible experimental successor for further testing because it addresses the identified single-machine concentration failure and materially reduces time-regression frequency in paired synthetic tests. It should remain a separate experimental page; v0.4 and the repository's main `index.html` are unchanged.
