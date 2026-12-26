# Episode 13 Cheat Sheet: The CIA Triad and Threat Landscape

## The CIA Triad — Know Cold

| Element | Definition | Example Control | Example Violation |
|---|---|---|---|
| **Confidentiality** | Only authorized parties can access information | Encryption, access controls, need-to-know | Data breach/leak |
| **Integrity** | Information is accurate, complete, unaltered | Hashing, checksums, audit trails, version control | Data tampering/corruption |
| **Availability** | Authorized users can access systems when needed | Redundancy, backups, business continuity planning | System outage, ransomware lockout |

> **Memory trick:** "CIA" — **C**an't peek (confidentiality), **I**ntact (integrity), **A**ccessible (availability).

## Vulnerability → Threat → Risk Chain

| Term | One-Line Definition |
|---|---|
| **Vulnerability** | The weakness (crack in the wall) |
| **Threat** | The potential exploiter (the burglar) |
| **Risk** | Likelihood × Impact (odds the burglar gets in, and how bad it'd be) |

> **Memory trick:** "V-T-R" = **V**ery **T**errible **R**esult. Weakness first, exploiter second, consequence last.

## Threat Actor Categories

| Actor Type | Motivation |
|---|---|
| Financially motivated cybercriminals | Profit (ransomware, credential theft) |
| Hacktivists | Ideology/cause |
| Nation-state/state-sponsored actors | Geopolitical advantage, critical infrastructure/IP targeting |
| Malicious insiders | Intentional sabotage (disgruntled employees) |
| Negligent insiders | Unintentional (misconfiguration, clicking phishing links) |

## Attack Vectors

| Vector | Description | Key Sub-Types |
|---|---|---|
| **Phishing** | Deceptive email/messaging to steal credentials or deliver malware | Spear phishing (targeted individual), Whaling (targeted executive) |
| **Malware** | Malicious software | Virus (replicates via files), Worm (self-propagates), Trojan (disguised), Spyware (covert monitoring) |
| **Ransomware** | Encrypts data/systems, demands payment | Double extortion (exfiltrate + encrypt) |
| **Social Engineering** | Exploits human trust, not technical flaws | Pretexting, Baiting, Tailgating |

## Incident Response Lifecycle (Six Phases)

| # | Phase | Key Action |
|---|---|---|
| 1 | Preparation | Build plan, train staff, ready tools |
| 2 | Identification | Detect/confirm the incident |
| 3 | Containment | Limit spread/damage (isolate systems) |
| 4 | Eradication | Remove root cause (delete malware, patch hole) |
| 5 | Recovery | Restore normal operations, monitor |
| 6 | Lessons Learned | Post-incident review, improve plan |

> **Memory trick:** "PICER-L" — **P**repare, **I**dentify, **C**ontain, **E**radicate, **R**ecover, **L**earn.

## Exam Traps to Avoid

1. **"The unpatched software is a threat"** → WRONG. It's a **vulnerability**.
2. **"Isolating a compromised server is eradication"** → WRONG. It's **containment** — the malware isn't removed yet.
3. **"A ransomware attack only affects availability"** → WRONG. Modern double-extortion ransomware also threatens **confidentiality** (data theft).
4. **"Only external hackers are threat actors"** → WRONG. Insiders (malicious or negligent) are tested threat actor categories.
5. **"Risk equals the threat"** → WRONG. Risk = likelihood the threat exploits the vulnerability × impact.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| CIA (triad) | Confidentiality, Integrity, Availability |
| NIST | National Institute of Standards and Technology |
| CISA | Cybersecurity and Infrastructure Security Agency |

## Homework: Gleim SU 4.1 MCQ Focus Areas

1. Classify scenarios under the CIA triad (confidentiality vs. integrity vs. availability, including multi-element cases)
2. Distinguish vulnerability, threat, and risk in a single scenario
3. Identify attack vectors from a narrative (phishing variants, malware types, social engineering techniques)
4. Match described actions to the correct incident response phase
