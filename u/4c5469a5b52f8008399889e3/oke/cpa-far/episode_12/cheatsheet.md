# Episode 12 Cheat Sheet: Stockholders' Equity and Earnings Per Share

## Stockholders' Equity Quick Reference

| Item | Key Rule |
|---|---|
| Common/preferred stock issuance | Split between par value account and Additional Paid-In Capital (APIC) |
| Treasury stock | Recorded at COST; CONTRA-EQUITY; reduces total equity; NOT an asset |
| Cash dividends | Reduce Retained Earnings at DECLARATION |
| Stock dividends | Reclassify within equity (RE → Common Stock/APIC); total equity UNCHANGED |

## Preferred Stock Feature Matrix

| Feature | Cumulative | Noncumulative |
|---|---|---|
| Skipped dividend | Accumulates as "dividends in arrears" | Forfeited permanently |
| Basic EPS treatment | Subtract current-year requirement REGARDLESS of declaration | Subtract ONLY if declared |

| Feature | Participating | Nonparticipating |
|---|---|---|
| Dividend ceiling | Can share beyond stated rate | Capped at stated rate |

> **Memory trick:** "Cumulative = Comes due no matter what." "Participating = Piece of the upside."

## Basic EPS Formula

**Basic EPS = (Net Income − Preferred Dividends) ÷ Weighted-Average Common Shares Outstanding**

## Diluted EPS — Two Methods Side by Side

| | Treasury Stock Method | If-Converted Method |
|---|---|---|
| **Applies to** | Options, warrants | Convertible bonds, convertible preferred stock |
| **Numerator adjustment** | None | + After-tax interest (bonds) OR − eliminated preferred dividend (convertible preferred) |
| **Denominator adjustment** | Net incremental shares only | Full as-if-converted shares |
| **Qualifying condition** | Exercise price < average market price | Must be dilutive (lowers EPS) |

## Worked Example: Full Diluted EPS Build

**Facts:** Net income $500,000 | Noncumulative preferred dividends declared $40,000 | Weighted-avg. common shares 200,000 | Options: 20,000 @ $25 exercise, $40 avg. market price | Convertible bonds: $1,000,000 face, 6% coupon, convertible into 40,000 shares, 25% tax rate

| Line | Formula | Amount |
|---|---|---|
| **Basic EPS numerator** | $500,000 − $40,000 | $460,000 |
| **Basic EPS** | $460,000 ÷ 200,000 | **$2.30** |
| Options: assumed proceeds | 20,000 × $25 | $500,000 |
| Options: hypothetical repurchase | $500,000 ÷ $40 | 12,500 shares |
| Options: incremental shares | 20,000 − 12,500 | **7,500 shares** |
| Bonds: annual interest | $1,000,000 × 6% | $60,000 |
| Bonds: after-tax addback | $60,000 × (1 − 0.25) | **$45,000** |
| Bonds: as-if-converted shares | Given | **40,000 shares** |
| **Diluted numerator** | $460,000 + $45,000 | **$505,000** |
| **Diluted denominator** | 200,000 + 7,500 + 40,000 | **247,500** |
| **Diluted EPS** | $505,000 ÷ 247,500 | **$2.04** |

> **Self-check:** Diluted EPS ($2.04) < Basic EPS ($2.30) — confirms both securities are dilutive. If diluted EPS ever comes out HIGHER than basic, you made an error (likely including an antidilutive security).

## Antidilution Test

| Rule | Detail |
|---|---|
| Dilutive security | Including it DECREASES EPS → include it |
| Antidilutive security | Including it INCREASES EPS → EXCLUDE it entirely |
| Options antidilutive when | Exercise price > average market price (out of the money) |
| Convertibles antidilutive when | Per-share effect of addback exceeds basic EPS |

## Exam Traps to Avoid

1. **"Treasury stock is an asset"** → WRONG. It's a contra-equity account, reducing total equity
2. **"Noncumulative dividends reduce EPS even if not declared"** → WRONG. Only cumulative dividends do that
3. **"Options adjust the numerator"** → WRONG. Treasury stock method only affects the denominator
4. **"Add back gross interest for convertible bonds"** → WRONG. Must add back interest NET OF TAX
5. **"Always include convertibles in diluted EPS"** → WRONG. Only if dilutive — check the antidilution test first
6. **"Diluted EPS can exceed basic EPS"** → WRONG. Diluted EPS is always ≤ basic EPS by construction

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| EPS | Earnings Per Share |
| APIC | Additional Paid-In Capital |
| ASC | Accounting Standards Codification |
| GAAP | Generally Accepted Accounting Principles |

## Homework: Gleim SU 3.4 MCQ Focus Areas

1. Apply preferred stock features (cumulative/noncumulative, participating/nonparticipating) to dividend fact patterns
2. Calculate basic EPS, correctly handling the preferred dividend adjustment
3. Apply the treasury stock method to compute incremental shares from options/warrants
4. Apply the if-converted method and antidilution test to build a complete diluted EPS calculation
