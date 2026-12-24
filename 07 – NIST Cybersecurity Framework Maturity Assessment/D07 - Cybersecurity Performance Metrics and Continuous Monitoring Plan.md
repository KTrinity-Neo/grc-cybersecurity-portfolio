# D07 – Cybersecurity Performance Metrics and Continuous Monitoring Plan

**Document ID:** GRC-P07-D07  
**Project:** NIST Cybersecurity Framework Maturity Assessment  
**Organisation:** MeridianPay Financial Services Ltd.  
**Version:** 1.0  
**Status:** Draft – Portfolio Simulation

## 1. Purpose

Define a practical monitoring and measurement approach for tracking cybersecurity risk governance and management outcomes aligned to NIST CSF 2.0. Metrics should support decisions and improvement, not merely count tools, alerts or activities.

## 2. Measurement principles

- Link each measure to a business risk or Target Profile outcome.
- Define the numerator, denominator, data source, owner and reporting frequency.
- Establish a verified baseline before setting performance targets.
- Distinguish activity metrics from outcome and effectiveness measures.
- Report trends, exceptions and material limitations.
- Avoid presenting a metric as proof of compliance or maturity without supporting evidence.

## 3. Proposed metrics

| Metric ID | CSF alignment | Metric | Calculation / interpretation | Proposed owner | Frequency |
|---|---|---|---|---|---|
| KPI-01 | GV.RM / GV.OV | Critical cyber risks with approved treatment plans | Critical risks with approved plans ÷ total critical risks | GRC / Risk | Monthly |
| KPI-02 | GV.RR | Critical services with accountable owners | Critical services with named owners ÷ total critical services | Business Risk | Quarterly |
| KPI-03 | GV.SC | Critical suppliers with current assessments | Critical suppliers with in-date assessments ÷ total critical suppliers | Vendor Risk | Quarterly |
| KPI-04 | ID.AM | Reconciled asset inventory coverage | Confirmed in-scope assets recorded ÷ discovered in-scope assets | IT Asset Management | Monthly |
| KPI-05 | ID.RA | High-risk vulnerabilities remediated within SLA | High-risk vulnerabilities closed within approved SLA ÷ high-risk vulnerabilities due | Vulnerability Management | Monthly |
| KPI-06 | PR.AA | Privileged accounts reviewed | Privileged accounts reviewed within cycle ÷ total privileged accounts | IAM | Monthly |
| KPI-07 | PR.AT | Personnel completing required training | Personnel completing assigned training ÷ personnel in scope | HR / Security | Quarterly |
| KPI-08 | PR.DS | Critical data stores with verified protection controls | Critical data stores with required controls evidenced ÷ total critical data stores | Data Owners / Security | Quarterly |
| KPI-09 | DE.CM | Critical log-source coverage | Critical sources sending usable logs ÷ identified critical sources | SOC | Monthly |
| KPI-10 | DE.AE | Alert triage within approved target | Alerts triaged within target ÷ alerts requiring triage | SOC | Monthly |
| KPI-11 | RS.MA | Incident exercises completed | Exercises completed against approved annual plan | Incident Response Lead | Quarterly |
| KPI-12 | RC.RP | Critical recovery tests passed | Critical services passing agreed recovery tests ÷ critical services tested | IT Resilience | Quarterly |

Targets should be set after the baseline and risk appetite are approved. No current metric values are available in this simulation.

## 4. Monitoring cadence

| Activity | Frequency | Owner | Output |
|---|---|---|---|
| Critical alert and incident review | Daily / continuous as operationally appropriate | SOC | Triage and escalation records |
| Vulnerability and patch status review | Monthly | IT / Security | Remediation dashboard |
| Access and privileged account review | Monthly or risk-based | IAM / System Owners | Access certification records |
| Critical supplier risk review | Quarterly or after material change | Vendor Risk | Supplier reassessment record |
| Cyber risk and KPI reporting | Monthly | CISO / GRC | Management dashboard |
| Recovery and incident exercises | At least annually and after significant change, based on risk | IT Resilience / IR | Exercise reports and action tracker |
| Current / Target Profile reassessment | Annually and after material change | GRC / CISO | Updated CSF Profile |
| Independent assurance | Risk-based | Internal Audit | Audit reports and validation |

These are proposed cadences and should be tailored to business requirements, risk and applicable obligations.

## 5. Reporting model

A management dashboard should show:
- Current performance against approved targets.
- Trends over time and material deviations.
- Critical risks and overdue remediation actions.
- Coverage limitations and data-quality concerns.
- Incidents, recovery test outcomes and lessons learned.
- Supplier, cloud and identity risk indicators.
- Decisions or resources required from management.

## 6. Reassessment triggers

Update the Current and Target Profiles after:
- Introduction of a critical service or major technology platform.
- Cloud migration, major architecture change or acquisition.
- Significant cybersecurity incident or material near miss.
- Critical supplier change, compromise or service disruption.
- New legal or regulatory obligations.
- Major audit finding or control failure.
- Material change in risk appetite, threat landscape or business strategy.

## 7. Continuous improvement cycle

1. Measure performance and collect evidence.
2. Compare results with approved risk appetite and Target Profile.
3. Analyse exceptions, root causes and recurring trends.
4. Prioritise improvements and assign accountable owners.
5. Implement and validate actions.
6. Update risk records, metrics and Profiles.
7. Report progress to management and retain evidence.

## 8. Data quality and assurance

Each metric should have a documented owner, source system, calculation, scope, exclusions and validation method. Management should challenge inconsistent or incomplete data. Internal Audit or an independent reviewer may periodically validate selected metrics and reported remediation closure.

## 9. Status

This plan is proposed. No baseline metrics, monitoring cadence, targets or management reporting arrangements have been verified or approved.
