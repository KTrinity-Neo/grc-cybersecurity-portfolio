# D07 – Incident Communications, Testing and Exercise Plan

**Document ID:** GRC-P05-D07  
**Version:** 1.0 | **Status:** Draft – Portfolio Simulation  
**Plan owner:** Proposed Security and Business Continuity Leads

## 1. Purpose
Define communication controls and an exercise programme to evaluate incident response, business continuity, and disaster recovery arrangements.

## 2. Communication principles
Messages must be accurate, timely, consistent, confidential, accessible, and approved. Clearly distinguish confirmed facts, assumptions, and unknowns. Record author, reviewer, approver, audience, channel, and issue time. Legal/Privacy should assess notification obligations before external or regulatory communications.

## 3. Communication matrix
| Audience | Typical information | Owner / approval |
|---|---|---|
| Response team | Technical facts, actions, indicators, decisions | Incident Commander |
| Executives | Business impact, risk, decisions, recovery outlook | Incident Commander / Executive Crisis Lead |
| Employees | High-level event information and required actions | HR / Communications |
| Customers/merchants | Service impact, protective steps, support route, verified updates | Communications, service owner, Legal |
| Suppliers | Dependency impact, containment, recovery coordination | Vendor Manager / service owner |
| Regulators/authorities | Required notifications and verified facts | Legal/Privacy and authorised management |
| Media/public | Approved holding statement and verified updates | Authorised spokesperson |

## 4. Message control
Maintain approved templates for initial acknowledgement, staff notice, customer notice, supplier escalation, executive situation report, and service restoration update. Use placeholders for verified facts, affected services, actions, support contacts, and next update. Do not include secrets, exploitable technical details, unverified attribution, or unnecessary personal data.

## 5. Proposed exercise programme
| Exercise | Proposed frequency | Participants | Objective |
|---|---|---|---|
| Incident response tabletop | At least annually | Security, IT, Legal/Privacy, service owners, Communications | Roles, escalation, decisions, evidence |
| Phishing/credential simulation | Periodic, risk-based | Security, IT, HR, business teams | Reporting, triage, account containment |
| Ransomware tabletop | Annually or after material change | Response team, IT, business, Legal, executives | Containment, continuity, backup decisions |
| BIA/contact review | At least annually | Service owners, HR, continuity coordinator | Validate impacts, dependencies, contacts |
| Backup restoration test | Risk-based approved schedule | IT/Cloud, data owners, Security | Demonstrate restoration and recovery objectives |
| Critical-service DR exercise | At least annually where feasible | IT, Engineering, business owners, suppliers | End-to-end recovery |
| Supplier continuity review | Risk-based, critical suppliers first | Vendor Manager, service owners | Supplier plans, contacts, recovery commitments |

Final cadence must reflect risk, regulation, cost, architecture, and service criticality.

## 6. Suggested tabletop scenario
A compromised privileged account may have accessed cloud-hosted customer and transaction data while a critical payment service becomes unstable. Injects: unusual privileged sign-in; unexpected cloud configuration changes; customer reports of failed transactions; supplier disruption notice; potential personal data access; uncertainty about backup integrity.

Participants should demonstrate incident declaration, severity assignment, authority/escalation, evidence preservation, containment, BIA-based continuity, supplier coordination, Legal/Privacy notification assessment, recovery validation, customer communications, and decision logging.

## 7. Evaluation criteria
Measure time to recognise/declare; availability of role holders/deputies; quality of severity and escalation; completeness of situation/decision logs; identification of services/dependencies; realism of RTO/RPO; backup restoration and data validation; communication approval; and corrective action ownership. Completion of an exercise alone does not prove capability.

## 8. After-action report
Record scope, objectives, date, participants, scenario, observations, response timelines, decisions, gaps, corrective actions, owners, due dates, priorities, and retest requirements. Management should review unresolved issues and formally accept any residual risks within its authority.

## 9. Training and maintenance
Provide role-based training for responders, executives, service owners, customer-facing teams, and general personnel. Review the programme after incidents, exercises, service changes, and at least annually. Store detailed exercise evidence securely; do not publish sensitive contact lists or operational weaknesses.
