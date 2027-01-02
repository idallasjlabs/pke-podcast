---
topic: "CPA ISC — Information Systems and Controls"
episode: 13
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["ISC Episode 12: Testing IT Controls (Gleim SU 3.4)"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "4.1"
coverage_type: overview
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 13 Curriculum: Information Security Fundamentals — The CIA Triad and Threat Landscape

## Episode Overview
**Title:** "CPA ISC Episode 13: Information Security Fundamentals — The CIA Triad and Threat Landscape"
**Duration:** 20-25 minutes
**Series:** ISC Security, Confidentiality & Privacy (Series 4 of 6, Episode 13 of 24 overall)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 4.1 — Information Security Fundamentals
**Exam Section:** Information Systems and Controls (ISC), a CPA Evolution Discipline section

## Prerequisites
- Completion of Series 3 (Gleim Study Unit 3.1-3.4): IT general controls, application controls, segregation of duties, and control testing
- Basic familiarity with IT environments from Episodes 1-12 (information systems, networks, cloud, ITGC)
- No formal information-security or cybersecurity background required

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Explain the CIA triad: confidentiality, integrity, and availability
- **LO2:** Identify common threat actors and attack vectors: phishing, malware, ransomware, social engineering

### Understand (Comprehension)
- **LO3:** Distinguish a vulnerability from a threat and from risk
- **LO4:** Explain the role of a security incident response plan

### Apply (Application)
- Given a described security event, classify which leg of the CIA triad was compromised
- Given an attack narrative, name the attack vector and the underlying human or technical weakness it exploited

### Analyze (Analysis)
- Compare threat actor motivations (financially motivated cybercriminals, hacktivists, nation-state actors, malicious/negligent insiders) and how each changes an entity's risk profile
- Analyze how a single incident (e.g., ransomware) can simultaneously threaten confidentiality, integrity, and availability

### Evaluate (Evaluation)
- Assess whether a given control response is proportionate to a described threat/vulnerability/risk scenario — a common CPA exam MCQ pattern
- Evaluate whether an organization's described incident response actions align with the phases of the incident response lifecycle

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "The Ransomware 2 A.M. Phone Call"
- Brief callback: Episode 12 closed out Series 3 (Testing IT Controls) — candidates now know how to test that controls exist and operate
- The pivot: none of that matters if the underlying data isn't secure and private in the first place
- Cold open: a fictional controller gets a 2 a.m. call — production servers are encrypted, a ransom note is on every screen
- Frame the question: what exactly failed, and how do we even categorize "what failed"? That's what the CIA triad is for

### 2. Foundation (5-6 minutes)
**Building the CIA Triad**
- Confidentiality — protecting information from unauthorized disclosure (access controls, encryption, need-to-know)
- Integrity — protecting information from unauthorized or accidental alteration (hashing, checksums, audit trails, version control)
- Availability — ensuring authorized users can access information and systems when needed (redundancy, backups, business continuity)
- Why the exam frames nearly every ISC security scenario as "which leg of the triad was violated?"
- Introduce the companion concept: threat vs. vulnerability vs. risk — the three terms candidates most often conflate

### 3. Deep Dive (8-9 minutes)
**Threat Actors, Attack Vectors, and the Vulnerability-Threat-Risk Chain**
- Threat actor taxonomy: financially motivated cybercriminals, hacktivists, nation-state/state-sponsored actors, malicious insiders, negligent/careless insiders
- Attack vectors in detail:
  - Phishing (and spear phishing/whaling variants) — social engineering via email/messaging to harvest credentials or deliver payloads
  - Malware — viruses, worms, trojans, spyware; self-replicating vs. user-triggered
  - Ransomware — malware that encrypts data/systems and demands payment; double-extortion trend (exfiltrate then encrypt)
  - Social engineering broadly — pretexting, baiting, tailgating; exploits human trust rather than technical flaws
- Vulnerability = a weakness (unpatched software, weak password policy, untrained staff)
- Threat = a potential cause of an unwanted incident (the actor or event that could exploit the vulnerability)
- Risk = the likelihood and impact of a threat exploiting a vulnerability — risk is the combination, not a synonym for either term
- Security incident response plan: preparation, identification, containment, eradication, recovery, lessons learned (the six-phase lifecycle candidates should recognize)

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through a full CPA exam-style MCQ distinguishing threat/vulnerability/risk with wrong-answer elimination
- Walk through a scenario MCQ: ransomware attack — which triad element(s) were compromised (trick: often more than one)
- Exam tip: when a question describes an unpatched system, that's the vulnerability; the hacker attempting exploitation is the threat; the potential business impact is the risk
- Common wrong-answer trap: labeling a technical weakness ("threat") when the correct term is "vulnerability"

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- The CIA triad — confidentiality, integrity, availability — is the lens for every security scenario in ISC
- Vulnerability (weakness) → Threat (potential exploiter) → Risk (likelihood × impact) — keep the chain straight
- A single incident, like ransomware, routinely hits all three legs of the triad at once
- Preview: Episode 14 moves from "what can go wrong" to "how do we control who gets in" — access controls and identity management (Gleim SU 4.2)
- Gleim MCQ call-to-action: Study Unit 4.1 MCQs focusing on CIA triad classification, threat actor identification, and vulnerability/threat/risk distinctions

## Key Concepts

1. **CIA Triad** — The foundational information security model: confidentiality (no unauthorized disclosure), integrity (no unauthorized alteration), availability (accessible when needed)
2. **Confidentiality** — Ensuring information is accessible only to those authorized to have access
3. **Integrity** — Ensuring information and systems are accurate, complete, and have not been improperly altered
4. **Availability** — Ensuring authorized users have reliable and timely access to information and systems
5. **Threat** — Any potential danger (actor, event, or circumstance) capable of exploiting a vulnerability to cause harm
6. **Vulnerability** — A weakness in a system, process, or control that could be exploited by a threat
7. **Risk** — The combination of the likelihood that a threat will exploit a vulnerability and the resulting impact
8. **Phishing** — A social engineering attack using deceptive email or messaging to trick a victim into revealing credentials or installing malware
9. **Ransomware** — Malware that encrypts a victim's data or systems and demands payment (often cryptocurrency) for restoration, frequently paired with data exfiltration ("double extortion")
10. **Social Engineering** — Psychological manipulation of people into performing actions or divulging confidential information, exploiting human trust rather than technical vulnerabilities
11. **Security Incident Response Plan** — A documented, structured approach (preparation, identification, containment, eradication, recovery, lessons learned) for responding to and recovering from security incidents

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands IT general controls and control testing from Series 3
- Has no formal security/cybersecurity vocabulary yet

### Exit Level (After This Episode)
- Can define and apply the CIA triad to a described incident
- Can distinguish threat, vulnerability, and risk with confidence
- Can identify phishing, malware, ransomware, and social engineering as attack vectors
- Can list the phases of a security incident response plan

### Short-Term (After Gleim SU 4.1 MCQs)
- Can answer MCQs on CIA triad classification with 75%+ accuracy
- Can correctly label scenario elements as threat, vulnerability, or risk
- Can identify which incident response phase a described action belongs to

## Free Reference Resources

1. **NIST Special Publication 800-12: An Introduction to Information Security**
   - https://csrc.nist.gov/pubs/sp/800/12/r1/final
   - Foundational U.S. government reference defining confidentiality, integrity, and availability

2. **NIST Glossary of Key Information Security Terms (IR 7298)**
   - https://csrc.nist.gov/pubs/ir/7298/r3/final
   - Authoritative definitions for threat, vulnerability, and risk used across the profession

3. **NIST Computer Security Incident Handling Guide (SP 800-61)**
   - https://csrc.nist.gov/pubs/sp/800/61/r2/final
   - The six-phase incident response lifecycle referenced in this episode

4. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa-cima.com/resources/download/cpa-exam-blueprints-isc-discipline
   - Official content specification outlining what's tested on the ISC discipline section

5. **CISA (Cybersecurity and Infrastructure Security Agency) — Phishing Guidance**
   - https://www.cisa.gov/topics/cyber-threats-and-advisories/phishing
   - Practical examples of phishing and social engineering techniques

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you define confidentiality, integrity, and availability in your own words?
- What is the difference between a threat, a vulnerability, and a risk?
- Name three common attack vectors covered in this episode.

### Application Check (Apply/Analyze)
- Given a scenario where an employee's unpatched laptop was exploited by a phishing email, can you identify the vulnerability, the threat, and the resulting risk separately?
- Given a ransomware scenario, can you identify which triad elements were violated and justify why more than one usually applies?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers that mislabel a technical weakness as a "threat" instead of a "vulnerability"?
- Can you place a described response action into the correct incident response phase?

## CPA Exam MCQ Themes for Gleim SU 4.1
1. **CIA triad classification** — Which element of confidentiality, integrity, or availability does a scenario violate?
2. **Threat vs. vulnerability vs. risk** — Correctly labeling each term in a scenario
3. **Attack vector identification** — Recognizing phishing, malware, ransomware, and social engineering from a narrative description
4. **Incident response phases** — Matching a described action to preparation, identification, containment, eradication, recovery, or lessons learned
