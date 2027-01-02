# Episode 23: Emerging Technology — AI, Blockchain, and RPA in Business Processes

[HOST]: Welcome back to CPA ISC Prep, the podcast built to be your study companion for the Information Systems and Controls Discipline section of the CPA exam. That's the Certified Public Accountant exam, and ISC is short for Information Systems and Controls. I'm your host, and back with me again is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, now helping candidates like you get across the ISC finish line. Matilda, welcome back.

[EXPERT]: Great to be here! [laughs] We are deep in the home stretch now — this is Series 6, and today's episode is one candidates tend to either love or completely freeze up on, because it sounds futuristic. But I promise you, by the end of this, it's going to feel just as concrete as everything else we've covered.

[HOST]: Perfect segue, actually, because last episode — Episode 22 — we talked about data analytics and continuous auditing and continuous monitoring. And I remember you said something that stuck with me: that a lot of those analytics engines are quietly running on AI and machine learning under the hood.

[EXPERT]: Exactly right. Continuous monitoring dashboards that flag unusual transactions in real time? A lot of them are powered by machine learning models scoring every transaction as it comes in. So today's episode is really the natural next step — we're going to open up the hood and look at the technology itself: artificial intelligence and machine learning, blockchain, and robotic process automation. This is Gleim Study Unit 6.3 — Emerging Technology.

[HOST]: Let's set the scene the way we always do. Give me a scenario.

[EXPERT]: Alright. [pauses] Picture a controller who walks into the audit kickoff meeting and proudly announces, "Good news — we've modernized. We've got an AI tool flagging unusual journal entries, we're running intercompany transactions on a blockchain ledger, and we've got RPA bots doing our reconciliations now. We're basically automated." And then she looks at the audit team and says, "So... this should make your job easier, right?"

[HOST]: I feel like there's a trap in that question.

[EXPERT]: There's a huge trap in that question, and it's the single biggest idea in today's episode: automation doesn't eliminate audit risk. It relocates it. The risk doesn't disappear — it just moves into the model, into the ledger, and into the bot's credentials. Our job today is to figure out exactly where it moved to.

[HOST]: Okay, let's start with the AI piece, since that's probably the one most people have heard the most buzz about. Artificial intelligence, machine learning — let's define our terms first, because I think people use them interchangeably.

[EXPERT]: Good instinct, and the exam does test the distinction lightly. Artificial intelligence, or AI, is the broad idea — building systems that perform tasks that normally require human intelligence. Machine learning, or ML, is a subset of AI where the model learns patterns from data instead of being explicitly programmed with a rule for every possible scenario. So all machine learning is artificial intelligence, but not all artificial intelligence is machine learning.

[HOST]: Got it. So where does this actually show up in financial reporting and audit work?

[EXPERT]: Four big use cases you should know cold. First, anomaly and outlier detection in journal entries — the model learns what "normal" looks like across thousands of entries and flags the ones that don't fit the pattern. Second, predictive analytics for risk assessment — using historical data to predict where risk is likely to emerge, like which accounts are more prone to error or fraud. Third, natural language processing, or NLP, for contract review and document analysis — NLP lets a computer actually read and interpret human language, so instead of a human reading five hundred lease contracts, an NLP tool scans them for specific clauses. And fourth, automating repetitive audit procedures — think confirmation matching, where the system automatically matches a bank confirmation response against the general ledger balance.

[HOST]: Okay, so anomaly detection, predictive risk analytics, NLP for documents, and automating repetitive procedures. That already sounds like it would make an auditor's life a lot easier.

[EXPERT]: It does make things more efficient. But here's the nuance the exam absolutely loves to test, and it's the most important sentence in this whole episode: AI and ML outputs are audit evidence — they are not audit conclusions. [pauses] The auditor still has to evaluate them. Some of these models — especially deep learning models — are "black box" models: the model can tell you it flagged something, but it can't necessarily explain why in terms a human easily understands. That's an explainability problem, and if you can't understand why the model reached its conclusion, how do you know it's reliable?

[HOST]: So how does an auditor deal with that?

[EXPERT]: Think about it the same way you'd think about evaluating the work of a specialist, or evaluating the reliability of system-generated data — concepts you've already seen elsewhere in your studies. The auditor needs to understand the tool's inputs, its logic to the extent possible, and its limitations before they can rely on its output as audit evidence. You don't just take the AI's word for it — you test it, you look at what data trained it, and you look at whether its flags actually correlate with real issues when you sample and investigate.

[HOST]: That "evaluating a specialist" comparison really clicks for me. Same logic, just applied to a machine instead of a person.

[EXPERT]: Exactly. [pauses] And there's one more risk baked into all of this: bias. If the training data reflects historical bias — say, the model learned from years of data where certain types of transactions were under-scrutinized — the model can produce systematically skewed outputs. That's a documented, real risk with machine learning systems generally, and it's a governance and audit consideration.

[HOST]: Alright, let's shift to blockchain, because I think this is the one that sounds the most like science fiction to candidates.

[EXPERT]: [laughs] It sounds exotic, but the core concepts map cleanly onto things you already know from internal controls. Blockchain — also called distributed ledger technology, or DLT — is a decentralized, shared digital ledger where transactions are recorded across multiple participants, and once a transaction is confirmed, it's extremely difficult to alter. There are five characteristics I want you to know cold, and each one has a direct control implication.

[HOST]: Let's go through them one at a time.

[EXPERT]: First — immutability. Once recorded, a transaction is very hard to change. Now here's the nuance the exam loves: immutability is a double-edged sword. On one hand, it strengthens the evidence that a transaction actually occurred — nobody can quietly go back and edit it. On the other hand, it complicates error correction. If you make a mistake, you generally can't just delete or edit the original entry. You have to post an offsetting or reversing entry, the same way you would if you discovered an error in a traditional ledger after the books were already closed.

[HOST]: So it's not "delete and redo," it's "reverse and correct forward."

[EXPERT]: Exactly. Keep that phrase in your back pocket for the exam. Second — decentralization. No single party controls the ledger; it's maintained across a network of participants. That raises a real control question: who actually has authority and access? If nobody's centrally in charge, how do you enforce segregation of duties? That's a direct link back to Series 3.

[HOST]: Right, because segregation of duties usually assumes there's some administrator who controls who can do what.

[EXPERT]: Exactly the tension. Third — consensus mechanisms. This is how the network agrees a transaction is valid before it's added to the chain — you've probably heard "proof of work" and "proof of stake," two methods of reaching that agreement. You don't need the cryptography for the exam, just know a consensus mechanism is the validation gatekeeper before something becomes part of the permanent record.

[HOST]: Okay, gatekeeper before it's permanent. What's the fourth characteristic?

[EXPERT]: Fourth — smart contracts. These are self-executing pieces of code that automatically carry out an action when certain conditions are met — think "if payment is received, automatically release the goods in the system." Here's the control angle: because smart contracts, once deployed, are often very difficult to change, controls need to focus on the completeness and accuracy of the code logic before it ever goes live. You're doing your control testing on the front end, because there often isn't a meaningful "fix it later" option.

[HOST]: That's a big shift in mindset — normally we think of controls as ongoing, but for a smart contract it's almost entirely a pre-deployment control.

[EXPERT]: Well put. And fifth — permissioned versus permissionless, or public, blockchains. A permissionless or public blockchain is open — anyone can join, read, and write to it. A permissioned, or private, blockchain restricts who can read and who can write. In enterprise financial reporting settings, permissioned blockchains are far more common, and far more testable, because you can apply traditional access control testing to them — who's on the network, what can they do, how is that provisioned and reviewed.

[HOST]: So if an exam question describes a company using blockchain for intercompany transactions, and asks which model is more likely and more controllable — permissioned is the safer bet?

[EXPERT]: Exactly the pattern. Public, permissionless blockchains are the wild west from a control perspective — great for public cryptocurrency, much harder to audit in an enterprise context. Permissioned is what you'll see in the vast majority of exam scenarios and real enterprise deployments.

[HOST]: Okay, let's do the last piece — robotic process automation, or RPA. I feel like this one is less exotic than blockchain, but maybe just as tested.

[EXPERT]: Just as tested, if not more. RPA bots are software "robots" — they're not physical robots, just software — that mimic what a human user would do: clicking buttons, typing data, moving files between systems. They're built for rule-based, repetitive, high-volume tasks. Think data entry, or matching and reconciling large batches of transactions.

[HOST]: That sounds like a pure efficiency win. What's the catch?

[EXPERT]: Several catches, and this is where the exam gets you if you're not careful. Catch number one: bots very often run under a single generic, shared credential — a service account — rather than an individual, named user account. [pauses] If the bot does something wrong, or if someone misuses its access, you cannot trace that action back to a specific individual. That's an access control problem, and a segregation-of-duties problem, because the whole point of individual accountability is being able to say "this specific person did this specific thing."

[HOST]: So the bot itself becomes kind of an accountability black hole.

[EXPERT]: Great way to put it. Catch number two: because bots run fast and at huge volume, if the underlying logic is wrong, it doesn't create one error — it propagates that same error across thousands of transactions before a human ever notices. Catch number three, connecting back to Episode 4 and ERP systems — change management. If the underlying application or process changes, say a field gets renamed in the ERP screen the bot interacts with, the bot has to be reconfigured. If it isn't, either the bot fails outright — at least noticeable — or worse, it keeps running and silently produces incorrect results because it's clicking the wrong field without knowing it.

[HOST]: So what controls actually address all of this?

[EXPERT]: Four main controls. Change management specifically over the bot scripts — any process change needs a corresponding, documented bot update. Access controls and credential vaulting for the bot's service account, so its use is stored securely and logged even though it's shared infrastructure. Reconciliation and exception reporting, so someone reviews what the bot actually did. And periodic testing of the bot's logic against expected outcomes.

[HOST]: That's a solid list. Does any of that sound familiar from earlier in the series?

[EXPERT]: Notice something — those are the same categories you learned in Series 3 for IT General Controls: change management, access controls, computer operations. RPA doesn't need a brand-new framework — it needs the existing ITGC framework applied to a new kind of "user" that happens to be software instead of a person.

[HOST]: That's a really clean way to tie it back. So let's zoom out — what does governance look like across all three of these: AI, blockchain, RPA?

[EXPERT]: This is Learning Objective four, and it's the "so what" of the whole episode. Before adopting any emerging technology, an organization needs a formal technology governance and adoption framework: a risk assessment before deployment, a documented business case, and — critically — extending IT General Controls to cover the new technology. Change management, access controls, and computer operations don't go away for AI models, blockchain nodes, or RPA bots — they just get applied to them specifically.

[HOST]: What about when a company is using an outside vendor's AI model or joining someone else's blockchain network?

[EXPERT]: Great catch — that's vendor and third-party risk management. If you're relying on an external AI model or a blockchain network you don't fully control, you need to assess that third party's controls, the same conceptual approach as evaluating a subservice organization from our SOC engagement episodes in Series 5. Then there's ongoing monitoring — governance isn't a one-time checkbox at go-live. And all of it needs to align with the organization's overall risk appetite.

[HOST]: And you mentioned ethics and explainability earlier for AI specifically.

[EXPERT]: Right, that deserves its own callout. For AI in particular, governance needs to explicitly address ethical considerations and explainability — can the organization actually explain, to an auditor, a regulator, or a stakeholder, why the model reached the conclusions it did. If a company can't answer "why did the model flag this," that's a governance gap, not just a technical inconvenience.

[HOST]: This is a great point to test ourselves. Let's do a full multiple-choice question, CPA exam style.

[EXPERT]: Let's do it.

[HOST]: Okay, here it is. "A company implements robotic process automation bots to perform month-end account reconciliations. All bots log in using a single shared service account maintained by the IT department. Which of the following control deficiencies is most directly created by this configuration? A) Inadequate encryption of data in transit. B) Failure to establish a disaster recovery plan for the bots. C) Inability to trace reconciliation actions to an individual, undermining segregation of duties. D) Lack of a consensus mechanism to validate reconciliation entries."

[EXPERT]: Let's eliminate one at a time. [pauses] Option A — encryption of data in transit — nothing in the scenario mentions data transmission at all. Not supported by the facts. Eliminate. Option B — disaster recovery planning — a business continuity concept, unrelated to the shared-credential issue described. Eliminate. Option D — consensus mechanism — that's a blockchain concept, and this scenario is about RPA bots, not a distributed ledger. Classic exam trick: borrowing vocabulary from a different topic in the same study unit. Eliminate. That leaves C — inability to trace actions to an individual, undermining segregation of duties. That's exactly the deficiency a shared service account creates: nobody can prove which specific action was taken by which specific person.

[HOST]: Option D was designed to trip up someone who just pattern-matches on "sounds fancy and technical, must be right."

[EXPERT]: Exactly the trap. If the scenario is about RPA, and an answer choice uses blockchain-specific language, that's usually your signal to eliminate it — unless the scenario explicitly involves a ledger.

[HOST]: Let's do a quick one more, on the blockchain error-correction rule.

[EXPERT]: Sure. "A company discovers that a transaction recorded on its permissioned blockchain ledger contains an incorrect dollar amount. Which of the following is the most appropriate method to correct this error?" Choices: A) Delete the original transaction record. B) Edit the transaction's dollar amount directly in the ledger. C) Post an offsetting or reversing entry, followed by a corrected entry. D) Restore the ledger from a backup taken before the error occurred.

[HOST]: Based on what you told me about immutability... C, post the reversing entry.

[EXPERT]: Exactly right! [laughs] Because of immutability, you generally cannot delete or directly edit a confirmed blockchain transaction — that would undermine the entire point of the technology. And restoring from a backup would erase every legitimate transaction since, wildly disproportionate. The correct, controlled approach is the same one you'd use in any ledger system when you find an error after the fact: reverse it, then record it correctly.

[HOST]: "Reverse and correct forward" — I like having that phrase to hang onto.

[EXPERT]: Write that one down too. [laughs]

[HOST]: Alright, as we wrap up, let's bring it all together. What are the absolute must-knows from today?

[EXPERT]: Four things, matching our four learning objectives. First: AI and machine learning are powerful for anomaly detection, predictive risk analytics, NLP-based document review, and automating repetitive procedures — but the outputs are audit evidence, not conclusions, and the auditor must evaluate reliability, explainability, and bias risk. Second: blockchain's core characteristics — immutability, decentralization, consensus mechanisms, smart contracts, and permissioned versus permissionless — each carry a specific control implication, and error correction means reversing, not deleting. Third: RPA bots create real risk through shared credentials undermining segregation of duties, error propagation at scale, and change management failures — controlled through change management, credential vaulting, exception reporting, and periodic logic testing. And fourth: governance for any emerging technology means risk assessment, a documented business case, extended IT General Controls, vendor and third-party risk management, ongoing monitoring, and — for AI specifically — attention to ethics and explainability.

[HOST]: Great summary. What's coming up next?

[EXPERT]: Episode 24 is a big one — the final episode of the entire ISC podcast. We're doing a comprehensive review, pulling together everything across all six series: information systems fundamentals, IT infrastructure and networks, controls, security, SOC engagements, and everything we covered today on emerging technology. It maps to Gleim Study Unit 6.4, and it's your last-mile review before you sit for the exam.

[HOST]: A fitting close to the series. Before we go, Matilda — homework for our listeners?

[EXPERT]: Open Gleim and work through the Study Unit 6.3 MCQs. Focus on three things: the nuance that AI and ML outputs still require auditor evaluation, the blockchain error-correction rule — reverse, don't delete — and RPA scenarios testing segregation of duties through shared credentials. Nail those three, and Study Unit 6.3 is locked down.

[HOST]: Great advice as always. Listeners, the show notes have the comparison table for AI, blockchain, and RPA control considerations, plus the full cheat sheet and reference links for this episode. Next time, we close out the entire series with the ISC comprehensive review. Until then, keep grinding through those MCQs, and remember — automation doesn't remove risk, it relocates it. See you in Episode 24!
