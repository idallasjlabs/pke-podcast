# Episode 5 Show Notes: Cash, Receivables, and the CECL Model

## Episode Summary

In this episode, Professor Matilda Reyes opens Series 2 (Assets & Investments) by covering cash and cash equivalents, restricted cash, and the current expected credit losses (CECL) model under Accounting Standards Codification (ASC) 326. We walk through a full numeric aging-of-receivables example to build the allowance for credit losses, and cover factoring of receivables with and without recourse under ASC 860.

**Gleim Study Unit:** 2.1 — Cash and Receivables
**Exam Section:** Financial Accounting and Reporting (FAR)

## Key Takeaways

1. **Cash and cash equivalents** include only short-term, highly liquid investments with original maturities of three months or less
2. **Restricted cash** (e.g., compensating balances) must be classified separately from unrestricted cash, as current or noncurrent based on when the restriction lapses
3. **CECL (Current Expected Credit Losses)** under ASC 326 requires lifetime expected credit losses to be estimated at initial recognition — a forward-looking model replacing the old incurred-loss model
4. **The aging method** builds the allowance for credit losses bucket by bucket — always net the computed required balance against any existing allowance balance to get bad debt expense
5. **Factoring without recourse = sale**; factoring with recourse requires the ASC 860 surrender-of-control test, and may still qualify as a sale with a recourse liability added to the loss

## Key Concepts Explained

### Cash and Cash Equivalents
Cash on hand, demand deposits, and short-term, highly liquid investments with original maturities of three months or less from the date of purchase. Restricted cash (e.g., a compensating balance required by a loan agreement) is excluded and shown as a separate line item, classified current or noncurrent based on the restriction's expected release date.

### CECL vs. the Incurred-Loss Model
| | Incurred-Loss Model (Old) | CECL Model (ASC 326, Current) |
|---|---|---|
| **Trigger for recognition** | Loss must be "probable and estimable" | Estimate made at initial recognition |
| **Time horizon** | Losses already incurred or imminent | Lifetime expected credit losses |
| **Orientation** | Reactive | Forward-looking / forecast-based |
| **Inputs** | Historical loss experience | Historical experience + current conditions + reasonable and supportable forecasts |

### Aging-of-Receivables Method — Worked Example
| Aging Bucket | Accounts Receivable | Loss Rate | Estimated Uncollectible |
|---|---|---|---|
| Current | $500,000 | 1% | $5,000 |
| 1-30 days past due | $120,000 | 5% | $6,000 |
| 31-60 days past due | $60,000 | 15% | $9,000 |
| 61-90 days past due | $30,000 | 40% | $12,000 |
| Over 90 days past due | $15,000 | 80% | $12,000 |
| **Total** | **$725,000** | — | **$44,000** |

Net Realizable Value of Receivables = $725,000 − $44,000 = **$681,000**

**Journal entry mechanics:** The $44,000 is the *required ending balance* in the Allowance for Credit Losses, not automatically the bad debt expense. Subtract any existing allowance credit balance to find the adjusting entry. Write-offs debit the Allowance and credit Accounts Receivable — no income statement impact at write-off, since the expense was already recognized when the allowance was established.

### Factoring: With vs. Without Recourse
| | Without Recourse | With Recourse |
|---|---|---|
| **Who bears collection risk?** | Factor | Transferor (at least partially) |
| **Accounting treatment** | True sale — derecognize receivable | Analyze under ASC 860 surrender-of-control test |
| **If control is surrendered** | N/A (always a sale) | Still a sale — record a recourse liability at fair value, added to the loss |
| **If control is NOT surrendered** | N/A | Secured borrowing — receivable stays on books; cash received is a liability |

## Exam Tips

- **Aging method traps:** Always check for an existing allowance balance before computing bad debt expense — the aging schedule gives you the *ending balance*, not the expense directly
- **Write-offs never hit the income statement** — the expense was already recognized earlier
- **Recourse does not automatically disqualify sale treatment** — apply the three-part ASC 860 surrender-of-control test (legal isolation, right to pledge/exchange, no effective continuing control)
- **CECL is lifetime and forward-looking** — don't describe it using old "probable and estimable" incurred-loss language

## MCQ Practice Themes (Gleim SU 2.1)

1. Aging-of-receivables computation and the resulting adjusting entry
2. CECL concepts — lifetime expected losses vs. incurred losses
3. Factoring with vs. without recourse — sale vs. secured borrowing determination

## References

- [ASC 326: Financial Instruments — Credit Losses (CECL)](https://asc.fasb.org/326/)
- [ASC 860: Transfers and Servicing](https://asc.fasb.org/860/)
- [ASC 230: Statement of Cash Flows — Restricted Cash](https://asc.fasb.org/230/)
- [FASB Accounting Standards Update 2016-13 (CECL)](https://www.fasb.org/page/PageContent?pageId=/standards/accountingstandardsupdates.html)
- [AICPA CPA Exam Blueprints — FAR](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)

## Next Episode

**Episode 6:** Inventory: Cost Flow Assumptions and Valuation — FIFO, LIFO, weighted-average, and lower of cost or net realizable value/market rules (Gleim SU 2.2)
