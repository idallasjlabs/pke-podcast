# Episode 1: "Why an OT Organization Adopted ITILv4 — And How They're Making It Stick"

[HOST]: I'm George, and welcome to the first episode of our series on service management transformation in operational technology. Today I'm joined by Dr. Matilda Reyes, an ITIL v4 Managing Professional who's led digital transformation programs across energy, logistics, and industrial services. Matilda, I have to start with what seems like a contradiction — why would a battery energy storage company, an OT organization dealing with physical assets, adopt what most people think of as an IT framework?

[EXPERT]: [laughs] George, that's exactly the fifty-million-dollar question that executives are asking. And you're right to call it a contradiction on the surface. I worked with a global services organization that operates battery energy storage systems — BESS — and they were grappling with this exact paradox. They're world-class at operational technology. They commission massive grid-scale battery systems, they manage energy delivery, they have field teams crawling around in substations. But their customer satisfaction was stuck, their SLA performance was inconsistent, and every time they tried to scale, heroic individuals were burning out keeping things running.

[HOST]: So what changed their mind? What made them look at ITIL and think "this could work for us"?

[EXPERT]: It wasn't ITIL they fell in love with, George. It was the promise of predictable service delivery. [pauses] Think about it this way — when you're managing a twenty-year service agreement for a battery storage system, you're not just selling hardware. You're selling uptime. You're selling response times. You're selling the confidence that when the grid needs that energy, it'll be there. That's a managed service, whether the underlying technology is servers or batteries.

[HOST]: That makes sense, but I imagine there was pushback. I mean, if I'm a field engineer who's been maintaining power systems for twenty years, and someone comes along talking about "IT frameworks"...

[EXPERT]: [laughs] Oh, the resistance was real and it was justified. Three forms of resistance, actually, and each one had to be addressed head-on. The first was exactly what you said — "We're not IT, we're OT. This framework isn't for us." And you know what? They were absolutely right about being OT. The mistake was thinking that disqualified them from service management.

[HOST]: How do you reframe that? Because on the surface, it does seem like ITIL is designed for IT departments.

[EXPERT]: Here's the reframe that worked: ITIL stands for Information Technology Infrastructure Library, but that's just historical naming. [pauses] The framework has evolved through four major revisions to cover any organization that delivers managed services using people, processes, technology, and partners. Field hospitals use it. Logistics companies use it. Energy operators use it. The question isn't "are you an IT department?" The question is "do you deliver managed services to paying customers under contractual obligations?" And for this BESS organization, the answer was absolutely yes.

[HOST]: What were the other forms of resistance?

[EXPERT]: The second was the experience objection — "I've led service organizations for twenty-plus years, why do I need this?" And that deserved a genuinely respectful response. [pauses] These leaders already know what good service looks like. What ITIL provides is a way to make their hard-won knowledge transferable, auditable, and scalable beyond what any individual can personally hold. The question I ask experienced leaders is: "What happens to service quality when you're not personally available?" ITIL is the answer to that question.

[HOST]: And the third form of resistance?

[EXPERT]: The most dangerous one — performative compliance. "Leadership asked for a framework, so I'll say the right words but not actually change how I work." This is invisible resistance that produces the appearance of progress while preserving the status quo. And it ultimately fails the customers who are counting on real change.

[HOST]: How do you address that structurally?

[EXPERT]: You make adoption measurable and tie it to customer outcomes. [pauses] If a team owns Incident Management, their mean time to repair, first-contact resolution rate, and SLA breach rate should be on a dashboard visible to leadership. You create customer feedback loops that bypass internal reporting — CSAT surveys, NPS scores. You recognize early adopters who show real results. The goal isn't to police compliance, it's to make genuine adoption easier and more rewarding than theater.

[HOST]: Let's talk about the actual transformation. What did this organization's structure look like before and after?

[EXPERT]: They went through a significant reorganization as part of this program. Originally, they had a more traditional structure, but the post-ITIL version has five clear divisions. [pauses] Program Management and Strategy became a new top-level function covering strategic projects and business analysis. Global Asset Intelligence got elevated from a small team to a major division with four sub-teams. Service Engineering covers costs, risk, and what they call their Field Services Center of Excellence. Regional Operations handles Americas, Europe, and APAC territories. And Sales Support covers deal support and offer design.

[HOST]: That sounds like a pretty major restructure. How did they measure whether it was working?

[EXPERT]: They did something brilliant — an ITILv4 coverage audit. [pauses] They mapped all thirty-four ITIL practices against their organizational teams to identify ownership gaps. Before the restructure, they had seventy-nine percent coverage — twenty-seven out of thirty-four practices had a clear primary owner. After the restructure, they jumped to eighty-five percent — twenty-nine out of thirty-four practices covered.

[HOST]: What were the big gaps they closed?

[EXPERT]: Architecture Management was huge — that closed their most significant governance gap. Project Management got assigned to the new Program Management and Strategy function. And they clarified some ambiguous areas like Obsolescence Management, which went to their Costs and Risk team. [pauses] But George, here's what's important — this wasn't about checking boxes. Each of these practices directly impacts customer experience.

[HOST]: Can you give me a concrete example of how that works?

[EXPERT]: Absolutely. Take Problem Management. [pauses] In most field service organizations, critical knowledge lives in individuals — the engineer who knows why a particular site always throws a certain alarm, the analyst who remembers the fix for a specific failure mode. When those people leave or retire, the organization regresses. ITIL Problem Management creates what's called a Known Error Database — documented problems and their resolutions that belong to the organization, not to any individual. Every technician dispatched to a site benefits from the experience of every technician who visited before them.

[HOST]: That's fascinating. So you're essentially turning tribal knowledge into organizational assets.

[EXPERT]: Exactly! And that directly reduces mean time to repair and increases first-time fix rates. [pauses] But it goes deeper than that. This organization operates under Long-Term Service Agreements — LTSAs — with specific performance commitments. Without formal Service Level Management, those commitments get negotiated by one team and delivered by another, with no single owner tracking performance end-to-end. ITIL creates a continuous feedback loop where commitments are set, performance is measured, breaches trigger escalation, and improvement actions are tracked to closure.

[HOST]: I'm starting to see how this connects to customer satisfaction. But let me push back on something — isn't this just adding bureaucracy? More processes, more documentation, more overhead?

[EXPERT]: [laughs] That's exactly the wrong way to think about it, George. And it's a common misconception. The shift they made was from reactive heroics to predictive systems. [pauses] Without a formal framework, service organizations default to brilliant individuals working extraordinary hours to keep things running. Heroics aren't scalable, aren't repeatable, and are invisible to the customer. ITIL replaces heroics with systems.

[HOST]: Give me an example of what that looks like in practice.

[EXPERT]: Incident Management. Every fault has a defined owner, an escalation path, and a resolution clock. Monitoring and Event Management detects BESS anomalies before the customer notices them. [pauses] Change Management means that every update to their AWS infrastructure, their monitoring platforms like Nispera and Mosaic, their customer portal — all of that gets assessed, authorized, tested, and deployed with rollback plans in place. No more "oops, the update broke customer visibility" situations.

[HOST]: So the customer sees a fundamentally different organization.

[EXPERT]: Exactly. Faster incident resolution, fewer repeat failures, proactive communication about planned maintenance, transparent SLA reporting, a self-service portal that actually works, and a field team that arrives knowing the site history. [pauses] That's not marginal improvement, George. That's the difference between a vendor and a partner.

[HOST]: Now I want to dig into something you mentioned earlier — this idea of "one degree of separation from the customer." What does that mean operationally?

[EXPERT]: It's a foundational operating principle. Every member of the organization must be at most one degree of separation from paying customers. [pauses] First degree means you're directly serving the customer — in the field, on a call, resolving an incident. One degree means you're directly enabling someone who is serving the customer — building the tools they use, managing the infrastructure they depend on, analyzing the data that informs their decisions.

[HOST]: And more than one degree?

[EXPERT]: That's where organizations accumulate overhead, slow decision-making, and lose sight of why they exist. [pauses] Every role should be able to complete this sentence: "I am one degree from the customer because I directly enable this specific team or person who does this specific customer-facing activity."

[HOST]: That's a powerful filter. But what about internal dependencies? Don't teams need to serve each other sometimes?

[EXPERT]: Great question. This organization deliberately doesn't use the concept of "internal customers." [pauses] The risk of internal customer thinking is that it creates internal service hierarchies and a culture where teams optimize for internal satisfaction rather than external outcomes. Instead, when teams depend on each other, those dependencies are governed by Operational Level Agreements — OLAs — internal commitments that exist solely to enable the delivery of external SLAs.

[HOST]: So it's one paying customer, one team serving them, with internal coordination but not internal customer relationships.

[EXPERT]: Exactly. SLAs face outward to real customers. OLAs coordinate inward between colleagues on the same team working toward the same goal.

[HOST]: Let me ask about something practical — how do you actually map these dependencies and responsibilities?

[EXPERT]: One of the most critical gaps they identified was the absence of what they call an artefact and dependency register. [pauses] What does each team produce? What do other teams depend on from them? What inputs do they need from others to do their work? Without this map, dependencies are invisible until they break.

[HOST]: Can you give me an example of what that looks like?

[EXPERT]: Sure. The Digital Service Center produces KPI dashboards, alarm management rules, and compliance records. The Field Service Operations teams need those dashboards to prioritize site visits. But the Digital Service Center depends on clean data from the Regional Operations teams. [pauses] If Regional Operations doesn't maintain accurate site condition data, the dashboards are wrong, field teams get misdirected, and customer SLAs get breached. The artefact register makes those dependencies visible and manageable.

[HOST]: This all sounds great in theory, but I have to ask — what about the people who've been doing this work for decades? How do you get buy-in from someone who's been successfully managing field operations for twenty years?

[EXPERT]: [pauses] You acknowledge that their experience is an asset, not an obstacle. A leader with twenty years of experience has internalized thousands of decisions about how to handle incidents, escalate problems, and communicate with customers. ITIL doesn't replace those decisions — it externalizes them into processes that the entire organization can follow consistently, even when that leader isn't in the room.

[HOST]: So it's about scaling expertise, not replacing it.

[EXPERT]: Exactly. And it creates the paper trail that customers, auditors, and regulators increasingly require. [pauses] But here's the key — you have to make this transition measurable and rewarding. Early adopters who embrace the change and show results should be visible champions. You create momentum through success stories, not through mandates.

[HOST]: What does success look like for an organization going through this transformation?

[EXPERT]: Concretely? They moved from seventy-nine percent to eighty-five percent practice coverage. But the real success is what customers experience — predictable service delivery, proactive communication, faster resolution times, and the confidence that their energy storage systems will be there when the grid needs them. [pauses] The ultimate measure is whether customers see you as a vendor who fixes things when they break, or as a partner who prevents them from breaking in the first place.

[HOST]: Before we wrap up, what are the key action items for listeners who think their organization might benefit from this approach?

[EXPERT]: Four critical actions, George. First, map every role in your organization to the one degree of separation test. Can each person complete the sentence "I directly enable this person or team who does this customer-facing activity"? [pauses] Second, audit your own ITIL coverage — take the thirty-four practices and check which have a named primary owner versus which are partial or unassigned. That gap score tells you where your service risk lives.

[HOST]: What's the third action?

[EXPERT]: If your organization resists service management frameworks because "we're OT, not IT," use the reframe. The question isn't what technology you operate, it's whether you deliver managed services to paying customers under contractual obligations. [pauses] And fourth, identify one heroic individual in your organization whose departure would cause a service quality regression. That's your first Knowledge Management project.

[HOST]: And the fifth action?

[EXPERT]: Commission an artefact and dependency register for your team. Document what you produce, what others depend on from you, and what you need from others to do your work. [pauses] Make those invisible dependencies visible and manageable.

[HOST]: Matilda, this has been incredibly practical and eye-opening. Any final thoughts for organizations considering this journey?

[EXPERT]: The goal isn't ITIL compliance, George. The goal is making it structurally impossible for customers to receive anything less than exceptional service. [pauses] ITIL is just the vehicle. Customer delight is the destination.

[HOST]: Dr. Matilda Reyes, thank you so much for sharing these insights on how operational technology organizations can leverage service management frameworks for customer success. I'm George, and this has been our deep dive into ITIL v4 transformation in OT environments. Until next time, keep optimizing for customer delight, not just operational efficiency.