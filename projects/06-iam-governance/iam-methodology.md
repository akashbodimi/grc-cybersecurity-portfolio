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

## Sample-based testing

Testing considers population completeness, authorization, role appropriateness, review ownership, evidence availability, timing and exception closure. Samples are documented in the workbook and supporting CSV/Markdown files.

## Findings and closure

Each finding is linked to a source test or conflict, severity, owner, target date and remediation action. Closure requires evidence that the action was completed and independently validated. A management or owner statement without supporting evidence does not by itself demonstrate closure.

> All populations, identities, records and evidence in this project are simulated.
