# D05 – Vendor Evidence and Due Diligence Review Matrix

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** Third-Party Vendor Risk Assessment  
**Document ID:** GRC-P04-D05  
**Version:** 1.0  
**Status:** Draft – Evidence Request and Review Matrix  
**Prepared:** 24 December 2026

## 1. Purpose

This matrix defines the evidence required to validate supplier security claims and support a defensible risk decision. Evidence requests should be tailored to the service, data, access, and criticality tier.

No evidence has been received or reviewed for this portfolio exercise. All entries below are requests, not evidence findings.

## 2. Evidence request register

| Evidence ID | Evidence requested | Review objective | Priority |
|---|---|---|---|
| EVD-001 | Current security policy and governance overview | Confirm security accountability and programme scope | High |
| EVD-002 | Current ISO certificate, SOC report, or independent assurance report (where available) | Verify scope, period, exclusions, exceptions, and auditor/provider | High |
| EVD-003 | Service architecture and data-flow diagram | Understand systems, interfaces, trust boundaries, and data locations | Critical |
| EVD-004 | Data processing inventory and DPA | Confirm data categories, roles, instructions, subprocessors, and obligations | Critical |
| EVD-005 | Access control and privileged access standard | Review least privilege, MFA, access approval, and review | Critical |
| EVD-006 | Recent access review evidence for service accounts and privileged users | Validate access governance and timely removal | High |
| EVD-007 | Vulnerability management policy and recent remediation summary | Review scanning, prioritisation, remediation, and exceptions | High |
| EVD-008 | Secure configuration and change-management procedures | Review configuration baseline and controlled change | High |
| EVD-009 | Logging and security monitoring coverage summary | Evaluate visibility, retention, alerting, and escalation | High |
| EVD-010 | Incident response plan and customer notification commitments | Validate escalation, cooperation, evidence preservation, and notification | Critical |
| EVD-011 | Business continuity and disaster recovery plans | Review service resilience and recovery arrangements | Critical |
| EVD-012 | Recent backup restoration or DR exercise summary | Validate recovery capability rather than plan existence alone | Critical |
| EVD-013 | Service SLA, availability metrics, RTO and RPO commitments | Compare contractual commitments with business needs | High |
| EVD-014 | Subprocessor list and supplier oversight process | Identify fourth-party dependencies and oversight | High |
| EVD-015 | Secure development / software supply-chain assurance (where relevant) | Review code review, build pipeline, dependency, and release safeguards | High |
| EVD-016 | Data retention, return, deletion, and destruction procedure | Confirm end-of-service data handling | High |
| EVD-017 | Penetration test or independent security test executive summary | Review scope, date, findings, remediation, and retest status | High |
| EVD-018 | Cybersecurity insurance or financial resilience information (where proportionate) | Consider recovery capacity and financial resilience | Moderate |
| EVD-019 | Contract, security schedule, audit rights, and liability provisions | Verify enforceable security and assurance obligations | Critical |
| EVD-020 | Ownership, service location, and material change disclosures | Review jurisdiction, ownership, concentration, and change risk | Moderate |

## 3. Evidence quality assessment

Each evidence item should be assessed for:

- **Authenticity:** Is the source identifiable and authorised?
- **Relevance:** Does it cover the service and risk under review?
- **Currency:** Is it current for the assessment period?
- **Completeness:** Are scope, exclusions, exceptions, and dependencies visible?
- **Reliability:** Is it independently assured or solely supplier self-attestation?
- **Traceability:** Can the evidence be linked to a question, control, risk, and decision?

## 4. Evidence status definitions

| Status | Meaning |
|---|---|
| Not Requested | The evidence has not yet been requested. |
| Requested | A request has been sent; no evidence received. |
| Received – Pending Review | Evidence has been received but not evaluated. |
| Reviewed – Satisfactory for Scope | Evidence supports the specific claim for the stated service and period. |
| Reviewed – Gap Identified | Evidence indicates a deficiency, exception, or unresolved limitation. |
| Not Available | Supplier cannot provide the evidence; alternative assurance or risk treatment is required. |
| Not Applicable | The evidence request is not relevant to the supplier's service; rationale recorded. |

## 5. Evidence review record template

| Field | Entry |
|---|---|
| Evidence ID | EVD-XXX |
| Vendor ID | VEN-XXX |
| Evidence title / reference | To be completed |
| Supplier contact / source | To be completed |
| Date received | To be completed |
| Period and service scope | To be completed |
| Reviewer | To be assigned |
| Evidence status | Not Requested |
| Exceptions / limitations | To be recorded |
| Related questionnaire IDs | QXX |
| Related risk IDs | TPR-XXX |
| Review conclusion | Not Assessed |
| Follow-up action | To be assigned |

## 6. Review considerations by evidence type

### Certifications and assurance reports
Confirm the legal entity, service scope, locations, period, auditor, qualifications, complementary user-entity controls, subservice organisations, and exceptions. A certificate or report does not automatically cover every product or service supplied.

### Penetration tests and vulnerability reports
Review authorisation, scope, test date, methodology, excluded assets, severity ratings, remediation status, and retest evidence. Do not request sensitive exploit details where a suitably sanitised executive summary is sufficient.

### Privacy and data-processing evidence
Confirm the parties' roles, processing instructions, purpose, data categories, data-subject groups, retention, transfer locations, subprocessors, security measures, breach cooperation, and deletion/return arrangements.

### Resilience evidence
Compare supplier RTO/RPO and service restoration commitments with the organisation's business requirements. Review actual test dates, outcomes, unresolved issues, and dependency assumptions.

## 7. Current evidence status

All 20 evidence categories are identified for the portfolio. None has been requested from or received from a real supplier. No evidence-based control conclusion is available.

## References

1. [ISO/IEC 27036-2:2022](https://www.iso.org/standard/82060.html)
2. [NIST SP 800-161 Rev. 1 Update 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
3. [Nigeria Data Protection Act 2023](https://ndpc.gov.ng/wp-content/uploads/2024/03/Nigeria_Data_Protection_Act_2023.pdf)
