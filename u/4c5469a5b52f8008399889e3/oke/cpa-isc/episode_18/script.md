# Episode 18: SOC 2 Engagements — Trust Services Criteria

[HOST]: Welcome back to CPA ISC Exam Prep! I'm your host, and Professor Matilda Reyes is back with me for Episode 18. Last time we covered SOC 1 reports and really drilled into that ICFR anchor — internal control over financial reporting. Professor Reyes, ready to build on that today?

[EXPERT]: Very ready! [laughs] And I want to start with a scenario that I think will make the SOC 1 versus SOC 2 distinction click immediately.

[HOST]: Let's hear it.

[EXPERT]: Picture a cloud storage company — something like a document management platform that law firms and hospitals use to store files. Their customers don't particularly care about the cloud provider's impact on financial statement line items, because the cloud provider isn't processing anything that flows into the general ledger. What the customers care about is: is my data secure? Is the platform available when I need it? Is my confidential client information protected?

[HOST]: Right, none of that is really about accounting.

[EXPERT]: Exactly — and that's precisely the gap SOC 2 fills. Where SOC 1 is laser-focused on internal control over financial reporting, SOC 2 is built around a completely different set of criteria called the Trust Services Criteria, or TSC.

[HOST]: Trust Services Criteria. Okay, break those down for me.

[EXPERT]: There are five of them, and I want you to really lock these in, because listing them accurately is a guaranteed win on multiple exam questions. Number one: security. Number two: availability. Number three: processing integrity. Number four: confidentiality. Number five: privacy.

[HOST]: Security, availability, processing integrity, confidentiality, privacy. Is there an order to these, or a hierarchy?

[EXPERT]: There absolutely is, and this is the single most important fact about SOC 2 for the exam: security is mandatory. Every single SOC 2 report — Type 1 or Type 2 — must include security. It's sometimes called the "common criteria" because it forms the foundation that the other four build on. The remaining four — availability, processing integrity, confidentiality, and privacy — are optional. The service organization selects which of those apply based on what's relevant to their operations and what their customers actually need assurance about.

[HOST]: So if I saw an exam question listing possible Trust Services Criteria combinations, and one of the answer choices didn't include security —

[EXPERT]: Automatically wrong. If security is missing from a proposed SOC 2 scope, that answer can't be correct. It's baked into every report.

[HOST]: Got it. Can you define the other four a bit more precisely? I want to make sure I'm not just memorizing words.

[EXPERT]: Of course. Availability means the system is operational and usable as committed or agreed — think uptime guarantees, disaster recovery capability. Processing integrity means system processing is complete, valid, accurate, timely, and authorized — this one's actually got some conceptual overlap with SOC 1's ICFR focus, but here it's about the system's processing generally, not specifically financial reporting.

[HOST]: That's a subtle distinction. Processing integrity sounds like it could bleed into SOC 1 territory.

[EXPERT]: It can feel that way, and the exam does test that nuance. The difference is purpose and framing: SOC 1's processing-related controls are examined specifically because they're relevant to a user entity's financial statements. SOC 2's processing integrity criterion is about whether the system does what it's supposed to do, full stop — regardless of whether that processing happens to touch financial reporting.

[HOST]: Okay, that helps. What about confidentiality and privacy? Those sound similar to me.

[EXPERT]: They're commonly confused, so let's be precise. Confidentiality is about protecting information that's been designated as confidential — trade secrets, proprietary business plans, non-public data — regardless of whether it's personal information about an individual. Privacy specifically addresses personal information — how it's collected, used, retained, disclosed, and disposed of, in conformity with the entity's privacy notice and commitments.

[HOST]: So confidentiality is broader — any sensitive information — and privacy is specifically about personal data.

[EXPERT]: Exactly. And privacy connects right back to what we covered in Episode 16 — GDPR, CCPA — this is where those legal concepts show up inside an attestation framework rather than a legal compliance framework.

[HOST]: That's a nice thread tying the series together. Now, structurally, does SOC 2 have the same Type 1 and Type 2 distinction we covered for SOC 1?

[EXPERT]: It does, and the logic is identical — just applied to a different subject matter. A SOC 2 Type 1 report addresses the fair presentation of the system description and the suitability of control design against the relevant Trust Services Criteria, as of a specific date. A SOC 2 Type 2 report addresses all of that PLUS operating effectiveness, over a period of time — typically a minimum of six months.

[HOST]: So same structure as SOC 1 — point in time versus period of time — just now measured against the Trust Services Criteria instead of ICFR.

[EXPERT]: Exactly right. And just like SOC 1, Type 2 gives far more audit and assurance value because it demonstrates the controls actually worked over time, not just that they were designed well on a given day.

[HOST]: Now, who actually gets to see a SOC 2 report? Is it public?

[EXPERT]: No, and this is another commonly tested point. SOC 2 reports are restricted-use reports. They're intended for management of the service organization, existing user entities — meaning current customers who use the system being reported on — and other specified parties who have sufficient knowledge and understanding of the system and the criteria to make effective use of the report. Think security officers, risk management teams, or procurement teams doing vendor due diligence.

[HOST]: So it's not something a service organization would post on their public website for marketing purposes?

[EXPERT]: Correct — that's actually a great setup for next episode, because that's exactly what SOC 3 reports are for. SOC 3 is the general-use cousin of SOC 2 — same underlying Trust Services Criteria, but written for public consumption without the sensitive testing detail. We'll dig into that fully in Episode 19.

[HOST]: Can't wait. Let's talk about something practical — since we've now covered both SOC 1 and SOC 2, how does a candidate quickly tell which one applies in a scenario?

[EXPERT]: Great question, and here's my rule of thumb: if the scenario talks about a service organization's controls that are relevant to a user entity's financial statements — transaction processing, account balances, financial statement assertions — think SOC 1. If the scenario talks about security, uptime, data protection, confidential information, or personal data handling — think SOC 2.

[HOST]: And is it possible a company needs both?

[EXPERT]: Absolutely, and this happens all the time in practice. Take a payroll processor again — the same company from Episode 17. If their customers' auditors need assurance over financial-reporting-relevant controls, they need a SOC 1. But if that same payroll processor also wants to reassure customers' IT security teams and procurement departments about how well they protect data, they'd separately commission a SOC 2. Same company, two different reports, two different purposes, two different audiences.

[HOST]: That really clarifies it — it's not "which one does this company get," it's "which one answers this particular question."

[EXPERT]: Exactly. Let's put this into practice with a full multiple-choice question.

[HOST]: Let's do it.

[EXPERT]: Here's the scenario. "A cloud-based human resources software vendor engages a CPA firm to examine its controls over the security and availability of its platform for the twelve-month period ended June 30th. The report is intended for the vendor's existing customers and their internal risk management teams, who have sufficient knowledge of the system to interpret the results. Which of the following best describes the report being issued? A) A SOC 1 Type 2 report, because the vendor processes human resources data that ultimately affects payroll expense. B) A SOC 3 report, because it is intended for general public distribution. C) A SOC 2 Type 2 report, addressing the security and availability Trust Services Criteria over the twelve-month period. D) A SOC 1 Type 1 report, because the engagement addresses a point in time."

[HOST]: Let me work through this. Option A cites SOC 1 because HR data "ultimately affects payroll expense." That feels like a trap — the engagement described is about security and availability, not financial reporting controls.

[EXPERT]: Exactly right — eliminate A. The described criteria, security and availability, are Trust Services Criteria, not ICFR-relevant controls. The fact that HR data might eventually touch payroll doesn't make this a SOC 1 engagement; the report's actual subject matter is what determines the report type.

[HOST]: Option B says SOC 3 because it's for "general public distribution" — but the scenario explicitly says it's for existing customers and their risk management teams, which sounds like specified parties, not the general public.

[EXPERT]: Correct, eliminate B. That's the restricted-use audience definition for SOC 2, not the general-use audience for SOC 3.

[HOST]: Option D says SOC 1 Type 1 because it addresses "a point in time" — but the scenario says "twelve-month period," which is period of time, not point in time. And it's still SOC 1, which we already ruled out.

[EXPERT]: Exactly — eliminate D on two grounds. Wrong report type and wrong timeframe language.

[HOST]: Which leaves C — a SOC 2 Type 2 report addressing security and availability over the twelve-month period.

[EXPERT]: That's correct. C is the answer. Security and availability are Trust Services Criteria, the twelve-month period signals Type 2, and the restricted audience of existing customers and their risk teams matches the SOC 2 restricted-use profile perfectly.

[HOST]: That question really forced me to check multiple signals at once — the criteria named, the timeframe, and the audience.

[EXPERT]: That's exactly how ISC scenario questions are built. They stack two or three signals, and you need to confirm all of them point the same direction before you commit to an answer.

[HOST]: Let's wrap up with the must-knows. What are the big three from today?

[EXPERT]: First: the five Trust Services Criteria are security, availability, processing integrity, confidentiality, and privacy — and security is mandatory in every SOC 2 report; the rest are selected based on relevance. Second: SOC 2 Type 1 addresses design at a point in time, while SOC 2 Type 2 adds operating effectiveness over a period — the exact same logic as SOC 1, just applied to different criteria. Third: SOC 2 reports are restricted-use, intended for management, existing user entities, and other specified parties with sufficient knowledge of the system — not the general public.

[HOST]: Trust Services Criteria, Type 1 versus Type 2, and restricted use. Got it. What's next?

[EXPERT]: Episode 19 covers SOC 3 reports — the general-use report built on the same Trust Services Criteria but designed for public distribution — plus other attestation engagements including SOC for Cybersecurity and SOC for Supply Chain. That maps to Gleim Study Unit 5.3.

[HOST]: Perfect. And homework before we go?

[EXPERT]: Open Gleim and work through Study Unit 5.2's multiple-choice questions. Focus on three themes: correctly listing and applying the five Trust Services Criteria to a scenario, distinguishing SOC 1 from SOC 2 based on subject matter rather than the industry of the service organization, and understanding the restricted-use distribution rules for SOC 2.

[HOST]: Great homework as always. Listeners, the show notes have links to the AICPA's Trust Services Criteria document, AT-C 105 and 205, and this episode's cheat sheet with the full comparison tables. Until next time, remember — security is always there, and SOC 2 stays in restricted hands. See you in Episode 19!

[EXPERT]: Thanks, everyone — see you next time!
