---
topic: "CPA ISC — Segregation of Duties in IT Environments"
episode: 11
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["cpa-isc/episode_09", "cpa-isc/episode_10"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "3.3"
coverage_type: reinforcement
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 11 Curriculum: Segregation of Duties in IT Environments

## Episode Overview
**Title:** "CPA ISC Episode 11: Segregation of Duties in IT Environments"
**Duration:** 20-25 minutes
**Series:** ISC IT General Controls & Application Controls (Series 3 of 6, Episode 3 of 4)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 3.3 — Segregation of Duties
**Exam Section:** Information Systems and Controls (ISC)
**Coverage Type:** Reinforcement — this episode does not introduce a new domain. It threads the access concepts from Episode 9 (IT general controls) and the application-control concepts from Episode 10 (input/processing/output controls) through the lens of who is allowed to do what, and why that "who" question is itself a control.

## Prerequisites
- Episode 9: IT General Controls — Access to Programs and Data, Change Management, Program Development, Computer Operations (Gleim SU 3.1) — specifically the access lifecycle (provisioning, periodic review, deprovisioning)
- Episode 10: Application Controls — Input, Processing, and Output Controls (Gleim SU 3.2) — specifically how automated controls like three-way match and edit checks can be undermined by whoever controls the program logic
- General understanding that internal control relies on no single person controlling a process end-to-end

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Identify the classic incompatible-role triad in IT segregation of duties (SoD): systems development/programming, computer operations, and security administration/access control
- **LO1a:** Recall the traditional transaction-cycle SoD triad (authorization, custody, recordkeeping) as the conceptual ancestor of IT SoD

### Understand (Comprehension)
- **LO3 (foundation):** Explain why excessive or conflicting access rights — toxic combinations — create risk even when each individual access right is appropriate on its own
- **LO4 (foundation):** Describe how role-based access control (RBAC) differs from discretionary, ad hoc access assignment, and why RBAC makes SoD auditable

### Apply (Application)
- **LO1 (applied):** Apply segregation of duties principles across system development, operations, and security administration roles to a described IT organization
- **LO4 (applied):** Apply role-based access control (RBAC) concepts — including periodic access recertification from Episode 9 — to determine whether a described access model enforces segregation of duties

### Analyze (Analysis)
- **LO3 (applied):** Analyze a described set of access rights to identify toxic combinations (e.g., ability to modify a vendor master file and approve vendor payments; ability to modify programs and move them to production unsupervised)
- Compare incompatible-role combinations against COBIT/ISACA-style control objectives for SoD

### Evaluate (Evaluation)
- **LO2:** Evaluate a small-IT-shop scenario where full segregation of duties cannot be achieved, and determine which compensating controls (supervisory review, audit trails/logging, exception reports, restricted "break glass" access, job rotation, mandatory vacation, independent reconciliation) adequately address the residual risk

## Episode Arc Structure

### 1. Hook (3 minutes)
**Opening Scenario:** "The Programmer Who Approved His Own Code"
- Callback: Episode 9 built the access lifecycle (provision, review, deprovision); Episode 10 built the application-control layer (input, processing, output controls) that sits on top of it
- Cold open: a developer at a small company writes a change to the payroll calculation logic, tests it themselves, deploys it to production themselves, and no one else ever looks at it — nothing was technically "unauthorized" because that developer had all the access rights needed
- The question for today: segregation of duties isn't a single control — it's the discipline of making sure no single person's access rights, taken together, let them do something no one should be able to do alone
- Frame this explicitly as reinforcement: "We're not introducing a new domain today — we're taking the access concepts from Episode 9 and the control concepts from Episode 10 and asking: who's allowed to touch this, and is that a problem?"

### 2. Foundation (5-6 minutes)
**The Classic SoD Triads**
- Traditional transaction-cycle SoD (pre-IT, still tested): authorization, custody, recordkeeping — no one person should authorize a transaction, have custody of the related asset, AND record it
- The IT analog: a person who can both initiate/authorize a transaction AND modify the application code that processes it is a toxic combination — same underlying fraud-triangle logic (opportunity reduction), just expressed in code and access rights instead of paper and cash drawers
- The classic IT incompatible-role triad:
  1. **Systems development/programming** — writes and modifies application code
  2. **Computer operations** — runs production processing, job scheduling, batch jobs
  3. **Security administration/access control** — grants and administers access rights
- Why this triad is incompatible: a programmer who can also move their own code to production AND administer security could write malicious or erroneous code, deploy it, and then cover their tracks by adjusting logs or access — no independent party in the loop at any stage
- Related roles to distinguish (not the core triad, but frequently tested): database administrator (DBA), network administrator, help desk/end-user support, systems/business analyst, quality assurance (QA)/testing — each has a different risk profile depending on what access it carries

### 3. Deep Dive (8-9 minutes)
**Toxic Combinations, Compensating Controls, and RBAC**
- Toxic combinations defined: specific pairings of access rights that together create unacceptable risk, even when each right is individually reasonable
  - Programmer + unsupervised production deployment access = toxic (no independent review before code reaches production)
  - Ability to create/modify a vendor master file + ability to approve vendor payments = toxic (classic fictitious-vendor fraud pattern)
  - Ability to modify user access rights + ability to approve one's own access requests = toxic (self-approval defeats the Episode 9 access-provisioning workflow entirely)
  - DBA with unrestricted, unmonitored direct data-change access = not automatically toxic, but a significant risk that requires compensating controls because the DBA role often necessarily bypasses application-level controls
- Compensating controls when full SoD can't be achieved (common in small IT shops/small businesses where headcount doesn't allow a three-way split):
  - Supervisory review and approval of changes before/after the fact
  - Audit trails and logging with independent review by someone outside the conflicting role
  - Exception reports reviewed by an independent party
  - Restricted, logged "break glass"/emergency access with mandatory after-the-fact review
  - Mandatory job rotation
  - Mandatory vacation policies (classic fraud-detection control — someone else has to cover the role)
  - Independent reconciliation of outputs
- Role-based access control (RBAC): access rights are assigned to defined roles based on job function, and individuals are assigned to roles — not granted ad hoc, discretionary access one permission at a time
  - Contrast with discretionary access assignment, where a system owner grants whatever access seems convenient in the moment — hard to audit, easy to accumulate toxic combinations over time
  - RBAC makes SoD auditable: instead of reviewing every individual's accumulated access, the auditor can review role definitions for conflicting permissions baked into the role itself
  - Connects back to Episode 9: periodic access recertification is the control that verifies RBAC role assignments remain appropriate over time — RBAC defines the roles correctly at design time; recertification confirms people are still in the right roles at operating-effectiveness time
- Standards and frameworks: AU-C 315 (understanding internal control, including the control environment and segregation of duties, for nonissuers), PCAOB AS 2201 (evaluating SoD as part of an integrated audit's ITGC assessment), COBIT/ISACA control objectives around SoD as a governance framework auditors may reference

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Full MCQ walkthrough: identifying which combination of IT roles represents an incompatible segregation-of-duties violation
- Second scenario discussion: a small business with only two IT staff — what compensating controls would an auditor expect to see, and is the absence of full SoD automatically a material weakness?
- Common wrong-answer traps: assuming any overlap in IT roles is automatically a control deficiency (compensating controls can adequately address it); confusing "DBA has broad access" with "DBA access is automatically toxic" (context and monitoring matter); forgetting that RBAC is about roles, not individuals
- Exam tip: "If the question describes one person who can write code AND deploy it AND control who has access — that's the toxic triad. If the question describes limited staff with independent review layered on top, look for the compensating control being tested, not a fabricated deficiency."

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- The classic IT SoD triad: development, operations, security administration — no one person should hold all three
- Toxic combinations are about pairings of rights, not just single permissions — always ask "what can this access combine with?"
- When full SoD isn't achievable, compensating controls (review, logging, exception reports, rotation, mandatory vacation, reconciliation) can adequately mitigate the risk
- RBAC enforces and makes SoD auditable by binding access to roles, not individuals — periodic access recertification (Episode 9) confirms it stays that way
- Preview: Episode 12 shifts from designing these controls to testing them — design effectiveness versus operating effectiveness, and how deficiencies get classified
- Gleim MCQ call-to-action: Study Unit 3.3 MCQs focusing on incompatible role combinations, compensating controls, toxic access pairings, and RBAC concepts

## Key Concepts

1. **Segregation of Duties (SoD)** — The internal control principle that no single individual should control all stages of a process end-to-end, reducing the opportunity for undetected fraud or error
2. **IT Incompatible-Role Triad** — Systems development/programming, computer operations, and security administration/access control; a single person holding all three creates unacceptable risk
3. **Transaction-Cycle SoD Analog** — The traditional authorization/custody/recordkeeping triad that IT SoD conceptually extends into programming/operations/security administration
4. **Toxic Combination** — A pairing of access rights that together create unacceptable risk even when each right is individually appropriate (e.g., create-vendor + approve-payment)
5. **Compensating Control** — A control that mitigates risk when full segregation of duties cannot be achieved, such as supervisory review, exception reporting, or mandatory job rotation
6. **Break-Glass/Emergency Access** — Restricted, logged access granted outside normal workflows for emergencies, requiring mandatory after-the-fact independent review
7. **Role-Based Access Control (RBAC)** — An access model where permissions are assigned to defined roles matching job function, and individuals are assigned to roles, rather than granting discretionary access to individuals directly
8. **Periodic Access Recertification** — The Episode 9 control (manager/system owner attestation) that verifies RBAC role assignments remain appropriate over time
9. **Database Administrator (DBA) Risk** — Broad, often unmonitored direct data-change access that bypasses application controls, requiring compensating controls rather than being automatically toxic
10. **Fraud Triangle / Opportunity Reduction** — The concept that segregation of duties reduces the "opportunity" leg of the fraud triangle by preventing one person from having end-to-end control

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands the four ITGC categories and the access lifecycle from Episode 9
- Understands input/processing/output application controls from Episode 10
- Has not yet connected "who has access" to "is that access combination a problem"

### Exit Level (After This Episode)
- Can name the classic IT incompatible-role triad and explain why each pairing is risky
- Can identify toxic combinations of access rights in a described scenario
- Can recommend appropriate compensating controls when full SoD isn't achievable
- Can explain how RBAC enforces and makes SoD auditable, tying back to periodic access recertification

### Short-Term (After Gleim SU 3.3 MCQs)
- Can categorize a described access scenario as an SoD violation, a toxic combination, or an adequately compensated risk with 75%+ accuracy
- Can distinguish DBA/network admin/help desk/QA roles from the core incompatible triad
- Can apply RBAC concepts to determine whether a described access model supports auditable SoD

## Free Reference Resources

1. **AU-C Section 315: Understanding the Entity and Its Environment and Assessing the Risks of Material Misstatement**
   - https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html
   - Requires the auditor to understand the control environment, including segregation of duties, as part of understanding internal control

2. **PCAOB Auditing Standard AS 2201: An Audit of Internal Control Over Financial Reporting**
   - https://pcaobus.org/oversight/standards/auditing-standards/details/AS2201
   - Requires evaluation of segregation of duties as part of ITGC assessment in an integrated audit

3. **COBIT 2019 Framework Overview — ISACA**
   - https://www.isaca.org/resources/cobit
   - IT governance framework with control objectives addressing segregation of duties and access management

4. **ISACA — Segregation of Duties Control Matrix Guidance**
   - https://www.isaca.org/resources/isaca-journal
   - Practitioner guidance on identifying incompatible IT role combinations and toxic access pairings

5. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested on the ISC section, including Area III (IT General and Application Controls)

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you name the three roles in the classic IT incompatible-role triad?
- Why is "create vendor + approve vendor payment" a toxic combination even though each right alone might be fine?

### Application Check (Apply/Analyze)
- Given a small IT shop where one person both writes code and moves it to production, what compensating controls would you recommend?
- How does RBAC make an auditor's job easier when testing segregation of duties?

### Exam Readiness Check (Evaluate)
- Can you distinguish a genuine SoD deficiency from a situation adequately addressed by compensating controls?
- Can you correctly identify which access combination is toxic versus merely broad-but-monitored (e.g., DBA access with independent log review)?

## CPA Exam MCQ Themes for Gleim SU 3.3
1. **Incompatible IT role combinations** — Which pairing of roles/access rights violates segregation of duties?
2. **Compensating controls** — Given a scenario where SoD can't be fully achieved, which compensating control best addresses the risk?
3. **Toxic combinations** — Identifying specific access-right pairings that create unacceptable risk
4. **RBAC application** — How role-based access control enforces and supports audit of segregation of duties
