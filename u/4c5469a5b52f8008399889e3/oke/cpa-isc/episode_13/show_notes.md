# Episode 13 Show Notes: Information Security Fundamentals — The CIA Triad and Threat Landscape

## Episode Summary

In this episode, Professor Matilda Reyes opens Series 4 (Security, Confidentiality & Privacy) by building the foundational vocabulary of information security. We cover the CIA triad (Confidentiality, Integrity, Availability), the critical distinction between threat, vulnerability, and risk, common threat actors and attack vectors (phishing, malware, ransomware, social engineering), and the six-phase security incident response lifecycle — closing with two full CPA exam-style MCQ walkthroughs.

**Gleim Study Unit:** 4.1 — Information Security Fundamentals
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **The CIA triad is the universal lens for security scenarios:** Confidentiality (no unauthorized disclosure), Integrity (no unauthorized alteration), Availability (accessible when needed)
2. **A single incident can violate multiple triad elements at once** — modern "double-extortion" ransomware typically threatens both confidentiality (data theft/leak) and availability (encryption/lockout)
3. **Vulnerability → Threat → Risk is a chain, not a set of synonyms:** vulnerability is the weakness, threat is the potential exploiter, risk is likelihood × impact
4. **Threat actors include insiders, not just external hackers** — malicious insiders (intentional) and negligent insiders (accidental) are both tested categories
5. **The incident response lifecycle has six phases:** preparation, identification, containment, eradication, recovery, lessons learned

## Key Concepts Explained

### The CIA Triad
- **Confidentiality** — information accessible only to authorized parties (encryption, access controls, need-to-know)
- **Integrity** — information is accurate, complete, and free from unauthorized alteration (hashing, checksums, audit trails)
- **Availability** — authorized users can access systems/information when needed (redundancy, backups, business continuity)

### Vulnerability vs. Threat vs. Risk
| Term | Definition | Example |
|---|---|---|
| **Vulnerability** | A weakness that could be exploited | Unpatched server, weak password policy |
| **Threat** | A potential danger (actor or event) that could exploit the vulnerability | A cybercriminal, a piece of malware, a natural disaster |
| **Risk** | Likelihood a threat exploits a vulnerability, combined with impact | Probability of exploitation × business impact if it occurs |

### Attack Vectors
- **Phishing** — deceptive email/messaging to harvest credentials or deliver malware; spear phishing (targeted individual) and whaling (targeted executive) are variants
- **Malware** — viruses (attach/replicate via files), worms (self-propagate without user action), trojans (disguised as legitimate software), spyware (covert monitoring)
- **Ransomware** — malware that encrypts data/systems and demands payment; "double extortion" adds data theft/exfiltration before encryption
- **Social engineering** — exploits human trust rather than technical flaws; includes pretexting, baiting, and tailgating in addition to phishing

### Incident Response Lifecycle (Six Phases)
| Phase | Purpose |
|---|---|
| Preparation | Build the plan, train staff, ready tools before an incident occurs |
| Identification | Detect and confirm an incident has occurred |
| Containment | Limit the damage/spread (e.g., isolate affected systems) |
| Eradication | Remove the root cause (e.g., delete malware, close the vulnerability) |
| Recovery | Restore systems to normal operation, monitor for recurrence |
| Lessons Learned | Post-incident review to improve the plan |

## Exam Tips

- If a scenario describes a technical weakness (unpatched software, misconfiguration), that's a **vulnerability**, not a threat
- A described actor or potential exploiter (hacker, malware, disaster) is the **threat**
- Risk requires both a likelihood/probability component and an impact component — a scenario missing either isn't describing risk yet
- Isolating a compromised system is **containment**, not eradication — eradication is the actual removal of the root cause
- Watch for scenarios naming a specific individual (e.g., a CFO) with personalized detail — that signals **spear phishing**, not generic phishing

## MCQ Practice Themes (Gleim SU 4.1)

1. CIA triad classification — which element(s) does a scenario violate?
2. Threat vs. vulnerability vs. risk — correctly labeling each term
3. Attack vector identification from a narrative (phishing variants, malware types, social engineering)
4. Incident response phase matching

## References

- [NIST SP 800-12: An Introduction to Information Security](https://csrc.nist.gov/pubs/sp/800/12/r1/final)
- [NIST IR 7298: Glossary of Key Information Security Terms](https://csrc.nist.gov/pubs/ir/7298/r3/final)
- [NIST SP 800-61: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final)
- [AICPA CPA Exam Blueprints — ISC Discipline](https://www.aicpa-cima.com/resources/download/cpa-exam-blueprints-isc-discipline)
- [CISA — Phishing Guidance](https://www.cisa.gov/topics/cyber-threats-and-advisories/phishing)

## Next Episode

**Episode 14:** Access Controls and Identity Management — Authentication vs. authorization, multi-factor authentication, least privilege, single sign-on, and federated identity (Gleim SU 4.2)
