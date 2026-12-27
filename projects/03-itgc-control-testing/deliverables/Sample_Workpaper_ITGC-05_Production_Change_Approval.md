# Sample Workpaper — ITGC-05 Production Change Approval

> **Synthetic Evidence — Created for educational and portfolio demonstration purposes. Not obtained from a real organization or production environment.**

## Control details

- **Control ID:** ITGC-05
- **Domain:** Change Management
- **Control owner:** Engineering Manager
- **Frequency:** Per production change
- **Control objective:** Ensure production changes are authorized, tested and traceable before deployment.
- **Risk:** Unauthorized or untested changes may disrupt production services or weaken the control environment.

## Test objective and approach

The assessment evaluates the design of the production change workflow and whether sampled production changes contained required approval, testing and deployment evidence.

### Test of Design (ToD) — TST-12

- **Population:** One production change-management procedure / workflow baseline.
- **Sample:** One procedure.
- **Selection:** Judgmental.
- **Procedure:** Inspect the policy and workflow for a change ticket, risk assessment, authorized approval, test evidence and deployment record requirements.
- **Result:** Pass.
- **Conclusion:** The procedure and workflow require a change ticket, risk assessment, authorized approval, test evidence and deployment record.

### Test of Effectiveness (ToE) — TST-08

- **Population:** 42 simulated production changes during Q3 2026.
- **Sample:** Six production changes.
- **Selection:** Random.
- **Procedure:** Inspect each selected change for a ticket, approval before implementation, testing evidence and a deployment record.
- **Evidence:** Simulated production change tickets, test records and change policy, indexed as EV-05.

| Sample ID | Change description | Approval timing | Test / deployment evidence | Result |
|---|---|---|---|---|
| CHG-104 | Application patch | Before deployment | Present | Pass |
| CHG-109 | Firewall rule update | Before deployment | Present | Pass |
| CHG-117 | OS upgrade | Before deployment | Present | Pass |
| CHG-123 | Database configuration | Before deployment | Present | Pass |
| CHG-131 | Network maintenance | Before deployment | Present | Pass |
| CHG-140 | IAM connector update | Before deployment | Present | Pass |

**ToE result:** Pass — 6 of 6 sampled changes met the documented approval, testing and deployment criteria.

## Overall conclusion

**Control result: Pass.** Both the design and operating-effectiveness procedures passed for the simulated sample reviewed. This conclusion is limited to the synthetic population and sample described above.

## Traceability

- Control Matrix: ITGC-05
- Test procedures: TST-08 and TST-12
- Evidence Index: EV-05
