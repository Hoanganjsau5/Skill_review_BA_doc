# Technical Feasibility Review Checklist (`fr.technical-feasibility`)

This checklist provides practical evaluation questions for assessing the technical feasibility of proposed software solutions against the criteria defined in [`criteria.yaml`](criteria.yaml).

| Criterion ID | Review Focus | Key Verification Question | Primary Rule | Default Severity |
|---|---|---|---|---|
| [`TCF-01`](criteria.yaml#TCF-01) | Mandatory Constraint Compatibility | Does the proposed solution fully comply with all mandatory technical constraints, target platforms, and corporate policies? | `TCF-R001` | Critical |
| [`TCF-02`](criteria.yaml#TCF-02) | Engineering Capability & Skillset Fit | Does the engineering team possess the skills, operational experience, and tooling required to build and operate the stack? | `TCF-R002` | Major |
| [`TCF-03`](criteria.yaml#TCF-03) | Performance & Scalability Viability | Are declared performance, latency, and throughput SLOs technically achievable under production conditions with the specified topology? | `TCF-R003` | Major |
| [`TCF-04`](criteria.yaml#TCF-04) | External Integration Viability | Can external dependencies and third-party APIs handle the system's transaction volume without hitting rate limits or causing blocking delays? | `TCF-R004` | Major |
| [`TCF-05`](criteria.yaml#TCF-05) | Technology Maturity & Support | Are all core frameworks and libraries mature, actively maintained, and supported for production use? | `TCF-R005` | Minor |
| [`TCF-06`](criteria.yaml#TCF-06) | Blocker Resolution & Tradeoffs | Are all high-risk technical assumptions backed by mitigation plans, fallback options, or scheduled investigative spikes? | `TCF-R006` | Major |

---

## Precondition & Context Completeness Gate
- [ ] **Context Completeness Check:**
  - Are project `technical_constraints` provided?
  - Are `team_capabilities` or organizational profiles provided?
  - Is target `infrastructure` documented?
  - *If any mandatory context is absent:* Mark affected criteria as **`Not Assessable`** and formulate verdict as **`insufficient-evidence`**; never invent constraints or team skills!
- [ ] **Feasibility Verdict Gate (VR-FR-001 .. VR-FR-005):**
  - Any confirmed critical blocker without mitigation? $\to$ **`not-feasible`**
  - Missing essential context? $\to$ **`insufficient-evidence`**
  - Feasible with conditions/spikes? $\to$ **`conditionally-feasible`**
  - All criteria pass with evidence? $\to$ **`feasible`**
