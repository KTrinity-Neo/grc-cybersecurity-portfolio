# Third-Party Vendor Risk Assessment

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** Third-Party Vendor Risk Assessment  
**Portfolio status:** D01–D08 prepared as a simulated vendor-risk management exercise  
**Version:** 1.0

> **Project context:** This is a simulated case study using the organisation introduced in Projects 01–03. Vendor names and profiles are illustrative, not real counterparties. No supplier evidence, contracts, assurance reports, interviews, or technical test results have been received or independently verified. Risk scores are preliminary scenario estimates, not verified vendor ratings or procurement decisions.

## Project objective

Demonstrate a practical third-party risk management (TPRM) lifecycle: identify suppliers and service dependencies, classify vendor criticality, conduct due diligence, assess inherent and residual risk, define security requirements, document risk treatment, and establish ongoing monitoring and exit arrangements.

The exercise covers ICT and business service providers that may process personal data, access organisational systems, support critical services, or create material operational dependencies.

## Third-Party Risk Management Lifecycle

The lifecycle connects supplier onboarding and due diligence with risk-based oversight throughout the relationship. Monitoring intensity should reflect the supplier's criticality, access, data handled, and service dependency.

```mermaid
flowchart TD
    A[Identify business need and supplier] --> B[Inventory and classify criticality]
    B --> C[Due diligence and evidence request]
    C --> D[Assess inherent risk]
    D --> E[Contractual safeguards and approval]
    E --> F[Onboard and manage supplier]
    F --> G[Monitor performance, security and changes]
    G --> H[Periodic or event-driven reassessment]
    H --> I{Continue relationship?}
    I -->|Yes| F
    I -->|No| J[Exit, revoke access and return or delete data]
```

## Deliverables

| ID | Document | Purpose |
|---|---|---|
| D01 | [Project Charter and Vendor Risk Assessment Plan](D01%20-%20Project%20Charter%20and%20Vendor%20Risk%20Assessment%20Plan.md) | Defines objectives, scope, governance, assessment methodology, and lifecycle. |
| D02 | [Third-Party Inventory and Criticality Classification](D02%20-%20Third-Party%20Inventory%20and%20Criticality%20Classification.md) | Establishes a sample vendor inventory, service dependencies, data access, and tiering. |
| D03 | [Vendor Due Diligence Questionnaire](D03%20-%20Vendor%20Due%20Diligence%20Questionnaire.md) | Provides structured security, privacy, resilience, and supply-chain questions. |
| D04 | [Vendor Risk Assessment and Scoring Matrix](D04%20-%20Vendor%20Risk%20Assessment%20and%20Scoring%20Matrix.md) | Defines scoring and applies preliminary scenario-based risk assessments. |
| D05 | [Vendor Evidence and Due Diligence Review Matrix](D05%20-%20Vendor%20Evidence%20and%20Due%20Diligence%20Review%20Matrix.md) | Lists evidence to request, review criteria, and evidence status. |
| D06 | [Third-Party Risk Register and Assessment Findings](D06%20-%20Third-Party%20Risk%20Register%20and%20Assessment%20Findings.md) | Consolidates risk scenarios, exposures, and validation requirements. |
| D07 | [Vendor Risk Treatment and Monitoring Plan](D07%20-%20Vendor%20Risk%20Treatment%20and%20Monitoring%20Plan.md) | Defines proposed mitigations, contractual safeguards, monitoring, and exit planning. |
| D08 | [Third-Party Risk Assessment Report and Closure Plan](D08%20-%20Third-Party%20Risk%20Assessment%20Report%20and%20Closure%20Plan.md) | Summarises the exercise, limitations, decisions required, and closure criteria. |

## Assessment principles

- Assess the service and relationship, not just the vendor's general reputation.
- Consider data sensitivity, system access, service criticality, concentration, subcontractors, jurisdiction, and substitutability.
- Apply enhanced due diligence to critical and high-risk suppliers.
- Distinguish inherent risk from residual risk; residual risk cannot be reduced without verified control evidence.
- A questionnaire response or certification is evidence to evaluate, not automatic proof of control effectiveness.
- Contractual security obligations, incident notification, audit rights, data return/deletion, subcontracting, continuity, and termination must be addressed proportionately.
- Reassess suppliers throughout the relationship and when material changes or incidents occur.

## Methodology and references

This portfolio uses a risk-based approach informed by:
- ISO/IEC 27036-2:2022, supplier relationship information security requirements.
- NIST SP 800-161 Rev. 1 Update 1, cybersecurity supply chain risk management.
- NIST SP 1326 (2026), due diligence assessment quick-start guidance.
- Nigeria Data Protection Act 2023, where the actual processing relationship and legal applicability require it to be considered.

## Reading order

Read D01–D08 in numerical order. Vendor IDs (VEN-001 onward), evidence IDs (EVD-001 onward), risk IDs (TPR-001 onward), and action IDs (VRA-001 onward) are used consistently across the deliverables.

## Important limitations

All vendors are illustrative. No real supplier has been contacted or assessed. No contract, SOC report, ISO certificate, penetration test, privacy assessment, data-processing agreement, or continuity evidence has been reviewed. The scores and risk scenarios are hypothetical planning estimates only. No supplier approval, rejection, compliance conclusion, or actual residual-risk acceptance is made.
