# Episode 17 Cheat Sheet: C Corporation Taxation — Formation and Income

## Section 351 Formation — Know Cold

| Element | Rule |
|---------|------|
| Nonrecognition trigger | Property contributed **solely** for stock |
| Control requirement | Transferor group owns **≥80%** voting power AND **≥80%** each class nonvoting stock immediately after |
| Gain w/ boot | Recognized = **lesser of** realized gain or FMV of boot |
| Loss w/ boot | **Never recognized** — always deferred |
| Shareholder stock basis | Basis of property contributed + gain recognized − boot received |
| Corporation's basis in property | Transferor's basis + gain recognized by transferor |

> **Memory trick:** "80/80 to defer" — you need 80% of voting AND 80% of each nonvoting class to get Section 351 treatment. **"Boot floors gain, never loss."**

## Worked Example — Formation with Boot

| Step | Calculation | Result |
|------|------------|--------|
| Total value received | $35,000 stock + $10,000 cash | $45,000 |
| Realized gain | $45,000 − $30,000 basis | **$15,000** |
| Recognized gain | Lesser of $15,000 realized or $10,000 boot | **$10,000** |
| Shareholder stock basis | $30,000 + $10,000 recognized − $10,000 boot | **$30,000** |
| Corporation's basis in asset | $30,000 + $10,000 recognized gain | **$40,000** |

## Corporate Tax Rate

**Flat 21%** on all taxable income (Tax Cuts and Jobs Act of 2017, effective for tax years beginning after 12/31/2017). No brackets.

## Book-Tax Differences

| Type | Reverses? | Common Examples |
|------|-----------|-----------------|
| **Permanent** | No | Federal tax expense, 50% of meals, muni bond interest, key-employee life insurance proceeds |
| **Temporary** | Yes | Depreciation (book vs. MACRS), bad debt method, unearned revenue |

> **Memory trick:** Permanent = "Pays forever, never flips." Temporary = "Ticks and eventually flips."

## Dividends-Received Deduction (DRD) — Worked Table

| Ownership % in Payor | DRD Rate | Taxable Income Limitation |
|-----------------------|----------|----------------------------|
| < 20% | 50% | 50% of taxable income (before DRD, NOL, cap loss carryback) |
| 20% – < 80% | 65% | 65% of taxable income (same basis) |
| ≥ 80% (affiliated group) | 100% | No limitation |

**Exception:** Taxable income limitation is waived if the full DRD would create or increase an NOL.

### Worked DRD Example
| Item | Value |
|------|-------|
| Ownership in payor | 25% → 65% tier |
| Dividend received | $50,000 |
| Tentative DRD (65% × $50,000) | **$32,500** |
| Taxable income before DRD | $400,000 |
| Limitation (65% × $400,000) | $260,000 |
| DRD allowed (not limited, since $32,500 < $260,000) | **$32,500** |

> **Memory trick:** "50-65-100" tracks ownership tiers "less than 20 / 20 to 80 / 80 plus." Always check the cap — but remember the NOL override.

## Exam Traps to Avoid

1. **"Recognized gain equals realized gain"** → WRONG when boot is present. Recognized is always the LESSER of realized or boot.
2. **"Loss is recognized because boot was received"** → WRONG. Losses are never recognized under Section 351.
3. **"50% ownership qualifies for the 100% DRD"** → WRONG. 100% requires 80%+ ownership (affiliated group).
4. **"The DRD is always capped at the taxable income limitation"** → WRONG. The cap is waived if the full DRD creates/increases an NOL.
5. **"Corporate tax rates are graduated like individual rates"** → WRONG. Flat 21%, no brackets.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| IRC | Internal Revenue Code |
| FMV | Fair Market Value |
| DRD | Dividends-Received Deduction |
| NOL | Net Operating Loss |
| MACRS | Modified Accelerated Cost Recovery System |
| TCJA | Tax Cuts and Jobs Act (of 2017) |
| GAAP | Generally Accepted Accounting Principles |

## Homework: Gleim SU 5.1 MCQ Focus Areas

1. Section 351 boot, recognized gain, and basis calculations
2. DRD percentage tiers and the taxable income limitation (with NOL override)
3. Classifying book-tax differences as permanent or temporary on Schedule M-1
