# D6 Stimulus model specification

Status: Draft · Owner: · Last reviewed:

The contract between what an experiment asks for and what the display emits. Shaders, the
Vulkan parameter catalogue (D7) and the validation protocol (D10) all refer to this page.

## 1. Observer and coordinate systems
Viewing distance, eye position, degrees of visual angle, screen to world transforms, mono,
split-screen and stereo, HMD optics.

## 2. Display model
Resolution, physical size, pixel pitch, refresh rate, bit depth; where each value comes from
(queried or configured).

## 3. Luminance and colour pipeline
From requested value to photons: colour space, swapchain format, gamma or calibration table,
pseudo-gray or dithering, background handling. Formulas in LaTeX.

## 4. Stimulus definition
Shapes and optotypes, textures (flat, sine, checkerboard, G1–G3, image), envelopes, contrast,
phase, rotation. One formula per texture and envelope.

## 5. Spatial sampling
Antialiasing (MSAA), filtering, minimum stimulus size.

## 6. Timing model
Frame-based onset and duration, presentation mode, presentation timestamps, dropped-frame
detection, latency budget.

## 7. Known limits
What JOVP does not guarantee, per platform.
