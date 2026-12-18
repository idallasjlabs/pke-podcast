---
topic: "CPA ISC — Information Systems and Controls"
episode: 21
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["Gleim SU 5.4 — SOC Engagement Planning and Reporting"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "6.1"
coverage_type: overview
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 21 Curriculum: Data Governance Frameworks and Data Quality

## Episode Overview
**Title:** "CPA ISC Episode 21: Data Governance Frameworks and Data Quality"
**Duration:** 20-25 minutes
**Series:** Series 6 of 6 — Data Governance, Emerging Technology, and Comprehensive Review (Episode 1 of 4 in this series)
**Overall Episode:** 21 of 24
**Target Audience:** CPA (Certified Public Accountant) candidate actively studying with Gleim CPA Review for the ISC (Information Systems and Controls) Discipline section
**Gleim Study Unit:** 6.1 — Data Governance Frameworks and Data Quality
**Exam Section:** Information Systems and Controls (ISC) — a CPA Evolution Discipline section

## Prerequisites
- Completion of Series 5 (SOC Engagements), particularly Episode 20 — SOC Engagement Planning and Reporting (Gleim SU 5.4)
- General familiarity with IT General Controls (ITGCs) from Series 3
- Basic understanding that financial reporting relies on underlying data being accurate and complete

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1a:** Define a data governance framework and state its overall purpose
- **LO1b:** Name the three key data governance roles: Data Owner, Data Steward, Data Custodian
- **LO2a:** List the four data quality dimensions: accuracy, completeness, consistency, timeliness

### Understand (Comprehension)
- **LO1c:** Explain how each data governance role (Data Owner, Data Steward, Data Custodian) differs in accountability versus day-to-day execution
- **LO2b:** Explain what each data quality dimension means in practice and why poor data quality threatens reliable financial reporting
- **LO3a:** Explain the concept of data lineage and how it traces data from origin to final reported use

### Apply (Application)
- **LO3b:** Apply data lineage concepts to determine how an auditor would substantiate a financial statement assertion back to its source system
- **LO4a:** Identify the components required in a data retention policy (regulatory, tax, and legal drivers)

### Analyze (Analysis)
- **LO4b:** Analyze a data disposal scenario to determine whether the method used (e.g., cryptographic erasure vs. simple deletion) satisfies secure disposal requirements
- **LO3c:** Analyze how a break in data lineage would undermine IT General Controls (ITGC) testing

### Evaluate (Evaluation)
- **LO1d:** Evaluate a scenario to determine which data governance role (Owner, Steward, or Custodian) is accountable when a data quality failure occurs — a common CPA exam MCQ pattern
- **LO2c:** Evaluate whether a described data set satisfies all four data quality dimensions, or identify which dimension has failed

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "Garbage In, Restatement Out"
- Brief callback to Episode 20 and the close of the SOC Engagements series
- Introduce Series 6, the final series of the ISC podcast
- Opening scenario: a company's revenue dashboard shows three different numbers depending on which system you check — whose fault is that, and why should an auditor care?
- Set up the tension: modern audits increasingly rely on client-generated data extracts and analytics — if the underlying data governance is broken, everything built on top of it is suspect

### 2. Foundation (5-6 minutes)
**Data Governance Framework and the Three Key Roles**
- Define a data governance framework: the policies, roles, standards, and processes that ensure data is managed as a strategic asset with clear accountability, defined quality standards, and lifecycle management
- Explain why this matters for financial reporting and IT General Controls (ITGCs) — ungoverned data undermines the reliability of everything downstream, including automated application controls and analytics
- The three roles, using an analogy: think of data like a piece of real property
  - **Data Owner** — the business-side, typically senior, individual accountable for a specific data domain (e.g., VP of Finance owns the general ledger data domain); makes classification, quality, and access decisions
  - **Data Steward** — the subject matter expert who manages day-to-day data quality rules, definitions, and standards for that domain; the "property manager"
  - **Data Custodian** — the technical/IT role (e.g., database administrators, infrastructure teams) responsible for the safe storage, transport, and technical protection of the data; the "security guard and building engineer"
- Exam trap: Owner is accountable, Steward and Custodian are responsible for execution — the exam tests this accountability-vs-responsibility distinction constantly

### 3. Deep Dive (8-9 minutes)
**Data Quality Dimensions, Data Lineage, and Retention/Disposal**
- The four data quality dimensions, explained with a financial reporting example each:
  - **Accuracy** — data correctly reflects reality (e.g., an invoice amount matches the actual amount billed)
  - **Completeness** — no missing required data (e.g., every shipment has a corresponding revenue transaction recorded)
  - **Consistency** — data agrees across systems (e.g., customer balance in the subledger matches the general ledger)
  - **Timeliness** — data is current and available when needed (e.g., month-end close data is available before the close deadline)
- Data lineage: the ability to trace data from its point of origin through every transformation to its final reported use
  - Why it matters for audit trails: lets an auditor verify where a number came from and how it changed, supporting substantiation of financial statement assertions (existence, completeness, accuracy)
  - Direct link to IT General Controls (ITGC) testing — without lineage, an auditor cannot test change management or data integrity controls with confidence
- Data retention and disposal policy requirements
  - Retention: how long data must be kept, driven by regulatory, tax, and legal requirements (e.g., IRS recordkeeping rules, industry-specific regulations)
  - Disposal: secure, irreversible destruction once the retention period ends — cryptographic erasure, physical destruction of media — to reduce risk exposure and comply with privacy regulations
  - Exam trap: "delete" is not the same as "securely dispose" — simple deletion often leaves data recoverable

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through a full CPA exam-style MCQ testing which data governance role is accountable in a given scenario
- Wrong-answer elimination technique: distinguish "who decided the classification" (Owner) from "who wrote the validation rule" (Steward) from "who configured the database permissions" (Custodian)
- Exam tip: When the question emphasizes business accountability, the answer is usually Data Owner; when it emphasizes technical safeguarding, it's usually Data Custodian
- Quick-fire scenario check: identify which data quality dimension has failed in a described situation

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- Recap: data governance framework = accountability + quality standards + lifecycle management
- Three roles: Owner (accountable), Steward (data quality rules), Custodian (technical protection)
- Four data quality dimensions: accuracy, completeness, consistency, timeliness
- Data lineage supports audit trails and ITGC testing; retention/disposal policy reduces risk and satisfies regulatory requirements
- Preview: Episode 22 covers data analytics and continuous auditing/monitoring (Gleim SU 6.2)
- Gleim MCQ call-to-action: Study Unit 6.1, focusing on role accountability scenarios, data quality dimension identification, and data lineage's role in audit trail support

## Key Concepts

1. **Data Governance Framework** — The policies, roles, standards, and processes that ensure data is managed as a strategic asset with clear accountability, quality standards, and lifecycle management
2. **Data Owner** — The business-side individual, typically senior, accountable for a specific data domain's quality, classification, and access decisions
3. **Data Steward** — The subject matter expert responsible for day-to-day data quality rules, definitions, and standards within a data domain
4. **Data Custodian** — The technical/IT role responsible for the safe storage, transport, and technical protection of data (e.g., database administrators, infrastructure teams)
5. **Data Accuracy** — The dimension of data quality confirming that data correctly reflects the real-world event or object it represents
6. **Data Completeness** — The dimension of data quality confirming no required data is missing
7. **Data Consistency** — The dimension of data quality confirming data agrees across different systems and sources
8. **Data Timeliness** — The dimension of data quality confirming data is current and available when needed for decision-making or reporting
9. **Data Lineage** — The ability to trace data from its point of origin through every transformation to its final reported use, supporting audit trail verification
10. **Data Retention and Disposal Policy** — Rules specifying how long data must be kept (driven by regulatory, tax, and legal requirements) and requiring secure, irreversible disposal once the retention period ends

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands IT General Controls (ITGCs) at a foundational level
- Knows that financial reporting relies on underlying data being reliable
- Has completed the SOC Engagements series (Series 5)

### Exit Level (After This Episode)
- Can define a data governance framework and its purpose
- Can distinguish Data Owner, Data Steward, and Data Custodian by accountability versus execution
- Can identify all four data quality dimensions and recognize scenario-based failures of each
- Can explain data lineage's role in supporting audit trails and ITGC testing
- Can identify the requirements of a data retention and disposal policy

### Short-Term (After Gleim SU 6.1 MCQs)
- Can answer MCQs on data governance role accountability with 75%+ accuracy
- Can identify which data quality dimension is violated in a given scenario
- Can distinguish "delete" from "securely dispose" in exam scenarios

## Free Reference Resources

1. **AICPA & CIMA — Information Systems and Controls (ISC) Exam Blueprints**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested on the ISC Discipline section, including data governance topics

2. **NIST (National Institute of Standards and Technology) SP 800-88: Guidelines for Media Sanitization**
   - https://csrc.nist.gov/publications/detail/sp/800-88/rev-1/final
   - Authoritative federal guidance on secure data disposal methods, including cryptographic erasure

3. **ISACA — Data Governance and Data Quality Resources**
   - https://www.isaca.org/resources
   - Practitioner guidance on data governance frameworks, roles, and data quality management aligned with IT audit practice

4. **DAMA International — DAMA-DMBOK (Data Management Body of Knowledge) Overview**
   - https://www.dama.org/cpages/body-of-knowledge
   - Industry-standard reference for data governance roles, data quality dimensions, and data lifecycle management

5. **AICPA Trust Services Criteria — Data Classification and Handling**
   - https://www.aicpa.org/interestareas/frc/assuranceadvisoryservices/trustdataintegritytaskforce.html
   - Cross-reference to how data governance concepts connect to Trust Services Criteria covered in Series 5 (SOC engagements)

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you name the three data governance roles and state which one is accountable versus responsible for execution?
- What are the four data quality dimensions?
- What is data lineage, and why does it matter to an auditor?

### Application Check (Apply/Analyze)
- Given a scenario describing a data quality failure, can you identify which of the four dimensions was violated?
- Given a scenario where data cannot be traced from source system to financial statement, what audit risk does that create?
- Does a described disposal method (e.g., dragging a file to the trash) satisfy secure disposal requirements?

### Exam Readiness Check (Evaluate)
- Can you determine which data governance role is accountable in a given exam scenario?
- Can you distinguish retention requirements (how long) from disposal requirements (how destroyed)?

## CPA Exam MCQ Themes for Gleim SU 6.1
1. **Data governance role accountability** — Owner vs. Steward vs. Custodian in a given scenario
2. **Data quality dimension identification** — accuracy, completeness, consistency, or timeliness failure
3. **Data lineage and audit trail support** — how lineage substantiates financial statement assertions
4. **Retention vs. disposal requirements** — regulatory drivers for how long, secure methods for how destroyed
