# 3Dviewer Work Queue

Scope: improve this repository only. Work sequentially in approximately 15-minute packages; do not begin the other portfolio repositories until this flagship repository has a stable, reproducible baseline.

## Current package

- [x] Audit the complete tracked repository, source, documentation, build metadata, and Git history.
- [x] Record evidence-based findings and priorities in [AUDIT.md](AUDIT.md).
- [x] Record environment verification and blocked build checks in [TEST_RESULTS.md](TEST_RESULTS.md).
- [x] Establish technical ownership/review and decision records.
- [x] Review the exact documentation-only audit diff and commit this package.

## Next packages

1. **Reproducible build:** Resolve the missing ImGui submodule mapping/source, select a build system supported by the project, and prove a clean build.
2. **Startup/resource correctness:** Initialize GL objects before dataset upload and define safe initialization failure cleanup.
3. **Numerical data contract:** Specify dimensions, physical X/Y pitch, Z scale/units, invalid points, TIFF tags/formats, and orientation.
4. **Headless processing baseline:** Separate data/processing from GUI and add deterministic tests for load semantics and degenerate inputs.
5. **Correct filtering:** Define physical-frequency controls, implement signed frequency coordinates, and validate against known synthetic surfaces and an independent reference.
6. **UI failure/performance behavior:** Preserve errors, handle constant data, and measure/avoid blocking filtering for larger maps.
7. **Additional analysis capabilities:** Add only after testable data and numerical foundations exist; prioritize least-squares form removal, profiles, and filters.
8. **Presentation readiness:** Validate licensing, docs, screenshots, test instructions, and benchmark methodology; create `project.done` only after all automated acceptance criteria pass.

## Deferred until evidence exists

- No claims of calibrated metrological accuracy, traceability, standards compliance, or actual-instrument validation.
- No benchmark numbers until reproducible measurements are recorded.
- No `project.done` until clean build, documented execution, critical algorithm tests, and other automated acceptance criteria pass.
- No commits are pushed without explicit approval.
