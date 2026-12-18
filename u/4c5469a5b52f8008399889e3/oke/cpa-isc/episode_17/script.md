# Episode 17: SOC 1 Engagements — ICFR-Relevant Controls

[HOST]: Welcome back to CPA ISC Exam Prep, the podcast that's your study companion for the Information Systems and Controls section of the CPA exam. I'm your host, and joining me today, as always, is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, now a full-time CPA exam tutor. Professor Reyes, welcome back.

[EXPERT]: Great to be here! [laughs] And I have to say, this is a fun one to kick off, because we're closing out one chapter of the ISC blueprint and opening a whole new one.

[HOST]: That's right — last episode, Episode 16, we wrapped up Series 4 by covering privacy regulations: the General Data Protection Regulation, or GDPR, the California Consumer Privacy Act, or CCPA, and data subject rights. That was a lot of legal and regulatory ground.

[EXPERT]: It was! And I want listeners to notice the shift we're making today. Privacy regulation is about what the law requires an organization to do with data. Starting today, we're moving into Series 5, where the question becomes: how does anyone outside that organization get independent assurance that its controls actually work? That's the world of Service Organization Control reports — SOC reports — and it's a massive part of the ISC blueprint.

[HOST]: SOC reports. I feel like I hear that acronym constantly in the business world, but I've never actually understood what's inside one. So let's start basic. What problem are we solving here?

[EXPERT]: Perfect place to start. [pauses] Here's the scenario. Imagine you're the CPA auditing a mid-size manufacturing company's financial statements. That company doesn't run its own payroll — they outsource it to a payroll processor. Now, as the auditor, you need to get comfortable that payroll expense and the related liabilities are fairly stated. But you don't have the authority to walk into the payroll processor's data center and start testing their controls directly.

[HOST]: Right, because they're not your client.

[EXPERT]: Exactly. So how do you get assurance over controls you can't directly examine? That's exactly what a SOC 1 report solves. The payroll processor — we call that the service organization — hires its own CPA firm to examine its controls and issue a report. That report is then made available to the payroll processor's customers, and to those customers' auditors.

[HOST]: So there's a whole chain of relationships here. Can you lay out who's who?

[EXPERT]: There are three parties, and the exam loves testing whether you can keep them straight. First, the service organization — that's the payroll processor, the one being examined. Second, the service auditor — the CPA firm the service organization hires to examine and report on its own controls. And third, the user auditor — that's you, auditing the user entity, which is the manufacturing company that outsourced its payroll.

[HOST]: Service organization, service auditor, user auditor, user entity. Four terms, but really three relationships.

[EXPERT]: Exactly right. And I want to plant a flag on the standard that governs all of this, because the exam will absolutely test the citation. SOC 1 engagements are governed by the Statement on Standards for Attestation Engagements Number 18 — SSAE 18 — which is codified in the AICPA's attestation standards as AT-C Section 320. Its full title is "Reporting on an Examination of Controls at a Service Organization Relevant to User Entities' Internal Control Over Financial Reporting." That last phrase is the whole ballgame.

[HOST]: "Relevant to User Entities' Internal Control Over Financial Reporting." So SOC 1 is specifically about financial reporting controls?

[EXPERT]: That's the defining boundary of SOC 1, and it's the single most important thing to remember today, because next episode we're going to cover SOC 2, and SOC 2 covers completely different ground — security, availability, that kind of thing. If you remember nothing else: SOC 1 equals ICFR. Internal Control over Financial Reporting. If a scenario mentions financial statement assertions, transaction processing, the general ledger, or anything that flows into the financial statements, your brain should go straight to SOC 1.

[HOST]: Got it. ICFR is the anchor. Now, I've also heard about "Type 1" and "Type 2" reports. What's that about?

[EXPERT]: This is the second most-tested concept in this unit, so let's slow down. A Type 1 report addresses two things: whether the service organization's description of its system is fairly presented, and whether the controls were suitably designed — as of a specific date. Think of it as a snapshot. "As of December 31st, these controls were designed appropriately to meet their objectives."

[HOST]: So Type 1 is a moment in time.

[EXPERT]: Exactly — a point-in-time opinion on design only. Now, a Type 2 report addresses the same two things — fair presentation of the description and suitability of design — but it ALSO addresses operating effectiveness, and it covers a period of time rather than a single date. Typically that period is a minimum of six months, often a full twelve.

[HOST]: So Type 2 is saying, "not only were these controls designed well, they actually worked, consistently, over months"?

[EXPERT]: Precisely. And here's why that distinction matters so much to you as the user auditor: a Type 1 report tells you controls look good on paper. A Type 2 report tells you they actually functioned as intended. If you're relying on a service organization's controls as audit evidence to reduce your control risk assessment, a Type 1 report alone generally isn't going to cut it — you need evidence about operating effectiveness, which only a Type 2 report provides.

[HOST]: So if I saw an exam question that said, "the user auditor wants evidence that controls operated effectively throughout the year," and the choices included Type 1 and Type 2 —

[EXPERT]: Type 2, every time. "Operated effectively throughout the year" is a direct signal — operating effectiveness, period of time. Whereas if the question says "as of a specific date" or "point in time," that's Type 1.

[HOST]: That's a clean rule of thumb. Okay, now I want to ask about a term you used a minute ago — complementary user entity controls. What are those?

[EXPERT]: CUECs — I love this topic because it trips up so many candidates, and it's genuinely important in practice, not just on the exam. [pauses] Here's the concept: the service organization's system description will often say, in effect, "our controls are designed assuming the user entity does certain things on their end." Those assumed controls are the complementary user entity controls.

[HOST]: Can you give me a concrete example?

[EXPERT]: Absolutely. Back to our payroll processor. The payroll processor has controls to ensure payroll is calculated accurately once they receive the data. But their system description will typically say something like, "user entities are expected to review and approve payroll registers for accuracy and completeness before submission, and to promptly notify the service organization of terminated employees." Those are CUECs — controls the user entity, not the service organization, needs to have in place.

[HOST]: So if my audit client — the manufacturing company — never actually reviews those payroll registers before they're submitted...

[EXPERT]: Then there's a gap in the overall control environment, even if the payroll processor's own controls are functioning perfectly. And here's the critical exam point: the SOC 1 report gives you zero assurance over the CUECs. The service auditor doesn't test them — they can't, because those controls live at the user entity, not at the service organization. It is entirely the user auditor's responsibility to identify the CUECs listed in the SOC 1 report and test them directly at the client.

[HOST]: So the SOC 1 report is really only half the picture.

[EXPERT]: Exactly — and that's a favorite exam trap. A question might describe a SOC 1 report with a completely clean opinion, no exceptions, and then ask, "has the user auditor obtained sufficient evidence about the design and operation of controls over payroll?" And the trap answer is "yes" — but the correct answer is "no, not without also testing the CUECs at the user entity."

[HOST]: That's sneaky. The report can be perfect and you can still be missing something.

[EXPERT]: [laughs] Welcome to auditing. Now, let's talk about how a user auditor actually uses a SOC 1 report once they have it in hand, because this is a process, not just a document review.

[HOST]: Walk me through it.

[EXPERT]: Step one: evaluate the service auditor's professional competence and independence — same as you'd evaluate any other auditor's work you're relying on. Step two: read the report and evaluate its scope. Does it cover the specific processes and controls relevant to your audit? Step three: check the time period. Does the report period align with your audit period, or is there a gap?

[HOST]: What happens if there's a gap?

[EXPERT]: That's where a bridge letter — sometimes called a gap letter — comes in. If the SOC 1 report period ends before your audit date, you can request a bridge letter from the service organization addressing whether any significant changes occurred in the intervening period. It's not a substitute for the SOC 1 report itself, but it helps you assess whether the conclusions in the report still hold.

[HOST]: And step four?

[EXPERT]: Step four: identify and test the CUECs at your own client, which we just covered. And step five — this one we'll dig into more in Episode 20 — consider whether the service organization itself relies on other outsourced providers, called subservice organizations, and whether the SOC 1 report includes or excludes those subservice organizations' controls.

[HOST]: That's a lot of moving parts for what sounded, at the start of this episode, like a simple concept.

[EXPERT]: [laughs] It is a lot — but it's also exactly the kind of layered, scenario-based thinking the ISC exam rewards. Let's put it into practice. I want to walk through a full multiple-choice question together.

[HOST]: Let's do it.

[EXPERT]: Here's the scenario. "A user auditor is auditing a company that outsources its billing and cash receipts processing to a service organization. The user auditor obtains a SOC 1 report covering the service organization's controls for the twelve-month period ended October 31st. The report indicates the controls were suitably designed and operated effectively throughout the period, with no exceptions noted. Which of the following is most accurate regarding the user auditor's use of this report? A) The user auditor may conclude that internal control over billing and cash receipts is effective without further procedures. B) The user auditor should identify and test any complementary user entity controls described in the report. C) The report provides assurance over all controls relevant to the client's financial statements, including controls at any subservice organizations. D) Because the report is a Type 2 report, no consideration of the report's coverage period relative to the audit period is necessary."

[HOST]: Okay, let me work through this. Option A says no further procedures are necessary — that feels wrong immediately, because we just spent ten minutes talking about how the SOC 1 report is only half the picture.

[EXPERT]: Good instinct — eliminate A. The user auditor still has responsibilities beyond just reading the report.

[HOST]: Option C says the report covers "all controls relevant to the client's financial statements, including controls at any subservice organizations." That also sounds too broad — didn't you say the report might exclude subservice organizations depending on how it's written?

[EXPERT]: Exactly right, eliminate C. Whether subservice organization controls are included or excluded depends on whether the report uses the "inclusive method" or the "carve-out method" — something we'll unpack fully in Episode 20 — but the key point now is that you can't just assume blanket coverage.

[HOST]: And Option D says because it's a Type 2 report, the coverage period doesn't matter. That contradicts what you told me about bridge letters — the period absolutely matters, even for a Type 2 report.

[EXPERT]: Correct, eliminate D. The report ends October 31st — if the audit is being finalized in, say, February, that's a three-month gap the user auditor needs to think about, possibly with a bridge letter.

[HOST]: Which leaves B — the user auditor should identify and test any complementary user entity controls described in the report.

[EXPERT]: That's the answer. B is correct. No matter how clean the SOC 1 report is, the CUECs are never covered by it, and the user auditor always retains responsibility for testing them at the client. See how every wrong answer represented a real misunderstanding candidates commonly have?

[HOST]: I do. Each one felt plausible until you unpacked it. That's a great model for how to break these questions down on exam day.

[EXPERT]: That's the goal. Eliminate based on what the SOC 1 report does NOT do, and you'll usually find the right answer is the one acknowledging the user auditor's remaining responsibilities.

[HOST]: Let's bring this home. What are the absolute must-knows from today?

[EXPERT]: Three things. First: SOC 1 reports are specifically about controls relevant to internal control over financial reporting — governed by AT-C Section 320 under SSAE 18. Second: Type 1 addresses design as of a point in time; Type 2 addresses design AND operating effectiveness over a period. Third: complementary user entity controls are never covered by the SOC 1 report itself — the user auditor must independently identify and test them at the client.

[HOST]: ICFR, Type 1 versus Type 2, and CUECs are the user auditor's job. Got it. What's coming up next?

[EXPERT]: Episode 18 takes us from SOC 1's narrow financial-reporting focus into SOC 2 territory — the Trust Services Criteria: security, availability, processing integrity, confidentiality, and privacy. It maps to Gleim Study Unit 5.2, so if you want to read ahead, that's where to look.

[HOST]: Perfect. And before we close out, homework for our listeners?

[EXPERT]: Open Gleim and work through the Study Unit 5.1 multiple-choice questions. Focus on three themes: distinguishing Type 1 from Type 2 language in question stems, identifying complementary user entity controls in a system description, and walking through the user auditor's reliance checklist — competence and independence of the service auditor, scope, time period, and CUECs.

[HOST]: Great advice as always. Listeners, the show notes have links to the AT-C 320 standard, the AICPA's SOC report overview, and this episode's cheat sheet with the full comparison tables. Until next time, remember — SOC 1 is about ICFR, and the report is only half the story. See you in Episode 18!

[EXPERT]: Thanks, everyone — see you next time!
