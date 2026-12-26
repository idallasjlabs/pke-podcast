# Episode 9 Cheat Sheet: Capital Budgeting — NPV, IRR, and Payback

## Formula Reference

| Method | Formula |
|---|---|
| **Net Present Value (NPV)** | NPV = Σ [CFₜ ÷ (1+r)ᵗ] − Initial Investment |
| **PV of Level Annuity (shortcut)** | PV = CF × PVIFA(r, n) |
| **Internal Rate of Return (IRR)** | The rate r such that NPV = 0 |
| **Payback Period (level CF)** | Payback = Initial Investment ÷ Annual Cash Flow |
| **Discounted Payback Period** | Same as payback, but using discounted (PV) cash flows |

## Worked Example — Memorize the Pattern

**Facts:** $500,000 initial investment; $150,000/year for 5 years; discount rate 10%

| Year | Cash Flow | PV Factor (10%) | Present Value |
|---|---|---|---|
| 1 | $150,000 | 0.9091 | $136,364 |
| 2 | $150,000 | 0.8264 | $123,967 |
| 3 | $150,000 | 0.7513 | $112,697 |
| 4 | $150,000 | 0.6830 | $102,452 |
| 5 | $150,000 | 0.6209 | $93,138 |
| **Total PV of Inflows** | | | **$568,618** |
| Less: Initial Investment | | | ($500,000) |
| **NPV** | | | **$68,618** |

- **IRR ≈ 15.24%** (rate where NPV = 0) → exceeds 10% hurdle rate → **Accept**
- **Simple Payback = $500,000 ÷ $150,000 = 3.33 years**
- **Discounted Payback ≈ 4.26 years** (cumulative PV crosses $500,000 partway through Year 5)

> **Memory trick:** NPV = dollars. IRR = a rate. Payback = time. Three different units, three different questions — but for one conventional project, they should all point the same direction.

## Decision Rules — Quick Reference

| Method | Accept If... | Reject If... |
|---|---|---|
| NPV | NPV ≥ 0 | NPV < 0 |
| IRR | IRR ≥ hurdle rate | IRR < hurdle rate |
| Mutually exclusive projects | Highest positive NPV wins | — |

## Strengths & Weaknesses at a Glance

| Method | Strength | Weakness |
|---|---|---|
| NPV | Measures actual value created; realistic reinvestment assumption (at discount rate) | Needs an accurate discount rate |
| IRR | Intuitive percentage return | Assumes reinvestment at IRR; multiple IRRs possible with non-conventional cash flows |
| Payback | Simple; flags liquidity/risk | Ignores time value of money; ignores cash flows after cutoff |
| Discounted Payback | Respects time value of money | Still ignores cash flows after cutoff |

## Exam Traps to Avoid

1. **Reporting PV of inflows instead of NPV** → WRONG. Always subtract the initial investment (e.g., $568,618 is NOT the NPV; $68,618 is)
2. **"IRR exceeds hurdle rate → reject"** → WRONG. IRR ≥ hurdle rate means ACCEPT
3. **Trusting IRR over NPV for mutually exclusive projects** → WRONG. NPV is theoretically superior when the two disagree
4. **Simple payback = profitability measure** → WRONG. Payback ignores everything after the cutoff and ignores time value of money
5. **Assuming every project has exactly one IRR** → WRONG. Non-conventional cash flows (more than one sign change) can produce multiple IRRs

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| NPV | Net Present Value |
| IRR | Internal Rate of Return |
| PV | Present Value |
| PVIFA | Present Value Interest Factor of an Annuity |
| CF | Cash Flow |
| WACC | Weighted Average Cost of Capital |
| BAR | Business Analysis and Reporting |

## Homework: Gleim SU 3.1 MCQ Focus Areas

1. Compute NPV from a multi-year cash flow schedule and discount rate
2. Compute or interpret IRR and compare to a stated hurdle rate
3. Compute payback period and discounted payback period, and identify their limitations
