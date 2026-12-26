# Episode 8: Activity-Based Costing and Overhead Allocation

[HOST]: Welcome back! This is our fourth and final episode in the BAR Managerial and Cost Accounting series, and Professor Reyes, I have a feeling today ties a lot of loose ends together.

[EXPERT]: It really does! [laughs] Back in Episode 6, we learned how to apply overhead using a predetermined rate — one single rate, based on direct labor hours, applied to every job. Today, we're going to ask a pointed question: what if that one single rate is quietly lying to us about what our products actually cost?

[HOST]: That sounds like a serious accusation to level at a formula.

[EXPERT]: [laughs] It's not that the formula is wrong, exactly — it's that the assumption behind it doesn't always hold. A single overhead rate based on direct labor hours assumes that overhead is consumed in direct proportion to labor hours. But think about a company that makes two products: a simple, high-volume "Standard" item, and a complex, low-volume "Custom" item that requires constant machine setups and dedicated engineering support. Does that Custom product really only consume overhead in proportion to its labor hours? Almost certainly not — it's pulling in way more setup time and engineering attention per unit.

[HOST]: So the Custom product might look artificially cheap under the old method.

[EXPERT]: Exactly — and that's the hook for today. This is what we call cost distortion, and it's the whole reason activity-based costing, or ABC, exists.

[HOST]: Let's build up to it. What exactly is ABC?

[EXPERT]: Activity-based costing identifies the distinct activities that actually consume overhead resources — things like setting up machines, running machines, or providing engineering support — and pools the costs associated with each activity into what's called an activity cost pool. Then, instead of one blanket rate, each activity pool gets its own cost driver — a measure of what causes that particular activity's cost to be incurred — and overhead gets allocated to products based on how much of each activity they actually consume.

[HOST]: So instead of one rate, you might have three or four rates, each tied to a different kind of activity.

[EXPERT]: Exactly right. And that brings us to something the exam tests directly — LO3 for today — the cost hierarchy. There are four levels. Unit-level costs vary with each individual unit produced — think machining costs, where every additional unit requires more machine time. Batch-level costs vary with the number of batches, regardless of how many units are in each batch — the classic example is machine setup costs; whether a batch has 10 units or 1,000 units, the setup cost is the same. Product-level, or product-sustaining, costs support an entire product line regardless of units or batches — engineering support and product design are good examples. And facility-level, or facility-sustaining, costs support the whole plant and can't really be traced to any specific unit, batch, or product — plant management salaries, property taxes, that kind of thing.

[HOST]: So the hierarchy goes from very granular — one unit — up to very broad — the whole facility.

[EXPERT]: Exactly, and here's the exam trap: candidates often misclassify batch-level costs as unit-level. If you see "setup costs" in a problem, your brain should immediately go to batch-level, not unit-level — because setup cost doesn't care how many units are in the batch.

[HOST]: Let's build the full worked example so this all clicks.

[EXPERT]: Let's do it properly — this covers LO1 and LO2 together. Say a manufacturer makes two products: "Standard," a high-volume item, with 8,000 units produced, and "Custom," a low-volume item, with 2,000 units produced. Total manufacturing overhead for the period is $500,000.

[HOST]: And under the old, traditional method from Episode 6, we'd apply that using one rate?

[EXPERT]: Right — let's do that first, as our baseline. The allocation base is direct labor hours. Standard uses 20,000 direct labor hours; Custom uses 5,000 direct labor hours. Total direct labor hours across both products is 25,000. Traditional overhead rate is $500,000 divided by 25,000 hours, which is $20 per direct labor hour.

[HOST]: So overhead applied to Standard is 20,000 hours times $20, and overhead applied to Custom is 5,000 hours times $20?

[EXPERT]: Exactly — Standard gets $400,000 of overhead applied, and Custom gets $100,000. Now divide by units: Standard's overhead per unit is $400,000 divided by 8,000 units, which is $50 per unit. And Custom's overhead per unit is $100,000 divided by 2,000 units — also $50 per unit.

[HOST]: Interesting — both products get exactly $50 of overhead per unit under the traditional method.

[EXPERT]: That's exactly the artifact of a single rate — when overhead is applied purely based on labor hours, and both products happen to use labor hours proportionally to their unit volume, you get the same overhead per unit regardless of how different the products actually are in terms of complexity. Now let's redo this with ABC and see what the real story is.

[HOST]: Let's do it.

[EXPERT]: We'll use three activity cost pools: Setups — a batch-level activity — costing $150,000 total. Machining — a unit-level activity — costing $250,000 total. And Engineering — a product-level activity — costing $100,000 total. Notice: $150,000 plus $250,000 plus $100,000 is $500,000 — the exact same total overhead as before. ABC doesn't create new costs; it just reallocates the existing $500,000 more precisely.

[HOST]: Good, that's an important reconciliation point. What are the cost drivers for each pool?

[EXPERT]: Setups are driven by number of setups — total of 100 setups across both products, with Standard requiring only 20 setups and Custom requiring 80 setups. Machining is driven by machine hours — 50,000 total, with Standard using 42,000 and Custom using 8,000. Engineering is driven by engineering hours — 2,000 total, with Standard using 400 and Custom using 1,600.

[HOST]: Whoa — Custom needs 80 out of 100 total setups, even though it's the low-volume product?

[EXPERT]: Exactly — and that's the whole point. Custom, because it's a specialized, lower-volume product, likely runs in many small batches, requiring frequent setups, and needs disproportionate engineering attention. That's exactly the kind of consumption pattern a single labor-hour rate completely misses.

[HOST]: Let's compute the ABC rates.

[EXPERT]: Setup rate: $150,000 divided by 100 setups, equals $1,500 per setup. Machining rate: $250,000 divided by 50,000 machine hours, equals $5 per machine hour. Engineering rate: $100,000 divided by 2,000 engineering hours, equals $50 per engineering hour.

[HOST]: Now let's allocate to each product.

[EXPERT]: For Standard: setup cost is 20 setups times $1,500, which is $30,000. Machining cost is 42,000 hours times $5, which is $210,000. Engineering cost is 400 hours times $50, which is $20,000. Total ABC overhead for Standard is $30,000 plus $210,000 plus $20,000, equals $260,000.

[HOST]: And per unit, that's $260,000 divided by 8,000 units?

[EXPERT]: Which is $32.50 per unit — quite a bit less than the $50 we got under traditional costing. Now for Custom: setup cost is 80 setups times $1,500, which is $120,000. Machining cost is 8,000 hours times $5, which is $40,000. Engineering cost is 1,600 hours times $50, which is $80,000. Total ABC overhead for Custom is $120,000 plus $40,000 plus $80,000, equals $240,000.

[HOST]: And per unit for Custom — $240,000 divided by 2,000 units?

[EXPERT]: That's $120 per unit. Compare that to the $50 per unit we got under the traditional method — Custom's true overhead cost is more than double what traditional costing suggested.

[HOST]: Let's check the grand total ties out. $260,000 plus $240,000?

[EXPERT]: Equals $500,000 — exactly matching our original total overhead. So nothing was created or destroyed; the entire pie was just sliced differently. The traditional method sliced it evenly at $50 per unit for both products. ABC reveals that Standard was actually only consuming $32.50 per unit of overhead resources, while Custom was consuming $120 per unit.

[HOST]: So under the old method, Standard was over-costed by $17.50 per unit, and Custom was under-costed by $70 per unit.

[EXPERT]: Exactly right, and think about the business implications. If this company was pricing based on the traditional $50-per-unit overhead figure, they were likely overpricing their simple, high-volume Standard product — potentially losing sales to competitors — while dramatically underpricing the Custom product, potentially losing money on every custom order without realizing it.

[HOST]: That's a striking illustration. Let's practice with an MCQ.

[EXPERT]: Let's do it.

[HOST]: "A company uses activity-based costing with a machine setup activity cost pool of $180,000 and a total of 60 setups during the period. Product X required 45 setups, and Product Y required 15 setups. How much setup cost should be allocated to Product Y?" Choices: A) $45,000, B) $135,000, C) $60,000, D) $180,000.

[EXPERT]: Let's work it. First, find the setup rate: $180,000 divided by 60 total setups, equals $3,000 per setup. Then allocate to Product Y based on its 15 setups: 15 times $3,000, equals $45,000. The answer is A.

[HOST]: Let's eliminate the rest.

[EXPERT]: Option B, $135,000 — that's what you'd get if you mistakenly allocated Product X's 45 setups worth of cost to Product Y instead — a classic mix-up of which product's driver quantity you're using. Option C, $60,000 — that doesn't map to a clean formula error with a simple driver multiplication, but it's a plausible distractor magnitude near the correct scale, designed to catch candidates who aren't computing carefully. Option D, $180,000 — that's the *entire* cost pool, which would be the error of forgetting to allocate proportionally at all and just assigning the whole pool to one product.

[HOST]: So again — compute the rate first, then multiply by the product's specific driver quantity. Don't skip straight to guessing.

[EXPERT]: Exactly the discipline that serves you well across this whole study unit.

[HOST]: Before we wrap up entirely, let's talk about LO4 — when is ABC actually worth it? It seems like a lot more work than the traditional method.

[EXPERT]: It is more work, and that's a real tradeoff companies weigh. ABC is most decision-useful when overhead is a large proportion of total product cost — if overhead is tiny, a distortion in how you allocate it barely matters. It's also most useful when a company makes a diverse mix of products with very different consumption patterns — high volume versus low volume, simple versus complex, standardized versus customized. And it's most useful when management already suspects the traditional method is distorting decisions — for example, if a "profitable" product keeps losing bids to competitors, or an "unprofitable" product keeps winning them, that's a signal the cost data might be wrong, not the sales team.

[HOST]: That's a great practical checklist. Let's wrap up the whole series. What are the absolute must-knows from today?

[EXPERT]: Four things. First: activity-based costing assigns overhead using multiple cost drivers tied to specific activities, rather than one blanket rate — but the total overhead allocated stays the same; only the distribution across products changes. Second: traditional single-rate costing tends to over-cost high-volume, simple products and under-cost low-volume, complex products, because it ignores batch-level and product-level cost drivers. Third: the cost hierarchy has four levels — unit, batch, product, and facility — and you classify a cost by asking what causes it to be incurred, not by how big the dollar amount is. Fourth: ABC is most decision-useful when overhead is a large share of total cost, products are diverse in volume and complexity, and there's evidence the traditional method might be distorting pricing or profitability decisions.

[HOST]: And that wraps up our BAR Managerial and Cost Accounting series — cost behavior and break-even in Episode 5, job order and process costing in Episode 6, standard costing and variances in Episode 7, and activity-based costing today. What's coming up next for our listeners?

[EXPERT]: We're moving into an entirely new area — Series 3 begins with Episode 9, Capital Budgeting: net present value, internal rate of return, and the payback method. We shift gears from "what does it cost to make something today" to "should we invest in this long-term project at all." Completely different set of tools, and just as heavily tested.

[HOST]: Exciting. And before we go — homework for this episode?

[EXPERT]: Open Gleim and work through Study Unit 2.4 MCQs. Focus on three things: classifying costs into the correct cost hierarchy level, computing activity-based costing rates and allocating overhead to specific products, and comparing ABC results to traditional costing to explain the direction and cause of any cost distortion.

[HOST]: Great advice, and congratulations to everyone who's made it through the full managerial and cost accounting series with us. Listeners, the show notes have the full traditional-versus-ABC comparison table from today, the cost hierarchy reference, and links to the Gleim study unit. Until next time — remember, ABC doesn't change the total pie, it changes how fairly the pie gets sliced. See you in Episode 9!
