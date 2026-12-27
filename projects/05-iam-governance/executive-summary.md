# Executive Summary — IAM Governance

**Company:** Northstar Cloud Services Pvt. Ltd. (fictional)  
**Period:** Q3 2026  
**Type:** Simulated IAM governance assessment

## Objective and scope

Assess whether selected identity and access governance controls are designed and operating as expected, using simulated access reviews, JML testing, privileged-access review and SoD analysis.

The assessment covered 8 IAM controls, 12 user-access records, 9 JML events, 8 privileged accounts and 5 SoD role combinations.

## Results

| Measure | Result |
|---|---:|
| Controls in scope | 8 |
| Access review exceptions | 3 |
| JML exceptions | 1 |
| Privileged access exceptions | 1 |
| Open SoD conflicts | 3 |
| Findings | 5 |
| High-severity findings | 2 |

The three access-review exceptions comprise two access-removal decisions awaiting closure evidence (AR-005 and AR-010) and one Finance role conflict (AR-006 / SOD-001).

## Findings summary

- **IAM-F-001 — High:** Backup administrator MFA exception lacks complete formal compensating-control documentation.
- **IAM-F-002 — High:** Finance AP User and Payment Approver roles create an SoD conflict for U-1006.
- **IAM-F-003 — Medium:** One mover event exceeded the simulated access-change target window.
- **IAM-F-004 — Medium:** CRM access removal following a role change remains pending validation.
- **IAM-F-005 — Medium:** Finance AP access removal remains pending closure evidence.

SOD-002 is recorded as mitigated through second-person approval and role separation. SOD-003 and SOD-005 remain open at Medium risk; SOD-004 is recorded as a compatible role combination.

## Conclusion and next steps

The simulated IAM environment has a defined governance foundation, but access exceptions, privileged MFA evidence, JML timeliness and SoD conflicts require remediation and follow-up validation.

Findings should remain open until the relevant access change or control improvement is supported by timestamped evidence and independently validated. Owner confirmation alone is not sufficient closure evidence.

> This is a simulated educational assessment, not a real audit or certification opinion.
