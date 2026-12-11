# D4 Validity issue register

Status: Draft · Owner: · Last reviewed:

Every known defect or risk that can change what the observer sees, or when. An entry is closed
only when a test or validation measurement shows it is fixed.

| ID | Issue | Where | Effect on stimulus | Severity | Requirement | Status | Verified by |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VAL-001 | Response and eye-position timestamps taken from the CPU clock, with a hard-coded -30 ms offset; stimulus timing not tied to presentation | opi-all `OpiLogic.java:151` | Reaction time and onset error varies by device | High | REQ-TIM-001 | Deferred (OPI) | |
| VAL-002 | Swapchain asks for a 3-channel sRGB format, falls back to the driver's first format | `SwapChain.java:76` | sRGB vs UNORM changes luminance curve by device | High | REQ-COL-001 | Open | |
| VAL-003 | Pseudo-gray declared but not implemented | `shader.frag` | Fewer luminance steps than expected | Medium | REQ-LUM-002 | Open | |
| VAL-004 | MAILBOX present mode | `SwapChain.java:78` | Frames can be replaced before display, duration not guaranteed | High | REQ-TIM-002 | Open | |
| VAL-005 | `vkDeviceWaitIdle` every frame | `VulkanManager.java:173` | Missed refreshes under load | Medium | REQ-TIM-003 | Open | |
| VAL-006 | Maximum MSAA always selected | `LogicalDevice.java:58` | Edge blending changes small-stimulus luminance | Medium | REQ-LUM-001 | Open | |
| VAL-007 | Lens distortion and defocus passed but unused in shader | `shader.frag` | HMD stimuli not corrected as configured | Medium | | Open | |

Severity: High = can invalidate results; Medium = biases results under some conditions;
Low = cosmetic.
