---
topic: "CPA ISC — IT General Controls: Access, Change Management, and Operations"
episode: 9
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["cpa-isc/episode_08"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "3.1"
coverage_type: overview
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 9 Curriculum: IT General Controls — Access, Change Management, and Operations

## Episode Overview
**Title:** "CPA ISC Episode 9: IT General Controls — Access, Change Management, and Operations"
**Duration:** 20-25 minutes
**Series:** ISC IT General Controls & Application Controls (Series 3 of 6, Episode 1 of 4)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 3.1 — IT General Controls
**Exam Section:** Information Systems and Controls (ISC)

## Prerequisites
- Episode 8: Business Continuity Planning (BCP) and Disaster Recovery Planning (DRP) — Gleim SU 2.4
- General familiarity with IT infrastructure concepts from Series 2 (networks, cloud, infrastructure layers)
- Basic understanding that automated systems process financial transactions (from Episode 4, Business Process Automation)

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Identify the four categories of IT general controls (ITGCs): access to programs and data, change management, program development, and computer operations
- **LO1a:** Recall the standard components within each ITGC category (e.g., provisioning/deprovisioning under access; patching and emergency changes under change management)

### Understand (Comprehension)
- **LO2:** Explain how ITGC deficiencies can undermine the reliability of automated application controls
- **LO2a:** Describe why ITGCs are considered the "foundation" that automated and IT-dependent manual controls sit on top of

### Apply (Application)
- **LO3:** Apply the concept of user access provisioning, periodic access review, and deprovisioning to a given scenario
- **LO3a:** Determine whether a described access control process (e.g., a termination scenario) meets or fails a well-designed access lifecycle

### Analyze (Analysis)
- **LO4:** Explain the auditor's responsibility for evaluating ITGCs as part of an integrated audit
- **LO4a:** Compare the auditor's ITGC evaluation responsibilities under PCAOB AS 2201 (issuers, integrated audits) versus AU-C 315/330 (nonissuers, financial statement audits only)

### Evaluate (Evaluation)
- **LO5:** Assess a described control environment to determine which of the four ITGC categories is deficient and what downstream audit response is warranted (e.g., increased substantive testing)

## Episode Arc Structure

### 1. Hook (3 minutes)
**Opening Scenario:** "The Automated Control That Wasn't"
- Brief callback: Episode 8 closed out Series 2 with Business Continuity Planning (BCP) and Disaster Recovery Planning (DRP)
- Pivot: today begins Series 3 — IT General Controls and Application Controls, a four-episode arc
- Cold open scenario: an auditor relies on an automated three-way match control, but a programmer with unrestricted production access silently altered the matching logic — nobody caught it because there was no change control
- The question for today: what's underneath every automated control, and why does the CPA exam care so much about it?

### 2. Foundation (5-6 minutes)
**The Four ITGC Categories**
- Define IT general controls (ITGCs): controls over the IT environment that support the continued proper operation of automated controls and the applications that run them
- Category 1: Access to Programs and Data — logical and physical access security (authentication, authorization, physical data center access)
- Category 2: Change Management — controls over changes to programs, including emergency changes and patching
- Category 3: Program Development — System Development Life Cycle (SDLC) controls governing new systems and major system replacements
- Category 4: Computer Operations — job scheduling, batch processing, backup, and incident management
- Memory framing: "Access, Change, Development, Operations" — ACDO, or think of it as the four pillars holding up every automated control

### 3. Deep Dive (8-9 minutes)
**Why ITGCs Matter and the Access Lifecycle**
- Explain the "foundation" concept: automated application controls (e.g., three-way match, edit checks, automated approval workflows) can only be relied upon if the IT environment around them is controlled
- Walk through the failure mode: weak change management → unauthorized program change → automated control silently altered; weak access controls → excessive access → user can override an edit check or approve their own transaction
- The user access lifecycle in three stages:
  1. **Provisioning** — new access requests go through an approval workflow, granted on a least-privilege / need-to-know basis
  2. **Periodic access review (recertification)** — manager or system owner attests to continued appropriateness of access, typically quarterly or semi-annually
  3. **Deprovisioning** — timely removal of access upon termination or role change; classic audit test is "terminated employee access removed within X days"
- Auditor's responsibility for evaluating ITGCs:
  - Integrated audits of issuers under PCAOB AS 2201 (An Audit of Internal Control Over Financial Reporting That Is Integrated with An Audit of Financial Statements) — auditor must evaluate ITGCs to support reliance on automated controls within the internal control opinion
  - Nonissuer audits under AU-C 315 (Understanding the Entity and Its Environment and Assessing the Risks of Material Misstatement) — auditor obtains an understanding of IT general controls as part of understanding internal control, even without opining on internal control itself
  - AU-C 330 (Performing Audit Procedures in Response to Assessed Risks) — if ITGCs are deficient, the auditor cannot rely on automated controls and must respond with increased substantive testing
  - COBIT referenced as an IT governance framework auditors may draw on for ITGC concepts and control objectives

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Full MCQ walkthrough: identifying which ITGC category a described control belongs to (access vs. change management vs. operations)
- Second MCQ walkthrough: consequence of an ITGC deficiency on the auditor's reliance strategy
- Common wrong-answer traps: confusing program development (SDLC for new systems) with change management (changes to existing systems); assuming ITGC deficiencies mean automatic material weaknesses
- Exam tip: "If access isn't removed timely, that's Access; if a program was changed without approval, that's Change Management; if a batch job failed and nobody noticed, that's Computer Operations"

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- Four ITGC categories: Access, Change Management, Program Development, Computer Operations
- ITGCs are the foundation — if they're broken, you cannot rely on the automated controls sitting on top of them
- Access lifecycle: provision → review → deprovision, all on a least-privilege basis
- Auditor's responsibility scales with entity type: PCAOB AS 2201 for integrated audits of issuers, AU-C 315/330 for understanding and responding to risk in nonissuer audits
- Preview: Episode 10 dives into Application Controls — input, processing, and output controls that sit on top of the ITGC foundation we just built
- Gleim MCQ call-to-action: Study Unit 3.1 MCQs focusing on the four ITGC categories, the access lifecycle, and auditor responsibility under an integrated audit

## Key Concepts

1. **IT General Controls (ITGCs)** — Controls over the IT environment (access, change management, program development, computer operations) that support the continued, reliable operation of automated application controls
2. **Access to Programs and Data** — The ITGC category covering logical and physical access security, including authentication and authorization
3. **Change Management** — The ITGC category governing controls over changes to existing programs, including patching and emergency changes
4. **Program Development (SDLC)** — The ITGC category covering System Development Life Cycle controls for new systems or major system replacements
5. **Computer Operations** — The ITGC category covering job scheduling, batch processing, backup procedures, and incident management
6. **User Access Provisioning** — The process of granting new user access through an approval workflow on a least-privilege, need-to-know basis
7. **Periodic Access Review (Recertification)** — Manager or system owner attestation, typically quarterly or semi-annually, confirming that existing access remains appropriate
8. **Deprovisioning** — Timely removal of user access upon termination or role change; a common audit test for effectiveness
9. **PCAOB AS 2201** — "An Audit of Internal Control Over Financial Reporting That Is Integrated with An Audit of Financial Statements," which requires evaluation of ITGCs supporting automated controls in an integrated audit
10. **AU-C 315 / AU-C 330** — Nonissuer auditing standards requiring an understanding of IT general controls (AU-C 315) and a risk-responsive audit strategy when those controls are weak (AU-C 330)

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands basic IT infrastructure concepts (networks, cloud, on-premises systems) from Series 2
- Knows that automated systems process financial transactions but hasn't connected this to control reliance

### Exit Level (After This Episode)
- Can list and describe the four ITGC categories
- Can explain why ITGC deficiencies undermine automated application controls
- Can apply the access lifecycle (provisioning, review, deprovisioning) to a scenario
- Can distinguish the auditor's ITGC responsibilities under an integrated audit (PCAOB AS 2201) versus a nonissuer audit (AU-C 315/330)

### Short-Term (After Gleim SU 3.1 MCQs)
- Can categorize a described control into the correct ITGC category with 75%+ accuracy
- Can identify the correct audit response (increased substantive testing) when ITGCs are deficient
- Can distinguish program development (new systems) from change management (existing systems) on the exam

## Free Reference Resources

1. **PCAOB Auditing Standard AS 2201: An Audit of Internal Control Over Financial Reporting**
   - https://pcaobus.org/oversight/standards/auditing-standards/details/AS2201
   - The foundational integrated-audit standard requiring evaluation of ITGCs supporting automated controls

2. **AU-C Section 315: Understanding the Entity and Its Environment and Assessing the Risks of Material Misstatement**
   - https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html
   - Requires the auditor to obtain an understanding of IT general controls relevant to the audit of nonissuers

3. **AU-C Section 330: Performing Audit Procedures in Response to Assessed Risks**
   - https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html
   - Governs how the auditor responds — including increased substantive testing — when ITGCs cannot be relied upon

4. **COBIT 2019 Framework Overview — ISACA**
   - https://www.isaca.org/resources/cobit
   - IT governance and management framework frequently referenced for ITGC control objectives

5. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested on the ISC section, including Area III (IT General and Application Controls)

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you name the four ITGC categories without hesitation?
- Why does a change management deficiency threaten reliance on an automated control even if the control itself was designed correctly?

### Application Check (Apply/Analyze)
- Given a scenario where a terminated employee's access was removed 45 days after termination, what ITGC category is implicated, and is this a deficiency?
- When would an auditor need to increase substantive testing because of ITGC weaknesses?

### Exam Readiness Check (Evaluate)
- Can you distinguish "changes to existing programs" (change management) from "building a new system" (program development/SDLC) in an MCQ scenario?
- Can you correctly apply PCAOB AS 2201 versus AU-C 315/330 depending on whether the entity is an issuer or nonissuer?

## CPA Exam MCQ Themes for Gleim SU 3.1
1. **Categorizing ITGCs** — Which of the four categories does a described control belong to?
2. **ITGC deficiency consequences** — How does a weak ITGC affect reliance on automated application controls?
3. **Access lifecycle testing** — Provisioning, periodic review, and deprovisioning scenario questions
4. **Auditor responsibility under integrated audits** — PCAOB AS 2201 versus AU-C 315/330 depending on issuer status
