# Domain: Software Architecture (`sa`)

The **Software Architecture (`sa`)** domain evaluates the structural quality, elegance, maintainability, modularity, and adherence of software architecture designs to established architectural patterns and styles.

---

## 1. Skill Catalog

| Skill ID | Status | Version | Primary Responsibility |
|---|---|---|---|
| [`sa.microservices`](microservices/SKILL.md) | `draft` | `0.1.0` | Evaluates microservice decomposition, database-per-service encapsulation, independent deployability, communication decoupling, failure isolation, and distributed observability. |
| `sa.ddd` | `planned` | - | Domain-Driven Design (bounded contexts, aggregate boundaries, context mapping). |
| `sa.bff` | `planned` | - | Backend for Frontend (client-specific API tailoring, protocol translation). |
| `sa.api-gateway` | `planned` | - | API Gateway (edge routing, policy enforcement, traffic management). |
| `sa.distributed-systems` | `planned` | - | Distributed Systems (consensus, consistency models, idempotency, CAP tradeoffs). |

---

## 2. Applicability & Boundaries

- **Pattern-Specific:** Architecture skills are applied only when the corresponding architectural style is used or proposed. A monolithic architecture specification evaluates `sa.microservices` as `Not Applicable`.
- **Domain Boundary:** Architectural quality attributes are evaluated here; technical feasibility under project constraints (budget, team, timeline) is evaluated in `feasibility-risk-assessment` (`fr.*`). See [`DOMAIN_OWNERSHIP_MATRIX.md`](../../DOMAIN_OWNERSHIP_MATRIX.md).
