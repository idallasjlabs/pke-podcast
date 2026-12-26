# Episode 21: Data Governance Frameworks and Data Quality

[HOST]: Welcome back to CPA ISC Prep, the podcast that's your study companion for the Information Systems and Controls Discipline section of the CPA exam. I'm your host, and joining me, as always, is Professor Matilda Reyes, a CPA — Certified Public Accountant — and former Big Four audit manager who now spends her time helping candidates conquer ISC. Matilda, welcome back.

[EXPERT]: Great to be here! [laughs] And what a milestone — we just closed out Episode 20 and all of Series 5 on SOC engagements. Scoping, subservice organizations, opinion types — we wrapped up that entire arc with SOC Engagement Planning and Reporting, Gleim Study Unit 5.4.

[HOST]: It really was a dense series. So tell our listeners what's next, because today we're kicking off something new.

[EXPERT]: We are — Series 6, the final series of the entire ISC podcast. Four episodes: data governance and data quality, data analytics and continuous auditing, emerging technology like AI and blockchain, and then a comprehensive review to close out the whole exam section. And today, Episode 21, we're starting with data governance frameworks and data quality. Honestly, this might be one of the most practically important topics in all of ISC.

[HOST]: Bold claim. Why do you say that?

[EXPERT]: Because everything else we've covered in this podcast — IT General Controls, application controls, SOC engagements, even the analytics we'll cover next episode — all of it depends on the underlying data actually being trustworthy. [pauses] You can have perfect access controls and a beautifully designed application control, but if the data feeding into it is garbage, none of that matters. Garbage in, restatement out.

[HOST]: [laughs] That's a great way to put it. Let's start with a scenario. Say a company's revenue dashboard shows three different numbers depending on which system you check — the CRM, the ERP, and the finance team's spreadsheet. Whose fault is that?

[EXPERT]: That's exactly the kind of scenario the exam loves, and the honest answer is: it depends, but there's almost certainly a data governance failure somewhere. That's our jumping-off point today — the data governance framework.

[HOST]: Okay, let's build that foundation. What exactly is a data governance framework?

[EXPERT]: A data governance framework is the set of policies, roles, standards, and processes an organization puts in place to ensure data is managed as a strategic asset — with clear accountability, defined quality standards, and lifecycle management from creation to disposal. [pauses] The purpose is to make sure that when someone downstream — an executive, an auditor, an automated application control — relies on a piece of data, they can trust it. And critically for us, it supports reliable financial reporting and IT General Controls, or ITGCs, which you'll remember from Series 3.

[HOST]: Right, ITGCs — the controls over access, change management, and operations that everything else depends on. So data governance is almost a parallel structure, but for the data itself rather than the systems.

[EXPERT]: Exactly — well put. And a data governance framework isn't just a policy document sitting on a shelf. It's operationalized through roles. There are three key roles the exam wants you to know cold: the Data Owner, the Data Steward, and the Data Custodian.

[HOST]: Okay, let's go through them one at a time. Start with Data Owner.

[EXPERT]: The Data Owner is a business-side role — usually someone fairly senior — who is accountable for a specific data domain. Think of a Vice President of Finance who owns the general ledger data domain, or a VP of Sales who owns the customer data domain. [pauses] The Data Owner makes the big decisions: how should this data be classified, who should be allowed to access it, and what quality standards does it need to meet. Here's the key word for the exam: accountable. The Owner is where the buck stops.

[HOST]: Got it. So if there's a data quality failure in the customer data domain, the exam wants me to think about the VP of Sales as accountable, even if they didn't personally touch the data?

[EXPERT]: Precisely — that's the accountability model. Now, the second role is the Data Steward — the subject matter expert who handles the day-to-day. The Steward defines the data quality rules, the business definitions — like, what exactly counts as a "closed" sales opportunity — and the standards that data in that domain must meet. If the Owner sets the policy direction, the Steward writes the actual rulebook and monitors whether the data lives up to it.

[HOST]: So the Owner says "this data needs to be accurate and complete," and the Steward defines what "accurate" and "complete" actually mean for this specific data set?

[EXPERT]: Exactly right. And the third role is the Data Custodian — a technical, IT-side role: database administrators, infrastructure teams, cloud storage engineers. The Custodian is responsible for the safe storage, transport, and technical protection of the data. [pauses] Real estate analogy: the Data Owner is the property owner — accountable for the asset overall. The Data Steward is the property manager — handles the day-to-day rules. And the Data Custodian is the building's security guard and maintenance engineer — physically keeping the thing safe, but not making policy decisions about it.

[HOST]: I love that analogy. Owner, Steward, Custodian — property owner, property manager, security guard. That's going to stick.

[EXPERT]: [laughs] Good, because the exam absolutely tests the distinction. Here's the classic trap: a question describes a scenario where a database administrator configured overly broad access permissions on a customer data table, and asks who is accountable for the resulting data quality issue. A lot of candidates want to say the Custodian, because they configured the permissions. But if the question is asking about ultimate accountability for the data domain, the answer is usually the Data Owner. The Custodian executed a technical task; the Owner is accountable for the outcome.

[HOST]: So it's accountability versus responsibility for execution.

[EXPERT]: Exactly — accountability sits with the Owner, execution of quality rules sits with the Steward, and execution of technical safeguards sits with the Custodian. Keep those three verbs straight — accountable, defines, protects — and you'll handle most of the role-based MCQs.

[HOST]: Perfect segue. Let's talk about what "quality" actually means here. You mentioned accurate and complete a minute ago — is that the full list?

[EXPERT]: For this study unit, the exam focuses on four dimensions of data quality: accuracy, completeness, consistency, and timeliness. Let's take them one at a time, each with a financial reporting example, because that's how the exam frames them.

[HOST]: Let's do it. Accuracy first.

[EXPERT]: Accuracy means the data correctly reflects reality. If an invoice in the system says $10,000, but the actual amount billed to the customer was $9,500, that's an accuracy failure. [pauses] For financial reporting, accuracy failures directly threaten assertions like valuation — is the recorded amount actually correct?

[HOST]: Makes sense. Next, completeness.

[EXPERT]: Completeness means no required data is missing. Picture a company that shipped 500 units in a month, but only 480 shipments have a corresponding revenue transaction recorded in the system. Those missing 20 are a completeness failure — and completeness maps directly to the completeness assertion in an audit. Did we record everything that should have been recorded?

[HOST]: That's a nice direct link — the data quality dimension has basically the same name as the audit assertion.

[EXPERT]: Right, and that's not a coincidence — data quality dimensions and financial statement assertions reinforce each other. [pauses] Third dimension: consistency. Consistency means the data agrees across different systems and sources. Going back to our opening scenario — if the CRM says a customer owes $50,000, but the general ledger subledger says $48,000, that's a consistency failure. Something broke in how that data flows or reconciles between systems.

[HOST]: And that's exactly the "three different numbers on three different dashboards" problem we opened with.

[EXPERT]: Exactly — a textbook consistency failure. And the fourth dimension: timeliness. Timeliness means the data is current and available when it's actually needed. If month-end close data isn't available until three days after the close deadline, that's a timeliness failure — even if the data, once it does arrive, is perfectly accurate and complete.

[HOST]: So accuracy is "is it correct," completeness is "is anything missing," consistency is "does it agree everywhere," and timeliness is "is it available when I need it."

[EXPERT]: That's a perfect one-line summary of all four. Keep that framing, because the exam will describe a scenario and expect you to identify which single dimension failed — and sometimes the wrong answers will describe a real data problem that just isn't the dimension being tested.

[HOST]: Let's shift to something you mentioned earlier — tracing data back to where it came from. That's data lineage, right?

[EXPERT]: Right, data lineage. Data lineage is the ability to trace a piece of data from its point of origin, through every transformation it goes through, all the way to its final reported use — say, a number that ends up on the balance sheet. Think of it as the data's paper trail, except digital.

[HOST]: Why does that matter so much to an auditor specifically?

[EXPERT]: Because it directly supports audit trails. If I'm an auditor and I see a revenue figure on the income statement, data lineage lets me trace that number backward — through the general ledger, through the subledger, through the ERP transaction, all the way back to the original sales order or shipment record. That lets me verify where the number came from and confirm how it changed at each step.

[HOST]: So it's not just a nice-to-have — it's actually how you'd substantiate a financial statement assertion?

[EXPERT]: Exactly, and this is a key application point for the exam. If I want to test the existence assertion for revenue — did this revenue actually happen — data lineage lets me walk from the reported number back to supporting source documentation. Without lineage, I can't do that walkthrough with any confidence, because I don't actually know how the number was constructed or what transformations touched it along the way.

[HOST]: And I imagine this connects back to ITGCs too?

[EXPERT]: Directly. Remember from Series 3 — IT General Controls include change management controls, which govern how systems and the logic within them get modified. If data lineage is broken or undocumented, an auditor testing change management controls has no way to confirm that a system change didn't silently corrupt the way data flows and transforms. A break in lineage undermines your ability to test ITGCs with any real confidence — you're testing controls over a black box.

[HOST]: That's a strong argument for why this is foundational rather than a side topic.

[EXPERT]: It really is. Okay, last piece of the puzzle for today: what happens to data at the end of its life? That's retention and disposal policy.

[HOST]: Two different things, I assume — how long you keep it, and how you get rid of it?

[EXPERT]: Exactly right, and the exam tests both halves. Retention policy specifies how long data must be kept, and that's driven by regulatory, tax, and legal requirements — think IRS recordkeeping rules for tax records, or industry-specific regulations that mandate multi-year retention of certain transaction data. [pauses] The organization doesn't get to just decide "we'll keep this for six months" if a regulation says seven years.

[HOST]: Got it. And disposal?

[EXPERT]: Disposal policy requires that once the retention period actually ends, the data is destroyed securely and irreversibly. We're talking methods like cryptographic erasure — destroying the encryption keys so encrypted data becomes permanently unreadable — or physical destruction of storage media, like shredding a hard drive. [pauses] And here's the exam trap I really want to flag: simple deletion is NOT the same as secure disposal. If you drag a file to the trash and empty it, in most systems that data is still technically recoverable with the right tools. The exam wants you to recognize that a policy requiring "disposal" means genuinely irreversible destruction, not a basic delete command.

[HOST]: So "delete" and "securely dispose" are not synonyms on this exam.

[EXPERT]: Not even close, and that's a distinction I've seen trip up a lot of candidates. Secure disposal reduces risk exposure — you don't want old customer data recoverable years after you thought you deleted it — and it's often a direct requirement of privacy regulations, which we touched on back in Episode 16 with GDPR and CCPA.

[HOST]: Great callback. Alright, let's put this all together with a practice question. I'll read it, you walk me through the logic.

[EXPERT]: Let's do it!

[HOST]: Okay. "A company's data governance policy requires that a designated individual approve all new access requests to the payroll data domain and is accountable for that domain's overall data quality. Which role does this individual hold? A) Data Custodian. B) Data Steward. C) Data Owner. D) Database Administrator."

[EXPERT]: Alright, let's eliminate. [pauses] Option A, Data Custodian — that's a technical role focused on safe storage and technical protection, not on approving access or being accountable for overall data quality. Eliminate. Option D, Database Administrator — that's really just a specific job title under the Custodian umbrella, focused on technical execution, not on accountability for quality decisions. Eliminate. Option B, Data Steward — the Steward manages day-to-day data quality rules and definitions, which is close, but the question specifically says "accountable for that domain's overall data quality" — that's a stronger, higher-level statement than the Steward's role. [pauses] That leaves C, Data Owner — the individual accountable for a specific data domain, including approving access and owning overall quality outcomes. The answer is C.

[HOST]: I see how "accountable" was the signal word there.

[EXPERT]: Exactly — anytime you see "accountable for the domain" or "ultimately responsible," your brain should go straight to Data Owner. If instead the question said "defines the validation rules for what counts as a valid payroll record," that would point you to Data Steward. And if it said "configures the database permissions to restrict access," that's the Data Custodian.

[HOST]: That's a really clean decision tree. Let me try one more, if you don't mind quizzing me.

[EXPERT]: Go for it.

[HOST]: "An auditor notes that shipment records in the warehouse system total 1,200 for the month, but only 1,150 corresponding revenue transactions were recorded in the general ledger. Which data quality dimension is most likely deficient?" And I'll give myself the choices: A) Accuracy, B) Completeness, C) Consistency, D) Timeliness.

[EXPERT]: What do you think?

[HOST]: My instinct is completeness — there are 50 shipments with no matching revenue entry, so something's missing from the ledger.

[EXPERT]: That's exactly right, and for exactly the right reason. It's tempting to think "consistency," since we're comparing two systems, but consistency would apply if both systems had records that simply disagreed with each other — like both showing 1,200 shipments but different dollar amounts. Here, the issue is that data is flat-out absent from one system. That's a completeness failure, not a consistency failure. Nicely reasoned.

[HOST]: Thank you! [laughs] Alright, as we start wrapping up, what are the must-knows from today?

[EXPERT]: Four things. First: a data governance framework exists to manage data as a strategic asset with clear accountability, quality standards, and lifecycle management — and it directly supports reliable financial reporting and IT General Controls. Second: the three roles — Data Owner is accountable for the domain, Data Steward defines and monitors quality rules day-to-day, and Data Custodian technically protects and stores the data. Third: the four data quality dimensions — accuracy, completeness, consistency, and timeliness — each map to a specific kind of failure and often to a specific financial statement assertion. And fourth: data lineage supports audit trails by letting you trace a number back to its source, which is essential for both substantiating assertions and testing ITGCs, while retention and disposal policy requires keeping data as long as regulations demand and then destroying it irreversibly — not just deleting it.

[HOST]: Excellent summary. And what's coming up next?

[EXPERT]: Episode 22, we're moving into data analytics and continuous auditing and monitoring — how auditors actually use this well-governed data to run analytics, spot anomalies, and monitor controls in near real time. We'll also cover Key Risk Indicators and Key Performance Indicators. It maps to Gleim Study Unit 6.2, so if you're reading ahead, that's where to look.

[HOST]: Looking forward to it. And Matilda, before we go — homework for our listeners?

[EXPERT]: Before we wrap up, here's your homework — open Gleim and work through the MCQs for Study Unit 6.1. Focus on three things: scenarios asking you to identify which role — Owner, Steward, or Custodian — is accountable; scenarios asking you to name which data quality dimension has failed; and questions distinguishing retention requirements from secure disposal requirements. If you can nail those three patterns, you've got this study unit locked down.

[HOST]: Great advice. And listeners, the show notes have links to the glossary and cheat sheet for this episode, plus references on data governance frameworks and secure disposal standards so you can see exactly what's tested. Until next time, keep grinding through those MCQs, and remember — accountable, defines, protects. See you in Episode 22!
