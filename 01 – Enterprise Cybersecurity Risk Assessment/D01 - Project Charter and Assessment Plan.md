# D01 – Project Charter and Assessment Plan

**Organisation:** MeridianPay Financial Services Ltd. (fictional case study)  
**Document:** Project Charter and Assessment Plan  
**Document ID:** GRC-P01-D01  
**Version:** 1.0 | **Status:** Draft – Portfolio Simulation  
**Classification:** Confidential – Internal Use (simulated)  
**Prepared by:** GRC Analyst / Independent Assessment Team  
**Proposed duration:** 15 business days

> **Portfolio disclaimer:** MeridianPay is fictional. All company details and security concerns are scenario assumptions, not claims about a real organisation. No real environment has been accessed, tested, or audited. Later assessment findings must be supported by identified evidence or clearly labelled assumptions.

## 1. Project Charter

### 1.1 Purpose

This engagement will assess MeridianPay's assumed cybersecurity risk exposure, identify weaknesses across its technology and business environment, evaluate relevant security controls, and recommend proportionate risk treatment actions. The output will provide management with a structured view of cybersecurity risks and priorities for improving information security governance and operational resilience.

### 1.2 Business context

MeridianPay is a fictional Nigerian fintech headquartered in Lagos. It provides digital payments, money transfers, merchant payment processing, customer onboarding, digital wallets, and business payment integrations.

For this simulation, the organisation is assumed to have approximately 450 employees, 1.2 million customers, 38 IT personnel, five security personnel, and 15 third-party providers. It operates 24/7 and relies on AWS-hosted services, on-premises infrastructure, employee endpoints, customer-facing applications, and external integrations.

Management has raised concerns involving access governance, cloud configuration, vulnerability management, third-party security, incident response, and protection of customer information. These concerns form the basis for this risk assessment; they are not independently verified findings.

### 1.3 Objectives

1. Identify and classify critical business assets, information, systems, services, and dependencies.
2. Identify relevant threat events, vulnerabilities, control weaknesses, and plausible risk scenarios.
3. Evaluate the design and, where evidence permits, operating effectiveness of existing controls.
4. Estimate inherent and residual risk using consistent criteria.
5. Develop a prioritised enterprise cybersecurity risk register.
6. Recommend risk treatments, accountable owners, target dates, and completion evidence.
7. Identify governance, compliance, and third-party risk considerations requiring management attention.
8. Present actionable findings and recommendations to executive management.

## 2. Assessment Scope

### 2.1 In scope

| Domain | Assessment focus |
|---|---|
| AWS cloud | Account governance, IAM, EC2, RDS, S3, VPC, security groups, logging, backups |
| Identity and access | Joiner-mover-leaver process, privileged access, MFA, shared accounts, access reviews |
| Corporate infrastructure | Windows servers, Active Directory, file services, networks, endpoints |
| Business applications | Mobile app, customer portal, merchant platform, financial systems, CRM, APIs |
| Data protection | Customer and transaction data classification, access, retention, backup, handling |
| Vulnerability management | Asset coverage, scanning, prioritisation, patching, remediation tracking |
| Security monitoring | Logging coverage, alert review, detection, escalation |
| Incident response and recovery | Response plans, roles, escalation, evidence handling, backups, exercises |
| Third-party risk | Vendor due diligence, contractual security, supplier access, monitoring, exit |
| Governance and compliance | Policies, risk ownership, oversight, regulatory applicability |
| Physical security | Limited review of physical access supporting in-scope systems and information |

### 2.2 Out of scope

Unless separately authorised, the engagement excludes live penetration testing or exploitation, social engineering, phishing simulations, production configuration changes, source-code review, forensic examination of actual devices, legal opinions, formal compliance certification, ISO certification audits, and full physical security audits.

Any technical validation beyond document review and controlled evidence inspection requires separate written authorisation and rules of engagement.

## 3. Assessment Methodology

The approach is informed by:

- **ISO/IEC 27005:2022** – information security risk management guidance.
- **NIST SP 800-30 Rev. 1** – guidance for preparing, conducting, and maintaining risk assessments.
- **NIST Cybersecurity Framework 2.0** – outcomes across Govern, Identify, Protect, Detect, Respond, and Recover.
- **ISO/IEC 27001** – reference for information security management and control governance; this is not a certification audit.

These frameworks are references, not a claim that MeridianPay is compliant or certified.

### 3.1 Assessment stages

| Stage | Activities | Output |
|---|---|---|
| 1. Planning | Confirm objectives, scope, stakeholders, assumptions, evidence needs | Project charter and plan |
| 2. Asset identification | Identify information, systems, services, people, facilities, suppliers | Asset inventory |
| 3. Threat identification | Identify threat events, vulnerabilities, dependencies, scenarios | Threat and vulnerability catalogue |
| 4. Control assessment | Review policies, procedures, technical controls, available evidence | Control assessment |
| 5. Risk analysis | Estimate likelihood and impact; determine inherent and residual risk | Risk register |
| 6. Risk evaluation | Compare scores with criteria and prioritise | Prioritised risk register |
| 7. Risk treatment | Select actions, owners, target dates, success measures | Risk treatment plan |
| 8. Reporting | Validate factual accuracy, disclose limitations, present results | Executive report |

### 3.2 Evidence approach

Evidence may include asset inventories, architecture diagrams, access procedures, AWS configuration exports, IAM policy examples, vulnerability and patch records, security policies, incident records, vendor inventories and contracts, backup records, and simulated interview notes.

Assessment statements will be labelled as follows:

- **Scenario observation:** Information stated in the fictional case.
- **Assumption:** A condition adopted because evidence is unavailable.
- **Evidence reviewed:** A document, configuration extract, or record examined.
- **Assessment finding:** A conclusion supported by identified evidence and analysis.
- **Recommendation:** A proposed action to reduce risk or improve controls.

Where evidence is unavailable, record an evidence gap; do not assume a control is absent or effective. Distinguish control design from operating effectiveness.

## 4. Risk Assessment Criteria

### 4.1 Risk statement

Use a cause–event–impact structure:

**Because of [threat or condition] and [vulnerability or control weakness], [risk event] may occur, resulting in [business impact].**

### 4.2 Likelihood

| Score | Rating | Guidance |
|---:|---|---|
| 1 | Rare | Exceptional circumstances; no known indication in the scenario |
| 2 | Unlikely | Could occur, but is not expected under normal conditions |
| 3 | Possible | Credible event under plausible conditions |
| 4 | Likely | Expected in many circumstances or supported by strong indicators |
| 5 | Almost Certain | Expected frequently or already recurring |

Likelihood estimates must be supported by scenario context and evidence; they are not measured incident probabilities.

### 4.3 Impact

Consider financial loss, customer harm, operational disruption, confidentiality, integrity, availability, legal or regulatory consequences, and reputation.

| Score | Rating | Guidance |
|---:|---|---|
| 1 | Insignificant | Minimal, localised impact; readily corrected |
| 2 | Minor | Limited impact manageable by routine teams |
| 3 | Moderate | Noticeable service, financial, or customer impact requiring management attention |
| 4 | Major | Significant disruption, material exposure, or serious compliance/reputational consequences |
| 5 | Severe | Critical service interruption, extensive sensitive-data compromise, or potentially existential impact |

Record the rationale for the selected impact score.

### 4.4 Risk score and bands

**Risk score = Likelihood × Impact** (range: 1–25).

| Score | Level | Expected response |
|---:|---|---|
| 1–4 | Low | Routine controls and periodic review |
| 5–9 | Moderate | Assign an owner and track proportionate treatment |
| 10–16 | High | Prioritised treatment and management oversight |
| 17–25 | Critical | Prompt escalation and documented executive decision |

These are project-specific thresholds for this portfolio simulation, not universal ISO or NIST bands.

### 4.5 Inherent, residual, and target risk

- **Inherent risk:** Estimated risk before credit for existing controls.
- **Residual risk:** Risk remaining after considering relevant, evidenced controls.
- **Target risk:** Expected risk after planned treatment has been implemented and validated.

Do not reduce a score simply because a control is mentioned. Consider relevance, implementation, and evidence. Mark residual ratings provisional where evidence is insufficient.

### 4.6 Treatment options

1. **Mitigate:** Implement or improve controls to reduce likelihood and/or impact.
2. **Avoid:** Stop or change the activity creating the risk.
3. **Transfer / Share:** Share aspects through insurance, contracts, or service arrangements; accountability may still remain with MeridianPay.
4. **Accept:** Retain risk through an explicit decision by an authorised owner, within approved risk appetite and tolerance.

Risk acceptance must be documented and approved at the appropriate authority level.

## 5. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Board / Executive Management | Oversight, risk appetite, material risk acceptance |
| CISO | Sponsor assessment and review cybersecurity recommendations |
| GRC Analyst / Assessment Lead | Plan assessment, document evidence, analyse risks, prepare reports |
| IT Operations Manager | Provide infrastructure evidence and coordinate control owners |
| Cloud / Infrastructure Administrator | Provide relevant configuration evidence |
| Application / Product Owner | Explain application architecture and business dependencies |
| Data Protection / Privacy Lead | Provide information on personal-data processing and privacy obligations |
| Procurement / Vendor Manager | Provide supplier inventory, contracts, and assurance records |
| Business Risk Owners | Validate impact and own treatment decisions |
| Internal Audit / Compliance | Provide relevant assurance information where available |

These are simulated role assignments. No individual is represented as having approved this document.

## 6. Proposed Timeline

The plan is 15 business days, subject to stakeholder availability and timely evidence access.

| Period | Activity |
|---|---|
| Days 1–2 | Initiation, scope confirmation, stakeholder mapping, evidence request |
| Days 3–4 | Asset identification and dependency mapping |
| Days 5–7 | Threat, vulnerability, and control identification |
| Days 8–10 | Risk analysis, scoring, draft risk register |
| Days 11–12 | Risk evaluation and treatment planning |
| Days 13–14 | Management review and validation |
| Day 15 | Final report and close-out presentation |

Evidence delays, stakeholder availability, and scope changes may affect this schedule.

## 7. Deliverables

| ID | Deliverable | Description |
|---|---|---|
| D01 | Project Charter and Assessment Plan | Objectives, scope, methodology, roles, schedule, criteria |
| D02 | Enterprise Asset Inventory | Critical assets, systems, services, owners, dependencies |
| D03 | Threat and Vulnerability Catalogue | Threat events, vulnerabilities, plausible scenarios |
| D04 | Cybersecurity Risk Register and Risk Analysis | Risk statements, causes, impacts, related assets and threats, preliminary ratings, and owners |
| D05 | Risk Treatment Plan and Remediation Tracker | Treatment decisions, proposed actions, owners, target periods, completion criteria, and tracking |
| D06 | Security Control Assessment and Evidence Matrix | Control objectives, evidence requirements, assessment procedures, and assessment status |
| D07 | Assessment Findings and Management Report | Assessment scope, preliminary risk results, evidence gaps, limitations, and management priorities |
| D08 | Assessment Closure and Continuous Monitoring Plan | Closure criteria, risk handover, monitoring measures, escalation, and governance |

## 8. Assumptions, Constraints, and Dependencies

### Assumptions
- MeridianPay and its operational details are fictional.
- Employee, customer, vendor, and infrastructure figures are scenario assumptions.
- Security concerns are hypothetical observations, not independently verified findings.
- Owners are represented by roles unless evidence later supplies names.
- Risk appetite and formal acceptance thresholds have not been supplied and must be confirmed by management in a real engagement.

### Constraints
- No real MeridianPay environment is accessible.
- No live technical testing or exploitation is performed.
- Assessment accuracy depends on the completeness of simulated evidence.
- Legal and regulatory applicability must be validated against the organisation's actual licence, services, contracts, and processing activities.

### Dependencies
- Asset and architecture information.
- Relevant policies, procedures, and control evidence.
- Participation from IT, security, business, privacy, and vendor-management stakeholders.
- Management review of risk ratings and treatment priorities.

## 9. Reporting, Review, and Approval

The Assessment Lead will retain evidence references, assumptions, analysis decisions, and limitations. Draft findings should be reviewed with relevant control owners for factual accuracy.

Management—not the assessment team—decides whether to accept, mitigate, avoid, or share business risks. The final report will distinguish evidence, scenario observations, assumptions, and recommendations, and disclose unresolved disagreements or evidence limitations.

### Approval record

| Approval role | Name | Decision | Date |
|---|---|---|---|
| Executive Sponsor | Not assigned – simulation | Pending | Pending |
| CISO | Not assigned – simulation | Pending | Pending |
| Assessment Lead | Portfolio author | Draft prepared | 24 December 2026 |

This is a simulated document-control record, not evidence of real organisational approval.

## 10. References

1. [NIST SP 800-30 Rev. 1 – Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
2. [NIST Cybersecurity Framework (CSF) 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20)
3. [ISO/IEC 27005:2022 – Guidance on managing information security risks](https://www.iso.org/standard/80585.html)
4. [ISO/IEC 27001 – Information security management systems](https://www.iso.org/standard/27001)

## 11. Next Step

**D02 – Enterprise Asset Inventory:** identify and classify MeridianPay's critical information assets, supporting systems, business owners, data types, dependencies, and confidentiality, integrity, and availability requirements. This inventory will form the foundation for threat analysis and the risk register.
