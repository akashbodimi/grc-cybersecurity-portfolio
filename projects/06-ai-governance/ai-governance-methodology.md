# AI Governance Methodology

> Simulated portfolio methodology for Northstar Cloud Services Pvt. Ltd.  
> Assessment snapshot: Q3 2026

## Objective

Establish a practical governance lifecycle for AI systems covering inventory, context, risk assessment, controls, evaluation, human oversight, third-party dependencies, monitoring and incident response.

## AI RMF Structure

NIST AI RMF 1.0 uses four core functions:

**GOVERN → MAP → MEASURE → MANAGE**

Govern is cross-cutting. The portfolio uses these functions to organize governance activities, evidence and control ownership rather than treating them as a rigid checklist.

The NIST AI RMF Generative AI Profile is used as a supplementary reference for relevant generative-AI use cases; it is not treated as a control profile for every AI system in the inventory.

## Governance Lifecycle

**Intake → Inventory → Use-Case Screening → Risk Assessment → Impact Assessment → Control Design → Validation → Approval → Deployment → Monitoring → Reassessment**

## Risk Scoring

For portfolio prioritisation:

**Risk Score = Impact (1–5) × Likelihood (1–5)**

| Score | Tier |
|---:|---|
| 1–5 | Low |
| 6–11 | Medium |
| 12–19 | High |
| 20–25 | Critical |

This is an internal scoring method, not a statutory or regulatory formula. The scoring thresholds are illustrative and are used consistently in the Risk Register.

Business criticality is a separate inventory attribute. It is not used as a proxy for inherent risk. For each AI system, the inventory's **Highest Linked Inherent Risk Score** is calculated as the maximum Impact × Likelihood score among the risks linked to that AI ID in the Risk Register. This is a summary of the linked risk register entries, not a separate risk assessment.

## AI-Specific Review Areas

- Purpose and intended use
- Affected people and stakeholders
- Data quality, provenance and minimisation
- Model performance and limitations
- Bias / fairness and potential discriminatory impact
- Explainability / transparency needs
- Human oversight and override
- Security and misuse
- Privacy and confidentiality
- Third-party / GPAI provider risk
- Model and version change management
- Post-deployment monitoring
- Incident and issue handling
- Retention and evidence
- Applicable regulatory requirements

## Evidence and Control Assessment

Evidence status (Received, Partial or Missing) describes whether an artifact is available and sufficiently complete for review. It is not the same as control design or operating effectiveness. Control results must be based on the relevant control objective, the evidence inspected and the testing performed.

Where a finding identifies an operating gap, the related control's operating result and finding reference should agree. In this assessment, AI-GOV-09 is rated **Needs Improvement** because the monitoring plan and reassessment triggers exist but completed drift-trigger test evidence is not retained; this is linked to finding AI-F-006.

## Regulatory Screening

The portfolio screens EU AI Act applicability by use case rather than assuming that every AI system is treated the same. The screening is a preliminary, simulated snapshot and is not a legal applicability determination. Legal and regulatory requirements can change and depend on the facts of the use case; qualified reviewers should verify current requirements before real deployment.

## Snapshot and Important Limitation

This project represents a simulated Q3 2026 assessment snapshot. Remediation target dates are scenario dates from 2026, and the statuses are illustrative snapshot values rather than live/current operational status.

This project is educational portfolio work. It does not constitute legal advice, a conformity assessment, an audit opinion, certification or a statement of compliance.
