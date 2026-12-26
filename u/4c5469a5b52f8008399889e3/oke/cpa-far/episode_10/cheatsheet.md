# Episode 10 Cheat Sheet: Bonds Payable and Long-Term Debt

## The Two Rates — Know Cold

| Rate | Also Called | Determines | Changes Over Time? |
|---|---|---|---|
| **Stated Rate** | Coupon / Nominal Rate | Actual cash interest paid | Never — fixed at issuance |
| **Market Rate** | Effective / Yield Rate | Discount rate for pricing AND expense recognition | Reflects rate at issuance; used throughout the bond's life for amortization |

## Bond Pricing Outcomes

| Comparison | Result |
|---|---|
| Stated Rate = Market Rate | Issued at PAR (face value) |
| Stated Rate < Market Rate | Issued at a DISCOUNT (below face value) |
| Stated Rate > Market Rate | Issued at a PREMIUM (above face value) |

> **Memory trick:** "SAM" backwards check — if Stated is below market, investors want a discount to boost their yield.

## Worked Example: Bond Issuance Price Calculation

**Facts:** $1,000,000 face value | 8% stated annual (4% semiannual) | 10% market annual (5% semiannual) | 5-year term | 10 semiannual periods

| Step | Formula | Result |
|---|---|---|
| 1. PV of principal | $1,000,000 ÷ (1.05)^10 | $613,913.25 |
| 2. PV of interest annuity | $40,000 × [(1 − (1.05)^-10) ÷ 0.05] | $308,869.40 |
| 3. Issuance price | Step 1 + Step 2 | **$922,782.65** |
| 4. Discount | $1,000,000 − $922,782.65 | **$77,217.35** |

## Effective Interest Amortization Schedule

| Period | Beginning Carrying Value | Cash Interest (4% × $1M) | Interest Expense (5% × Beg. Carrying) | Discount Amortized | Ending Carrying Value |
|---|---|---|---|---|---|
| 1 | $922,782.65 | $40,000.00 | $46,139.13 | $6,139.13 | $928,921.78 |
| 2 | $928,921.78 | $40,000.00 | $46,446.09 | $6,446.09 | $935,367.87 |
| 3 | $935,367.87 | $40,000.00 | $46,768.39 | $6,768.39 | $942,136.26 |
| 4 | $942,136.26 | $40,000.00 | $47,106.81 | $7,106.81 | $949,243.07 |

> **Pattern check:** Discount bond → Interest Expense > Cash Interest → Carrying Value grows toward $1,000,000 face value by maturity (period 10).
> **Premium bond (mirror image):** Interest Expense < Cash Interest → Carrying Value shrinks toward face value.

## Bond Issuance Costs (ASU 2015-03)

| Old Treatment (pre-2015) | Current Treatment |
|---|---|
| Deferred asset, amortized separately | Direct deduction from carrying amount of debt |
| Separate line item | Folded into effective interest calculation, like an additional discount |

## Early Extinguishment of Debt

| Condition | Result |
|---|---|
| Reacquisition price < Net carrying amount | GAIN |
| Reacquisition price > Net carrying amount | LOSS |
| Classification | Recognized in current income — NOT an extraordinary item |

## Troubled Debt Restructuring vs. Ordinary Modification

| Requirement | TDR (ASC 470-60) |
|---|---|
| Creditor concession | REQUIRED |
| Debtor financial difficulty | REQUIRED |
| Both must be present? | YES — missing either = ordinary modification |
| If ordinary modification | Apply the 10% cash flow test to determine extinguishment vs. modification accounting |

## Exam Traps to Avoid

1. **"Discount bond cash flows at the stated rate"** → WRONG. Always discount at the MARKET rate
2. **"Cash interest paid changes each period"** → WRONG. Cash interest is flat (face × stated rate); only interest EXPENSE changes
3. **"Issuance costs are expensed immediately"** → WRONG. They reduce the carrying amount and amortize over the bond's life
4. **"Any debt modification is a TDR"** → WRONG. TDR requires BOTH a concession AND financial difficulty
5. **"Gain/loss on extinguishment is extraordinary"** → WRONG. Recognized in current income, not as an extraordinary item

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ASC | Accounting Standards Codification |
| ASU | Accounting Standards Update |
| FASB | Financial Accounting Standards Board |
| GAAP | Generally Accepted Accounting Principles |
| PV | Present Value |
| TDR | Troubled Debt Restructuring |

## Homework: Gleim SU 3.2 MCQ Focus Areas

1. Classify bonds as premium, discount, or par given stated vs. market rate
2. Build an effective interest amortization schedule and compute expense/amortization for a given period
3. Calculate gain or loss on early extinguishment of debt
4. Distinguish troubled debt restructuring from an ordinary modification using the concession + financial difficulty test
