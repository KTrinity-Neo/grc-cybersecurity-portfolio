# D03 – Incident Response Procedures and Playbooks

**Document ID:** GRC-P05-D03  
**Version:** 1.0 | **Status:** Draft – Portfolio Simulation  
**Procedure owner:** Proposed Security Operations / Incident Response Lead

## 1. Purpose
Provide a repeatable workflow for suspected and confirmed cybersecurity incidents. These templates require adaptation, approval, resourcing, and testing before operational use.

## 2. Standard response workflow
1. **Report and record:** accept reports from monitoring, staff, customers, and suppliers; create a case ID; record reporter, timestamps, affected services, indicators, and immediate concerns.
2. **Triage and classify:** validate the event; identify affected users, systems, data, suppliers, and services; assess confidentiality, integrity, availability, customer, financial, legal, and operational impact; assign provisional severity under D02.
3. **Contain:** select proportionate authorised actions; consider service impact, evidence preservation, dependencies, and rollback; record approvals and outcomes.
4. **Investigate and eradicate:** build an evidence-based timeline; identify affected identities/assets, access paths, persistence, and data access; remove malicious artefacts and address root causes.
5. **Recover:** restore from trusted sources; validate security, data, and application integrity; obtain service-owner confirmation; monitor for recurrence.
6. **Learn and close:** document timeline, decisions, impact, lessons, residual risks, and corrective actions with owners and due dates.

## 3. Scenario playbooks

### A. Phishing / credential compromise
- Preserve the email, headers, URLs, and identity logs.
- Determine recipients, clicks, credential submissions, and affected accounts.
- Escalate privileged or payment-related account compromise.
- Reset credentials through a trusted process; revoke sessions/tokens where appropriate.
- Review MFA methods, mailbox rules, forwarding, OAuth grants, and recent account activity.
- Search for related messages, block confirmed indicators, and monitor affected accounts.

### B. Malware / ransomware
- Activate incident coordination and assess spread and critical-service impact.
- Isolate affected devices or network segments where safe and authorised.
- Preserve endpoint, identity, network, and security telemetry.
- Identify affected hosts, accounts, shares, backups, and connected systems.
- Disable compromised access and remove persistence after evidence needs are considered.
- Validate backup integrity and recovery environment before restoration.
- Restore by approved priority and assess possible data exposure.
Do not assume ransom payment guarantees recovery or prevents disclosure. Escalate legal, law-enforcement, insurer, and regulatory considerations through authorised channels.

### C. Suspected personal data breach
- Escalate to Incident Commander and Legal/Privacy.
- Establish data types, data subjects, volume, sensitivity, and possible exposure period.
- Contain access/disclosure while preserving evidence.
- Determine whether data was accessed, acquired, altered, lost, or exposed; document uncertainty.
- Assess harm and applicable controller/processor, contractual, and regulatory duties with Legal/Privacy.
- Prepare authorised notifications where required; do not make unapproved statements.
- Record decisions, rationale, remediation, and communications.

### D. Critical cloud or payment service outage
- Determine affected customer journeys, transactions, regions, systems, and dependencies.
- Distinguish attack indicators from accidental change, capacity, provider, or network failure.
- Engage the provider through approved escalation channels.
- Invoke continuity arrangements if impact exceeds approved tolerance or authorised leadership directs.
- Protect transaction integrity: identify in-flight, duplicated, delayed, and unreconciled transactions.
- Recover under D06; validate reconciliation, security, and business functionality.
- Issue approved status updates and complete a post-event review.

### E. Third-party supplier compromise
- Confirm supplier, affected service, incident scope, and notification source.
- Activate supplier escalation and internal incident process.
- Identify data flows, access paths, credentials, integrations, and dependent services.
- Restrict supplier access only through authorised, risk-informed decisions.
- Request verified facts, containment status, indicators, and recovery estimates.
- Assess privacy, contractual, customer, and regulatory implications.
- Validate remediation and monitor before normal access resumes.

## 4. Escalation triggers
| Trigger | Required action |
|---|---|
| Critical service or privileged identity potentially compromised | Immediate Incident Commander and executive escalation |
| Personal data potentially affected | Immediate Legal/Privacy assessment |
| Supplier-originated incident | Vendor Manager and service owner engagement |
| Evidence may be lost or altered | Coordinate preservation and specialist support |
| Recovery may exceed service tolerance | Consider D05/D06 activation |
| Public/customer impact likely | Communications Lead and Legal review |

## 5. Minimum incident record
Case ID; timeline; scope; severity and rationale; evidence IDs/source/custodian; decisions and approvals; action owners/status/outcomes; notification assessment; recovery validation; closure rationale.

## 6. Post-incident review
Review detection, response speed, decision quality, communication, evidence handling, supplier coordination, business impact, recovery, and control weaknesses. Track actions to closure. Focus on learning rather than blame.

## 7. Authority and safety
Only authorised responders may isolate systems, disable accounts, collect forensic images, contact external parties, or issue public statements. Document emergency actions and rationale as soon as practicable.
