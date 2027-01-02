# Episode 12 Show Notes: Testing IT Controls — Design vs. Operating Effectiveness

## Episode Summary

In the final episode of the "ISC IT General Controls & Application Controls" sub-series, Professor Matilda Reyes shifts the focus from *what* IT controls are (Episodes 9-11) to *how* auditors actually test whether those controls work. We cover the critical distinction between design and operating effectiveness, the four test procedures auditors use to gather evidence, how sampling logic differs for automated versus manual controls, and how control failures get classified as a deficiency, significant deficiency, or material weakness. The episode closes with a full recap of the four-episode sub-series and a preview of Series 4.

**Gleim Study Unit:** 3.4 — Testing IT Controls
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **Design effectiveness asks "could it work"; operating effectiveness asks "did it work"** — you must test both, and design comes first, because a poorly designed control that operates perfectly is still a bad control
2. **Four test procedures, ranked weakest to strongest evidence:** inquiry, observation, inspection, reperformance
3. **Sampling logic depends on frequency and automation:** frequent controls get a period-spanning sample; infrequent controls may get tested in full; automated controls can often be tested once (plus confirmation of no unauthorized program change); manual and IT-dependent manual controls require sampling across the period every time
4. **A control deficiency has two root causes:** a design deficiency (control missing or inadequate) or an operating deficiency (good design, poor or absent execution)
5. **Three severity tiers exist:** deficiency, significant deficiency, and material weakness — the "reasonable possibility of an undetected material misstatement" threshold separates a material weakness from a significant deficiency

## Key Concepts Explained

### Design Effectiveness vs. Operating Effectiveness
- **Design effectiveness:** Would this control, if operated as prescribed, actually prevent or detect a material misstatement? Evaluates the control's blueprint against the risk it targets.
- **Operating effectiveness:** Did this control actually operate as designed, consistently, throughout the period? Evaluates whether the blueprint was actually followed, every time.
- A control can pass design and fail operation (e.g., a well-designed quarterly access review that was never performed). A control that operates flawlessly but was poorly designed to begin with is still deficient — design is tested first.

### The Four Test Procedures — Evidence Strength Comparison

| Procedure | Description | Evidence Strength | Key Limitation |
|-----------|-------------|-------------------|-----------------|
| **Inquiry** | Asking client personnel about the control | Weakest | Must be corroborated; relies on memory/honesty |
| **Observation** | Watching the control being performed | Weak-to-Moderate | Point-in-time only; subject to the "observer effect" |
| **Inspection** | Examining documents, records, or system configurations (sign-offs, tickets, logs) | Strong | Requires the evidence to actually exist and be retained |
| **Reperformance** | Auditor independently re-executes the control | Strongest | Can be resource-intensive without CAATs/data analytics |

Computer-Assisted Audit Techniques (CAATs) let auditors extend inspection and reperformance across full data populations rather than small samples — especially useful for IT controls.

### Sampling Logic by Control Type

| Control Type | Testing Approach |
|-------------|-------------------|
| Frequent manual/IT-dependent manual control (e.g., daily) | Sample spread across the period |
| Infrequent manual control (e.g., quarterly access review) | Test all or nearly all instances (small population) |
| Automated application control | Test once, provided ITGC change management confirms no unauthorized program change since |
| Manual / IT-dependent manual control (any frequency involving human judgment) | Always sample across the period — no "test once" shortcut |

### Deficiency Classification
- **Control Deficiency:** Design or operation of a control does not allow timely prevention or detection/correction of misstatements.
  - *Design deficiency* — a needed control is missing or inadequately designed, even if operated as intended.
  - *Operating deficiency* — a properly designed control doesn't operate as designed, or the person performing it lacks authority or competence.
- **Significant Deficiency:** Less severe than a material weakness, but important enough to merit the attention of those charged with governance.
- **Material Weakness:** A reasonable possibility that a material misstatement will not be prevented, or detected and corrected, on a timely basis.
- Governing standards: **PCAOB AS 2201** (integrated audits of issuers) and **AU-C 265** (nonissuers) — same three-tier framework, different citation depending on issuer status.

## Exam Tips

- "Design asks could it, operation asks did it" — always test design first
- Never rely on inquiry alone — it must be corroborated by another procedure
- Automated controls: test once + confirm no unauthorized program change (ties back to Episode 9's change management coverage)
- Manual/IT-dependent manual controls: always sample across the period, regardless of frequency
- Not every deficiency is a material weakness — look for the "reasonable possibility of an undetected material misstatement" language before jumping to that conclusion
- Watch for questions that test whether you can identify design vs. operating deficiency *before* asking about severity

## MCQ Practice Themes (Gleim SU 3.4)

1. Design effectiveness vs. operating effectiveness identification
2. Test procedure identification and evidence-strength ranking
3. Sampling approach for automated vs. manual/IT-dependent manual controls
4. Deficiency severity classification (deficiency / significant deficiency / material weakness)

## References

- [PCAOB Auditing Standard AS 2201: An Audit of Internal Control Over Financial Reporting](https://pcaobus.org/oversight/standards/auditing-standards/details/AS2201)
- [AU-C Section 265: Communicating Internal Control Related Matters Identified in an Audit](https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html)
- [AU-C Section 330: Performing Audit Procedures in Response to Assessed Risks](https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html)
- [PCAOB Auditing Standard AS 1105: Audit Evidence](https://pcaobus.org/oversight/standards/auditing-standards/details/AS1105)
- [AICPA CPA Exam Blueprints — ISC Section](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)

## Next Episode

**Episode 13:** Information Security Fundamentals: The CIA Triad and Threat Landscape — the start of Series 4, covering confidentiality, integrity, and availability, plus common threat actors and attack vectors (Gleim SU 4.1)
