# Technical Feasibility Review Method (`fr.technical-feasibility`)

This document defines the structured review procedure for executing the `fr.technical-feasibility` skill. All criteria and rules evaluated in this procedure are defined authoritatively in [`criteria.yaml`](criteria.yaml) and [`rules.yaml`](rules.yaml).

---

## 1. Procedure Overview

```mermaid
flowchart TD
    Step1["Step 1: Check Preconditions & Project Context"] --> ContextCheck{"Mandatory Context Present?"}
    ContextCheck -->|No| IE["Emit Insufficient Evidence & Request Context"]
    ContextCheck -->|Yes| Step2["Step 2: Constraint Reconciliation (TCF-01 / TCF-R001)"]
    Step2 --> Step3["Step 3: Team Capability & Complexity Fit (TCF-02 / TCF-R002)"]
    Step3 --> Step4["Step 4: Performance & Latency Feasibility (TCF-03 / TCF-R003)"]
    Step4 --> Step5["Step 5: External Integration Viability (TCF-04 / TCF-R004)"]
    Step5 --> Step6["Step 6: Technology Maturity & Support (TCF-05 / TCF-R005)"]
    Step6 --> Step7["Step 7: Blocker Analysis & Verdict Formulation (TCF-06 / TCF-R006)"]
```

---

## 2. Step-by-Step Execution

### Step 1: Check Preconditions & Project Context
1. Verify presence of required input context:
   - Proposed technical solution specification.
   - Project context `technical_constraints` (mandatory platforms, forbidden runtimes).
   - Project context `team_capabilities` (engineering skills, experience).
2. If mandatory context is absent:
   - Mark affected criteria as **`Not Assessable`**.
   - Formulate dimension verdict as **`insufficient-evidence`**.
   - Populate `unresolved_questions[]` specifying exactly what information is missing.
   - Do **NOT** fabricate assumptions or guess feasibility.

### Step 2: Constraint Reconciliation
1. Execute rule [`TCF-R001`](rules.yaml#TCF-R001) against criterion [`TCF-01`](criteria.yaml#TCF-01).
2. Diff proposed runtimes, frameworks, and hosting choices against project constraints.
3. If an explicit constraint is violated without an approved waiver, record a `Critical` finding.

### Step 3: Evaluate Engineering Capability & Complexity Fit
1. Execute rule [`TCF-R002`](rules.yaml#TCF-R002) against criterion [`TCF-02`](criteria.yaml#TCF-02).
2. Assess whether proposed architectural paradigms (e.g., custom event streaming, distributed transactions) match the team's documented competence.
3. If a major complexity gap exists without a training or consulting plan, record an `Issue`.

### Step 4: Audit Performance & Latency Feasibility
1. Execute rule [`TCF-R003`](rules.yaml#TCF-R003) against criterion [`TCF-03`](criteria.yaml#TCF-03).
2. Calculate the cumulative latency budget across synchronous network hops and persistence queries.
3. Compare against declared SLOs to detect mathematically unfeasible performance claims.

### Step 5: Audit External Integration Viability
1. Execute rule [`TCF-R004`](rules.yaml#TCF-R004) against criterion [`TCF-04`](criteria.yaml#TCF-04).
2. Evaluate external third-party API dependencies against published rate limits, timeouts, and network boundaries.
3. Flag synchronous bottlenecks that exceed external provider quotas.

### Step 6: Verify Technology Maturity & Active Support
1. Execute rule [`TCF-R005`](rules.yaml#TCF-R005) against criterion [`TCF-05`](criteria.yaml#TCF-05).
2. Check release versions and maintenance health of core third-party libraries. Flag experimental or abandoned packages.

### Step 7: Blocker Analysis & Feasibility Verdict Formulation
1. Execute rule [`TCF-R006`](rules.yaml#TCF-R006) against criterion [`TCF-06`](criteria.yaml#TCF-06).
2. Apply the authoritative verdict rules defined in `capabilities/feasibility-risk/CAPABILITY.md`:
   - **`not-feasible`:** If $\ge 1$ unresolvable blocker or constraint violation exists.
   - **`insufficient-evidence`:** If essential context was missing.
   - **`conditionally-feasible`:** If feasibility depends on unverified assumptions or pending spikes (list `conditions[]`).
   - **`feasible`:** If all criteria pass cleanly with verified evidence.
3. Emit dimension result for `technical-feasibility` in `feasibility-assessment` and any concrete defect Findings.
