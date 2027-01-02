# Episode 15 Show Notes: Derivatives and Hedge Accounting Under ASC 815

## Episode Summary

In this episode, Professor Matilda Reyes builds on the introductory derivatives and hedging overview from Episode 11 (Gleim Study Unit 3.3) to tackle the actual accounting mechanics under Accounting Standards Codification (ASC) Topic 815, Derivatives and Hedging. We cover the three-part definition of a derivative, the critical distinction between fair value hedges and cash flow hedges, a fully worked numeric example using a one-million-dollar interest rate swap under both hedge types, hedge effectiveness documentation and testing (including the Accounting Standards Update, ASU, 2017-12 simplifications), and a complete CPA (Certified Public Accountant) exam-style MCQ (Multiple Choice Question) walkthrough.

**Gleim Study Unit:** 4.3 — Derivatives and Hedge Accounting
**Exam Section:** Business Analysis and Reporting (BAR)
**Coverage Type:** Reinforcement (builds on Episode 11 / Gleim SU 3.3)
**Series:** BAR Advanced Technical Accounting (Episode 3 of 4)

## Key Takeaways

1. **A derivative under ASC 815 must meet three criteria:** an underlying + notional amount/payment provision, no or minimal initial net investment, and a net settlement provision
2. **Fair value hedges remeasure BOTH sides to earnings:** the derivative and the hedged item (recognized asset/liability or firm commitment) are both marked to fair value each period, with gains/losses hitting earnings currently — ideally offsetting
3. **Cash flow hedges route the effective portion through OCI:** Other Comprehensive Income (OCI) captures the effective portion of the derivative's gain/loss, held in Accumulated Other Comprehensive Income (AOCI) until the forecasted transaction affects earnings; the ineffective portion hits earnings immediately
4. **Fixed-rate debt → fair value hedge; variable-rate debt → cash flow hedge** — this is the single most commonly tested classification pattern on BAR
5. **Hedge accounting requires contemporaneous documentation at inception** — no documentation at the start means no hedge accounting, regardless of how effective the hedge turns out to be
6. **ASU 2017-12 loosened effectiveness testing requirements** — more qualitative assessment is allowed, and separate measurement of ineffectiveness was eliminated for most cash flow and net investment hedges

## Key Concepts Explained

### The ASC 815 Derivative Definition
A contract is a derivative if it has:
- One or more **underlyings** and one or more **notional amounts** or payment provisions
- **No initial net investment**, or one smaller than required for other contract types with a similar market response
- A **net settlement** provision (or an asset readily convertible to cash, or a market mechanism enabling net settlement)

### Fair Value Hedge vs. Cash Flow Hedge
| | Fair Value Hedge | Cash Flow Hedge |
|---|---|---|
| **What's being hedged** | Fair value exposure of a recognized asset/liability or unrecognized firm commitment | Cash flow variability of a forecasted transaction |
| **Classic example** | Swap hedging fixed-rate debt | Swap hedging variable-rate debt's interest payments |
| **Derivative treatment** | Marked to fair value; gain/loss to earnings | Marked to fair value; effective portion to OCI |
| **Hedged item treatment** | ALSO marked to fair value (for hedged risk); gain/loss to earnings | NOT remeasured directly |
| **Where the gain/loss lands** | Earnings, immediately, both sides | OCI/AOCI first (effective portion), then earnings when the hedged transaction occurs |
| **Ineffective portion** | N/A — both sides already in earnings | Earnings, immediately |

### Worked Numeric Example: $1,000,000 Notional Interest Rate Swap

**Fair value hedge (hedging fixed-rate debt):**
Company issues $1,000,000 of 5% fixed-rate notes payable at par and enters a receive-fixed/pay-variable swap as a fair value hedge. Rates rise; swap fair value falls to a $15,000 liability, and the notes' fair value falls to $985,000 (a $15,000 decrease).
- Dr. Loss on Swap $15,000 / Cr. Swap Liability $15,000
- Dr. Notes Payable (fair value hedge adjustment) $15,000 / Cr. Gain on Hedged Item $15,000
- **Net earnings impact: $0** (fully offsetting — the loss on the swap and the gain on the debt cancel out)

**Cash flow hedge (hedging variable-rate debt):**
Company has $1,000,000 of variable-rate notes payable and enters a pay-fixed/receive-variable swap as a cash flow hedge. Rates rise; swap fair value increases to a $15,000 asset (fully effective).
- Dr. Swap Asset $15,000 / Cr. OCI $15,000 (nothing hits earnings yet)
- Next quarter, $5,000 of the hedged interest payment is recognized: Dr. AOCI $5,000 / Cr. Interest Expense $5,000
- **AOCI roll-forward:** $15,000 beginning balance − $5,000 reclassified = $10,000 ending balance, awaiting future reclassification

### Hedge Effectiveness Documentation and Testing
- **At inception (contemporaneous):** risk management objective and strategy, identification of the hedging instrument, identification of the hedged item/transaction, and the method for assessing effectiveness
- **Ongoing testing:** qualitative (critical terms match) or quantitative (regression analysis, dollar-offset method)
- **Threshold:** must be "highly effective" at inception AND on an ongoing basis
- **ASU 2017-12:** expanded qualifying hedge strategies, allowed more qualitative-only assessment, and eliminated separate measurement/reporting of ineffectiveness for most cash flow and net investment hedges

## Exam Tips

- **"Recognized asset/liability or firm commitment" = fair value hedge; "forecasted transaction" = cash flow hedge** — the fact pattern's wording is the tell
- **Fixed-rate debt hedge = fair value hedge (both sides to earnings). Variable-rate debt hedge = cash flow hedge (OCI first)** — memorize this pairing
- Wrong answers often swap the treatment — routing a cash flow hedge's effective portion to earnings, or a fair value hedge's gain/loss to OCI. Always re-check which exposure is being hedged before picking an answer
- ASU 2017-12 loosened effectiveness testing — it did not eliminate the requirement to document at inception

## MCQ Practice Themes (Gleim SU 4.3)

1. Does a given contract meet all three ASC 815 derivative criteria?
2. Fair value hedge vs. cash flow hedge classification — where does the gain/loss land?
3. Hedge effectiveness documentation and testing, including ASU 2017-12 simplifications

## References

- [FASB Accounting Standards Codification Topic 815, Derivatives and Hedging](https://asc.fasb.org/815/tableOfContent)
- [FASB ASU 2017-12, Targeted Improvements to Accounting for Hedging Activities](https://www.fasb.org/page/document?pdf=ASU%202017-12.pdf&title=ASU%202017-12%E2%80%94Derivatives%20and%20Hedging%20(Topic%20815))
- [FASB Accounting Standards Codification Topic 820, Fair Value Measurement](https://asc.fasb.org/820/tableOfContent)
- [AICPA CPA Exam Blueprints — BAR](https://www.aicpa-cima.com/resources/download/cpa-exam-blueprints-bar)
- [SEC Staff Guidance on Derivative and Hedging Disclosures](https://www.sec.gov/divisions/corpfin/guidance/cfguidance.htm)

## Next Episode

**Episode 16:** Business Combinations: Advanced Topics and Pushdown Accounting — measurement period adjustments, contingent consideration, pushdown accounting elections, and step acquisitions (Gleim SU 4.4, final episode of the Advanced Technical Accounting series)
