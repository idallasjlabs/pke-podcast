# Episode 12 Cheat Sheet: Working Capital Management

## Formula Reference

| Concept | Formula |
|---|---|
| **Economic Order Quantity (EOQ)** | EOQ = √[(2 × D × S) / H] |
| **Number of Orders per Year** | D ÷ EOQ |
| **Total Ordering Cost** | (D ÷ EOQ) × S |
| **Total Carrying Cost** | (EOQ ÷ 2) × H |
| **Effective Annual Cost of Forgoing a Cash Discount** | [Discount % ÷ (1 − Discount %)] × [365 ÷ (Net Period − Discount Period)] |

## Worked Example — EOQ (Memorize the Pattern)

**Facts:** Annual demand (D) = 10,000 units; ordering cost (S) = $20/order; carrying cost (H) = $0.40/unit/year

| Step | Calculation | Result |
|---|---|---|
| 1. Numerator (2DS) | 2 × 10,000 × 20 | 400,000 |
| 2. Divide by H | 400,000 ÷ 0.40 | 1,000,000 |
| 3. Square root | √1,000,000 | **EOQ = 1,000 units** |
| 4. Orders per year | 10,000 ÷ 1,000 | 10 orders |
| 5. Total ordering cost | 10 × $20 | $200 |
| 6. Total carrying cost | (1,000 ÷ 2) × $0.40 | $200 |
| 7. **Total inventory cost** | $200 + $200 | **$400/year** |

> **Built-in check:** At EOQ, total ordering cost ALWAYS equals total carrying cost. If they don't match, recheck your math.

## Worked Example — Cash Discount Annualization

**Facts:** Credit terms "2/10, net 30"

| Step | Calculation | Result |
|---|---|---|
| 1. Discount factor | 0.02 ÷ (1 − 0.02) | 0.0204 |
| 2. Extra days (net period − discount period) | 30 − 10 | 20 days |
| 3. Annualization factor | 365 ÷ 20 | 18.25 |
| 4. **Effective annual cost** | 0.0204 × 18.25 | **≈ 37.2%** |

> **Rule of thumb:** If the effective annual cost of forgoing a discount exceeds the company's borrowing rate, take the discount — even if it means borrowing short-term to do so.

## Cash Management Quick Reference

| Concept | Definition | Benefits |
|---|---|---|
| **Disbursement Float** | Delay between writing a check and funds leaving the account | Payer (cash available longer) |
| **Collection Float** | Delay between receiving payment and having usable funds | Hurts payee — minimize this |
| **Lockbox System** | Bank-operated collection point for customer payments | Reduces collection float |

## Receivables & Factoring Quick Reference

| Term | Meaning |
|---|---|
| "2/10, net 30" | 2% discount if paid in 10 days; full amount due in 30 days |
| **Factoring** | Selling receivables to a third party (factor) at a discount for immediate cash; often transfers collection risk |

## Exam Traps to Avoid

1. **Multiplying by H instead of dividing** in the EOQ formula → WRONG (gives a much smaller, incorrect EOQ)
2. **Dropping the factor of 2** in the EOQ numerator → WRONG (gives an EOQ that's off by √2 or a clean multiple)
3. **Using the discount period (10 days) instead of the gap (20 days)** when annualizing a cash discount → WRONG. Always use net period minus discount period
4. **Assuming disbursement float and collection float benefit the same party** → WRONG. They benefit opposite parties
5. **Treating higher liquidity as an unambiguous good** → WRONG. More liquidity often comes at the cost of profitability

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| EOQ | Economic Order Quantity |
| D | Annual Demand (units) |
| S | Fixed Cost per Order |
| H | Annual Carrying Cost per Unit |
| BAR | Business Analysis and Reporting |

## Homework: Gleim SU 3.4 MCQ Focus Areas

1. Compute EOQ, number of orders, and total inventory cost — verify ordering cost equals carrying cost
2. Explain float mechanics and lockbox system benefits
3. Evaluate receivables policy: cash discount annualization and factoring cost-benefit tradeoffs
