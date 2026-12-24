# D05 – DPIA, Records of Processing and Cross-Border Transfer Assessment

**Document ID:** GRC-P06-D05  
**Project:** Nigerian Data Protection Compliance Assessment  
**Organisation:** MeridianPay Financial Services Ltd.  
**Version:** 1.0  
**Status:** Draft – Portfolio Simulation

## 1. Purpose

This document defines the assessment approach for Data Privacy Impact Assessments (DPIAs), records of processing, retention and international transfers. It focuses on identifying processing that may create high risks to individuals and documenting the safeguards required before processing begins.

## 2. DPIA requirements

Under section 28 of the NDPA, a data controller must conduct a DPIA before processing likely to result in high risk to the rights and freedoms of a data subject, considering the nature, scope, context and purposes of the processing. Where a DPIA indicates that high risk remains notwithstanding planned measures, the Act requires consultation with the Commission before processing.

### Proposed DPIA screening scenarios

| ID | Processing scenario | Initial screening concern | Proposed action |
|---|---|---|---|
| DPIA-01 | Large-scale customer identity verification | Extensive identity data and possible sensitive information | Conduct documented DPIA screening; determine whether full DPIA is required. |
| DPIA-02 | Automated fraud scoring or transaction monitoring | Profiling, false positives and potential impact on access to services | Assess decision impact, transparency, human review and challenge mechanisms. |
| DPIA-03 | Biometric verification, if used | Potential sensitive personal data and high impact if compromised | Confirm whether used; assess lawful condition, necessity, proportionality and safeguards. |
| DPIA-04 | Large-scale behavioural analytics | Extensive monitoring and potential profiling | Assess purposes, data minimisation, retention and individual impact. |
| DPIA-05 | New product integrating multiple external data sources | Data combination, unexpected use and expanded recipients | Complete privacy-by-design review and DPIA screening before launch. |
| DPIA-06 | Employee monitoring | Potential imbalance, intrusion and excessive collection | Assess necessity, proportionality, notice, access and retention. |

A screening result is not a DPIA. The organisation must document why a full DPIA is or is not required.

### Minimum DPIA content

- Systematic description of processing and purposes.
- Assessment of necessity and proportionality.
- Assessment of risks to data-subject rights and freedoms.
- Measures, safeguards and mechanisms to address identified risks.
- Accountable owner, consultation, approval and review triggers.
- Residual high-risk decision and any required prior consultation with the NDPC.

## 3. Records of processing

The organisation should maintain processing records appropriate to its role and applicable statutory and GAID requirements. The assessment should confirm the exact content and scope required for the organisation.

Recommended fields include:
- Controller, joint-controller, representative and DPO details, where applicable.
- Processing purpose and lawful basis.
- Categories of data subjects and personal data.
- Categories of recipients, including processors and sub-processors.
- International transfer destinations and applicable safeguards.
- Retention periods or criteria.
- General description of technical and organisational security measures.
- Related systems, business owners, privacy notices and DPIA references.

## 4. Retention and deletion assessment

| Record category | Proposed retention approach | Evidence to request |
|---|---|---|
| Customer identity and onboarding | Retain only for documented service, legal and regulatory needs. | Retention schedule, legal mapping and deletion logs |
| Transaction records | Retain for the period required by applicable financial, tax, AML and other laws. | Legal retention analysis and system configuration |
| Customer support records | Define periods by complaint, service and dispute requirements. | CRM retention rules and deletion evidence |
| Authentication and security logs | Retain according to security, investigation and legal requirements. | Logging standard and SIEM configuration |
| Marketing preferences | Retain evidence needed to honour preferences and demonstrate consent or objection. | Consent history and suppression records |
| Employee records | Define periods by employment, payroll, tax and legal requirements. | HR retention schedule and access controls |
| Supplier records | Retain according to contract, audit, legal and dispute requirements. | Contract repository and retention policy |

The proposed approach is not a fixed retention schedule. Specific periods must be determined by Legal and process owners using applicable law, purpose, necessity and risk. A general preference for indefinite retention is not an acceptable substitute for documented criteria.

## 5. Cross-border transfer assessment

Sections 41–43 of the NDPA govern transfers of personal data from Nigeria to another country. A transfer must be supported by an applicable statutory route, including adequate protection or a permitted condition under section 43, and the basis must be recorded. The assessment must consider the current GAID and any relevant NDPC instruments.

### Potential transfer scenarios to investigate

| ID | Scenario | Questions |
|---|---|---|
| CBT-01 | Cloud hosting or backup outside Nigeria | Where are primary data, replicas, backups and support access located? |
| CBT-02 | Foreign-based SaaS / CRM provider | Which entities and sub-processors can access data, and from which locations? |
| CBT-03 | International payment or identity partner | Is personal data disclosed or made accessible outside Nigeria? |
| CBT-04 | Offshore technical support | Can personnel outside Nigeria view, retrieve or export personal data? |
| CBT-05 | Global analytics or monitoring service | Are identifiers or event data transferred to another country? |

### Transfer register fields

- Transfer ID and business purpose.
- Data exporter and recipient legal entities.
- Countries of storage, access and onward transfer.
- Data categories and data-subject groups.
- Controller/processor roles.
- Applicable section 41–43 transfer route and adequacy analysis.
- Contractual clauses or other safeguards.
- Sub-processor and onward-transfer details.
- Security measures and retention arrangements.
- Approval, review date and evidence references.

A cloud provider's global presence alone does not prove that a transfer occurs. Actual storage, access and onward disclosure must be mapped.

## 6. Processor and sub-processor linkage

For every processor relationship, confirm:
- Documented processing instructions and purpose.
- Written data processing agreement.
- Processing location and international transfer details.
- Confidentiality and security obligations.
- Assistance with rights requests, DPIAs and breach management.
- Sub-processor engagement and change notification.
- Return or deletion at contract end, subject to legal retention.
- Audit, assurance and incident cooperation rights.

## 7. Assessment checklist

- [ ] Identify processing likely to create high risk.
- [ ] Confirm DPIA screening criteria and accountable approver.
- [ ] Review completed DPIAs and evidence of mitigation.
- [ ] Confirm prior NDPC consultation where the statutory threshold applies.
- [ ] Validate records-of-processing requirements and actual records.
- [ ] Map retention rules to applicable purposes and laws.
- [ ] Identify storage, access and transfer locations.
- [ ] Review transfer route, adequacy and supporting safeguards.
- [ ] Verify processor and sub-processor agreements.
- [ ] Establish periodic review and change-trigger requirements.

## 8. Status and limitations

No DPIA, processing record, retention schedule, data-flow map, transfer assessment or processor contract has been supplied. All scenarios are assessment prompts. The organisation's actual transfer status and DPIA obligations remain **Not Assessed**.

**Proposed owners:** Privacy / Compliance, Legal, IT Architecture, Procurement, Data Owners and Information Security.
