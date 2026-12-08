## Temporal responsibility experiment

The new `TemporalResponsibilityBenchmarks` workload compares a 63-tick full-rate evaluation window against cadence-aware cohort updates at 1, 4, 16, and 64 ticks. Populations are 1k, 10k, 100k, and 1M. Both paths use the same projection/view-angle math and read the same fixed-size 32-entity sample after the window.

This isolates temporal evaluation responsibility from the cost of scanning every entity and now includes a sampled mean-absolute-error comparison against a full-rate reference. The error is in synthetic projection-space output; it is not a perceptual or world-space fidelity proof, and cadence-specific error reporting remains future work. See [Temporal Responsibility Experiment](TEMPORAL_RESPONSIBILITY.md) for scope and limitations.

## Implemented execution expansion

The executable suite now includes:

- population scaling through **10,000,000** logical entities;
- Renderer FSM cost for one machine versus updating the complete configured population;
- Event Horizon selection with **4, 16, 64, and 256** horizons;
- the existing 1M/10M/100M compact autonomous-world workload.

A provenance-backed [Run Renderer Benchmarks workflow](../.github/workflows/benchmark-run.yml) is staged on `development`. It accepts a BenchmarkDotNet filter, defaults to the math class to avoid accidentally starting the extreme workload, and retains raw reports with a provenance manifest. GitHub enables `workflow_dispatch` only when the workflow exists on the default branch, so it is not yet dispatchable; owner-approved promotion is required. Its existence does not mean a run has occurred; check the workflow run and artifact before recording results.

The benchmark launcher exposes the complete suite; BenchmarkDotNet filters can still be supplied explicitly for focused runs.

## Current measured baseline

The first successful math run establishes the following machine-specific baseline:

- projection: ~6.2–6.3 ns, 0 B;
- lateral parallax: ~2.8 ns, 0 B;
- view angle: ~14–20 ns, 0 B;
- Event Horizon selection: ~35–38 ns, 64 B.

These are historical measurements from Renderer `0.1.0-alpha.1` on a .NET 8.0.31 host. The current harness consumes Renderer `0.1.0-alpha.2` and targets .NET 10; no replacement math baseline or current population BenchmarkDotNet result is verified yet.

Depth from 10 m to 300 km did not materially increase the cost of the mathematical primitives. Event Horizon selection is the first identified allocation hotspot.

The expanded harness now includes synthetic population, cadence, FSM-scheduling, and compact autonomous-world workloads. Controlled BenchmarkDotNet measurements for the current Renderer `0.1.0-alpha.2` / .NET 10 package lane are still pending. The matrix treats **selection cost, scheduling cost, and representation work as separate charges** rather than assuming observer-relative work is free.

# Benchmark Matrix

| Layer | Benchmark | Variable | First values | Status | Question |
|---|---|---|---|---|---|
| Math | Projection | depth | 10m, 1km, 300km | Implemented | Is projection cheap enough to apply broadly? |
| Math | Parallax | depth | 10m → 300km | Implemented | Does observable motion fall as predicted? |
| Selection | Horizon | distance / horizon count | 10m, 300km; 4–256 horizons | Implemented | What does representation selection cost? |
| Semantic | Anchor lookup | anchors | 2 → 10,000 | Planned | How does semantic lookup scale? |
| Scheduler | Cohorts | population | 1k → 1M | Partial / synthetic | What does cadence-aware work cost? |
| Population | Naive | population | 1k → 10M | Implemented / synthetic | Full-rate baseline |
| Population | Observer-relative | population | 1k → 10M | Implemented / synthetic | Reduced computational responsibility |
| Transition | Promotion/demotion | crossings | low → high | Planned | What is horizon churn cost? |
| Memory | Population | population | 1k → 10M | Planned | What does resident state cost? |
| Agent simulation | Standing orders | population | 1k → 1M+ | Planned | Can autonomous behavior remain inexpensive outside the observer's high-detail responsibility? |
| Agent simulation | General orders | population | 1k → 1M+ | Planned | What is the cost of propagating shared intent without evaluating every agent at full rate? |
| Agent simulation | Sparse event-state evaluation | bounded events + logical population traversal | at most 128 evaluations; scans 1M–100M identities | Partial / synthetic | Can bounded event work remain cheap before indexed event routing exists? |
| Extreme population | Command-center window | logical population | 1M → 100M+ | Implemented / compact synthetic | How much world can remain observable from one bounded observer context? |
| Extreme population | Research demonstration | nearby cohort | 1k → 100k+ | Planned | Can a local high-detail experience coexist with a huge low-detail world? |

## Required comparison

`Naive: N × C_full × f_full`

versus

`Observer-relative: C_selection + C_scheduling + Σ N_i × C_i × f_i`

The observer-relative measurement must charge itself for selection and scheduling.

\n\n**Status meaning:** `Implemented` means an executable benchmark class currently covers the stated workload. `Partial / synthetic` means a bounded synthetic analogue exists but the domain behavior is not implemented. `Implemented / synthetic` is not a production subsystem result. `Planned` means no executable benchmark currently measures that row.\n\n# Later GPU matrix

When a backend exists:

- CPU selection time;
- CPU scheduling time;
- render-thread submission;
- draw/dispatch count;
- visible triangles/primitives;
- pixels/fragments;
- GPU frame time;
- GPU memory;
- streaming bandwidth;
- frame-time variance;
- latency.

These are separate measurements, not a single invented "performance score."


## Extreme-world workload

The benchmark suite must deliberately include workloads much larger than a conventional scene stress test.

A useful target is a command-center observer looking across a populated installation or battlefield. Millions of soldiers may exist in the world while only a fraction are close enough, visible enough, semantically important enough, or temporally active enough to require high-frequency work.

A second target is the same world viewed from inside a research building. The observer should be able to watch a nearby demonstration containing many autonomous agents while the rest of the world continues to exist at lower computational cadence.

These workloads are not intended to reduce soldiers to anonymous dots. The eventual agent model should preserve meaningful state such as identity, standing orders, general orders, local procedures and safety state, FSM state, movement, role, and observer-visible activity.

### Logical population versus instantiated population

For extreme populations, distinguish:

`N_logical` — entities that exist in the simulated world

from

`N_materialized` — entities that currently require instantiated computational state

and:

`N_observable` — entities whose consequences are relevant to the current observer.

This distinction is central to the experiment.

A 100-million-agent scenario should not automatically mean 100 million heavyweight managed objects. If compact procedural, cohort, semantic, or event-driven state can represent the population faithfully, that is part of what the benchmark measures.

## Required comparison

`Naive: N × C_full × f_full`

versus

`Observer-relative: C_selection + C_scheduling + Σ N_i × C_i × f_i`

The observer-relative measurement must charge itself for selection and scheduling.

## Information preservation

Extreme-world benchmarks must record more than elapsed time.

At minimum track logical, materialized, observable, semantically active, high-frequency, low-frequency, and event-driven populations, representation transitions, scheduling work, memory, and an explicit observable-information/error measure.
