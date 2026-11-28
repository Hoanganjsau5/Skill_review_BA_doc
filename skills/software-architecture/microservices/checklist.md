# Microservices Architecture Review Checklist (`sa.microservices`)

This checklist provides operational review questions for evaluating software architecture documents against the criteria defined in [`criteria.yaml`](criteria.yaml).

| Criterion ID | Review Focus | Key Verification Question | Primary Rule | Default Severity |
|---|---|---|---|---|
| [`MSA-01`](criteria.yaml#MSA-01) | Service Cohesion & Boundaries | Is each microservice organized around a cohesive business capability rather than a horizontal technical tier? | `MSA-R001` | Major |
| [`MSA-02`](criteria.yaml#MSA-02) | Database-per-Service | Does each service strictly own its private datastore, with zero direct cross-service table access or shared database schemas? | `MSA-R002` | Critical |
| [`MSA-03`](criteria.yaml#MSA-03) | Independent Deployability | Can each microservice be built, tested, and released independently without requiring coordinated lockstep releases of other services? | `MSA-R003` | Major |
| [`MSA-04`](criteria.yaml#MSA-04) | Decoupled Communication | Does inter-service communication utilize decoupled protocols without deep synchronous blocking call chains ($\ge 4$ hops)? | `MSA-R004` | Major |
| [`MSA-05`](criteria.yaml#MSA-05) | Failure Isolation & Resilience | Are remote service calls protected by explicit timeouts, circuit breakers, and graceful fallback mechanisms to prevent cascading collapse? | `MSA-R005` | Major |
| [`MSA-06`](criteria.yaml#MSA-06) | Distributed Observability | Does the architecture mandate request correlation/trace ID propagation across network boundaries and standardized health probe endpoints? | `MSA-R006` | Minor |

---

## Applicability Quick Check
- [ ] **Architecture Style Gate:** Does the architecture document explicitly adopt or propose a microservices architecture?
  - If **No** (Monolith / Serverless single-tier): Mark Skill as **`Not Applicable`** (cite architectural style in rationale).
  - If **Yes**: Proceed with review.
- [ ] **Context Completeness Gate:** Are service inventories, communication diagrams, and data architectures provided?
  - If **No**: Report **`Insufficient Evidence` (`Not Assessable`)** and request missing architectural views; do not guess missing boundaries.
