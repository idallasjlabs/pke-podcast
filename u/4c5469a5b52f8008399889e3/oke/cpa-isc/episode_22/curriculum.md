---
topic: "CPA ISC — Information Systems and Controls"
episode: 22
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["Episode 21: Data Governance Frameworks and Data Quality (Gleim SU 6.1) — data governance roles, data quality dimensions, data lineage, retention/disposal policy"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "6.2"
coverage_type: gap_fill
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 22 Curriculum: Data Analytics and Continuous Auditing/Monitoring

## Episode Overview
**Title:** "CPA ISC Episode 22: Data Analytics and Continuous Auditing/Monitoring"
**Duration:** 20-25 minutes
**Series:** ISC Data Governance & Analytics (Series 6 of 6, Episode 2 of 4)
**Target Audience:** CPA (Certified Public Accountant) candidate studying the ISC (Information Systems and Controls) Discipline section with Gleim CPA Review, who has completed Episode 21 and understands data governance fundamentals
**Gleim Study Unit:** 6.2 — Data Analytics and Continuous Auditing/Monitoring
**Exam Section:** Information Systems and Controls (ISC) — a CPA Evolution Discipline section
**Coverage Type:** Gap-fill — this episode assumes the listener already grasps basic data governance and data quality concepts from Episode 21, and focuses on the nuance and exam traps specific to continuous auditing, continuous monitoring, and data analytics techniques

## Prerequisites
- Episode 21: Data Governance Frameworks and Data Quality (Gleim SU 6.1) — data governance roles (data owner, data steward, data custodian), the data quality dimensions (accuracy, completeness, consistency, timeliness, validity), data lineage, and retention/disposal policy
- General familiarity with internal control concepts from AUD (Auditing and Attestation) — particularly COSO's (Committee of Sponsoring Organizations) monitoring component
- Understanding that governed, high-quality data is a precondition for any analytics program to be trustworthy

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Distinguish continuous auditing from continuous monitoring, including who performs each activity

### Understand (Comprehension)
- **LO2:** Explain how data analytics techniques (e.g., outlier detection, Benford's Law, journal entry testing) support fraud risk assessment
- **LO3:** Identify the role of key risk indicators (KRIs) and key performance indicators (KPIs) in continuous monitoring

### Apply (Application)
- Apply the continuous auditing vs. continuous monitoring distinction to a described scenario and correctly identify which party (auditor or management) is performing the activity

### Analyze (Analysis)
- **LO4:** Explain the limitations of relying solely on automated analytics without professional judgment
- Analyze a fraud risk scenario and determine which data analytics technique would most likely flag the anomaly described

### Evaluate (Evaluation)
- Assess whether a described monitoring activity reflects a properly designed continuous monitoring program, or whether it creates a false sense of assurance due to over-reliance on automation without judgment

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "From Governed Data to Trustworthy Analytics"
- Brief callback to Episode 21: data governance and data quality are the foundation — but foundations alone don't catch fraud or flag risk
- Frame the tension: a company can have perfectly governed data and still miss a fraud scheme if nobody's watching it in real time
- Hook question: if annual audits only happen once a year, and fraud happens every day, what's closing that gap?
- Introduce the two terms candidates constantly confuse: continuous auditing and continuous monitoring — sound almost identical, tested very differently

### 2. Foundation (5-6 minutes)
**Continuous Auditing vs. Continuous Monitoring — The Core Distinction**
- Continuous auditing: performed BY THE AUDITOR (internal or external) — an audit methodology using technology to perform audit procedures (tests of controls, substantive testing) on a continuous or near-continuous basis instead of periodically
- Continuous monitoring: performed BY MANAGEMENT — an operational activity where management uses automated tools to monitor controls and transactions on an ongoing basis, as part of management's own internal control responsibilities under COSO's monitoring component
- The single most tested distinction: WHO performs it (auditor vs. management) and WHY (independent assurance vs. operational risk management)
- Both can use similar technology and similar techniques (data extraction, exception reporting, dashboards) — but the purpose and the party performing the activity differ
- Anchor analogy: continuous monitoring is management's smoke detector in every room; continuous auditing is the independent fire marshal periodically testing whether the smoke detectors actually work

### 3. Deep Dive (8-9 minutes)
**Data Analytics Techniques for Fraud Risk Assessment, and KRIs/KPIs in Monitoring**
- Outlier/anomaly detection: statistical analysis identifying transactions that deviate from expected patterns (e.g., a vendor payment far outside the normal range for that vendor)
- Benford's Law analysis: a statistical technique for detecting fabricated or manipulated numbers by comparing the expected frequency distribution of leading digits in naturally occurring datasets to the actual distribution in the data being tested
- Duplicate payment testing: identifying transactions with matching vendor, amount, invoice number, or date combinations that suggest duplicate or fraudulent disbursements
- Journal entry testing: flagging entries posted by unusual users, at unusual times (e.g., weekends, after hours), to unusual accounts, or with round-dollar amounts — a core fraud risk assessment procedure under AU-C Section 240 (referenced from AUD)
- Trend and ratio analysis: comparing current-period data to historical trends or expected ratios to flag unexplained variances
- Key Risk Indicators (KRIs): forward-looking, leading metrics that signal increasing risk exposure before a problem materializes (e.g., rising system downtime, an increasing number of failed login attempts, growing numbers of manual journal entry overrides)
- Key Performance Indicators (KPIs): metrics measuring how well a process or control is performing against a target — more lagging/operational (e.g., percentage of bank reconciliations completed on time, percentage of access reviews completed by deadline)
- How KRIs and KPIs feed continuous monitoring dashboards — giving management and those charged with governance near-real-time visibility into risk and performance trends
- The interplay: continuous monitoring surfaces KRIs/KPIs to management; continuous auditing may independently test whether management's monitoring activities and the underlying data analytics are operating effectively

### 4. Application (4-5 minutes)
**Limitations of Automated Analytics and MCQ Walkthrough**
- Analytics can flag anomalies but cannot determine intent or root cause — a flagged transaction is a lead, not a conclusion
- False positives and false negatives are common — tuning matters, and untuned systems create alert fatigue
- Professional judgment and professional skepticism remain necessary to investigate flagged items, corroborate with other evidence, and reach a conclusion
- Over-reliance on automated tools without judgment can miss well-disguised fraud (collusion, override of controls) or bury real risk under noise
- Walk through a full CPA exam-style MCQ testing the continuous auditing vs. continuous monitoring distinction, with wrong-answer elimination
- Exam tip: if the question says "management" or "as part of ongoing operations," think continuous monitoring; if it says "the auditor" or "independent assurance," think continuous auditing

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- Continuous auditing = the auditor, independent assurance, periodic-turned-continuous audit procedures
- Continuous monitoring = management, operational risk management, ongoing per COSO's monitoring component
- Data analytics techniques (outlier detection, Benford's Law, duplicate testing, journal entry testing, trend analysis) support fraud risk assessment for both auditors and management
- KRIs are leading/forward-looking; KPIs are lagging/performance-based — both feed monitoring dashboards
- Automated analytics need professional judgment layered on top — flags are not conclusions
- Preview: Episode 23 covers emerging technology — artificial intelligence (AI), blockchain, and robotic process automation (RPA) in business processes, mapping to Gleim Study Unit 6.3
- Gleim MCQ call-to-action: Study Unit 6.2 MCQs focusing on the auditor-vs-management distinction, analytics techniques for fraud, and KRI vs. KPI classification

## Key Concepts

1. **Continuous Auditing** — An audit methodology performed by the auditor (internal or external) using technology to perform audit procedures on a continuous or near-continuous basis, providing independent assurance rather than waiting for a periodic (e.g., annual) audit cycle
2. **Continuous Monitoring** — An operational activity performed by management, using automated tools to monitor controls and transactions on an ongoing basis as part of management's own internal control responsibilities (COSO's monitoring component)
3. **COSO Monitoring Component** — One of the five components of the COSO (Committee of Sponsoring Organizations) Internal Control–Integrated Framework; requires ongoing and/or separate evaluations to ascertain whether internal control components are present and functioning
4. **Outlier/Anomaly Detection** — A data analytics technique using statistical analysis to identify transactions that deviate from expected patterns, often used in fraud risk assessment
5. **Benford's Law** — A statistical principle describing the expected frequency distribution of leading digits in naturally occurring numerical datasets; used to detect potentially fabricated or manipulated numbers when actual data deviates from the expected distribution
6. **Journal Entry Testing** — A fraud risk assessment procedure that flags journal entries posted by unusual users, at unusual times, to unusual accounts, or with other unusual characteristics
7. **Key Risk Indicator (KRI)** — A forward-looking, leading metric that signals increasing risk exposure before a problem materializes
8. **Key Performance Indicator (KPI)** — A lagging, operational metric measuring how well a process or control is performing against a defined target
9. **Alert Fatigue** — The desensitization that occurs when automated analytics generate excessive false positives, causing reviewers to overlook or dismiss genuinely important flags
10. **Professional Skepticism in Analytics** — The requirement that flagged anomalies from automated tools be investigated and corroborated with other evidence rather than accepted or dismissed at face value

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands data governance roles and data quality dimensions from Episode 21
- Has general familiarity with COSO's internal control framework from AUD
- Does not yet distinguish continuous auditing from continuous monitoring

### Exit Level (After This Episode)
- Can correctly identify whether a described continuous activity is continuous auditing (auditor) or continuous monitoring (management)
- Can identify which data analytics technique would most likely detect a described fraud risk scenario
- Can classify a given metric as a KRI or a KPI
- Can explain why automated analytics require professional judgment to be reliable

### Short-Term (After Gleim SU 6.2 MCQs)
- Can answer MCQs on the auditor-vs-management distinction with 75%+ accuracy
- Can apply Benford's Law, outlier detection, and journal entry testing concepts to fraud scenarios
- Can distinguish KRIs from KPIs in a monitoring dashboard scenario

## Free Reference Resources

1. **AICPA (American Institute of Certified Public Accountants) — Guide to Audit Data Analytics**
   - https://www.aicpa.org/resources/download/guide-to-audit-data-analytics
   - Authoritative guidance on applying data analytics techniques throughout the audit, including fraud risk assessment procedures

2. **COSO — Internal Control–Integrated Framework (Monitoring Component)**
   - https://www.coso.org/guidance-on-ic
   - The foundational framework defining continuous and separate monitoring evaluations that management performs

3. **ISACA (Information Systems Audit and Control Association) — Continuous Auditing and Continuous Monitoring Guidance**
   - https://www.isaca.org/resources/continuous-auditing
   - Practitioner guidance distinguishing continuous auditing from continuous monitoring and describing supporting technology

4. **IIA (Institute of Internal Auditors) — Global Technology Audit Guide on Continuous Auditing**
   - https://www.theiia.org/en/content/guidance/recommended/supplemental/gtag/gtag-continuous-auditing/
   - Practical framework for internal auditors implementing continuous auditing programs, including KRIs and dashboards

5. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested under ISC Study Unit 6.2

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Who performs continuous auditing, and who performs continuous monitoring?
- What is the purpose of outlier detection and Benford's Law analysis in fraud risk assessment?
- What is the difference between a KRI and a KPI?

### Application Check (Apply/Analyze)
- Given a scenario describing management's use of an automated dashboard to track failed login attempts, is this continuous auditing or continuous monitoring?
- Given a scenario describing unusual journal entries posted after hours, which data analytics technique would most likely flag it?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers that attribute continuous monitoring activities to the auditor, or continuous auditing activities to management?
- Can you identify when a monitoring program is over-relying on automation without adequate professional judgment?

## CPA Exam MCQ Themes for Gleim SU 6.2
1. **Continuous auditing vs. continuous monitoring** — Who performs it (auditor vs. management) and why (independent assurance vs. operational risk management)
2. **Data analytics techniques for fraud risk assessment** — Outlier detection, Benford's Law, duplicate payment testing, journal entry testing
3. **KRI vs. KPI classification** — Forward-looking/leading vs. lagging/performance-based metrics
4. **Limitations of automated analytics** — Why professional judgment and skepticism remain necessary
