# Episode 10 Cheat Sheet: Application Controls — Input, Processing, and Output Controls

## The Six Named Controls — Know Cold

| Stage | Control | Definition | Example |
|-------|---------|------------|---------|
| **Input** | Edit check | Tests data **format** correctness | Numeric-only field rejects letters; rejects "Feb 30" as invalid date |
| **Input** | Validity check | Tests **existence** in an approved master file | Vendor number must exist in the vendor master file; GL code must exist in the chart of accounts |
| **Input** | Completeness check | Confirms **nothing missing** — field-level and batch-level (sequence checks) | Blank required field rejected; missing invoice #1047 flagged by sequence check |
| **Processing** | Run-to-run total | Control total carried forward and compared **across processing stages** | 500 records / $2.1M total reconciled before and after the withholding calculation run |
| **Processing** | Reasonableness check | Result compared to an **independent expectation or baseline** | This month's payroll vs. prior month's payroll |
| **Output** | Distribution control | Restricts **who receives** output | Payroll register limited to HR/payroll staff |
| **Output** | Reconciliation of output to input | Output totals compared back to **original input totals** | Output payroll register reconciles to the original $2.1M input control total |

> **Memory trick:** Input = "Does it look right, does it exist, is it all there?" (Format → Existence → Completeness)
> Processing = "Did it change correctly across the run, does it make sense vs. an outside number?" (Run-to-run → Reasonableness)
> Output = "Who gets it, does it match where it started?" (Distribution → Reconciliation)

## Application Controls vs. IT General Controls (ITGCs)

| | Application Controls | IT General Controls (ITGCs) |
|---|---|---|
| **Scope** | Embedded in one specific application/transaction cycle | Pervasive across the entire IT environment |
| **Examples** | Edit checks, validity checks, run-to-run totals | Access, change management, program development, computer operations (Episode 9) |
| **Dependency** | Only reliable if the ITGC foundation is sound | Foundation that application controls depend on |

## Edit Check vs. Validity Check vs. Completeness Check

| Question It Answers | Control |
|---------------------|---------|
| "Is this shaped/formatted correctly?" | Edit check |
| "Does this exist on our approved list?" | Validity check |
| "Is anything missing?" | Completeness check |

## Run-to-Run Total vs. Reasonableness Check

| Question It Answers | Control |
|---------------------|---------|
| "Did the totals stay consistent between processing stages?" | Run-to-run total |
| "Does this final number make sense vs. an outside/prior benchmark?" | Reasonableness check |

## Related Processing Concepts

| Term | Definition |
|------|------------|
| Batch total | Sum of a meaningful field (e.g., dollar amount) across a batch |
| Hash total | Sum of a field with no inherent meaning (e.g., invoice numbers), used only as a control check |
| Limit/range check | Flags a value outside a reasonable range (e.g., 400 hours in a week) |
| Check digit verification | Extra digit calculated from a code's other digits, used to catch transposition errors |

## Why Automated Controls Reduce Manual Entry Error Risk

1. **Consistency** — applies to every transaction, every time, no fatigue
2. **Repeatable logic** — identical rule execution, no variation
3. **Point-of-entry validation** — catches errors immediately, not downstream

**But:** an automated application control is only as reliable as the ITGCs (especially change management) supporting it. A weak change management process could silently disable an edit check without detection.

## Exam Traps to Avoid

1. **"Checks against something" → automatically "edit check"** → WRONG. If it checks existence on a master file/approved list, it's a **validity check**
2. **"Compares numbers" → automatically "reasonableness check"** → WRONG. If it's comparing totals across processing stages of the same run, it's a **run-to-run total**
3. **Application controls are pervasive like ITGCs** → WRONG. Application controls are specific to one application/transaction cycle
4. **A well-designed application control is always reliable** → WRONG. Not if the supporting ITGCs (change management) are weak
5. **Distribution control = input control** → WRONG. Distribution control is an **output** control
6. **Reconciliation of output to input only checks the output looks fine** → WRONG. It specifically ties output totals back to the original input control totals

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ITGC | IT General Control |
| GL | General Ledger |
| COBIT | Control Objectives for Information and Related Technologies |
| AU-C | Clarified Statements on Auditing Standards |
| AICPA | American Institute of Certified Public Accountants |
| PCAOB | Public Company Accounting Oversight Board |
| ISACA | Information Systems Audit and Control Association |

## Homework: Gleim SU 3.2 MCQ Focus Areas

1. Classify a described control as input, processing, or output before matching it to a definition
2. Distinguish edit check vs. validity check vs. completeness check
3. Distinguish run-to-run total vs. reasonableness check
4. Explain why automated controls reduce manual entry error risk, and their dependency on ITGCs from Episode 9
