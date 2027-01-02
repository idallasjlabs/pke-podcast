---
topic: "CPA ISC — Information Systems and Controls"
episode: 8
bloom_levels: [remember, understand, apply, analyze]
prerequisites: ["Episode 5: IT Infrastructure — Hardware, Software, and Cloud Computing", "Episode 6: Network Fundamentals and Architecture", "Episode 7: Cloud Service and Deployment Models"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "2.4"
coverage_type: gap_fill
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 8 Curriculum: Business Continuity and Disaster Recovery Planning

## Episode Overview
**Title:** "CPA ISC Episode 8: Business Continuity and Disaster Recovery Planning"
**Duration:** 20-25 minutes
**Series:** ISC IT Infrastructure & Networks (Series 2 of 6, Episode 8 — series finale)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 2.4 — Business Continuity and Disaster Recovery
**Exam Section:** Information Systems and Controls (ISC)

## Prerequisites
- Episode 5: IT Infrastructure — hardware/software stack, cloud basics, RAID/redundancy concepts
- Episode 6: Network Fundamentals — understanding of network architecture supporting distributed/remote operations
- Episode 7: Cloud Service and Deployment Models — shared responsibility model, which affects who owns disaster recovery obligations in cloud environments
- This is a **gap_fill** episode: it targets a commonly under-tested area (the quantitative RTO/RPO calculation) that candidates frequently miss on the exam despite understanding the underlying concepts qualitatively

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Define business continuity planning (BCP) and disaster recovery planning (DRP)
- **LO2:** Identify backup strategies: full, incremental, and differential backups

### Understand (Comprehension)
- **LO3:** Distinguish BCP from DRP in terms of scope and objective
- **LO4:** Explain the role of a business impact analysis (BIA) in continuity planning

### Apply (Application)
- **LO5:** Calculate recovery time objective (RTO) and recovery point objective (RPO) from a given disaster scenario
- **LO6:** Apply RTO and RPO calculations to evaluate whether a company met its stated recovery objectives

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "The Ransomware Attack at 2 PM"
- Callback to the series arc — we've covered infrastructure (Episode 5), networks (Episode 6), and cloud models (Episode 7); today's the finale, and it's about what happens when all of that fails
- The question every ISC candidate must answer: when disaster strikes, how much data can you afford to lose, and how long can you afford to be down?
- Set up the tension: this is one of the few areas of the ISC exam with a real numeric calculation, and it trips up candidates who understand the concepts but haven't practiced the math

### 2. Foundation (5-6 minutes)
**BCP vs. DRP and the Business Impact Analysis**
- Business continuity planning (BCP): a broad, organization-wide plan for maintaining or quickly resuming essential business functions during and after a disruption — not just IT, but people, facilities, suppliers, communications
- Disaster recovery planning (DRP): a subset of BCP focused specifically on restoring IT systems, applications, and data after a disruptive event
- Key exam distinction: BCP is the umbrella (the whole business keeps running); DRP is the piece of that umbrella specific to IT infrastructure recovery
- Business impact analysis (BIA): the process of identifying and evaluating the potential effects of a disruption on critical business operations — it identifies which functions and systems are most critical, and it's the analysis that produces the RTO and RPO targets in the first place
- The BIA answers: which processes matter most, how quickly must they be restored, and how much data loss is tolerable — before you can design a DRP, you need a BIA to tell you what to prioritize

### 3. Deep Dive (8-9 minutes)
**RTO, RPO, and Backup Strategies — With a Worked Example**
- Recovery time objective (RTO): the maximum acceptable length of time that a system or application can be down after a disruption before the business impact becomes unacceptable
- Recovery point objective (RPO): the maximum acceptable amount of data loss, measured in time — i.e., how far back in time the most recent usable recovery point (backup) can be
- Analogy: RTO answers "how long can we be down?" RPO answers "how much data can we afford to lose, measured by how old our last good backup is?"
- Backup strategies:
  - Full backup: a complete copy of all selected data every time it runs — simplest to restore from (only need the one file), but takes the most time/storage each run
  - Incremental backup: backs up only the data that has changed since the LAST backup (whether that was a full or another incremental) — fastest to run, smallest storage, but restoration requires the last full backup PLUS every incremental since then, in order
  - Differential backup: backs up all data that has changed since the LAST FULL backup — grows larger each day until the next full backup, but restoration only requires the last full backup PLUS the most recent differential (not a chain of multiple files)
- Worked scenario: A company's stated recovery objectives are RTO ≤ 4 hours and RPO ≤ 1 hour. The company runs differential backups every 2 hours, with a full backup every Sunday at midnight. A ransomware attack disables the production database at 2:00 PM on a Tuesday. The most recent differential backup completed at 12:00 PM (noon) that same day. IT restores full operations at 6:00 PM that day.
  - RPO calculation: data loss = time between last usable backup (12:00 PM) and the incident (2:00 PM) = 2 hours of data lost. Compared to the stated RPO objective of ≤ 1 hour, the company's ACTUAL RPO of 2 hours EXCEEDED (breached) its objective
  - RTO calculation: downtime = time between the incident (2:00 PM) and full restoration (6:00 PM) = 4 hours of downtime. Compared to the stated RTO objective of ≤ 4 hours, the company's ACTUAL RTO of 4 hours MET its objective exactly
  - Conclusion: the company met its RTO but breached its RPO — meaning restoration speed was acceptable, but the backup frequency was insufficient to meet the data-loss tolerance, indicating the backup interval should be shortened (e.g., to hourly) if the 1-hour RPO objective is truly required
- Why the distinction matters operationally: RTO drives infrastructure/failover investment (how fast can you spin up a replacement); RPO drives backup frequency investment (how often must you capture a recovery point)

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through a CPA exam-style MCQ requiring the candidate to calculate RPO from a given backup schedule and incident time
- Walk through an MCQ distinguishing incremental from differential backup restoration requirements
- Common wrong-answer traps: confusing RTO with RPO, assuming incremental and differential backups are restored the same way, forgetting to account for the time of the LAST backup relative to the incident (not just the backup frequency)
- Exam tip: RTO is about TIME TO RESTORE; RPO is about DATA LOST, measured backward from the incident to the last good backup — always identify the incident time and the last backup time first

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- BCP is the organization-wide umbrella; DRP is the IT-specific subset focused on systems and data recovery
- The business impact analysis (BIA) identifies critical functions and produces the RTO/RPO targets that drive DRP design
- RTO measures acceptable downtime; RPO measures acceptable data loss, both typically set by the BIA and tested against actual incident timelines
- Full, incremental, and differential backups trade off speed/storage during backup versus complexity/time during restoration
- Series wrap: this closes out Series 2 (IT Infrastructure & Networks) — infrastructure, networks, cloud models, and continuity planning are the four pillars of the "how systems run and survive" story
- Preview: Series 3 begins with Episode 9, "IT General Controls: Access, Change Management, and Operations" — shifting from infrastructure concepts to the specific controls auditors test (Gleim Study Unit 3.1)
- Gleim MCQ call-to-action: Study Unit 2.4 MCQs focusing on BCP vs. DRP distinctions, RTO/RPO calculations, and backup strategy restoration requirements

## Key Concepts

1. **Business Continuity Planning (BCP)** — Organization-wide plan for maintaining/resuming essential business functions during and after a disruption
2. **Disaster Recovery Planning (DRP)** — IT-focused subset of BCP addressing restoration of systems, applications, and data
3. **Business Impact Analysis (BIA)** — Process identifying critical business functions and the impact of their disruption; produces RTO/RPO targets
4. **Recovery Time Objective (RTO)** — Maximum acceptable downtime for a system/application after a disruption
5. **Recovery Point Objective (RPO)** — Maximum acceptable data loss, measured in time, based on the age of the last usable recovery point
6. **Full Backup** — Complete copy of all selected data on every run
7. **Incremental Backup** — Backs up only data changed since the last backup of any type (full or incremental)
8. **Differential Backup** — Backs up all data changed since the last full backup
9. **Failover** — The process of switching to a redundant or standby system when the primary system fails
10. **Hot Site / Warm Site / Cold Site** — Alternate processing facilities distinguished by how quickly they can become operational (hot = immediate, warm = partially ready, cold = basic facility only)

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands infrastructure, networks, and cloud shared responsibility from Episodes 5-7
- No prior continuity-planning background required

### Exit Level (After This Episode)
- Can define and distinguish BCP from DRP
- Can explain the role of the BIA in setting RTO/RPO targets
- Can calculate RTO and RPO from a given incident timeline and backup schedule
- Can distinguish full, incremental, and differential backup restoration requirements

### Short-Term (After Gleim SU 2.4 MCQs)
- Can answer MCQs on BCP/DRP distinctions with 75%+ accuracy
- Can correctly perform RTO/RPO calculations under exam time pressure
- Can identify which backup type minimizes restoration complexity vs. backup time

## Free Reference Resources

1. **NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems**
   - https://csrc.nist.gov/pubs/sp/800/34/r1/final
   - Authoritative guidance on business impact analysis, RTO/RPO, and contingency/recovery planning

2. **NIST SP 800-184: Guide for Cybersecurity Event Recovery**
   - https://csrc.nist.gov/pubs/sp/800/184/final
   - Guidance on recovery planning and execution following a cybersecurity incident

3. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested on the ISC section

4. **ISO 22301: Business Continuity Management Systems**
   - https://www.iso.org/standard/75106.html
   - International standard for business continuity management, referenced conceptually for BCP scope

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you define BCP and DRP and explain how they relate to each other?
- What does a business impact analysis produce, and why is it a prerequisite to DRP design?
- What is the difference between an incremental and a differential backup?

### Application Check (Apply/Analyze)
- Given an incident time and a backup schedule, can you calculate the RPO?
- Given an incident time and a restoration completion time, can you calculate the RTO?
- Given a stated RTO/RPO objective and an actual incident timeline, can you determine whether the objective was met or breached?

### Exam Readiness Check (Evaluate)
- Can you avoid confusing RTO (time) with RPO (data) under exam pressure?
- Can you correctly identify which backup files are needed to restore under incremental vs. differential strategies?

## CPA Exam MCQ Themes for Gleim SU 2.4
1. **BCP vs. DRP distinctions** — scope and relationship
2. **RTO/RPO calculations** — computing values from a scenario and evaluating against stated objectives
3. **Backup strategy restoration requirements** — full vs. incremental vs. differential
