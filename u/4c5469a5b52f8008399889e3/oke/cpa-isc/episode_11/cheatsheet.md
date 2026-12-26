# Episode 11 Cheat Sheet: Segregation of Duties in IT Environments

## The Classic IT Incompatible-Role Triad — Know Cold

| Role | Function | Why It's Incompatible With the Others |
|------|----------|----------------------------------------|
| Systems Development/Programming | Writes and modifies application code | Can introduce malicious/erroneous code |
| Computer Operations | Runs production processing, batch jobs | Can execute/deploy without independent check |
| Security Administration/Access Control | Grants and administers access rights | Can grant self-access and cover tracks |

> **Memory trick: DOS** — **D**evelopment, **O**perations, **S**ecurity administration. One person holding all three = the toxic IT triad. Maps directly to the classic transaction-cycle triad: **Authorization, Custody, Recordkeeping.**

## Transaction-Cycle SoD → IT SoD Mapping

| Transaction-Cycle Role | IT Analog |
|---|---|
| Authorization | Initiating/approving a transaction in the system |
| Custody | Operating/deploying the program that processes the asset |
| Recordkeeping | Controlling the code or data that records the transaction |

> A person who can both **authorize a transaction** and **modify the code that processes it** = toxic combination.

## Toxic Combinations — Quick Reference

| Access Right A | Access Right B | Risk |
|---|---|---|
| Modify application code | Unsupervised production deployment | Undetected malicious/erroneous change |
| Create/modify vendor master file | Approve vendor payments | Fictitious vendor fraud |
| Modify user access rights | Approve own access requests | Self-approval defeats provisioning workflow |
| Write software | Test own software | Loss of independent QA check |
| Initiate transaction | Modify code that processes it | Transaction-cycle SoD violated via code access |

## Related Roles — Not the Core Triad, But Testable

| Role | Risk Profile |
|---|---|
| Database Administrator (DBA) | Broad, direct data-change access — risk requiring compensating controls, not automatically toxic |
| Network Administrator | Infrastructure-level access — separate risk profile, still needs monitoring |
| Help Desk/End-User Support | Elevated troubleshooting access (e.g., password resets) — needs its own controls |
| Systems/Business Analyst | Bridges business and IT — should not have production deployment rights |
| Quality Assurance (QA)/Testing | Must be independent of the developer whose code is tested |

## Compensating Controls — When Full SoD Isn't Achievable

| Compensating Control | What It Addresses |
|---|---|
| Supervisory review/approval | Independent sign-off before/after a conflicting action |
| Audit trails + independent log review | Someone outside the role checks what was actually done |
| Exception reports (independently reviewed) | Flags unusual activity for an independent party |
| Restricted "break glass" emergency access | Logged, mandatory after-the-fact independent review |
| Mandatory job rotation | Prevents entrenchment in a conflicting role |
| Mandatory vacation policy | Forces coverage by another person; classic fraud-detection control |
| Independent reconciliation | Verifies outputs against an independent source |

> **Exam trap:** Full SoD unavailable ≠ automatic deficiency. Look for a genuine, independent compensating control before concluding there's a material weakness.

## RBAC vs. Discretionary Access

| | Role-Based Access Control (RBAC) | Discretionary/Ad Hoc Assignment |
|---|---|---|
| Access assigned to | Defined roles matching job function | Individuals, one permission at a time |
| Auditability | Review role definitions for conflicts | Must review every individual's accumulated access |
| SoD drift over time | Prevented by design | Accumulates silently (permission creep) |
| Verified over time by | Periodic access recertification (Ep. 9) | No systematic check |

> **RBAC + Recertification:** RBAC gets the *design* right. Periodic access recertification (Episode 9) confirms the *operating effectiveness* — that people are still in the right roles.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| SoD | Segregation of Duties |
| ITGC | IT General Control |
| RBAC | Role-Based Access Control |
| DBA | Database Administrator |
| QA | Quality Assurance |
| COBIT | Control Objectives for Information and Related Technologies |
| ISACA | Information Systems Audit and Control Association |
| AU-C | Clarified Statements on Auditing Standards |
| PCAOB | Public Company Accounting Oversight Board |

## Exam Traps to Avoid

1. **"Any IT role overlap is a deficiency"** → WRONG. Compensating controls can adequately address it
2. **"DBA broad access is automatically toxic"** → WRONG. It's a risk requiring compensating controls (logging + independent review), not an automatic violation
3. **"Small company size excuses the lack of SoD"** → WRONG. It changes what the compensating control looks like; it doesn't eliminate the need for one
4. **"A self-maintained log is a compensating control"** → WRONG. It must be reviewed independently to count
5. **"RBAC is about individuals"** → WRONG. RBAC binds access to roles; individuals are assigned to roles

## Homework: Gleim SU 3.3 MCQ Focus Areas

1. Identify incompatible IT role combinations (the DOS triad)
2. Recognize toxic combinations vs. broad-but-monitored access
3. Distinguish a real compensating control from a fake one
4. Apply RBAC concepts, including the link to periodic access recertification (Episode 9)
