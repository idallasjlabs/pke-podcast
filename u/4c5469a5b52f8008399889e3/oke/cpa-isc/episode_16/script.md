# Episode 16: Privacy Regulations — GDPR, CCPA, and Data Subject Rights

[HOST]: Welcome back to CPA ISC Prep. I'm your host, joined again by Professor Matilda Reyes. Matilda, this is a big one — we're closing out Series 4, Security, Confidentiality, and Privacy, today. We've done the CIA triad and threat landscape, access controls and identity, encryption and data protection — what's left?

[EXPERT]: The legal side. [pauses] Everything we've covered in Episodes 13 through 15 was fundamentally technical — how you secure data, how you control access to it, how you encrypt it. Today we ask a different question: what does the law actually require organizations to do with personal data, and what rights do individuals have over their own information? That's privacy regulation, and specifically, two frameworks the exam loves: the EU's General Data Protection Regulation, or GDPR, and the California Consumer Privacy Act, or CCPA.

[HOST]: Let's open with the scenario, as always.

[EXPERT]: Here's one that happens more often than you'd think in the real world. A U.S. retail company suffers a data breach. Their legal team scrambles to send breach notifications, and in their rush, they cite GDPR requirements and GDPR notification timelines in the letter. [pauses] Problem is — every single affected individual is a California resident who has never bought anything from the company's EU operations, doesn't have any EU presence, and has zero connection to Europe. The company invoked entirely the wrong regulatory framework.

[HOST]: So they just assumed "data privacy law" meant GDPR, without checking whether GDPR actually applied?

[EXPERT]: Exactly — and that's the single most common conceptual error candidates make on this unit. GDPR and CCPA are both privacy laws, they're both heavily tested, and they get conflated constantly. But they are separate statutory schemes, from different governments, with different scope, different mechanics, and different rights. Today, we keep them straight.

[HOST]: Let's start with GDPR. What exactly does it require?

[EXPERT]: GDPR — the General Data Protection Regulation — is a European Union regulation governing the processing of personal data belonging to individuals in the EU. And here's the critical scope point: GDPR has extraterritorial reach. It doesn't matter where the company processing the data is based — if you're processing personal data of individuals located in the EU, GDPR can apply to you, even if you're a company headquartered entirely in the United States with no EU offices.

[HOST]: So it's about where the individual is, not where the company is?

[EXPERT]: That's the key insight, yes. Now, GDPR is built on several core principles — lawfulness, fairness, and transparency; purpose limitation, meaning you only collect data for specified, legitimate purposes; data minimization, meaning you only collect what's necessary; accuracy; storage limitation, meaning you don't keep data longer than needed; integrity and confidentiality; and accountability, meaning the organization must be able to demonstrate compliance, not just claim it. [pauses] But the single most tested mechanical requirement is this: GDPR requires an affirmative legal basis before an organization can process personal data at all. Consent is one legal basis, but it's not the only one — others include necessity for performing a contract, compliance with a legal obligation, or legitimate interests of the organization, balanced against the individual's rights. The exam sometimes tests whether candidates wrongly assume consent is the only way to lawfully process data under GDPR — it's one of several bases, not the exclusive one.

[HOST]: That's an important nuance. Now, you mentioned "controller" and "processor" a minute ago — what's the distinction?

[EXPERT]: Huge exam topic, and it applies to both GDPR and, conceptually, to how CCPA frames business relationships too. A data controller is the entity that determines the purposes and means of processing personal data — essentially, the entity that decides why data is collected and how it will be used. A data processor processes personal data on behalf of, and strictly under the instructions of, the controller — think of a third-party payroll vendor processing employee data because the employer, the controller, told them to, under a written contract. [pauses] The controller bears the primary compliance responsibility — responding to data subject rights requests, ensuring lawful processing. The processor's obligations are narrower: act only on documented instructions, implement appropriate security measures, and assist the controller in meeting its own obligations, like supporting a breach notification.

[HOST]: So if a vendor processes data outside what the controller instructed, that's a problem?

[EXPERT]: A significant one — a processor acting outside the controller's instructions can actually be treated as a controller in its own right for that activity, with all the compliance responsibility that implies. It's a meaningful exam trap: don't assume a "processor" label is permanent or protects a vendor no matter what they do with the data.

[HOST]: Got it. Now let's turn to CCPA. Is it structured the same way as GDPR?

[EXPERT]: Related in spirit, but mechanically quite different — and this is exactly where candidates start conflating the two frameworks, so listen closely. The California Consumer Privacy Act applies to for-profit entities doing business in California that meet certain thresholds — revenue thresholds, or thresholds based on the volume of personal information they buy, sell, or share — and that collect personal information from California residents. [pauses] Unlike GDPR's legal-basis-first model, CCPA generally uses a notice-and-opt-out model. Businesses can process personal information by default, but they must disclose their data practices and honor consumer requests to opt out — most famously, the "Do Not Sell or Share My Personal Information" right.

[HOST]: So GDPR says "get permission first," and CCPA says "you can proceed, but tell people and let them opt out"?

[EXPERT]: That's a genuinely useful simplification for the exam, yes. And CCPA has evolved — it was substantially amended and expanded by the California Privacy Rights Act, or CPRA. CPRA created a dedicated regulator, the California Privacy Protection Agency, added a new category called "sensitive personal information" with heightened protections — things like Social Security numbers, precise geolocation, and financial account details — and added a right to correct inaccurate information, which the original CCPA didn't clearly include.

[HOST]: Okay, now let's talk about the rights themselves, because I imagine this is where a lot of the exam confusion lives.

[EXPERT]: This is exactly where it lives, so let's be precise. GDPR grants what are formally called "data subject rights." Four are heavily tested: right of access — the right to confirm whether your data is being processed and to obtain a copy; right to rectification — the right to correct inaccurate personal data; right to erasure, sometimes called the "right to be forgotten" — the right to request deletion of your personal data under certain conditions; and right to data portability — the right to receive your data in a structured, machine-readable format and have it transmitted to another controller. [pauses] Now, CCPA — as amended by CPRA — grants California consumers an analogous but legally distinct set of rights: the right to know or access what's collected, the right to delete, the right to correct, which CPRA added, the right to opt out of the sale or sharing of personal information, the right to limit use of sensitive personal information, and the right to non-discrimination for exercising any of these rights.

[HOST]: So there's real overlap — access, correction, deletion show up in both — but they're not the same rights, technically speaking?

[EXPERT]: Exactly, and here's the exam trap in its purest form: never describe GDPR's "right to erasure" and CCPA's "right to delete" as identical legal rights just because they sound similar. They arise under different statutes, with different conditions, different exceptions, and different enforcement mechanisms. If a question asks specifically about a "data subject" exercising a right, that vocabulary — "data subject" — is a GDPR term. If a question refers to a "consumer" exercising a right, that's CCPA vocabulary. Pay attention to the terminology the question uses; it's often a direct signal for which regulation is in play.

[HOST]: That's a great practical tip — the vocabulary itself is a clue. Alright, let's put all of this into practice.

[EXPERT]: Let's do it.

[HOST]: "A software company based entirely in Ohio, with no physical presence in the European Union, processes the personal data of individuals who use its mobile app while traveling in Germany. Which regulation is most likely to apply to this processing activity? A) CCPA only, because the company is U.S.-based. B) GDPR, because the individuals' data is being processed while they are located in the EU. C) Neither regulation applies, because the company has no EU offices. D) CPRA only, because CPRA has extraterritorial reach."

[EXPERT]: Let's eliminate. Option A, CCPA only — CCPA is a California statute targeting California residents and qualifying businesses; nothing here establishes a California connection at all. Eliminate A. Option C, neither applies — this ignores GDPR's extraterritorial reach; a company doesn't need EU offices to be subject to GDPR if it's processing the data of individuals located in the EU. Eliminate C. Option D, CPRA only — CPRA is a California amendment to CCPA; it doesn't have EU extraterritorial reach, and there's no California connection described here either. Eliminate D. [pauses] That leaves B — GDPR applies precisely because the regulation is triggered by the location of the individual whose data is processed, the EU, not by where the company is headquartered.

[HOST]: Clean elimination. One more?

[EXPERT]: "A company hires a third-party cloud storage vendor to store customer records. The vendor stores the data exactly as instructed by the company and has no independent decision-making authority over how or why the data is used. In this arrangement, the vendor is best classified as a: A) Data subject. B) Data controller. C) Data processor. D) Certificate authority."

[EXPERT]: Alright. Option A, data subject — a data subject is the individual whose personal data is being processed, not a business entity handling the data; the vendor isn't the individual whose data this is. Eliminate A. Option B, data controller — the controller determines the purposes and means of processing, but the facts explicitly say the vendor has no independent decision-making authority; that's the opposite of a controller. Eliminate B. Option D, certificate authority — that's a PKI concept from last episode, completely unrelated to data-processing roles. Eliminate D. [pauses] That leaves C — data processor. The vendor acts strictly on the company's instructions with no independent authority over purposes or means, which is the textbook definition of a processor.

[HOST]: That's a clean tie-back to last episode's vocabulary, too — good reminder that these things build on each other. Alright, as we close out Series 4 — what are the absolute must-knows from today?

[EXPERT]: Four things. First: GDPR applies based on the location of the individual whose data is processed, has extraterritorial reach, and requires an affirmative legal basis — of which consent is only one option — before processing personal data. Second: CCPA, as expanded by CPRA, applies to qualifying California businesses and uses a notice-and-opt-out model rather than GDPR's legal-basis-first approach. Third: data subject rights — access, rectification, erasure, and portability — are GDPR-specific terminology; CCPA grants an analogous but legally distinct set of consumer rights, and you should never treat them as interchangeable. Fourth: a data controller determines the purposes and means of processing and bears primary compliance responsibility; a data processor acts only on the controller's documented instructions.

[HOST]: That's a strong close to the series. Before we go — what's coming up in Series 5?

[EXPERT]: Series 5 shifts from data governance and privacy to attestation engagements — specifically, System and Organization Controls reports. Episode 17 opens with SOC 1 engagements — reports on controls relevant to internal control over financial reporting, or ICFR. We'll cover the purpose of SOC 1 under the attestation standards, the difference between Type 1 and Type 2 reports, and the role of complementary user entity controls. It's a natural bridge from "here's how we protect and govern data" — which is everything we just covered in Series 4 — to "here's how an independent practitioner provides assurance that an organization's controls actually work as designed," which is the whole point of Series 5. That's Gleim Study Unit 5.1.

[HOST]: Great preview. Homework before we wrap Series 4?

[EXPERT]: Work through the Gleim Study Unit 4.4 MCQs. Focus on three themes: correctly determining whether GDPR, CCPA, both, or neither applies based on the jurisdictional facts in a scenario; correctly identifying and attributing data subject rights and consumer rights to the correct regulation without conflating them; and correctly classifying an entity as a data controller or data processor based on who actually determines the purposes and means of processing.

[HOST]: Perfect. And listeners, the show notes have the full GDPR versus CCPA comparison table, direct links to GDPR.eu and the California Attorney General's CCPA guidance, and the cheat sheet to lock in this material before moving to Series 5. That's a wrap on Series 4 — Security, Confidentiality, and Privacy. Until next time, remember: check the jurisdiction, check the vocabulary, and never assume GDPR and CCPA are the same law wearing different names. See you in Episode 17!
