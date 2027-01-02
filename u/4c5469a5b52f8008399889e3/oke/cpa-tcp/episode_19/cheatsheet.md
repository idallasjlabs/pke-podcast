# Episode 19 Cheat Sheet: Worthless Securities, Casualty Losses, and Related-Party Transactions

## Worthless Securities (Section 165(g))

| Rule | Detail |
|---|---|
| Deemed sale date | **Last day of the tax year** in which the security became completely worthless |
| Standard | Must be **completely** worthless — a steep decline alone does not qualify |
| Effect | Drives which tax year the loss belongs to AND whether it's short-term or long-term |

> **Memory trick:** "Worthless waits for New Year's Eve." No matter when the company actually died, the deemed sale is December 31 of that year.

**Section 1244 (distinct provision):** Losses on qualifying small business stock can be **ordinary** losses (not capital), up to $50,000 single / $100,000 MFJ per year. Do not confuse with Section 1202 QSBS gain exclusion (Episode 17).

## Casualty Loss Formula

**Deductible loss = Lesser of (FMV decline OR adjusted basis) − insurance reimbursement − [$100 floor + 10% of AGI floor, personal-use only]**

### Worked Example
| Step | Amount |
|---|---|
| FMV before | $80,000 |
| FMV after | $30,000 |
| Decline in FMV | $50,000 |
| Adjusted basis | $60,000 |
| Lesser of decline/basis | $50,000 |
| − Insurance reimbursement | −$15,000 → $35,000 |
| − $100 floor | −$100 → $34,900 |
| − 10% of AGI ($100,000 AGI) | −$10,000 → **$24,900 deductible** |

### Personal-Use vs. Business Casualty Losses
| | Personal-Use | Business/Income-Producing |
|---|---|---|
| Disaster declaration required (post-TCJA)? | ✅ Yes | ❌ No |
| $100 floor? | ✅ Yes | ❌ No |
| 10%-of-AGI floor? | ✅ Yes | ❌ No |

> **Memory trick:** "Personal needs permission (disaster declaration) and pays two tolls ($100 + 10% AGI). Business pays neither."

## Section 267 Related-Party Loss Disallowance

| Rule | Detail |
|---|---|
| Core rule | Loss on sale/exchange between related parties = **fully disallowed** to seller |
| Related parties (Sec. 267(b)) | Family (siblings, spouse, ancestors, descendants); individual + >50%-owned corporation; commonly controlled entities |
| Attribution (Sec. 267(c)) | Family members' ownership **counts toward** the taxpayer's own percentage |
| Buyer's offset (Sec. 267(d)) | Buyer may use seller's disallowed loss to **offset gain only** — cannot create/increase a loss |

### Worked Example
| Step | Amount |
|---|---|
| Seller's basis in land | $100,000 |
| Sale price to related corp (60% owned) | $75,000 |
| Seller's loss (fully disallowed) | $25,000 |
| Corp's basis (what it paid) | $75,000 |
| Corp resells (3 yrs later) for | $110,000 |
| Corp's gain before offset | $35,000 |
| − Disallowed loss offset | −$25,000 |
| **Corp's recognized gain** | **$10,000** |

> **Memory trick:** "Disallowed doesn't mean destroyed." The loss survives, riding along with the property, ready to offset the buyer's future gain — but it can never flip into a loss for the buyer.

## Exam Traps to Avoid

1. **"Worthless security loss year = date company failed"** → WRONG. It's the last day of the tax year.
2. **"All personal casualty losses are deductible"** → WRONG, post-TCJA. Requires a federally declared disaster.
3. **"Related-party loss disallowance only counts direct ownership"** → WRONG. Family attribution rules apply (Sec. 267(c)).
4. **"Buyer can create a loss using seller's disallowed loss"** → WRONG. Offset caps at $0 — no loss creation.
5. **"Gifting loss property preserves the loss for the recipient"** → WRONG. Recipient's basis for loss purposes = FMV at date of gift (often erasing the loss).

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| FMV | Fair Market Value |
| AGI | Adjusted Gross Income |
| TCJA | Tax Cuts and Jobs Act |
| IRC | Internal Revenue Code |
| TCP | Tax Compliance and Planning |

## Homework: Gleim SU 5.3 MCQ Focus Areas

1. Worthless securities deemed-sale timing and holding period effects
2. Casualty loss computation — floors and the disaster-declaration requirement
3. Section 267 related-party disallowance and the buyer's gain-offset mechanics
