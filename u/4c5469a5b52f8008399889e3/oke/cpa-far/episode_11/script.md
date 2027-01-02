# Episode 11: Leases Under ASC 842 — Lessee and Lessor Accounting

[HOST]: Welcome back to CPA FAR Prep. I'm your host, joined again by Professor Matilda Reyes, CPA and former Big Four audit manager. Matilda, last time we built out an entire bond amortization schedule by hand. Today's topic is leases — and I have a suspicion we're about to reuse a lot of that same math.

[EXPERT]: [laughs] You suspected correctly. This episode is actually labeled as reinforcement in the curriculum for exactly that reason — the present value skills we built in Episode 10 come back in full force today. Gleim Study Unit 3.3, Leases, under ASC 842. That's Accounting Standards Codification Topic 842.

[HOST]: Let's start with the big picture. I remember hearing that leases used to NOT show up on the balance sheet at all for certain types. Is that still true?

[EXPERT]: That used to be true, and it's actually the whole reason ASC 842 exists. Under the old standard, ASC 840, operating leases were kept off the balance sheet entirely — companies had massive lease obligations that investors couldn't see just by reading the balance sheet. ASC 842 changed that dramatically. [pauses] Here's the headline for today's episode: under ASC 842, virtually ALL leases now create a right-of-use asset and a lease liability on the lessee's balance sheet — both finance leases AND operating leases.

[HOST]: Wait, so if both types are on the balance sheet now, what's even left to distinguish them?

[EXPERT]: Great question, and that's exactly the pivot for today. The finance-versus-operating distinction now drives HOW EXPENSE IS RECOGNIZED on the income statement — not whether there's a balance sheet asset and liability. Both get one; they just behave differently afterward.

[HOST]: Okay, so how do we know which bucket a lease falls into?

[EXPERT]: There are five criteria, and I want you to remember this rule: if a lease meets EVEN ONE of these five criteria, it's classified as a finance lease. Only if it meets NONE of them is it an operating lease. Criterion one: ownership of the underlying asset transfers to the lessee by the end of the lease term. Criterion two: the lease contains a purchase option the lessee is reasonably certain to exercise. Criterion three: the lease term covers a major part of the remaining economic life of the asset. Criterion four: the present value of the lease payments, plus any lessee-guaranteed residual value, equals or exceeds substantially all of the asset's fair value. And criterion five: the asset is so specialized that it has no alternative use to the lessor once the lease ends.

[HOST]: So it's a one-strike test — just one of those five and you're a finance lease?

[EXPERT]: Exactly — one strike and you're in the finance lease category. If a company leases a forklift for six months out of a ten-year useful life, doesn't have a purchase option, doesn't take ownership, and the present value of payments is a small fraction of the forklift's value, and it's a totally standard forklift with plenty of alternative use — none of the five criteria apply, so that's an operating lease.

[HOST]: Got it. Now, before we calculate anything, what rate do we use to discount the lease payments?

[EXPERT]: This should sound familiar from bonds — we need a discount rate. Ideally, you use the rate implicit in the lease — the rate that makes the present value of lease payments plus any unguaranteed residual value equal to the fair value of the asset plus the lessor's initial direct costs. But that rate often isn't readily determinable from the lessee's side. In that case, the lessee uses their own incremental borrowing rate — basically, what it would cost them to borrow, on a collateralized basis, an amount equal to the lease payments over a similar term.

[HOST]: Okay, let's get into the actual calculation. Can we build one together like we did with the bond?

[EXPERT]: Absolutely, let's do it. Here's our fact pattern: a 4-year lease, $30,000 in annual payments, and — this is important — the payments are due at the BEGINNING of each year, not the end. The incremental borrowing rate is 6%.

[HOST]: Why does it matter that payments are at the beginning of the year?

[EXPERT]: Because that changes our present value formula — it becomes what's called an annuity DUE instead of an ordinary annuity. With an ordinary annuity, payments happen at the end of each period. With an annuity due, they happen at the start. Most leases require payment in advance, so annuity due is actually the more common real-world and exam pattern for leases.

[HOST]: Okay, so how do we calculate it?

[EXPERT]: Two steps. First, calculate the present value as if it were an ordinary annuity — $30,000 per period, 4 periods, 6% rate. That gives us $103,953.17. Second, because it's actually an annuity due — payments upfront — we multiply that ordinary annuity value by one plus the rate, so times 1.06. $103,953.17 times 1.06 equals $110,190.36.

[HOST]: So the lease liability at commencement is $110,190.36?

[EXPERT]: Exactly right. And here's the key simplification for today's example: since there are no prepaid lease payments, no initial direct costs, and no lease incentives to adjust for, the right-of-use asset at commencement equals the same amount — $110,190.36. In a more complex fact pattern, you'd add prepayments and initial direct costs, and subtract any lease incentives received, to get from the lease liability to the ROU asset. But in our clean example, they're equal.

[HOST]: Let's walk through what happens after the first payment. I want to see how the liability behaves over time.

[EXPERT]: Let's do it. At commencement, the liability is $110,190.36. But remember — the very first payment happens IMMEDIATELY, at the start of year one, before any interest has accrued. So we subtract the first $30,000 payment right away: $110,190.36 minus $30,000 equals $80,190.36. THEN interest accrues on that remaining balance for the year, at 6%: $80,190.36 times 6% equals $4,811.42. Add that interest to get the liability balance at the end of year one, right before the next payment: $80,190.36 plus $4,811.42 equals $85,001.78.

[HOST]: So the pattern is: subtract the payment first, THEN accrue interest on what's left?

[EXPERT]: Exactly, because the payment happens at the very start of the period, before any time has passed for interest to accrue. Let's do year two to lock in the pattern. Beginning balance $85,001.78. Subtract the year-two payment of $30,000: $85,001.78 minus $30,000 equals $55,001.78. Accrue interest at 6%: $55,001.78 times 6% equals $3,300.11. New balance: $55,001.78 plus $3,300.11 equals $58,301.89.

[HOST]: And I'm guessing if we ran this all the way to year four, the liability would land exactly at zero right after the final payment?

[EXPERT]: Precisely — and that's a great self-check whenever you build one of these schedules by hand. If your final balance after the last payment isn't zero, you've made an arithmetic error somewhere. Our schedule does land exactly at zero after the fourth and final payment, which confirms the math is internally consistent.

[HOST]: Great, so now let's talk expense recognition, because you said that's where finance and operating leases actually diverge.

[EXPERT]: Right, this is the heart of today's lesson. For a FINANCE lease, the lessee recognizes TWO separate expense line items every period. First, interest expense on the lease liability — using the exact same effective-interest logic we just walked through, so interest expense declines every year as the liability balance shrinks. Second, amortization expense on the right-of-use asset — typically straight-line over the lease term, so it's the SAME dollar amount every year. In our example, the ROU asset of $110,190.36 divided by 4 years gives annual amortization of $27,547.59.

[HOST]: So for year one, the finance lease total expense would be the interest — $4,811.42 — plus the amortization — $27,547.59?

[EXPERT]: Exactly — that adds up to $32,359.01 in total expense for year one under finance lease treatment. And because interest declines each year while amortization stays flat, TOTAL expense is front-loaded — higher in the early years of the lease, lower in the later years.

[HOST]: And operating leases are different?

[EXPERT]: Completely different pattern, even though the underlying liability amortizes using that same effective interest math behind the scenes. For an OPERATING lease, the lessee recognizes a SINGLE lease expense line — not separate interest and amortization — and that single expense is recognized on a straight-line basis over the lease term. In our example, since all four payments are equal at $30,000, the straight-line expense is just $30,000 per year, every year, dead level.

[HOST]: So finance leases front-load expense, but operating leases keep it perfectly level?

[EXPERT]: Exactly the distinction to remember. Under the hood, for an operating lease, the ROU asset amortization is actually a plug — it's whatever amount makes the total expense come out to that level straight-line number, working backward from the interest accrued on the liability. But the lessee doesn't need to compute that plug separately for the exam in most cases — just remember: finance lease equals two line items and front-loaded expense; operating lease equals one line item and level expense.

[HOST]: Let's switch to the lessor side for a moment. How does the lessor classify these same leases?

[EXPERT]: The lessor has three possible classifications instead of two. Sales-type lease — this happens when the lease effectively transfers control of the asset to the lessee, using essentially the same five criteria we just covered from the lessee's side, PLUS the lessor must conclude that collecting the payments is probable. Direct financing lease — this is narrower: none of the five finance-lease criteria are independently met, but a third party has guaranteed enough of the residual value that the present value test is satisfied when you include that guarantee, and collectibility is still probable. And operating lease — none of the criteria are met at all; the lessor just keeps the asset on its own books, keeps depreciating it as usual, and recognizes lease payments received as rental income.

[HOST]: So sales-type is basically "the lessor is functionally selling the asset," and operating is "the lessor is just renting it out and keeping it on their books"?

[EXPERT]: That's a great simplification. And direct financing sits in between — rare in practice, but tested on the exam — where a third-party guarantee is what pushes the deal over the finance-lease threshold.

[HOST]: Let's test this with an MCQ.

[EXPERT]: Let's do it.

[HOST]: "Cormac Company leases equipment from Delta Leasing for 4 years. The equipment has a remaining economic life of 5 years. There is no transfer of ownership and no purchase option. The present value of the lease payments is $95,000, and the fair value of the equipment is $100,000. Based on these facts alone, how should Cormac classify this lease?

A) Operating lease, because there is no ownership transfer or purchase option.
B) Finance lease, because the present value of payments is substantially all of the asset's fair value.
C) Finance lease, because the lease term is a major part of the asset's economic life.
D) Both B and C support finance lease classification."

[EXPERT]: Let's work through this carefully. Option A says operating because there's no ownership transfer or purchase option — but remember, meeting ANY ONE of the five criteria makes it a finance lease, so we can't stop after ruling out just two of the five; we have to check all five before concluding operating. Let's check the remaining ones. [pauses] Present value test: $95,000 divided by $100,000 fair value is 95% — that's substantially all of the fair value, satisfying criterion four. Lease term test: 4 years out of a 5-year remaining economic life is 80% — most guidance treats 75% or greater as a "major part" of economic life, so that satisfies criterion three as well.

[HOST]: So BOTH the present value criterion and the economic life criterion are independently satisfied here?

[EXPERT]: Correct — this fact pattern actually trips TWO of the five criteria, not just one. So option A is wrong — eliminate it, since it ignores criteria three and four entirely. Option B is correct on its own — the 95% present value ratio does satisfy the finance lease test. Option C is also correct on its own — the 80% economic life ratio does satisfy the finance lease test. So the best answer is D — both B and C independently support finance lease classification, and remember, you only need ONE to trigger finance lease treatment, but here we have two.

[HOST]: That's a great example of why you need to check all five criteria rather than stopping early.

[EXPERT]: Exactly the exam trap — candidates see "no ownership transfer, no purchase option" and jump to operating without checking the other three criteria. Always run through all five before concluding operating lease.

[HOST]: Let's wrap up. What are the big takeaways from today?

[EXPERT]: Four things. First: under ASC 842, virtually all leases hit the lessee's balance sheet as a right-of-use asset and lease liability — the finance/operating distinction now drives expense recognition, not balance sheet presence. Second: the lease liability equals the present value of remaining payments, discounted at the rate implicit in the lease or the incremental borrowing rate, and you must recognize whether payments form an ordinary annuity or an annuity due. Third: finance leases produce two expense line items — interest plus amortization — that front-load total expense, while operating leases produce one straight-line expense that stays level. And fourth: lessor classification mirrors the lessee's finance criteria but adds a third bucket, direct financing, plus a collectibility requirement throughout.

[HOST]: Great summary. What's coming up next?

[EXPERT]: Episode 12 wraps up Series 3 with stockholders' equity and earnings per share — that's Gleim Study Unit 3.4. We'll cover stock issuance, treasury stock, preferred stock features, and both basic and diluted EPS calculations, including the treasury stock method and the if-converted method. Another calculation-heavy episode, so buckle up.

[HOST]: Sounds like another one for the financial calculator. What's the homework for today?

[EXPERT]: Open Gleim Study Unit 3.3 and work through the MCQs with four themes in mind: the five finance lease classification criteria — remember, checking ALL FIVE, not stopping early; calculating the lease liability and ROU asset using present value, watching for ordinary annuity versus annuity due; understanding the different expense recognition patterns for finance versus operating leases; and lessor classification into sales-type, direct financing, or operating.

[HOST]: Perfect. Listeners, the show notes have links to ASC 842 for both lessee and lessor guidance, and the cheat sheet has the full lease liability amortization schedule we built today. Until next time — remember, check all five criteria before you call it operating. See you in Episode 12!
