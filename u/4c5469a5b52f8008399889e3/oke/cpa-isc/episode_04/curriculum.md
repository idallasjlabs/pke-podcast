---
topic: "CPA ISC — Information Systems and Controls"
episode: 4
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["Episode 1: Information Systems — Components and Architecture", "Episode 2: Data Management", "Episode 3: Systems Development Life Cycle (SDLC)"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "1.4"
coverage_type: gap_fill
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 4 Curriculum: Business Process Automation and ERP Systems

## Episode Overview
**Title:** "CPA ISC Episode 4: Business Process Automation and ERP Systems"
**Duration:** 20-25 minutes
**Series:** ISC Information Systems & Data Management (Series 1 of 6, Episode 4 of 4 — final episode of Series 1)
**Target Audience:** CPA candidate studying with Gleim CPA Review, ISC Discipline section
**Gleim Study Unit:** 1.4 — Business Process Automation and ERP Systems
**Exam Section:** Information Systems and Controls (ISC)
**Coverage Type:** Gap-fill — targets the ERP integration model, automation-specific risks, and the RPA-vs-integration distinction that candidates commonly blur

## Prerequisites
- Episode 1: Information systems components and TPS/MIS/DSS
- Episode 2: Data management — databases, warehouses, lakes, master data management
- Episode 3: SDLC, change management controls, segregation of duties

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Explain how enterprise resource planning (ERP) systems integrate business processes

### Understand (Comprehension)
- **LO2:** Identify the risks and controls unique to highly automated business processes
- **LO4:** Explain the audit implications of a fully integrated ERP environment

### Apply (Application)
- **LO3:** Distinguish robotic process automation (RPA) from traditional system integration

### Analyze (Analysis)
- Analyze a business process scenario to determine whether ERP integration, RPA, or traditional point-to-point integration is being described

### Evaluate (Evaluation)
- Assess whether a company's controls are adequate given the risks introduced by a highly automated, integrated ERP environment

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "One System to Run the Whole Business"
- Callback to Episodes 1-3: systems, data, and how systems get built — now, what happens when one system runs nearly everything?
- Frame the risk/reward: ERP systems integrate finance, HR, supply chain, and operations into a single system of record — powerful, but a single point of failure and a concentrated control risk
- Preview: today covers ERP integration, the specific risks of automation, and how robotic process automation (RPA) differs from traditional system integration — closing out Series 1

### 2. Foundation (5-6 minutes)
**What ERP Systems Actually Integrate**
- Define enterprise resource planning (ERP): an integrated suite of applications that manages core business processes — finance/accounting, human resources, procurement, inventory, manufacturing, sales — in a single, shared database
- Before ERP: siloed systems (separate finance system, separate HR system, separate inventory system) requiring manual reconciliation and data re-entry between them
- With ERP: a single transaction (e.g., a sales order) automatically flows through inventory (reducing stock), triggers shipping, updates accounts receivable, and feeds the general ledger — all without manual re-entry
- Key concept: a single shared database (echoing Episode 2's relational database concepts) is what enables this integration — modules share master data (customers, vendors, chart of accounts — echoing Episode 2's master data management concept)
- Examples of common ERP vendors referenced conceptually (SAP, Oracle, Microsoft Dynamics) without endorsing any specific product

### 3. Deep Dive (8-9 minutes)
**Risks and Controls in Highly Automated Environments, and RPA vs. Integration**
- Risks unique to highly automated/ERP environments: a single error or unauthorized change can propagate instantly across every downstream process (concentration risk); broad user access across modules increases segregation-of-duties risk (e.g., a single user with both purchasing and payment approval access); reliance on automated controls means testing must confirm the control operated correctly for the entire population of transactions, not just a sample, because automated controls (unlike manual ones) are consistent — until they're not, if the underlying logic is flawed or changed
- Controls unique to automated environments: role-based access control tied to job function, automated segregation-of-duties matrices/conflict checks, exception reports for overridden controls, configuration change controls (echoing Episode 3's change management), and periodic access recertification
- Robotic process automation (RPA): software "bots" that mimic human interactions with existing system user interfaces to perform repetitive, rules-based tasks (e.g., copying data from an email attachment into an ERP field) — RPA does NOT require changing or integrating the underlying systems; it automates the human interaction layer
- Traditional system integration: connecting two or more systems directly via application programming interfaces (APIs) or middleware so they exchange data automatically at the system level, without a human (or bot mimicking a human) in the loop
- Key distinction: RPA operates at the presentation/user-interface layer, imitating a human user; system integration operates at the data/system layer, connecting systems directly — RPA is often used as a faster, lower-cost bridge when true system integration isn't feasible or is too costly
- Audit implications of full ERP integration: understanding the system requires understanding how modules interact, not evaluating each department's system in isolation; auditors must test IT general controls (access, change management) in addition to application controls, because a single ERP weakness can affect multiple financial statement areas simultaneously

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through an MCQ distinguishing ERP integration from RPA
- Walk through an MCQ on a segregation-of-duties risk unique to ERP environments
- Common wrong-answer traps: describing RPA as "system integration" (it's not — no API/middleware connection, it mimics a user); assuming ERP eliminates the need for segregation of duties because "the system handles it" (access still must be properly restricted and configured)
- Exam tip: if the scenario describes software "logging in" and "clicking through" a screen like a person would, that's RPA; if it describes systems exchanging data directly through an interface without a user-facing action, that's traditional integration

### 5. Synthesis (2-3 minutes)
**Bringing It All Together — And Closing Out Series 1**
- ERP systems integrate core business processes into a single shared database, eliminating manual re-entry and enabling straight-through processing
- Highly automated environments concentrate risk — a single flawed control or unauthorized access point can affect many financial statement areas at once — requiring role-based access, automated segregation-of-duties checks, and rigorous change management
- RPA automates the human interaction layer with existing systems; traditional integration connects systems directly at the data layer — know the difference
- Series 1 recap: information systems components (Episode 1) → data management (Episode 2) → SDLC (Episode 3) → business process automation and ERP (Episode 4) — the full foundation of ISC Study Unit 1
- Preview: Series 2 begins with Episode 5, "IT Infrastructure: Hardware, Software, and Cloud Computing," covering on-premises infrastructure, the OS/middleware/application layers, and the shift to cloud computing, mapping to Gleim Study Unit 2.1
- Gleim MCQ call-to-action: Study Unit 1.4 MCQs focusing on ERP integration concepts, automation-specific risks and controls, and RPA vs. traditional integration

## Key Concepts

1. **Enterprise Resource Planning (ERP)** — An integrated suite of applications managing core business processes (finance, HR, procurement, inventory, manufacturing, sales) through a single, shared database
2. **Straight-Through Processing** — Transaction processing that flows automatically across integrated modules/systems without manual re-entry at each step
3. **Concentration Risk (Automation Context)** — The risk that a single error, unauthorized change, or control failure can propagate across multiple business processes simultaneously in a highly integrated environment
4. **Role-Based Access Control (RBAC)** — Restricting system access based on a user's job function/role, limiting exposure to segregation-of-duties conflicts
5. **Robotic Process Automation (RPA)** — Software "bots" that mimic human user interactions with existing system interfaces to automate repetitive, rules-based tasks, without requiring underlying system integration
6. **Traditional System Integration** — Direct connection between two or more systems via application programming interfaces (APIs) or middleware, exchanging data at the system/data layer without a human-mimicking interface
7. **Application Programming Interface (API)** — A defined interface allowing two software systems to exchange data and instructions directly
8. **IT General Controls (ITGCs)** — Controls over the IT environment as a whole (access, change management, operations) that support the reliability of all application-level controls
9. **Application Controls** — Controls built into a specific application/system to ensure complete, accurate processing of transactions (as opposed to ITGCs, which apply broadly)
10. **Segregation of Duties (ERP Context)** — Ensuring no single user's access spans conflicting functions (e.g., creating a vendor and approving payment to that vendor) within an integrated system

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands information systems components, data management concepts, and SDLC/change management controls from Episodes 1-3

### Exit Level (After This Episode)
- Can explain how ERP systems integrate business processes through a shared database
- Can identify risks and controls specific to highly automated environments
- Can distinguish RPA from traditional system integration
- Can explain the audit implications of a fully integrated ERP environment
- Has completed the full Series 1 foundation of ISC Study Unit 1

### Short-Term (After Gleim SU 1.4 MCQs)
- Can answer MCQs on ERP integration, automation risk, and RPA vs. integration with 75%+ accuracy
- Is prepared to move into Series 2 (IT infrastructure and cloud computing)

## Free Reference Resources

1. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification covering business process automation and ERP topics

2. **ISACA — COBIT Framework**
   - https://www.isaca.org/resources/cobit
   - Governance framework for IT general controls, access management, and automated business processes

3. **NIST Special Publication 800-53 Rev. 5 — Access Control Family**
   - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
   - Reference for role-based access control and segregation-of-duties control design

4. **COSO Internal Control–Integrated Framework**
   - https://www.coso.org/guidance-on-ic
   - Control activities and monitoring components applicable to highly automated ERP environments

5. **AICPA — Emerging Technologies Resources (RPA and Automation)**
   - https://www.aicpa.org/resources/toolkit/emerging-technologies
   - AICPA resources on robotic process automation and its implications for the accounting profession

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- How does an ERP system integrate business processes compared to siloed legacy systems?
- What risks are unique to highly automated, integrated environments?
- What is the difference between RPA and traditional system integration?

### Application Check (Apply/Analyze)
- Given a scenario describing a bot that logs into a screen and copies data, is that RPA or system integration?
- Why does a single ERP access weakness potentially affect multiple financial statement areas at once?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers that call RPA "system integration"?
- Can you identify a segregation-of-duties conflict unique to an integrated ERP access scenario?

## CPA Exam MCQ Themes for Gleim SU 1.4
1. **ERP integration model** — Shared database, cross-module straight-through processing
2. **Automation-specific risks and controls** — Concentration risk, role-based access, automated segregation-of-duties checks
3. **RPA vs. traditional integration** — Presentation-layer bots vs. direct system-to-system data exchange (APIs/middleware)
