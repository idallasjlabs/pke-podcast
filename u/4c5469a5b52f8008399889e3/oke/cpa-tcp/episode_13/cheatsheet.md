# Episode 13 Cheat Sheet: Choice of Entity — Tax Planning Considerations

## Entity Tax DNA — Know Cold

| Entity | Entity-Level Tax? | Tax Layers | SE Tax / FICA | Liability Shield | Section 199A? |
|---|---|---|---|---|---|
| **Sole Proprietorship** | No | 1 | SE tax on all net earnings | No | Yes |
| **Partnership** | No | 1 | SE tax on GP distributive share | No (LP varies) | Yes |
| **S Corporation** | No (generally) | 1 | FICA on reasonable wages only | Yes | Yes |
| **C Corporation** | Yes (§11, flat 21%) | 2 (entity + dividend) | N/A | Yes | No |

> **Memory trick:** "SPS-C" — **S**ole prop and **P**artnership pay SE tax on everything; **S** corp splits wages vs. distributions; **C** corp is the only one taxed twice.

## Entity-Choice Tax Comparison — Worked Numbers ($100 of profit)

| Path | Calculation | Result |
|---|---|---|
| C corp entity-level tax | $100 × 21% | $21.00 |
| After-tax corporate earnings | $100 − $21.00 | $79.00 |
| Shareholder dividend tax (top qualified rate) | $79.00 × 20% | $15.80 |
| **Total C corp combined tax** | $21.00 + $15.80 | **$36.80 (36.8%)** |
| Pass-through QBI deduction | $100 × 20% | $20.00 |
| Pass-through taxable income | $100 − $20.00 | $80.00 |
| Pass-through tax (37% bracket) | $80.00 × 37% | **$29.60** |
| **Tax savings vs. C corp** | $36.80 − $29.60 | **$7.20 per $100** |

## Section 199A QBI Deduction — Decision Tree

1. **Is taxable income below the threshold?** → Deduction generally available in full (up to 20% of QBI), regardless of business type.
2. **Above the threshold — is it an SSTB (specified service trade or business: health, law, accounting, consulting, financial services, etc.)?** → Deduction phases out and can be fully eliminated.
3. **Above the threshold — NOT an SSTB?** → Deduction limited to the GREATER of:
   - 50% of W-2 wages paid, OR
   - 25% of W-2 wages + 2.5% of UBIA (unadjusted basis immediately after acquisition) of qualified property

> **Mnemonic — "TSW":** **T**hreshold first, then **S**STB check, then **W**-2 wages/UBIA limitation.

## Entity Conversion Triggers (S Corp → C Corp, or Choosing C Corp Upfront)

| Trigger | Why It Favors C Corporation |
|---|---|
| Raising venture capital / institutional funding | Investors typically require C corp structure |
| QSBS planning (IRC §1202) | Gain exclusion only available for C corp stock, 5-year hold |
| Reinvesting earnings rather than distributing | Defers the second (dividend) layer of tax indefinitely |
| Planning for IPO / large-scale expansion | Corporate form standard for public markets |

## Exam Traps to Avoid

1. **"All pass-through income avoids self-employment tax"** → WRONG. General partners and sole proprietors pay SE tax on net earnings; only S corp distributions (beyond reasonable wages) escape it.
2. **"Section 199A applies to C corporations too"** → WRONG. C corps already get the flat 21% rate instead.
3. **"199A is available regardless of income level"** → WRONG. Threshold, SSTB phase-out, and W-2 wages/UBIA limitation all apply above the threshold.
4. **Fabricated exemptions (e.g., "exempt if reinvested within 90 days")** → WRONG. If you don't recognize the rule, it probably doesn't exist.
5. **"S corporations have no restrictions on shareholders"** → WRONG. 100-shareholder limit, one class of stock, generally individuals/certain trusts/estates only.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| QBI | Qualified Business Income |
| SSTB | Specified Service Trade or Business |
| UBIA | Unadjusted Basis Immediately After Acquisition |
| SE Tax | Self-Employment Tax |
| SECA | Self-Employed Contributions Act |
| FICA | Federal Insurance Contributions Act |
| IRC | Internal Revenue Code |
| QSBS | Qualified Small Business Stock |
| TCP | Tax Compliance and Planning |

## Homework: Gleim SU 4.1 MCQ Focus Areas

1. Matching entity types to their correct tax treatment (pass-through vs. entity-level, SE tax vs. FICA)
2. Section 199A mechanics — threshold, SSTB phase-out, W-2 wages/UBIA limitation
3. Identifying business scenarios that favor entity conversion
