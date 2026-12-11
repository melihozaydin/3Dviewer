# Benchmarks

## Current status

No runtime, numerical-accuracy, defect-detection, memory, or scaling benchmarks have been run. There are no benchmark claims in this record. The current repository has no headless processing library or benchmark harness, and the available environment lacks a C++ compiler.

## Method to use when processing is testable

Record each result with:

- Git revision and compiler/version/build mode.
- Operating system, CPU model/core count, memory, and relevant library versions.
- Deterministic input-generation parameters, dimensions, valid-pixel fraction, and random seed.
- Warm-up count, measured repetitions, timing boundary, and summary statistic.
- Peak-memory measurement method and whether memory includes temporary FFT buffers.
- Algorithm output/error alongside time; no timing result is meaningful without correctness evidence.

Use synthetic inputs with analytic ground truth for numerical-error and detection metrics. Label these results as synthetic validation; do not describe them as actual-instrument accuracy or measurement traceability.

## Planned scaling cases

When a headless algorithm and reference tests exist, measure square and non-square maps at multiple sizes, including at least 256x256, 1024x1024, and 2048x2048 where available memory permits. Record filter parameters and invalid-point handling for every case. Do not publish results until the method and hardware are recorded.
