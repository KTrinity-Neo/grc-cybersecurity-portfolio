# Incident Response and Business Continuity

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** Incident Response and Business Continuity  
**Portfolio status:** D01–D08 prepared as a simulated resilience-management exercise  
**Version:** 1.0

> **Project context:** This exercise uses the case-study organisation introduced in earlier portfolio projects. Business services, systems, dependencies, impact estimates, and incident scenarios are illustrative. No live incident, operational test, approved plan, or recovery capability has been verified.

## Project objective

Develop a practical framework for preparing for, responding to, and recovering from cybersecurity incidents and business disruptions. The project combines incident response, Business Impact Analysis (BIA), business continuity, disaster recovery, crisis communications, and exercising.

## Incident Response and Service Resilience

Incident response coordinates the handling of a cybersecurity event. Business continuity maintains priority services during disruption, while disaster recovery restores the technology and data services that support them. These activities are coordinated but are not interchangeable.

```mermaid
flowchart TD
    A[Prepare: people, plans and capabilities] --> B[Detect and report]
    B --> C[Analyse and classify]
    C --> D[Contain]
    D --> E[Eradicate]
    E --> F[Recover and validate]
    F --> G[Post-incident review and improvement]
    G --> A
    H[Business Impact Analysis] --> I[Set service priorities and recovery objectives]
    I --> J[Business Continuity arrangements]
    I --> K[Disaster Recovery procedures]
    J --> L[Exercise, review and improve]
    K --> L
    L --> H
```

## Deliverables

| ID | Document | Purpose |
|---|---|---|
| D01 | [Project Charter and Resilience Assessment Plan](D01%20-%20Project%20Charter%20and%20Resilience%20Assessment%20Plan.md) | Defines scope, governance, approach, assumptions, and work plan. |
| D02 | [Incident Response Policy and Governance Framework](D02%20-%20Incident%20Response%20Policy%20and%20Governance%20Framework.md) | Establishes incident principles, roles, authority, and escalation. |
| D03 | [Incident Response Procedures and Playbooks](D03%20-%20Incident%20Response%20Procedures%20and%20Playbooks.md) | Provides a repeatable response lifecycle and scenario playbooks. |
| D04 | [Business Impact Analysis and Critical Service Assessment](D04%20-%20Business%20Impact%20Analysis%20and%20Critical%20Service%20Assessment.md) | Identifies critical services, impacts, dependencies, and recovery priorities. |
| D05 | [Business Continuity and Crisis Management Plan](D05%20-%20Business%20Continuity%20and%20Crisis%20Management%20Plan.md) | Describes continuity arrangements and crisis coordination. |
| D06 | [Disaster Recovery Strategy and Recovery Procedures](D06%20-%20Disaster%20Recovery%20Strategy%20and%20Recovery%20Procedures.md) | Defines proposed technology recovery strategies and sequencing. |
| D07 | [Incident Communications, Testing and Exercise Plan](D07%20-%20Incident%20Communications%20Testing%20and%20Exercise%20Plan.md) | Sets communication, awareness, testing, and exercise requirements. |
| D08 | [Resilience Risk Register, Improvement Roadmap and Closure Report](D08%20-%20Resilience%20Risk%20Register%20Improvement%20Roadmap%20and%20Closure%20Report.md) | Consolidates risks, actions, governance decisions, and closure criteria. |

## Scope

The exercise considers digital payments, transfers, merchant processing, customer onboarding, digital wallets, business payment APIs, customer support, and supporting corporate functions. Illustrative dependencies include cloud infrastructure, databases, identity services, payment partners, network connectivity, endpoints, directory services, and third-party platforms.

## Methodology and reference points

The approach is informed by:
- NIST SP 800-61 Rev. 3, Incident Response Recommendations and Considerations for Cybersecurity Risk Management.
- NIST SP 800-34 Rev. 1, Contingency Planning Guide for Federal Information Systems.
- ISO 22301:2019, Business Continuity Management Systems.
- ISO/IEC 27001:2022, information security management requirements.
- ISO/IEC 27031, ICT readiness for business continuity.
- Applicable Nigerian legal, regulatory, contractual, and supervisory obligations, subject to confirmation for the organisation's actual licence and services.

## Important limitations

This is a portfolio simulation, not an operationally approved Business Continuity Management System (BCMS), Incident Response Plan, or Disaster Recovery Plan. No business-owner interviews, measured impact data, technical recovery tests, tabletop exercises, legal review, or management approvals have been completed. Recovery objectives and impact ratings are proposed planning assumptions and must be validated before operational use.

Read D01–D08 in numerical order. IDs use the format `GRC-P05-D01` through `GRC-P05-D08`.
