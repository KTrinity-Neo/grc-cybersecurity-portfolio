# NIST Cybersecurity Framework Maturity Assessment

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** NIST Cybersecurity Framework Maturity Assessment  
**Portfolio status:** D01–D08 prepared as a simulated assessment  
**Version:** 1.0

> **Project context:** This project uses the case-study organisation introduced in Project 01. Organisation size, services, systems, security capabilities and risk scenarios are illustrative assumptions. No organisational evidence has been supplied or independently verified.

## Project objective

Establish a structured assessment of cybersecurity risk governance and management using the **NIST Cybersecurity Framework (CSF) 2.0**. The assessment considers all six CSF Functions—Govern, Identify, Protect, Detect, Respond and Recover—and develops a proposed Current Profile evidence baseline, Target Profile, improvement priorities and roadmap.

The CSF describes cybersecurity outcomes; it does not prescribe one mandatory implementation method. Organisational Profiles are used to describe current and target outcomes, while Implementation Tiers characterise the rigor of cybersecurity risk governance and management practices. These concepts must not be conflated. [NIST CSF 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) | [NIST Profiles guidance](https://www.nist.gov/publications/nist-cybersecurity-framework-20-quick-start-guide-creating-and-using-organizational)

## NIST CSF 2.0 Core Functions

The six CSF Functions provide a common structure for understanding and managing cybersecurity risk. They are interconnected and ongoing—not a sequential checklist. The portfolio's selected-outcome assessment considers each Function while recognising that current-state ratings require supporting evidence.

```mermaid
flowchart TB
    R[Cybersecurity Risk Management]
    R --> GV[ GOVERN<br/>Strategy, expectations and oversight ]
    R --> ID[ IDENTIFY<br/>Assets, context and risks ]
    R --> PR[ PROTECT<br/>Safeguards ]
    R --> DE[ DETECT<br/>Find and analyse events ]
    R --> RS[ RESPOND<br/>Incident action ]
    R --> RC[ RECOVER<br/>Restore and improve ]
```

## Deliverables

| ID | Document | Purpose |
|---|---|---|
| D01 | [Project Charter and Assessment Methodology](D01%20-%20Project%20Charter%20and%20Assessment%20Methodology.md) | Defines scope, assessment approach, governance and scoring. |
| D02 | [CSF 2.0 Scope, Organisational Context and Asset Profile](D02%20-%20CSF%202.0%20Scope%20Organisational%20Context%20and%20Asset%20Profile.md) | Establishes business context, critical services, dependencies and profile scope. |
| D03 | [CSF 2.0 Current Profile Assessment Matrix](D03%20-%20CSF%202.0%20Current%20Profile%20Assessment%20Matrix.md) | Maps selected CSF 2.0 outcomes to evidence requests and current status. |
| D04 | [Cybersecurity Governance and Risk Management Assessment](D04%20-%20Cybersecurity%20Governance%20and%20Risk%20Management%20Assessment.md) | Reviews Govern outcomes, oversight, risk strategy and supply-chain governance. |
| D05 | [Target Profile and Implementation Tier Assessment](D05%20-%20Target%20Profile%20and%20Implementation%20Tier%20Assessment.md) | Defines target outcomes and explains the appropriate use of CSF Tiers. |
| D06 | [CSF Gap Register and Improvement Roadmap](D06%20-%20CSF%20Gap%20Register%20and%20Improvement%20Roadmap.md) | Prioritises validation topics and proposed improvement actions. |
| D07 | [Cybersecurity Performance Metrics and Continuous Monitoring Plan](D07%20-%20Cybersecurity%20Performance%20Metrics%20and%20Continuous%20Monitoring%20Plan.md) | Establishes measures, reporting and reassessment triggers. |
| D08 | [CSF 2.0 Assessment Report and Closure Plan](D08%20-%20CSF%202.0%20Assessment%20Report%20and%20Closure%20Plan.md) | Consolidates assessment scope, limitations, priorities and closure criteria. |

## Framework structure

The CSF 2.0 Core is organised into six Functions:
- **Govern (GV):** establish, communicate and monitor cybersecurity risk strategy, expectations and policy.
- **Identify (ID):** understand current cybersecurity risks, assets, suppliers and business context.
- **Protect (PR):** use safeguards to manage cybersecurity risks.
- **Detect (DE):** identify and analyse possible cybersecurity attacks and compromises.
- **Respond (RS):** take action regarding detected cybersecurity incidents.
- **Recover (RC):** restore assets and operations affected by cybersecurity incidents.

The CSF Core is organised through Functions, Categories and Subcategories. This portfolio uses a selected-outcome assessment matrix rather than claiming to assess every CSF 2.0 Subcategory.

## Case-study profile

The scenario describes a Nigerian fintech headquartered in Lagos, with approximately 450 employees, 1.2 million customers, 38 IT staff and five security staff. Services include digital payments, transfers, merchant processing, onboarding, digital wallets and business payment APIs.

Assumed technology includes AWS EC2/RDS/S3/IAM/VPC, on-premises Windows/Active Directory and file services, employee endpoints, mobile/web applications, CRM, APIs and external payment/identity providers. These are scenario assumptions, not verified assets or configurations.

## Assessment approach and limitations

All current-state outcomes remain **Not Assessed** because no interviews, evidence reviews, system inspections or technical tests were performed. The Target Profile is a proposed direction for planning, not a claim of existing capability. No CSF Implementation Tier is assigned: a defensible Tier assessment requires evidence about risk governance and management practices, not a guess based on company size or tool usage.

This is a portfolio exercise, not a NIST certification, independent audit, assurance opinion or statement of actual security maturity. NIST CSF is voluntary guidance and does not itself establish legal compliance. Applicable NDPA, CBN and other obligations must be assessed separately.

## Official references

- [NIST Cybersecurity Framework 2.0 (CSWP 29)](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20)
- [NIST CSF 2.0 Quick-Start Guide for Organizational Profiles (SP 1301)](https://www.nist.gov/publications/nist-cybersecurity-framework-20-quick-start-guide-creating-and-using-organizational)
- [NIST CSF 2.0 Quick-Start Guide for Tiers (SP 1302)](https://www.nist.gov/publications/nist-cybersecurity-framework-20-quick-start-guide-using-csf-tiers)
- [NIST CSF FAQs](https://www.nist.gov/cyberframework/faqs)

**Document IDs:** GRC-P07-D01 through GRC-P07-D08. Version 1.0 denotes the first complete portfolio draft and does not imply organisational approval or implementation.
