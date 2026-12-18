# Episode 10: Bonds Payable and Long-Term Debt

[HOST]: Welcome back to CPA FAR Prep. I'm your host, and once again joining me is Professor Matilda Reyes, CPA and former Big Four audit manager, here to help us work through the Financial Accounting and Reporting section. Matilda, last episode we covered current liabilities and contingencies. Today feels like a big jump — bonds payable.

[EXPERT]: [laughs] It is a jump, and I'll be honest with you — this is probably the single most calculation-heavy topic in the entire FAR section. Gleim Study Unit 3.2. But if you get comfortable with the mechanics today, you'll have a tool that pays off across multiple other units too — leases, pensions, even some investment topics use the same present value logic.

[HOST]: Okay, let's start with a question that's been bugging me. Why would anyone buy a bond for anything other than its face value? If a company issues a $1,000,000 bond, shouldn't investors just pay $1,000,000 for it?

[EXPERT]: That's the perfect entry point. Here's the scenario: imagine a company issues a $1,000,000 bond with an 8% stated interest rate. But at the exact same time, the market — meaning what investors could get from a similar-risk bond elsewhere — is offering 10%. Would you pay full price, a million dollars, for a bond that only pays you 8% when you could get 10% elsewhere?

[HOST]: No, I'd want a discount. I'd want to pay less than a million dollars so that my effective return works out to that 10% I could get elsewhere.

[EXPERT]: Exactly! And that's the entire concept behind bond pricing. The price of the bond adjusts so that whatever cash flows the bond pays out actually yield the market rate to the investor — regardless of what rate is printed on the bond certificate.

[HOST]: Okay, so there are two rates in play here. Can you define both clearly?

[EXPERT]: Absolutely. First, the stated rate — also called the coupon rate or nominal rate. This is fixed, printed right on the bond, and it determines the actual cash interest payment the company makes every period. It never changes over the life of the bond. Second, the market rate — also called the effective rate or yield rate. This is what investors demand given current conditions, and it's the rate we use to discount the bond's cash flows to figure out what investors will actually pay.

[HOST]: And I'm guessing there are three possible outcomes depending on how those two rates compare?

[EXPERT]: Exactly three. If the stated rate equals the market rate, the bond is issued at par — face value, no premium or discount. If the stated rate is LESS than the market rate — like our example, 8% stated versus 10% market — the bond is issued at a discount, below face value. And if the stated rate is GREATER than the market rate, the bond is issued at a premium, above face value.

[HOST]: Okay, let's actually do the math on that 8%-versus-10% example. Walk me through it.

[EXPERT]: Let's set it up precisely. $1,000,000 face value bond, 8% stated annual rate, 10% market annual rate, 5-year term, interest paid semiannually. [pauses] First step: because interest is semiannual, we cut both rates in half and double the number of periods. So our semiannual stated rate is 4%, our semiannual market rate is 5%, and we have 10 total periods instead of 5.

[HOST]: Got it — 4% stated per period, 5% market per period, 10 periods.

[EXPERT]: Right. Now, the bond's issuance price is the sum of two present value calculations, BOTH discounted at the market rate — that's the critical rule, always discount at market, never at stated. First: the present value of the single lump-sum principal payment of $1,000,000, due in 10 periods, discounted at 5% per period. That present value works out to $613,913.25. Second: the present value of the annuity of interest payments. Each interest payment is the face value times the stated rate — so $1,000,000 times 4%, which is $40,000 per period, for 10 periods, discounted at 5% per period. That present value of the annuity works out to $308,869.40.

[HOST]: So we add those two pieces together?

[EXPERT]: Exactly. $613,913.25 plus $308,869.40 equals $922,782.65. That's the bond's issuance price — and notice it's below the $1,000,000 face value, confirming what we predicted: since the stated rate is below the market rate, the bond issues at a discount. The discount itself is $1,000,000 minus $922,782.65, which is $77,217.35.

[HOST]: Okay, I'm tracking the math. Now what happens to that discount over the life of the bond?

[EXPERT]: This is where the effective interest method comes in — and it's the ONLY method allowed under GAAP for amortizing bond premium or discount; the old straight-line method is only permitted if it doesn't produce materially different results. Here's the rule: every period, interest EXPENSE equals the carrying value of the bond times the market rate. Cash interest PAID — the actual check the company writes — equals the face value times the stated rate, and that never changes. The difference between interest expense and cash interest paid is the discount amortization, and it gets added to the carrying value each period, since we're amortizing a discount.

[HOST]: So interest expense and cash paid are two different numbers?

[EXPERT]: Right, and that trips people up. Let's build the schedule together using our numbers. Period 1: carrying value starts at $922,782.65. Interest expense equals carrying value times the market rate — $922,782.65 times 5% equals $46,139.13. Cash interest paid equals face value times stated rate — $1,000,000 times 4% equals $40,000 flat, every single period. The difference, $46,139.13 minus $40,000, equals $6,139.13 — that's the discount amortized in period 1. Add that to the carrying value: $922,782.65 plus $6,139.13 equals a new carrying value of $928,921.78.

[HOST]: Let me make sure I've got the pattern. Interest expense is always carrying-value-times-market-rate, cash paid is always the flat $40,000, and the gap between them grows the carrying value toward face value over time?

[EXPERT]: You've got it exactly. Let's do period 2 to confirm the pattern holds. New carrying value $928,921.78, times 5%, gives interest expense of $46,446.09. Cash interest is still flat at $40,000. Discount amortized is $6,446.09. New carrying value: $928,921.78 plus $6,446.09 equals $935,367.87.

[HOST]: And I bet if we kept going for all 10 periods, the carrying value would eventually land exactly on $1,000,000 at maturity.

[EXPERT]: That's exactly right — by the time you hit period 10, the unamortized discount has fully amortized to zero, and the carrying value equals face value, which is what gets paid off at maturity. Notice something important: as carrying value grows each period, interest expense also grows each period, even though cash paid stays flat at $40,000. That's a distinguishing feature of amortizing a DISCOUNT — expense starts ABOVE cash paid, at $46,139 versus $40,000, and that gap widens over time as the carrying value climbs.

[HOST]: Got it — for a discount, expense is always higher than the cash payment, and the gap widens as carrying value climbs toward face value.

[EXPERT]: Precisely. If this were a premium bond instead — stated rate above market rate — the pattern flips: interest expense would be LESS than cash paid, and the carrying value would shrink each period down toward face value.

[HOST]: That makes sense given the mechanics. Now, what about issuance costs — the legal fees, underwriting fees, all that overhead a company pays just to get the bond issued?

[EXPERT]: Great question, and this one changed relatively recently. Under Accounting Standards Update 2015-03, bond issuance costs are presented as a DIRECT DEDUCTION from the carrying amount of the bond liability — not as a separate deferred asset like it used to be treated. Think of it like a discount — issuance costs effectively reduce the net proceeds the company receives, and they get amortized over the life of the bond using the effective interest method, folded right into the interest expense calculation, the same way we just amortized the discount.

[HOST]: So issuance costs basically behave like an additional discount?

[EXPERT]: Functionally, yes — from a balance sheet presentation standpoint, they reduce the carrying amount, and they get amortized as an adjustment to interest expense over the bond's life, using the effective interest method.

[HOST]: Let's talk about paying off debt early. What happens if a company decides to retire a bond before maturity?

[EXPERT]: This is early extinguishment of debt, and the mechanic is simple once you see it: gain or loss equals the reacquisition price the company pays to retire the bond, compared to the NET CARRYING AMOUNT of the debt at that retirement date — meaning face value adjusted for any unamortized discount or premium, and unamortized issuance costs. If the company pays LESS than the carrying amount to retire the debt, that's a GAIN. If they pay MORE than the carrying amount, that's a LOSS. And under current GAAP, this gain or loss is recognized in income currently — it is NOT treated as an extraordinary item; that classification was eliminated by the FASB some years back.

[HOST]: Okay, last topic — troubled debt restructuring. How is that different from a company just renegotiating its loan terms?

[EXPERT]: This is a distinction the exam tests constantly, and it comes down to two conditions that must BOTH be present. Under ASC 470-60, a troubled debt restructuring occurs when the creditor grants a CONCESSION to a debtor that is experiencing FINANCIAL DIFFICULTY — a concession the creditor would not otherwise consider. Both pieces have to be true. If a healthy, financially sound company simply renegotiates better terms with its bank because interest rates dropped — no financial difficulty, so no troubled debt restructuring, even if terms change favorably.

[HOST]: So it's not just about whether the terms changed — it's about WHY they changed?

[EXPERT]: Exactly. If a struggling company gets its lender to forgive part of the principal, reduce the interest rate, or extend the maturity specifically BECAUSE the company is in financial distress, that's a troubled debt restructuring. If a company just refinances or modifies debt for business reasons unrelated to financial difficulty, that's an ordinary modification — and then you apply a separate test, the 10% cash flow test, to determine whether the change is substantial enough to be treated as an extinguishment of the old debt and issuance of new debt, versus just a continuation of the existing debt with modified terms.

[HOST]: This is a lot of moving pieces. Let's test it with an MCQ.

[EXPERT]: Let's do it.

[HOST]: Here's the question. "Garrison Corp. issued $500,000 of 10-year bonds with a stated rate of 6%, at a time when the market rate for similar bonds was 7%. How should the bonds be classified at issuance?

A) Issued at a premium, because the stated rate is below the market rate.
B) Issued at a discount, because the stated rate is below the market rate.
C) Issued at par, because bonds are always issued at face value.
D) Issued at a premium, because the market rate is below the stated rate."

[EXPERT]: Let's eliminate. Option C says always issued at par — that's simply false; we just spent ten minutes proving bonds are priced relative to market rate, not always at face value. Eliminate C. Option D says premium because market rate is below stated rate — but the question tells us market rate is 7% and stated is 6%, so market is actually ABOVE stated, not below. D has the facts backwards. Eliminate D. Option A says premium because stated is below market — but a bond issues at a premium when stated is ABOVE market, not below. A has the rule backwards even though it read the facts correctly. Eliminate A.

[HOST]: So that leaves B — discount, because stated rate, 6%, is below market rate, 7%.

[EXPERT]: Exactly right. Remember the rule: stated below market equals discount, stated above market equals premium. When investors want a higher return than the bond's coupon offers, they only pay less than face value — hence the discount.

[HOST]: Perfect, that locks in the classification logic. Let's start wrapping up — what should listeners walk away remembering?

[EXPERT]: Four things. First: bond issuance price is the present value of the principal plus the present value of the interest annuity, and you ALWAYS discount both pieces at the market rate, never the stated rate. Second: under the effective interest method, interest expense equals carrying value times the market rate each period, while cash interest paid stays flat at face value times the stated rate — the difference is your discount or premium amortization. Third: issuance costs are presented as a direct deduction from the debt's carrying amount and amortized like an additional discount. And fourth: troubled debt restructuring requires BOTH a creditor concession AND debtor financial difficulty — missing either one means it's just an ordinary modification.

[HOST]: Great recap. What's next?

[EXPERT]: Episode 11 takes us into leases under ASC 842 — both the lessee and lessor sides. We'll calculate the right-of-use asset and lease liability at commencement, classify leases as finance versus operating, and cover lessor classification too. That's Gleim Study Unit 3.3, and honestly, a lot of the present value skills from today carry directly into that episode.

[HOST]: Good to know this wasn't wasted effort. What's the homework?

[EXPERT]: Open Gleim Study Unit 3.2 and work the MCQs with four themes in mind: classifying bonds as premium, discount, or par; building out an effective interest amortization schedule for at least a couple of periods; calculating gain or loss on early extinguishment; and identifying troubled debt restructuring versus an ordinary modification. Calculation practice matters enormously here — don't just read the concepts, actually work the numbers by hand at least a few times.

[HOST]: Solid advice. Listeners, the show notes have links to ASC 835, ASC 470, and the ASU on issuance costs, plus the cheat sheet has the full amortization schedule we built today, laid out step by step. Until next time — remember, always discount at the market rate, never the stated rate. See you in Episode 11!
