# D02 – Third-Party Inventory and Criticality Classification

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** Third-Party Vendor Risk Assessment  
**Document ID:** GRC-P04-D02  
**Version:** 1.0  
**Status:** Draft – Portfolio Assessment Simulation  
**Prepared:** 24 December 2026

## 1. Purpose

This document establishes an illustrative third-party inventory and a consistent method for classifying suppliers according to service criticality, data exposure, system access, and operational dependency.

All supplier names below are generic scenario labels, not actual companies or confirmed MeridianPay contracts.

## 2. Inventory assumptions

The wider case study assumes approximately 15 third-party relationships. This deliverable provides a representative sample of eight suppliers to demonstrate risk-based assessment. The complete operational inventory would need to include all active suppliers, subcontractors, and material service dependencies.

## 3. Sample third-party inventory

| Vendor ID | Supplier / service | Business service supported | Data / access profile | Initial tier |
|---|---|---|---|---|
| VEN-001 | Cloud Infrastructure Provider | Production hosting, databases, storage, network services | Customer and transaction data hosted; privileged cloud administration and infrastructure dependency | Tier 1 – Critical |
| VEN-002 | Payment Processing Partner | Card and merchant payment processing | Transaction details and payment-related information; API integration | Tier 1 – Critical |
| VEN-003 | Identity Verification Provider | Customer onboarding and KYC checks | Identity and verification data; API data exchange | Tier 1 – Critical |
| VEN-004 | Managed Security Service Provider | Security monitoring and incident support | Security logs, alert data, and potentially privileged tool access | Tier 2 – High |
| VEN-005 | Customer Support / CRM Platform | Customer service and case management | Customer contact details, complaints, and support records | Tier 2 – High |
| VEN-006 | SMS and Email Notification Provider | OTP, transaction alerts, and service notifications | Phone numbers, email addresses, message metadata, and message content | Tier 2 – High |
| VEN-007 | Software Development Support Provider | Application maintenance and engineering support | Source code access and potentially controlled development access | Tier 2 – High |
| VEN-008 | Payroll and HR SaaS Provider | Payroll and employee administration | Employee identity, employment, and payroll information | Tier 3 – Moderate |

## 4. Criticality classification factors

| Factor | Low exposure | Moderate exposure | High exposure |
|---|---|---|---|
| Service dependency | Easily replaceable; limited impact | Important process; workaround exists | Critical service or limited substitute |
| Data sensitivity | Public or non-sensitive | Internal or limited personal data | Sensitive personal, financial, authentication, or high-volume customer data |
| System access | No access | Restricted application/API access | Privileged, production, network, or administrative access |
| Operational impact | Minor inconvenience | Localised service degradation | Material customer, transaction, regulatory, or business disruption |
| Concentration / substitutability | Multiple alternatives | Some transition effort | High dependency, difficult migration, or concentration |

The tier is determined using professional judgement across the factors, not by a single factor alone. The highest material exposure should trigger enhanced review.

## 5. Vendor ownership and relationship records

For each live supplier, the operational inventory should additionally capture:

- Legal supplier name, registration details, and primary location.
- Internal business owner and procurement contact.
- Service description, contract reference, start/end dates, and renewal date.
- Data controller/processor roles where relevant.
- Data categories, data subjects, processing purpose, storage location, and transfer locations.
- System integrations, access privileges, network connections, and accounts.
- Subcontractors and fourth parties.
- Service-level commitments, recovery commitments, and support arrangements.
- Criticality tier, last assessment date, next review date, and risk owner.
- Assurance documents, open issues, exceptions, and exit strategy.

## 6. Initial classification rationale

- **VEN-001:** Tier 1 because the assumed cloud platform hosts core production services and may hold large volumes of customer and transaction information.
- **VEN-002:** Tier 1 because payment processing disruption or compromise could directly affect transaction integrity, customer trust, and service availability.
- **VEN-003:** Tier 1 because onboarding depends on identity verification and may involve personal identity information.
- **VEN-004:** Tier 2 because security monitoring access and log visibility may expose sensitive security information and operational tooling.
- **VEN-005:** Tier 2 because customer support records may contain personal data and service complaints.
- **VEN-006:** Tier 2 because notification delivery supports authentication and customer transaction awareness.
- **VEN-007:** Tier 2 because source-code or development access could introduce software supply-chain and production pathway risks.
- **VEN-008:** Tier 3 because employee and payroll information is sensitive, although the assumed service is not directly part of payment transaction processing.

These are preliminary scenario classifications. Actual tiers require confirmation of service architecture, data flows, access, contracts, recovery dependencies, and business impact.

## 7. Review triggers

Reassess a supplier when any of the following occurs:
- A material security incident or suspected data breach.
- A significant change to the service, data processed, hosting location, or access model.
- A new subcontractor or material fourth-party dependency.
- A merger, acquisition, ownership, or control change.
- Repeated SLA failures, financial distress, or service instability.
- A significant vulnerability, assurance qualification, or regulatory finding.
- Contract renewal, major scope extension, or planned termination.

## 8. Current status

The eight entries are an illustrative sample inventory. Supplier identity, contract status, service arrangements, data flows, and access have not been verified. The wider assumed vendor population must be reconciled against procurement, finance, IT, privacy, and business-owner records before operational use.

## References

1. [ISO/IEC 27036-2:2022 – Supplier relationships: requirements](https://www.iso.org/standard/82060.html)
2. [NIST SP 800-161 Rev. 1 Update 1 – Cybersecurity Supply Chain Risk Management](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
