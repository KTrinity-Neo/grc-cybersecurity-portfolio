# D04 – Vendor Risk Assessment and Scoring Matrix

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** Third-Party Vendor Risk Assessment  
**Document ID:** GRC-P04-D04  
**Version:** 1.0  
**Status:** Draft – Preliminary Risk Assessment Matrix  
**Prepared:** 24 December 2026

## 1. Purpose

This document defines the scoring method used to compare third-party risk scenarios and applies preliminary inherent-risk estimates to the eight illustrative suppliers in D02.

The scores are scenario-based planning estimates. They are not verified assessments of real suppliers and must not be used as supplier approval decisions.

## 2. Risk assessment dimensions

Assess each supplier across:
- Confidentiality: unauthorised disclosure of organisational, customer, employee, or security information.
- Integrity: unauthorised alteration of transactions, identity records, software, or business data.
- Availability: interruption of critical services or supporting technology.
- Privacy and regulatory exposure: misuse, loss, unlawful processing, or failure to support applicable obligations.
- Operational dependency: concentration, limited alternatives, integration complexity, and recovery capability.
- Supply-chain exposure: subcontractors, software dependencies, opaque ownership, and fourth-party risks.

## 3. Likelihood scale

| Score | Rating | Description |
|---:|---|---|
| 1 | Rare | Highly unlikely under the scenario; limited exposure and strong evidence-supported safeguards. |
| 2 | Unlikely | Could occur but requires unusual conditions. |
| 3 | Possible | Credible scenario with meaningful exposure or uncertainty. |
| 4 | Likely | Elevated exposure, repeated threat opportunity, or material control uncertainty. |
| 5 | Almost Certain | Expected to occur frequently or exposure is pervasive. |

## 4. Impact scale

| Score | Rating | Description |
|---:|---|---|
| 1 | Insignificant | Minimal disruption or data impact; readily recoverable. |
| 2 | Minor | Limited operational or information impact; manageable locally. |
| 3 | Moderate | Noticeable service, customer, or information impact requiring coordinated response. |
| 4 | Major | Significant service disruption, sensitive data exposure, financial loss, or regulatory consequences. |
| 5 | Severe | Critical service failure, large-scale sensitive data compromise, severe customer harm, or existential business impact. |

## 5. Risk calculation and bands

**Inherent risk score = Likelihood × Impact**

| Score | Rating |
|---:|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

These are project-specific thresholds aligned with Project 01; they are not universal ISO/IEC or NIST scoring requirements.

## 6. Preliminary supplier risk assessment

| Vendor ID | Principal scenario | Likelihood | Impact | Inherent score | Rating | Residual status |
|---|---|---:|---:|---:|---|---|
| VEN-001 | Cloud control-plane compromise or provider outage affects production systems and hosted customer data. | 4 | 5 | 20 | Critical | Not Assessed |
| VEN-002 | Payment processor compromise, outage, or integration abuse disrupts transactions or exposes payment-related information. | 4 | 5 | 20 | Critical | Not Assessed |
| VEN-003 | Identity verification provider compromise or inaccurate processing exposes identity data or undermines onboarding integrity. | 4 | 4 | 16 | High | Not Assessed |
| VEN-004 | Managed security provider misuse or compromise exposes security telemetry or privileged monitoring access. | 3 | 4 | 12 | High | Not Assessed |
| VEN-005 | CRM compromise exposes customer support records or enables unauthorised access to customer cases. | 3 | 4 | 12 | High | Not Assessed |
| VEN-006 | Messaging provider compromise, delay, or outage affects OTP delivery and transaction notifications. | 3 | 4 | 12 | High | Not Assessed |
| VEN-007 | Development supplier compromise introduces malicious code or exposes source code and development credentials. | 3 | 4 | 12 | High | Not Assessed |
| VEN-008 | HR/payroll SaaS compromise exposes employee personal and payroll information. | 3 | 3 | 9 | Moderate | Not Assessed |

## 7. Score rationale

The likelihood and impact estimates reflect the assumed service dependency, data sensitivity, and potential access profile described in D02. They do not represent measured threat frequency or verified supplier control maturity.

The estimates are intentionally conservative where suppliers support critical services or process sensitive data. They must be recalibrated using actual architecture, due diligence responses, independent assurance, incident history, contract terms, and business impact analysis.

## 8. Residual risk assessment requirements

Residual risk must not be calculated by arbitrarily subtracting points from inherent risk. Before assigning a residual score, the assessor must:

1. Identify the control or contractual safeguard relevant to the risk scenario.
2. Obtain evidence that the safeguard exists and applies to the service in scope.
3. Evaluate design and, where possible, operating effectiveness.
4. Consider evidence period, exceptions, scope limitations, and subcontractor coverage.
5. Reassess likelihood and impact based on the evidence.
6. Record the residual score, rationale, risk owner, and acceptance decision.

**Current residual risk:** Not Assessed for all eight suppliers because no vendor evidence has been supplied or reviewed.

## 9. Due diligence decision guidance

| Result | Suggested decision |
|---|---|
| Critical inherent risk | Enhanced due diligence and executive risk review before onboarding or renewal. |
| High inherent risk | Full due diligence, documented treatment plan, and accountable owner. |
| Moderate inherent risk | Proportionate due diligence and scheduled review. |
| Low inherent risk | Basic due diligence and periodic monitoring. |
| Material evidence gaps | Defer final decision or apply documented restrictions until resolved. |

A high inherent score does not automatically mean a supplier must be rejected. The organisation must evaluate evidence, available alternatives, treatment options, and risk appetite.

## 10. Limitations

The assessment is a scenario exercise. No supplier questionnaire responses, audit reports, certifications, penetration test results, incident history, architecture diagrams, contracts, or service performance data have been reviewed. All scores are preliminary inherent-risk estimates only.

## References

1. [ISO/IEC 27036-2:2022](https://www.iso.org/standard/82060.html)
2. [NIST SP 800-161 Rev. 1 Update 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
3. [NIST SP 1326 – Due Diligence Assessment Quick-Start Guide](https://csrc.nist.gov/pubs/sp/1326/final)
