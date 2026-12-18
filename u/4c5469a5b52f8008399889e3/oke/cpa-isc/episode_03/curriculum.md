---
topic: "CPA ISC — Information Systems and Controls"
episode: 3
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["Episode 1: Information Systems — Components and Architecture", "Episode 2: Data Management"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "1.3"
coverage_type: gap_fill
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 3 Curriculum: Systems Development Life Cycle (SDLC)

## Episode Overview
**Title:** "CPA ISC Episode 3: Systems Development Life Cycle (SDLC)"
**Duration:** 20-25 minutes
**Series:** ISC Information Systems & Data Management (Series 1 of 6, Episode 3 of 4)
**Target Audience:** CPA candidate studying with Gleim CPA Review, ISC Discipline section
**Gleim Study Unit:** 1.3 — Systems Development Life Cycle
**Exam Section:** Information Systems and Controls (ISC)
**Coverage Type:** Gap-fill — this episode targets commonly missed distinctions (waterfall phase sequencing, Agile vs. waterfall trade-offs, UAT timing, change management control specifics) rather than a first-pass overview

## Prerequisites
- Episode 1: Information systems components and TPS/MIS/DSS
- Episode 2: Data management, databases, warehouses, lakes — systems that are themselves built via an SDLC

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Identify the phases of the traditional (waterfall) SDLC

### Understand (Comprehension)
- **LO2:** Distinguish the waterfall model from Agile development methodologies
- **LO3:** Explain the role of user acceptance testing (UAT) before system implementation

### Apply (Application)
- **LO4:** Identify change management controls required during system implementation

### Analyze (Analysis)
- Analyze a described development scenario to determine which SDLC phase or control was deficient

### Evaluate (Evaluation)
- Assess whether a company's change management process provides adequate control over a system implementation

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "Why Do System Rollouts Go Wrong?"
- Callback to Episodes 1-2: systems process transactions and store data — but someone has to build, test, and deploy these systems in the first place
- Frame the risk: a poorly managed system implementation can introduce material errors into financial reporting overnight
- Preview: today covers the systems development life cycle (SDLC) — the traditional waterfall model, Agile as an alternative, user acceptance testing (UAT), and the change management controls that govern implementation

### 2. Foundation (5-6 minutes)
**The Waterfall SDLC — Phase by Phase**
- Define the SDLC: a structured process for planning, building, testing, and deploying an information system
- Waterfall model phases (commonly tested sequence): (1) Planning/feasibility, (2) Analysis (requirements definition), (3) Design (system and technical design), (4) Development/implementation (coding/configuration), (5) Testing, (6) Deployment/implementation (go-live), (7) Maintenance
- Note: Gleim and various texts sometimes compress this into 5-7 named phases — the tested concept is the *sequential, linear* nature of the model: each phase completes before the next begins
- Key control point: requirements must be signed off by users/business stakeholders before design begins, to avoid costly rework later

### 3. Deep Dive (8-9 minutes)
**Waterfall vs. Agile, and the Controls That Matter**
- Waterfall strengths: clear documentation, well-suited to well-defined, stable requirements, strong audit trail of sign-offs at each phase
- Waterfall weaknesses: inflexible to changing requirements, users don't see a working product until late in the process, expensive to fix errors discovered late
- Agile methodology: iterative, incremental development in short cycles ("sprints"), cross-functional teams, working software delivered frequently, requirements allowed to evolve based on feedback
- Contrast: waterfall = sequential and document-heavy; Agile = iterative and feedback-heavy
- Control implication: Agile's flexibility can create control challenges — CPAs/auditors need to understand how a company maintains adequate documentation and change control discipline even within an iterative methodology
- User acceptance testing (UAT): the final testing phase where actual business users test the system against real-world business scenarios to confirm it meets their needs before go-live; distinct from unit testing (developer-level, individual components) and system testing (technical, integration-level) — UAT is the business validation gate
- Why UAT matters for financial reporting: a system that hasn't been validated by the people who will use it to process transactions is a control weakness — errors discovered post-implementation are far more costly and can directly misstate financial data
- Change management controls during implementation: formal change request/approval process, segregation of duties between developers and those who migrate code to production, testing before deployment, documented approval to migrate to production, rollback/contingency plans, and post-implementation review

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through an MCQ on waterfall phase sequencing
- Walk through an MCQ on a change management control weakness (e.g., a developer with access to migrate their own code to production)
- Common wrong-answer traps: confusing UAT with system testing; assuming Agile means "no controls" rather than "different control implementation"
- Exam tip: any scenario describing a developer who can both write code and move it to production without independent approval signals a segregation-of-duties control weakness

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- The waterfall SDLC is sequential: planning → analysis → design → development → testing → implementation → maintenance
- Agile is iterative and incremental, trading some upfront documentation for flexibility and faster feedback
- UAT is the business-user validation gate before go-live — distinct from unit and system testing
- Change management controls — approval, segregation of duties, testing, documented migration — protect the integrity of financial reporting during implementation
- Preview: Episode 4 covers business process automation and ERP (enterprise resource planning) systems, mapping to Gleim Study Unit 1.4
- Gleim MCQ call-to-action: Study Unit 1.3 MCQs focusing on waterfall phase order, Agile vs. waterfall distinctions, and change management control weaknesses

## Key Concepts

1. **Systems Development Life Cycle (SDLC)** — A structured process for planning, building, testing, and deploying an information system
2. **Waterfall Model** — A sequential SDLC approach where each phase (planning, analysis, design, development, testing, implementation, maintenance) must complete before the next begins
3. **Agile Methodology** — An iterative, incremental development approach using short cycles (sprints), cross-functional teams, and evolving requirements
4. **User Acceptance Testing (UAT)** — The final pre-implementation testing phase where business users validate the system against real-world scenarios
5. **Unit Testing** — Developer-level testing of individual system components in isolation
6. **System (Integration) Testing** — Technical testing of how components function together as a whole system
7. **Change Management Controls** — Formal processes (request, approval, testing, segregation of duties, documented migration, rollback plans) governing how changes move into a production environment
8. **Segregation of Duties** — A control principle ensuring no single individual can both develop and independently deploy code to production without oversight
9. **Post-Implementation Review** — An evaluation performed after go-live to confirm the system meets its objectives and to identify lessons learned
10. **Sprint** — A short, fixed-length iteration (commonly 1-4 weeks) in Agile development during which a defined set of work is completed

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands information system components (Episode 1) and data storage architectures (Episode 2)

### Exit Level (After This Episode)
- Can list the sequential phases of the waterfall SDLC
- Can distinguish waterfall from Agile by structure, flexibility, and documentation approach
- Can explain the purpose and timing of user acceptance testing
- Can identify change management control weaknesses in an implementation scenario

### Short-Term (After Gleim SU 1.3 MCQs)
- Can answer MCQs on SDLC phase sequencing with 75%+ accuracy
- Can distinguish UAT from unit/system testing
- Can identify segregation-of-duties weaknesses in change management scenarios

## Free Reference Resources

1. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification covering SDLC and change management topics

2. **NIST Special Publication 800-64 Rev. 2 — Security Considerations in the SDLC**
   - https://csrc.nist.gov/pubs/sp/800/64/r2/final
   - Federal guidance mapping security and control activities to each SDLC phase

3. **ISACA — Change Management and IT Governance Resources**
   - https://www.isaca.org/resources/it-governance
   - Governance perspective on change management controls, referenced by COBIT

4. **COSO Internal Control–Integrated Framework**
   - https://www.coso.org/guidance-on-ic
   - Control activities component applies directly to change management during system implementation

5. **Project Management Institute — Agile Practice Guide Overview**
   - https://www.pmi.org/pmbok-guide-standards/practice-guides/agile
   - Reference overview of Agile principles and sprint-based iterative delivery

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you list the phases of the waterfall SDLC in order?
- What distinguishes Agile from waterfall?
- What is user acceptance testing, and when does it occur?

### Application Check (Apply/Analyze)
- Given a scenario where a developer migrates their own untested code to production, what control is missing?
- Why might a company with rapidly changing requirements choose Agile over waterfall?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers that confuse UAT with system/integration testing?
- Can you identify a segregation-of-duties weakness in a change management scenario?

## CPA Exam MCQ Themes for Gleim SU 1.3
1. **Waterfall SDLC phase sequencing** — Identifying correct order and purpose of each phase
2. **Waterfall vs. Agile** — Structural, documentation, and flexibility differences
3. **Change management controls** — Identifying weaknesses (e.g., segregation of duties, missing approvals, absent UAT)
