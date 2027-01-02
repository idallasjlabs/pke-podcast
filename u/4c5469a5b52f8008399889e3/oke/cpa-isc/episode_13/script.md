# Episode 13: Information Security Fundamentals — The CIA Triad and Threat Landscape

[HOST]: Welcome back to CPA ISC Prep, the podcast that's your study companion for the Information Systems and Controls discipline section of the CPA exam. I'm your host, and joining me as always is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, who now spends her time helping candidates crush the ISC section. Matilda, welcome back.

[EXPERT]: Great to be here! [laughs] And what an episode to be here for. Last time, in Episode 12, we wrapped up Series 3 — Testing IT Controls. You should now be comfortable with design versus operating effectiveness, and how to classify control deficiencies. That was the last stop in "controls we test." Today, we shift gears entirely.

[HOST]: Right, because Episode 12 was really about method — how do you verify a control works. But today we're starting Series 4, which is Security, Confidentiality, and Privacy. So what changes?

[EXPERT]: Everything changes in terms of subject matter, but honestly, nothing changes in terms of exam strategy. [pauses] Series 4 is where the ISC section gets its teeth. We're talking about the actual security of information — not just "does a control exist," but "what are we protecting, and what are we protecting it from." And I want to open with a scenario that I use with every one of my students.

[HOST]: Let's hear it.

[EXPERT]: Picture this. It's two in the morning. A corporate controller's phone rings. It's the on-call IT manager. Every production server has a ransom note on the screen. All the financial close files — encrypted. Nobody can get into the general ledger system. And the message says: pay in cryptocurrency, or the data gets published publicly. [pauses] Now here's my question for you as the host: what exactly failed there?

[HOST]: I mean... everything? The data got locked up, and apparently it might get leaked too.

[EXPERT]: Exactly right, and that's the perfect setup for today's core concept — the CIA triad. Not the government agency — [laughs] — I promise, every cohort of students makes that joke at least once. CIA here stands for Confidentiality, Integrity, and Availability. It's the foundational model for information security, and honestly, it's the lens the ISC exam uses for almost every security scenario you'll see.

[HOST]: Okay, break down each piece for me.

[EXPERT]: Let's start with confidentiality. Confidentiality means information is accessible only to those authorized to access it. Think encryption, access controls, need-to-know restrictions. If an unauthorized party sees data they shouldn't — that's a confidentiality breach. [pauses] Next is integrity. Integrity means information is accurate, complete, and hasn't been improperly altered — whether by a malicious actor or just an accident. Think hashing, checksums, audit trails, version control. If someone tampers with a file, or a transaction gets corrupted in transit, that's an integrity violation. [pauses] And third, availability. Availability means authorized users can access the information and systems they need, when they need them. Think redundancy, backups, business continuity planning. If a system goes down and nobody can use it, that's an availability failure.

[HOST]: So back to my two a.m. ransomware call — the files got encrypted, so that's availability, since nobody can access the general ledger. But you also said data might get published, which sounds like confidentiality.

[EXPERT]: You just did in thirty seconds what takes some candidates a whole study session to internalize. [laughs] That's exactly it — and here's the exam trap. Students assume an incident only violates one leg of the triad. But ransomware, especially modern "double-extortion" ransomware, typically hits multiple legs at once. The attacker first exfiltrates — steals — a copy of the data, which threatens confidentiality if they leak it. Then they encrypt the original data in place, which is an availability failure since legitimate users can't get to it. And if the encryption process corrupts any files in a way that can't be perfectly reversed, you can even have an integrity problem layered on top.

[HOST]: So one incident, potentially all three legs of the triad. Got it. Now, before we go further — I want to nail down some vocabulary, because I think this trips people up. You used the word "threat" a minute ago. Is that the same as "risk"?

[EXPERT]: This is probably the single most commonly confused vocabulary set on the entire ISC exam, so let's be really precise. [pauses] A vulnerability is a weakness — an unpatched server, a weak password policy, an untrained employee who clicks on suspicious links. It's the crack in the wall. A threat is a potential danger — an actor or event that could exploit that vulnerability. Think of a threat actor: a cybercriminal, a piece of malware, even a natural disaster. And risk is the combination — the likelihood that a given threat will actually exploit a given vulnerability, multiplied by the impact if it does. Risk is not a synonym for threat, and it's not a synonym for vulnerability. It's the product of the two, essentially.

[HOST]: So using my earlier example — an unpatched laptop is the vulnerability, a hacker trying to exploit that unpatched software is the threat, and the risk is... what, exactly? The chance that this actually happens and how bad it would be?

[EXPERT]: Precisely. Risk is "how likely is it that this threat exploits this vulnerability, and how much damage would result." The exam loves to give you a paragraph describing all three and ask you to label each piece correctly. The classic wrong answer is calling the technical weakness itself a "threat" — remember, the weakness is the vulnerability. The threat is the thing trying to exploit the weakness.

[HOST]: Okay, that's a clean distinction. Now let's talk about who's actually doing the threatening. You mentioned threat actors — who are we talking about?

[EXPERT]: Great pivot. The exam wants you to recognize a handful of threat actor categories. First, financially motivated cybercriminals — these are the ransomware gangs, the credential thieves, people in it for money. Second, hacktivists — motivated by ideology or a cause rather than profit; think defacing a website to make a political statement. Third, nation-state or state-sponsored actors — well-resourced, often targeting critical infrastructure or intellectual property for geopolitical advantage. And fourth — and this one candidates forget — insiders. That includes malicious insiders, like a disgruntled employee who intentionally sabotages data, and negligent insiders, someone who isn't malicious at all but who, say, clicks a phishing link or misconfigures a cloud storage bucket by accident.

[HOST]: That last one is interesting — a well-meaning employee can still be a threat actor?

[EXPERT]: Absolutely, and it's an underappreciated point on the exam. A huge percentage of real-world breaches trace back to negligent insiders, not sophisticated external hackers. [pauses] Which brings us naturally to attack vectors — the methods threat actors actually use. Let's go through the big four the exam expects you to recognize. First: phishing. That's a social engineering attack using deceptive email or messaging to trick someone into revealing credentials or installing malware. Spear phishing targets a specific individual with personalized detail; whaling targets an executive specifically. Second: malware — malicious software, which includes viruses that attach to files and replicate, worms that self-propagate across networks without user action, trojans that disguise themselves as legitimate software, and spyware that covertly monitors activity.

[HOST]: And ransomware is a type of malware?

[EXPERT]: Exactly — ransomware is malware that encrypts a victim's data or systems and demands payment for restoration, usually in cryptocurrency to stay untraceable. And as we discussed, modern ransomware groups often add "double extortion" — they steal a copy of your data before encrypting it, so even if you restore from backup, they can still threaten to leak what they took. [pauses] Fourth, and this is the broadest category: social engineering generally. Phishing is technically a subset of social engineering, but the exam also tests other forms — pretexting, where an attacker fabricates a scenario to gain trust, like impersonating IT support; baiting, leaving an infected USB drive somewhere an employee will plug it in out of curiosity; and tailgating, physically following an authorized employee through a secure door. The common thread across all social engineering is that it exploits human psychology and trust, not a technical flaw in a system.

[HOST]: So malware exploits technical weaknesses, and social engineering exploits people. Makes sense. Now, let's say an organization actually gets hit — what should happen next? You mentioned an incident response plan earlier.

[EXPERT]: Right, and this is squarely in Gleim Study Unit 4.1 territory. A security incident response plan is a documented, structured approach for handling security incidents, and the exam expects you to recognize a six-phase lifecycle. Phase one: preparation — building the plan, training staff, and having tools ready before anything happens. Phase two: identification — detecting and confirming that an incident actually occurred. Phase three: containment — limiting the damage, often by isolating affected systems so the incident doesn't spread. Phase four: eradication — removing the root cause, like deleting malware or closing the vulnerability that was exploited. Phase five: recovery — restoring systems to normal operation, often from clean backups, and monitoring closely for recurrence. And phase six: lessons learned — a post-incident review to improve the plan for next time.

[HOST]: Preparation, identification, containment, eradication, recovery, lessons learned. That's a clean sequence.

[EXPERT]: And the exam will often describe an action and ask which phase it belongs to. A classic trap: isolating an infected server from the network — that sounds like it could be "eradication" because you're stopping the malware, but it's actually containment. You haven't removed the malware yet; you've just stopped it from spreading. Eradication is the actual removal step that comes after.

[HOST]: Good distinction. Alright, let's put this all together with some practice questions. I'll read, you walk me through the logic.

[EXPERT]: Let's do it.

[HOST]: Okay, first one. "A company's IT department discovers that a server has not been patched in eighteen months, leaving it susceptible to a known exploit. In terms of information security terminology, the unpatched server itself represents which of the following? A) A threat. B) A vulnerability. C) A risk. D) An incident."

[EXPERT]: Let's eliminate. [pauses] Option A, a threat — a threat is the potential danger or actor that could exploit a weakness, not the weakness itself. So the unpatched server isn't the threat; it's what could be exploited. Eliminate A. Option C, a risk — risk is the likelihood and impact of a threat exploiting a vulnerability; the question hasn't given us any likelihood or impact information, just the weakness itself. Eliminate C. Option D, an incident — an incident is an actual event that has occurred; nothing here says the server was actually breached, just that it's unpatched. Eliminate D. That leaves B — a vulnerability. The unpatched server is the weakness in the system. That's the correct answer.

[HOST]: That's a clean process of elimination. Let's do one more.

[EXPERT]: Go for it.

[HOST]: "An employee receives an email that appears to be from the company's Chief Financial Officer, requesting an urgent wire transfer to a new vendor account. The email uses the CFO's actual name and writing style. This is an example of which type of attack? A) A worm. B) Spear phishing. C) A denial-of-service attack. D) Tailgating."

[EXPERT]: Alright, let's work through it. Option A, a worm — a worm is self-replicating malware that spreads across a network without user action; there's no malware described here at all, just a deceptive email. Eliminate A. Option C, denial-of-service — that's an attack meant to overwhelm a system and make it unavailable; nothing here involves overwhelming a system. Eliminate C. Option D, tailgating — that's physically following someone through a secure door; this is entirely email-based, no physical access involved. Eliminate D. [pauses] That leaves B — spear phishing. This is a targeted, personalized phishing attempt — it even uses the CFO's real name and writing style, which is exactly the hallmark of spear phishing versus a generic mass phishing email. This scenario is actually a well-known real-world fraud pattern called "business email compromise," and spear phishing is the umbrella attack vector the exam wants you to name here.

[HOST]: That's a great real-world tie-in. Alright, before we wrap up — what are the absolute must-knows from today?

[EXPERT]: Four things. First: know the CIA triad cold — confidentiality, integrity, availability — and recognize that a single incident, like ransomware, can violate more than one leg simultaneously. Second: keep the vulnerability-threat-risk chain straight. Vulnerability is the weakness, threat is the potential exploiter, risk is the combination of likelihood and impact. Third: be able to recognize the major attack vectors — phishing and its variants, malware including ransomware, and social engineering broadly — and understand which exploit technical weaknesses versus human trust. Fourth: know the six-phase incident response lifecycle — preparation, identification, containment, eradication, recovery, lessons learned.

[HOST]: Great summary. What's coming up next?

[EXPERT]: Episode 14 moves from "what can go wrong" to "how do we control who's allowed in, in the first place." We're covering access controls and identity management — authentication versus authorization, multi-factor authentication, the principle of least privilege, and single sign-on with federated identity. That maps to Gleim Study Unit 4.2.

[HOST]: Looking forward to it. Matilda, homework for our listeners?

[EXPERT]: Open up Gleim and work through the Study Unit 4.1 MCQs. Focus on three themes: classifying scenarios correctly under the CIA triad, distinguishing threat from vulnerability from risk, and correctly identifying attack vectors from a narrative description — especially the difference between phishing variants and broader social engineering. Get comfortable with those three, and this unit will feel much less abstract.

[HOST]: Perfect. And listeners, the show notes have the full breakdown, the cheat sheet with memorization tables, and links to authoritative references including NIST publications. Until next time — keep the triad in mind, and remember: vulnerability, threat, risk, in that order. See you in Episode 14!
