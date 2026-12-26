# Episode 8 Cheat Sheet: Business Continuity and Disaster Recovery Planning

## BCP vs. DRP — Know Cold

| | BCP | DRP |
|---|-----|-----|
| Scope | Whole organization | IT systems/data only |
| Relationship | Umbrella | Subset of BCP |
| Sets targets via | Business Impact Analysis (BIA) | Same BIA output (RTO/RPO) |

> **Memory trick:** BCP = "Business Carries on Period." DRP = "Data/systems Recovery Plan." DRP lives inside BCP.

## RTO vs. RPO — The Core Formula

| Metric | Measures | Formula | Memory Cue |
|--------|----------|---------|------------|
| **RTO** (Recovery Time Objective) | Downtime | Restoration complete time − Incident time | "**T**ime to get back up" |
| **RPO** (Recovery Point Objective) | Data loss | Incident time − Last usable backup time | "**P**oint you can recover data **to**" |

> **Memory trick:** RTO = clock forward from disaster to fix. RPO = clock backward from disaster to last good backup.

## Worked Example — Reference Calculation

**Given:** RTO objective ≤ 4 hrs; RPO objective ≤ 1 hr. Differential backups every 2 hrs. Incident at 2:00 PM. Last backup 12:00 PM. Restored 6:00 PM.

| Step | Math | Result |
|------|------|--------|
| RPO | 2:00 PM − 12:00 PM | 2 hrs → **Breached** (objective was ≤ 1 hr) |
| RTO | 6:00 PM − 2:00 PM | 4 hrs → **Met** (objective was ≤ 4 hrs) |

**Fix for RPO breach:** increase backup frequency (e.g., hourly). **Fix for RTO:** faster failover/hotter site — a different lever entirely.

## Backup Strategy Comparison

| Type | Captures | Backup Time/Storage | Restore Requires |
|------|----------|------------------------|--------------------|
| Full | Everything, every run | Highest | Just the full backup |
| Incremental | Changes since LAST backup (any type) | Lowest | Full + every incremental since, in order |
| Differential | Changes since LAST FULL backup | Grows until next full | Full + most recent differential only |

> **Memory trick:** "Incremental = many small steps to rebuild. Differential = one big step plus the last stride."

## Alternate Site Comparison

| Site | Readiness | RTO Achievable | Relative Cost |
|------|-----------|-----------------|----------------|
| Hot | Fully equipped, near real-time replication | Minutes–hours | $$$ |
| Warm | Partial equipment, needs setup | Hours–days | $$ |
| Cold | Facility only | Days–weeks | $ |

## Exam Traps to Avoid

1. **"RTO measures data loss"** → WRONG. RTO measures downtime; RPO measures data loss.
2. **"Incremental and differential restore the same way"** → WRONG. Incremental needs the full chain; differential needs only the full + latest differential.
3. **"Meeting RTO means the DRP is fully successful"** → WRONG. RTO and RPO are independent — a company can meet one and breach the other, as in the worked example.
4. **"A cold site can deliver a 4-hour RTO"** → WRONG. Cold sites take days to weeks to become operational.
5. **"Backup frequency doesn't need to match the RPO target"** → WRONG. If backups run every 2 hours, you cannot reliably guarantee a 1-hour RPO.
6. **Forgetting to check the LAST backup time relative to the incident** (not just the general frequency) when computing RPO → always use the actual timestamps given.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| BCP | Business Continuity Planning |
| DRP | Disaster Recovery Planning |
| BIA | Business Impact Analysis |
| RTO | Recovery Time Objective |
| RPO | Recovery Point Objective |

## Homework: Gleim SU 2.4 MCQ Focus Areas

1. Distinguish BCP from DRP and identify the role of the BIA
2. Practice RTO/RPO calculations from scenario timestamps until automatic
3. Identify restoration requirements for full, incremental, and differential backups
