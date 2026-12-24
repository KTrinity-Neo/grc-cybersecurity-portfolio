# D06 – Potential Gap Register and Assessment Analysis

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** ISO 27001 Gap Assessment  
**Document ID:** GRC-P03-D06  
**Version:** 1.0  
**Status:** Draft – Potential Gap Register  
**Prepared:** 24 December 2026

## 1. Purpose

This register consolidates the assessment topics that require evidence validation. It is deliberately labelled **Potential Gap Register** because no organisational evidence has been reviewed.

The entries below are not confirmed nonconformities, audit findings, or proof that controls are absent. They identify areas where the assessor would need evidence before reaching a conclusion.

## 2. Status and priority definitions

- **Potential gap – evidence pending:** An assessment topic has been identified, but the requirement has not been tested against evidence.
- **Confirmed nonconformity:** Use only where objective evidence demonstrates that an applicable requirement is not met.
- **Observation / improvement opportunity:** Use where a supported condition merits improvement but is not a demonstrated nonconformity.

Priority labels in this register are planning priorities for evidence validation, based on the assumed criticality of the process. They are not verified risk ratings or statements of nonconformity severity.

## 3. Potential gap register

| Gap ID | Assessment topic | ISO reference | Evidence required | Validation question / evidence limitation | Provisional planning priority |
|---|---|---|---|---|---|
| PG-01 | ISMS scope and organisational boundaries | 4.3 | EV-001 | No approved scope evidence supplied; boundary, interfaces, and exclusions require confirmation. | High |
| PG-02 | Context and interested-party requirements | 4.1–4.2 | EV-002, EV-003 | No context or interested-party records supplied, including documented climate relevance consideration. | High |
| PG-03 | ISMS governance, leadership, and accountability | 5.1–5.3 | EV-005, EV-006 | Approval, leadership commitment, policy authority, and assigned responsibilities require evidence. | High |
| PG-04 | Risk assessment and risk treatment governance | 6.1.1–6.1.3 | EV-007–EV-010 | Risk method, acceptance criteria, treatment approvals, and SoA decision trail require validation. | Critical |
| PG-05 | Information security objectives and change planning | 6.2–6.3 | EV-011, EV-012 | Objectives, measures, and planned-change governance require evidence. | Moderate |
| PG-06 | Resources, competence, awareness, and communication | 7.1–7.4 | EV-013–EV-016 | Resource allocation, competence, awareness, and communication arrangements require evidence. | Moderate |
| PG-07 | Documented information governance | 7.5 | EV-017 | Document creation, approval, access, version control, retention, and disposal require validation. | High |
| PG-08 | Operational control and risk treatment execution | 8.1–8.3 | EV-018, EV-008, EV-009 | Operational criteria and evidence of planned risk treatment execution require validation. | Critical |
| PG-09 | Performance measurement, internal audit, and management review | 9.1–9.3 | EV-011, EV-019, EV-020 | Monitoring, audit programme, impartiality, management review inputs, and decisions require evidence. | High |
| PG-10 | Nonconformity and continual improvement | 10.1–10.2 | EV-021 | Corrective action, cause analysis, and effectiveness review arrangements require evidence. | High |
| PG-11 | Annex A control selection and implementation evidence | 6.1.3; Annex A | EV-010, EV-022–EV-034 | A risk-based SoA and evidence for selected controls are not available for review. | Critical |
| PG-12 | Supplier, cloud, privacy, continuity, and technical control assurance | A.5–A.8 | EV-024–EV-032 | Supplier, cloud, privacy, continuity, physical, endpoint, logging, network, and development evidence require validation. | High |

## 4. Analysis by management-system area

### Context and scope
The proposed ISMS scope must be confirmed against the legal entity, services, business processes, locations, technology, and third-party interfaces. An unclear boundary can lead to incomplete risk and control coverage.

### Leadership and planning
The organisation should demonstrate management commitment, approved policy, assigned responsibilities, risk criteria, risk assessment, treatment decisions, objectives, and planned changes.

### Support and operation
The organisation should provide adequate resources and competence, communicate security responsibilities, control documented information, and operate processes under defined criteria.

### Performance evaluation and improvement
The organisation should measure ISMS performance, conduct impartial internal audits, perform management reviews, and correct evidenced nonconformities while evaluating corrective-action effectiveness.

### Annex A controls
Control selection must follow risk treatment. The SoA must explain inclusion and exclusion decisions and state implementation status for necessary controls. The 93 controls should not be marked implemented merely because they appear in the register.

## 5. Finding validation workflow

For each potential gap:
1. Confirm the relevant requirement and whether it applies.
2. Obtain evidence from the accountable owner.
3. Verify scope, date, authenticity, and completeness.
4. Interview or perform a process walkthrough where necessary.
5. Test a suitable sample where authorised.
6. Compare the observed condition with the assessment criterion.
7. Record factual evidence and the exact requirement not met, if any.
8. Obtain process-owner factual review without allowing management to suppress valid findings.
9. Classify the result as supported, partially supported, evidence gap, observation, improvement opportunity, or nonconformity.
10. Link confirmed issues to a corrective action and follow-up validation.

## 6. Nonconformity record template

| Field | Required information |
|---|---|
| Finding ID | NC-XXX |
| Requirement | Exact applicable clause or selected control |
| Statement of nonconformity | Concise statement of the requirement not met |
| Objective evidence | Specific records, sample, date, and observation |
| Scope | Process, system, location, and period |
| Root cause | To be determined by the organisation |
| Correction | Immediate action to address the detected issue |
| Corrective action | Action addressing the cause to prevent recurrence |
| Owner and due date | Approved accountable owner and target |
| Effectiveness review | Evidence that action worked as intended |

No NC IDs are issued in this portfolio version because no nonconformities have been verified.

## 7. Current status

| Measure | Current portfolio status |
|---|---|
| Clauses 4–10 assessed | 0 of 30 matrix entries |
| Annex A controls listed | 93 |
| Annex A controls implementation assessed | 0 of 93 |
| Evidence items listed | 34 |
| Evidence items reviewed | 0 |
| Potential gap topics recorded | 12 |
| Confirmed nonconformities | None established |
| Certification readiness conclusion | Not determined |

## 8. Conclusion

The register provides a structured evidence-validation agenda. It must not be presented as a list of confirmed deficiencies. The assessment can only move from potential gaps to evidence-based conclusions after authorised evidence collection and review.

## References
1. [ISO/IEC 27001:2022 – Information security management systems — Requirements](https://www.iso.org/standard/27001.html)
2. [ISO/IEC 27001:2022/Amd 1:2024 – Climate action changes](https://www.iso.org/standard/88435.html)
3. [ISO/IEC 27002:2022 – Information security controls guidance](https://www.iso.org/standard/75652.html)
4. [ISO/IEC 27005:2022 – Guidance on managing information security risks](https://www.iso.org/standard/80585.html)
5. [ISO/IEC 27000 – ISMS overview and vocabulary](https://www.iso.org/standard/73906.html)

Use the licensed, current standard text for formal implementation or audit work. This portfolio uses high-level paraphrased assessment criteria and does not reproduce the standard.
