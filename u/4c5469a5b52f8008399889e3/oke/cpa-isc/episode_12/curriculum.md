---
topic: "CPA ISC — Testing IT Controls: Design vs. Operating Effectiveness"
episode: 12
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["cpa-isc/episode_09", "cpa-isc/episode_10", "cpa-isc/episode_11"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "3.4"
coverage_type: gap_fill
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 12 Curriculum: Testing IT Controls — Design vs. Operating Effectiveness

## Episode Overview
**Title:** "CPA ISC Episode 12: Testing IT Controls — Design vs. Operating Effectiveness"
**Duration:** 20-25 minutes
**Series:** ISC IT General Controls & Application Controls (Series 3 of 6, Episode 4 of 4 — final episode of the sub-series)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 3.4 — Testing IT Controls
**Exam Section:** Information Systems and Controls (ISC)

## Prerequisites
- Episode 9: IT General Controls (ITGCs) — access, change management, program development, computer operations (Gleim SU 3.1)
- Episode 10: Application Controls — input, processing, and output controls (Gleim SU 3.2)
- Episode 11: Segregation of Duties in IT Environments — compensating controls, toxic combinations, role-based access control (Gleim SU 3.3)
- This episode assumes the candidate already knows *what* ITGCs and application controls are; today covers *how* an auditor actually tests them

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO2:** Identify the four test procedures auditors use to gather evidence about controls: inquiry, observation, inspection, and reperformance
- **LO2a:** Recall which test procedure produces the strongest and weakest forms of audit evidence

### Understand (Comprehension)
- **LO1:** Distinguish testing a control's design from testing its operating effectiveness
- **LO1a:** Explain why a control can be well-designed but still fail on operating effectiveness (and why the reverse — a poorly designed control that "happens to work" — is not a valid substitute for good design)
- **LO4:** Explain how control deficiencies are classified as a deficiency, a significant deficiency, or a material weakness

### Apply (Application)
- **LO3:** Apply sampling concepts to test the operating effectiveness of IT controls, including frequency-based sample sizing
- **LO3a:** Determine the appropriate testing approach (sample vs. full population vs. test-once) for a described control based on how often it operates and whether it is automated or manual

### Analyze (Analysis)
- **LO4a:** Analyze a described control failure to determine whether it is a design deficiency or an operating deficiency, and whether the auditor's evidence supports reliance on the control
- **LO3b:** Compare the sampling logic for automated application controls (test once, plus confirmation that ITGCs support no unauthorized program change) versus manual or IT-dependent manual controls (test a sample across the period)

### Evaluate (Evaluation)
- **LO4b:** Evaluate a fact pattern to classify a control deficiency as a deficiency, significant deficiency, or material weakness, citing the correct severity threshold under PCAOB AS 2201 (issuers) or AU-C 265 (nonissuers)

## Episode Arc Structure

### 1. Hook (3 minutes)
**Opening Scenario:** "The Control That Existed on Paper"
- Brief callback: Episodes 9-11 built the *what* — ITGCs, application controls, segregation of duties
- Cold open: a company has a beautifully documented quarterly access review policy. The policy is perfect. But when the auditor asks for evidence the review actually happened last quarter, there's nothing — no sign-off, no ticket, no email. The control was well-designed. It just never ran.
- The pivot question for today: now that we know what the controls are supposed to be, how does an auditor actually prove whether they work?

### 2. Foundation (5-6 minutes)
**Design Effectiveness vs. Operating Effectiveness**
- Define testing design effectiveness: evaluating whether a control, IF operated as prescribed, would actually prevent or detect a material misstatement — is the control well-designed to address the risk it targets?
- Define testing operating effectiveness: evaluating whether the control actually operated as designed, consistently, throughout the period under audit — did it actually happen, every time, as intended?
- Key exam distinction: a control can pass design and fail operation (the access review policy that was never performed), but a control can never "pass" operation if the design itself is broken — you always test design first, because a well-operated bad control is still a bad control
- Memory framing: "Design asks COULD it work. Operation asks DID it work."

### 3. Deep Dive (8-9 minutes)
**The Four Test Procedures and Sampling Logic**
- The four test procedures used to gather evidence, in ascending order of evidence strength:
  1. **Inquiry** — asking client personnel about the control; weakest form of evidence alone and must be corroborated with other procedures
  2. **Observation** — watching the control being performed; limited to the point in time observed, and subject to the "observer effect" (people perform better when they know they're being watched)
  3. **Inspection** — examining documents, records, or system configurations that evidence the control's operation (e.g., access review sign-offs, change tickets, system-generated logs)
  4. **Reperformance** — the auditor independently re-executes the control to verify it produces the expected result; the strongest form of evidence (e.g., reperforming a reconciliation or re-running an access rights query)
- Note the IT-specific angle: for IT controls, auditors often use Computer-Assisted Audit Techniques (CAATs) and data analytics to inspect system logs and reperform automated controls at scale, across the full population rather than a sample
- Sampling for operating effectiveness:
  - Controls that operate frequently (e.g., daily) — auditors typically test a representative sample spread across the period
  - Controls that operate infrequently (e.g., quarterly access reviews) — auditors may test all or nearly all instances, since the population itself is small
  - Automated application controls — because the same programmed logic applies to every transaction, auditors often need to test the control only once (or after each program change), provided ITGCs (change management, tested back in Episode 9) support the conclusion that the program has not changed since — this ties directly back to the ITGC foundation from Episodes 9-10
  - Manual and IT-dependent manual controls — because a human is involved every time the control runs, auditors must test a sample of instances across the period, since human performance can vary instance to instance

### 4. Application (4-5 minutes)
**Deficiency Classification and MCQ Walkthrough**
- Define Control Deficiency: the design or operation of a control does not allow management or employees, in the normal course of their duties, to prevent or detect and correct misstatements on a timely basis
  - Design deficiency: a necessary control is missing or an existing control is inadequately designed even if operated as intended
  - Operating deficiency: a properly designed control does not operate as designed, or the person performing it lacks the necessary authority or competence
- Define Significant Deficiency: a deficiency, or combination of deficiencies, in internal control that is less severe than a material weakness yet important enough to merit attention by those charged with governance
- Define Material Weakness: a deficiency, or combination of deficiencies, such that there is a reasonable possibility that a material misstatement of the entity's financial statements will not be prevented, or detected and corrected, on a timely basis
- Standards cited: PCAOB AS 2201 (integrated audits of issuers) and AU-C 265, Communicating Internal Control Related Matters Identified in an Audit (nonissuers) — both use the "reasonable possibility" and "important enough to merit attention" thresholds to separate the three severity levels
- Full MCQ walkthrough: a scenario describing a quarterly access review that was never performed — classify as design vs. operating deficiency, then determine severity
- Common wrong-answer traps: assuming every ITGC deficiency is automatically a material weakness; confusing "significant deficiency" (merits governance attention) with "material weakness" (reasonable possibility of undetected material misstatement); mixing up inquiry and observation as equally strong evidence

### 5. Synthesis (2-3 minutes)
**Wrapping Up the ITGC & Application Controls Sub-Series**
- Recap the full four-episode arc: Episode 9 gave us the four ITGC categories as the foundation; Episode 10 gave us application controls sitting on top of that foundation; Episode 11 gave us segregation of duties as a control discipline running through both; Episode 12 gave us the testing methodology that ties it all together — inquiry, observation, inspection, reperformance, sampling logic, and deficiency classification
- The throughline: you cannot rely on a control — automated or manual — until you've tested both its design and its operation, using the right procedure and the right sample
- Preview: Episode 13 begins Series 4 — Information Security Fundamentals: The CIA Triad and Threat Landscape (Gleim SU 4.1), covering confidentiality, integrity, and availability, and the modern threat landscape
- Gleim MCQ call-to-action: Study Unit 3.4 MCQs focusing on design vs. operating effectiveness, the four test procedures ranked by evidence strength, sampling for automated vs. manual controls, and deficiency severity classification

## Key Concepts

1. **Design Effectiveness** — Evaluating whether a control, if operated as prescribed, would actually prevent or detect a material misstatement
2. **Operating Effectiveness** — Evaluating whether a control actually operated as designed, consistently, throughout the period under audit
3. **Inquiry** — Asking client personnel about a control; the weakest form of evidence alone, requiring corroboration
4. **Observation** — Watching a control being performed in real time; limited to the point observed, subject to the observer effect
5. **Inspection** — Examining documents, records, or system configurations evidencing a control's operation
6. **Reperformance** — The auditor independently re-executes the control to confirm it produces the expected result; the strongest form of evidence
7. **Computer-Assisted Audit Techniques (CAATs)** — Data analytics tools auditors use to inspect system logs and reperform automated controls at scale
8. **Control Deficiency** — A control's design or operation fails to allow timely prevention or detection/correction of misstatements
9. **Significant Deficiency** — A deficiency (or combination) less severe than a material weakness but important enough to merit governance attention
10. **Material Weakness** — A deficiency (or combination) creating a reasonable possibility that a material misstatement will not be prevented or detected and corrected on a timely basis

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Knows the four ITGC categories, application control types, and segregation of duties concepts from Episodes 9-11
- Has not yet connected "what the controls are" to "how an auditor proves they work"

### Exit Level (After This Episode)
- Can distinguish design effectiveness testing from operating effectiveness testing
- Can rank the four test procedures by evidence strength and describe each one's limitations
- Can apply sampling logic differently for automated versus manual/IT-dependent manual controls
- Can classify a described control failure as a deficiency, significant deficiency, or material weakness

### Short-Term (After Gleim SU 3.4 MCQs)
- Can correctly classify design vs. operating deficiencies with 75%+ accuracy
- Can select the correct test procedure for a given evidence-gathering scenario
- Can apply the correct severity threshold under PCAOB AS 2201 or AU-C 265 depending on issuer status

## Free Reference Resources

1. **PCAOB Auditing Standard AS 2201: An Audit of Internal Control Over Financial Reporting**
   - https://pcaobus.org/oversight/standards/auditing-standards/details/AS2201
   - Defines deficiency, significant deficiency, and material weakness for integrated audits of issuers

2. **AU-C Section 265: Communicating Internal Control Related Matters Identified in an Audit**
   - https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html
   - Governs deficiency classification and communication requirements for nonissuer audits

3. **AU-C Section 330: Performing Audit Procedures in Response to Assessed Risks**
   - https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html
   - Describes the nature, timing, and extent of tests of controls, including sampling considerations

4. **PCAOB Auditing Standard AS 1105: Audit Evidence**
   - https://pcaobus.org/oversight/standards/auditing-standards/details/AS1105
   - Source standard for the hierarchy of audit evidence and the four test procedures

5. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested on the ISC section, including testing of IT controls under Area III

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you name the four test procedures in order from weakest to strongest evidence?
- What's the difference between testing design and testing operating effectiveness?

### Application Check (Apply/Analyze)
- Given a daily automated edit check versus a quarterly manual access review, how would the sampling approach differ?
- Given a scenario where a control was well-designed but not performed for two months, is that a design or operating deficiency?

### Exam Readiness Check (Evaluate)
- Can you classify a fact pattern as a deficiency, significant deficiency, or material weakness using the "reasonable possibility" threshold?
- Can you identify why reperformance produces stronger evidence than inquiry or observation alone?

## CPA Exam MCQ Themes for Gleim SU 3.4
1. **Design vs. operating effectiveness** — Which is being tested in a given scenario?
2. **Test procedure identification** — Inquiry, observation, inspection, or reperformance — and their relative evidence strength
3. **Sampling logic** — Automated (test once + confirm no unauthorized change) versus manual (test a sample across the period)
4. **Deficiency severity classification** — Deficiency vs. significant deficiency vs. material weakness under PCAOB AS 2201 / AU-C 265
