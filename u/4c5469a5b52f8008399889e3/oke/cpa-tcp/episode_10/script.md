# Episode 10: S Corporation Compliance — Schedule K-1 and Built-In Gains Tax

[HOST]: Welcome back to CPA TCP Prep. I'm your host, and with me again is Professor Matilda Reyes, CPA and CPA exam tutor. Matilda, last episode we spent the whole time on C corporations — estimated tax, filing deadlines, the accumulated earnings tax. Today we're moving to S corporations. What's the big picture shift here?

[EXPERT]: Great setup. [laughs] So remember, in Episode 9, everything was about an entity that pays its OWN tax — the C corporation is a separate taxpayer. S corporations flip that. They're pass-through entities. The income, deductions, credits — all of it flows through to the shareholders, who report it on their own individual returns. The corporation itself, generally, doesn't pay federal income tax.

[HOST]: "Generally" is doing some work in that sentence.

[EXPERT]: [laughs] It absolutely is, and that's actually the heart of today's episode. Most of the time, an S corporation really is just a pure pass-through. But there are two specific entity-level taxes that can apply — and both of them only show up when the S corporation used to be a C corporation. That's the trap. You convert to S status thinking you've escaped corporate-level tax, and the IRS has two mechanisms waiting for you if you're not careful.

[HOST]: Let's start with the basic mechanics before we get to the traps. How does income actually get reported?

[EXPERT]: It starts with Schedule K-1, attached to Form 1120-S. Each shareholder gets their own Schedule K-1 showing their pro rata share of the corporation's income, deductions, and credits for the year. And "pro rata" here is specific — it's based on stock ownership percentage AND the number of days that shareholder held the stock during the year. We call it the per-share, per-day method.

[HOST]: So if someone bought into the company partway through the year, their K-1 reflects only the portion of the year they actually owned stock?

[EXPERT]: Exactly. Now, within that K-1, there's a critical distinction the exam tests constantly: ordinary business income, which is basically the "bottom line" pass-through number, versus separately stated items.

[HOST]: What makes an item "separately stated" instead of just being folded into that bottom-line number?

[EXPERT]: An item gets separately stated when it needs to retain its own tax character once it reaches the shareholder's individual return — because different types of income or deductions are treated differently at the individual level. Classic examples: capital gains and losses, because they get their own preferential rates and netting rules on the shareholder's return. Section 179 expense deduction, because it's subject to the shareholder's own dollar and taxable income limitations. Charitable contributions, because they flow to the shareholder's itemized deduction computation. And portfolio income — interest, dividends, royalties — because those retain their character for things like the net investment income tax or qualified dividend rates.

[HOST]: So if all of that got lumped into ordinary income, the shareholder would lose the special treatment those items are entitled to on their own return.

[EXPERT]: Exactly right. And here's a fact that trips people up: S corporation shareholders do NOT pay self-employment tax on their pro rata share of S corp income, even if they're actively working in the business. That's a huge planning point, and it's very different from how partnerships treat general partners — which we'll get into next episode.

[HOST]: Good, I want to hold onto that contrast for Episode 11. Let's get into the two entity-level taxes you mentioned. Start with the built-in gains tax.

[EXPERT]: This is Internal Revenue Code Section 1374, the Built-In Gains tax, or BIG tax. Here's the scenario it's designed for: a corporation operates for years as a C corporation. Its assets appreciate — real estate, equipment, whatever. Then the corporation converts to S status. If the corporation could just sell those appreciated assets right after converting, all of that built-up gain would pass through to shareholders at their individual rates with zero corporate-level tax — completely bypassing the tax that would have applied had the corporation sold those assets while still a C corp.

[HOST]: So the BIG tax exists to close that loophole?

[EXPERT]: Precisely. If a former C corporation sells an asset within the recognition period — currently 5 years from the first day of the first S corporation year — and that asset had a built-in gain AT THE TIME OF CONVERSION, the corporation pays a corporate-level tax on that recognized built-in gain, at the highest corporate rate, which is currently 21%.

[HOST]: You emphasized "at the time of conversion" — why does that matter so much?

[EXPERT]: Because that's the number one exam trap in this whole topic. The BIG tax only applies to the gain that existed AT conversion — the appreciation that had already built up while the corporation was still a C corp. If the asset appreciates FURTHER after the conversion date, that additional appreciation is NOT subject to the BIG tax. It's just ordinary pass-through gain to the shareholders, taxed once, at their level.

[HOST]: So you have to know the asset's value and basis specifically at the conversion date to know how much of any later gain is "built-in."

[EXPERT]: Exactly — and there are two limitations that cap the total BIG tax exposure. First, the net unrealized built-in gain, or NUBIG — that's the total built-in gain across all the corporation's assets, measured at conversion. The cumulative BIG tax over the recognition period can never exceed that NUBIG ceiling. Second, in any given year, the BIG tax is limited to the corporation's taxable income for that year, computed as if it were still a C corporation. If taxable income is lower than the recognized built-in gain, the tax is limited to taxable income, and the excess carries forward.

[HOST]: Let's build a full example.

[EXPERT]: Let's do it. Meridian Tech Corp was a C corporation for years. On January 1st of Year 1, it converts to S corporation status. At the moment of conversion, Meridian's total net unrealized built-in gain — its NUBIG — across all assets is $500,000.

[HOST]: So $500,000 is the ceiling on how much BIG tax could ever apply, across the whole recognition period.

[EXPERT]: Right. Now, in Year 2 — still within the 5-year recognition period, since we're measuring from the first day of Year 1 — Meridian sells a piece of commercial real estate, which we'll call Property A. At the conversion date, Property A had a fair market value of $300,000 and an adjusted basis of $100,000. So the built-in gain baked into Property A at conversion was $200,000.

[HOST]: $300,000 minus $100,000, that's $200,000 of built-in gain specifically tied to Property A.

[EXPERT]: Exactly. Now let's check the two limitations. First, the NUBIG ceiling — Meridian's total NUBIG was $500,000, and we're only recognizing $200,000 from this one sale. $200,000 is well within the $500,000 ceiling, so that limitation doesn't reduce anything here. Second, the taxable-income limitation — let's say Meridian's taxable income for Year 2, computed as if it were still a C corporation, is $600,000. Since $600,000 is greater than the $200,000 recognized built-in gain, the taxable income limitation doesn't bind either.

[HOST]: So neither limitation kicks in, and we just tax the full $200,000?

[EXPERT]: Correct. $200,000 of recognized built-in gain, taxed at the highest corporate rate of 21%. $200,000 times 0.21 equals $42,000. That's Meridian's built-in gains tax for Year 2.

[HOST]: And that $42,000 is paid by the corporation itself, even though it's an S corporation?

[EXPERT]: Yes — that's the whole point. Even though Meridian is now an S corporation and everything else passes through, this specific $42,000 is an entity-level tax bill, paid directly by Meridian, because of its C corporation history. The remaining gain, if any beyond what's taxed at the entity level, still passes through to shareholders, but the shareholders get a corresponding basis or income adjustment so that the $200,000 recognized gain isn't taxed twice on the same dollars — the practical effect is the corporate-level BIG tax reduces the amount that flows through as pass-through gain.

[HOST]: Got it. Now, what if Meridian had waited past the 5-year recognition period to sell Property A?

[EXPERT]: Then no BIG tax at all on that sale — the recognition period would have expired, and the gain would be pure pass-through, taxed only once at the shareholder level. Timing really matters here, and it's a classic planning point tested on the exam: if a converted corporation can hold appreciated assets past the recognition period, it avoids the BIG tax entirely on gains built in at conversion.

[HOST]: Okay, that's the built-in gains tax. What's the second entity-level tax you mentioned?

[EXPERT]: This is Internal Revenue Code Section 1375 — the excess net passive income tax, sometimes just called the excess passive investment income tax. It applies under a narrower, specific fact pattern: the S corporation has accumulated earnings and profits carried over from a prior C corporation year, AND its passive investment income for the year exceeds 25% of its gross receipts.

[HOST]: So both conditions have to be true — leftover C corp earnings and profits, plus too much passive income?

[EXPERT]: Both, simultaneously. If the S corporation was always an S corporation and never had C corp earnings and profits, this tax can never apply, no matter how much passive income it has. Passive investment income here includes things like rents, royalties, dividends, interest, and annuities, with some technical exceptions we don't need to get into for the exam level. When both triggers are present, the tax is computed at the highest corporate rate applied to the lesser of the excess net passive income or the corporation's taxable income for the year.

[HOST]: And you mentioned earlier this can actually terminate the S election?

[EXPERT]: That's the sharpest edge of this rule. If the S corporation has accumulated C corporation earnings and profits AND passive investment income exceeds 25% of gross receipts for 3 CONSECUTIVE tax years, the S election is automatically terminated, effective the first day of the following tax year.

[HOST]: Automatically — no vote, no filing required to make that happen?

[EXPERT]: Automatically, by operation of law. That's exactly the kind of fact the exam loves — three consecutive years crossing the 25% threshold while carrying C corp earnings and profits, and the S election just evaporates. If the corporation wants to preserve its S status, it needs to either distribute out those accumulated C corp earnings and profits or bring its passive income ratio back under 25% before hitting that third consecutive year.

[HOST]: Let's do a full MCQ walkthrough to lock in the built-in gains tax mechanics.

[EXPERT]: Let's go.

[HOST]: "Harborview Corp converted from a C corporation to an S corporation on January 1st, Year 1. At conversion, Harborview's net unrealized built-in gain was $400,000. In Year 3, still within the recognition period, Harborview sold equipment that had a fair market value of $250,000 and an adjusted basis of $180,000 at the conversion date. Harborview's taxable income for Year 3, computed as if it were still a C corporation, was $50,000. What is Harborview's built-in gains tax for Year 3? A) $14,700, based on the full built-in gain of $70,000 taxed at 21%. B) $10,500, based on the taxable income limitation of $50,000 taxed at 21%. C) $84,000, based on the full NUBIG of $400,000 taxed at 21%. D) $0, because the recognition period has expired."

[EXPERT]: Let's work through it. First, is Harborview within the recognition period? Conversion was January 1, Year 1, and the recognition period runs 5 years from that date. Year 3 is well within that window. So option D — claiming the recognition period expired — is wrong. Eliminate D.

[HOST]: Right, Year 3 is only the third year of a five-year window.

[EXPERT]: Next, what's the built-in gain on this specific piece of equipment? Fair market value at conversion was $250,000, adjusted basis at conversion was $180,000. $250,000 minus $180,000 equals $70,000 of built-in gain on this asset. Option C uses the full $400,000 NUBIG figure, but that's the ceiling across ALL assets over the entire recognition period — it's not the amount recognized from this single sale. Using the total NUBIG instead of the specific asset's built-in gain is a classic wrong-answer trap. Eliminate C.

[HOST]: So we're down to A and B — and the difference is whether the taxable income limitation applies.

[EXPERT]: Exactly the right question. The recognized built-in gain is $70,000. But the BIG tax in any year is limited to the corporation's taxable income for that year, computed as if it were still a C corporation. Harborview's taxable income for Year 3 is only $50,000 — that's LOWER than the $70,000 recognized gain. So the taxable income limitation binds, and the tax is computed on $50,000, not the full $70,000.

[HOST]: So option A, which uses the full $70,000, ignores the taxable income limitation.

[EXPERT]: Correct — eliminate A. That leaves option B: $50,000 times 21% equals $10,500. That's Harborview's built-in gains tax for Year 3. The excess $20,000 of recognized gain that couldn't be taxed this year — because of the taxable income cap — carries forward and can be taxed in a future year within the recognition period if there's sufficient taxable income to absorb it.

[HOST]: That's a great example of how the exam layers two limitations — NUBIG ceiling and taxable income ceiling — and expects you to check both.

[EXPERT]: Exactly right. Always ask: what's the specific asset's built-in gain, does it fit under the NUBIG ceiling, and does it fit under this year's taxable income ceiling? Whichever is smallest controls the actual tax.

[HOST]: Excellent. Let's wrap up. What are the absolute must-knows from today?

[EXPERT]: Four things. First: Schedule K-1 reports each shareholder's pro rata share of ordinary income and separately stated items — capital gains, Section 179, charitable contributions, and portfolio income all keep their character because they're treated differently at the shareholder level. Second: the built-in gains tax under Section 1374 applies only to gain that existed AT the conversion date, recognized within the 5-year recognition period, capped by both the NUBIG ceiling and the current year's taxable income. Third: the excess net passive income tax under Section 1375 requires BOTH accumulated C corp earnings and profits AND passive income over 25% of gross receipts — and three consecutive years of that combination automatically terminates the S election. Fourth: Form 1120-S is the S corporation's return, and shareholders don't pay self-employment tax on their pro rata share of S corp income.

[HOST]: Perfect. What's next?

[EXPERT]: Episode 11, we move to partnerships — Schedule K-1 for partnerships, guaranteed payments under Section 707(c), and the centralized partnership audit regime. That maps to Gleim Study Unit 3.3, and it's a great contrast to today, because partnerships treat compensation to partners very differently than S corporations treat compensation to shareholders.

[HOST]: Looking forward to that contrast. Matilda, homework?

[EXPERT]: Open Gleim, Study Unit 3.2. Focus on three things: identifying which items are separately stated on a Schedule K-1 and why, computing the built-in gains tax with both limitations applied correctly, and recognizing the excess passive investment income fact pattern and its three-year termination trigger.

[HOST]: Great advice. Listeners, show notes have the IRS Form 1120-S instructions, the built-in gains tax guidance, and links to the cheat sheet for this episode. Until next time — remember, built-in gain is measured AT conversion, not after. See you in Episode 11!
