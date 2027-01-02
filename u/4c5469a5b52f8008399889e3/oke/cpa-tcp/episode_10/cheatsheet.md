# Episode 10 Cheat Sheet: S Corporation Compliance — Schedule K-1 and Built-In Gains Tax

## Schedule K-1 — Ordinary Income vs. Separately Stated Items

| Category | Examples | Why Separately Stated |
|----------|----------|------------------------|
| Ordinary business income | "Bottom line" trade/business income | N/A — flows through as single number |
| Separately stated | Capital gains/losses, Section 179 deduction, charitable contributions, interest/dividend income, tax-exempt income | Each has different treatment at the shareholder's individual level (rates, limitations, itemized deduction rules) |

> **Memory trick:** "If it's taxed differently on YOUR 1040, it's separately stated."

## Pro Rata Allocation

| Rule | Detail |
|------|--------|
| Method | Per-share, per-day |
| Based on | Stock ownership % AND number of days held during the year |
| Self-employment tax on pass-through income? | **NO** for S corp shareholders (contrast with partnership guaranteed payments — Episode 11) |

## Built-In Gains (BIG) Tax — IRC Section 1374

| Element | Rule |
|---------|------|
| Applies to | C corporations that converted to S status |
| Trigger | Sale/recognition of gain that was built-in AT the conversion date |
| Recognition period | 5 years from first day of first S corp year |
| Rate | Highest corporate rate (21%) |
| Limitation 1 | Cannot exceed NUBIG (net unrealized built-in gain) at conversion, cumulative over recognition period |
| Limitation 2 | Cannot exceed current-year taxable income (as if still a C corp); excess carries forward |
| Post-conversion appreciation | NOT subject to BIG tax — pure pass-through gain only |

### Worked Example Reference (Meridian Tech Corp)
- NUBIG at conversion: $500,000
- Property A: FMV $300,000 − basis $100,000 = $200,000 built-in gain
- Taxable income (Year 2, as if C corp): $600,000 (no limitation binds)
- BIG tax = $200,000 × 21% = **$42,000**

## Excess Net Passive Income Tax — IRC Section 1375

| Element | Rule |
|---------|------|
| Trigger 1 | Accumulated earnings & profits (E&P) carried over from C corp years |
| Trigger 2 | Passive investment income > 25% of gross receipts |
| Both required? | YES — either alone does not create tax exposure |
| Passive investment income includes | Rents, royalties, dividends, interest, annuities |
| Rate | Highest corporate rate (21%), applied to lesser of excess net passive income or taxable income |
| **S election termination trigger** | 3 CONSECUTIVE years of both conditions → automatic termination, effective 1st day of following year |

> **Memory trick:** "E&P + Excess Passive, three years running = election's done."

## Entity Filing Requirements Comparison (Series 3 Reference Table)

| Entity Type | Return Form | Due Date (Calendar Year) | Tax at Entity Level? | Self-Employment Tax on Owner's Share? |
|-------------|------------|---------------------------|------------------------|------------------------------------------|
| C Corporation | Form 1120 | April 15 | Yes, always | N/A (not pass-through) |
| S Corporation | Form 1120-S | March 15 | Only BIG tax / excess passive income tax (former C corps) | No |
| Partnership | Form 1065 | March 15 | No | Yes, for general partners / guaranteed payments (Episode 11) |

## Exam Traps to Avoid

1. **"BIG tax applies to all post-conversion appreciation"** → WRONG. Only gain built in AT conversion
2. **"BIG tax has no limitations, just apply 21% to the full gain"** → WRONG. Check both NUBIG ceiling and taxable-income limitation
3. **"Excess passive income tax applies to any S corp with passive income"** → WRONG. Requires accumulated C corp E&P too
4. **"S election termination for passive income needs IRS action"** → WRONG. It's automatic after 3 consecutive years
5. **"S corp shareholders pay self-employment tax on their K-1 income"** → WRONG. They do not

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| BIG | Built-In Gains (tax) |
| NUBIG | Net Unrealized Built-In Gain |
| E&P | Earnings and Profits |
| IRC | Internal Revenue Code |

## Homework: Gleim SU 3.2 MCQ Focus Areas

1. Identify separately stated items on Schedule K-1 and explain why they retain character
2. Compute the built-in gains tax applying both the NUBIG and taxable-income limitations
3. Recognize the excess net passive income tax fact pattern and the 3-year S election termination trigger
4. Form 1120-S filing deadlines and shareholder reporting obligations
