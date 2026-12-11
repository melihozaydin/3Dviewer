# Owner Technical Review

This list distinguishes automated engineering work from the repository owner's ability to explain and independently change the implementation. Completing automated tests does not complete this review.

## Review before professional presentation

### Build, C++, and resource lifecycle

- Why must OpenGL buffers be generated before a dataset loader uploads to them?
- Which resources are owned by the application, GLFW, ImGui, libtiff, and FFTW? How are partial initialization failures unwound?
- Exercise: add a small RAII owner for one acquired resource and test cleanup on both success and failure.

### TIFF and measurement data

- Which TIFF tags and sample encodings are supported, and what defaults are assumed?
- How are scanline bytes interpreted safely, including orientation, planar layout, and numeric scale?
- What invalid-value policy is appropriate for the intended instrument/export format?
- Exercise: independently generate a tiny TIFF with known values and explain each conversion to physical coordinates.

### DFT and filtering

- What is the DFT frequency-bin ordering, including negative frequencies, Nyquist bins, and odd-sized images?
- Why must the mask preserve conjugate symmetry for real-valued inverse output?
- How do lateral sampling pitch, cycles per unit, and wavelength relate? Which unit is used by each UI control?
- Exercise: calculate by hand which bins pass for a known sinusoid, then verify the program output and an independent NumPy result.

### Surface processing and metrology

- What assumptions make least-squares plane removal valid, and how does missing data affect the fit?
- How should Gaussian-filter scale be related to physical sampling and boundary conditions?
- What evidence distinguishes synthetic algorithm checks from calibrated instrument qualification?
- Exercise: implement one analytic tilted-plane or sinusoid test independently and compare residuals.

### Verification and performance

- What are the dataset, noise, and boundary assumptions in each test?
- What hardware, build mode, repetitions, and memory metric are needed for a reproducible benchmark?
- Exercise: independently reproduce one documented numerical result and one benchmark measurement.

## Personal sign-off

- [ ] I can explain every retained processing algorithm and its assumptions.
- [ ] I can reproduce the build and tests from the written instructions.
- [ ] I can diagnose a failed TIFF load and a failed filter result.
- [ ] I can distinguish synthetic validation from actual calibrated measurement evidence.
- [ ] I have reviewed licensing and third-party attribution.
