# Episode 23 Cheat Sheet: Trust and Fiduciary Income Taxation (Form 1041)

## The Core Framework — Know Cold

### Simple Trust vs. Complex Trust
| Test | Simple Trust | Complex Trust |
|---|---|---|
| Distributes ALL income currently? | Required | Not required (may accumulate) |
| Distributes principal/corpus? | Never | May |
| Makes charitable distributions? | Never | May |
| Personal exemption (Form 1041) | **$300** | **$100** |
| (Estate, for comparison) | — | **$600** |

> **Memory trick:** "3-1-6" — Simple = $300, Complex = $100 (one digit smaller family), Estate = $600 (the big one). Fail ANY simple-trust condition → automatically complex.

## The DNI Formula — Worked Example (Hartley Family Trust)

**Facts:** Simple trust, sole beneficiary Grace. $40,000 taxable interest, $10,000 tax-exempt interest, $20,000 LTCG allocated to corpus, $5,000 trustee fees (allocated to taxable interest).

| Step | Formula | Answer |
|---|---|---|
| 1. Accounting income | Taxable interest + tax-exempt interest − fees | **$45,000** |
| 2. Taxable income before DD & exemption | (Taxable interest + LTCG) − fees | **$55,000** |
| 3. DNI | Taxable income before DD − corpus LTCG + tax-exempt add-back | **$45,000** |
| 4. Distribution deduction | Lesser of (distributed, DNI) − tax-exempt component | **$35,000** |
| 5. Trust's taxable income | Taxable income before DD − DD − exemption | **$19,700** |
| 6. Beneficiary K-1 | $35,000 taxable interest + $10,000 tax-exempt interest | **$45,000 total** |

**Reconciliation:** $19,700 trust income ≈ $20,000 LTCG − $300 exemption (the capital gain is the only item that never entered DNI/accounting income, so it stays taxed at the trust level).

> **Exam nuance:** This shortcut works cleanly because the FULL accounting income ($45,000) was distributed and equals DNI exactly. If distributions were less than DNI, the tax-exempt portion must be netted proportionately against what was actually distributed, not subtracted in full.

## Quick Reference

### DNI's Two Jobs
1. **Ceiling on the trust's distribution deduction** — trust can't deduct more than DNI
2. **Ceiling on the beneficiary's income inclusion** — beneficiary never taxed on more than their DNI share, even if actual cash received is larger (excess = tax-free return of corpus)

### What's IN vs. OUT of DNI
| Included in DNI | Excluded from DNI |
|---|---|
| Taxable interest, dividends, rents (net of allocable expenses) | Capital gains allocated to corpus (default rule) |
| Tax-exempt interest (added back, net of allocable expenses) | Trust's personal exemption (never subtracted in DNI calc) |

### Character Pass-Through on Schedule K-1
- Taxable interest retains its character → beneficiary reports as taxable interest
- Tax-exempt interest retains its character → beneficiary reports as tax-exempt (not taxed)
- Character is NOT converted or "laundered" by passing through the trust

### Form 1041 Filing Triggers
| Trigger | Filing Required? |
|---|---|
| Any taxable income | Yes |
| Gross income ≥ $600 (regardless of taxable income) | Yes |
| Any beneficiary who is a nonresident alien | Yes |
| Due date (calendar-year trust) | 15th day of 4th month (April 15) |

## Exam Traps to Avoid

1. **"Beneficiary is taxed on the full cash distribution"** → WRONG. Capped at their share of DNI; excess is tax-free return of corpus
2. **"Capital gains always pass through to beneficiaries"** → WRONG. Default rule: gains allocated to corpus stay taxed at the trust level, excluded from DNI
3. **"Simple and complex trusts get the same exemption"** → WRONG. $300 simple vs. $100 complex vs. $600 estate
4. **"Tax-exempt interest becomes taxable once distributed through a trust"** → WRONG. Character passes through unchanged
5. **"Trusts and individuals hit the top tax bracket at similar income levels"** → WRONG. Trust/estate brackets are heavily compressed

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| DNI | Distributable Net Income |
| DD | Distribution Deduction |
| NIIT | Net Investment Income Tax |
| LTCG | Long-Term Capital Gain |
| IRC | Internal Revenue Code |

## Homework: Gleim SU 6.3 MCQ Focus Areas

1. Classify trusts as simple vs. complex from fact patterns
2. Compute DNI step by step from raw income/expense/gain items
3. Apply the DNI ceiling to cap beneficiary income inclusion
4. Identify Form 1041 filing triggers and due dates
