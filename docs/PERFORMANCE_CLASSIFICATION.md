# Performance Classification

**Assessment date:** 2026-12-08  
**Scope:** the benchmark domain currently implemented on `development`  
**Current package lane:** Renderer `0.1.0-alpha.2`, FSM_API `1.0.13`, .NET 10  
**Evidence status:** historical math microbenchmarks exist; no reviewed measurement artifact for the current package/runtime lane is recorded here.

## Executive classification

| Dimension | Classification | Confidence | Why |
|---|---|---:|---|
| Projection/parallax math | **Green — excellent primitive baseline** | Medium, historical lane only | Historical results are single- to tens-of-nanoseconds with zero allocation for the core projection operations |
| Event Horizon selection | **Amber — fast, allocation-sensitive** | Medium, historical lane only | Roughly 35–38 ns in the historical four-horizon test, but 64 B allocated per call |
| FSM scheduling | **Amber — overhead visible; optimization opportunity** | Low-to-medium | Existing FSM_API calibration grows from ~305 ns / 360 B at one group to ~15.7 µs / 18 KB at 50 groups; not a current Renderer end-to-end result |
| Population/cadence strategy | **Unrated — executable experiments, no current-lane timing evidence** | High on scope, none on speed | Synthetic workloads exist, but their BenchmarkDotNet reports have not yet been reviewed |
| 100M logical-world experiment | **Research capability — not a throughput claim** | High on stated limitations | It still traverses all logical identities to derive compact state; bounded high-frequency cohorts do not make traversal sublinear |
| Complete renderer/GPU performance | **Not yet classifiable** | High | Submission, GPU dispatch/frame time, streaming, and device-memory residency are not yet measured |

**Overall performance standing: promising low-level math; system-level performance unranked.**  
**Overall benchmark maturity: research-grade workload breadth with incomplete measurement evidence.**

This is deliberately not a single flattering letter grade. The implemented suite is broader than the measured evidence, and those two facts must remain visible.

## What the historical numbers support

The README records the following initial math run, using Renderer `0.1.0-alpha.1` on .NET 8.0.31:

| Method | Historical range across tested depths | Allocation |
|---|---:|---:|
| `ProjectHorizontal` | ~6.2–6.3 ns | 0 B |
| `LateralParallax` | ~2.8 ns | 0 B |
| `ViewAngle` | ~14.2–20.4 ns | 0 B |
| `SelectEventHorizon` | ~35.3–38.4 ns | 64 B |

The useful result is that the tested projection/parallax primitives did not become more expensive as depth changed across the tested 10 m–300 km inputs. That is evidence about the cost shape of those isolated operations, not about full-scene complexity or frame rate.

The historical FSM_API calibration is approximately 305.1 ns / 360 B for one processing group and 15,736.6 ns / 18,000 B for 50 groups. This is a useful warning that scheduling and allocation belong in the accounting. It is not a direct comparison between Renderer implementations or a claim about a production scheduler.

These values must not be relabeled as current Renderer `0.1.0-alpha.2` / .NET 10 measurements. The next step is to rerun the same workloads in the current published-package lane and retain the raw BenchmarkDotNet output and provenance manifest.

## Rough competitor context — not a ranking

There are public ECS benchmark reports that provide useful reference points, but their workloads are not equivalent to this Renderer suite.

For example, a published Tide/Bevy/Flecs/EnTT comparison reports a single-thread 1M-particle ECS tick at approximately 0.446 ms (Tide), 1.156 ms (Bevy), 1.667 ms (Flecs), and 1.884 ms (EnTT), on an AMD Ryzen 9 7900X / Windows 11 system. Its 1M wide-component workload with 95% frozen entities reports approximately 0.029 ms, 0.101 ms, 0.110 ms, and 0.132 ms respectively. The report explicitly scopes these numbers to selected CPU ECS workloads, not complete engine performance.

Those results are valuable because they demonstrate how much workload definition and inactive-entity handling affect ECS performance. They do **not** let us place Renderer above or below those projects: our historical figures are isolated math operations measured on a different machine/runtime/package lane, while their figures are full ECS tick workloads with different data layouts and system semantics.

Relevant public reference:
- Tide Engine benchmark report: https://tide-engine.dev/benchmarks
- Reproducible comparison repository and methodology: https://github.com/Tide-Engine/tide-benchmarks
- Flecs' own discussion of EnTT/Flecs trade-offs cautions that their architectures and APIs differ and recommends measuring the intended use case: https://www.flecs.dev/flecs/FAQ.html

**Current competitor classification: no defensible rank.** The correct label is *not yet comparable*. We should not convert nanoseconds per primitive into entities per second, frame rate, or a claim of superiority over Unity DOTS, Unreal Mass, Bevy, Flecs, or EnTT.

## A fair classification ladder

Use these labels as evidence accumulates:

1. **Primitive baseline:** isolated math and selection costs, with allocation reported.
2. **Scheduler baseline:** machine/cohort scheduling, dispatch overhead, and allocation.
3. **Population baseline:** equal-workload full-rate versus observer-relative evaluation, with scaling curves.
4. **Fidelity-qualified scaling:** population results paired with cadence-specific error budgets and correctness checks.
5. **Renderer pipeline:** representation construction, submission, draw/dispatch counts, GPU frame time, memory, streaming, and latency.
6. **Cross-engine comparison:** same hardware, same logical workload, equivalent correctness checks, disclosed compiler/runtime/build settings, repeated runs, and raw artifacts for every implementation.

A level is not passed by adding a benchmark class or documenting a proposed workload. It requires a completed run and reviewed artifacts.

## Next evidence gates

1. Rerun the historical math cases on Renderer `0.1.0-alpha.2` / .NET 10 and compare distributions, not just a single mean.
2. Run Event Horizon selection at 4/16/64/256 horizons; report latency and bytes allocated together.
3. Run FSM scheduling at all configured machine counts; identify whether cost is linear, allocation-bound, or dominated by fixed overhead.
4. Run the population and temporal-responsibility workloads; publish throughput/scaling curves and the temporal diagnostic JSON together.
5. Add cadence-specific error reporting and a declared use-case error budget before calling the result fidelity-preserving.
6. Only then build a matched CPU workload against Bevy ECS, Flecs, EnTT, and/or a relevant engine subsystem. A later renderer comparison must include a real rendering backend and GPU evidence.

## Bottom line

The low-level math has earned a **strong preliminary result**. Event Horizon selection and FSM scheduling have visible optimization questions. The observer-relative population thesis is **not yet performance-proven**, and complete rendering performance is **not yet measured**.

That is a credible and interesting position: we have a real hypothesis, executable experiments, and an honest path to falsifying or validating it. The next milestone is not a bigger claim; it is a clean current-lane run with reproducible artifacts.
