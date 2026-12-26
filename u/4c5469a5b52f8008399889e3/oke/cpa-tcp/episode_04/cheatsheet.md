# Episode 4 Cheat Sheet: Net Investment Income Tax and Additional Medicare Tax

## The Core Distinction — Memorize This First

| | NIIT (Net Investment Income Tax) | Additional Medicare Tax |
|---|---|---|
| **Taxes** | Investment income | Earned income (wages/SE income) |
| **Rate** | 3.8% | 0.9% |
| **IRC Authority** | Section 1411 | Sections 3101(b)(2) / 1401(b)(2) |

> **Mnemonic:** "NIIT = Not Income from work. Additional Medicare = Actual work Money."

## NIIT Computation — The "Lesser Of" Mechanic

**NIIT = 3.8% × LESSER OF:**
1. Net Investment Income (NII), or
2. MAGI (Modified Adjusted Gross Income) − Threshold

| Filing Status | MAGI Threshold |
|---|---|
| Single / Head of Household | $200,000 |
| Married Filing Jointly (MFJ) | $250,000 |
| Married Filing Separately (MFS) | $125,000 |

> **These thresholds are NOT inflation-indexed — stable since 2013 enactment. Safe to memorize exactly**, unlike AMT figures (Episode 3), which ARE inflation-indexed.

### What Counts as Net Investment Income (NII)
| Included | Excluded |
|---|---|
| Interest | Wages |
| Dividends | Self-employment income |
| Capital gains | Active trade/business income (material participation) |
| Royalties | Qualified retirement plan distributions |
| Rental income (passive) | Rental income (active, non-passive trade/business) |
| Passive activity income | |

## Additional Medicare Tax Computation

**Additional Medicare Tax = 0.9% × (Wages or SE income − Threshold)**

Same thresholds as NIIT: $200,000 single/HoH, $250,000 MFJ, $125,000 MFS

### Withholding Mechanics — Where It Gets Tricky
| Scenario | Employer Withholds? | Actual Liability |
|---|---|---|
| Single employee, wages > $200,000, one employer | Yes, on excess over $200,000 | Matches (single threshold = $200,000) |
| MFJ, each spouse < $200,000, combined > $250,000 | **NO withholding by either employer** | Owed on combined excess over $250,000 |
| MFJ, one spouse > $200,000 | Yes, on that spouse's excess over $200,000 (may over- or under-withhold vs. joint liability) | Reconciled at filing |
| Self-employed | No employer — self-computed | Computed and paid directly |

> **Mnemonic:** "Employers only see YOUR paycheck, never your spouse's." Reconciliation happens on **Form 8959**.

## Worked Example Recap

### NIIT (Denise, single)
- MAGI $250,000, NII = $8,000 + $6,000 + $10,000 = **$24,000**
- MAGI excess = $250,000 − $200,000 = **$50,000**
- Lesser of $24,000 vs. $50,000 = **$24,000**
- **NIIT = $24,000 × 3.8% = $912**

### Additional Medicare Tax (Marcus, single)
- Wages $220,000, threshold $200,000
- Excess = **$20,000**
- **Additional Medicare Tax = $20,000 × 0.9% = $180**

## Exam Traps to Avoid

1. **"NIIT = 3.8% of MAGI"** → WRONG. It's 3.8% of the LESSER of NII or MAGI excess
2. **"Neither spouse withheld, so nothing is owed"** → WRONG. MFJ liability is based on COMBINED wages against the $250,000 threshold, regardless of individual withholding
3. **Using the $200,000 threshold for an MFJ couple's actual liability** → WRONG. Use $250,000 for MFJ liability; $200,000 only governs per-employer withholding
4. **Applying NIIT to wages or self-employment income** → WRONG. NIIT never applies to earned income
5. **Applying Additional Medicare Tax to dividends or capital gains** → WRONG. Additional Medicare Tax never applies to investment income

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| NIIT | Net Investment Income Tax |
| NII | Net Investment Income |
| MAGI | Modified Adjusted Gross Income |
| MFJ | Married Filing Jointly |
| MFS | Married Filing Separately |
| HoH | Head of Household |
| ACA | Affordable Care Act |
| IRC | Internal Revenue Code |
| SE | Self-Employment |

## Homework: Gleim SU 1.4 MCQ Focus Areas

1. NIIT "lesser of" computation (NII vs. MAGI excess over threshold)
2. Additional Medicare Tax withholding mechanics vs. actual filing-status liability
3. Applying the correct MAGI threshold by filing status to each surtax
