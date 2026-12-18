# Episode 18: S Corporation Taxation — Eligibility and Basis

[HOST]: Welcome back to CPA REG Prep. I'm your host, and with me again is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, now guiding candidates through the REG section. Matilda, last episode we spent the whole time on C corporations — the flat 21% rate, the dividends-received deduction, all of it. Where are we headed today?

[EXPERT]: Today we tackle the entity everyone loves once they understand it — the S corporation. [laughs] And I say "once they understand it" because on the surface it looks like just another corporation, but the tax treatment is a completely different animal.

[HOST]: Let's connect the dots from last time. In Episode 17, we talked about how a C corporation gets taxed at the entity level — 21% — and then shareholders get taxed again when they receive dividends. Double taxation. Is an S corporation designed to avoid that?

[EXPERT]: Exactly right. An S corporation is a pass-through entity — meaning the corporation itself generally doesn't pay federal income tax. Instead, income, losses, deductions, and credits flow through to the shareholders and get reported on their individual returns. One layer of tax, at the shareholder level, much like a partnership. [pauses] But here's the catch — to get that favorable treatment, the corporation has to meet strict eligibility requirements, and shareholders take on the responsibility of tracking their own basis. That basis tracking is where most of today's episode is going to live, because it's one of the most heavily tested numeric topics in the whole REG section.

[HOST]: Let's start with eligibility. What does a corporation need to qualify?

[EXPERT]: This comes from IRC Section 1361 — the "small business corporation" definition. There are four big requirements. [pauses] First, it has to be a domestic corporation. Second, no more than 100 shareholders — though there's a family attribution rule that lets spouses and certain family members count as a single shareholder for this purpose. Third, shareholders must be individuals, estates, certain types of trusts, or certain tax-exempt organizations. Partnerships, corporations, and nonresident aliens are NOT eligible shareholders. Fourth — and this one trips people up — the corporation can only have one class of stock.

[HOST]: One class of stock. Does that mean everyone has to have identical voting rights too?

[EXPERT]: No, and that's an important nuance. Differences in voting rights are allowed — you can have voting and nonvoting common stock, and it's still considered one class. What's NOT allowed is a difference in rights to distributions or liquidation proceeds. If some shares get preferential dividend rights or a different liquidation preference, that creates a prohibited second class of stock.

[HOST]: Got it. So how does a corporation actually become an S corporation?

[EXPERT]: It files Form 2553 — Election by a Small Business Corporation. Every shareholder has to consent to the election, and generally it needs to be filed by the 15th day of the third month of the tax year for the election to be effective that year.

[HOST]: And once you're an S corporation, can that status be lost?

[EXPERT]: Absolutely, and this is a big exam topic. There are three main ways an S election terminates. [pauses] One: voluntary revocation — shareholders holding more than 50% of the shares consent to revoke. Two: the corporation simply stops meeting an eligibility requirement — say it grows past 100 shareholders, a share gets transferred to an ineligible shareholder like a corporation or a nonresident alien, or it inadvertently creates a second class of stock. And three — this one's more obscure but shows up — excessive passive investment income. If the corporation has accumulated earnings and profits from a prior life as a C corporation, and its passive investment income exceeds 25% of gross receipts for three consecutive years, the election terminates automatically at the start of the fourth year.

[HOST]: That third one is oddly specific.

[EXPERT]: [laughs] It is, but the exam does test it, usually as a "which of the following terminates an S election" question with several plausible-sounding but wrong distractors mixed in. The two you'll see most often, though, are the ineligible shareholder scenario and the second-class-of-stock scenario.

[HOST]: Okay, let's get into the meat of this episode — how income and loss actually pass through, and how basis works.

[EXPERT]: Right, so under IRC Section 1366, items pass through to shareholders pro rata, based on their ownership percentage and the number of days they held the stock during the year, and they're reported to each shareholder on a Schedule K-1. [pauses] Now, not everything is lumped into one "ordinary business income" number. Certain items are separately stated — meaning they flow through individually rather than being netted into ordinary income — because their tax treatment can differ depending on the shareholder's own situation. Capital gains and losses, the Section 179 deduction, charitable contributions, tax-exempt interest — those are all separately stated items.

[HOST]: Why does that separation matter?

[EXPERT]: Because, for example, a charitable contribution deduction might be limited differently on one shareholder's individual return versus another's, depending on their overall income. If the S corporation just netted everything together, that individualized treatment would be lost. Keeping them separate lets each shareholder apply their own personal limitations.

[HOST]: Makes sense. Now — basis. I know this is the heart of the episode.

[EXPERT]: It is, and I want you to really lock in on the ordering rules, because the exam is relentless about testing sequence, not just the individual pieces. [pauses] A shareholder has stock basis, and potentially also debt basis if they've made direct loans to the corporation. Here's the order of operations for stock basis in a given year: start with beginning stock basis. Step one, increase it for additional capital contributions and for pass-through income items — including tax-exempt income, which is a common trap because people assume tax-exempt means "ignore it," but it still increases basis. Step two, decrease it for distributions — and distributions are tax-free to the shareholder to the extent there's remaining basis. Step three, decrease it for pass-through losses and deductions, but only down to zero — stock basis can never go negative.

[HOST]: So the order is: income increases first, then distributions reduce, then losses reduce — in that specific sequence?

[EXPERT]: Exactly that sequence, and it matters enormously. If you applied the loss before the distribution, you might wrongly conclude the distribution is taxable because basis looks too low. Do it in the right order — income first, then distribution, then loss — and you get the correct answer.

[HOST]: What about debt basis? You mentioned a shareholder can loan money to the corporation.

[EXPERT]: Right, and here's a critical distinction the exam loves: debt basis is created only when the shareholder makes a DIRECT loan to the S corporation. If a shareholder merely guarantees a bank loan to the corporation, that does NOT create debt basis — the shareholder has to actually be the one out of pocket.

[HOST]: That's a very specific trap.

[EXPERT]: It's one of the most repeated wrong-answer patterns in this whole unit. [pauses] Now, once you have both stock basis and debt basis, here's how losses interact with them, per IRC Section 1366(d): a shareholder's deductible pass-through loss is limited to the sum of stock basis plus debt basis. Losses first reduce stock basis down to zero, and only after stock basis is exhausted do they start reducing debt basis. Any loss beyond the combined total is suspended — not lost — and carried forward indefinitely until the shareholder generates more basis.

[HOST]: And if debt basis is used up by a loss one year, and the corporation is profitable again next year, does the stock basis or the debt basis get repaired first?

[EXPERT]: Great question — debt basis is restored FIRST by subsequent income, before stock basis is restored. That's the reverse of how losses are absorbed. Losses hit stock first, then debt. Income restoration hits debt first, then stock.

[HOST]: Let's run the full numeric example, because I think that's the only way this really sticks.

[EXPERT]: Let's do it. Say a shareholder contributes $20,000 cash for S corporation stock — so beginning stock basis is $20,000. That same shareholder also makes a direct loan of $15,000 to the corporation — so beginning debt basis is $15,000. [pauses] During the year, the corporation reports $10,000 of pass-through ordinary income to this shareholder. Step one: increase stock basis by the income. $20,000 plus $10,000 equals $30,000.

[HOST]: Stock basis is now $30,000.

[EXPERT]: Right. Next, the corporation makes an $8,000 distribution to the shareholder. Step two: reduce stock basis by the distribution. $30,000 minus $8,000 equals $22,000. And because basis was sufficient — $30,000 available against an $8,000 distribution — that entire distribution is tax-free to the shareholder.

[HOST]: Stock basis is now $22,000, debt basis is still $15,000 untouched.

[EXPERT]: Exactly. Now here's the twist — the corporation reports a $40,000 pass-through loss to this shareholder for the year. Combined basis available is stock basis $22,000 plus debt basis $15,000, which equals $37,000. [pauses] The loss is $40,000, but the shareholder can only deduct up to their combined basis of $37,000. So $37,000 of the loss is currently deductible, and the remaining $3,000 is suspended — carried forward indefinitely until the shareholder has more basis in a future year.

[HOST]: And how does that $37,000 get allocated between stock and debt basis?

[EXPERT]: Losses hit stock basis first. Stock basis is $22,000, so the loss reduces it all the way to zero, absorbing $22,000 of the loss. That leaves $37,000 minus $22,000 equals $15,000 of loss still to absorb, and that comes out of debt basis. Debt basis was $15,000, so it also goes to zero. End of year: stock basis $0, debt basis $0, and $3,000 of loss suspended and carried forward.

[HOST]: So both basis accounts get wiped out, but the shareholder still gets to deduct $37,000 of the $40,000 loss this year.

[EXPERT]: Exactly — and that $3,000 isn't gone, it's just waiting. If next year the corporation allocates more income to this shareholder, that income first restores debt basis, then stock basis, and once there's basis available again, the suspended $3,000 loss becomes deductible.

[HOST]: That's a clean, complete example. Let's do an exam-style MCQ now.

[EXPERT]: Let's go.

[HOST]: "Which of the following events would terminate Dune Corporation's S election? A) Dune issues additional shares of the same class of voting common stock to an existing individual shareholder. B) A shareholder transfers Dune stock to a revocable living trust. C) A shareholder transfers Dune stock to a partnership. D) Dune's shareholder count increases from 60 to 90."

[EXPERT]: Let's eliminate. [pauses] Option A — issuing more shares of the SAME class to an existing eligible shareholder — doesn't change eligibility at all. Eliminate. Option B — a revocable living trust is generally an eligible S corporation shareholder. Eliminate. Option D — 90 shareholders is still under the 100-shareholder cap. Eliminate. That leaves option C — a partnership is not an eligible S corporation shareholder. Transferring stock to a partnership immediately creates an ineligible shareholder and terminates the S election. The answer is C.

[HOST]: So the trap in that question is testing whether you actually remember who's on the eligible-shareholder list.

[EXPERT]: Precisely — individuals, estates, certain trusts, certain tax-exempt organizations. Partnerships and corporations are the classic wrong answers the exam loves to slip in as the "obviously ineligible" option, and C corporations and other partnerships are the most common violators tested.

[HOST]: Great walkthrough. Let's wrap up — what are the must-know takeaways from today?

[EXPERT]: Four things. First: S corporation eligibility requires a domestic corporation, no more than 100 shareholders, only eligible shareholder types — individuals, estates, certain trusts, certain tax-exempt organizations — and only one class of stock. Second: elections terminate through voluntary revocation, failing an eligibility requirement, or three consecutive years of excessive passive income after a C corporation history. Third: stock basis increases for contributions and income first, then decreases for distributions, then decreases for losses — that order is everything. Fourth: debt basis only arises from direct shareholder loans, absorbs losses only after stock basis is exhausted, and losses beyond combined basis are suspended, not lost, under Section 1366(d).

[HOST]: Excellent. What's next?

[EXPERT]: Episode 19 moves into partnership taxation — Section 721 formation, which parallels the Section 351 corporate formation rules we covered in Episode 17, and how a partner's basis is calculated, including how partnership liabilities affect that basis. It's a great point of comparison to today's S corporation basis rules. That's Gleim Study Unit 5.3.

[HOST]: Looking forward to it. Homework for our listeners?

[EXPERT]: Work the Gleim Study Unit 5.2 MCQs, and focus on three things: eligibility and termination events, stepping through stock and debt basis calculations in the correct order, and applying the Section 1366(d) basis limitation when losses exceed combined basis.

[HOST]: Perfect. Listeners, check the show notes for the full basis walkthrough and the cheat sheet with the ordering rules laid out. Until next time — remember, losses hit stock basis first, then debt basis, and anything left over is suspended, not gone. See you in Episode 19!
