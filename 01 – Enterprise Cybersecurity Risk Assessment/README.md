# Enterprise Cybersecurity Risk Assessment

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** Enterprise Cybersecurity Risk Assessment  
**Portfolio status:** D01–D08 documentation prepared as a simulation  
**Version:** 1.0

> **Project context:** This is a simulated portfolio case study. No real organisation or environment has been assessed; control effectiveness and regulatory compliance have not been verified, and no remediation is represented as implemented.

## Risk Assessment Lifecycle

The diagram below shows the assessment workflow used throughout D01–D08. Risk treatment and monitoring are iterative: new evidence or changes in the environment may require reassessment.

```mermaid
flowchart TD
    A[Define scope and context] --> B[Identify assets and dependencies]
    B --> C[Identify threats and vulnerabilities]
    C --> D[Analyse likelihood and impact]
    D --> E[Evaluate and prioritise risks]
    E --> F[Select risk treatment]
    F --> G[Assign owners and track actions]
    G --> H[Monitor, review and reassess]
    H --> B
```

## Deliverables

| ID | Document | Purpose |
|---|---|---|
| D01 | [Project Charter and Assessment Plan](D01%20-%20Project%20Charter%20and%20Assessment%20Plan.md) | Defines objectives, scope, methodology, roles, assumptions, and assessment plan. |
| D02 | [Enterprise Asset Inventory](D02%20-%20Enterprise%20Asset%20Inventory.md) | Identifies scenario assets, owners, classifications, criticality, and dependencies. |
| D03 | [Threat and Vulnerability Catalogue](D03%20-%20Threat%20and%20Vulnerability%20Catalogue.md) | Documents plausible threat events, vulnerabilities, and risk scenarios. |
| D04 | [Cybersecurity Risk Register and Risk Analysis](D04%20-%20Cybersecurity%20Risk%20Register%20and%20Risk%20Analysis.md) | Records preliminary risk statements, inherent ratings, owners, and evidence needs. |
| D05 | [Risk Treatment Plan and Remediation Tracker](D05%20-%20Risk%20Treatment%20Plan%20and%20Remediation%20Tracker.md) | Proposes treatment options, accountable roles, actions, and completion criteria. |
| D06 | [Security Control Assessment and Evidence Matrix](D06%20-%20Security%20Control%20Assessment%20and%20Evidence%20Matrix.md) | Defines control domains, evidence requests, and assessment criteria. |
| D07 | [Assessment Findings and Management Report](D07%20-%20Assessment%20Findings%20and%20Management%20Report.md) | Consolidates preliminary risk results, evidence gaps, and management priorities. |
| D08 | [Assessment Closure and Continuous Monitoring Plan](D08%20-%20Assessment%20Closure%20and%20Continuous%20Monitoring%20Plan.md) | Defines closure criteria, risk handover, monitoring, KRIs, KPIs, and governance. |

## How to Read This Project

Read the deliverables in numerical order, from D01 through D08. Each document builds on the preceding work and uses shared asset IDs, risk IDs, and remediation action IDs where applicable.

## Assessment Integrity

- Risk ratings are preliminary scenario estimates, not measured probabilities.
- Control domains remain **Not Assessed** where no supporting evidence has been reviewed.
- Residual risk remains undetermined until relevant controls are evidenced and evaluated.
- Regulatory applicability must be validated against the actual licence, services, processing activities, and legal obligations of any real organisation.
- Framework references do not constitute certification or a compliance conclusion.

## Reference Frameworks

The assessment approach is informed by ISO/IEC 27005:2022, ISO/IEC 27001, NIST SP 800-30 Rev. 1, NIST Cybersecurity Framework 2.0, and NIST SP 800-53 Rev. 5. Their use is for learning and portfolio demonstration only.
