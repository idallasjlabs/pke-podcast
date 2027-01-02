# Episode 5: Cash, Receivables, and the CECL Model

[HOST]: Welcome back to CPA FAR Prep, the podcast that's your study companion for the Financial Accounting and Reporting section of the CPA exam. I'm your host, and with me as always is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, now a full-time CPA exam tutor. Matilda, welcome back.

[EXPERT]: Great to be here! [laughs] And congratulations to everyone who just powered through Series 1 with us — conceptual framework, balance sheet and income statement classification, the statement of cash flows, and last episode, accounting changes and error corrections. That's a lot of ground.

[HOST]: It really is. Episode 4 wrapped up with retrospective application under ASC 250 and how to handle prior-period error corrections. So today we're turning the page to Series 2 — Assets and Investments. And naturally, we start with the asset that sits at the very top of the balance sheet.

[EXPERT]: Cash. [laughs] Everyone thinks they already understand cash — until the exam throws a compensating balance or a restricted cash question at them. So today we're covering Gleim Study Unit 2.1: Cash and Receivables. And I'll tell you right now, the receivables half of this episode — specifically the CECL model — is one of the more heavily tested, and more recently changed, topics in the entire FAR section.

[HOST]: CECL — that's an acronym I haven't heard yet. What does it stand for?

[EXPERT]: Current Expected Credit Losses. It's the model under Accounting Standards Codification Topic 326 — ASC 326 — and it's a genuinely different way of thinking about bad debts than the old model. We'll get there. But let's start simple. What actually counts as "cash and cash equivalents" on the balance sheet?

[HOST]: I would've said... cash in the bank?

[EXPERT]: Close, but the definition is a little more specific. Cash and cash equivalents include cash on hand, demand deposits, and short-term, highly liquid investments — but only ones with an original maturity of three months or less from the date of purchase. So a ninety-day Treasury bill you bought today? Cash equivalent. A six-month CD? Not a cash equivalent — that's a short-term investment.

[HOST]: Original maturity of three months or less — got it. Now, what's this restricted cash idea?

[EXPERT]: Restricted cash is cash the company has, but can't freely use — usually because of a legal or contractual restriction. [pauses] Classic example: a compensating balance. Let's say a bank requires a company to maintain a minimum balance of two hundred thousand dollars in a deposit account as a condition of a loan agreement. That two hundred thousand isn't available for general use — it's restricted. On the balance sheet, restricted cash has to be shown separately from unrestricted cash and cash equivalents, and it's classified as current or noncurrent based on when the restriction is expected to lapse.

[HOST]: So if the loan matures in eighteen months, that compensating balance would be a noncurrent asset?

[EXPERT]: Exactly right. And here's a classic exam trap — students sometimes just lump the compensating balance into "cash" because, well, it's cash sitting in a bank account. But if it's legally restricted, it doesn't belong in the cash and cash equivalents total on the balance sheet or in the cash flow statement reconciliation. It gets its own line.

[HOST]: Okay, that's cash. Now let's get into receivables — and I understand this is where things get interesting.

[EXPERT]: [laughs] "Interesting" is one word for it. So here's the history, because understanding why CECL exists helps it stick. For decades, companies used what's called the incurred-loss model for bad debts. Under that model, you didn't recognize an allowance for a loss until it was "probable and estimable" — basically, you waited until there was objective evidence a loss had already happened, or was about to happen, before you booked it.

[HOST]: That sounds... reactive.

[EXPERT]: It was reactive, and that was exactly the criticism that came out of the 2008 financial crisis. Banks and companies were recognizing credit losses too late — right when the losses were already showing up, instead of earlier when the risk was building. So the Financial Accounting Standards Board — the FASB — issued ASC 326, which introduced the Current Expected Credit Losses model, or CECL.

[HOST]: So what's actually different about CECL?

[EXPERT]: The entire orientation. CECL requires an entity to estimate the lifetime expected credit losses on a financial asset — like a receivable — at the moment of initial recognition. Not when a loss becomes probable. Right away, at initial recognition, you're building a forward-looking estimate of how much of this receivable balance you don't expect to collect, based on historical experience, current conditions, and reasonable and supportable forecasts.

[HOST]: So it's less "did something bad happen" and more "what do we expect to happen, statistically, over the life of this asset."

[EXPERT]: That's a perfect way to put it. It's a forecast, not a reaction. [pauses] Now, the good news for the exam is that even though the philosophy changed, one of the most common computational methods — the aging-of-receivables method — still works essentially the same way operationally. It's just now understood as an application of the CECL framework instead of the old incurred-loss framework.

[HOST]: Let's actually walk through the math, because I think this is where candidates need the practice.

[EXPERT]: Absolutely, let's do a full example. Let's say a company has accounts receivable that break down into five aging buckets. Grab a pen. [pauses] Current — meaning not yet due — five hundred thousand dollars, with an estimated loss rate of one percent. One to thirty days past due — one hundred twenty thousand dollars, at a five percent loss rate. Thirty-one to sixty days past due — sixty thousand dollars, at fifteen percent. Sixty-one to ninety days past due — thirty thousand dollars, at forty percent. And over ninety days past due — fifteen thousand dollars, at eighty percent.

[HOST]: Okay, I've got five buckets. Let me try to work through the estimated uncollectible amount for each one. Current: five hundred thousand times one percent is five thousand.

[EXPERT]: Correct.

[HOST]: One to thirty days: one hundred twenty thousand times five percent... that's six thousand.

[EXPERT]: Keep going.

[HOST]: Thirty-one to sixty: sixty thousand times fifteen percent is nine thousand. Sixty-one to ninety: thirty thousand times forty percent is twelve thousand. And over ninety days: fifteen thousand times eighty percent is twelve thousand as well.

[EXPERT]: You nailed every bucket. Now add them all up: five thousand, plus six thousand, plus nine thousand, plus twelve thousand, plus twelve thousand.

[HOST]: That's... forty-four thousand dollars.

[EXPERT]: Forty-four thousand dollars — that's the required ending balance in the Allowance for Credit Losses. And notice something important: total gross accounts receivable across all five buckets is five hundred thousand, plus one twenty, plus sixty, plus thirty, plus fifteen — that's seven hundred twenty-five thousand dollars. So the Net Realizable Value of receivables — gross receivables minus the allowance — is seven hundred twenty-five thousand minus forty-four thousand, which is six hundred eighty-one thousand dollars.

[HOST]: So the aging method basically builds the balance sheet allowance from the ground up, bucket by bucket.

[EXPERT]: Exactly. And here's the critical exam trap on the journal entry side. The aging method gives you the required ending balance in the allowance account — forty-four thousand in our example. It does NOT automatically tell you the bad debt expense for the period. If the allowance already had, say, a six thousand dollar credit balance before the adjustment, your bad debt expense entry is only for the difference — thirty-eight thousand dollars — to bring the allowance up to the required forty-four thousand ending balance.

[HOST]: So candidates need to watch for an existing balance in the allowance account before computing the adjusting entry.

[EXPERT]: Every single time. That's one of the most common wrong-answer traps in this entire study unit — using the full forty-four thousand as the expense when there was already a balance sitting in the account.

[HOST]: What about when a receivable actually gets written off as uncollectible? Does that hit the income statement?

[EXPERT]: Good question, and no — it doesn't. The write-off entry is a debit to Allowance for Credit Losses and a credit to Accounts Receivable. No income statement impact at the time of write-off, because the expense was already recognized earlier when the allowance was established. The write-off just uses up the allowance you'd already built.

[HOST]: Makes sense — the expense recognition already happened; the write-off is just cleanup.

[EXPERT]: Exactly. Now let's shift to factoring of receivables, because this is the other major topic in Study Unit 2.1, and the exam loves testing the distinction between "with recourse" and "without recourse."

[HOST]: Let's start with the basics — what is factoring?

[EXPERT]: Factoring is when a company sells its accounts receivable to a third party — called the factor — usually for immediate cash, minus the factor's fee and sometimes a holdback for potential returns or disputes. [pauses] When factoring is without recourse, the factor assumes the risk of collection entirely. If the customer doesn't pay, that's the factor's problem, not the transferor's. Because the risk has genuinely transferred, this is treated as a true sale. The transferor derecognizes the receivable, records the cash received, and recognizes a loss for the factor's fee.

[HOST]: And with recourse?

[EXPERT]: With recourse, the transferor retains some obligation to reimburse the factor if the receivables turn out to be uncollectible. This is where it gets more nuanced — you have to analyze the arrangement under ASC 860, Transfers and Servicing, to determine whether it still qualifies as a sale or whether it should instead be accounted for as a secured borrowing.

[HOST]: What's the test?

[EXPERT]: ASC 860 asks whether the transferor has surrendered control over the receivables. Three conditions generally have to be met for sale treatment: first, the transferred assets have been legally isolated from the transferor — even in bankruptcy; second, the transferee has the right to pledge or exchange the assets; and third, the transferor doesn't maintain effective control over the transferred assets, for example through an agreement that both obligates and entitles the transferor to repurchase them.

[HOST]: So recourse alone doesn't automatically disqualify sale treatment?

[EXPERT]: Correct — that's a common misconception. Recourse just means the transferor bears some risk of loss; it doesn't necessarily mean control wasn't surrendered. You could have a factoring arrangement with limited recourse that still qualifies as a sale, as long as the three surrender-of-control conditions are met, with a recourse liability recorded for the estimated obligation. But if control was NOT surrendered — say, the transferor retains the ability to repurchase the specific receivables at their option and obligation — then it fails the sale test, and it has to be accounted for as a secured borrowing: the receivable stays on the transferor's books, and the cash received is recorded as a liability, not revenue from a sale.

[HOST]: Let's practice this with an actual exam-style question.

[EXPERT]: Let's do it.

[HOST]: Okay, here's the question. "A company transfers receivables with a carrying value of two hundred thousand dollars to a factor with recourse and receives cash of one hundred eighty thousand dollars. The transfer meets all criteria for sale accounting under ASC 860, and the transferor estimates the fair value of the recourse obligation at five thousand dollars. What loss should the transferor recognize on the sale? A) Twenty thousand dollars. B) Fifteen thousand dollars. C) Twenty-five thousand dollars. D) Five thousand dollars."

[EXPERT]: Let's work through it. [pauses] The receivable's carrying value is two hundred thousand. Cash received is one hundred eighty thousand — so there's already a twenty thousand dollar shortfall just from the cash proceeds. But because there's a recourse obligation, the transferor also has to recognize a liability for the fair value of that guarantee — five thousand dollars — which increases the loss. So the total loss is the twenty thousand dollar shortfall plus the five thousand dollar recourse liability, which equals twenty-five thousand dollars.

[HOST]: So the answer is C — twenty-five thousand.

[EXPERT]: Correct! And here's why the wrong answers are tempting. Option A — twenty thousand — is what you'd get if you forgot to add the recourse obligation entirely. Option D — five thousand — is what you'd get if you only recognized the recourse liability and forgot about the cash shortfall. And option B — fifteen thousand — doesn't correspond to a coherent calculation at all; it's there to catch candidates who are guessing based on vague recollection rather than doing the arithmetic. The exam wants you to combine both pieces: the shortfall between carrying value and cash received, plus the recourse liability.

[HOST]: That's a great walkthrough. Let's start wrapping up — what are the must-know takeaways from today?

[EXPERT]: Three big ones. First: cash and cash equivalents only include short-term, highly liquid investments with original maturities of three months or less — and restricted cash, like compensating balances, must be shown separately. Second: CECL under ASC 326 is a forward-looking, lifetime expected-loss model — a real shift from the old incurred-loss approach — and the aging method builds your allowance bucket by bucket, always adjusting for any existing balance. Third: factoring without recourse is a sale; factoring with recourse requires the ASC 860 surrender-of-control analysis, and even with recourse, you can still get sale treatment if control was truly surrendered — just with a recourse liability added to the loss calculation.

[HOST]: Excellent. And what's coming up next episode?

[EXPERT]: Episode 6 moves to inventory — FIFO, LIFO, and weighted-average cost flow assumptions, plus lower of cost or net realizable value and lower of cost or market rules. We'll walk through a full numeric comparison of all three cost flow methods side by side. That maps to Gleim Study Unit 2.2.

[HOST]: Can't wait. Matilda, homework for our listeners before we go?

[EXPERT]: Open up Gleim and work Study Unit 2.1 MCQs. Focus on three things: computing the allowance using the aging method — and remembering to net against any existing balance — the core CECL concept of lifetime expected losses versus the old incurred-loss model, and distinguishing factoring with recourse from factoring without recourse using the ASC 860 surrender-of-control test.

[HOST]: Perfect. Listeners, the show notes have links to the ASC 326 and ASC 860 references, plus the full aging schedule and factoring example we worked through today, laid out in the cheat sheet. Until next time — keep building those allowances bucket by bucket, and we'll see you in Episode 6!
