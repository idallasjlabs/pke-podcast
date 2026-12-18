# Episode 18 Show Notes: SOC 2 Engagements — Trust Services Criteria

## Episode Summary

In this episode, Professor Matilda Reyes builds on the SOC 1 foundation from Episode 17 to introduce SOC 2 engagements, which are built around the five Trust Services Criteria (TSC) rather than internal control over financial reporting (ICFR). We cover the mandatory security baseline, the optional remaining four criteria, the SOC 2 Type 1 vs. Type 2 distinction, the restricted-use nature of SOC 2 reports, and how to discriminate SOC 1 from SOC 2 scenarios on the exam — including a full MCQ walkthrough.

**Gleim Study Unit:** 5.2 — SOC 2 Engagements
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **The five Trust Services Criteria:** security, availability, processing integrity, confidentiality, and privacy
2. **Security is mandatory in every SOC 2 report** — the other four criteria are selected based on relevance to the service organization's operations
3. **SOC 2 Type 1 = design only, point in time; SOC 2 Type 2 = design + operating effectiveness, over a period** — same logic as SOC 1, different subject matter
4. **SOC 2 reports are restricted-use** — intended for management, existing user entities, and other specified parties with sufficient knowledge of the system (not the general public)
5. **SOC 1 vs. SOC 2 is a matter of subject matter, not industry** — SOC 1 = ICFR-relevant controls; SOC 2 = Trust Services Criteria; a single service organization can need both

## Key Concepts Explained

### The Five Trust Services Criteria
| Criterion | Focus | Mandatory? |
|-----------|-------|------------|
| **Security** | Protection against unauthorized access (the "common criteria") | Yes — always included |
| **Availability** | System operational and usable as committed/agreed | Optional — selected as relevant |
| **Processing Integrity** | Processing is complete, valid, accurate, timely, authorized | Optional — selected as relevant |
| **Confidentiality** | Protection of information designated as confidential | Optional — selected as relevant |
| **Privacy** | Personal information handled per privacy commitments | Optional — selected as relevant |

### SOC 2 Type 1 vs. Type 2
| | Type 1 | Type 2 |
|---|--------|--------|
| **Addresses** | Fair presentation of system description + suitability of design | Fair presentation + suitability of design + operating effectiveness |
| **Timeframe** | Point in time | Period of time (typically 6+ months) |

### SOC 1 vs. SOC 2 — Scope Discrimination
| | SOC 1 | SOC 2 |
|---|-------|-------|
| **Governing framework** | AT-C 320 (SSAE 18) | AT-C 105 / AT-C 205, applying the Trust Services Criteria |
| **Subject matter** | Internal control over financial reporting (ICFR) | Trust Services Criteria (security + optional others) |
| **Primary audience** | User auditors of financial statements | Management, customers, risk/security/procurement teams |
| **Example trigger** | Transaction processing, general ledger impact | Data security, uptime, confidential/personal data handling |

## Exam Tips

- **If security is missing from a proposed SOC 2 scope, the answer is wrong** — it's always included
- **Confidentiality ≠ Privacy** — confidentiality covers any designated-confidential information; privacy is specifically about personal information
- Watch for scenarios where processing described is about the *system generally* (SOC 2 processing integrity) versus specifically tied to *financial statement assertions* (SOC 1)
- SOC 2 reports go to **specified parties** with sufficient system knowledge — not the general public (that's SOC 3, next episode)

## MCQ Practice Themes (Gleim SU 5.2)

1. Identifying which Trust Services Criteria apply to a given scenario
2. Discriminating SOC 1 vs. SOC 2 based on subject matter, not industry
3. Restricted-use distribution rules — who qualifies as a specified party

## References

- [AICPA — SOC 2 Report Overview](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2)
- [AICPA Trust Services Criteria (2017, as revised)](https://www.aicpa-cima.com/resources/download/trust-services-criteria)
- [AT-C Section 105: Concepts Common to All Attestation Engagements](https://www.aicpa-cima.com/resources/download/at-c-105-concepts-common-to-all-attestation-engagements)
- [AT-C Section 205: Examination Engagements](https://www.aicpa-cima.com/resources/download/at-c-205-examination-engagements)
- [AICPA CPA Exam Blueprints — ISC](https://www.aicpa-cima.com/resources/download/isc-cpa-exam-blueprint)

## Next Episode

**Episode 19:** SOC 3 Reports and Other Attestation Engagements — General-use SOC 3, SOC for Cybersecurity, and SOC for Supply Chain (Gleim SU 5.3)
