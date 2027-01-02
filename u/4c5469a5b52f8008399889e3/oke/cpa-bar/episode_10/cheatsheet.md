# Episode 10 Cheat Sheet: Cost of Capital and WACC

## Formula Reference

| Component | Formula |
|---|---|
| **After-Tax Cost of Debt** | Kd(after-tax) = Kd(pre-tax) × (1 − tax rate) |
| **Cost of Equity (CAPM)** | Ke = Rf + β × (Rm − Rf) |
| **Market Risk Premium** | Rm − Rf |
| **Weighted Average Cost of Capital (WACC)** | WACC = (Wd × Kd after-tax) + (We × Ke) |

## Worked Example — Memorize the Pattern

**Facts:** Pre-tax cost of debt 8%; tax rate 25%; risk-free rate 3%; beta 1.2; market return 10%; capital structure 40% debt / 60% equity (market values)

| Step | Calculation | Result |
|---|---|---|
| 1. After-tax cost of debt | 8% × (1 − 0.25) | **6%** |
| 2. Market risk premium | 10% − 3% | **7%** |
| 3. Cost of equity (CAPM) | 3% + (1.2 × 7%) | **11.4%** |
| 4. Weighted debt component | 0.40 × 6% | 2.4% |
| 5. Weighted equity component | 0.60 × 11.4% | 6.84% |
| 6. **WACC** | 2.4% + 6.84% | **9.24%** |

> **Memory trick:** "Tax the debt, CAPM the equity, weight it all together." WACC must always land between your cost of debt (6%) and cost of equity (11.4%) — here, 9.24% sits closer to equity because equity has the larger weight (60%).

## Quick Reference

### CAPM Inputs
| Symbol | Meaning |
|---|---|
| Rf | Risk-free rate (e.g., Treasury yield) |
| β | Beta — volatility relative to the market |
| Rm | Expected return on the market |
| Rm − Rf | Market risk premium |

### Beta Interpretation
| Beta | Meaning |
|---|---|
| β = 1 | Moves in line with the market |
| β > 1 | More volatile than the market |
| β < 1 | Less volatile than the market |

### WACC Sanity Check
- WACC must fall **between** the after-tax cost of debt and the cost of equity
- If your computed WACC falls outside that range, you made an arithmetic error

## Exam Traps to Avoid

1. **Using pre-tax cost of debt in WACC** → WRONG. Always tax-affect first (8% → 6% in our example, not 8%)
2. **Forgetting to add Rf back into CAPM** → WRONG. β × (Rm − Rf) is only the risk premium; you must add Rf back
3. **Multiplying beta by Rm directly** (skipping the "minus Rf" step) → WRONG. Market risk premium must be computed first
4. **Using book value weights when market values are given** → WRONG. Market value weights are preferred
5. **Weights that don't sum to 100%** → WRONG. Always verify Wd + We = 100% before computing WACC

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| WACC | Weighted Average Cost of Capital |
| CAPM | Capital Asset Pricing Model |
| Kd | Cost of Debt |
| Ke | Cost of Equity |
| Rf | Risk-Free Rate |
| Rm | Market Return |
| Wd / We | Weight of Debt / Weight of Equity |
| BAR | Business Analysis and Reporting |

## Homework: Gleim SU 3.2 MCQ Focus Areas

1. Compute after-tax cost of debt given a pre-tax rate and tax rate
2. Compute cost of equity using CAPM, correctly identifying the market risk premium
3. Compute a full WACC from raw inputs, verifying weights sum to 100%
