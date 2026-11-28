# Microservices Architecture Review Method (`sa.microservices`)

This document defines the structured review procedure for executing the `sa.microservices` skill. All criteria and rules evaluated in this procedure are defined authoritatively in [`criteria.yaml`](criteria.yaml) and [`rules.yaml`](rules.yaml).

---

## 1. Procedure Overview

```mermaid
flowchart TD
    Step1["Step 1: Check Preconditions & Applicability"] --> StyleCheck{"Microservices Style Declared?"}
    StyleCheck -->|No| NA["Emit Not Applicable Verdict & Stop"]
    StyleCheck -->|Yes| Step2["Step 2: Inventory & Boundary Extraction"]
    Step2 --> Step3["Step 3: Evaluate Data Encapsulation (MSA-02 / MSA-R002)"]
    Step3 --> Step4["Step 4: Evaluate Service Cohesion (MSA-01 / MSA-R001)"]
    Step4 --> Step5["Step 5: Audit Deployability & Communication (MSA-03, MSA-04)"]
    Step5 --> Step6["Step 6: Audit Resilience & Observability (MSA-05, MSA-06)"]
    Step6 --> Step7["Step 7: Synthesize Findings & Output Result"]
```

---

## 2. Step-by-Step Execution

### Step 1: Check Preconditions & Applicability
1. Inspect the architecture document's declared architectural style.
2. If the document describes a monolithic architecture, modular monolith, or standalone desktop application:
   - Mark the skill as **`Not Applicable`**.
   - Record the rationale: "Project specifies monolithic architecture; microservices evaluation criteria do not apply."
   - Terminate evaluation for this skill.
3. If microservices are specified, verify that service inventories, communication topology, and data stores are documented. If key sections are missing, record **`Not Assessable`** for affected criteria and raise clarification requests.

### Step 2: Inventory & Boundary Extraction
1. Extract the complete service catalog, mapping each service to its documented functional responsibilities.
2. Extract the inter-service communication matrix and data store topology.

### Step 3: Evaluate Data Encapsulation
1. Execute rule [`MSA-R002`](rules.yaml#MSA-R002) against criterion [`MSA-02`](criteria.yaml#MSA-02).
2. Trace datastore access paths: verify whether any service directly accesses the database, table, or schema of another service.
3. Check for cross-service relational joins or shared persistence instances without logical isolation.

### Step 4: Evaluate Service Cohesion
1. Execute rule [`MSA-R001`](rules.yaml#MSA-R001) against criterion [`MSA-01`](criteria.yaml#MSA-01).
2. Check for technical tier slicing (e.g., separate UI service, business logic service, data access service).
3. Check for multiple services competing for the same domain entity.

### Step 5: Audit Deployability & Communication Decoupling
1. Execute rule [`MSA-R003`](rules.yaml#MSA-R003) against criterion [`MSA-03`](criteria.yaml#MSA-03) to check for lockstep release mandates.
2. Execute rule [`MSA-R004`](rules.yaml#MSA-R004) against criterion [`MSA-04`](criteria.yaml#MSA-04) to measure synchronous request-response call chain depths. Flag call chains spanning $\ge 4$ synchronous hops.

### Step 6: Audit Resilience & Observability Prerequisites
1. Execute rule [`MSA-R005`](rules.yaml#MSA-R005) against criterion [`MSA-05`](criteria.yaml#MSA-05) to verify timeouts, circuit breakers, and bulkhead patterns on remote communication lines.
2. Execute rule [`MSA-R006`](rules.yaml#MSA-R006) against criterion [`MSA-06`](criteria.yaml#MSA-06) to check for correlation/trace ID propagation across network boundaries and standardized health probe endpoints.

### Step 7: Synthesize Findings & Output Result
1. Formulate findings conforming to `schemas/runtime/finding.schema.json`.
2. Each finding must cite:
   - Basis: `criterion_ref` referencing `sa.microservices@0.1.0#MSA-0x` or `MSA-R00x`.
   - Category: from profile `architecture-review` (`structure`, `consistency`, `completeness`, `quality-attribute-coverage`, `decision-rationale`).
   - Verbatim evidence and exact document locator.
   - Remediation guidance.
