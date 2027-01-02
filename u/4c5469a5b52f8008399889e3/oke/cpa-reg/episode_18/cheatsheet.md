# Episode 18 Cheat Sheet: S Corporation Taxation — Eligibility and Basis

## S Corporation Eligibility — Know Cold

| Requirement | Rule |
|-------------|------|
| Entity type | Domestic corporation only |
| Shareholder limit | ≤100 (family attribution allows certain relatives to count as one) |
| Eligible shareholders | Individuals, estates, certain trusts, certain tax-exempt organizations |
| Ineligible shareholders | Partnerships, corporations, nonresident aliens |
| Stock classes | Only ONE class (voting differences OK; distribution/liquidation differences NOT OK) |
| Election form | Form 2553, unanimous shareholder consent, filed by 15th day of 3rd month of tax year |

> **Memory trick:** "DISC" — **D**omestic, **I**ndividuals/estates/trusts only, **S**ingle class of stock, **C**ount ≤100.

## Termination Events

| Event | Trigger |
|-------|---------|
| Voluntary revocation | Shareholders holding >50% of shares consent |
| Eligibility failure | Ineligible shareholder, >100 shareholders, second class of stock |
| Excessive passive income | >25% of gross receipts for 3 consecutive years, WITH prior C corp accumulated E&P |

> **Memory trick:** "Revoke, Break the rules, or 3 strikes on passive income (only if C corp E&P exists)."

## Stock & Debt Basis — Ordering Rules (Memorize This Sequence)

| Step | Action | Basis Affected |
|------|--------|-----------------|
| 1 | + Contributions and pass-through income (incl. tax-exempt income) | Stock basis |
| 2 | − Distributions (tax-free up to basis) | Stock basis |
| 3 | − Pass-through losses/deductions (floor = $0) | Stock basis, then Debt basis |
| 4 | Loss beyond combined basis | Suspended — carried forward indefinitely |
| 5 | Later-year income restoration | Debt basis FIRST, then Stock basis |

> **Memory trick:** "**IDL**" for the annual order — **I**ncome up, **D**istributions down, **L**osses down (stock then debt). For restoration, it's the mirror: debt heals before stock.

**Debt basis trap:** Only a **direct loan** from the shareholder to the corporation creates debt basis. A shareholder **guarantee** of a third-party/bank loan does NOT create debt basis.

## Worked Basis Calculation

| Step | Stock Basis | Debt Basis |
|------|-------------|------------|
| Beginning (cash contribution $20,000 / direct loan $15,000) | $20,000 | $15,000 |
| + Ordinary income $10,000 | $30,000 | $15,000 |
| − Distribution $8,000 (tax-free) | $22,000 | $15,000 |
| Combined basis before loss | $37,000 total | |
| Pass-through loss $40,000 → absorb stock first | $0 (absorbed $22,000) | $15,000 |
| → absorb remaining $15,000 from debt | $0 | $0 (absorbed $15,000) |
| **Deductible loss** | **$37,000** | |
| **Suspended loss (IRC §1366(d))** | **$3,000**, carried forward indefinitely | |

## Exam Traps to Avoid

1. **"Applying the loss before the distribution"** → WRONG. Order is income → distribution → loss, always.
2. **"A loan guarantee creates debt basis"** → WRONG. Only a direct shareholder loan does.
3. **"Stock basis restores before debt basis in a profitable year"** → WRONG. Debt basis restores FIRST.
4. **"Suspended losses are gone forever"** → WRONG. Carried forward indefinitely under Section 1366(d).
5. **"A revocable trust is an ineligible S corp shareholder"** → WRONG. Certain trusts, including many revocable trusts, are eligible.
6. **"Tax-exempt income doesn't affect stock basis"** → WRONG. It still increases basis even though it's not taxed.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| IRC | Internal Revenue Code |
| E&P | Earnings and Profits |
| K-1 | Schedule K-1 (pass-through reporting form) |

## Homework: Gleim SU 5.2 MCQ Focus Areas

1. S election eligibility requirements and termination events
2. Stock and debt basis calculations using the correct ordering sequence
3. Section 1366(d) basis limitation and suspended loss carryforward
