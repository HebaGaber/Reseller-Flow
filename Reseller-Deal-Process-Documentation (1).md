# Reseller Deal Process — Workflow Documentation

**Release:** 0.3 &nbsp;|&nbsp; **Audience:** Business users (Sales, Pre‑Sales, Operations, Finance, Management) and the technical/implementation team.

**Scope:** the **Deal / Opportunity** process end‑to‑end, plus the **POC Delivery** and **Service Delivery** execution flows. *Customer Onboarding* is described as a boundary block. **GWS deal flow is out of scope here** and documented separately.

---

## Table of Contents

- [1. Purpose & How to Read This Document](#1-purpose--how-to-read-this-document)
- [2. Glossary](#2-glossary)
- [3. End-to-End Map](#3-end-to-end-map)
- [4. General Rules & Platform Capabilities](#4-general-rules--platform-capabilities)
- [5. Roles & Responsibilities](#5-roles--responsibilities)
- [6. Customer Onboarding — Boundary Block](#6-customer-onboarding--boundary-block)
- [7. Deal Creation](#7-deal-creation)
- [8. Solution Building / Architecture](#8-solution-building--architecture)
- [9. Proof of Concept (POC) — Optional / Conditional](#9-proof-of-concept-poc--optional--conditional)
- [10. Proposal](#10-proposal)
- [11. Contract](#11-contract)
- [12. Order — Stage close & handoff to delivery](#12-order--stage-close--handoff-to-delivery)
- [13. Anytime Sub-Processes (event-triggered gates)](#13-anytime-sub-processes-event-triggered-gates)
- [14. Document Lifecycle — Generation, Management & Signature](#14-document-lifecycle--generation-management--signature)
- [15. Service Delivery & Agreement Lifecycle](#15-service-delivery--agreement-lifecycle)
- [16. Notifications & Alerts (cross-cutting)](#16-notifications--alerts-cross-cutting)
- [17. Approval Model — Types, Sequencing & Overrides](#17-approval-model--types-sequencing--overrides)
- [18. Documents & Their Approval Cycles](#18-documents--their-approval-cycles)
- [19. Field Specification by Stage](#19-field-specification-by-stage)
- [20. Process & Sub-Process Breakdown (Approvals & Documents)](#20-process--sub-process-breakdown-approvals--documents)
- [21. Appendix A — Approval Authority Matrices](#21-appendix-a--approval-authority-matrices)
- [22. Appendix B — System Status Reference](#22-appendix-b--system-status-reference)

---

## High-Level Process Map

The deal journey at a glance — **click a box** (or use the list below) to jump to that process.

```mermaid
flowchart LR
    OB["Customer Onboarding"] --> DC["Deal Creation"] --> SB["Solution Building"] --> POC["POC (optional)"] --> PR["Proposal"] --> PCL{{"POC closed (if ran)"}} --> CT["Contract"] --> OR["Order"] --> SD["Service Delivery"] --> RN["Commitment & Renewal"]
    ANY["Anytime Sub-Processes"] -. gates .-> DC
    ANY -. gates .-> SB
    ANY -. gates .-> PR
    click OB "#6-customer-onboarding--boundary-block"
    click DC "#7-deal-creation"
    click SB "#8-solution-building--architecture"
    click POC "#9-proof-of-concept-poc--optional--conditional"
    click PR "#10-proposal"
    click CT "#11-contract"
    click OR "#12-order--stage-close--handoff-to-delivery"
    click SD "#15-service-delivery--agreement-lifecycle"
    click RN "#15-service-delivery--agreement-lifecycle"
    click ANY "#13-anytime-sub-processes-event-triggered-gates"
    classDef stage fill:#E0E7FF,stroke:#4338CA,color:#111;
    classDef block fill:#eef,stroke:#88a,color:#111;
    class OB,DC,SB,POC,PR,CT,OR,SD,RN stage;
    class ANY block;
```

**Processes (click to open the detail):**
1. [Customer Onboarding](#6-customer-onboarding--boundary-block) — Marketing or Sales starts; **Operations** fills legal info and converts the lead to a Customer.
2. [Deal Creation](#7-deal-creation) — Sales (or Marketing) creates the deal; Sales Manager review, fund/discount gate, VRM registers on Google.
3. [Solution Building](#8-solution-building--architecture) — Pre-Sales: Customer Requirements → Engineering Recommendation → SOW (with PSF document where applicable).
4. [POC](#9-proof-of-concept-poc--optional--conditional) *(optional)* — paid proof of concept; POC SOW approval and a separate DAF-document approval.
5. [Proposal](#10-proposal) — Pre-Sales packages the proposal; GCP Manager → Support → Operations → Finance → Customer.
6. [Contract](#11-contract) — Pre-Sales generates & reviews; GCP Manager → Support → Operations (+ Finance only if changed from proposal) → VRM validation → CEO signature → Customer approval & signature.
7. [Order](#12-order--stage-close--handoff-to-delivery) — confirm PO; Finance-gated billing/project linking; handoff to delivery.
8. [Service Delivery](#15-service-delivery--agreement-lifecycle) — kickoff, implementation, commitment activation, consumption tracking, milestone invoicing → Commitment & Renewal.
9. [Anytime Sub-Processes](#13-anytime-sub-processes-event-triggered-gates) — Google Discount / PSF / DAF / Credits / iSolution Fund / Discount gates that fire across Deal Creation, Solution Building and Proposal and **must be resolved before Contract**.

*Gate to Contract:* if a **POC ran, its closure is mandatory** before the Contract phase.

See also: [Approval Model](#17-approval-model--types-sequencing--overrides) · [Documents & Approval Cycles](#18-documents--their-approval-cycles) · [Field Specification by Stage](#19-field-specification-by-stage) · [Process & Sub-Process Breakdown](#20-process--sub-process-breakdown-approvals--documents).

---

## 1. Purpose & How to Read This Document

This document describes how a reseller deal moves from creation to a signed order and into delivery: who acts at each step, what they edit, how the path branches, and how the platform supports each step (document generation, approvals, signature, and downstream systems).

Two rule sets govern the flow and are reconciled here:

- **Sequence / who‑does‑what** — follows the reseller platform's workflow.
- **Conditional branching / approval authority** — follows the Pre‑Sales & Pricing Policy, the Contract Approval & Signing Process, and Finance's workflow sign‑off.

Each process section contains: **Purpose & entry/exit**, **Roles**, **What is edited / generated**, **Conditional branching**, and a **Flow diagram**.

> The consolidated **approval model** (types, sequencing, and override rules) is in **§17**; a master list of **documents and their approval cycles** is in **§18**; a **per‑stage field specification** is in **§19**; and a **process → sub‑process breakdown** (approvals & documents on each) is in **§20**.

> **Decisions & open item:** confirmed decisions (contract routing, approval authority, margin enforcement, SOW approval) and the single remaining open question are recorded in §4.9.

---

## 2. Glossary

| Term | Meaning |
| --- | --- |
| **Deal / Opportunity** | The pursuit record from creation to order. Lives in the Deal form. |
| **Agreement** | The post‑sale contract lifecycle record (delivery, consumption, renewal). |
| **Lead / Customer** | A Lead is an unqualified prospect; a Customer is an onboarded entity. A deal can start from either. |
| **PS — Professional Services** | iSolution's own delivery/implementation labour, billed to the customer (rate cards, 50–60% minimum gross margin). |
| **SPF — Statement of Professional Fees** | The internal governance document/template that prices PS work. Not a fund. |
| **PSF — Google Professional Services Fund** | A Google partner fund offsetting PS cost. Needs Google approval and a Google request/payment number. |
| **DAF — Google Deal Acceleration Fund** | A Google partner fund applied to a deal. Needs Google approval and a Google request/payment number. |
| **iSolution Fund** | A company‑funded subsidy (internal approval only). |
| **Credits (Promo / Trial / Unlinked)** | Google billing credits applied to consumption. |
| **CUD / PAYG / Topup** | Commitment models: Committed Use Discount, Pay‑As‑You‑Go, prepaid Top‑up. |
| **VRM** | Role responsible for vendor (Google) registration of the deal, discounts and funds. |
| **Template / Placeholder** | A pre‑approved document layout whose fields are auto‑filled from the deal record (see §14). |
| **Customer Portal access** | A customer can be invited into the platform to review and decide on documents (see §4.6). |
| **e‑Signature** | Integrated electronic signing of approved documents (see §4.7). |
| **DMS — Google Drive** | The document management / storage layer for all generated and executed documents (§4.7). |
| **Odoo** | System of record for customer master data, orders, and invoicing (§4.8). |

---

## 3. End-to-End Map

The Deal process is a linear pipeline with **event‑triggered sub‑processes** that act as **gates**, followed by **delivery** (POC and service delivery).

```mermaid
flowchart LR
    OB[["Customer Onboarding<br/>Marketing → Sales → Operations"]]:::block
    OB --> DC["Deal Creation<br/>Sales"]
    DC --> SB["Solution Building / Architecture<br/>Pre-Sales"]
    SB --> POC{{"POC — optional<br/>Delivery"}}
    POC --> PR["Proposal<br/>Pre-Sales"]
    SB -. no POC .-> PR
    PR --> PCL{{"POC closed?<br/>mandatory if POC ran"}}
    PCL --> CT["Contract<br/>Sales / Operations"]
    CT --> OR["Order<br/>Operations / Finance"]
    OR --> SDEL["Service Delivery<br/>Delivery"]
    SDEL --> AGR["Commitment Tracking / Renewal<br/>Operations"]

    subgraph ANY["Anytime sub-processes (gates)"]
        direction LR
        GD["Google Discount — VRM to Google"]
        PSF["PSF — VRM to Google"]
        DAF["DAF — VRM to Google"]
        CR["Credits — Finance"]
        ISF["iSolution Fund — Internal"]
        ISD["iSolution Discount — Internal"]
    end
    ANY -. gates .-> DC
    ANY -. gates .-> SB
    ANY -. gates .-> PR

    classDef block fill:#eef,stroke:#88a,stroke-dasharray: 5 4;
    classDef sales fill:#DBEAFE,stroke:#2563EB,color:#111;
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef ops fill:#FDE68A,stroke:#B45309,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef delivery fill:#FBCFE8,stroke:#BE185D,color:#111;
    classDef internal fill:#D9F99D,stroke:#4D7C0F,color:#111;
    class DC,CT sales;
    class SB,PR preSales;
    class AGR ops;
    class OR,CR finance;
    class GD,PSF,DAF vrm;
    class POC,SDEL delivery;
    class ISF,ISD internal;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class PCL system;
```

**Color legend — every diagram colours each node by its actor; automated steps are grey (System):**

```mermaid
flowchart LR
    L1["Sales"]:::sales
    L2["Sales Manager"]:::salesMgr
    L3["Pre-Sales / Architect"]:::preSales
    L4["GCP Manager"]:::gcp
    L5["Operations"]:::ops
    L6["Finance"]:::finance
    L7["VRM"]:::vrm
    L8["Delivery / PM / Engineer"]:::delivery
    L9["Head of Ops / CEO"]:::authority
    L10["Customer"]:::customer
    L11["Google"]:::google
    L12["Internal (roles/tiered)"]:::internal
    L13["System (automated)"]:::system
    L14["Support / Managed Services"]:::support
    L15["Marketing"]:::marketing
    classDef marketing fill:#FFE4E6,stroke:#E11D48,color:#111;
    classDef sales fill:#DBEAFE,stroke:#2563EB,color:#111;
    classDef salesMgr fill:#C7D2FE,stroke:#4338CA,color:#111;
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef ops fill:#FDE68A,stroke:#B45309,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef delivery fill:#FBCFE8,stroke:#BE185D,color:#111;
    classDef authority fill:#FECACA,stroke:#B91C1C,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef google fill:#99F6E4,stroke:#0F766E,color:#111;
    classDef internal fill:#D9F99D,stroke:#4D7C0F,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    classDef support fill:#FAE8FF,stroke:#A21CAF,color:#111;
```


**System stage labels:** `LEAD → DEAL → SOLUTION BUILDING → PROPOSAL → CONTRACT → ORDER STAGE`.

---

## 4. General Rules & Platform Capabilities

These rules apply across **all** stages. Stage sections reference them rather than repeating them.

### 4.1 Approval authority is tiered
- **Within guideline** — margins that meet policy minimums are approved at line/regional manager level.
- **Exceptions** — escalate to Head of Operations (Tier 1) or CEO (Tier 2), per the matrices in Appendix A.
- **Send‑back is universal** — every approval in the system offers **Approve** or **Send Back** (with a comment, returning the item to the author for rework). The **only exception is a Google approval**, which is terminal — **Approve or Reject**, with no send‑back (full detail in §17).

### 4.2 Payment terms are standardized
- **Standard by default** — payment terms are system‑assigned.
- **Sales cannot change them** — any exception is handled exclusively through Finance, via a defined exception path with its own approval.

### 4.3 Support & licensing rules
- **Support is mandatory and channel‑initiated** — it must run through us to capture the revenue.
- **No split licenses** — a deal/quote cannot be split across licenses to restructure pricing.
- **Funds bridge pricing gaps** — Google discounts, PSF, DAF, and credits are used instead of discounting protected line items.

### 4.4 Margin & cost‑sheet confidentiality
- **Margin is confidential to Pre‑Sales** — Sales receives an uneditable (PDF) proposal with a margin summary only, never the detailed margin.
- **The cost sheet is confidential** — it is visible to Pre‑Sales and Finance only; it is never exposed to the customer, and Sales never sees its detail.
- **The cost sheet is associated to both the proposal and the contract** — the same approved cost sheet (with all approvals attached) is linked to the proposal and carried through to the contract, so commercial terms stay consistent from quote to signature.

### 4.5 System‑generated documents (templates & placeholders)
Documents are **not authored free‑hand**. The platform holds an approved **template** for each artifact (Proposal, Cost Sheet, SOW, Engineering/Customer Recommendation, POC documents, Contract, SPF). When a document is requested, the system **instantiates the template and fills its placeholders from the deal record** — customer details, selected SKUs/resources, pricing, payment terms, dates, and scope. This guarantees consistency, prevents omissions, and keeps commercial terms aligned with the data already approved on the deal. Manual overrides follow the same exception‑approval rules as the underlying data.
- **Release note:** full document auto‑generation **requires the templates to be updated/finalised first**, so it is planned for the **release after the full workflow automation** (see §4.9).

### 4.6 Customer participation (platform invitation)
The **customer can be invited into the platform** to participate directly. They review the generated documents and record a decision — **Approve** or **Send Back** (with comments) — against the proposal, SOW, POC documents, and contract. Customer decisions are captured on the document record and drive the next workflow step.

### 4.7 Document management & e‑signature
- **Google Drive is the DMS** — every generated draft and executed document is stored and version‑managed there.
- **Signature (current)** — the customer's signed contract is **uploaded/attached** to the record (fields: *Signed by customer*, *Signed Contract*) and filed to the DMS.
- **e‑Signature — FUTURE feature** — integrated in‑platform e‑signature is planned; until it ships, signing is handled by uploading the signed document.

### 4.8 Odoo integration (downstream system of record)
- **Customer source of truth** — the customer master and account assignment reconcile to Odoo.
- **Orders & invoicing** — on Order, the deal's order and invoicing records sync to Odoo; the Order → Invoice → PO flow is owned there.
- **Interim link** — until full integration is live, an order‑number field links the deal to its Odoo order.
- **Release note:** the **Odoo integration is planned for the next release**; until then the interim order‑number field is used.

### 4.9 Decisions & roadmap
**Decisions (confirmed):**

1. **Contract routing** — after proposal acceptance, **Pre‑Sales generates & reviews the contract**, then **GCP Manager → Support → Operations**, with **Finance included only when the contract changes something from the accepted proposal** → **VRM validation → CEO signature → customer approval & signature** (e‑signature is a future feature, §4.7).
2. **Approval authority** — there is **no separate COO gate; COO authority equals CEO**. Tiers are: **line/regional manager → Head of Operations → CEO**.
3. **Margin** — policy margin minimums are **enforced by the system**: a below‑minimum margin is blocked and routed to the exception authority (not merely recorded).
4. **SOW** — the **customer must approve the SOW** (customer approval stays part of Solution Building, §8.3).

**Roadmap (future releases):** template‑based document auto‑generation (after the full workflow automation), Odoo integration, and integrated e‑signature.

**Open question (to confirm):**

5. **Billing‑ID / Project‑ID creation — who approves?** Which role approves creation of billing IDs and project IDs, and linking a project to a billing ID, at Order?

---

## 5. Roles & Responsibilities

| Role | Responsibility |
| --- | --- |
| **Marketing** | Captures raw leads; hands qualified leads to Sales. |
| **Sales** | Owns the deal; enters commercial info; submits for approval; faces the customer. Cannot set payment terms (§4.2). |
| **Sales Manager (line/regional)** | First internal gate; approves margins that are within guideline (§4.1). |
| **Pre‑Sales / Pre‑Sales Manager** | Builds solution/architecture, SOW, cost sheet, proposal; protects margin; reviews technical content. The **Pre‑Sales Manager assigns queued tasks** (or Pre‑Sales self‑picks from the queue) and may **assign a shadow Pre‑Sales**. |
| **VRM** | Registers the deal/discounts/funds with Google; engaged before a POC when a DAF is flagged (§9); validates before contract execution; opens delivery and claims funds. |
| **GCP Manager** | Reviews GCP scope/SKUs and solution blueprint; checkpoint before Finance on documents. |
| **Support / Managed Services** | Reviews the Support and Managed‑Services scope, pricing, bundles and terms on the **proposal and contract**; confirms support is channel‑initiated and correctly bundled. |
| **Operations / Operations Manager** | Converts a qualified lead into a Customer (fills legal info) at onboarding; reviews proposal/contract operationally; default approver for contracts that match the proposal; receives the signed handoff package. |
| **Delivery Manager / Project Manager** | Owns POC delivery and service delivery execution; milestones, acceptance, timeline. |
| **Finance** | Verifies credits landed on billing; approves payment‑term exceptions; approves scope‑changed contracts; gates billing‑ID linking; signs off proposals; milestone invoicing. |
| **Head of Operations / CEO** | Tiered exception approvers (Appendix A); CEO is the contract signatory and the final override authority (§17.3). |
| **Customer** | Invited into the platform to Approve / Send Back documents, e‑sign, and accept delivery milestones (§4.6–4.7). |
| **PMO / Legal** | Contract‑review participants (timeline, compliance) where the contract policy applies. |

---

## 6. Customer Onboarding — *Boundary Block*

- **Roles** — Marketing → Sales → Operations. No finance engagement.
- **Flow** — onboarding can start **either from Marketing** (Marketing captures the lead and hands it to Sales) **or directly from Sales** (Sales identifies the prospect, independent of Marketing). In both cases Sales hands it to Operations, and **Operations fills the legal information and converts the lead into a Customer.**
- **What is edited** — lead details (name, domain, region, industry/sector, contacts); Operations adds the legal info (legal name, iSolution entity) and converts to a **Customer** (reconciled to Odoo, §4.8).
- **Exit** — a Customer record exists and is attachable to a new deal.

```mermaid
flowchart LR
    M[Marketing-initiated: captures lead - Marketing] --> S[Review & hand off - Sales]
    SD[Sales-initiated: identifies prospect - Sales] --> S
    S --> O[Fill legal info + convert lead to customer - Operations]
    O --> Ready([Customer ready for Deal Creation - System])
    classDef marketing fill:#FFE4E6,stroke:#E11D48,color:#111;
    classDef sales fill:#DBEAFE,stroke:#2563EB,color:#111;
    classDef ops fill:#FDE68A,stroke:#B45309,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class M marketing;
    class SD,S sales;
    class O ops;
    class Ready system;
```

---

## 7. Deal Creation

**Purpose:** create the deal and pass it through an internal **registration gate** before it is worked as a real opportunity. Most heavily branched stage, because every "anytime" fund/discount is checked here.

**Roles:** Sales (owner — can initiate the deal directly), Marketing (optional initiator), Sales Manager, VRM, exception approver.

**Entry:** a deal can be initiated **by Marketing** (lead handed to Sales) **or directly by Sales** (independent of Marketing).

**What is edited**
- **Deal Info** — customer/lead, project, region, budget & budget type, product, deal type, source, iSolution entity, third party, expected revenue, close date, public‑tender flag, team.
- **SKUs / GCP Financials & Targets** — selected SKUs, GCP resource costs (priced from the catalog), commitment model (CUD/PAYG), monthly targets.
- **MS & Support / PS** — inclusion of Managed Services, Support type, PS — or a recorded reason for omission.
- **Google Registration (VRM)** — SKU categories, Google DR/opportunity numbers, any requested Google discount.

**Conditional branching**
- **Mandatory components** — every deal includes One‑Time PS Fees and a GCP Support contract as separate lines. Missing either → CEO. Small deal under USD 50,000 may waive → Head of Operations.
- **Discount / fund gate** — if any iSolution discount, iSolution fund, GCP fund, DAF fund, or Google requested discount is pending, the deal routes to the tiered exception gate (§4.1) before registration.
- **Send‑back** — any gate may return the deal to Sales (or to Marketing if Marketing initiated).

```mermaid
flowchart TD
    M[Marketing-initiated: lead handed to Sales - Marketing] --> SP[Completes deal info - Sales]
    SD([Sales-initiated: deal created directly - Sales]) --> SP
    SP --> SM[Review - Sales Manager]
    SM -->|Send back| SP
    SM -->|Approve| GATE{Discount / fund pending? - System}
    GATE -->|Yes| EXC[Exception gate tiered - Head of Ops/CEO]
    GATE -->|No| VRM[Google deal registration - VRM]
    EXC -->|Reject| SP
    EXC -->|Approve| VRM
    VRM -->|Send back| SM
    VRM --> NEED{Further fund / Google discount pending? - System}
    NEED -->|Yes| EXC2[Exception gate tiered - Head of Ops/CEO]
    NEED -->|No| REG([REGISTERED → Deal Qualification - System])
    EXC2 -->|Approve| REG
    EXC2 -->|Reject| SP
    classDef marketing fill:#FFE4E6,stroke:#E11D48,color:#111;
    classDef sales fill:#DBEAFE,stroke:#2563EB,color:#111;
    classDef salesMgr fill:#C7D2FE,stroke:#4338CA,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef authority fill:#FECACA,stroke:#B91C1C,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class SD,SP sales;
    class M marketing;
    class SM salesMgr;
    class VRM vrm;
    class EXC,EXC2 authority;
    class GATE,NEED,REG system;
```

---

## 8. Solution Building / Architecture

**Purpose:** turn the qualified deal into a technical solution and the costing that protects margin. **Entry:** registered (qualified) deal. **Exit:** approved architecture, locked confidential cost sheet, and an approved SOW — ready to propose.

**Roles:** Pre‑Sales / Solution Architect (lead), Pre‑Sales Manager, GCP Manager, Engineer, Pre‑Sales (prepares PSF document), GCP Manager & VRM (review PSF), Sales (send to customer), Customer (requirements & SOW approval, §4.6).

Solution Building runs as **three sequential steps**: **8.1 Customer Requirements → 8.2 Solution Architecture → 8.3 Statement of Work (SOW)**. Each step must complete before the next begins, so every layer builds on an agreed baseline. The **customer approves the SOW** (decided — §4.9).

**Task assignment:** when the deal reaches Pre‑Sales the task **enters the Pre‑Sales queue**, from which it can be **picked up by a Pre‑Sales engineer** or **assigned by the Pre‑Sales Manager**. The Pre‑Sales Manager can also **assign a shadow Pre‑Sales** (a second engineer who shadows the work).

### 8.1 Step 1 — Customer Requirements

**Purpose:** capture and document the customer's business and technical requirements as the **high‑level baseline** the solution will be built on.

**Who:** Pre‑Sales (lead) with Sales (commercial context) and GCP Manager (technical input); the **Customer** provides and validates the requirements.

**What is generated:** a **Requirements Document** (from template, §4.5) covering business objectives; functional and non‑functional requirements; in‑scope workloads/services; constraints (compliance, region, data residency); assumptions; current‑state inputs; and success criteria.

**Activities**
- Run discovery sessions / workshops with the customer.
- Capture and classify requirements (must‑have vs. nice‑to‑have) and dependencies.
- Flag early any need for a **POC, DAF, or other fund** so the VRM can be engaged in parallel (§9, §13).

**Review & branching**
- **Pre‑Sales Manager** reviews the requirements for completeness.
- **Mandatory customer approval** of the requirements baseline (§4.6) — the customer **must Approve** before the architecture is built.
- Gaps or a Send Back → return to discovery.

**Exit:** an agreed, high‑level requirements baseline.

### 8.2 Step 2 — Solution Architecture

**Purpose:** design the target architecture that satisfies the agreed requirements, and produce the costing that protects margin.

**Who:** Pre‑Sales / Solution Architect + Engineer; **GCP Manager** (blueprint review); Pre‑Sales Manager and Finance (cost sheet).

**What is generated**
- **Engineering Recommendation / solution blueprint** (from template, §4.5) — target architecture covering the landing‑zone (networking, security, operations), compute (N2/E2/N4/N2D/G2), managed databases & storage, backup & DR, and data analytics; resource sizing; SKU mapping; commitment model (CUD/PAYG); migration approach; and risks.
- **Cost Sheet** — built and validated for pricing. The cost sheet is **confidential** (Pre‑Sales/Finance only) and will be **associated to both the proposal and the contract** (§4.4).
- Optional **Customer Recommendation** — a customer‑facing summary of the proposed architecture.

**Activities**
- Map requirements → services/SKUs; size resources; price the resources.
- Set margins against policy minimums.

**Review & branching**
- **Reviewers:** **Pre‑Sales Manager** approves, then **GCP Manager** approves the engineering recommendation; either can send it back for rework.
- **Margin (GCP 12%)** is **system‑enforced** on the cost sheet; financial sign‑off occurs at **Proposal** (§10).

**Exit:** approved architecture and a locked, approved (confidential) cost sheet.

### 8.3 Step 3 — Statement of Work (SOW)

**Purpose:** consolidate the agreed requirements and approved architecture into a formal **SOW** — the scope, deliverables, timeline, responsibilities, and acceptance criteria — for approval.

**Who:** Pre‑Sales (author), GCP Manager / Operations (internal review), **Customer** (approval, §4.6).

**What is generated:** the **SOW** (from template, §4.5) — scope & deliverables; phases/milestones & timeline; responsibilities (RACI); assumptions & exclusions; acceptance criteria; dependencies; and links to the approved architecture and cost sheet.

**Review & branching**
- **Reviewers:** **Pre‑Sales Manager** → **GCP Manager** → **Sales** (Approve & send to customer) → **Customer** (Approve / Send Back via the platform, §4.6); Send Back loops to Pre‑Sales.
- **PSF document (separate — only when a PSF applies):** **Pre‑Sales prepares** the PSF document → **GCP Manager approves** → **VRM reviews** → it is **shared with the customer** and submitted for the **Google decision** (Approve / Reject; rejection → re‑cost without PSF or escalate).
- A **signed SOW is mandatory** before POC delivery (§9.2) and forms part of the Order handoff package (§12).

**Exit:** approved (and where required, signed) SOW; the solution is **locked → Proposal**.

```mermaid
flowchart TD
    A([Deal qualified - System]) --> RC[Receive task in queue - Pre-Sales Mgr]
    RC --> AS{Pick or assign - Pre-Sales Mgr / Pre-Sales}
    AS -->|Picked by Pre-Sales| DOC[Stage 1: Document customer requirements - Pre-Sales]
    AS -->|Assigned by Pre-Sales Manager| DOC
    AS -.->|Optional shadow - Pre-Sales Mgr| SH[Shadow Pre-Sales]
    SH -.-> DOC
    DOC --> A1[Approve - Pre-Sales Mgr]
    A1 --> A2{Approve - Customer}
    A2 -->|Send back| DOC
    A2 -->|Approve| ENG[Stage 2: Engineering recommendation - Pre-Sales]
    ENG --> B1[Approve - Pre-Sales Mgr]
    B1 --> B2[Approve - GCP Manager]
    B2 -->|Send back| ENG
    B2 --> SOW[Stage 3: SOW + PSF/Credits/CUDs/Google discount/iSolution/POC/Service Delivery info - Pre-Sales]
    SOW --> C1[Approve - Pre-Sales Mgr]
    C1 --> C2[Approve - GCP Manager]
    C2 --> C3{PSF on this deal? - System}
    C3 -->|Yes - separate PSF document| PSF[Prepare PSF document - Pre-Sales]
    PSF --> PGCP[Approve PSF document - GCP Manager]
    PGCP --> PVRM[Review PSF document - VRM]
    PVRM --> PG{PSF decision - Google}
    PG -->|Approved| SND
    PG -->|Rejected| PREJ[Re-cost without PSF or escalate - Pre-Sales]
    PREJ --> SOW
    C3 -->|No| SND
    SND[Approve & send to customer - Sales]
    SND --> C4{Approve - Customer}
    C4 -->|Send back| SOW
    C4 -->|Approve| E([Solution locked → Proposal - System])
    classDef sales fill:#DBEAFE,stroke:#2563EB,color:#111;
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef google fill:#99F6E4,stroke:#0F766E,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class RC,AS,SH,DOC,A1,ENG,B1,SOW,C1,PSF,PREJ preSales;
    class B2,C2,PGCP gcp;
    class PVRM vrm;
    class PG google;
    class SND sales;
    class A2,C4 customer;
    class A,C3,E system;
```

> **Reviewers per stage:** **Stage 1 – Customer Requirements:** Pre‑Sales Manager → Customer. **Stage 2 – Engineering Recommendation:** Pre‑Sales Manager → GCP Manager. **Stage 3 – SOW:** Pre‑Sales Manager → GCP Manager → Sales (send to customer) → Customer. If a **PSF** applies, a **separate PSF document** is **prepared by Pre‑Sales**, **approved by GCP Manager**, **reviewed by VRM**, then **shared with the customer** and sent for the **Google decision**. The **GCP margin minimum (12%)** is **system‑enforced** on the cost sheet; financial sign‑off occurs at Proposal (§10).

---

## 9. Proof of Concept (POC) — *Optional / Conditional*

**Purpose:** a short, **paid**, narrowly‑scoped engagement (not a free trial). Runs only when the deal requires it. The POC has two parts: **approval** (9.1) and **delivery** (9.2).

**Roles:** Pre‑Sales, GCP Manager, **VRM**, Delivery/Project Manager, Customer, plus the policy approver by tier.

**Key rule — VRM gating:** when a **DAF** is flagged on the opportunity, **VRM must be engaged before the POC starts**, so the spend can be claimed from Google.

### 9.1 POC approval

**What is generated / edited**
- **POC Info** — planned start/end, planned budget, planned GCP budget, PS discount (if any).
- **POC scope document (POC SOW) + POC Cost Sheet** — generated from templates (§4.5); a signed SOW is mandatory.
- **POC Funds (DAF / Credits)** and, where a DAF applies, a **DAF document prepared by Pre‑Sales** for Google.

**POC SOW approval**
- The POC scope document / **POC SOW** is approved in sequence: **Pre‑Sales Manager → GCP Manager → tier approval → Customer**.
- **Tier approval (standard approval):** **Tier 1** (total cost ≤ USD 10,000 **and** ≤ 2 weeks) → **Head of Operations**; **Tier 2** (over USD 10,000 **or** over 2 weeks) and **Free POC** (cost = 0) → **CEO**.
- The **Customer must approve and sign the POC SOW** before delivery.

**DAF document approval (separate — only when a DAF applies)**
- If the POC carries a **DAF**, the **DAF document has its own approval cycle**, separate from the POC SOW: **Pre‑Sales prepares** the DAF document → **GCP Manager approves** → **VRM reviews** → it is **shared with the customer** → **Google decision** (Approve / Reject), with the Google Fund Request # / payment number recorded.
- Both the **POC SOW** and the **DAF document** must clear before POC delivery; a DAF rejection → re‑cost without the DAF or escalate.

```mermaid
flowchart TD
    A([POC required? - Sales/Pre-Sales]) -->|No| Skip([Skip to Proposal])
    A -->|Yes| SCOPE[Prepare POC scope document, POC cost sheet & SOW - Pre-Sales]
    SCOPE --> PM[Approve POC SOW - Pre-Sales Mgr]
    PM --> GCPa[Approve POC SOW - GCP Manager]
    GCPa --> T{POC tier - System}
    T -->|Tier 1: <=10k and <=2wk| HO[Standard approval - Head of Operations]
    T -->|Tier 2 / Free POC| EX[Approval - CEO]
    HO --> CUS{POC SOW approval and signature - Customer}
    EX --> CUS
    CUS -->|Send back| SCOPE
    CUS -->|Approve| DAFq{DAF on this POC? - System}
    DAFq -->|No| Ready([POC approved → Delivery 9.2 - System])
    DAFq -->|Yes - separate DAF document| DD[Prepare DAF document - Pre-Sales]
    DD --> DGCP[Approve DAF document - GCP Manager]
    DGCP --> DVRM[Review DAF document - VRM]
    DVRM --> DCUS[Shared with customer - Customer]
    DCUS --> DGG{DAF document decision - Google}
    DGG -->|Approved| Ready
    DGG -->|Rejected| DREJ[Re-cost without DAF or escalate - Pre-Sales]
    DREJ --> SCOPE
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef google fill:#99F6E4,stroke:#0F766E,color:#111;
    classDef authority fill:#FECACA,stroke:#B91C1C,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class SCOPE,PM,DD,DREJ preSales;
    class GCPa,DGCP gcp;
    class DVRM vrm;
    class DGG google;
    class HO,EX authority;
    class CUS,DCUS customer;
    class A,Skip,T,DAFq,Ready system;
```

### 9.2 POC delivery (execution)

**Purpose:** stand up and run the approved POC, capture actuals, and produce a go/no‑go that feeds the Proposal. **POC execution can run in parallel to the Proposal stage** (the two proceed concurrently; POC closure remains a precondition to Contract, §11). **DAF validation is *not* part of execution** — it is completed in the POC approval phase (§9.1).

**Roles:** Delivery/Project Manager, Pre‑Sales/Engineer, GCP Manager, VRM, Finance, Customer.

**Steps**
- **Credit check (Finance) before project creation** — if a **credit is logged**, **Finance must verify it is reflected on the console** before the engineer is allowed to **create and link the project**. (DAF is already validated in §9.1; it is not re‑validated here.)
- **Provision** the billing account and **create/link the project(s)** (engineer) once the credit check clears; apply the approved **credits**.
- **Deploy** the POC scope strictly to the signed SOW; grant the agreed access.
- **Run** the POC for the agreed window; **capture actuals vs plan** (GCP consumption, budget burn) — this can run **in parallel with the Proposal**.
- **Monitor** against success criteria; budget‑threshold alerts fire to the owners (§16).
- **Customer review** of the outcome against success criteria; **Sales signs off on proceeding** together with the customer approval.
- **Close** the POC: reconcile actuals, archive evidence to the DMS (§4.7).
- **Feed** the result (go / no‑go) into the Proposal. **POC closure (reconciliation & sign‑off) is mandatory before the deal can enter the Contract phase** (§11).

```mermaid
flowchart TD
    A([POC approved - runs in parallel with Proposal - System]) --> CRED{Credit logged? - System}
    CRED -->|Yes| FV[Verify credit reflected on console - Finance]
    CRED -->|No| P
    FV -->|Confirmed| P[Create & link project + provision billing - Engineer]
    FV -->|Not reflected| Hold[Hold - wait for credit on console - Finance]
    Hold --> FV
    P --> Apply[Apply approved credits - Engineer]
    Apply --> Deploy[Deploy POC scope per signed SOW - Delivery/Engineer]
    Deploy --> Run[Run POC for agreed window - Delivery]
    Run --> Track[Capture actuals vs plan + budget alerts - System]
    Track --> Rev[Review outcome vs success criteria - Customer]
    Rev --> SignOff[Sign off on proceeding - Sales]
    SignOff --> Close[Close POC: reconcile actuals - Delivery/Finance]
    Close --> Feed([Go / No-go → Proposal - Pre-Sales])
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef sales fill:#DBEAFE,stroke:#2563EB,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef delivery fill:#FBCFE8,stroke:#BE185D,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class Feed preSales;
    class SignOff sales;
    class FV,Hold,Close finance;
    class P,Apply,Deploy,Run delivery;
    class Rev customer;
    class A,CRED,Track system;
```

---

## 10. Proposal

**Purpose:** package the approved solution into a customer‑facing proposal, controlled by Pre‑Sales.

**Roles:** Pre‑Sales (author/controller), GCP Manager, Support / Managed Services, Operations Manager, Finance, Sales (delivers), Customer (decides via platform).

**What is generated / edited**
- **Proposal + linked cost sheet** — generated from templates (§4.5) and exported to Sales as an uneditable PDF (§4.4). The confidential cost sheet stays linked to the proposal (§4.4).
- **Payment terms** — standard and system‑assigned (§4.2); Sales cannot edit them; exceptions through Finance only.
- **Discounts** — any requested discount fires the relevant anytime sub‑process (§13).

**Internal approval sequence (by role)**
The proposal clears a sequential internal chain — each role sees the prior decision, and any role can **Send Back** to Pre‑Sales for rework (§17.1):
1. **GCP Manager** — validates the GCP solution, SKUs and margin on the cost sheet.
2. **Support / Managed Services** — confirms support scope, SLAs and managed‑service costing.
3. **Operations Manager** — checks commercial terms, delivery feasibility and operational readiness.
4. **Finance** — final financial sign‑off (margins, payment terms, fund/credit treatment).

**Conditional branching**
- **Discount requested?** — the discount sub‑process must clear before the proposal can be approved/sent.
- **Fund dependency (PSF)** — the Proposal concerns the **PSF** (Google Professional Services Fund), not the DAF (DAF belongs to the POC, §9). If the proposal relies on a **PSF** whose Google approval is not yet in place, it **cannot be sent to the customer** without a CEO override (§17.3).
- **Document lifecycle** — follows §14; customer Approve/Send Back is recorded in the platform; Send Back loops to Pre‑Sales.

```mermaid
flowchart TD
    A([Solution locked - System]) --> B[Generate proposal + cost sheet from templates - System]
    B --> Disc{Discount requested? - System}
    Disc -->|Yes| SUB[Discount sub-process §13 - VRM/Internal]
    Disc -->|No| GCP
    SUB --> GCP[1 - Approve GCP solution, SKUs & margin - GCP Manager]
    GCP -->|Send back| B
    GCP -->|Approve| SUP[2 - Approve support scope, SLAs & costing - Support]
    SUP -->|Send back| B
    SUP -->|Approve| OPS[3 - Approve commercial terms & delivery feasibility - Operations Manager]
    OPS -->|Send back| B
    OPS -->|Approve| FIN[4 - Final financial sign-off - Finance]
    FIN -->|Send back| B
    FIN -->|Approve| FUND{PSF required & Google approval not yet in place? - System}
    FUND -->|Yes| OVR[Hold for Google PSF approval or CEO override §17.3 - CEO]
    FUND -->|No| PDF
    OVR -->|Override granted - CEO| PDF
    PDF[Export uneditable PDF - System] --> CUS[Invite to platform - System]
    CUS --> CD{Decision - Customer}
    CD -->|Approve| OK([Proceed to Contract - System])
    CD -->|Send back| B
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef support fill:#FAE8FF,stroke:#A21CAF,color:#111;
    classDef ops fill:#FDE68A,stroke:#B45309,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef authority fill:#FECACA,stroke:#B91C1C,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class GCP gcp;
    class SUP support;
    class OPS ops;
    class FIN finance;
    class SUB vrm;
    class OVR authority;
    class CD customer;
    class A,B,Disc,FUND,PDF,CUS,OK system;
```

---

## 11. Contract

**Purpose:** convert the accepted proposal into a contract, review per policy, and sign. After the **proposal is accepted, Pre‑Sales generates the contract document and reviews it**; the internal review then routes by **whether the contract changes anything from the accepted proposal**: **if there are changes, Finance is included in the review; if there are no changes, the cycle proceeds without Finance approval.** Routing (§4.9): **GCP Manager + Operations (+ Finance only if changed from proposal) → CEO signature → customer approval & signature.**

**Entry preconditions:** (1) all **Anytime Sub‑Processes** (discounts/funds/credits) that affect the deal are **resolved before the Contract phase** (§13); (2) if a **POC ran, its closure (reconciliation & sign‑off, §9.2) is mandatory** before entering Contract.

**Roles:** **Pre‑Sales** (generates & reviews the contract), Sales (submits), Operations, GCP Manager, Support / Managed Services, **Finance** (only when the contract changes something from the accepted proposal), VRM (validation), CEO (signature), Customer (approval & e‑sign); PMO/Legal where the contract policy applies.

**Key rules**
- **Contract generation & first review** — once the proposal is accepted, **Pre‑Sales generates the contract document and reviews it** before it enters the internal approval chain.
- **Changes vs the accepted proposal (routing gate)** — the contract is checked against the accepted proposal:
  - **Changes from proposal** → the review includes **Finance**: **GCP Manager → Support → Operations → Finance**.
  - **No changes from proposal** → the cycle proceeds **without Finance approval**: **GCP Manager → Support → Operations**.
- **Then** in both cases: **VRM validation → CEO signature → customer approval & signature** (§4.9).
- **Payment terms** — remain standard (§4.2); Sales cannot assign them.
- **Cost sheet** — the same confidential cost sheet from the proposal is associated to the contract (§4.4).
- **Signature** — CEO signs, then the customer approves and signs. **Today the signed contract is uploaded/attached** (*Signed by customer* + *Signed Contract*); **integrated e‑signature is a future feature (§4.7).** VRM validation is required before execution; the executed contract is filed to Google Drive.

**What is generated / edited:** Contract + cost sheet from templates (§4.5) — contract type, commitment type & term, payment type, invoicing option, upfront/topup, planned start/end, total value, targets; attachments: proposal, supplier quotations, BOQ, SOW.

```mermaid
flowchart TD
    A([Proposal accepted - Customer]) --> GEN[Generate & review contract document - Pre-Sales]
    GEN --> CHG{Changes from the accepted proposal? - System}
    GEN -->|Send back| GEN
    CHG -->|Yes - changed| GCP[GCP review - GCP Manager]
    CHG -->|No - unchanged| GCP2[GCP review - GCP Manager]
    GCP --> SUP[Support review - Support]
    SUP --> OPS[Operations review - Operations]
    OPS --> FIN[Finance review - required only if changed - Finance]
    FIN -->|Send back| GEN
    FIN -->|Approve| VAL
    GCP2 --> SUP2[Support review - Support]
    SUP2 --> OPS2[Operations review - Operations]
    OPS2 -->|Send back| GEN
    OPS2 -->|Approve - no Finance| VAL[Validation - VRM]
    VAL --> SIGN[Signature - CEO]
    SIGN --> CUS[Approval & signature upload; e-sign future - Customer]
    CUS --> S([Signed contract filed to Drive → Order - System])
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef support fill:#FAE8FF,stroke:#A21CAF,color:#111;
    classDef ops fill:#FDE68A,stroke:#B45309,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef authority fill:#FECACA,stroke:#B91C1C,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class GEN preSales;
    class GCP,GCP2 gcp;
    class SUP,SUP2 support;
    class OPS,OPS2 ops;
    class FIN finance;
    class VAL vrm;
    class SIGN authority;
    class A,CUS customer;
    class CHG,S system;
```

---

## 12. Order — *Stage close & handoff to delivery*

**Purpose:** convert the signed contract into an order and hand it to Operations/Delivery to begin service delivery.

**Roles:** Sales, VRM, **Finance**, Operations, Delivery Manager.

**What is generated / edited**
- Confirm signed agreement + valid **Purchase Order (PO)**.
- **Order & invoicing records sync to Odoo (§4.8);** interim **order‑number field** until full integration.
- **Finance approval is required before linking a project to a billing ID.** `TO CONFIRM → §4.9 Q5` (who approves billing‑ID / project‑ID creation).
- Assemble the **handoff package**: signed agreement, PO, SOW, kickoff document, approved SPF.

**Conditional branching**
- **Delivery will not start** until signed agreement **and** PO are received.

```mermaid
flowchart TD
    A([Contract signed - System]) --> B{Signed agreement + valid PO? - System}
    B -->|No| W[Chase customer for PO - Sales]
    W --> B
    B -->|Yes| C[Create order syncs to Odoo - System]
    C --> FIN[Approve before linking project to billing ID - Finance]
    FIN --> D[Assemble handoff package - Operations]
    D --> E([Handoff → Service Delivery §15 - System])
    classDef sales fill:#DBEAFE,stroke:#2563EB,color:#111;
    classDef ops fill:#FDE68A,stroke:#B45309,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class W sales;
    class D ops;
    class FIN finance;
    class A,B,C,E system;
```

---

## 13. Anytime Sub-Processes (event-triggered gates)

Fired across **Deal Creation, Solution Building and Proposal** — i.e., **before the Contract phase** — each spawns its **own approval flow** and **blocks** the deal until resolved; all must be **resolved before Contract**. Shared shape: a **Google‑approval branch** (funds/discounts) and/or an **internal authority branch** (tiered, §4.1).

- **Google Discount** — VRM submits to Google; Approved/Rejected locks the value; rejection returns to Sales.
- **PSF (Google PS Fund)** — requires written Google confirmation of milestones/deliverables before any cost is factored in; rejection → cost falls to customer or iSolution Fund.
- **DAF (Google Deal Acceleration Fund)** — VRM submits; Google Approved/Rejected; overspend beyond approved DAF escalates to the tiered authority.
- **Credits (Promo / Trial / Unlinked)** — Finance must verify the credit actually landed on billing before the deal progresses toward Order.
- **iSolution Fund** — internal‑only approval (no Google branch); tiered by amount (§4.1).
- **iSolution Discount (MS / Support / PS)** — Tier 1 = up to 5% of Support/PS only (GCP, Apigee, WebMethods, GWS licences excluded) → Head of Operations; Tier 2 = over 5% → CEO.

```mermaid
flowchart LR
    T[Discount / fund / credit requested - Sales/Pre-Sales] --> K{Type - System}
    K -->|Google discount / PSF / DAF| G[Submit then Google decision - VRM/Google]
    K -->|Credit| F[Verify credit on billing - Finance]
    K -->|iSolution fund / discount| I[Tiered authority - Head of Ops/CEO]
    G --> Done([Gate cleared / blocked - System])
    F --> Done
    I --> Done
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef authority fill:#FECACA,stroke:#B91C1C,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class T preSales;
    class F finance;
    class G vrm;
    class I authority;
    class K,Done system;
```

---

## 14. Document Lifecycle — Generation, Management & Signature

All deal artifacts (Proposal, Cost Sheet, SOW, Recommendations, POC documents, Contract, SPF) share one lifecycle:

1. **Generate** — the system instantiates the approved template and fills placeholders from the deal record (§4.5).
2. **Store** — the draft is saved and version‑managed in Google Drive (§4.7).
3. **Review** — internal approval chain through the responsible personas; each document also tracks Pre‑Sales / GCP / Customer decisions.
4. **Customer decision** — the customer is invited into the platform to Approve / Send Back (§4.6).
5. **Sign** — on full approval, the signed document is **uploaded/attached** to the record (integrated **e‑signature is a future feature**, §4.7).
6. **File & sync** — the executed document returns to Google Drive; order/invoice records sync to Odoo (§4.8).

**Approval UX (common pattern):** the item appears in the responsible persona's queue; they open it, review, and record **Approve** or **Send Back** with a comment; Send Back returns it to the author for regeneration.

```mermaid
flowchart LR
    G[Generate from template + placeholders - System] --> S[Store in Google Drive - System]
    S --> R[Internal approval chain - Internal roles]
    R -->|Send back| G
    R --> C[Invited to Approve / Send Back - Customer]
    C -->|Send back| G
    C -->|Approve| E[Sign - upload signed doc - Customer; e-sign future]
    E --> F[File to Drive + sync to Odoo - System]
    F --> Done([Executed - System])
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef internal fill:#D9F99D,stroke:#4D7C0F,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class C,E customer;
    class R internal;
    class G,S,F,Done system;
```

---

## 15. Service Delivery & Agreement Lifecycle

Begins after the Order handoff. It has an execution phase (**15.1 Service Delivery**) and an ongoing phase (**15.2 Commitment Tracking & Renewal**).

**Roles:** Delivery Manager / Project Manager, Operations, GCP Manager, VRM, Finance, Customer.

### 15.1 Service Delivery (execution)

**Steps**
- **Kickoff** — receive and validate the handoff package (signed agreement, PO, SOW, SPF).
- **Environment setup** — provision the landing‑zone / environment per the SOW.
- **Billing & projects** — create and **link billing IDs and project IDs (Finance‑gated, §12)**.
- **Implementation / migration** — deliver to the SOW; PS work executed and tracked.
- **Activate commitments** — turn on **CUDs / PAYG at the correct time**; apply approved credits/funds.
- **Consumption tracking** — monitor consumption vs targets; pacing and budget alerts fire (§16).
- **Milestone acceptance & invoicing** — customer accepts each milestone; **invoicing runs through Odoo (§4.8)**.
- **Transition** — move into Commitment Tracking and Renewal.

```mermaid
flowchart TD
    A([Order handoff received - System]) --> K[Kickoff: agreement, PO, SOW, SPF - Delivery/PM]
    K --> Env[Environment / landing-zone setup - Delivery/Engineer]
    Env --> Link[Link billing IDs + project IDs - Finance-gated]
    Link --> Impl[Implementation / migration per SOW + PS - Delivery]
    Impl --> Act[Activate commitments CUD/PAYG - Delivery]
    Act --> Cons[Consumption tracking vs targets + alerts - System]
    Cons --> Mile[Milestone acceptance - Customer; invoicing via Odoo - Finance]
    Mile --> Done([Transition → Commitment Tracking / Renewal - System])
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef delivery fill:#FBCFE8,stroke:#BE185D,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class Link,Mile finance;
    class K,Env,Impl,Act delivery;
    class A,Cons,Done system;
```

### 15.2 Commitment Tracking & Renewal

- **Stages** — Commitment Tracking → Renewal.
- **Events (re‑enter delivery / approval as needed)** — Change Request (upgrade/downgrade), Extension (duration/funds), Suspension.
- **Scope** — consumption tracking, CUD/PAYG management, credits & milestones, PS/PSF/DAF settlement, renewal tracking. Invoicing through Odoo (§4.8).

```mermaid
flowchart LR
    SD([Service Delivery complete - System]) --> CT[Commitment Tracking - Operations]
    CT --> RN[Renewal - Sales/Operations]
    CT -. event .-> CR[Change Request - Customer/Operations]
    CT -. event .-> EXT[Extension - Operations]
    CT -. event .-> SUS[Suspension - Finance/Operations]
    classDef sales fill:#DBEAFE,stroke:#2563EB,color:#111;
    classDef ops fill:#FDE68A,stroke:#B45309,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class RN sales;
    class CT,CR,EXT ops;
    class SUS finance;
    class SD system;
```

---

## 16. Notifications & Alerts (cross-cutting)

The platform runs a centralized alert system spanning the deal and agreement:

- **Alert types** — four primary types, including budget and payment notifications.
- **Routing** — supports multiple roles, with custom rules definable at the agreement level.
- **Consumption tracking** — uses milestones and percentage‑based thresholds.
- **Priority** — invoicing is the current build priority for notifications.
- **Already live** — unassigned/overdue task SLA escalations (e.g., lead pending sales follow‑up) and consumption / pacing / channel‑routing alert triggers.

```mermaid
flowchart LR
    EV[Event: budget / payment / consumption / SLA - System] --> RULE[Rule engine - role + agreement rules - System]
    RULE --> CH{Channel - System}
    CH --> APP[In-app to assigned role - System]
    CH --> MAIL[Email to assigned role - System]
    RULE --> THR[Milestone / % threshold tracking - System]
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class EV,RULE,CH,APP,MAIL,THR system;
```

---

## 17. Approval Model — Types, Sequencing & Overrides

### 17.1 The three approval types
Every gate and document draws on one or more of three approval categories — **Internal**, **Customer**, and **Google**.

**Send‑back rule (applies to every approval):** each approval step has two outcomes — **Approve** or **Send Back** (a comment routes the item back to its author for rework and resubmission). The **only exception is a Google approval**, which is **terminal: Approve or Reject** — a rejection does not loop back as a revision request; it routes the deal to re‑cost or escalate (§17.3).

A document is only **fully approved** when every type that applies (Internal, Customer, Google) has cleared. The single table below compares all three models — who grants them, what they govern and answer, their use cases, and how each is recorded.

| | **Internal approval** | **Customer approval** | **Google approval** |
| --- | --- | --- | --- |
| **Granted by** | iSolution roles — Sales Manager, GCP Manager, Support / Managed Services, Operations, Finance, Head of Operations, CEO | The customer, invited into the platform (§4.6) | Google (partner programs) |
| **Governs / answers** | Margins, costing, payment‑term exceptions, scope changes, iSolution‑funded subsidies, all tiered exceptions (§4.1) — *"should iSolution commit?"* | Acceptance of customer‑facing deliverables — *"does the customer accept?"* | Google Discount, PSF, DAF, deal registration — *"is the partner fund/registration authorised?"* |
| **Decision options** | Approve / **Send Back** | Approve / **Send Back** | **Approve / Reject** (no send‑back) |
| **Typical use cases** | Sales Manager margin check; GCP blueprint; Support review; Operations & Finance proposal/contract sign‑off; tiered exceptions; iSolution fund/discount | Customer Requirements, SOW, Proposal, POC SOW, Contract approval & signature, PO issuance, milestone acceptance, PSF/DAF documents shared with the customer | Google Discount, PSF, DAF, deal registration |
| **On non‑approval** | Send Back → author revises & resubmits | Send Back → author revises & resubmits | **Reject → re‑cost / escalate** (terminal) |
| **Visibility** | Confidential — customer never sees internal decisions or the cost sheet | Recorded on the shared, customer‑facing item only | Recorded with Fund Request # / payment # |
| **Recorded as / evidence** | iSolution Decision block (approver, decision, comment, attachment) | Customer Decision block (same fields) + signed‑contract attachment / PO | Google Decision block + request/payment number (PSF needs written confirmation of milestones/deliverables) |

**Internal vs Customer (the two most‑confused):**
- **Internal approval** is an *internal commitment* decision — sequential and confidential, protecting margin, cost, scope, terms and authority. The customer never sees it.
- **Customer approval** is an *acceptance* decision — the **final gate** on any customer‑facing document; the customer only ever sees customer‑facing artifacts (Proposal PDF, SOW, POC SOW, Contract, and the PSF/DAF documents shared with them), never internal decisions or the cost sheet.

```mermaid
flowchart LR
    subgraph LOOP["Internal & Customer — Approve / Send Back (loops back)"]
        direction LR
        I[Submit for approval] --> D{Decision}
        D -->|Approve| N[Next step]
        D -->|Send Back| I
    end
    subgraph TERM["Google — Approve / Reject (terminal, no send-back)"]
        direction LR
        GI[Submit to Google - VRM] --> GD{Decision - Google}
        GD -->|Approve| GN[Proceed]
        GD -->|Reject| GR[Re-cost / escalate]
    end
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef google fill:#99F6E4,stroke:#0F766E,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class I,D,N,GN,GR system;
    class GI vrm;
    class GD google;
```

### 17.2 Sequential vs parallel approval
- **Internal commercial approvals run sequentially.** Each layer must see the previous layer's decision — a proposal goes **GCP Manager → Support → Operations Manager → Finance**; a contract goes **GCP Manager → Support → Operations (+ Finance only if it changes anything from the accepted proposal) → VRM validation → CEO signature → customer approval & signature**. Sequencing protects margin and keeps every approver on the same vetted figures.
- **Google fund/discount approvals run in parallel** as a separate gating track; the VRM pursues them while Solution Building / Proposal continue, and they must **clear before the gate they block** — typically before sending to the customer, and always before Order.
- **Customer approval is always the final gate** for any customer‑facing document, after internal (and any required Google) approvals clear — unless overridden (§17.3).
- **Where the contract policy applies, contract review can run in parallel** across Pre‑Sales, Finance, PMO and Legal, converging on the CEO signature. (Authoritative routing open — §4.9 Q1.)

```mermaid
flowchart LR
    subgraph SEQ["Internal commercial approval — SEQUENTIAL"]
        direction LR
        G[GCP Manager] --> SUP[Support] --> O[Operations Manager] --> F[Finance sign-off]
    end
    subgraph PAR["Google funds/discounts — PARALLEL track"]
        direction LR
        VR[Submit fund/discount - VRM] --> GG[Decision - Google]
    end
    F --> CUS[Approval & signature - Customer - FINAL gate]
    GG -. must clear before .-> CUS
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef ops fill:#FDE68A,stroke:#B45309,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef google fill:#99F6E4,stroke:#0F766E,color:#111;
    class G gcp;
    class O ops;
    class F finance;
    class VR vrm;
    class CUS customer;
    class GG google;
    classDef support fill:#FAE8FF,stroke:#A21CAF,color:#111;
    class SUP support;
```

### 17.3 Override & exception rules
Some gates can be **released by a higher authority as a recorded exception**; others are **hard rules** that cannot be bypassed. Every override is logged with **who approved, why, and when**.

**Overridable with authority (CEO):**
- **Fund‑before‑customer rule** — if a deal depends on **PSF or DAF** and the **Google approval is not yet in place**, the proposal/contract **cannot be sent to the customer**. It may proceed **only with an internal override (CEO)** accepting the risk of moving ahead of Google confirmation.
- **Margin below policy minimum** — proceeds only with the tiered exception approval (Head of Operations / CEO, Appendix A).
- **Non‑standard payment terms** — only via Finance; CEO may authorise as an exception (§4.2).
- **Free POC, out‑of‑tier POC, or out‑of‑tier discount** — require CEO (Appendix A).
- **Any blocked gate** — the appropriate authority can release it; the override is recorded.

**Hard rules (not overridable):**
- Support is mandatory and channel‑initiated (§4.3).
- No split licenses (§4.3).
- Margin and the cost sheet stay confidential to Pre‑Sales/Finance; Sales only ever sees the uneditable PDF (§4.4).
- Every proposal must be linked to an approved cost sheet (§4.4).
- PSF cost is recognised only after **written Google confirmation** (§13) — an internal override lets the deal proceed to the customer at risk, but it does **not** create the fund.

```mermaid
flowchart TD
    A[Internally approved - Internal roles] --> Q{PSF or DAF required? - System}
    Q -->|No| Send[Send to customer - System]
    Q -->|Yes| G{Google approval in place? - System}
    G -->|Yes| Send
    G -->|No| O{Override recorded? - CEO}
    O -->|Yes - proceed at risk| Send
    O -->|No| Block[Blocked cannot send - System]
    classDef authority fill:#FECACA,stroke:#B91C1C,color:#111;
    classDef internal fill:#D9F99D,stroke:#4D7C0F,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class O authority;
    class A internal;
    class Q,Send,G,Block system;
```

---

## 18. Documents & Their Approval Cycles

### 18.1 Master document list

Every document the flow produces, where it is generated, the **approval sequence**, the **approval type(s)** it needs (§17.1), and whether it reaches the customer.

| Document | Stage | Generated by | Approval workflow (in order) | Approval type(s) | Customer‑facing |
| --- | --- | --- | --- | --- | --- |
| **Lead / Customer record** | Onboarding | Marketing / Sales | No formal approval (reconciled to Odoo) | — | No |
| **Engineering Recommendation** | Solution Building | Pre‑Sales / Engineer | Pre‑Sales Manager → GCP Manager | Internal | No |
| **Customer Recommendation** | Solution Building | Pre‑Sales | Internal review → Customer | Internal + Customer | Yes |
| **SOW (Statement of Work)** | Solution Building | Pre‑Sales | Pre‑Sales Manager → GCP Manager → Sales (send) → Customer approval | Internal + Customer | Yes |
| **PSF document** *(if PSF)* | Solution Building | Pre‑Sales | GCP Manager → VRM → shared with customer → Google decision | Internal + Customer + Google | Yes |
| **Cost Sheet** (confidential) | Solution Building / per document | Pre‑Sales | Pre‑Sales Manager → tiered exception (if margin low) → Finance | Internal | No |
| **SPF (Statement of Professional Fees)** | Solution Building / Proposal | Pre‑Sales / Operations | Head of Operations / CEO (by tier) | Internal | No |
| **Proposal** | Proposal | Pre‑Sales | GCP Manager → Support → Operations Manager → Finance sign‑off → Customer (Approve/Send Back) | Internal + Customer (+ Google if discount/fund) | Yes (uneditable PDF) |
| **POC SOW / Document** | POC | Pre‑Sales | Pre‑Sales Manager → GCP Manager → tier approval (Head of Ops / CEO) → Customer | Internal + Customer | Yes |
| **DAF document** *(if DAF)* | POC | Pre‑Sales | GCP Manager → VRM → shared with customer → Google decision | Internal + Customer + Google | Yes |
| **POC Cost Sheet** (confidential) | POC | Pre‑Sales | Operations / Finance; tier approver | Internal | No |
| **Google Discount / PSF / DAF request** | Anytime | VRM | VRM submits → Google decision (+ internal tier for overspend / iSolution share) | Google (+ Internal) | No (Google‑facing) |
| **Contract / Agreement** | Contract | Pre‑Sales (generates & reviews) | GCP Manager → Support → Operations (+ Finance only if changed from proposal) → VRM validation → CEO signature → Customer approval & signature | Internal + Customer | Yes |
| **Purchase Order (PO)** | Order | Customer issues | Finance validates; Operations confirms | Customer + Internal | Yes (customer‑issued) |
| **Kickoff / Handoff package** | Order → Delivery | Operations | Internal handoff (no external approval) | Internal | No |
| **Milestone acceptance** | Service Delivery | Delivery Manager | Customer acceptance → Finance invoicing (Odoo) | Customer + Internal | Yes |

> The confidential **Cost Sheet** is created once in Solution Building and stays **associated to both the Proposal and the Contract** (§4.4); it is never customer‑facing.

> **Note:** **e‑Signature is a future feature** — contract signing today is an **uploaded signed‑contract attachment** (§4.7). The **SKU & Line Items** section is detailed in §19.8.

> A full per‑stage breakdown of main sections, key fields, documents and approvals is in **§19**.

### 18.2 Approval cycles for the key documents

**Proposal**
```mermaid
flowchart LR
    G[Generate - System] --> GCP[GCP Manager] --> SUP[Support] --> OPS[Operations Manager] --> FIN[Finance sign-off] --> CUS{Customer}
    CUS -->|Approve| OK([Approved])
    CUS -->|Send back| G
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef ops fill:#FDE68A,stroke:#B45309,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class GCP gcp;
    class OPS ops;
    class FIN finance;
    class CUS customer;
    class G,OK system;
    classDef support fill:#FAE8FF,stroke:#A21CAF,color:#111;
    class SUP support;
```

**SOW**
```mermaid
flowchart LR
    G[Generate - System] --> PM[Approve - Pre-Sales Mgr] --> GCPm[Approve - GCP Manager] --> SND[Approve & send - Sales] --> CUS{Approve - Customer}
    CUS -->|Approve| OK([Approved])
    CUS -->|Send back| G
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef sales fill:#DBEAFE,stroke:#2563EB,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class PM preSales;
    class GCPm gcp;
    class SND sales;
    class CUS customer;
    class G,OK system;
```

**PSF document** *(separate cycle — only when a PSF applies)*
```mermaid
flowchart LR
    G[Prepare PSF document - Pre-Sales] --> GCPm[Approve - GCP Manager] --> VR[Review - VRM] --> CUS[Shared with customer - Customer] --> GG{Decision - Google}
    GG -->|Approved| OK([Approved])
    GG -->|Rejected| RJ([Re-cost / escalate])
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef google fill:#99F6E4,stroke:#0F766E,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class G preSales;
    class GCPm gcp;
    class VR vrm;
    class CUS customer;
    class GG google;
    class OK,RJ system;
```

**Contract**
```mermaid
flowchart LR
    G[Generate - System] --> GCP[GCP Manager] --> SUP[Support] --> OPS[Operations] --> FIN[Finance] --> VAL[Validation - VRM] --> CEO[Signature - CEO] --> CUS[Approval & signature - Customer] --> OK([Executed])
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef support fill:#FAE8FF,stroke:#A21CAF,color:#111;
    classDef ops fill:#FDE68A,stroke:#B45309,color:#111;
    classDef finance fill:#BBF7D0,stroke:#15803D,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef authority fill:#FECACA,stroke:#B91C1C,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class GCP gcp;
    class SUP support;
    class OPS ops;
    class FIN finance;
    class VAL vrm;
    class CEO authority;
    class CUS customer;
    class G,OK system;
```

**POC SOW**
```mermaid
flowchart LR
    G[Generate POC SOW - System] --> PM[Approve - Pre-Sales Mgr] --> GCPm[Approve - GCP Manager] --> T{POC tier - System}
    T -->|Tier 1| HO[Head of Operations] --> CUS{Customer}
    T -->|Tier 2 / Free| CEO[CEO] --> CUS
    CUS -->|Approve| OK([Approved])
    CUS -->|Send back| G
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef authority fill:#FECACA,stroke:#B91C1C,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class PM preSales;
    class GCPm gcp;
    class HO,CEO authority;
    class CUS customer;
    class G,T,OK system;
```

**DAF document** *(separate cycle — only when a DAF applies)*
```mermaid
flowchart LR
    G[Prepare DAF document - Pre-Sales] --> GCPm[Approve - GCP Manager] --> VR[Review - VRM] --> CUS[Shared with customer - Customer] --> GG{Decision - Google}
    GG -->|Approved| OK([Approved])
    GG -->|Rejected| RJ([Re-cost / escalate])
    classDef preSales fill:#E9D5FF,stroke:#7C3AED,color:#111;
    classDef gcp fill:#FED7AA,stroke:#EA580C,color:#111;
    classDef vrm fill:#A5F3FC,stroke:#0E7490,color:#111;
    classDef customer fill:#FEF08A,stroke:#A16207,color:#111;
    classDef google fill:#99F6E4,stroke:#0F766E,color:#111;
    classDef system fill:#E5E7EB,stroke:#4B5563,color:#111;
    class G preSales;
    class GCPm gcp;
    class VR vrm;
    class CUS customer;
    class GG google;
    class OK,RJ system;
```

---

## 19. Field Specification by Stage

This maps the field spec (process vs. stages) onto each stage: the **main sections** (field groups), **key fields**, **documents**, and **approvals**.

> **Decision‑capture pattern (applies throughout):** every document and every fund/discount carries an **iSolution Decision** block — *Pending / Approved / Rejected* with *By / On / Comment / Attachment*. Customer‑facing documents add a **Customer Decision** block (same fields). Google funds/discounts add a **Google Decision** block (same fields) plus *Fund Request #* / *Partner fund payment request #*.

### 19.1 Deal Creation
*Sub‑steps: Marketing/Sales/Sales Manager create → Sales assigned/pick → VRM register on Google.*

**Main sections:** Deal Info; Google Registration – Qualification; Google Registration – Reference Codes; **SKU & Line Items** (§19.8); Google Registration – Extra Discount from Google; GCP Financials & Targets; MS & Support (Managed Service); MS & Support (Support); Professional Services & Funds.

**Key fields**
- **Deal Info** — Total Deal Value & **Size** (auto: XL ≥1.5M, L ≥750k, M ≥250k, S <250k), Deal #, Customer (Id/Name/Domain), Product, Region, iSolution Entity, Source, Third party, Deal Type, Account/Project/Operations Manager, Budget & Budget Amount, Expected revenue, Public Tender, Team, Opportunity Creation & Expected Close dates, Days in pipeline, Status, Loss reason/feedback/competitor.
- **Qualification** — Authority, Need, Timeline, Decision Phase, Description, Rebate Expiry Date.
- **Reference codes** — Google DR number, Google Opportunity Number, **SKU Category** (multi‑select).
- **Extra discount** — Requested Discount, Requested %, Google Decision, Approved %, Net discount value.
- **GCP Financials & Targets** — Consumption Type (Commitment/PAYG), Commitment type, Payment type, Upfront amount, Invoicing option, GCP Contract Value (CUD/PAYG/Total), Customer debt, Contract Planned Start/End, Length, Target/MO (CUD/PAYG/total).
- **Managed Service** — has MS, value/yr, scope, dates, duration, requested/approved iSolution discount, onsite months/price.
- **Support** — Support type, reason if none, amount/yr, scope, Google support bundle, provider, dates, discount, onsite.
- **PS & Funds** — PS amount + discount; **PSF** (requested amount, document, fund/payment #, approved amount, dates); **PS cost coverage** (customer fund / PSF / iSolution fund); **Billing setup** (billing id/name, projects); **Credits**; **CUDs**; spend‑based milestones.

**Documents:** none generated (data capture); decision attachments for discounts/funds.
**Approvals:** Internal — Sales Manager; tiered exception for discount/fund (§4.1). Google — VRM submits deal registration & extra discount.

### 19.2 Solution Building — Customer requirement → Engineering recommendation → SOW
- **Customer requirements** — *Customer requirements document*; iSolution Decision; Sent to Customer; Customer Decision. → **Internal + Customer (customer approval mandatory).**
- **Engineering recommendation** — *Engineering recommendation document*; reviewed by **Pre‑Sales Manager → GCP Manager**. The confidential **Cost Sheet** is built here (§4.4). → **Internal.**
- **SOW** — *SOW document*; reviewers **Pre‑Sales Manager → GCP Manager → Sales (send) → Customer**. → **Internal + Customer.**
- **PSF document** *(separate, if PSF)* — **prepared by Pre‑Sales**; **GCP Manager approves** → **VRM reviews** → **shared with customer** → **Google decision**. → **Internal + Customer + Google.**

### 19.3 Proposal — Proposal Submission
- **Proposal** — **Costing sheet (Excel, confidential)** + **Proposal document**; iSolution Decision; Sent to Customer; Customer Decision.
- **Approvals:** Internal — GCP Manager → Support → Operations Manager → Finance; Customer.

### 19.4 Contract — Contract Submission → Contract Signature
- **Contract** — Contract #, Contract Name, Contract Type (enum), Contract Status (enum + badge), **Contract Attachment**, **Costing sheet**, **Payment Terms**; iSolution Decision; Sent to Customer; Customer Decision; **Signed by customer (y/n)** + **Signed Contract (attachment)**.
- **Signature:** signed contract **uploaded** today; **e‑signature is a future feature (§4.7).**
- **Approvals:** Pre‑Sales generates & reviews; Internal — GCP Manager → Support → Operations (+ Finance only if changed from proposal); VRM validation; CEO signature. Customer — approval + signed‑contract upload.

### 19.5 Order — order upload
- **Order** — **Vendor Agreement (document)**; billing/project linking (Finance‑gated, §12).
- **Approvals:** Internal — Finance before linking project → billing ID.

### 19.6 POC — POC Document → POC in progress until Done
- **POC Info** — POC required, Planned Start/End, Planned Budget PS & GCP, POC status, Actual Start/End, Actual PS cost & Overspend PS, Actual GCP cost & Overspend GCP.
- **GCP consumption coverage** — Google credits, Customer fund, iSolution requested/approved fund (+ decision), Billing setup (billing id/name, projects).
- **Promotional / trial credits (per billing)** — requested/approved amount, Credit Name/ID, start/end, balances, utilization %, status.
- **Professional Services – DAF** — Is DAF available, Requested Amount, DAF document, iSolution Decision, Google Decision, Fund Request # / Partner fund payment request #, Approved Amount, dates; PS cost coverage (customer fund / DAF / iSolution fund).
- **POC SOW / document** — **POC scope document (SOW)** + **Costing Sheet**; approved **Pre‑Sales Manager → GCP Manager → tier (Head of Ops / CEO) → Customer**.
- **DAF document** *(separate approval, if DAF)* — **prepared by Pre‑Sales**; **GCP Manager approves** → **VRM reviews** → **shared with customer** → **Google decision**.
- **Approvals:** Internal — POC tier approver (Appendix A), Finance (fund). Google — VRM submits DAF. Customer — POC document.

### 19.7 Mark as Lost — cross‑stage
- Status = **lost**, **Loss reason**, **Loss Customer feedback**, **Loss Competitor** (conditional on the stage where the deal was lost; visible to the Account Manager).

### 19.8 SKU & Line Items
Captured at Deal Creation alongside GCP Financials & Targets.

- **Per line item** — SKU code, description, SKU category, product, unit, **quantity**, unit price, discount, line total.
- **Roll‑up** — line items aggregate into the GCP Financials & Targets totals (CUD/PAYG) and feed the Google deal registration.
- **Relationship to SKU Category** — the **SKU Category** multi‑select (Google Registration) classifies the deal at a high level; the per‑line **quantity** and pricing live here in the SKU line items.

**Approvals:** part of the deal/proposal commercial approval (Internal); no separate cycle.

---

## 20. Process & Sub-Process Breakdown (Approvals & Documents)

Each **stage = a process**, decomposed into **sub‑processes**. For every sub‑process the **approvals** required and the **documents** involved are listed. Approval types: **Internal** (iSolution roles), **Google**, **Customer** (§17.1).

### 20.1 Customer Onboarding *(boundary block)*
- **1.1 Lead capture & conversion** — *Initiated by* **Marketing or directly by Sales**; Sales hands off to **Operations**, who fills legal info and converts the lead to a Customer. *Approvals:* none (no Finance). *Documents:* Lead / Customer record (reconciled to Odoo).

### 20.2 Deal Creation
- **2.1 Deal information capture** *(Sales / Marketing)* — *Approvals:* none (data entry). *Documents:* none (Deal Info, SKU & Line Items, GCP Financials & Targets, MS & Support, PS).
- **2.2 Sales Manager review** — *Approvals:* **Internal — Sales Manager** (within‑guideline margins). *Documents:* none.
- **2.3 Mandatory‑components & discount/fund check** — *Approvals:* **Tiered exception** — Head of Operations (Tier 1) or CEO (Tier 2) if PS/Support missing, small‑deal waiver, or a discount/fund is pending. *Documents:* decision attachments.
- **2.4 Google deal registration** *(VRM)* — *Approvals:* **Google** (registration; requested extra discount). *Documents:* Google reference codes (DR #, Opportunity #), discount decision attachment.

### 20.3 Solution Building
- **3.0 Task assignment** — the task **enters the Pre‑Sales queue**; it is **picked by a Pre‑Sales engineer** or **assigned by the Pre‑Sales Manager**, who may also **assign a shadow Pre‑Sales**. *Approvals:* none. *Documents:* none.
- **3.1 Customer Requirements** *(Pre‑Sales)* — *Approvals:* **Internal — Pre‑Sales Manager**; **mandatory Customer approval** of the baseline. *Documents:* **Customer Requirements Document.**
- **3.2 Solution Architecture / Engineering Recommendation** *(Pre‑Sales / Architect)* — *Approvals:* **Pre‑Sales Manager → GCP Manager**. Margin (GCP 12%) is system‑enforced; financial sign‑off at Proposal. *Documents:* **Engineering Recommendation / blueprint**, optional **Customer Recommendation**, **Cost Sheet (confidential, linked to proposal & contract).**
- **3.3 Statement of Work (SOW)** *(Pre‑Sales)* — *Approvals:* **Pre‑Sales Manager → GCP Manager → Sales (Approve & send) → Customer**. *PSF document (separate, if PSF):* **Pre‑Sales prepares → GCP Manager approves → VRM reviews → shared with customer → Google decision**. *Documents:* **SOW**, **PSF document** (if PSF).

### 20.4 POC *(optional)*
- **4.1 POC Approval** — *POC SOW approval:* **Pre‑Sales Manager → GCP Manager → tier approval (Head of Operations Tier 1 / CEO Tier 2 or free) → Customer (approve & sign)**. *DAF document (separate, if DAF):* **Pre‑Sales prepares → GCP Manager approves → VRM reviews → shared with customer → Google decision**. *Documents:* **POC SOW / scope document**, **POC Cost Sheet**, **DAF document** (if DAF).
- **4.2 POC Delivery** *(can run in parallel with the Proposal)* — *Approvals:* **Finance** must verify a **logged credit is reflected on the console before the engineer creates/links the project**; **Customer** outcome review; **Sales signs off on proceeding** with the customer approval. (DAF is validated in 4.1, not here.) *Documents:* POC actuals/closure record; GCP consumption coverage & promotional/trial credit records.

### 20.5 Proposal
- **5.1 Proposal generation** *(System)* — *Approvals:* none. *Documents:* **Proposal**, linked **Cost Sheet (confidential).**
- **5.2 Discount sub‑process** *(if requested)* — *Approvals:* **Google** and/or **Internal tiered**. *Documents:* discount decision.
- **5.3 Internal sign‑off** *(sequential)* — *Approvals:* **GCP Manager → Support → Operations Manager → Finance.** *Documents:* approved proposal.
- **5.4 Fund‑dependency gate** — *Approvals:* **CEO override** required to send to customer if PSF/DAF Google approval is not yet in place (§17.3). *Documents:* override record.
- **5.5 Customer decision** — *Approvals:* **Customer** (Approve / Send Back). *Documents:* uneditable **PDF proposal.**

### 20.6 Contract
- **6.1 Internal approval** — *Approvals:* **Pre‑Sales generates & reviews → GCP Manager → Support → Operations**, with **Finance included only when the contract changes something from the accepted proposal** (decided routing, §4.9). *Documents:* **Contract**, **Cost Sheet.**
- **6.2 Validation** — *Approvals:* **VRM validation** before execution. *Documents:* none.
- **6.3 Signature** — *Approvals:* **CEO signature**, then **Customer** approval & signature. *Documents:* **Signed Contract** (uploaded attachment today; **e‑signature is a future feature**, §4.7). PMO/Legal participate where the contract policy applies.

### 20.7 Order
- **7.1 PO & agreement confirmation** — *Approvals:* **Customer** (PO issuance); **System** validates signed agreement + PO. *Documents:* **Vendor Agreement**, **Purchase Order.**
- **7.2 Billing / project linking** — *Approvals:* **Finance** before linking a project to a billing ID. *Documents:* billing/project records (synced to Odoo).
- **7.3 Handoff assembly** *(Operations)* — *Approvals:* internal handoff. *Documents:* **handoff package** — signed agreement, PO, SOW, kickoff document, approved SPF.

### 20.8 Service Delivery
- **8.1 Kickoff** *(Delivery / PM)* — *Documents:* handoff package validated.
- **8.2 Environment setup + billing/project linking** — *Approvals:* **Finance‑gated** linking.
- **8.3 Implementation / migration + PS delivery** *(Delivery)*.
- **8.4 Commitment activation** — CUD/PAYG activated at the correct time *(Delivery)*.
- **8.5 Consumption tracking** *(System)* — pacing & budget alerts.
- **8.6 Milestone acceptance & invoicing** — *Approvals:* **Customer** (milestone acceptance), **Finance** (invoicing). *Documents:* milestone acceptance records, invoices (Odoo).

### 20.9 Commitment Tracking & Renewal
- **9.1 Commitment tracking** *(Operations)* — consumption vs commitments, credits/milestones.
- **9.2 Renewal** *(Sales / Operations)*.
- **Events** — Change Request, Extension, Suspension each re‑enter the relevant approval (e.g., scope change → Finance; fund change → tiered authority).

### 20.10 Anytime Sub‑Processes *(cross‑cutting gates)*
Each runs its own approval flow and blocks progress until resolved.
- **Google Discount / PSF / DAF** — *Approvals:* **VRM → Google** (PSF needs written Google confirmation; overspend → tiered authority). *Documents:* PSF/DAF document, Google decision attachment, Fund Request # / Partner fund payment request #.
- **Credits (Promo / Trial / Unlinked)** — *Approvals:* **Finance** verifies the credit landed on billing. *Documents:* credit records.
- **iSolution Fund** — *Approvals:* **Internal tiered** (Head of Ops / CEO). *Documents:* fund decision.
- **iSolution Discount (MS / Support / PS)** — *Approvals:* **Head of Operations** (≤5% Support/PS only) or **CEO** (>5%). *Documents:* discount decision.

---

## 21. Appendix A — Approval Authority Matrices

**GCP margin authority**

| Item | Threshold | Exception approver |
| --- | --- | --- |
| GCP margin | under 12% | CEO |
| GCP Support | under 8% of annual GCP spend | Head of Operations / CEO |

*Scope note: this is a GCP reseller document — non‑GCP product margins (GWS, Apigee, Google Maps, IBM WebMethods) and professional‑services margins (One‑Time PS Fees, Complex Integration, on‑site dedicated resources) are out of scope and not listed here.*

- **POC** — Tier 1 (≤10k & ≤2wk) → Head of Operations; Tier 2 (over 10k or over 2wk) → CEO; Free POC → CEO.
- **SPF** — ≤ USD 25,000 → Head of Operations; over USD 25,000 → CEO.
- **Discount** — Tier 1 (≤5%, Support/PS only) → Head of Operations; Tier 2 (over 5%) → CEO.
- **Standing practice** — within‑guideline margins approved by the line/regional manager; exceptions only escalate to CEO.

---

## 22. Appendix B — System Status Reference

- **Deal workflow statuses** — `NEW_LEAD`, `WAITING_SALES_PICKUP`, `RETURNED_TO_MARKETING`, `WAITING_SALES_MANAGER_APPROVAL`, `WAITING_COO_DISCOUNT_APPROVAL`, `WAITING_VRM_REGISTRATION`, `WAITING_COO_APPROVAL`, `REGISTERED`, then stage `DEAL_QUALIFICATION`.
- **Document statuses** — `Draft`, `Pending Sales Manager`, `Pending VRM`, `Pending COO`, `Pending Customer`, `Approved`, `Sent Back`.
- **Sub‑process statuses (PSF / DAF / discounts / funds / credits)** — `None`, `Pending`, `Pending Approval`, `Approved`, `Rejected`; plus Google branch states (`Pending` / `Approved` / `Rejected`) and a `Locked` flag once finalised.
