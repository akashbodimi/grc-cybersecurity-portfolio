# TPRM Methodology — Northstar Cloud Services

> Simulated portfolio methodology. No real vendor or customer data is used.

## Purpose

This methodology demonstrates a practical Third-Party Risk Management (TPRM) process for technology vendors used by a fictional SaaS company.

## Lifecycle

**Vendor Intake → Inherent Risk Tiering → Due Diligence → Evidence Review → Findings → Remediation → Residual Risk → Approval / Exception → Ongoing Monitoring → Reassessment**

## Inherent Risk Tiering

Assess each vendor across five inherent-risk factors using a 1–5 scale. Score the exposure before considering the vendor's controls. Use the factor-specific anchors below; assign an intermediate score only where the documented exposure falls between the stated descriptions.

### General 1–5 scale

| Score | Rating | General interpretation |
|---:|---|---|
| 1 | Very Low | Negligible exposure; limited or no meaningful impact |
| 2 | Low | Limited exposure; impact is contained and manageable |
| 3 | Moderate | Meaningful exposure requiring standard safeguards |
| 4 | High | Significant exposure requiring enhanced safeguards |
| 5 | Very High | Severe or extensive exposure with potentially material impact |

### Factor-specific scoring anchors

| Factor | 1 — Very Low | 2 — Low | 3 — Moderate | 4 — High | 5 — Very High |
|---|---|---|---|---|---|
| Data Sensitivity | No confidential or customer data; public information only | Limited internal business data | Confidential business data or limited personal data | Sensitive personal, financial, or operational data at meaningful scale | Highly sensitive or regulated data; large-scale personal data; credentials, security telemetry, or critical production data |
| Access / Integration | No system access or connectivity | Limited, isolated, read-only, or manual access | Scoped application integration or standard user access | Privileged access, production integration, or broad connectivity | Broad administrative/control-plane access, critical production connectivity, or ability to affect multiple systems |
| Business Criticality | Convenience service; no material operational impact | Short disruption is tolerable; simple workaround exists | Material process impact, but service disruption is recoverable | Material impact on important operations or customer commitments | Threatens critical services, safety, material operations, or enterprise continuity |
| Regulatory Exposure | No meaningful regulated-data or contractual compliance exposure | Limited contractual obligations or low regulatory relevance | Applicable privacy/security obligations with bounded scope | Significant regulated data, cross-border, audit, or contractual obligations | Extensive/high-impact regulated data, critical regulatory obligations, or material enforcement exposure |
| Concentration / Dependency | Easily replaceable; no meaningful dependency | Several alternatives; low switching effort | Some switching effort or operational dependency | Limited alternatives, material switching effort, or significant dependency | Single/critical provider, difficult exit, high concentration, or severe lock-in |

**Inherent Risk Score = sum of the five factor scores.** Minimum 5; maximum 25. Each factor is equally weighted.

| Score | Tier | Minimum treatment expectation |
|---:|---|---|
| 5–9 | Low | Light-touch review, baseline checks, and periodic reassessment |
| 10–16 | Medium | Standard due diligence; review evidence and track identified gaps |
| 17–21 | High | Enhanced due diligence, remediation tracking, named risk owner, and approval before onboarding or material change |
| 22–25 | Critical | Senior risk acceptance, enhanced monitoring, and explicit restrictions/approval before production access or sensitive-data processing |

Record a short, evidence-based rationale for every factor. The inherent score represents exposure before considering the vendor's controls. Do not lower inherent scores based on control evidence; control effectiveness is considered during residual scoring.

## Due Diligence

High and Critical vendors receive enhanced review. Evidence may include:

- Security certifications and assurance reports
- Security policies
- Penetration-test summary
- Vulnerability-management process
- Identity and privileged-access controls
- Encryption and key-management practices
- Incident-response and breach-notification process
- Business continuity and disaster recovery
- Privacy terms and data-processing terms
- Subprocessor inventory and change-notification terms
- Data retention and secure deletion
- Secure SDLC / change management

A questionnaire response is an assertion, not proof. Evidence must be current, relevant to the service in scope, and sufficiently detailed to support the control conclusion. Record evidence limitations and follow-up actions.

## Findings and Evidence-Gap Treatment

Create a formal finding when a control is absent, ineffective, or a material control assertion cannot be substantiated and the resulting exposure requires tracked risk treatment. Each finding must have a unique ID, severity, owner, action, target date, success measure, and validation method.

A missing document does not automatically prove that the underlying control is absent. Where the control may exist but evidence is unavailable, describe the issue as an **evidence gap** and state that the control could not be validated. Do not describe an unverified control as effective.

Lower-impact evidence requests may remain in the evidence follow-up log rather than becoming formal findings. The reviewer must document the disposition so that every partial or missing questionnaire response is accounted for.

## Residual Risk Scoring

Residual risk is scored using the **same five risk factors and 1–5 scale** used for inherent risk, but each factor is reassessed after considering the design and demonstrated effectiveness of relevant controls.

**Residual Risk Score = sum of the five post-control factor scores.**

Apply these rules:

1. Start with the inherent factor scores and reassess each factor individually.
2. Reduce a factor only where a control demonstrably reduces that specific exposure. Record the control, evidence ID, reviewer conclusion, and reason for the revised score.
3. Do not reduce a score solely because a questionnaire answer is “Yes”, a policy exists, or a certificate was supplied. Consider scope, currency, exceptions, and whether the evidence covers the service and control in question.
4. Keep the factor unchanged where evidence is missing, insufficient, or not applicable to reducing that exposure. An open finding does not automatically add points; it limits or prevents a control-based reduction for the affected factor.
5. Do not apply a blanket deduction for a vendor's overall control strength. The five post-control factor scores must be visible and independently explainable.
6. Where a score cannot yet be supported, mark it **provisional / pending validation** rather than presenting it as a completed residual assessment.

Use the same tier thresholds for residual risk:

| Score | Residual tier |
|---:|---|
| 5–9 | Low |
| 10–16 | Medium |
| 17–21 | High |
| 22–25 | Critical |

The residual score is not necessarily lower than the inherent score. Effective controls may reduce exposure, but unresolved or unverified controls may leave the score unchanged. Record residual risk acceptance separately from the vendor's remediation commitment.

### Decision and approval guidance

- **Low:** acceptable with routine monitoring and standard contractual safeguards.
- **Medium:** approval by the designated risk owner with tracked improvement actions.
- **High:** documented management approval, remediation plan, accountable owner, and defined restrictions where needed.
- **Critical:** do not onboard or permit the relevant processing/access until risk treatment and explicit authorized approval are documented.

Approval must consider the service's business need, data and access scope, open findings, contractual protections, compensating controls, and the organization's risk appetite. Conditional approval must state exactly what is permitted, what is prohibited, who accepts the risk, and the conditions and deadlines for unrestricted use.

## Reassessment and Monitoring

Suggested cadence for this simulation:

- Critical / High: at least annually and upon material change
- Medium: periodic reassessment based on risk
- Low: lighter-touch review based on service and change profile

Material changes include major incidents, new subprocessors, significant architecture changes, acquisition/merger events, new regulated data processing, or major control failures. Reassess earlier when a material finding is overdue or evidence supporting a key control expires.

## Current case-study scoring outcome

The BluePeak residual assessment is documented in the Excel workbook's **Residual Scoring** sheet. Its five post-control factor scores are 5, 5, 5, 4 and 4, for a total of **23/25 — Critical**.

No factor reduction is supported by the evidence currently available. The previous 18/25 score was generated by applying a blanket five-point deduction and has been withdrawn because that approach conflicts with this methodology.

Residual scores for the other vendors remain pending until their five post-control factor scores and evidence-linked rationales are documented. Do not apply automatic deductions based on overall control strength.

For BluePeak, the current decision is restricted sandbox testing only with synthetic data and no production connectivity. Production access and real customer-data processing require completion of critical risk treatment and explicit authorized approval.