---
topic: "CPA ISC — Information Systems and Controls"
episode: 14
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["ISC Episode 13: Information Security Fundamentals (Gleim SU 4.1)"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "4.2"
coverage_type: overview
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 14 Curriculum: Access Controls and Identity Management

## Episode Overview
**Title:** "CPA ISC Episode 14: Access Controls and Identity Management"
**Duration:** 20-25 minutes
**Series:** ISC Security, Confidentiality & Privacy (Series 4 of 6, Episode 14 of 24 overall)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 4.2 — Access Controls and Identity Management
**Exam Section:** Information Systems and Controls (ISC), a CPA Evolution Discipline section

## Prerequisites
- Episode 13: CIA triad, threat/vulnerability/risk vocabulary, threat actors and attack vectors
- Familiarity with segregation of duties concepts from Episode 11 (Gleim SU 3.3) is helpful but not required

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Distinguish authentication from authorization
- **LO2:** Explain multi-factor authentication (MFA) and its role in reducing credential-based attacks

### Understand (Comprehension)
- **LO3:** Apply the principle of least privilege to access provisioning
- **LO4:** Explain single sign-on (SSO) and federated identity management concepts

### Apply (Application)
- Given a login scenario, identify which step is authentication and which is authorization
- Given an access request scenario, evaluate whether the principle of least privilege was properly applied

### Analyze (Analysis)
- Compare the three MFA factor categories (something you know, something you have, something you are) and analyze why combining factors reduces credential-based attack success
- Analyze how SSO and federated identity management change the risk profile of a single compromised credential

### Evaluate (Evaluation)
- Assess whether a described access-provisioning process meets least-privilege and segregation-of-duties expectations
- Evaluate whether a described authentication scheme actually qualifies as MFA versus merely two-step verification of the same factor

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "The Password That Wasn't Enough"
- Callback to Episode 13's CIA triad and threat actor discussion — credential theft is the single most common way threats meet vulnerabilities
- Cold open: a compromised password alone let an attacker into a payroll system, no additional friction required
- Frame the question: how do organizations make sure that "who you say you are" and "what you're allowed to do" are both verified — and verified well?

### 2. Foundation (5-6 minutes)
**Authentication vs. Authorization**
- Authentication: proving identity — "who are you?" (passwords, biometrics, tokens)
- Authorization: determining permitted actions once identity is confirmed — "what are you allowed to do?"
- Common exam trap: treating authentication and authorization as interchangeable
- Introduce the three authentication factor categories: knowledge (something you know), possession (something you have), inherence (something you are)

### 3. Deep Dive (8-9 minutes)
**MFA, Least Privilege, and Identity Management at Scale**
- Multi-factor authentication (MFA): requiring two or more independent factor categories; why a password + a second password isn't MFA (same factor category twice)
- Why MFA meaningfully reduces credential-based attacks (phishing, credential stuffing, brute force) — even a stolen password is insufficient alone
- Principle of least privilege: users/systems granted only the minimum access needed to perform their function
- Least privilege in provisioning: role-based access control (RBAC), periodic access reviews/recertification, prompt deprovisioning on role change or termination
- Toxic combinations and tie-back to segregation of duties (callback to Episode 11)
- Single sign-on (SSO): one authentication event grants access to multiple systems/applications
- Federated identity management: trust relationship between organizations/identity providers allowing credentials from one domain to authenticate across domains (e.g., SAML, OAuth/OpenID Connect concepts at a conceptual level)
- Trade-off the exam tests: SSO/federation improves user experience and centralizes control, but a single compromised credential now has broader blast radius — which is exactly why MFA is paired with SSO in practice

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through an MCQ distinguishing authentication from authorization with wrong-answer elimination
- Walk through a scenario MCQ testing whether a described two-step login truly qualifies as MFA
- Exam tip: "something you know + something you know" is not MFA; look for a genuine mix of factor categories
- Common wrong-answer trap: assuming SSO reduces overall risk with no caveats — the exam wants you to recognize the concentrated-risk trade-off

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- Authentication answers "who are you"; authorization answers "what can you do" — never conflate the two
- MFA requires genuinely independent factor categories, not just an extra step of the same type
- Least privilege means minimum necessary access, enforced through RBAC and regular recertification
- SSO and federated identity improve usability and central control but concentrate risk in a single credential — MFA is the standard mitigation
- Preview: Episode 15 covers encryption and data protection — symmetric vs. asymmetric encryption, PKI, and data loss prevention (Gleim SU 4.3)
- Gleim MCQ call-to-action: Study Unit 4.2 MCQs focusing on authentication vs. authorization, genuine MFA identification, and least-privilege scenario analysis

## Key Concepts

1. **Authentication** — The process of verifying that a user, system, or entity is who it claims to be
2. **Authorization** — The process of determining and enforcing what an authenticated identity is permitted to do
3. **Multi-Factor Authentication (MFA)** — Authentication requiring two or more independent factor categories (knowledge, possession, inherence) to verify identity
4. **Knowledge Factor** — "Something you know" — passwords, PINs, security questions
5. **Possession Factor** — "Something you have" — hardware tokens, smartphone authenticator apps, smart cards
6. **Inherence Factor** — "Something you are" — biometrics such as fingerprints, facial recognition, iris scans
7. **Principle of Least Privilege** — Users and systems should be granted only the minimum access necessary to perform their assigned function
8. **Role-Based Access Control (RBAC)** — Access rights assigned based on a user's role within the organization rather than granted individually
9. **Single Sign-On (SSO)** — An authentication scheme allowing a user to log in once and gain access to multiple independent systems or applications without re-authenticating
10. **Federated Identity Management** — An arrangement allowing identity credentials issued by one organization or identity provider to be trusted and used to authenticate across affiliated systems or organizations

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands the CIA triad and basic threat/vulnerability/risk vocabulary from Episode 13
- Has everyday familiarity with logging into systems but no formal access-control vocabulary

### Exit Level (After This Episode)
- Can clearly distinguish authentication from authorization
- Can identify genuine MFA versus a false two-step-same-factor scheme
- Can apply least privilege reasoning to an access-provisioning scenario
- Can explain SSO and federated identity, including their risk trade-offs

### Short-Term (After Gleim SU 4.2 MCQs)
- Can answer MCQs on authentication vs. authorization with 75%+ accuracy
- Can correctly identify MFA factor categories in a scenario
- Can evaluate whether a provisioning process satisfies least privilege

## Free Reference Resources

1. **NIST Special Publication 800-63B: Digital Identity Guidelines — Authentication and Lifecycle Management**
   - https://pages.nist.gov/800-63-3/sp800-63b.html
   - Authoritative source on authentication factors and MFA requirements

2. **NIST Special Publication 800-53: Security and Privacy Controls (Access Control family)**
   - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
   - Federal control catalog defining least privilege and access control requirements

3. **CISA Multi-Factor Authentication Guidance**
   - https://www.cisa.gov/MFA
   - Practical guidance on MFA implementation and why it defeats common credential attacks

4. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa-cima.com/resources/download/cpa-exam-blueprints-isc-discipline
   - Official content specification outlining what's tested on the ISC discipline section

5. **NIST Special Publication 800-63C: Digital Identity Guidelines — Federation and Assertions**
   - https://pages.nist.gov/800-63-3/sp800-63c.html
   - Reference for federated identity and single sign-on concepts

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you state, in one sentence each, the difference between authentication and authorization?
- What are the three MFA factor categories?
- What does the principle of least privilege require?

### Application Check (Apply/Analyze)
- Given a login scenario requiring a password and a security question, does this qualify as MFA? Why or why not?
- Given an employee who changed roles but retained old access, what least-privilege failure occurred?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers that confuse authentication with authorization?
- Can you correctly assess whether a described identity scheme is true MFA, SSO, or federated identity?

## CPA Exam MCQ Themes for Gleim SU 4.2
1. **Authentication vs. authorization** — Correctly labeling each step of an access scenario
2. **Genuine MFA identification** — Distinguishing real multi-factor schemes from same-factor two-step schemes
3. **Least privilege application** — Evaluating whether access provisioning/deprovisioning meets least-privilege standards
4. **SSO and federated identity** — Recognizing benefits and risk trade-offs of centralized authentication
