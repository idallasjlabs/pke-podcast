# Episode 9 Show Notes: IT General Controls — Access, Change Management, and Operations

## Episode Summary

In this episode, Professor Matilda Reyes opens Series 3 — IT General Controls and Application Controls — by breaking down the four categories of IT general controls (ITGCs), explaining why ITGC deficiencies undermine even well-designed automated application controls, walking through the full user access lifecycle, and clarifying the auditor's responsibility for evaluating ITGCs in both integrated audits of issuers and financial statement audits of nonissuers. Two full CPA exam-style MCQs are worked through with complete wrong-answer elimination.

**Gleim Study Unit:** 3.1 — IT General Controls
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **Four ITGC categories (A-C-D-O):** Access to Programs and Data, Change Management, Program Development, Computer Operations
2. **ITGCs are the foundation for automated application controls** — a well-designed automated control cannot be relied upon if the ITGC environment around it is weak
3. **The access lifecycle has three stages:** provisioning (least-privilege approval), periodic access review (recertification), and deprovisioning (timely removal, especially at termination)
4. **The auditor's ITGC responsibility depends on entity type** — PCAOB AS 2201 for integrated audits of issuers (affects the ICFR opinion); AU-C 315 and AU-C 330 for understanding and risk response in nonissuer audits
5. **A weak ITGC forces increased substantive testing** — the auditor cannot rely on automated controls whose supporting environment is deficient

## Key Concepts Explained

### The Four ITGC Categories
| Category | Focus | Example Deficiency |
|---|---|---|
| **Access to Programs and Data** | Logical/physical access security — who can get in | Terminated employee retains system access |
| **Change Management** | Controls over changes to existing programs, including patches | Emergency patch applied with no approval or review |
| **Program Development (SDLC)** | System Development Life Cycle controls for new systems/major replacements | New system implemented without user acceptance testing |
| **Computer Operations** | Job scheduling, batch processing, backup, incident management | Nightly batch job fails silently, no one notices |

### Why ITGC Deficiencies Undermine Automated Controls
ITGCs function as the foundation beneath every automated application control. A control can be perfectly designed — a three-way match, an automated edit check, an automated approval workflow — but if the ITGC environment is weak, the auditor cannot conclude the control is *operating* consistently over time. Design effectiveness is not the same as operating effectiveness; ITGCs are what let an auditor rely on operating effectiveness without testing every transaction directly.

### The User Access Lifecycle
| Stage | Description | Frequency |
|---|---|---|
| **Provisioning** | New access requests approved by manager/system owner, granted on least-privilege/need-to-know basis | At hire or role change |
| **Periodic Access Review (Recertification)** | Manager/system owner attests existing access remains appropriate | Typically quarterly or semi-annually |
| **Deprovisioning** | Timely removal of access | Immediately at termination or role change |

### Auditor's Responsibility for ITGCs
- **Issuers (integrated audits):** PCAOB AS 2201 — "An Audit of Internal Control Over Financial Reporting That Is Integrated with An Audit of Financial Statements" — requires evaluating ITGCs that support automated controls as part of the internal control over financial reporting (ICFR) opinion
- **Nonissuers (financial statement audits only):** AU-C 315 — "Understanding the Entity and Its Environment and Assessing the Risks of Material Misstatement" — requires an understanding of relevant IT general controls; AU-C 330 — "Performing Audit Procedures in Response to Assessed Risks" — governs the response (increased substantive testing) when ITGCs are weak
- **COBIT** (ISACA) is a commonly referenced IT governance framework for ITGC control objectives, but it is not itself an auditing standard

## Exam Tips

- Sort every ITGC scenario into A-C-D-O: Access, Change Management, Development, Operations
- "Patching an existing system" = Change Management. "Building a new system" = Program Development (SDLC). Don't confuse the two.
- "Terminated employee access removed X days late" = classic deprovisioning deficiency test
- ITGC deficiency does NOT automatically mean withdrawal from the engagement or an automatic material weakness — the direct consequence is inability to rely on automated controls, leading to increased substantive testing
- Know which standard applies: PCAOB AS 2201 for issuers/integrated audits; AU-C 315/330 for nonissuers

## MCQ Practice Themes (Gleim SU 3.1)

1. Categorizing a described ITGC deficiency into one of the four categories
2. Consequence of an ITGC deficiency on reliance on automated application controls
3. Applying the access lifecycle (provisioning, review, deprovisioning) to a scenario
4. Distinguishing PCAOB AS 2201 (issuers) from AU-C 315/330 (nonissuers)

## References

- [PCAOB Auditing Standard AS 2201: An Audit of Internal Control Over Financial Reporting](https://pcaobus.org/oversight/standards/auditing-standards/details/AS2201)
- [AU-C Section 315: Understanding the Entity and Its Environment](https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html)
- [AU-C Section 330: Performing Audit Procedures in Response to Assessed Risks](https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html)
- [COBIT 2019 Framework Overview — ISACA](https://www.isaca.org/resources/cobit)
- [AICPA CPA Exam Blueprints — ISC](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)

## Next Episode

**Episode 10:** Application Controls: Input, Processing, and Output Controls — how automated application controls sitting on top of the ITGC foundation reduce manual data entry errors (Gleim SU 3.2)
