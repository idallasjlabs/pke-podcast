# Episode 3 Cheat Sheet: Alternative Minimum Tax (AMT) for Individuals

## The AMT Computation — Five Steps

| Step | Action |
|---|---|
| 1 | Start with regular taxable income |
| 2 | Add back adjustments and preferences → AMTI (Alternative Minimum Taxable Income) |
| 3 | Subtract AMT exemption (phased out 25¢ per $1 of AMTI above threshold) → AMT base |
| 4 | Apply 26%/28% rate structure to AMT base → Tentative Minimum Tax (TMT) |
| 5 | AMT owed = TMT − regular tax (if positive); Total liability = greater of TMT or regular tax |

> **Mnemonic:** "Build, Strip, Tax, Compare" — Build AMTI, strip the exemption, tax the base, compare to regular tax.

## Common AMT Preference and Adjustment Items

| Item | Type | Added Back? | Notes |
|---|---|---|---|
| State and local tax (SALT) deduction | Adjustment | Yes — always | Most commonly tested addback |
| Standard deduction (if not itemizing) | Adjustment | Yes | Only if taxpayer didn't itemize |
| Private activity bond interest | Preference | Yes | Normally tax-exempt for regular tax; exclusion-type preference |
| ISO bargain element (exercised & held) | Preference | Yes, in exercise year | Deferral-type preference; disqualifying disposition in same year converts to ordinary income instead |
| Excess accelerated depreciation | Preference | Yes (excess over AMT method) | Deferral-type preference |
| Certain miscellaneous itemized deductions | Adjustment | Yes | Not allowed for AMT |

## Deferral vs. Exclusion Preferences — Generates MTC?

| Preference Type | Examples | Generates Minimum Tax Credit (MTC)? |
|---|---|---|
| Deferral (timing difference) | ISO bargain element, accelerated depreciation | **YES** |
| Exclusion (permanent difference) | SALT deduction, private activity bond interest | **NO** |

> **Mnemonic:** "Deferral defers, so it deserves a credit later. Exclusion excludes, forever — no credit."

## AMT Exemption Phase-Out Mechanism

- Formula: Exemption reduced by **$0.25 for every $1** of AMTI above the phase-out threshold
- Both the **exemption amount** and the **phase-out threshold** are inflation-indexed annually — use the figures given in the question, don't memorize a specific year's number
- Rate structure: **26%** up to a statutory breakpoint, **28%** above it — breakpoint also inflation-indexed

## Worked Example Recap (Raj)

- Regular taxable income: $220,000 | Add SALT $15,000 + PAB interest $4,000 + ISO bargain element $20,000
- **AMTI = $259,000**
- Illustrative exemption $90,000 (AMTI below illustrative $500,000 threshold → no phase-out)
- **AMT base = $259,000 − $90,000 = $169,000** (entirely below illustrative $232,600 breakpoint → all at 26%)
- **TMT = $169,000 × 0.26 = $43,940**
- Regular tax = $42,000 → **AMT owed = $43,940 − $42,000 = $1,940**
- **Total liability = $43,940** (= TMT, confirming the "greater of" rule)

## Exam Traps to Avoid

1. **"AMT replaces regular tax"** → WRONG. It's a floor — you pay regular tax plus any TMT excess
2. **Forgetting the exemption subtraction before applying the rate** → WRONG. Always subtract exemption first (see MCQ distractor C in the episode)
3. **Treating ISO bargain element as a preference in a same-year disqualifying disposition** → WRONG. That converts it to ordinary income instead
4. **Assuming SALT addback generates a minimum tax credit** → WRONG. SALT is an exclusion preference — no MTC
5. **Memorizing last year's exact exemption/threshold dollar figures as permanent facts** → WRONG. These are inflation-indexed annually

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| AMT | Alternative Minimum Tax |
| AMTI | Alternative Minimum Taxable Income |
| TMT | Tentative Minimum Tax |
| MTC | Minimum Tax Credit |
| SALT | State and Local Tax (deduction) |
| ISO | Incentive Stock Option |
| PAB | Private Activity Bond |
| IRC | Internal Revenue Code |

## Homework: Gleim SU 1.3 MCQ Focus Areas

1. Build AMTI correctly from a list of adjustments and preference items
2. Compute tentative minimum tax using exemption phase-out and rate structure figures given in the question
3. Identify which preference items (deferral vs. exclusion) generate a minimum tax credit carryforward
