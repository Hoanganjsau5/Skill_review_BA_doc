# Changelog — `fr.technical-feasibility`

## [0.1.0] - 2026-11-12

### Added
- Initial pilot implementation of `fr.technical-feasibility` under Domain 6 (`feasibility-risk-assessment`).
- 6 core criteria defined in [`criteria.yaml`](criteria.yaml):
  - `TCF-01`: Technical Constraint Compatibility
  - `TCF-02`: Engineering Capability & Skillset Fit
  - `TCF-03`: Performance & Scalability Execution Viability
  - `TCF-04`: External Integration & Environmental Viability
  - `TCF-05`: Technology Maturity & Support Viability
  - `TCF-06`: Technical Blocker & Tradeoff Resolution
- 6 operational rules defined in [`rules.yaml`](rules.yaml) (`TCF-R001` .. `TCF-R006`) implementing constraint diffing, complexity gap analysis, latency sanity checks, and verdict synthesis.
- Practical checklist in [`checklist.md`](checklist.md) referencing Criterion IDs.
- Execution method in [`method.md`](method.md) detailing the step-by-step review procedure and verdict formulation rules.
- Golden test cases in [`examples/golden-test-cases.yaml`](examples/golden-test-cases.yaml) and synthetic walkthroughs in [`examples/synthetic-examples.md`](examples/synthetic-examples.md).
- Strict safeguard for context completeness: emits `Insufficient Evidence` (`Not Assessable`) when mandatory constraints or team profiles are omitted.
- Grounded in authoritative standards: `SRC-0003` (NASA Systems Engineering Handbook), `SRC-0006` (ISO/IEC/IEEE 15288:2023), and `SRC-0014` (SEI ATAM).
