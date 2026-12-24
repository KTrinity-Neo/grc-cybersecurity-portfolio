# D02 – Personal Data Inventory and Processing Activities Register

**Document ID:** GRC-P06-D02  
**Project:** Nigerian Data Protection Compliance Assessment  
**Organisation:** MeridianPay Financial Services Ltd.  
**Version:** 1.0  
**Status:** Draft – Portfolio Simulation

## 1. Purpose

This register identifies the personal-data processing activities that should be validated during a real assessment. It provides a starting point for understanding what personal data may be processed, why it is processed, whose data is involved, where it may be stored, and which parties may receive it.

All entries below are illustrative hypotheses based on the case-study business model. They are not confirmed records of actual processing.

## 2. Proposed processing activities

| ID | Activity | Data subjects | Illustrative data categories | Purpose | Potential recipients / systems |
|---|---|---|---|---|---|
| PA-01 | Customer onboarding and identity verification | Customers, authorised representatives | Name, contact details, address, identity references, verification results | Establish customer identity and account eligibility | Onboarding platform, identity verification provider, authorised compliance teams |
| PA-02 | Account and wallet administration | Customers | Account identifiers, contact details, profile data, account status | Operate customer accounts and provide services | Core platform, CRM, cloud database, support teams |
| PA-03 | Payments and transfers | Customers, merchants, counterparties | Transaction references, amounts, timestamps, account identifiers, beneficiary details | Execute and reconcile transactions | Payment processor, banking partners, transaction systems |
| PA-04 | Fraud monitoring and security | Customers, employees, users | Device signals, IP/network logs, transaction patterns, security events, investigation notes | Detect suspicious activity and protect services | Fraud tools, SIEM, security team, relevant partners |
| PA-05 | Customer support and complaints | Customers, complainants | Contact details, support messages, call records where applicable, case history | Resolve enquiries and complaints | CRM, ticketing platform, support staff |
| PA-06 | Marketing and service communications | Customers, prospects | Contact details, preferences, campaign interactions, consent/objection records | Send service notices and, where lawful, marketing | Messaging provider, CRM, marketing platform |
| PA-07 | Workforce administration | Employees, contractors, job applicants | Contact details, employment records, payroll details, access records, qualifications | Recruitment, employment, payroll and workplace administration | HR/payroll SaaS, HR team, payroll provider |
| PA-08 | Supplier and business relationship management | Vendor personnel, business contacts | Names, work contact details, role, correspondence, contract records | Manage supplier relationships and contracts | Procurement, finance, contract repository |
| PA-09 | Website and application operations | Website visitors, app users | Device identifiers, IP addresses, session and diagnostic logs, cookie preferences | Operate, secure and improve digital services | Web/app infrastructure, analytics and security services |
| PA-10 | Regulatory, legal and audit support | Customers, employees, counterparties | Records relevant to legal obligations, investigations and audit trails | Meet applicable legal, regulatory and dispute requirements | Legal, compliance, auditors and competent authorities where authorised |

## 3. Data categories requiring specific validation

| Category | Examples to validate | Assessment consideration |
|---|---|---|
| Identity and contact | Name, address, phone, email, identity document references | Confirm necessity, access restrictions and notice content. |
| Financial and transaction | Account identifiers, transaction history, beneficiary information | Apply confidentiality, integrity, retention and fraud safeguards. |
| Authentication and security | Login events, device details, IP addresses, access logs | Assess purpose, proportionality, retention and monitoring transparency. |
| Employment | Payroll, role, performance and access records | Confirm employment-related purposes and lawful basis. |
| Sensitive personal data | Any data falling within NDPA section 30 and applicable GAID interpretation | Do not assume all financial information is statutory sensitive personal data; classify using the Act and current guidance. |
| Children's data | Data relating to children, if the service or use case involves it | Confirm age-verification and applicable parental/guardian consent safeguards. |

## 4. Controller and processor role mapping

Roles must be determined by the actual purpose and means of each processing activity, not simply by contract labels.

| Relationship | Potential role in the scenario | Validation required |
|---|---|---|
| Customer account and service operations | MeridianPay may act as controller for purposes it determines. | Confirm who determines purposes and essential means. |
| Cloud hosting provider | May act as processor for hosted customer data. | Review service model, provider access, independent purposes and contract. |
| Payment partner | May be an independent controller, joint controller or processor depending on the activity. | Map each data flow and decision-making responsibility. |
| Identity verification provider | May act as processor or independent controller for specific legally required checks. | Review service purpose, legal obligations and DPA. |
| CRM/support provider | May act as processor for hosted support records. | Verify access, sub-processors, storage location and deletion. |
| Employees and contractors | Authorised users, not automatically processors in their individual capacity. | Review access and confidentiality responsibilities. |

## 5. Data-flow and inventory fields to complete

For each confirmed activity, record:
- Process owner and business purpose.
- Data subjects and categories of personal data.
- Lawful basis and supporting rationale.
- Collection source and method.
- Systems, applications, databases and storage locations.
- Internal access groups and external recipients.
- Controller, joint-controller and processor roles.
- Retention period, deletion method and legal-hold requirements.
- International transfer destinations and transfer mechanism, where relevant.
- Security measures and privacy risks.
- Related privacy notice, DPIA and processing-record references.

## 6. Preliminary data-flow model

1. A customer or employee supplies information through a digital or business process.
2. Information is transmitted to the relevant application or business system.
3. Data may be stored in cloud or on-premises systems.
4. Authorised teams and service providers may access data to deliver defined services.
5. Data may be disclosed to partners or authorities where a valid basis and applicable safeguards exist.
6. Records are retained for documented periods and securely deleted or anonymised when no longer required, subject to applicable legal obligations.

This model is conceptual and must be replaced by verified diagrams and system-level evidence before operational reliance.

## 7. Inventory validation checklist

- [ ] Confirm each processing activity with its business owner.
- [ ] Identify all systems, databases, backups, exports and paper records.
- [ ] Confirm data categories and whether sensitive personal data or children's data are involved.
- [ ] Confirm the lawful basis for each purpose.
- [ ] Identify recipients, processors and sub-processors.
- [ ] Identify all processing and storage locations.
- [ ] Document retention periods and deletion processes.
- [ ] Link each activity to a privacy notice and, where required, DPIA.
- [ ] Confirm whether international transfers occur.
- [ ] Record inventory owner, review date and evidence reference.

## 8. Status and limitations

All processing activities in this register are illustrative and **Not Verified**. No live systems, records, contracts or data flows have been inspected. The register must not be represented as a completed statutory record of processing activities.

**Recommended owner:** Privacy / Compliance Lead, supported by process owners, IT, Legal and the DPO where applicable.
