# Episode 10: Cost of Capital and WACC

[HOST]: Welcome back to CPA BAR Prep! I'm your host, and with me as always is Professor Matilda Reyes, CPA and former Big Four audit manager, now guiding candidates through the Business Analysis and Reporting discipline section. Matilda, great to have you back.

[EXPERT]: Happy to be here! [laughs] And I have to say, Episode 9 left us with a little bit of unfinished business.

[HOST]: You're reading my mind, because that's exactly where I want to start. Last episode, we calculated NPV and IRR for a machine purchase, and we just... used a 10% discount rate. I don't think we ever explained where that number actually came from.

[EXPERT]: And that's the perfect setup for today, because that 10% wasn't arbitrary — it represents a company's cost of capital, and by the end of this episode, you're going to know exactly how to build that number from scratch. [pauses] Here's the big idea: a company doesn't fund itself with just one type of money. It borrows from lenders — that's debt — and it raises money from shareholders — that's equity. Each of those sources has a cost, and a company's overall cost of capital blends the two together.

[HOST]: So cost of capital is really "what does it cost the company to raise the money it invests"?

[EXPERT]: Exactly. And it matters enormously for capital budgeting, because — as we saw last time — the discount rate you use in NPV, and the hurdle rate you compare IRR against, should reflect the true cost of the money funding the project. If you get that number wrong, your entire capital budgeting analysis is built on sand.

[HOST]: Let's start with the easier of the two — cost of debt. What is it exactly?

[EXPERT]: Cost of debt starts with the interest rate a company pays its lenders — bondholders, banks, whoever's on the other side of that loan. But here's the twist that the exam loves to test: interest expense is tax-deductible. So the true, effective cost to the company is lower than the stated interest rate, because some of that interest cost is offset by tax savings.

[HOST]: So we need to adjust for taxes somehow.

[EXPERT]: Right — that's the after-tax cost of debt. The formula is: after-tax cost of debt equals the pre-tax cost of debt times the quantity one minus the tax rate. In shorthand: Kd after-tax equals Kd pre-tax times (1 minus t).

[HOST]: Can we run a number through that?

[EXPERT]: Let's do it. Say a company's pre-tax cost of debt — its stated interest rate on new borrowing — is 8%. Its tax rate is 25%. After-tax cost of debt equals 8% times (1 minus 0.25), which is 8% times 0.75. That gives us 6%.

[HOST]: So even though lenders are charging 8%, the company's real, effective cost is only 6%, because of the tax shield?

[EXPERT]: Exactly right. [pauses] And this is one of the most commonly missed points on the exam — candidates will see "cost of debt is 8%" in a question and just plug 8% straight into WACC without tax-affecting it. That's an automatic wrong answer. Any time you see cost of debt mentioned alongside a tax rate, the exam is signaling: tax-affect this number.

[HOST]: Got it — 8% pre-tax becomes 6% after-tax. Now let's talk about the harder one: cost of equity. Why is that trickier?

[EXPERT]: Because there's no stated "interest rate" on equity. Shareholders don't sign a loan agreement that says "we require exactly 11% per year." Instead, we estimate what return shareholders require using a model, and the model the CPA exam wants you to know is the Capital Asset Pricing Model — CAPM.

[HOST]: Walk me through the CAPM formula.

[EXPERT]: CAPM says: cost of equity equals the risk-free rate, plus beta, times the market risk premium. In symbols: Ke equals Rf plus β times (Rm minus Rf). [pauses] Let's define each piece. Rf is the risk-free rate — typically approximated by the yield on a government security, like a Treasury bond. Beta, written as the Greek letter β, measures how volatile a stock is relative to the overall market. Rm is the expected return on the overall market — think of a broad index like the S&P 500. And Rm minus Rf is the market risk premium — the extra return investors demand for taking on the risk of the overall market instead of just holding a risk-free asset.

[HOST]: So beta is the company-specific piece, and the risk-free rate and market risk premium are more macro, market-wide inputs?

[EXPERT]: Exactly. And here's how to interpret beta: if beta equals 1, the stock moves in lockstep with the market — same risk, same expected return pattern. If beta is greater than 1, the stock is more volatile than the market — bigger swings, both up and down. If beta is less than 1, the stock is less volatile — more defensive.

[HOST]: Let's run the numbers. Can we build a cost of equity example?

[EXPERT]: Absolutely. Say the risk-free rate is 3%, the company's beta is 1.2 — so a bit more volatile than the market — and the expected return on the market is 10%. First, find the market risk premium: 10% minus 3% equals 7%. [pauses] Then plug into CAPM: cost of equity equals 3% plus 1.2 times 7%. 1.2 times 7% is 8.4%. Add that to the 3% risk-free rate, and cost of equity equals 11.4%.

[HOST]: So shareholders in this company require an 11.4% return, versus the 6% after-tax cost we calculated for debt.

[EXPERT]: Exactly — and that gap makes intuitive sense. Equity holders are last in line if the company runs into trouble; they bear more risk than lenders, so they demand a higher return. Debt is generally cheaper than equity, partly because of that risk difference and partly because of the tax deductibility we just discussed.

[HOST]: Now, the moment we've been building toward — how do we combine cost of debt and cost of equity into one blended rate?

[EXPERT]: This is the Weighted Average Cost of Capital — WACC. The formula is: WACC equals the weight of debt times the after-tax cost of debt, plus the weight of equity times the cost of equity. In symbols: WACC equals Wd times Kd after-tax, plus We times Ke.

[HOST]: And the weights — where do those come from?

[EXPERT]: The weights represent the proportion of the company's capital structure funded by debt versus equity — and ideally, you use market values, not book values, when market values are available. Book value of equity, for instance, reflects historical accounting numbers, while market value of equity reflects what investors are actually willing to pay for the company today — a much more economically meaningful number for this purpose.

[HOST]: Let's put it all together with numbers.

[EXPERT]: Perfect — let's use the numbers we've already built. After-tax cost of debt is 6%. Cost of equity is 11.4%. Now let's say this company's capital structure is 40% debt and 60% equity, based on market values.

[HOST]: And 40% plus 60% is 100% — the weights add up, which I assume is something we should always check.

[EXPERT]: Always double-check that first — if your weights don't sum to 100%, something's wrong before you even start multiplying. [pauses] Now the calculation: WACC equals 0.40 times 6%, plus 0.60 times 11.4%. 0.40 times 6% is 2.4%. 0.60 times 11.4% is 6.84%. Add those together: 2.4% plus 6.84% equals 9.24%.

[HOST]: So this company's WACC is 9.24%.

[EXPERT]: That's right. And here's a great sanity check you can always run: WACC should fall somewhere between your cost of debt and your cost of equity — never below the lower one, never above the higher one. Our cost of debt after tax is 6%, our cost of equity is 11.4%, and our WACC of 9.24% sits right in between, closer to the equity side since equity is the larger weight in the capital structure. If you ever calculate a WACC that falls outside that range, you've made an arithmetic error somewhere.

[HOST]: That's such a useful gut check for exam day, when you don't have time to redo the whole calculation. Now, tying this back to Episode 9 — how does WACC actually get used?

[EXPERT]: Two ways, and they're really the same idea wearing different hats. First, as the discount rate in an NPV calculation — remember, we need a rate to bring future cash flows back to present value, and WACC is the standard choice when a project is funded by the company's normal blend of debt and equity. Second, as the hurdle rate we compare IRR against — if a project's IRR exceeds WACC, it's expected to earn more than the cost of the capital funding it, which is exactly the accept signal. [pauses] So that 10% we casually used in Episode 9? In practice, a company would derive that number exactly the way we just did — pulling together its after-tax cost of debt, its CAPM-based cost of equity, and its capital structure weights.

[HOST]: This is a great moment to practice. Can we work through an exam-style MCQ together?

[EXPERT]: Let's do it. [pauses] Here's the question: "A company has a pre-tax cost of debt of 8%, a tax rate of 25%, and a cost of equity of 11.4% calculated using CAPM. The company's capital structure is 40% debt and 60% equity, based on market values. The company's weighted average cost of capital is closest to: A) 10.04%, B) 8.4%, C) 9.24%, D) 6.84%."

[HOST]: Let's eliminate. Option D, 6.84% — that number looks familiar. Isn't that just the equity piece of the calculation — 0.60 times 11.4%?

[EXPERT]: Exactly right — that's an intermediate number from the calculation, not the final WACC. Classic trap for someone who stops halfway through.

[HOST]: Option B, 8.4% — hmm, that was the beta-times-risk-premium piece from our CAPM calculation last segment, wasn't it? 1.2 times 7%?

[EXPERT]: Good memory! That number belongs to a different part of the whole calculation entirely — it's not even a WACC component, it's an intermediate CAPM figure. Whoever wrote this question wants to see if you're pattern-matching on "familiar-looking numbers" instead of doing the actual math.

[HOST]: That leaves A, 10.04%, and C, 9.24%. Let me actually compute it: 0.40 times the after-tax cost of debt. Wait — is the 8% here pre-tax or after-tax?

[EXPERT]: Good — that's exactly the detail to catch. The question states pre-tax cost of debt is 8% and gives you the tax rate. You have to tax-affect it yourself before using it in WACC: 8% times (1 minus 0.25) equals 6%.

[HOST]: Right, so: 0.40 times 6% equals 2.4%. Plus 0.60 times 11.4%, which is 6.84%. Add those: 2.4% plus 6.84% equals 9.24%. So the answer is C.

[EXPERT]: Correct! [laughs] And option A, 10.04%, is exactly what you'd get if you skipped the tax adjustment entirely and plugged the pre-tax 8% straight into the formula: 0.40 times 8% is 3.2%, plus 6.84%, equals 10.04%. That's the single most common wrong answer on WACC problems — forgetting to tax-affect the cost of debt before weighting it. The lesson: always tax-affect the cost of debt before it goes anywhere near your WACC formula.

[HOST]: That's a fantastic walkthrough — I can see exactly how each wrong answer maps to a specific missed step. Before we wrap up, can we do one more, focused just on CAPM?

[EXPERT]: Absolutely — CAPM shows up as its own standalone MCQ topic all the time, separate from full WACC problems. [pauses] Here's the question: "A company's stock has a beta of 1.2. The risk-free rate is 3%, and the expected return on the market portfolio is 10%. Using CAPM, the company's cost of equity is closest to: A) 8.4%, B) 11.4%, C) 12%, D) 7%."

[HOST]: Let's eliminate. Option D, 7% — that's just the market risk premium by itself, 10% minus 3%. That's an intermediate number, not the final cost of equity.

[EXPERT]: Exactly — a very common trap. The market risk premium is an input to CAPM, not the answer itself.

[HOST]: Option A, 8.4% — that's beta times the market risk premium, 1.2 times 7%, but without adding back the risk-free rate.

[EXPERT]: Right again — that's the classic "forgot to add Rf back in" mistake. Beta times the market risk premium only tells you the risk-adjusted premium over the risk-free rate; you still have to add the risk-free rate itself to get the total required return.

[HOST]: Option C, 12% — I don't immediately see where that comes from.

[EXPERT]: That one's designed to catch a candidate who multiplies beta by the market return directly — 1.2 times 10% is 12% — instead of first computing the market risk premium. It skips the "minus Rf" step entirely inside the parentheses.

[HOST]: So that leaves B, 11.4% — which matches exactly what we calculated earlier: 3% plus 1.2 times 7%.

[EXPERT]: Correct! [laughs] Same numbers we worked through minutes ago, just tested in isolation. Notice how three of the four wrong answers all come from skipping one specific step in the CAPM formula — dropping the risk-free rate, forgetting to subtract it inside the premium, or forgetting to add it back at the end. If you write out all three terms of the formula every single time, none of those traps can catch you.

[HOST]: That's a great discipline to build — always write out the full formula before you start plugging in numbers. Let's start wrapping up. What are the must-knows from today?

[EXPERT]: Four things. First: after-tax cost of debt equals pre-tax cost of debt times (1 minus the tax rate) — never forget the tax shield adjustment. Second: cost of equity is estimated using CAPM — risk-free rate plus beta times the market risk premium. Third: WACC blends the two, weighted by the proportion of debt and equity in the capital structure, using market values when available. And fourth: WACC should always fall between your cost of debt and cost of equity — use that as your sanity check every time.

[HOST]: Perfect. What's coming up next?

[EXPERT]: Episode 11 is a shift in direction — we're moving from valuation math into financial risk management. We'll cover interest rate risk, foreign currency risk, and commodity price risk, and how companies use forwards, futures, options, and swaps to hedge those exposures. We'll also distinguish a fair value hedge from a cash flow hedge. It maps to Gleim Study Unit 3.3, and since it's a reinforcement-type unit, we'll be building on some hedging concepts you may have touched on elsewhere in your studies.

[HOST]: Sounds great. Matilda, homework before we go?

[EXPERT]: Open Gleim and work through Study Unit 3.2 MCQs. Focus on three things: tax-affecting the cost of debt correctly, computing cost of equity with CAPM — including correctly identifying the market risk premium — and computing a full WACC from raw inputs, double-checking that your weights sum to 100% before you multiply anything.

[HOST]: Great advice as always. Listeners, the show notes include the full formula reference and a comparison table for cost of debt versus cost of equity, and the cheat sheet has the complete WACC formula plus the worked example laid out step by step for quick review. Until next time — keep grinding through those MCQs, and remember: tax-affect the debt, CAPM the equity, weight it all together. See you in Episode 11!
