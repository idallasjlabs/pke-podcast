# Episode 22: Data Analytics in Financial Reporting

[HOST]: Welcome back to CPA BAR Exam Prep. I'm your host, and Professor Matilda Reyes is back with us for episode twenty-two. Last time we built pro forma statements and calculated additional funds needed — AFN. Today we're zooming out to something bigger: data analytics in financial reporting.

[EXPERT]: I love this transition, actually, because the AFN formula from last episode is secretly a tiny example of what we're talking about today. [laughs] You took historical data, built a model, and used it to predict a future financing need. That's predictive analytics in miniature.

[HOST]: I hadn't thought about it that way, but that makes sense. So today we're talking about analytics more broadly?

[EXPERT]: Exactly. And the CPA exam has really leaned into this over the past several years — Gleim Study Unit 6.2 is entirely about how modern finance and accounting teams use data analytics tools, not just traditional ratio analysis. There's a specific framework you need to know: the four types of analytics.

[HOST]: Let's hear them.

[EXPERT]: Descriptive, diagnostic, predictive, and prescriptive. Think of them as four questions, each one harder than the last. Descriptive analytics answers "what happened?" Diagnostic answers "why did it happen?" Predictive answers "what's likely to happen next?" And prescriptive answers "what should we do about it?"

[HOST]: Can you put some flesh on those? Give me an example of each.

[EXPERT]: Sure. Descriptive: a dashboard showing that revenue was twelve million dollars last quarter, up from ten million the quarter before. That's just summarizing what happened — no explanation, no prediction, just the facts. [pauses] Diagnostic: someone looks at that same twelve-million number and asks, "why did revenue jump twenty percent?" — and drills down to find it was driven by a single large customer contract, not broad-based growth. That's diagnostic — explaining the "why" behind the descriptive number.

[HOST]: Okay, and predictive?

[EXPERT]: Predictive takes historical patterns and projects forward. Like our AFN calculation from last episode — we used historical ratios to predict how much financing a company will need if sales grow twenty percent. Or a regression model that forecasts next quarter's revenue based on historical trends. And prescriptive is the most advanced — it doesn't just predict, it recommends action. Like an inventory optimization model that says, "given your predicted demand, order this specific quantity from this specific supplier at this specific time to minimize total cost."

[HOST]: So it's a maturity ladder — descriptive and diagnostic look backward, predictive and prescriptive look forward.

[EXPERT]: That's a great way to put it. And most companies build capability in that order too — you need to reliably describe and diagnose your past before you can trust a predictive model, and you need a good predictive model before a prescriptive recommendation means anything.

[HOST]: This is a really clean framework. Now, I know the exam also tests something about how this data actually gets looked at — visualization?

[EXPERT]: Right, data visualization. This is about how the human brain processes information — we're much faster at spotting a trend or an outlier in a chart than scanning rows and rows of numbers in a spreadsheet. A dashboard with a trend line, or a heat map showing which regions or product lines are underperforming, surfaces patterns immediately. It supports both the descriptive layer — quickly summarizing what happened — and the diagnostic layer, because a visual outlier is often the first clue that sends you drilling down to find the "why."

[HOST]: I can picture that — like a bar chart where one region is way shorter than all the others, and that's your signal to go investigate.

[EXPERT]: Exactly. Now let's get into something a little more technical, because it's heavily tested: regression analysis.

[HOST]: I remember regression from statistics class, vaguely. Refresh me.

[EXPERT]: Regression analysis is a statistical technique that estimates the relationship between a dependent variable — the thing you're trying to explain or predict, like total overhead cost — and one or more independent variables, the things you think are driving it, like machine hours or units produced. [pauses] If you have exactly one independent variable, that's called simple regression. If you have two or more, that's multiple regression.

[HOST]: So simple regression might be "cost depends on units produced," and multiple regression might be "cost depends on units produced AND machine hours"?

[EXPERT]: Exactly right. And here's a key output you need to know: R-squared, also called the coefficient of determination. It tells you what percentage of the variation in your dependent variable is explained by your independent variable or variables. It ranges from zero to one — or you can think of it as zero to a hundred percent. An R-squared of 0.85 means 85% of the variation in cost is explained by your model.

[HOST]: What about the other 15%?

[EXPERT]: That's unexplained variation — other factors, noise, or randomness that your model doesn't capture. And here's a critical exam point: a high R-squared tells you the model fits the historical data well, but it does NOT prove that your independent variable actually causes the changes in your dependent variable. Correlation isn't causation — that's a classic statistics principle, and the exam will test whether you fall into that trap.

[HOST]: Can we do a concrete numeric example? I think that'll cement it for me.

[EXPERT]: Absolutely. Let's say a company runs a simple regression on its overhead costs and gets this fitted equation: total cost equals fifty thousand dollars in fixed costs, plus twelve dollars per unit produced. And let's say the R-squared on this regression is 0.90 — a strong fit.

[HOST]: Fifty thousand fixed, twelve dollars variable per unit, 90% R-squared. Got it.

[EXPERT]: Now, suppose the company predicts producing eight thousand units next month. What's the predicted total cost?

[HOST]: Let me work through it. Fifty thousand fixed, plus twelve dollars times eight thousand units. Twelve times eight thousand is ninety-six thousand. Fifty thousand plus ninety-six thousand is... one hundred forty-six thousand dollars?

[EXPERT]: One hundred forty-six thousand dollars — exactly right! [laughs] That's your predicted cost using the regression equation. Now here's where it becomes useful for variance investigation: suppose the actual cost that comes in for that month is one hundred fifty-five thousand dollars.

[HOST]: That's higher than predicted.

[EXPERT]: Right — what's the variance?

[HOST]: One hundred fifty-five thousand minus one hundred forty-six thousand is nine thousand dollars.

[EXPERT]: Nine thousand dollars unfavorable — actual cost came in nine thousand dollars higher than the regression model predicted. And here's the key insight: that nine-thousand-dollar gap is exactly the kind of signal that should trigger diagnostic analytics. You'd go investigate — was there a one-time spike in material prices? A production inefficiency? Overtime labor? The regression gives you a rigorous baseline "expected" cost, and any meaningful divergence from that baseline is your cue to dig into "why."

[HOST]: So regression feeds both predictive analytics — forecasting the expected cost — and diagnostic analytics, once you compare actual to predicted.

[EXPERT]: Exactly, and that's a beautiful example of how these four analytics types aren't siloed — they work together in a continuous loop. Now, before we move to practice questions, I want to cover one more topic that the exam takes very seriously: data governance and data quality.

[HOST]: Why does that matter so much for analytics specifically?

[EXPERT]: Because analytics is only as good as the data feeding it. You can build the most sophisticated regression model in the world, but if the underlying data is garbage, your output is garbage — "garbage in, garbage out," as the saying goes. The exam wants you to know the standard data quality dimensions: accuracy, completeness, consistency, timeliness, and validity.

[HOST]: Can you define each quickly?

[EXPERT]: Sure. Accuracy — does the data correctly reflect reality? Completeness — are there missing records or gaps? Consistency — does the same data agree across different systems, or does one system say revenue was ten million while another says nine point eight million for the same period? Timeliness — is the data current enough to support a decision, or is it three months stale? And validity — does the data conform to expected formats and business rules, like a date field that isn't storing text by mistake.

[HOST]: Those all sound like things that could quietly undermine an entire analysis without anyone noticing.

[EXPERT]: Exactly why the exam tests them. And there are two more concepts tied to governance: data lineage — the traceable path of a piece of data from its original source, through every transformation, to its final appearance in a report — and access controls, meaning who is permitted to view, edit, or extract the data. Data lineage matters because if you can't trace a number back to its source, you can't verify it. Access controls matter because unauthorized changes to source data can silently corrupt everything built on top of it.

[HOST]: Let's put this into practice. MCQ time?

[EXPERT]: Let's do it.

[HOST]: Okay, here's the question. "A controller notices that operating expenses increased 15% year over year and asks the finance team to determine which specific cost centers drove the increase. What type of analytics is being applied? A) Descriptive analytics. B) Diagnostic analytics. C) Predictive analytics. D) Prescriptive analytics."

[EXPERT]: Let's eliminate. Option A, descriptive — that would just be reporting the 15% increase itself, which already happened before this question starts. The controller isn't asking "what happened," they already know that. Eliminate. Option C, predictive — that would be forecasting a FUTURE expense level, not explaining a past increase. Eliminate. Option D, prescriptive — that would be recommending an action, like "cut spending in cost center 4." The question doesn't ask for a recommendation. Eliminate. That leaves option B — diagnostic analytics. The controller is asking "why" — which specific cost centers drove the increase — which is a root-cause, drill-down investigation. B is correct.

[HOST]: The "why" language was the giveaway.

[EXPERT]: Exactly — anytime you see the word "why" or "which specific driver" in a scenario, your brain should go straight to diagnostic. Let's do one more, this time on regression.

[HOST]: Go for it.

[EXPERT]: "A company runs a multiple regression to estimate shipping costs, using both weight and distance as independent variables, and obtains an R-squared of 0.35. Which of the following is the most appropriate interpretation? A) Weight and distance cause 35% of all shipping costs. B) The model explains 35% of the variation in shipping costs; other factors likely also matter. C) The regression is invalid because R-squared should always exceed 0.50. D) The company should stop using weight and distance as predictors."

[EXPERT]: Let's work through it. Option A uses the word "cause" — and we just discussed that R-squared measures fit, not causation. That's the classic trap. Eliminate. Option C — there's no rule that R-squared must exceed 0.50 to be valid; a lower R-squared just means weaker explanatory power, and 0.35 might still provide useful information even if it's not a strong fit. Eliminate. Option D is too extreme — a lower R-squared doesn't mean the variables are useless, just that they don't explain most of the variation; other independent variables might need to be added, but the existing ones aren't necessarily worthless. Eliminate. That leaves option B — the model explains 35% of the variation in shipping costs, and the remaining 65% is driven by other factors not captured in this model. B is correct.

[HOST]: So the exam is really testing whether you understand what R-squared literally measures, not just whether you can recite the definition.

[EXPERT]: Exactly — and the word "cause" versus "explains variation in" is doing all the work in that question. Get comfortable with that precise language.

[HOST]: Great, let's wrap up. What are the must-knows from today?

[EXPERT]: Four things. First: know the four types of analytics — descriptive, diagnostic, predictive, prescriptive — and the specific question each one answers. Second: regression analysis estimates a relationship between a dependent variable and one or more independent variables — simple regression has one independent variable, multiple regression has two or more — and R-squared measures goodness of fit, not causation. Third: regression output feeds both predictive analytics, as a forecast, and diagnostic analytics, when you compare actual results against the model's prediction to investigate a variance. And fourth: data governance — accuracy, completeness, consistency, timeliness, validity, lineage, and access controls — is the foundation everything else depends on. Sophisticated analytics built on bad data will mislead you every time.

[HOST]: What's next in Episode 23?

[EXPERT]: Episode 23 moves from data-driven analytics to economics — how interest rates affect a company's cost of capital and valuation, how supply and demand shape pricing and market structure, how inflation distorts financial statement analysis, and which macroeconomic indicators matter for business risk assessment. It maps to Gleim Study Unit 6.3.

[HOST]: And homework?

[EXPERT]: Open Gleim and work Study Unit 6.2 MCQs. Focus on three themes: correctly classifying a scenario into one of the four analytics types, interpreting a regression equation and R-squared value, and identifying which data governance or data quality dimension a scenario is describing.

[HOST]: Perfect. Listeners, the show notes have the full analytics framework, our worked regression example, and links to the AICPA's data analytics guidance. Until next time — remember, correlation isn't causation, and we'll see you in Episode 23!
