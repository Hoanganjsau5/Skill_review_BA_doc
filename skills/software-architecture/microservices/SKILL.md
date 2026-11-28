---
asset_type: skill
skill_id: sa.microservices
name: Microservices Architecture
domain: software-architecture
version: 0.1.0
status: draft
applies_to: [architecture-document]
depends_on: []
sources:
  - { source_id: SRC-0012, version: "2014 (article)", sections: ["Characteristics of a microservice architecture (componentization, business capabilities, smart endpoints, decentralized data, design for failure)"] }
  - { source_id: SRC-0013, version: "2nd edition (2021)", sections: ["Service boundaries, independent deployability, database-per-service, resilience, integration patterns"] }
last_verified_at: null
verified_by: null
needs_reverification: false
supersedes: null
---

# Microservices Architecture (`sa.microservices`)

## 1. Purpose

This Skill evaluates the quality and soundness of a **Microservices Architecture specification** within software architecture documents. It answers the fundamental architectural review question: *does the proposed microservice design adhere to core microservice principles—such as bounded context alignment, independent deployability, decentralized data management, loose coupling, and failure isolation—without introducing distributed antipatterns like the "distributed monolith"?*

## 2. Scope

### 2.1 In Scope
- Service boundary decomposition against business capabilities and bounded contexts (`MSA-01`).
- Data encapsulation and adherence to the Database-per-Service pattern (`MSA-02`).
- Service autonomy, release decoupling, and independent deployability (`MSA-03`).
- Inter-service communication styles (synchronous vs. asynchronous, contract stability, avoiding deep synchronous call graphs) (`MSA-04`).
- Resilience patterns and failure isolation (bulkheads, timeouts, circuit breakers, fallback degradation) (`MSA-05`).
- Distributed observability prerequisites (correlation/trace IDs, centralized structured logging, health probes) (`MSA-06`).

### 2.2 Out of Scope
- **Strategic Domain-Driven Design modeling** (aggregate root boundaries, context maps, ubiquitous language) $\to$ `sa.ddd`.
- **Client-specific edge API aggregation** $\to$ `sa.bff`.
- **Centralized API gateway infrastructure and routing policies** $\to$ `sa.api-gateway`.
- **Deep distributed computing protocols** (consensus algorithms, Raft/Paxos, CAP theorem formal trade studies) $\to$ `sa.distributed-systems`.
- **Technical viability under organizational/timeline constraints** $\to$ `fr.technical-feasibility`.
- **Concrete technology framework fit** (e.g., Spring Boot vs. Go vs. Quarkus) $\to$ `fr.technology-fit`.
- **Hardware/cloud capacity sizing and IOPS quotas** $\to$ `fr.resource-infrastructure-constraints`.

## 3. Applicability and Preconditions

### 3.1 Applicability Conditions
- **Pattern-Specific:** This Skill is applied **only** when a microservices architecture style is explicitly declared, proposed, or visibly designed in the review package.
- **Skip Condition (`Not Applicable`):** If the architecture document explicitly specifies a monolithic architecture, a modular monolith, or a serverless function-only application without microservices concepts, this Skill returns **`Not Applicable`** with an explicit rationale citation. It must **never** be executed dogmatically on every architecture document.

### 3.2 Required Context
- An architecture document (`architecture-document`) containing:
  - Service inventory with stated responsibilities.
  - Component/service interaction diagrams or communication descriptions.
  - Data architecture overview (persistence strategy per service).

### 3.3 Distinction: Not Applicable vs. Insufficient Evidence
- **`Not Applicable`:** The project intentionally adopts a non-microservices architectural style (e.g., monolith, desktop client).
- **`Insufficient Evidence` (`Not Assessable`):** The project intends to use microservices, but the architecture document omits service interaction protocols, datastore mapping, or deployment strategy. The reviewer must **never** fabricate assumptions; it must report `Not Assessable` and request missing documentation.

## 4. Single Source of Truth Model

In accordance with system design constraints, knowledge is strictly partitioned:
- [`criteria.yaml`](criteria.yaml): Defines **WHAT** must be evaluated (`MSA-01` .. `MSA-06`).
- [`rules.yaml`](rules.yaml): Defines **HOW** violations are detected (`MSA-R001` .. `MSA-R006`).
- [`checklist.md`](checklist.md): Provides practical review questions referencing Criterion IDs.
- [`method.md`](method.md): Defines the multi-step review procedure referencing Criterion and Rule IDs.
- [`examples/`](examples/): Demonstrates application of criteria through golden test cases and walkthroughs.

## 5. Authoritative References

| source_id | Title | Version/Edition | authority_level | Verification / Access Note |
|---|---|---|---|---|
| `SRC-0012` | Martin Fowler & James Lewis — "Microservices: a definition of this new architectural term" | 2014 (article) | `industry-best-practice` | Public article. Foundational definition of microservice characteristics (business capabilities, smart endpoints, decentralized data, design for failure). |
| `SRC-0013` | Sam Newman — "Building Microservices" | 2nd edition (2021) | `industry-best-practice` | O'Reilly Media. Secondary-source / practitioner memory basis. Core patterns: service boundaries, independent deployability, database-per-service, resilience. |

## 6. Output Schema Mapping

- **Output Artifact:** Review Result (`schemas/runtime/review-result.schema.json`).
- **Findings:** Emitted under `schemas/runtime/finding.schema.json`:
  - `finding_id`: Pattern `^F-[A-Za-z0-9-]+$`
  - `basis.type`: `criterion` or `analysis-rule`
  - `basis.criterion_ref`: `{ owner_type: "skill", owner_id: "sa.microservices", owner_version: "0.1.0", item_id: "MSA-0x" }`
  - `category`: Must belong to profile categories (`completeness`, `clarity`, `consistency`, `structure`, `decision-rationale`, `quality-attribute-coverage`).
  - `severity`: Shared Foundation Schema (`critical`, `major`, `minor`, `info`).
  - `confidence`: Shared Foundation Schema (`high`, `medium`, `low`).
  - `evidence`: Minimum 1 excerpt with `ArtifactLocation`.

## 7. Review Procedure Overview

See [`method.md`](method.md) for the detailed step-by-step procedure.

## 8. Limitations & Documented Gaps

1. **Static Review Limitation:** Static architecture document reviews evaluate *declared intent and documented structures*; dynamic runtime behavior, performance profiling, and network latencies must be validated in pre-production staging.
2. **Foundation Stage:** System version 0.1.0; criteria and rules carry `validation.status: unvalidated` until automated runtime execution is available.
