# Episode 10 Show Notes: Application Controls — Input, Processing, and Output Controls

## Episode Summary

In this episode, Professor Matilda Reyes moves the discussion from Episode 9's IT general controls (ITGCs) down into application controls — the controls embedded inside a specific business application or transaction cycle. We cover the three named input controls (edit checks, validity checks, completeness checks), the two named processing controls (run-to-run totals, reasonableness checks), the two named output controls (distribution controls, reconciliation of output to input), and why automated application controls reduce manual data entry error risk — while remaining dependent on the ITGC foundation covered last episode.

**Gleim Study Unit:** 3.2 — Application Controls
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **Application controls are embedded in a specific application or transaction cycle** — unlike IT general controls (ITGCs), which are pervasive across the entire IT environment (Episode 9)
2. **Three input controls:** edit checks (format), validity checks (existence in an approved master file), completeness checks (nothing missing, field- and batch-level)
3. **Two processing controls:** run-to-run totals (control totals carried forward and compared across processing stages) and reasonableness checks (results compared to an independent expectation)
4. **Two output controls:** distribution controls (restricting who receives output) and reconciliation of output to input (closing the loop back to the original input control totals)
5. **Automated application controls reduce manual data entry error risk** through consistency, repeatable logic, and point-of-entry validation — but only as reliably as the ITGCs (especially change management) that protect them

## Key Concepts Explained

### Application Control vs. IT General Control (ITGC)
An ITGC is pervasive — it applies across the entire IT environment (access, change management, program development, computer operations). An application control is embedded within one specific business application or transaction cycle, such as accounts payable or payroll. Application controls depend on the ITGC environment being sound; a weak change management control (Episode 9) can silently disable a well-designed application control.

### Input vs. Processing vs. Output Controls

| Stage | Control | Definition | Example |
|-------|---------|------------|---------|
| Input | Edit check | Verifies data conforms to required format | Numeric-only field rejects letters; date field rejects "February 30" |
| Input | Validity check | Verifies a code/value exists in an approved master file | Vendor number checked against the vendor master file |
| Input | Completeness check | Confirms all required fields/records are present | Blank invoice date rejected; sequence check flags missing invoice number 1047 |
| Processing | Run-to-run total | Control total carried forward and compared between processing stages | 500 records / $2.1M gross pay total reconciled before and after the withholding run |
| Processing | Reasonableness check | Result compared to an independent expectation or prior baseline | This month's payroll compared to prior month's payroll |
| Output | Distribution control | Restricts report/output access to authorized recipients | Payroll register limited to HR and payroll staff only |
| Output | Reconciliation of output to input | Output totals compared back to original input control totals | Output payroll register total reconciles to the original $2.1M input control total |

### Automated Controls and Error Reduction
Automated application controls reduce manual data entry error risk because they apply consistently to every transaction, execute identical logic every time (no human fatigue or inconsistency), and enforce validation at the point of entry rather than relying on downstream detection. The caveat: an automated control's reliability depends entirely on the ITGC environment supporting it — particularly change management. If a program change silently disables or alters a control, the application control can no longer be trusted, even though its design looks sound on paper.

## Exam Tips

- Classify the control by stage (input, processing, or output) **before** trying to match it to a definition — this narrows your options fast
- "Exists in the master file" or "approved list" = validity check. "Correct format" = edit check. Don't confuse the two
- "Compared across processing stages" = run-to-run total. "Compared to an independent/prior benchmark" = reasonableness check
- Remember the ITGC dependency: an application control is only as strong as the change management, access, and computer operations controls behind it (callback to Episode 9)
- AU-C 315 and AU-C 330 are the standards behind why auditors test application controls as part of risk assessment and response

## MCQ Practice Themes (Gleim SU 3.2)

1. Classifying a described control as input, processing, or output
2. Edit check vs. validity check vs. completeness check — precise definitional distinctions
3. Automated vs. manual control reliability, and the dependency on ITGCs

## References

- [AU-C Section 315: Understanding the Entity and Its Environment and Assessing the Risks of Material Misstatement](https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html)
- [AU-C Section 330: Performing Audit Procedures in Response to Assessed Risks](https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html)
- [ISACA COBIT 2019 Framework](https://www.isaca.org/resources/cobit)
- [AICPA CPA Exam Blueprints — ISC Section](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)
- [PCAOB Standards](https://pcaobus.org/oversight/standards/auditing-standards)

## Next Episode

**Episode 11:** Segregation of Duties in IT Environments — toxic combinations of IT roles, compensating controls, and role-based access control (Gleim SU 3.3)
