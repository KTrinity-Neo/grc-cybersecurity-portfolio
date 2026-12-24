# D06 – Third-Party Risk Register and Assessment Findings

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** Third-Party Vendor Risk Assessment  
**Document ID:** GRC-P04-D06  
**Version:** 1.0  
**Status:** Draft – Scenario-Based Risk Register  
**Prepared:** 24 December 2026

## 1. Purpose

This register consolidates the principal third-party risk scenarios identified from the illustrative vendor inventory and preliminary assessment in D02 and D04.

The entries are **potential risk scenarios**, not verified supplier deficiencies or confirmed incidents. No supplier evidence has been reviewed.

## 2. Risk register

| Risk ID | Vendor ID | Risk scenario | Potential consequence | Likelihood | Impact | Inherent score | Rating | Residual status |
|---|---|---|---|---:|---:|---:|---|---|
| TPR-001 | VEN-001 | Cloud control-plane compromise, misconfiguration, or provider outage affects hosted production services. | Customer data exposure, service outage, transaction disruption, recovery delay. | 4 | 5 | 20 | Critical | Not Assessed |
| TPR-002 | VEN-002 | Payment processor compromise, service outage, or API abuse affects transaction processing. | Payment disruption, transaction integrity issues, customer harm, financial and regulatory exposure. | 4 | 5 | 20 | Critical | Not Assessed |
| TPR-003 | VEN-003 | Identity provider compromise, inaccurate verification, or unauthorised disclosure affects onboarding. | Identity data exposure, fraudulent onboarding, privacy impact, service interruption. | 4 | 4 | 16 | High | Not Assessed |
| TPR-004 | VEN-004 | Managed security provider account compromise or misuse exposes logs or privileged monitoring tools. | Reduced detection capability, security intelligence exposure, unauthorised access. | 3 | 4 | 12 | High | Not Assessed |
| TPR-005 | VEN-005 | CRM account compromise or insecure configuration exposes customer support records. | Personal data disclosure, account abuse, reputational harm. | 3 | 4 | 12 | High | Not Assessed |
| TPR-006 | VEN-006 | Messaging provider outage or compromise disrupts OTP and transaction notifications. | Authentication friction, delayed customer alerts, service degradation, fraud opportunity. | 3 | 4 | 12 | High | Not Assessed |
| TPR-007 | VEN-007 | Development supplier compromise introduces malicious code or exposes source code and credentials. | Software supply-chain compromise, unauthorised changes, production compromise. | 3 | 4 | 12 | High | Not Assessed |
| TPR-008 | VEN-008 | HR/payroll platform compromise exposes employee identity and payroll information. | Employee privacy harm, fraud, payroll disruption, legal exposure. | 3 | 3 | 9 | Moderate | Not Assessed |

## 3. Cross-vendor risk themes

### Concentration and dependency
Critical services may depend on a small number of providers or shared cloud and network infrastructure. A common provider failure could affect multiple services simultaneously.

### Fourth-party and subcontractor exposure
A supplier may depend on hosting, identity, support, software, or telecommunications providers. These dependencies may introduce risk beyond the direct contractual relationship.

### Access and integration risk
API credentials, service accounts, remote support access, administrative privileges, and shared operational tools can create pathways into organisational environments.

### Data protection and location risk
Suppliers may process personal or financial information across multiple regions. Processing roles, locations, transfers, retention, and subcontractor arrangements require validation.

### Resilience and exit risk
A supplier may meet technical security requirements but still create material continuity risk if recovery commitments are inadequate or migration to an alternative is difficult.

## 4. Assessment observations

The portfolio exercise identifies eight material supplier risk scenarios. Three are rated Critical, four High, and one Moderate based on the illustrative likelihood and impact assumptions.

These are not audit findings. The absence of supplier evidence means the assessment cannot determine whether any supplier's controls are effective or deficient.

## 5. Validation priorities

| Priority | Risk IDs | Required validation |
|---|---|---|
| Critical | TPR-001, TPR-002 | Confirm service architecture, privileged access, data flows, independent assurance, incident response, resilience, and contractual safeguards. |
| High | TPR-003 to TPR-007 | Confirm data handling, access, integration security, subcontractors, incident notification, and relevant assurance. |
| Moderate | TPR-008 | Confirm HR data scope, access controls, privacy terms, retention, and recovery arrangements. |

## 6. Risk ownership

| Risk ID | Proposed risk owner |
|---|---|
| TPR-001 | Head of Cloud / IT Operations |
| TPR-002 | Head of Payments / Business Service Owner |
| TPR-003 | Head of Customer Onboarding / Privacy Lead |
| TPR-004 | Head of Information Security |
| TPR-005 | Head of Customer Operations |
| TPR-006 | Head of Customer Communications / IT |
| TPR-007 | Head of Engineering |
| TPR-008 | Head of Human Resources |

These are proposed role owners; actual accountability must be assigned by management.

## 7. Linkage to treatment

Each risk should be linked to:
- A completed due diligence questionnaire (D03).
- Evidence review records (D05).
- Contractual and technical treatment actions (D07).
- A named accountable risk owner.
- A residual risk assessment and acceptance record after evidence review.

## 8. Current status and limitations

All eight risk scenarios are recorded as preliminary inherent risks. Residual risk remains Not Assessed. No supplier weakness, breach, nonconformity, or control failure is confirmed. The risk register must be updated when actual supplier evidence and business-owner input become available.

## References

1. [ISO/IEC 27036-2:2022](https://www.iso.org/standard/82060.html)
2. [NIST SP 800-161 Rev. 1 Update 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
3. [NIST SP 1326 – Due Diligence Assessment Quick-Start Guide](https://csrc.nist.gov/pubs/sp/1326/final)
