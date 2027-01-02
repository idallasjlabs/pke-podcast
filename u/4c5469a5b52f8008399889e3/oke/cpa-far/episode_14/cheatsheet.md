# Episode 14 Cheat Sheet: Income Taxes — Deferred Tax Assets and Liabilities (ASC 740)

## Permanent vs. Temporary — The Core Split

| | Permanent | Temporary |
|---|-----------|-----------|
| Reverses? | Never | Eventually |
| Creates DTA/DTL? | **NO** | **YES** |
| Moves effective rate? | **YES** | No |

> **Memory trick:** "Permanent moves the **P**ercentage (rate); Temporary moves the **T**ally (balance sheet)."

## Common Examples

### Permanent Differences (No Deferred Tax Impact)
| Item | Effect |
|------|--------|
| Municipal bond interest | Book income only, never taxable |
| Key-person life insurance proceeds | Book income only, never taxable |
| Fines and penalties | Book expense only, never deductible |
| 50% of meals & entertainment | Book expense only, never deductible |

### Temporary Differences (Create DTA or DTL)
| Item | Creates |
|------|---------|
| Excess tax depreciation over book depreciation (accelerated tax methods) | DTL |
| Warranty expense accrued for books, not yet deductible | DTA |
| Unearned revenue — taxable on receipt, not yet earned for books | DTA |
| Installment sale — recognized for books now, taxed later | DTL |

## DTL vs. DTA — Which Is It?

| | Deferred Tax Liability (DTL) | Deferred Tax Asset (DTA) |
|---|---|---|
| Future taxable income | **Higher** relative to book | **Lower** relative to book |
| Measured as | Future taxable amount × enacted future rate | Future deductible amount × enacted future rate |

> **Rule:** ALWAYS use the enacted tax rate expected to apply when the difference **reverses** — not necessarily this year's rate.

## Worked Numeric Example — Full Deferred Tax Computation

**Facts:** Pretax book income $500,000. Municipal bond interest (permanent) $20,000. Excess tax depreciation (temporary, DTL) $80,000. Warranty accrual not yet deductible (temporary, DTA) $30,000. Enacted rate: 25%.

| Line Item | Amount |
|-----------|--------|
| Pretax book income | $500,000 |
| Less: permanent difference (muni interest) | ($20,000) |
| Less: temporary difference (excess tax depreciation) | ($80,000) |
| Add: temporary difference (warranty accrual) | $30,000 |
| **Taxable income** | **$430,000** |
| Current tax expense (taxable income × 25%) | $107,500 |
| Deferred tax liability (excess depreciation × 25%) | $20,000 |
| Deferred tax asset (warranty accrual × 25%) | $7,500 |
| Net deferred tax expense (DTL − DTA increase) | $12,500 |
| **Total income tax expense** | **$120,000** |
| **Effective tax rate** ($120,000 / $500,000) | **24.0%** |

**Rate reconciliation check:** Statutory expense ($500,000 × 25% = $125,000) − permanent difference effect ($20,000 × 25% = $5,000) = $120,000 ✓ ties to total tax expense above.

## Valuation Allowance — The Four Sources of Evidence

| # | Source |
|---|--------|
| 1 | Reversal of existing taxable temporary differences (existing DTLs) |
| 2 | Future taxable income exclusive of reversing temporary differences |
| 3 | Taxable income in prior carryback years (if carrybacks allowed) |
| 4 | Tax planning strategies (prudent, feasible actions) |

> **Threshold:** Valuation allowance required when it is **"more likely than not"** (>50% probability) that some/all of the DTA will NOT be realized.
> **Red flag:** A history of cumulative losses in recent years is strong negative evidence — hard to overcome without positive counter-evidence.

## Exam Traps to Avoid

1. **Using the current year's tax rate instead of the enacted future rate** → WRONG. Deferred taxes use the rate that will apply on reversal
2. **Creating a deferred tax account from a permanent difference** → WRONG. Permanent differences never create DTA/DTL
3. **Deferring recognition of a DTL/DTA until the difference actually reverses** → WRONG. Recognize in the period the difference arises
4. **Assuming a DTA is always fully recognized** → WRONG. Apply the valuation allowance "more likely than not" test
5. **Confusing statutory rate with effective rate** → Effective rate reflects permanent differences; statutory rate does not

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ASC | Accounting Standards Codification |
| GAAP | Generally Accepted Accounting Principles |
| DTA | Deferred Tax Asset |
| DTL | Deferred Tax Liability |
| MACRS | Modified Accelerated Cost Recovery System |
| IRS | Internal Revenue Service |

## Homework: Gleim SU 4.2 MCQ Focus Areas

1. Classify book-tax differences as permanent or temporary
2. Compute deferred tax assets/liabilities using the correct enacted tax rate (practice the full computation, not just the concept)
3. Apply the valuation allowance "more likely than not" test given a fact pattern
