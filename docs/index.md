# JOVP documentation

JOVP is a Vulkan engine for visual psychophysics. This folder holds every document of the
rework, written as Markdown and reviewed in the same pull requests as the code.

JOVP is developed to be used inside medical devices, so the lifecycle follows IEC 62304 and
risk management follows ISO 14971. D15 maps each 62304 activity to the document that records it.
The documentation is private until release.

| # | Document | Reader | File |
| --- | --- | --- | --- |
| D1 | Requirements specification | Developers, reviewers | [requirements/srs.md](requirements/srs.md) |
| D2 | Architecture description | Developers | [design/architecture.md](design/architecture.md) |
| D3 | Architecture decision records | Developers | [adr/](adr/) |
| D4 | Validity issue register | Developers, scientists | [quality/validity-register.md](quality/validity-register.md) |
| D5 | OPI protocol specification (deferred) | OPI integrators | [specs/opi-protocol.md](specs/opi-protocol.md) |
| D6 | Stimulus model specification | Developers, scientists | [design/stimulus-model.md](design/stimulus-model.md) |
| D7 | Vulkan parameter catalogue | Developers, experiment authors | [specs/vulkan-parameters.md](specs/vulkan-parameters.md) |
| D8 | API reference | Experiment authors | [reference/](reference/) (generated) |
| D9 | Test strategy | Developers | [quality/test-strategy.md](quality/test-strategy.md) |
| D10 | Validation protocol | Scientists, reviewers | [validation/protocol.md](validation/protocol.md) |
| D11 | Validation reports | Clinicians, reviewers | [validation/reports/](validation/reports/) |
| D12 | Platform support matrix | Everyone | [validation/platform-matrix.md](validation/platform-matrix.md) |
| D13 | User guide | Experiment authors, OPI users | [guide/](guide/) |
| D14 | Migration guide and changelog | Existing users | [release/migration-0.1.md](release/migration-0.1.md), [CHANGELOG](../CHANGELOG.md) |
| D15 | Software development plan (IEC 62304) | Developers, auditors | [regulatory/software-development-plan.md](regulatory/software-development-plan.md) |
| D16 | Risk management file (ISO 14971) | Device manufacturer, auditors | [regulatory/risk-management-file.md](regulatory/risk-management-file.md) |
| D17 | SOUP list and SBOM | Developers, auditors | [regulatory/soup-list.md](regulatory/soup-list.md) |
| D18 | Software release record | Device manufacturer, auditors | [regulatory/release-record-TEMPLATE.md](regulatory/release-record-TEMPLATE.md) |

Current focus: the native JOVP conversion (phases 0 and 1). OPI documents (D5, and OPI entries
in D4 and D14) are deferred until OPI work starts.

## Conventions

- Requirement IDs: `REQ-<area>-<nnn>` (areas: `LUM`, `COL`, `GEO`, `TIM`, `INP`, `PLT`, `API`, `PRO`).
  Tests and validation reports cite them.
- Validity issues: `VAL-<nnn>`. Hazards: `HAZ-<nnn>`. Decisions: `ADR-<nnnn>`.
- Units: SI plus degrees of visual angle (deg), cd/m² for luminance, ms for time.
- Every document starts with a status line: `Draft`, `In review`, `Approved` or `Superseded`.
- A change that alters what the observer sees, or the public API, needs an ADR and an update
  to D1 or D6 in the same pull request.
