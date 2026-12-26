# CPA AUD Episode 18: Attestation Engagements and SOC Reports

[HOST]: Welcome back to CPA AUD Exam Prep! I'm your host, and we're on episode 18 of our comprehensive series. Today we're diving into something that honestly confused me for the longest time — attestation engagements and SOC reports. I used to think these were just fancy audit reports with different names. [laughs] Boy, was I wrong about that!

[EXPERT]: [laughs] You're definitely not alone in that confusion! I remember when I first encountered a SOC 2 report, I spent way too long trying to figure out why it didn't look like any audit report I'd ever seen. The terminology can be really misleading — companies love to say their controls are "audited" when they really mean "attested to."

[HOST]: Exactly! So let's start with the elephant in the room. What's the fundamental difference between an audit and an attestation engagement? Because on the surface, they both seem like... well, professional opinions about something.

[EXPERT]: Great question, and you're right that they're both professional opinions. But here's the key distinction: an audit is specifically focused on financial statements. We're expressing an opinion on whether those financial statements are presented fairly in accordance with the applicable framework — usually GAAP.

[HOST]: Right, that makes sense.

[EXPERT]: Attestation engagements, on the other hand, are much broader. We're examining or reviewing subject matter that could be anything — cybersecurity controls, compliance with regulations, sustainability metrics, you name it. The subject matter just has to be measurable against suitable criteria.

[HOST]: So it's like... audits are a specific type of attestation engagement that happens to focus on financial statements?

[EXPERT]: [pauses] Actually, no — and this is where it gets a bit technical. Audits and attestation engagements are governed by different professional standards. Audits follow the Statements on Auditing Standards, or SAS. Attestation engagements follow the Statements on Standards for Attestation Engagements — the SSAE standards.

[HOST]: Ah, different rule books entirely. Got it. So what are the types of attestation engagements we need to know about?

[EXPERT]: There are three main types, and they mirror what you'd see in audit and review services. First, you have examination engagements — these provide the highest level of assurance. Think of them like audits. Then you have review engagements, which provide limited assurance. And finally, agreed-upon procedures, where we're just performing specific procedures that the parties have agreed to.

[HOST]: Okay, so far this is tracking with what I know from regular audit work. But let's talk about SOC reports because that's where things get really specific. I keep hearing about SOC 1, SOC 2, SOC 3... it sounds like a whole family of reports!

[EXPERT]: [laughs] It really is! SOC stands for Service Organization Controls, and these reports are designed for service organizations — think cloud providers, payroll companies, data centers — to communicate information about their controls to their customers and their customers' auditors.

[HOST]: So when a company outsources their payroll to ADP or their IT to Amazon Web Services, those service providers might have SOC reports?

[EXPERT]: Exactly! And here's why that matters: when you're auditing a company that uses these services, you need to understand the controls at the service organization because they might be relevant to your client's financial reporting.

[HOST]: That makes total sense. So what's the difference between SOC 1, 2, and 3?

[EXPERT]: SOC 1 reports focus specifically on controls that are relevant to the user entity's internal control over financial reporting. So if you're auditing a company that outsources their accounts payable processing, the SOC 1 report would cover controls over things like authorization of payments, accuracy of processing, completeness of transactions — stuff that directly impacts the financial statements.

[HOST]: And SOC 2?

[EXPERT]: SOC 2 reports are broader. They focus on what we call the trust service criteria — security, availability, processing integrity, confidentiality, and privacy. These are more operational controls. A cloud provider might have a SOC 2 report that covers how they protect customer data, ensure their systems are available when needed, that sort of thing.

[HOST]: Interesting. So SOC 1 is more about financial reporting controls, SOC 2 is more about operational and security controls?

[EXPERT]: Exactly right! And SOC 3 reports are basically public summaries of SOC 2 reports. They're general-use reports that organizations can share publicly, whereas SOC 1 and SOC 2 reports are restricted-use reports only intended for specific users.

[HOST]: Wait, let me make sure I understand this. If I'm auditing a company and they use a cloud provider, would I want to see the SOC 1 or SOC 2 report?

[EXPERT]: [pauses] Well, it depends on what services they're using and how they impact financial reporting. If the cloud provider is hosting the company's accounting system and processing financial transactions, you'd probably want the SOC 1 report. If they're just providing general IT infrastructure, the SOC 2 might be more relevant for understanding general IT controls.

[HOST]: Got it. Now, I've heard about Type I and Type II reports. What's that distinction about?

[EXPERT]: This is crucial for the exam. Type I reports address the design effectiveness of controls at a specific point in time. The service auditor is basically saying, "As of December 31st, these controls were suitably designed to achieve their objectives."

[HOST]: And Type II?

[EXPERT]: Type II reports address both design and operating effectiveness over a period of time — usually a minimum of six months. So the service auditor is saying, "During the period from July 1st to December 31st, these controls were both suitably designed and operating effectively."

[HOST]: So Type II gives you way more assurance because you're seeing that the controls actually worked over time, not just that they looked good on paper at one moment?

[EXPERT]: Exactly! Type II reports involve much more extensive testing. The service auditor has to test the controls throughout the period to make sure they're actually operating as designed.

[HOST]: This is making a lot more sense now. But let me ask about something that's always confused me — what are CUECs?

[EXPERT]: [laughs] CUECs! Complementary User Entity Controls. These are controls that the service organization expects the user entity to implement to achieve the overall control objectives.

[HOST]: Can you give me an example of that?

[EXPERT]: Sure! Let's say you have a payroll service provider. They might have controls over the accuracy of payroll calculations, but they expect the user entity — your audit client — to have controls over the review and approval of payroll before it's submitted to the service organization. That review and approval would be a CUEC.

[HOST]: Ah, so it's like... the service organization is saying "we'll handle our part, but you need to handle your part too"?

[EXPERT]: Exactly! And this is really important for auditors because if your client isn't implementing the CUECs properly, it could create a gap in the overall control environment, even if the service organization's controls are working perfectly.

[HOST]: That's a great point. So when I'm looking at a SOC report, I need to pay attention to what controls the service organization is responsible for and what controls my client is supposed to be implementing?

[EXPERT]: Absolutely. And you need to test those CUECs at your client just like you'd test any other control. The SOC report doesn't give you any assurance over the CUECs — that's your responsibility.

[HOST]: Now, from a practical standpoint, how do you evaluate whether you can rely on a SOC report? I mean, not all SOC reports are created equal, right?

[EXPERT]: Great question! First, you need to evaluate the service auditor's competence and independence, just like you would for any other auditor's work. Then you need to look at the scope of the report — does it cover all the relevant controls and time periods?

[HOST]: What else should I be looking for?

[EXPERT]: You want to look for any exceptions or deficiencies noted in the report. Even if there are exceptions, that doesn't automatically mean you can't rely on the report, but you need to understand the nature and significance of those exceptions.

[HOST]: And I assume timing matters too?

[EXPERT]: Definitely! You need to consider whether the period covered by the SOC report is relevant to your audit period. If there's a gap, you might need to perform additional procedures or request a bridge letter from the service auditor.

[HOST]: What's a bridge letter?

[EXPERT]: A bridge letter addresses any significant changes at the service organization between the end of the SOC examination period and your audit date. It helps fill in the gaps when the timing doesn't line up perfectly.

[HOST]: That makes sense. Now, let me ask you about something I think I might be misunderstanding. When we talk about attestation engagements more broadly, beyond just SOC reports, what makes criteria "suitable"?

[EXPERT]: This is fundamental to attestation theory. Suitable criteria need to be objective, measurable, complete, and relevant. They can't be so subjective that different people would reach completely different conclusions.

[HOST]: Can you give me an example of criteria that wouldn't be suitable?

[EXPERT]: [pauses] Well, something like "the organization has a good cybersecurity program" would be way too vague and subjective. But "the organization's cybersecurity program complies with the NIST Cybersecurity Framework" — that's measurable against specific, established criteria.

[HOST]: Ah, so it's the difference between "good" and "compliant with a specific standard"?

[EXPERT]: Exactly! The criteria need to be specific enough that someone else could apply them and reach the same conclusion.

[HOST]: This is really helpful. Now, from an exam perspective, what are the key things I should be focusing on when I see attestation questions?

[EXPERT]: First, identify what type of engagement it is — examination, review, or agreed-upon procedures. Each has different procedures and different levels of assurance. Second, understand the subject matter and whether the criteria are suitable.

[HOST]: What else?

[EXPERT]: For SOC reports specifically, know the difference between SOC 1 and SOC 2, and between Type I and Type II. Understand what CUECs are and why they matter. And remember that SOC reports are restricted-use reports — they're not meant for general distribution.

[HOST]: [pauses] Actually, wait. Earlier you mentioned SOC 3 reports are for general use. How does that work if SOC reports are restricted-use?

[EXPERT]: Good catch! SOC 1 and SOC 2 reports are restricted-use. SOC 3 reports are the exception — they're general-use reports that can be distributed publicly. But SOC 3 reports don't include the detailed testing procedures and results that you'd see in a SOC 1 or SOC 2 report.

[HOST]: So SOC 3 is more like a summary for marketing purposes?

[EXPERT]: [laughs] That's actually a pretty good way to think about it! SOC 3 reports are designed to be shared with a broader audience, including potential customers, but they don't have the detailed information that auditors need for reliance purposes.

[HOST]: Got it. Now, looking ahead, where do you see attestation services going? Because it feels like this is a growing area.

[EXPERT]: Oh, absolutely! We're seeing attestation engagements around cybersecurity frameworks, ESG reporting, artificial intelligence governance — really any area where stakeholders want independent assurance about an organization's practices or compliance.

[HOST]: That's fascinating. So the principles we're learning here about attestation standards and suitable criteria apply to all these emerging areas?

[EXPERT]: Exactly! The SSAE framework is designed to be flexible enough to handle new types of subject matter as they emerge. The key is always having suitable criteria to measure against.

[HOST]: This has been incredibly helpful. Before we wrap up, any final tips for someone preparing for the CPA exam on this topic?

[EXPERT]: Remember that attestation is about providing assurance on subject matter other than financial statements. Focus on understanding the different levels of assurance — examination versus review versus agreed-upon procedures. For SOC reports, know the differences between the types and understand the role of CUECs.

[HOST]: Perfect. And I think the big takeaway for me is that while attestation engagements might seem similar to audits on the surface, they're really governed by different standards and can cover a much broader range of subject matter.

[EXPERT]: Exactly! And as the business world becomes more complex and stakeholders demand assurance on more diverse topics, attestation services are only going to become more important.

[HOST]: Well, that's a wrap on episode 18! Next time, we'll be diving into government auditing standards and compliance requirements, which builds nicely on these attestation concepts. Thanks for joining us, and remember — understanding SOC reports isn't just about passing the exam, it's about being prepared for the modern audit environment where service organizations are everywhere.

[EXPERT]: Thanks for having me! Good luck with your studies, everyone.

[HOST]: Until next time, keep studying and stay curious!
