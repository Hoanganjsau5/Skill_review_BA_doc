---
asset_type: skill
skill_id: fr.technical-feasibility
name: Technical Feasibility
domain: feasibility-risk-assessment
version: 0.1.0
status: draft
applies_to: [srs, architecture-document, basic-design, detailed-design]
depends_on: []
sources:
  - { source_id: SRC-0003, version: "NASA/SP-2016-6105 Rev2 (Section 4.2)", sections: ["Technical Requirements Definition (valid constraints vs premature design; feasibility within project constraints)"] }
  - { source_id: SRC-0006, version: "2023 (Second edition)", sections: ["Clause 6.4.4 System Analysis (candidate solution evaluation, constraint verification, feasibility criteria)"] }
  - { source_id: SRC-0014, version: "Technical Report CMU/SEI-2000-TR-004", sections: ["Architecture Tradeoff Analysis Method (ATAM) — technical suitability, organizational capabilities, and risk tradeoffs"] }
last_verified_at: null
verified_by: null
needs_reverification: false
supersedes: null
---

# Technical Feasibility (`fr.technical-feasibility`)

## 1. Purpose

This Skill evaluates whether a proposed software solution (architecture, tech stack, integrations, operational model) can **realistically be built, deployed, and operated** under the project's actual, verified constraints (engineering capabilities, schedule, mandatory technologies, legacy systems, infrastructure, and operational environment).

It answers the core feasibility question: *can this engineering organization successfully implement this technical solution under its real-world constraints without unmanageable technical debt or catastrophic operational failure?*

## 2. Scope

### 2.1 In Scope
- Verification of proposed design against documented mandatory technical constraints (`TCF-01`).
- Engineering capability and team skillset fit against stack complexity (`TCF-02`).
- Performance and scalability execution viability under realistic operational conditions (`TCF-03`).
- External integration and environmental viability (third-party APIs, network boundaries, legacy protocols) (`TCF-04`).
- Technology maturity, active ecosystem support, and avoidance of unproven bleeding-edge dependencies (`TCF-05`).
- Identification of critical technical blockers and formulation of feasibility dimension verdicts (`TCF-06`).

### 2.2 Out of Scope
- **Macro-level architectural elegance & pattern purity** (cohesion, coupling) $\to$ `sa.*` (e.g., `sa.microservices`, `sa.distributed-systems`).
- **Specific technology selection comparison** (e.g., benchmark comparison of React vs. Vue) $\to$ `fr.technology-fit`.
- **Hardware provisioning and physical cloud quotas** $\to$ `fr.resource-infrastructure-constraints`.
- **Project-wide probability $\times$ impact risk modeling** $\to$ `fr.risk-assessment`.
- **Formal mathematical estimation and schedule sizing** $\to$ `fr.estimation-sanity-check`.
- **Delivery readiness gating against DoR** $\to$ `capabilities/delivery-readiness` (Cross-domain).

## 3. Applicability and Preconditions

### 3.1 Preconditions & Required Context
To execute a valid technical feasibility assessment, the review package must supply:
1. Proposed technical solution (contained in `architecture-document`, `srs`, or `detailed-design`).
2. Project Context slice containing:
   - `technical_constraints`: Mandatory technologies, forbidden runtimes, security/compliance policies.
   - `team_capabilities`: Documented skills, experience levels, and operational familiarity.
   - `infrastructure`: Target deployment platform (cloud, on-prem, hybrid).

### 3.2 Crucial Safeguard: Insufficient Evidence vs. Not Applicable
- **`Insufficient Evidence` (`Not Assessable`):** If technical constraints or team profiles are omitted from the review package, feasibility **cannot** be decided without guessing. The reviewer must emit `verdict: "insufficient-evidence"` (or criterion status `Not Assessable`), list specific `unresolved_questions[]`, and request the missing context. Fabricating assumptions is strictly forbidden.
- **`Not Applicable`:** Does not apply at skill level for standard technical reviews. If an individual criterion does not apply (e.g., `TCF-04` when the system is purely self-contained with zero external integrations), it is marked `Not Applicable` with an explicit justification citation.

## 4. Single Source of Truth Model

Knowledge is strictly partitioned according to repository design constraints:
- [`criteria.yaml`](criteria.yaml): Defines **WHAT** must be evaluated (`TCF-01` .. `TCF-06`).
- [`rules.yaml`](rules.yaml): Defines **HOW** violations and feasibility blockers are detected (`TCF-R001` .. `TCF-R006`).
- [`checklist.md`](checklist.md): Practical review questions referencing Criterion IDs.
- [`method.md`](method.md): Review procedure referencing Criterion/Rule IDs and feasibility verdict rules.
- [`examples/`](examples/): Golden test cases and synthetic walkthroughs.

## 5. Authoritative References

| source_id | Title | Version/Edition | authority_level | Verification / Access Note |
|---|---|---|---|---|
| `SRC-0003` | NASA Systems Engineering Handbook — Section 4.2: Technical Requirements Definition | NASA/SP-2016-6105 Rev2 | `industry-best-practice` | Public US-Gov publication. Grounding for constraint verification and feasibility boundaries. |
| `SRC-0006` | ISO/IEC/IEEE 15288:2023 — System life cycle processes | 2023 (Second edition) | `official-standard` | Paywalled / conceptual basis. Clause 6.4.4 System Analysis (evaluating candidate solution feasibility). |
| `SRC-0014` | SEI / Carnegie Mellon — Architecture Tradeoff Analysis Method (ATAM) | CMU/SEI-2000-TR-004 | `industry-best-practice` | Public technical report. Evaluating technical feasibility against organizational capabilities and risk tradeoffs. |

## 6. Output Schema Mapping

- **Primary Output:** Emits a dimension result for dimension `technical-feasibility` under `schemas/runtime/feasibility-assessment.schema.json`.
  - `dimension`: `"technical-feasibility"`
  - `verdict`: `feasible` | `conditionally-feasible` | `not-feasible` | `insufficient-evidence`
  - `summary`: High-level justification of the feasibility verdict.
  - `finding_ids`: Array of referenced Finding IDs.
  - `risk_ids`: Array of referenced Risk IDs.
- **Findings:** Concrete technical blockers or constraint violations are emitted under `schemas/runtime/finding.schema.json` with `category: "feasibility"`.
- **Verdict Mapping Rules:**
  - `not-feasible`: If $\ge 1$ unresolvable blocker violates mandatory constraints or exceeds team capability without mitigation.
  - `insufficient-evidence`: If mandatory constraints or team capabilities are not provided in the review package.
  - `conditionally-feasible`: Feasible provided explicit documented conditions/spikes are resolved.
  - `feasible`: All technical feasibility criteria pass with verifiable evidence.

## 7. Limitations & Documented Gaps

1. **Proof-of-Concept Prerequisite:** Document-based reviews cannot replace empirical benchmarking or functional POC testing; where critical technical unknowns exist, the verdict must be `insufficient-evidence` recommending an investigative spike.
2. **Foundation Stage:** System version 0.1.0; all criteria carry `validation.status: unvalidated`.
