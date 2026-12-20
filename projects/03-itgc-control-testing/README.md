# ITGC Control Testing — Northstar Cloud Services Pvt. Ltd.

**Project 03 | GRC & Cybersecurity Portfolio**  
**Assessment period:** Q3 2026  
**Assessment type:** Simulated internal ITGC assessment

## 1. Project Overview

This project demonstrates an end-to-end IT General Controls (ITGC) testing exercise for **Northstar Cloud Services Pvt. Ltd.**, a fictional SaaS organization.

The objective is to assess the design and simulated operating effectiveness of selected ITGCs, document supporting evidence, identify control exceptions, record findings and track remediation actions.

The project covers logical access, privileged access, change management, backup and recovery, IT operations, authentication, access-population reconciliation and CI/CD deployment traceability.

> **Portfolio disclosure:** This is a synthetic educational exercise. No real organization, production environment, client engagement or audit evidence is involved.

## 2. Assessment Scope

| Attribute | Details |
|---|---|
| Organization | Northstar Cloud Services Pvt. Ltd. (fictional) |
| Assessment period | Q3 2026 |
| Controls in scope | 12 |
| Test procedures | 24 (12 ToD and 12 ToE) |
| Evidence index | 12 synthetic evidence items |
| Findings | 4 |
| Testing methods | Test of Design (ToD) and Test of Effectiveness (ToE) |

### Control inventory

| Control ID | Control area | ToD | ToE | Overall |
|---|---|---|---|---|
| ITGC-01 | New access authorization | Pass | Pass | Pass |
| ITGC-02 | Periodic user access review | Pass | Fail | Fail |
| ITGC-03 | Leaver access disablement | Pass | Pass | Pass |
| ITGC-04 | Privileged access | Pass | Fail | Fail |
| ITGC-05 | Production change management | Pass | Pass | Pass |
| ITGC-06 | Emergency change management | Pass | Fail | Fail |
| ITGC-07 | Backup and recovery | Pass | Pass | Pass |
| ITGC-08 | IT operations / job monitoring | Pass | Pass | Pass |
| ITGC-09 | Password and authentication | Pass | Pass | Pass |
| ITGC-10 | Segregation of Duties | Fail | Fail | Fail |
| ITGC-11 | Access population reconciliation | Pass | Pass | Pass |
| ITGC-12 | CI/CD deployment traceability | Pass | Pass | Pass |

## 3. Testing Methodology

The testing workpapers follow this structure:

**Control → Risk → Control Objective → Population → Sample → Evidence → Test Procedure → Result → Exception → Conclusion**

### Test of Design (ToD)

ToD evaluates whether the documented control is appropriately designed to address the stated risk. Procedures inspect policy requirements, control ownership, frequency, approvals, escalation, exception handling and evidence retention.

### Test of Effectiveness (ToE)

ToE evaluates whether the control operated as designed within the simulated assessment period. Procedures inspect the defined population, selected samples, evidence, timestamps, approvals, exception handling and documented outcomes.

### Sampling

The workpaper uses judgmental, random, full-population and risk-based sampling. The selection approach and rationale are recorded in the test procedure register. Sample sizes are illustrative portfolio choices, not universal audit standards.

## 4. Assessment Results

### Control-level results

| Result | Count |
|---|---:|
| Pass | 8 |
| Fail | 4 |
| Total controls | 12 |

A control passes only when both its ToD and ToE procedures pass. A failed ToD or ToE procedure results in an overall control failure.

### Test-procedure results

| Result | Count |
|---|---:|
| Pass | 19 |
| Fail | 5 |
| Total procedures | 24 |

All 12 controls have both ToD and ToE procedures documented. Procedure-level outcomes and control-level conclusions are reported separately in the workbook dashboard.

## 5. Key Findings

| Finding ID | Control | Severity | Observation |
|---|---|---|---|
| FND-01 | ITGC-02 — Periodic access review | High | Two stale permissions remained open beyond the remediation target date. |
| FND-02 | ITGC-04 — Privileged access | High | One privileged account lacked current review evidence. |
| FND-03 | ITGC-06 — Emergency change | Medium | One emergency change lacked documented post-implementation review evidence. |
| FND-04 | ITGC-10 — Segregation of Duties | Medium | The SoD exception lifecycle lacked complete approval, compensating-control, expiry and escalation requirements; two sampled conflicts lacked complete exception evidence. |

### Remediation position

Four remediation actions are linked to the four findings. As of **20 December 2026**, all four target dates have passed and all four actions remain unvalidated. ACT-01 is recorded as *In Progress* and overdue; ACT-02 through ACT-04 are overdue. No action is represented as closed.

Remediation closure requires implementation evidence and independent validation or retesting against the documented closure criteria. The workbook retains the original target dates and calculates overdue status dynamically.

## 6. Evidence Management

The Evidence Index contains EV-01 through EV-12 and links each evidence item to the related control and test procedures. Each item records evidence type, period, preparer/provider, reviewer, review date, assessment, synthetic label and sample details.

Evidence is assessed for relevance, reliability, completeness, accuracy and timeliness. Evidence availability is not treated as proof of control effectiveness; the test conclusion is based on the procedure and the evidence inspected.

**All evidence is synthetic and explicitly labeled for portfolio demonstration.**

## 7. Workbook Structure

The main Excel workpaper contains eight worksheets:

| Worksheet | Purpose |
|---|---|
| Overview | Assessment background, scope and methodology |
| Control Matrix | Control descriptions, risk, ownership, ToD/ToE and overall results |
| ITGC Testing | 24 test procedures, populations, samples, rationale, evidence and conclusions |
| Findings | Conditions, criteria, root causes, impacts, recommendations and traceability |
| Remediation | Action owners, target dates, evidence requirements, validation and overdue tracking |
| Evidence Index | Evidence references, quality assessment and sample traceability |
| Dashboard | Formula-driven management metrics and management focus |
| Lists | Controlled values used by dropdown validations |

## 8. Deliverables

- [Excel ITGC Control Testing Workpaper](./ITGC_Control_Testing_Workpaper_Northstar.xlsx)
- [ITGC Control Matrix](./deliverables/ITGC_Control_Matrix.csv)
- [ITGC Test Procedures — ToD and ToE](./deliverables/ITGC_Test_Procedures.csv)
- [Evidence Index](./deliverables/Evidence_Index.csv)
- [Findings Log](./deliverables/Findings_Log.csv)
- [Remediation Tracker](./deliverables/Remediation_Tracker.csv)
- [Executive Audit Summary](./deliverables/Executive_Audit_Summary.md)
- [Sample Workpaper — ITGC-03 Leaver Access](./deliverables/Sample_Workpaper_ITGC-03_Leaver_Access.md)
- [Sample Workpaper — ITGC-05 Production Change Approval](./deliverables/Sample_Workpaper_ITGC-05_Production_Change_Approval.md)

The CSV and Markdown deliverables are companion exports and summaries of the Excel workpaper. Where a metric is formula-driven in Excel, the exported snapshot reflects the workbook values at the time of export.

## 9. Skills Demonstrated

- IT General Controls (ITGC) assessment
- IT audit planning and control testing
- Test of Design (ToD) and Test of Effectiveness (ToE)
- Logical and privileged access controls
- Change management and emergency change controls
- Backup, recovery and IT operations controls
- Audit sampling and population assessment
- Evidence evaluation and traceability
- Segregation of Duties (SoD)
- Findings, root-cause analysis and remediation tracking
- Excel-based audit workpapers and management dashboards

## 10. Disclaimer

Northstar Cloud Services Pvt. Ltd. is fictional. All populations, samples, identifiers, evidence extracts, test outcomes, findings and remediation details are synthetic and created solely for educational and portfolio demonstration purposes. This project is not a real audit, client engagement, independent assurance opinion or certification assessment.