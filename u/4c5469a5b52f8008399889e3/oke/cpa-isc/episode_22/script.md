# Episode 22: Data Analytics and Continuous Auditing/Monitoring

[HOST]: Welcome back to CPA ISC Prep. I'm your host, and as always, joining me is Professor Matilda Reyes, a CPA — Certified Public Accountant — and former Big Four audit manager with fifteen years of experience, now helping candidates get across the finish line on the Information Systems and Controls Discipline section. Matilda, welcome back.

[EXPERT]: Great to be back! We're deep into Series 6 now — the data governance and analytics series — and I'm excited about today's episode because it builds directly on what we covered last time.

[HOST]: Right, Episode 21 was data governance frameworks and data quality — data owners, data stewards, data lineage, the whole foundation of "is our data trustworthy." Quick recap for anyone who needs it — why does that matter for today's topic?

[EXPERT]: Because everything we're discussing today is only as good as the data underneath it. [pauses] Think about it — if you build a fraud detection model or a monitoring dashboard on top of ungoverned, low-quality data — data with duplicate records, missing fields, inconsistent formats — your analytics are going to generate garbage. Garbage in, garbage out. Data governance and data quality, which we covered in Episode 21, are the precondition. Today, we're asking: okay, assuming we have good, governed data — what do we actually do with it to catch problems and manage risk on an ongoing basis?

[HOST]: That's a perfect setup. So let's get into it. Today's episode covers data analytics and continuous auditing and monitoring — Gleim Study Unit 6.2. And I have to be honest, when I first saw "continuous auditing" and "continuous monitoring" side by side, I thought they were basically the same thing.

[EXPERT]: [laughs] You and every CPA candidate who has ever sat for this exam. This is probably the single most commonly mistested distinction in this entire study unit, so I want us to spend real time on it before we go anywhere else. Here's the one sentence I want burned into your memory: continuous auditing is performed by the auditor; continuous monitoring is performed by management. [pauses] That's the whole exam question, ninety percent of the time. Who is doing the activity?

[HOST]: Auditor versus management. Okay, but why would both groups be doing something that sounds so similar?

[EXPERT]: Because they're doing it for different reasons, even though the underlying technology can look almost identical. Continuous auditing is an audit methodology. The auditor — internal or external — uses technology to perform audit procedures, like tests of controls or substantive testing, on a continuous or near-continuous basis instead of waiting for the traditional annual or periodic audit cycle. The purpose is independent assurance. The auditor is still the auditor — objective, arm's length — just running procedures more frequently, sometimes even in near-real-time, using automated tools and continuous data extraction.

[HOST]: So instead of testing a sample of transactions once a year, the auditor's software might be pulling and testing transactions constantly?

[EXPERT]: Exactly. Instead of "let's sample 40 transactions from the year," continuous auditing might mean "let's test every transaction, every day, as it posts." Same audit objective — testing controls, testing balances — just executed continuously rather than periodically. Continuous monitoring is the mirror image of that, but on management's side — it's an operational activity where management uses automated tools to monitor its own controls and transactions on an ongoing basis, as part of management's own internal control responsibilities. This connects directly to COSO — the Committee of Sponsoring Organizations — and specifically to COSO's monitoring component, one of the five components of the Internal Control–Integrated Framework you already know from AUD. Monitoring, in COSO's framework, is management's job — making sure the other four components of internal control are actually present and functioning, on an ongoing basis.

[HOST]: So if I picture a dashboard that flags unusual system access attempts, and it's management's IT security team watching that dashboard as part of their day-to-day operations — that's continuous monitoring?

[EXPERT]: That's continuous monitoring, yes. Now flip it — if the internal audit department, or an external auditor, builds a similar-looking dashboard specifically to independently test whether access controls are operating effectively, as part of an audit engagement — that's continuous auditing. Same kind of technology. Same kind of data. Completely different party, and completely different purpose.

[HOST]: I want to make sure I've got the "why" locked in too, not just the "who."

[EXPERT]: Good instinct, because the exam tests both. Continuous auditing exists to provide independent assurance — it's about the auditor forming an opinion or conclusion on whether controls or transactions are functioning as they should, free from management's influence. Continuous monitoring exists for operational risk management — it's management watching its own house, in real time, so it can respond to problems quickly, before they snowball. [pauses] One more way to anchor it: continuous monitoring is management's smoke detector in every room of the house. Continuous auditing is the independent fire marshal who periodically — or now, continuously — comes in and tests whether those smoke detectors are actually wired correctly and working. And here's a nuance worth keeping in your back pocket for harder MCQs — continuous auditing can actually include the auditor testing whether management's continuous monitoring activities themselves are designed and operating effectively. So there's a layered relationship: management monitors its own controls continuously; the auditor may then independently and continuously test whether that monitoring is trustworthy.

[HOST]: Management's smoke detectors, the fire marshal testing the smoke detectors — and they can even be looking at the same underlying event, just from different chairs. That's a great nuance. Okay, let's shift to the tools that make both of these possible — data analytics techniques, especially for fraud risk assessment. What's in that toolkit?

[EXPERT]: Several techniques show up repeatedly on the exam, and I want to walk through each one because they test specifics, not just the general concept of "using data analytics." First: outlier or anomaly detection. This is statistical analysis that identifies transactions deviating from expected patterns — say, a vendor that's normally paid around two thousand dollars a month suddenly gets a payment for eighty thousand dollars. That's an outlier, and it gets flagged for investigation.

[HOST]: That seems intuitive — anything that looks statistically "weird" gets a second look.

[EXPERT]: Right. Second technique: Benford's Law analysis. This one sounds obscure, but it shows up on the exam, so let's make sure you actually understand it rather than just memorizing the name. Benford's Law is a statistical principle that describes the expected frequency distribution of leading digits in naturally occurring numerical datasets. Naturally occurring numbers — think expense reports, invoice amounts, transaction values — don't have leading digits distributed evenly from one through nine. The digit "1" appears as the leading digit far more often than "9," and there's a predictable curve.

[HOST]: Wait, that's counterintuitive. Why would "1" show up more often than "9" as a leading digit in real data?

[EXPERT]: It's a mathematical property of naturally occurring, unmanipulated numbers across many orders of magnitude — observed across everything from population data to accounting records to river lengths. [laughs] It sounds almost magical, but it's well-documented. The exam doesn't need you to derive why it works — it needs you to know what it's used for: when someone fabricates numbers, they tend to use digits more evenly, or favor certain "round-sounding" digits, and that actual distribution deviates from the expected Benford curve. When auditors or fraud examiners see data that doesn't follow the expected distribution, that's a red flag worth investigating for fabricated or manipulated numbers. So the key distinction is: outlier detection catches "this real transaction looks unusual." Benford's Law catches "this set of numbers doesn't look like it occurred naturally — someone may have made it up."

[HOST]: Got it. What's next in the toolkit?

[EXPERT]: Third technique: duplicate payment testing. This looks for transactions with matching combinations — same vendor, same amount, same invoice number, same date, or close variations of those — that suggest a payment was processed twice, whether by error or by design. The fraud angle is that someone might slightly alter one field — change the invoice number by a digit — specifically to get a duplicate payment through without detection. That's why the testing usually includes fuzzy matching, not just exact matching. [pauses] Fourth: journal entry testing. This is heavily tested and connects directly back to AU-C Section 240 from your AUD studies — the auditor's consideration of fraud. Journal entry testing flags entries posted by unusual users — someone outside the normal accounting team — at unusual times, like on a weekend or at three in the morning, to unusual accounts, or entries with suspiciously round dollar amounts.

[HOST]: Unusual user, unusual time, unusual account. That's basically profiling the entry itself for "does this look like normal business," right?

[EXPERT]: Exactly. And fifth: trend and ratio analysis — comparing current-period data against historical trends or expected ratios to flag variances that don't have an obvious business explanation. If gross margin suddenly jumps five points with no change in pricing or cost structure, that's worth asking about.

[HOST]: Okay, that's five solid techniques. Now, how do KRIs and KPIs fit into all of this? I know those are two more acronyms candidates mix up.

[EXPERT]: They are, and here's the clean way to separate them. A KRI — key risk indicator — is a forward-looking, leading metric. It signals increasing risk exposure before a problem actually materializes. Think rising system downtime, an increasing number of failed login attempts, or a growing count of manual journal entry overrides. None of those are problems yet — they're warning signs that risk is building.

[HOST]: So a KRI is like a weather forecast — "conditions are turning risky" — not the storm itself?

[EXPERT]: That's a great way to put it. Now, a KPI — key performance indicator — is different. It measures how well a process or control is actually performing against a target. It's more lagging, more operational. Think: percentage of bank reconciliations completed on time, or percentage of quarterly access reviews completed by their deadline. A KPI tells you how you did. A KRI tells you what might be coming. And here's how it threads together with what we already covered: both KRIs and KPIs feed continuous monitoring dashboards. That's management — remember, continuous monitoring is management's activity — getting near-real-time visibility into both rising risk and control performance, so leadership and those charged with governance, like the audit committee, can see trends as they develop rather than waiting for a quarterly or annual report.

[HOST]: So the picture forming here is: management builds dashboards fed by KRIs and KPIs as part of continuous monitoring, using data analytics techniques like outlier detection and journal entry testing to catch problems. And separately, the auditor might run continuous auditing procedures — potentially testing that very same monitoring program — to provide independent assurance.

[EXPERT]: That's the whole picture, and if you can articulate it exactly like you just did, you're in great shape for this study unit.

[HOST]: Let's talk limitations, though, because I imagine the exam doesn't want candidates thinking "just turn on the analytics and fraud gets caught automatically."

[EXPERT]: No, and this is where professional judgment comes back in — a theme you've heard throughout this entire podcast series. Automated analytics can flag anomalies, but they cannot determine intent or root cause. A flagged transaction is a lead, not a conclusion. Maybe that eighty-thousand-dollar vendor payment was a legitimate one-time capital purchase. Maybe it was fraud. The analytics tool doesn't know — a human has to investigate.

[HOST]: So the tool says "look here," but it doesn't say "here's what happened and why"?

[EXPERT]: Exactly. And there are real statistical limitations too — false positives and false negatives are common. If your thresholds are too sensitive, you get flooded with false positives, and reviewers start experiencing what we call alert fatigue — they get desensitized, and they start dismissing or rubber-stamping flags without real investigation, which defeats the entire purpose. If your thresholds are too loose, you get false negatives — real fraud slips through undetected because it didn't trip the model. That's exactly the exam's point: professional judgment and professional skepticism remain necessary to investigate flagged items, corroborate them with other evidence, and reach an actual conclusion. Over-reliance on automated tools without judgment can miss well-disguised fraud — especially fraud involving collusion or management override of controls, which analytics alone often can't detect because the transaction might look perfectly normal on its face. Analytics are a powerful supplement to professional judgment, never a replacement for it.

[HOST]: That's a really important nuance, especially with how much AI and automation gets hyped right now. Let's make sure it's locked in with an MCQ.

[EXPERT]: Let's do it.

[HOST]: Here's a CPA exam-style question. "A company's internal IT department uses an automated dashboard to track failed login attempts, system downtime, and unauthorized access alerts on an ongoing basis, as part of its own risk management responsibilities. This activity is best described as: A) Continuous auditing, because it uses automated tools to test controls. B) Continuous monitoring, because it is performed by management as an operational risk management activity. C) Substantive analytical procedures, because it involves data analysis. D) A test of controls performed by the external auditor."

[EXPERT]: Let's eliminate, one at a time. Option A — continuous auditing — the scenario explicitly says "internal IT department" tracking this "as part of its own risk management responsibilities." That's management, not an auditor performing independent audit procedures. Continuous auditing requires the auditor to be the one performing the activity. Eliminate A. [pauses] Option C — substantive analytical procedures — that's an audit procedure term specifically referring to evaluating financial information through analysis of plausible relationships, and it's something an auditor performs during a financial statement audit, not something IT operations does as ongoing risk management. It's also not really what's described here — this is an ongoing monitoring dashboard, not a discrete audit procedure. Eliminate C. Option D — a test of controls performed by the external auditor — again, the scenario says the IT department is doing this as part of its own responsibilities. There's no external auditor mentioned at all. Eliminate D.

[HOST]: So that leaves B.

[EXPERT]: That leaves B — continuous monitoring, because it is performed by management as an operational risk management activity. Notice why: the scenario gave you two clues simultaneously — WHO is doing it, "internal IT department... as part of its own risk management responsibilities," and WHY, ongoing operational risk management, not independent assurance. If this same dashboard had been built and run by the external auditor specifically to independently test whether access controls were operating effectively as part of an audit engagement, it would have been continuous auditing instead — same technology, completely different answer. When you see a continuous-auditing-versus-continuous-monitoring question, your first move should always be to identify who is performing the activity and why — not to get distracted by the technology described.

[HOST]: Great walkthrough. Okay, let's start wrapping up. What are the absolute must-knows from today?

[EXPERT]: Four things. First: continuous auditing is performed by the auditor for independent assurance; continuous monitoring is performed by management for operational risk management — know the who and the why, because that's tested constantly. Second: data analytics techniques like outlier detection, Benford's Law analysis, duplicate payment testing, journal entry testing, and trend analysis all support fraud risk assessment, and each one catches a slightly different flavor of problem. Third: KRIs are forward-looking, leading risk signals; KPIs are lagging performance metrics against a target — both feed continuous monitoring dashboards. And fourth: automated analytics flag anomalies, but they can't determine intent or root cause — professional judgment and skepticism are still required to investigate, corroborate, and conclude.

[HOST]: Perfect summary. What's next?

[EXPERT]: Episode 23 moves into emerging technology — artificial intelligence, or AI, blockchain, and robotic process automation, or RPA, and how each of those shows up in business processes and the controls around them. That maps to Gleim Study Unit 6.3, so if you want to read ahead, that's where to look.

[HOST]: Looking forward to that one. Matilda, before we go — homework for our listeners?

[EXPERT]: Open up Gleim and work through the Study Unit 6.2 multiple choice questions. Focus on three themes specifically: first, correctly identifying whether a described continuous activity is continuous auditing or continuous monitoring based on who's performing it and why; second, matching a described fraud scenario to the right data analytics technique — outlier detection, Benford's Law, duplicate testing, or journal entry testing; and third, correctly classifying a given metric as a KRI or a KPI. Nail those three themes and Study Unit 6.2 is locked down.

[HOST]: Great advice to close us out. And to everyone listening — the show notes have the comparison table, the cheat sheet, and links to the AICPA and COSO guidance referenced today. Next time, we get into AI, blockchain, and RPA. Until then — keep grinding through those MCQs, and remember: who's doing it, and why, is the whole question. See you in Episode 23!
