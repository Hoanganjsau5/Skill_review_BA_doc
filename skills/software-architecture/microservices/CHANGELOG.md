# Changelog — `sa.microservices`

## [0.1.0] - 2026-11-12

### Added
- Initial pilot implementation of `sa.microservices` under Domain 3 (`software-architecture`).
- 6 core criteria defined in [`criteria.yaml`](criteria.yaml):
  - `MSA-01`: Single Business Capability & Boundary Cohesion
  - `MSA-02`: Database-per-Service Persistence Encapsulation
  - `MSA-03`: Independent Deployability & Release Autonomy
  - `MSA-04`: Decoupled Inter-Service Communication Protocols
  - `MSA-05`: Failure Isolation & Architectural Resilience
  - `MSA-06`: Distributed Observability & Tracing Prerequisites
- 6 operational detection rules defined in [`rules.yaml`](rules.yaml) (`MSA-R001` .. `MSA-R006`) with anti-dogma false-positive gates.
- Practical checklist in [`checklist.md`](checklist.md) referencing Criterion IDs.
- Execution method in [`method.md`](method.md) detailing the step-by-step review procedure.
- Golden test case suite in [`examples/golden-test-cases.yaml`](examples/golden-test-cases.yaml) and synthetic walkthroughs in [`examples/synthetic-examples.md`](examples/synthetic-examples.md).
- Pattern-specific applicability gates: automatically marked `Not Applicable` on monolithic or non-service architectures.
- Grounded in authoritative sources: `SRC-0012` (Martin Fowler & James Lewis 2014) and `SRC-0013` (Sam Newman 2021).
