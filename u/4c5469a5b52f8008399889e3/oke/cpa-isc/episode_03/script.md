# Episode 3: Systems Development Life Cycle (SDLC)

[HOST]: Welcome back to CPA ISC Prep. In Episode 1, we covered the anatomy of an information system. In Episode 2, we covered where data lives — databases, warehouses, and lakes. Today, Professor Matilda Reyes and I are tackling a question that sits underneath both of those: how does a system actually get built in the first place? I'm your host, and Matilda, this one feels like it has real horror-story potential.

[EXPERT]: [laughs] It does, honestly. Every IT disaster story you've ever heard — the system that went live and immediately broke, the "upgrade" that corrupted a year of data — almost always traces back to a breakdown somewhere in what we call the systems development life cycle, or SDLC. And this episode is a little different in structure from our first two — this is what we call a gap-fill episode. Instead of a broad overview, we're drilling into the specific distinctions that candidates most often get wrong on this topic: phase sequencing, Agile versus waterfall, and change management control details.

[HOST]: Good to know — so listeners should expect more precision, less breadth, today. Let's start with the traditional model. What is the SDLC, and what's "waterfall"?

[EXPERT]: The SDLC is a structured process for planning, building, testing, and deploying an information system. The waterfall model is the traditional, sequential approach to that process — and the name comes from the idea that progress flows in one direction, downward, like a waterfall. Each phase has to complete before the next one starts. There's no going back upstream.

[HOST]: So what are the phases, in order?

[EXPERT]: The commonly tested sequence is: planning, or feasibility — deciding whether the project is worth doing and roughly what it'll take; analysis — defining detailed requirements, what the system actually needs to do; design — both the system design and the technical design, how it will be built; development, sometimes called implementation of the code — actually building or configuring the system; testing — verifying it works correctly; deployment, or implementation — the actual go-live; and finally, maintenance — ongoing support and fixes after go-live. [pauses] Now, you'll see this broken into anywhere from five to seven named phases depending on the textbook or the Gleim materials you're using, and that's fine — the concept the exam actually tests is the sequential, linear nature of the model, not memorizing one exact phase count.

[HOST]: So even if the phase names shift slightly, the core idea is: one phase finishes, then the next begins, no skipping ahead, no going back?

[EXPERT]: Exactly right. And there's a critical control point buried in that sequence: requirements have to be signed off by the actual business users before design begins. If you start designing the system before you've nailed down what it actually needs to do, you're building on sand — and fixing a requirements gap after the system is already built is dramatically more expensive than catching it in the analysis phase.

[HOST]: That makes intuitive sense — the earlier you catch a problem, the cheaper it is to fix. So where does waterfall start to show its weaknesses?

[EXPERT]: Waterfall's big strength is documentation and predictability — you get a clear paper trail of sign-offs at each phase, which auditors actually love, because it's easy to test. But its weakness is rigidity. If the business's requirements change halfway through — and in most real organizations, they do — waterfall doesn't handle that gracefully. Users also don't see a working version of the system until very late in the process, which means major misunderstandings about what was actually needed might not surface until testing, when it's expensive to fix.

[HOST]: And that's where Agile comes in as the alternative?

[EXPERT]: Exactly. Agile is an iterative, incremental approach. Instead of one long sequential march through phases, you work in short cycles called sprints — typically one to four weeks — where a cross-functional team plans, builds, tests, and delivers a small working piece of the system. Then you get feedback, adjust, and do it again. Requirements are expected to evolve based on that feedback, rather than being frozen upfront.

[HOST]: So waterfall is "plan everything, then build," and Agile is "build a little, check in, adjust, build a little more"?

[EXPERT]: That's a great way to frame it. And here's the important nuance for ISC specifically: Agile's flexibility can create control challenges. Because Agile is less document-heavy by design and requirements shift intentionally, a CPA evaluating a company's development practices needs to understand how that company maintains adequate documentation and change control discipline even inside an iterative approach. Agile doesn't mean "no controls" — it means the controls have to be implemented differently, often built into the sprint process itself, like requiring a demo and sign-off at the end of each sprint.

[HOST]: That's an important distinction, because I could see someone assuming Agile is automatically less controlled.

[EXPERT]: Right, and that's a trap the exam might set — implying Agile equals weak controls. It's not that Agile is weaker; it's that the control activities show up in different places than they do in waterfall.

[HOST]: Let's talk about testing, because I know there's more than one kind, and I imagine the exam cares about the differences.

[EXPERT]: It absolutely does, and this is one of the most commonly confused topics in this unit. There are really three levels worth knowing. Unit testing happens at the developer level — testing individual components or modules in isolation to confirm each piece works correctly on its own. System testing, sometimes called integration testing, is more technical — verifying that all the pieces work together correctly as a whole system. [pauses] And then there's user acceptance testing, UAT — the final gate before go-live, where actual business users — not developers, not IT — test the system against real-world business scenarios to confirm it actually does what they need it to do.

[HOST]: So the progression is: does each piece work alone, unit testing; do the pieces work together, system testing; does the whole thing actually meet the business's real needs, UAT?

[EXPERT]: Exactly that progression, and UAT is the one the exam loves to isolate, because it's specifically about business validation, not technical correctness. A system can pass every unit test and every system test and still fail UAT, because it turns out it doesn't actually match what the business users needed in practice.

[HOST]: Why does that matter so much for a CPA, specifically?

[EXPERT]: Because a system that goes live without proper UAT is a control weakness with direct financial reporting consequences. If the people who will actually process transactions in that system haven't validated that it behaves correctly, errors discovered after go-live are far more costly to fix, and in the meantime, that system might be posting incorrect entries, miscalculating balances, or misclassifying transactions — directly into your financial statements.

[HOST]: Let's talk about change management controls more broadly, then, because I know that's its own tested area.

[EXPERT]: Right, and this is where a lot of the "apply" and "analyze" level exam questions live. Good change management includes: a formal change request and approval process — nobody just decides on their own to push a change; segregation of duties between the people who develop code and the people who have authority to migrate that code into the production environment; testing before deployment, including UAT where appropriate; documented approval before anything moves to production; a rollback or contingency plan in case the change causes problems; and a post-implementation review after go-live to confirm the system met its objectives and to capture lessons learned.

[HOST]: That segregation of duties point feels like the one the exam would test most directly, because it's concrete and easy to spot in a scenario.

[EXPERT]: You're reading my mind — that's exactly the classic MCQ pattern. If a scenario describes a developer who wrote the code and also has the ability to push that same code into production without anyone else's review or approval, that's a textbook segregation-of-duties weakness. The person who builds the change should not be the same person who has unilateral authority to deploy it.

[HOST]: How does that segregation actually get enforced in practice? Is it just a policy on paper, or is there a technical control behind it?

[EXPERT]: Good question, because the exam likes both angles. In practice, it's usually both. On the policy side, you have documented approval workflows — a change request has to be logged, reviewed, and formally approved by someone other than the developer before it can move forward. On the technical side, mature organizations enforce this through access controls in the deployment pipeline itself — the developer's account simply doesn't have permission to push code into the production environment, full stop. That permission is restricted to a separate release or operations team, sometimes gated through automated deployment tools that require a second approver's sign-off before the pipeline will execute. [pauses] The exam might describe either the policy failure — "no approval was documented" — or the technical failure — "the developer's account had production access" — and either one, standing alone, is enough to represent a control weakness.

[HOST]: So it's not enough to just say "we have a policy that developers shouldn't deploy their own code" — the access itself has to actually be restricted?

[EXPERT]: Exactly, and that's a subtlety worth remembering. A policy that isn't backed up by an actual access restriction is a paper control, not an operating control. Auditors test both the design of a control — does the policy exist and make sense — and the operating effectiveness of a control — was it actually followed and enforced in practice. A segregation-of-duties policy that a developer can simply route around because their account still has production access fails on operating effectiveness, even if the policy itself, on paper, looks perfectly reasonable.

[HOST]: That's a nuance I hadn't thought about — design versus operating effectiveness applies here just like it does in a traditional AUD internal control discussion.

[EXPERT]: It's the same concept, just applied to an IT change management context instead of a manual business process. That's really the throughline of this whole ISC section — you already know the control concepts from AUD; ISC is teaching you to recognize them inside a technology-specific scenario.

[HOST]: Should we test that with an MCQ?

[EXPERT]: Let's do it.

[HOST]: "A company's waterfall-based system implementation project has completed detailed requirements documentation and is now creating the system architecture and technical specifications. Which SDLC phase is the company currently in? A) Planning. B) Analysis. C) Design. D) Testing."

[EXPERT]: Let's eliminate. [pauses] Option A, planning — that's the earliest phase, feasibility and project scoping, and the question tells us requirements documentation is already complete, so we're well past planning. Eliminate. Option B, analysis — that's the phase where requirements get defined; the question explicitly says requirements documentation is already complete, so analysis is done. Eliminate. Option D, testing — that's much later, after the system has actually been built; the question describes creating architecture and technical specifications, not verifying a built system. Eliminate. That leaves C — design. Creating the system architecture and technical specifications, after requirements are locked in, is exactly the design phase.

[HOST]: That's a good one for testing whether you actually know the sequence, not just the phase names. Let's do a second one on change management.

[EXPERT]: "During a system upgrade, a single IT developer wrote the updated code, tested it themselves, and then personally migrated the code into the production environment without any independent review or approval. This scenario represents a weakness in: A) User acceptance testing. B) Segregation of duties. C) The waterfall SDLC model. D) Master data management."

[EXPERT]: Let's work through it. Option A, user acceptance testing — UAT is about business users validating the system, and while its absence is concerning, the core issue described here is that one person controlled the entire process end-to-end with no independent check. Eliminate, because the question is pointing at something more fundamental. Option C, the waterfall SDLC model — waterfall itself isn't the problem; you could have this exact same weakness in an Agile shop too. Eliminate. Option D, master data management — that's about consistency of reference data across systems, completely unrelated to this scenario. Eliminate. That leaves B — segregation of duties. One person developing, testing, and deploying their own code with no independent review is the textbook segregation-of-duties weakness in a change management context.

[HOST]: Great — and I like that option A was a legitimate near-miss, because UAT absence is a real concern here too, just not the core issue being tested.

[EXPERT]: Exactly, and that's how the exam likes to build these — multiple technically-true-ish concerns, but only one is the most precise, best answer to what's actually described.

[HOST]: Let's wrap up. What are the must-knows from today?

[EXPERT]: Three things. First: waterfall is sequential — planning, analysis, design, development, testing, implementation, maintenance — each phase completes before the next starts, and requirements sign-off happens early. Second: Agile is iterative, built around short sprints, more flexible, but still requires real controls, just implemented differently than in waterfall. Third: change management controls — approval processes, segregation of duties between developers and deployers, testing including UAT, documented migration approval, and post-implementation review — are what actually protect financial reporting integrity during a system implementation.

[HOST]: Perfect. What's coming up next?

[EXPERT]: Episode 4 — our final episode in this opening series — covers business process automation and ERP, enterprise resource planning, systems. We'll talk about how ERP systems integrate business processes end to end, the risks unique to highly automated processes, and how robotic process automation, RPA, differs from traditional system integration. That maps to Gleim Study Unit 1.4.

[HOST]: Great preview. Matilda, homework before we close out?

[EXPERT]: Work through the Gleim Study Unit 1.3 MCQs, and focus on three things: getting the waterfall phase sequence right even when the exact phase names are shuffled around, correctly distinguishing Agile from waterfall rather than assuming Agile means fewer controls, and being able to spot a segregation-of-duties weakness in a change management scenario — especially the classic "developer deploys their own code" pattern.

[HOST]: Excellent homework. Show notes have the phase-by-phase breakdown, the testing-level comparison table, and links to the NIST SDLC security guidance and the Agile practice guide we referenced today. Next time — business process automation and ERP systems, the final episode of our opening series. See you in Episode 4!
