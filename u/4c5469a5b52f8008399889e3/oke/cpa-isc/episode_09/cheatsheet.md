# Episode 9 Cheat Sheet: IT General Controls — Access, Change Management, and Operations

## The Four ITGC Categories — Know Cold (A-C-D-O)

| # | Category | Covers | Memory Cue |
|---|---------|--------|------------|
| 1 | **Access to Programs and Data** | Logical/physical access security, authentication, authorization | **A** — Who can get in? |
| 2 | **Change Management** | Changes to existing programs, patches, emergency changes | **C** — How do changes get made? |
| 3 | **Program Development (SDLC)** | New systems, major replacements, requirements-to-implementation | **D** — Building something new? |
| 4 | **Computer Operations** | Job scheduling, batch processing, backups, incident management | **O** — Is day-to-day processing running? |

> **Memory trick:** A-C-D-O. If it's about logging in — Access. If it's about modifying what exists — Change. If it's about building new — Development. If it's about the daily grind — Operations.

## The User Access Lifecycle

| Stage | What Happens | Key Control Feature |
|-------|-------------|---------------------|
| **1. Provisioning** | New access granted at hire or role change | Approval workflow + least-privilege/need-to-know |
| **2. Periodic Access Review** | Recertification of existing access | Manager/system owner attestation, quarterly or semi-annual |
| **3. Deprovisioning** | Access removed | Timely removal, especially at termination — classic test: "removed within X days?" |

> **Memory trick:** PRD — Provision, Review, Deprovision. Think of it as the "hire to retire" access timeline.

## ITGC Deficiency → Consequence Chain

```
ITGC deficiency (in any of the 4 categories)
        ↓
Auditor cannot rely on automated controls built on that ITGC
        ↓
Increase substantive testing (or find compensating controls)
        ↓
For issuers: potential impact on the ICFR opinion (PCAOB AS 2201)
```

## Auditor Responsibility — Quick Reference

| Entity Type | Governing Standard | What the Auditor Must Do |
|---|---|---|
| **Issuer (public company, integrated audit)** | PCAOB AS 2201 | Evaluate ITGCs supporting automated controls as part of the ICFR opinion |
| **Nonissuer (private company)** | AU-C 315 (understanding) + AU-C 330 (response) | Understand relevant ITGCs; if weak, increase substantive testing |
| **Both** | COBIT (ISACA, non-authoritative) | May be referenced as an IT governance framework for ITGC control objectives — NOT an auditing standard |

## Deficiency Severity Classification (Foundational — Expanded in Episode 12)

| Level | Definition |
|-------|-----------|
| **Deficiency** | Design or operation of a control does not allow management or employees to prevent or detect misstatements on a timely basis |
| **Significant Deficiency** | Less severe than a material weakness, but important enough to merit attention by those charged with governance |
| **Material Weakness** | A reasonable possibility that a material misstatement will not be prevented or detected on a timely basis |

> **Memory trick:** Severity scale — Deficiency < Significant Deficiency < Material Weakness. Not every ITGC deficiency is automatically a material weakness — severity depends on likelihood and magnitude of potential misstatement.

## Exam Traps to Avoid

1. **"Patching an existing system" = Program Development"** → WRONG. That's Change Management. Program Development is for NEW systems/major replacements.
2. **"An ITGC deficiency automatically means the auditor must withdraw"** → WRONG. The response is increased substantive testing or compensating controls, not withdrawal.
3. **"Access controls are unrelated to automated application controls"** → WRONG. Access is one of the four ITGC pillars the automated controls depend on.
4. **"Every ITGC deficiency is a material weakness"** → WRONG. Deficiencies exist on a severity spectrum — deficiency, significant deficiency, material weakness.
5. **"Nonissuer audits don't care about ITGCs at all since there's no ICFR opinion"** → WRONG. AU-C 315 still requires understanding relevant ITGCs to assess risk.
6. **Confusing periodic access review with deprovisioning** → Review = ongoing recertification of active access; Deprovisioning = removal, typically at termination.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ITGC | IT General Control |
| SDLC | System Development Life Cycle |
| ICFR | Internal Control over Financial Reporting |
| PCAOB | Public Company Accounting Oversight Board |
| AS | PCAOB Auditing Standard |
| AU-C | Clarified Statements on Auditing Standards |
| COBIT | Control Objectives for Information and Related Technologies |
| ISACA | Information Systems Audit and Control Association |

## Homework: Gleim SU 3.1 MCQ Focus Areas

1. Categorize described ITGC deficiencies into Access, Change Management, Program Development, or Computer Operations (A-C-D-O)
2. Trace the consequence of an ITGC deficiency on reliance on automated application controls
3. Apply the access lifecycle (provisioning, review, deprovisioning) to termination and role-change scenarios
4. Distinguish PCAOB AS 2201 (issuers/integrated audits) from AU-C 315/330 (nonissuers)
