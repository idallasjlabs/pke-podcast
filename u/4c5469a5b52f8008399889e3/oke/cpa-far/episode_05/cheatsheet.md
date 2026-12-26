# Episode 5 Cheat Sheet: Cash, Receivables, and the CECL Model

## Cash and Cash Equivalents — Know Cold

| Item | Included in "Cash and Cash Equivalents"? |
|---|---|
| Cash on hand / demand deposits | ✅ Yes |
| Investments with original maturity ≤ 3 months | ✅ Yes |
| Investments with original maturity > 3 months | ❌ No — short-term investment |
| Restricted cash (e.g., compensating balance) | ❌ No — separate line item |
| Postdated checks / IOUs | ❌ No — receivable |

> **Memory trick:** "3 months or less, and no strings attached." If it's restricted or matures beyond 90 days, it's NOT a cash equivalent.

## CECL vs. Incurred-Loss — Quick Reference

| | Incurred-Loss (Old) | CECL / ASC 326 (Current) |
|---|---|---|
| When recognized | Loss "probable and estimable" | At initial recognition |
| Time horizon | Already happened | Lifetime expected losses |
| Style | Reactive | Forecast-based |

> **Memory trick:** CECL = "Current Expected" — think forecast, not rearview mirror.

## Worked Example: Aging-of-Receivables Method

| Aging Bucket | A/R Balance | Loss Rate | Est. Uncollectible |
|---|---|---|---|
| Current | $500,000 | 1% | $5,000 |
| 1–30 days past due | $120,000 | 5% | $6,000 |
| 31–60 days past due | $60,000 | 15% | $9,000 |
| 61–90 days past due | $30,000 | 40% | $12,000 |
| Over 90 days past due | $15,000 | 80% | $12,000 |
| **Total** | **$725,000** | — | **Allowance = $44,000** |

**NRV of Receivables = $725,000 − $44,000 = $681,000**

**Adjusting entry logic:**
```
Required ending allowance balance:     $44,000
Less: existing allowance balance:      $(X)
= Bad Debt Expense (the plug)
```
Write-off entry: **Dr. Allowance for Credit Losses / Cr. Accounts Receivable** — no income statement effect.

## Factoring Decision Tree

```
Receivables transferred to factor
│
├── Without recourse → ALWAYS a sale
│     Dr. Cash, Dr. Loss on Sale
│     Cr. Accounts Receivable
│
└── With recourse → Apply ASC 860 surrender-of-control test:
      1. Legally isolated from transferor (even in bankruptcy)?
      2. Transferee can pledge/exchange the asset?
      3. No effective continuing control by transferor?
      │
      ├── All 3 met → Sale (record recourse liability at FV, added to loss)
      └── Any failed → Secured borrowing (receivable stays on books; cash = liability)
```

## Worked Example: Factoring With Recourse (Sale Treatment)

| Item | Amount |
|---|---|
| Carrying value of receivable transferred | $200,000 |
| Cash received | $180,000 |
| Shortfall (carrying value − cash) | $20,000 |
| Recourse liability (fair value) | $5,000 |
| **Total loss on sale** | **$25,000** |

## Exam Traps to Avoid

1. **"The aging schedule total IS the bad debt expense"** → WRONG. It's the required *ending balance*; subtract the existing allowance balance first
2. **"Write-offs reduce net income"** → WRONG. Write-offs only affect the allowance and A/R — no income statement impact
3. **"Recourse always means it's a secured borrowing"** → WRONG. Recourse alone doesn't fail the sale test — apply the full ASC 860 criteria
4. **"CECL only applies once a loss is probable"** → WRONG. That's the OLD incurred-loss model; CECL estimates lifetime losses at initial recognition
5. **"A CD with a 6-month maturity is a cash equivalent"** → WRONG. Only original maturities of 3 months or less qualify

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| CECL | Current Expected Credit Losses |
| ASC | Accounting Standards Codification |
| FASB | Financial Accounting Standards Board |
| NRV | Net Realizable Value |
| A/R | Accounts Receivable |

## Homework: Gleim SU 2.1 MCQ Focus Areas

1. Aging-of-receivables computation and the resulting adjusting entry (don't forget to net against existing allowance balance)
2. CECL concepts — lifetime expected losses vs. incurred losses
3. Factoring with vs. without recourse — sale vs. secured borrowing determination under ASC 860
