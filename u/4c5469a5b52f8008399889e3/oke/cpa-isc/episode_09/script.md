# Episode 9: IT General Controls — Access, Change Management, and Operations

[HOST]: Welcome back to CPA ISC Prep, the podcast built to be your study companion for the Information Systems and Controls Discipline section of the CPA exam. I'm your host, and with me as always is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, now spending her time helping candidates get through the ISC section. Matilda, welcome back.

[EXPERT]: Great to be back! [laughs] And what a milestone episode this is.

[HOST]: Before we get into it — last time, in Episode 8, we wrapped up Series 2 by covering Business Continuity Planning and Disaster Recovery Planning. Recovery Time Objectives, Recovery Point Objectives, hot sites versus cold sites.

[EXPERT]: I hope everyone's RTO and RPO calculations are locked in, because today we're turning a corner. We're closing the book on infrastructure and starting a brand new series: IT General Controls and Application Controls. This is a four-episode arc, and today's episode is the foundation for all three that follow.

[HOST]: I like the sound of "foundation." Let's open with a scenario, because I think this is going to hook people in immediately. Picture this: a company has an automated three-way match control in its accounts payable system. Purchase order, receiving report, and vendor invoice all have to match before a payment goes out. Sounds airtight, right?

[EXPERT]: [pauses] Sounds airtight. And that's exactly the trap. Now imagine a programmer on the IT team has unrestricted access to that production system — no change approval process, no segregation between who writes code and who moves it into production. That programmer quietly modifies the matching logic so invoices under a certain dollar threshold just... skip the match. No approval, no ticket, no one reviewing the change. From the outside, the control still looks perfectly designed — it's still called a "three-way match." But it's been silently gutted.

[HOST]: So today's episode is really about the plumbing behind the automated controls — whose fault it is when that plumbing fails.

[EXPERT]: Exactly. We call that plumbing IT General Controls, or ITGCs. And on the CPA exam — this is Gleim Study Unit 3.1 — ITGCs are tested constantly, because examiners want to know that you understand automated controls are only as trustworthy as the environment they run in.

[HOST]: Alright, let's build this from the ground up. What exactly is an IT general control?

[EXPERT]: An IT general control is a control over the IT environment itself — not over a specific transaction or a specific application, but over the broader systems and processes that support every application running in that environment. Think of it this way: an application control might be "the system won't let you post a transaction with a blank vendor ID." That's specific to one process. An ITGC is something like "only authorized people can change the program that enforces that rule." One is a rule; the other is what protects the rule.

[HOST]: Okay, and I understand there are four categories. Let's go through them.

[EXPERT]: There are exactly four, and I want candidates to memorize this list cold: Access to Programs and Data, Change Management, Program Development, and Computer Operations. I like to call it A-C-D-O — Access, Change, Development, Operations. Four pillars, and every automated control in the company is sitting on top of all four at once.

[HOST]: Let's take them one at a time. Access to Programs and Data first.

[EXPERT]: This is exactly what it sounds like — logical and physical access security. Logical access means things like user IDs, passwords, multi-factor authentication, and role-based permissions that determine what a user can see and do inside a system. Physical access means things like badge readers and biometric locks on the data center itself. The core question for this category is always the same: who can get in, and should they be able to?

[HOST]: Second category?

[EXPERT]: Change Management. This governs how changes get made to existing programs — that includes routine code changes, configuration changes, and even emergency changes and patches. The core idea is that no change should go into a production system without being requested, tested, approved, and documented. [pauses] This is exactly the category our cold-open scenario violated. That silent change to the matching logic? Zero change management.

[HOST]: Third category — Program Development?

[EXPERT]: Program Development, sometimes just called SDLC controls — that's System Development Life Cycle. This category is about building brand-new systems or doing major system replacements, not modifying something that already exists. Requirements gathering, design, coding, testing, user acceptance testing, and implementation — all with appropriate approvals and documentation at each phase. That's the key distinction the exam loves to test: patching an existing payroll system is Change Management; replacing the entire payroll system with a new platform is Program Development. Same discipline — testing, approval, documentation — applied to a different lifecycle stage.

[HOST]: Got it. And the fourth category?

[EXPERT]: Computer Operations. This covers the day-to-day running of the IT environment — job scheduling, batch processing, backup procedures, and incident management. Did the nightly batch job that posts transactions to the general ledger actually run? If it failed, did anyone notice? Are backups actually being taken, and has anyone tested restoring from them? Incident management asks: when something breaks, is there a process to log it, escalate it, and resolve it?

[HOST]: So Access, Change Management, Program Development, Computer Operations — A-C-D-O.

[EXPERT]: Say it until it's automatic, because Gleim will ask you to categorize scenarios into one of these four all day long.

[HOST]: Now let's get into the "why does this matter" part. Why do ITGC deficiencies undermine automated application controls?

[EXPERT]: [sighs] This is the single most important concept in today's episode, so let's slow down here. Think of ITGCs as the foundation of a house, and automated application controls as the furniture sitting on top of that foundation. You can have the most beautifully designed furniture in the world — a perfectly built three-way match, a flawless automated approval workflow — but if the foundation is cracked, none of that furniture is stable.

[HOST]: So even a well-designed automated control can't be trusted if the ITGCs around it are weak.

[EXPERT]: Exactly right, and here's why, concretely. If Access controls are weak — too many people with unrestricted access — someone could override an automated edit check, approve their own transaction, or manipulate data directly, bypassing the application entirely. If Change Management is weak, someone could alter the control's logic without anyone knowing, exactly like our cold-open scenario. If Computer Operations is weak, a batch job that's supposed to run a control might silently fail, and transactions flow through unchecked.

[HOST]: So it's not that the control itself is badly designed — it's that you can't trust it's operating the way it was designed to, consistently, over time.

[EXPERT]: That's the whole concept in one sentence. Design effectiveness versus operating effectiveness — and ITGCs are what let an auditor rely on operating effectiveness over an extended period, rather than testing every single transaction by hand. An automated control that ran correctly in your sample of twenty-five transactions might not have run correctly for the other fifty thousand.

[HOST]: If I can't trust the automated controls, what happens?

[EXPERT]: The auditor has to fall back on substantive testing — testing transactions and balances directly rather than relying on controls to prevent or detect errors. That's more time-consuming and expensive, which is exactly why companies want strong ITGCs in the first place. We'll come back to this when we talk about the auditor's responsibility in a few minutes.

[HOST]: Before we get there, let's dig into Access a little more, because you mentioned there's a whole lifecycle to it.

[EXPERT]: There is, and this is LO3 territory — heavily tested. The access lifecycle has three stages: provisioning, periodic access review, and deprovisioning.

[HOST]: Let's take provisioning first. That's granting new access?

[EXPERT]: Right. Provisioning is what happens when a new employee joins, or an existing employee needs new access for a new role. There should be a formal request — usually through a ticketing system — that gets approved by a manager or system owner before IT grants the access. And critically, access should be granted on a least-privilege, need-to-know basis. That means the person gets exactly the access required to do their job — nothing more, "just in case."

[HOST]: So if someone in accounts payable needs to enter invoices, they don't also get access to change vendor bank account details unless that's actually part of their job?

[EXPERT]: Exactly — vendor master file access combined with invoice processing access is a classic segregation-of-duties red flag we'll cover more in Episode 11. For today, just remember: provisioning equals a controlled, approved, least-privilege grant of access.

[HOST]: Second stage — periodic access review?

[EXPERT]: Also called recertification. This is where a manager or system owner periodically — typically quarterly or semi-annually — reviews the list of who has access to a system and attests that it's still appropriate. People change roles, get promoted, move departments, and their old access often doesn't get cleaned up automatically. Periodic review catches that access creep.

[HOST]: "Access creep" — so even if provisioning was done correctly at the start, access can become inappropriate over time?

[EXPERT]: Constantly. Someone who transferred from accounts payable to treasury eighteen months ago might still have their old AP system access, plus their new treasury access — now they've got a toxic combination of permissions nobody intended. Periodic review is the control that's supposed to catch that.

[HOST]: And the third stage is deprovisioning?

[EXPERT]: Deprovisioning — the timely removal of access, most critical at termination. When an employee is terminated, access needs to be removed promptly — not next week, not "whenever IT gets around to it." A classic audit test you'll see referenced constantly is: "was terminated employee access removed within X days of termination?" If a company's policy says access should be removed within 24 hours and the auditor tests a sample of terminated employees and finds access still active thirty days later, that's a deficiency in deprovisioning.

[HOST]: [pauses] That's a really practical, testable thing for an auditor to check.

[EXPERT]: Exactly why it's one of the most common ITGC tests performed in practice, and one of the most common MCQ scenarios on the exam. Provisioning, periodic review, deprovisioning — the full access lifecycle. Know all three.

[HOST]: Let's move to the last big piece — the auditor's responsibility. How does all of this actually show up in an audit?

[EXPERT]: This is LO4, and it depends on whether we're talking about an issuer — a public company — or a nonissuer, a private company. For issuers, we're typically talking about an integrated audit under PCAOB Auditing Standard 2201 — "An Audit of Internal Control Over Financial Reporting That Is Integrated with An Audit of Financial Statements." In an integrated audit, the auditor is issuing two opinions: one on the financial statements, and one on the effectiveness of internal control over financial reporting, or ICFR.

[HOST]: Two opinions. And ITGCs matter for both?

[EXPERT]: They matter enormously for both, but especially for the ICFR opinion. Under AS 2201, if the company relies on automated controls anywhere in its financial reporting process — and virtually every company does — the auditor has to evaluate the ITGCs that support those automated controls as part of assessing whether internal control is effective. If ITGCs are deficient, the auditor generally cannot conclude the related automated controls are operating effectively, which can affect the ICFR opinion itself.

[HOST]: And for nonissuers — private companies — there's no ICFR opinion at all, right?

[EXPERT]: Correct, a standard nonissuer audit under Generally Accepted Auditing Standards doesn't require an opinion on internal control. But that doesn't mean ITGCs disappear from the picture. Under AU-C Section 315 — Understanding the Entity and Its Environment and Assessing the Risks of Material Misstatement — the auditor is still required to obtain an understanding of the entity's internal control, and that explicitly includes understanding relevant IT general controls, because so much of the entity's processing runs through automated systems. And here's where it connects to risk response: under AU-C Section 330 — Performing Audit Procedures in Response to Assessed Risks — if that understanding reveals ITGCs are weak, the auditor cannot rely on the automated controls or IT-dependent manual controls sitting on top of them, and has to respond with increased substantive testing.

[HOST]: So the mechanics differ — AS 2201 with a formal ICFR opinion for issuers, AU-C 315 and 330 for understanding and risk response for nonissuers — but the underlying logic is the same?

[EXPERT]: Identical underlying logic. Strong ITGCs let the auditor rely on automated controls and reduce substantive testing. Weak ITGCs force more substantive testing, and for issuers, can directly affect the internal control opinion. One more term you'll see in this space: COBIT, a framework from ISACA — the Information Systems Audit and Control Association — that many organizations use as an IT governance and control framework. Auditors sometimes reference COBIT control objectives when evaluating ITGC design, even though COBIT itself isn't an auditing standard — think of it as background context, not something you'll apply the way you'd apply AS 2201 or AU-C 315.

[HOST]: Alright, let's put this into practice. I want to walk through a full multiple-choice question together.

[EXPERT]: Let's do it.

[HOST]: Here it is: "A company's IT department routinely applies emergency patches directly to its production general ledger system without a documented approval or a post-implementation review. This deficiency is most directly associated with which category of IT general controls? A) Access to programs and data. B) Change management. C) Program development. D) Computer operations."

[EXPERT]: Let's eliminate one at a time. [pauses] Option A, access to programs and data — that's about who can log in and what permissions they have, not about whether changes are approved and reviewed. Eliminate A. Option C, program development — that's the SDLC category for building new systems or major replacements. Patching an existing general ledger system isn't building something new. Eliminate C. Option D, computer operations — that's job scheduling, batch processing, backups, and incident management, not the change process itself. Eliminate D. That leaves B — change management — and that's correct. Emergency patches without documented approval or post-implementation review is a textbook change management deficiency.

[HOST]: I could see myself second-guessing between B and D on a first read.

[EXPERT]: That's the exact trap the exam wants to set. Is the question about who can access something, how a change gets made, whether a new system is being built, or whether day-to-day processing is running correctly? Sort it into A-C-D-O and you'll get there every time.

[HOST]: Let's do a second one, since this is such a high-value topic. "During an integrated audit of an issuer, the auditor determines that the company's process for removing terminated employees' system access is not operating effectively, with several former employees retaining active access more than sixty days after termination. What is the most likely effect on the auditor's approach to automated application controls that rely on the access control environment?" A) No effect, because access controls are unrelated to automated application controls. B) The auditor can still rely on the automated controls, but must document the deficiency in the management letter only. C) The auditor cannot rely on the related automated controls as designed and must increase substantive testing or identify compensating controls. D) The auditor must immediately withdraw from the engagement.

[EXPERT]: Option A says there's no effect — but we just spent the last twenty minutes establishing that ITGCs, including access, are the foundation for automated controls. Eliminate A. Option D — withdrawing from the engagement — that's a wildly disproportionate response to one ITGC deficiency; withdrawal is reserved for much more extreme situations like integrity concerns about management. Eliminate D. Option B says the auditor can still rely on the controls and just note it in a management letter — but that contradicts the whole premise of ITGC evaluation. Eliminate B. That leaves C.

[HOST]: C it is.

[EXPERT]: Correct — the auditor cannot rely on the related automated controls as designed, and must either increase substantive testing or identify compensating controls that provide assurance some other way. Notice the pattern in both questions: the exam is testing whether you understand the chain reaction — ITGC deficiency leads to inability to rely on automated controls leads to a change in audit strategy.

[HOST]: [laughs] I feel like I could draw that as a flowchart — ITGC categories at the bottom, automated controls on top, an arrow showing what happens when the foundation cracks.

[EXPERT]: Draw it! Seriously, sketch it out by hand while you're studying. Visual learners, that diagram will save you. And if you remember nothing else from Episode 9, remember the chain: ITGCs are the foundation, a deficiency anywhere in Access, Change Management, Program Development, or Computer Operations breaks that foundation, and a broken foundation means the auditor cannot rely on the automated controls sitting on top — more substantive work, and for issuers, potential impact on the internal control opinion itself.

[HOST]: Let's wrap up. What are the must-know takeaways from today?

[EXPERT]: Four things. First: the four ITGC categories — Access to Programs and Data, Change Management, Program Development, and Computer Operations. A-C-D-O. Second: ITGCs are the foundation for automated application controls — weak ITGCs mean you can't trust that a well-designed automated control is actually operating consistently. Third: the access lifecycle — provisioning on a least-privilege basis, periodic access review or recertification, and timely deprovisioning, especially at termination. And fourth: the auditor's responsibility scales with entity type — PCAOB AS 2201 for the ICFR opinion in an integrated audit of an issuer, and AU-C 315 for understanding, with AU-C 330 for the risk response, in a nonissuer audit.

[HOST]: That's a dense but really well-organized set of concepts. What's coming up next?

[EXPERT]: Episode 10 takes the ITGC foundation we just built and moves up a level — Application Controls. We'll cover input controls, processing controls, and output controls, and specifically how automated application controls reduce manual data entry errors. It maps to Gleim Study Unit 3.2, and honestly, today's episode is the prerequisite for all of it — if the foundation from Episode 9 isn't reliable, none of the application controls in Episode 10 can be trusted either.

[HOST]: That's a great setup. And before we close out, Matilda — homework for our listeners?

[EXPERT]: Homework: open Gleim and work through the Study Unit 3.1 multiple choice questions. Focus on four themes — categorizing a described control into one of the four ITGC categories, explaining the consequence of an ITGC deficiency on automated controls, applying the access lifecycle to a scenario, especially deprovisioning at termination, and distinguishing when PCAOB AS 2201 applies versus AU-C 315 and 330. Nail those four, and you've built the foundation for the rest of this series.

[HOST]: Great advice as always. Listeners, check the show notes for a comparison table on all four ITGC categories, plus the cheat sheet with the access lifecycle and the ITGC deficiency traps. We've linked PCAOB AS 2201, AU-C 315 and 330, and the AICPA exam blueprints so you can go straight to the source material. Until next time, remember — the foundation has to hold before you can trust anything built on top of it. See you in Episode 10!
