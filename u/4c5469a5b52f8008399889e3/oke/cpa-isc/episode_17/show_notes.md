# Episode 17 Show Notes: SOC 1 Engagements — ICFR-Relevant Controls

## Episode Summary

In this episode, Professor Matilda Reyes opens Series 5 of the ISC exam prep podcast by introducing Service Organization Control (SOC) 1 reports — the attestation reports service organizations obtain to communicate information about controls relevant to a user entity's internal control over financial reporting (ICFR). We cover the governing standard (SSAE 18 / AT-C Section 320), the Type 1 vs. Type 2 distinction, complementary user entity controls (CUECs), and how a user auditor actually relies on a SOC 1 report — including a full MCQ walkthrough with wrong-answer elimination.

**Gleim Study Unit:** 5.1 — SOC 1 Engagements
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **SOC 1 reports are scoped to internal control over financial reporting (ICFR)** — this is the defining boundary that separates SOC 1 from SOC 2 (covered next episode)
2. **Governing standard: SSAE 18 (AT-C Section 320)** — "Reporting on an Examination of Controls at a Service Organization Relevant to User Entities' Internal Control Over Financial Reporting"
3. **Type 1 = design only, as of a point in time; Type 2 = design AND operating effectiveness, over a period of time** (typically 6-12 months)
4. **Complementary user entity controls (CUECs)** are never covered by the SOC 1 report itself — the user auditor must independently identify and test them at the client
5. **A clean SOC 1 report is only half the audit evidence** — the user auditor still must evaluate the service auditor's competence/independence, scope, time period coverage (bridge letters if there's a gap), and test CUECs

## Key Concepts Explained

### The Three-Party Relationship
| Party | Role |
|-------|------|
| **Service Organization** | The entity being examined (e.g., a payroll processor) whose controls are the subject of the report |
| **Service Auditor** | The CPA firm engaged by the service organization to examine and report on its controls |
| **User Auditor** | The CPA firm auditing the user entity's (the client's) financial statements, relying on the SOC 1 report as evidence |
| **User Entity** | The organization that outsourced the business process to the service organization |

### Type 1 vs. Type 2 Reports
| | Type 1 | Type 2 |
|---|--------|--------|
| **Addresses** | Fair presentation of system description + suitability of control design | Fair presentation of system description + suitability of design + operating effectiveness |
| **Timeframe** | As of a specific date (point in time) | Over a specified period (typically 6-12 months) |
| **Audit evidence value** | Lower — tells you controls look right on paper | Higher — tells you controls actually worked over time |
| **Typical use** | Rarely sufficient alone to reduce control risk assessment | Generally needed to support reliance on operating effectiveness |

### Complementary User Entity Controls (CUECs)
Controls that the service organization's system description identifies as necessary at the user entity for the service organization's control objectives to be achieved. Example: a payroll processor's controls assume the user entity reviews and approves payroll registers before submission. The SOC 1 report provides **no assurance** over CUECs — testing them is entirely the user auditor's responsibility.

## Exam Tips

- **"Point in time" = Type 1; "throughout the period" / "operating effectiveness" = Type 2** — a reliable exam-stem signal
- **SOC 1 = ICFR.** If the scenario mentions financial statement assertions, transaction processing, or the general ledger, think SOC 1 first (not SOC 2)
- A completely clean SOC 1 report does NOT mean the user auditor is done — CUECs still need independent testing at the client
- If the SOC 1 report period doesn't align with the audit period, consider a **bridge letter (gap letter)**

## MCQ Practice Themes (Gleim SU 5.1)

1. Type 1 vs. Type 2 report content and what each addresses
2. Identifying complementary user entity controls (CUECs) and whose responsibility it is to test them
3. The user auditor's reliance procedures: service auditor competence/independence, scope, time period, bridge letters

## References

- [AICPA — SOC 1 Report Overview](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-1)
- [AT-C Section 320: Reporting on an Examination of Controls at a Service Organization Relevant to User Entities' Internal Control Over Financial Reporting](https://www.aicpa-cima.com/resources/download/at-c-320-reporting-on-an-examination-of-controls-at-a-service-organization)
- [AICPA SOC Suite of Services](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-suite-of-services)
- [SSAE No. 18 — Attestation Standards: Clarification and Recodification](https://www.aicpa-cima.com/resources/download/ssae-no-18)
- [AICPA CPA Exam Blueprints — ISC](https://www.aicpa-cima.com/resources/download/isc-cpa-exam-blueprint)

## Next Episode

**Episode 18:** SOC 2 Engagements — Trust Services Criteria — Security, availability, processing integrity, confidentiality, and privacy (Gleim SU 5.2)
