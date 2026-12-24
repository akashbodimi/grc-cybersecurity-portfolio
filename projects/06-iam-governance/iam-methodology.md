# IAM Governance Methodology

> Simulated portfolio methodology for Northstar Cloud Services Pvt. Ltd. (fictional), Q3 2026.

## Objective

Demonstrate a structured review of identity and access governance through role design, lifecycle management, periodic recertification, privileged-access controls, authentication, service-account governance and segregation of duties.

## Assessment lifecycle

**Control Design → RBAC / Least Privilege → Joiner/Mover/Leaver → Access Request and Provisioning → Periodic Recertification → Privileged Review → MFA Review → SoD Review → Evidence Indexing → Findings → Remediation → Revalidation**

## Control areas

1. **Identity lifecycle (IAM-01):** access follows approved HR events and is modified or removed when no longer required.
2. **Access review (IAM-02):** application owners review the in-scope population and document retain/remove decisions.
3. **Privileged access (IAM-03):** administrative identities are identified, assigned to accountable owners and periodically reviewed.
4. **Authentication (IAM-04):** MFA is enforced for privileged and remote access where applicable; exceptions require documented approval and compensating controls.
5. **Least privilege (IAM-05):** permissions are aligned to approved roles and business need.
6. **Segregation of duties (IAM-06):** incompatible role combinations are identified and removed or formally mitigated.
7. **Service accounts (IAM-07):** non-human identities have named owners, defined purpose and credential lifecycle controls.
8. **Access exceptions (IAM-08):** temporary access is approved, scoped, time-bounded and reviewed before expiry.

## Control implementation status versus test results

The **Implementation Status** column in the IAM Control Matrix describes whether a control is established or implemented in the simulated environment. It is a control-design / implementation attribute; it does **not** mean that the control passed operating-effectiveness testing.

Operating effectiveness is assessed separately through the sample-based workpapers (Access Review, JML Testing, Privileged Access and SoD Conflicts), their evidence references, review results, exceptions and linked findings. A control may therefore be marked **Implemented** while testing identifies an exception or a control deficiency. For example, IAM-04 is marked Implemented as a defined MFA control, while the privileged-access sample identifies an account with incomplete MFA exception documentation.

The workbook's Implementation Status values should not be interpreted as audit pass/fail ratings, nor as evidence that every sampled item complied.

## Sample-based testing

Testing considers population completeness, authorization, role appropriateness, review ownership, evidence availability, timing and exception closure. Samples are documented in the workbook and supporting CSV/Markdown files.

## RBAC and SoD role mapping

The RBAC role matrix includes the role names used in the SoD analysis so that incompatible combinations can be traced to defined access profiles. In particular, Finance Vendor Master Admin and Finance Payment Approver are separated; Change Implementer and Change Approver are separated; and ITSM Admin Support is treated as a privileged support role requiring separation or independent monitoring when combined with change approval.

## Findings and closure

Each finding is linked to a source test or conflict, severity, owner, target date and remediation action. Closure requires evidence that the action was completed and independently validated. A management or owner statement without supporting evidence does not by itself demonstrate closure.

> All populations, identities, records and evidence in this project are simulated.
