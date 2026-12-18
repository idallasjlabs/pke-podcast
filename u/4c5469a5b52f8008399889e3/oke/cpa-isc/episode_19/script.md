# Episode 19: SOC 3 Reports and Other Attestation Engagements

[HOST]: Welcome back to CPA ISC Exam Prep! I'm your host, joined again by Professor Matilda Reyes. Last episode we covered SOC 2 and the Trust Services Criteria, and we ended on this idea that SOC 2 reports are restricted — only for specified parties who understand the system. Today I want to start with a problem that comes straight out of that restriction.

[EXPERT]: I love this setup, because it's such a real business problem. [laughs] Imagine you're a cloud vendor, and a prospective customer — someone who hasn't even signed a contract yet — visits your website and asks, "prove to me you take security seriously." You can't just hand them your SOC 2 report. It's restricted-use. It's also long, dense, and full of details you may not want floating around publicly.

[HOST]: So what do you do?

[EXPERT]: You get a SOC 3 report. That's exactly the gap it fills.

[HOST]: Okay, tell me what a SOC 3 report actually is.

[EXPERT]: Here's the key thing to understand, and it's a place candidates often get confused: a SOC 3 report is built on the SAME underlying examination as a SOC 2 report. The practitioner performs the same rigorous testing against the Trust Services Criteria. The SOC 3 report is not a lighter-weight examination — it's a lighter-weight REPORT.

[HOST]: Wait, say that again — the underlying work is the same, but the report looks different?

[EXPERT]: Exactly. Think of it like this: the practitioner does the full SOC 2 Type 2 level of work — detailed system description, description of tests performed, results of those tests. Then, for a SOC 3 report, all of that granular detail gets stripped out. What's left is a short-form report — usually just a few pages — that says, in effect, "based on our examination, the entity's controls were suitably designed and operated effectively to meet the security criterion" — without disclosing the sensitive details of the system or the specific test procedures.

[HOST]: So it's not "SOC 2 lite" in terms of rigor — it's "SOC 2 summarized" in terms of disclosure.

[EXPERT]: That's a perfect way to put it. And that's exactly the exam trap here — a wrong answer choice will often describe SOC 3 as providing "less assurance" or being a "reduced scope" examination. That's incorrect. The assurance and rigor are identical to the underlying SOC 2 engagement. The difference is purely in what gets published.

[HOST]: So when would a company actually want a SOC 3 instead of, or alongside, its SOC 2?

[EXPERT]: General marketing purposes. Trust pages on a company's public website. Responding to a basic security questionnaire from a prospect before any nondisclosure agreement is signed. Anywhere the audience is the general public rather than an informed, specific set of parties.

[HOST]: So if I had to boil down the exam rule here —

[EXPERT]: SOC 1 and SOC 2, restricted-use. SOC 3, general-use. Full stop. That single distinction resolves a huge number of exam questions in this unit.

[HOST]: Got it. Now, I understand there's even more beyond the traditional SOC 1, 2, 3 family. What else is out there?

[EXPERT]: This is where the ISC blueprint pushes into newer territory, and it's a great gap-fill area because candidates often only study SOC 1/2/3 and get blindsided by these. First: SOC for Cybersecurity.

[HOST]: How is that different from SOC 2? Doesn't SOC 2 already cover security?

[EXPERT]: Great question, and the difference is scope. SOC 2's security criterion examines the controls of a SPECIFIC system supporting a SPECIFIC service — like one cloud platform, or one data center. SOC for Cybersecurity examines something much bigger: the entity's ENTIRE cybersecurity risk management program, across the whole organization, evaluated against management's description of that program and a cybersecurity control framework.

[HOST]: So SOC 2 is "is this one system secure," and SOC for Cybersecurity is "is this whole company's cybersecurity approach sound"?

[EXPERT]: Exactly. And because it's evaluating an entity-wide program rather than one system's controls for one set of customers, SOC for Cybersecurity reports are general-use — designed for boards of directors, investors, business partners, insurers, anyone who wants a big-picture view of the organization's cybersecurity posture.

[HOST]: That's a meaningful scope jump. What about SOC for Supply Chain? That sounds like it's not even about IT.

[EXPERT]: You're exactly right, and that's the biggest conceptual leap in this unit. SOC for Supply Chain steps outside the IT-service-organization world entirely. It's an examination of an entity's system for producing, manufacturing, or distributing products — think of a company that manufactures automotive parts or medical devices. The report gives the entity's customers and business partners in the supply chain assurance about controls over production and distribution — things like quality control, traceability, and resilience to disruption.

[HOST]: So if SOC 1 is "financial reporting," SOC 2 is "one system's security and related criteria," SOC for Cybersecurity is "the whole company's cyber program," then SOC for Supply Chain is —

[EXPERT]: "The physical world — how do you make and move the product, and can your partners trust that process?" It's a completely different risk domain, but it uses the same overarching attestation methodology.

[HOST]: That's actually a good segue — what ties all of these together procedurally? Are they all governed by the same standard?

[EXPERT]: This is crucial, and I want to be precise here because the exam tests it precisely. All attestation engagements — SOC 1, SOC 2, SOC 3, SOC for Cybersecurity, SOC for Supply Chain — sit under the overarching Statements on Standards for Attestation Engagements, the SSAE framework, codified as AT-C sections. AT-C Section 105 lays out concepts common to ALL attestation engagements — things like the practitioner's need for independence and suitable criteria. AT-C Section 205 governs examination engagements specifically — the highest level of attestation assurance, comparable to an audit.

[HOST]: And AT-C 320, which we covered back in Episode 17?

[EXPERT]: Here's the exam-critical distinction: AT-C 320 is the ONLY one of these that's tied to one specific SOC report type — SOC 1. Every other engagement in the SOC family — SOC 2, SOC 3, SOC for Cybersecurity, SOC for Supply Chain — is performed as a general examination engagement under AT-C 105 and AT-C 205, just applied to different suitable criteria. SOC 2 and SOC 3 use the Trust Services Criteria. SOC for Cybersecurity uses the AICPA's cybersecurity risk management framework as its criteria. SOC for Supply Chain uses its own supply-chain-specific criteria.

[HOST]: So if an exam question asks which AT-C section governs a SOC 2 engagement —

[EXPERT]: The answer is AT-C 105 and 205 — NOT AT-C 320. If a wrong answer choice says AT-C 320 governs SOC 2, that's the classic trap, because candidates remember "AT-C 320 equals SOC" without remembering it's specific to SOC 1's ICFR focus.

[HOST]: That's a subtle but really important distinction. Let's lock it in with a full practice question.

[EXPERT]: Let's do it.

[HOST]: Here's the scenario. "A manufacturer of electronic components wants to provide its supply chain partners — including original equipment manufacturers that use its components — with independent assurance over the controls in its production and distribution processes, including quality control and traceability. Which of the following attestation engagements would be most appropriate? A) A SOC 1 Type 2 report, because production affects the manufacturer's cost of goods sold. B) A SOC 2 report addressing the processing integrity Trust Services Criterion. C) A SOC for Supply Chain report. D) A SOC 3 report summarizing the manufacturer's cybersecurity controls."

[HOST]: Let me think through this. Option A cites SOC 1 because production "affects cost of goods sold" — but that feels like the same trap from last episode, where something touching financial statements doesn't automatically make it a SOC 1 engagement.

[EXPERT]: Exactly right — eliminate A. The scenario describes assurance over production and distribution processes for supply chain partners, not assurance for a financial statement auditor about ICFR.

[HOST]: Option B says SOC 2 addressing processing integrity — that's tempting, because processing integrity did sound related to whether a system's processing is complete and accurate. But this isn't really about an IT system or service organization — it's about physical manufacturing and distribution.

[EXPERT]: Correct, eliminate B. SOC 2's Trust Services Criteria are built around IT systems and service organizations. Physical production and distribution processes fall outside that scope — that's precisely why SOC for Supply Chain exists as its own framework.

[HOST]: Option D says SOC 3 summarizing cybersecurity controls — but the scenario never mentions cybersecurity at all; it's about quality control and traceability in manufacturing.

[EXPERT]: Right, eliminate D — wrong subject matter entirely.

[HOST]: Which leaves C — a SOC for Supply Chain report.

[EXPERT]: Correct! C is the answer. This scenario is a textbook description of SOC for Supply Chain's purpose: assurance for supply chain partners over an entity's production and distribution system controls.

[HOST]: That question really tested whether I could recognize when a scenario has stepped outside the traditional IT-service-organization world entirely.

[EXPERT]: Exactly — and that's the whole point of this gap-fill episode. Candidates study SOC 1 and SOC 2 heavily because they're the "classic" engagements, but then get caught off guard by SOC 3's general-use nature or by SOC for Cybersecurity and SOC for Supply Chain showing up in a scenario they don't recognize.

[HOST]: Let's wrap up with the big three takeaways.

[EXPERT]: First: SOC 3 is a general-use report built on the same rigorous underlying examination as SOC 2 — it's less detailed in disclosure, not less rigorous in testing. Second: SOC for Cybersecurity examines an entity's entire cybersecurity risk management program, not just one system, and is general-use. Third: SOC for Supply Chain steps outside IT entirely to examine production and distribution systems for supply chain assurance — and all of these, except SOC 1, are governed by the general attestation standards in AT-C 105 and AT-C 205, applying different suitable criteria.

[HOST]: General-use SOC 3, entity-wide SOC for Cybersecurity, physical-world SOC for Supply Chain, and AT-C 105/205 as the common thread. Got it. What's next?

[EXPERT]: Episode 20 wraps up Series 5 with SOC engagement planning and reporting — how a practitioner actually scopes a SOC engagement, what subservice organizations are and the carve-out versus inclusive method of handling them, the components of management's written assertion, and the different opinion types a SOC report can carry. That's Gleim Study Unit 5.4.

[HOST]: Perfect. And homework before we close out?

[EXPERT]: Open Gleim and work through Study Unit 5.3's multiple-choice questions. Focus on three themes: SOC 3 versus SOC 2 in terms of content and distribution — not rigor, correctly discriminating SOC for Cybersecurity's entity-wide scope from SOC 2's system-specific scope, and recognizing SOC for Supply Chain scenarios when they step outside the traditional IT-service-organization world.

[HOST]: Great homework. Listeners, the show notes have links to the AICPA's SOC 3, SOC for Cybersecurity, and SOC for Supply Chain overviews, plus AT-C 105 and 205. Until next time, remember — SOC 3 isn't "SOC 2 lite," it's "SOC 2 summarized." See you in Episode 20!

[EXPERT]: Thanks, everyone — see you next time!
