---
topic: "CPA ISC — Information Systems and Controls"
episode: 16
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["ISC Episode 13: Information Security Fundamentals (Gleim SU 4.1)", "ISC Episode 14: Access Controls and Identity Management (Gleim SU 4.2)", "ISC Episode 15: Encryption and Data Protection (Gleim SU 4.3)"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "4.4"
coverage_type: practice_breakdown
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 16 Curriculum: Privacy Regulations — GDPR, CCPA, and Data Subject Rights

## Episode Overview
**Title:** "CPA ISC Episode 16: Privacy Regulations — GDPR, CCPA, and Data Subject Rights"
**Duration:** 20-25 minutes
**Series:** ISC Security, Confidentiality & Privacy (Series 4 of 6, Episode 16 of 24 overall — final episode of Series 4)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 4.4 — Privacy Regulations
**Exam Section:** Information Systems and Controls (ISC), a CPA Evolution Discipline section

## Prerequisites
- Episode 13: CIA triad — confidentiality as the security foundation these regulations legally mandate
- Episode 14: Access controls — data subject rights often require verifying identity before granting access/erasure requests
- Episode 15: Encryption and data protection — the technical controls that help satisfy regulatory data-protection obligations
- This is a **practice_breakdown** episode: heavier emphasis on scenario application and MCQ practice than pure concept introduction, since Series 4 concludes here

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Identify the key requirements of the EU General Data Protection Regulation (GDPR)
- **LO2:** Identify the key requirements of the California Consumer Privacy Act (CCPA) and its amendments

### Understand (Comprehension)
- **LO3:** Explain data subject rights: access, rectification, erasure, and portability
- **LO4:** Distinguish a data controller from a data processor and their respective obligations

### Apply (Application)
- Given a scenario, determine whether GDPR, CCPA, both, or neither applies based on the entity and data subject's location/characteristics
- Given a data-handling scenario, correctly classify an organization as controller, processor, or both

### Analyze (Analysis)
- Compare GDPR's consent/legal-basis-driven model with CCPA/CPRA's opt-out/notice-driven model, and analyze why they are NOT interchangeable
- Analyze a scenario involving a data breach or subject request to determine which specific right or regulatory obligation is implicated

### Evaluate (Evaluation)
- Assess whether a company's described response to a data subject request satisfies GDPR or CCPA obligations
- Evaluate whether a described data processing arrangement properly identifies controller and processor responsibilities

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "The Email That Named the Wrong Regulation"
- Callback: Episodes 13-15 covered the technical side of security and confidentiality; today shifts to the legal/regulatory obligations built on top of those technical foundations
- Cold open: a company's legal team sends a breach notification citing GDPR requirements — but the breached individuals are all California residents who have never interacted with the EU; the wrong framework was invoked
- Frame the question: GDPR and CCPA are both privacy laws, both frequently tested together, and both easy to conflate — how do you keep them straight, and why does it matter which one applies?

### 2. Foundation (5-6 minutes)
**GDPR: The EU's General Data Protection Regulation**
- Scope: applies to any organization processing personal data of individuals in the European Union, regardless of where the organization itself is based (extraterritorial reach)
- Core principles: lawfulness/fairness/transparency, purpose limitation, data minimization, accuracy, storage limitation, integrity/confidentiality, accountability
- Legal basis for processing: consent is one basis among several (others include contract necessity, legal obligation, legitimate interests) — GDPR requires an affirmative legal basis before processing personal data at all
- Key roles: data controller (determines purposes/means of processing) and data processor (processes data on the controller's behalf, under contract)
- Penalties: tiered, up to the greater of a fixed amount or a percentage of global annual revenue — signaling how seriously the regulation is enforced

### 3. Deep Dive (8-9 minutes)
**CCPA/CPRA and Data Subject Rights Compared**
- CCPA (California Consumer Privacy Act), as amended/expanded by CPRA (California Privacy Rights Act): applies to for-profit entities doing business in California that meet revenue/data-volume thresholds and collect personal information from California residents
- CCPA model: notice-and-opt-out rather than GDPR's consent-first model — businesses may process personal information by default but must disclose practices and honor opt-out requests (e.g., "Do Not Sell or Share My Personal Information")
- CPRA additions: created a new regulator (California Privacy Protection Agency), added a "sensitive personal information" category with extra protections, and added a right to correct
- Data subject rights (a term primarily associated with GDPR, though CCPA grants an analogous but not identical consumer rights set):
  - Right of access — obtain confirmation that data is being processed and access to that data
  - Right to rectification — correct inaccurate personal data
  - Right to erasure ("right to be forgotten") — request deletion of personal data under certain conditions
  - Right to data portability — receive personal data in a structured, machine-readable format and transmit it to another controller
- CCPA's analogous consumer rights: right to know/access, right to delete, right to correct (added by CPRA), right to opt out of sale/sharing, right to limit use of sensitive personal information, right to non-discrimination for exercising rights
- Critical exam distinction: GDPR rights and CCPA rights are similar in spirit but are NOT the same legal rights, don't share identical scope/conditions, and belong to different statutory schemes — never describe them as interchangeable
- Controller vs. processor obligations: controller bears primary responsibility for lawful processing and responding to data subject rights requests; processor acts only on documented controller instructions and must assist the controller in meeting its obligations (e.g., breach notification support, security measures)

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy — Practice Breakdown Focus**
- Walk through a full MCQ distinguishing GDPR applicability from CCPA applicability based on scenario facts (data subject location, entity revenue/location)
- Walk through a scenario MCQ requiring classification of an organization as controller vs. processor
- Exam tip: look for jurisdiction/subject-location clues (EU resident → GDPR; California resident + qualifying business → CCPA) — both could apply simultaneously to a multinational company
- Common wrong-answer trap: assuming "right to erasure" is a CCPA term or assuming CCPA's opt-out model requires affirmative consent like GDPR

### 5. Synthesis (2-3 minutes)
**Bringing It All Together — Closing Series 4**
- GDPR requires an affirmative legal basis before processing EU residents' personal data; CCPA/CPRA uses a notice-and-opt-out model for California residents' personal information
- Data subject rights (access, rectification, erasure, portability) are the GDPR framework; CCPA grants an analogous but distinct set of consumer rights
- Data controllers determine why/how data is processed and bear primary compliance responsibility; data processors act on the controller's instructions and support compliance
- This closes Series 4 (Security, Confidentiality & Privacy) — candidates should now be able to move fluidly between technical security controls (Episodes 13-15) and the legal/regulatory frameworks built on top of them (Episode 16)
- Preview: Episode 17 opens Series 5 with SOC 1 engagements — attestation reporting on controls relevant to internal control over financial reporting (ICFR), a natural bridge from "how we protect and govern data" to "how we get independent assurance that controls actually work" (Gleim SU 5.1)
- Gleim MCQ call-to-action: Study Unit 4.4 MCQs focusing on GDPR vs. CCPA applicability, data subject/consumer rights identification, and controller vs. processor classification

## Key Concepts

1. **General Data Protection Regulation (GDPR)** — EU regulation governing the processing of personal data of individuals in the European Union, with extraterritorial reach and an affirmative legal-basis requirement for processing
2. **California Consumer Privacy Act (CCPA)** — California state law granting consumers rights over their personal information, using a notice-and-opt-out model, as amended and expanded by the California Privacy Rights Act (CPRA)
3. **California Privacy Rights Act (CPRA)** — Amendment/expansion of CCPA that created the California Privacy Protection Agency, added "sensitive personal information" protections, and added a right to correct
4. **Data Subject** — Under GDPR, an identified or identifiable individual whose personal data is processed
5. **Data Controller** — The entity that determines the purposes and means of processing personal data; bears primary compliance responsibility
6. **Data Processor** — The entity that processes personal data on behalf of, and under the instructions of, a data controller
7. **Right of Access** — A data subject's right to confirm whether their data is being processed and to obtain access to it
8. **Right to Rectification** — A data subject's right to have inaccurate personal data corrected
9. **Right to Erasure ("Right to Be Forgotten")** — A data subject's right to request deletion of their personal data under certain conditions
10. **Right to Data Portability** — A data subject's right to receive their personal data in a structured, machine-readable format and transmit it to another controller
11. **Right to Opt Out (CCPA)** — A California consumer's right to direct a business to stop selling or sharing their personal information

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands confidentiality (Episode 13), access/identity concepts (Episode 14), and encryption/data protection (Episode 15)
- Has general awareness that "privacy laws" exist but no structured understanding of GDPR vs. CCPA

### Exit Level (After This Episode)
- Can identify key GDPR requirements: legal basis for processing, controller/processor roles, extraterritorial scope
- Can identify key CCPA/CPRA requirements: notice-and-opt-out model, applicability thresholds, consumer rights
- Can explain data subject rights (access, rectification, erasure, portability) without conflating them with CCPA's distinct consumer rights
- Can classify an organization as controller, processor, or both in a given scenario

### Short-Term (After Gleim SU 4.4 MCQs)
- Can answer MCQs on GDPR vs. CCPA applicability with 75%+ accuracy
- Can correctly match a described right to its correct source regulation
- Can classify controller vs. processor roles in a data-handling scenario

## Free Reference Resources

1. **General Data Protection Regulation — Official Text and Guidance**
   - https://gdpr.eu/tag/gdpr/
   - Plain-language breakdown of GDPR articles, principles, and data subject rights

2. **GDPR.eu — Data Subject Rights Overview**
   - https://gdpr.eu/tag/gdpr/
   - Summaries of the right of access, rectification, erasure, and portability under GDPR

3. **California Attorney General — California Consumer Privacy Act (CCPA)**
   - https://oag.ca.gov/privacy/ccpa
   - Official California Department of Justice guidance on CCPA requirements and consumer rights

4. **California Privacy Protection Agency — CPRA Regulations**
   - https://cppa.ca.gov/regulations/
   - Official regulator guidance on CPRA amendments to CCPA

5. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa-cima.com/resources/download/cpa-exam-blueprints-isc-discipline
   - Official content specification outlining what's tested on the ISC discipline section

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you list at least four GDPR data subject rights?
- Can you list at least four CCPA/CPRA consumer rights?
- What's the difference between a data controller and a data processor?

### Application Check (Apply/Analyze)
- Given a scenario describing a French resident's data being processed by a U.S. company, does GDPR apply? Why?
- Given a scenario describing a vendor that processes payroll data only per a client's written instructions, is the vendor a controller or a processor?

### Exam Readiness Check (Evaluate)
- Can you determine which regulation (GDPR, CCPA, both, or neither) applies to a given scenario based on jurisdictional facts?
- Can you avoid the trap of describing GDPR and CCPA rights as identical or interchangeable?

## CPA Exam MCQ Themes for Gleim SU 4.4
1. **GDPR applicability and core requirements** — Legal basis for processing, extraterritorial scope, controller/processor obligations
2. **CCPA/CPRA applicability and core requirements** — Notice-and-opt-out model, applicability thresholds, consumer rights
3. **Data subject rights identification** — Access, rectification, erasure, portability, correctly attributed to GDPR
4. **Controller vs. processor classification** — Determining which role an entity occupies in a data-handling scenario
