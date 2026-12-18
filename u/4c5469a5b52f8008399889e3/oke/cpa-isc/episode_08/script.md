# Episode 8: Business Continuity and Disaster Recovery Planning

[HOST]: Welcome back to CPA ISC Prep. I'm your host, and Professor Matilda Reyes is with me for the finale of this series. Matilda, we've covered infrastructure, networks, and cloud models — today we're asking the question nobody wants to think about: what happens when it all breaks?

[EXPERT]: [laughs] The fun episode! But seriously, this is Gleim Study Unit 2.4, and I want to flag something up front — this episode has an actual numeric calculation in it. Candidates who breeze through the conceptual material sometimes get tripped up when the exam asks them to actually compute a number. So today, we're not just defining terms, we're doing math.

[HOST]: I'm ready. Let's start with the big-picture terms — business continuity planning and disaster recovery planning. People use these almost interchangeably, but they're not the same thing, right?

[EXPERT]: Correct, and this is the first thing to nail down. Business continuity planning, or BCP, is a broad, organization-wide plan for maintaining or quickly resuming essential business functions during and after a disruption. And I mean broad — it covers people, facilities, suppliers, communications, not just computers. [pauses] Disaster recovery planning, or DRP, is a subset of BCP. It's focused specifically on restoring IT systems, applications, and data after a disruptive event.

[HOST]: So BCP is the whole business staying afloat, and DRP is specifically the IT piece of that?

[EXPERT]: Exactly — think of BCP as the umbrella, and DRP as one specific spoke under that umbrella. If a hurricane takes out your headquarters, BCP covers things like: where do employees report to work, how do you communicate with customers, how do you pay suppliers. DRP covers the narrower question: how do we get our servers, applications, and data back online.

[HOST]: That makes sense. Now, before you can build either of these plans, don't you need to know what actually matters most to the business?

[EXPERT]: You've just described the business impact analysis, or BIA, perfectly. The BIA is the process of identifying and evaluating the potential effects of a disruption on critical business operations. It answers the question: which processes and systems matter most, how quickly must they be restored, and how much data loss can we actually tolerate? [pauses] And here's the critical sequencing point for the exam — the BIA comes FIRST. You cannot design a good DRP until the BIA has told you what to prioritize and what your recovery targets should be. The BIA is literally where the numbers we're about to talk about — RTO and RPO — get set.

[HOST]: Let's get into those numbers. RTO and RPO — these get confused constantly, I imagine.

[EXPERT]: Constantly, and I want to give you a clean way to keep them straight before we do any math. Recovery time objective, RTO, is about TIME. It's the maximum acceptable length of time that a system can be down after a disruption before the business impact becomes unacceptable. Recovery point objective, RPO, is about DATA. It's the maximum acceptable amount of data loss, measured in time — meaning, how far back in time can your last usable backup be before that gap becomes unacceptable.

[HOST]: So RTO answers "how long can we be down," and RPO answers "how much can we afford to lose, measured by how old our last good backup is."

[EXPERT]: Perfectly put. [pauses] Now, before we do the calculation, let's cover backup strategies, because the type of backup you're running determines how you'd actually restore from it. Three types. Full backup: a complete copy of all selected data, every single time it runs. Simplest to restore from — you just need that one file — but it takes the most time and storage every time you run it.

[HOST]: Okay, full backup — everything, every time. What's incremental?

[EXPERT]: Incremental backup backs up only the data that's changed since the LAST backup — and that last backup could have been a full backup or another incremental. It's the fastest to run and takes the least storage. But — and this is the trap — restoring from an incremental backup chain requires the last full backup PLUS every single incremental backup since then, applied in order. If you're missing one incremental in that chain, your restoration is incomplete.

[HOST]: That sounds risky if something in the chain gets corrupted.

[EXPERT]: Exactly the risk. Which is why differential backup exists as a middle ground. Differential backup backs up all data that's changed since the LAST FULL backup — not since the last backup of any type. So each differential backup grows larger as the week goes on, since it's cumulatively capturing everything since the last full backup. But restoration only requires the last full backup PLUS the most recent differential — you don't need a whole chain.

[HOST]: So incremental is fast to back up but complex to restore, and differential is slower to back up over time but simpler to restore.

[EXPERT]: That's the trade-off in a nutshell, and it's a favorite exam comparison. Now — let's do the math.

[HOST]: I'm ready. Walk me through it.

[EXPERT]: Here's our scenario. A company has stated recovery objectives: RTO of no more than 4 hours, and RPO of no more than 1 hour. They run differential backups every 2 hours, with a full backup every Sunday at midnight. [pauses] On a Tuesday, a ransomware attack disables the production database at 2:00 PM. The most recent differential backup completed at 12:00 PM — noon — that same day. IT gets full operations restored at 6:00 PM that evening.

[HOST]: Okay, let me see if I can work through the RPO first, since you said that's about data. The last good backup was at noon, and the attack happened at 2 PM. So the gap is... two hours?

[EXPERT]: Exactly right! [laughs] That's your RPO calculation: the incident happened at 2:00 PM, the last usable backup was at 12:00 PM, so the data created or changed between noon and 2 PM — two hours' worth — is gone. That means the company's ACTUAL RPO for this incident was 2 hours.

[HOST]: But their stated objective was RPO of no more than 1 hour.

[EXPERT]: Right — so let's compare. Their objective was RPO ≤ 1 hour. Their actual result was 2 hours of data loss. Two hours exceeds one hour, which means the company BREACHED its RPO objective. Their backup frequency — every 2 hours — was actually the root cause. If your backup runs every 2 hours, the absolute best-case data loss is close to zero, but the worst case is just under 2 hours, because the incident can happen at any point in that window. To reliably hit a 1-hour RPO, they'd need to run backups at least every hour, not every two hours.

[HOST]: That's such an important operational point — the backup frequency has to be at least as tight as the RPO target, or you can't reliably meet it.

[EXPERT]: Exactly, and that's exam gold. Now let's do RTO. The incident occurred at 2:00 PM. Full operations were restored at 6:00 PM. What's the downtime?

[HOST]: Two, three, four... four hours.

[EXPERT]: Four hours exactly. And their stated RTO objective was 4 hours or less. So comparing actual to objective: actual RTO was exactly 4 hours, objective was RTO ≤ 4 hours. That means they MET their RTO objective — right at the boundary, but they met it.

[HOST]: So to summarize the whole scenario: they met their RTO, but they breached their RPO.

[EXPERT]: That's the conclusion, and I want you to notice something important about it — this company's restoration SPEED was fine. Their team got systems back up within the time window they'd committed to. But their backup FREQUENCY was insufficient for the data-loss tolerance they'd promised. Those are two completely independent problems with two completely independent fixes. Fixing RTO might mean investing in faster failover infrastructure or a warmer standby site. Fixing RPO means increasing backup frequency — going from every 2 hours to, say, every hour.

[HOST]: That's such a clean way to separate the two. RTO drives how fast you can restore; RPO drives how often you capture data.

[EXPERT]: Exactly — RTO drives infrastructure and failover investment; RPO drives backup frequency investment. They're solved with different levers.

[HOST]: Let's turn this into exam practice. Can we do an MCQ on this?

[EXPERT]: Let's do it.

[HOST]: "A company's server crashes at 10:00 AM. The most recent backup, an incremental backup, completed at 9:00 AM. The prior full backup was completed the previous Sunday at midnight, with incremental backups running every hour since. IT restores the system using the full backup and all subsequent incremental backups by 1:00 PM the same day. What is the company's actual RPO for this incident?"

[EXPERT]: Let's work through it. [pauses] RPO is about data loss, measured from the last usable backup to the incident. The crash occurred at 10:00 AM. The most recent backup — the incremental — completed at 9:00 AM. The gap between the last good backup and the incident is 10:00 AM minus 9:00 AM, which is one hour. The actual RPO is 1 hour. Notice the question gives you a lot of extra detail about the full backup and the restoration process — that's relevant to RTO and to understanding the backup chain, but it's a distractor for the RPO calculation itself. RPO only cares about the gap between the last usable backup and the incident.

[HOST]: That's a great point — don't let the extra details about the restoration process pull you away from the specific RPO question being asked.

[EXPERT]: Exactly. And if that same question had asked for RTO instead, you'd calculate it from the incident time, 10:00 AM, to the restoration completion time, 1:00 PM — that's 3 hours of downtime. Two different calculations from the same scenario, and the exam will absolutely ask you to keep them straight.

[HOST]: You mentioned a "warmer standby site" earlier when we talked about fixing RTO. What did you mean by that?

[EXPERT]: Good catch, let's define that since it's testable too. When a company plans for disaster recovery, part of the plan is often an alternate processing site — a backup location where operations can resume if the primary site is unavailable. These come in three flavors. A hot site is a fully equipped, ready-to-go facility with hardware, software, and often near-real-time data replication already in place — you can fail over in minutes to hours. It's the most expensive option, but it gives you the shortest possible RTO.

[HOST]: And warm and cold sites are less ready?

[EXPERT]: Right. A warm site has some equipment and connectivity in place, but it needs additional setup, software installation, or data restoration before it's fully operational — think hours to a day or two. A cold site is basically just a facility — power, physical space, maybe basic connectivity — but little to no pre-installed equipment or data; it could take days or even weeks to become operational. [pauses] Here's the exam logic: the closer your site is to "hot," the lower your achievable RTO, but the higher your ongoing cost. Companies choose based on how tight their RTO objective is and what they're willing to pay to hit it.

[HOST]: So a company with an aggressive 4-hour RTO probably needs a hot site, not a cold one.

[EXPERT]: Exactly the kind of judgment call the exam might ask you to make in a scenario question. A cold site simply cannot deliver a 4-hour RTO — the setup time alone blows past that window. That's a great segue back to backups, actually, because your site strategy and your backup strategy have to be designed together — a hot site with only weekly full backups sitting in a truck somewhere doesn't help you at all if you can't quickly get current data onto that hot site's servers.

[HOST]: That's a great point about how these concepts reinforce each other. One more, quickly — full versus incremental versus differential. Any last distinction we should hammer home?

[EXPERT]: Just this: if a question asks which backup strategy requires the FEWEST files to restore from, aside from a full backup by itself, the answer is differential — full backup plus the one most recent differential. If a question asks which strategy takes the LEAST time and storage to run each night, that's incremental. The exam loves testing that trade-off directly.

[HOST]: Perfect. As we wrap up this series, what are the must-knows from today?

[EXPERT]: Three things. First: BCP is the organization-wide umbrella; DRP is the IT-specific subset, and the business impact analysis comes before both, setting the RTO and RPO targets. Second: RTO measures acceptable downtime, RPO measures acceptable data loss measured backward in time from the incident to the last usable backup — always identify those two timestamps first before doing any math. Third: full, incremental, and differential backups trade off backup speed against restoration complexity, and your backup frequency has to be at least as tight as your RPO target or you mathematically cannot meet it.

[HOST]: That's a fantastic close to this series. Matilda, we've covered infrastructure, networks, cloud models, and now continuity planning. What's next for our listeners?

[EXPERT]: This wraps up Series 2 — IT Infrastructure and Networks. Series 3 kicks off with Episode 9, "IT General Controls: Access, Change Management, and Operations." We're shifting gears from understanding how systems are built and how they survive disasters, to the specific controls auditors actually test around those systems — access provisioning, change management processes, and IT operations. That maps to Gleim Study Unit 3.1.

[HOST]: Looking forward to it. Homework before we go?

[EXPERT]: Work through the Gleim Study Unit 2.4 MCQs. Focus on three themes: distinguishing BCP from DRP and understanding where the business impact analysis fits in, practicing RTO and RPO calculations until they're automatic, and knowing the restoration requirements for full, incremental, and differential backups. If you can do the RTO/RPO math confidently under time pressure, you've locked down the most commonly missed part of this unit.

[HOST]: Great advice to close out the series. Listeners, the show notes have links to NIST's contingency planning guidance and the ISO business continuity standard, plus the full RTO/RPO worked example and backup comparison table in the cheat sheet. Until next time — remember, RTO is about time, RPO is about data, and your backup frequency has to match your promises. See you in Episode 9, where we start digging into IT general controls!

[EXPERT]: It's been a great series. See you next time! [laughs]
