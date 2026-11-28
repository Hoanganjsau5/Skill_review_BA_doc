# Golden Test Cases & Examples — `sa.microservices`

This directory provides reference test cases and walkthroughs for validating the `sa.microservices` skill.

## Contents

- [`golden-test-cases.yaml`](golden-test-cases.yaml): Calibrated behavioral test cases covering:
  - `MSA-GTC-01`: Fully compliant microservices baseline.
  - `MSA-GTC-02`: Database sharing antipattern (`MSA-02`).
  - `MSA-GTC-03`: Lockstep deployment coupling (`MSA-03`).
  - `MSA-GTC-04`: Deep synchronous call chain and missing resilience (`MSA-04`, `MSA-05`).
  - `MSA-GTC-05`: Applicability gate for monolithic architecture (`Not Applicable`).
- [`synthetic-examples.md`](synthetic-examples.md): Detailed narrative walkthroughs illustrating the application of detection rules and false-positive gates.

## Test Case Matrix

| Test ID | Scenario | Target Criteria | Expected Verdict |
|---|---|---|---|
| `MSA-GTC-01` | Fully compliant baseline | `MSA-01` .. `MSA-06` | Compliant (All) |
| `MSA-GTC-02` | Shared database access | `MSA-02` | Issue (Critical) |
| `MSA-GTC-03` | Lockstep deployment mandate | `MSA-03` | Issue (Major) |
| `MSA-GTC-04` | 4-hop sync chain + no circuit breaker | `MSA-04`, `MSA-05` | Issue (Major) |
| `MSA-GTC-05` | Declared modular monolith | `MSA-01` .. `MSA-06` | Not Applicable (All) |
