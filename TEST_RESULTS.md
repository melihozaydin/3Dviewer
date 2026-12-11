# Test and Build Results

## 2026-12-11 — Initial audit package

**Repository revision:** `d10afb495e2d17508cca9a966124fc9e5448dc5c`

**Environment:** Windows, PowerShell; repository at `D:\Work\Projects\3Dviewer`

| Check | Result | Evidence |
|---|---|---|
| Checkout cleanliness and revision | Pass | `git status --short --branch` reported `main...origin/main`; HEAD matched the public `main` revision. |
| Tracked repository inventory | Pass | `git ls-files` reported the source, README, Dockerfile, launcher, screenshot, `.gitignore`, and `imgui` gitlink. |
| ImGui submodule metadata | Fail | `git submodule status` reports `fatal: no submodule mapping found in .gitmodules for path 'imgui'`; `imgui` directory is empty and `.gitmodules` is not tracked. |
| Documented CMake configuration | Not run to configure | `cmake -S . -B <temp>` could not start because `cmake` is not installed/available. Static inventory also confirms there is no `CMakeLists.txt`. |
| Native compile | Not run | `g++` and `clang++` are unavailable in PATH. |
| Dockerfile build | Fail | `docker build --progress plain --tag 3dviewer-audit:d10afb4 .` installed the declared Ubuntu dependencies and reached compilation, then failed with `fatal error: imgui.h: No such file or directory` and missing `imgui/*.cpp` sources (exit code 1). No tagged image was produced. |
| Docker version | Client/server available | `docker version` returned client and server `29.4.0`. |
| Automated tests | Not available | No test files, test runner configuration, or CI workflow are tracked. |
| GUI execution | Not run | No build artifact or TIFF sample dataset is present in the tracked tree; GUI execution cannot be validated in this package. |

No application behavior is claimed as tested. The CMake outcome is an environment/tool-availability failure, not a measured compiler diagnostic. The missing submodule mapping and source are directly observed repository-state failures.
