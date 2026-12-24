# D06 – Policy Exception and Risk Acceptance Register

## 1. Document Control

| Field | Details |
|---|---|
| Document ID | GRC-P02-D06 |
| Version | 1.0 |
| Status | Draft – Portfolio Simulation |
| Register Owner | Proposed: Information Security Manager |
| Approval Authority | According to delegated risk authority |
| Review Frequency | Monthly register monitoring; annual process review |
| Classification | Internal – Sample Register |

### Revision History
| Version | Date | Description |
|---|---|---|
| 1.0 | 24 December 2026 | Initial exception process and blank register template created. |

> **Simulation notice:** No actual exception requests or approvals are recorded. The register is a blank portfolio template.

## 2. Purpose

This document defines how requests to deviate from an information security policy requirement are assessed, approved, recorded, monitored, and closed. It provides a register structure for temporary exceptions and risk acceptance decisions.

## 3. Principles

- Exceptions must be justified, proportionate, and time-limited.
- A business owner remains accountable for the risk created by a deviation.
- Information Security provides security advice and challenge; it does not automatically own the business risk.
- Approval must follow documented delegated authority and reflect residual risk.
- Compensating controls and remediation actions must be considered.
- Exceptions cannot override applicable law, regulation, or binding contractual obligations.
- Expired exceptions are not valid by default.

## 4. What Requires an Exception?

An exception is required when a business area cannot meet a mandatory policy or standard requirement within the required timeframe, or proposes an alternative control. Examples include:
- A legacy system temporarily unable to support a required authentication method.
- Delayed remediation of a vulnerability due to a documented operational dependency.
- A supplier access arrangement that differs from the standard model.
- A temporary deviation from an approved endpoint or configuration baseline.

Convenience or lack of planning alone is not sufficient justification.

## 5. Exception Request Process

**Step 1 – Submit:** The requester identifies the requirement, business reason, affected services/assets, users, information, requested duration, and proposed alternative.

**Step 2 – Initial review:** Information Security checks completeness and determines whether the request is an exception or should follow normal change management.

**Step 3 – Assess risk:** The business/system owner and Information Security assess threats, likelihood, impact, information sensitivity, service criticality, exposure, existing controls, residual risk, and legal, regulatory, privacy, and contractual implications.

**Step 4 – Define treatment:** Record compensating controls, monitoring, restrictions, remediation actions, accountable owners, due dates, and contingency arrangements.

**Step 5 – Review and approve:** Relevant IT, business, Legal/Compliance/Privacy, Procurement, or specialist stakeholders review as applicable. The authorised risk owner approves, rejects, or requests changes according to delegated authority.

**Step 6 – Record and communicate:** Record the decision, rationale, conditions, approver, start date, expiry date, and review frequency. Notify relevant control owners.

**Step 7 – Monitor and close:** The owner monitors conditions and remediation. Before expiry, close the exception, renew it through reassessment, or escalate. Record closure evidence and residual risk status.

## 6. Required Risk Assessment

The assessment should document:
- Affected asset, service, data, users, suppliers, and dependencies.
- Threat scenarios and plausible consequences.
- Likelihood and impact rationale.
- Existing control design and evidence of operation, where available.
- Residual risk with proposed compensating controls.
- Legal, regulatory, privacy, and contractual considerations.
- Remediation options and expected completion date.

If the Project 01 1–5 likelihood and 1–5 impact model is reused, its risk bands must be identified as project-specific and not universal ISO/NIST thresholds.

## 7. Approval and Escalation

- Low-risk exceptions may be approved by a delegated business/system owner only where formal authority permits.
- Material or high residual risks should be escalated to the appropriate executive risk authority.
- Risks exceeding organisational tolerance may be rejected or require higher-level treatment.
- Legal, regulatory, privacy, and contractual concerns require specialist review; internal approval cannot waive external obligations.
- Requesters should not approve their own requests unless formally authorised with independent review safeguards.
- Information Security should document its recommendation and any dissent.

These are proposed rules and must be aligned to an actual delegation of authority before operational use.

## 8. Register Fields

| Field | Description |
|---|---|
| Exception ID | Unique identifier, e.g. EXC-2026-001 |
| Date submitted | Submission date |
| Requester / business unit | Person and area requesting the exception |
| Policy requirement | Exact requirement and document reference |
| Business justification | Why compliance cannot currently be achieved |
| Affected assets / services | Systems, data, users, suppliers, and locations |
| Risk assessment | Threat, likelihood, impact, and residual risk rationale |
| Compensating controls | Additional safeguards during exception |
| Remediation plan | Actions to return to compliance |
| Risk owner | Accountable business owner |
| Security recommendation | Information Security review outcome |
| Approver / authority | Authorised decision-maker |
| Decision | Approved, rejected, returned, or withdrawn |
| Start / expiry date | Validity period |
| Review frequency | Required monitoring cadence |
| Status | Submitted, under review, approved, overdue, or closed |
| Closure evidence | Evidence that exception ended or controls changed |

## 9. Blank Exception Register

| Exception ID | Requirement / reason | Risk owner | Decision / approver | Start date | Expiry date | Status |
|---|---|---|---|---|---|---|
| No actual exception recorded | Template only | — | — | — | — | Not in use |

Detailed requests should be stored in a controlled record linked to the register. Avoid placing sensitive technical details in broadly accessible trackers.

## 10. Review and Monitoring

The register owner should review open exceptions at least monthly, more frequently for material risks. Confirm that compensating controls remain in place, remediation is progressing, business justification remains valid, no material change has increased risk, and expiry dates have not passed. Overdue items or breached conditions must be escalated.

## 11. Risk Acceptance Versus Policy Exception

A policy exception authorises a defined, temporary deviation from an internal requirement. Risk acceptance is a decision by an authorised risk owner to retain a known residual risk. They may be related but are not interchangeable. Acceptance does not remove risk, automatically transfer accountability, or establish compliance.

## 12. Related Documents and References
- D02 – Enterprise Information Security Policy, Section 7.
- D04 – Policy Governance, Roles and Responsibilities Matrix.
- D05 – Policy Lifecycle and Document Control Procedure.
- D08 – Policy Implementation Roadmap and Review Tracker.
- ISO/IEC 27001:2022.
- ISO/IEC 27005:2022.
- NIST SP 800-30 Rev. 1.

**End of D06 – Policy Exception and Risk Acceptance Register**