---
topic: "CPA ISC — Information Systems and Controls"
episode: 7
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["Episode 5: IT Infrastructure — Hardware, Software, and Cloud Computing", "Episode 6: Network Fundamentals and Architecture"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "2.3"
coverage_type: reinforcement
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 7 Curriculum: Cloud Service and Deployment Models

## Episode Overview
**Title:** "CPA ISC Episode 7: Cloud Service and Deployment Models"
**Duration:** 20-25 minutes
**Series:** ISC IT Infrastructure & Networks (Series 2 of 6, Episode 7)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 2.3 — Cloud Computing Models
**Exam Section:** Information Systems and Controls (ISC)

## Prerequisites
- Episode 5: IT Infrastructure — foundational cloud computing definition and the CapEx/OpEx shift
- Episode 6: Network Fundamentals — understanding of how networks (including the internet) enable remote/distributed access
- This is a **reinforcement** episode: it revisits and deepens the cloud computing concept first introduced in Episode 5, rather than introducing an entirely new topic

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** List the three cloud service models: Infrastructure as a Service (IaaS), Platform as a Service (PaaS), and Software as a Service (SaaS)
- **LO2:** List the four cloud deployment models: public, private, hybrid, and community cloud

### Understand (Comprehension)
- **LO3:** Distinguish IaaS, PaaS, and SaaS by what the provider manages versus what the customer manages
- **LO4:** Distinguish public, private, hybrid, and community cloud deployment models by ownership and access

### Apply (Application)
- **LO5:** Explain the shared responsibility model between cloud provider and customer across service models
- **LO6:** Identify control considerations unique to multi-tenant cloud environments

### Analyze (Analysis)
- **LO7:** Analyze a CPA exam-style scenario to determine which party (provider or customer) is responsible for a specific control failure

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "Whose Fault Is It When the Cloud Breaks?"
- Callback to Episodes 5 and 6 — we've covered infrastructure and networks; now we go deep on the model everyone name-drops but few can precisely define: "the cloud"
- The question every ISC candidate must answer: when something goes wrong in a cloud environment, how do you know whether it's the provider's failure or the customer's failure?
- Set up the tension: cloud computing is often sold as "someone else handles it," but the CPA exam tests exactly where that "someone else" stops and the customer's responsibility begins

### 2. Foundation (5-6 minutes)
**The Three Cloud Service Models**
- Recall from Episode 5: cloud computing is on-demand delivery of computing resources over the internet from a third-party provider
- Infrastructure as a Service (IaaS): the provider supplies the fundamental computing infrastructure — virtualized servers, storage, networking — and the customer manages everything above that (operating system, middleware, applications, data)
- Platform as a Service (PaaS): the provider supplies the infrastructure AND the operating system/runtime environment, so the customer just deploys and manages their applications and data
- Software as a Service (SaaS): the provider supplies the entire stack, including the application itself; the customer simply uses the software (e.g., a web-based email or accounting application) and manages only their data and user access
- The "as a Service" spectrum: as you move from IaaS to PaaS to SaaS, more responsibility shifts to the provider and less remains with the customer
- Analogy: IaaS is renting an empty plot of land with utilities connected; PaaS is renting a fully built house you furnish yourself; SaaS is staying in a fully furnished, serviced hotel room

### 3. Deep Dive (8-9 minutes)
**Deployment Models and the Shared Responsibility Model**
- Public cloud: infrastructure owned and operated by a third-party provider, shared across multiple customers (multi-tenant), accessible over the public internet
- Private cloud: infrastructure dedicated to a single organization, whether hosted on-premises or by a third party — no sharing of underlying hardware with other organizations
- Hybrid cloud: a combination of public and private cloud, with orchestration allowing data/applications to move between them (e.g., keeping sensitive data private while using public cloud for burst capacity)
- Community cloud: infrastructure shared by several organizations with common concerns (e.g., regulatory requirements, industry), not open to the general public
- The shared responsibility model: a framework defining which security and control responsibilities belong to the cloud provider versus the customer, and this split changes depending on the service model
- General rule: the provider is always responsible for "security OF the cloud" — the physical infrastructure, host virtualization, and (as you move up the stack) more of the platform layer; the customer is always responsible for "security IN the cloud" — their data, access management, and configuration choices, regardless of service model
- Multi-tenant environments: control considerations unique to shared infrastructure include the risk of a "noisy neighbor" affecting performance, data isolation and segregation between tenants, and the provider's responsibility to prevent one customer's data or workload from being accessible to another
- Why auditors care: when evaluating internal controls over a cloud-hosted system, the auditor must determine which controls to test at the client versus rely on evidence about the provider's controls, often through a Service Organization Control (SOC) report — a topic covered later in this series (Study Unit 5)

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through a CPA exam-style MCQ identifying which cloud service model is described in a scenario
- Walk through an MCQ analyzing a control failure scenario to determine whether the provider or the customer bears responsibility
- Common wrong-answer traps: assuming SaaS means the customer has no control responsibilities at all, confusing private cloud (dedicated to one org) with community cloud (shared by orgs with common concerns), assuming public cloud is inherently less secure than private cloud
- Exam tip: for shared responsibility questions, always ask "does this involve the physical/platform layer (provider) or the data/access/configuration layer (customer)?"

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- Three service models — IaaS, PaaS, SaaS — represent increasing provider responsibility and decreasing customer infrastructure burden, but customer responsibility for data and access never fully disappears
- Four deployment models — public, private, hybrid, community — differ by ownership and who shares the underlying infrastructure
- The shared responsibility model is the unifying concept: "security of the cloud" is the provider's job; "security in the cloud" is always the customer's job
- Multi-tenant environments introduce unique risks around data isolation and resource contention that auditors must specifically consider
- Preview: Episode 8 will cover business continuity and disaster recovery planning — including recovery time objective and recovery point objective calculations (Gleim Study Unit 2.4)
- Gleim MCQ call-to-action: Study Unit 2.3 MCQs focusing on service model identification, deployment model distinctions, and shared responsibility scenario analysis

## Key Concepts

1. **Infrastructure as a Service (IaaS)** — Cloud service model where the provider supplies virtualized infrastructure (compute, storage, networking); customer manages OS, middleware, applications, and data
2. **Platform as a Service (PaaS)** — Cloud service model where the provider supplies infrastructure and the runtime/OS environment; customer manages applications and data
3. **Software as a Service (SaaS)** — Cloud service model where the provider supplies the entire application stack; customer manages only data and user access
4. **Public Cloud** — Infrastructure owned by a third-party provider, shared across multiple customers, accessible over the public internet
5. **Private Cloud** — Infrastructure dedicated to a single organization, whether on-premises or third-party hosted
6. **Hybrid Cloud** — Combination of public and private cloud with orchestration between them
7. **Community Cloud** — Infrastructure shared by organizations with common concerns (e.g., regulatory requirements)
8. **Shared Responsibility Model** — Framework defining which security/control responsibilities belong to the provider versus the customer, varying by service model
9. **Multi-Tenant Environment** — A cloud environment where multiple customers share the same underlying physical infrastructure, isolated logically from each other
10. **Service Organization Control (SOC) Report** — An independent auditor's report on a service provider's controls, often used to gain assurance over provider-managed responsibilities

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands the basic definition of cloud computing and the CapEx/OpEx shift (from Episode 5)
- Understands networks enable remote access to distributed resources (from Episode 6)

### Exit Level (After This Episode)
- Can list and distinguish IaaS, PaaS, and SaaS by what each party manages
- Can list and distinguish public, private, hybrid, and community cloud deployment models
- Can explain the shared responsibility model and apply "security of the cloud" vs. "security in the cloud"
- Can identify control considerations unique to multi-tenant environments

### Short-Term (After Gleim SU 2.3 MCQs)
- Can answer MCQs on service model identification with 75%+ accuracy
- Can correctly assign responsibility for a described control failure to provider or customer
- Can distinguish private cloud from community cloud on the exam

## Free Reference Resources

1. **NIST SP 800-145: The NIST Definition of Cloud Computing**
   - https://csrc.nist.gov/pubs/sp/800/145/final
   - Defines the three service models (IaaS, PaaS, SaaS) and four deployment models (public, private, hybrid, community)

2. **NIST SP 800-144: Guidelines on Security and Privacy in Public Cloud Computing**
   - https://csrc.nist.gov/pubs/sp/800/144/final
   - Guidance on shared responsibility and multi-tenancy risk considerations

3. **AICPA SOC for Service Organizations Resources**
   - https://www.aicpa.org/resources/landing/soc-for-service-organizations
   - Overview of SOC reports used to evaluate service provider (including cloud provider) controls

4. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested on the ISC section

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you list the three cloud service models and the four deployment models?
- What's the difference between what a customer manages under IaaS versus SaaS?
- What's the difference between private cloud and community cloud?

### Application Check (Apply/Analyze)
- Given a scenario describing a provider hosting virtualized servers only, which service model is this?
- Given a scenario where customer data was exposed due to a misconfigured access setting, is that the provider's or the customer's responsibility?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers on MCQs that claim SaaS eliminates all customer responsibility?
- Can you correctly apply "security of the cloud" (provider) vs. "security in the cloud" (customer) to a scenario?

## CPA Exam MCQ Themes for Gleim SU 2.3
1. **Service model identification** — IaaS vs. PaaS vs. SaaS based on scenario description
2. **Deployment model distinctions** — public vs. private vs. hybrid vs. community
3. **Shared responsibility model application** — assigning responsibility for a described control failure
