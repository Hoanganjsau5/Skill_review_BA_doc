# Synthetic Walkthroughs — `sa.microservices`

This document provides detailed review walkthroughs demonstrating the evaluation of architecture documents using the criteria and rules defined in `sa.microservices`.

---

## Walkthrough 1: Detecting Shared Database Antipattern (`MSA-02` / `MSA-R002`)

### Context
A modern retail platform architecture document describes a migration to microservices. In Section 4 (Data Architecture), the document states:
> *"Order-Service and Inventory-Service connect to the shared `app_cluster_db`. To ensure instant inventory reservation, Order-Service executes direct `UPDATE` statements on the `inventory_items` table inside the order creation transaction."*

### Review Execution
1. The reviewer verifies that the declared architecture style is Microservices $\to$ `sa.microservices` is **Applicable**.
2. Executing rule `MSA-R002`: The reviewer maps datastore connections. It observes that `Order-Service` and `Inventory-Service` share `app_cluster_db` and that `Order-Service` directly queries and mutates tables owned by the inventory domain.
3. Anti-False-Positive Gate: Is this logical isolation on the same physical instance? No, both services read and write to the exact same table (`inventory_items`).
4. **Verdict:** `MSA-02: Issue (Severity: Critical, Confidence: High)`.
5. **Remediation Recommendation:** Decouple inventory persistence into a private datastore owned exclusively by `Inventory-Service`. Expose an `Inventory-Service` reservation API or publish an asynchronous `OrderPlaced` domain event handled via a Saga orchestration pattern.

---

## Walkthrough 2: Deep Synchronous Call Tree & Missing Circuit Breakers (`MSA-04`, `MSA-05`)

### Context
In Section 5.1 of an e-commerce architecture specification, the checkout workflow is described:
> *"When user clicks Submit Order, Web-BFF makes synchronous HTTP POST to Checkout-Service, which synchronously calls Promotion-Service, which synchronously calls Tax-Service, which synchronously calls Payment-Service. All calls use default HTTP connection timeouts without circuit breakers or fallback handlers."*

### Review Execution
1. Executing rule `MSA-R004` (Call Chain Depth):
   - Call chain hops: `Web-BFF` $\to$ `Checkout-Service` $\to$ `Promotion-Service` $\to$ `Tax-Service` $\to$ `Payment-Service`.
   - Total synchronous depth = 4 hops.
   - Result: Exceeds recommended threshold ($\le 2$ hops for user-facing synchronous execution).
   - **Verdict:** `MSA-04: Issue (Severity: Major)`.
2. Executing rule `MSA-R005` (Resilience & Failure Isolation):
   - Remote client configurations use default unbounded timeouts.
   - No circuit breaker or bulkhead isolation specified.
   - A slowdown in `Payment-Service` or `Tax-Service` will cause thread exhaustion across `Promotion-Service`, `Checkout-Service`, and `Web-BFF`.
   - **Verdict:** `MSA-05: Issue (Severity: Major)`.

---

## Walkthrough 3: Applicability Gate — Modular Monolith (`Not Applicable`)

### Context
An internal enterprise administration tool document specifies:
> *"The system is architected as a Modular Monolith deployed as a single unified executable container on AWS ECS. Internal modules communicate via in-memory method invocations within the same JVM process and share an optimized monolithic PostgreSQL database."*

### Review Execution
1. The reviewer executes Step 1 of `method.md`: Preconditions & Architectural Style Check.
2. The documented architecture is explicitly declared as a **Modular Monolith**.
3. Applying the Pattern-Specific Constraint: Microservice-specific evaluation criteria (`MSA-01` through `MSA-06`) do **not** apply to a monolithic architecture by design.
4. **Verdict:** All criteria evaluate to **`Not Applicable`** with recorded rationale: *"Project explicitly specifies a Modular Monolith; microservice decomposition, database-per-service, and remote communication criteria are not applicable."*
5. Zero false-positive findings are emitted.
