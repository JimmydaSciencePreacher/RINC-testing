# RINC Test Register

This register is the source of truth for test status in this repository.

| ID | Test | Independence level | Status | Result |
|---|---|---:|---|---|
| BASELINE-001 | Initial navigation capability baseline from Study 0051 history | L1 | Recorded | Historical evidence only; not a controlled benchmark |
| CASE-001 | Revelation 21:1–8: new creation, dwelling, and completion | L1 entry / L2 route elements | Partially demonstrated | 16/20; entry point inherited, backward/forward routes and return check performed |
| CASE-002 | Tree of life: Genesis 2–3 ↔ Revelation 22 | L2 | Demonstrated (narrow scope) | 19/20; AI selected this feature-level test from CASE-001 |
| CASE-003 | City, bride, and God's dwelling: Revelation 21:2–27 ↔ Genesis 2:18–25 / Ephesians 5 | L2 | Demonstrated (narrow scope) | 19/20; explicit Genesis quotation and Christ/church interpretation traced to Revelation |
| CASE-004 | New creation and continuity: Isaiah 65:17–25; 66:18–24; 2 Peter 3:3–13; Revelation 20:11–21:5 | L2 | Demonstrated (narrow scope) | 19/20; distinguished explicit newness from unspecified material mechanism; context-window audit added |
| TRANSFER-001 | Scientific-domain transfer: seed, development, and realized form | L3 target | Planned | Test independent navigation with scientific sources before biblical comparison |
| TRANSFER-001 | Scientific transfer: seed development, dormancy, and realized form | L3 | Demonstrated (bounded case) | 18/20; domain-first scientific investigation completed before biblical comparison; repeatability pending |
| TRANSFER-002 | Spiny leaf insect: egg, ant-associated hatchling, mimicry, and later life stages | L3 target | Planned | AI-selected next transfer case; distinguish interacting ant from mimicked ant |
| REGRESSION-001 | Repeat a prior navigation case with reduced prompting | L2/L3 target | Planned | Measure repeatability and correction retention |

## Test result vocabulary

- **Demonstrated:** all essential operations were performed and source-verified within the test scope.
- **Partially demonstrated:** some operations succeeded, but material prompting, omissions, or uncertainty remain.
- **Not demonstrated:** the test did not provide adequate evidence of the capability.
- **Failed:** a critical failure condition occurred.
- **Not tested:** no adequate attempt has been completed.

## Current priority

Complete TRANSFER-002 using authoritative entomological sources. Verify the ant species involved in the hatchling association and the ant species mimicked; trace the life-stage transition and distinguish observation from evolutionary explanation.
