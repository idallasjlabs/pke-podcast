# Episode 18 Cheat Sheet: SOC 2 Engagements — Trust Services Criteria

## The Five Trust Services Criteria — Know Cold

| # | Criterion | Focus | Mandatory? | Memory Cue |
|---|-----------|-------|------------|------------|
| 1 | Security | Protection against unauthorized access | **Yes — always** | The "common criteria" |
| 2 | Availability | System operational/usable as agreed | Optional | Uptime |
| 3 | Processing Integrity | Complete, valid, accurate, timely, authorized | Optional | "CVATA" |
| 4 | Confidentiality | Protects designated confidential info | Optional | Trade secrets, biz data |
| 5 | Privacy | Personal info per privacy commitments | Optional | GDPR/CCPA territory |

> **Memory trick — "SAP-CP":** **S**ecurity (mandatory) - **A**vailability - **P**rocessing Integrity - **C**onfidentiality - **P**rivacy. Security always shows up; the rest are a-la-carte.

## SOC 1 vs. SOC 2 — Full Comparison

| | SOC 1 | SOC 2 |
|---|-------|-------|
| Governing standard | AT-C 320 (SSAE 18) | AT-C 105 / AT-C 205 + Trust Services Criteria |
| Subject matter | Internal Control over Financial Reporting (ICFR) | Trust Services Criteria (security + optional others) |
| Mandatory element | N/A | Security |
| Audience | User auditors, user entities | Management, customers, risk/security/procurement teams |
| Trigger words | Transaction processing, general ledger, financial statement assertions | Data security, uptime, confidential/personal data |
| Type 1 | Design, point in time | Design, point in time |
| Type 2 | Design + operating effectiveness, period of time | Design + operating effectiveness, period of time |
| Distribution | Restricted-use | Restricted-use |

## SOC 2 Type 1 vs. Type 2

| | Type 1 | Type 2 |
|---|--------|--------|
| Addresses | Fair presentation + suitable design | Fair presentation + suitable design + **operating effectiveness** |
| Timeframe | Point in time | Period of time (typically 6+ months) |

## Restricted-Use Audience for SOC 2

- Management of the service organization
- **Existing** user entities (current customers)
- Other **specified parties** with sufficient knowledge of the system and criteria
- **NOT** the general public (that's SOC 3 — next episode)

## Exam Traps to Avoid

1. **"SOC 2 covers financial reporting"** → WRONG. That's SOC 1. SOC 2 = Trust Services Criteria
2. **"A SOC 2 scope can exclude security"** → WRONG. Security is always included
3. **"Confidentiality and privacy are the same thing"** → WRONG. Confidentiality = any designated confidential info; privacy = personal information specifically
4. **"SOC 2 reports can be posted publicly"** → WRONG. Restricted-use only (unless it's SOC 3)
5. **"A company can only have SOC 1 or SOC 2, never both"** → WRONG. A service organization can commission both if it needs to address different stakeholder needs

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| SOC | Service Organization Control |
| TSC | Trust Services Criteria |
| AT-C | Attestation Standards — Clarified |
| ICFR | Internal Control over Financial Reporting |
| SaaS | Software as a Service |
| AICPA | American Institute of Certified Public Accountants |

## Homework: Gleim SU 5.2 MCQ Focus Areas

1. List and apply the five Trust Services Criteria to a given scenario
2. Discriminate SOC 1 vs. SOC 2 based on subject matter, not the vendor's industry
3. Restricted-use distribution rules — who qualifies as a specified party
