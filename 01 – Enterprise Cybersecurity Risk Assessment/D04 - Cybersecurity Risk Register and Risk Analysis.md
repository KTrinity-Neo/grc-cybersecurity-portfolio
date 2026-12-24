# D04 – Cybersecurity Risk Register and Risk Analysis

**Organisation:** MeridianPay Financial Services Ltd. (fictional case study)  
**Project:** Enterprise Cybersecurity Risk Assessment  
**Document owner:** GRC Analyst / Assessment Lead  
**Version:** 1.0  
**Status:** Draft – scenario-based assessment  
**Classification:** Confidential – Internal Use (simulated)  
**Prepared:** 24 December 2026

> **Simulation notice:** MeridianPay is fictional. The risks and scores in this document are illustrative assessment hypotheses, not verified findings or measured exposure from a real organisation. Likelihood and impact ratings are preliminary and based on the scenario assumptions in D01–D03. No control effectiveness or residual-risk reduction is claimed without evidence.

---

## 1. Purpose

This risk register consolidates the asset inventory from D02 and threat scenarios from D03 into a structured record of cybersecurity risks. It assigns preliminary inherent risk scores, proposes treatment actions, and identifies accountable risk-owner roles.

The register is intended to support management prioritisation and subsequent risk treatment planning.

## 2. Assessment methodology

### 2.1 Risk statement format

Each risk is written using a cause–event–impact structure:

> Because of [vulnerability or condition], [threat event] could occur, resulting in [business consequence].

### 2.2 Inherent risk

Inherent risk is the level of risk before considering the effect of controls.

For this simulation:

**Inherent Risk Score = Likelihood × Impact**

Likelihood and impact are each rated from 1 to 5, producing a score between 1 and 25.

### 2.3 Risk scoring scales

#### Likelihood

| Score | Rating | Description |
|---:|---|---|
| 1 | Rare | Highly unlikely within the assessment period |
| 2 | Unlikely | Could occur, but is not expected |
| 3 | Possible | Could reasonably occur |
| 4 | Likely | Expected to occur in some circumstances |
| 5 | Almost Certain | Expected to occur frequently or imminently |

#### Impact

| Score | Rating | Description |
|---:|---|---|
| 1 | Insignificant | Minimal operational impact |
| 2 | Minor | Limited disruption or loss |
| 3 | Moderate | Noticeable business impact |
| 4 | Major | Significant financial, operational, customer, or compliance impact |
| 5 | Severe | Critical disruption, major financial loss, or serious customer and regulatory consequences |

#### Risk rating bands

| Score | Rating | General response |
|---:|---|---|
| 1–4 | Low | Manage through routine controls |
| 5–9 | Moderate | Monitor and manage appropriately |
| 10–16 | High | Prioritised treatment and management oversight |
| 17–25 | Critical | Urgent attention and senior management oversight |

These are project-specific thresholds defined in D01. They are not universal ISO or NIST scoring thresholds.

### 2.4 Residual risk

Residual risk is the risk remaining after relevant controls have been implemented and their effectiveness assessed.

**Residual risk is not scored in this initial version.** The scenario does not provide verified control evidence. Assigning a lower residual score now would create an unsupported impression that controls are operating effectively.

Residual scores will be added after control design, implementation, and operating evidence are reviewed.

## 3. Risk register

The following 12 risks have been selected from the D03 catalogue for structured analysis.

| Risk ID | Related threat | Risk statement | Key assets | Likelihood | Impact | Inherent score | Rating |
|---|---|---|---|---:|---:|---:|---|
| RSK-001 | TV-001 | Excessive cloud privileges or weak privileged-access safeguards could allow a compromised administrator identity to gain unauthorised access to production resources, causing data exposure or service disruption. | AST-008, AST-011, AST-005 | 4 | 5 | 20 | Critical |
| RSK-002 | TV-002 | Weak database access restrictions or compromised credentials could permit unauthorised access to customer and transaction records, resulting in privacy harm and regulatory exposure. | AST-005, AST-006 | 3 | 5 | 15 | High |
| RSK-003 | TV-003 | Inadequate endpoint protection, patching, or network segmentation could allow ransomware to disrupt corporate systems and interrupt business operations. | AST-013, AST-014, AST-015, AST-023 | 4 | 4 | 16 | High |
| RSK-004 | TV-004 | Incorrect cloud storage permissions could expose sensitive customer or business documents to unauthorised parties, causing data disclosure and reputational damage. | AST-010, AST-006 | 3 | 5 | 15 | High |
| RSK-005 | TV-005, TV-017 | Weak API authentication or authorisation controls could allow an attacker to abuse payment interfaces, resulting in fraudulent transactions or disruption of payment services. | AST-001, AST-003, AST-004 | 3 | 5 | 15 | High |
| RSK-006 | TV-006 | Excessive user privileges or inadequate segregation of duties could allow unauthorised modification of transaction or settlement records, causing financial loss and reconciliation errors. | AST-005, AST-007, AST-024, AST-025 | 3 | 5 | 15 | High |
| RSK-007 | TV-007 | Insufficient third-party security oversight could allow a supplier compromise or service failure to affect integrated payment operations, causing disruption or information exposure. | AST-020, AST-003, AST-004, AST-005 | 3 | 5 | 15 | High |
| RSK-008 | TV-008 | Incomplete security logging or inadequate alert monitoring could delay detection and containment of an attack, increasing operational and data-loss impact. | AST-017, AST-008, AST-013 | 4 | 4 | 16 | High |
| RSK-009 | TV-009 | Incomplete vulnerability management or delayed remediation could leave exploitable weaknesses in systems, allowing unauthorised access or service compromise. | AST-009, AST-013, AST-014, AST-015 | 4 | 4 | 16 | High |
| RSK-010 | TV-014 | Delayed removal or adjustment of employee access after termination or role changes could leave unauthorised access paths, resulting in data misuse or system compromise. | AST-013, AST-024, AST-011 | 3 | 4 | 12 | High |
| RSK-011 | TV-011 | Untested or inadequate backup and recovery arrangements could prevent timely restoration of critical systems and data after a disruptive event, resulting in prolonged service interruption or data loss. | AST-019, AST-005, AST-008, AST-009 | 3 | 5 | 15 | High |
| RSK-012 | TV-012, TV-015, TV-018 | Insufficient resilience or continuity arrangements could leave critical digital services dependent on unavailable infrastructure, utilities, or external providers, interrupting customer services. | AST-001, AST-002, AST-003, AST-020, AST-021, AST-025 | 3 | 5 | 15 | High |

**Scoring note:** These scores are preliminary scenario-based judgements. In a live assessment, ratings should be supported by incident history, threat intelligence, exposure, control evidence, business impact analysis, and interviews with accountable owners. A score is not proof that a vulnerability exists.

## 4. Risk priority analysis

The preliminary scores indicate that RSK-001 is Critical under the project's scoring model. The other selected risks are High.

### Highest-priority risk

**RSK-001 – Privileged cloud account compromise**

This risk receives a preliminary likelihood of 4 and impact of 5.

Reasoning:
- Cloud administrative access may provide broad control over production resources.
- A compromised privileged identity could affect several interconnected services.
- Potential consequences include unauthorised data access, resource manipulation, and service disruption.

The likelihood rating is an assumption for prioritisation, not a claim that MeridianPay has weak MFA or that an account has been compromised. Evidence is required to validate the exposure.

### Other priority areas

- **Customer data protection:** RSK-002 and RSK-004.
- **Payment integrity and application security:** RSK-005 and RSK-006.
- **Third-party dependencies:** RSK-007 and RSK-012.
- **Detection and response:** RSK-008.
- **System hygiene and resilience:** RSK-003, RSK-009, and RSK-011.
- **Identity lifecycle management:** RSK-010.

## 5. Risk treatment plan

The following are proposed treatments. They are recommendations, not evidence that the controls have already been implemented.

| Risk ID | Proposed treatment | Recommended actions | Proposed accountable owner |
|---|---|---|---|
| RSK-001 | Mitigate | Enforce MFA for privileged identities; apply least privilege; review IAM policies; restrict and monitor administrative sessions; remove unused credentials; alert on sensitive actions. | Cloud Security / IAM Lead |
| RSK-002 | Mitigate | Restrict database access; use managed secrets; enforce strong authentication; encrypt sensitive data; review database permissions and access logs. | Head of Data / Database Services |
| RSK-003 | Mitigate | Deploy and monitor endpoint protection; maintain patch compliance; restrict local administrator rights; segment critical systems; test incident containment procedures. | IT Operations Manager |
| RSK-004 | Mitigate | Review object-storage permissions; block unintended public access; apply least privilege; encrypt sensitive objects; monitor access and configuration changes. | Cloud Operations Manager |
| RSK-005 | Mitigate | Implement strong API authentication and authorisation; validate object-level access; apply rate limits; protect secrets; conduct authorised API security testing. | Head of Engineering |
| RSK-006 | Mitigate | Apply role-based access; separate transaction initiation and approval; log sensitive changes; perform independent reconciliation and access reviews. | Head of Finance / Payments |
| RSK-007 | Mitigate / Share | Perform supplier due diligence; define security and incident-notification obligations; assess assurance evidence; monitor service performance; establish contingency arrangements. | Vendor Manager / Head of Payments |
| RSK-008 | Mitigate | Define required log sources; centralise security logs; protect log integrity; tune alerts; assign monitoring responsibilities; test incident escalation. | Security Operations Lead |
| RSK-009 | Mitigate | Maintain an accurate asset inventory; perform authenticated vulnerability scans where authorised; prioritise remediation; track exceptions and overdue findings. | IT Operations Manager |
| RSK-010 | Mitigate | Formalise joiner-mover-leaver processes; integrate HR notifications with access administration; promptly disable leaver accounts; review privileged access. | IT Operations Manager |
| RSK-011 | Mitigate | Define recovery objectives; protect backups from alteration; maintain separate or isolated backup copies; conduct restoration tests; document recovery responsibilities. | IT Operations Manager |
| RSK-012 | Mitigate / Share | Perform business impact analysis; identify single points of failure; establish alternate service arrangements; review supplier continuity plans; test recovery exercises. | Business Continuity Lead / Service Owners |

## 6. Proposed risk response principles

The organisation should use one of four recognised risk treatment approaches:

| Treatment | Meaning | Example |
|---|---|---|
| Mitigate | Reduce likelihood or impact through controls | Enforce MFA and least privilege |
| Avoid | Stop the activity creating the risk | Retire an unnecessarily exposed service |
| Transfer / Share | Allocate or share some financial or operational consequences | Contractual allocation or appropriate insurance |
| Accept | Formally acknowledge and retain the risk | Management accepts a documented low-level risk |

Risk acceptance must be approved by an authorised risk owner in accordance with the organisation's risk appetite and delegation of authority. It should not be assumed by the analyst.

## 7. Proposed remediation tracking

The following target periods are planning proposals for this simulation. They are not confirmed commitments or completed remediation dates.

| Priority | Risk IDs | Proposed target period | Management attention |
|---|---|---|---|
| Critical | RSK-001 | Immediate containment review; treatment plan within 30 days | Senior management and cloud leadership |
| High | RSK-002, RSK-003, RSK-004, RSK-005, RSK-006, RSK-007, RSK-008, RSK-009, RSK-010, RSK-011, RSK-012 | Treatment plans within 30 days; implementation milestones set by owners | Relevant risk owners and management |

Actual deadlines should be set after confirming current exposure, business priorities, available resources, regulatory obligations, and risk appetite.

## 8. Risk ownership and governance

A risk owner is accountable for ensuring that a risk is assessed, treated, monitored, and reported. The risk owner may delegate implementation tasks but retains accountability for the risk decision.

Recommended governance responsibilities:

- **Executive management:** Approves risk appetite and oversees critical exposures.
- **Risk owners:** Decide on and remain accountable for treatment or acceptance.
- **IT and security teams:** Implement and operate technical controls.
- **GRC function:** Coordinates assessment, maintains the register, challenges assumptions, and reports risk status.
- **Internal audit:** Provides independent assurance where applicable; it should not own the controls it audits.

## 9. Evidence required before residual scoring

The following evidence is needed before determining whether controls reduce inherent risk:

| Evidence ID | Required evidence | Risks supported |
|---|---|---|
| EVD-021 | Privileged-access, MFA, and IAM policy evidence | RSK-001, RSK-010 |
| EVD-022 | Database access, encryption, and audit configuration | RSK-002, RSK-006 |
| EVD-023 | Cloud storage access and public exposure configuration | RSK-004 |
| EVD-024 | API security test results and authentication design | RSK-005 |
| EVD-025 | Endpoint protection, patch, and segmentation evidence | RSK-003, RSK-009 |
| EVD-026 | Supplier due diligence, contracts, and assurance reports | RSK-007, RSK-012 |
| EVD-027 | SIEM coverage, alert testing, and incident records | RSK-008 |
| EVD-028 | Backup restoration test reports and recovery plans | RSK-011, RSK-012 |
| EVD-029 | Employee access lifecycle and periodic access review records | RSK-010 |
| EVD-030 | Business impact analysis, RTO/RPO, and continuity test results | RSK-011, RSK-012 |

**Evidence status:** Not supplied or independently inspected in this simulation. Residual risk remains undetermined.

## 10. Risk register maintenance

The risk register should be reviewed:
- When a material system, supplier, or business process changes.
- Following a significant incident or newly identified threat.
- When control testing identifies a weakness.
- When remediation actions are completed or become overdue.
- At the organisation's scheduled risk review interval.

Every update should record the date, author, rationale, evidence, approval where required, and document version.

## 11. Key GRC conclusions

1. The initial assessment identifies one Critical and eleven High inherent-risk scenarios under the project's proposed scoring model.
2. Privileged cloud access, customer data, payment integrity, third-party dependencies, monitoring, and recovery are important areas for further assessment.
3. These scores are preliminary and must be validated with evidence and business stakeholders.
4. No residual risk reduction has been claimed because control effectiveness has not been established.
5. Management must determine treatment priorities, approve risk responses, assign resources, and formally accept any retained risk.

## 12. Document control

| Field | Value |
|---|---|
| Document ID | MP-GRC-RA-D04 |
| Version | 1.0 |
| Status | Draft – scenario-based assessment |
| Owner | GRC Analyst / Assessment Lead |
| Related documents | D01 – Project Charter; D02 – Enterprise Asset Inventory; D03 – Threat and Vulnerability Catalogue |
| Next deliverable | D05 – Risk Treatment Plan and Remediation Tracker |

## 13. References

- [NIST SP 800-30 Rev. 1 – Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [ISO/IEC 27005:2022 – Guidance on Managing Information Security Risks](https://www.iso.org/standard/80585.html)
- [ISO/IEC 27001 – Information Security Management Systems](https://www.iso.org/standard/27001)
