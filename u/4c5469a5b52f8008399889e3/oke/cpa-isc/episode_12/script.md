# Episode 12: Testing IT Controls — Design vs. Operating Effectiveness

[HOST]: Welcome back to CPA ISC Prep, the podcast that gets you exam-ready for the Information Systems and Controls Discipline section. I'm your host, and with me as always is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years in the field, now full-time helping candidates crush the ISC section. Matilda, welcome back.

[EXPERT]: Great to be here! [laughs] And this is a fun one, because today we close out a four-episode arc. Episodes nine, ten, and eleven, we built up this whole world of IT controls — general controls, application controls, segregation of duties. Today we answer the question everybody's been quietly wondering.

[HOST]: Which is?

[EXPERT]: Okay, great, we know these controls exist. So what? How does an auditor actually prove any of it works?

[HOST]: That is the exact question I wanted to ask. So let's open with a scenario, because I think this one's going to sting a little.

[EXPERT]: [laughs] Go for it.

[HOST]: Picture a company with a beautiful, professionally written policy: "Access rights shall be reviewed by department managers on a quarterly basis." It's in the handbook. It's in the control matrix. It's got a nice flowchart. Looks great.

[EXPERT]: I can already tell you where this is going.

[HOST]: The auditor shows up and says, "Great, can I see the sign-off from last quarter's review?" And... nothing. No email, no signed form, no ticket in the system. Nobody can produce evidence it actually happened.

[EXPERT]: [sighs] And that, right there, is the entire lesson for today in one sentence. The control was well-designed. On paper, if that review had happened, it absolutely would have caught inappropriate access. But it didn't happen. And that gap — between a control that's designed to work and a control that actually operated — that's what we're spending the whole episode on.

[HOST]: So before we go further — quick reminder for anyone catching up. Episode nine was IT general controls, the four categories: access, change management, program development, computer operations. Episode ten was application controls — input, processing, output. Episode eleven was segregation of duties, toxic combinations, compensating controls. All of that was about *what* the controls are.

[EXPERT]: Right. And today is entirely about *how* — how does an auditor actually gather evidence and reach a conclusion about whether these controls can be relied on. This maps to Gleim Study Unit 3.4, and it's genuinely one of the higher-yield topics in the whole ISC section because it's conceptual, not just memorization — the exam loves to test your judgment here.

[HOST]: Okay, let's start with the big distinction. Design versus operating effectiveness. Break it down for me.

[EXPERT]: So, testing **design effectiveness** means asking one specific question: if this control were operated exactly as it's supposed to be, would it actually prevent or detect a material misstatement? In other words — is the control well-designed to address the risk it's aimed at? You're evaluating the *blueprint*, not whether anyone actually built the house.

[HOST]: So that's a hypothetical? "If this ran perfectly, would it work?"

[EXPERT]: Exactly. Now, testing **operating effectiveness** is the second question: did the control actually operate as designed, consistently, throughout the period under audit? Did it actually happen — not once, not sometimes — every time it was supposed to, the way it was supposed to?

[HOST]: So going back to our access review example — the design was fine. A quarterly manager review, if performed, would catch someone who transferred departments and kept old access. The design would work.

[EXPERT]: Right, the design passes. But the operation fails, because nobody can prove it ran. [pauses] And here's the thing the exam wants you to really lock in: you always test design *first*, because a control that operates perfectly but was badly designed to begin with is still a bad control. Think about it — if the "access review" policy only required managers to check for terminated employees but completely ignored role changes, you could perform that review flawlessly every single quarter, exactly as written, and it would still miss someone who moved from accounts payable to treasury and kept both sets of access.

[HOST]: Oh, that's a great example. Perfect execution of a flawed design is still a flawed control.

[EXPERT]: Exactly. Design asks "could it work." Operation asks "did it work." You need a "yes" on both before you can rely on the control. Memory framing for the exam: Design — could it work. Operation — did it work.

[HOST]: Okay, I love that. "Could it, did it." Now — how does an auditor actually gather the evidence to answer those two questions? What are the actual procedures?

[EXPERT]: There are four, and this is a must-know list. In order from weakest evidence to strongest: inquiry, observation, inspection, and reperformance.

[HOST]: Let's take them one at a time. Inquiry first?

[EXPERT]: Inquiry is simply asking client personnel about the control. "Do you review access quarterly?" "Yes, we do." [pauses] And here's the critical exam point: inquiry alone is the *weakest* form of evidence. Why? Because people can be wrong, forgetful, or — worst case — dishonest. The exam wants you to remember that inquiry must always be corroborated by other procedures. You never rely on inquiry alone to conclude a control is operating effectively.

[HOST]: So if the auditor just asks "did you do the review?" and the manager says "yep," that's not enough on its own.

[EXPERT]: Not even close. Next is observation — the auditor actually watches the control being performed. Say, watching an employee process a batch job or watching someone perform a reconciliation. [pauses] This is stronger than inquiry, because you're seeing it with your own eyes. But it has a real limitation: it's a snapshot. You only know the control worked at that one moment, for that one instance. And there's something called the "observer effect" — people tend to perform more carefully when they know they're being watched. So observation might show you a best-case version of the control, not necessarily how it runs on a random Tuesday when the auditor isn't in the room.

[HOST]: [laughs] Right, nobody skips a step in the process when the auditor's standing over their shoulder.

[EXPERT]: Exactly. Third: inspection. This is examining documents, records, or system configurations that provide evidence the control operated — access review sign-off forms, change management tickets, system-generated logs. This is stronger than inquiry or observation because it's not dependent on a person's word or a single moment in time — you can inspect evidence covering the whole period. For IT controls specifically, this is huge, because a lot of what auditors inspect is system-generated: audit logs, configuration reports, automated timestamps.

[HOST]: And the fourth one — reperformance?

[EXPERT]: Reperformance is the strongest form of evidence, full stop. The auditor independently re-executes the control themselves to see if it produces the same result the client got. Reperforming a bank reconciliation. Re-running an access rights query against the system to independently verify who actually has access, rather than just trusting the client's report. [pauses] Reperformance is powerful because you're not trusting anyone's word, anyone's memory, or a static document — you're generating independent evidence yourself.

[HOST]: So to rank them: inquiry weakest, then observation, then inspection, then reperformance strongest.

[EXPERT]: Exactly right. And one IT-specific wrinkle worth knowing: for IT controls, auditors increasingly use what's called Computer-Assisted Audit Techniques, or CAATs — data analytics tools that let the auditor inspect entire system logs and reperform automated controls at scale, across the full population of transactions, instead of just a handful of samples. It's a modern extension of inspection and reperformance, supercharged by data analytics.

[HOST]: That's a great segue, actually, because I want to ask about sampling. If a control like an access review or a daily automated check runs constantly, the auditor obviously can't test every single instance of everything, right?

[EXPERT]: Right, and this is where the exam gets genuinely clever, because the sampling approach depends on *how often* the control runs and *whether it's automated or manual*. Let's split it into cases. [pauses] Case one: a control that operates frequently — say, a daily edit check performed by a person, or a daily manual reconciliation. Because it runs so many times over the period, the auditor typically pulls a representative sample spread across the period — maybe twenty-five instances scattered across the year, not clustered in one month.

[HOST]: Makes sense — you want coverage across the whole period, not just one snapshot.

[EXPERT]: Exactly. Case two: a control that operates infrequently — like our quarterly access review. Since it only happens four times a year, the population is small enough that auditors may test all, or nearly all, of the instances. If there are only four reviews in the whole year, why would you sample two and call it a day? Test all four.

[HOST]: Okay, that logic tracks — sample size scales with how big the population is.

[EXPERT]: Now here's the nuance that really separates the candidates who get this from the candidates who don't — case three: automated application controls. Remember from Episode ten, things like a three-way match or an automated edit check built into the system. Because the exact same programmed logic runs on every single transaction — it's not a human doing something slightly differently each time — the auditor often only needs to test that control *once*.

[HOST]: Once? For the whole year?

[EXPERT]: Once — with one massive caveat. The auditor must also confirm, through the IT general controls we covered in Episode nine, specifically change management, that the program has *not changed* since that one test. If change management is solid — every program change requires approval, testing, and documented authorization — then the auditor can reasonably conclude the control that was tested on day one is still the same control running on day three hundred and sixty-five. But if change management is weak or nonexistent, that "test once" logic completely falls apart, because you have no assurance the program logic hasn't been silently altered.

[HOST]: Oh, that's the callback to the ITGC foundation from Episode nine, isn't it? The whole "ITGCs are the foundation everything else sits on" idea.

[EXPERT]: Exactly — this is the payoff of that whole framing. Automated controls get the efficient "test once" treatment, but only because they're propped up by reliable change management. Weak ITGCs mean you can't trust that shortcut, and you're back to testing more extensively. [pauses] Compare that to manual controls, or what we call IT-dependent manual controls — controls where a person uses a system-generated report but still has to exercise judgment, like reviewing an exception report and deciding what to do about it. Because a human is involved every single time, and humans are inconsistent, the auditor has to sample across the period, every time. You never get the "test once" shortcut for anything involving meaningful human judgment on each iteration.

[HOST]: So the exam rule of thumb: automated equals test once plus confirm no unauthorized change. Manual or IT-dependent manual equals sample across the period.

[EXPERT]: That's exactly the rule, and if you remember one sentence from this whole episode, make it that one.

[HOST]: Perfect. Now let's talk about what happens when testing turns up a problem. How does an auditor actually classify a control failure?

[EXPERT]: This is the other half of today's episode, and it's a direct extension of something we touched on back in Episode nine, so let's go deeper here since this is genuinely one of the most-tested classification frameworks in the ISC section. There are three severity levels: control deficiency, significant deficiency, and material weakness.

[HOST]: Let's start at the bottom — control deficiency.

[EXPERT]: A **control deficiency** exists when the design or operation of a control does not allow management or employees, in the normal course of performing their assigned functions, to prevent, or detect and correct, misstatements on a timely basis. [pauses] And there are two flavors. A **design deficiency** — a necessary control is missing entirely, or an existing control is inadequately designed, even if it operated exactly as intended. That's our earlier example — the access review policy that only checks for terminations but ignores role changes. An **operating deficiency** — the control is properly designed, but it doesn't operate as designed, or the person performing it doesn't have the necessary authority or competence to perform it effectively. That's our opening scenario — well-designed review, never actually performed.

[HOST]: Got it. So every deficiency traces back to one of those two root causes — bad design, or bad execution of a good design.

[EXPERT]: Exactly. Now, not every deficiency is equally serious, which is why we have two more tiers. A **significant deficiency** is a deficiency, or combination of deficiencies, in internal control that is less severe than a material weakness, yet important enough to merit the attention of those charged with governance — think audit committee, board of directors.

[HOST]: So it's serious, but it doesn't rise to the top tier?

[EXPERT]: Right — it's the "yellow flag" tier. And then the top tier: a **material weakness** is a deficiency, or combination of deficiencies, such that there is a reasonable possibility that a material misstatement of the entity's financial statements will not be prevented, or detected and corrected, on a timely basis.

[HOST]: "Reasonable possibility" — that phrase is doing a lot of work there.

[EXPERT]: It really is, and it's the exact phrase the exam wants you to recognize. That "reasonable possibility of an undetected material misstatement" threshold is what separates a material weakness from a significant deficiency. [pauses] And for citations — because the exam does test which standard governs which entity type — for issuers, public companies under an integrated audit, this classification framework comes from PCAOB Auditing Standard 2201, the same integrated-audit standard we referenced back in Episode nine for evaluating ITGCs. For nonissuers, private companies, the governing standard is AU-C Section 265, Communicating Internal Control Related Matters Identified in an Audit. Different citation depending on issuer status, same underlying three-tier framework.

[HOST]: Let's put this together with an MCQ, because I think this is exactly the kind of scenario the exam would throw at us.

[EXPERT]: Let's do it.

[HOST]: Okay, here's the question. "During the audit of a nonissuer, the auditor learns that the company's policy requires a quarterly review of user access rights by department managers. The auditor requests evidence of the review performed for the second and third quarters of the year and finds that no review was documented or performed for either quarter, although the review was performed and documented for the first and fourth quarters. Which of the following best describes this finding? A) A design deficiency, because the access review policy does not address deprovisioning. B) An operating deficiency, because a properly designed control was not consistently performed. C) Not a deficiency, because the review was performed in two of the four quarters. D) A material weakness, because any missed access review is, by definition, a reasonable possibility of material misstatement."

[EXPERT]: Great, let's eliminate. [pauses] Option A — a design deficiency about deprovisioning. Nothing in the facts says anything about deprovisioning being missing from the policy — the policy calls for quarterly review, and the review clearly can be performed, since it *was* performed twice. This is about execution, not design. Eliminate A. [pauses] Option C — "not a deficiency because it happened twice out of four." That's tempting if you're being generous, but no — the whole point of an operating effectiveness test is consistency throughout the period. Missing two full quarters means the control did not operate as designed for half the year. That's absolutely a deficiency. Eliminate C. [pauses] Option D — automatically a material weakness. This is the classic overreach trap. Not every deficiency, not even every ITGC-related deficiency, automatically rises to material weakness. You'd need facts showing a reasonable possibility of an actual undetected material misstatement — things like evidence that inappropriate access was actually used, or that the missing reviews correlate with actual unauthorized transactions. The facts here don't establish that. Eliminate D. [pauses] That leaves B — an operating deficiency, because a properly designed control was not consistently performed. The design is fine — a quarterly review, if performed every time, would work. But it wasn't performed for half the year. That's a textbook operating deficiency.

[HOST]: And notice — the question never even tells us whether this bumps up to significant deficiency or material weakness. It's just testing whether we can correctly identify the *type* of deficiency first.

[EXPERT]: Exactly, and that's realistic — on the actual exam, a lot of questions stop right at "is this a deficiency, and is it design or operating," because that's the foundational judgment call. The severity escalation to significant deficiency or material weakness usually comes with additional facts, like dollar exposure or whether harm actually occurred.

[HOST]: This has been such a satisfying episode, because it really ties a bow on the whole sub-series. Can we do a full recap of where we've been the last four episodes?

[EXPERT]: I'd love to. [pauses] Episode nine gave us the four ITGC categories — access to programs and data, change management, program development, and computer operations — the foundation that every automated control depends on. Episode ten built application controls on top of that foundation — input, processing, and output controls that actually touch the transactions. Episode eleven added segregation of duties as the discipline running through both — making sure no single person controls too much of a process, and knowing how to spot toxic combinations and compensating controls. And today, Episode twelve, gave us the testing methodology that ties the entire arc together — how do you actually know any of this is real? Test design first, then operation, using inquiry, observation, inspection, and reperformance — weakest to strongest — apply the right sampling logic depending on whether a control is automated or manual, and then classify what you find as a deficiency, significant deficiency, or material weakness.

[HOST]: It really is a complete story — what the controls are, and how you prove they work.

[EXPERT]: That's exactly it. You cannot rely on any control, automated or manual, until you've tested both whether it's designed to address the risk and whether it actually ran the way it was supposed to, with the right evidence and the right sample.

[HOST]: So what's next? We're moving into a whole new series after this, right?

[EXPERT]: We are — Series four. Episode thirteen kicks off "Information Security Fundamentals: The CIA Triad and Threat Landscape," which maps to Gleim Study Unit 4.1. We're going to dig into the CIA triad — confidentiality, integrity, and availability, the three pillars that basically every security control exists to protect — and then we'll map out the modern threat landscape, the types of threat actors and attack vectors the exam expects you to recognize. It's a great next step, because everything we just covered about testing controls applies directly to the security controls we're about to introduce.

[HOST]: Can't wait. Before we let our listeners go — homework?

[EXPERT]: Absolutely. Open up Gleim and work through Study Unit 3.4 MCQs. Focus on four things: first, distinguishing design effectiveness from operating effectiveness in a scenario; second, correctly identifying which of the four test procedures is being described, and ranking them by evidence strength; third, applying the right sampling logic — automated controls get tested once plus confirmation of no unauthorized program change, manual and IT-dependent manual controls get sampled across the period; and fourth, classifying deficiencies correctly — deficiency, significant deficiency, or material weakness, using that "reasonable possibility" threshold for material weakness.

[HOST]: Perfect send-off for the sub-series. And listeners — the show notes have the comparison table for the four test procedures, the deficiency classification framework, and links to the PCAOB and AICPA standards we cited today. Matilda, thank you as always.

[EXPERT]: My pleasure! [laughs] See everyone in Episode thirteen — we're talking about the CIA triad next, and it's a great one.

[HOST]: Until then — keep grinding through those MCQs, and remember: design asks "could it," operation asks "did it." See you next time!
