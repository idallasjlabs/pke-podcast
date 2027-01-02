---
topic: "CPA ISC — Information Systems and Controls"
episode: 10
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["ISC Episode 9: IT General Controls (Gleim SU 3.1)"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "3.2"
coverage_type: overview
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 10 Curriculum: Application Controls — Input, Processing, and Output Controls

## Episode Overview
**Title:** "CPA ISC Episode 10: Application Controls — Input, Processing, and Output Controls"
**Duration:** 20-25 minutes
**Series:** ISC IT General Controls & Application Controls (Series 3 of 6) — Episode 2 of 4
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 3.2 — Application Controls
**Exam Section:** Information Systems and Controls (ISC)

## Prerequisites
- Episode 9 (Gleim SU 3.1): the four categories of IT General Controls (ITGCs) — access, change management, program development, and computer operations
- Understanding that ITGCs are pervasive controls operating across the entire IT environment
- Basic familiarity with transaction cycles (e.g., order-to-cash, procure-to-pay) is helpful but not required

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1a:** Define an application control and distinguish it from an IT general control (ITGC)
- **LO1b:** List the three named input controls: edit checks, validity checks, and completeness checks

### Understand (Comprehension)
- **LO1c:** Explain the difference between an edit check (format correctness), a validity check (existence in an authorized master file), and a completeness check (nothing missing)
- **LO2a:** Explain how a run-to-run total confirms that nothing was added, lost, or duplicated between processing stages
- **LO2b:** Explain how a reasonableness check compares processed data against an expected range or independent benchmark

### Apply (Application)
- **LO3a:** Apply distribution controls to a scenario involving restricted report access
- **LO3b:** Apply reconciliation of output to input to confirm end-to-end processing integrity in a given scenario

### Analyze (Analysis)
- **LO4a:** Analyze why automated application controls reduce the risk of manual data entry errors compared to manual controls
- **LO4b:** Analyze the dependency between application controls and the ITGCs (from Episode 9) that support them — specifically, how a weak change management control could silently disable an edit check

### Evaluate (Evaluation)
- **LO4c:** Evaluate a CPA exam scenario to determine whether a described control is an input, processing, or output control, and whether it is functioning as designed

## Episode Arc Structure

### 1. Hook (3 minutes)
**Opening Scenario:** "The Typo That Cost Six Figures"
- A brief scenario: a data entry clerk transposes digits on a vendor invoice, and no automated check catches it before payment
- The question for today: what stops that error before it becomes a check in the mail?
- Bridge from Episode 9's IT general controls (the pervasive environment) down into application controls (the specific transaction)

### 2. Foundation (5 minutes)
**Application Controls vs. IT General Controls**
- Quick callback to Episode 9: ITGCs (access, change management, program development, computer operations) are pervasive — they apply across all systems
- Application controls are embedded within a specific business application or transaction cycle (e.g., accounts payable, payroll, order entry)
- The three-stage model: input controls → processing controls → output controls
- Why auditors care: AU-C 315 and AU-C 330 require auditors to understand and test relevant controls, including automated application controls, as part of assessing risk of material misstatement

### 3. Deep Dive (9-10 minutes)
**Input, Processing, and Output Controls in Detail**
- **Input controls:**
  - Edit checks — format correctness (numeric-only fields, date format, alphanumeric restrictions)
  - Validity checks — does the code exist in an approved master file (valid vendor number, valid general ledger account code)
  - Completeness checks — required fields populated, sequence checks for missing batches/records, paired with limit/range checks and check digit verification
- **Processing controls:**
  - Run-to-run totals — control totals carried forward and compared between processing runs/stages to confirm nothing added, lost, or duplicated
  - Reasonableness checks — computed/processed data compared to an expected range or independent data source (e.g., current payroll vs. prior period)
  - Brief mention of batch totals and hash totals as related concepts that feed run-to-run comparisons
- **Output controls:**
  - Distribution controls — restricting report/output access to authorized recipients only
  - Reconciliation of output to input — comparing output totals back to original input control totals, closing the loop on processing integrity
- **Automated vs. manual controls:**
  - Automated controls apply consistently to every transaction, execute identical logic every time, and enforce validation at the point of entry
  - Manual controls are subject to human inconsistency and fatigue
  - The catch: automated application controls are only as reliable as the ITGCs supporting them — if change management (Episode 9) is weak, an edit check could be silently modified or disabled without detection

### 4. Application (5-6 minutes)
**MCQ Walkthrough and Exam Strategy**
- Full MCQ walkthrough distinguishing an edit check from a validity check from a completeness check
- Full MCQ walkthrough on identifying a run-to-run total vs. a reasonableness check
- Common wrong-answer traps: confusing "validity check" with "edit check," confusing "reconciliation of output to input" with a simple report review
- Exam tip: match the control to its stage — input, processing, or output — before matching it to its definition

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- Application controls live inside the transaction; ITGCs surround the whole environment
- Three stages, six named controls: edit checks, validity checks, completeness checks (input); run-to-run totals, reasonableness checks (processing); distribution controls, output-to-input reconciliation (output)
- Automated controls reduce manual entry error risk — but only if the ITGC foundation from Episode 9 holds
- Preview: Episode 11 covers segregation of duties in IT environments (Gleim SU 3.3)
- Gleim MCQ call-to-action: Study Unit 3.2 MCQs focusing on classifying controls by stage and matching automated control benefits to error prevention

## Key Concepts

1. **Application Control** — A control embedded within a specific business application or transaction cycle, designed to ensure the completeness, accuracy, and validity of transactions processed by that application
2. **Edit Check** — An input control that verifies data conforms to a required format (e.g., numeric-only field, valid date format)
3. **Validity Check** — An input control that verifies a code or value exists in an approved master file (e.g., valid vendor number, valid GL account code)
4. **Completeness Check** — An input control confirming all required fields are populated and no records or batches are missing, often paired with sequence checks
5. **Run-to-Run Total** — A processing control in which control totals are carried forward and compared between processing stages to confirm nothing was added, lost, or duplicated
6. **Reasonableness Check** — A processing control comparing computed or processed output against an expected range or independent data source
7. **Distribution Control** — An output control restricting report or output distribution to authorized recipients only
8. **Reconciliation of Output to Input** — An output control comparing output totals back to original input control totals to confirm end-to-end processing integrity
9. **IT General Control (ITGC)** — A pervasive control (access, change management, program development, computer operations) that applies across the entire IT environment, as covered in Episode 9
10. **COBIT (Control Objectives for Information and Related Technologies)** — An IT governance and control framework referenced when evaluating the design of both general and application controls

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands the four ITGC categories from Episode 9
- Knows that ITGCs are pervasive across the IT environment

### Exit Level (After This Episode)
- Can define and distinguish edit checks, validity checks, and completeness checks
- Can explain run-to-run totals and reasonableness checks as processing controls
- Can explain distribution controls and output-to-input reconciliation as output controls
- Can explain why automated controls reduce manual data entry error risk
- Can articulate the dependency between application controls and ITGCs

### Short-Term (After Gleim SU 3.2 MCQs)
- Can classify a described control as input, processing, or output with 75%+ accuracy
- Can distinguish an edit check from a validity check on sight
- Can apply the ITGC-dependency concept to scenario-based MCQs

## Free Reference Resources

1. **AU-C Section 315: Understanding the Entity and Its Environment and Assessing the Risks of Material Misstatement**
   - https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html
   - Requires the auditor to understand relevant controls, including application controls, when assessing risk

2. **AU-C Section 330: Performing Audit Procedures in Response to Assessed Risks**
   - https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html
   - Guidance on testing the operating effectiveness of controls, including automated application controls

3. **ISACA COBIT 2019 Framework Introduction**
   - https://www.isaca.org/resources/cobit
   - IT governance framework used to evaluate design of general and application controls

4. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested on the ISC Discipline section

5. **PCAOB Staff Guidance on Auditing Accounting Estimates and Use of Data/Technology**
   - https://pcaobus.org/oversight/standards/auditing-standards
   - Background on how automated controls and data-driven processing intersect with audit procedures

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you name the three input controls and define each in one sentence?
- What is the difference between a run-to-run total and a reasonableness check?
- What are the two named output controls?

### Application Check (Apply/Analyze)
- Given a scenario describing a control, can you classify it as input, processing, or output?
- Given a weak change management control from Episode 9, can you explain how it could undermine an automated edit check?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers on MCQs that confuse a validity check with an edit check?
- Can you identify why an automated control is more reliable than a manual control for high-volume transactions — and its limiting dependency?

## CPA Exam MCQ Themes for Gleim SU 3.2
1. **Classifying controls by stage** — Is this an input, processing, or output control?
2. **Edit check vs. validity check vs. completeness check** — Precise definitional distinctions
3. **Automated vs. manual control reliability** — Why automation reduces (but doesn't eliminate) error risk, and its dependency on ITGCs
