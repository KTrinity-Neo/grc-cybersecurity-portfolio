# D04 – Business Impact Analysis and Critical Service Assessment

**Document ID:** GRC-P05-D04  
**Version:** 1.0 | **Status:** Draft – Portfolio Simulation  
**Process owner:** Proposed Business Continuity Coordinator

## 1. Purpose and limitations
This BIA identifies time-sensitive services, disruption impacts, dependencies, and proposed recovery priorities. Ratings and objectives are illustrative planning assumptions, not measured impact analysis or management-approved tolerances. Validate with service owners, Finance, Operations, Technology, Risk, Legal/Privacy, and suppliers.

## 2. Impact dimensions
Assess customer/service, financial, legal/regulatory/contractual, operational, data confidentiality/integrity/availability, reputational, and workforce impacts over time.

| Rating | Meaning |
|---|---|
| 1 Insignificant | Limited inconvenience, readily managed |
| 2 Minor | Localised disruption and limited impact |
| 3 Moderate | Material team/service impact; workaround needed |
| 4 Major | Significant customer, financial, operational, or compliance impact |
| 5 Severe | Critical interruption, widespread customer harm, or potentially severe consequences |

## 3. Illustrative critical service inventory
| ID | Service | Key processes | Proposed criticality |
|---|---|---|---|
| BS-01 | Digital payments and transfers | Initiation, authorisation, processing, reconciliation | Critical |
| BS-02 | Merchant processing | Merchant transactions, APIs, settlement support | Critical |
| BS-03 | Digital wallets | Access, balances, funding, transfers | Critical |
| BS-04 | Customer onboarding | Registration, identity checks, activation | High |
| BS-05 | Customer support | Customer contact, complaints, incident updates | High |
| BS-06 | Finance/reconciliation | Ledger reconciliation, reporting, exceptions | High |
| BS-07 | HR/workforce operations | Payroll and staff administration | Moderate |

## 4. Proposed BIA and recovery objectives
| Service | MTD proposal | RTO proposal | RPO proposal | Minimum workaround |
|---|---:|---:|---:|---|
| BS-01 Payments/transfers | 4 hours | 2 hours | 15 minutes | Restore core transaction capability; controlled queueing/reconciliation if approved |
| BS-02 Merchant processing | 8 hours | 4 hours | 30 minutes | Prioritise critical merchant channels; reconcile delayed transactions |
| BS-03 Wallets | 8 hours | 4 hours | 30 minutes | Restore secure access and balance integrity |
| BS-04 Onboarding | 24 hours | 8 hours | 4 hours | Securely queue applications; do not bypass identity controls |
| BS-05 Customer support | 12 hours | 4 hours | 1 hour | Approved alternate contact and case-recording process |
| BS-06 Finance/reconciliation | 24 hours | 8 hours | 4 hours | Controlled exception logs and later reconciliation |
| BS-07 HR/workforce | 72 hours | 24 hours | 24 hours | Restricted manual process for essential tasks |

**MTD** is the proposed maximum tolerable disruption; **RTO** is the proposed restoration target; **RPO** is the maximum tolerable data-loss interval. RTO should be shorter than MTD. RPO must be supported by actual backup/replication architecture and reconciliation requirements. These are not service guarantees.

## 5. Key dependencies
| Service | Technology | People/process | Third parties |
|---|---|---|---|
| BS-01 | Cloud compute, databases, IAM, network, APIs | Engineering, IT, Payments Ops, Security | Cloud, payment processor, identity services |
| BS-02 | API gateway, applications, databases, connectivity | Merchant Ops, Finance, Engineering | Payment and network providers |
| BS-03 | Mobile/web apps, IAM, databases, notifications | Product, Support, IT | Cloud, messaging, identity providers |
| BS-04 | Onboarding app, storage, identity integrations | Onboarding and Compliance | Identity verification provider |
| BS-05 | CRM, telephony, messaging | Customer Support, Communications | CRM/communications providers |
| BS-06 | Finance systems, data warehouse, ledger | Finance, Payments Ops | Banking/payment partners as applicable |
| BS-07 | HR/payroll platform, identity, endpoints | HR, Finance, IT | HR/payroll SaaS provider |

## 6. Proposed recovery priority
1. Establish safe incident coordination, privileged identity, network/cloud administration, and monitoring.
2. Restore trusted infrastructure, identity, connectivity, and security controls.
3. Restore payments/transfers, merchant processing, and wallets subject to dependency and integrity validation.
4. Restore onboarding and customer support.
5. Restore reconciliation and corporate support processes, prioritising transaction integrity and legal obligations.

Actual sequencing requires dependency mapping and testing; parallel recovery may be necessary.

## 7. Evidence required for validation
Obtain process maps, transaction volumes, loss estimates, customer thresholds, SLAs, supplier recovery commitments, application/infrastructure/data dependency maps, backup and replication design, demonstrated restoration results, workaround capacity, staffing, and security constraints.

## 8. Approval and review
Service owners should validate impacts, MTD, RTO, RPO, minimum operating capacity, dependencies, and workaround feasibility. Risk, Legal/Privacy, Technology, and Executive Management should review and approve final priorities. Review after material product, architecture, supplier, transaction-volume, or regulatory changes and at least annually.
