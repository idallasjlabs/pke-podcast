# Episode 10: Application Controls — Input, Processing, and Output Controls

[HOST]: Welcome back to CPA ISC Prep, the podcast that walks you through the Information Systems and Controls Discipline section of the CPA exam, one Gleim study unit at a time. I'm your host, and back with me today is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, now spending her days getting candidates exam-ready. Matilda, welcome back.

[EXPERT]: Great to be back! [laughs] Last episode was a big one — we covered all four categories of IT general controls. Today we get to do something more concrete. We're moving into application controls.

[HOST]: Right, so before we dive in — In Episode 9, we covered IT general controls, or ITGCs: access, change management, program development, and computer operations. Remind everyone why that mattered.

[EXPERT]: ITGCs are pervasive. That's the key word. They apply across the entire IT environment — every application, every system, every user. None of them are specific to one business process; they're the foundation everything else sits on. [pauses] Application controls, by contrast, live inside a specific business application or transaction cycle — think accounts payable, payroll, order entry. Here's the mental model: ITGCs are the walls and foundation of a building. Application controls are the safety features inside one specific room. The walls protect the whole house; the stove's automatic shutoff only protects you from one hazard, in one place.

[HOST]: Let's make that concrete with a scenario.

[EXPERT]: Picture an accounts payable clerk keying in a vendor invoice for $4,500. End of month, typing fast — she transposes two digits and enters $5,400 instead. [pauses] Is there anything in the system that catches that before a check goes out the door?

[HOST]: If there's some kind of check built into the software, sure. But if not?

[EXPERT]: If not, that $900 error sails right through, gets paid, and becomes a control failure in a walkthrough or an audit finding. That's the entire point of application controls — automated safety nets built into the software that catch errors before they become real financial statement problems. Today we'll break down exactly what those safety nets look like, at three stages of processing.

[HOST]: Three stages — let's name them.

[EXPERT]: Input, processing, and output. Every transaction that flows through an application goes through those three stages, and there are specific controls designed for each one. [pauses] Input controls catch problems when data first enters the system. Processing controls catch problems while the system is doing its calculations and manipulations. And output controls catch problems after processing is done, when reports and results come out the other end.

[HOST]: Okay, let's start with input controls. What's the first one?

[EXPERT]: The edit check. It's all about format — is this data shaped the way it's supposed to be? [pauses] A field that's supposed to be numeric-only, like a dollar amount, rejects letters. A date field rejects "February 30th," because February doesn't have thirty days. Edit checks are about structure and format, not whether the data is "real" in a business sense.

[HOST]: So an edit check doesn't know if the vendor actually exists — it just knows if the format is right.

[EXPERT]: Exactly, and that's the bridge to the second input control: the validity check. A validity check tests whether a value actually exists in an approved master file. Take a vendor number — an edit check confirms it's the right number of numeric digits, but a validity check looks it up against the approved vendor master file and asks, "does this vendor number actually exist as an authorized vendor?" Same logic for a general ledger account code — the validity check confirms that code exists in the chart of accounts before the system will post to it.

[HOST]: So format correctness is the edit check, and existence in an authorized list is the validity check. Those sound similar, but they're testing different things.

[EXPERT]: They are, and it's one of the most commonly confused pairs on the exam. [pauses] Edit check asks "is this shaped right?" Validity check asks "does this exist on our approved list?" You could have a perfectly formatted vendor number — right number of digits, all numeric — that still fails a validity check because it's not an actual vendor in the master file. Format correct, but invalid.

[HOST]: Okay, what's the third input control?

[EXPERT]: The completeness check — making sure nothing is missing. It confirms all required fields are populated before the system accepts the transaction, so a blank invoice date gets rejected. But completeness checks also operate at a batch level through sequence checks — if invoices are numbered sequentially and invoice number 1047 is missing from the batch, a sequence check flags the gap.

[HOST]: So it's not just "did you fill in every box," it's also "is anything missing from the whole batch."

[EXPERT]: Right. Completeness checks are often paired with two related concepts: limit checks, or range checks, which flag a value outside a reasonable range — like an hours-worked field showing 400 hours in a week. And check digit verification — a digit calculated from the other digits in a code, used to detect transposition errors. If the check digit doesn't recalculate correctly, the system rejects the entry.

[HOST]: Edit check — is the format correct? Validity check — does this exist in our approved master file? Completeness check — is anything missing, field-level or batch-level?

[EXPERT]: Perfect summary. Format, existence, completeness. Those are your three input controls, and the exam will test the differences between them directly.

[HOST]: Great, let's move to processing controls. What happens once the data's actually inside the system?

[EXPERT]: The data's passed the input controls, and the system starts calculating totals, updating balances, running through multiple processing steps. Processing controls make sure that work happens correctly and nothing gets lost, duplicated, or corrupted along the way. [pauses] The first one Gleim wants you to know is the run-to-run total.

[HOST]: Run-to-run — like, run of a program?

[EXPERT]: Right, a "run" is a processing cycle — a batch job, a stage of processing. A run-to-run total is a control total calculated at one stage and carried forward and compared at the next stage. Imagine a payroll batch enters processing with a control total of 500 employee records and $2.1 million in gross pay. After the first run — say, calculating tax withholding — the system checks: do we still have 500 records? Does the dollar figure still reconcile once you back out what should have changed? [pauses] If a record got dropped, duplicated, or corrupted between runs, the totals won't tie out, and that mismatch is your red flag.

[HOST]: So it's a checkpoint system — comparing the total at checkpoint A to checkpoint B, and if they don't match the way they should, something went wrong in between.

[EXPERT]: Exactly. Worth mentioning two related concepts: batch totals and hash totals. A batch total is a sum of a meaningful field — like total dollar amount — across a batch. A hash total is a sum of a field with no inherent meaning as a total, like adding up invoice numbers just to get a control number you can recompute later. Neither means anything on its own; they're just numbers you use to verify nothing changed. Run-to-run totals are how you carry batch and hash totals across multiple processing stages.

[HOST]: Got it. Now the second processing control?

[EXPERT]: Reasonableness checks, sometimes called reasonableness tests. Instead of comparing a total to itself at different stages, you're comparing the result to an independent expectation. [pauses] Classic example: comparing this period's calculated payroll to the prior period's. If last month's payroll was $2.1 million and this month comes out to $8.4 million with no major hiring event to explain it, that fails a reasonableness check — maybe a formula error, maybe a corrupted rate table.

[HOST]: So a reasonableness check isn't verifying internal consistency like a run-to-run total — it's asking, "does this number make sense given an independent source or a prior baseline?"

[EXPERT]: Exactly. Run-to-run totals ask: "did anything change between processing stages that shouldn't have?" Reasonableness checks ask: "does this final number make sense compared to an outside benchmark?" Different questions, same goal — catching processing errors before they cause damage.

[HOST]: Okay, input and processing controls are clear. Let's finish with output controls.

[EXPERT]: Processing's done, the system has produced output — reports, checks, statements. Output controls make sure that output reaches the right people and actually reflects what went in. [pauses] The first is distribution control — restricting who can receive or access a given report. Payroll reports shouldn't land on just anyone's desk. Distribution controls make sure sensitive output — payroll registers, vendor payment listings, customer statements — only reaches authorized recipients.

[HOST]: So this is an access restriction, applied to the output side rather than the input side.

[EXPERT]: Right. And the second output control ties the episode together: reconciliation of output to input. You take the output totals — the final numbers the system produced — and compare them back to the original input control totals from the start of the process. [pauses] If 500 payroll records went in with a control total of $2.1 million in gross pay, and the output payroll register shows 500 records and gross pay reconciling to $2.1 million once withholding is accounted for, that reconciliation closes the loop and confirms the entire process held together end-to-end.

[HOST]: So it's not just checking the output looks fine on its own — it's checking the output against where you started.

[EXPERT]: Exactly. Input controls protect the front door, processing controls protect the middle, and output reconciliation is the final handshake proving the front door and back door describe the same transaction.

[HOST]: [pauses] Okay, I want to make sure I have the full picture. Can we run through all three stages together?

[EXPERT]: Let's do it. Input controls: edit checks for format, validity checks for existence in an approved master file, and completeness checks for nothing missing — at the field level and the batch level. Processing controls: run-to-run totals comparing control totals across processing stages, and reasonableness checks comparing the processed result against an independent expectation. Output controls: distribution controls restricting who receives the output, and reconciliation of output to input closing the loop back to where the transaction started.

[HOST]: Perfect. Now — why do automated application controls actually matter? Why not just have a human review everything?

[EXPERT]: Great question, and very testable. Automated controls reduce manual data entry error risk for a few specific reasons. First, consistency — an automated control applies to every transaction, every time, with zero fatigue. A human reviewer gets tired at the end of a long day; a validity check doesn't. Second, they execute identical logic every time — no variation in how strictly the rule gets applied. Third — the big one — they enforce validation at the point of entry, so errors get caught immediately rather than relying on someone downstream noticing something looks off.

[HOST]: So it's proactive instead of reactive.

[EXPERT]: Exactly. Detective controls that rely on a human noticing something after the fact are valuable, but preventive, automated controls at the point of entry are far more effective at stopping the error before it does damage. [pauses] But — and this is exactly why we spent all of Episode 9 on IT general controls first — an automated application control is only as reliable as the ITGCs supporting it.

[HOST]: Say more about that.

[EXPERT]: Think back to change management from Episode 9. Suppose a program change to the accounts payable application accidentally — or maliciously — disables the validity check on vendor numbers. If change management is weak — no testing, no approval, no segregation between who writes the code and who moves it to production — that broken control could go live and nobody would know. The application control might be perfectly well-designed on paper, but if the ITGC environment around it is weak, you can't rely on it actually operating as intended.

[HOST]: So this is the dependency the curriculum's been building toward — ITGCs are the foundation, and if the foundation cracks, it doesn't matter how good the application control's design was.

[EXPERT]: Exactly. And it's why auditors, under AU-C Section 315 and AU-C Section 330, test both layers. AU-C 315 requires understanding relevant controls — including application controls — when assessing risk of material misstatement. AU-C 330 covers responding to those risks, including testing operating effectiveness of automated controls. If an auditor wants to rely on an application control, they typically also need assurance the supporting ITGCs are operating effectively.

[HOST]: Alright, let's put this into practice. I want to walk through a full CPA exam-style MCQ.

[EXPERT]: Let's do it.

[HOST]: Here we go. "A payroll application checks that an employee ID number entered by a clerk exists in the approved employee master file before allowing the transaction to proceed. This is an example of a: A) Edit check. B) Validity check. C) Limit check. D) Run-to-run total."

[EXPERT]: Let's eliminate one at a time. [pauses] Option A, edit check — that's about format, like making sure the field is numeric. This question isn't testing format, it's testing whether the ID actually exists on an approved list. Eliminate A. Option C, limit check — that's about whether a value falls within a reasonable numeric range, like hours worked between 0 and 80. Not what's happening here. Eliminate C. Option D, run-to-run total — that's a processing control comparing totals between processing stages, and this scenario is happening at data entry, before processing starts. Eliminate D. [pauses] That leaves B — validity check. The system confirms the employee ID exists in the approved master file. Textbook definition.

[HOST]: So the trap there was edit check, because it kind of sounds like it could be about format.

[EXPERT]: Exactly the trap. Test-takers see "checks the entry against something" and their brain jumps to "edit check" because edit checks are the most commonly mentioned input control. But the second you see the phrase "exists in the master file" or "approved list," that's your signal — validity check, every time.

[HOST]: Let's do one more. This time on processing controls.

[EXPERT]: Bring it on.

[HOST]: "A company's payroll system calculates a control total of 1,200 employee records and $3.4 million in gross pay before the tax withholding calculation step. After the withholding calculation runs, the system again totals 1,200 records, and confirms the resulting net pay reconciles to gross pay minus the calculated withholding. This procedure is best described as: A) A reasonableness check. B) A run-to-run total. C) A validity check. D) A distribution control."

[EXPERT]: Let's work through it. [pauses] Option C, validity check — that's an input control testing existence against a master file, and this scenario is entirely about processing. Eliminate C. Option D, distribution control — that's an output control about restricting who receives a report. Nothing about distribution here. Eliminate D. Option A, reasonableness check — the tempting wrong answer, since it involves comparing numbers. But a reasonableness check compares a result against an independent, outside expectation, like a prior period. This scenario is comparing control totals carried forward from one processing stage to another within the same run. Eliminate A. [pauses] That leaves B — run-to-run total. The 1,200 records and the dollar total are carried forward and compared between two stages of the same run, before and after the withholding calculation. That's the definition.

[HOST]: So the trap there was reasonableness check, because both controls involve comparing numbers — but the source of the comparison is what matters.

[EXPERT]: Exactly. Run-to-run total: comparing the same batch's totals across stages of processing. Reasonableness check: comparing a result to an independent, outside benchmark. If you remember that one distinction, you'll get both of these question types right every time.

[HOST]: [sighs] Okay, this is a lot to hold in your head at once. Let's bring it all together before we wrap up.

[EXPERT]: Absolutely. Three things to remember. First: application controls are embedded in a specific application or transaction cycle — unlike ITGCs, which are pervasive across the whole environment, as we covered in Episode 9. Second: know your three stages and six named controls — input gets you edit checks, validity checks, and completeness checks; processing gets you run-to-run totals and reasonableness checks; output gets you distribution controls and reconciliation of output to input. Third: automated application controls reduce manual entry error risk through consistency, repeatable logic, and point-of-entry validation — but they're only as strong as the IT general controls, especially change management, that protect them from being altered or disabled without detection.

[HOST]: That's a great summary. What's coming up next episode?

[EXPERT]: Episode 11 moves into segregation of duties in IT environments — Gleim Study Unit 3.3. We'll talk about toxic combinations of IT roles, compensating controls when you can't fully segregate duties, and how role-based access control ties back into everything we've covered in Episodes 9 and 10.

[HOST]: Looking forward to it. Matilda, before we go — homework for our listeners?

[EXPERT]: Open up Gleim and work through the Study Unit 3.2 MCQs. Focus on two things specifically: first, classifying a described control correctly as input, processing, or output before you even try to match it to a definition — that ordering trick alone will save you time. And second, drill the distinction between edit checks, validity checks, and completeness checks until you can rattle them off without hesitating, because that's the single most commonly tested confusion in this study unit.

[HOST]: Great advice. And listeners, the show notes have the full comparison table of input, processing, and output controls, plus links to AU-C 315, AU-C 330, and the COBIT framework overview. Until next time, remember — format is edit, existence is validity, and nothing missing is completeness. See you in Episode 11!
