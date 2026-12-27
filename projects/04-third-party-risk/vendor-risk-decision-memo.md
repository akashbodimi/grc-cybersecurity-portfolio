# Vendor Risk Decision Memo — BluePeak Cloud Monitoring

> Simulated portfolio artifact. BluePeak Cloud Monitoring is fictional.

## Decision Context

Northstar Cloud Services is considering BluePeak Cloud Monitoring for centralized monitoring and alerting. The service would receive security telemetry and connect to production systems through APIs and administrative integration.

## Inherent Risk

The vendor scored **23/25 (Critical)** before considering control evidence.

| Factor | Score | Rationale |
|---|---:|---|
| Data Sensitivity | 5 | Security telemetry and potentially sensitive operational information |
| Access / Integration | 5 | Production integrations and administrative paths |
| Business Criticality | 5 | Monitoring availability affects incident detection and response |
| Regulatory Exposure | 4 | Contractual and privacy obligations may apply |
| Concentration / Dependency | 4 | Material operational dependency once integrated |
| **Total** | **23** | **Critical** |

## Due Diligence Outcome

Evidence supports several baseline practices, including governance, access governance, vulnerability management, incident response, continuity and privacy contracting.

Five formal findings remain open:

- Admin MFA evidence is incomplete.
- Current penetration-test evidence is not supplied.
- Subprocessor notification process is not fully evidenced.
- Secure deletion evidence is missing.
- Customer data retention periods applicable to Northstar are not sufficiently defined.

Two further partial questionnaire responses — key management and fourth-party risk — remain tracked as evidence follow-ups rather than formal findings. They should be escalated if follow-up evidence is not supplied or identifies a material weakness.

## Residual Risk Assessment

Residual risk has been reassessed using the same five factors as the inherent assessment. The workbook's **Residual Scoring** sheet records the control/evidence considered, reviewer conclusion and rationale for each factor.

| Factor | Inherent | Post-control | Rationale |
|---|---:|---:|---|
| Data Sensitivity | 5 | 5 | Data sensitivity remains unchanged; encryption and contractual safeguards do not change the sensitivity classification. |
| Access / Integration | 5 | 5 | Production integration and administrative paths remain; admin MFA configuration evidence is incomplete. |
| Business Criticality | 5 | 5 | IR and BCP/DR evidence supports preparedness but does not change the business impact of losing the monitoring service. |
| Regulatory Exposure | 4 | 4 | DPA and assurance evidence support baseline governance, but retention, deletion and subprocessor gaps remain. |
| Concentration / Dependency | 4 | 4 | No tested exit, replacement or concentration-mitigation evidence supports a reduction. |
| **Total** | **23** | **23** | **Critical** |

No factor reduction is supported by the current evidence. The previous 18/25 residual score was produced by a blanket deduction and has been withdrawn. The revised **23/25 — Critical** score is the evidence-supported result under the documented scoring methodology.

Residual scores for the other vendors remain pending because their factor-level post-control assessments have not been documented. No automatic deductions are applied to them.

## Portfolio Decision

**Restricted sandbox evaluation only; no production onboarding or processing.**

The simulated recommendation is to permit limited sandbox testing only where synthetic data is used and there is no production connectivity, privileged production access or real customer-data processing. Production access and processing remain prohibited until critical risk treatment is completed and explicit authorized approval is documented.

This restriction is consistent with the Critical-risk decision guidance in the methodology. It avoids describing the vendor as approved for production while the critical residual risk remains unresolved.

## Required Conditions

1. Obtain independent or configuration evidence for privileged administrator MFA.
2. Obtain secure deletion procedure and representative deletion attestation.
3. Obtain defined retention periods for Northstar data by relevant data category.
4. Close medium-risk assurance and subprocessor governance items within the remediation target dates.
5. Resolve the key-management and fourth-party evidence follow-ups, or document a risk-based disposition if evidence remains unavailable.
6. Reassess all five residual factors after remediation evidence is validated.
7. Obtain documented approval from the authorized risk owner before enabling production access or real customer-data processing.

## Ongoing Monitoring

Monitor for:

- Security incidents or material breaches
- Major changes in service architecture
- New or changed subprocessors
- Material changes to data processing
- Expiry of assurance reports/certifications
- Repeated remediation slippage
- Changes to key-management practices and critical fourth-party dependencies

## Final Note

No statement in this memo represents an approval of a real vendor. All organizations, evidence, findings and decisions are fictional.