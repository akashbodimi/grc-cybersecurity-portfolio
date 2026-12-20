# Sample Workpaper — ITGC-03 Leaver Access Disablement (JML)

> **Synthetic Evidence — Created for educational and portfolio demonstration purposes. Not obtained from a real organization or production environment.**

## Control details

- **Control ID:** ITGC-03
- **Domain:** Logical Access
- **Control owner:** IAM Lead
- **Frequency:** Per termination event
- **Control objective:** Ensure access is disabled promptly when an employee leaves the organization.
- **Risk:** Terminated users may retain access to business systems after their employment ends.

## Test objective and approach

The assessment considers whether the leaver process is appropriately designed and whether sampled leaver accounts were disabled within the defined 24-hour SLA.

### Test of Design (ToD) — TST-11

- **Population:** One leaver-management procedure / process baseline.
- **Sample:** One procedure.
- **Selection:** Judgmental.
- **Procedure:** Inspect the leaver-management procedure for an HR termination trigger, accountable IAM ownership, disablement SLA, escalation and evidence retention.
- **Result:** Pass.
- **Conclusion:** The documented process defines an HR termination trigger, IAM ownership, a 24-hour disablement SLA and an escalation path.

### Test of Effectiveness (ToE) — TST-05

- **Population:** Seven simulated leaver events during Q3 2026.
- **Sample:** Four leaver events.
- **Selection:** Judgmental, selected across the assessment period.
- **Procedure:** Compare HR termination timestamps with identity disablement timestamps and verify disablement within the 24-hour SLA.
- **Evidence:** Simulated HR termination log and IAM disablement log, indexed as EV-03.

| Sample ID | Event | Evidence reference | Result |
|---|---|---|---|
| LVR-002 | Leaver | HR termination and IAM disablement record | Pass |
| LVR-003 | Leaver | HR termination and IAM disablement record | Pass |
| LVR-005 | Leaver | HR termination and IAM disablement record | Pass |
| LVR-007 | Leaver | HR termination and IAM disablement record | Pass |

**ToE result:** Pass — 4 of 4 sampled accounts were disabled within the defined 24-hour SLA.

## Overall conclusion

**Control result: Pass.** Both the design and operating-effectiveness procedures passed for the simulated samples reviewed. This conclusion is limited to the synthetic population and sample described above.

## Traceability

- Control Matrix: ITGC-03
- Test procedures: TST-05 and TST-11
- Evidence Index: EV-03
