# D02 – Enterprise Asset Inventory

**Organisation:** MeridianPay Financial Services Ltd. (fictional case study)  
**Project:** Enterprise Cybersecurity Risk Assessment  
**Document owner:** GRC Analyst / Assessment Lead  
**Version:** 1.0  
**Status:** Draft – scenario-based inventory  
**Classification:** Confidential – Internal Use (simulated)  
**Prepared:** 24 December 2026

> **Simulation notice:** MeridianPay is fictional. Asset names, owners, data types, dependencies, and ratings below are proposed scenario details for a portfolio exercise. They are not verified records from a real organisation. In a live engagement, the inventory would be validated with system owners and supporting evidence.

---

## 1. Purpose

This inventory identifies the information, technology, services, and business processes that support MeridianPay's operations. It establishes a baseline for asset ownership, classification, business criticality, and dependency analysis.

The inventory will support subsequent threat identification, vulnerability analysis, risk assessment, control review, and risk treatment planning.

## 2. Inventory approach

Assets are grouped into seven categories:

1. **Hardware:** Physical servers, laptops, network devices, and other equipment.
2. **Software:** Operating systems, business applications, and security tools.
3. **Cloud infrastructure:** Cloud accounts, compute, storage, databases, identity, and network resources.
4. **Information:** Customer, transaction, employee, and corporate information.
5. **Network:** Connectivity, segmentation, firewalls, routers, and communication services.
6. **Third-party services:** External providers supporting business or technology operations.
7. **Business processes:** Activities whose interruption or compromise could affect business objectives.

An asset may have relationships with other assets. For example, the customer mobile application depends on APIs, identity services, cloud compute, databases, network connectivity, and third-party providers.

## 3. Classification criteria

### 3.1 Confidentiality, Integrity, and Availability

Each CIA dimension is rated separately.

| Rating | Meaning | Example |
|---|---|---|
| Low | Limited business harm if compromised | Public marketing content |
| Moderate | Noticeable but contained harm | Internal operational procedures |
| High | Significant business, customer, or operational harm | Customer identity information |
| Critical | Severe harm to customers, financial records, or essential services | Authoritative transaction ledger |

**Confidentiality (C):** The consequence of unauthorised disclosure.  
**Integrity (I):** The consequence of unauthorised or inaccurate modification.  
**Availability (A):** The consequence if the asset is unavailable when required.

The ratings represent the scenario's proposed business requirements, not technical control effectiveness.

### 3.2 Business criticality

| Rating | Definition |
|---|---|
| Low | Limited impact on essential operations |
| Moderate | Supports important but non-core activities |
| High | Supports major business functions |
| Critical | Essential to core services, financial processing, or customer trust |

### 3.3 Ownership

The asset owner is the business or technology role accountable for the asset's use, classification, and risk decisions. A custodian or administrator may operate the asset but does not automatically become its business owner.

## 4. Enterprise asset register

The following is the initial scenario-based asset register. Asset identifiers are unique within this document and will be referenced in later risk analysis.

| Asset ID | Asset / service | Category | Proposed owner | C | I | A | Criticality |
|---|---|---|---|---|---|---|---|
| AST-001 | Customer mobile banking application | Software | Head of Digital Products | High | Critical | Critical | Critical |
| AST-002 | Customer web portal | Software | Head of Digital Products | High | High | Critical | Critical |
| AST-003 | Merchant payment platform | Software | Head of Payments | High | Critical | Critical | Critical |
| AST-004 | Payment processing API | Software | Head of Engineering | High | Critical | Critical | Critical |
| AST-005 | Customer and transaction database (Amazon RDS) | Cloud / Information | Head of Data / Database Services | Critical | Critical | Critical | Critical |
| AST-006 | Customer identity and KYC records | Information | Data Protection / Privacy Lead | Critical | High | High | Critical |
| AST-007 | Transaction and settlement records | Information | Head of Finance / Payments | High | Critical | Critical | Critical |
| AST-008 | AWS production account and governance configuration | Cloud infrastructure | Cloud Operations Manager | High | Critical | Critical | Critical |
| AST-009 | AWS EC2 application workloads | Cloud infrastructure | Cloud Operations Manager | Moderate | High | Critical | High |
| AST-010 | AWS S3 document and backup storage | Cloud / Information | Cloud Operations Manager | High | High | High | High |
| AST-011 | AWS IAM identities, roles, and policies | Cloud infrastructure | Cloud Security / IAM Lead | Critical | Critical | High | Critical |
| AST-012 | AWS VPC, routing, and security groups | Network / Cloud | Network / Cloud Operations Manager | Moderate | High | Critical | High |
| AST-013 | Corporate Active Directory | Software / Infrastructure | IT Operations Manager | High | Critical | High | Critical |
| AST-014 | Employee laptops and workstations | Hardware | IT Operations Manager | Moderate | Moderate | High | High |
| AST-015 | Windows server and file services | Hardware / Software | IT Operations Manager | High | High | High | High |
| AST-016 | Corporate firewall and network edge | Network / Hardware | Network Operations Manager | Moderate | High | Critical | High |
| AST-017 | Central security logging and monitoring platform | Software / Security | Security Operations Lead | High | High | High | High |
| AST-018 | Endpoint protection platform | Software / Security | Security Operations Lead | Moderate | High | High | High |
| AST-019 | Backup and recovery service | Service / Infrastructure | IT Operations Manager | High | Critical | Critical | Critical |
| AST-020 | Payment gateway provider integration | Third-party service | Head of Payments / Vendor Manager | High | Critical | High | Critical |
| AST-021 | Identity verification provider | Third-party service | Head of Customer Operations | Critical | High | High | High |
| AST-022 | SMS and notification provider | Third-party service | Head of Digital Products | Moderate | Moderate | High | Moderate |
| AST-023 | Customer support / CRM platform | Software / Third-party service | Head of Customer Operations | High | High | High | High |
| AST-024 | Employee and privileged account directory | Information / Identity | IT Operations Manager | High | Critical | High | Critical |
| AST-025 | Payment operations and reconciliation process | Business process | Head of Finance / Payments | High | Critical | Critical | Critical |

**Rating note:** C, I, and A describe the business importance of protecting each asset. They are not a statement that the current controls are strong or weak. Proposed owners are role-based and must be confirmed during a real assessment.

## 5. Key asset dependencies

Dependencies are important because a risk affecting one asset may cause disruption across several services.

| Business service | Supporting assets / dependencies | Potential consequence if unavailable or compromised |
|---|---|---|
| Customer digital banking | AST-001, AST-004, AST-005, AST-008, AST-011, AST-012 | Customers may be unable to access accounts or initiate transactions |
| Merchant payments | AST-003, AST-004, AST-005, AST-020, AST-008 | Merchant transactions may fail or be processed inaccurately |
| Customer onboarding | AST-001, AST-006, AST-021, AST-005 | Onboarding delays, identity-data exposure, or inaccurate verification |
| Transaction settlement | AST-005, AST-007, AST-020, AST-025 | Reconciliation errors, settlement delays, or financial loss |
| Employee access to systems | AST-013, AST-024, AST-014, AST-011 | Unauthorised access or disruption to business operations |
| Security detection and response | AST-017, AST-018, AST-008, AST-013 | Reduced visibility, delayed detection, or slower containment |
| Business continuity | AST-019, AST-005, AST-008, AST-009 | Extended recovery time or loss of critical business data |

These are proposed logical dependencies. They must be validated against architecture diagrams, service maps, recovery plans, and interviews in an actual engagement.

## 6. Preliminary observations and evidence gaps

The scenario provides enough information to create an initial inventory, but not enough to verify the completeness or accuracy of a production asset register.

The following evidence should be requested:

| Evidence ID | Evidence required | Purpose | Suggested source |
|---|---|---|---|
| EVD-001 | Current hardware and endpoint inventory | Validate devices, locations, owners, and lifecycle status | IT Asset Management |
| EVD-002 | Application and software catalogue | Validate business applications, versions, and owners | Application / IT teams |
| EVD-003 | AWS account and resource inventory | Validate cloud accounts, EC2, RDS, S3, IAM, and network resources | Cloud Operations |
| EVD-004 | Network architecture and data-flow diagrams | Validate network boundaries and dependencies | Network / Cloud teams |
| EVD-005 | Data inventory and classification records | Validate information types, sensitivity, and processing | Data Owners / Privacy Lead |
| EVD-006 | Supplier and contract register | Validate third-party services and responsibilities | Procurement / Vendor Management |
| EVD-007 | Business impact analysis and recovery objectives | Validate criticality, RTO, and RPO requirements | Business Continuity / Process Owners |
| EVD-008 | Identity and privileged-account inventory | Validate user, service, and administrative identities | IAM / IT Operations |

### Evidence status

All evidence items above are **requested / not supplied** in this simulation. No evidence has been independently inspected. The asset register is therefore a preliminary scenario inventory.

## 7. Asset management recommendations

1. Establish a central asset register with a unique identifier for every in-scope asset.
2. Assign an accountable business owner and, where relevant, a technical custodian.
3. Record asset location, environment, data classification, lifecycle status, and dependencies.
4. Define a formal process for adding, changing, transferring, and retiring assets.
5. Reconcile cloud resource inventories and endpoint discovery records against the central register.
6. Review critical asset ownership and classification at defined intervals and after material business or technology changes.
7. Link assets to risks, controls, incidents, suppliers, and remediation records.

## 8. Handover to the risk assessment

The asset inventory establishes what needs protection. The next activity is to identify how those assets could be threatened, what vulnerabilities or control weaknesses may be exploited, and what business consequences could result.

Initial high-priority assets for deeper threat analysis include:

- **AST-005:** Customer and transaction database.
- **AST-006:** Customer identity and KYC records.
- **AST-008:** AWS production account.
- **AST-011:** AWS IAM identities, roles, and policies.
- **AST-020:** Payment gateway provider integration.
- **AST-025:** Payment operations and reconciliation process.

Priority selection is preliminary and based on the scenario's assumed business criticality. It is not a final risk ranking.

---

## 9. Document control

| Field | Value |
|---|---|
| Document ID | MP-GRC-RA-D02 |
| Version | 1.0 |
| Status | Draft – scenario-based |
| Owner | GRC Analyst / Assessment Lead |
| Review frequency | On material change and during scheduled assessment reviews |
| Related document | D01 – Project Charter and Assessment Plan |
| Next deliverable | D03 – Threat and Vulnerability Catalogue |

## 10. References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) – asset management and cybersecurity risk outcomes.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) – risk assessment guidance.
- [ISO/IEC 27001](https://www.iso.org/standard/27001) – information security management system requirements.
- [ISO/IEC 27005:2022](https://www.iso.org/standard/80585.html) – information security risk management guidance.
