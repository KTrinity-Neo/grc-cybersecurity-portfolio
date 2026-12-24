# D01 – Project Charter and Assessment Methodology

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** ISO 27001 Gap Assessment  
**Document ID:** GRC-P03-D01  
**Version:** 1.0  
**Status:** Draft – Portfolio Assessment Simulation  
**Prepared:** 24 December 2026

## 1. Executive overview

This project defines and documents a structured gap assessment against ISO/IEC 27001:2022 and Amendment 1:2024. It is designed to identify which ISMS requirements and information security controls require evidence, review, clarification, or improvement within a proposed organisational scope.

The case study uses MeridianPay Financial Services Ltd., a Nigerian fintech organisation introduced in Projects 01 and 02. The organisation profile is scenario-based. No real organisational records or systems have been supplied for this assessment.

## 2. Project objectives

1. Define a proposed ISMS scope based on business services, information assets, technology, people, locations, and third-party dependencies.
2. Assess Clauses 4–10 using structured requirements and evidence criteria.
3. Review the 93 Annex A controls and prepare a preliminary SoA working register.
4. Identify evidence requirements and record evidence status transparently.
5. Document potential gap areas for validation without inventing audit findings.
6. Develop a prioritised improvement roadmap with accountable role owners and closure evidence.
7. Prepare a management-level assessment report and closure plan.

## 3. Assessment criteria

Primary criteria:
- ISO/IEC 27001:2022, Clauses 4–10 and Annex A.
- ISO/IEC 27001:2022/Amd 1:2024, particularly the climate-change consideration added to Clause 4.1 and the related interested-party note in Clause 4.2.

Supporting guidance:
- ISO/IEC 27002:2022 for control implementation guidance.
- ISO/IEC 27005:2022 for information security risk management.
- Project 01 risk assessment and Project 02 policy framework as portfolio context, not as independently verified evidence.

## 4. Proposed assessment scope

**Proposed ISMS scope statement:**

The information security management system is proposed to cover the governance, people, processes, information, applications, infrastructure, and third-party services supporting MeridianPay Financial Services Ltd.'s digital payment, fund transfer, merchant processing, customer onboarding, digital wallet, and business payment API services.

The proposed boundary includes:
- Head-office and relevant operational functions in Lagos, Nigeria.
- Cloud-hosted production and supporting environments, including the assumed AWS service footprint.
- On-premises identity, directory, file, and network services where they support in-scope services.
- Employee and privileged-user endpoints.
- Web and mobile applications, APIs, databases, logging, backup, and security operations.
- Relevant personnel, contractors, and third-party service providers.

The final scope must be confirmed by management after reviewing business processes, legal entities, locations, interfaces, outsourced activities, and service dependencies. The scope must not be treated as formally approved.

## 5. Out-of-scope boundaries (provisional)

The following are proposed exclusions unless they directly support or affect in-scope services:
- Personal devices not authorised to access organisational information.
- Unrelated subsidiaries or business activities not operated by the assessed legal entity.
- Third-party environments outside the organisation's control, while retaining relevant supplier interfaces and contractual security responsibilities.
- Development or test environments only where they are demonstrably outside the defined ISMS boundary and do not affect production security.

An exclusion from the ISMS boundary does not remove the need to manage risks arising from interfaces, suppliers, shared services, or dependencies.

## 6. Assessment methodology

| Step | Activity | Output |
|---|---|---|
| 1 | Confirm scope, context, interested parties, and assessment criteria | D02 |
| 2 | Break down Clauses 4–10 into reviewable requirements | D03 |
| 3 | Review Annex A controls and prepare SoA working register | D04 |
| 4 | Request and catalogue objective evidence | D05 |
| 5 | Evaluate evidence and validate potential gaps | D06 |
| 6 | Define corrective and improvement actions | D07 |
| 7 | Report results, limitations, and closure requirements | D08 |

### Assessment techniques

- Document review.
- Interviews with accountable process and control owners.
- Walkthroughs of processes and system administration activities.
- Configuration and record sampling where authorised.
- Observation of control operation where appropriate.
- Traceability between risks, controls, evidence, gaps, and actions.

No technical testing, system access, interviews, or document inspection has been performed for this portfolio simulation.

## 7. Assessment status model

| Status | Meaning |
|---|---|
| Not Assessed | Evidence has not been reviewed or assessment procedures have not been completed. |
| Evidence Requested | The relevant evidence has been identified but not received. |
| Partially Supported | Some evidence exists, but coverage, completeness, or operating effectiveness remains unresolved. |
| Supported | Sufficient relevant evidence supports the stated assessment conclusion for the sample and period reviewed. |
| Not Applicable | Exclusion is justified, documented, and approved where required. |
| Improvement Required | Evidence supports a deficiency or improvement opportunity that needs action. |

A status of Not Assessed must not be interpreted as compliant, non-compliant, implemented, or absent.

## 8. Gap classification

Potential issues will be classified only after evidence review:
- **Nonconformity:** An evidenced failure to meet an applicable requirement.
- **Observation:** A condition that merits attention but is not established as a nonconformity.
- **Improvement opportunity:** A practical enhancement that may strengthen ISMS performance.
- **Evidence gap:** Evidence required to reach a conclusion has not been provided or is insufficient.

Potential gaps listed in D06 are assessment hypotheses and evidence-validation topics, not confirmed findings.

## 9. Roles and responsibilities

| Role | Proposed responsibility |
|---|---|
| Executive Sponsor | Authorises scope, provides resources, resolves escalated issues. |
| ISMS Manager / Information Security Manager | Coordinates the ISMS and assessment process. |
| GRC / Assessment Lead | Maintains criteria, evidence register, gap analysis, and report. |
| IT and Cloud Operations | Supplies infrastructure, access, configuration, backup, and operational evidence. |
| Application and Engineering Leads | Supplies secure development, release, API, and application evidence. |
| HR | Supplies personnel lifecycle, screening, awareness, and disciplinary process evidence. |
| Legal / Compliance / Privacy | Confirms applicable legal, regulatory, privacy, and contractual obligations. |
| Procurement / Vendor Management | Supplies supplier due diligence, contracts, and monitoring evidence. |
| Internal Audit | Provides independent assurance where formally assigned; should not audit its own operational work. |
| Risk Owners | Evaluate and approve risk treatment and residual risk acceptance. |

Roles are proposed and must be aligned with the actual governance structure.

## 10. Indicative schedule

| Phase | Indicative duration |
|---|---:|
| Initiation and scope confirmation | 2 business days |
| Context and requirements review | 3 business days |
| Annex A and evidence review | 4 business days |
| Gap validation and analysis | 3 business days |
| Improvement planning and reporting | 3 business days |
| **Total** | **15 business days** |

The schedule assumes timely stakeholder participation and evidence availability. It is not a record of work performed.

## 11. Deliverables and document control

D01–D08 are the controlled portfolio deliverables. Document IDs follow the convention GRC-P03-D01 through GRC-P03-D08. Version 1.0 identifies the first complete portfolio draft and does not indicate organisational approval.

## 12. Limitations and integrity

- The organisation profile, scope, and operating environment are scenario assumptions.
- No real organisational evidence has been provided or independently inspected.
- No interviews, walkthroughs, technical tests, internal audit, or certification audit have occurred.
- No control is rated implemented or effective.
- No actual nonconformity, certification readiness, or regulatory compliance conclusion is asserted.
- Applicable legal and regulatory obligations require confirmation by qualified stakeholders against the organisation's actual licence, services, contracts, and data processing activities.

## 13. Approval record

| Role | Name | Status |
|---|---|---|
| Executive Sponsor | Not assigned | Pending – simulation |
| ISMS Manager | Not assigned | Pending – simulation |
| Assessment Lead | Portfolio author | Draft prepared |

## References
1. [ISO/IEC 27001:2022 – Information security management systems — Requirements](https://www.iso.org/standard/27001.html)
2. [ISO/IEC 27001:2022/Amd 1:2024 – Climate action changes](https://www.iso.org/standard/88435.html)
3. [ISO/IEC 27002:2022 – Information security controls guidance](https://www.iso.org/standard/75652.html)
4. [ISO/IEC 27005:2022 – Guidance on managing information security risks](https://www.iso.org/standard/80585.html)
5. [ISO/IEC 27000 – ISMS overview and vocabulary](https://www.iso.org/standard/73906.html)

Use the licensed, current standard text for formal implementation or audit work. This portfolio uses high-level paraphrased assessment criteria and does not reproduce the standard.
