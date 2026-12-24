# D08 – Assessment Closure and Continuous Monitoring Plan

**Organisation:** MeridianPay Financial Services Ltd. (fictional case study)  
**Document ID:** GRC-P01-D08  
**Version:** 1.0 – Initial simulated document  
**Status:** Draft for review  
**Prepared:** 24 December 2026  
**Classification:** Confidential – Internal Use (simulated)

> **Portfolio disclaimer:** MeridianPay is fictional. This document is a proposed close-out and ongoing monitoring framework for the portfolio exercise. No real organisation, system, control, risk owner, or management approval is represented. All actions and monitoring measures are proposals, not evidence of implementation.

---

## 1. Purpose

This document defines how the enterprise cybersecurity risk assessment should be closed, how unresolved risks should be handed over to management, and how cybersecurity risks should be monitored after the assessment.

It establishes:

- Criteria for closing the assessment activity.
- Requirements for open-risk ownership and treatment decisions.
- A process for tracking remediation and validating closure evidence.
- Proposed key risk indicators (KRIs) and key performance indicators (KPIs).
- A monitoring and review cadence.
- Triggers for reassessment and escalation.
- A handover and document-retention approach.

**Assessment closure is not the same as risk closure.** The assessment can be administratively completed while individual risks and remediation actions remain open.

## 2. Assessment Close-Out Status

The portfolio exercise has produced the following documents:

| ID | Deliverable | Current status |
|---|---|---|
| D01 | Project Charter and Assessment Plan | Completed as simulation |
| D02 | Enterprise Asset Inventory | Completed as scenario inventory |
| D03 | Threat and Vulnerability Catalogue | Completed as scenario catalogue |
| D04 | Cybersecurity Risk Register and Risk Analysis | Completed as preliminary analysis |
| D05 | Risk Treatment Plan and Remediation Tracker | Completed as proposed actions |
| D06 | Security Control Assessment and Evidence Matrix | Completed as assessment framework; controls not assessed |
| D07 | Assessment Findings and Management Report | Completed as simulated management report |
| D08 | Assessment Closure and Continuous Monitoring Plan | Current deliverable |

The status “completed” refers to preparation of the portfolio documents. It does not indicate that a real assessment was performed, management approved the results, or remediation was implemented.

## 3. Assessment Closure Criteria

In a real engagement, the Assessment Lead should recommend administrative closure only when the following criteria have been addressed or explicitly recorded as outstanding.

| Closure criterion | Required evidence or record | Status in this simulation |
|---|---|---|
| Scope and objectives documented | Approved charter or documented scope | Documented; no real approval |
| Asset and risk scenarios recorded | Asset inventory, threat catalogue, risk register | Completed as scenario documents |
| Assessment approach and limitations disclosed | Methodology and limitations | Documented |
| Control evidence reviewed | Evidence register and assessment workpapers | Not performed |
| Findings validated with owners | Review comments and agreed factual statements | Not performed |
| Risk owners confirmed | Named accountable owners and acknowledgement | Not performed |
| Treatment decisions approved | Risk treatment decisions and approvals | Not performed |
| Residual risks evaluated | Evidence-based control assessment and revised scores | Not determined |
| Management report reviewed | Review record and approval | Not performed |
| Open actions handed over | Remediation tracker with owners and due dates | Proposed tracker prepared; no real handover |

**Current conclusion:** the portfolio documentation is complete through D08, but a real-world assessment would remain pending evidence collection, owner validation, management review, and approval.

## 4. Open Risk and Action Handover

The 12 preliminary inherent risk scenarios in D04 and proposed actions ACT-001 to ACT-012 in D05 should be maintained in a central risk and remediation tracker.

For every risk, the organisation should record:

- Unique risk ID and clear cause–event–impact statement.
- Affected asset, service, information, and business process.
- Inherent likelihood, impact, score, and rationale.
- Existing controls and evidence references.
- Residual risk rating, or “Not Assessed” where evidence is insufficient.
- Risk owner and relevant control/action owner.
- Treatment decision and approval reference.
- Remediation action IDs, due dates, dependencies, and status.
- Evidence required to validate completion.
- Last review date and next review date.

### 4.1 Action status definitions

| Status | Meaning |
|---|---|
| Not Started | Action approved or planned but work has not begun |
| In Progress | Work is underway |
| Pending Evidence | Owner reports completion but validation evidence is outstanding |
| Pending Validation | Evidence has been submitted and awaits review |
| Completed – Validated | Completion criteria and evidence have been reviewed and accepted |
| Blocked | Progress depends on an unresolved issue or decision |
| Deferred | Authorised decision to move the target date |
| Cancelled | Action formally withdrawn with rationale and approval |

Do not mark an action “Completed – Validated” based only on a verbal update or an owner’s assertion. Record the evidence reviewed and who validated it.

### 4.2 Risk status definitions

| Status | Meaning |
|---|---|
| Open | Risk is being monitored or treated |
| Under Review | Risk requires reassessment or further evidence |
| Treatment in Progress | Approved treatment actions are underway |
| Pending Acceptance | A documented acceptance decision is awaiting authorised approval |
| Accepted | An authorised risk owner has approved retention of the risk |
| Closed | The risk no longer applies or has been resolved, with documented rationale and approval |

Risk acceptance is a treatment decision, not proof that the risk has disappeared.

## 5. Risk Monitoring Framework

Risk monitoring should confirm whether risk exposure is changing, whether controls continue to operate, and whether treatment actions are achieving their intended outcomes.

### 5.1 Proposed monitoring cadence

| Activity | Suggested frequency | Responsible role |
|---|---|---|
| Critical risk review | Monthly, or more frequently if required by risk appetite | Risk owner and CISO |
| High risk review | Monthly | Risk owner and GRC |
| Moderate and Low risk review | Quarterly | Risk owner |
| Remediation tracker review | Biweekly until priority actions are validated | Action owners and GRC |
| Privileged access review | Quarterly, and after significant role changes | IAM / system owners |
| Vulnerability and patch status review | Monthly; critical exposures escalated promptly | IT Security / IT Operations |
| Security alert and incident trend review | Monthly | Security Operations |
| Backup restore testing | At a frequency approved for service criticality; at least periodically | IT Operations / service owner |
| Third-party risk review | At onboarding, renewal, material change, and periodically | Vendor Risk / Procurement |
| Enterprise risk register refresh | Quarterly and after material changes | GRC and risk owners |
| Management risk reporting | Quarterly or according to governance requirements | CISO / risk function |

These frequencies are proposed starting points. Management should set final intervals based on risk appetite, regulatory obligations, service criticality, and operational capacity.

## 6. Proposed Key Risk Indicators and Performance Indicators

Indicators help management identify deteriorating conditions and measure whether risk treatment is progressing. Thresholds below are illustrative and must be calibrated against actual baselines, service requirements, and approved risk appetite.

| Indicator | Type | Example measurement | Illustrative trigger |
|---|---|---|---|
| Privileged accounts without MFA | KRI | Count of privileged identities lacking enforced MFA | Any confirmed privileged account without required MFA |
| Overdue critical vulnerabilities | KRI | Number of critical vulnerabilities beyond approved remediation SLA | Any overdue critical exposure |
| Unreviewed privileged access | KRI | Percentage or count of privileged accounts not reviewed by due date | Any overdue review of a critical privileged account |
| Critical log source coverage | KRI | Percentage of agreed critical systems forwarding required logs | Coverage below approved target |
| Backup restore test failures | KRI | Number of failed or overdue recovery tests | Any failed critical-service restore test without an approved recovery plan |
| High-risk supplier assessments overdue | KRI | Number of critical suppliers without current risk review | Any critical supplier review overdue |
| Security incidents beyond response SLA | KRI | Number of incidents exceeding approved response targets | Any material incident exceeding escalation or response target |
| Remediation actions completed on time | KPI | Percentage of actions completed by approved due date | Performance below management-approved target |
| Evidence validation completion | KPI | Percentage of submitted closure evidence validated | Declining validation rate or growing backlog |
| Security awareness completion | KPI | Percentage of in-scope personnel completing required training | Completion below approved target |

A KRI signals changing exposure; a KPI measures execution or performance. Indicators should have an owner, data source, calculation method, reporting frequency, threshold, escalation route, and documented response.

## 7. Escalation and Reassessment Triggers

A risk should be reviewed outside the normal schedule when any of the following occurs:

- A confirmed security incident affects a critical system, customer information, or essential service.
- A privileged account is compromised or unauthorised access is identified.
- A critical vulnerability is disclosed or identified in an exposed system.
- A material cloud, network, identity, or application architecture change occurs.
- A critical supplier experiences a security incident or materially changes its service.
- A backup or recovery test fails for a critical service.
- A major change in business activity, customer data processing, or regulatory obligations occurs.
- A control fails, is bypassed, or is found to be operating differently from its documented design.
- A risk indicator crosses an approved escalation threshold.
- A risk owner requests reassessment due to changed circumstances.

The risk owner should notify the relevant security and risk stakeholders, document the trigger, and initiate a reassessment proportionate to the event.

## 8. Management Reporting

A periodic management report should include:

1. Current count of risks by rating and status.
2. Changes in inherent and residual risk since the previous reporting period.
3. Critical and High risks requiring management decisions.
4. Treatment actions overdue, blocked, deferred, or awaiting validation.
5. Control assessment results and material evidence gaps.
6. Relevant security incidents and trends, using approved reporting classifications.
7. KRI/KPI performance and threshold breaches.
8. Risk acceptance decisions approaching review or expiry.
9. Emerging threats, supplier concerns, and material technology changes.
10. Decisions and resources required from management.

Reports should distinguish confirmed evidence from assumptions, estimates, and unverified owner statements.

## 9. Roles and Accountability

| Role | Ongoing responsibility |
|---|---|
| Board / Risk Committee | Oversight of material risk exposure and risk appetite |
| Executive Management | Approve resources and material risk decisions |
| CISO / Security Lead | Coordinate security risk oversight and escalation |
| GRC Function | Maintain risk register, monitor actions, coordinate reviews and reporting |
| Business Risk Owner | Own business exposure and approve treatment within delegated authority |
| Control Owner | Operate controls and provide evidence of performance |
| IT Operations / Cloud Teams | Maintain technical controls and remediate assigned issues |
| Vendor Risk / Procurement | Monitor supplier risk and contractual obligations |
| Internal Audit / Assurance | Provide independent assurance according to its approved plan |

Risk ownership should sit with an accountable person who has authority to make or escalate the relevant business decision. GRC may coordinate tracking but does not automatically own every risk.

## 10. Risk Acceptance and Exceptions

Every acceptance or exception should include:

- Risk ID and description.
- Business rationale.
- Inherent and residual risk, with supporting rationale.
- Existing controls and compensating measures.
- Potential impact and affected services or data.
- Named risk owner and authorised approver.
- Approval date, review date, and expiry date where appropriate.
- Conditions that would trigger early reassessment.

Acceptance must follow the organisation's approved risk appetite and delegation of authority. A risk should not be treated as accepted merely because a remediation action is overdue or unfunded.

## 11. Records, Evidence, and Document Maintenance

The organisation should maintain controlled records for:

- Approved assessment scope and methodology.
- Asset inventory and ownership changes.
- Risk register versions and scoring rationale.
- Evidence requests, submissions, and validation notes.
- Control assessment workpapers.
- Treatment plans, action updates, and closure evidence.
- Risk acceptance and exception approvals.
- Management reports and meeting decisions.
- Reassessment records and lessons learned.

Records should have an owner, date, version, access permissions, retention period, and change history in line with the organisation's records-management requirements.

## 12. Continuous Improvement

At least annually, and after significant incidents or changes, management should review whether the risk assessment process remains appropriate. Improvement activities may include:

- Updating risk criteria and escalation thresholds.
- Improving asset ownership and inventory accuracy.
- Strengthening evidence quality and control testing.
- Reviewing third-party dependencies and concentration risk.
- Incorporating lessons from incidents, exercises, audits, and vulnerability trends.
- Improving alignment between cybersecurity risks and enterprise risk management.
- Updating policies, procedures, and training based on identified needs.

Changes to the assessment method should be documented so risk ratings remain understandable and comparable over time.

## 13. Final Close-Out Statement

The D01–D08 portfolio deliverables establish a structured, fictional enterprise cybersecurity risk assessment and a proposed monitoring framework. They demonstrate the assessment lifecycle from planning and asset identification through risk analysis, treatment planning, management reporting, and ongoing oversight.

The case study does **not** establish the actual security posture of a real organisation. No control effectiveness, residual risk, regulatory compliance, remediation completion, or management approval has been verified.

For a real engagement, administrative closure should occur only after the agreed scope has been addressed, limitations and open items have been disclosed, relevant stakeholders have reviewed the report, and open risks and actions have been assigned to accountable owners.

**Final portfolio status:** D01–D08 documents prepared as a simulation. Real-world evidence validation, management approval, treatment implementation, and ongoing monitoring are outside the scope of this portfolio exercise.

---

## References

- ISO/IEC 27001 – Information security management systems – Requirements.
- ISO/IEC 27005:2022 – Guidance on managing information security risks.
- NIST SP 800-30 Rev. 1 – Guide for Conducting Risk Assessments.
- NIST Cybersecurity Framework 2.0.
- NIST SP 800-53 Rev. 5 – Security and Privacy Controls for Information Systems and Organizations.
