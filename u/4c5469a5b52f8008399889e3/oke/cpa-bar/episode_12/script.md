# Episode 12: Working Capital Management

[HOST]: Welcome back to CPA BAR Prep! I'm your host, and with me is Professor Matilda Reyes, CPA and former Big Four audit manager, guiding us through the Business Analysis and Reporting discipline section. Matilda, great to have you here for what I understand is a milestone episode.

[EXPERT]: It is! [laughs] This is the finale of Series 3 — Capital Budgeting and Financial Risk Management. We've covered NPV and IRR, we built WACC from scratch, we went through derivatives and hedging last episode — and today we're closing it out with working capital management. It's a nice change of pace, because instead of long-term investment decisions, we're talking about the day-to-day plumbing of a company's finances.

[HOST]: Let's open with something relatable. Picture a warehouse manager who's either drowning in excess inventory, paying to store and insure stuff that just sits there, or constantly running out of stock and placing expensive rush orders. What's the actual decision being made there?

[EXPERT]: That's exactly the tension working capital management exists to solve. The warehouse manager is implicitly deciding how much to order and how often — and there's a mathematically optimal answer to that question. But before we get to the formula, let's define our term. Working capital is current assets minus current liabilities — it's the short-term resources a company needs to fund its day-to-day operations: cash, receivables, inventory, minus what it owes in the short term, like accounts payable.

[HOST]: And today we're covering three pieces of that: inventory, cash, and receivables?

[EXPERT]: Exactly right. Let's start with inventory, because it has the most computational firepower — Economic Order Quantity, or EOQ.

[HOST]: What exactly does EOQ solve for?

[EXPERT]: EOQ is the order quantity that minimizes the total cost of managing inventory — and that total cost has two competing pieces. First, ordering costs — the fixed cost incurred every time you place an order, like processing and shipping setup fees. The more often you order, the higher your total ordering costs. Second, carrying costs — the cost of actually holding inventory, per unit per year: storage, insurance, obsolescence, and the opportunity cost of capital tied up in inventory sitting on a shelf. The more you order at once, the higher your average inventory level, and the higher your total carrying costs.

[HOST]: So there's a tradeoff — order less often to save on ordering costs, but that means holding more inventory and paying more in carrying costs?

[EXPERT]: Exactly the tension. EOQ finds the sweet spot — the order quantity where those two costs are balanced and total cost is minimized. The formula is: EOQ equals the square root of the quantity two times D times S, divided by H — where D is annual demand in units, S is the fixed cost per order, and H is the annual carrying cost per unit.

[HOST]: Let's run an example.

[EXPERT]: Let's do it. Say a company has annual demand of 10,000 units, a fixed cost of $20 every time it places an order, and a carrying cost of $0.40 per unit per year. [pauses] First, compute the numerator: 2 times 10,000 times 20. 2 times 10,000 is 20,000; times 20 is 400,000. Now divide by H, which is 0.40: 400,000 divided by 0.40 equals 1,000,000. And the square root of 1,000,000 is 1,000.

[HOST]: So EOQ equals 1,000 units per order?

[EXPERT]: Exactly right — 1,000 units is the economically optimal order size. Now let's check our work using the cost-balance logic I mentioned. Number of orders per year equals annual demand divided by EOQ: 10,000 divided by 1,000 equals 10 orders per year. Total ordering cost equals the number of orders times the cost per order: 10 times $20 equals $200. Total carrying cost equals average inventory — which is EOQ divided by 2 — times the carrying cost per unit: 1,000 divided by 2 is 500, times $0.40 equals $200.

[HOST]: Ordering cost and carrying cost are both exactly $200 — that's not a coincidence, is it?

[EXPERT]: Not at all — that's the defining property of EOQ. At the economic order quantity, total ordering cost always equals total carrying cost. If you ever compute EOQ and those two numbers don't match, you've made an arithmetic error somewhere. It's a fantastic built-in check. And total inventory cost here is $200 plus $200, which equals $400 per year.

[HOST]: That's such a clean check to have in your back pocket for exam day. Now let's move to cash management. What are float and lockbox systems?

[EXPERT]: Float is the time delay between when a payment is initiated and when the funds are actually available or deducted. There are two sides to float, and the exam wants you to know both. Disbursement float is the delay between when a company writes a check and when the funds actually leave its bank account — and that delay benefits the payer, because their cash stays available and earning interest a little longer. Collection float is the delay between when a customer sends a payment and when the company actually has usable funds — and that delay hurts the payee, because their cash is tied up in transit and processing.

[HOST]: So a company wants to maximize disbursement float on money going out, but minimize collection float on money coming in?

[EXPERT]: Exactly — and that's precisely what a lockbox system is designed to do. A lockbox is a collection point, typically operated by a bank, where customers send their payments directly. Instead of payments arriving at company headquarters, sitting in an inbox, getting internally routed to accounting, and finally being deposited — all of which takes time — a lockbox short-circuits that process. The bank collects and processes the payment immediately, reducing collection float and getting usable cash into the company's hands faster.

[HOST]: That makes sense — cut out the internal handling delay. Now let's talk about receivables policy. What do credit terms like "2/10, net 30" actually mean?

[EXPERT]: That notation is everywhere on the exam, so let's decode it carefully. "2/10, net 30" means: the customer gets a 2% discount if they pay within 10 days of the invoice date, and if they don't take the discount, the full amount is due within 30 days. [pauses] From the seller's perspective, offering this discount is a tool to accelerate collections — get cash in the door faster, in exchange for giving up a small percentage of the sale.

[HOST]: How does a company, or a customer, decide whether taking the discount makes sense?

[EXPERT]: Great question — this shows up as its own MCQ theme. You compare the discount percentage against the implied cost of forgoing it, expressed as an annual rate, so it's comparable to other financing costs. The logic: if you don't take the discount, you're essentially borrowing the 2% for the extra 20 days — the gap between the 10-day discount period and the 30-day full due date. Annualizing that cost, using 365 days in the year, gives an effective annual cost of roughly 37%. [pauses] Any time the cost of forgoing a discount is that high — well above a company's normal borrowing rate — the company should almost always take the discount if it can, even if it means borrowing short-term to do so, because 37% is a much higher cost than typical bank financing.

[HOST]: That's a striking number — 37% just for waiting an extra 20 days.

[EXPERT]: It really drives home why cash discount terms matter so much in working capital decisions. Now, the last piece here — factoring. What happens when a company doesn't want to wait for receivables to be collected at all?

[HOST]: That's where factoring comes in?

[EXPERT]: Exactly. Factoring means selling your accounts receivable to a third party — called a factor — at a discount, in exchange for immediate cash. The company gives up some of the receivable's face value, but gets cash today instead of waiting 30, 60, or 90 days for customers to pay. Depending on the arrangement, factoring can also shift the risk of customer non-payment onto the factor, which is valuable if the company is worried about collectability. It's a financing decision — you're trading a financing cost for improved liquidity and, often, reduced collection risk and administrative burden.

[HOST]: So across inventory, cash, and receivables, there's a consistent theme — every choice trades some liquidity benefit against some cost?

[EXPERT]: That's precisely the big-picture takeaway, and it's worth stating explicitly because it's LO4 for today: the liquidity-profitability tradeoff. Holding more cash, more inventory, or offering more generous credit terms all feel safer — you're less likely to run out of stock, less likely to face a cash crunch, more likely to win customers with generous terms. But all of that ties up capital that could be earning a return elsewhere. Idle cash earns little. Excess inventory ties up capital in carrying costs. Generous receivables terms mean cash is tied up longer in accounts receivable instead of being available to the company. Working capital management, at its core, is about finding the right balance point — not maximizing liquidity, and not maximizing profitability, but optimizing the tradeoff between them.

[HOST]: That's a great synthesis. Let's practice with an MCQ.

[EXPERT]: Let's do it. [pauses] Here's the question: "A company has annual demand of 10,000 units for a component, a fixed ordering cost of $20 per order, and an annual carrying cost of $0.40 per unit. The economic order quantity is closest to: A) 400 units, B) 1,000 units, C) 2,000 units, D) 20,000 units."

[HOST]: Let's eliminate. Option D, 20,000 units — that's just twice the annual demand figure. It doesn't come from the EOQ formula at all, so it's a distractor for someone pattern-matching on the numbers given rather than actually applying the formula. Eliminate.

[EXPERT]: Good elimination. Now option A, 400 units — this one's sneakier. That's what you get if you accidentally multiply by the carrying cost instead of dividing by it: the square root of 2 times 10,000 times 20 times 0.40, instead of divided by 0.40. That gives the square root of 160,000, which is 400. It's a real, reachable wrong answer if you flip the formula's division into multiplication.

[HOST]: That's a subtle one — easy to make that slip under time pressure. And option C, 2,000 units?

[EXPERT]: That's exactly double the correct EOQ — the kind of distractor that catches a candidate who does most of the calculation correctly but drops a factor of 2 somewhere, often by forgetting the "2" in the numerator and then compensating incorrectly, or by mis-simplifying under the square root.

[HOST]: So that leaves B, 1,000 units — which is exactly what we calculated a few minutes ago: the square root of 400,000 divided by 0.40, which is the square root of 1,000,000, which is 1,000.

[EXPERT]: Exactly right — the answer is B. Notice both wrong answers are "close enough to be believable" if you make a specific, identifiable error in the formula — multiplying instead of dividing by H, or losing a factor of 2 somewhere in the numerator. The lesson: EOQ questions give you all three inputs directly — D, S, and H — write out the full formula before you plug in anything, and don't shortcut the square root at the end.

[HOST]: Let's do one more, on the receivables side.

[EXPERT]: Sure. "A company offers credit terms of 2/10, net 30 to its customers. A customer who does not take the discount and instead pays on day 30 is effectively paying an annualized financing cost closest to: A) 2%, B) 24%, C) 37%, D) 73%."

[HOST]: Let's eliminate. A, 2% — that's just the discount percentage itself, not an annualized cost. That's the trap for someone who doesn't annualize at all.

[EXPERT]: Exactly — 2% is an input, not the final answer.

[HOST]: D, 73% — where would that come from?

[EXPERT]: That's what you get if you annualize over the 10-day discount period instead of the 20-day gap between the discount period and the due date — 2% over (1 minus 2%), times 365 divided by 10 instead of 365 divided by 20. That mistake roughly doubles the correct annualization factor, landing you near 74%, close enough to this distractor to be tempting.

[HOST]: That leaves B, 24%, and C, 37%. We calculated this exact scenario earlier in the episode and got approximately 37%.

[EXPERT]: Correct — the answer is C, 37%. Option B, 24%, is a plausible-sounding number, but it doesn't match the actual formula, which annualizes the 2% discount cost over the 20-day gap between the discount period and the full due date, using 365 days in a year. The precise effective annual rate works out to about 37.2%. This is a heavily tested computation, so it's worth memorizing the pattern: discount rate over (1 minus discount rate), times 365 over the extra days — and always use the gap between the discount period and the net period, not the discount period alone.

[HOST]: These have been fantastic walkthroughs. Let's wrap up Series 3. What are the must-knows from today, and from the series as a whole?

[EXPERT]: For today: first, EOQ equals the square root of 2DS over H, and at EOQ, ordering cost always equals carrying cost. Second, float has two sides — disbursement float benefits the payer, collection float delay hurts the payee, and a lockbox system reduces collection float. Third, credit terms like 2/10 net 30 carry a real annualized cost if forgone — often well above normal borrowing rates — and factoring trades a financing cost for immediate liquidity and reduced collection risk. And fourth, the central theme tying it all together: working capital management is about balancing liquidity against profitability, not maximizing either one in isolation.

[HOST]: And zooming out to the whole series?

[EXPERT]: Series 3 gave you the complete financial management toolkit. Episode 9: NPV, IRR, and payback — how to evaluate whether a long-term investment is worth making. Episode 10: WACC — how to actually build the discount rate used in that evaluation. Episode 11: derivatives and hedging — how companies manage financial risk once they've made those investment and financing decisions. And Episode 12, today: working capital management — the short-term counterpart to all that long-term thinking. Together, that's a huge chunk of the Financial Management portion of BAR.

[HOST]: That's a great way to see how it all connects. What's coming up in Series 4?

[EXPERT]: Series 4 turns to more advanced financial reporting topics, starting with Episode 13: Revenue Recognition — Advanced Topics and Contract Modifications. We'll dig into ASC 606 contract modification treatment, variable consideration constraints, principal versus agent assessment, and how intellectual property licensing gets recognized. It maps to Gleim Study Unit 4.1, so if revenue recognition felt rushed anywhere else in your studies, that episode is going to fill in the gaps.

[HOST]: Looking forward to it. Matilda, homework before we close out Series 3?

[EXPERT]: Open Gleim and work through Study Unit 3.4 MCQs. Focus on three things: computing EOQ and using the ordering-cost-equals-carrying-cost check, understanding float mechanics and why a lockbox system helps, and evaluating receivables policy — both the annualized cost of forgoing a cash discount and the tradeoffs involved in factoring.

[HOST]: Perfect send-off for the series. Listeners, the show notes have the full EOQ, float, and receivables comparison tables, and the cheat sheet has every formula from this episode laid out for quick review, including the discount-cost shortcut. Until next time — keep grinding through those MCQs, and remember: at EOQ, ordering cost equals carrying cost, and every liquidity choice has a profitability cost attached. See you in Episode 13, and congratulations on finishing Series 3!
