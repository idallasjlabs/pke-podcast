# Episode 17 Cheat Sheet: SOC 1 Engagements — ICFR-Relevant Controls

## The Governing Standard — Know Cold

| Item | Detail |
|------|--------|
| Standard | Statement on Standards for Attestation Engagements (SSAE) 18 |
| Codified as | AT-C Section 320 |
| Full title | *Reporting on an Examination of Controls at a Service Organization Relevant to User Entities' Internal Control Over Financial Reporting* |
| Scope anchor | Internal Control over Financial Reporting (ICFR) — SOC 1's defining boundary |

> **Memory trick:** SOC **1** = **1** thing matters: ICFR (financial reporting controls). If you see "1," think "financials."

## Type 1 vs. Type 2 — The Core Distinction

| | Type 1 | Type 2 |
|---|--------|--------|
| Opinion covers | Fair presentation of system description + suitable design | Fair presentation + suitable design + **operating effectiveness** |
| Timeframe | Point in time (a specific date) | Period of time (typically 6-12 months) |
| Evidence strength | Weaker — "looked right on paper" | Stronger — "actually worked over time" |
| Exam signal words | "as of," "point in time" | "throughout the period," "operated effectively" |

## SOC 1 Three-Party Relationship

| Party | Role | Memory Cue |
|-------|------|------------|
| Service Organization | Entity being examined | The **vendor** |
| Service Auditor | Examines the vendor's controls | The vendor's **CPA** |
| User Auditor | Audits the client's financial statements | **You** |
| User Entity | The client who outsourced the process | The **client** |

## Complementary User Entity Controls (CUECs)

- Controls the SOC 1 report assumes the **user entity** (not the service organization) has implemented
- Example: payroll processor assumes user entity reviews/approves payroll registers before submission
- **The SOC 1 report gives ZERO assurance over CUECs**
- Testing CUECs is **always** the user auditor's responsibility — never the service auditor's

## User Auditor Reliance Checklist

1. Evaluate the service auditor's professional competence and independence
2. Read the report and evaluate its **scope** (does it cover relevant controls?)
3. Check the **time period** — does it align with the audit period?
4. If there's a gap, consider a **bridge letter (gap letter)**
5. Identify and test **CUECs** at the user entity
6. Consider **subservice organizations** — inclusive vs. carve-out method (full detail in Episode 20)

## Exam Traps to Avoid

1. **"A clean SOC 1 report means no further procedures needed"** → WRONG. CUECs must still be tested
2. **"Type 1 gives the same evidence as Type 2"** → WRONG. Type 1 is design only; Type 2 adds operating effectiveness
3. **"SOC 1 covers security and availability"** → WRONG. That's SOC 2. SOC 1 = ICFR only
4. **"The report period never matters if it's a Type 2"** → WRONG. Always check period alignment; consider a bridge letter
5. **"CUECs are tested by the service auditor"** → WRONG. They're tested by the user auditor, at the user entity

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| SOC | Service Organization Control |
| SSAE | Statement on Standards for Attestation Engagements |
| AT-C | Attestation Standards — Clarified (codification prefix) |
| ICFR | Internal Control over Financial Reporting |
| CUEC | Complementary User Entity Control |
| AICPA | American Institute of Certified Public Accountants |

## Homework: Gleim SU 5.1 MCQ Focus Areas

1. Type 1 vs. Type 2 report content — what each does and does not cover
2. Identifying CUECs in a system description and whose job it is to test them
3. The user auditor's reliance checklist — competence, scope, period, bridge letters
