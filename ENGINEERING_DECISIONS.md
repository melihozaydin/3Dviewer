# Engineering Decisions

This log records decisions and evidence as the repository is improved. It does not claim that planned work has already been implemented.

## 2026-12-11 — Audit before feature expansion

- **Context:** The current repository is one C++ translation unit with GUI, TIFF input, FFT filtering, and rendering combined. The FFT frequency indexing and startup GL buffer order have correctness risks; no automated tests or reproducible clean build are present.
- **Decision:** Do not add requested surface-analysis features until build reproducibility and headless numerical validation are established.
- **Reasoning:** Extending an unverified processing path would increase the number of behaviors that cannot be tested independently. Preserve existing behavior except where evidence justifies a correction.
- **Trade-off:** Visible feature expansion is delayed in favor of correctness and reproducibility.
- **Review trigger:** Revisit after a clean build and deterministic test harness are available.

## Future substantial-module walkthroughs

For each implemented processing module, add a dated entry covering the problem, mathematical model, interface and ownership choices, resource lifecycle, trade-offs, failure modes, tests, and a credible alternative. At minimum, this will apply to TIFF/data modeling, plane fitting/form removal, FFT filtering, defect segmentation/characterization, and surface rendering if those modules are implemented.
