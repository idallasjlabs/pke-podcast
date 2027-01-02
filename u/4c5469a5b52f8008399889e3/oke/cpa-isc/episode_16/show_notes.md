# Episode 16 Show Notes: Privacy Regulations — GDPR, CCPA, and Data Subject Rights

## Episode Summary

Professor Matilda Reyes closes out Series 4 by shifting from technical security controls to legal and regulatory privacy frameworks. We cover the EU General Data Protection Regulation (GDPR) — its extraterritorial scope, legal-basis requirement, and controller/processor roles — and the California Consumer Privacy Act (CCPA) as amended by the California Privacy Rights Act (CPRA), including its notice-and-opt-out model. We carefully distinguish GDPR's data subject rights (access, rectification, erasure, portability) from CCPA's analogous but legally distinct consumer rights, then walk through two full scenario-based MCQs.

**Gleim Study Unit:** 4.4 — Privacy Regulations
**Exam Section:** Information Systems and Controls (ISC)
**Coverage Type:** Practice breakdown (heavier scenario/MCQ emphasis, closing Series 4)

## Key Takeaways

1. **GDPR applies based on the location of the data subject**, not the company's headquarters — it has extraterritorial reach
2. **GDPR requires an affirmative legal basis before processing** — consent is only one of several legal bases (others include contract necessity, legal obligation, legitimate interests)
3. **CCPA/CPRA uses a notice-and-opt-out model**, not a legal-basis-first model — California businesses may process data by default but must disclose practices and honor opt-out requests
4. **GDPR's data subject rights and CCPA's consumer rights are similar but NOT identical** — different statutes, different conditions, different enforcement
5. **A data controller determines purposes/means of processing and bears primary compliance responsibility; a data processor acts only on the controller's documented instructions**

## Key Concepts Explained

### GDPR vs. CCPA/CPRA — Full Comparison
| | GDPR | CCPA / CPRA |
|---|---|---|
| **Jurisdiction** | European Union (extraterritorial — applies based on data subject location) | California (applies to qualifying businesses serving California residents) |
| **Governing Body** | EU + national Data Protection Authorities | California Privacy Protection Agency (created by CPRA) + CA Attorney General |
| **Processing Model** | Legal-basis-first (must have lawful basis before processing; consent is one of several bases) | Notice-and-opt-out (processing allowed by default; consumers may opt out of sale/sharing) |
| **Key Terminology** | "Data subject" | "Consumer" |
| **Core Rights** | Right of access, rectification, erasure ("right to be forgotten"), portability | Right to know/access, delete, correct (CPRA), opt out of sale/sharing, limit use of sensitive personal information, non-discrimination |
| **Roles** | Controller (determines purposes/means) vs. Processor (acts on controller's instructions) | Business vs. Service Provider (conceptually similar, distinct terminology) |
| **Applicability Trigger** | Processing personal data of individuals in the EU | For-profit entity meeting CA revenue/data-volume thresholds and collecting CA residents' personal information |

### Data Subject Rights (GDPR)
- **Right of Access** — confirm data is being processed and obtain a copy
- **Right to Rectification** — correct inaccurate personal data
- **Right to Erasure** ("right to be forgotten") — request deletion under certain conditions
- **Right to Data Portability** — receive data in a structured, machine-readable format; transmit to another controller

### Controller vs. Processor
| | Data Controller | Data Processor |
|---|---|---|
| **Determines** | Purposes and means of processing | Nothing independently — acts on controller's instructions |
| **Compliance responsibility** | Primary — responds to data subject rights requests, ensures lawful processing | Supporting — implements security measures, assists controller's compliance |
| **Example** | Employer collecting employee data | Third-party payroll vendor processing that data per employer's instructions |

## Exam Tips

- Watch the vocabulary: **"data subject"** signals GDPR; **"consumer"** signals CCPA
- GDPR applies based on **where the individual is located**, not where the company is headquartered
- CCPA is **notice-and-opt-out**, not consent-first — don't apply GDPR's legal-basis framework to a CCPA scenario
- Never describe GDPR's "right to erasure" and CCPA's "right to delete" as the identical legal right — they're analogous, not interchangeable
- A vendor acting outside a controller's documented instructions can be treated as a controller for that activity — the "processor" label is not automatic protection

## MCQ Practice Themes (Gleim SU 4.4)

1. GDPR vs. CCPA applicability determination based on jurisdictional facts
2. Data subject rights (GDPR) vs. consumer rights (CCPA) — correct attribution, not conflation
3. Data controller vs. data processor classification
4. CPRA-specific additions (sensitive personal information, right to correct, California Privacy Protection Agency)

## References

- [GDPR.eu — General Data Protection Regulation Overview](https://gdpr.eu/tag/gdpr/)
- [GDPR.eu — Data Subject Rights](https://gdpr.eu/tag/gdpr/)
- [California Attorney General — California Consumer Privacy Act (CCPA)](https://oag.ca.gov/privacy/ccpa)
- [California Privacy Protection Agency — CPRA Regulations](https://cppa.ca.gov/regulations/)
- [AICPA CPA Exam Blueprints — ISC Discipline](https://www.aicpa-cima.com/resources/download/cpa-exam-blueprints-isc-discipline)

## Next Episode

**Episode 17:** SOC 1 Engagements: ICFR-Relevant Controls — Opening Series 5 (Attestation Engagements) with the purpose of System and Organization Controls (SOC) 1 reports, Type 1 vs. Type 2 distinctions, and complementary user entity controls (Gleim SU 5.1)
