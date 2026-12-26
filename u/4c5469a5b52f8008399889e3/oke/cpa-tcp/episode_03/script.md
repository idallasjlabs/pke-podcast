# Episode 3: Alternative Minimum Tax (AMT) for Individuals

[HOST]: Welcome back to CPA TCP Prep. We've covered income recognition in Episode 1 and passive activity losses and at-risk rules in Episode 2. Today we're tackling a topic that I know intimidates a lot of candidates just by its name — the Alternative Minimum Tax, or AMT. Professor Matilda Reyes, welcome back.

[EXPERT]: Thanks for having me! [laughs] AMT scares people because it sounds like an entirely separate tax code you have to memorize from scratch. It's really not — it's better to think of it as a second lens you look at the same return through. And quick note for our listeners — this episode is what we call "gap-fill." I'm assuming you already know how to compute regular taxable income from your REG studies. We're focused specifically on where AMT diverges from that regular computation.

[HOST]: Perfect, let's start with the "why." Why does AMT even exist?

[EXPERT]: Great starting point. AMT — under Internal Revenue Code Sections 55 through 59 — was designed decades ago because Congress noticed that some high-income taxpayers were using deductions and preferential tax treatments so aggressively that they were paying little to no tax at all, even with substantial economic income. So Congress built a parallel computation: a second, stripped-down version of taxable income that adds back certain deductions and preferences, and makes sure the taxpayer pays at least a "minimum" amount of tax relative to that broader income measure.

[HOST]: So how does that actually work mechanically? Do I compute two totally separate tax returns?

[EXPERT]: Not totally separate — think of it as an adjustment layer on top of your regular computation. You start with regular taxable income. Then you add back specific items to get what's called alternative minimum taxable income, or AMTI. You subtract an AMT exemption amount. You apply the AMT rate structure to what's left, which gives you tentative minimum tax, or TMT. And then — this is the key mechanical point — you compare TMT to your regular tax liability. If TMT is higher, you pay your regular tax PLUS the excess of TMT over regular tax. That excess is your AMT liability. If TMT is lower than or equal to regular tax, you owe no additional AMT at all.

[HOST]: So it's a floor, not a replacement.

[EXPERT]: Exactly — that's the perfect one-sentence summary. AMT is a floor underneath the regular tax system, not a substitute for it.

[HOST]: Okay, let's build AMTI. What are the big-ticket items that get added back?

[EXPERT]: There are two categories the exam cares about: adjustments and preferences. Adjustments are items where the timing or amount differs between regular tax and AMT — the classic one, and probably the single most commonly tested item in this whole unit, is the state and local tax deduction, often abbreviated SALT. If you itemize deductions and claim a SALT deduction for regular tax purposes, you add that entire deduction back for AMT — it's simply not allowed in the AMT computation. If you didn't itemize and instead took the standard deduction, you add that back instead, because the standard deduction also isn't allowed for AMT purposes.

[HOST]: So either way — standard or itemized — something gets added back?

[EXPERT]: Correct, whichever one you actually used. Now, preference items are a bit different — these are items that get favorable or accelerated treatment for regular tax, but AMT strips that favorable treatment away. Two big ones show up constantly on the exam. First, private activity bond interest — normally tax-exempt interest income for regular tax purposes, but treated as a preference item that gets added back for AMT, with narrow exceptions. Second — and this one is huge for tech and startup employees — the bargain element on incentive stock options, or ISOs, that are exercised and held during the year. That's the difference between the fair market value of the stock at exercise and the exercise price the employee actually paid.

[HOST]: Wait — exercised and held? What if they exercise and immediately sell?

[EXPERT]: Great catch, and that's exactly the exam trap. The ISO bargain element is only an AMT preference item in the year of exercise, if the shares are held past year-end — meaning there's no disqualifying disposition in the same year. If the employee exercises and sells within the same year, that's a disqualifying disposition, and the bargain element instead shows up as ordinary income for regular tax purposes, with no separate AMT preference item. The exam wants you to notice whether the fact pattern says "exercised and held" versus "exercised and sold."

[HOST]: That's a subtle but important distinction. Now, once we've built AMTI, what's next?

[EXPERT]: Next is the AMT exemption. This is an amount that reduces AMTI before you apply the AMT rate — think of it as AMT's version of a standard deduction. But here's something critical for exam purposes: both the exemption amount itself, and the income threshold at which it starts phasing out, are adjusted annually for inflation by the IRS. [pauses] I'm not going to give you this year's exact dollar figures and tell you to memorize them as gospel, because they change every year, and Gleim's materials will always have the current figures. What you need to know cold is the mechanism: the exemption phases out at a rate of 25 cents for every dollar of AMTI above the threshold, until it's fully phased out.

[HOST]: Got it — so it's a straight-line reduction, 25 cents on the dollar, once you cross the threshold.

[EXPERT]: Exactly. And once you've applied the exemption, you're left with the AMT base. That base is taxed at a two-tier rate structure — 26% up to a statutory breakpoint, and 28% on the amount above that breakpoint. That breakpoint is also inflation-adjusted annually, so again — know the mechanism, not a specific year's number, unless a question hands you the figure directly, which the real exam typically does.

[HOST]: Let's build a full numeric example so this all clicks together. And since the dollar figures change every year, let's use illustrative numbers that I'll label clearly, so nobody walks away thinking these are this year's actual indexed figures.

[EXPERT]: Perfect approach. Let's say our taxpayer, Raj, has regular taxable income of $220,000. During the year, he itemized deductions and claimed a $15,000 state and local tax deduction. He also received $4,000 of private activity bond interest. And he exercised incentive stock options with a $20,000 bargain element, holding the shares through year-end with no disqualifying disposition.

[HOST]: Okay, let's build AMTI step by step. We start with $220,000 of regular taxable income.

[EXPERT]: Right. Add back the SALT deduction — that's $15,000. Add back the private activity bond interest — that's $4,000. Add back the ISO bargain element — that's $20,000. So AMTI equals $220,000 plus $15,000 plus $4,000 plus $20,000.

[HOST]: That's $259,000 total.

[EXPERT]: Exactly — $259,000 of AMTI. Now, for this illustration, let's assume — purely for the exercise, not as this year's real figure — an AMT exemption of $90,000, with a phase-out threshold of $500,000. Since Raj's AMTI of $259,000 is well below that illustrative $500,000 threshold, there's no phase-out at all — he gets the full $90,000 exemption.

[HOST]: So the AMT base is $259,000 minus $90,000.

[EXPERT]: Which is $169,000. Now we apply the rate structure. Let's illustrate a 26%/28% breakpoint at $232,600 — again, an illustrative figure for this exercise. Since Raj's $169,000 AMT base is entirely below that breakpoint, the whole amount is taxed at 26%, with no portion at the 28% tier.

[HOST]: So tentative minimum tax equals $169,000 times 26%.

[EXPERT]: Let's do that multiplication together. $169,000 times 0.26 equals $43,940. That's Raj's tentative minimum tax.

[HOST]: And now we compare that to his regular tax liability.

[EXPERT]: Right — let's say Raj's regular tax liability, computed the normal way on his $220,000 of regular taxable income, comes out to $42,000. We compare: tentative minimum tax of $43,940 versus regular tax of $42,000. Since TMT is higher, Raj owes the excess as AMT.

[HOST]: $43,940 minus $42,000 is $1,940.

[EXPERT]: Exactly — $1,940 of AMT, on top of his $42,000 regular tax. So his total tax liability for the year is $42,000 plus $1,940, which is $43,940 total — which, notice, is exactly his tentative minimum tax. That's not a coincidence — whenever TMT exceeds regular tax, your total liability always equals TMT, because you're paying the greater of the two, dollar for dollar.

[HOST]: That's a really clean way to check your work — total liability should equal the larger of the two numbers.

[EXPERT]: Exactly right, and that's a great self-check technique on exam day. Now, one more piece — what happens to that $1,940 of AMT Raj paid, going forward?

[HOST]: This is the minimum tax credit you mentioned earlier?

[EXPERT]: Right. The key distinction is between "deferral" preferences and "exclusion" preferences. Deferral preferences — like the ISO bargain element, or accelerated depreciation in early years — are really just timing differences. The income shows up in AMT now, but it'll show up in regular tax later too, when Raj eventually sells the stock. Because of that, AMT paid due to deferral preferences generates a minimum tax credit, or MTC, that carries forward and can offset REGULAR tax — not AMT — in future years, to the extent regular tax exceeds tentative minimum tax in that later year. [pauses] Exclusion preferences — like the SALT addback or private activity bond interest — are permanent differences. That income or deduction treatment never reverses. So AMT attributable to exclusion preferences does NOT generate a minimum tax credit.

[HOST]: So in Raj's case, part of his $1,940 AMT — the part attributable to the ISO bargain element — generates a future credit, but the part attributable to SALT and private activity bond interest doesn't?

[EXPERT]: Exactly — and that allocation between deferral and exclusion preferences is itself a computation on Form 8801, the form used to claim the minimum tax credit. For exam purposes, the conceptual point is what matters most: ISOs generate MTC; SALT and private activity bond interest do not.

[HOST]: Let's lock this in with a formal MCQ.

[EXPERT]: Let's do it. "Angela, a single taxpayer, has regular taxable income of $180,000. She claimed a $12,000 state and local tax deduction as an itemized deduction and had $6,000 of private activity bond interest income during the year. She had no ISO activity. Assuming, for this question, an AMT exemption of $85,000 fully available with no phase-out, and an AMT base entirely within the 26% bracket, what is Angela's tentative minimum tax?" Choices: A) $46,800. B) $29,380. C) $51,480. D) $27,820.

[HOST]: Let me work through this with you. First, AMTI: start with $180,000, add back the $12,000 SALT deduction, add back the $6,000 private activity bond interest.

[EXPERT]: What does that give you?

[HOST]: $180,000 plus $12,000 plus $6,000 is $198,000.

[EXPERT]: Exactly right. Now subtract the exemption.

[HOST]: $198,000 minus $85,000 is $113,000. That's the AMT base.

[EXPERT]: And since we're told the entire base falls in the 26% bracket, we multiply $113,000 by 26%.

[HOST]: $113,000 times 0.26... that's $29,380. So the answer is B.

[EXPERT]: Exactly right — B, $29,380. Let's look at why the other choices are tempting traps. A, $46,800, comes from applying 26% directly to Angela's $180,000 of regular taxable income — a candidate who never built AMTI at all and just re-taxed regular taxable income at the AMT rate. C, $51,480, comes from correctly building AMTI at $198,000, but then forgetting to subtract the $85,000 exemption before applying 26% — a very common and very tempting error, because it means you did two of the three steps right and just skipped the last subtraction. D, $27,820, comes from correctly subtracting the exemption, but from an AMTI figure that only added back the SALT deduction and forgot the private activity bond interest — $180,000 plus $12,000 minus $85,000, times 26%. Every wrong answer represents skipping or misapplying exactly one of the three steps.

[HOST]: So the pattern across all three wrong answers is a different missing piece each time — skip AMTI entirely, skip the exemption, or skip one of the addback items.

[EXPERT]: Exactly the mindset I want every listener to take away. The three-step process — build AMTI by adding back every adjustment and preference, subtract the exemption, then apply the rate structure — is mechanical and reliable, but only if you complete all three steps, in order, without skipping any single addback or the exemption subtraction.

[HOST]: Excellent. This has been a genuinely clarifying episode. Let's wrap up — what are the must-knows?

[EXPERT]: Four things. First, AMT is a floor, not a replacement — you pay regular tax plus any excess of tentative minimum tax over regular tax. Second, know your adjustments and preferences: SALT deduction addback, standard deduction addback if not itemizing, private activity bond interest, and the ISO bargain element for exercised-and-held shares are the most heavily tested. Third, the exemption phases out 25 cents per dollar above a threshold, and both the exemption and the rate breakpoint are inflation-indexed annually — know the mechanism, use the figures given in the question. And fourth, the minimum tax credit only comes from deferral preferences like ISOs, not from exclusion preferences like SALT or private activity bond interest.

[HOST]: Perfect summary. What's next in Episode 4?

[EXPERT]: We're closing out this four-episode series on the Net Investment Income Tax and the Additional Medicare Tax — Gleim Study Unit 1.4. These are two separate 3.8% and 0.9% surtaxes that trip up a lot of candidates because they're often confused with each other. We'll build both computations from scratch with worked examples.

[HOST]: Looking forward to it. Professor Reyes, homework before we go?

[EXPERT]: Work through the Gleim Study Unit 1.3 MCQs with three things in mind: correctly building AMTI from a list of adjustments and preferences, applying the exemption phase-out and rate structure using the figures given in the question, and identifying which preference items generate a minimum tax credit carryforward versus which don't.

[HOST]: Great advice. Listeners, the show notes include the AMTI build framework and links to the IRS Form 6251 instructions, which will always have the current year's exemption and breakpoint figures. Until next time, remember — AMT is a floor, not a separate tax code. See you in Episode 4!
