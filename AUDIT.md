# Initial Audit

This is a small interactive C++ demo, not a calibrated metrology application. The original source is a single file and has not been reorganized into a larger framework.

## Issues worth fixing

- Startup uploaded sample data before creating its OpenGL vertex buffer. Fixed in this cleanup.
- The ImGui submodule was missing its URL, so a fresh clone could not build. The URL is now recorded in `.gitmodules`.
- The README described a nonexistent CMake build and included placeholder repository/contact details. Replaced with direct build instructions.
- The Fourier filter's frequency indexing and physical units remain unverified. Treat it as experimental; do not use it for measurement or claim calibrated spatial-frequency behavior.

No CI, benchmark suite, scientific-analysis modules, or extra project-tracking documents are needed for this demo.
