# D02 – ISMS Context, Scope and Interested Parties

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** ISO 27001 Gap Assessment  
**Document ID:** GRC-P03-D02  
**Version:** 1.0  
**Status:** Draft – Portfolio Assessment Simulation  
**Prepared:** 24 December 2026

## 1. Purpose

This document proposes the organisational context, ISMS boundaries, interested parties, relevant requirements, and dependencies needed to support an ISO/IEC 27001:2022 assessment.

The information below is a scenario baseline for assessment planning. It is not a verified description of a real organisation.

## 2. Organisation profile

| Attribute | Scenario description |
|---|---|
| Organisation | MeridianPay Financial Services Ltd. |
| Sector | Financial technology / digital payment services |
| Location | Lagos, Nigeria |
| Employees | Approximately 450 |
| Customers | Approximately 1.2 million |
| IT personnel | Approximately 38 |
| Security personnel | Approximately 5 |
| Third-party vendors | Approximately 15 |
| Service availability | Digital services assumed to operate 24/7 |

### Core business services

- Digital payments and fund transfers.
- Merchant payment processing.
- Customer onboarding and identity verification.
- Digital wallets.
- Business payment APIs.
- Customer support and transaction operations.

## 3. Internal context

Potential internal issues relevant to the ISMS include:
- Reliance on cloud infrastructure and connected third-party services.
- Distributed responsibilities across IT, security, engineering, operations, and business teams.
- Privileged access to production systems and sensitive customer information.
- Software development and frequent application changes.
- Operational need for availability and transaction integrity.
- Workforce awareness, remote access, and personnel lifecycle controls.
- Need for consistent security governance, risk ownership, and documented procedures.

These are scenario considerations requiring confirmation during a real assessment.

## 4. External context

Potential external issues include:
- Cyber threats targeting financial and payment services.
- Legal, regulatory, and contractual obligations applicable to the organisation's actual activities.
- Dependence on cloud providers, payment partners, identity services, telecommunications, and outsourced support.
- Customer and merchant expectations for confidentiality, integrity, availability, and service continuity.
- Changes in technology, threat intelligence, and supplier security posture.
- Physical, environmental, and infrastructure disruptions.
- Climate-related issues where relevant to facilities, energy, connectivity, suppliers, or business continuity.

## 5. Climate-change relevance review

ISO/IEC 27001:2022/Amd 1:2024 adds an explicit requirement under Clause 4.1 to determine whether climate change is a relevant issue. Clause 4.2 also notes that relevant interested parties may have climate-related requirements.

**Preliminary scenario assessment:** Climate change relevance is **Not Assessed**. A real assessment should consider whether extreme weather, flooding, heat, power disruption, telecommunications disruption, data-centre location, supplier continuity, or stakeholder requirements could affect the ISMS and information security outcomes.

No conclusion that climate change is or is not relevant is made in this portfolio exercise.

## 6. Interested parties and requirements

| Interested party | Potential information security needs / requirements | Evidence to obtain |
|---|---|---|
| Customers | Confidentiality, integrity, availability, privacy, incident communication | Customer terms, complaints, service commitments |
| Merchants and business clients | Secure transaction processing, API protection, service continuity | Contracts, security schedules, SLA |
| Board and executive management | Risk oversight, accountability, assurance, resource allocation | Board minutes, risk reports, approved objectives |
| Employees and contractors | Clear policies, secure access, awareness, reporting channels | HR procedures, training records, employment terms |
| Regulators and competent authorities | Applicable legal, regulatory, reporting, and supervisory obligations | Legal register, licence, regulatory correspondence |
| Cloud service providers | Shared responsibility, secure configuration, incident coordination | Contracts, shared-responsibility model, assurance reports |
| Payment and identity partners | Secure interfaces, data handling, incident notification | Supplier agreements, API security requirements |
| Suppliers and outsourced providers | Defined security obligations, access controls, monitoring | Due diligence, contracts, reviews |
| Insurers and auditors | Accurate risk and control information, evidence, audit access | Policy terms, audit requests, assurance records |
| Shareholders / investors | Governance, resilience, risk transparency | Governance reports, disclosures |

Requirements must be validated and determined as relevant to the ISMS. This table does not establish the legal applicability of any specific requirement.

## 7. Proposed ISMS boundaries

**Proposed scope:** The governance and operation of information security for the digital payment and financial technology services operated by MeridianPay Financial Services Ltd., including the people, processes, information, applications, cloud and on-premises infrastructure, and third-party interfaces supporting those services.

### Included in the proposed scope

| Area | Included components |
|---|---|
| Business processes | Payment processing, transfers, merchant services, onboarding, wallet operations, customer support |
| Information | Customer, merchant, employee, transaction, authentication, financial, operational, and security information |
| Applications | Web and mobile platforms, APIs, CRM, identity and transaction applications |
| Cloud | Assumed AWS accounts, compute, storage, databases, identity, network, logging, and backup services |
| On-premises technology | Directory services, file services, office network, and related systems supporting in-scope services |
| Endpoints | Managed employee workstations and privileged administration devices |
| People | Employees, contractors, administrators, developers, and relevant third-party personnel |
| Suppliers | Cloud, payment, identity verification, telecommunications, managed security, and outsourced service providers |

## 8. Interfaces and dependencies

The ISMS must consider dependencies that cross the proposed boundary:
- Cloud provider infrastructure and shared-responsibility arrangements.
- Payment schemes, banks, payment processors, and merchant partners.
- Identity verification and authentication providers.
- Telecommunications, internet, DNS, and connectivity providers.
- Outsourced development, support, and security services.
- Customer devices and networks outside organisational control.
- Facilities, utilities, and physical security service providers.

A third party being outside the organisational boundary does not mean the associated information security risk can be excluded.

## 9. Provisional exclusions

No final exclusions are approved. Candidate exclusions for management consideration include:
- Unrelated business units or legal entities that do not support in-scope services.
- Third-party infrastructure operated independently, while retaining supplier and interface controls in scope.
- Personal devices not authorised to access organisational information.

Each exclusion must be justified against the scope, risk assessment, interfaces, dependencies, and applicable requirements.

## 10. Scope validation checklist

| Validation question | Status |
|---|---|
| Legal entity and service boundaries confirmed | Not Assessed |
| Business processes and locations confirmed | Not Assessed |
| Information assets and data flows mapped | Not Assessed |
| Cloud and on-premises dependencies identified | Not Assessed |
| Supplier and outsourced interfaces reviewed | Not Assessed |
| Interested-party requirements validated | Not Assessed |
| Climate-change relevance determined | Not Assessed |
| Scope approved by top management | Not Assessed |

## 11. Conclusion

This document establishes a proposed ISMS context and scope for subsequent assessment. It must be validated by business owners, IT, security, legal/compliance, privacy, procurement, and executive management before it can be treated as an approved ISMS scope.

## References
1. [ISO/IEC 27001:2022 – Information security management systems — Requirements](https://www.iso.org/standard/27001.html)
2. [ISO/IEC 27001:2022/Amd 1:2024 – Climate action changes](https://www.iso.org/standard/88435.html)
3. [ISO/IEC 27002:2022 – Information security controls guidance](https://www.iso.org/standard/75652.html)
4. [ISO/IEC 27005:2022 – Guidance on managing information security risks](https://www.iso.org/standard/80585.html)
5. [ISO/IEC 27000 – ISMS overview and vocabulary](https://www.iso.org/standard/73906.html)

Use the licensed, current standard text for formal implementation or audit work. This portfolio uses high-level paraphrased assessment criteria and does not reproduce the standard.
