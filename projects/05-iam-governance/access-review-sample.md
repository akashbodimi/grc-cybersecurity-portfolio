# Sample Workpaper — Periodic Access Review

> Simulated Q3 2026 portfolio assessment. All identities and evidence are fictional.

## Objective

Determine whether sampled application access was reviewed by an authorized owner, whether retain/remove decisions were documented, and whether exceptions were followed through to evidence-backed closure.

## Population

12 user-access records across CRM, ITSM and Finance.

## Test procedure

1. Confirm the population source and review period.
2. Confirm each sampled user and assigned role.
3. Verify the application owner's decision.
4. Trace removal or modification decisions to supporting evidence.
5. Identify role conflicts and exceptions requiring follow-up validation.

## Results

- **9 records:** Retain / Pass.
- **3 records:** Exception.

| Review ID | User | System | Result | Observation |
|---|---|---|---|---|
| AR-005 | U-1005 | Finance | Exception | AP access marked for removal; closure evidence pending. |
| AR-006 | U-1006 | Finance | Exception | AP User + Payment Approver combination conflicts with SOD-001; remove payment-approval role and validate independent approval. |
| AR-010 | U-1010 | CRM | Exception | Access marked for removal after role change; removal validation pending. |

## Conclusion

The sample shows that periodic review decisions were recorded, but three exceptions require follow-through. Owner decisions alone are not sufficient closure evidence. The removal or role-change action should be supported by a timestamped IAM record and independently validated before the related finding is closed.
