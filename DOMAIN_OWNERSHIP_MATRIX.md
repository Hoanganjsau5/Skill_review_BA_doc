# Domain Ownership Matrix: Software Architecture & Feasibility-Risk Assessment

**Document ID:** `DOM-SA-FR-001`  
**Registry Version:** `0.1.0` (`skills/SKILL_REGISTRY.yaml`)  
**Scope:** Domain 3 (`software-architecture`) & Domain 6 (`feasibility-risk-assessment`)  
**Status:** Approved Foundation Reference  
**Language:** English (per repository internationalization convention)

---

## 1. Executive Summary & Authoritative Scope

This document establishes the authoritative boundary definitions and ownership model between **Software Architecture (`sa`)** and **Feasibility & Risk Assessment (`fr`)** within the Skill_Review multi-agent system.

To prevent duplicate findings, conflicting verdicts, and evaluation gaps, every review concern across these domains is assigned **one and only one Primary Owner Skill**. Supporting skills may consume observations as contextual input or early signals, but cannot independently re-evaluate or emit conflicting findings for the same core concern.

### 1.1 Authoritative Skill Scope
No skills are invented or renamed. The registered scope strictly comprises:

| Domain | Skill ID | Registered Name / Summary |
|---|---|---|
| **Software Architecture (`sa`)** | [`sa.microservices`](skills/software-architecture/microservices/SKILL.md) | Microservices Architecture |
| | [`sa.ddd`](skills/software-architecture/ddd/SKILL.md) | Domain-Driven Design |
| | [`sa.bff`](skills/software-architecture/bff/SKILL.md) | Backend for Frontend |
| | [`sa.api-gateway`](skills/software-architecture/api-gateway/SKILL.md) | API Gateway |
| | [`sa.distributed-systems`](skills/software-architecture/distributed-systems/SKILL.md) | Distributed Systems |
| **Feasibility & Risk (`fr`)** | [`fr.technical-feasibility`](skills/feasibility-risk-assessment/technical-feasibility/SKILL.md) | Technical Feasibility |
| | [`fr.technology-fit`](skills/feasibility-risk-assessment/technology-fit/SKILL.md) | Technology Fit Assessment |
| | [`fr.requirement-conflict-analysis`](skills/feasibility-risk-assessment/requirement-conflict-analysis/SKILL.md) | Requirement Conflict Analysis |
| | [`fr.dependency-analysis`](skills/feasibility-risk-assessment/dependency-analysis/SKILL.md) | Dependency Analysis |
| | [`fr.risk-assessment`](skills/feasibility-risk-assessment/risk-assessment/SKILL.md) | Risk Identification and Assessment |
| | [`fr.estimation-sanity-check`](skills/feasibility-risk-assessment/estimation-sanity-check/SKILL.md) | Estimation Sanity Check |
| | [`fr.resource-infrastructure-constraints`](skills/feasibility-risk-assessment/resource-infrastructure-constraints/SKILL.md) | Resource and Infrastructure Constraints |

---

## 2. Domain Ownership Matrix

The following matrix assigns primary and supporting ownership for every major review concern across Software Architecture and Feasibility & Risk.

| Concern | Primary Skill | Supporting Skill | Domain | Ownership Explanation |
|---|---|---|---|---|
| **Microservice Boundary & Decomposition** | `sa.microservices` | `sa.ddd` | `software-architecture` | Evaluates whether services are decomposed around coherent business capabilities and aggregates, have high functional cohesion, loose coupling, and clear autonomy. |
| **Domain Modeling & Ubiquitous Language** | `sa.ddd` | `sa.microservices` | `software-architecture` | Evaluates bounded context definitions, aggregate root invariants, ubiquitous language consistency, and strategic context mapping (Shared Kernel, Customer-Supplier, Anti-Corruption Layer). |
| **Decentralized Data Management (DB-per-service)** | `sa.microservices` | `sa.distributed-systems` | `software-architecture` | Evaluates adherence to the database-per-service pattern, absence of shared datastores across boundaries, and encapsulation of persistence. |
| **Distributed Data Consistency & Transactions** | `sa.distributed-systems` | `sa.microservices` | `software-architecture` | Evaluates eventual consistency semantics, distributed transaction orchestration (Saga, outbox pattern), 2PC avoidance, idempotency, and CAP theorem tradeoffs. |
| **Client-Specific API Tailoring (BFF Pattern)** | `sa.bff` | `sa.api-gateway` | `software-architecture` | Evaluates whether Backend-for-Frontend services properly isolate client-specific formatting, aggregation, and protocol translation (mobile vs web) without duplicating or leaking core business logic. |
| **Edge Routing, Policy & Traffic Management** | `sa.api-gateway` | `sa.bff` | `software-architecture` | Evaluates edge entry architecture: request routing, centralized authentication/authorization offloading, rate limiting, SSL termination, and prevention of "god gateway" business logic antipatterns. |
| **Fault Tolerance & Resilience Patterns** | `sa.distributed-systems` | `sa.microservices` | `software-architecture` | Evaluates architectural resilience mechanisms: circuit breakers, bulkheads, timeouts, retry budgets, exponential backoff, dead-letter queues, and cascading failure isolation. |
| **Technical Viability under Constraints** | `fr.technical-feasibility` | `sa.microservices`, `sa.distributed-systems` | `feasibility-risk-assessment` | Evaluates whether the proposed architecture and engineering approaches can actually be built and maintained given the team's skillset, organizational constraints, schedule, and maturity. |
| **Technology & Framework Selection Fit** | `fr.technology-fit` | `fr.technical-feasibility` | `feasibility-risk-assessment` | Evaluates whether chosen programming languages, runtimes, frameworks, persistence engines, and messaging buses fit the project's technical constraints, licensing rules, and ecosystem stability. |
| **Technical Requirement & Constraint Conflicts** | `fr.requirement-conflict-analysis` | `re.requirement-set-quality` | `feasibility-risk-assessment` | Identifies mutually exclusive technical requirements, contradictory performance/security constraints, or architectural requirements that cannot coexist simultaneously. |
| **External & Third-Party Dependency Analysis** | `fr.dependency-analysis` | `sa.distributed-systems` | `feasibility-risk-assessment` | Evaluates concrete external system dependencies: third-party SaaS APIs, legacy interfaces, vendor deprecation risks, SLA incompatibilities, and external delivery schedules. |
| **Hardware, Cloud & Resource Capacity Limits** | `fr.resource-infrastructure-constraints` | `sa.distributed-systems`, `fr.technical-feasibility` | `feasibility-risk-assessment` | Evaluates physical and virtual infrastructure constraints: CPU/RAM/storage budgets, IOPS quotas, cloud region availability, network throughput limits, and bandwidth costs. |
| **Project Risk Identification & Scoring** | `fr.risk-assessment` | All SA and FR skills | `feasibility-risk-assessment` | Aggregates technical, architectural, and operational findings into structured Risk objects (`R-*`) using a standardized Probability × Impact model and evaluates mitigation strategies. |
| **Effort, Duration & Sizing Sanity** | `fr.estimation-sanity-check` | `fr.technical-feasibility` | `feasibility-risk-assessment` | Evaluates whether project time, sizing, and effort estimates are defensible, historically grounded, and account for architectural complexity and technical unknowns. |

---

## 3. Explicit Overlap Resolutions

The following five overlap areas represent frequent sources of confusion between architectural evaluation and feasibility/risk assessment. They are resolved as follows:

### 3.1 Architecture Quality Attributes vs. Technical Feasibility

```
┌──────────────────────────────────────────────┐      ┌──────────────────────────────────────────────┐
│        sa.microservices / sa.*               │      │           fr.technical-feasibility           │
│   (Software Architecture Domain)             │      │     (Feasibility & Risk Domain)              │
├──────────────────────────────────────────────┤      ├──────────────────────────────────────────────┤
│ Focus: Quality Attributes of Design          │      │ Focus: Viability under Real Constraints      │
│ "Does the architecture exhibit high          │      │ "Can this team successfully implement and    │
│  cohesion, loose coupling, resilience, and   │      │  operate this design given their timeline,   │
│  proper separation of concerns?"             │      │  skill level, and engineering constraints?"  │
│                                              │      │                                              │
│ Output: Finding (architecture-review)        │      │ Output: Feasibility Verdict / Dimension      │
└──────────────────────────────────────────────┘      └──────────────────────────────────────────────┘
```

- **`sa.microservices` / `sa.*` Ownership:**
  - Evaluates the structural quality, elegance, maintainability, modifiability, testability, and adherence of the architecture to sound architectural patterns.
  - Asks: *Is the design conceptually sound, well-bounded, modular, and resilient as an architectural specification?*
- **`fr.technical-feasibility` Ownership:**
  - Evaluates whether the proposed architecture is realistically achievable within the project's actual context (team technical skills, available tools, time-to-market, budget, operational support).
  - Asks: *Even if the microservice architecture is well-designed, does the organization have the DevOps maturity, Kubernetes expertise, and distributed monitoring capabilities to build and operate it?*
- **Boundary Contract:** `sa.*` evaluates design structure and reports Findings; `fr.technical-feasibility` consumes those findings along with project constraints to emit feasibility dimension verdicts (`feasible`, `conditionally-feasible`, `not-feasible`, or `insufficient-evidence`).

---

### 3.2 Technology Fit vs. Architecture Suitability

- **`software-architecture` (Architecture Suitability) Ownership:**
  - Evaluates whether the **architectural style or pattern** fits the problem domain.
  - Example: Determining whether an asynchronous event-driven microservices pattern is suitable for a simple internal batch-reporting tool (where a modular monolith would be far more appropriate).
- **`fr.technology-fit` (Technology Fit) Ownership:**
  - Evaluates whether the **concrete technologies, runtimes, frameworks, and tools** chosen to implement that architecture fit the project constraints, existing ecosystem, and organizational policies.
  - Example: Given that event-driven messaging is chosen, does Apache Kafka fit the team's operational capabilities, license policies, hosting platform, and message throughput requirements, or would AWS SQS/SNS or RabbitMQ be a better fit?
- **Boundary Contract:** Architectural suitability is judged by the matching `sa.*` pattern skill; concrete technology selection (stack, library, platform, vendor) is judged by `fr.technology-fit`.

---

### 3.3 Distributed Systems vs. Infrastructure Constraints

- **`sa.distributed-systems` Ownership:**
  - Evaluates **logical distributed computing dynamics**: distributed state management, network partition handling, consistency models (strong vs. eventual), split-brain prevention, idempotent consumer design, distributed deadlock avoidance, and coordination protocols.
  - Focuses on *algorithms, protocol correctness, and state consistency*.
- **`fr.resource-infrastructure-constraints` Ownership:**
  - Evaluates **physical and cloud infrastructure limits**: network bandwidth availability, round-trip latency across cloud regions, instance sizing, disk IOPS limits, memory saturation, multi-tenant container quotas, and data center availability.
  - Focuses on *physical limits, provisioning capacity, and operational quotas*.
- **Boundary Contract:** If a system fails because its distributed consensus algorithm violates consistency under network delay, it is an `sa.distributed-systems` issue. If it fails because the network link throughput is capped at 1 Gbps or cross-region egress costs exceed budget, it is an `fr.resource-infrastructure-constraints` issue.

---

### 3.4 Scalability and Performance vs. Resource Capacity

- **`software-architecture` (`sa.distributed-systems`, `sa.microservices`, `sa.api-gateway`) Ownership:**
  - Evaluates the **architectural mechanisms** enabling scalability and performance: horizontal scaling readiness, stateless request handling, caching topologies (read-through, write-behind, edge caching), database read-replicas, and connection pool management.
  - Identifies architectural bottlenecks (e.g., single point of write serialization, chatty network calls, synchronous chains).
- **`fr.resource-infrastructure-constraints` Ownership:**
  - Evaluates whether the **budgeted and provisioned hardware/cloud capacity** is mathematically sufficient to handle peak throughput, concurrent users, and storage growth.
  - Validates sizing calculations: requests per second $\times$ payload size vs. provisioned ingress bandwidth; database storage growth per month vs. provisioned storage volume.
- **Boundary Contract:** Architectural scalability evaluates *scalability behavior and scaling mechanisms*; resource capacity evaluates *hardware sizing, capacity limits, and resource sufficiency*.

---

### 3.5 Architecture Dependencies vs. Technical Dependency Analysis

- **`software-architecture` (`sa.microservices`, `sa.ddd`) Ownership:**
  - Evaluates **logical dependencies between internal architectural components**: dependency direction (Domain Layer must not depend on Infrastructure Layer), cyclical package/service dependencies, bounded context coupling, and shared database dependencies.
- **`fr.dependency-analysis` Ownership:**
  - Evaluates **concrete external technical dependencies**: third-party payment gateways, external SaaS identity providers, legacy mainframe connectors, proprietary third-party libraries, vendor end-of-life schedules, and SLA dependency chains.
- **Boundary Contract:** Internal component and service dependency hygiene is owned by `sa.*`; external technical, vendor, and environment dependencies are owned by `fr.dependency-analysis`.

---

## 4. Boundary with Neighboring Domains

| External Domain / Capability | Boundary & Responsibility Division |
|---|---|
| **Requirement Engineering (`re.*`)** | `re.*` evaluates requirements (statements, sets, validation against needs, traceability). When an architectural review notices a missing functional requirement, it records a delegation recommendation to `re.requirement-set-quality`, rather than creating an architectural finding. |
| **Software Design (`sd.*`)** | `sd.*` evaluates lower-level design details (database schemas, SQL DDL, REST API endpoints, internal class structures). `sa.*` evaluates macro-level service boundaries, communication protocols, and architectural styles. |
| **Modeling & Diagrams (`md.*`)** | `md.*` evaluates the syntactic and structural correctness of diagrams (UML, C4 Model, ERD, BPMN). `sa.*` evaluates the architectural decisions communicated by those diagrams. |
| **Software QA (`qa.*`)** | `qa.*` evaluates test strategy, testability, and test coverage. `sa.*` reviews evaluate architectural testability (independent service testing, contract testing), but delegate test-case design to `qa.test-design`. |
| **Delivery Readiness (`delivery-readiness`)** | **Cross-domain capability** (defined in `capabilities/delivery-readiness/CAPABILITY.md`). It aggregates results from Document Quality (`re`, `sa`, `sd`, `md`) and Feasibility & Risk (`fr`) against project Definition of Ready (DoR). **Neither `sa` nor `fr` implements Delivery Readiness.** |

---

## 5. Applicability and Preconditions

### 5.1 Pattern-Specific vs. Universal Skills
- **Pattern-Specific Architecture Skills (`sa.microservices`, `sa.ddd`, `sa.bff`, `sa.api-gateway`):**
  - **Applicability Condition:** Applied **only** when the specific architectural pattern or style is explicitly declared, proposed, or visibly utilized in the review package.
  - **Skip Condition:** If the project specifies a monolithic architecture, `sa.microservices`, `sa.bff`, and `sa.api-gateway` are marked **`Not Applicable`** with an explicit rationale citation. They must **never** be run dogmatically on every architecture document.
- **Universal Architecture Skills (`sa.distributed-systems`):**
  - Applied whenever a system involves multi-node communication, remote services, or distributed state.
- **Universal Feasibility Skills (`fr.technical-feasibility`, `fr.risk-assessment`):**
  - Applicable to all technical solution reviews when project context and constraints are supplied.

### 5.2 Distinguishing Not Applicable vs. Insufficient Evidence
- **`Not Applicable`:** The skill or criterion does not apply to the artifact by design or declared project choice (e.g., microservices checks on a declared monolithic architecture; BFF checks on a headless API-only service). Requires an explicit recorded rationale.
- **`Insufficient Evidence` (`Not Assessable`):** The skill or criterion is applicable, but the review package is missing necessary context (e.g., technical constraints not supplied, team profile omitted, SLA numbers missing). The agent must **never** guess missing facts or fabricate findings; it must emit a clarification request and mark the status `Not Assessable`.

---

## 6. Shared Rubrics & Output Schema Mapping

| Concept | Authoritative Owner | Schema / Enum Reference |
|---|---|---|
| Finding Severity | Shared Foundation Schema | `schemas/common/common-defs.schema.json#/$defs/Severity` (`critical`, `major`, `minor`, `info`) |
| Finding Confidence | Shared Foundation Schema | `schemas/common/common-defs.schema.json#/$defs/Confidence` (`high`, `medium`, `low`) |
| Finding Object | Core Agent (`artifact-reviewer`) | `schemas/runtime/finding.schema.json` |
| Risk Scoring & Level | Feasibility & Risk (`fr.risk-assessment`) | `schemas/runtime/risk.schema.json#/$defs/RatedValue` (`not-assessed` or `{value, method_ref}`) |
| Risk Object | Feasibility & Risk Domain | `schemas/runtime/risk.schema.json` (`R-*`) |
| Feasibility Verdict | Feasibility & Risk Domain | `schemas/runtime/feasibility-assessment.schema.json#/$defs/FeasibilityVerdict` (`feasible`, `conditionally-feasible`, `not-feasible`, `insufficient-evidence`) |
| Overall Review Verdict | Orchestrator / Report Synthesizer | `schemas/runtime/final-report.schema.json` |

---

## 7. Pilot Skill Selection (Phase 1)

In strict adherence to the **Pilot-First Implementation** guideline:
1. **Representative Architecture Skill:** [`sa.microservices`](skills/software-architecture/microservices/SKILL.md)
   - Demonstrates pattern-specific applicability, bounded context decomposition, database-per-service discipline, independent deployability, and architectural resilience.
   - Emits structured Findings under `schemas/runtime/finding.schema.json`.
2. **Representative Feasibility & Risk Skill:** [`fr.technical-feasibility`](skills/feasibility-risk-assessment/technical-feasibility/SKILL.md)
   - Demonstrates technical constraint compatibility, engineering capability evaluation, scalability execution viability, and feasibility dimension verdicts under `schemas/runtime/feasibility-assessment.schema.json`.
   - Distinguishes `Not Applicable` from `Insufficient Evidence` and emits early signals for project risks.

*Remaining skills in Domain 3 and Domain 6 will be implemented only in Phase 2 upon human review and approval of the pilot.*
