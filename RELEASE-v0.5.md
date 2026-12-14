# NOVA-C EcoCore v0.5 — Experimental Release Candidate

**Status:** Experimental release candidate  
**Scope:** Standalone prototype page; the repository's default `index.html` is unchanged.

## Open the prototype

- **Live page:** https://coobra6978-svg.github.io/NOVA-C-EcoCore./index-v05.html
- **Source file:** [index-v05.html](https://github.com/coobra6978-svg/NOVA-C-EcoCore./blob/main/index-v05.html)
- **Validation report:** [VALIDATION-v0.5.md](https://github.com/coobra6978-svg/NOVA-C-EcoCore./blob/main/VALIDATION-v0.5.md)

If the live page is unavailable, download `index-v05.html` from the source link and open it in a modern browser with JavaScript enabled. The prototype is a standalone HTML file and does not require installing a package.

## What is included

The page lets a user configure a synthetic workload, including task count, server count, intensity, random seed, and objective weights. It can run a simulation and benchmark, compare Round Robin, Least Load, and NOVA-C, and export results as CSV or JSON.

## What changed in v0.5

Version 0.5 adds a scheduling guardrail intended to reduce pathological concentration of tasks on a single server. It first screens candidate servers using estimated completion times, then evaluates the remaining candidates using the weighted relative changes and a load-balancing term.

The candidate-screening margin is a local scheduling rule. It is **not** a guarantee that final execution time, heat, or any other metric will remain within a fixed percentage of a baseline.

## Validation summary

The corrected paired simulation suite covered 2,100 scenarios across three workload patterns, seven configurations, and 100 seeds per workload/configuration pair. All strategies received the same generated task lists within each paired scenario. Additional weight-range stress tests were also run.

In the corrected suite, v0.5 substantially reduced the frequency and severity of large virtual-time regressions observed in the v0.4 edge case involving excessive task concentration. The detailed methodology, aggregate results, edge-case comparison, and limitations are documented in [VALIDATION-v0.5.md](https://github.com/coobra6978-svg/NOVA-C-EcoCore./blob/main/VALIDATION-v0.5.md).

These are results from the prototype's synthetic simulation model, not measurements from physical servers.

## Important limitations

- Energy, virtual time, and thermal values are synthetic model outputs; they are not calibrated measurements of real energy use, elapsed execution time, or hardware temperature.
- No physical hardware benchmark has been performed.
- JavaScript, interface initialization, controls, language switching, and CSV/JSON export were checked in a simulated DOM test environment.
- A full visual and interaction review in real browsers and on physical mobile devices has not yet been completed.
- Results do not establish general performance superiority, production readiness, or commercial suitability.

## Recommended use

Use v0.5 for controlled demonstrations, code review, and further experimentation. When comparing policies, keep the workload, configuration, seed, and weights identical. Treat every reported metric as an internal simulation indicator unless and until the model is calibrated and independently tested against real hardware.

## Release integrity

This release candidate is published as the separate file `index-v05.html`. It does not replace `index.html` or overwrite the earlier `index-v04.html`.