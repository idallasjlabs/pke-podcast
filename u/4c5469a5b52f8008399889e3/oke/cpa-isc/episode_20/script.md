# Episode 20: SOC Engagement Planning and Reporting

[HOST]: Welcome back to CPA ISC Exam Prep! I'm your host, and this is a special episode with Professor Matilda Reyes — the finale of our five-episode... wait, four-episode arc on SOC engagements. [laughs] Episodes 17 through 19 gave us SOC 1, SOC 2, and then SOC 3 plus the extended attestation family. Today we close it out.

[EXPERT]: [laughs] Four episodes, and I promise this one ties everything together. So far we've talked about SOC reports from the outside — what they ARE, who reads them, what's in them. Today, we flip to the other side of the desk. We're going to talk about how a practitioner actually plans and executes one of these engagements, and how the reporting mechanics work.

[HOST]: I like that framing — we've been the reader so far, now we're the practitioner. Where does the practitioner's work actually start?

[EXPERT]: It starts with planning, and the very first, most consequential decision is scoping the system description.

[HOST]: What does "scoping" mean exactly?

[EXPERT]: Every SOC engagement is built around management's description of the service organization's system — that includes the infrastructure, the software, the people, the procedures, and the data involved. Scoping is the practitioner's determination, working with management, of exactly what falls inside the boundaries of that description, and — for a Type 2 engagement — over what period.

[HOST]: So if the description leaves something out, does that create a problem?

[EXPERT]: It absolutely can, and here's why this matters so much: whatever is scoped INTO the system description is what a report reader — a user auditor, a risk manager, whoever — can actually rely on. If something relevant is scoped OUT, that's a gap the reader needs to know about and address some other way. That's exactly why this leads us into subservice organizations, which is one of the most heavily tested concepts in this unit.

[HOST]: Let's dig into that. What's a subservice organization?

[EXPERT]: A subservice organization is a third party that the SERVICE organization itself relies on to perform functions relevant to the system being reported on. Classic example: a payroll processor — our recurring example from this series — might not run its own data centers. Instead, it uses a separate cloud infrastructure provider to host its systems. That infrastructure provider is a subservice organization.

[HOST]: So it's like a vendor's vendor.

[EXPERT]: Exactly. And here's where it gets interesting for reporting purposes: there are two ways to handle a subservice organization in the system description. The first is the carve-out method. Under the carve-out method, the subservice organization's controls are EXCLUDED from the description and from the practitioner's testing entirely. But — and this is important — the description still identifies the control objectives that are expected to be achieved by the subservice organization.

[HOST]: So it's almost like... a CUEC, but owed by another company instead of the user entity?

[EXPERT]: That's a fantastic way to think about it, and I haven't heard a candidate frame it that way before — you should be proud of that connection! [laughs] Just like a complementary user entity control identifies something the user entity needs to have in place that the report doesn't cover, a carved-out subservice organization identifies control objectives that THAT third party needs to satisfy, which the report also doesn't cover. In both cases, the reader has to go get assurance about that piece somewhere else — often by requesting the subservice organization's own separate SOC report.

[HOST]: And the other method?

[EXPERT]: The inclusive method. Under the inclusive method, the subservice organization's controls ARE included within the system description, and the practitioner actually tests them — either by testing directly at the subservice organization, or by obtaining and relying on the subservice organization's own SOC report as part of the audit evidence.

[HOST]: So carve-out means "go look elsewhere," and inclusive means "already handled, it's baked into this report"?

[EXPERT]: Exactly right. And on the exam, if a scenario describes a system description that lists control objectives for a data center provider WITHOUT describing any testing performed over that provider, that's carve-out. If the description details specific tests performed at the data center provider and their results, that's inclusive.

[HOST]: That's a really clean signal to watch for. Now, let's talk about management's role in all this. You mentioned a "written assertion" earlier — what is that?

[EXPERT]: Management's written assertion is a required component of every SOC engagement — SOC 1 or SOC 2, Type 1 or Type 2. It's management's own written statement asserting that the system description is fairly presented, that the controls were suitably designed to achieve their objectives, and — for a Type 2 engagement — that the controls operated effectively throughout the period.

[HOST]: So the practitioner isn't just independently declaring an opinion out of nowhere — they're opining ON management's assertion?

[EXPERT]: Precisely, and that's a subtle but testable point. The practitioner's opinion is formed in reference to management's assertion. If management's assertion is missing, incomplete, or unsupported, that's a fundamental problem for the whole engagement — the practitioner literally has nothing to opine on.

[HOST]: Okay, so once the practitioner completes testing, what determines whether the final opinion is clean or not?

[EXPERT]: This is where we bring together everything from the whole series — the opinion types. There are three. First, an unqualified opinion — sometimes called unmodified — means there are no material exceptions. The description is fairly presented, the controls are suitably designed, and for Type 2, they operated effectively. This is the "clean" opinion.

[HOST]: And when it's not clean?

[EXPERT]: Second, a qualified opinion. This means one or more MATERIAL exceptions exist, but they're not pervasive — meaning they're limited to a specific area and don't undermine the report as a whole. The practitioner modifies the opinion to describe exactly what the exception is and where it applies, but the rest of the report can still be relied upon.

[HOST]: So it's like a asterisk on an otherwise usable report.

[EXPERT]: That's a great way to put it. And third, an adverse opinion — this is the most severe outcome. It means the exceptions are so pervasive or so significant that the controls are NOT fairly presented, or did NOT operate effectively, taken as a whole. At that point, the practitioner is saying the report's conclusions can't be relied upon in a meaningful way.

[HOST]: So the spectrum runs from clean, to "clean with a specific caveat," to "don't rely on this."

[EXPERT]: Exactly — unqualified, qualified, adverse. And here's the key discriminator the exam tests constantly: is the exception isolated to one control objective, or is it widespread across most or all of them? Isolated and non-pervasive points to qualified. Widespread and pervasive points to adverse.

[HOST]: Let's put all of this together with a full practice question, since this feels like it pulls from the whole series.

[EXPERT]: Perfect way to close it out. Here's the scenario. "During a SOC 1 Type 2 examination, the service auditor identifies that one specific control — the reconciliation of a suspense account — did not operate effectively for two months out of the twelve-month period under examination. All other control objectives across the system were tested and found to be operating effectively throughout the period. The system description also identifies a cloud infrastructure subservice organization, whose controls are excluded from the description and from the service auditor's testing, with the description instead listing the control objectives expected to be met by that provider. Which of the following statements is most accurate? A) The service auditor should issue an adverse opinion because a subservice organization's controls were excluded from testing. B) The subservice organization is being reported under the inclusive method, so no further user auditor action is needed regarding it. C) The service auditor should likely issue a qualified opinion addressing the suspense account reconciliation exception, and the subservice organization is being handled under the carve-out method. D) Because management's written assertion was not mentioned in the scenario, the service auditor cannot form any opinion."

[HOST]: Let me work through this. Option A says adverse opinion just because a subservice organization was excluded — but you just explained that excluding a subservice organization is a valid, normal method of reporting, the carve-out method. That doesn't automatically mean an adverse opinion.

[EXPERT]: Exactly right — eliminate A. Using the carve-out method is a legitimate, common reporting choice; it doesn't by itself trigger an adverse opinion.

[HOST]: Option B calls this the inclusive method — but the scenario explicitly says the subservice organization's controls were "excluded from the description and from the service auditor's testing," with control objectives just listed. That's the definition of carve-out, not inclusive.

[EXPERT]: Correct, eliminate B — that's a direct misapplication of the terminology.

[HOST]: Option D says no opinion can be formed because management's assertion wasn't explicitly mentioned — that feels like it's reading too much into an omission. The scenario just didn't mention it, which isn't the same as saying it doesn't exist.

[EXPERT]: Right, eliminate D. The exam won't expect you to invalidate an entire scenario because one background fact wasn't restated — you evaluate the facts you're given.

[HOST]: Which leaves C — a qualified opinion for the suspense account exception, and carve-out method for the subservice organization.

[EXPERT]: That's correct, C is the answer. The exception here — two months of ineffective operation for one specific control — is isolated to a single control objective, not pervasive across the system. That points to a qualified opinion, not adverse. And the subservice organization's treatment matches the carve-out method definition exactly: excluded from testing, with control objectives listed for the reader to separately address.

[HOST]: That question really required tracking two separate concepts at once — the opinion type AND the subservice organization method — and not letting either one distract from the other.

[EXPERT]: Exactly the kind of integrated, multi-concept scenario the ISC exam builds once you're past the introductory material. You've now got all four episodes of this series working together in one question.

[HOST]: Let's wrap up the series. What are the big three takeaways from today?

[EXPERT]: First: scoping the system description is the practitioner's foundational planning decision — it determines exactly what a report reader can rely on. Second: subservice organizations are handled via the carve-out method — excluded, with control objectives listed for separate assurance — or the inclusive method — tested and folded directly into the report. Third: opinions run unqualified, for no material exceptions; qualified, for isolated, non-pervasive exceptions; and adverse, for pervasive or highly significant exceptions — and that opinion is always formed in reference to management's written assertion.

[HOST]: Scoping, carve-out versus inclusive, and the three opinion types. That's a strong close to the series. Before we look ahead, can we do a quick victory lap across Episodes 17 through 20?

[EXPERT]: Absolutely. We started with SOC 1 — controls relevant to internal control over financial reporting, governed by AT-C 320, with the Type 1 versus Type 2 distinction and complementary user entity controls. Then SOC 2 — the five Trust Services Criteria, with security as the mandatory baseline, governed by the general AT-C 105 and 205 framework. Then SOC 3 and the extended family — general-use reporting, plus SOC for Cybersecurity and SOC for Supply Chain stepping well beyond the traditional service-organization model. And today, the planning and reporting mechanics that make all of it work — scoping, subservice organizations, management's assertion, and opinion formation.

[HOST]: That's the whole SOC universe. What's next for our listeners?

[EXPERT]: We're moving into an entirely new series. Episode 21 kicks off with Data Governance Frameworks and Data Quality — a shift from third-party assurance engagements toward how organizations govern and manage the quality of their OWN data internally. It maps to Gleim Study Unit 6.1, and honestly, a lot of the discipline we just built around system descriptions and control objectives is going to echo in how you think about data governance roles and frameworks.

[HOST]: That's a great connection to leave on. Homework before we close out Series 5?

[EXPERT]: Open Gleim and work through Study Unit 5.4's multiple-choice questions. Focus on four themes: the practitioner's scoping responsibilities, carve-out versus inclusive method for subservice organizations, the components of management's written assertion, and determining the correct opinion type — unqualified, qualified, or adverse — from a described set of exceptions.

[HOST]: Fantastic. And listeners, if you've made it through all four episodes of this series, you now have a genuinely complete picture of the SOC reporting universe — something a lot of practicing CPAs don't have as clearly organized as you do right now. The show notes have links to the AICPA's SOC 1 guide, AT-C 320 and 205, and this episode's cheat sheet with the full comparison tables spanning the whole series. Until next time, remember — scope it right, know your method, and match the opinion to the pervasiveness of the exception. See you in Episode 21!

[EXPERT]: It's been a great series — thanks for having me, and good luck with Study Unit 5.4!
