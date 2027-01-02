# Episode 23 Show Notes: Emerging Technology — AI, Blockchain, and RPA in Business Processes

## Episode Summary

In this episode, Professor Matilda Reyes walks through Gleim Study Unit 6.3 — Emerging Technology, connecting Episode 22's discussion of data analytics and continuous auditing/monitoring to the artificial intelligence (AI) and machine learning (ML) engines that increasingly power those tools. We cover how AI/ML is used in financial reporting and audit, the unique control considerations of blockchain/distributed ledger technology (DLT), the risks and controls associated with robotic process automation (RPA) bots, and the governance framework organizations need before adopting any emerging technology. We close with two full CPA exam-style multiple choice question (MCQ) walkthroughs.

**Gleim Study Unit:** 6.3 — Emerging Technology
**Exam Section:** Information Systems and Controls (ISC) — a CPA Evolution Discipline section
**Overall Episode:** 23 of 24 (Series 6 of 6, Episode 3 of 4 in this series)

## Key Takeaways

1. **AI/ML outputs are audit evidence, not audit conclusions** — the auditor must still evaluate the reliability, explainability, and potential bias of any AI/ML tool before relying on its output
2. **Blockchain immutability cuts both ways** — it strengthens evidence of transaction occurrence but complicates error correction; corrections require an offsetting/reversing entry, not deletion or direct editing
3. **Blockchain decentralization raises segregation-of-duties questions** — with no single point of control, access and authority must be evaluated differently than in a centralized system
4. **RPA bots running under shared/generic credentials break individual accountability** — this is a segregation-of-duties and access control problem, not just a "security" issue
5. **Emerging technology governance extends existing IT General Controls (ITGCs)** — change management, access controls, and computer operations concepts apply to AI models, blockchain nodes, and RPA bots, plus new considerations like vendor risk, ethics, and explainability

## Key Concepts Explained

### Artificial Intelligence (AI) and Machine Learning (ML) in Audit
AI is the broad discipline of building systems that perform tasks normally requiring human intelligence; ML is a subset where models learn patterns from data. Common audit and financial reporting use cases:
- Anomaly/outlier detection in journal entries
- Predictive analytics for risk assessment
- Natural language processing (NLP) for contract review and document analysis
- Automating repetitive procedures (e.g., confirmation matching)

The key nuance: "black box" models can lack explainability, and training data can carry bias — so the auditor must evaluate the tool the same way they'd evaluate a specialist's work or system-generated data reliability, rather than accepting its output at face value.

### Blockchain / Distributed Ledger Technology (DLT)
A decentralized, shared digital ledger where confirmed transactions are extremely difficult to alter. Core characteristics: immutability, decentralization, consensus mechanisms (e.g., proof of work, proof of stake), smart contracts (self-executing code, hard to change post-deployment), and permissioned (private) vs. permissionless (public) models — permissioned is far more common and controllable in enterprise settings.

### Robotic Process Automation (RPA)
Software "robots" that mimic human user actions to automate rule-based, repetitive tasks like data entry and reconciliations. Key risks: shared/generic credentials (breaks traceability to an individual), error propagation at speed and volume, and change management failures when the underlying application changes and the bot isn't reconfigured.

### Comparison Table: Control Considerations by Technology

| Dimension | Artificial Intelligence (AI) / Machine Learning (ML) | Blockchain / Distributed Ledger Technology (DLT) | Robotic Process Automation (RPA) |
|---|---|---|---|
| **Core risk** | Black-box explainability; bias in training data | Immutability complicates error correction; decentralization complicates authority/access | Shared/generic credentials break individual accountability |
| **Accountability challenge** | Auditor must evaluate model reliability, not just accept output | No single administrator; segregation of duties must be re-evaluated across network participants | Bot actions can't be traced to an individual user |
| **Change control focus** | Ongoing monitoring of model performance and drift | Smart contract logic must be validated **before** deployment (hard to change after) | Bot scripts must be updated whenever the underlying process/application changes |
| **Primary control response** | Evaluate tool reliability like a specialist's work; test for bias; require explainability | Use permissioned (not permissionless) networks; correct errors via reversing entries; restrict read/write access | Change management, credential vaulting, exception reporting, periodic logic testing |
| **Governance extension needed** | Ethics and explainability standards | Access governance for network participants | Extended ITGC (IT General Controls) applied to bot "users" |

## Exam Tips

- **AI/ML nuance:** Never pick an answer that says the auditor can simply "rely on" or "accept" an AI tool's output without evaluation — that's always wrong
- **Blockchain error correction:** The correct fix is always a reversing/offsetting entry, never deletion or direct editing of the original record
- **RPA shared credentials:** When a scenario describes bots on a shared service account, think segregation of duties and traceability, not just "security"
- **Vocabulary traps:** The exam often borrows correct-sounding vocabulary from an adjacent sub-topic (e.g., "consensus mechanism" in an RPA question) — if the term doesn't match the scenario's technology, eliminate it
- **Permissioned vs. permissionless:** Enterprise financial reporting scenarios almost always point to permissioned (private) blockchains as the more controllable, testable model

## MCQ Practice Themes (Gleim SU 6.3)

1. AI/ML evaluation nuance — why auditor evaluation of model outputs is still required
2. Blockchain error correction — reversing/offsetting entry vs. deletion
3. RPA shared-credential risk — segregation of duties and traceability
4. Emerging technology governance — risk assessment, business case, extended ITGCs, vendor risk, explainability

## References

- [NIST AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework)
- [AICPA & CIMA — ISC Exam Blueprints](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)
- [ISACA — Blockchain and Distributed Ledger Technology Audit Guidance](https://www.isaca.org/resources)
- [AICPA — Guide to Auditing With Emerging Technologies (RPA and AI)](https://www.aicpa.org/resources/toolkit/emerging-technologies)
- [ISACA — COBIT Governance Framework](https://www.isaca.org/resources/cobit)

## Next Episode

**Episode 24: ISC Comprehensive Review: Putting It All Together** — the final episode of the entire ISC (Information Systems and Controls) podcast. A comprehensive review synthesizing all six series, applying multi-topic scenarios to exam-style questions, and identifying high-weight areas and common exam traps (Gleim SU 6.4).
