# Domain: Feasibility & Risk Assessment (`fr`)

The **Feasibility & Risk Assessment (`fr`)** domain evaluates whether proposed software solutions can realistically be implemented, operated, and maintained under real-world project constraints, team capabilities, timeline limits, and external dependencies.

---

## 1. Skill Catalog

| Skill ID | Status | Version | Primary Responsibility |
|---|---|---|---|
| [`fr.technical-feasibility`](technical-feasibility/SKILL.md) | `draft` | `0.1.0` | Evaluates technical feasibility against mandatory constraints, team capabilities, performance viability, integration realities, and technology maturity; produces feasibility dimension verdicts. |
| `fr.technology-fit` | `planned` | - | Technology Fit Assessment (evaluating concrete technology and framework alternatives). |
| `fr.requirement-conflict-analysis` | `planned` | - | Requirement Conflict Analysis (identifying contradictory requirements or mutually exclusive constraints). |
| `fr.dependency-analysis` | `planned` | - | Dependency Analysis (external SaaS APIs, legacy interfaces, vendor deprecation risks). |
| `fr.risk-assessment` | `planned` | - | Risk Identification and Assessment (Probability $\times$ Impact risk modeling and mitigation). |
| `fr.estimation-sanity-check` | `planned` | - | Estimation Sanity Check (evaluating effort, duration, and sizing defensibility). |
| `fr.resource-infrastructure-constraints` | `planned` | - | Resource and Infrastructure Constraints (physical cloud/datacenter quotas, IOPS, bandwidth). |

---

## 2. Applicability & Boundaries

- **Boundary with Architecture:** Architectural elegance and quality attributes (e.g., cohesion, decoupling) are evaluated in `software-architecture` (`sa.*`); execution viability under real constraints is evaluated here. See [`DOMAIN_OWNERSHIP_MATRIX.md`](../../DOMAIN_OWNERSHIP_MATRIX.md).
- **Verdict Formulation:** This domain owns the Feasibility Verdict rules (`feasible`, `conditionally-feasible`, `not-feasible`, `insufficient-evidence`) defined in `capabilities/feasibility-risk/CAPABILITY.md`.
- **Delivery Readiness:** Delivery readiness is a cross-domain capability (`capabilities/delivery-readiness/CAPABILITY.md`) and is not implemented as part of this domain.
