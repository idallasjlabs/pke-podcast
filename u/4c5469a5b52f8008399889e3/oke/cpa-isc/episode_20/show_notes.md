# Episode 20 Show Notes: SOC Engagement Planning and Reporting

## Episode Summary

In this series finale, Professor Matilda Reyes moves from the reader's perspective (what SOC reports contain) to the practitioner's perspective (how they're planned and reported). We cover scoping the system description, subservice organizations and the carve-out vs. inclusive method, the components of management's written assertion, and the three SOC opinion types — unqualified, qualified, and adverse — including a capstone MCQ that integrates concepts from across the entire Series 5 arc.

**Gleim Study Unit:** 5.4 — SOC Engagement Planning and Reporting
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **Scoping the system description** is the practitioner's foundational planning decision — it determines the boundaries of what a report reader can rely on
2. **Subservice organizations** (third parties the service organization itself relies on) are handled via the **carve-out method** (excluded from testing; control objectives listed for separate assurance) or the **inclusive method** (tested and included directly in the report)
3. **Management's written assertion** — that the system description is fairly presented, controls are suitably designed, and (Type 2) operated effectively — is the subject of the practitioner's opinion
4. **Three opinion types:** unqualified (no material exceptions), qualified (isolated, non-pervasive material exceptions), adverse (pervasive or highly significant exceptions)
5. **Series 5 recap:** SOC 1 (ICFR, AT-C 320) → SOC 2 (Trust Services Criteria, AT-C 105/205) → SOC 3 and extended family (general-use) → planning/reporting mechanics that tie it all together

## Key Concepts Explained

### Carve-Out vs. Inclusive Method for Subservice Organizations
| | Carve-Out Method | Inclusive Method |
|---|-------------------|---------------------|
| **Subservice org controls** | Excluded from description and testing | Included in description and tested |
| **What the description shows** | Control objectives expected of the subservice organization (like a CUEC owed by a third party) | Detailed tests performed and results at the subservice organization |
| **Reader's remaining work** | Must separately obtain assurance (e.g., request the subservice organization's own SOC report) | Already addressed within this report |

### SOC Opinion Types
| Opinion | Condition | Effect |
|---------|-----------|--------|
| **Unqualified (Unmodified)** | No material exceptions | Clean opinion — fully relied upon |
| **Qualified** | Material exception(s), but isolated/non-pervasive | Modified opinion describing the specific exception; rest of report still usable |
| **Adverse** | Pervasive or highly significant exceptions | Controls/description not fairly presented or not operating effectively as a whole |

### Management's Written Assertion — Required Components
- System description is fairly presented
- Controls were suitably designed to achieve their objectives
- (Type 2 only) Controls operated effectively throughout the period

## Exam Tips

- **Carve-out signal:** description lists control objectives for a third party WITHOUT describing tests performed there
- **Inclusive signal:** description includes detailed tests performed and results at the subservice organization
- **Isolated exception in one control area → qualified opinion.** Pervasive exceptions across most/all control objectives → adverse opinion
- The practitioner's opinion is always formed **in reference to management's written assertion** — not an independent, free-floating conclusion

## MCQ Practice Themes (Gleim SU 5.4)

1. Practitioner planning responsibilities — scoping the system description
2. Carve-out vs. inclusive method for subservice organizations
3. Components of management's written assertion
4. Determining opinion type (unqualified, qualified, adverse) from a fact pattern

## References

- [AICPA SOC 1 Guide: Reporting on Controls at a Service Organization](https://www.aicpa-cima.com/resources/download/soc-1-guide)
- [AT-C Section 320: Reporting on an Examination of Controls at a Service Organization](https://www.aicpa-cima.com/resources/download/at-c-320-reporting-on-an-examination-of-controls-at-a-service-organization)
- [AT-C Section 205: Examination Engagements](https://www.aicpa-cima.com/resources/download/at-c-205-examination-engagements)
- [AICPA — Subservice Organizations Guidance](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-1)
- [AICPA CPA Exam Blueprints — ISC](https://www.aicpa-cima.com/resources/download/isc-cpa-exam-blueprint)

## Next Episode

**Episode 21:** Data Governance Frameworks and Data Quality — Opens Series 6, shifting from third-party assurance engagements to internal data governance roles, frameworks, data quality dimensions, and data lineage/retention policy (Gleim SU 6.1)
