# Episode 22 Cheat Sheet: Data Analytics and Continuous Auditing/Monitoring

## The #1 Exam Trap — Continuous Auditing vs. Continuous Monitoring

| | Continuous Auditing | Continuous Monitoring |
|---|---|---|
| **Performed by** | **Auditor** (internal or external) | **Management** |
| **Purpose** | Independent assurance | Operational risk management |
| **Nature** | Audit methodology — continuous tests of controls/substantive testing | Operational activity — COSO monitoring component |
| **Replaces** | Periodic/annual audit procedures | N/A — ongoing management responsibility |
| **Analogy** | Fire marshal testing the smoke detectors | Management's smoke detector in every room |

> **Memory trick:** "Continuous Auditing = Auditor. Continuous Monitoring = Management." Both start with the same letter as their actor — **A**uditing/**A**uditor, **M**onitoring/**M**anagement.

## KRI vs. KPI

| | Key Risk Indicator (KRI) | Key Performance Indicator (KPI) |
|---|---|---|
| **Orientation** | Forward-looking / **leading** | Backward-looking / **lagging** |
| **Signals** | Increasing risk exposure BEFORE a problem happens | How well a process/control performed vs. a target |
| **Example** | Rising system downtime, increasing failed login attempts | % of reconciliations completed on time |
| **Feeds** | Continuous monitoring dashboards | Continuous monitoring dashboards |

> **Memory trick:** KRI = "Ahead of the storm" (Risk = future). KPI = "Report card" (Performance = past result vs. target).

## Data Analytics Techniques for Fraud Risk Assessment

| Technique | What It Catches | Key Detail |
|-----------|-----------------|------------|
| **Outlier/anomaly detection** | Transactions deviating from expected patterns | Statistical analysis of "real but unusual" data |
| **Benford's Law analysis** | Fabricated/manipulated numbers | Expected leading-digit distribution; deviations = red flag |
| **Duplicate payment testing** | Duplicate/near-duplicate disbursements | Uses fuzzy matching, not just exact matching |
| **Journal entry testing** | Unusual entries (ties to AU-C 240) | Unusual user, unusual time, unusual account, round amounts |
| **Trend/ratio analysis** | Unexplained variances | Compares current period to historical trend/expected ratio |

> **Mnemonic — "OBDJT":** **O**utlier detection, **B**enford's Law, **D**uplicate testing, **J**ournal entry testing, **T**rend analysis.

## Limitations of Automated Analytics — Exam Must-Knows

- A flag is a **lead, not a conclusion** — analytics cannot determine intent or root cause
- **False positives** → alert fatigue → reviewers dismiss real risks
- **False negatives** → well-disguised fraud (collusion, management override) slips through
- **Professional judgment and skepticism** are still required to investigate, corroborate, and conclude
- Analytics **supplement**, never **replace**, professional judgment

## Exam Traps to Avoid

1. **"Management runs continuous auditing"** → WRONG. Continuous auditing is performed by the auditor.
2. **"The auditor performs continuous monitoring"** → WRONG. Continuous monitoring is performed by management.
3. **"Analytics alone prove fraud occurred"** → WRONG. Analytics flag anomalies; judgment determines intent/root cause.
4. **"Benford's Law finds unusual-but-real transactions"** → WRONG. That's outlier detection. Benford's Law finds fabricated/manipulated numbers.
5. **"A KRI measures past performance against a target"** → WRONG. That's a KPI. A KRI is forward-looking/leading.
6. **"More automation = less need for professional skepticism"** → WRONG. Automation increases the need for judgment to interpret flagged items correctly.
7. **"Continuous monitoring provides independent assurance"** → WRONG. Independent assurance is the auditor's continuous auditing purpose; continuous monitoring is management's own operational activity.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| CPA | Certified Public Accountant |
| ISC | Information Systems and Controls |
| COSO | Committee of Sponsoring Organizations |
| KRI | Key Risk Indicator |
| KPI | Key Performance Indicator |
| MCQ | Multiple Choice Question |
| AU-C | Clarified Statements on Auditing Standards |
| AUD | Auditing and Attestation |
| AICPA | American Institute of Certified Public Accountants |
| ISACA | Information Systems Audit and Control Association |
| IIA | Institute of Internal Auditors |

## Homework: Gleim SU 6.2 MCQ Focus Areas

1. Continuous auditing vs. continuous monitoring — identify WHO performs it and WHY
2. Match a fraud scenario to the correct data analytics technique (outlier detection, Benford's Law, duplicate testing, journal entry testing, trend analysis)
3. Classify a given metric as a KRI (leading) or a KPI (lagging)
4. Explain why professional judgment remains necessary despite automated analytics
