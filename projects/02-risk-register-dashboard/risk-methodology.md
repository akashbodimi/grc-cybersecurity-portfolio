# Risk Methodology

## Purpose and scope

This simulated methodology provides a repeatable approach to identifying, scoring, treating and monitoring cybersecurity and technology risks for the fictional Northstar Cloud Services Pvt. Ltd. portfolio.

The scoring scale and thresholds below are illustrative assumptions for this portfolio. They are not an approved corporate risk appetite or a substitute for an organization's formally approved risk-management policy.

## 1. Risk statement

Use a business-relevant structure:

**Because of [threat or condition], [asset/process] could experience [event], resulting in [business/security impact].**

A risk statement should identify the cause or condition, the uncertain event, and the consequence.

## 2. Likelihood scale

| Score | Definition |
|---:|---|
| 1 | Rare: exceptional circumstances; not expected in normal operations. |
| 2 | Unlikely: could occur, but is not expected in most circumstances. |
| 3 | Possible: may occur occasionally; credible under normal operating conditions. |
| 4 | Likely: expected to occur in many circumstances or has occurred repeatedly. |
| 5 | Almost certain: frequent, recurring, or expected in most circumstances. |

## 3. Impact scale

| Score | Definition |
|---:|---|
| 1 | Insignificant: negligible disruption, loss, or compliance impact. |
| 2 | Minor: limited disruption or loss, managed within normal team processes. |
| 3 | Moderate: noticeable service or business impact requiring management attention. |
| 4 | Major: significant disruption, financial loss, customer impact, or regulatory concern. |
| 5 | Severe: critical business disruption, substantial loss, or serious legal/regulatory consequences. |

## 4. Risk calculation and ratings

**Risk score = Likelihood × Impact**

| Score | Rating | General treatment guidance |
|---:|---|---|
| 1–4 | Low | Monitor or address through normal operations |
| 5–9 | Moderate | Treatment plan recommended |
| 10–16 | High | Prioritized treatment and management visibility |
| 17–25 | Critical | Immediate attention / escalation |

- **Inherent risk:** likelihood × impact before considering treatment.
- **Residual risk:** likelihood × impact after considering implemented controls whose design and operating effectiveness are supported by evidence. Planned or incomplete controls must not reduce residual risk.

## 5. Treatment options

- **Mitigate:** reduce likelihood or impact through additional controls.
- **Avoid:** stop the activity creating unacceptable exposure.
- **Transfer/Share:** shift part of the financial or operational exposure through contractual or insurance mechanisms where appropriate.
- **Accept:** retain the risk within approved appetite with documented ownership and approval.

All 15 risks in this simulated register currently have the treatment **Mitigate**.

## 6. Residual risk and control effectiveness

Residual risk should reflect controls that are implemented and supported by evidence. Planned or incomplete controls must not be treated as effective controls when determining residual likelihood or impact.

For this portfolio, control effectiveness is recorded as **Not Assessed** for all 15 risks because evidence has not been supplied. Residual scores are provisional. Validate control design and operating effectiveness, including scope, period, completeness and test results, before relying on the reduction.

## 7. Treatment ownership and overdue tracking

Each risk has one accountable Risk Owner. Supporting functions are recorded separately and do not replace the accountable owner.

Treatment actions are recorded for each risk. Revised target dates remain blank until formally agreed and approved. The workbook's overdue indicator uses the revised target date when populated; otherwise it uses the original target date. Closed and Accepted risks are excluded from overdue counts.

The reporting snapshot in the workbook is 20 December 2026. At that snapshot, all 15 risk actions are overdue against their recorded original target dates. This is a simulated register status, not evidence that real remediation work was missed.

## 8. Risk acceptance and exception governance

Acceptance should be considered only after residual exposure is understood, treatment options and constraints are documented, and the exposure is assessed against formally approved risk appetite.

A documented acceptance should include:
- Risk ID and clear acceptance rationale
- Business impact, alternatives considered and compensating controls
- Accountable approver with delegated authority
- Approval date and expiry/review date
- Supporting exception or evidence reference
- Conditions, monitoring requirements and review triggers

The risk owner should not approve their own acceptance request. Approval authority must come from the organization's delegated authority matrix. Acceptance should be explicit, scoped and time-bound, and reviewed sooner if exposure or context changes.

The acceptance fields are blank for all 15 risks because no acceptance request, rationale, approval, dates or evidence were supplied. Blank fields mean not documented in this portfolio; they do not prove that no separate exception exists.

## 9. KRI monitoring

The workbook's KRI Definitions worksheet contains 15 indicators with purpose, measurement formula, proposed Green/Amber/Red thresholds, monitoring frequency, accountable owner and escalation response.

Examples include:
- Privileged accounts without recent review
- Critical vulnerabilities past SLA
- High-risk configuration findings
- Log-source coverage percentage
- Critical vendors with overdue review
- Data-access exceptions
- Successful restore-test rate
- Endpoint compliance rate
- Emergency changes as percentage of total
- Mean time to acknowledge
- Phishing simulation failure rate
- Assets without owner
- Backup job failure rate
- Overdue access reviews
- Policies overdue for review

Thresholds are proposed illustrative starting points requiring risk-owner validation and formal approval. No actual KRI readings are represented. A KRI breach is an escalation signal, not by itself proof of control failure or a security incident.

The KRI Definitions worksheet also records illustrative proposed measurement sources. Confirm the authoritative source, reporting population, extraction method, data owner and retention requirements before operational use; the listed systems are not claims of deployed tooling. For percentage-based or average-time indicators, if the denominator is zero, report N/A rather than 0% or 100%, and do not assign a Green/Amber/Red rating. Validate and document why the denominator is zero.

## 10. Evidence traceability

The Evidence Register links evidence records to Risk IDs. It captures the artifact description, evidence type, evidence owner, collection date, review status, controlled location/reference, reviewer, review dates, and the control or KRI supported.

Evidence should not be marked reviewed unless the artifact has actually been inspected. Record gaps and expiry explicitly. Evidence supports, but does not by itself establish, control effectiveness.

All 15 evidence rows currently have the status **Not Provided**. They are placeholders for future evidence collection, not evidence claims.

## 11. Data quality and workbook controls

The workbook includes:
- Unique, nonblank Risk ID validation
- Whole-number validation from 1 to 5 for likelihood and impact inputs
- Date validation for original target dates
- Optional revised target dates pending formal approval
- Formula-driven inherent risk, residual risk and overdue indicators
- Missing mandatory-field highlighting
- KRI denominator handling and proposed measurement-source guidance
- Warnings for incomplete approved acceptance records and invalid review-date sequencing

Formula-driven fields should not be overwritten manually.

## 12. Limitations and assumptions

This is a simulated portfolio exercise. The organization's actual risk appetite, delegated approval matrix, mandatory review periods, evidence repository, control-test results and operational KRI data were not provided. The scoring scale, thresholds and governance steps must be validated or replaced by an organization's approved requirements before operational use.
