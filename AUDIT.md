# 3Dviewer Repository Audit

**Status:** Initial static audit; no application code changed

**Revision reviewed:** `d10afb495e2d17508cca9a966124fc9e5448dc5c` (`main`)

**Review date:** 2026-12-11

**Build/test status:** Not built or executed. See [TEST_RESULTS.md](TEST_RESULTS.md).

## Scope and repository inventory

The checkout is clean and matches `origin/main` at the revision above. The tracked tree contains `.gitignore`, `Assets/Screenshot.png`, `Dockerfile`, `README.md`, `run.sh`, `scan_viewer.cpp`, and an `imgui` gitlink at `9c2876b9f8f3859951390f27186527393001fe20`. The ImGui working directory is empty. There is no `CLAUDE.md`, `.gitmodules`, `CMakeLists.txt`, license file, test suite, CI workflow, or additional application source.

The inspected history has eight project commits from 2025-03-01 to 2025-03-04. The 2025-03-01 commit message says “Filtering semiworks. Scaling issues still present.” The latest commit only says “fix readme.” No runtime or measurement evidence is recorded in that history.

The audit covers the complete tracked tree, source, README, Dockerfile, launcher, submodule metadata, and available history. The screenshot was not independently verified as produced by this revision. No calibrated instrument data or performance claim was validated.

## Findings

| Priority | Finding | Evidence and impact |
|---|---|---|
| **P1 — High** | **Startup uploads sample vertices before creating the VBO.** | `scan_viewer.cpp:435` calls `loadDefaultData()`, which binds and writes `vbo` at `scan_viewer.cpp:264-265`; `glGenBuffers()` is only called at `scan_viewer.cpp:438`. `vbo` is an uninitialized member (`scan_viewer.cpp:35`). This is undefined behavior in C++ and can produce an OpenGL error. Initialize GL handles and create the buffer before any dataset upload. |
| **P1 — High** | **FFT negative-frequency indexing underflows.** | `scan_viewer.cpp:314-315` computes `x - width` and `y - height` in unsigned arithmetic before converting to `float`. For upper-half bins, the result wraps to a large positive integer instead of a negative frequency. The radial mask is wrong and asymmetric; the documented Fourier filtering is not reliable. Use signed frequency indices and compare output against analytical signals. |
| **P1 — High** | **Filter cutoffs do not have a coherent physical meaning.** | The controls label cutoffs as micrometres and bind them to the raw height range (`scan_viewer.cpp:542-545` and `scan_viewer.cpp:577-578`). The filter assumes a fixed 10-unit image span and converts the height cutoff to frequency with `1e6` (`scan_viewer.cpp:297-307`). Algebraically the pixel-size terms cancel, leaving cutoff divided by `1e6`; this is not a calibrated lateral spatial-frequency selection. Explicit X/Y sampling pitch and cutoff units are prerequisites for trustworthy filtering. |
| **P1 — High** | **TIFF dimensions are multiplied without overflow checks.** | `width * height` is evaluated using 32-bit dimensions when sizing the image vectors (`scan_viewer.cpp:166-168`) and later used for indexing (`scan_viewer.cpp:197-198`). Large dimensions can wrap the allocation size while loops still use the full dimensions, leading to out-of-bounds writes. Validate dimensions and use checked `size_t` multiplication before allocation/indexing. |
| **P1 — High** | **The documented CMake build has no project configuration.** | README build instructions run `cmake ..` (`README.md`, “Building”), but the tracked tree has no `CMakeLists.txt`. In this environment CMake is also unavailable, so no configure/build was run. The Dockerfile is the only concrete compile recipe, and its clean-checkout build fails as described below. |
| **P1 — High** | **A clean clone cannot populate the ImGui gitlink from repository metadata.** | `imgui` is tracked as a gitlink, but `.gitmodules` is absent and `git submodule status` reports “no submodule mapping found in .gitmodules for path 'imgui'”. The Dockerfile copies and compiles that directory (`Dockerfile:16-25`), but its sources are missing in this checkout. A real `docker build` confirmed the failure: compilation reports missing `imgui.h` and missing `imgui/*.cpp` sources, then exits with code 1. |
| **P2 — Medium** | **Constant-valued TIFF data breaks histogram bin calculation.** | `scan_viewer.cpp:533-536` calculates bin width from `rawZMax - rawZMin`, then divides by it. A flat image has zero bin width; the resulting non-finite value is converted to an integer. Handle the degenerate range explicitly and test it. |
| **P2 — Medium** | **Invalid/non-finite measurement values have no validity representation.** | Float TIFF samples are copied directly into `rawZMap` (`scan_viewer.cpp:184-198`) and passed onward to extrema, histogram, shader, and FFT processing. There is no finite-value check or invalid-pixel mask. Define instrument/file-specific invalid-value policy before processing such data. |
| **P2 — Medium** | **TIFF sample values do not have a consistent physical scale.** | The loader supports 32-bit IEEE float, 16-bit unsigned, and 8-bit unsigned samples (`scan_viewer.cpp:184-190`). Float values are treated as raw micrometres in a comment; integer samples are remapped to `[-1, 1]`. X/Y coordinates are assigned a hard-coded 10-unit field of view (`scan_viewer.cpp:175-178`). There is no file/user calibration contract, so loaded values are not generally comparable as physical surface heights. |
| **P2 — Medium** | **A failed TIFF load is replaced by sample data and its error cleared.** | The UI calls `loadDefaultData()` after `loadTiffZMap()` fails (`scan_viewer.cpp:568-571`). The fallback clears `errorMessage` (`scan_viewer.cpp:277-281`), hiding the load failure and replacing the visible data. Preserve the existing dataset and show the error. |
| **P2 — Medium** | **Filtering blocks the GUI during slider editing.** | `applyFourierFilter()` runs whenever the cutoff widget reports editing (`scan_viewer.cpp:542-545`). It executes forward and inverse 2D FFTs and rebuilds the point buffer synchronously (`scan_viewer.cpp:284-359`). Large data sizes can stall interaction; no latency or memory measurements are available. |
| **P2 — Medium** | **Degenerate color ranges divide by zero in the vertex shader.** | The shader computes `(aPos.z - zMin) / (zMax - zMin)` without guarding equality (`scan_viewer.cpp:64`). Flat inputs can produce undefined/non-finite color coordinates. |
| **P2 — Medium** | **Documentation contains unsupported or placeholder setup and licensing information.** | README clone commands refer to `yourusername/3DScanViewer`, the contact address is `yourname@domain.com`, and it claims MIT licensing while no `LICENSE` file exists. Correct the instructions and establish the actual project and dependency license/attribution before publication. |
| **P2 — Medium** | **README usage describes a filter action that is not present in the UI.** | README usage says to adjust parameters and click “Apply Filter”; the UI has no such button and instead calls filtering during slider editing (`scan_viewer.cpp:542-545`). Update documentation to match behavior or change the UI as an intentional, tested behavior change. |
| **P2 — Medium** | **The startup/error paths do not provide reliable resource cleanup.** | GL and ImGui handles are raw members and constructor failures call `exit()` (`scan_viewer.cpp:386-429`), bypassing normal object destruction; partial backend initialization is not unwound. The normal destructor does release resources (`scan_viewer.cpp:455-460`), but failed initialization is not consistently owned. Prefer staged RAII after the baseline startup bug is corrected. |
| **P3 — Low** | **The application draws points, not a connected surface.** | Rendering uses `glDrawArrays(GL_POINTS, ...)` (`scan_viewer.cpp:620`). README accurately describes a point cloud, but the project is not yet a continuous surface renderer or analysis application. Treat the requested scientific surface visualization as future scoped work. |
| **P3 — Low** | **The requested surface-analysis algorithms are not implemented.** | Source contains no least-squares plane fit/removal, Gaussian filter, spectrum visualization, ripple separation, gradient/curvature analysis, defect segmentation/characterization, or profile extraction. These are roadmap items, not current features, and should not be implied in portfolio descriptions until implemented and tested. |
| **P3 — Low** | **Numerical processing is inseparable from the GUI and graphics context.** | TIFF loading, FFT processing, UI, and rendering are methods of one `ScanViewer` class in `scan_viewer.cpp`. The numerical path uploads OpenGL buffers directly, so it cannot be independently tested or reused without the GUI/context. Extract a headless processing/data layer when implementing verified algorithms. |
| **P3 — Low** | **No automated correctness, reproducibility, or performance evidence exists.** | The tracked tree has no tests, CI, benchmark harness, or recorded benchmark methodology. Claims about filtering, accuracy, execution time, and memory use therefore remain unverified. |

## Prioritized corrective actions

1. Establish a reproducible build and correct startup resource creation/ownership.
2. Define a typed, calibrated height-map contract, including X/Y pitch, Z units, TIFF formats, orientation, and invalid samples.
3. Implement a headless FFT/filter function with dimension-safe signed frequency coordinates and explicit physical-frequency semantics; verify against analytical signals and a trusted independent implementation.
4. Add deterministic tests for flat maps, NaNs/missing points, TIFF encodings, filter symmetry, and known sinusoidal inputs.
5. Preserve failed-load errors and prevent synchronous expensive work from freezing the UI.
6. Only then add surface rendering and the requested metrology analysis features.
7. Fix the clean-clone dependency and build instructions; verify licensing/attribution and remove placeholders.
8. Add performance measurements only after defining input sizes, hardware, warm-up, repetitions, timing boundaries, and memory-measurement method.

## Audit package record

- **Completed:** Inspected complete tracked tree, source, README, Docker/run instructions, submodule state, available Git history, and local build-tool availability; reproduced the missing-submodule metadata error, attempted the documented CMake configure command, and ran the Docker build through compilation.
- **Files modified:** Added `AUDIT.md`, `TODO.md`, `map.html`, `ENGINEERING_DECISIONS.md`, `OWNER_REVIEW.md`, `TEST_RESULTS.md`, and `BENCHMARKS.md`.
- **Tests/builds:** No application tests ran. Docker build failed during compilation because the ImGui headers and source files are absent; see `TEST_RESULTS.md`.
- **Known failures:** Startup VBO order and unsigned FFT frequency arithmetic are source-confirmed defects. Clean checkout has no ImGui source mapping. CMake/compiler toolchain is unavailable in the current Windows environment.
- **Lessons:** The existing project is a single-file point-cloud GUI with an incomplete FFT-filter path, not yet a calibrated scientific surface-analysis application.
- **Estimated remaining effort:** Build baseline and first correctness fixes require multiple focused work packages. Full project readiness and total effort cannot be estimated responsibly before a reproducible build and headless tests exist.
- **Next work package:** Establish a reproducible local build path and resolve the ImGui dependency without changing the existing application behavior prematurely.
