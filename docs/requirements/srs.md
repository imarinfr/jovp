# D1 Requirements specification

Status: Draft · Owner: · Last reviewed:

## 1. Scope
What JOVP is responsible for, and what it is not (for example: test strategies such as ZEST
belong to OPI, not JOVP).

## 2. Definitions
Observer, display, eye, stimulus, frame, onset, duration, background, deg, cd/m².

## 3. Stimulus requirements
Each requirement is measurable and verified by a test (T) or a validation measurement (V).

| ID | Requirement | Acceptance criterion | Verified by | Priority |
| --- | --- | --- | --- | --- |
| REQ-LUM-001 | Rendered luminance follows the calibrated luminance table | Measured within ±X % of target from 0.1 to max cd/m² | V: D10 §3 | Must |
| REQ-LUM-002 | Luminance resolution | At least N distinguishable steps (bit depth, dithering or pseudo-gray) | V | Must |
| REQ-COL-001 | Output colour space is known and fixed | Swapchain format and colour space reported and logged | T | Must |
| REQ-GEO-001 | Size in degrees of visual angle | Measured size within ±X % at stated viewing distance | V | Must |
| REQ-TIM-001 | Onset is aligned to a display refresh and reported with its presentation timestamp | Photodiode onset within ±1 frame of reported time | V | Must |
| REQ-TIM-002 | Duration in frames | Exact number of frames, no dropped frame during a presentation | V, T | Must |
| REQ-TIM-003 | Dropped frames are detected and reported | Every drop logged | T | Must |

## 4. Functional requirements
Rendering items, text, models, textures; stereo and split-screen; input devices; OPI server.

## 5. Platform requirements
macOS, Windows, Linux, Android; minimum Vulkan version and required extensions.

## 6. Interface requirements
C API, Java API, OPI protocol version compatibility.

## 7. Non-functional requirements
Start-up time, memory, logging, licensing.

## 8. Traceability
Generated table: hazard (D16) → requirement → tests → validation reports. Requirements that
implement a risk control are marked with the HAZ ID.

## Change log
| Date | Change | By |
| --- | --- | --- |
