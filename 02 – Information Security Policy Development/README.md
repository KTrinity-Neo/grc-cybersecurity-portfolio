# Project 02 – Information Security Policy Development

## Project Overview

This project develops a coherent, management-ready information security policy framework for **MeridianPay Financial Services Ltd.**, a Nigerian fintech organisation introduced in Project 01.

The purpose is to establish management direction, mandatory security requirements, clear responsibilities, and a controlled lifecycle for creating, approving, communicating, reviewing, and maintaining information security policies.

**Project Context:** This project uses a simulated organisational environment to demonstrate the development of an information security policy framework. The deliverables are proposed documents and do not represent formal organisational approval or implementation.

## Business Scenario

MeridianPay provides digital payments, transfers, merchant processing, digital wallets, customer onboarding, and business payment APIs. Its assumed technology environment includes cloud infrastructure, business applications, customer and transaction data, employee endpoints, on-premises identity services, and third-party service providers.

The organisation requires a documented policy framework that supports confidentiality, integrity, availability, regulatory awareness, consistent employee behaviour, and accountable security governance.

## Project Objectives

- Establish an organisation-wide Enterprise Information Security Policy.
- Define policy ownership, approval authority, responsibilities, and accountability.
- Set mandatory requirements for access control, asset handling, data protection, acceptable use, endpoint security, incident reporting, supplier security, and resilience.
- Define how supporting policies, standards, procedures, and guidelines relate to the top-level policy.
- Establish policy publication, awareness, exception, review, and version-control processes.
- Map policy topics to recognised frameworks without claiming certification or compliance.

## Information Security Policy Framework

This hierarchy shows how the enterprise policy is supported by more detailed requirements and practical guidance. The lifecycle below describes how policy documents are governed from drafting through review.

```mermaid
flowchart TD
    A[Enterprise Information Security Policy] --> B[Supporting Policies]
    B --> C[Standards]
    C --> D[Procedures]
    D --> E[Guidelines and Work Instructions]
    F[Draft] --> G[Review]
    G --> H[Management Approval]
    H --> I[Publish and Communicate]
    I --> J[Implement and Monitor]
    J --> K[Periodic Review]
    K --> F
```

## Deliverables

| ID | Deliverable | Document ID | Purpose |
|---|---|---|---|
| D01 | Project Charter and Policy Development Plan | GRC-P02-D01 | Defines scope, governance, approach, assumptions, and deliverables. |
| D02 | Enterprise Information Security Policy | GRC-P02-D02 | Establishes management direction and mandatory organisation-wide requirements. |
| D03 | Supporting Policy and Standards Catalogue | GRC-P02-D03 | Defines the document hierarchy and proposed supporting document suite. |
| D04 | Policy Governance, Roles and Responsibilities Matrix | GRC-P02-D04 | Assigns proposed ownership, approval, implementation, and oversight responsibilities. |
| D05 | Policy Lifecycle and Document Control Procedure | GRC-P02-D05 | Defines drafting, review, approval, publication, revision, and retirement. |
| D06 | Policy Exception and Risk Acceptance Register | GRC-P02-D06 | Defines exception assessment, approval, monitoring, and closure. |
| D07 | Policy Communication and Security Awareness Plan | GRC-P02-D07 | Defines communication, awareness, acknowledgement, and measurement. |
| D08 | Policy Implementation Roadmap and Review Tracker | GRC-P02-D08 | Prioritises adoption and tracks proposed actions, reviews, and measures. |

## Document Index

1. [D01 – Project Charter and Policy Development Plan](D01%20-%20Project%20Charter%20and%20Policy%20Development%20Plan.md)
2. [D02 – Enterprise Information Security Policy](D02%20-%20Enterprise%20Information%20Security%20Policy.md)
3. [D03 – Supporting Policy and Standards Catalogue](D03%20-%20Supporting%20Policy%20and%20Standards%20Catalogue.md)
4. [D04 – Policy Governance, Roles and Responsibilities Matrix](D04%20-%20Policy%20Governance%2C%20Roles%20and%20Responsibilities%20Matrix.md)
5. [D05 – Policy Lifecycle and Document Control Procedure](D05%20-%20Policy%20Lifecycle%20and%20Document%20Control%20Procedure.md)
6. [D06 – Policy Exception and Risk Acceptance Register](D06%20-%20Policy%20Exception%20and%20Risk%20Acceptance%20Register.md)
7. [D07 – Policy Communication and Security Awareness Plan](D07%20-%20Policy%20Communication%20and%20Security%20Awareness%20Plan.md)
8. [D08 – Policy Implementation Roadmap and Review Tracker](D08%20-%20Policy%20Implementation%20Roadmap%20and%20Review%20Tracker.md)

## Document Identification and Version Control

Project 02 deliverables use the convention **GRC-P02-Dxx**:

- **GRC** – Governance, Risk and Compliance portfolio.
- **P02** – Project 02.
- **Dxx** – Deliverable number.

Each document includes its own version, status, owner, and revision history. Version 1.0 identifies the initial complete portfolio draft; it does **not** mean that a document has been formally approved or put into effect. GitHub commit history provides additional change traceability.

## Reference Frameworks

- **ISO/IEC 27001:2022**, particularly Clause 5.2 (Information Security Policy), Clause 5.3 (Organisational roles, responsibilities and authorities), Clause 7.5 (Documented information), and relevant Annex A controls including 5.1 (Policies for information security).
- **ISO/IEC 27002:2022**, guidance for information security controls.
- **NIST Cybersecurity Framework (CSF) 2.0**, especially the Govern function.
- **NIST SP 800-12 Rev. 1**, An Introduction to Information Security.
- **Nigeria Data Protection Act 2023** and applicable Central Bank of Nigeria requirements, only where applicability is confirmed against the organisation's actual licence, services, data processing activities, and regulatory status.

These references inform the design. This project is not an ISO certification audit, legal opinion, or proof of regulatory compliance.

## Relationship to Project 01

Project 01 identified preliminary cybersecurity risk themes for the MeridianPay scenario. Project 02 translates relevant governance and control expectations into proposed policy requirements. These risk themes are design inputs only; they remain scenario-based and must not be represented as verified control failures.

## Project Status and Integrity

Deliverables are maintained in draft status. Approval, implementation, employee acknowledgement, control effectiveness, and compliance are not claimed. In a real engagement, the documents would require stakeholder consultation, legal and regulatory validation, formal approval, implementation, and evidence-based review.

---

**Portfolio:** GRC Cybersecurity Portfolio  
**Project:** 02 – Information Security Policy Development  
**Organisation:** MeridianPay Financial Services Ltd.  
**Deliverables:** D01–D08
