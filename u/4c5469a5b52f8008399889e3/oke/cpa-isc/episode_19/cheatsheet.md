# Episode 19 Cheat Sheet: SOC 3 Reports and Other Attestation Engagements

## SOC 1 vs. SOC 2 vs. SOC 3 — Full Comparison

| | SOC 1 | SOC 2 | SOC 3 |
|---|-------|-------|-------|
| Subject matter | ICFR-relevant controls | Trust Services Criteria (system-specific) | Trust Services Criteria (system-specific) |
| Underlying rigor | Full examination | Full examination | **Same as SOC 2** — no reduction |
| Content disclosed | Detailed description + tests + results | Detailed description + tests + results | Short-form summary only |
| Distribution | Restricted-use | Restricted-use | **General-use** |
| Typical audience | User auditors, user entities | Management, customers, risk/security teams | General public |
| Governing standard | AT-C 320 | AT-C 105 + 205 (+ TSC) | AT-C 105 + 205 (+ TSC) |

> **Memory trick:** SOC **3** = **3**rd cousin you can introduce to anyone. General-use, public-facing, same underlying work as SOC 2.

## Trust Services Criteria Table (Carried Forward from Episode 18)

| Criterion | Mandatory in SOC 2/3? |
|-----------|------------------------|
| Security | Yes — always |
| Availability | Optional |
| Processing Integrity | Optional |
| Confidentiality | Optional |
| Privacy | Optional |

## Beyond SOC 1/2/3 — The Extended Family

| Engagement | Scope | Distribution | Suitable Criteria |
|-----------|-------|---------------|---------------------|
| **SOC for Cybersecurity** | Entity-WIDE cybersecurity risk management program | General-use | AICPA cybersecurity risk management framework |
| **SOC for Supply Chain** | Production, manufacturing, distribution system | General-use (to supply chain partners) | Supply-chain-specific criteria |

> **Memory trick:** SOC 2 = one system. SOC for Cybersecurity = the whole company's cyber program. SOC for Supply Chain = leaves IT entirely — it's about making and moving physical products.

## Governing AT-C Sections — Know Which Applies Where

| AT-C Section | Title | Applies To |
|--------------|-------|------------|
| AT-C 105 | Concepts Common to All Attestation Engagements | ALL attestation engagements (foundational) |
| AT-C 205 | Examination Engagements | SOC 2, SOC 3, SOC for Cybersecurity, SOC for Supply Chain |
| AT-C 320 | Reporting on Controls at a Service Organization Relevant to ICFR | **SOC 1 ONLY** |

> **Memory trick:** "**3-2-0, SOC 1 alone.**" AT-C 320 is the only SOC-specific standard — everything else uses the general 105/205 framework.

## Exam Traps to Avoid

1. **"SOC 3 is a lesser/reduced examination than SOC 2"** → WRONG. Same rigor, less disclosed detail
2. **"SOC for Cybersecurity is the same as SOC 2's security criterion"** → WRONG. SOC 2 = one system; SOC for Cybersecurity = the entire entity's program
3. **"SOC for Supply Chain is an IT-focused engagement"** → WRONG. It's about physical production/distribution/manufacturing
4. **"AT-C 320 governs SOC 2 and SOC 3"** → WRONG. AT-C 320 is SOC 1 only
5. **"All SOC reports are restricted-use"** → WRONG. SOC 3, SOC for Cybersecurity, and SOC for Supply Chain are general-use

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| SOC | Service Organization Control |
| TSC | Trust Services Criteria |
| AT-C | Attestation Standards — Clarified |
| ICFR | Internal Control over Financial Reporting |
| AICPA | American Institute of Certified Public Accountants |

## Homework: Gleim SU 5.3 MCQ Focus Areas

1. SOC 3 vs. SOC 2 — content/distribution differences, not rigor
2. SOC for Cybersecurity's entity-wide scope vs. SOC 2's system-specific scope
3. Recognizing SOC for Supply Chain scenarios (production/manufacturing/distribution, not IT)
4. Mapping each SOC report type to its correct governing AT-C section
