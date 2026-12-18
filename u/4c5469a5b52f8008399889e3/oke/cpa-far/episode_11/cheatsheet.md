# Episode 11 Cheat Sheet: Leases Under ASC 842

## Five Finance Lease Criteria — Meet ANY ONE = Finance Lease

| # | Criterion | Memory Cue |
|---|---|---|
| 1 | Ownership transfers by end of lease term | **Own** |
| 2 | Reasonably certain purchase option (bargain purchase) | **Buy** |
| 3 | Lease term = major part of remaining economic life (rule of thumb ~75%+) | **Time** |
| 4 | PV of payments ≈ substantially all of fair value (rule of thumb ~90%+) | **Value** |
| 5 | Specialized asset, no alternative use to lessor | **Unique** |

> **Memory trick:** "OBTVU" — Own, Buy, Time, Value, Unique. ANY ONE triggers finance lease. NONE triggers operating.

## Discount Rate Selection

| Rate | Use When |
|---|---|
| Rate implicit in the lease | Readily determinable by the lessee |
| Incremental borrowing rate | Implicit rate NOT readily determinable (most common in practice) |

## Worked Example: Lease Liability / ROU Asset at Commencement

**Facts:** 4-year lease | $30,000/year, paid at BEGINNING of year (annuity due) | 6% incremental borrowing rate

| Step | Formula | Result |
|---|---|---|
| 1. PV as ordinary annuity | $30,000 × [(1 − 1.06⁻⁴) ÷ 0.06] | $103,953.17 |
| 2. Convert to annuity due | $103,953.17 × 1.06 | **$110,190.36** |
| 3. ROU asset (no adjustments) | = Lease liability | **$110,190.36** |

## Lease Liability Amortization Schedule

| Year | Beginning Balance | Payment (start of year) | Balance After Payment | Interest (6%) | Ending Balance |
|---|---|---|---|---|---|
| 1 | $110,190.36 | $30,000.00 | $80,190.36 | $4,811.42 | $85,001.78 |
| 2 | $85,001.78 | $30,000.00 | $55,001.78 | $3,300.11 | $58,301.89 |
| 3 | $58,301.89 | $30,000.00 | $28,301.89 | $1,698.11 | $30,000.00 |
| 4 | $30,000.00 | $30,000.00 | $0.00 | $0.00 | $0.00 |

> **Self-check:** Ending balance after the final payment = $0.00. Always verify your schedule closes to zero.

## Expense Recognition Comparison

| | Finance Lease | Operating Lease |
|---|---|---|
| Expense line items | Interest expense + ROU amortization | Single lease expense |
| ROU amortization method | Straight-line: $110,190.36 ÷ 4 = $27,547.59/yr | Plug (not separately tracked) |
| Total expense pattern | Front-loaded (declines over time) | Level (straight-line) |
| Year 1 total expense (this example) | $4,811.42 + $27,547.59 = **$32,359.01** | **$30,000.00** |

## Lessor Classification

| Classification | Criteria | Collectibility Required? |
|---|---|---|
| **Sales-Type** | Meets ≥1 of the finance-lease-equivalent criteria | Yes — probable |
| **Direct Financing** | Criteria met only via 3rd-party residual guarantee | Yes — probable |
| **Operating** | None of the criteria met | N/A |

## Exam Traps to Avoid

1. **"Operating leases are off-balance-sheet"** → WRONG under ASC 842. Both finance and operating leases create an ROU asset and lease liability
2. **"No ownership transfer + no purchase option = automatically operating"** → WRONG. Must check ALL FIVE criteria before concluding operating
3. **"Lease payments are always an ordinary annuity"** → WRONG. Most lease payments occur at the START of the period (annuity due) — multiply the ordinary annuity PV by (1 + rate)
4. **"Finance and operating lease expense are calculated the same way"** → WRONG. Finance = 2 line items, front-loaded. Operating = 1 line item, level
5. **"Direct financing lease is common"** → Overstated — it's a narrow classification requiring a third-party residual guarantee; most non-finance lessor leases are operating

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ASC | Accounting Standards Codification |
| ROU | Right-of-Use (asset) |
| PV | Present Value |
| GAAP | Generally Accepted Accounting Principles |

## Homework: Gleim SU 3.3 MCQ Focus Areas

1. Apply all five finance lease classification criteria to lessee fact patterns — don't stop early
2. Calculate the lease liability and ROU asset, distinguishing ordinary annuity from annuity due
3. Distinguish finance lease expense recognition (2 lines, front-loaded) from operating lease expense recognition (1 line, level)
4. Classify lessor leases as sales-type, direct financing, or operating
