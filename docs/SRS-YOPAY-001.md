# YoPay Digital Wallet System (Backend API)

**Software Requirements Specification (SRS)**  
Based on IEEE Std 830-1998 (Reaffirmed 2009), Annex A.5 (Feature-Based)

## Document Identification

| Document Attribute | Details |
| :--- | :--- |
| **Product Name** | YoPay Digital Wallet System (Backend API) |
| **Document Number** | SRS-YOPAY-001 |
| **Document Version** | 1.1 (Ready for Mentor Review) |
| **Date Prepared** | December 13, 2026 |
| **Document Status** | Ready for Review — Pending Mentor Review |
| **Author** | Endi Suwandi |
| **Reviewer (Technical Mentor)** | Haidar |
| **Reference Standards** | IEEE Std 830-1998 (Reaffirmed 2009), Annex A.5 & IEEE/EIA 12207.1 |

## Revision History

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 0.1 | December 2026 | Endi Suwandi | Prepared the initial draft of the YoPay SRS based on IEEE Std 830-1998. |
| 1.0 | December 12, 2026 | Endi Suwandi | Adjusted the scope for a Backend API portfolio project: added authentication/anti-BOLA and core transaction operations, closed idempotency gaps (payload conflicts & in-flight requests), defined an explicit state machine & verified reconciliation, added the financial data precision rule (DB-04), refined design constraints (3.5), and added the System Constraints Summary (A.3). |
| 1.1 | December 13, 2026 | Endi Suwandi | Aligned the full structure with IEEE Std 830-1998 Annex A.5 SRS conventions (document identification header, approval sheet, table of contents outline, detailed sub-feature numbering 3.2.x.1–3.2.x.3, sub-attributes 3.6.1–3.6.5, clause 3.7), refined the wording of 3.2.4, and fixed the table placement in Appendix A.2 and A.3. |

## Document Approval & Sign-Off

| Role | Name | Status | Date / Notes |
| :--- | :--- | :--- | :--- |
| Author (Developer) | Endi Suwandi | Submitted for Review | December 13, 2026 |
| Technical Reviewer (Mentor) | Haidar | Pending Review | - |

## Table of Contents

* [Document Identification](#document-identification)
* [Revision History](#revision-history)
* [Document Approval & Sign-Off](#document-approval--sign-off)
* [1. Introduction](#1-introduction)
  * [1.1 Purpose](#11-purpose)
  * [1.2 Scope](#12-scope)
  * [1.3 Definitions, Acronyms, and Abbreviations](#13-definitions-acronyms-and-abbreviations)
  * [1.4 References](#14-references)
  * [1.5 Overview](#15-overview)
* [2. Overall Description](#2-overall-description)
  * [2.1 Product Perspective](#21-product-perspective)
  * [2.2 Product Functions](#22-product-functions)
  * [2.3 User Characteristics](#23-user-characteristics)
  * [2.4 Constraints](#24-constraints)
  * [2.5 Assumptions and Dependencies](#25-assumptions-and-dependencies)
  * [2.6 Apportioning of Requirements](#26-apportioning-of-requirements)
* [3. Specific Requirements](#3-specific-requirements) *(Annex A.5, Feature-Based)*
  * [3.1 External Interface Requirements](#31-external-interface-requirements)
    * [3.1.1 User Interfaces](#311-user-interfaces)
    * [3.1.2 Hardware Interfaces](#312-hardware-interfaces)
    * [3.1.3 Software Interfaces](#313-software-interfaces)
    * [3.1.4 Communications Interfaces](#314-communications-interfaces)
  * [3.2 System Features](#32-system-features) *(each includes `.1` Feature Purpose, `.2` Stimulus/Response Sequence, and `.3` Functional Requirements)*
    * [3.2.1 Feature 1: Authentication, Authorization, and Wallet Management](#321-feature-1-authentication-authorization-and-wallet-management)
    * [3.2.2 Feature 2: Core Transaction Operations and Duplicate Prevention (Idempotency)](#322-feature-2-core-transaction-operations-and-duplicate-prevention-idempotency)
    * [3.2.3 Feature 3: Balance Consistency and Concurrency Control (ACID & Concurrency Control)](#323-feature-3-balance-consistency-and-concurrency-control-acid--concurrency-control)
    * [3.2.4 Feature 4: Transaction Status Lifecycle Management and Verified Recovery (State Machine)](#324-feature-4-transaction-status-lifecycle-management-and-verified-recovery-state-machine)
    * [3.2.5 Feature 5: Permanent Ledger and Transaction History (Immutable Double-Entry Ledger)](#325-feature-5-permanent-ledger-and-transaction-history-immutable-double-entry-ledger)
  * [3.3 Performance Requirements](#33-performance-requirements)
  * [3.4 Logical Database Requirements](#34-logical-database-requirements)
  * [3.5 Design Constraints](#35-design-constraints)
    * [3.5.1 Standards Compliance and Architectural Constraints](#351-standards-compliance-and-architectural-constraints)
  * [3.6 Software System Attributes](#36-software-system-attributes)
    * [3.6.1 Reliability](#361-reliability)
    * [3.6.2 Availability & Recoverability](#362-availability--recoverability)
    * [3.6.3 Security & Auditability](#363-security--auditability)
    * [3.6.4 Maintainability](#364-maintainability)
    * [3.6.5 Portability](#365-portability)
  * [3.7 Other Requirements](#37-other-requirements)
* [Appendix A: Supporting Information](#appendix-a-supporting-information)
  * [A.1 Problem-to-Requirement and Test Traceability Matrix](#a1-problem-to-requirement-and-test-traceability-matrix)
  * [A.2 TBD (To Be Determined) Resolution List](#a2-tbd-to-be-determined-resolution-list)
  * [A.3 System Constraints Summary](#a3-system-constraints-summary)

---

## 1. Introduction

This Software Requirements Specification (SRS) document is prepared following the framework and guidelines of IEEE Std 830-1998 (Reaffirmed 2009), with a feature-based organization of specific requirements (Annex A.5). It is tailored to the scale of a Backend API portfolio project so that it remains realistic to implement, test, and technically maintain in accordance with payment systems engineering standards.

### 1.1 Purpose

This SRS document aims to define—completely, consistently, and verifiably—all functional requirements, external interfaces, performance criteria, logical database requirements, design constraints, and quality attributes for the YoPay digital wallet Backend API service. This specification serves as a shared baseline for project scope agreement as well as a reference for technical design (TDD/RFC), implementation, and system testing.

### 1.2 Scope

The software product specified is YoPay, a backend digital wallet service designed to process core financial transactions reliably, provide clear transaction statuses, and ensure every balance movement is traceable. YoPay's primary focus is minimizing transaction status ambiguity during network disruptions or processing failures—particularly when a balance has been deducted or held while the final transaction status remains unconfirmed—so that users do not trigger risky duplicate resubmissions.

**The scope of YoPay includes:**

1. User authentication, account ownership authorization, and digital wallet management.
2. Core transaction operations: balance top-up (deposit via a simulated partner/payment gateway), wallet-to-wallet transfers, and payments/withdrawals.
3. Duplicate transaction request prevention (idempotency).
4. Balance consistency maintenance under atomic and concurrent transactions (ACID and concurrency control).
5. Explicit transaction status lifecycle management (state machine) and fund recovery through reconciliation/status confirmation.
6. Permanent ledger recording (immutable double-entry ledger) and auditable transaction history.

**Out of scope for this portfolio release:**

* Full regulatory compliance for electronic money issuers (such as e-KYC, statutory balance limits, AML/CFT reporting, and a Disaster Recovery Center).
* Full bi-temporal recording (bi-temporality / backdated ledger adjustments).
* Cross-node distributed locking (distributed expiring leases).
* A full-scale graphical user interface (clients may consist of API consumers or a minimal UI prototype).

### 1.3 Definitions, Acronyms, and Abbreviations

| Term / Acronym | Operational Definition in This Document |
| :--- | :--- |
| **ACID** | Atomicity, Consistency, Isolation, Durability; data storage transaction properties ensuring an entire sequence of mutations either succeeds completely or rolls back completely (all-or-nothing). |
| **Append-Only (Immutable)** | A record storage property that only permits adding new entries without allowing modifications or deletions of previously recorded historical entries. |
| **BOLA** | Broken Object Level Authorization; a security vulnerability in which an authenticated user can access or modify resources (such as wallets or transaction histories) belonging to another user. |
| **Concurrency Control** | A mechanism for controlling the execution of simultaneous transactions on the same account to prevent race conditions and double-spending. |
| **Double-Entry Ledger** | A paired accounting scheme that records every movement of funds as balanced debit and credit entries whose net difference always equals zero. |
| **Idempotency-Key** | A unique identifier included by the client in each transaction mutation request so that retries do not deduct the balance twice, but instead return the result of the initial request. |
| **In-Flight Request** | A transaction request that is still actively being processed by the system and has not yet reached a final outcome. |
| **Reversal Transaction** | A reversing transaction recorded as a new ledger entry to refund or correct a transaction without altering historical records. |
| **State Machine** | A transaction status transition model that restricts state changes strictly to valid paths and prohibits backward transitions from terminal states. |
| **TBD** | To Be Determined; a temporary placeholder for measurable parameters whose values have not yet been finalized and must be resolved prior to final testing per Subclause 4.3.3.1 of IEEE Std 830-1998. |

### 1.4 References

1. IEEE Std 830-1998 (Reaffirmed 2009): *IEEE Recommended Practice for Software Requirements Specifications*, IEEE Computer Society.
2. Digital Wallet Service Documentation: Official GoPay and DANA documentation regarding failed transaction scenarios with deducted balances, ambiguous transaction statuses, and refund timelines.
3. Consumer Protection Principles Reference: Bank Indonesia educational materials and Bank Indonesia Regulation No. 20/6/PBI/2018 on Electronic Money (as inspiration for history transparency and balance traceability principles).
4. OWASP API Security Top 10 (2023): Guidance on mitigating API security risks, specifically BOLA, Broken Authentication, and Mass Assignment.
5. Payment Systems Architecture Literature: Technical publications from the Stripe Engineering Blog (idempotency and retry handling), Modern Treasury Journal (24-hour `Idempotency-Key` retention and ledger integrity), and Formance (immutable double-entry ledgers and reversal transactions).

### 1.5 Overview

Section 2 outlines YoPay's product perspective, main product functions, user characteristics, general constraints, assumptions and dependencies, and apportioning of requirements. Section 3 details specific requirements following the feature-based template (Annex A.5 of IEEE Std 830-1998), covering external interfaces, five core features, performance requirements, logical database requirements, design constraints, quality attributes, and other requirements. Appendix A provides supporting information including the requirements traceability matrix, TBD resolution list, and System Constraints Summary.

---

## 2. Overall Description

### 2.1 Product Perspective

YoPay is a standalone digital wallet Backend API service operating as an intermediary between client applications (web, mobile, or a minimal UI prototype), an ACID-compliant transactional data store, and an external payment partner service (a simulated/sandbox payment gateway). Because distributed network communication is prone to disruptions—such as mid-process timeouts or lost responses—YoPay separates internal ledger finality from external transaction status confirmation.

### 2.2 Product Functions

At a high level, YoPay provides five core functional groups:

* **Authentication, Authorization, and Wallet Management:** Manages user registration, token-based access, wallet ownership protection (anti-BOLA), and wallet creation and balance inquiries.
* **Core Transaction Operations and Idempotency:** Handles top-ups (deposits), wallet-to-wallet transfers, and payments/withdrawals with `Idempotency-Key` validation to prevent duplicate balance deductions.
* **Balance Consistency and Concurrency Control:** Ensures every mutation executes atomically (all-or-nothing) and remains free from race conditions and double-spending during parallel requests.
* **Explicit State Management and Verified Recovery:** Tracks transaction state transitions strictly via a state machine and executes reversals only upon confirmed failure or expiration.
* **Permanent Ledger and Transaction History:** Records all fund movements in balance within an immutable double-entry ledger and exposes a transparent mutation history.

### 2.3 User Characteristics

* **End Users (Wallet Owners):** Consume YoPay services via client applications to top up, transfer funds, check balances, and monitor transaction statuses and histories clearly without needing to understand underlying network failure mechanics.
* **Auditors / System Administrators:** Verify ledger integrity, inspect mutation histories and reversal transactions, and review flagged or disrupted transactions (in this portfolio release, performed via read-only database/audit-log inspection rather than dedicated admin/auditor API endpoints).

### 2.4 Constraints

* **Regulatory Principle Inspiration (Not Full Compliance):** YoPay adopts transparency, status clarity, and audit-trail principles inspired by Bank Indonesia Regulation No. 20/6/PBI/2018 on Electronic Money. Full regulatory compliance (e.g., e-KYC, statutory balance caps, AML/CFT reporting, and a disaster recovery center) is outside the scope of this portfolio simulation.
* **No Silver Bullet:** No single mechanism guarantees zero failures; reliability must be achieved through a combination of idempotency, ACID transactions, concurrency control, a state machine, and an immutable ledger.
* **Limited Statistical Evidence:** Referenced GoPay, DANA, and Bank Indonesia sources confirm the real-world relevance of deducted-balance/pending-status scenarios, but do not provide statistical frequency data. Accordingly, the system must still be engineered to withstand network failures, duplicates, and concurrent load.

### 2.5 Assumptions and Dependencies

* Client applications are assumed to generate a unique `Idempotency-Key` for each new transaction, reuse it across retries, and apply client-side exponential backoff and random jitter.
* External payment partner integration uses a simulated/sandbox environment providing status notifications (webhooks) and a status inquiry endpoint.
* The system depends on a relational database supporting full ACID transactions and row-level locking.

### 2.6 Apportioning of Requirements

All requirements labeled `Essential` in Section 3 must be implemented and tested in YoPay's primary portfolio release. Advanced capabilities such as bi-temporal recording, cross-cluster distributed locking, and financial analytics are deferred to future iterations outside the primary release.

---

## 3. Specific Requirements

This section follows the feature-based template (Annex A.5 of IEEE Std 830-1998). Each requirement carries a unique identifier for traceability and a necessity ranking (`Essential`, `Conditional`, or `Optional` per Subclause 4.3.5.2 of IEEE Std 830-1998).

### 3.1 External Interface Requirements

#### 3.1.1 User Interfaces

YoPay focuses on serving as a Backend API. The system shall return structured API responses (consistent HTTP status codes, explicit transaction statuses, informative error messages, and mutation history payloads) enabling client applications or minimal UI prototypes to:

* Clearly distinguish between `PENDING`, `COMPLETED`, `FAILED`, and `REVERSED` transactions.
* Advise users not to resubmit a new transaction while a previous one remains `PENDING`.
* Display balance movements, including reversal entries, in chronological order.

#### 3.1.2 Hardware Interfaces

No specialized hardware interfaces are required for this YoPay specification.

#### 3.1.3 Software Interfaces

* **Database Interface:** YoPay shall interact with a relational data store supporting atomic ACID transactions, row/version concurrency control, and uniqueness constraints for idempotency.
* **Payment Partner Interface (Sandbox):** YoPay shall interact with an external payment partner API to initiate top-up requests, receive verified status notifications (webhooks), and query transaction statuses for reconciliation.

#### 3.1.4 Communications Interfaces

* Client-to-server communication shall use HTTP/HTTPS with JSON payloads.
* Every balance-mutating request shall support passing an `Idempotency-Key` header or parameter.
* The server shall return standard HTTP status codes along with retry guidance headers (such as `Retry-After`) during parallel request conflicts or rate limiting.

### 3.2 System Features

#### 3.2.1 Feature 1: Authentication, Authorization, and Wallet Management

##### 3.2.1.1 Feature Purpose

Ensures wallet operations are accessible only to legitimate account owners and prevents unauthorized cross-user access or modification.

##### 3.2.1.2 Stimulus/Response Sequence

1. **Stimulus:** A user registers and logs in via the API.
2. **Response:** The system validates credentials, issues an authentication token, and provisions an active digital wallet for the user.
3. **Stimulus:** A user requests balance info, transaction history, or initiates a transaction on a wallet ID.
4. **Response:** The system verifies identity and wallet ownership; if the wallet belongs to another user, the request is rejected.

##### 3.2.1.3 Functional Requirements

* **FR-AUTH-01 [Essential]:** The system shall provide user registration and authentication with passwords securely hashed using a strong algorithm.
* **FR-AUTH-02 [Essential]:** The system shall provision a digital wallet initialized with a zero balance for each registered user and expose an endpoint to check the current balance.
* **FR-AUTH-03 [Essential]:** The system shall verify resource ownership on every balance read, history read, and fund mutation request; attempts to access or modify another user's wallet shall be rejected with a forbidden status (anti-BOLA).
* **FR-AUTH-04 [Essential]:** The system shall validate all request inputs (including rejecting zero or negative amounts and unrecognized properties to prevent Mass Assignment).

#### 3.2.2 Feature 2: Core Transaction Operations and Duplicate Prevention (Idempotency)

##### 3.2.2.1 Feature Purpose

Defines YoPay's supported transaction operations while ensuring retries caused by network disruptions do not trigger duplicate balance deductions or credits.

##### 3.2.2.2 Stimulus/Response Sequence

1. **Stimulus:** A client submits a balance-mutating transaction (top-up, wallet-to-wallet transfer, or payment/withdrawal) with a unique `Idempotency-Key`.
2. **Response:** The system validates the key; if unseen, it executes the transaction and stores the response alongside a request payload fingerprint.
3. **Stimulus:** A network disruption prevents response delivery, and the client retries using the same `Idempotency-Key`.
4. **Response:** If the initial request is still in-flight, the system temporarily rejects without reprocessing; if completed with an identical payload, it returns the original response without re-mutating; if the payload differs, it rejects as a conflict.

##### 3.2.2.3 Functional Requirements

* **FR-TRX-01 [Essential]:** The system shall support three core balance-mutating operations: (a) balance top-up/deposit via the simulated payment partner, (b) wallet-to-wallet transfers between YoPay users, and (c) payments/withdrawals from a user's wallet.
* **FR-TRX-02 [Essential]:** The system shall require a unique `Idempotency-Key` on every balance-mutating transaction request; requests missing this key shall be rejected without modifying balances.
* **FR-TRX-03 [Essential]:** When a retry arrives with an identical `Idempotency-Key` and payload within the active retention window (at least 24 hours) after completion of the first request, the system shall return the original transaction result without performing another balance deduction or credit.
* **FR-TRX-04 [Essential]:** When an existing `Idempotency-Key` is reused with a different payload (e.g., different amount or recipient wallet), the system shall reject the request with a conflict error (HTTP 409 or 422) without modifying balances.
* **FR-TRX-05 [Essential]:** When an `Idempotency-Key` is received while the original request is still in-flight, the system shall temporarily reject it (HTTP 409 or 425) with a clear message and prohibit parallel mutation execution.
* **FR-TRX-06 [Essential]:** The system shall verify the authenticity of external payment partner webhooks and process them idempotently so duplicate notifications never credit a balance more than once.
* **FR-TRX-07 [Essential]:** During overload or transient conflicts, the system shall return appropriate HTTP status codes (e.g., 429 or 503) along with a `Retry-After` header so clients can schedule safe retry intervals.

#### 3.2.3 Feature 3: Balance Consistency and Concurrency Control (ACID & Concurrency Control)

##### 3.2.3.1 Feature Purpose

Preserves balance integrity during mid-process failures and when multiple transaction requests target the same wallet simultaneously.

##### 3.2.3.2 Stimulus/Response Sequence

1. **Stimulus:** Two or more valid transaction requests arrive concurrently for the same user wallet.
2. **Response:** The system serializes access to the target wallet balance using database concurrency control so sufficiency checks and deductions execute sequentially without race conditions.
3. **Stimulus:** Any step in a mutation sequence fails mid-execution.
4. **Response:** The ACID transaction rolls back all changes (all-or-nothing), keeping sender, receiver, and ledger records consistent.

##### 3.2.3.3 Functional Requirements

* **FR-BAL-01 [Essential]:** The system shall execute all balance updates and corresponding ledger entry inserts within a single atomic ACID transaction so every operation succeeds together or rolls back completely.
* **FR-BAL-02 [Essential]:** The system shall enforce concurrency control on transacting wallet accounts to prevent race conditions, double-spending, and negative balances under parallel requests.
* **FR-BAL-03 [Essential]:** The system shall verify balance sufficiency under concurrency protection before deducting or holding funds; insufficient balances shall be rejected without modifying the wallet.
* **FR-BAL-04 [Essential]:** For wallet-to-wallet transfers involving two accounts simultaneously, the system shall prevent deadlocks during concurrent reciprocal transfers.

#### 3.2.4 Feature 4: Transaction Status Lifecycle Management and Verified Recovery (State Machine)

##### 3.2.4.1 Feature Purpose

Prevents ambiguous transaction states by defining an explicit set of statuses, strict transition rules, and verified fund recovery for external transactions.

##### 3.2.4.2 Stimulus/Response Sequence

1. **Stimulus:** A transaction is created and begins processing (or funds are held pending external partner confirmation).
2. **Response:** The system records the transaction as `PENDING` and protects held funds from double use.
3. **Stimulus:** Internal processing finishes or external partner confirmation arrives (via webhook or status reconciliation check).
4. **Response:** The system transitions the status cleanly to `COMPLETED` or `FAILED`; if funds were held/deducted and failure or expiration is confirmed, funds are restored and the status updates to `FAILED` or `REVERSED`.

##### 3.2.4.3 Functional Requirements

* **FR-STS-01 [Essential]:** The system shall implement an explicit state machine for every transaction with valid states: `PENDING`, `COMPLETED`, `FAILED`, and `REVERSED`.
* **FR-STS-02 [Essential]:** The system shall enforce strictly valid state transitions:
  * `PENDING` → `COMPLETED` (transaction successfully confirmed).
  * `PENDING` → `FAILED` (transaction failed or canceled before completion, releasing any held funds).
  * `COMPLETED` → `REVERSED` (funds refunded via a reversal transaction after initial completion).

  Backward transitions from terminal states (`FAILED` or `REVERSED`) to any other state, as well as transitions from `COMPLETED` to `PENDING`/`FAILED`, shall be rejected.
* **FR-STS-03 [Essential]:** If an internal operation aborts mid-process due to a system error and is rolled back by the ACID transaction, the system shall ensure no balance is deducted and accurately reflect the failed status so it is safe to retry.
* **FR-STS-04 [Essential]:** For transactions dependent on external confirmation that exceed the `PENDING` wait threshold, the system shall NOT unilaterally refund funds without verification; it shall first trigger a status inquiry/reconciliation check with the partner (or confirm expiration) before executing a reversal and updating the status to `FAILED` or `REVERSED`.
* **FR-STS-05 [Essential]:** The system shall provide an endpoint to accurately query the current status of a transaction so clients always know whether it is `PENDING`, `COMPLETED`, `FAILED`, or `REVERSED`.

#### 3.2.5 Feature 5: Permanent Ledger and Transaction History (Immutable Double-Entry Ledger)

##### 3.2.5.1 Feature Purpose

Ensures every movement of funds is recorded in balance, cannot be silently altered, and remains readily auditable by users and auditors.

##### 3.2.5.2 Stimulus/Response Sequence

1. **Stimulus:** A balance-mutating transaction or reversal completes execution.
2. **Response:** The system records balanced debit and credit entries in an append-only ledger with UTC timestamps.
3. **Stimulus:** A user or auditor requests transaction history.
4. **Response:** The system returns a chronological list of mutations sourced from ledger records, including transaction statuses and linked reversal entries where applicable.

##### 3.2.5.3 Functional Requirements

* **FR-LED-01 [Essential]:** The system shall record every balance-affecting transaction in a double-entry ledger where total debits always equal total credits.
* **FR-LED-02 [Essential]:** The system shall prohibit updating (`UPDATE`) or deleting (`DELETE`) historical ledger records (append-only / immutable); any correction or refund shall be recorded as a new reversal transaction entry referencing the original transaction.
* **FR-LED-03 [Essential]:** Every ledger entry shall record a UTC timestamp (`created_at`) and original transaction reference to support chronological auditing and traceability.
* **FR-LED-04 [Essential]:** The system shall present chronologically ordered, paginated transaction history to authorized wallet owners, including status, operation type, mutation amount, and references to any linked reversal entries.
* **FR-LED-05 [Optional]:** Support for bi-temporal recording (bi-temporality) for backdated ledger adjustments is classified as optional for post-portfolio development.

### 3.3 Performance Requirements

* **PR-01 [Essential]:** `Idempotency-Key` storage and validation shall remain active for at least 24 hours from receipt of the initial request.
* **PR-02 [Essential]:** The maximum wait threshold for `PENDING` transactions before triggering automated status inquiry/reconciliation is defined as `[TBD — Transaction Reconciliation Timeout Threshold]` (see Appendix A.2).
* **PR-03 [Essential]:** The system shall handle at least `[TBD — Concurrent Load Test Target]` simultaneous parallel transaction requests on a single wallet during load testing with 0% balance anomalies (no double-spending or negative balances).

### 3.4 Logical Database Requirements

* **DB-01 [Essential]:** The database shall store user, wallet, transaction (including unique ID, `Idempotency-Key`, payload fingerprint, and state-machine status), double-entry ledger entry, and notification/status-change audit log entities.
* **DB-02 [Essential]:** Ledger integrity rules require that total debit entries minus total credit entries for every transaction strictly equal zero (balanced).
* **DB-03 [Essential]:** The ledger entity shall enforce permanent retention (append-only) with UTC timestamps (`created_at`) so all mutations and reversal transactions remain intact for auditing.
* **DB-04 [Essential]:** All monetary amounts and balances shall be stored using integer minor units (`BIGINT`) or fixed-precision decimals (`NUMERIC`); floating-point types (`FLOAT`/`DOUBLE`) are strictly prohibited to prevent rounding precision errors.

### 3.5 Design Constraints

#### 3.5.1 Standards Compliance and Architectural Constraints

* **CST-01 [Essential] (ACID Relational Storage):** Core transactional data storage shall use a Relational Database Management System (RDBMS) supporting full ACID transactions, uniqueness constraints, and row-level locking.
* **CST-02 [Essential] (API Interface Standard):** All YoPay services shall be exposed as JSON-based RESTful APIs documented with the OpenAPI specification for standardized testing.
* **CST-03 [Essential] (Partner Sandbox Environment):** External payment integrations shall operate in sandbox/simulation mode to enable repeatable testing without moving real funds.
* **CST-04 [Essential] (Portfolio Prototype Scope):** The system is architected as a single backend service (modular monolith) backed by one primary transactional database to remain aligned with portfolio scope and easily reproducible via containerization.

### 3.6 Software System Attributes

#### 3.6.1 Reliability

The effectiveness of the combined reliability mechanisms shall be proven through automated testing across four critical scenarios: duplicate requests (idempotency), parallel requests on the same account (concurrency), mid-process failures/status reconciliation, and webhook replays, yielding 0% duplicate balance deductions or credits.

#### 3.6.2 Availability & Recoverability

The system shall atomically recover from mid-process failures and resolve pending transactions via verified reconciliation without leaving ambiguous dangling states.

#### 3.6.3 Security & Auditability

All endpoints shall be protected against primary OWASP API Security risks (notably BOLA, Broken Authentication, Mass Assignment, and forged webhooks), and every balance change shall leave a permanent audit trail in the ledger.

#### 3.6.4 Maintainability

Operational policy parameters (such as the 24-hour `Idempotency-Key` retention window, rate limits, and reconciliation timeouts) shall be centrally configurable without altering core ledger balancing logic.

#### 3.6.5 Portability

YoPay's core service shall run consistently across development and testing environments via standard environment configuration and containerization.

### 3.7 Other Requirements

No additional functional or non-functional requirements exist beyond Clauses 3.1 through 3.6 in version 1.1. All measurable parameters marked `TBD` are tracked for resolution in Appendix A.2.

---

## Appendix A: Supporting Information

In accordance with Subclause 5.4 of IEEE Std 830-1998, this appendix provides the requirements traceability matrix (A.1), the TBD resolution list (A.2), and the cross-referenced System Constraints Summary (A.3).

### A.1 Problem-to-Requirement and Test Traceability Matrix

| Problem Element / Goal | Functional Requirement IDs | Constraint, DB & Perf IDs | Mandatory Test Verification Scenarios |
| :--- | :--- | :--- | :--- |
| Unauthorized access & core transaction operations | FR-AUTH-01 to FR-AUTH-04, FR-TRX-01 | CST-02, DB-04 | Positive tests for top-up/transfer/withdrawal and negative tests (BOLA, negative amounts, Mass Assignment) |
| Duplicate resubmission, overload & webhook replay risks | FR-TRX-02 to FR-TRX-07 | PR-01, CST-03 | Retry tests with identical `Idempotency-Key` (completed, in-flight, mismatched payload), 5x webhook replay with valid/forged tokens, and rate-limit/overload verification (`429`/`503` with `Retry-After`) |
| Balance consistency during failures or concurrent requests | FR-BAL-01 to FR-BAL-04 | CST-01, DB-02, DB-04, PR-03 | Parallel requests targeting 1 wallet and simultaneous reciprocal transfers; verify 0% double-spending, 0 deadlocks, exact final balances |
| Held balances / ambiguous final statuses | FR-STS-01 to FR-STS-05 | PR-02 | State-machine transition tests (including rejecting illegal transitions) and simulated reconciliation of `PENDING` transactions toward `COMPLETED`/`FAILED`/`REVERSED` |
| Transaction history traceability & ledger auditing | FR-LED-01 to FR-LED-04 | DB-01, DB-02, DB-03 | Audit debit = credit balance invariant, test rejection of historical entry edits/deletes, and verify history output + reversal links |
| Portfolio scope & reproducible deployment | All `Essential` FRs | CST-04 | Verify the single modular-monolith backend service and one primary transactional database start cleanly and pass automated tests via containerization |

### A.2 TBD (To Be Determined) Resolution List

Per Subclause 4.3.3.1 of IEEE Std 830-1998, each `TBD` parameter includes the reason it is currently unset, resolution action, owner, and target deadline:

| TBD ID | Reason Not Yet Determined | Resolution Action | Owner | Target Resolution |
| :--- | :--- | :--- | :--- | :--- |
| **PR-02** (Transaction Reconciliation Timeout Threshold) | A realistic simulation wait duration for `PENDING` transactions prior to triggering reconciliation has not yet been agreed upon | Agree on a simulated wait threshold (e.g., 30 seconds or 5 minutes for testing) with the mentor | Developer & Technical Mentor (Haidar) | Prior to implementation and failure-scenario integration testing |
| **PR-03** (Concurrent Load Test Target) | Parallel request count depends on local machine / test container specifications | Define a standard test figure (e.g., 20 to 50 simultaneous parallel transfer requests per wallet) in the test plan | System Developer | Prior to concurrency testing |
| **FR-TRX-07 / 3.6.4** (Rate Limit Threshold) | Maximum request rate limits per client/endpoint before returning HTTP `429` have not yet been finalized in Section 3.3 | Confirm threshold and window configuration (e.g., requests per minute per user/IP) with the mentor and document in the test plan | Developer & Technical Mentor (Haidar) | Prior to implementation and rate-limit testing |

### A.3 System Constraints Summary

In accordance with IEEE Std 830-1998, system constraints in the YoPay SRS are separated by level of detail and domain—spanning scope boundaries (Subclause 5.1.2 of IEEE Std 830-1998; Section 1.2 herein), macro general constraints (Subclause 5.2.4; Section 2.4 herein), data integrity constraints (Subclause 5.3.4; Section 3.4 herein), and technical design constraints (Subclause 5.3.5; Section 3.5 herein). The table below cross-references all constraints in one concise view without duplicating their primary definitions:

| Constraint Category | Section / ID Reference | Constraint Summary | Impact on Implementation & Testing |
| :--- | :--- | :--- | :--- |
| System Boundary (Scope) | 1.2 (Out of Scope) | Excludes full e-money regulatory compliance (e-KYC, statutory balance caps, AML/CFT, DRC), bi-temporality, distributed expiring leases, and full-scale graphical UI apps. | Limits portfolio release scope to the core Backend API and minimal client prototype so implementation remains achievable. |
| General & Empirical Constraints | 2.4 (Constraints) | 1. Adopts transparency and audit principles inspired by Bank Indonesia Reg. No. 20/6/PBI/2018 (not full compliance). 2. No silver bullet; reliability requires combining idempotency, ACID, concurrency control, a state machine, and an immutable ledger. 3. GoPay, DANA, and BI sources lack statistical frequency data, so resilience must still be tested under critical failure scenarios. | Establishes that system testing must cover network disruptions, duplicates, and concurrency holistically. |
| Design Constraints | 3.5 (CST-01 to CST-04) | CST-01: Must use an ACID-compliant RDBMS with uniqueness constraints and row-level locking. CST-02: Must expose a JSON RESTful API documented with OpenAPI. CST-03: External payment integration must run in sandbox/simulation mode without real funds. CST-04: Single modular monolith backend with one primary database, reproducible via containerization. | Binds technology choices, API format, deployment architecture, and sandbox testing during TDD and implementation. |
| Data Integrity Constraints | 3.4 (DB-02, DB-03, DB-04) | DB-02: Total debits minus total credits per transaction must equal zero. DB-03: Ledger records are permanent (append-only with UTC `created_at`); `UPDATE`/`DELETE` prohibited. DB-04: Monetary amounts and balances must use `BIGINT` or `NUMERIC`; `FLOAT`/`DOUBLE` strictly prohibited. | Guarantees financial arithmetic precision and audit-trail integrity in the database schema and ledger validation tests. |
