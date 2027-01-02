# Episode 20 Cheat Sheet: SOC Engagement Planning and Reporting

## Series 5 Master Recap — SOC 1 vs. SOC 2 vs. SOC 3

| | SOC 1 | SOC 2 | SOC 3 |
|---|-------|-------|-------|
| Subject matter | ICFR-relevant controls | Trust Services Criteria | Trust Services Criteria (summarized) |
| Governing standard | AT-C 320 | AT-C 105 + 205 | AT-C 105 + 205 |
| Distribution | Restricted-use | Restricted-use | General-use |
| Mandatory element | N/A | Security | Security |

## Trust Services Criteria Recap

| Criterion | Mandatory? |
|-----------|------------|
| Security | Yes — always |
| Availability | Optional |
| Processing Integrity | Optional |
| Confidentiality | Optional |
| Privacy | Optional |

## Subservice Organizations — Carve-Out vs. Inclusive

| | Carve-Out | Inclusive |
|---|-----------|-----------|
| Subservice org controls tested? | **No** | **Yes** |
| What's in the description | Control objectives expected of subservice org | Detailed tests + results at subservice org |
| Reader's follow-up action | Get separate assurance (e.g., subservice org's own SOC report) | None — already covered |

> **Memory trick:** **Carve-out = "carved away," you go get it elsewhere. Inclusive = "included," it's already in here.**

## Management's Written Assertion — Required Elements

1. System description is fairly presented
2. Controls suitably designed to achieve objectives
3. (Type 2 only) Controls operated effectively throughout the period

> The practitioner's opinion is formed **in reference to** this assertion — not independently.

## SOC Opinion Types

| Opinion | Trigger | Reader Impact |
|---------|---------|----------------|
| **Unqualified (Unmodified)** | No material exceptions | Full reliance |
| **Qualified** | Material, but isolated/non-pervasive exception(s) | Reliance on report minus the specific exception |
| **Adverse** | Pervasive or highly significant exceptions | Cannot rely on the report as a whole |

> **Memory trick:** "**One bad apple → qualified. Rotten barrel → adverse.**"

## Exam Traps to Avoid

1. **"Carve-out method automatically means an adverse opinion"** → WRONG. Carve-out is a normal, valid reporting choice
2. **"Isolated exceptions in one control area = adverse opinion"** → WRONG. Isolated/non-pervasive = qualified; only pervasive exceptions = adverse
3. **"The practitioner's opinion exists independently of management's assertion"** → WRONG. It's formed in reference to management's assertion
4. **"Inclusive method means the reader needs no further assurance over the subservice org"** → Correct direction, but only if properly tested — verify the description shows actual test results, not just objectives
5. **"A missing detail in a scenario means the opinion can't be formed"** → WRONG. Evaluate based on facts given, don't over-infer from omissions

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| SOC | Service Organization Control |
| ICFR | Internal Control over Financial Reporting |
| TSC | Trust Services Criteria |
| CUEC | Complementary User Entity Control |
| AT-C | Attestation Standards — Clarified |
| AICPA | American Institute of Certified Public Accountants |

## Homework: Gleim SU 5.4 MCQ Focus Areas

1. Practitioner planning responsibilities — scoping the system description
2. Carve-out vs. inclusive method for subservice organizations
3. Components of management's written assertion
4. Determining opinion type (unqualified, qualified, adverse) from a fact pattern

## Series 5 Complete — What's Next

Series 6 begins with **Episode 21: Data Governance Frameworks and Data Quality** (Gleim SU 6.1) — shifting from third-party assurance engagements to internal data governance.
