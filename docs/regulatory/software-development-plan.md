# D15 Software development plan

Status: Draft · Owner: · Last reviewed:

Covers IEC 62304 clauses 5.1 (development planning), 6 (maintenance), 8 (configuration
management) and 9 (problem resolution). Written for JOVP as a software item that a medical
device manufacturer integrates.

## 1. Scope and intended use of JOVP
What JOVP does inside a device (renders visual stimuli for psychophysical tests). What it does
not do (no test strategy, no diagnosis, no patient data).

## 2. Software safety classification
Class: (A | B | C, set with the device manufacturer). Rationale, with a link to the hazards in
D16. Note: IEC 62304 edition 2 is expected to replace classes A/B/C with two levels; revisit
on publication.

## 3. Standards and regulations
| Standard | Edition | Applies to |
| --- | --- | --- |
| IEC 62304 | 2006 + A1:2015 | Software lifecycle |
| ISO 14971 | 2019 | Risk management (D16) |
| IEC 81001-5-1 | 2021 | Security activities in the lifecycle |
| IEC 62366-1 | 2015 + A1:2020 | Usability, at device level; API usability notes only |

## 4. Lifecycle model and deliverables
Map of each 62304 activity to its JOVP document:

| 62304 activity | Clause | JOVP document |
| --- | --- | --- |
| Software requirements | 5.2 | D1 |
| Architectural design | 5.3 | D2, D3 |
| Detailed design | 5.4 | D6, D7, generated API (D8) |
| Unit implementation and verification | 5.5 | D9, unit test records in CI |
| Integration and integration testing | 5.6 | D9, integration test records |
| System testing | 5.7 | D10, D11 |
| Release | 5.8 | D18 |
| Risk management | 7 | D16 |
| SOUP | 5.3.3, 7.1.3, 8.1.2 | D17 |
| Problem resolution | 9 | Section 7 below, D4 |

## 5. Tools and environment
Compilers, CMake, vcpkg, test frameworks, CI runners, Vulkan SDK versions. Each tool with
version and how it is qualified or why it needs no qualification.

## 6. Configuration management
Repository, branching, tagging, what counts as a configuration item, how a released build is
reproduced from a tag.

## 7. Problem resolution
How defects are reported (GitHub issues with label), assessed for safety impact, linked to
D4 when they affect the stimulus, fixed, verified and closed.

## 8. Maintenance
How field problems and SOUP updates (drivers, Vulkan loaders) are monitored and released.

## 9. Change log
| Date | Change | By |
| --- | --- | --- |
