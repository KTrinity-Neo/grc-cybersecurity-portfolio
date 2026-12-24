# D05 – Policy Lifecycle and Document Control Procedure

## 1. Document Control

| Field | Details |
|---|---|
| Document ID | GRC-P02-D05 |
| Version | 1.0 |
| Status | Draft – Portfolio Simulation |
| Process Owner | Proposed: Information Security Manager |
| Approval Authority | Proposed: Executive Management |
| Review Frequency | At least annually |
| Classification | Internal – Sample Document |

### Revision History
| Version | Date | Description |
|---|---|---|
| 1.0 | 24 December 2026 | Initial lifecycle and document-control procedure drafted. |

> **Simulation notice:** This procedure is proposed for a fictional organisation. No operational document-management process is claimed.

## 2. Purpose and Scope

This procedure defines how information security policies, standards, procedures, playbooks, and guidelines are initiated, drafted, reviewed, approved, identified, published, maintained, and retired.

## 3. Lifecycle

1. Identify the need and initiate the document.
2. Assign owner, scope, audience, and document type.
3. Draft using an approved template.
4. Consult affected stakeholders and identify dependencies.
5. Review security, business, legal, privacy, and technical content as applicable.
6. Resolve comments and complete quality checks.
7. Obtain approval from the authorised approver.
8. Publish the approved version and communicate changes.
9. Review periodically and following material changes.
10. Revise, supersede, or retire under controlled conditions.

## 4. Document Identification and Naming

Each controlled document should have a unique ID, descriptive title, version, status, owner, approval authority, effective date (if approved), review date, and revision history.

For Project 02, use **GRC-P02-Dxx**, where GRC identifies the portfolio, P02 identifies Project 02, and Dxx identifies the deliverable number. Supporting organisational documents proposed in D03 may use a separate numbering scheme assigned by the document register owner.

Recommended filename: `Dxx - Descriptive Document Title.md`. Keep filenames stable where possible; document IDs provide traceability.

## 5. Version Control

- **0.x:** Working draft, where intermediate drafts are needed.
- **1.0:** First formally approved release.
- **1.x:** Minor revision that does not materially change intent or obligations.
- **2.0:** Major revision that materially changes scope, responsibilities, or requirements.

For portfolio artefacts, version 1.0 may represent the first complete draft, but the status must remain **Draft – Portfolio Simulation**. A version number alone does not imply approval or effectiveness.

Record each material revision with version, date, responsible author/role, and a concise description. Git history provides additional technical traceability but does not replace document control metadata.

## 6. Drafting and Review

The document owner shall define purpose, scope, audience, responsibilities, and related documents; use clear and testable requirements; distinguish mandatory requirements from recommendations; identify applicable references for validation; check consistency with higher-level documents; and record assumptions and unresolved decisions.

Consult affected business owners and, where relevant, IT, Information Security, HR, Procurement, Legal, Compliance, Privacy, and Records Management. Significant comments and their disposition should be recorded.

## 7. Approval

A document must not be labelled approved or effective until an authorised approver has made and recorded the decision. Approval authority shall be determined by document type, impact, and delegation of authority.

The approval record should capture document ID and version, approver role/name, decision and conditions, approval date, effective date, and record location. Conditional approvals must include accountable owners and completion dates. Drafts must be clearly marked.

## 8. Publication and Access

Approved documents should be published in a controlled repository that restricts modification to authorised maintainers, makes current versions easy to identify, preserves appropriate history, prevents obsolete documents being mistaken for current requirements, and provides access according to need and classification.

External distribution requires document-owner approval and appropriate classification review.

## 9. Periodic and Event-Driven Review

Policies should be reviewed at least annually unless a shorter period is required. Earlier review is triggered by:
- Material changes to business services, structure, or risk appetite.
- New systems, cloud services, or material suppliers.
- Significant incidents or assurance findings.
- New or amended legal, regulatory, or contractual obligations.
- Changes to adopted frameworks.
- Evidence that requirements are unclear, ineffective, or impractical.

Record the outcome as no change, minor revision, major revision, or retirement. A no-change review must still record date, reviewer, and rationale.

## 10. Change Management

Assess changes for impact on related documents, controls, training, contracts, and operational processes. Material changes require appropriate stakeholder review and approval. Urgent changes may use an expedited process with documented rationale and retrospective review.

## 11. Retirement and Archiving

A document may be retired when obsolete, replaced, no longer applicable, or consolidated. The owner should obtain retirement approval, identify replacements, notify affected users, remove it from current-use locations, mark retained copies obsolete, and retain or dispose of records according to applicable requirements.

## 12. Master Document Register

| Field | Description |
|---|---|
| Document ID | Unique identifier |
| Title / type | Document name and hierarchy level |
| Owner | Accountable content owner |
| Approver | Authorised approval role |
| Version / status | Current version and lifecycle status |
| Effective date | Date approved document takes effect |
| Last / next review | Review history and planned date |
| Repository location | Controlled storage location |
| Related documents | Dependencies and references |

The Information Security Manager should coordinate the register; each owner remains responsible for accurate metadata.

## 13. Quality Assurance Checklist

- [ ] Unique ID and title present.
- [ ] Version, status, owner, and approval authority recorded.
- [ ] Purpose, scope, audience, and responsibilities clear.
- [ ] Requirements consistent and unambiguous.
- [ ] Related documents and references accurate.
- [ ] Legal and regulatory applicability flagged for validation.
- [ ] Stakeholder comments and decisions recorded.
- [ ] Approval and effective dates not fabricated.
- [ ] Revision history updated.
- [ ] Publication and communication arrangements defined.

## 14. Records

Records may include drafts, review comments, approval decisions, publication notices, acknowledgement records, review records, exception links, and retirement decisions. Retention periods must be set according to applicable requirements.

## 15. Related Documents and References
- D02 – Enterprise Information Security Policy.
- D03 – Supporting Policy and Standards Catalogue.
- D04 – Policy Governance, Roles and Responsibilities Matrix.
- D06 – Policy Exception and Risk Acceptance Register.
- ISO/IEC 27001:2022, Clause 7.5 and Annex A control 5.1.
- ISO/IEC 27002:2022.

**End of D05 – Policy Lifecycle and Document Control Procedure**