# D07 – Vendor Risk Treatment and Monitoring Plan

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** Third-Party Vendor Risk Assessment  
**Document ID:** GRC-P04-D07  
**Version:** 1.0  
**Status:** Draft – Proposed Treatment and Monitoring Plan  
**Prepared:** 24 December 2026

## 1. Purpose

This document proposes treatment actions for the supplier risk scenarios in D06 and establishes a lifecycle monitoring plan. Actions are recommendations only; they have not been approved, implemented, or validated.

## 2. Risk treatment options

- **Mitigate:** Implement technical, contractual, operational, or governance safeguards.
- **Avoid:** Do not enter into or continue a relationship where risk cannot be brought within tolerance.
- **Transfer / share:** Allocate specific responsibilities or financial consequences contractually or through insurance, recognising that accountability cannot be fully outsourced.
- **Accept:** Retain residual risk through an authorised, documented decision by the accountable risk owner.

## 3. Proposed treatment action register

| Action ID | Related risk | Proposed action | Proposed owner | Priority | Closure evidence |
|---|---|---|---|---|---|
| VRA-001 | TPR-001 | Validate cloud architecture, shared-responsibility boundaries, privileged access, logging, encryption, resilience, and independent assurance. | Head of Cloud / IT Operations | Critical | Reviewed architecture, assurance report, access evidence, resilience test, approved risk decision. |
| VRA-002 | TPR-002 | Review payment API security, transaction integrity controls, incident coordination, service availability, subcontractors, and contractual protections. | Head of Payments | Critical | API assessment, assurance evidence, incident clauses, SLA, continuity evidence. |
| VRA-003 | TPR-003 | Validate identity-data flows, processing roles, verification integrity, retention, access, subprocessor and transfer arrangements. | Customer Onboarding / Privacy Lead | High | Data-flow map, DPA, assurance evidence, privacy review, remediation record. |
| VRA-004 | TPR-004 | Restrict and monitor provider access; review MFA, privileged accounts, log handling, incident escalation, and service continuity. | Head of Information Security | High | Access review, MFA evidence, monitoring configuration, contractual safeguards. |
| VRA-005 | TPR-005 | Validate CRM tenant security, role permissions, export controls, audit logs, retention, and breach notification terms. | Head of Customer Operations | High | Configuration review, access report, DPA, audit-log evidence. |
| VRA-006 | TPR-006 | Review OTP and notification delivery resilience, API credentials, abuse protection, data minimisation, and alternate delivery arrangements. | Head of IT / Customer Communications | High | API security evidence, delivery SLA, failover test, data-processing terms. |
| VRA-007 | TPR-007 | Enforce controlled development access, MFA, code review, secure build pipelines, secrets management, dependency checks, and release approval. | Head of Engineering | High | Access records, SDLC evidence, pipeline controls, code review and dependency scan summaries. |
| VRA-008 | TPR-008 | Validate HR data access, encryption, retention, privacy terms, supplier support access, and deletion at termination. | Head of Human Resources | Moderate | DPA, access review, retention/deletion evidence, security assurance. |

## 4. Contractual security requirements

Contracts and security schedules should address, proportionate to supplier risk:

1. Defined service scope, permitted access, and security responsibilities.
2. Confidentiality, data ownership, and permitted processing instructions.
3. Security controls and minimum technical/organisational safeguards.
4. MFA, least privilege, privileged access, and secure remote support.
5. Vulnerability disclosure, remediation timelines, and security testing.
6. Incident notification without undue delay and within a contractually defined timeframe that supports the organisation's legal obligations.
7. Cooperation with investigation, evidence preservation, and regulatory/customer response.
8. Subprocessor disclosure, flow-down obligations, and change notification.
9. Data location, cross-border transfer, retention, return, and secure deletion.
10. Availability, service levels, business continuity, disaster recovery, and agreed RTO/RPO.
11. Audit, assurance, and information rights proportionate to risk.
12. Termination assistance, transition support, access revocation, and data disposition.
13. Liability, indemnity, insurance, and dispute provisions reviewed by Legal.

Contract clauses must be tailored and reviewed by qualified legal and privacy stakeholders. A contract does not replace technical due diligence or ongoing monitoring.

## 5. Ongoing monitoring framework

| Supplier tier | Baseline review frequency | Example monitoring activities |
|---|---|---|
| Tier 1 – Critical | At least annually; continuous event-triggered oversight | Annual enhanced review, assurance reports, incidents, SLA, recovery tests, major changes, subcontractors. |
| Tier 2 – High | At least annually or risk-based | Annual questionnaire/evidence refresh, access and incident review, service performance, material changes. |
| Tier 3 – Moderate | Every 18–24 months or on trigger | Proportionate evidence refresh, contract and privacy review, incident/change monitoring. |
| Tier 4 – Low | Periodic, based on exposure | Basic supplier validation and review on material change. |

These are proposed minimum planning intervals. More frequent reviews may be required by risk, contract, law, regulation, or service criticality.

## 6. Event-triggered reassessment

Initiate an out-of-cycle review when:
- A supplier reports or is suspected of experiencing a security incident.
- A critical vulnerability affects the supplied service.
- A supplier changes hosting region, ownership, service architecture, or key subcontractor.
- A major SLA failure or outage occurs.
- An assurance report expires or identifies a material qualification.
- The service begins processing new data categories or gains new access.
- Contract renewal or termination is approaching.
- The supplier experiences material financial or operational distress.

## 7. Supplier exit and offboarding checklist

| Control | Exit requirement | Evidence |
|---|---|---|
| Service transition | Confirm replacement, migration, and continuity arrangements | Approved transition plan |
| Access revocation | Disable accounts, keys, certificates, VPN, API tokens, and remote support | Access revocation record |
| Data return | Return data in agreed usable format | Transfer confirmation |
| Data deletion | Securely delete data and backups according to agreed terms and retention obligations | Deletion certificate or equivalent attestation |
| Asset recovery | Recover devices, badges, tokens, and other assets | Asset return record |
| Subcontractor closure | Confirm relevant fourth-party access and data disposition | Supplier confirmation |
| Final review | Close issues, liabilities, and outstanding risks | Exit sign-off |

Legal holds, statutory retention, and legitimate backup cycles must be considered before deletion is confirmed.

## 8. Risk acceptance requirements

Residual risk acceptance must document:
- Risk ID and service.
- Inherent and evidence-supported residual scores.
- Control gaps and compensating safeguards.
- Business justification and alternatives considered.
- Named risk owner and approval authority.
- Expiry date, review date, and conditions.
- Required actions and monitoring.

No residual risk has been accepted in this portfolio exercise.

## 9. Current action status

All actions VRA-001 to VRA-008 are proposed and remain **Not Started / Pending Management Approval**. No supplier remediation or monitoring activity is claimed as completed.

## References

1. [ISO/IEC 27036-2:2022](https://www.iso.org/standard/82060.html)
2. [NIST SP 800-161 Rev. 1 Update 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
3. [NIST SP 1326 – Due Diligence Assessment Quick-Start Guide](https://csrc.nist.gov/pubs/sp/1326/final)
4. [Nigeria Data Protection Act 2023](https://ndpc.gov.ng/wp-content/uploads/2024/03/Nigeria_Data_Protection_Act_2023.pdf)
