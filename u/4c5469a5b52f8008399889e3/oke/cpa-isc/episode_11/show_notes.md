# Episode 11 Show Notes: Segregation of Duties in IT Environments

## Episode Summary

In this reinforcement episode, Professor Matilda Reyes threads together the access concepts from Episode 9 (IT General Controls) and the application-control concepts from Episode 10 (Input, Processing, and Output Controls) through the lens of segregation of duties (SoD). We cover the classic IT incompatible-role triad, toxic access combinations, compensating controls for small IT shops, and how role-based access control (RBAC) makes SoD auditable — with two full CPA exam-style MCQ walkthroughs.

**Gleim Study Unit:** 3.3 — Segregation of Duties
**Exam Section:** Information Systems and Controls (ISC)
**Coverage Type:** Reinforcement (builds on Episodes 9 and 10)

## Key Takeaways

1. **The classic IT incompatible-role triad:** systems development/programming, computer operations, and security administration — no one person should hold all three
2. **This maps directly to the transaction-cycle SoD triad:** authorization, custody, and recordkeeping — same fraud-triangle logic, different assets
3. **Toxic combinations are pairings, not single rights:** e.g., create-vendor + approve-payment, or modify-access + approve-own-access
4. **Compensating controls address residual risk when full SoD isn't achievable:** supervisory review, logging with independent review, exception reports, restricted emergency ("break glass") access, job rotation, mandatory vacation, independent reconciliation
5. **Role-based access control (RBAC) enforces SoD at the design level** and makes it auditable — auditors review role definitions instead of every individual's accumulated access
6. **Periodic access recertification (Episode 9) verifies RBAC assignments stay correct over time** — RBAC is the design control; recertification is the operating-effectiveness check

## Key Concepts Explained

### The IT Incompatible-Role Triad
- **Systems Development/Programming** — writes and modifies application code
- **Computer Operations** — runs production processing, batch jobs, job scheduling
- **Security Administration/Access Control** — grants and administers access rights

A single person holding all three could write malicious or erroneous code, deploy it unsupervised, and cover their tracks by altering logs or access — no independent party is ever in the loop.

### Incompatible Combinations and Their Risks

| Combination | Risk |
|---|---|
| Programmer + unsupervised production deployment access | Malicious/erroneous code deployed with no independent review |
| Create/modify vendor master file + approve vendor payments | Fictitious vendor fraud |
| Modify user access rights + approve own access requests | Defeats the access provisioning workflow entirely (self-approval) |
| Initiate/authorize a transaction + modify the code that processes it | Toxic combination — transaction-cycle SoD violated via code access |
| DBA with unrestricted, unmonitored direct data-change access | Bypasses application controls (edit checks, three-way match) — requires compensating controls, not automatically toxic |

### SoD Roles vs. Compensating Controls

| When SoD Can't Be Fully Achieved | Compensating Control |
|---|---|
| One person develops and deploys code | Independent supervisory review/approval before deployment |
| Broad DBA access | Logging + independent log review |
| Limited IT headcount | Exception reports reviewed by an independent party |
| Emergency/urgent changes needed | Restricted "break glass" access with mandatory after-the-fact review |
| Long-tenured single role holder | Mandatory job rotation |
| Ongoing fraud concealment risk | Mandatory vacation policy |
| Unverified output accuracy | Independent reconciliation |

### Role-Based Access Control (RBAC)
Access rights are assigned to defined roles matching job function; individuals are assigned to roles rather than accumulating discretionary, ad hoc permissions. This makes SoD auditable — auditors can review role definitions for conflicting permissions instead of auditing every individual's access history. Periodic access recertification (Episode 9) is the follow-up control that confirms role assignments remain appropriate over time.

## Exam Tips

- If a scenario describes one person who can write code AND deploy it AND control access — that's the toxic triad
- Don't assume every IT role overlap is automatically a deficiency — look for a genuine compensating control before concluding there's a material weakness
- Small company size does not excuse the auditor from looking for a compensating control — it just changes what that control looks like
- DBA broad access is a risk requiring compensating controls, not automatically a toxic combination
- RBAC question stems usually test whether you understand access is bound to roles, not individuals

## MCQ Practice Themes (Gleim SU 3.3)

1. Identifying incompatible IT role combinations
2. Compensating controls for unavoidable SoD conflicts
3. Toxic combinations of access rights
4. RBAC application and its connection to periodic access recertification

## References

- [AU-C Section 315: Understanding the Entity and Its Environment and Assessing the Risks of Material Misstatement](https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html)
- [PCAOB Auditing Standard AS 2201: An Audit of Internal Control Over Financial Reporting](https://pcaobus.org/oversight/standards/auditing-standards/details/AS2201)
- [COBIT 2019 Framework Overview — ISACA](https://www.isaca.org/resources/cobit)
- [ISACA — Segregation of Duties Control Matrix Guidance](https://www.isaca.org/resources/isaca-journal)
- [AICPA CPA Exam Blueprints — ISC Section](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)

## Next Episode

**Episode 12:** Testing IT Controls — Design vs. Operating Effectiveness. How auditors test the controls built in Episodes 9-11, and how control deficiencies are classified (Gleim SU 3.4).
