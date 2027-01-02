---
topic: "CPA ISC — Information Systems and Controls"
episode: 20
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["Episode 17: SOC 1 Engagements: ICFR-Relevant Controls", "Episode 18: SOC 2 Engagements: Trust Services Criteria", "Episode 19: SOC 3 Reports and Other Attestation Engagements"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "5.4"
coverage_type: reinforcement
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 20 Curriculum: SOC Engagement Planning and Reporting

## Episode Overview
**Title:** "CPA ISC Episode 20: SOC Engagement Planning and Reporting"
**Duration:** 20-25 minutes
**Series:** ISC SOC Engagements (Series 5 of 6, Episode 20 of 20 — Episode 4 of 4, series finale)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review for the Information Systems and Controls (ISC) Discipline section
**Gleim Study Unit:** 5.4 — SOC Engagement Planning and Reporting
**Exam Section:** Information Systems and Controls (ISC)
**Coverage Type:** Reinforcement — this episode consolidates and applies the SOC 1/2/3 framework from Episodes 17-19 through the lens of practitioner responsibilities, planning, and reporting outcomes

## Prerequisites
- Episode 17 (Gleim SU 5.1): SOC 1, AT-C 320, Type 1/Type 2, CUECs
- Episode 18 (Gleim SU 5.2): SOC 2, Trust Services Criteria, restricted-use
- Episode 19 (Gleim SU 5.3): SOC 3, SOC for Cybersecurity, SOC for Supply Chain, AT-C 105/205

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Identify the practitioner's responsibilities in planning a SOC engagement, including scoping the system description
- **LO2:** Identify the components of management's written assertion in a SOC report

### Understand (Comprehension)
- **LO3:** Explain the concept of subservice organizations and the carve-out vs. inclusive method of reporting
- **LO4:** Explain qualified, unqualified, and adverse opinions on a SOC engagement

### Apply (Application)
- Determine, given a scenario describing a service organization's use of a data center subservice organization, whether the carve-out or inclusive method is being applied and what that means for the user auditor
- Identify what should be included in management's written assertion for a given SOC engagement scenario

### Analyze (Analysis)
- Compare the practitioner's planning responsibilities across SOC 1 and SOC 2 engagements (system description scoping, risk assessment, materiality considerations)
- Analyze a scenario involving control exceptions to determine whether a qualified opinion is warranted, and if so, on what basis

### Evaluate (Evaluation)
- Assess, given a described set of test exceptions across multiple control objectives, whether the appropriate SOC report opinion is unqualified, qualified, or adverse — the capstone scenario-analysis pattern for this series

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "The Practitioner's Side of the Desk"
- Quick callback: Episodes 17-19 covered SOC 1, SOC 2, SOC 3, and the extended attestation family from the perspective of what each report IS and who reads it
- Reframe: today we sit on the OTHER side of the desk — the practitioner (service auditor) actually planning and performing the engagement, and the service organization's management actually preparing for it
- Set up the tension: before a single control is tested, someone has to decide exactly what's IN the system description and what's NOT — and that scoping decision drives everything downstream

### 2. Foundation (5-6 minutes)
**Planning a SOC Engagement: Scoping the System Description**
- Explain the practitioner's planning responsibilities: understanding the service organization's system, identifying the boundaries of the system to be described, assessing risks of material misstatement in the description, and determining the control objectives (SOC 1) or Trust Services Criteria (SOC 2) that are relevant
- Explain "scoping the system description" — deciding which components (infrastructure, software, people, procedures, data) are included in the description, and over what period (for a Type 2 engagement)
- Reinforce that this scoping decision directly determines what a user auditor or other report reader can and cannot rely on — an improperly scoped description creates gaps in reliance
- Introduce management's responsibilities in this planning phase: management prepares the system description and provides the practitioner with a written assertion (discussed further below)

### 3. Deep Dive (8-9 minutes)
**Subservice Organizations, Management's Assertion, and Opinion Types**
- Define subservice organizations: third parties the service organization itself uses to perform functions relevant to the system being reported on (e.g., a payroll processor that uses a separate cloud data center provider)
- Explain the two methods for handling subservice organizations in the system description: the **carve-out method** (subservice organization's controls are excluded from the description and from the practitioner's testing; the description identifies the control objectives expected to be met by the subservice organization, essentially treating them like a CUEC owed by a third party rather than the user entity) and the **inclusive method** (subservice organization's controls ARE included in the description and are tested by the practitioner, typically requiring the practitioner to either test those controls directly or rely on the subservice organization's own SOC report)
- Explain management's written assertion: a required component of every SOC engagement in which management asserts that the system description is fairly presented, the controls were suitably designed, and (for Type 2) the controls operated effectively — this assertion is what the practitioner is actually opining on
- Walk through the three possible opinion types: **unqualified (unmodified)** — no material exceptions, the description is fairly presented and controls are suitably designed/operating effectively; **qualified** — one or more material exceptions exist, but they are not pervasive enough to invalidate the whole report, so the opinion is modified to describe the specific exception; **adverse** — exceptions are so pervasive or significant that the controls are NOT fairly presented or did NOT operate effectively as a whole
- Tie back to prior episodes: this same opinion framework (unqualified/qualified/adverse) applies whether the underlying report is SOC 1, SOC 2, or the broader attestation family from Episode 19

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through a full CPA exam-style MCQ requiring the candidate to determine whether a described set of exceptions warrants a qualified vs. adverse opinion, with wrong-answer elimination
- Exam tip: isolated, non-pervasive exceptions in one control objective → qualified opinion; pervasive exceptions across most or all control objectives → adverse opinion
- Exam tip: carve-out method means subservice organization controls are excluded from testing — the user auditor must separately obtain assurance over those (often via the subservice organization's own SOC report); inclusive method means they're already tested and included

### 5. Synthesis (2-3 minutes)
**Bringing It All Together — Series 5 Wrap-Up**
- The practitioner's planning work — scoping the system description — determines the boundaries of everything a report reader can rely on
- Subservice organizations are handled via carve-out (excluded, separately assured) or inclusive (tested and included) methods
- Management's written assertion is what the practitioner actually opines on — fair presentation, suitable design, and (Type 2) operating effectiveness
- Opinions run unqualified → qualified → adverse, based on the materiality and pervasiveness of exceptions
- Series wrap-up: across Episodes 17-20, we built the full SOC framework — SOC 1's ICFR focus, SOC 2's Trust Services Criteria, SOC 3/Cybersecurity/Supply Chain's general-use extensions, and now the planning/reporting mechanics that tie it all together
- Preview: Series 6 begins with Episode 21, "Data Governance Frameworks and Data Quality," shifting focus from third-party assurance engagements to how organizations govern and manage the quality of their own data (Gleim SU 6.1)
- Gleim MCQ call-to-action: Study Unit 5.4 MCQs focusing on subservice organization treatment (carve-out vs. inclusive), components of management's assertion, and determining the correct opinion type from a fact pattern

## Key Concepts

1. **System Description** — Management's description of the service organization's system, including infrastructure, software, people, procedures, and data, that forms the subject matter of a SOC report
2. **Scoping** — The practitioner's determination of what is included within the boundaries of the system description and the relevant period (for Type 2 engagements)
3. **Subservice Organization** — A third party used by the service organization to perform functions that are part of the system being reported on
4. **Carve-Out Method** — Excludes the subservice organization's controls from the system description and the practitioner's testing; the description identifies the control objectives expected of the subservice organization
5. **Inclusive Method** — Includes the subservice organization's controls within the system description, requiring the practitioner to test them (directly or through reliance on the subservice organization's own report)
6. **Management's Written Assertion** — Management's required written statement that the system description is fairly presented, controls are suitably designed, and (Type 2) operated effectively; the subject of the practitioner's opinion
7. **Unqualified (Unmodified) Opinion** — No material exceptions; description fairly presented, controls suitably designed and (Type 2) operating effectively
8. **Qualified Opinion** — Material but non-pervasive exceptions exist; the opinion is modified to describe them
9. **Adverse Opinion** — Exceptions are so pervasive or significant that the description/controls are not fairly presented or did not operate effectively as a whole

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands SOC 1, SOC 2, and SOC 3/extended family reports as report TYPES (Episodes 17-19)

### Exit Level (After This Episode)
- Can describe the practitioner's SOC engagement planning responsibilities, including scoping the system description
- Can distinguish carve-out from inclusive method for subservice organizations
- Can identify the components of management's written assertion
- Can determine the appropriate opinion type (unqualified, qualified, adverse) from a fact pattern involving exceptions
- Has a consolidated view of the entire SOC framework across Series 5

### Short-Term (After Gleim SU 5.4 MCQs)
- Can answer MCQs on carve-out vs. inclusive method with 75%+ accuracy
- Can correctly classify opinion type given a described set of exceptions
- Is ready to transition into Series 6 (Data Governance) with a complete SOC foundation

## Free Reference Resources

1. **AICPA — SOC 1 Guide: Reporting on Controls at a Service Organization**
   - https://www.aicpa-cima.com/resources/download/soc-1-guide
   - Detailed guidance on planning, scoping, and subservice organization treatment

2. **AT-C Section 320: Reporting on an Examination of Controls at a Service Organization**
   - https://www.aicpa-cima.com/resources/download/at-c-320-reporting-on-an-examination-of-controls-at-a-service-organization
   - Includes requirements for management's assertion and opinion types

3. **AT-C Section 205: Examination Engagements**
   - https://www.aicpa-cima.com/resources/download/at-c-205-examination-engagements
   - Governs opinion formation for examination-level attestation engagements generally

4. **AICPA — Subservice Organizations: Carve-Out vs. Inclusive Method Guidance**
   - https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-1
   - Practical guidance on the two subservice organization reporting methods

5. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa-cima.com/resources/download/isc-cpa-exam-blueprint
   - Official content specification outlining what's tested on the ISC section

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- What does it mean to "scope" a system description?
- What's the difference between the carve-out and inclusive methods for subservice organizations?
- What are the three SOC opinion types?

### Application Check (Apply/Analyze)
- Given a scenario where a service organization's system description excludes a data center provider's controls but lists expected control objectives for that provider, which method is being used?
- Given a fact pattern with isolated exceptions in one control area, is the appropriate opinion qualified or adverse?

### Exam Readiness Check (Evaluate)
- Can you distinguish a qualified opinion (limited, non-pervasive exceptions) from an adverse opinion (pervasive exceptions)?
- Can you identify what management's written assertion must include, and explain why the practitioner's opinion is written in reference to it?

## CPA Exam MCQ Themes for Gleim SU 5.4
1. **Practitioner planning responsibilities** — scoping the system description
2. **Carve-out vs. inclusive method** for subservice organizations
3. **Components of management's written assertion**
4. **Determining opinion type** (unqualified, qualified, adverse) from a fact pattern
