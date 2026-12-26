# Episode 24: ISC Comprehensive Review — Putting It All Together

[HOST]: Welcome back to CPA ISC Prep — and I have to say, this one feels different. Joining me, as always, is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, now a full-time CPA exam tutor. Matilda, welcome to Episode 24.

[EXPERT]: Thank you — and yes, this one is different. [pauses] This is the last episode of the Information Systems and Controls podcast. Twenty-four episodes, six series, one Discipline section, done.

[HOST]: And it's bigger than that too, isn't it? Because this isn't just the end of ISC for our listener.

[EXPERT]: It's not. [pauses] This candidate came to us for AUD, stuck around for FAR, came back for REG, and now they're finishing ISC. That's all three Core sections — Auditing and Attestation, Financial Accounting and Reporting, and Taxation and Regulation — plus their chosen Discipline section, Information Systems and Controls. Under the CPA Evolution model, that's the entire exam. Four sections. All of them, prepared through this podcast.

[HOST]: [laughs] When you put it that way, I feel like we should be playing some kind of fanfare.

[EXPERT]: Save it for the end of the episode. [laughs] We've earned it, but we've got work to do first. Here's how today is structured, because it's different from every other episode we've done. Instead of one linear topic, we're doing six rapid-fire recap segments — one for each series in this podcast. Then we're going to work one big integrated scenario that pulls from three series at once, because that's exactly what the real exam does. Then we'll talk about how ISC connects back to AUD — two specific bridges you need cold. And then we close with the victory lap and what comes next.

[HOST]: I love that structure. Let's get into it. Series 1 first — Information Systems and Data Management, Episodes 1 through 4, Gleim Study Unit 1.1 through 1.4. Hit me with the highest-yield stuff.

[EXPERT]: Okay, rapid fire. First: the three-tier hierarchy of information systems — Transaction Processing Systems, or TPS, capture the day-to-day operational transactions; Management Information Systems, or MIS, summarize that data for middle management; Decision Support Systems, or DSS, use models and analytics to support unstructured decisions at higher levels. Exam trap: they'll describe a system that generates routine daily reports and try to get you to call it a DSS. It's not — routine, structured reporting is MIS territory.

[HOST]: TPS captures, MIS summarizes, DSS analyzes for decisions. Got it.

[EXPERT]: Second: databases versus data warehouses versus data lakes. A relational database is optimized for transactional processing — structured, normalized. A data warehouse is optimized for analysis — structured, historical, subject-oriented. A data lake stores raw data in its native format, structured or unstructured, and you apply structure later when you query it. Exam trap: they'll ask about a data lake that "requires strict schema before loading" — that's wrong, that's schema-on-read, not schema-on-write like a warehouse.

[HOST]: Schema-on-read for the lake, schema-on-write for the warehouse.

[EXPERT]: Exactly. Third and fourth, quickly: the Systems Development Life Cycle, or SDLC, has that phased sequence — planning, analysis, design, development, testing, implementation, maintenance — and user acceptance testing happens right before implementation, not after. And Enterprise Resource Planning, or ERP, systems integrate business processes across functions, while Robotic Process Automation, or RPA, automates rule-based, repetitive tasks without replacing the underlying systems. Exam trap: RPA bots inherit whatever access the human user had — if that access was excessive, the bot's access is excessive too.

[HOST]: That's Series 1 in about ninety seconds. Series 2 — IT Infrastructure and Networks, Episodes 5 through 8, Gleim Study Unit 2.1 through 2.4.

[EXPERT]: Let's go. First: the OSI model — seven layers, Physical through Application. You don't need to recite all seven from memory necessarily, but you do need to know that firewalls typically operate at the network layer, and more advanced ones inspect up through the application layer. Second: LANs, WANs, VPNs — a Virtual Private Network creates an encrypted tunnel over a public network, and firewalls, Intrusion Detection Systems, or IDS, and Intrusion Prevention Systems, or IPS, sit at the perimeter. IDS detects and alerts; IPS detects and blocks. That's the exam distinction — alert versus block.

[HOST]: Detect-and-alert is IDS, detect-and-block is IPS.

[EXPERT]: Right. Third: cloud service models — Infrastructure as a Service, Platform as a Service, Software as a Service — IaaS, PaaS, SaaS. As you move from IaaS to SaaS, the provider takes on more responsibility and the customer retains less. The shared responsibility model is the exam's favorite trap here: the customer is always responsible for their own data and access management, no matter which service model they're using. Fourth: Business Continuity Planning versus Disaster Recovery Planning — BCP is the broader plan for keeping the business running; DRP is specifically about recovering IT systems. Recovery Time Objective, or RTO, is how long you can be down; Recovery Point Objective, or RPO, is how much data you can afford to lose, measured backward in time from the incident.

[HOST]: RTO is about time to recover, RPO is about how much data loss is tolerable.

[EXPERT]: You've got it. Series 3 next — IT General and Application Controls, Episodes 9 through 12, Gleim Study Unit 3.1 through 3.4. This one is exam-critical, so pay attention.

[HOST]: Go ahead.

[EXPERT]: The four ITGC categories — IT General Controls — are access controls, change management, computer operations, and program development. These are the controls over the IT environment itself, and every application control depends on them being effective. Second: application controls are input, processing, and output controls — think edit checks and validation on input, automated calculations and matching on processing, and reconciliations and distribution controls on output. Third: segregation of duties in IT — the classic toxic combination is a developer who also has access to move code into production without independent review. Fourth, and this is huge for the exam: design effectiveness versus operating effectiveness. Design effectiveness asks "would this control work if it operated as intended?" Operating effectiveness asks "did it actually operate that way, consistently, over the period?" You can have a beautifully designed control that nobody actually follows.

[HOST]: So a control can pass on design and still fail on operating effectiveness.

[EXPERT]: Constantly tested, and we're going to come back to this exact concept in a few minutes when we connect it to AUD. Series 4 — Security and Privacy, Episodes 13 through 16, Gleim Study Unit 4.1 through 4.4.

[HOST]: This is the one with the CIA triad, right?

[EXPERT]: Right, and not the Central Intelligence Agency — Confidentiality, Integrity, and Availability. Confidentiality means only authorized parties can access data; integrity means data is accurate and hasn't been improperly altered; availability means systems and data are accessible when needed. Second: authentication versus authorization — authentication proves who you are, authorization determines what you're allowed to do once you're verified. Multi-Factor Authentication, or MFA, strengthens authentication by requiring something you know, something you have, and sometimes something you are. Single Sign-On, or SSO, lets one authentication event grant access across multiple systems.

[HOST]: Authentication is "who are you," authorization is "what can you do."

[EXPERT]: Exactly. Third: encryption — symmetric encryption uses one shared key for both encrypting and decrypting, which is fast but has key-distribution risk; asymmetric encryption uses a public-private key pair, which solves the distribution problem but is slower. Public Key Infrastructure, or PKI, is the whole system of certificates and certificate authorities that makes asymmetric encryption trustworthy at scale. Fourth: privacy regulations — the General Data Protection Regulation, or GDPR, and the California Consumer Privacy Act, or CCPA, both give data subjects rights over their own data, and both distinguish a data controller, who determines the purpose and means of processing, from a data processor, who processes data on the controller's behalf. Exam trap: don't confuse "controller" with "the company that physically stores the data" — a cloud host processing data on someone else's instructions is a processor, not a controller.

[HOST]: Series 5 next — SOC Engagements, Episodes 17 through 20, Gleim Study Unit 5.1 through 5.4. This one's going to matter a lot for our integrated scenario later.

[EXPERT]: It really is. System and Organization Controls, or SOC, reports come in three main flavors. SOC 1 addresses controls relevant to a user entity's Internal Control over Financial Reporting, or ICFR — that's the one auditors care about most. SOC 2 addresses the five Trust Services Criteria — security, availability, processing integrity, confidentiality, and privacy — security is the only mandatory one. SOC 3 is a general-use version of a SOC 2 report, without the detailed test results, meant for public distribution. Second, and this is critical: Type 1 versus Type 2. A Type 1 report addresses the suitability of control design as of a specific point in time. A Type 2 report addresses both design and operating effectiveness over a period of time — typically six months to a year in practice, though the standards don't set one universal minimum. Auditors strongly prefer Type 2 because it actually tests whether controls worked, not just whether they were designed well.

[HOST]: That's the design-versus-operating-effectiveness idea again, just applied to SOC reports.

[EXPERT]: You're seeing the pattern — it repeats everywhere in ISC. Third: subservice organizations — when the service organization itself outsources part of its processing to another vendor, that's a subservice organization, and the SOC report will use either the "inclusive method," where the subservice organization's controls are included in the report, or the "carve-out method," where they're excluded and the user auditor has to get separate evidence. Fourth: complementary user entity controls, or CUECs — these are controls the service organization assumes the user entity has implemented on its own side. We're going to spend real time on CUECs in the AUD connections segment, because this is one of the most commonly tested links between ISC and AUD.

[HOST]: Noted — we'll come back to that. Last series recap — Series 6, Episodes 21 through 23, Data Governance and Emerging Technology, Gleim Study Unit 6.1 through 6.3.

[EXPERT]: Home stretch. First: data governance roles — Data Owner, Data Steward, Data Custodian. The Owner is the business-side person accountable for a data domain; the Steward manages day-to-day data quality rules; the Custodian is the technical role protecting the data. Accountability sits with the Owner; execution sits with the Steward and Custodian. Second: the four data quality dimensions — accuracy, completeness, consistency, timeliness — and data lineage, the ability to trace data from source to final reported use, which directly supports ITGC testing and audit trail verification. Third: continuous auditing versus continuous monitoring — continuous auditing is performed by the auditor, in near-real-time, using analytics to test transactions; continuous monitoring is performed by management, on an ongoing basis, to detect control failures early. Both lean on Key Risk Indicators and Key Performance Indicators, or KRIs and KPIs, to flag when something's drifting out of tolerance.

[HOST]: Auditor does continuous auditing, management does continuous monitoring.

[EXPERT]: Exactly the distinction the exam wants. And fourth: emerging technology — Artificial Intelligence and Machine Learning, or AI and ML, are increasingly used in audit analytics to flag anomalies; blockchain's distributed ledger creates strong integrity and traceability but raises new control questions around who validates transactions and how private keys are protected; and RPA bots, which we mentioned back in Series 1, need the same access governance as a human user, because a misconfigured bot can execute errors — or fraud — at machine speed and volume.

[HOST]: [laughs] Six series, about eleven minutes, done. That was a serious tour through the whole podcast.

[EXPERT]: And now we get to prove it actually sticks together — because the real exam isn't going to ask you "here's a Series 3 question." It's going to hand you one scenario that quietly needs Series 3, Series 5, and Series 6 all at once.

[HOST]: Let's do it. Set up the scenario.

[EXPERT]: Here it is. "Meridian Manufacturing outsources its payroll processing to an external payroll service provider. Meridian's auditor is planning the integrated audit and intends to rely on Meridian's automated three-way match control — purchase order, receiving report, and invoice — to reduce substantive testing over accounts payable. The auditor obtains a SOC 1 Type 2 report from the payroll provider covering the twelve months ended prior fiscal year-end, which describes several complementary user entity controls, including a requirement that Meridian review and approve payroll register changes before submission. Separately, Meridian's data governance policy assigns the Controller as Data Owner for the general ledger data domain. During fieldwork, the auditor discovers that Meridian's IT department made three unauthorized changes to the accounts payable matching logic during the year, without any documented change management approval." Okay — walk me through it.

[HOST]: Okay, there's a lot here. Let me try to untangle it piece by piece.

[EXPERT]: Take your time — this is exactly the pace you should work at on exam day too.

[HOST]: So first — the three-way match is an automated application control, and the auditor wants to rely on it to cut down substantive testing. That's Series 3 territory. But then we're told IT made three unauthorized changes to the matching logic with no documented approval. That sounds like a change management failure — one of the four ITGC categories.

[EXPERT]: Exactly right. And here's the conclusion that follows: if change management, an ITGC, is broken, the auditor generally cannot rely on the automated three-way match, even though the control's design might be perfectly fine on paper. Undocumented, unauthorized changes mean the auditor has no basis to conclude the control operated consistently and as intended throughout the period. That's a failure of operating effectiveness, driven by an ITGC deficiency. The auditor has to pull back and increase substantive testing over accounts payable.

[HOST]: Okay, that's the Series 3 piece. Now the payroll SOC 1 report — that's Series 5.

[EXPERT]: Right. The auditor got a SOC 1 Type 2 — good, that's the preferred type because it covers operating effectiveness over a period, not just a point-in-time design opinion. But getting the report isn't the end of the job. The report describes a complementary user entity control — Meridian is supposed to review and approve payroll register changes before submission. The auditor's job now is to verify that Meridian is actually doing that. If Meridian isn't performing that CUEC, the auditor can't fully rely on the SOC 1 report's conclusions, no matter how clean the payroll provider's own controls are.

[HOST]: So the SOC 1 report shifts some of the burden back onto Meridian, and the auditor has to check that Meridian is holding up its end.

[EXPERT]: Precisely — that's the whole point of a CUEC. Now the last piece — the Controller is named Data Owner for the general ledger domain. Where does that fit?

[HOST]: That feels like it's testing whether I know accountability sits with the Data Owner. If there were a data quality issue in the general ledger — say, inconsistent balances feeding from a subledger — the Controller would be the one accountable for resolving it, even if a Data Steward or Custodian did the technical work.

[EXPERT]: That's exactly right, and that's the integrated takeaway: the scenario is quietly testing three separate things at once — ITGC-driven reliance decisions, SOC report and CUEC evaluation, and data governance accountability — inside one fact pattern. That is precisely how the real exam is built. It will never announce which series a question belongs to.

[HOST]: That's a genuinely useful way to see it. Okay — you promised we'd come back to AUD. Let's do the two big bridges.

[EXPERT]: Let's do it, and let's be precise, because these are two of the most exam-relevant connections between ISC and AUD. First bridge: ITGCs in an integrated audit. When an auditor plans to rely on an automated or IT-dependent control — think our three-way match, or a system-calculated depreciation schedule — to reduce substantive testing, the auditor must first test the IT General Controls that support that application control: access controls, change management, computer operations, and program development. If those ITGCs are ineffective, the auditor generally cannot rely on the automated control, full stop, and must increase substantive testing to compensate.

[HOST]: So ITGCs are basically the foundation the whole reliance strategy sits on.

[EXPERT]: That's the exact mental model. No solid ITGC foundation, no reliance on the automated controls built on top of it. Second bridge: SOC report reliance. When a client — the user entity — uses a service organization, say a payroll processor or a cloud hosting provider, for something relevant to its financial reporting, the user auditor can obtain a SOC 1 report, Type 2 preferred, to get evidence about that service organization's controls instead of visiting the service organization directly. But the user auditor has real work to do beyond just reading the report: evaluate whether the complementary user entity controls are actually implemented at the user entity, and consider the scope, the period covered, and any exceptions or qualifications the service auditor noted in their own report.

[HOST]: So a SOC 1 report isn't a free pass — it comes with homework attached.

[EXPERT]: [laughs] That's a great way to put it. Reading the report is step one. Verifying your own client's half of the bargain is step two. Both bridges — ITGC reliance and SOC report reliance — show up on the AUD exam and the ISC exam, which tells you something about how CPA Evolution designed these sections. They expect you to carry concepts across boundaries, not silo them.

[HOST]: Okay. [pauses] I want to shift now, because I think this is the moment. Matilda, this listener has been with us since AUD Episode 1.

[EXPERT]: They have. And I want to say this directly, because it's earned. [pauses] You sat through GAAS and the ten standards. You sat through revenue recognition and deferred taxes in FAR. You sat through partnership basis and Section 1231 property in REG. And now you've sat through all six series of ISC — from TPS and data warehouses all the way to blockchain and SOC reports. That is Auditing and Attestation, Financial Accounting and Reporting, Taxation and Regulation, and Information Systems and Controls. All three Core sections, plus your Discipline section. That's the entire Uniform CPA Examination, prepared end to end, right here.

[HOST]: [laughs] I'm genuinely a little emotional saying this out loud — congratulations. That is an enormous amount of material, across four completely different exam sections, and you stuck with it through all of it.

[EXPERT]: Congratulations really is the right word. This isn't a small thing. Four sections is the whole exam. Whatever your actual pass status is right now — whether you've already sat for some of these, or you're finishing prep before scheduling — you have done the work. That's not nothing.

[HOST]: So what's actually next, practically speaking? Let's talk about it honestly, with the right caveats.

[EXPERT]: Absolutely, and I want to be careful here, because this genuinely varies by state. First: score release. The Uniform CPA Examination is scored, and results are released on a rolling or target-date schedule set jointly by the AICPA — the American Institute of Certified Public Accountants — and NASBA, the National Association of State Boards of Accountancy. In practice, that means you'll check either your state board of accountancy's portal or the NASBA candidate portal for your specific release date, since exact timing can shift slightly by testing window and jurisdiction.

[HOST]: So don't assume a fixed number of days — go check the actual portal for your state.

[EXPERT]: Exactly, and I'd rather tell you to go verify than give you a specific day count that might not hold for your jurisdiction. Second: licensure. Once you've passed all four sections, applying for your CPA license is a state-by-state process — that's genuinely important to understand, because requirements are not identical everywhere. But there are some things most states have in common: the 150-hour education requirement, which is more credit hours than a typical bachelor's degree alone; passing all four exam sections, which you're now positioned to do; a work experience requirement, typically some period of relevant experience verified and signed off by a licensed CPA; and, in some states, a separate ethics exam. The specifics — exact hours, exact experience duration, whether there's an ethics exam — depend entirely on your state board of accountancy, so that's the next thing to look up directly, not something I'd want to guess at for you.

[HOST]: That's a responsible way to leave it — here's the shape of it, go confirm the specifics for your state.

[EXPERT]: Exactly right. And one more piece of context, since you chose ISC as your Discipline section: under the CPA Evolution model, ISC is one of three Discipline choices. The other two are Business Analysis and Reporting, or BAR, and Tax Compliance and Planning, or TCP. You didn't need those — you picked ISC, and given everything we just covered across six series, that was clearly the right lane for you. But it's worth knowing they exist, both for your own context and in case you're ever advising someone else choosing their path.

[HOST]: That's a nice full-circle note to end the technical content on. [pauses] Before we go, any final words of advice for review between now and exam day?

[EXPERT]: Just this: go back to your Gleim performance data and look for whichever of these six series scored lowest. Spend your remaining review time there, not re-reading what you already know cold. Practice a few full-length testlets that mix series together, the way we did with Meridian Manufacturing today, so the interleaving doesn't catch you off guard. And trust the work you've already put in across four exam sections — that preparation is real.

[HOST]: I really can't think of a better way to close this out. Matilda, thank you — not just for today, but for four entire exam sections' worth of teaching.

[EXPERT]: It has been a genuine pleasure. [pauses] Watching a candidate go from "what is GAAS" all the way through blockchain controls and SOC reports — that's the whole arc of becoming a CPA, condensed into a podcast feed. I'm proud of the work you've done.

[HOST]: And to our listener — however far you are in the actual exam and licensure process, you've earned this moment. Congratulations on finishing AUD, FAR, REG, and ISC. Go check your state board's site for your specific next steps, and go put "CPA" after your name when the time comes. This has been CPA ISC Prep, Episode 24 — the final episode. Thank you for spending four exam sections with us. Good luck out there.

[EXPERT]: Good luck — and congratulations again. You did the work.
