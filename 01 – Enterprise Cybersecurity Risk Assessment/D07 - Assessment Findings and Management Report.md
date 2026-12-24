# D07 – Assessment Findings and Management Report

**Organisation:** MeridianPay Financial Services Ltd. (fictional case study)  
**Assessment:** Enterprise Cybersecurity Risk Assessment  
**Document ID:** GRC-P01-D07  
**Version:** 1.0 – Initial simulated report  
**Status:** Draft for review  
**Prepared by:** Cybersecurity / GRC Assessment Team (simulated)  
**Assessment period:** Illustrative; no live assessment period applies

---

## 1. Executive Summary

This report consolidates the outputs of the enterprise cybersecurity risk assessment for MeridianPay Financial Services Ltd., a fictional Nigerian fintech providing digital payment, transfer, merchant-processing, wallet, onboarding, and business API services.

The exercise developed a preliminary asset inventory, threat and vulnerability catalogue, risk register, risk treatment plan, and control evidence matrix. It identified **12 preliminary inherent risk scenarios** for management attention:

- **1 Critical** inherent risk scenario.
- **11 High** inherent risk scenarios.
- **0 residual risk ratings** assigned, because control implementation and effectiveness have not been evidenced.
- **22 control domains** listed for assessment; all remain **Not Assessed**.

The risk scenarios cover privileged cloud access, customer information exposure, ransomware, cloud storage configuration, payment API abuse, transaction record integrity, supplier compromise, security logging, vulnerability management, leaver access, backup recovery, and service continuity.

These results are planning-level assessments based on the fictional scenario and stated assumptions. They are not proof that MeridianPay has these weaknesses. No systems were accessed, no technical tests were performed, and no organisational records or control evidence were supplied or verified.

**Management message:** prioritise validation of the highest-impact scenarios, obtain reliable evidence from control owners, and only then confirm findings, revise risk ratings, approve treatments, and determine residual risk.

## 2. Purpose and Intended Audience

The purpose of this report is to:

1. Summarise the assessment approach and outputs.
2. Communicate preliminary enterprise cybersecurity risk exposure.
3. Identify areas where evidence is needed before conclusions can be reached.
4. Recommend management priorities and governance actions.
5. Provide a basis for a future evidence-led assessment and risk treatment review.

The intended audience includes executive management, the Board or relevant risk committee, the Chief Information Officer, the Information Security Lead, IT operations, application owners, risk/compliance personnel, and relevant business owners.

## 3. Organisation and Business Context

MeridianPay is a fictional fintech headquartered in Lagos, Nigeria. The scenario assumes approximately 450 employees, 1.2 million customers, 38 IT staff, five security staff, and 15 third-party vendors. It provides 24/7 digital financial services.

The assumed technology environment includes:

- AWS services such as EC2, RDS, S3, IAM, and VPC.
- On-premises Windows infrastructure, Active Directory, and file servers.
- Employee workstations and other endpoints.
- Web and mobile applications, customer onboarding, CRM, and payment APIs.
- External payment, identity-verification, and other service providers.

These details define the fictional assessment scenario and have not been independently verified.

## 4. Scope and Methodology

The exercise was structured around the following areas:

- Business and technology asset identification.
- Threat and vulnerability scenario development.
- Inherent cybersecurity risk analysis.
- Proposed risk treatment and remediation planning.
- Security control domains and evidence requirements.
- Management reporting and governance.

The methodology was informed by ISO/IEC 27005:2022, ISO/IEC 27001, and NIST SP 800-30 Rev. 1. NIST Cybersecurity Framework 2.0 was used as a reference for organising cybersecurity outcomes.

A project-specific scoring model was used:

**Risk score = Likelihood (1–5) × Impact (1–5)**

| Score | Project rating |
|---:|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

These bands are defined for this exercise; they are not universal thresholds prescribed by ISO or NIST.

Inherent risk represents the scenario rating before giving credit to controls. Residual risk represents exposure after relevant controls have been implemented and their operation and effectiveness have been assessed. Residual ratings have not been assigned in this exercise.

## 5. Assessment Limitations and Simulation Disclaimer

This is a portfolio case study using a fictional organisation. The following limitations apply:

- No live environment, cloud tenant, application, network, or endpoint was accessed.
- No vulnerability scans, penetration tests, configuration reviews, or log investigations were performed.
- No policies, procedures, access records, system configurations, contracts, incident records, or other organisational evidence were provided or inspected.
- Asset classifications, business context, threats, vulnerabilities, and risk ratings are scenario assumptions for learning purposes.
- Control effectiveness and regulatory compliance have not been determined.
- Proposed owners, actions, and timeframes are illustrative and require management confirmation.

Accordingly, this report does **not** assert that the fictional organisation has confirmed security deficiencies, has experienced incidents, or is compliant or non-compliant with any law, regulation, or standard.

## 6. Summary of Work Completed

| Deliverable | Output | Status |
|---|---|---|
| D01 – Project Charter and Assessment Plan | Scope, objectives, methodology, roles, schedule, and assumptions | Completed as simulation |
| D02 – Enterprise Asset Inventory | 25 proposed assets across seven categories | Completed as scenario inventory |
| D03 – Threat and Vulnerability Catalogue | 18 potential threat/vulnerability scenarios | Completed as scenario catalogue |
| D04 – Cybersecurity Risk Register and Risk Analysis | 12 preliminary inherent risk scenarios | Completed as preliminary analysis |
| D05 – Risk Treatment Plan and Remediation Tracker | Proposed treatment actions ACT-001 to ACT-012 | Completed as proposals |
| D06 – Security Control Assessment and Evidence Matrix | 22 control domains and evidence request categories | Completed as assessment framework |
| D07 – Assessment Findings and Management Report | Consolidated management-level report | Current deliverable |

“Completed” refers to completion of the portfolio documents, not verification of the organisation's actual security posture.

## 7. Preliminary Risk Results

The preliminary risk register contains 12 inherent risk scenarios. The distribution is:

| Inherent rating | Number of scenarios |
|---|---:|
| Critical | 1 |
| High | 11 |
| Moderate | 0 |
| Low | 0 |
| **Total** | **12** |

This distribution reflects the assumptions and scoring judgements used in the fictional exercise. It should not be interpreted as a measured risk profile of a real organisation.

### 7.1 Key risk scenarios requiring validation

| Risk area | Potential business consequence | Validation focus |
|---|---|---|
| Privileged cloud account compromise | Unauthorised access to cloud resources and sensitive data | IAM roles, privileged identities, MFA, access reviews, and audit logs |
| Customer information exposure | Confidentiality and privacy impact | Data classification, access permissions, encryption, and storage configuration |
| Ransomware or destructive malware | Service disruption and data unavailability | Endpoint protection, patching, backups, recovery tests, and response procedures |
| Cloud storage misconfiguration | Unintended disclosure or alteration of stored information | S3 policies, public access settings, logging, and configuration monitoring |
| Payment API abuse | Fraud, unauthorised transactions, or service disruption | Authentication, authorisation, rate limiting, API security testing, and monitoring |
| Transaction record manipulation | Loss of integrity and disputes over transaction records | Database access, change controls, audit trails, and reconciliation |
| Third-party compromise | Indirect compromise or disruption through a supplier | Due diligence, contractual controls, assurance reports, and ongoing monitoring |
| Inadequate security logging | Delayed detection and investigation | Log coverage, retention, alerting, time synchronisation, and monitoring ownership |
| Weak vulnerability management | Exploitation of unremediated weaknesses | Asset coverage, scanning, prioritisation, remediation SLAs, and exceptions |
| Leaver access not revoked promptly | Former personnel retaining unauthorised access | HR-to-IT workflow, account disablement records, and periodic access reviews |
| Backup and recovery weaknesses | Inability to restore critical services or data | Backup scope, isolation, immutability, restore tests, and recovery objectives |
| Service continuity gaps | Extended interruption of essential services | Business impact analysis, continuity plans, exercises, and dependency mapping |

The scenarios above are **potential risk areas for investigation**, not confirmed findings.

## 8. Control Assessment Status

D06 defined 22 control domains for evidence-led assessment. All 22 are currently rated **Not Assessed** because no evidence was supplied or inspected.

The domains include:

- Identity and access management, MFA, privileged access, and joiner-mover-leaver processes.
- Cloud security configuration, storage security, network security, and database security.
- Data classification and encryption.
- Vulnerability management, patch management, and endpoint protection.
- Security logging, monitoring, and incident response.
- Backup, recovery, and business continuity.
- Third-party security, application/API security, and security awareness.
- Change management and physical/environmental security.

A “Not Assessed” rating does not mean a control is absent or ineffective. It means there is insufficient assessment evidence to reach a conclusion.

## 9. Evidence Gaps and Validation Priorities

Before converting potential risk scenarios into formal findings, the assessment team should request and review evidence such as:

1. Current asset register and system ownership records.
2. AWS IAM policies, role assignments, MFA configuration, and access review records.
3. Cloud security configuration exports and storage access policies.
4. Network diagrams, firewall/security group rules, and relevant architecture documentation.
5. Vulnerability scan reports, remediation records, and approved exceptions.
6. Endpoint security coverage and alert investigation records.
7. Central logging coverage, retention settings, and monitoring procedures.
8. Incident response plan, incident records, and exercise results.
9. Backup schedules, protection settings, and successful restore-test evidence.
10. Third-party inventory, due diligence, contracts, and assurance evidence.
11. Application/API security testing and change-management records.
12. User access provisioning, modification, and termination records.

Evidence should be dated, attributable to an owner, relevant to the control being assessed, and sufficiently complete to support a conclusion. Screenshots alone may be insufficient where configuration exports, logs, records, or repeatable test evidence are needed.

## 10. Recommended Management Priorities

The following priorities are proposed for management consideration. They are not statements that remediation has started or that controls have been implemented.

### Priority 1 – Validate critical access and data exposure scenarios

- Review privileged AWS and administrative access.
- Confirm MFA coverage and the process for periodic access reviews.
- Review access to sensitive customer information and cloud storage.
- Identify accountable owners for critical systems and data.

### Priority 2 – Validate resilience and detection capabilities

- Review endpoint protection and vulnerability management coverage.
- Confirm security logging for critical cloud, identity, application, and infrastructure events.
- Review incident response responsibilities and escalation procedures.
- Request evidence of backup restoration and recovery exercises.

### Priority 3 – Validate application, supplier, and operational risks

- Review payment API authentication, authorisation, and security testing.
- Review third-party risk management and supplier access.
- Validate joiner-mover-leaver processes.
- Review transaction integrity, change control, and service continuity arrangements.

### Priority 4 – Formalise risk governance

- Assign and confirm risk owners.
- Agree treatment decisions and target completion dates.
- Record exceptions and risk acceptances with authorised approval.
- Track remediation evidence and reassess residual risk only after validation.

The detailed proposed actions are maintained in D05 – Risk Treatment Plan and Remediation Tracker.

## 11. Governance and Accountability

Management should ensure that:

- Each material risk has a named business risk owner.
- Control owners provide evidence and explain how controls operate.
- The security function coordinates assessment and monitors remediation.
- Risk and compliance personnel review relevant obligations and maintain records.
- High and Critical risks are escalated through the organisation's approved governance process.
- Risk acceptance is documented, time-bound where appropriate, and approved by an authorised decision-maker.
- Completed actions are independently or appropriately validated before closure.

The role titles in the supporting documents are proposed responsibilities for the fictional organisation and should be adapted to its actual governance structure if this methodology is reused.

## 12. Regulatory and Standards Considerations

Because MeridianPay is fictional and its precise licence, regulated activities, data flows, and contractual obligations have not been established, this report does not make a regulatory compliance determination.

For a real Nigerian fintech assessment, qualified legal, compliance, and regulatory stakeholders should determine which obligations apply. Depending on the organisation's licence and activities, relevant considerations may include the Nigeria Data Protection Act 2023 and applicable Central Bank of Nigeria requirements, alongside contractual obligations and other applicable laws.

ISO/IEC 27001, ISO/IEC 27005, and NIST publications are used here as assessment references. Their inclusion does not mean the fictional organisation is certified, compliant, or independently assessed against them.

## 13. Residual Risk and Risk Acceptance

Residual risk remains **Undetermined** for all 12 scenarios. No reduction from inherent risk should be recorded until relevant controls have been evidenced and assessed.

Any future risk acceptance should document:

- The risk ID and risk statement.
- Business justification and potential impact.
- Existing controls and supporting evidence.
- Residual risk rating and rationale.
- Compensating measures, if applicable.
- Named risk owner and authorised approver.
- Review date or expiry date.

Risk acceptance does not remove the underlying risk and should follow the organisation's approved risk appetite and governance process.

## 14. Conclusion and Next Steps

The assessment exercise has established a structured starting point for understanding MeridianPay's fictional cybersecurity environment. It has produced an asset inventory, threat and vulnerability catalogue, preliminary risk register, proposed treatment plan, and control evidence matrix.

The most important next step is evidence validation. Management should arrange for control owners to provide the requested records, assessors should document the evidence reviewed, and each potential risk should be confirmed, revised, or closed based on the results.

Only after this work should the organisation issue evidence-based findings, determine control effectiveness, calculate residual risk, and approve a final treatment plan.

**Overall assessment conclusion:** Preliminary risk scenarios have been documented for the simulation. The organisation's actual control effectiveness, residual risk, and regulatory compliance status are not assessed and cannot be concluded from the information available.

---

## References

- ISO/IEC 27001 – Information security management systems – Requirements.
- ISO/IEC 27005:2022 – Guidance on managing information security risks.
- NIST SP 800-30 Rev. 1 – Guide for Conducting Risk Assessments.
- NIST Cybersecurity Framework 2.0.
- NIST SP 800-53 Rev. 5 – Security and Privacy Controls for Information Systems and Organizations.
- Nigeria Data Protection Act 2023 (regulatory applicability requires legal and compliance validation).

## Document Control

| Version | Date | Description | Status |
|---|---|---|---|
| 1.0 | 24 December 2026 | Initial simulated management report consolidating D01–D06 | Draft for review |

**Approval:** No real organisational approval is implied. Any approval section in a real engagement must be completed by authorised representatives.
