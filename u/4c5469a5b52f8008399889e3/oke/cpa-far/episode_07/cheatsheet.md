# Episode 7 Cheat Sheet: PP&E — Depreciation, Disposal, and Impairment

## Worked Example: Depreciation Schedule Comparison

**Asset:** Cost $110,000 | Salvage Value $10,000 | Useful Life 5 years | Est. Total Production 100,000 units
**Depreciable Base = $110,000 − $10,000 = $100,000**

| Year | Straight-Line | DDB (Rate = 40%) | Units-of-Production ($1.00/unit) |
|---|---|---|---|
| 1 | $20,000 | $44,000 (40% × $110,000) | $25,000 (25,000 units) |
| 2 | $20,000 | $26,400 (40% × $66,000) | $30,000 (30,000 units) |
| 3 | $20,000 | $15,840 (40% × $39,600) | $20,000 (20,000 units) |
| 4 | $20,000 | $9,504 (40% × $23,760) | $15,000 (15,000 units) |
| 5 | $20,000 | **$4,256 (floored at salvage — NOT 40% × $14,256)** | $10,000 (10,000 units) |
| **Total** | **$100,000** | **$100,000** | **$100,000** |

> **Memory trick:** DDB rate = 2 ÷ useful life, applied to BOOK VALUE (never the depreciable base). Always floor the last year at salvage value.

## Depreciation Formula Reference

| Method | Formula |
|---|---|
| Straight-Line | (Cost − Salvage) ÷ Useful Life |
| Double-Declining-Balance | Beginning Book Value × (2 ÷ Useful Life); floor at Salvage Value |
| Units-of-Production | [(Cost − Salvage) ÷ Total Est. Units] × Actual Units This Period |

## Impairment Decision Tree (Held for Use)

```
Step 1: RECOVERABILITY TEST
Carrying Value vs. Sum of UNDISCOUNTED Future Cash Flows
│
├── Carrying Value ≤ Undiscounted Cash Flows → NOT impaired. STOP.
│
└── Carrying Value > Undiscounted Cash Flows → IMPAIRED. Go to Step 2.
       │
       Step 2: MEASUREMENT
       Impairment Loss = Carrying Value − Fair Value
       New cost basis = Fair Value
       (No subsequent write-up ever allowed for held-for-use assets)
```

## Worked Example: Two-Step Impairment Test

| Item | Amount |
|---|---|
| Carrying value | $500,000 |
| Undiscounted future cash flows | $460,000 |
| Step 1 result | $460,000 < $500,000 → IMPAIRED |
| Fair value | $410,000 |
| **Impairment loss (Step 2)** | **$500,000 − $410,000 = $90,000** |
| New carrying value | $410,000 |

## Held for Use vs. Held for Sale

| | Held for Use | Held for Sale |
|---|---|---|
| Test | Two-step (recoverability, then measurement) | One-step: lower of carrying value or FV less costs to sell |
| Undiscounted cash flow screen? | Yes (Step 1) | No |
| Write-up allowed? | Never | Yes, up to original carrying value |
| Depreciation? | Continues | Stops |

## Disposal / Exchange / Involuntary Conversion Quick Reference

| Event | Gain/Loss Formula |
|---|---|
| Sale or retirement | Proceeds − Book Value |
| Exchange (commercial substance) | Fair value basis; gain/loss recognized |
| Exchange (no commercial substance / FV not determinable) | Carryover basis; no gain recognized |
| Involuntary conversion (casualty/condemnation) | Proceeds − Book Value (monetary event, not an exchange) |

## Exam Traps to Avoid

1. **"Skip straight to fair value comparison for impairment"** → WRONG. Always run the undiscounted Step 1 recoverability test first
2. **"DDB rate applies to the depreciable base"** → WRONG. It applies to beginning-of-year BOOK VALUE
3. **"DDB can depreciate below salvage value"** → WRONG. Floor the final year at salvage value
4. **"Held-for-sale assets can never be written back up"** → WRONG. That rule is for held-for-USE assets; held-for-sale CAN be written up (capped at original carrying value)
5. **"Impairment loss = Carrying Value − Undiscounted Cash Flows"** → WRONG. Step 2 uses FAIR VALUE, not the Step 1 undiscounted cash flow figure

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| PP&E | Property, Plant, and Equipment |
| DDB | Double-Declining-Balance |
| FV | Fair Value |
| GAAP | Generally Accepted Accounting Principles |

## Homework: Gleim SU 2.3 MCQ Focus Areas

1. Depreciation schedule computation — straight-line, DDB, and units-of-production for the same asset
2. Two-step impairment test — recoverability test, then measurement, for held-for-use assets
3. Held-for-use vs. held-for-sale — different impairment models and depreciation treatment
