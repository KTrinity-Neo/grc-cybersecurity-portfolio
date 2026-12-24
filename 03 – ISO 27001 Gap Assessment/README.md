# ISO 27001 Gap Assessment

**Organisation:** MeridianPay Financial Services Ltd.  
**Project:** ISO 27001 Gap Assessment  
**Portfolio status:** D01–D08 prepared as a simulated, evidence-led assessment exercise  
**Version:** 1.0

> **Project context:** This is a simulated portfolio case study using the organisation introduced in Projects 01 and 02. No real ISMS, policies, systems, records, or personnel have been independently assessed. All control and clause statuses remain **Not Assessed** unless evidence is later supplied and evaluated. This project is not a certification audit or a declaration of ISO/IEC 27001 conformity.

## Project objective

Demonstrate how an organisation can plan an ISO/IEC 27001:2022 gap assessment, define an ISMS scope, review Clauses 4–10, establish a preliminary Annex A Statement of Applicability working register, identify evidence requirements, document potential gaps, and develop a prioritised improvement roadmap.

The assessment reference is **ISO/IEC 27001:2022 together with Amendment 1:2024**. Amendment 1 adds the need to determine whether climate change is a relevant issue under Clause 4.1 and recognises that interested parties may have climate-related requirements under Clause 4.2.

## ISMS Assessment and Improvement Cycle

The gap assessment reviews the ISMS requirements and applicable controls, evaluates evidence, records potential gaps, and feeds improvement actions back into the management system. The PDCA cycle is a useful management-system model; it is not a substitute for the detailed requirements of ISO/IEC 27001.

```mermaid
flowchart TD
    A[PLAN: Context, scope, risks and objectives] --> B[DO: Implement ISMS processes and controls]
    B --> C[CHECK: Monitor, measure, audit and review]
    C --> D[ACT: Correct and improve]
    D --> A
    E[Clauses 4–10 assessment] --> F[Annex A control applicability and SoA]
    F --> G[Evidence review]
    G --> H[Potential gap analysis]
    H --> I[Improvement roadmap]
    I --> D
```

## Deliverables

| ID | Document | Purpose |
|---|---|---|
| D01 | [Project Charter and Assessment Methodology](D01%20-%20Project%20Charter%20and%20Assessment%20Methodology.md) | Defines objectives, scope, criteria, roles, method, and limitations. |
| D02 | [ISMS Context, Scope and Interested Parties](D02%20-%20ISMS%20Context%2C%20Scope%20and%20Interested%20Parties.md) | Establishes the proposed ISMS context, boundaries, dependencies, and stakeholder requirements. |
| D03 | [ISO 27001 Clauses 4–10 Requirements Assessment](D03%20-%20ISO%2027001%20Clauses%204%E2%80%9310%20Requirements%20Assessment.md) | Provides a clause-by-clause assessment and evidence checklist. |
| D04 | [Annex A Control Applicability and SoA Register](D04%20-%20Annex%20A%20Control%20Applicability%20and%20SoA%20Register.md) | Lists all 93 Annex A controls in a preliminary Statement of Applicability working register. |
| D05 | [ISMS Evidence Request and Assessment Matrix](D05%20-%20ISMS%20Evidence%20Request%20and%20Assessment%20Matrix.md) | Identifies evidence required to validate clauses and controls. |
| D06 | [Potential Gap Register and Assessment Analysis](D06%20-%20Potential%20Gap%20Register%20and%20Assessment%20Analysis.md) | Records evidence-validation topics without presenting assumptions as confirmed nonconformities. |
| D07 | [ISMS Improvement and Remediation Roadmap](D07%20-%20ISMS%20Improvement%20and%20Remediation%20Roadmap.md) | Proposes actions, owners, priorities, dependencies, and closure evidence. |
| D08 | [Gap Assessment Report and Closure Plan](D08%20-%20Gap%20Assessment%20Report%20and%20Closure%20Plan.md) | Consolidates methodology, status, limitations, management decisions, and next steps. |

## Assessment principles

- Clauses 4–10 contain the ISMS requirements against which conformity is evaluated.
- Annex A is a reference set of controls used during risk treatment; it is not a requirement to implement every listed control indiscriminately.
- Control selection must be justified through risk treatment and documented in the Statement of Applicability (SoA).
- A control can only be rated implemented or effective after suitable evidence has been reviewed.
- Missing evidence is an evidence gap; it is not, by itself, proof that a control does not exist.
- No conformity, certification readiness, or verified nonconformity is claimed in this simulation.

## Reading order

Read D01 through D08 in numerical order. The documents share clause references, Annex A control IDs, evidence IDs, potential gap IDs, and improvement action IDs.

## Reference edition

The assessment basis is ISO/IEC 27001:2022 and Amendment 1:2024. The amendment requires the organisation to determine whether climate change is a relevant issue and notes that interested parties may have climate-related requirements.

## References
1. [ISO/IEC 27001:2022 – Information security management systems — Requirements](https://www.iso.org/standard/27001.html)
2. [ISO/IEC 27001:2022/Amd 1:2024 – Climate action changes](https://www.iso.org/standard/88435.html)
3. [ISO/IEC 27002:2022 – Information security controls guidance](https://www.iso.org/standard/75652.html)
4. [ISO/IEC 27005:2022 – Guidance on managing information security risks](https://www.iso.org/standard/80585.html)
5. [ISO/IEC 27000 – ISMS overview and vocabulary](https://www.iso.org/standard/73906.html)

Use the licensed, current standard text for formal implementation or audit work. This portfolio uses high-level paraphrased assessment criteria and does not reproduce the standard.
