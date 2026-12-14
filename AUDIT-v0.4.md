# NOVA-C EcoCore v0.4 — Independent Simulation Audit

**Audit date:** 2026-12-14  
**Audited artifact:** `index-v04.html`  
**Audited blob:** `1b0b70bcc8e7c4ce2cfc72686f8af17f3a074f7d`

## Scope and limits

This is a focused algorithmic review of the v0.4 source and a separate reference implementation of its task generator, machine model, metrics, and three scheduling policies. It is not a browser end-to-end test, a formal verification, a security audit, or a hardware benchmark. The reported values are synthetic model units only. No real energy, temperature, or execution-time savings are established.

## Reproducible test matrix

The reference implementation exercised 1,500 scenarios:
- Workloads: `uniform`, `mixed`, and `heavyFirst`.
- Configurations: (20 tasks, 2 servers, intensity 1), (120, 4, 5), (500, 16, 10), (20, 16, 1), and (500, 2, 10).
- Seeds: 1 through 100 for every workload/configuration combination.
- Weights: energy 0.5, time 0.8, thermal index 0.9.
- Each strategy received the same generated task list in each scenario.

All reported metrics were finite in this test matrix.

## Comparative results

Percentage of scenarios in which NOVA-C v0.4 produced a lower metric than the named baseline:

| Baseline | Energy | Virtual time | Thermal index |
|---|---:|---:|---:|
| Round Robin | 96.3% | 92.8% | 91.7% |
| Least Load | 32.5% | 26.4% | 81.6% |

Against Least Load, mean relative differences across the 1,500 scenarios were:
- Energy: 8.08% lower on average.
- Virtual time: 4.05% higher on average.
- Thermal index: 7.58% lower on average.

These are averages over a deliberately mixed test matrix, not calibrated physical measurements or a claim of general performance.

## Material issue found: workload concentration

A reproducible edge case shows that the current objective can over-favor keeping work on a single already-active server, because activation cost increases modeled energy while the global maximum-time and maximum-heat metrics may not change when a job is assigned to a non-bottleneck machine.

Example:
- Workload: mixed
- Tasks: 20
- Servers: 16
- Intensity: 1
- Seed: 63

| Strategy | Energy units | Virtual time | Thermal index | Active servers |
|---|---:|---:|---:|---:|
| Round Robin | 144.345 | 5.797 | 23.362 | 16 |
| Least Load | 144.312 | 5.297 | 23.236 | 16 |
| NOVA-C v0.4 | 30.519 | 15.270 | 26.756 | 1 |

In this case NOVA-C reduces modeled energy by leaving almost all servers idle, but its virtual completion time is approximately **188.3% higher than Least Load** and its thermal index is also higher. This is a genuine trade-off in the current model, not a rounding issue.

## Interpretation

1. The symmetric relative-delta formula is scale-normalized, but that alone does not make the combined objective balanced.
2. The current time and thermal metrics are global maxima. Their marginal change is often zero for assignments that do not alter the current maximum. This creates plateaus in the candidate score.
3. The activation overhead in the energy metric can then dominate candidate selection and encourage concentration.
4. The current weights do not guarantee that the resulting schedule respects an acceptable latency or thermal limit.
5. The benchmark UI correctly labels the values as synthetic, but its headline comparison should not be read as proof that NOVA-C is generally superior to Least Load.

## Recommended next engineering step

Do not promote v0.4 as a validated improvement or replace the default application page yet. Before changing the heuristic, define explicit performance constraints or a documented objective trade-off. Then compare candidate scoring designs against the same fixed scenario suite, including:
- a smooth load-balancing or completion-time penalty, rather than relying only on a global maximum;
- explicit limits for maximum completion time and thermal index;
- tests with many more servers than tasks, and with one or very few active servers;
- weight sweeps and worst-case regression reporting, not win-rate alone.

Any revised algorithm should be tested against Round Robin and Least Load on identical tasks and seeds. Publish the full scenario matrix and worst-case regressions alongside averages.

## Audit conclusion

**v0.4 is a functioning research prototype, but its scheduling objective has a material workload-concentration weakness.** The current evidence supports further algorithmic work, not a claim of robust superiority or real-world energy savings. The original `index.html` was not modified by this audit.
