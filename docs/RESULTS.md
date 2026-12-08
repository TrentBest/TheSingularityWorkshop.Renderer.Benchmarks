# Results

## Temporal responsibility — implementation added, measurement pending

A dedicated `TemporalResponsibilityBenchmarks` class now compares a full-rate 63-tick evaluation window with cadence-aware cohort updates at populations of 1k, 10k, 100k, and 1M. It also includes a sampled mean-absolute-error workload comparing stale observer-relative values with a full-rate reference over the same 32 samples each tick. The experiment is documented in [TEMPORAL_RESPONSIBILITY.md](TEMPORAL_RESPONSIBILITY.md).

**No results are published for this experiment yet.** The implementation has been committed to the development branch, but a controlled BenchmarkDotNet run and output review are still required. The scheduling methods' 32-entity sample remains a benchmark sink; the new error workload reports an aggregate projection-space mean absolute error, not a perceptual fidelity guarantee. Performance and error measurements are both pending a controlled BenchmarkDotNet run and output review.

The successful first run was performed on the user's Windows 10 22H2 machine with an Intel Core i5-10400F, .NET host 8.0.31, using BenchmarkDotNet 0.16.0-preview.2 and Renderer 0.1.0-alpha.1. These values are machine-specific and are not a cross-platform performance claim.

## Renderer math baseline

| Method | Depth | Mean | Allocation |
|---|---:|---:|---:|
| ProjectHorizontal | 10 m | 6.308 ns | 0 B |
| ProjectHorizontal | 1 km | 6.228 ns | 0 B |
| ProjectHorizontal | 300 km | 6.310 ns | 0 B |
| LateralParallax | 10 m | 2.852 ns | 0 B |
| LateralParallax | 1 km | 2.851 ns | 0 B |
| LateralParallax | 300 km | 2.812 ns | 0 B |
| ViewAngle | 10 m | 20.371 ns | 0 B |
| ViewAngle | 1 km | 19.420 ns | 0 B |
| ViewAngle | 300 km | 14.240 ns | 0 B |
| SelectEventHorizon | 10 m | 35.264 ns | 64 B |
| SelectEventHorizon | 1 km | 35.404 ns | 64 B |
| SelectEventHorizon | 300 km | 38.400 ns | 64 B |

### Interpretation

The projection and parallax primitives are effectively constant-cost across the tested depth range. This supports the narrower mathematical premise that an object's distance changes the observable result without inherently increasing the cost of calculating that result.

Event Horizon selection is also tens of nanoseconds, but currently allocates 64 B per call. That allocation is an explicit optimization target and must remain visible in future comparisons.

This is **not** evidence that the complete Renderer is faster than a production renderer. It is calibration evidence for the next experiments: population scaling, scheduler responsibility, semantic work, and autonomous-world workloads.

## Validation run — 2026-10-04

A second math-only run was executed with BenchmarkDotNet 0.16.0-preview.2 on the same Windows 10 22H2 / Intel Core i5-10400F machine. The .NET host remained 8.0.31 and the Renderer artifact remained 0.1.0-alpha.1.

| Method | 10 m | 1 km | 300 km | Allocation |
|---|---:|---:|---:|---:|
| ProjectHorizontal | 6.244 ns | 6.225 ns | 6.387 ns | 0 B |
| LateralParallax | 2.810 ns | 2.828 ns | 2.821 ns | 0 B |
| ViewAngle | 20.395 ns | 19.409 ns | 14.388 ns | 0 B |
| SelectEventHorizon | 33.148 ns | 35.584 ns | 38.379 ns | 64 B |

This run was executed with an **attached debugger**, which BenchmarkDotNet explicitly warned about. It is therefore validation evidence, not the clean reference baseline. The result nevertheless reproduces the earlier shape closely: projection and parallax remain effectively constant-cost across depth, view-angle cost remains in the same small-nanosecond range, and Event Horizon selection remains a 64 B allocation hotspot.

The expanded population, cadence, FSM-scheduling, and compact autonomous-world workloads are now implemented in the harness. The next useful measurement is a controlled BenchmarkDotNet run of those workloads against the current Renderer `0.1.0-alpha.2` / .NET 10 package lane. The math is sufficiently calibrated that further effort should move toward the scaling question rather than repeatedly measuring the same primitives.

## What comes next

The benchmark suite now moves toward the falsifiable claim:

`Naive: N_world × C_full × f_full`

versus

`Observer-relative: C_selection + C_scheduling + Σ(N_i × C_i × f_i)`

The critical measurements are absolute work, scaling slope, allocation, and information preservation—not a flattering single ratio.

The repository now contains the expanded experimental harness; the current package lane still needs a controlled measurement run and artifact review.

Results will be added only after:

1. the benchmark implementation is reviewed for correctness;
2. the workload is defined;
3. measurements are repeated;
4. machine/runtime configuration is captured;
5. statistical output is preserved;
6. the result is compared against the stated hypothesis.

**Current status:** expanded harness implementation is present; current-lane measurement and artifact review are pending.
