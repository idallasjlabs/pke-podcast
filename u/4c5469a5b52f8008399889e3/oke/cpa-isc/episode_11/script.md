# Episode 11: Segregation of Duties in IT Environments

[HOST]: Welcome back to CPA ISC Prep, the podcast that helps you work through the Information Systems and Controls section of the CPA exam, one Gleim study unit at a time. I'm your host, and back with me is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, now full-time helping candidates get through the ISC section. Matilda, welcome back.

[EXPERT]: Great to be back! [laughs] We've been building something over the last two episodes, and today's the episode where it all clicks together. I'm excited about this one.

[HOST]: I like the sound of that. So, quick recap for anyone joining mid-series — where are we in this arc?

[EXPERT]: We're three episodes into a four-episode series on IT General Controls and Application Controls. Episode 9 gave us the four categories of IT General Controls, or ITGCs — access, change management, program development, and computer operations — and we spent real time on the access lifecycle: provisioning, periodic review, and deprovisioning. Episode 10 built on top of that with application controls — the input, processing, and output controls baked into the systems themselves. [pauses] Today, Episode 11, is a reinforcement episode. We're not opening a new domain — we're taking the access concepts from Episode 9 and the control concepts from Episode 10, and asking one question through both of them: who's allowed to touch this, and is that a problem? That question is segregation of duties, or SoD, and it might be the single most tested control concept in this whole section, because it shows up everywhere.

[HOST]: Okay, let's start with a scenario, because I think that'll ground this for people.

[EXPERT]: Please.

[HOST]: Imagine a small company. One developer writes a change to the payroll calculation logic. That same developer tests it themselves, and then deploys it straight to production themselves. Nobody else ever looks at it. Is anything here technically "unauthorized"?

[EXPERT]: [sighs] And that's exactly the trap. No — nothing is unauthorized, because that developer had every single access right needed to do all three things. They were authorized to write code, authorized to test it, authorized to deploy it. Each individual permission is completely legitimate. [pauses] But look at what those permissions add up to: one person, alone, controls the entire path from "idea" to "running in production, affecting real paychecks." Nobody else was ever in a position to catch a mistake — or catch something intentional.

[HOST]: So segregation of duties isn't really about any single access right being wrong.

[EXPERT]: Correct. It's about the combination. That's the whole concept in a sentence: segregation of duties is the discipline of making sure no single person's access rights, taken together, let them do something that no one person should be able to do alone.

[HOST]: Where does this concept even come from? I feel like I've heard "segregation of duties" outside of an IT context.

[EXPERT]: You have — and that's the best way to learn the IT version. There's a classic triad from traditional transaction-cycle internal control that predates computers entirely: authorization, custody, and recordkeeping. Think of a cash disbursement. One person authorizes the payment. A different person has custody of the cash or check-signing authority. A third person records the transaction in the books. If all three were the same person, they could authorize a fake payment, take the cash, and record the books however they wanted to hide it. [pauses] This connects to the fraud triangle — pressure, rationalization, and opportunity. Segregation of duties is fundamentally an opportunity-reduction control. It doesn't stop someone from wanting to commit fraud, but it removes the opportunity by requiring collusion between at least two people, which is much harder to pull off and much more likely to get caught.

[HOST]: Okay, so how does that map onto IT?

[EXPERT]: This is the key move for today's episode. In IT, the classic incompatible-role triad is: one, systems development or programming — the people who write and modify application code. Two, computer operations — the people who run production processing, batch jobs, job scheduling. And three, security administration, or access control — the people who grant and administer who has access to what.

[HOST]: Development, operations, security administration.

[EXPERT]: Exactly, and here's the direct analog to authorization, custody, and recordkeeping. A programmer who can also move their own code into production, and who can also administer security, is functionally in the same position as someone who authorizes, holds custody, and records — all at once. They could write malicious or erroneous code, deploy it themselves without anyone independent reviewing it, and then cover their tracks by adjusting logs or quietly changing who has access to notice.

[HOST]: [pauses] That's genuinely unsettling when you put it that way. Three unrelated-sounding job functions, but the risk is identical to the classic cash fraud example.

[EXPERT]: That's exactly why the exam tests this so heavily — it's testing whether you can recognize the same underlying principle wearing different clothes. Related version that shows up constantly in MCQs: a person who can both initiate or authorize a transaction AND modify the application code that processes that same transaction is a toxic combination. Same logic, different assets.

[HOST]: What about roles people might not think of right away — database administrators, network admins, help desk?

[EXPERT]: Good — this is where the exam tests whether you understand the principle versus just memorizing the triad. Database administrator, or DBA — often has broad, direct access to data, sometimes bypassing the application layer entirely. Not automatically toxic, but a meaningful risk, because a DBA with unrestricted, unmonitored access to change data directly can circumvent every application control from Episode 10 — edit checks, three-way match, all of it — just by touching the database directly. Network administrator — manages network infrastructure, a separate risk profile from application-level SoD, but still needs monitored access. Help desk — often has elevated troubleshooting access, like resetting passwords, which needs its own controls so it isn't abused to grant unauthorized access. Systems or business analyst — bridges business and IT, typically shouldn't have production deployment rights. Quality assurance, or QA, testing — should be independent of the developer who wrote the code being tested; same person writing and testing their own code loses the independent check testing is supposed to provide.

[HOST]: So it's less "memorize five job titles" and more "understand what access each carries, and whether it combines dangerously with something else."

[EXPERT]: Exactly right — and that's a perfect bridge into toxic combinations, the heart of today's episode.

[HOST]: Let's dig in. What exactly is a toxic combination?

[EXPERT]: A toxic combination is a specific pairing of access rights that, together, create unacceptable risk — even when each individual right, on its own, is completely reasonable. This is different from just "this person has too much access." It's "these two specific things, together, are dangerous."

[HOST]: Give me some concrete examples.

[EXPERT]: First, straight out of Episode 10's world of application controls: programmer access plus unsupervised production deployment access. Each one alone is fine — someone has to write code, someone has to deploy it. But together, with no independent review in between, you've eliminated the checkpoint that catches errors or malicious changes before they go live. [pauses] Second: the ability to create or modify a vendor master file, plus the ability to approve vendor payments. Classic fictitious-vendor fraud pattern — if I can add a vendor to the system AND approve payments to vendors, I can create a fake vendor and approve payments to it, with nobody else in the loop at any point. [pauses] Third, and this ties directly back to Episode 9: the ability to modify user access rights, combined with the ability to approve one's own access requests. That completely defeats the access provisioning workflow from Episode 9 — new access requests are supposed to go through an approval workflow on a least-privilege basis. If I can request access AND approve my own request, that workflow is theater. It looks like a control, but it isn't one.

[HOST]: [laughs] "It looks like a control, but it isn't one" — that should be printed on a poster in every audit department.

[EXPERT]: [laughs] Honestly, it should be. That's exactly why the exam loves scenario-based questions here — describe an access model in detail, and ask you to spot which combination, buried in that description, is the actual problem.

[HOST]: So what happens when a company genuinely can't achieve full separation? I'm thinking about a small business — three people running all of IT. You can't split "programmer," "operations," and "security administrator" into three different humans if you only employ three humans total.

[EXPERT]: This is one of the most practically important parts of today's material, and it's a very testable one — compensating controls. When full segregation of duties can't be achieved — and this is genuinely common in small IT shops — the auditor doesn't automatically call it a deficiency. Instead, we ask: is there a compensating control that adequately reduces the risk?

[HOST]: What counts as a compensating control here?

[EXPERT]: There's a well-established list. Supervisory review and approval — someone above the conflicting role reviews and signs off on changes, before or after the fact. Audit trails and logging, paired with independent review of those logs by someone outside the conflicting role. Exception reports — automatically generated reports of unusual activity, reviewed by an independent party. Restricted emergency access, sometimes called "break glass" access — normally locked down, used only in emergencies, fully logged, subject to mandatory after-the-fact review by someone independent. Mandatory job rotation — periodically moving people between roles so no one entrenches in a single conflicting position. Mandatory vacation policies — this one surprises people, but it's a classic fraud-detection control, because it forces someone else to sit in that seat, which is often when ongoing schemes get discovered. And independent reconciliation — someone outside the role reconciles outputs against an independent source.

[HOST]: That's a solid list. Is there an exam trap around compensating controls?

[EXPERT]: Big one. Candidates often assume that if a company doesn't have full three-way segregation, that's automatically a control deficiency, maybe even a material weakness. Not necessarily true. If a small company has one person who both develops and deploys code, but every deployment requires documented supervisory sign-off, plus there's an independent monthly log review — that's a legitimate compensating control structure. The exam wants you to recognize when residual risk has been adequately addressed, not just flag every overlap as broken.

[HOST]: Got it — so it's a judgment call, not an automatic red flag.

[EXPERT]: Exactly, and CPAs get paid to make exactly that judgment call.

[HOST]: How do you design an access model so this doesn't become a constant, ad hoc problem? You mentioned role-based access control — what is that?

[EXPERT]: Role-based access control, or RBAC, is the practical enforcement mechanism for everything we've just discussed. Under RBAC, access rights are assigned to defined roles that match a job function — say, "Accounts Payable Clerk" or "Application Developer" — and individuals are assigned to those roles. The individual doesn't get a custom pile of permissions assembled one at a time; they get the permission set that comes with their role.

[HOST]: How is that different from how a lot of companies actually do it?

[EXPERT]: The alternative is discretionary, ad hoc access assignment — a system owner just grants whatever access seems convenient in the moment. Over time, that kind of ad hoc granting accumulates: people pick up extra permissions from old projects, temporary assignments, one-off favors — and nobody's tracking whether those permissions, stacked together, create a toxic combination. That's basically how segregation of duties erodes silently over time. [pauses] Here's the part that really matters for audit purposes: RBAC makes segregation of duties auditable. Instead of an auditor reviewing every individual's accumulated, ad hoc access — which doesn't scale — the auditor can review the role definitions themselves for conflicting permissions. If the "Developer" role doesn't include production deployment rights, and the "Operations" role doesn't include code-modification rights, you've enforced segregation of duties structurally, at the design level, before you even look at a single person's account.

[HOST]: That's elegant — you're auditing the blueprint instead of every house built from it.

[EXPERT]: [laughs] I like that. And here's where it loops back to Episode 9. RBAC handles design — it defines the roles correctly up front. But people move between jobs, get promoted, pick up temporary assignments. So how do you know the role assignments are still correct six months later? That's the periodic access review from Episode 9 — recertification. Periodic access recertification — the manager or system owner attestation, typically quarterly or semi-annually — is the control that verifies RBAC role assignments remain appropriate over time. RBAC gets the design right; recertification confirms the design is still being followed operationally. Those two controls work together — reinforcing Episode 9's concepts, not replacing them.

[HOST]: What standards are actually cited here for exam purposes?

[EXPERT]: A few key references. AU-C Section 315 — Understanding the Entity and Its Environment and Assessing the Risks of Material Misstatement — requires the auditor to understand the entity's control environment, and segregation of duties is a core part of that, for audits of nonissuers. For integrated audits of issuers, PCAOB Auditing Standard AS 2201 requires the auditor to evaluate segregation of duties as part of the broader ITGC assessment from Episode 9. And you'll sometimes see COBIT referenced — the IT governance framework from ISACA, the Information Systems Audit and Control Association — which has control objectives addressing segregation of duties and access management.

[HOST]: Good, that connects nicely to the frameworks we've referenced in earlier episodes. Alright — let's do an MCQ.

[EXPERT]: Let's do it.

[HOST]: Here's the question. "Which of the following combinations of access rights represents the greatest segregation of duties risk in an IT environment? A) A network administrator who monitors network traffic and a help desk technician who resets passwords under a documented approval process. B) A database administrator with logged, monitored access to correct data errors, subject to independent review of the logs. C) A programmer who has the ability to modify application source code and also has unsupervised access to deploy that code directly into the production environment. D) A quality assurance tester who is organizationally independent of the developers whose code they test."

[EXPERT]: Let's eliminate. [pauses] Option A — normal, monitored, controlled activity, no toxic combination. Eliminate. Option B — DBA with broad access, but logged and independently reviewed — exactly the compensating-control structure we just described. Not a violation once the compensating control is in place. Eliminate. Option D — QA tester organizationally independent of developers is the correct design, the control working properly, not a risk. Eliminate. [pauses] That leaves C — a programmer who can modify source code AND deploy it to production unsupervised, with no independent review step in between. That's the textbook toxic combination. The answer is C.

[HOST]: Three of the four options actually described controls working correctly, and only one described a real violation.

[EXPERT]: Very deliberate on the exam's part — they want to see if you can tell "broad access with a compensating control" from "broad access with nothing catching it." Those look similar on the surface, but one has an independent check and one doesn't.

[HOST]: One more — the compensating controls angle. "A small company's IT department consists of two employees. One employee writes and tests all software changes and also deploys them to production. Which of the following would best serve as a compensating control? A) Requiring the employee to document their own changes in a personal log. B) Requiring the other IT employee to independently review and approve each production deployment before it occurs, with the review documented. C) Allowing the employee to continue as-is, since the company is too small to segregate duties. D) Eliminating the testing step to speed up deployments."

[EXPERT]: [pauses] Option A — a personal log kept by the same person who made the changes isn't independent of anything. Eliminate. Option C — accepting it because the company is small isn't a compensating control, it's the absence of one; small size doesn't excuse the auditor from looking for a mitigating control, it just means that control looks different than at a large company. Eliminate. Option D — eliminating testing removes an independent check entirely, making things worse. Eliminate. [pauses] That leaves B — the other IT employee independently reviewing and approving each deployment, documented. That's a real compensating control: an independent person, outside the conflicting role, reviewing before the risk materializes, with evidence an auditor can test later. The answer is B.

[HOST]: I like that these two questions worked together — one showed the toxic combination, the other showed what actually fixes it.

[EXPERT]: Exactly the pairing I wanted — recognize the problem, then recognize the real solution versus a fake one.

[HOST]: As we start wrapping up — give me the must-knows from today.

[EXPERT]: Four things. First: the classic IT incompatible-role triad is systems development, computer operations, and security administration — no one person should hold all three, and it directly maps to the traditional authorization, custody, recordkeeping triad. Second: toxic combinations are about pairings of access rights, not single permissions in isolation — always ask what a given right combines with. Third: when full segregation of duties can't be achieved, compensating controls — supervisory review, logging with independent review, exception reports, restricted emergency access, job rotation, mandatory vacation, independent reconciliation — can adequately address the residual risk, and the exam wants you to recognize a real compensating control versus a fake one. Fourth: role-based access control enforces segregation of duties at the design level and makes it auditable, and periodic access recertification from Episode 9 confirms that design stays correct over time.

[HOST]: Perfect summary. And what's next?

[EXPERT]: Episode 12 closes out this four-episode series, and it shifts focus in an important way. So far we've been designing controls — access lifecycles, application controls, segregation of duties. Episode 12 is about testing them: design effectiveness versus operating effectiveness, what test procedures an auditor actually performs, and how control deficiencies get classified once you find them. It maps to Gleim Study Unit 3.4.

[HOST]: So today we learned what a good control structure looks like, and next time we learn how an auditor proves it's actually working.

[EXPERT]: Exactly the right way to think about it.

[HOST]: Matilda, before we go — homework for our listeners?

[EXPERT]: Open Gleim and work through the Study Unit 3.3 MCQs. Focus on four themes: identifying incompatible IT role combinations, recognizing genuine toxic combinations versus access that's simply broad-but-monitored, distinguishing a real compensating control from something that only looks like one, and applying role-based access control concepts — including how it connects back to periodic access recertification from Episode 9. Nail those four, and Study Unit 3.3 is locked down.

[HOST]: Great advice. And listeners — the show notes have the comparison tables on incompatible role combinations and compensating controls, plus the cheat sheet with all the memory aids from today. We've also linked AU-C 315, PCAOB AS 2201, and the ISACA COBIT resources so you can see exactly where this is sourced. Until next time — remember, it's never about one bad permission, it's about what that permission combines with. See you in Episode 12!
