# D06 – Security Control Assessment and Evidence Matrix

**Organisation:** MeridianPay Financial Services Ltd. (fictional case study)  
**Project:** Enterprise Cybersecurity Risk Assessment  
**Document owner:** GRC Analyst / Assessment Lead  
**Version:** 1.0  
**Status:** Draft – assessment framework; evidence not supplied  
**Classification:** Confidential – Internal Use (simulated)  
**Prepared:** 24 December 2026

> **Simulation notice:** MeridianPay is fictional. This document defines a proposed control assessment approach and evidence matrix. No production systems, configurations, policies, or control records have been inspected. Control statuses are therefore recorded as **Not Assessed**, not effective, ineffective, compliant, or non-compliant.

---

## 1. Purpose

This document establishes how selected cybersecurity controls will be assessed and what evidence is required to determine whether they are appropriately designed, implemented, and operating effectively.

It supports the risk treatment activities in D05 and helps distinguish documented policies from controls that are demonstrably working in practice.

## 2. Assessment principles

A control is a measure intended to modify risk. Controls may be administrative, technical, or physical.

Each control will be assessed across three dimensions:

| Assessment dimension | Key question | Example |
|---|---|---|
| Design effectiveness | Is the control suitably designed to address the identified risk? | Does the access policy require MFA for privileged users? |
| Implementation | Has the control been put in place? | Is MFA actually configured for all privileged identities? |
| Operating effectiveness | Does the control operate consistently and as intended? | Do samples and logs demonstrate MFA enforcement and periodic access reviews? |

A policy document alone does not prove implementation or operating effectiveness. Evidence should be relevant, sufficiently reliable, current, and traceable to the control being assessed.

## 3. Control assessment rating scale

Use the following project-specific rating scale when evidence becomes available.

| Rating | Meaning | Assessment interpretation |
|---|---|---|
| Effective | Control is suitably designed, implemented, and operating as intended based on sufficient evidence | No material control weakness identified in the assessed scope |
| Partially Effective | Control exists but has design gaps, incomplete coverage, inconsistent operation, or limited evidence | Improvement is required |
| Ineffective | Control is absent or does not adequately address the intended risk | Significant remediation is required |
| Not Assessed | Evidence has not been provided or assessment procedures have not been completed | No conclusion can be drawn |
| Not Applicable | Control does not apply to the defined scope, with rationale documented and approved | Excluded from assessment with justification |

**Important:** “Not Assessed” must not be interpreted as “Ineffective.” Equally, absence of evidence does not prove that a control is absent. It means the assessor cannot reach a supported conclusion.

## 4. Evidence quality considerations

Before relying on evidence, the assessor should consider:

- **Relevance:** Does it relate directly to the control and the stated scope?
- **Reliability:** Is it from an authoritative source and protected from unauthorised alteration?
- **Completeness:** Does it cover the relevant systems, users, locations, and period?
- **Currency:** Is it recent enough for the control being assessed?
- **Traceability:** Can it be linked to a system, owner, date, and assessment procedure?
- **Reproducibility:** Can another authorised reviewer understand how the conclusion was reached?

Where possible, corroborate interviews and policy statements with system configurations, logs, tickets, reports, and samples.

## 5. Security control assessment matrix

The following matrix is the proposed assessment baseline for MeridianPay. All statuses are currently **Not Assessed** because no evidence has been supplied or inspected.

| Control ID | Control domain | Control objective / expected practice | Related risks | Evidence required | Assessment procedure | Status |
|---|---|---|---|---|---|---|
| CTRL-001 | Identity and access management | Unique user identities are assigned and shared accounts are restricted or formally controlled. | RSK-001, RSK-002, RSK-006, RSK-010 | Identity inventory, account policy, shared-account register, sample user records | Review account listings and policy; sample accounts for unique ownership and authorised use. | Not Assessed |
| CTRL-002 | Authentication | MFA is enforced for privileged access and other access paths according to risk. | RSK-001, RSK-002, RSK-010 | MFA policy, identity-provider configuration, privileged account export, exception register | Inspect configuration and compare privileged identities against MFA enforcement and approved exceptions. | Not Assessed |
| CTRL-003 | Privileged access | Administrative privileges follow least privilege, approval, monitoring, and periodic review. | RSK-001, RSK-006, RSK-010 | Privileged role assignments, approvals, access reviews, administrator activity logs | Sample privileged roles and verify business justification, approval, review, and monitoring. | Not Assessed |
| CTRL-004 | Joiner-mover-leaver | Access is granted, changed, and revoked promptly following employment or role changes. | RSK-010 | HR-to-IT process, termination tickets, transfer records, access removal logs | Sample joiners, movers, and leavers and trace events to account changes and approvals. | Not Assessed |
| CTRL-005 | Cloud configuration | Cloud resources are configured securely and reviewed for unintended exposure. | RSK-001, RSK-004, RSK-009 | Cloud configuration exports, security posture reports, change records, approved baselines | Review in-scope account configuration against approved standards and inspect exceptions. | Not Assessed |
| CTRL-006 | Cloud storage security | Object storage access is restricted, sensitive data is protected, and public exposure is prevented unless explicitly approved. | RSK-004, RSK-002 | Bucket policies, public-access settings, access logs, data classification, exception approvals | Inspect storage permissions and public-access settings; validate access against approved business needs. | Not Assessed |
| CTRL-007 | Network security | Network boundaries and security rules restrict traffic to approved services and paths. | RSK-001, RSK-003, RSK-005, RSK-012 | Network diagrams, firewall rules, security groups, change approvals | Review architecture and sample rules for business justification, least access, and periodic review. | Not Assessed |
| CTRL-008 | Database security | Database access is restricted, sensitive data is protected, and activity is logged. | RSK-002, RSK-006 | Database roles, authentication configuration, encryption settings, audit logs, access reviews | Inspect database access and protection settings; sample privileged and application identities. | Not Assessed |
| CTRL-009 | Data classification and handling | Information is classified and handled according to sensitivity, purpose, retention, and authorised access. | RSK-002, RSK-004, RSK-006 | Data inventory, classification policy, handling procedures, retention schedule | Select representative data types and trace classification to access and handling requirements. | Not Assessed |
| CTRL-010 | Encryption and key management | Sensitive information is protected in transit and at rest, and cryptographic keys are appropriately controlled. | RSK-002, RSK-004, RSK-007 | Encryption configuration, TLS settings, key-management policies, key access logs | Inspect representative services and key permissions; verify documented key lifecycle procedures. | Not Assessed |
| CTRL-011 | Vulnerability management | Assets are scanned, findings are prioritised, and remediation is tracked within approved timelines. | RSK-003, RSK-009 | Vulnerability policy, scan reports, asset coverage, remediation tickets, exception approvals | Compare discovered assets with scan coverage; sample findings through remediation or approved exception. | Not Assessed |
| CTRL-012 | Patch management | Operating systems and applications receive security updates based on risk and defined timelines. | RSK-003, RSK-009 | Patch policy, endpoint/server compliance reports, exception register, change records | Sample systems and compare patch state with approved baselines and remediation targets. | Not Assessed |
| CTRL-013 | Endpoint protection | In-scope endpoints and servers are protected by centrally managed endpoint security controls. | RSK-003, RSK-009, RSK-010 | EDR deployment report, policy configuration, health status, alert records | Reconcile endpoint inventory to protection coverage and inspect policy and alert handling. | Not Assessed |
| CTRL-014 | Security logging and monitoring | Critical systems generate relevant logs, which are centrally collected, protected, monitored, and reviewed. | RSK-001, RSK-008, RSK-006 | Log-source inventory, SIEM configuration, retention settings, alert records, review evidence | Compare critical asset list with log-source coverage; trace selected alerts to investigation records. | Not Assessed |
| CTRL-015 | Incident response | Incidents are reported, classified, escalated, investigated, contained, and reviewed under documented procedures. | RSK-003, RSK-007, RSK-008 | Incident response plan, incident register, escalation matrix, exercise reports | Review procedure and sample incident records or tabletop exercise evidence. | Not Assessed |
| CTRL-016 | Backup and recovery | Critical data and systems are backed up, protected, and periodically restored or recovered through testing. | RSK-011, RSK-012 | Backup policy, job reports, backup access controls, restoration test results, recovery plans | Inspect backup coverage and protection; review evidence of restoration tests against recovery objectives. | Not Assessed |
| CTRL-017 | Business continuity | Critical business services have documented continuity and recovery arrangements informed by impact analysis. | RSK-011, RSK-012 | Business impact analysis, continuity plans, RTO/RPO approvals, exercise reports | Trace critical services to approved recovery objectives and review test outcomes and improvement actions. | Not Assessed |
| CTRL-018 | Third-party risk management | Suppliers are assessed before engagement and monitored according to service criticality and data access. | RSK-007, RSK-012 | Supplier register, due diligence, contracts, assurance reports, review records | Select critical suppliers and inspect due diligence, contractual obligations, and ongoing monitoring. | Not Assessed |
| CTRL-019 | Secure application and API development | Applications and APIs follow defined security requirements, testing, change control, and vulnerability remediation. | RSK-005, RSK-002 | Secure development policy, threat models, test reports, code review records, release approvals | Trace selected releases to security requirements, testing, remediation, and approval records. | Not Assessed |
| CTRL-020 | Security awareness | Personnel receive relevant security awareness training and know how to report suspicious activity. | RSK-003, RSK-010 | Training materials, completion reports, awareness communications, phishing exercise reports | Review training coverage and sample completion records; inspect reporting and follow-up arrangements. | Not Assessed |
| CTRL-021 | Change management | Production changes are authorised, tested, documented, and reviewed, with emergency changes controlled. | TV-013 (D03 threat reference), RSK-001, RSK-012 | Change policy, change tickets, approvals, test evidence, emergency change records | Sample production changes and trace approval, testing, implementation, and post-change review. | Not Assessed |
| CTRL-022 | Physical and environmental security | Facilities and equipment supporting critical services are protected from unauthorised access and environmental disruption. | RSK-012, TV-015 (D03 threat reference) | Physical access policy, visitor logs, access reviews, environmental and power arrangements | Review facility controls and sample access records, subject to agreed scope and authorisation. | Not Assessed |

## 6. Evidence request tracker

Use the following evidence identifiers to manage requests and responses. These are additional requests supporting D06 and should be coordinated with the evidence requests already listed in D02–D05.

| Evidence ID | Evidence item | Primary owner / source | Related controls |
|---|---|---|---|
| CTRL-E01 | User, service, and privileged identity export | IAM / IT Operations | CTRL-001 to CTRL-004 |
| CTRL-E02 | MFA and conditional-access configuration | IAM / Cloud Security | CTRL-002, CTRL-003 |
| CTRL-E03 | Cloud configuration and resource inventory | Cloud Operations | CTRL-005 to CTRL-007 |
| CTRL-E04 | Database access, encryption, and audit settings | Database Services | CTRL-008, CTRL-010 |
| CTRL-E05 | Data inventory, classification, and retention records | Data Owners / Privacy Lead | CTRL-009, CTRL-010 |
| CTRL-E06 | Vulnerability scans and patch compliance reports | IT Operations / Security | CTRL-011, CTRL-012 |
| CTRL-E07 | Endpoint protection coverage and health report | Security Operations | CTRL-013 |
| CTRL-E08 | SIEM log-source coverage, alert samples, and retention settings | Security Operations | CTRL-014 |
| CTRL-E09 | Incident response plan and exercise evidence | Security Operations | CTRL-015 |
| CTRL-E10 | Backup job reports and restoration test evidence | IT Operations | CTRL-016, CTRL-017 |
| CTRL-E11 | Business impact analysis and continuity exercise records | Business Continuity Lead | CTRL-017 |
| CTRL-E12 | Critical supplier register, due diligence, and contracts | Vendor Management / Procurement | CTRL-018 |
| CTRL-E13 | Application security testing and release approval records | Engineering | CTRL-019, CTRL-021 |
| CTRL-E14 | Security training and awareness records | HR / Security | CTRL-020 |
| CTRL-E15 | Physical access and environmental protection records | Facilities / IT Operations | CTRL-022 |

**Evidence status:** No items have been supplied or inspected in this simulation. Each request remains pending.

## 7. Assessment workpaper template

For every control assessed, retain a workpaper containing:

| Field | What to record |
|---|---|
| Control ID | Unique control identifier |
| Control owner | Person or role accountable for operating the control |
| Control objective | What the control is intended to achieve |
| Scope | Systems, users, locations, and period covered |
| Evidence reviewed | Evidence ID, source, date, and reference |
| Procedure performed | Interview, inspection, observation, sample, or reperformance |
| Sample details | Population, selection method, sample size, and period |
| Design conclusion | Effective, partially effective, ineffective, or not assessed |
| Implementation conclusion | Implemented, partially implemented, not implemented, or not assessed |
| Operating conclusion | Effective, partially effective, ineffective, or not assessed |
| Exceptions | Identified deviations, gaps, and affected population |
| Recommendation | Required corrective action |
| Reviewer | Assessor and independent reviewer, where applicable |
| Date | Assessment and review dates |

Sampling should be risk-based and proportionate. The assessor should document the population and selection method rather than imply that a small sample proves every instance is compliant.

## 8. Control findings and remediation linkage

If a control weakness is substantiated, record it as a finding and link it to the relevant risk and remediation action.

Recommended finding record:

- Finding ID.
- Related control ID.
- Related risk ID.
- Condition – what the evidence shows.
- Criteria – the policy, standard, or requirement expected.
- Cause – why the condition occurred, if established.
- Consequence – the potential impact.
- Evidence references.
- Recommendation.
- Finding severity and rationale.
- Management response and action owner.
- Target date and validation evidence.

Do not use labels such as “non-compliant” unless the applicable requirement and evidence support that conclusion. A control gap does not automatically establish a regulatory breach.

## 9. Mapping to recognised frameworks

This assessment framework is informed by recognised security and risk-management references. The following are broad alignment areas, not a formal certification or clause-by-clause compliance mapping.

| Assessment area | Reference framework alignment |
|---|---|
| Asset and access management | NIST CSF 2.0 – Identify and Protect |
| Identity, authentication, and access control | NIST SP 800-53 Rev. 5 – Access Control and Identification and Authentication families |
| Cloud and network protection | NIST CSF 2.0 – Protect |
| Vulnerability and configuration management | NIST CSF 2.0 – Identify and Protect |
| Logging, monitoring, and incident response | NIST CSF 2.0 – Detect and Respond |
| Backup and continuity | NIST CSF 2.0 – Recover |
| Supplier security | NIST CSF 2.0 – Govern and Identify |
| Information security management | ISO/IEC 27001 and ISO/IEC 27005 |

For an actual assessment, select the applicable framework version, control set, organisational scope, and regulatory requirements before making compliance statements.

## 10. Assessment limitations and assumptions

- The environment and organisation are fictional.
- No live system access or technical testing has been performed.
- No policies, screenshots, exports, logs, contracts, or audit records have been inspected.
- All controls are currently Not Assessed.
- The control matrix is a proposed assessment baseline, not a statement that all listed controls are mandatory in every organisation.
- Applicability must be determined from the actual business, architecture, licence, contractual obligations, and risk profile.
- Any technical testing must be authorised, scoped, and conducted under agreed rules of engagement.

## 11. Key GRC conclusions

1. A control should be evaluated for design, implementation, and operating effectiveness.
2. Policies and procedures alone do not prove that controls operate effectively.
3. Evidence must be relevant, reliable, complete, current, and traceable.
4. Not Assessed is a valid conclusion when evidence is unavailable; it must not be replaced by an unsupported pass or fail.
5. Control findings should be linked to risks, owners, remediation actions, and validation evidence.
6. Residual risk should only be reassessed after relevant controls have been evaluated.

## 12. Document control

| Field | Value |
|---|---|
| Document ID | GRC-P01-D06 |
| Version | 1.0 |
| Status | Draft – assessment framework; evidence not supplied |
| Owner | GRC Analyst / Assessment Lead |
| Related documents | D01 – Project Charter; D02 – Asset Inventory; D03 – Threat and Vulnerability Catalogue; D04 – Risk Register; D05 – Risk Treatment Plan |
| Next deliverable | D07 – Assessment Findings and Management Report |

## 13. References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Rev. 5 – Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST SP 800-30 Rev. 1 – Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [ISO/IEC 27001 – Information Security Management Systems](https://www.iso.org/standard/27001)
- [ISO/IEC 27005:2022 – Guidance on Managing Information Security Risks](https://www.iso.org/standard/80585.html)
