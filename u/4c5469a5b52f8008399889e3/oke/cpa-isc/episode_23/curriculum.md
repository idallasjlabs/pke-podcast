---
topic: "CPA ISC — Information Systems and Controls"
episode: 23
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["Gleim SU 6.2 — Data Analytics and Continuous Auditing/Monitoring", "Gleim SU 3.1 — IT General Controls", "Gleim SU 1.4 — Business Process Automation and ERP Systems"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "6.3"
coverage_type: reinforcement
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 23 Curriculum: Emerging Technology — AI, Blockchain, and RPA in Business Processes

## Episode Overview
**Title:** "CPA ISC Episode 23: Emerging Technology: AI, Blockchain, and RPA in Business Processes"
**Duration:** 20-25 minutes
**Series:** Series 6 of 6 — Data Governance, Emerging Technology, and Comprehensive Review (Episode 3 of 4 in this series)
**Overall Episode:** 23 of 24
**Target Audience:** CPA (Certified Public Accountant) candidate actively studying with Gleim CPA Review for the ISC (Information Systems and Controls) Discipline section
**Gleim Study Unit:** 6.3 — Emerging Technology
**Exam Section:** Information Systems and Controls (ISC) — a CPA Evolution Discipline section

## Prerequisites
- Completion of Episode 22 — Data Analytics and Continuous Auditing/Monitoring (Gleim SU 6.2)
- Foundational understanding of IT General Controls (ITGCs) from Series 3 (change management, access controls, computer operations)
- Familiarity with Business Process Automation and ERP (Enterprise Resource Planning) systems from Episode 4 (Gleim SU 1.4), since this episode reinforces and extends those automation concepts

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1a:** Define artificial intelligence (AI) and machine learning (ML) and list common use cases in financial reporting and audit
- **LO2a:** List the core characteristics of blockchain/distributed ledger technology (DLT): immutability, decentralization, consensus mechanisms, smart contracts
- **LO3a:** Define robotic process automation (RPA) and identify the type of tasks RPA bots are best suited to automate

### Understand (Comprehension)
- **LO1b:** Explain why AI/ML outputs still require auditor evaluation, including the "black box" explainability problem and training data bias
- **LO2b:** Explain the practical control implications of immutability (strengthens evidence of occurrence, complicates error correction) and decentralization (raises segregation-of-duties questions)
- **LO3b:** Explain the access control and accountability risks created when RPA bots operate under a single generic/shared credential
- **LO4a:** Explain why governance frameworks for emerging technology extend traditional ITGC concepts (change management, access controls, computer operations) to AI models, blockchain nodes, and RPA bots

### Apply (Application)
- **LO1c:** Apply the concept of evaluating a specialist's work or system-generated data reliability to a scenario involving an AI-based audit tool
- **LO2c:** Apply the permissioned-vs-permissionless blockchain distinction to determine which model is more likely in an enterprise financial reporting context
- **LO3c:** Apply change management and credential-vaulting controls to a scenario where an underlying application changes and an RPA bot has not been reconfigured

### Analyze (Analysis)
- **LO2d:** Analyze a blockchain error scenario to determine whether a reversing/offsetting entry — rather than deletion — is the appropriate correction method
- **LO4b:** Analyze a technology adoption scenario to identify missing governance elements (risk assessment, business case, vendor/third-party risk management, ongoing monitoring)

### Evaluate (Evaluation)
- **LO3d:** Evaluate an RPA control environment to determine whether segregation of duties has been compromised by shared bot credentials — a common CPA exam MCQ pattern
- **LO4c:** Evaluate whether a company's emerging technology governance program adequately addresses ethical considerations and explainability for AI

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "The Robot Auditor and the Ledger That Can't Lie"
- Brief callback to Episode 22: continuous auditing and continuous monitoring increasingly run on analytics engines that quietly rely on AI/ML models under the hood — today we pull back the curtain on that engine
- Opening scenario: a controller proudly announces the company now uses "an AI tool" to flag unusual journal entries, a blockchain ledger for intercompany transactions, and RPA bots for reconciliations — and asks the audit team, "so we're basically automated now, right?"
- Set up the tension: automation doesn't eliminate audit risk, it relocates it — into the model, the ledger, and the bot's credentials

### 2. Foundation (5-6 minutes)
**AI/ML in Financial Reporting and Audit**
- Define artificial intelligence (AI) as broadly building systems that perform tasks normally requiring human intelligence, and machine learning (ML) as a subset of AI where models learn patterns from data rather than following explicit rules
- Core use cases: anomaly/outlier detection in journal entries, predictive analytics for risk assessment, natural language processing (NLP) for contract review and document analysis, automating repetitive audit procedures such as confirmation matching
- The critical nuance: AI/ML outputs are audit evidence, not audit conclusions — the auditor must still evaluate them
- The "black box" problem: some models (especially deep learning models) can't easily explain why they flagged something, which complicates the auditor's ability to test reliability
- Conceptual bridge: evaluating an AI tool is similar in concept to evaluating the work of a specialist, or evaluating the reliability of system-generated data — the auditor needs to understand the tool's inputs, logic, and limitations before relying on its output
- Bias risk: training data that reflects historical bias can produce systematically skewed outputs — a governance and audit risk consideration

### 3. Deep Dive (8-9 minutes)
**Blockchain/DLT Control Considerations and RPA Bot Risks**
- Blockchain/distributed ledger technology (DLT) core characteristics and their control implications:
  - **Immutability** — once recorded, transactions are extremely difficult to alter; this strengthens evidence of occurrence but complicates error correction, since fixing a mistake typically requires an offsetting/reversing entry rather than deleting or editing the original record
  - **Decentralization** — no single party controls the ledger; this raises questions about who has authority and access, directly relevant to segregation of duties
  - **Consensus mechanisms** — how the network agrees a transaction is valid (e.g., proof of work, proof of stake) before it's added to the chain
  - **Smart contracts** — self-executing code that runs when conditions are met; controls must focus on the completeness and accuracy of the code logic itself before deployment, because once deployed, smart contracts are often difficult to change
  - **Permissioned vs. permissionless (public) blockchains** — permissioned/private blockchains, which restrict who can read and write to the ledger, are far more common in enterprise settings and far more testable from an access control standpoint than open, permissionless public blockchains
- Robotic process automation (RPA) bots — what they are and what can go wrong:
  - Bots are software "robots" that mimic user actions (clicks, keystrokes, data entry) to automate rule-based, repetitive, high-volume tasks such as data entry and reconciliations
  - Risk: bots frequently run under a single generic/shared service credential rather than an individual user account — this breaks the ability to trace an action back to an individual, which is both an access control problem and a segregation-of-duties problem
  - Risk: because bots operate at high speed and volume, a flaw in the underlying logic doesn't just cause one error — it can propagate that error across thousands of transactions before anyone notices
  - Risk: change management is critical — if the underlying application or process changes and the bot isn't reconfigured, the bot will fail outright or, worse, keep running and produce incorrect results silently
  - Controls: change management over bot scripts, access controls and credential vaulting for bot service accounts, reconciliation and exception reporting, and periodic testing of bot logic against expected outcomes

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Full CPA exam-style MCQ walkthrough on RPA bots and segregation of duties, with wrong-answer elimination
- Exam tip: when a question describes a bot "running under a shared service account," think immediately of segregation of duties and accountability/traceability, not just generic "security"
- Exam tip: when a blockchain question mentions correcting an error, the right answer is almost always a reversing/offsetting entry, not deletion or edit of the original record
- Quick-fire scenario check: identify whether a described technology adoption scenario is missing a governance element (risk assessment, business case, vendor risk management, ongoing monitoring)

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- Recap: AI/ML — powerful for anomaly detection and analytics, but outputs still require auditor evaluation given the black-box/bias risk
- Recap: blockchain — immutability and decentralization are double-edged; they strengthen evidence but complicate error correction and access governance; smart contracts require pre-deployment control rigor
- Recap: RPA — shared credentials, error propagation at scale, and change management are the three risks to know cold
- Recap: governance — traditional ITGC concepts (change management, access controls, computer operations) extend to AI models, blockchain nodes, and RPA bots, plus new considerations like vendor/third-party risk, ethics, and explainability
- Preview: Episode 24 is the final episode of the entire ISC podcast — a comprehensive review pulling together all six series (Gleim SU 6.4)
- Gleim MCQ call-to-action: Study Unit 6.3, focusing on AI/ML evaluation nuance, blockchain error-correction logic, and RPA segregation-of-duties scenarios

## Key Concepts

1. **Artificial Intelligence (AI)** — Computer systems designed to perform tasks that normally require human intelligence, such as pattern recognition, judgment, and language understanding
2. **Machine Learning (ML)** — A subset of AI in which models learn patterns from data and improve performance without being explicitly programmed with rules for every scenario
3. **Natural Language Processing (NLP)** — An AI/ML technique enabling computers to interpret and analyze human language, used in audit for contract review and document analysis
4. **Black Box Model / Explainability Risk** — The risk that a complex AI/ML model cannot clearly show why it produced a given output, complicating the auditor's ability to test its reliability as an evidence source
5. **Blockchain / Distributed Ledger Technology (DLT)** — A decentralized, shared digital ledger technology in which transactions are recorded across multiple participants and are extremely difficult to alter once confirmed
6. **Immutability** — The blockchain characteristic that once a transaction is recorded, it cannot easily be altered or deleted; errors require an offsetting/reversing entry rather than a correction to the original record
7. **Smart Contract** — Self-executing code on a blockchain that automatically carries out predefined actions when specified conditions are met; difficult to modify once deployed
8. **Permissioned vs. Permissionless Blockchain** — Permissioned (private) blockchains restrict who can read/write and are common in enterprise settings; permissionless (public) blockchains are open to anyone and harder to control from an access standpoint
9. **Robotic Process Automation (RPA)** — Software "robots" that mimic human user actions to automate rule-based, repetitive tasks such as data entry and reconciliations
10. **Shared/Generic Credential Risk** — The risk that an RPA bot operating under one shared service account cannot have its actions traced to an individual, undermining accountability and segregation of duties
11. **Technology Governance Framework** — A formal structure of risk assessment, business case justification, extended IT General Controls (ITGCs), vendor/third-party risk management, and ongoing monitoring applied before and after adopting emerging technology

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands IT General Controls (ITGCs): change management, access controls, computer operations
- Understands basic ERP (Enterprise Resource Planning) automation concepts from Episode 4
- Has completed Episode 22 on data analytics and continuous auditing/monitoring

### Exit Level (After This Episode)
- Can explain how AI/ML is used in financial reporting and audit, and why outputs still require auditor evaluation
- Can identify the control considerations unique to blockchain/DLT: immutability, decentralization, consensus, smart contracts, permissioned vs. permissionless
- Can identify the risks and controls associated with RPA bots, especially shared-credential and change management risk
- Can identify governance considerations for adopting any emerging technology in a business process

### Short-Term (After Gleim SU 6.3 MCQs)
- Can answer MCQs on AI/ML evaluation nuance with 75%+ accuracy
- Can correctly apply the "reversing entry, not deletion" rule to blockchain error scenarios
- Can identify segregation-of-duties failures in RPA bot scenarios

## Free Reference Resources

1. **NIST (National Institute of Standards and Technology) AI Risk Management Framework (AI RMF 1.0)**
   - https://www.nist.gov/itl/ai-risk-management-framework
   - Authoritative federal framework for governing AI risk, including explainability and bias considerations

2. **AICPA & CIMA — Emerging Technology and Information Systems and Controls (ISC) Exam Blueprints**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested on the ISC Discipline section, including emerging technology topics

3. **ISACA — Blockchain and Distributed Ledger Technology Audit Guidance**
   - https://www.isaca.org/resources
   - Practitioner guidance on auditing blockchain implementations and control considerations for DLT

4. **AICPA — Guide to Auditing With Emerging Technologies (Robotic Process Automation and AI)**
   - https://www.aicpa.org/resources/toolkit/emerging-technologies
   - Practice guidance on evaluating RPA bots and AI-assisted audit tools as part of the audit process

5. **ISACA — COBIT (Control Objectives for Information and Related Technologies) Governance Framework**
   - https://www.isaca.org/resources/cobit
   - IT governance framework often cross-referenced when extending ITGC concepts to emerging technology adoption

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you list at least three ways AI/ML is used in financial reporting and audit?
- What are the four to five core characteristics of blockchain/DLT, and what control implication does each carry?
- Why is a bot running under a shared credential a segregation-of-duties problem?

### Application Check (Apply/Analyze)
- Given a scenario describing an AI tool that flags journal entries, what should the auditor do before relying on its output?
- Given a blockchain error scenario, is the correct fix a reversing entry or a deletion — and why?
- Given a scenario where an ERP (Enterprise Resource Planning) module changes but the RPA bot wasn't updated, what control failed?

### Exam Readiness Check (Evaluate)
- Can you evaluate whether a described RPA control environment has a segregation-of-duties gap?
- Can you evaluate whether a company's technology governance program addresses risk assessment, vendor risk, and explainability?

## CPA Exam MCQ Themes for Gleim SU 6.3
1. **AI/ML evaluation nuance** — why auditor evaluation of model outputs is still required (black box, bias)
2. **Blockchain error correction** — reversing/offsetting entry vs. deletion
3. **RPA shared-credential risk** — segregation of duties and traceability
4. **Emerging technology governance** — risk assessment, business case, extended ITGCs, vendor risk, explainability
