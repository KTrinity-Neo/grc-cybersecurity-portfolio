# D06 – Data Security, Processor Governance and Breach Management Assessment

**Document ID:** GRC-P06-D06  
**Project:** Nigerian Data Protection Compliance Assessment  
**Organisation:** MeridianPay Financial Services Ltd.  
**Version:** 1.0  
**Status:** Draft – Portfolio Simulation

## 1. Purpose

This document defines how the assessment will review personal-data security, processor governance and personal-data breach management under the NDPA and relevant GAID requirements. It connects privacy obligations with the organisation's broader cybersecurity and third-party risk controls.

## 2. Data security requirements

Section 39 requires controllers and processors to implement appropriate technical and organisational measures to protect personal data, taking account of the amount and sensitivity of data, potential harm, processing extent, retention period and available measures.

The Act identifies examples such as pseudonymisation or de-identification, encryption, resilience, restoration, periodic risk assessment and regular testing of security measures.

### Security assessment matrix

| Control area | Assessment question | Evidence examples |
|---|---|---|
| Governance | Are privacy and information security responsibilities approved and assigned? | Policies, role descriptions, governance minutes |
| Data classification | Is personal data identified and classified according to sensitivity and risk? | Classification standard, data inventory |
| Access control | Is access limited to authorised personnel with appropriate authentication and periodic review? | IAM settings, access reviews, privileged access records |
| Encryption | Is personal data protected in transit and at rest where appropriate? | Configuration evidence, key-management standard |
| Logging and monitoring | Are relevant access and security events logged, monitored and retained? | SIEM use cases, log samples, retention settings |
| Endpoint and network security | Are endpoints, networks and servers protected against unauthorised access and malware? | EDR, patching, firewall and configuration reports |
| Data minimisation | Are unnecessary fields, copies and exports restricted? | Form design, data-flow review, export controls |
| Backup and resilience | Can data be restored and services recovered within validated requirements? | Backup policies, restore-test evidence |
| Secure development | Are privacy and security considered in application changes? | SDLC standard, code review, test evidence |
| Disposal | Are paper and electronic records securely deleted or destroyed when appropriate? | Disposal records, deletion logs, sanitisation standard |
| Staff awareness | Do personnel receive privacy and security training? | Training content, completion records |
| Assurance | Are safeguards periodically assessed and improved? | Risk assessments, audits, penetration-test summaries |

## 3. Processor governance assessment

Section 29 requires controllers and processors engaging processors to ensure applicable obligations and safeguards are met, including written agreements. The assessment should also consider relevant GAID provisions on data processing agreements and accountability.

### Processor review checklist

- [ ] Confirm whether the supplier is a processor, independent controller or joint controller for each activity.
- [ ] Verify the supplier's legal identity and relevant NDPC registration or status where applicable.
- [ ] Document processing purpose, scope, duration and locations.
- [ ] Specify the categories of personal data and data subjects.
- [ ] Define documented instructions and confidentiality obligations.
- [ ] Require appropriate technical and organisational measures.
- [ ] Define assistance with rights requests, DPIAs and regulatory obligations.
- [ ] Define breach notification and cooperation requirements.
- [ ] Control sub-processor engagement and onward transfers.
- [ ] Establish audit, assurance and reporting rights.
- [ ] Define retention, return and secure deletion at termination.
- [ ] Review material changes and reassess supplier risk periodically.

## 4. Personal data breach management

Section 40 sets out obligations relating to personal data breaches. A controller must notify the Commission within 72 hours of becoming aware of a breach likely to result in a risk to the rights and freedoms of individuals. Where a breach is likely to result in high risk to a data subject, the controller must communicate it to affected individuals in plain and clear language, subject to the Act's provisions. Processors have notification and cooperation duties to the controller that engaged them.

### Proposed breach response workflow

1. **Detect and report:** receive alerts and reports from staff, customers, vendors and security tools.
2. **Contain:** restrict unauthorised access, preserve evidence and prevent further disclosure.
3. **Assess:** determine whether personal data is involved, what happened, affected data subjects, records, sensitivity and likely harm.
4. **Escalate:** involve Security, Privacy/DPO, Legal, business owners and executive management.
5. **Decide notification:** document whether the statutory risk threshold is met and calculate the applicable 72-hour period from awareness.
6. **Notify:** where required, notify the NDPC within the statutory period and communicate with affected data subjects where the high-risk threshold applies.
7. **Remediate:** restore systems, address root causes and reduce further harm.
8. **Record:** retain facts, effects, decisions, notifications and remedial action.
9. **Review:** conduct lessons learned and track corrective actions.

The organisation should not wait for a complete forensic investigation before escalating a potential breach to the privacy and legal decision-makers. The notification decision must be made promptly using the facts available and updated as further information emerges.

## 5. Breach register fields

| Field | Description |
|---|---|
| Incident reference | Unique incident identifier |
| Awareness date/time | When the controller became aware for statutory timing assessment |
| Detection source | Internal alert, individual, processor, third party or other |
| Personal data involved | Categories and approximate record/data-subject counts, where known |
| Affected systems | Applications, databases, endpoints or suppliers |
| Cause and impact | Known or suspected facts, effects and potential harm |
| Containment | Actions and timestamps |
| Risk assessment | Likelihood and severity of impact on individuals |
| Notification decision | NDPC and data-subject notification rationale |
| Communications | Copies, timestamps and recipients |
| Remediation | Corrective and preventive actions |
| Closure | Owner, approval and lessons learned |

## 6. Proposed tabletop scenarios

| Scenario | Exercise objective |
|---|---|
| Customer database exposed through misconfigured cloud storage | Test detection, containment, data scope and notification decisions. |
| Processor reports unauthorised access to customer records | Test contractual escalation and processor-controller coordination. |
| Compromised employee credentials expose customer support records | Test access revocation, investigation and rights-impact analysis. |
| Lost employee device containing personal data | Test encryption evidence, remote response and breach assessment. |
| Fraud-monitoring system exports excessive customer information | Test minimisation, access control and accountability. |

These are exercise scenarios only; no actual breach is alleged.

## 7. Proposed metrics

- Percentage of processing activities with an assigned owner and documented lawful basis.
- Percentage of processors with reviewed DPAs.
- Percentage of high-risk processing screened for DPIA.
- Percentage of staff completing privacy training.
- Number of data-subject requests completed within applicable timeframes.
- Time from breach awareness to privacy/legal escalation.
- Percentage of personal-data incidents with documented notification decisions.
- Percentage of critical processors reassessed within the approved review cycle.

Targets should be approved by management after a baseline is established.

## 8. Status and limitations

No security configurations, processor agreements, incident records, breach logs, tabletop results or control tests have been reviewed. All controls remain **Not Assessed**. The workflow is a proposed framework and is not an approved operational procedure.

**Proposed owners:** Information Security, Privacy / DPO, Legal, IT Operations, Procurement and business process owners.
