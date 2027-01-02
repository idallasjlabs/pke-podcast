# Episode 12 Cheat Sheet: Testing IT Controls — Design vs. Operating Effectiveness

## The Big Distinction — Memorize This First

| | Design Effectiveness | Operating Effectiveness |
|---|----------------------|--------------------------|
| **Question asked** | Could it work? | Did it work? |
| **What's evaluated** | The control's blueprint vs. the risk it targets | Whether the blueprint was actually followed, every time |
| **Tested** | First | Second (only after design passes) |
| **Failure example** | Access review policy ignores role changes | Access review policy is fine, but nobody performed it |

> **Memory trick:** "Design = Could it. Operation = Did it." A flawlessly *operated* bad design is still a bad control — always test design first.

## The Four Test Procedures — Ranked by Evidence Strength

| Rank | Procedure | What It Is | Evidence Strength | Weakness |
|------|-----------|------------|--------------------|----------|
| 1 (weakest) | **Inquiry** | Asking client personnel about the control | Weakest — never rely on alone | Memory, honesty, must be corroborated |
| 2 | **Observation** | Watching the control performed live | Weak-Moderate | Point-in-time only; "observer effect" |
| 3 | **Inspection** | Examining documents/records/system configs (sign-offs, tickets, logs) | Strong | Evidence must exist and be retained |
| 4 (strongest) | **Reperformance** | Auditor independently re-executes the control | Strongest | Resource-intensive without CAATs |

> **Mnemonic: "I Own It, Really"** — Inquiry, Observation, Inspection, Reperformance, in ascending order of strength.

**IT-specific note:** Computer-Assisted Audit Techniques (CAATs) let auditors inspect/reperform across full data populations (not just samples) using data analytics — common for IT controls and automated application controls.

## Sampling Logic — The Exam's Favorite Trap

| Control Type | Frequency | Testing Approach |
|-------------|-----------|--------------------|
| Manual / IT-dependent manual | Frequent (e.g., daily) | Sample spread across the whole period |
| Manual / IT-dependent manual | Infrequent (e.g., quarterly) | Test all or nearly all instances (small population) |
| **Automated application control** | Any (runs on every transaction) | **Test once** — IF ITGC change management confirms no unauthorized program change since |
| Manual / IT-dependent manual | Any, involving human judgment | **Always sample across the period** — no "test once" shortcut, ever |

> **Rule of thumb:** Automated = test once + confirm no unauthorized change (via change management, Episode 9). Manual/IT-dependent manual = sample across the period, no matter what.

## Deficiency Severity Classification — Know Cold

| Tier | Definition | Threshold Language |
|------|-----------|---------------------|
| **Control Deficiency** | Design or operation of a control does not allow timely prevention or detection/correction of misstatements | Baseline — any control gap |
| **Significant Deficiency** | Less severe than a material weakness, but important enough to merit attention | "Important enough to merit the attention of those charged with governance" |
| **Material Weakness** | Highest severity | "**Reasonable possibility** that a material misstatement will not be prevented, or detected and corrected, on a timely basis" |

### Two Root Causes of Any Control Deficiency
| Type | Definition | Example |
|------|-----------|---------|
| **Design Deficiency** | A necessary control is missing, or an existing control is inadequately designed — even if operated exactly as intended | Access review policy only checks terminations, ignores role changes |
| **Operating Deficiency** | A properly designed control doesn't operate as designed, or the person performing it lacks authority/competence | Well-designed quarterly review, never actually performed |

### Governing Standards by Entity Type
| Entity Type | Standard | Title |
|------------|----------|-------|
| Issuer (public company, integrated audit) | **PCAOB AS 2201** | An Audit of Internal Control Over Financial Reporting That Is Integrated with An Audit of Financial Statements |
| Nonissuer (private company) | **AU-C 265** | Communicating Internal Control Related Matters Identified in an Audit |

> Same three-tier framework (deficiency / significant deficiency / material weakness) — citation changes based on issuer status, not the underlying definitions.

## Exam Traps to Avoid

1. **"The control operated perfectly, so it must be effective"** → WRONG if the design itself doesn't address the risk. Design is tested first.
2. **"Inquiry confirmed it, so we're done"** → WRONG. Inquiry alone is never sufficient; must be corroborated.
3. **"We observed it once, so it always works this way"** → WRONG. Observation is a snapshot and subject to the observer effect.
4. **"It's automated, so test it once, no other conditions"** → WRONG. Test-once only holds if ITGC change management confirms no unauthorized program change since.
5. **"Any ITGC deficiency is automatically a material weakness"** → WRONG. Must show a reasonable possibility of an undetected material misstatement.
6. **"A deficiency that happened only some of the time isn't a real deficiency"** → WRONG. Inconsistent operation across the period is exactly what operating effectiveness testing is designed to catch.
7. **Confusing significant deficiency with material weakness** → Significant deficiency merits governance attention; material weakness carries reasonable possibility of undetected material misstatement — a higher bar.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ITGC | IT General Control |
| CAAT | Computer-Assisted Audit Technique |
| PCAOB | Public Company Accounting Oversight Board |
| AS | PCAOB Auditing Standard |
| AU-C | Clarified Statements on Auditing Standards |
| GAAS | Generally Accepted Auditing Standards |

## Homework: Gleim SU 3.4 MCQ Focus Areas

1. Design effectiveness vs. operating effectiveness identification in a scenario
2. Ranking the four test procedures (inquiry, observation, inspection, reperformance) by evidence strength
3. Sampling approach: automated (test once + confirm no unauthorized change) vs. manual/IT-dependent manual (sample across the period)
4. Deficiency classification: deficiency vs. significant deficiency vs. material weakness, citing PCAOB AS 2201 (issuers) or AU-C 265 (nonissuers) as appropriate
