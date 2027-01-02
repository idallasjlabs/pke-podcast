# Episode 11 Script: Sampling — Statistical and Non-Statistical Approaches

[HOST]: Welcome back to CPA AUD Exam Prep! I'm your host, and we're diving into Episode 11 today. We've covered a lot of ground — from GAAS fundamentals to internal controls and evidence gathering. Today we're tackling something that honestly makes me a little nervous: sampling. [pauses] I mean, how do you decide to test just a portion of transactions and still feel confident about your conclusions?

[EXPERT]: [laughs] You're not alone in that feeling! Sampling is one of those topics that seems deceptively simple but has some real nuance to it. And here's the thing — auditors face this exact dilemma every single day. Let me start with a story that'll frame why this matters so much.

[HOST]: Please do, because I need to understand the stakes here.

[EXPERT]: A few years back, I was working on a large retail client's audit. We were testing accounts receivable confirmations — about 50,000 customer accounts totaling $200 million. The engagement partner had to decide: do we use statistical sampling or non-statistical sampling? The choice seemed technical, almost academic. [pauses] But here's what happened: the statistical approach led us to discover a systematic billing error that was material to the financial statements. If we'd gone with a purely judgmental, non-statistical approach, we might have missed it entirely.

[HOST]: Wow, so the sampling method itself can determine whether you catch material misstatements? That's... that's huge.

[EXPERT]: Exactly. And that's why we need to understand both approaches — statistical and non-statistical sampling — and when to use each one. The CPA exam will test you on these decisions, but more importantly, your future clients are depending on you to make the right choice.

[HOST]: Okay, let's start with the basics then. What's the fundamental difference between statistical and non-statistical sampling?

[EXPERT]: Great question. Statistical sampling uses probability theory to measure sampling risk and evaluate results. Think of it like this — it's mathematical. We can quantify exactly how confident we are in our conclusions. Non-statistical sampling, on the other hand, relies on the auditor's professional judgment. It's more art than science.

[HOST]: So statistical is more... scientific? Does that make it better?

[EXPERT]: Not necessarily! And that's a common misconception. Both approaches can be effective when applied properly. The key is understanding when each one makes sense. Statistical sampling gives you measurable confidence levels, but it requires larger sample sizes and more complex calculations. Non-statistical sampling is more flexible and efficient, but you can't quantify your confidence level.

[HOST]: I'm getting confused about something from our earlier episodes. How does this relate to the audit risk model we covered back in Episode 5?

[EXPERT]: Perfect connection! Remember the audit risk model: AR equals IR times CR times DR. When we're doing sampling, we're directly dealing with detection risk — the risk that our audit procedures won't detect a material misstatement. [pauses] Sampling introduces what we call "sampling risk" — the chance that our sample-based conclusion differs from what we'd conclude if we tested the entire population.

[HOST]: Ah, so sampling risk is a component of detection risk?

[EXPERT]: Exactly! And here's where it gets interesting. There's also non-sampling risk — things like applying the wrong audit procedure or misinterpreting results. But sampling risk is unique because we can actually measure and control it with statistical methods.

[HOST]: Okay, so when we're talking about sampling, we're usually testing controls, right? Like in Episode 9 when we covered internal control testing?

[EXPERT]: That's one major application, yes. We call that attribute sampling — we're testing the rate of compliance with prescribed controls. But sampling also applies to substantive testing of account balances. Today we're focusing on attribute sampling since that's where most auditors start.

[HOST]: Got it. So walk me through how attribute sampling actually works.

[EXPERT]: Let's use a concrete example. Say you're testing purchase order approvals — you want to know if the client's control requiring supervisor approval is working effectively. You have 10,000 purchase orders for the year, and you need to determine your sample size.

[HOST]: How do I even begin to figure out how many to test?

[EXPERT]: Four key factors drive your sample size. First is your confidence level — typically 90% or 95%. Second is the tolerable deviation rate — the maximum error rate you're willing to accept. Third is the expected population deviation rate — your best guess of actual errors. And fourth is population size, though this usually has minimal impact.

[HOST]: Wait, let me make sure I understand this. If I set a tolerable deviation rate of, say, 5%, I'm saying I can live with up to 5% of purchase orders lacking proper approval?

[EXPERT]: Exactly! And that tolerable deviation rate connects directly back to your risk assessment. If you're planning to rely heavily on this control, you'd set a lower tolerable rate — maybe 2% or 3%. If it's a less critical control, you might accept 7% or 8%.

[HOST]: And the expected deviation rate — how do I even estimate that?

[EXPERT]: Great question. You'd look at prior year results, inquiry with management, maybe test a small preliminary sample. Let's say based on last year, you expect about 1% deviation rate. [pauses] Now here's where the math comes in. You'd use statistical tables to determine sample size.

[HOST]: I have to admit, the statistical tables intimidate me. Can you walk through a calculation?

[EXPERT]: Absolutely. Let's say we want 95% confidence, 5% tolerable deviation rate, 1% expected deviation rate. Looking at the statistical table... [pauses] we'd need a sample size of about 93 items.

[HOST]: Only 93 out of 10,000? That seems small.

[EXPERT]: It does seem counterintuitive! But that's the power of statistical theory. The sample size is driven more by your precision requirements than by population size. Whether you have 1,000 items or 100,000 items, if you want the same level of precision, your sample size stays roughly the same.

[HOST]: Okay, so I test my 93 purchase orders. Let's say I find 2 that lack proper approval. What happens next?

[EXPERT]: Now you calculate what's called the upper deviation limit. You take your sample deviation rate — that's 2 divided by 93, or about 2.15% — and add an allowance for sampling risk. Using the statistical tables again, your upper deviation limit might be around 6.2%.

[HOST]: And since 6.2% is higher than my tolerable rate of 5%, that means...

[EXPERT]: The control isn't operating effectively! You can't rely on it as planned. You'd need to either test more items, modify your control reliance, or increase substantive testing. This is where sampling results directly impact your audit strategy.

[HOST]: This is making sense now. But what about non-statistical sampling? When would I choose that instead?

[EXPERT]: Non-statistical sampling is often more practical for smaller populations or when you need flexibility in sample selection. You still consider the same factors — confidence level, tolerable rate, expected rate — but you use professional judgment instead of statistical tables.

[HOST]: So I might judgmentally select 60 items instead of calculating 93 statistically?

[EXPERT]: Right, but here's the key difference: with non-statistical sampling, you can't quantify your confidence level. You might be 95% confident, or 85%, or 75% — you just don't know. The trade-off is efficiency and flexibility versus measurable precision.

[HOST]: When would you choose one approach over the other?

[EXPERT]: Statistical sampling is great when you need to defend your conclusions quantitatively, when you have large populations, or when the control is critical to your audit strategy. Non-statistical works well for smaller populations, when you need to use judgment in selection, or when efficiency is paramount. [pauses] In practice, many firms use non-statistical for most control testing and reserve statistical methods for high-risk areas or large populations.

[HOST]: What about the actual selection of items? Do I just pick them randomly?

[EXPERT]: There are several selection methods. Random number generation is one approach. Systematic selection is popular too — you calculate an interval, pick a random starting point, then select every nth item. For example, if you need 93 items from 10,000, your interval is about 108. Start randomly at item 47, then select items 155, 263, 371, and so on.

[HOST]: That makes sense. What about stratified sampling? I saw that mentioned in the curriculum.

[EXPERT]: Stratified sampling is when you divide the population into subgroups and sample from each stratum. [pauses] Let's say your purchase orders range from $100 to $100,000. You might stratify by amount — small, medium, and large — and sample from each group. This often improves efficiency because you can focus more attention on higher-risk strata.

[HOST]: I'm starting to see how this all fits together. But I'm wondering about documentation. What do I need to document for both approaches?

[EXPERT]: Documentation is crucial for both methods. For statistical sampling, you document your confidence level, tolerable and expected deviation rates, sample size calculation, selection method, and detailed results including the upper deviation limit calculation. For non-statistical sampling, you document the same factors but explain your judgmental decisions instead of showing calculations.

[HOST]: Are there common mistakes auditors make with sampling?

[EXPERT]: [laughs] Oh yes! One big mistake is thinking statistical sampling is always "better" than non-statistical. Another is using inappropriate selection methods — like always picking the first items in a file instead of using random or systematic selection. And many auditors struggle with interpreting results correctly, especially when deviation rates are right at the borderline.

[HOST]: Speaking of borderline results, what if my upper deviation limit is 5.1% and my tolerable rate is 5%? Is that a clear rejection of the control?

[EXPERT]: That's where professional judgment comes in, even with statistical sampling! You'd consider the nature of the deviations, whether they represent actual control failures or documentation issues, and the overall control environment. A slight exceedance might not require abandoning control reliance entirely, but it would definitely warrant additional consideration.

[HOST]: This connects back to our Episode 8 discussion on materiality, doesn't it?

[EXPERT]: Absolutely! The tolerable deviation rate should relate to your materiality judgments. If a control prevents material misstatements, you'd set a lower tolerable rate than for a control that only prevents smaller errors. Everything in auditing connects back to materiality and risk.

[HOST]: Let me make sure I understand the big picture. We use sampling to test controls efficiently, we can choose statistical or non-statistical approaches based on our needs, and the results directly impact our audit strategy and control reliance decisions?

[EXPERT]: Perfect summary! And remember, sampling isn't appropriate for every situation. If you're testing a small population — say, 20 significant contracts — you might just test them all. If you're looking for related party transactions or management override, sampling probably isn't the right approach since you need to be more targeted.

[HOST]: When would I definitely use 100% testing instead of sampling?

[EXPERT]: Great question. Use 100% testing when the population is small, when you're looking for specific items like related party transactions, when the risk is very high, or when it's actually more efficient than sampling. [pauses] Also, if you're testing automated controls, you might test the entire population electronically rather than sampling.

[HOST]: How does this all translate to CPA exam success? What should I focus on?

[EXPERT]: The exam loves testing your understanding of when to use each approach, how sample size factors relate to each other, and how to interpret results. Practice calculating sample sizes using the statistical tables, but also understand the conceptual relationships. If expected deviation rate increases, sample size increases. If tolerable rate increases, sample size decreases. These inverse relationships are frequently tested.

[HOST]: Any memory tricks for keeping the relationships straight?

[EXPERT]: [laughs] Here's one that works: think about confidence. If you want MORE confidence, you need a BIGGER sample. If you can tolerate MORE errors, you need a SMALLER sample. If you expect MORE errors, you need a BIGGER sample to maintain the same confidence level. The logic follows intuition once you think about it that way.

[HOST]: That's helpful! Before we wrap up, how does this set us up for future topics?

[EXPERT]: Today we focused on attribute sampling for control testing. Next, we'll dive into variables sampling for substantive testing — things like testing account balances and transaction amounts. The principles are similar, but the calculations and objectives are different. We'll also cover dual-purpose testing, where you test controls and substantive details simultaneously.

[HOST]: And I imagine variables sampling gets more complex since we're dealing with dollar amounts instead of just deviation rates?

[EXPERT]: Exactly! Instead of asking "what's the deviation rate," we're asking "what's the likely misstatement amount." We'll cover classical variables sampling, probability-proportional-to-size sampling, and when each approach makes sense. [pauses] But the foundation we built today — understanding sampling risk, selection methods, and the relationship between risk and sample size — that all carries forward.

[HOST]: Perfect. So our key takeaway for today: sampling is a powerful tool that lets us draw conclusions about entire populations by testing just a portion, but we need to understand both statistical and non-statistical approaches and choose the right one for each situation.

[EXPERT]: And remember, whether you choose statistical or non-statistical sampling, the goal is the same: obtaining sufficient appropriate audit evidence to support your conclusions. The method is just the means to that end.

[HOST]: Excellent. Thanks for walking through sampling with me today. I feel much more confident about these concepts now, and I can see how they fit into the bigger audit framework we've been building throughout this series.

[EXPERT]: My pleasure! Keep practicing those sample size calculations and thinking about when you'd choose each approach. That combination of technical knowledge and professional judgment is exactly what the CPA exam is testing.

[HOST]: And to our listeners, make sure you've mastered the materiality concepts from Episode 8 and the internal control testing principles from Episode 9, because they all work together with today's sampling concepts. Next time, we'll tackle variables sampling and substantive testing applications. Until then, keep studying!

[EXPERT]: See you next time!
