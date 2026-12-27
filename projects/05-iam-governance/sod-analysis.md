# Sample SoD Analysis — Finance & ITSM

> Simulated Q3 2026 portfolio analysis. All users, role assignments and evidence are fictional.

## Objective

Identify role combinations that could allow one person to initiate, approve, administer or implement an activity without sufficient independent oversight.

## Identified role combinations

| Conflict | User | Roles | Risk | Status | Treatment |
|---|---|---|---|---|---|
| SOD-001 | U-1006 | AP User + Payment Approver | High | Open | Remove payment-approval role and assign independent approver. |
| SOD-002 | U-1014 | Vendor Master Admin + Payment Approver | High | Mitigated | Second-person approval and role separation. |
| SOD-003 | U-1015 | Change Implementer + Change Approver | Medium | Open | Separate production change approver. |
| SOD-004 | U-1016 | Reporting User + AP User | Low | No Conflict | Compatible combination; no incompatible access identified. |
| SOD-005 | U-1017 | Admin Support + Change Approver | Medium | Open | Review role necessity and add secondary approval. |

## Interpretation

Five role combinations were reviewed: three remain open, one is recorded as mitigated, and one is compatible. The two High-risk combinations are SOD-001 (Open) and SOD-002 (Mitigated).

Not every role overlap is automatically unacceptable. A business exception should have documented rationale, appropriate approval, effective compensating controls and periodic review. Mitigation must be supported by evidence and should not be treated as equivalent to removing the underlying conflict.

## Link to access review and findings

SOD-001 relates to user U-1006 and is also recorded in access review AR-006. It is tracked as High finding IAM-F-002 and remediation action RA-IAM-002. SOD-003 and SOD-005 remain open Medium-risk conflicts and should continue to be monitored.

> The analysis demonstrates an identification and treatment process; it does not assert that every role overlap is universally prohibited.
