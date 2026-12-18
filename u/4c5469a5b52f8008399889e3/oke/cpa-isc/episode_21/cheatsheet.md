# Episode 21 Cheat Sheet: Data Governance Frameworks and Data Quality

## The Three Data Governance Roles — Know Cold

| Role | Level | What They Do | Memory Cue |
|------|-------|---------------|------------|
| **Data Owner** | Accountable (business-side) | Classification, access, and quality-standard decisions for a data domain | **Owner = Accountable** |
| **Data Steward** | Responsible (quality execution) | Defines/monitors day-to-day data quality rules and business definitions | **Steward = Standards** |
| **Data Custodian** | Responsible (technical execution) | Safe storage, transport, technical protection (e.g., DBAs, infrastructure teams) | **Custodian = Custody (technical)** |

> **Memory trick — the real estate model:** Owner (accountable for the property) → Steward (property manager, day-to-day rules) → Custodian (security guard/maintenance engineer, physical protection).
> **Verb triad:** Owner is **accountable**, Steward **defines**, Custodian **protects**.

## The Four Data Quality Dimensions

| Dimension | One-Line Test | Example Failure |
|-----------|---------------|------------------|
| **Accuracy** | Is it correct? | Invoice says $10,000; actual billed amount was $9,500 |
| **Completeness** | Is anything missing? | 500 shipments, only 480 matching revenue entries |
| **Consistency** | Does it agree everywhere? | CRM shows $50,000 owed; GL subledger shows $48,000 |
| **Timeliness** | Is it available when needed? | Month-end close data arrives 3 days late |

> **Mnemonic — ACCT:** **A**ccuracy, **C**ompleteness, **C**onsistency, **T**imeliness. (Note the double-C — don't confuse the two.)

## Quick Reference

### Role Accountability Decision Tree
| Question Says... | Answer Is... |
|-------------------|--------------|
| "accountable for the domain" / "approves access" / "ultimately responsible" | **Data Owner** |
| "defines validation rules" / "sets the business definition" | **Data Steward** |
| "configures database permissions" / "encrypts data at rest" / "manages backups" | **Data Custodian** |

### Data Quality Dimension vs. Audit Assertion Link
| Data Quality Dimension | Related Assertion |
|-------------------------|--------------------|
| Accuracy | Valuation / Accuracy |
| Completeness | Completeness |
| Consistency | (Supports Accuracy & Existence via cross-system agreement) |
| Timeliness | (Supports Cutoff) |

### Data Lineage
- **Definition:** Traceability of data from origin → every transformation → final reported use
- **Why it matters:** Supports audit trails; lets auditor verify where a number came from and how it changed
- **Connects to:** Substantiating financial statement assertions AND testing IT General Controls (ITGC) change management controls
- **If lineage breaks:** Auditor is "testing controls over a black box" — cannot confirm system changes didn't corrupt data flow

### Retention vs. Disposal
| Requirement | Governs | Driven By |
|--------------|---------|-----------|
| **Retention** | How LONG data is kept | Regulatory, tax, legal requirements (e.g., IRS rules) |
| **Disposal** | How data is DESTROYED | Security/privacy requirements — must be secure and irreversible |

**Approved disposal methods:** cryptographic erasure (destroy the encryption keys), physical destruction of media (e.g., shredding drives)
**NOT approved:** simple deletion / emptying a trash folder (often recoverable)

## Exam Traps to Avoid

1. **"The Custodian is accountable for data quality"** → WRONG. Custodian executes technical protection; the Owner is accountable
2. **"Delete = secure disposal"** → WRONG. Simple deletion often leaves data recoverable; secure disposal must be irreversible
3. **"Consistency failure" when data is simply MISSING from one system** → WRONG. That's a completeness failure, not consistency
4. **"Retention policy lets the company choose any timeframe"** → WRONG. Retention periods are driven by regulatory/tax/legal requirements, not company preference
5. **"Data lineage is just IT documentation, not an audit concern"** → WRONG. Lineage directly supports audit trails and ITGC testing

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| CPA | Certified Public Accountant |
| ISC | Information Systems and Controls (CPA Evolution Discipline section) |
| ITGC | IT General Control |
| GDPR | General Data Protection Regulation |
| CCPA | California Consumer Privacy Act |
| NIST | National Institute of Standards and Technology |
| DAMA | Data Management Association |
| DMBOK | Data Management Body of Knowledge |
| IRS | Internal Revenue Service |
| MCQ | Multiple Choice Question |

## Homework: Gleim SU 6.1 MCQ Focus Areas

1. Data governance role accountability — Owner vs. Steward vs. Custodian
2. Data quality dimension identification — accuracy, completeness, consistency, timeliness
3. Data lineage's role in supporting audit trails and ITGC testing
4. Retention requirements (how long) vs. disposal requirements (how destroyed)
