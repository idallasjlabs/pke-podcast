# Episode 9: Capital Budgeting — NPV, IRR, and Payback

[HOST]: Welcome back to CPA BAR Prep, the podcast that's your study companion for the Business Analysis and Reporting discipline section of the CPA exam. I'm your host, and today we're kicking off Series 3 with a brand-new topic. Joining me, as always, is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, now full-time helping candidates crush the exam. Matilda, welcome back!

[EXPERT]: Great to be here! [laughs] And congratulations to everyone who just powered through Series 2 — Episode 8 wrapped up activity-based costing and overhead allocation, which is genuinely one of the more painstaking topics in the cost accounting unit. If you made it through cost drivers and the cost hierarchy, you've built the analytical muscle you're going to need today.

[HOST]: That's actually a nice segue, because today we're leaving cost accounting behind and stepping into something completely different — capital budgeting. Before we dive in, give our listeners the thirty-thousand-foot view. What is capital budgeting, in plain English?

[EXPERT]: Capital budgeting is how a company decides whether a big, long-term investment is worth making. Think about it like this: a plant manager has $500,000 to spend, and there's a new production line on the table. Should the company buy it? [pauses] That's not a question accounting profit alone can answer, because profit doesn't account for when cash actually moves, or what that money could otherwise be earning. Capital budgeting gives us tools that account for the timing and risk of cash flows. And on the BAR exam — Business Analysis and Reporting, one of the three CPA Evolution Discipline sections — this is one of the most heavily tested computational topics you'll see.

[HOST]: So we need tools that respect the time value of money.

[EXPERT]: Exactly. And that's the foundation for everything today. A dollar today is worth more than a dollar a year from now, because you could invest that dollar and earn a return on it. Capital budgeting is built entirely on that one idea, applied through three techniques: net present value, internal rate of return, and payback period. Today we're covering all three.

[HOST]: Let's start with net present value — NPV. What exactly is it?

[EXPERT]: Net present value, or NPV, is the sum of the present values of all a project's expected cash flows, minus the initial investment. The formula looks like this: NPV equals the sum, for each year t, of the cash flow in year t divided by (1 plus the discount rate) raised to the power of t — and then you subtract the initial investment. [pauses] In plain terms: bring every future dollar back to today's value, add them all up, and then subtract what you had to pay to get into the deal.

[HOST]: And the discount rate — where does that come from?

[EXPERT]: Great question, and I want to flag this because it's going to matter a lot next episode. The discount rate is usually the firm's required rate of return, often called the hurdle rate — and in practice, that hurdle rate is typically set equal to the company's Weighted Average Cost of Capital, or WACC. We're going to build WACC from scratch in Episode 10, but for today, just think of the discount rate as "the return the company needs to earn to make this worthwhile."

[HOST]: Got it. So once we compute NPV, how do we decide whether to accept the project?

[EXPERT]: Simple decision rule: if NPV is greater than or equal to zero, accept the project — it's expected to add value. If NPV is negative, reject it — it's expected to destroy value. And if you're choosing between projects that are mutually exclusive — meaning you can only pick one — you pick whichever one has the higher positive NPV.

[HOST]: Okay, let's make this concrete. Can we walk through an actual example together?

[EXPERT]: Let's do it — this is the heart of the episode. [pauses] Here's our scenario: a company is considering a machine that costs $500,000 upfront. It's expected to generate $150,000 per year in incremental cash flow for five years. The company's discount rate is 10%. Let's compute NPV together.

[HOST]: Okay, so first we need the present value of each year's $150,000.

[EXPERT]: Right. Year 1: $150,000 divided by 1.10 equals $136,364. Year 2: $150,000 divided by 1.10 squared, which is 1.21, equals $123,967. Year 3: divide by 1.10 cubed — 1.331 — equals $112,697. Year 4: divide by 1.10 to the fourth — 1.4641 — equals $102,452. And Year 5: divide by 1.10 to the fifth — 1.61051 — equals $93,138.

[HOST]: So now we add up all five of those present values.

[EXPERT]: Exactly. $136,364 plus $123,967 plus $112,697 plus $102,452 plus $93,138. Add those up and you get $568,618 — that's the total present value of all the future cash inflows.

[HOST]: And then we subtract the initial investment of $500,000.

[EXPERT]: There it is. $568,618 minus $500,000 equals a net present value of $68,618. [pauses] Positive NPV — so under our decision rule, this project should be accepted. It's expected to generate $68,618 of value above and beyond what the company needs to earn on its money.

[HOST]: That's a clean, satisfying answer. Now, quick math check for our listeners — is there a shortcut here since the cash flows are equal every year?

[EXPERT]: Good catch — yes. When cash flows are level, you can use the present value of an annuity factor instead of discounting five separate numbers. At 10% for 5 years, that factor is approximately 3.7908. Multiply $150,000 by 3.7908 and you get the same $568,618. On exam day, if you have access to a present value table, that's often faster than discounting year by year.

[HOST]: Perfect. Now let's talk about the second tool — internal rate of return, or IRR. How does that relate to what we just did?

[EXPERT]: IRR is the discount rate at which NPV equals exactly zero. Instead of picking a discount rate and calculating a dollar amount like we did for NPV, with IRR we're asking: "What rate would make this project break even in present value terms?" [pauses] For this exact project — $500,000 investment, $150,000 per year for five years — the IRR works out to approximately 15.24%.

[HOST]: So how do we use that number?

[EXPERT]: Same logic as NPV, just expressed as a rate instead of a dollar amount. The decision rule is: if IRR is greater than or equal to the hurdle rate, accept the project. If IRR is less than the hurdle rate, reject it. In our example, the IRR of 15.24% is well above our 10% hurdle rate — so again, we'd accept. Notice that NPV and IRR agree here. That's not a coincidence — for a single, independent project with a conventional cash flow pattern, NPV and IRR will always point to the same accept-or-reject decision.

[HOST]: What's a "conventional cash flow pattern"?

[EXPERT]: An initial outflow followed by one or more inflows, with only one change in sign — negative to positive, one time. That guarantees there's exactly one IRR. [pauses] But here's an important exam trap: if a project has non-conventional cash flows — say, a big outflow, then inflows, then another big outflow later, like a major overhaul — you can actually get multiple IRRs, or sometimes no real IRR at all. That's one of IRR's real weaknesses.

[HOST]: What's the other weakness?

[EXPERT]: The reinvestment assumption. IRR implicitly assumes that all the cash flows generated by the project get reinvested at the IRR itself. If your project has a sky-high IRR — say, 40% — it's not realistic to assume the company can find other opportunities also earning 40% to reinvest those cash flows into. NPV, by contrast, assumes reinvestment at the discount rate — the hurdle rate — which is a much more conservative and realistic assumption. That's a big reason why, when NPV and IRR disagree — which can happen with mutually exclusive projects of different sizes or different cash flow timing — the CPA exam wants you to trust NPV.

[HOST]: That's a really important distinction. Okay, let's move to the third tool — payback period. What is it, and how does it fit in?

[EXPERT]: Payback period answers a totally different question: how long until I get my initial investment back? It doesn't care about profitability past that point — it only cares about the time to recover your cash. [pauses] When cash flows are equal each year, the formula is dead simple: initial investment divided by annual cash flow. For our project: $500,000 divided by $150,000 equals 3.33 years.

[HOST]: So in about three and a third years, the company has recovered its original $500,000?

[EXPERT]: Correct — in nominal, undiscounted terms. And that's exactly the weakness of simple payback: it completely ignores the time value of money, and it ignores everything that happens after the payback point. A project could have a fantastic fifth year, and payback period wouldn't care — it already stopped counting once cumulative cash flow hit $500,000.

[HOST]: So is there a better version of payback?

[EXPERT]: Yes — discounted payback period. Same concept, but instead of using raw cash flows, you use the present value of each year's cash flow — the same numbers we calculated for NPV. Let's walk through it. After Year 1, cumulative discounted cash flow is $136,364. After Year 2, it's $260,331. After Year 3, it's $373,028. After Year 4, it's $475,480 — still short of our $500,000 investment. [pauses] In Year 5, we need another $24,520 to get to $500,000, and Year 5's discounted cash flow is $93,138. Dividing $24,520 by $93,138 gives us about 0.26. So discounted payback is approximately 4.26 years.

[HOST]: So simple payback said 3.33 years, but discounted payback says 4.26 years?

[EXPERT]: Exactly — and that gap tells you something important. Discounting pushes the payback point later because it recognizes that later dollars are worth less today. Discounted payback is an improvement over simple payback because it respects the time value of money — but it still shares payback's other weakness: it ignores cash flows after the cutoff point. Neither payback measure tells you anything about total project profitability. They're really liquidity and risk-screening tools, not profitability tools.

[HOST]: So if I'm a CPA candidate, how do I know which method the exam wants me to apply?

[EXPERT]: Watch the keywords. If the question says "discount rate" or asks for a dollar value of value created, that's NPV. If it says "hurdle rate," "required rate of return," or "breakeven rate of return," that's often pointing you toward IRR. If it says "time to recover the investment," that's payback — and if it explicitly mentions discounting or present value in the same breath, it's discounted payback.

[HOST]: Alright, let's put this into practice. Can we do an exam-style multiple choice question together?

[EXPERT]: Let's do it. [pauses] Here's the question: "A company is evaluating a project requiring an initial investment of $500,000, with expected cash inflows of $150,000 per year for 5 years. The company's required rate of return is 10%. The project's net present value is closest to which of the following? A) $500,000, B) $568,618, C) $68,618, D) $150,000."

[HOST]: Okay, let me think through this like a candidate would. Option A, $500,000 — that's just the initial investment by itself, not a net present value calculation at all. I'd eliminate that.

[EXPERT]: Good elimination — that's a distractor for someone who doesn't do any discounting at all.

[HOST]: Option D, $150,000 — that's just one year's cash flow. That can't be the answer to a five-year NPV question. Eliminate.

[EXPERT]: Exactly right — that's the trap for someone who read the question too quickly and grabbed the first number they saw.

[HOST]: That leaves B and C. Option B, $568,618 — wait, isn't that the total present value of the cash inflows, before subtracting the investment?

[EXPERT]: Excellent catch! That's exactly the trap. $568,618 is the present value of the inflows only — it's an intermediate number, not the final NPV. A lot of candidates compute the present value of the cash flows, see a big number, and stop there without subtracting the initial investment.

[HOST]: So the answer has to be C, $68,618 — because that's after subtracting the $500,000 investment.

[EXPERT]: That's correct! [laughs] $568,618 minus $500,000 equals $68,618 — the true net present value. See how the exam builds each wrong answer around a specific, predictable mistake? That's why showing your work step by step is so valuable, even under time pressure.

[HOST]: That's a great walkthrough. One more — let's test the IRR side of this.

[EXPERT]: Sure. "Using the facts above, if the project's internal rate of return is approximately 15.24%, and the company's hurdle rate is 10%, the company should: A) reject the project, because 15.24% exceeds the hurdle rate, B) accept the project, because 15.24% exceeds the hurdle rate, C) accept the project only if NPV is negative, D) reject the project because IRR calculations are unreliable."

[HOST]: Let's eliminate. D says IRR calculations are unreliable — that's just false as a blanket statement, even though IRR does have specific weaknesses we discussed. Eliminate.

[EXPERT]: Right — IRR has known limitations, but "unreliable" is too strong and not what the concept is testing.

[HOST]: C says accept only if NPV is negative — that contradicts everything we just established. A negative NPV means reject. Eliminate.

[EXPERT]: Exactly — NPV and IRR should point the same direction for this kind of project.

[HOST]: That leaves A and B, and they're opposites on the same fact: IRR exceeds the hurdle rate. Since our decision rule says IRR ≥ hurdle rate means accept, the answer has to be B.

[EXPERT]: Perfect reasoning. [laughs] Option A is the classic "flip the direction" trap — same fact, wrong conclusion. The exam loves testing whether you actually know which direction the inequality points.

[HOST]: This has been such a clear walkthrough. Let's start wrapping up — what are the absolute must-knows from today?

[EXPERT]: Four things. First: NPV equals the present value of all cash inflows minus the initial investment — positive NPV means accept. Second: IRR is the discount rate that makes NPV equal zero — accept when IRR exceeds the hurdle rate. Third: payback period, and its better cousin discounted payback period, measure time to recover the investment — useful for liquidity and risk screening, but they ignore profitability after the cutoff, and simple payback ignores time value of money entirely. And fourth: when methods disagree — which mostly happens with mutually exclusive projects — NPV is the theoretically superior method because of its more conservative reinvestment assumption.

[HOST]: Excellent summary. And what's coming up next?

[EXPERT]: Episode 10 is where we build the discount rate we've been using this whole episode. We'll calculate the after-tax cost of debt, the cost of equity using the Capital Asset Pricing Model, and combine them into the Weighted Average Cost of Capital — WACC. That hurdle rate we assumed was 10% today? Next time, you'll know exactly how a company arrives at that number. It maps to Gleim Study Unit 3.2.

[HOST]: Can't wait. Matilda, homework for our listeners?

[EXPERT]: Open Gleim and work through the Study Unit 3.1 MCQs. Focus on three things: computing NPV from a cash flow schedule, comparing IRR against a stated hurdle rate to make an accept-or-reject call, and computing both payback period and discounted payback period. If you can do all three calculations cold, without a calculator prompting you on the formula, you're in great shape for this unit.

[HOST]: Perfect advice. And listeners, the show notes have the full formula reference, a comparison table of all three methods, and links to more practice resources. The cheat sheet has the exact NPV, IRR, and payback formulas laid out for quick review before exam day. Until next time, keep grinding through those MCQs — and remember, positive NPV, IRR above the hurdle rate, that's your green light. See you in Episode 10!
