# Episode 22 Show Notes: Data Analytics and Continuous Auditing/Monitoring

## Episode Summary

In this episode, Professor Matilda Reyes tackles one of the most commonly mistested distinctions on the ISC (Information Systems and Controls) section: continuous auditing versus continuous monitoring. Building on Episode 21's data governance foundation, we cover who performs each activity and why, walk through data analytics techniques used in fraud risk assessment (outlier detection, Benford's Law, duplicate payment testing, journal entry testing, trend analysis), distinguish key risk indicators (KRIs) from key performance indicators (KPIs), and examine the real limitations of relying on automated analytics without professional judgment. We close with a full CPA (Certified Public Accountant) exam-style MCQ (multiple choice question) walkthrough testing the auditor-vs-management distinction.

**Gleim Study Unit:** 6.2 — Data Analytics and Continuous Auditing/Monitoring
**Exam Section:** Information Systems and Controls (ISC)
**Coverage Type:** Gap-fill (builds on Episode 21's data governance and data quality foundation)

## Key Takeaways

1. **Continuous auditing is performed by the auditor** (internal or external) — an audit methodology using technology to perform audit procedures continuously, for independent assurance
2. **Continuous monitoring is performed by management** — an operational activity under COSO's (Committee of Sponsoring Organizations) monitoring component, for operational risk management
3. **The exam tests WHO and WHY** — same technology can support either activity; the party performing it and the purpose determine the correct answer
4. **Data analytics techniques for fraud risk assessment** include outlier/anomaly detection, Benford's Law analysis, duplicate payment testing, journal entry testing, and trend/ratio analysis
5. **KRIs (key risk indicators) are forward-looking/leading**; **KPIs (key performance indicators) are lagging/performance-based** — both feed continuous monitoring dashboards
6. **Automated analytics flag anomalies but cannot determine intent or root cause** — professional judgment and skepticism remain essential
7. **Good, governed data (Episode 21) is the precondition** for any analytics program to produce trustworthy results

## Key Concepts Explained

### Continuous Auditing vs. Continuous Monitoring

| | Continuous Auditing | Continuous Monitoring |
|---|---|---|
| **Who performs it** | The auditor (internal or external) | Management |
| **Purpose** | Independent assurance — testing controls/transactions objectively | Operational risk management — management overseeing its own controls |
| **Timing** | Continuous/near-continuous audit procedures replacing periodic (e.g., annual) testing | Ongoing, real-time or near-real-time monitoring as part of daily operations |
| **Framework tie-in** | Audit methodology; may test whether management's monitoring is itself effective | COSO's monitoring component (Internal Control–Integrated Framework) |
| **Analogy** | The independent fire marshal testing the smoke detectors | Management's smoke detector in every room |

### Data Analytics Techniques for Fraud Risk Assessment

- **Outlier/anomaly detection** — statistical analysis flagging transactions that deviate from expected patterns (e.g., an abnormally large vendor payment)
- **Benford's Law analysis** — a statistical principle describing the expected frequency distribution of leading digits in naturally occurring numerical datasets; deviations from the expected distribution can indicate fabricated or manipulated numbers
- **Duplicate payment testing** — identifying transactions with matching (or near-matching, via fuzzy logic) vendor, amount, invoice number, or date combinations
- **Journal entry testing** — flagging entries posted by unusual users, at unusual times, to unusual accounts, or with round-dollar amounts (ties to AU-C Section 240, the auditor's consideration of fraud, from AUD)
- **Trend/ratio analysis** — comparing current-period data to historical trends or expected ratios to flag unexplained variances

### KRIs vs. KPIs

- **Key Risk Indicator (KRI)** — forward-looking, leading metric signaling increasing risk exposure before a problem materializes (e.g., rising system downtime, increasing failed login attempts)
- **Key Performance Indicator (KPI)** — lagging metric measuring how well a process or control is performing against a target (e.g., percentage of reconciliations completed on time)
- Both feed continuous monitoring dashboards, giving management and those charged with governance near-real-time visibility into risk and performance trends

### Limitations of Automated Analytics

- Analytics can flag anomalies but cannot determine intent or root cause — a flag is a lead, not a conclusion
- False positives and false negatives are common; over-tuned or under-tuned thresholds distort results
- Alert fatigue — excessive false positives desensitize reviewers, causing genuine risks to be dismissed
- Professional judgment and skepticism remain necessary to investigate, corroborate, and conclude
- Over-reliance on automation can miss well-disguised fraud, especially collusion or management override of controls

## Exam Tips

- **"Management" or "as part of ongoing operations" = continuous monitoring.** **"The auditor" or "independent assurance" = continuous auditing.** Identify the actor before anything else.
- Don't be fooled by identical-looking technology (dashboards, automated alerts) — the correct answer depends on who is running it and why
- Benford's Law is about detecting fabricated numbers, not just unusual-but-real transactions — don't confuse it with outlier detection
- Journal entry testing traits to remember: unusual user, unusual time, unusual account, round-dollar amounts
- KRI = forward-looking/leading; KPI = backward-looking/lagging performance vs. target

## MCQ Practice Themes (Gleim SU 6.2)

1. Continuous auditing vs. continuous monitoring — who performs it and why
2. Matching a fraud scenario to the correct data analytics technique
3. Classifying a metric as a KRI or a KPI
4. Limitations of automated analytics and the continued need for professional judgment

## References

- [AICPA Guide to Audit Data Analytics](https://www.aicpa.org/resources/download/guide-to-audit-data-analytics)
- [COSO Internal Control–Integrated Framework (Monitoring Component)](https://www.coso.org/guidance-on-ic)
- [ISACA — Continuous Auditing and Continuous Monitoring Guidance](https://www.isaca.org/resources/continuous-auditing)
- [IIA Global Technology Audit Guide on Continuous Auditing](https://www.theiia.org/en/content/guidance/recommended/supplemental/gtag/gtag-continuous-auditing/)
- [AICPA CPA Exam Blueprints — ISC Section](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)

## Next Episode

**Episode 23:** Emerging Technology: AI, Blockchain, and RPA in Business Processes — how artificial intelligence, blockchain, and robotic process automation show up in business processes and the controls around them (Gleim SU 6.3)
