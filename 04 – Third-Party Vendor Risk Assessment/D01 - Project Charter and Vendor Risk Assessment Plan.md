# D01 – Project Charter and Vendor Risk Assessment Plan

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** Third-Party Vendor Risk Assessment  
**Document ID:** GRC-P04-D01  
**Version:** 1.0  
**Status:** Draft – Portfolio Assessment Simulation  
**Prepared:** 24 December 2026

## 1. Executive overview

This project establishes a structured process for identifying, assessing, treating, and monitoring information security risks arising from third-party suppliers. It focuses on suppliers whose services, access, technology, or processing activities may affect the confidentiality, integrity, availability, privacy, or resilience of MeridianPay's services.

The assessment uses an illustrative vendor population and hypothetical service profiles. It is a portfolio exercise, not an assessment of actual suppliers.

## 2. Objectives

1. Establish a risk-based third-party inventory and criticality model.
2. Identify vendor relationships involving sensitive information, system access, critical services, and material dependencies.
3. Define due diligence questions and evidence requirements.
4. Apply a consistent inherent-risk scoring method.
5. Identify potential supplier-related risk scenarios and treatment options.
6. Define contractual security expectations and ongoing monitoring.
7. Establish reassessment, incident escalation, and supplier exit requirements.

## 3. Scope

### In scope
- Cloud infrastructure and hosting providers.
- Payment processing and transaction service providers.
- Identity verification and customer onboarding providers.
- Messaging, email, and notification providers.
- Customer support and CRM platforms.
- Managed security and endpoint service providers.
- Software development and technology support suppliers.
- Suppliers that may access, store, transmit, or process organisational or customer information.

### Out of scope
- Suppliers with no access to organisational information, systems, facilities, or critical business services, unless another risk factor makes them relevant.
- Detailed financial viability, sanctions, legal, or procurement audits, except where those topics inform security due diligence.
- Actual technical testing of third-party environments.

Exclusion from this exercise does not remove the need for procurement, legal, privacy, or business-owner review.

## 4. Assessment criteria and references

Primary guidance:
- ISO/IEC 27036-2:2022 – security requirements for supplier and acquirer relationships.
- NIST SP 800-161 Rev. 1 Update 1 – cybersecurity supply chain risk management.
- NIST SP 1326 (2026) – due diligence assessment considerations for ICT suppliers.
- Nigeria Data Protection Act 2023 – relevant controller/processor and personal-data security obligations where applicable.

Supporting portfolio context:
- Project 01 – Enterprise Cybersecurity Risk Assessment.
- Project 02 – Information Security Policy Development.
- Project 03 – ISO 27001 Gap Assessment.

## 5. Third-party risk management lifecycle

| Stage | Key activity | Required output |
|---|---|---|
| 1. Identify | Capture supplier, service, owner, data, access, and dependency | D02 inventory |
| 2. Classify | Determine criticality and inherent exposure | D02 tiering |
| 3. Due diligence | Issue questionnaire and request evidence | D03 and D05 |
| 4. Assess | Evaluate threats, vulnerabilities, likelihood, and impact | D04 and D06 |
| 5. Decide | Approve, conditionally approve, remediate, restrict, or reject | Recorded decision |
| 6. Contract | Define security, privacy, resilience, and exit obligations | Contract/security schedule |
| 7. Monitor | Review assurance, incidents, changes, and performance | D07 monitoring plan |
| 8. Exit | Revoke access, return/delete data, transfer service, verify closure | Exit checklist |

## 6. Roles and responsibilities

| Role | Proposed responsibility |
|---|---|
| Executive Sponsor / Risk Committee | Approves risk appetite, escalated exceptions, and material residual risks. |
| Procurement / Vendor Management | Owns supplier onboarding, inventory, contract workflow, and relationship records. |
| Business Service Owner | Defines service criticality, dependency, performance, and exit requirements. |
| Information Security / TPRM Lead | Coordinates security due diligence, scoring, risk treatment, and reassessment. |
| IT / Cloud / Engineering | Reviews architecture, access, integrations, technical safeguards, and change dependencies. |
| Privacy / Legal / Compliance | Reviews data-processing roles, legal obligations, contracts, transfers, and regulatory conditions. |
| Business Continuity / Operations | Reviews resilience, recovery, contingency, and service continuity. |
| Internal Audit | Provides independent assurance where assigned; must remain independent of operational ownership. |
| Risk Owner | Recommends treatment and owns residual-risk decisions within delegated authority. |

The actual organisation must approve role assignments and delegated authorities.

## 7. Criticality tiers

| Tier | Definition | Minimum review approach |
|---|---|---|
| Tier 1 – Critical | Failure or compromise could materially disrupt critical payment services, expose highly sensitive data, or create severe legal/operational impact. | Enhanced due diligence before onboarding; annual review at minimum; material-change and incident-triggered review. |
| Tier 2 – High | Supplier processes sensitive information or supports important business operations, but alternatives or workarounds may exist. | Full due diligence before onboarding; annual or risk-based review. |
| Tier 3 – Moderate | Limited sensitive-data exposure or access; disruption has manageable business impact. | Proportionate due diligence; review every 18–24 months or on trigger. |
| Tier 4 – Low | No privileged access or sensitive-data processing; low operational dependency. | Basic screening and periodic review based on risk. |

Review intervals are proposed baselines and should be adjusted to risk, contractual requirements, and regulatory obligations.

## 8. Risk scoring methodology

Likelihood and impact are each rated from 1 to 5. Inherent risk = Likelihood × Impact.

| Score | Rating |
|---:|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

These are project-specific thresholds aligned with the portfolio's Project 01 approach; they are not universal ISO or NIST thresholds.

Impact should consider confidentiality, integrity, availability, privacy, financial loss, regulatory exposure, customer harm, and operational disruption. Likelihood should consider exposure, access, threat activity, control maturity (where evidenced), supplier complexity, and known incidents.

Residual risk may only be scored after relevant control evidence has been reviewed. In this exercise, residual risk remains **Not Assessed**.

## 9. Due diligence decision outcomes

- **Approve:** Due diligence is sufficient and risk is within approved tolerance.
- **Conditionally approve:** Time-bound actions or compensating controls are required, with accountable owners and approval.
- **Defer:** Material information or evidence is missing; onboarding should not proceed until resolved.
- **Reject:** Risk is unacceptable or the supplier cannot meet essential requirements.
- **Reassess:** A material incident, service change, acquisition, subprocessor change, or control failure requires review.

No real supplier decision is made in this portfolio.

## 10. Indicative schedule

| Phase | Indicative duration |
|---|---:|
| Inventory and tiering | 2 business days |
| Questionnaire and evidence design | 2 business days |
| Risk analysis and scoring | 3 business days |
| Treatment and monitoring plan | 2 business days |
| Reporting and quality review | 1 business day |
| **Total** | **10 business days** |

This is a proposed planning schedule, not a record of work performed.

## 11. Document control and limitations

D01–D08 are portfolio deliverables. Version 1.0 identifies the first complete draft and does not imply approval or adoption.

No actual vendors were contacted, no supplier evidence was reviewed, and no technical assessment was conducted. Vendor descriptions, risk scores, and recommendations are illustrative. Actual legal, regulatory, contractual, and data-protection obligations must be confirmed against the organisation's services and processing arrangements.

## References

1. [ISO/IEC 27036-2:2022 – Supplier relationships: requirements](https://www.iso.org/standard/82060.html)
2. [NIST SP 800-161 Rev. 1 Update 1 – Cybersecurity Supply Chain Risk Management](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
3. [NIST SP 1326 – Cybersecurity Supply Chain Risk Management: Due Diligence Assessment Quick-Start Guide](https://csrc.nist.gov/pubs/sp/1326/final)
4. [Nigeria Data Protection Act 2023](https://ndpc.gov.ng/wp-content/uploads/2024/03/Nigeria_Data_Protection_Act_2023.pdf)
