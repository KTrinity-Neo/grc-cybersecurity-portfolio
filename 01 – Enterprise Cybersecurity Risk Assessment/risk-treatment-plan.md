# D05 – Risk Treatment Plan and Remediation Tracker

**Organisation:** MeridianPay Financial Services Ltd. (fictional case study)  
**Project:** Enterprise Cybersecurity Risk Assessment  
**Document owner:** GRC Analyst / Assessment Lead  
**Version:** 1.0  
**Status:** Draft – proposed treatment plan  
**Classification:** Confidential – Internal Use (simulated)  
**Prepared:** 24 December 2026

> **Simulation notice:** MeridianPay is fictional. The actions, owners, target periods, and evidence described here are proposed planning items, not approved commitments or completed remediation. No control implementation or risk reduction is claimed. In a live engagement, management and risk owners would validate and approve the plan.

---

## 1. Purpose

This document translates the risks identified in D04 into proposed treatment actions. It assigns accountable owner roles, implementation priorities, target periods, expected completion evidence, and governance checkpoints.

The objective is to help MeridianPay manage its cybersecurity risks in a structured and auditable way.

## 2. Risk treatment principles

A risk treatment plan should be proportionate to the risk, business impact, legal and contractual obligations, and the organisation's risk appetite.

The four treatment options are:

| Treatment | Definition | Example |
|---|---|---|
| Mitigate | Introduce or improve controls to reduce likelihood and/or impact | Enforce MFA and least privilege |
| Avoid | Stop or change the activity that creates the risk | Retire an unnecessary internet-facing service |
| Transfer / Share | Share some financial or operational consequences with another party | Contractual risk allocation or appropriate insurance |
| Accept | Formally retain the risk after considering its implications | Authorised management accepts a documented risk |

**Important:** Transferring a financial consequence does not remove the organisation's accountability for protecting customer information or meeting its obligations. Risk acceptance must be explicit, documented, and authorised.

## 3. Treatment priority model

For this simulation, proposed treatment priorities follow the inherent risk ratings from D04:

| Inherent rating | Treatment priority | Proposed planning expectation |
|---|---|---|
| Critical | P1 – Urgent | Immediate review of exposure; assign an owner and agree a treatment plan promptly |
| High | P2 – High | Prioritised treatment planning and management oversight |
| Moderate | P3 – Medium | Schedule proportionate treatment and monitoring |
| Low | P4 – Routine | Maintain controls and monitor for change |

The target periods below are planning proposals measured from formal management approval of the treatment plan. They are not fixed commitments. Actual deadlines must be agreed by the risk owners based on exposure, resources, dependencies, and regulatory obligations.

## 4. Risk treatment plan

| Risk ID | Risk summary | Treatment | Proposed actions | Accountable owner | Priority |
|---|---|---|---|---|---|
| RSK-001 | Privileged cloud account compromise | Mitigate | Enforce MFA for privileged identities; review IAM policies; remove unused credentials; implement least privilege; monitor administrative activity; test access review procedures. | Cloud Security / IAM Lead | P1 – Urgent |
| RSK-002 | Unauthorised access to customer records | Mitigate | Restrict database access; review database roles; protect secrets; validate encryption; monitor sensitive data access; conduct periodic access reviews. | Head of Data / Database Services | P2 – High |
| RSK-003 | Ransomware affecting corporate systems | Mitigate | Validate EDR coverage; patch endpoints and servers; restrict local admin rights; segment critical systems; test isolation and recovery procedures. | IT Operations Manager | P2 – High |
| RSK-004 | Exposure of cloud-stored information | Mitigate | Review S3 permissions; block unintended public access; apply least privilege; encrypt sensitive objects; enable configuration and access monitoring. | Cloud Operations Manager | P2 – High |
| RSK-005 | Payment API compromise or abuse | Mitigate | Review authentication and authorisation; validate object-level access controls; protect API secrets; configure rate limits; conduct authorised API security testing. | Head of Engineering | P2 – High |
| RSK-006 | Unauthorised modification of transaction records | Mitigate | Implement segregation of duties; restrict transaction privileges; log sensitive changes; perform independent reconciliation; review privileged access. | Head of Finance / Payments | P2 – High |
| RSK-007 | Third-party payment provider compromise | Mitigate / Share | Complete supplier due diligence; review contractual security clauses; define incident notification expectations; assess assurance reports; agree continuity arrangements. | Vendor Manager / Head of Payments | P2 – High |
| RSK-008 | Delayed detection of security incidents | Mitigate | Define required log sources; validate SIEM coverage; tune detection rules; protect logs; establish alert ownership and escalation procedures; test response workflows. | Security Operations Lead | P2 – High |
| RSK-009 | Exploitation of unremediated vulnerabilities | Mitigate | Maintain asset discovery; perform authorised vulnerability scans; define remediation SLAs by severity; track exceptions; report overdue vulnerabilities. | IT Operations Manager | P2 – High |
| RSK-010 | Former or transferred employees retain inappropriate access | Mitigate | Formalise joiner-mover-leaver procedures; connect HR notifications to access administration; disable leaver accounts promptly; conduct periodic access reviews. | IT Operations Manager | P2 – High |
| RSK-011 | Failure to restore critical systems and data | Mitigate | Define recovery objectives; protect backup copies; restrict backup administration; conduct restoration tests; document recovery roles and escalation procedures. | IT Operations Manager | P2 – High |
| RSK-012 | Critical service interruption | Mitigate / Share | Complete business impact analysis; identify single points of failure; review supplier continuity plans; document alternate arrangements; test recovery exercises. | Business Continuity Lead / Service Owners | P2 – High |

## 5. Remediation milestones and tracking

The following tracker turns the proposed actions into measurable work packages. Target periods are relative to approval.

| Action ID | Related risk | Deliverable / completion criterion | Proposed target |
|---|---|---|---|
| ACT-001 | RSK-001 | Privileged identity inventory, MFA coverage report, and approved IAM remediation record | 0–30 days |
| ACT-002 | RSK-002 | Database access review, approved role matrix, and evidence of required access restrictions | 31–60 days |
| ACT-003 | RSK-003 | Endpoint coverage and patch compliance report; documented ransomware response exercise | 31–60 days |
| ACT-004 | RSK-004 | Storage permissions review and evidence that unintended public access is prevented | 0–30 days |
| ACT-005 | RSK-005 | API security review report and tracked remediation of validated findings | 31–60 days |
| ACT-006 | RSK-006 | Approved segregation-of-duties matrix and sample evidence of transaction-change monitoring | 31–60 days |
| ACT-007 | RSK-007 | Supplier due diligence file, contract gap assessment, and documented supplier action plan | 31–60 days |
| ACT-008 | RSK-008 | SIEM log-source coverage report, alert test results, and escalation procedure | 0–60 days |
| ACT-009 | RSK-009 | Vulnerability management procedure, scan coverage report, and remediation tracking process | 31–60 days |
| ACT-010 | RSK-010 | Joiner-mover-leaver procedure and sample account deprovisioning evidence | 0–30 days |
| ACT-011 | RSK-011 | Approved backup and recovery procedure plus successful restoration test report | 31–90 days |
| ACT-012 | RSK-012 | Business impact analysis, continuity plan, and documented recovery exercise | 31–90 days |

**Tracking status:** Not started – proposed only. These are planning targets, not actual implementation progress.

## 6. Remediation tracker template

In a live GRC programme, each action should be tracked individually rather than relying only on the narrative treatment plan.

| Field | Description |
|---|---|
| Action ID | Unique identifier, e.g. ACT-001 |
| Risk ID | Risk being treated |
| Action description | Specific control or remediation task |
| Action owner | Person or role responsible for completing the task |
| Approver | Person authorised to approve the action or risk decision |
| Target date | Agreed completion date |
| Status | Not started, In progress, Blocked, Completed, or Deferred |
| Evidence reference | Link or identifier for completion evidence |
| Validation result | Whether the evidence demonstrates the action is effective |
| Closure date | Date formally closed |
| Residual risk decision | Updated assessment and risk-owner decision |

An action should not be marked **Completed** merely because someone reports that the work is finished. The owner should provide evidence, and the appropriate reviewer should validate that the action meets its completion criteria.

## 7. Proposed status definitions

| Status | Meaning |
|---|---|
| Not started | Approved action has not begun |
| In progress | Work is underway |
| Blocked | Work cannot proceed due to a dependency or issue |
| Completed – pending validation | Owner reports completion; evidence review remains |
| Closed | Completion evidence has been reviewed and accepted |
| Deferred | Authorised decision to postpone, with rationale and revised target |
| Risk accepted | Authorised risk owner has formally accepted the risk; this is not a remediation completion status |

A deferred action must retain an owner, rationale, revised target, and approval record. Risk acceptance should be recorded separately from action status.

## 8. Governance and escalation

### Risk owner responsibilities

- Confirm that the risk description and business impact are accurate.
- Select or approve the treatment approach.
- Assign resources and action owners.
- Agree target dates and milestones.
- Escalate delays, blockers, and changes in exposure.
- Review residual risk and make or obtain an authorised acceptance decision.

### GRC analyst responsibilities

- Maintain the risk and action registers.
- Monitor target dates and overdue actions.
- Request and organise supporting evidence.
- Challenge unsupported closure claims.
- Report progress, blockers, and risk changes.
- Facilitate risk review meetings and maintain decision records.

### Security and IT responsibilities

- Design, implement, and operate agreed controls.
- Maintain technical evidence.
- Report control failures and exceptions.
- Support validation and retesting.

### Management responsibilities

- Approve risk appetite and treatment priorities.
- Resolve resource or ownership conflicts.
- Review critical and overdue risks.
- Authorise risk acceptance within delegated authority.

## 9. Risk acceptance record template

Where management decides to accept a risk, document the decision using a formal record.

| Field | Required information |
|---|---|
| Risk ID | Identifier from the risk register |
| Risk description | Clear description of the risk being accepted |
| Inherent score | Score before controls |
| Current residual score | Score supported by evidence, if available |
| Reason for acceptance | Business rationale and alternatives considered |
| Compensating controls | Controls that continue to manage exposure |
| Risk owner | Accountable business owner |
| Approver | Authorised management approver |
| Acceptance date | Date of approval |
| Review / expiry date | Date when acceptance must be reconsidered |
| Conditions | Any limits, monitoring, or required actions |

**No risk acceptance is recorded in this simulation.** The table is a template for future governance decisions.

## 10. Control validation and residual risk

After implementation, controls must be evaluated for:

1. **Design effectiveness:** Is the control appropriately designed to address the risk?
2. **Implementation:** Has the control actually been put in place?
3. **Operating effectiveness:** Is it operating consistently and producing the intended result?

Examples of useful evidence include configuration exports, access review records, test reports, system logs, approved procedures, tickets, and restoration results.

Only after appropriate validation should the risk analyst reassess likelihood and impact and propose a residual score. The risk owner should review and approve the resulting risk position.

## 11. Management reporting

A useful periodic report should include:

- Number of open risks by rating.
- Number of open remediation actions by priority and status.
- Critical and high risks without approved treatment plans.
- Overdue actions and reasons for delay.
- Actions completed but awaiting validation.
- Risks accepted by authorised management and their review dates.
- Material changes to risk exposure.

For this simulated assessment, no implementation metrics are reported because no remediation has actually been performed.

## 12. Key GRC conclusions

1. All 12 risks in D04 have proposed treatment approaches.
2. Each risk has a proposed accountable owner role.
3. Remediation actions have measurable completion criteria and indicative target periods.
4. Completion must be supported by evidence and validated before closure.
5. Residual risk cannot be reliably determined until relevant controls have been assessed.
6. Risk acceptance must be formally approved and reviewed.

## 13. Document control

| Field | Value |
|---|---|
| Document ID | MP-GRC-RA-D05 |
| Version | 1.0 |
| Status | Draft – proposed treatment plan |
| Owner | GRC Analyst / Assessment Lead |
| Related documents | D01 – Project Charter; D02 – Asset Inventory; D03 – Threat and Vulnerability Catalogue; D04 – Risk Register |
| Next deliverable | D06 – Security Control Assessment and Evidence Matrix |

## 14. References

- [NIST SP 800-30 Rev. 1 – Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Rev. 5 – Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [ISO/IEC 27005:2022 – Guidance on Managing Information Security Risks](https://www.iso.org/standard/80585.html)
- [ISO/IEC 27001 – Information Security Management Systems](https://www.iso.org/standard/27001)
