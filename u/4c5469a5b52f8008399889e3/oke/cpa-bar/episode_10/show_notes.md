# Episode 10 Show Notes: Cost of Capital and WACC

## Episode Summary

In this episode, Professor Matilda Reyes builds the discount rate that Episode 9 simply assumed. We calculate the after-tax cost of debt (accounting for the interest tax shield), the cost of equity using the Capital Asset Pricing Model (CAPM), and combine both into the Weighted Average Cost of Capital (WACC). We work through a full numeric example — 8% pre-tax cost of debt, 25% tax rate, CAPM inputs of a 3% risk-free rate, 1.2 beta, and 10% market return, and a 40%/60% debt/equity capital structure — and walk through two CPA exam-style MCQs.

**Gleim Study Unit:** 3.2 — Cost of Capital
**Exam Section:** Business Analysis and Reporting (BAR)

## Key Takeaways

1. **After-tax cost of debt = pre-tax cost of debt × (1 − tax rate)** — always tax-affect the cost of debt before using it in WACC.
2. **Cost of equity (CAPM) = risk-free rate + beta × market risk premium**, where market risk premium = market return − risk-free rate.
3. **WACC = (weight of debt × after-tax cost of debt) + (weight of equity × cost of equity)** — weights should be based on market values when available and must sum to 100%.
4. **WACC always falls between the cost of debt and the cost of equity** — a fast sanity check for exam day.
5. **WACC serves double duty**: it's the discount rate used in NPV and the hurdle rate compared against IRR (ties directly back to Episode 9).

## Key Concepts Explained

### After-Tax Cost of Debt
Interest expense is tax-deductible, so a company's effective cost of debt is lower than its stated interest rate. Worked example: 8% pre-tax cost of debt, 25% tax rate → after-tax cost of debt = 8% × (1 − 0.25) = **6%**.

### Cost of Equity via CAPM
CAPM estimates the return equity holders require: Ke = Rf + β × (Rm − Rf). Worked example: risk-free rate 3%, beta 1.2, market return 10% → market risk premium = 10% − 3% = 7% → cost of equity = 3% + (1.2 × 7%) = **11.4%**.

### Weighted Average Cost of Capital (WACC)
Blends the after-tax cost of debt and the cost of equity, weighted by capital structure proportions. Worked example: 40% debt, 60% equity → WACC = (0.40 × 6%) + (0.60 × 11.4%) = 2.4% + 6.84% = **9.24%**.

### Cost of Debt vs. Cost of Equity
| | Cost of Debt | Cost of Equity |
|---|---|---|
| **Directly observable?** | Yes — stated interest rate | No — must be estimated (CAPM) |
| **Tax effect?** | Tax-deductible → must tax-affect | No tax deduction on dividends |
| **Relative cost** | Typically lower | Typically higher (more risk borne by equity holders) |
| **Priority in liquidation** | Senior to equity | Residual claim, last in line |

## Exam Tips

- **Always tax-affect the cost of debt** — using the pre-tax rate directly in WACC is the single most common error (e.g., 10.04% instead of 9.24% in our worked example).
- **Write out all three CAPM terms** (Rf, β × market risk premium, and the addition back of Rf) every time — skipping any one step produces a wrong-but-plausible answer.
- **Check that capital structure weights sum to 100%** before computing WACC.
- **Use market value weights**, not book value weights, when market values are given.
- **Sanity check:** WACC must fall between the cost of debt and the cost of equity — never outside that range.

## MCQ Practice Themes (Gleim SU 3.2)

1. After-tax cost of debt computation (tax shield adjustment)
2. CAPM cost of equity computation, including market risk premium identification
3. Full WACC computation from raw inputs, with correct weighting

## References

- [Corporate Finance Institute — Weighted Average Cost of Capital (WACC)](https://corporatefinanceinstitute.com/resources/valuation/what-is-wacc-formula/)
- [Corporate Finance Institute — Capital Asset Pricing Model (CAPM)](https://corporatefinanceinstitute.com/resources/valuation/capital-asset-pricing-model-capm/)
- [AICPA CPA Exam Blueprints — BAR Discipline Section](https://www.aicpa-cima.com/resources/download/cpa-exam-blueprints-bar)
- [Gleim CPA Review — BAR Study Unit 3: Financial Management](https://www.gleim.com/cpa-review/)
- [Investopedia — Weighted Average Cost of Capital (WACC)](https://www.investopedia.com/terms/w/wacc.asp)

## Next Episode

**Episode 11:** Financial Risk Management: Derivatives and Hedging — Interest rate, currency, and commodity risk, and how forwards, futures, options, and swaps hedge financial exposure (Gleim SU 3.3)
