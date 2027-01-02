# Episode 15 Cheat Sheet: Pension Accounting Under ASC 715

## Defined Contribution vs. Defined Benefit

| | Defined Contribution | Defined Benefit |
|---|---|---|
| Promise | Defined contribution | Defined future benefit |
| Investment risk | Employee | Employer |
| Expense = | Required contribution | Actuarially computed net periodic pension cost |

## The Five Components of Net Periodic Pension Cost — Know Cold

| # | Component | Formula | Sign |
|---|-----------|---------|------|
| 1 | Service cost | Actuarial PV of benefits earned this period | **+ Increase** |
| 2 | Interest cost | Discount rate × **beginning** PBO | **+ Increase** |
| 3 | Expected return on plan assets | Expected rate × **beginning** fair value of plan assets | **− Decrease** |
| 4 | Amortization of prior service cost | Retroactive cost ÷ remaining service period | Usually **+ Increase** |
| 5 | Amortization of net actuarial gain/loss | Excess over 10% corridor ÷ avg. remaining service period | **+ (loss) / − (gain)** |

> **Mnemonic:** "**S**ome **I**nvestors **E**xpect **P**ension **A**mortization" — Service, Interest, Expected return, Prior service, Actuarial gain/loss.

## The Two Rollforwards — Same Skeleton, Different Inputs

### PBO Rollforward
```
Beginning PBO
+ Service cost
+ Interest cost
+/− Actuarial (gain)/loss on obligation
− Benefits paid
= Ending PBO
```

### Plan Assets Rollforward
```
Beginning fair value of plan assets
+ ACTUAL return on assets (not expected!)
+ Employer contributions
− Benefits paid
= Ending fair value of plan assets
```

**Funded Status = Ending Plan Assets − Ending PBO**
- Positive → Net pension **asset** (overfunded)
- Negative → Net pension **liability** (underfunded)

## Worked Numeric Example — Full Computation

**Facts:** Service cost $90,000 | Discount rate 6% | Beginning PBO $800,000 | Expected return rate 7% | Beginning plan assets $750,000 | Prior service cost amortization $8,000 | Actuarial loss amortization $5,000 | Actuarial loss on PBO $15,000 | Benefits paid $40,000 | Actual return $60,000 | Employer contribution $70,000

| Net Periodic Pension Cost | Amount |
|----------------------------|--------|
| Service cost | $90,000 |
| Interest cost (6% × $800,000) | $48,000 |
| Expected return (7% × $750,000) | ($52,500) |
| Prior service cost amortization | $8,000 |
| Actuarial loss amortization | $5,000 |
| **Total net periodic pension cost** | **$98,500** |

| PBO Rollforward | Amount | Plan Assets Rollforward | Amount |
|------------------|--------|--------------------------|--------|
| Beginning PBO | $800,000 | Beginning fair value | $750,000 |
| + Service cost | $90,000 | + Actual return | $60,000 |
| + Interest cost | $48,000 | + Employer contribution | $70,000 |
| + Actuarial loss | $15,000 | − Benefits paid | ($40,000) |
| − Benefits paid | ($40,000) | | |
| **Ending PBO** | **$913,000** | **Ending plan assets** | **$840,000** |

**Funded status:** $840,000 − $913,000 = **($73,000)** — net pension liability

## Exam Traps to Avoid

1. **Using ending PBO for interest cost** → WRONG. Always the **beginning** PBO
2. **Using actual return in net periodic pension cost** → WRONG. Use **expected** return; actual return only appears in the plan assets rollforward
3. **Treating defined contribution plans like defined benefit plans** → WRONG. DC plan expense = required contribution, no actuarial computation
4. **Confusing net periodic pension cost (income statement) with funded status (balance sheet)** → Related but computed differently
5. **Amortizing all actuarial gains/losses immediately** → WRONG. Only the excess beyond the 10% corridor is amortized

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ASC | Accounting Standards Codification |
| PBO | Projected Benefit Obligation |
| OCI | Other Comprehensive Income |
| ERISA | Employee Retirement Income Security Act |
| PBGC | Pension Benefit Guaranty Corporation |

## Homework: Gleim SU 4.3 MCQ Focus Areas

1. Compute net periodic pension cost with all five components correctly signed
2. Perform the PBO rollforward (beginning + service cost + interest cost +/− actuarial gain/loss − benefits paid)
3. Distinguish expected vs. actual return on plan assets across the two different calculations
