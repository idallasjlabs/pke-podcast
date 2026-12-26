# Episode 14 Cheat Sheet: Stock Compensation Under ASC 718

## Core Formula — Know Cold

**Total Compensation Cost = Grant-Date Fair Value per Award x Number of Awards Expected/Actually to Vest**

| Award Type | Fair Value Measurement | Remeasured After Grant? |
|-----------|------------------------|--------------------------|
| Equity-classified (options, RSUs settled in shares) | Fixed at grant date | **NO** — never |
| Liability-classified (cash-settled SARs, put/repurchase-obligated awards) | Fair value at each reporting date | **YES** — every period through settlement |

> **Memory trick:** Cash out the door = liability = remeasure. Shares out the door = equity = frozen at grant.

## Black-Scholes-Merton Inputs (Conceptual Only — Not Computed on Exam)

| Input | What It Represents |
|-------|---------------------|
| Stock price | Current market price at grant date |
| Exercise price | Price employee pays to exercise |
| Expected term | Estimated time option stays outstanding |
| Expected volatility | Estimated stock price fluctuation |
| Risk-free rate | Rate on risk-free instruments (e.g., Treasury) |
| Expected dividend yield | Anticipated dividends over the option's life |

## Worked Example: Graded Vesting Expense Schedule

**Facts:** 300 options granted 1/1/Year 1, $10 grant-date fair value/option = $3,000 total. Graded vesting: 1/3 at end of Year 1, 1/3 at end of Year 2, 1/3 at end of Year 3.

### Straight-Line Method
| Year | Expense |
|------|---------|
| 1 | $1,000.00 |
| 2 | $1,000.00 |
| 3 | $1,000.00 |
| **Total** | **$3,000.00** |

*Formula: $3,000 total fair value ÷ 3-year total service period = $1,000/year*

### Accelerated (Graded) Attribution Method
| Tranche | Fair Value | Own Service Period | Per-Year Expense |
|---------|-----------|---------------------|-------------------|
| 1 (100 options) | $1,000 | 1 year | $1,000 in Yr 1 only |
| 2 (100 options) | $1,000 | 2 years | $500 in Yr 1, $500 in Yr 2 |
| 3 (100 options) | $1,000 | 3 years | $333.33 in Yr 1 & 2, $333.34 in Yr 3 |

| Year | Tranche 1 | Tranche 2 | Tranche 3 | Year Total |
|------|-----------|-----------|-----------|------------|
| 1 | $1,000.00 | $500.00 | $333.33 | **$1,833.33** |
| 2 | $0.00 | $500.00 | $333.33 | **$833.33** |
| 3 | $0.00 | $0.00 | $333.34 | **$333.34** |
| **Total** | $1,000.00 | $1,000.00 | $1,000.00 | **$3,000.00** |

> **Key point:** Both methods total exactly $3,000. Accelerated front-loads expense (treats each tranche as a separate mini-award over its own vesting period); straight-line spreads it evenly. Verify your schedule reconciles to total fair value before finalizing — every time.

## Forfeitures — ASU 2016-09 Policy Election

| Election | Treatment |
|----------|-----------|
| Estimate forfeitures upfront | Reduces expense recognized over the service period based on expected forfeiture rate |
| Recognize forfeitures as they occur | Recognize full grant as if all will vest; reverse previously recognized expense only when actual forfeitures happen |

*Must apply consistently to similar award classes — no cherry-picking year to year.*

## Modifications — Incremental Fair Value Approach

1. Compare fair value **immediately before** modification vs. **immediately after** modification
2. **Incremental fair value** (after minus before, if positive) = additional compensation cost
3. Recognize immediately if award already vested; prospectively over remaining service if not
4. **Floor rule:** A value-**reducing** modification NEVER reduces previously recognized or to-be-recognized cost below the **original grant-date fair value cost**

> **Memory trick:** Modifications are a one-way ratchet — they can only add expense, never subtract below the original floor.

## Exam Traps to Avoid

1. **"Stock price moved, so expense changes"** → WRONG for equity-classified awards. Fair value is fixed at grant date.
2. **"Cash-settled SAR uses grant-date fair value only"** → WRONG. Cash settlement = liability = remeasure every period.
3. **"Accelerated method total differs from straight-line total"** → WRONG. Both reconcile to the exact same total fair value; only timing differs.
4. **"A repricing that reduces fair value reduces prior expense"** → WRONG. The original grant-date fair value cost is a floor — never reduced.
5. **"No entry needed until SAR is exercised"** → WRONG. Expense accrues over the requisite service period regardless of when cash changes hands.
6. **"Forfeiture treatment is mandatory (one method only)"** → WRONG. ASU 2016-09 makes it a policy election.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ASC | Accounting Standards Codification |
| ASU | Accounting Standards Update |
| FASB | Financial Accounting Standards Board |
| RSU | Restricted Stock Unit |
| SAR | Stock Appreciation Right |
| CPA | Certified Public Accountant |
| SEC | Securities and Exchange Commission |
| MCQ | Multiple-Choice Question |
| FIN 28 | FASB Interpretation No. 28 (predecessor guidance for graded-vesting attribution) |

## Homework: Gleim SU 4.2 MCQ Focus Areas

1. Build a graded-vesting expense schedule under both straight-line and accelerated attribution methods
2. Classify awards as equity vs. liability from settlement terms (cash vs. shares)
3. Apply the incremental fair value approach to a modification scenario, including the floor rule
4. Apply the ASU 2016-09 forfeiture policy election (estimate upfront vs. as incurred)
