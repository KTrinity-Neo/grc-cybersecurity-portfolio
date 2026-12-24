# D02 – Enterprise Information Security Policy

## Document Control

| Field | Details |
|---|---|
| Document Title | Enterprise Information Security Policy |
| Document ID | GRC-P02-D02 |
| Version | 1.0 |
| Status | Draft – Portfolio Simulation |
| Organisation | MeridianPay Financial Services Ltd. |
| Document Owner | Information Security Manager |
| Approval Authority | Board / Executive Management |
| Classification | Internal – Simulated |
| Effective Date | To be assigned after formal approval |
| Next Review Date | To be assigned after formal approval |
| Review Frequency | At least annually and following material change |

### Document Revision History

| Version | Date | Description |
|---|---|---|
| 1.0 | 24 December 2026 | Initial policy draft prepared for portfolio simulation. |

> **Simulation notice:** MeridianPay Financial Services Ltd. is fictional. This document is a proposed policy for a portfolio exercise. It has not been approved, adopted, implemented, or tested by a real organisation. No certification or regulatory compliance is claimed.

---

## 1. Purpose

This policy establishes the management direction and mandatory principles for protecting the confidentiality, integrity, and availability of MeridianPay's information, systems, services, and technology assets.

It provides a common security baseline for employees, contractors, suppliers, and other parties who access or process organisational information. Supporting standards and procedures will define the detailed technical and operational controls needed to implement this policy.

## 2. Scope

This policy applies to:

- All employees, directors, temporary personnel, contractors, consultants, and other authorised users.
- All information created, received, stored, processed, transmitted, or disposed of on behalf of MeridianPay.
- Corporate offices, data centres, cloud environments, networks, endpoints, mobile devices, applications, APIs, databases, and backup environments.
- Information systems operated by MeridianPay or by third parties on its behalf.
- All business functions and locations, including remote and hybrid working arrangements.

Where a supplier or other external party accesses MeridianPay information or systems, applicable security requirements must be included in contractual or other formal arrangements.

## 3. Policy Statement

MeridianPay shall establish, maintain, and continually improve an information security programme proportionate to its business operations, risk exposure, legal obligations, and the sensitivity of information it handles.

All personnel and relevant third parties **must** comply with this policy and its approved supporting standards and procedures. Security responsibilities must be assigned, risks must be assessed and treated, access must be controlled, and security incidents must be reported and managed.

Exceptions must be documented, risk-assessed, time-bound, and approved by an authorised risk owner before they are implemented, except where an emergency process has been formally authorised.

## 4. Policy Principles

MeridianPay's information security programme shall be guided by these principles:

1. **Risk-based security:** Security controls must be proportionate to identified risks and business impact.
2. **Accountability:** Information and systems must have designated owners.
3. **Least privilege:** Access must be limited to what is necessary for authorised duties.
4. **Defence in depth:** Multiple complementary safeguards should protect important information and services.
5. **Secure by design:** Security and privacy requirements must be considered when systems and services are designed, procured, changed, and retired.
6. **Data protection:** Information must be collected, used, retained, shared, and disposed of appropriately.
7. **Resilience:** Critical services and information must be supported by appropriate backup, recovery, and continuity arrangements.
8. **Continuous improvement:** Controls must be reviewed using risk assessments, incidents, assurance activities, and changes in the threat environment.

## 5. Governance and Responsibilities

Security is a shared responsibility, but accountability must be clearly assigned.

| Role | Key responsibilities |
|---|---|
| Board / Executive Management | Provide oversight, approve the policy, set risk direction, and ensure appropriate resources are available. |
| Chief Information Officer (CIO) | Oversee technology governance and ensure security requirements are incorporated into IT strategy and operations. |
| Information Security Manager | Maintain the security programme, coordinate risk assessments, advise management, monitor control effectiveness, and report material security issues. |
| IT / Technology Teams | Implement and operate approved technical safeguards, maintain systems, manage changes, and support incident response and recovery. |
| System Owners | Ensure systems have defined ownership, approved access, documented risks, and appropriate operational controls. |
| Information / Data Owners | Determine information classification, approve access and sharing, and define retention and handling requirements. |
| Human Resources | Support personnel screening where lawful, onboarding, role changes, awareness coordination, and offboarding processes. |
| Procurement / Vendor Management | Include security due diligence and contractual security requirements in supplier selection and oversight. |
| Legal / Compliance / Data Protection Function | Advise on applicable legal, regulatory, contractual, and privacy obligations and coordinate required notifications where applicable. |
| Internal Audit | Provide independent assurance according to its approved mandate and audit plan. |
| All Users | Protect credentials and devices, follow approved procedures, complete required training, and promptly report suspected incidents. |
| Suppliers and Third Parties | Meet contractual security obligations and report incidents affecting MeridianPay information or services within agreed timeframes. |

Responsibilities may be assigned to equivalent roles where the organisation's structure differs. Conflicts of interest and incompatible duties should be identified and managed.

## 6. Mandatory Security Requirements

The word **must** indicates a mandatory requirement. The word **should** indicates a recommended practice that may be adapted where a documented rationale exists.

### 6.1 Information Security Governance and Risk Management

- MeridianPay must maintain an information security governance structure with defined roles, responsibilities, and reporting lines.
- Information security risks must be identified, assessed, documented, assigned to risk owners, and treated or formally accepted by authorised management.
- Risk assessments must be performed at planned intervals and when significant business, technology, supplier, or threat changes occur.
- Risk acceptance must follow the approved risk acceptance process and must not override legal or regulatory obligations.
- Security objectives and material risks should be reported to management at defined intervals.

### 6.2 Asset Inventory and Ownership

- Information assets, systems, applications, infrastructure, and relevant services must be recorded in an inventory.
- Each material asset must have an assigned owner responsible for its appropriate use, protection, and lifecycle.
- Asset records must include sufficient information to support risk management, such as classification, location or hosting model, business purpose, and dependencies where relevant.
- Assets must be securely provisioned, maintained, transferred, and decommissioned.
- Unauthorised software, hardware, and cloud services must not be introduced into the environment.

### 6.3 Information Classification and Handling

- Information must be classified according to its sensitivity, business value, contractual obligations, and potential impact if disclosed, altered, lost, or unavailable.
- Information owners must define appropriate handling, access, storage, transmission, retention, and disposal requirements.
- Sensitive information must be protected against unauthorised access and disclosure using safeguards appropriate to its classification.
- Information must only be shared with authorised recipients for legitimate business purposes.
- Secure disposal methods must be used when information or storage media are no longer required, subject to retention obligations.

A supporting information classification standard should define classification levels, labels, and handling rules.

### 6.4 Identity and Access Management

- Every user must have a uniquely attributable identity where technically feasible.
- Access must be authorised by the relevant manager and system or information owner, based on business need and least privilege.
- Shared accounts must be restricted, justified, documented, and subject to additional accountability controls.
- Access rights must be reviewed periodically and when a user's role or responsibilities change.
- Joiner, mover, and leaver processes must ensure access is provisioned, adjusted, or revoked promptly.
- Dormant, unnecessary, or unauthorised accounts must be disabled or removed in accordance with approved procedures.
- Authentication credentials must not be shared or stored insecurely.

### 6.5 Privileged Access and Authentication

- Privileged accounts must be restricted to authorised personnel and used only for approved administrative activities.
- Privileged access must use separate administrative identities where practicable.
- Multi-factor authentication (MFA) must be enabled for remote access, privileged access, and externally accessible systems where supported.
- Strong authentication controls must protect access to critical systems and sensitive information.
- Privileged activity must be logged and reviewed according to risk.
- Default credentials must be changed or disabled before systems are placed into operational use.
- Password and authenticator requirements must be defined in a supporting authentication standard.

### 6.6 Acceptable Use

- Organisational assets must be used for authorised business purposes and in accordance with approved procedures.
- Users must not bypass security controls, install unauthorised software, disable protective tools, or use organisational resources for unlawful or harmful activities.
- Users must protect confidential information from unauthorised viewing, copying, disclosure, or removal.
- Suspected misuse, loss, or compromise of organisational assets must be reported promptly.
- Any permitted personal use must be governed by an approved acceptable-use standard and applicable law.

### 6.7 Endpoint, Mobile Device, and Remote Work Security

- Endpoints used to access organisational information must be approved, supported, and protected by appropriate security controls.
- Supported endpoint protection, host firewall, secure configuration, and security updates must be maintained.
- Devices must use screen locks and encryption where supported and appropriate to the information they hold.
- Mobile devices accessing organisational resources must comply with approved mobile device management requirements.
- Lost, stolen, or suspected compromised devices must be reported immediately through the designated reporting channel.
- Remote access must use approved secure methods and appropriate authentication.
- Users must protect work information when working in public or shared environments.

### 6.8 Cloud Security

- Cloud services must be assessed and approved before use for organisational information or business services.
- Cloud resources must have designated owners and be configured in accordance with approved security baselines.
- Access to cloud management consoles, workloads, storage, and services must be restricted using least privilege and strong authentication.
- Public exposure of storage, databases, management interfaces, or sensitive services must be prohibited unless explicitly approved and protected by a documented business requirement.
- Cloud logging, monitoring, backup, encryption, and configuration management must be enabled according to risk and service capability.
- Shared-responsibility obligations must be understood and assigned between MeridianPay and its cloud service providers.
- Cloud security configurations and permissions must be reviewed periodically and following material changes.

### 6.9 Network Security

- Networks must be designed and managed to restrict unauthorised access and limit the impact of compromise.
- Network segmentation must be applied where appropriate to separate critical services, administrative environments, user networks, and other trust zones.
- Firewalls and network security controls must follow approved rules and be reviewed periodically.
- Insecure or unnecessary network services and ports must be disabled.
- Remote network access must be authenticated, authorised, and monitored.
- Network architecture and material connectivity changes must be documented and approved.

### 6.10 Secure Configuration and Change Management

- Systems, applications, databases, and network devices must be configured using approved secure baselines.
- Unnecessary services, accounts, features, and default configurations must be removed or disabled where appropriate.
- Changes to production systems must be authorised, tested, documented, and subject to appropriate segregation of duties.
- Emergency changes must be recorded and reviewed retrospectively.
- Configuration changes must not introduce unacceptable security or availability risks.
- Material system changes must trigger a review of relevant risks, access, logging, backup, and security requirements.

### 6.11 Vulnerability and Patch Management

- Systems and applications must be assessed for vulnerabilities using risk-appropriate methods.
- Vulnerabilities must be prioritised based on severity, exploitability, exposure, asset criticality, and potential business impact.
- Security patches and remediation actions must be applied within approved timeframes based on risk.
- Where immediate remediation is not possible, compensating controls and a documented remediation plan must be established.
- Vulnerability exceptions must be approved, time-bound, and periodically reviewed.
- Vulnerability status and overdue critical remediation should be reported to appropriate management.

### 6.12 Logging and Security Monitoring

- Security-relevant events must be logged for critical systems and services where technically feasible.
- Logs must be protected against unauthorised access, alteration, and deletion.
- System clocks should be synchronised with approved time sources.
- Monitoring must support the detection and investigation of suspicious activity, unauthorised access, and security incidents.
- Log retention periods must be defined according to legal, regulatory, contractual, operational, and investigative needs.
- Access to security logs must be restricted to authorised personnel.

### 6.13 Incident Reporting and Response

- All personnel and relevant third parties must promptly report suspected or confirmed security incidents through designated channels.
- MeridianPay must maintain an incident response process covering identification, triage, containment, eradication, recovery, communication, and lessons learned.
- Incidents must be recorded, classified, assigned, investigated, and escalated according to severity.
- Evidence relevant to investigations must be preserved and handled appropriately.
- Legal, regulatory, contractual, customer, and data protection notification obligations must be assessed by authorised functions.
- External communications about incidents must be coordinated through authorised management and relevant control functions.
- Significant incidents must result in documented lessons learned and corrective actions.

### 6.14 Backup, Recovery, and Business Continuity

- Critical information and systems must be backed up according to defined recovery requirements.
- Backup copies must be protected against unauthorised access, alteration, and destruction.
- Backup restoration must be tested periodically and results documented.
- Business continuity and disaster recovery arrangements must identify critical services, dependencies, recovery priorities, and responsible personnel.
- Recovery objectives must be defined by the business and approved by appropriate owners.
- Continuity and recovery plans must be reviewed and exercised at planned intervals and after significant changes.

### 6.15 Supplier and Third-Party Security

- Suppliers that access, process, store, or support organisational information or systems must undergo risk-appropriate security due diligence before engagement.
- Contracts must define applicable security, confidentiality, privacy, incident reporting, access, and data return or deletion requirements.
- Supplier access must be authorised, limited, monitored, and revoked when no longer required.
- Material suppliers must be reviewed periodically based on risk and service criticality.
- Subcontracting and material changes to supplier services must be assessed where they affect security or data protection.
- Supplier security incidents affecting MeridianPay must be reported and managed under agreed contractual and incident response arrangements.

### 6.16 Secure Development and API Security

- Security requirements must be considered throughout the software development and acquisition lifecycle.
- Development, testing, and production environments must be appropriately separated.
- Source code, secrets, credentials, and sensitive test data must be protected.
- Code and application changes must undergo appropriate review and security testing before production release.
- APIs must use appropriate authentication, authorisation, input validation, rate limiting, and monitoring controls based on risk.
- Known vulnerabilities must be remediated before release or formally risk-assessed and approved.
- Third-party software components and dependencies should be assessed and maintained.

### 6.17 Data Protection and Privacy

- Personal data must be processed for legitimate, defined purposes and handled in accordance with applicable data protection requirements.
- Collection and use of personal data must be limited to what is necessary for the stated purpose.
- Access to personal data must be restricted to authorised personnel with a legitimate business need.
- Retention and deletion requirements must be defined and followed.
- Data sharing, international transfers, and engagement of processors must be assessed by the relevant legal, compliance, and data protection functions.
- Suspected personal data breaches must be escalated promptly for assessment and any required notification.
- Privacy risks should be considered when introducing or materially changing products, systems, or processing activities.

### 6.18 Physical and Environmental Security

- Access to offices, equipment rooms, and other restricted areas must be controlled and limited to authorised persons.
- Visitors must be authorised and appropriately supervised in restricted areas.
- Equipment and information must be protected against theft, damage, environmental hazards, and unauthorised access.
- Physical access rights must be reviewed and revoked when no longer required.
- Clear desk, clear screen, secure storage, and media handling practices should be defined for relevant work environments.

### 6.19 Security Awareness and Training

- Personnel must receive information security awareness training during onboarding and periodically thereafter.
- Role-specific training must be provided to personnel with security-sensitive responsibilities.
- Awareness activities should address relevant threats such as phishing, social engineering, credential theft, data handling, and incident reporting.
- Completion of mandatory training must be recorded.
- The effectiveness of awareness activities should be evaluated and improved.

### 6.20 Compliance, Assurance, and Continuous Improvement

- MeridianPay must identify legal, regulatory, contractual, and other applicable information security obligations.
- Compliance obligations must be assigned to responsible functions and reviewed when relevant requirements change.
- Security controls must be monitored and assessed at planned intervals.
- Control gaps and audit or assessment issues must be documented, assigned, tracked, and reported.
- Internal Audit must retain appropriate independence when performing assurance activities.
- Management must review material security risks, incidents, control performance, and improvement actions.

## 7. Policy Exceptions and Risk Acceptance

No business unit or individual may unilaterally disregard a mandatory requirement.

A policy exception request must include:

1. The requirement for which an exception is requested.
2. The business justification and affected systems, information, or services.
3. The requested duration and proposed expiry date.
4. A risk assessment describing potential impact and likelihood.
5. Proposed compensating controls and monitoring arrangements.
6. The accountable business owner and recommended risk owner.
7. Approval from the designated authority, including Information Security review.

Exceptions must be recorded in an exception register, assigned an owner, approved before implementation where practicable, and reviewed at defined intervals. Expired exceptions must not continue without renewed assessment and approval.

Exceptions must not authorise unlawful processing, breach a binding legal or regulatory requirement, or override obligations that cannot legally be waived.

Emergency deviations must be limited to what is necessary, recorded as soon as practicable, and submitted for retrospective review and approval under the approved emergency process.

## 8. Policy Document Hierarchy

This policy is the high-level statement of management requirements. Supporting documents should provide implementation detail.

| Document Type | Purpose | Example |
|---|---|---|
| Policy | States mandatory management direction and security requirements. | Enterprise Information Security Policy |
| Standard | Defines specific minimum control requirements. | Access Control Standard; Secure Configuration Standard |
| Procedure | Provides ordered steps for carrying out a process. | User Access Provisioning Procedure |
| Guideline | Provides recommended practices and practical advice. | Remote Working Security Guidance |

Supporting documents must be consistent with this policy. Where a conflict is identified, it must be escalated to the Information Security Manager and relevant document owner for resolution.

## 9. Policy Communication and Enforcement

- This policy must be made available to personnel and relevant third parties who are required to follow it.
- Personnel must acknowledge applicable policy requirements where required by organisational procedures.
- Suspected violations must be reported and assessed.
- Violations may result in access restriction, mandatory retraining, disciplinary action, contractual remedies, or referral to appropriate authorities, depending on the circumstances and applicable law.
- Any disciplinary action must follow established HR procedures, contractual terms, and legal advice where required.
- Enforcement must be proportionate, consistently applied, and documented.

## 10. Policy Review and Maintenance

The Information Security Manager is the proposed document owner and is responsible for coordinating policy maintenance.

This policy must be reviewed:

- At least annually.
- Following significant changes to business operations, technology, threats, or organisational structure.
- Following material security incidents or assurance findings.
- When applicable legal, regulatory, or contractual requirements change.
- When directed by the approval authority.

Proposed changes must be reviewed by relevant stakeholders and submitted to the designated approval authority. Updated versions must be communicated to affected personnel, and obsolete copies must be managed to reduce the risk of unintended use.

## 11. Related Documents

This policy is intended to be supported by the following Project 02 deliverables:

- D01 – Project Charter and Policy Development Plan.
- D03 – Supporting Policy and Standards Catalogue.
- D04 – Policy Governance, Roles and Responsibilities Matrix.
- D05 – Policy Lifecycle and Document Control Procedure.
- D06 – Policy Exception and Risk Acceptance Register.
- D07 – Policy Communication and Security Awareness Plan.
- D08 – Policy Implementation Roadmap and Review Tracker.

The preliminary risk themes documented in Project 01, Enterprise Cybersecurity Risk Assessment, are design inputs for this policy. They are scenario-based assumptions for a fictional organisation and are not verified control failures or confirmed findings.

## 12. References and Framework Alignment

This policy was drafted with reference to the following guidance:

- **ISO/IEC 27001:2022**, particularly Clause 5.2 (Policy) and Annex A control 5.1 (Policies for information security).
- **ISO/IEC 27002:2022**, guidance for information security controls.
- **NIST Cybersecurity Framework (CSF) 2.0**, for governance and cybersecurity risk management outcomes.
- **NIST SP 800-12 Rev. 1**, An Introduction to Information Security.
- **Nigeria Data Protection Act 2023 (NDPA)**, where personal data processing falls within its scope.
- Applicable Central Bank of Nigeria (CBN) requirements, where MeridianPay's licence, regulated activities, and specific obligations make them applicable.

This reference list does not constitute a legal applicability determination or demonstrate compliance. MeridianPay's actual obligations would need to be confirmed by qualified legal and compliance personnel against its licence, services, contracts, and operating model.

## 13. Proposed Approval Record

| Approval Role | Name | Signature | Date |
|---|---|---|---|
| Board / Authorised Executive | To be assigned | Pending | Pending |
| Chief Information Officer | To be assigned | Pending | Pending |
| Information Security Manager (Document Owner) | To be assigned | Review pending | Pending |
| Legal / Compliance / Data Protection Review | To be assigned | Review pending | Pending |

**Current status:** Draft – Portfolio Simulation. No approval is represented by this template.

---

## 14. Implementation Note

This policy defines the proposed management requirements. It does not, by itself, prove that controls exist or operate effectively. Implementation would require approved supporting standards and procedures, assigned control owners, resources, staff communication, technical and operational changes, evidence collection, and ongoing monitoring.

The next deliverable, **D03 – Supporting Policy and Standards Catalogue**, will identify the supporting documents needed to translate these requirements into operational controls.
