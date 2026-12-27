# Executive Summary — ITGC Control Testing

**Organization:** Northstar Cloud Services Pvt. Ltd. (fictional)  
**Assessment period:** Q3 2026  
**Assessment type:** Simulated internal ITGC assessment  
**Reporting snapshot:** 20 December 2026  

## Executive overview

This portfolio exercise evaluates 12 IT General Controls across logical access, privileged access, change management, backup and recovery, IT operations, authentication, access-population reconciliation and CI/CD deployment traceability. Each control has a Test of Design (ToD) and Test of Effectiveness (ToE) procedure, resulting in 24 documented test procedures.

All control areas have both ToD and ToE procedures documented. Control-level conclusions are derived from the two procedure results: a control fails if either procedure fails and passes only when both procedures pass.

## Results

### Control-level results

| Result | Controls |
|---|---:|
| Pass | 8 |
| Fail | 4 |
| Total in scope | 12 |

### Test-procedure results

| Result | Procedures |
|---|---:|
| Pass | 19 |
| Fail | 5 |
| Total procedures | 24 |

### Findings by severity

| Severity | Findings |
|---|---:|
| High | 2 |
| Medium | 2 |
| Total | 4 |

## Key findings

| Finding | Control | Severity | Observation |
|---|---|---|---|
| FND-01 | ITGC-02 — Periodic access review | High | Two stale permissions remained open beyond the remediation target date. |
| FND-02 | ITGC-04 — Privileged access | High | One privileged account lacked current review evidence. |
| FND-03 | ITGC-06 — Emergency change | Medium | One emergency change lacked documented post-implementation review evidence. |
| FND-04 | ITGC-10 — Segregation of Duties | Medium | The SoD exception lifecycle lacked complete approval, compensating-control, expiry and escalation requirements; two sampled conflicts lacked complete exception evidence. |

## Remediation position

Four remediation actions are linked to the four findings. As of 20 December 2026, all four target dates have passed and all four actions remain unvalidated. ACT-01 is recorded as In Progress and is overdue; ACT-02 through ACT-04 are overdue. No action is represented as closed. The workbook retains the original target dates and calculates current overdue status dynamically.

Closure requires implementation evidence and independent validation or retesting against the stated success criteria.

## Evidence and methodology

Evidence items EV-01 through EV-12 are mapped to the 24 test procedures. Evidence quality and assessment fields distinguish complete/sufficient support from incomplete evidence or exceptions. Sampling includes random, judgmental, full-population and risk-based approaches, selected according to the nature of the control and the illustrative population.

## Management focus

1. Resolve and formally disposition overdue access-review exceptions.
2. Restore complete privileged-access review evidence and reviewer attestation.
3. Enforce and evidence emergency-change post-implementation reviews.
4. Establish a complete SoD exception lifecycle with approval, compensating controls, expiry and escalation.
5. Require independent validation before remediation closure.

> **Portfolio disclaimer:** Northstar Cloud Services Pvt. Ltd. is fictional. Populations, samples, identifiers, evidence extracts, control outcomes and findings are synthetic and created solely for educational and portfolio demonstration. This is not a real audit, client engagement, assurance opinion or certification assessment.