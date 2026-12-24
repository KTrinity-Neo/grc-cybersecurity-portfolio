# Nigerian Data Protection Compliance Assessment

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** Nigerian Data Protection Compliance Assessment  
**Portfolio status:** D01–D08 prepared as a simulated compliance assessment  
**Version:** 1.0

> **Project context:** This project applies Nigerian data protection requirements to the case-study organisation introduced in Project 01. Processing activities, systems, volumes, data categories, vendors and scenarios are illustrative. No organisational records, contracts, privacy notices, system configurations or audit evidence have been supplied or independently verified.

## Project objective

Assess the case-study organisation's proposed personal-data processing environment against the Nigeria Data Protection Act 2023 (NDPA) and relevant Nigeria Data Protection Commission (NDPC) requirements, including the General Application and Implementation Directive 2025 (GAID 2025). Identify evidence needed to evaluate accountability, lawful processing, transparency, data-subject rights, security, processor governance, retention, DPIAs and international transfers.

## Personal Data Lifecycle

The diagram illustrates common stages to examine when assessing personal-data processing. Appropriate safeguards, transparency, lawful purpose, retention limits, and data-subject rights should be considered throughout the lifecycle—not only at collection.

```mermaid
flowchart LR
    A[Collect] --> B[Use and Process]
    B --> C[Store and Protect]
    C --> D[Share or Disclose]
    D --> E[Retain and Review]
    E --> F[Delete or Anonymise]
    C -.-> G[Access, Security and Accountability]
    G -.-> B
    H[Data Subject Rights and Transparency] -.-> A
    H -.-> B
    H -.-> D
    H -.-> E
```

## Deliverables

| ID | Document | Purpose |
|---|---|---|
| D01 | [Project Charter and Assessment Methodology](D01%20-%20Project%20Charter%20and%20Assessment%20Methodology.md) | Defines scope, objectives, assessment approach and limitations. |
| D02 | [Personal Data Inventory and Processing Activities Register](D02%20-%20Personal%20Data%20Inventory%20and%20Processing%20Activities%20Register.md) | Maps proposed processing activities, data subjects, data categories, purposes and recipients. |
| D03 | [NDPA and GAID Requirements Assessment Matrix](D03%20-%20NDPA%20and%20GAID%20Requirements%20Assessment%20Matrix.md) | Maps key statutory and directive requirements to expected evidence. |
| D04 | [Lawful Basis, Privacy Notice and Data Subject Rights Assessment](D04%20-%20Lawful%20Basis%20Privacy%20Notice%20and%20Data%20Subject%20Rights%20Assessment.md) | Sets out lawful-basis review, transparency and rights-handling assessment. |
| D05 | [DPIA, Records of Processing and Cross-Border Transfer Assessment](D05%20-%20DPIA%20Records%20of%20Processing%20and%20Cross-Border%20Transfer%20Assessment.md) | Covers high-risk processing, processing records, retention and international transfers. |
| D06 | [Data Security, Processor Governance and Breach Management Assessment](D06%20-%20Data%20Security%20Processor%20Governance%20and%20Breach%20Management%20Assessment.md) | Assesses security measures, processor controls and breach readiness. |
| D07 | [Potential Compliance Gap Register and Remediation Plan](D07%20-%20Potential%20Compliance%20Gap%20Register%20and%20Remediation%20Plan.md) | Prioritises evidence-validation topics and proposed remediation actions. |
| D08 | [Data Protection Assessment Report and Closure Plan](D08%20-%20Data%20Protection%20Assessment%20Report%20and%20Closure%20Plan.md) | Consolidates scope, limitations, preliminary risk themes and closure requirements. |

## Organisation and assessment context

The case study concerns a Nigerian fintech providing digital payments, transfers, merchant processing, customer onboarding, digital wallets and business payment APIs. The scenario assumes approximately 1.2 million customers, 450 employees, 38 IT staff, five security staff and 15 third-party vendors. These figures are scenario assumptions, not verified organisational data.

Potential processing environments include mobile and web applications, customer relationship management, identity verification, payment processing, cloud infrastructure, employee systems, support channels and third-party services. Actual controller/processor roles, processing locations, data categories, volumes and regulatory obligations must be confirmed.

## Assessment criteria and reference points

- **Nigeria Data Protection Act 2023:** primary legislation for the assessment.
- **NDPC General Application and Implementation Directive 2025 (GAID 2025):** regulatory implementation guidance to be considered alongside the Act.
- **NDPC guidance and official services:** for current registration, filing and compliance processes.
- **ISO/IEC 27701:** optional privacy information management reference.
- **NIST Privacy Framework:** supporting risk-management reference, not Nigerian law.

Key NDPA topics include principles and lawful processing (sections 24–26), information to data subjects (section 27), data privacy impact assessments (section 28), controller/processor obligations (section 29), sensitive personal data (section 30), children and persons lacking capacity (section 31), DPOs for controllers of major importance (section 32), data-subject rights (sections 34–38), security and breaches (sections 39–40), and international transfers (sections 41–43).

## Assessment status and limitations

All control and requirement statuses are **Not Assessed** unless a document explicitly labels an item as a scenario assumption or proposed assessment step. No evidence has been provided to confirm implementation or non-compliance. Potential gaps are evidence-validation topics, not confirmed statutory breaches or audit findings.

This is a portfolio exercise, not legal advice, a formal NDPC audit, a compliance certification, or an assurance opinion. Applicability of controller/processor classification, data-controller-of-major-importance status, registration, DPO designation, filing obligations and any sector-specific CBN requirements must be confirmed by qualified Nigerian privacy/legal professionals against the organisation's actual processing, licence and current regulatory instruments.

## Read in numerical order

Start with D01 and proceed through D08. Document IDs use the format `GRC-P06-D01` through `GRC-P06-D08`. Version 1.0 identifies the first complete portfolio draft; it does not imply management approval or implementation.

## Official references

- [Nigeria Data Protection Act 2023 – NDPC official PDF](https://ndpc.gov.ng/wp-content/uploads/2024/03/Nigeria_Data_Protection_Act_2023.pdf)
- [NDPC General Application and Implementation Directive 2025 – official PDF](https://ndpc.gov.ng/wp-content/uploads/2025/03/NDP-ACT-GAID-2025-MARCH-20TH.pdf)
- [NDPC Information Management Portal](https://services.ndpc.gov.ng/)
- [NDPC official website](https://ndpc.gov.ng/)
