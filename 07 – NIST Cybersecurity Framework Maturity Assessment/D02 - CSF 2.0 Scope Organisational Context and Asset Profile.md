# D02 – CSF 2.0 Scope, Organisational Context and Asset Profile

**Document ID:** GRC-P07-D02  
**Project:** NIST Cybersecurity Framework Maturity Assessment  
**Organisation:** MeridianPay Financial Services Ltd.  
**Version:** 1.0  
**Status:** Draft – Portfolio Simulation

## 1. Purpose

Establish the organisational context and assessment boundary for the CSF 2.0 Profile. The context informs which cybersecurity outcomes should be prioritised. It is not a verified inventory of the organisation's live assets.

## 2. Organisational profile

| Attribute | Scenario assumption |
|---|---|
| Sector | Financial technology / fintech |
| Headquarters | Lagos, Nigeria |
| Employees | Approximately 450 |
| Customers | Approximately 1.2 million |
| IT personnel | Approximately 38 |
| Security personnel | Approximately 5 |
| Operating model | Digital financial services with third-party dependencies |
| Service availability | High availability expected for core payment services |

## 3. Critical business services

| Service ID | Service | Business importance | Security and resilience considerations |
|---|---|---|---|
| CBS-01 | Customer onboarding and identity verification | High | Identity confidentiality, integrity and fraud prevention |
| CBS-02 | Digital wallets and account services | Critical | Availability, account integrity and access protection |
| CBS-03 | Payments and transfers | Critical | Transaction integrity, availability and fraud detection |
| CBS-04 | Merchant processing and payment APIs | Critical | API security, partner dependencies and service continuity |
| CBS-05 | Customer support and complaints | High | Data confidentiality and service responsiveness |
| CBS-06 | Workforce and corporate IT | High | Identity, endpoint security and business operations |

## 4. Assumed technology and information assets

| Asset group | Illustrative assets | CSF relevance |
|---|---|---|
| Cloud infrastructure | AWS EC2, RDS, S3, IAM, VPC | Asset inventory, configuration, access, resilience |
| Identity infrastructure | Active Directory, cloud identity, privileged accounts | Identity management, authentication, access control |
| Endpoints | Employee laptops, mobile devices, servers | Endpoint protection, patching, monitoring |
| Applications and APIs | Web/mobile apps, payment APIs, onboarding platform | Secure development, vulnerability management, application security |
| Data stores | Customer, transaction, employee and supplier records | Data security, classification, backup, retention |
| Security platforms | SIEM, endpoint monitoring, vulnerability tools | Detection, analysis, incident response |
| Business platforms | CRM, HR/payroll, collaboration and ticketing | SaaS governance, access and supplier risk |
| Third parties | Cloud, payment, identity, messaging and support providers | Supply-chain risk and service continuity |

## 5. Stakeholders and dependencies

- Customers and merchants depend on availability, confidentiality and integrity of digital services.
- Banks, payment partners and identity providers contribute to service delivery.
- Cloud and SaaS providers support hosting, data storage and business processes.
- Employees and contractors access systems according to assigned responsibilities.
- Regulators and other competent authorities may impose applicable obligations based on the organisation's actual licence and activities.
- Board and executive management establish risk appetite, oversight and resource priorities.

## 6. Risk drivers

| Risk driver | Potential business impact |
|---|---|
| Cloud misconfiguration or compromise | Data exposure, service interruption and unauthorised access |
| Credential theft and privilege abuse | Account takeover, lateral movement and data compromise |
| Payment API abuse | Fraud, transaction manipulation and service disruption |
| Ransomware or destructive malware | Operational interruption and data unavailability |
| Third-party compromise or outage | Loss of critical service availability or data confidentiality |
| Inadequate monitoring | Delayed detection and increased incident impact |
| Weak recovery capability | Prolonged outage and failure to restore critical services |
| Unclear governance and accountability | Unmanaged risk, inconsistent controls and poor decisions |

These are plausible scenarios for prioritisation, not confirmed threats or incidents.

## 7. CSF assessment boundary

The proposed boundary includes governance and risk management activities supporting the six Functions and the technology environments used to deliver the listed critical services. Third-party dependencies are included where they affect the confidentiality, integrity or availability of services or information.

The final boundary must be validated with business owners, IT, Security, Legal, Risk and Procurement.

## 8. Proposed profile design principles

- Prioritise outcomes affecting critical payment services and customer information.
- Include third-party and cloud dependencies.
- Consider privacy, operational resilience, fraud and regulatory requirements.
- Separate Current Profile evidence from desired Target Profile outcomes.
- Select outcomes based on risk and business priorities rather than attempting to claim uniform maturity across every outcome.
- Revisit scope after material business, technology or threat changes.

## 9. Validation checklist

- [ ] Confirm legal entities, services and regulatory obligations.
- [ ] Validate critical service owners and impact tolerances.
- [ ] Reconcile cloud, on-premises, endpoint and application inventories.
- [ ] Identify critical data stores and information flows.
- [ ] Confirm third-party and sub-processor dependencies.
- [ ] Validate recovery dependencies and service restoration priorities.
- [ ] Obtain management approval for the assessment boundary.

## 10. Limitations

The organisation profile, headcount, customer count, service catalogue and asset groups are illustrative. No CMDB, cloud inventory, architecture diagram, business impact analysis or supplier inventory has been inspected. This document is a proposed assessment boundary, not a verified asset register.
