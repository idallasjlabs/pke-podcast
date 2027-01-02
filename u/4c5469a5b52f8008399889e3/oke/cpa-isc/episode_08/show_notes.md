# Episode 8 Show Notes: Business Continuity and Disaster Recovery Planning

## Episode Summary

In this series finale, Professor Matilda Reyes covers business continuity planning (BCP) and disaster recovery planning (DRP), the business impact analysis (BIA) that sets recovery targets, and walks through a full worked calculation of recovery time objective (RTO) and recovery point objective (RPO) using a ransomware incident scenario. We also cover full, incremental, and differential backup strategies and hot/warm/cold alternate processing sites.

**Gleim Study Unit:** 2.4 — Business Continuity and Disaster Recovery
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **BCP is the organization-wide umbrella; DRP is the IT-specific subset** focused on restoring systems, applications, and data
2. **The business impact analysis (BIA) comes first** — it identifies critical functions and sets the RTO/RPO targets that drive DRP design
3. **RTO measures acceptable downtime (time); RPO measures acceptable data loss (measured backward in time from incident to last usable backup)**
4. **Backup frequency must be at least as tight as the RPO target**, or the objective mathematically cannot be met
5. **Full, incremental, and differential backups trade off backup speed/storage against restoration complexity**

## Key Concepts Explained

### BCP vs. DRP
| | Business Continuity Planning (BCP) | Disaster Recovery Planning (DRP) |
|---|---|---|
| **Scope** | Entire organization (people, facilities, suppliers, communications) | IT systems, applications, and data specifically |
| **Relationship** | The umbrella | A subset under the BCP umbrella |
| **Goal** | Keep essential business functions running | Restore IT capability after disruption |

### Worked RTO/RPO Example
**Scenario:** Stated objectives: RTO ≤ 4 hours, RPO ≤ 1 hour. Differential backups run every 2 hours; full backup every Sunday at midnight. Ransomware disables the production database at 2:00 PM Tuesday. Last differential backup completed at 12:00 PM (noon). Full operations restored at 6:00 PM.

| Metric | Calculation | Result | Objective | Met or Breached? |
|--------|-------------|--------|-----------|-------------------|
| **RPO** | Incident (2:00 PM) − Last usable backup (12:00 PM) | 2 hours of data lost | ≤ 1 hour | **Breached** — backup frequency (every 2 hrs) insufficient for a 1-hour RPO target |
| **RTO** | Restoration complete (6:00 PM) − Incident (2:00 PM) | 4 hours downtime | ≤ 4 hours | **Met** — exactly at the threshold |

**Conclusion:** Restoration speed was acceptable, but backup frequency was insufficient. Fixing RPO requires more frequent backups (e.g., hourly); fixing RTO requires faster failover infrastructure, not backup changes — the two problems have independent solutions.

### Backup Strategies
| Type | What It Captures | Backup Speed/Storage | Restoration Requirement |
|------|--------------------|------------------------|---------------------------|
| **Full** | All selected data, every run | Slowest/largest | Just the one full backup file |
| **Incremental** | Data changed since the LAST backup (full or incremental) | Fastest/smallest | Last full backup + every incremental since, in order |
| **Differential** | Data changed since the LAST FULL backup | Grows over time until next full | Last full backup + most recent differential only |

### Alternate Processing Sites
| Site Type | Readiness | Achievable RTO | Cost |
|-----------|-----------|------------------|------|
| **Hot Site** | Fully equipped, near-real-time data replication | Minutes to hours | Highest |
| **Warm Site** | Partial equipment/connectivity, needs setup | Hours to a day or two | Moderate |
| **Cold Site** | Facility only, little/no pre-installed equipment | Days to weeks | Lowest |

## Exam Tips

- Always identify the incident time and the last usable backup time FIRST before calculating RPO — extra scenario details about restoration steps are often distractors for the RPO calculation specifically
- RTO = downtime (restoration complete time − incident time); RPO = data loss window (incident time − last usable backup time) — never swap these
- A cold site cannot deliver an aggressive RTO (e.g., 4 hours) — setup time alone exceeds it
- Differential requires only 2 files to restore (full + latest differential); incremental requires the full backup plus the entire incremental chain

## MCQ Practice Themes (Gleim SU 2.4)

1. BCP vs. DRP distinctions and the role of the BIA
2. RTO/RPO calculations from a scenario, and evaluating actual results against stated objectives
3. Backup strategy restoration requirements — full vs. incremental vs. differential

## References

- [NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/pubs/sp/800/34/r1/final)
- [NIST SP 800-184: Guide for Cybersecurity Event Recovery](https://csrc.nist.gov/pubs/sp/800/184/final)
- [ISO 22301: Business Continuity Management Systems](https://www.iso.org/standard/75106.html)
- [AICPA CPA Exam Blueprints — ISC](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)

## Next Episode

**Episode 9:** IT General Controls: Access, Change Management, and Operations — the four ITGC categories and how deficiencies undermine application controls (Gleim SU 3.1). This begins Series 3.
