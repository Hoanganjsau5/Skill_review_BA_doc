# Synthetic Walkthroughs — `fr.technical-feasibility`

This document provides detailed review walkthroughs demonstrating the evaluation of technical feasibility using the criteria and rules defined in `fr.technical-feasibility`.

---

## Walkthrough 1: Fatal Constraint Violation (`TCF-01` / `TCF-R001` $\to$ `not-feasible`)

### Context
A banking client issues an architecture specification for a core transaction auditing system.
- **Project Context (`technical_constraints`):** *"Hosting Environment: Strictly On-Premise Air-Gapped Private Datacenter (Zero Public Internet Egress). Database: Oracle Database 19c Enterprise."*
- **Architecture Proposal:** In Section 3.1, the vendor architecture specifies:
  > *"The system delegates core search indexing and analytics to Google Cloud BigQuery, streaming events over public HTTPS endpoints, and uses Firebase Authentication for user credential validation."*

### Review Execution
1. The reviewer verifies that mandatory technical constraints are supplied $\to$ Step 1 passes.
2. Executing rule `TCF-R001` (Constraint Reconciliation Diff):
   - Constraint: Zero public internet egress, strictly air-gapped on-premise datacenter.
   - Proposal: Streaming data to Google Cloud BigQuery and Firebase Auth over public internet.
   - Diff result: Direct violation of the mandatory corporate isolation constraint.
3. Executing rule `TCF-R006` (Feasibility Verdict Synthesis):
   - The constraint violation represents a critical blocker that cannot be resolved without completely redesigning the search and authentication architecture.
4. **Findings Emitted:**
   - Finding on `TCF-01` (`Severity: Critical`, `Category: feasibility`).
5. **Dimension Verdict Formulated:**
   - `dimension`: `"technical-feasibility"`
   - `verdict`: `"not-feasible"`
   - `summary`: *"Critical blocker: proposed solution mandates public cloud egress (BigQuery, Firebase) which directly violates mandatory air-gapped on-premise hosting policy."*

---

## Walkthrough 2: Throughput Impossibility with Legacy Dependency (`TCF-03`, `TCF-04` $\to$ `not-feasible`)

### Context
An airline reservation portal architecture specifies:
- **Project SLO:** Target peak throughput = 500 order submissions per second; response time $\le 1000$ms.
- **Integration Flow:** Section 5.3 states:
  > *"Every checkout request synchronously queries the Legacy Mainframe SOAP API to verify credit limits. The mainframe gateway SLA guarantees a maximum throughput of 5 calls/sec with an average processing time of 800ms per request."*

### Review Execution
1. Executing rule `TCF-R003` (Performance Plausibility):
   - System requires 500 requests/sec.
   - The critical synchronous path relies on a single endpoint capable of handling at most 5 requests/sec.
   - Latency calculation: At peak volume, the queueing delay will approach infinity, causing 100% request timeouts.
2. Executing rule `TCF-R004` (External Integration Viability):
   - The external provider quota (5 calls/sec) is exceeded by a factor of $100\times$.
3. **Verdict:** `TCF-03: Issue (Major)`, `TCF-04: Issue (Major)`.
4. **Feasibility Verdict:** `not-feasible` until the synchronous dependency is replaced with an asynchronous credit check or a pre-authorized credit cache.

---

## Walkthrough 3: Context Completeness Safeguard (`insufficient-evidence`)

### Context
A review package contains a 15-page architecture proposal specifying a microservices topology using Go, gRPC, and Apache Cassandra. However, the client submitted an empty project context (no `technical_constraints`, no `team_capabilities`, and no infrastructure guidelines).

### Review Execution
1. The reviewer executes Step 1 of `method.md`: Precondition & Context Completeness Check.
2. Mandatory context (`technical_constraints`, `team_capabilities`) is missing.
3. Applying the Anti-Hallucination Safeguard (VR-FR-002):
   - The reviewer does **not** assume the client uses AWS or has senior Go developers.
   - Criteria `TCF-01`, `TCF-02`, and `TCF-06` are marked **`Not Assessable`**.
4. **Dimension Verdict Formulated:**
   - `dimension`: `"technical-feasibility"`
   - `verdict`: `"insufficient-evidence"`
   - `unresolved_questions`:
     - *"What are the mandatory hosting environments and compliance policies for this project?"*
     - *"What is the engineering team's current familiarity and operational experience with Go, gRPC, and Apache Cassandra?"*
5. Zero false-positive findings or fabricated claims are emitted.
