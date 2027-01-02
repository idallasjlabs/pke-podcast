# Episode 23 Cheat Sheet: Foreign Currency Translation and Segment Reporting

## Functional Currency Decision Tree

```
What is the foreign subsidiary's functional currency?
│
├── Local currency (self-contained, local financing/customers)
│     → CURRENT RATE METHOD (Translation)
│     → Plug = Cumulative Translation Adjustment → OCI/AOCI
│
└── Parent's currency / USD (extension of parent's operations)
      → REMEASUREMENT METHOD
      → Plug = Remeasurement Gain/Loss → NET INCOME
```

## Current Rate Method vs. Remeasurement — Side by Side

| Account Type | Current Rate Method | Remeasurement Method |
|---|---|---|
| All Assets/Liabilities | Current rate | — |
| Monetary Assets/Liabilities (cash, A/R, A/P, debt) | — | Current rate |
| Nonmonetary Assets/Liabilities (inventory, PP&E) | — | Historical rate |
| Revenues/Expenses | Weighted-average rate | Mixed (COGS/depreciation at historical) |
| Common Stock/APIC | Historical rate | Historical rate |
| **Resulting Plug** | Cumulative Translation Adjustment (CTA) | Remeasurement Gain/Loss |
| **Where Reported** | OCI → AOCI | Net Income |

> **Memory trick:** "**T**ranslation = **T**otal balance sheet, current rate, **T**ucked into OCI (out of net income's way). **R**emeasurement = mixed **R**ates by account type, **R**ight into net income."

## Segment Reportability — 10% Tests (Meet ANY ONE)

| Test | Threshold |
|---|---|
| **Revenue** | Segment revenue (incl. intersegment) ≥ 10% of combined segment revenue |
| **Profit/Loss** | \|Segment profit/loss\| ≥ 10% of greater of (combined profit of profitable segments) or (combined loss of loss segments) |
| **Assets** | Segment assets ≥ 10% of combined segment assets |

## The 75% Reporting Sufficiency Test

```
Step 1: Apply the 10% tests → identify reportable segments
Step 2: Sum revenue of all reportable segments
Step 3: Is that sum ≥ 75% of total consolidated revenue?
    Yes → Done
    No  → Add more segments until 75% is reached
```

## Required Segment Disclosures

- General information: how segments were identified, products/services of each
- Segment profit or loss and segment assets
- Reconciliation of segment totals to consolidated financial statement totals

## Exam Traps to Avoid

1. **CTA (translation adjustment) placed in net income** → WRONG. Belongs in OCI/AOCI
2. **Remeasurement gain/loss placed in OCI** → WRONG. Belongs in net income
3. **Assuming all 3 segment tests must be met** → WRONG. Meeting ANY ONE of the three 10% tests makes a segment reportable
4. **Skipping the 75% reporting sufficiency test** → WRONG. Always check this after applying the 10% tests
5. **Self-contained foreign sub treated with remeasurement** → WRONG. Self-contained + local currency = current rate method

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ASC | Accounting Standards Codification |
| CTA | Cumulative Translation Adjustment |
| OCI | Other Comprehensive Income |
| AOCI | Accumulated Other Comprehensive Income |
| CODM | Chief Operating Decision Maker |
| APIC | Additional Paid-In Capital |
| PP&E | Property, Plant, and Equipment |

## Homework: Gleim SU 6.3 MCQ Focus Areas

1. Determine current rate vs. remeasurement method from functional currency facts
2. Place the resulting adjustment correctly — OCI vs. net income
3. Apply the 10% thresholds and 75% reporting sufficiency test for segment reportability
