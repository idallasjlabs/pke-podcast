# Episode 21 Show Notes: Data Governance Frameworks and Data Quality

## Episode Summary

In this episode, Professor Matilda Reyes opens Series 6 — the final series of the CPA ISC (Information Systems and Controls) podcast — with data governance frameworks and data quality. We cover the purpose of a data governance framework, the three key data governance roles (Data Owner, Data Steward, Data Custodian), the four dimensions of data quality (accuracy, completeness, consistency, timeliness), data lineage's role in supporting audit trails and IT General Controls (ITGC) testing, and data retention and disposal policy requirements. The episode closes with two full CPA exam-style Multiple Choice Question (MCQ) walkthroughs.

**Gleim Study Unit:** 6.1 — Data Governance Frameworks and Data Quality
**Exam Section:** Information Systems and Controls (ISC) — CPA Evolution Discipline section
**Series:** Series 6 of 6 — Data Governance, Emerging Technology, and Comprehensive Review (Episode 1 of 4)

## Key Takeaways

1. **A data governance framework** manages data as a strategic asset with clear accountability, quality standards, and lifecycle management — supporting reliable financial reporting and IT General Controls (ITGCs)
2. **Three key roles:** Data Owner (accountable for the domain), Data Steward (defines and monitors quality rules day-to-day), Data Custodian (technically protects and stores the data)
3. **Four data quality dimensions:** accuracy, completeness, consistency, timeliness — each maps to a specific type of failure and often to a financial statement assertion
4. **Data lineage** traces data from origin through every transformation to its final reported use, directly supporting audit trails and ITGC testing
5. **Retention and disposal are two different requirements** — retention governs how long data must be kept (regulatory/tax/legal drivers); disposal requires secure, irreversible destruction once the retention period ends

## Key Concepts Explained

### Data Governance Framework
The policies, roles, standards, and processes an organization uses to ensure data is managed as a strategic asset — with clear accountability, defined quality standards, and lifecycle management from creation to disposal. Supports reliable financial reporting and IT General Controls (ITGCs).

### The Three Data Governance Roles
| Role | Accountability Level | Primary Function | Analogy |
|------|----------------------|-------------------|---------|
| **Data Owner** | Accountable | Business-side; makes classification, access, and quality-standard decisions for a data domain | Property owner |
| **Data Steward** | Responsible (quality execution) | Subject matter expert; defines and monitors day-to-day data quality rules and definitions | Property manager |
| **Data Custodian** | Responsible (technical execution) | IT-side; safe storage, transport, and technical protection of data | Security guard / maintenance engineer |

### Data Quality Dimensions
| Dimension | Definition | Example Failure |
|-----------|------------|------------------|
| **Accuracy** | Data correctly reflects reality | Invoice shows $10,000 but actual billed amount was $9,500 |
| **Completeness** | No required data is missing | 500 shipments but only 480 matching revenue transactions recorded |
| **Consistency** | Data agrees across systems/sources | CRM shows $50,000 owed; general ledger subledger shows $48,000 |
| **Timeliness** | Data is current and available when needed | Month-end close data isn't available until three days after the deadline |

### Data Lineage
The ability to trace data from its point of origin, through every transformation, to its final reported use. Supports audit trails by letting an auditor verify where a reported number came from and how it changed — critical for substantiating financial statement assertions (e.g., existence, completeness) and for testing IT General Controls (ITGCs), particularly change management controls. A break in lineage means testing controls over a "black box."

### Data Retention and Disposal Policy
- **Retention:** How long data must be kept, driven by regulatory, tax, and legal requirements (e.g., IRS recordkeeping rules, industry-specific mandates)
- **Disposal:** Secure, irreversible destruction once the retention period ends — cryptographic erasure (destroying encryption keys) or physical destruction of media (e.g., shredding drives)
- **Exam trap:** Simple deletion (e.g., emptying a trash folder) is NOT secure disposal — data may still be recoverable

## Exam Tips

- **"Accountable for the domain" = Data Owner** — signal phrase, every time
- **"Defines quality rules/validation standards" = Data Steward**
- **"Configures technical/database protections" = Data Custodian**
- Data quality dimension names often mirror financial statement assertion names (e.g., completeness dimension ↔ completeness assertion) — use that connection to reason through scenarios
- "Delete" ≠ "securely dispose" — the exam tests this distinction directly
- Data lineage gaps directly undermine ITGC change management testing — know why, not just that

## MCQ Practice Themes (Gleim SU 6.1)

1. Data governance role accountability — Owner vs. Steward vs. Custodian in a given scenario
2. Data quality dimension identification — accuracy, completeness, consistency, or timeliness failure
3. Data lineage and audit trail support — how lineage substantiates financial statement assertions
4. Retention vs. disposal requirements — regulatory drivers for duration, secure methods for destruction

## References

- [AICPA & CIMA — ISC Exam Blueprints](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)
- [NIST SP 800-88 Rev. 1: Guidelines for Media Sanitization](https://csrc.nist.gov/publications/detail/sp/800-88/rev-1/final)
- [ISACA — Data Governance and Data Quality Resources](https://www.isaca.org/resources)
- [DAMA International — DAMA-DMBOK Overview](https://www.dama.org/cpages/body-of-knowledge)
- [AICPA Trust Services Criteria — Data Classification and Handling](https://www.aicpa.org/interestareas/frc/assuranceadvisoryservices/trustdataintegritytaskforce.html)

## Next Episode

**Episode 22:** Data Analytics and Continuous Auditing/Monitoring — distinguishing continuous auditing from continuous monitoring, analytics techniques for fraud risk, and Key Risk Indicators (KRIs) and Key Performance Indicators (KPIs) (Gleim SU 6.2)
