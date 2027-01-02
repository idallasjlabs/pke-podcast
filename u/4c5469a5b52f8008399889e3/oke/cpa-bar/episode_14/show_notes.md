# Episode 14 Show Notes: Stock Compensation Under ASC 718 — Grant-Date Fair Value, Graded Vesting, and Classification

## Episode Summary

In this episode, Professor Matilda Reyes walks through stock compensation accounting under Accounting Standards Codification (ASC) Topic 718, Compensation — Stock Compensation. We cover how grant-date fair value is calculated and why it's fixed for equity-classified awards, the two acceptable methods for attributing expense on graded-vesting awards (straight-line vs. accelerated), the critical distinction between equity-classified and liability-classified awards, the forfeiture policy election under Accounting Standards Update (ASU) 2016-09, and how modifications are accounted for using the incremental fair value approach. A full worked numeric example builds a three-year graded-vesting expense schedule under both attribution methods, and we close with a CPA (Certified Public Accountant) exam-style multiple-choice question (MCQ) on stock appreciation right (SAR) classification.

**Gleim Study Unit:** 4.2 — Share-Based Payment Arrangements (Stock Compensation)
**Exam Section:** Business Analysis and Reporting (BAR)
**Series:** BAR Advanced Technical Accounting (Series 4 of 6) — follows Episode 13 (Revenue Recognition Advanced Topics, ASC 606, Gleim SU 4.1)

## Key Takeaways

1. **Grant-date fair value is fixed for equity-classified awards** — Total compensation cost = fair value per option/share x number of awards expected/actually to vest; never remeasured after grant date
2. **Graded vesting has two acceptable attribution methods** — Straight-line (even over total service period) or accelerated (each tranche as its own award, front-loading expense) — both methods must reconcile to the same total fair value
3. **Classification determines remeasurement** — Equity-classified awards (settled in shares) are fixed at grant date; liability-classified awards (settled in cash, e.g., cash-settled SARs) are remeasured to fair value every reporting period through settlement
4. **Forfeitures are a policy election under ASU 2016-09** — Estimate expected forfeitures upfront, or recognize forfeitures as they occur
5. **Modifications use the incremental fair value approach** — Compare fair value immediately before vs. immediately after modification; a value-reducing modification never reduces cost below the original grant-date fair value (a floor)

## Key Concepts Explained

### Grant-Date Fair Value and Total Compensation Cost
For equity-classified awards, fair value is measured once, at grant date, typically using an option pricing model such as Black-Scholes-Merton (inputs: stock price, exercise price, expected term, expected volatility, risk-free rate, expected dividend yield — candidates need the inputs conceptually, not the computation). Total compensation cost = grant-date fair value per award x number of awards expected/actually to vest. This fair value is never adjusted for subsequent stock price movement.

### Worked Example: Graded Vesting Expense Schedule
Grant: 300 options, $10 grant-date fair value/option = $3,000 total fair value. Graded vesting: 1/3 vests end of Year 1, 1/3 end of Year 2, 1/3 end of Year 3.

| Method | Year 1 | Year 2 | Year 3 | Total |
|--------|--------|--------|--------|-------|
| **Straight-line** | $1,000.00 | $1,000.00 | $1,000.00 | $3,000.00 |
| **Accelerated (graded)** | $1,833.33 | $833.33 | $333.34 | $3,000.00 |

**Accelerated method tranche detail:**
- Tranche 1 (100 options, $1,000 fair value, 1-yr service period): $1,000 in Year 1 only
- Tranche 2 (100 options, $1,000 fair value, 2-yr service period): $500/year in Years 1-2
- Tranche 3 (100 options, $1,000 fair value, 3-yr service period): $333.33/year in Years 1-2, $333.34 in Year 3 (rounded to reconcile exactly)

Both methods recognize exactly $3,000 total over the life of the grant — only the timing differs. Accelerated front-loads expense because each tranche's full cost is spread only over its own (shorter) service period.

### Equity-Classified vs. Liability-Classified Awards
| | Equity-Classified | Liability-Classified |
|---|---|---|
| **Examples** | Stock options, RSUs (restricted stock units) settled in shares | Cash-settled SARs (stock appreciation rights); awards with put/repurchase features requiring cash settlement |
| **Settlement** | Company's own shares | Cash |
| **Fair value measurement** | Fixed at grant date | Remeasured at fair value every reporting period through settlement |
| **Expense volatility** | None from stock price movement after grant | Expense fluctuates with fair value changes each period |

### Forfeitures (ASU 2016-09)
Policy election: (1) estimate expected forfeitures at grant date, reducing expense recognized over the service period, or (2) account for forfeitures as they occur, recognizing the full grant and reversing expense only when actual forfeitures happen. Must be applied consistently to similar award classes.

### Modifications — Incremental Fair Value Approach
Compare fair value of the award immediately before vs. immediately after modification. Incremental fair value (excess of after over before) is recognized as additional compensation cost — immediately if vested, prospectively over remaining service if not. A modification that reduces fair value does NOT reduce previously recognized or to-be-recognized cost — the original grant-date fair value cost is a floor.

## Exam Tips

- **Cash settlement = liability = remeasure every period.** Share settlement with no cash-settlement feature = equity = fixed at grant date.
- **"Graded vesting" + "attribution method"** — know how to build both the straight-line and accelerated schedules from the same fact pattern
- **Modifications are additive, not a full recompute** — take the original grant-date fair value cost as the baseline, then layer incremental fair value (if any) on top
- **The modification floor never breaks** — a value-reducing modification cannot reduce cost below the original grant-date fair value
- **Forfeiture policy election** must be identified from the fact pattern — "estimate upfront" vs. "as incurred" changes how you build the expense schedule

## MCQ Practice Themes (Gleim SU 4.2)

1. Grant-date fair value fixed vs. remeasurement (equity vs. liability classification)
2. Straight-line vs. accelerated attribution method computation
3. Equity vs. liability classification from settlement features in a fact pattern
4. Forfeiture policy election (ASU 2016-09) application
5. Modification accounting — incremental fair value approach and the floor concept

## References

- [FASB Accounting Standards Codification Topic 718: Compensation — Stock Compensation](https://asc.fasb.org/718/)
- [ASU 2016-09: Improvements to Employee Share-Based Payment Accounting](https://www.fasb.org/page/document?pdf=ASU%202016-09.pdf)
- [SEC Staff Accounting Bulletin Topic 14: Share-Based Payment](https://www.sec.gov/interps/account/sabcodet14.htm)
- [AICPA CPA Exam Blueprints — BAR Section](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)
- [FASB In Focus: Share-Based Payment Accounting Improvements](https://www.fasb.org/inFocus)

## Next Episode

**Episode 15:** Derivatives and Hedge Accounting Under ASC 815 — Fair value hedges, cash flow hedges, and hedge documentation requirements (Gleim SU 4.3)
