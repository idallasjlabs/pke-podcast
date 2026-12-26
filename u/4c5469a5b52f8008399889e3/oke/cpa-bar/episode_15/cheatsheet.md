# Episode 15 Cheat Sheet: Derivatives and Hedge Accounting Under ASC 815

## The ASC 815 Derivative Definition — Know Cold

| # | Criterion | Memory Cue |
|---|-----------|------------|
| 1 | One or more underlyings and one or more notional amounts/payment provisions | **Underlying + Notional** |
| 2 | No initial net investment, or smaller than required for similar contracts | **No/Small Investment** |
| 3 | Net settlement provision (or readily convertible asset, or market mechanism) | **Net Settlement** |

> **Memory trick:** UNS — Underlying, No investment, Settlement. All three, or it's not a derivative under ASC 815 (Accounting Standards Codification Topic 815).

## Fair Value Hedge vs. Cash Flow Hedge — The Core Distinction

| | Fair Value Hedge | Cash Flow Hedge |
|---|---|---|
| **Hedges** | Fair value exposure of a recognized asset/liability or firm commitment | Cash flow variability of a forecasted transaction |
| **Classic trigger** | Fixed-rate debt | Variable-rate debt |
| **Derivative** | Marked to fair value → earnings | Marked to fair value → OCI (effective portion) |
| **Hedged item** | ALSO marked to fair value → earnings | NOT remeasured |
| **Ineffective portion** | N/A (both sides already in earnings) | Earnings, immediately |

> **Memory trick:** "Fair value hedge = Fixed rate, both to earnings, Fast." "Cash flow hedge = variable rate, OCI first, Comes later."

## Worked Example Quick Reference — $1,000,000 Notional Swap, $15,000 Fair Value Change

### Fair Value Hedge (fixed-rate debt)
| Entry | Debit | Credit |
|-------|-------|--------|
| Mark swap to FV | Loss on Swap $15,000 | Swap Liability $15,000 |
| Mark debt to FV | Notes Payable (FV hedge adj.) $15,000 | Gain on Hedged Item $15,000 |

**Net earnings impact: $0** — loss and gain offset dollar-for-dollar.

### Cash Flow Hedge (variable-rate debt)
| Entry | Debit | Credit |
|-------|-------|--------|
| Mark swap to FV | Swap Asset $15,000 | OCI $15,000 |
| Reclassify (Q1 next yr) | AOCI $5,000 | Interest Expense $5,000 |

**AOCI roll-forward:** $15,000 → −$5,000 reclassified → **$10,000 ending balance**

## Hedge Effectiveness Requirements

### At Inception (Contemporaneous Documentation)
- Risk management objective and strategy
- Identification of the hedging instrument
- Identification of the hedged item or hedged transaction
- Method for assessing effectiveness

### Ongoing Testing Methods
| Method | Type | Description |
|--------|------|--------------|
| Critical terms match | Qualitative | Confirm notional, maturity, underlying line up |
| Regression analysis | Quantitative | Statistical comparison of value/cash flow movements |
| Dollar-offset method | Quantitative | Numeric comparison of offsetting changes |

### ASU 2017-12 (Targeted Improvements to Accounting for Hedging Activities)
- More qualitative-only assessment permitted (less mandatory regression testing)
- Expanded eligible hedged risks and strategies
- Eliminated separate measurement/reporting of ineffectiveness for most cash flow and net investment hedges
- **Loosened** requirements — did not tighten them

## Exam Traps to Avoid

1. **"Cash flow hedge gain goes to earnings immediately"** → WRONG. Effective portion goes to OCI first
2. **"Fair value hedge gain goes to OCI"** → WRONG. Both sides go to earnings currently
3. **"Fixed-rate debt hedge = cash flow hedge"** → WRONG. Fixed-rate debt fair value exposure = fair value hedge
4. **"Variable-rate debt hedge = fair value hedge"** → WRONG. Variable-rate cash flow exposure = cash flow hedge
5. **"You can document the hedge relationship after the fact, as long as it's before the period end"** → WRONG. Documentation must be contemporaneous, at inception
6. **"ASU 2017-12 made hedge accounting harder to qualify for"** → WRONG. It loosened/simplified the requirements
7. **"A contract missing net settlement can still be a derivative under ASC 815"** → WRONG. All three criteria must be met

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ASC | Accounting Standards Codification |
| ASU | Accounting Standards Update |
| FASB | Financial Accounting Standards Board |
| OCI | Other Comprehensive Income |
| AOCI | Accumulated Other Comprehensive Income |
| CPA | Certified Public Accountant |
| MCQ | Multiple Choice Question |
| SEC | Securities and Exchange Commission |
| AICPA | American Institute of Certified Public Accountants |
| FV | Fair Value |

## Homework: Gleim SU 4.3 MCQ Focus Areas

1. Apply the three-part ASC 815 derivative definition to fact patterns
2. Classify a hedge as fair value vs. cash flow based on the exposure being hedged
3. Identify hedge documentation and effectiveness testing requirements, including ASU 2017-12 simplifications
