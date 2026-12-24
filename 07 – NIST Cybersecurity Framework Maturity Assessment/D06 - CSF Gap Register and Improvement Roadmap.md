# D06 – CSF Gap Register and Improvement Roadmap

**Document ID:** GRC-P07-D06  
**Project:** NIST Cybersecurity Framework Maturity Assessment  
**Organisation:** MeridianPay Financial Services Ltd.  
**Version:** 1.0  
**Status:** Draft – Portfolio Simulation

## 1. Purpose

Record potential assessment and improvement topics by comparing the selected CSF outcomes with the proposed Target Profile. Because no Current Profile evidence has been reviewed, the entries are validation priorities and must not be described as confirmed gaps or control failures.

## 2. Prioritisation method

Use the portfolio's 5×5 method for preliminary scenario prioritisation:

**Risk score = Likelihood (1–5) × Impact (1–5)**

| Score | Rating |
|---:|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

Scores are illustrative inherent priorities, not NIST ratings. Residual risk is Not Assessed.

## 3. Potential gap register

| ID | CSF Function / area | Potential exposure to validate | L | I | Score | Rating |
|---|---|---|---:|---:|---:|---|
| CSF-GAP-001 | GV – Governance | Cyber risk appetite, escalation and executive accountability may not be formally evidenced. | 3 | 5 | 15 | High |
| CSF-GAP-002 | GV – Policy and oversight | Policy approval, exception governance and management reporting may not be consistently evidenced. | 3 | 4 | 12 | High |
| CSF-GAP-003 | GV – Supply chain | Critical supplier security assurance and reassessment may not be consistently demonstrated. | 4 | 5 | 20 | Critical |
| CSF-GAP-004 | ID – Asset visibility | Hardware, software, cloud services and data inventories may be incomplete or unreconciled. | 4 | 5 | 20 | Critical |
| CSF-GAP-005 | ID – Risk assessment | Threat, vulnerability and business-impact assessments may not be consistently integrated. | 3 | 5 | 15 | High |
| CSF-GAP-006 | PR – Identity and access | Privileged access, authentication and access reviews may not be consistently evidenced. | 4 | 5 | 20 | Critical |
| CSF-GAP-007 | PR – Data and platform security | Encryption, secure configuration, patching and data protection may not be consistently validated. | 3 | 5 | 15 | High |
| CSF-GAP-008 | PR – Awareness | Role-based training and effectiveness measurement may not be consistently demonstrated. | 3 | 3 | 9 | Moderate |
| CSF-GAP-009 | DE – Monitoring | Security event coverage across cloud, identity, endpoint and applications may be incomplete. | 4 | 5 | 20 | Critical |
| CSF-GAP-010 | DE – Analysis | Alert triage, investigation and detection tuning may not be repeatable or measured. | 3 | 4 | 12 | High |
| CSF-GAP-011 | RS – Incident response | Incident roles, escalation, evidence handling and exercises may not be consistently tested. | 3 | 5 | 15 | High |
| CSF-GAP-012 | RC – Recovery | Recovery plans, restoration tests and service dependency validation may be insufficiently evidenced. | 3 | 5 | 15 | High |

## 4. Proposed improvement action plan

| Action ID | Related topic | Proposed action | Priority | Proposed owner | Target horizon |
|---|---|---|---|---|---|
| CSF-ACT-001 | CSF-GAP-001 | Approve cybersecurity risk appetite, accountability and escalation model. | High | Board / Executive / Risk | 0–30 days |
| CSF-ACT-002 | CSF-GAP-002 | Validate policy lifecycle, exception process and management reporting. | High | CISO / GRC | 31–60 days |
| CSF-ACT-003 | CSF-GAP-003 | Establish critical supplier inventory, assurance requirements and reassessment triggers. | Critical | Procurement / Security | 0–60 days |
| CSF-ACT-004 | CSF-GAP-004 | Reconcile asset, software, cloud service and data inventories. | Critical | IT / Cloud / Data Owners | 0–60 days |
| CSF-ACT-005 | CSF-GAP-005 | Integrate threat, vulnerability and business-impact analysis into enterprise risk. | High | Enterprise Risk / Security | 31–90 days |
| CSF-ACT-006 | CSF-GAP-006 | Review privileged access, MFA, joiner-mover-leaver and access recertification. | Critical | IAM / IT Security | 0–60 days |
| CSF-ACT-007 | CSF-GAP-007 | Validate encryption, hardening, patching and secure configuration baselines. | High | IT / Security | 31–90 days |
| CSF-ACT-008 | CSF-GAP-008 | Establish role-based security awareness and measure effectiveness. | Moderate | HR / Security | 31–90 days |
| CSF-ACT-009 | CSF-GAP-009 | Define and validate monitoring coverage for critical systems and data flows. | Critical | SOC / Security Operations | 0–60 days |
| CSF-ACT-010 | CSF-GAP-010 | Standardise alert triage, incident investigation and detection tuning. | High | SOC Lead | 31–90 days |
| CSF-ACT-011 | CSF-GAP-011 | Validate incident procedures and conduct cross-functional tabletop exercises. | High | Incident Response Lead | 31–90 days |
| CSF-ACT-012 | CSF-GAP-012 | Validate recovery priorities, dependencies and restoration tests. | High | IT Operations / Business Owners | 31–90 days |

Target horizons are proposed planning windows, not NIST-prescribed deadlines.

## 5. Action tracking requirements

For each action, maintain:
- Action ID and linked gap ID.
- Evidence-based finding after validation.
- Accountable risk owner and action owner.
- Agreed scope, milestones and target date.
- Dependencies, budget and resources.
- Status: Not Started, In Progress, Pending Validation, Closed or Risk Accepted.
- Implementation evidence and independent validation.
- Residual risk, approval and closure date.

## 6. Governance and escalation

Critical and High topics should be presented to the appropriate risk committee after validation. Risk acceptance must be authorised, time-bound, supported by rationale and reviewed periodically. An action must not be closed solely because documentation has been drafted; closure requires evidence of implementation and, where appropriate, effectiveness testing.

## 7. Status and limitations

All 12 entries are **Potential Validation Topics**. No confirmed cybersecurity deficiencies, control failures or current maturity ratings are reported. Scores are preliminary scenario assumptions only.
