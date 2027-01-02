# Episode 21 Cheat Sheet: Financial Forecasting and Pro Forma Statements

## The AFN Formula — Know Cold

**AFN = (A\*/S0) × ΔS − (L\*/S0) × ΔS − (M × S1 × (1 − payout ratio))**

| Symbol | Meaning | Memory Cue |
|--------|---------|------------|
| A* | Assets that vary with sales | **Assets you NEED** |
| S0 | Base (current) sales | **Starting point** |
| ΔS | Change in sales (S1 − S0) | **The growth** |
| L* | Spontaneous liabilities | **Financing you get FREE** |
| M | Net profit margin | **Cents per sales dollar** |
| S1 | Projected sales | **Ending point** |
| Payout ratio | % of NI paid as dividends | **What leaves the company** |
| Retention ratio | 1 − payout ratio | **What STAYS in the company** |

> **Memory trick:** AFN = "What I NEED" − "What I get for FREE" − "What I KEEP." Three pieces, three subtractions.

## Worked Example — Reference Numbers

| Input | Value |
|-------|-------|
| S0 (base sales) | $10,000,000 |
| S1 (projected sales) | $12,000,000 |
| ΔS | $2,000,000 |
| A* | $8,000,000 (80% of S0) |
| L* | $2,000,000 (20% of S0) |
| M | 6% |
| Payout ratio | 40% (retention = 60%) |

| Step | Formula | Result |
|------|---------|--------|
| 1. Required asset increase | 0.80 × $2,000,000 | $1,600,000 |
| 2. Spontaneous liability increase | 0.20 × $2,000,000 | $400,000 |
| 3. Addition to retained earnings | 6% × $12,000,000 × 60% | $432,000 |
| **AFN** | $1,600,000 − $400,000 − $432,000 | **$768,000** |

## Quick Reference

### What Varies With Sales vs. What Doesn't
| Varies With Sales (Spontaneous) | Requires Separate Financing Decision |
|----------------------------------|----------------------------------------|
| Cost of goods sold | Long-term debt |
| Accounts receivable | Common stock / paid-in capital |
| Inventory | "Lumpy" fixed assets (new plant, new line) |
| Accounts payable | Notes payable |
| Accrued liabilities | — |

### Direction of Effect on AFN
| Change | Effect on AFN |
|--------|---------------|
| Higher sales growth rate (↑ΔS) | Increases AFN (usually) |
| Higher payout ratio (↓ retention) | Increases AFN |
| Higher asset-to-sales ratio (A\*/S0) | Increases AFN |
| Higher spontaneous-liability-to-sales ratio (L\*/S0) | Decreases AFN |
| Higher profit margin (M) | Decreases AFN |

### Sensitivity Analysis vs. Scenario Analysis vs. Monte Carlo
| Technique | What Changes |
|-----------|-------------|
| **Sensitivity analysis** | ONE input at a time |
| **Scenario analysis** | MULTIPLE inputs together, coherent story |
| **Monte Carlo simulation** | Probability distributions across many inputs, many iterations |

## Exam Traps to Avoid

1. **Using the payout ratio instead of the retention ratio** → WRONG. Always compute 1 − payout ratio first
2. **Using S0 instead of S1 in the net income term** → WRONG. Net income is computed on PROJECTED sales (S1)
3. **Forgetting to net out spontaneous liabilities** → WRONG. AFN is NOT just the required asset increase
4. **Assuming the AFN model accounts for economies of scale** → WRONG. It does NOT — that's exactly its limitation
5. **Treating fixed assets as always spontaneous** → WRONG. Lumpy/discrete asset additions break the smooth percentage-of-sales assumption

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| AFN | Additional Funds Needed |
| COGS | Cost of Goods Sold |
| BAR | Business Analysis and Reporting |
| S0 | Base-period (current) sales |
| S1 | Projected (forecasted) sales |
| ΔS | Change in sales |

## Homework: Gleim SU 6.1 MCQ Focus Areas

1. Compute AFN from a full data set, isolating each of the three pieces
2. Build a pro forma income statement using the percentage-of-sales method
3. Identify forecasting-limitation scenarios (structural change, lumpy assets, economies of scale)
