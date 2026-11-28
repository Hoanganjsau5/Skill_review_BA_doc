# Golden Test Cases & Examples — `fr.technical-feasibility`

This directory provides reference test cases and walkthroughs for validating the `fr.technical-feasibility` skill.

## Contents

- [`golden-test-cases.yaml`](golden-test-cases.yaml): Calibrated behavioral test cases covering:
  - `TCF-GTC-01`: Fully feasible baseline (`feasible`).
  - `TCF-GTC-02`: Fatal mandatory constraint violation (`not-feasible`).
  - `TCF-GTC-03`: Team capability vs complexity gap (`conditionally-feasible`).
  - `TCF-GTC-04`: Latency and rate limit impossibility (`not-feasible`).
  - `TCF-GTC-05`: Context completeness safeguard (`insufficient-evidence`).
- [`synthetic-examples.md`](synthetic-examples.md): Detailed narrative walkthroughs illustrating the application of detection rules and feasibility verdict formulation.

## Test Case Matrix

| Test ID | Scenario | Target Criteria | Feasibility Verdict |
|---|---|---|---|
| `TCF-GTC-01` | Fully feasible baseline | `TCF-01` .. `TCF-06` | `feasible` |
| `TCF-GTC-02` | Air-gapped on-prem vs cloud egress | `TCF-01`, `TCF-06` | `not-feasible` |
| `TCF-GTC-03` | Junior team vs custom Paxos engine | `TCF-02`, `TCF-06` | `conditionally-feasible` |
| `TCF-GTC-04` | 500 req/sec vs 5 req/sec legacy API | `TCF-03`, `TCF-04` | `not-feasible` |
| `TCF-GTC-05` | Missing project constraints | `TCF-01`, `TCF-02`, `TCF-06` | `insufficient-evidence` |
