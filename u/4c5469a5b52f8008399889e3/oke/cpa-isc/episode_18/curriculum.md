---
topic: "CPA ISC — Information Systems and Controls"
episode: 18
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["Episode 17: SOC 1 Engagements: ICFR-Relevant Controls"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "5.2"
coverage_type: overview
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 18 Curriculum: SOC 2 Engagements — Trust Services Criteria

## Episode Overview
**Title:** "CPA ISC Episode 18: SOC 2 Engagements — Trust Services Criteria"
**Duration:** 20-25 minutes
**Series:** ISC SOC Engagements (Series 5 of 6, Episode 18 of 20 — Episode 2 of 4 in this series)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review for the Information Systems and Controls (ISC) Discipline section
**Gleim Study Unit:** 5.2 — SOC 2 Engagements
**Exam Section:** Information Systems and Controls (ISC)

## Prerequisites
- Episode 17 (Gleim SU 5.1): Understanding of SOC 1 reports, the AT-C 320 framework, Type 1/Type 2 distinction, and CUECs — this episode contrasts SOC 2 against that foundation

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Identify the five Trust Services Criteria: security, availability, processing integrity, confidentiality, and privacy
- **LO2:** Explain that security is the mandatory baseline criterion for every SOC 2 report

### Understand (Comprehension)
- **LO3:** Distinguish a SOC 2 Type 1 from a SOC 2 Type 2 report
- **LO4:** Explain the intended audience and restricted-use nature of SOC 2 reports

### Apply (Application)
- Determine which Trust Services Criteria are relevant given a description of a service organization's operations (e.g., a cloud storage provider vs. a healthcare data processor)
- Identify who qualifies as an appropriate "specified party" entitled to receive a restricted-use SOC 2 report

### Analyze (Analysis)
- Compare SOC 1's ICFR-only scope against SOC 2's five-criteria Trust Services framework, and explain why a single service organization might need both reports
- Analyze how the AICPA's Trust Services Criteria map to the five components of the COSO Internal Control–Integrated Framework

### Evaluate (Evaluation)
- Assess, given a scenario describing a SaaS (Software as a Service) vendor's operations, whether a SOC 1 or SOC 2 report (or both) would be the appropriate deliverable — a common ISC exam scenario pattern

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "Why Your Cloud Vendor Doesn't Care About Your General Ledger"
- Quick callback: Episode 17 established SOC 1 as narrowly scoped to internal control over financial reporting (ICFR)
- Set up the tension: what about a cloud storage vendor whose customers don't care about financial reporting at all — they care whether their data is secure and always available?
- Introduce SOC 2 as the answer: a report built around operational and security-oriented criteria, not financial reporting

### 2. Foundation (5-6 minutes)
**The Five Trust Services Criteria**
- Define the Trust Services Criteria (TSC), developed jointly by the AICPA and Canadian Institute of Chartered Accountants (CICA) framework lineage, now maintained solely by the AICPA
- List all five: security, availability, processing integrity, confidentiality, and privacy
- Explain that **security** (also called the "common criteria") is the mandatory baseline included in every SOC 2 report — the other four are optional, selected based on what's relevant to the service organization's operations and what its customers need
- Briefly define each criterion: security (protection against unauthorized access), availability (system operational and usable as agreed), processing integrity (system processing is complete, valid, accurate, timely, authorized), confidentiality (information designated confidential is protected), privacy (personal information is collected, used, retained, disclosed, and disposed of in conformity with commitments)
- Note the linkage to the underlying attestation standard: SOC 2 examinations are performed under AT-C Section 105 (general attestation engagement requirements) and AT-C Section 205 (examination engagements), applying the AICPA's Trust Services Criteria as the suitable criteria

### 3. Deep Dive (8-9 minutes)
**SOC 2 Type 1 vs. Type 2, Restricted Use, and Contrast with SOC 1**
- Reinforce Type 1 (design, point in time) vs. Type 2 (design and operating effectiveness, period of time) — same conceptual structure as SOC 1, but applied to the Trust Services Criteria instead of ICFR
- SOC 2 reports are restricted-use reports — intended for management, existing customers (user entities) who use the service, and other specified parties who understand the system and criteria; not intended for general public distribution
- Contrast SOC 1 vs. SOC 2 directly: SOC 1 = ICFR-relevant controls for financial statement auditors; SOC 2 = operational/security controls against the Trust Services Criteria for a broader set of stakeholders (security officers, risk managers, procurement teams)
- A single service organization can need both: a payroll processor might need a SOC 1 for its financial-reporting-relevant controls AND a SOC 2 covering security and availability of its systems, if customers request both
- Explain who a "specified party" is — someone with sufficient knowledge and understanding of the service organization's system to make effective use of the report (contrast with SOC 3's general-use audience, previewed for Episode 19)

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through a full CPA exam-style MCQ requiring the candidate to select which Trust Services Criteria apply to a described scenario, with wrong-answer elimination
- Walk through a scenario MCQ distinguishing when SOC 1 vs. SOC 2 is the right deliverable
- Exam tip: "security" always shows up in a SOC 2 report — if an answer choice omits security, it's wrong
- Exam tip: keywords like "data availability," "uptime," "confidential information," or "personal data handling" point to SOC 2, not SOC 1

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- SOC 2 reports address the five Trust Services Criteria — security (mandatory), plus availability, processing integrity, confidentiality, and privacy as relevant
- Type 1/Type 2 structure mirrors SOC 1, but the subject matter is entirely different (operational/security controls, not ICFR)
- SOC 2 reports are restricted-use — intended for informed parties, not the general public
- Preview: Episode 19 covers SOC 3 reports (the general-use cousin of SOC 2) and other attestation engagements including SOC for Cybersecurity and SOC for Supply Chain (Gleim SU 5.3)
- Gleim MCQ call-to-action: Study Unit 5.2 MCQs focusing on identifying applicable Trust Services Criteria, SOC 1 vs. SOC 2 scenario discrimination, and restricted-use report distribution rules

## Key Concepts

1. **Trust Services Criteria (TSC)** — The five criteria (security, availability, processing integrity, confidentiality, privacy) that form the suitable criteria against which SOC 2 engagements are performed
2. **Security (Common Criteria)** — The mandatory baseline Trust Services Criterion included in every SOC 2 report; addresses protection against unauthorized access
3. **Availability** — Criterion addressing whether the system is operational and usable as committed or agreed
4. **Processing Integrity** — Criterion addressing whether system processing is complete, valid, accurate, timely, and authorized
5. **Confidentiality** — Criterion addressing protection of information designated as confidential
6. **Privacy** — Criterion addressing collection, use, retention, disclosure, and disposal of personal information in conformity with commitments
7. **SOC 2 Type 1 Report** — Opinion on fair presentation of the system description and suitability of control design against the TSC, as of a point in time
8. **SOC 2 Type 2 Report** — Opinion on fair presentation, suitability of design, AND operating effectiveness against the TSC, over a period of time
9. **Restricted-Use Report** — A report (like SOC 1 and SOC 2) intended only for specified parties with sufficient knowledge of the system, not for general distribution
10. **Specified Parties** — Management, user entities, and other named parties with sufficient understanding of the system to make effective use of a SOC 2 report

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands SOC 1's ICFR-only scope, the AT-C 320 framework, and the Type 1/Type 2 distinction (Episode 17)

### Exit Level (After This Episode)
- Can list and define all five Trust Services Criteria
- Can explain why security is mandatory and the other four criteria are optional
- Can distinguish SOC 2 Type 1 from Type 2
- Can explain the restricted-use nature of SOC 2 reports and who qualifies as a specified party
- Can determine whether a scenario calls for a SOC 1, a SOC 2, or both

### Short-Term (After Gleim SU 5.2 MCQs)
- Can answer MCQs identifying applicable Trust Services Criteria with 75%+ accuracy
- Can distinguish SOC 1 vs. SOC 2 scenarios reliably
- Can apply restricted-use distribution rules to a scenario

## Free Reference Resources

1. **AICPA — SOC 2 Report Overview**
   - https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2
   - Official AICPA guidance describing the purpose, criteria, and use of SOC 2 reports

2. **AICPA Trust Services Criteria (2017, as revised)**
   - https://www.aicpa-cima.com/resources/download/trust-services-criteria
   - The full text of the five Trust Services Criteria used as suitable criteria in SOC 2 engagements

3. **AT-C Section 105: Concepts Common to All Attestation Engagements**
   - https://www.aicpa-cima.com/resources/download/at-c-105-concepts-common-to-all-attestation-engagements
   - General requirements applicable to all attestation engagements, including SOC 2

4. **AT-C Section 205: Examination Engagements**
   - https://www.aicpa-cima.com/resources/download/at-c-205-examination-engagements
   - The standard governing examination-level attestation engagements such as SOC 2 Type 2

5. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa-cima.com/resources/download/isc-cpa-exam-blueprint
   - Official content specification outlining what's tested on the ISC section

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- What are the five Trust Services Criteria?
- Which criterion is mandatory in every SOC 2 report?
- Who is entitled to receive a SOC 2 report?

### Application Check (Apply/Analyze)
- Given a description of a cloud-based document storage vendor, which Trust Services Criteria would likely apply?
- Given a scenario, would a client need a SOC 1, a SOC 2, or both from its vendor?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers that describe SOC 2 as covering internal control over financial reporting?
- Can you identify when a SOC 2 report's audience has been improperly expanded beyond specified parties?

## CPA Exam MCQ Themes for Gleim SU 5.2
1. **Identifying applicable Trust Services Criteria** for a given scenario
2. **SOC 1 vs. SOC 2 scope discrimination** — ICFR vs. Trust Services Criteria
3. **Restricted-use distribution rules** — who qualifies as a specified party
