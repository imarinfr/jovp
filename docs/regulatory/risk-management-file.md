# D16 Risk management file (software)

Status: Draft · Owner: · Last reviewed:

Software contribution to device hazards, per ISO 14971:2019 and IEC 62304 clause 7. The
device manufacturer owns the full device risk file; this file covers what JOVP can cause or
control.

## 1. Hazardous situations JOVP can contribute to
Wrong stimulus luminance, contrast, size, position, eye, onset, duration, or a stimulus shown
when none was requested, leading to a wrong test result.

## 2. Hazard analysis
| ID | Software failure | Hazardous situation | Harm | Severity | Probability | Risk control | Requirement | Verification |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HAZ-001 | Swapchain colour space differs from calibration | Luminance off by unknown amount | Misdiagnosis | | | Fix format, log it, refuse to start on mismatch | REQ-COL-001 | |
| HAZ-002 | Frame dropped during presentation | Stimulus shorter than requested | Misdiagnosis | | | FIFO present mode, drop detection and report | REQ-TIM-002, REQ-TIM-003 | |
| HAZ-003 | Stimulus rendered to the wrong eye in stereo | Wrong eye tested | Misdiagnosis | | | | | |
| HAZ-004 | SOUP failure (GPU driver, Vulkan loader) | Any of the above | | | | Start-up self-check, D17 anomaly review | | |

## 3. Risk controls and their verification
Each control is a requirement in D1 with a test or validation reference.

## 4. Residual risk
Summary for the device manufacturer.
