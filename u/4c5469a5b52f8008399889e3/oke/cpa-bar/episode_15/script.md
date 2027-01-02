# Episode 15: Derivatives and Hedge Accounting Under ASC 815

[HOST]: Welcome back to CPA BAR Prep, the podcast that's your study companion for the Business Analysis and Reporting Discipline section of the CPA exam — that's Certified Public Accountant, for anyone just tuning in. I'm your host, and back with me again is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, now a full-time CPA exam tutor. Matilda, welcome back.

[EXPERT]: Great to be back! Last episode we were knee-deep in stock compensation — grant-date fair value, graded vesting, all of it. Today we're doing something a little different, and honestly, I think candidates find this one satisfying once it clicks.

[HOST]: So, quick recap for anyone keeping score. Episode 14 was Stock Compensation Under ASC 718 — Accounting Standards Codification Topic 718 — that's Gleim Study Unit 4.2. Today we're on Study Unit 4.3, and this is episode three of four in our Advanced Technical Accounting series. Episode 16 will wrap the series with business combinations.

[EXPERT]: Right. And here's what's different about today compared to most of what we've covered in this series — we're not starting from zero.

[HOST]: What do you mean?

[EXPERT]: Well, back in Episode 11 — Gleim Study Unit 3.3 — we spent a whole episode on financial risk management. We covered forwards, futures, options, swaps, and the basic idea of hedging interest rate, currency, and commodity risk. [pauses] Today, I'm going to assume you remember all of that. We are not re-explaining what a swap is. We're answering a completely different question: once you've got a derivative on your books, how do you actually account for it?

[HOST]: Okay, so this is less "what is a derivative" and more "how does it hit the financial statements."

[EXPERT]: Exactly. And I want to be upfront — this is one of the higher-yield topics on BAR. The exam does not care whether you can draw a payoff diagram for a swap. It cares whether you can correctly route a gain or loss to the right place. Get that wrong, and you'll miss questions that are actually testing something pretty mechanical once you know the rule.

[HOST]: Alright, let's build up to that. Where do we start?

[EXPERT]: We start with the actual accounting definition. Under ASC 815 — Derivatives and Hedging — a contract has to meet three criteria to even BE a derivative for accounting purposes. First, it has one or more underlyings and one or more notional amounts or payment provisions. Second, it requires no initial net investment, or an initial net investment that's smaller than what you'd need for other contract types that respond similarly to market factors. And third, its terms require or permit net settlement — or there's an asset readily convertible to cash, or a market mechanism that facilitates net settlement.

[HOST]: Okay, that's a mouthful. Can you make that concrete?

[EXPERT]: Sure. Take a forward contract to buy ten thousand bushels of wheat at a fixed price in six months. The underlying is the price of wheat. The notional amount is ten thousand bushels. Check on criterion one. [pauses] You don't pay anything upfront to enter a forward — no initial net investment. Check on criterion two. And at settlement, instead of physically exchanging wheat, the contract lets you just settle the difference in cash — that's net settlement. Check on criterion three. All three boxes checked — that's a derivative under ASC 815.

[HOST]: And if it failed one of those criteria?

[EXPERT]: Then it doesn't get derivative accounting at all. It might just be an ordinary executory contract, sitting off-balance-sheet like any other purchase commitment. This matters because the exam sometimes describes a contract that LOOKS like a derivative but is missing one leg of the definition — usually the net settlement piece — and the correct answer is "not a derivative under ASC 815."

[HOST]: Got it. So step one is always: does this even qualify? Now, assuming it does qualify — that's where hedge accounting comes in?

[EXPERT]: That's exactly where it gets interesting, and this is the heart of today's episode. [pauses] There are two hedge types you absolutely must be able to distinguish on the exam: fair value hedges and cash flow hedges. Get the label right, and the accounting basically falls into place. Get the label wrong, and you'll book everything backwards.

[HOST]: Let's do fair value hedges first.

[EXPERT]: A fair value hedge is used when you're hedging exposure to changes in the fair value of something you already recognize on your balance sheet — a recognized asset, a recognized liability, or an unrecognized firm commitment. Classic example: you've issued fixed-rate debt. If market interest rates move, the fair value of that fixed-rate debt moves too — even though you don't normally remeasure debt to fair value under historical cost accounting. A fair value hedge says: because you're hedging THIS specific fair value exposure, both the derivative AND the hedged item get remeasured to fair value each period, and both the gain and the loss go straight to earnings. Ideally, they offset.

[HOST]: So in a fair value hedge, the thing you're hedging — the debt, in this case — actually gets remeasured too? I thought debt just sat at amortized cost.

[EXPERT]: Normally, yes. That's the whole point of fair value hedge accounting — it's an exception that says, for this specific hedged risk, we're going to mark the hedged item to fair value too, purely for the portion attributable to the hedged risk. That's what makes it different from cash flow hedges, which we'll get to in a second.

[HOST]: Okay, so what's the cash flow hedge version of this?

[EXPERT]: A cash flow hedge is used when you're hedging exposure to variability in future cash flows from a forecasted transaction — think variable-rate interest payments, or a forecasted purchase of a commodity at a price that hasn't been locked in yet. Classic example: you've got variable-rate debt, and you're worried rates will rise and push your interest payments up. You enter a swap to effectively lock in a fixed rate. [pauses] Here, the derivative still gets marked to fair value every period — that part's the same. But the hedged item — the variable-rate debt — does NOT get remeasured. Instead, the EFFECTIVE portion of the derivative's gain or loss goes into Other Comprehensive Income, OCI, and sits in Accumulated Other Comprehensive Income — AOCI — on the balance sheet, until the hedged transaction actually affects earnings. Then it gets reclassified out of AOCI and into earnings. The INEFFECTIVE portion, if there is one, goes straight to earnings immediately — no detour through OCI.

[HOST]: Okay, I want to make sure I've got the core distinction, because I feel like this is exactly the kind of thing the exam loves to flip on you. Fair value hedge — both sides go to earnings, right away. Cash flow hedge — the derivative goes to earnings too, but the effective portion of ITS gain or loss parks in OCI first, then comes out later when the actual cash flow hits earnings.

[EXPERT]: You just said the single most important sentence of this entire episode. [laughs] Say it again in your head every time you see a hedging question: fair value hedge, both sides to earnings now. Cash flow hedge, effective portion to OCI, then earnings later. If you remember nothing else from today, remember that.

[HOST]: And the trigger for which one applies — it's really about WHAT you're hedging. A recognized asset, liability, or firm commitment's fair value exposure — that's fair value hedge. A forecasted transaction's cash flow variability — that's cash flow hedge.

[EXPERT]: Precisely. And the single most common exam scenario that tests this: an interest rate swap hedging FIXED-rate debt is almost always a fair value hedge — you're worried about the debt's fair value moving as rates change. An interest rate swap hedging VARIABLE-rate debt is almost always a cash flow hedge — you're worried about your future interest payments bouncing around as rates change. Fixed-rate debt, fair value exposure, fair value hedge. Variable-rate debt, cash flow exposure, cash flow hedge.

[HOST]: Let's actually run the numbers on this, because I think it'll stick a lot better with real figures.

[EXPERT]: Let's do it. I'll give you the same basic instrument — a one million dollar notional interest rate swap — used two different ways, so you can see the accounting diverge.

[HOST]: Perfect, walk me through the fair value hedge version first.

[EXPERT]: Okay. Scenario one: On January 1st, our company issues one million dollars of five percent fixed-rate notes payable, at par. Same day, the company enters a one-year interest rate swap with a notional amount of one million dollars — the company receives fixed at five percent and pays variable, tied to a benchmark rate. This swap is designated as a fair value hedge of the fixed-rate notes. [pauses] By December 31st, market interest rates have risen. Two things happen. First, the swap's fair value drops — because receiving a fixed five percent is now less attractive when variable rates have gone up — so the swap becomes a liability worth fifteen thousand dollars to the company. Second, the fair value of the fixed-rate notes payable drops too — for the same reason, fixed-rate debt is worth less to the market when rates rise — so the notes' fair value falls to nine hundred eighty-five thousand dollars, a fifteen-thousand-dollar decrease from the one million dollar par value.

[HOST]: Okay, so both things moved by fifteen thousand dollars, just in different directions in terms of who's better or worse off?

[EXPERT]: Exactly, and here's where the accounting comes in. Two journal entries at year end. Entry one, marking the swap to fair value: debit Loss on Swap for fifteen thousand dollars, credit Swap Liability for fifteen thousand dollars. That loss hits earnings immediately.

[HOST]: Okay, debit Loss fifteen thousand, credit Swap Liability fifteen thousand. That balances.

[EXPERT]: Right. Entry two, marking the hedged item — the notes payable — to fair value for the hedged risk: debit Notes Payable, fair value hedge adjustment, for fifteen thousand dollars, credit Gain on Hedged Item for fifteen thousand dollars. That gain also hits earnings immediately.

[HOST]: So debit Notes Payable fifteen thousand, credit Gain fifteen thousand. That balances too. And now let's net it out — a fifteen-thousand-dollar loss on the swap, and a fifteen-thousand-dollar gain on the hedged debt.

[EXPERT]: They offset dollar for dollar. Net earnings impact: zero. That's a perfectly effective fair value hedge. The whole POINT of fair value hedge accounting is that both entries hit earnings in the same period, so if the hedge is doing its job, they cancel out and there's no P&L — profit and loss — noise. If the company hadn't hedged, the swap loss would've just sat there unmatched. Instead, ASC 815 lets us remeasure the debt too, specifically so the two gains and losses can offset.

[HOST]: That's satisfying. Both entries balance internally, and then they offset each other too. Now let's do the cash flow hedge version with the same swap.

[EXPERT]: Same notional, different setup. Scenario two: instead of fixed-rate debt, the company has one million dollars of VARIABLE-rate notes payable. Same January 1st, the company enters a swap — but now it's the mirror image: pay-fixed at five percent, receive-variable — designated as a cash flow hedge of the variable-rate interest payments. The company is worried rates will rise and push up its variable interest expense, so it swaps into an effectively fixed rate.

[HOST]: And rates did rise, same as before?

[EXPERT]: Same fact pattern — rates rose over the year. Because this swap pays fixed and receives variable, rising rates make IT more valuable — the company is now receiving a variable rate that's higher than the fixed rate it's paying out. So the swap's fair value increases to a fifteen-thousand-dollar asset. Same fifteen-thousand-dollar magnitude as before, just now it's a gain instead of a loss, because the swap is structured in the opposite direction.

[HOST]: Okay, so mark the swap to fair value first?

[EXPERT]: Right, and let's assume the hedge is fully effective, so the whole fifteen thousand dollars is the effective portion. Journal entry: debit Swap Asset for fifteen thousand dollars, credit OCI — Other Comprehensive Income — for fifteen thousand dollars.

[HOST]: Debit Swap Asset fifteen thousand, credit OCI fifteen thousand. Balances. And notice — nothing hit earnings yet.

[EXPERT]: That's the whole point of a cash flow hedge. The gain doesn't touch the income statement yet. It sits in Accumulated Other Comprehensive Income — AOCI — on the balance sheet, inside stockholders' equity, until the hedged transaction — the variable interest payment — actually affects earnings.

[HOST]: So when does it come out of AOCI?

[EXPERT]: As the company makes its actual variable-rate interest payments and records interest expense, it reclassifies a matching slice of AOCI into earnings to effectively convert that variable interest expense into a fixed rate economically. Let's say in the first quarter of the following year, five thousand dollars of that fifteen-thousand-dollar AOCI balance relates to the interest payment being recognized that quarter. The entry: debit AOCI for five thousand dollars, credit Interest Expense for five thousand dollars.

[HOST]: Debit AOCI five thousand, credit Interest Expense five thousand. That balances, and it reduces interest expense for the quarter — which makes sense, because the swap is generating value that's offsetting the higher variable payments the company's actually making.

[EXPERT]: Exactly right. And after that reclassification, the AOCI balance for this hedge drops from fifteen thousand dollars to ten thousand dollars, waiting to be reclassified in future periods as more hedged interest payments hit earnings. The roll-forward makes sense: fifteen thousand dollar beginning balance, minus five thousand dollars reclassified out, equals ten thousand dollars ending balance.

[HOST]: So to summarize both scenarios side by side — same one million dollar notional swap, same fifteen-thousand-dollar fair value change. In the fair value hedge, both the swap's loss and the debt's gain hit earnings immediately, and they offset. In the cash flow hedge, the swap's gain goes to OCI first, sits in AOCI, and only trickles into earnings as the actual hedged interest payments occur.

[EXPERT]: That's it exactly. And if you can hold onto that side-by-side picture, you've got the single highest-yield concept in this study unit locked down.

[HOST]: Now, before we get to a full MCQ, I want to ask about something you mentioned earlier — hedge effectiveness. It's not enough to just say "we're hedging," right?

[EXPERT]: Not even close. ASC 815 requires contemporaneous documentation at hedge inception — meaning you document it at the START, not after the fact. That documentation has to identify the risk management objective and strategy for undertaking the hedge, identify the hedging instrument, identify the hedged item or hedged transaction, and describe how hedge effectiveness will be assessed. If you don't have that documentation in place at inception, you don't get hedge accounting — full stop, no exceptions, no going back and creating it later.

[HOST]: And then there's ongoing testing too?

[EXPERT]: Right, the hedge has to be "highly effective" both at inception and on an ongoing basis. There are a few ways to test that. Critical terms match is a qualitative method — you're just confirming the critical terms of the hedging instrument and the hedged item line up: same notional, same maturity, same underlying. If the critical terms match, you can reasonably conclude the hedge will be highly effective without crunching numbers. On the quantitative side, you've got regression analysis and the dollar-offset method, which statistically or numerically compare how much the hedging instrument's value or cash flows move relative to the hedged item.

[HOST]: That sounds like it could get pretty burdensome for a routine hedge.

[EXPERT]: It used to be. That's actually why ASU 2017-12 — Targeted Improvements to Accounting for Hedging Activities — matters so much for the exam. That standard simplified effectiveness testing significantly. It expanded the situations where you can use a qualitative assessment instead of running regressions every quarter, it broadened the types of hedging strategies that qualify for hedge accounting, and for most cash flow and net investment hedges, it eliminated the need to separately measure and report hedge ineffectiveness at all — assuming the hedge remains highly effective. The exam likes to test whether you know ASU 2017-12 loosened these requirements, not tightened them.

[HOST]: Good to know — loosened, not tightened. Alright, let's put this all together with a full multiple choice question.

[EXPERT]: Let's do it.

[HOST]: Here's the question. "A company has variable-rate debt outstanding and enters into an interest rate swap under which it pays a fixed rate and receives a variable rate, in order to hedge the variability in its future interest payments. The swap is properly designated and qualifies as a highly effective hedge. In the period in which the swap's fair value increases, where should the effective portion of that gain be recognized? A) In earnings immediately, as part of interest expense. B) In Other Comprehensive Income, with subsequent reclassification to earnings as the hedged interest payments affect earnings. C) As a direct adjustment to the carrying value of the variable-rate debt. D) As a cumulative-effect adjustment to retained earnings."

[EXPERT]: Okay, let's eliminate one at a time. [pauses] Option A says earnings immediately. That's the fair value hedge treatment, not cash flow hedge treatment — and the fact pattern specifically describes hedging variability in FUTURE interest payments, which is a cash flow exposure, not a fair value exposure. Eliminate A. Option C says adjust the carrying value of the variable-rate debt directly. That's not how either hedge type works — you never directly adjust the hedged item's carrying value in a cash flow hedge, and even in a fair value hedge, you're marking the item to fair value through an adjustment account, not just arbitrarily changing its carrying value outside the hedge accounting framework. Eliminate C. Option D — cumulative-effect adjustment to retained earnings — that's a mechanism you'd see in something like a change in accounting principle, not routine hedge accounting. It has nothing to do with hedge gains and losses. Eliminate D.

[HOST]: So that leaves B.

[EXPERT]: B is correct — Other Comprehensive Income, with subsequent reclassification to earnings as the hedged interest payments affect earnings. This is textbook cash flow hedge treatment: variable-rate debt, hedging cash flow variability, effective portion parked in OCI until the hedged transaction hits earnings.

[HOST]: And the trap there was really option A, right? Because if you weren't paying attention to "variable-rate debt" and "future interest payments," you might default to "earnings immediately" because that sounds like the more straightforward answer.

[EXPERT]: That's exactly the trap. The exam is testing whether you noticed the word "variability" and "future" — those are cash flow hedge signal words. If the fact pattern instead said the company has FIXED-rate debt and is hedging changes in the debt's FAIR VALUE, then "earnings immediately" — option A — would flip to being correct, because that would be a fair value hedge. Same swap mechanics, completely different answer, because the underlying exposure changed.

[HOST]: That's a great illustration of why identifying the hedge type has to come first, before you even think about the journal entries.

[EXPERT]: Every single time. Read the fact pattern, ask "is this a recognized asset or liability's fair value exposure, or is this a forecasted transaction's cash flow exposure," THEN apply the accounting. If you try to memorize journal entries without nailing that classification step first, you'll mix them up under exam pressure.

[HOST]: Alright, let's bring this home. What are the must-know takeaways from today?

[EXPERT]: Four things. First — a contract is a derivative under ASC 815 if it has an underlying and notional, no or minimal initial net investment, and a net settlement provision. Second — fair value hedges remeasure BOTH the derivative and the hedged item to fair value, with both gains and losses hitting earnings currently, ideally offsetting. Third — cash flow hedges only remeasure the derivative; the effective portion goes to OCI and AOCI until the hedged transaction hits earnings, while the ineffective portion goes straight to earnings. And fourth — hedge accounting requires contemporaneous documentation at inception and ongoing effectiveness testing, and ASU 2017-12 made that testing meaningfully easier for most straightforward hedges.

[HOST]: And what's coming up next?

[EXPERT]: Episode 16 wraps up our Advanced Technical Accounting series with business combinations — advanced topics and pushdown accounting. We'll cover measurement period adjustments, contingent consideration, pushdown accounting elections, and step acquisitions. That's Gleim Study Unit 4.4, and it's the last episode before we move into governmental accounting.

[HOST]: Perfect. Matilda, homework for our listeners before we go?

[EXPERT]: Open up Gleim and work through the Study Unit 4.3 MCQs. Focus on three things: applying the three-part ASC 815 derivative definition to fact patterns, correctly classifying a hedge as fair value versus cash flow based on what's actually being hedged, and identifying the documentation and effectiveness testing requirements — including recognizing where ASU 2017-12 loosened the rules. If you can nail those three themes, you've got this study unit under control.

[HOST]: Great advice as always. Listeners, the show notes have the full comparison table between fair value and cash flow hedges, plus links to the ASC 815 codification and the ASU 2017-12 update itself. Until next time — fair value hedge, both sides to earnings; cash flow hedge, effective portion to OCI first. See you in Episode 16!
