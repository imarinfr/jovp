# D2 Architecture description

Status: Draft · Owner: · Last reviewed:

Structure follows a light arc42. Diagrams are Mermaid, kept in this file.

## 1. Goals and constraints
Top three quality goals (for example: stimulus validity, portability, maintainability) and hard
constraints (Vulkan only, Apache 2.0, platforms).

## 2. Context
Who and what talks to JOVP: experiment code, opi-all server, OPI R package, displays, HMDs,
input devices. One context diagram.

## 3. Building blocks
Layers and modules: C++ core, C API, Java (FFM) binding, Android (JNI) binding, platform layer
(windowing, XR), shaders. One diagram plus one short paragraph per block with its owner and
public interface.

## 4. Runtime view
The frame loop: input, update, record, submit, present, timestamp. Start-up and device
selection. Error and device-lost handling. Sequence diagrams.

## 5. Deployment view
Per platform: build, packaging, Vulkan loader or driver (KosmicKrisp, MoltenVK), windowing,
XR runtime.

## 6. Cross-cutting concepts
Units and coordinate systems (see D6), colour pipeline, timing and presentation, configuration,
logging, threading.

## 7. Decisions
List of ADRs that shaped this design, with links.

## 8. Risks and technical debt
Link to D4 for validity issues; other risks here.
