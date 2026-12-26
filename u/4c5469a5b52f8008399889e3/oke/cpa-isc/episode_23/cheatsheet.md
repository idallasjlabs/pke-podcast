# Episode 23 Cheat Sheet: Emerging Technology — AI, Blockchain, and RPA

## Artificial Intelligence (AI) / Machine Learning (ML) — Know Cold

| Use Case | What It Does | Audit Risk Consideration |
|---|---|---|
| Anomaly/outlier detection | Flags journal entries that don't fit learned "normal" patterns | Auditor must evaluate reliability of flags, not just accept them |
| Predictive analytics | Predicts risk areas using historical data | Model quality depends on data quality and relevance |
| Natural language processing (NLP) | Reads/interprets contracts and documents | Still requires human review of flagged clauses |
| Automating repetitive procedures | E.g., confirmation matching | Reduces manual effort, but underlying matching logic must be tested |

> **Core rule:** AI/ML output = audit evidence, NOT an audit conclusion. The auditor must always evaluate it — same concept as evaluating a specialist's work or system-generated data reliability.

### AI/ML Risk Factors
| Risk | Why It Matters |
|---|---|
| "Black box" models | Model can't explain its own reasoning — an explainability problem |
| Training data bias | Historical bias in data can produce systematically skewed outputs |

## Blockchain / Distributed Ledger Technology (DLT) — Characteristics and Control Implications

| Characteristic | Definition | Control Implication |
|---|---|---|
| Immutability | Once recorded, transactions are very hard to alter | Strengthens evidence of occurrence; errors require a **reversing/offsetting entry**, not deletion |
| Decentralization | No single party controls the ledger | Raises segregation-of-duties and authority/access questions |
| Consensus mechanisms | How the network validates a transaction (e.g., proof of work, proof of stake) | Validation gatekeeper before permanent record |
| Smart contracts | Self-executing code triggered by conditions | Controls must focus on code accuracy **before** deployment — hard to change after |
| Permissioned vs. permissionless | Private (restricted) vs. public (open) blockchains | Permissioned = far more common/controllable in enterprise settings; supports access control testing |

> **Memory trick:** "Reverse, don't erase." Blockchain errors get corrected the same way a closed-period ledger error would — an offsetting/reversing entry followed by the correct entry.

## Robotic Process Automation (RPA) — Risks and Controls

| Risk | Description | Control |
|---|---|---|
| Shared/generic credentials | Bots often run under one service account, not an individual user | Credential vaulting; consider individual bot accountability logging |
| Error propagation at scale | Wrong logic = errors at high speed and volume | Periodic testing of bot logic against expected outcomes |
| Change management failure | Underlying app/process changes but bot isn't reconfigured | Formal change management over bot scripts |
| Lack of monitoring | Bot actions go unreviewed | Reconciliation and exception reporting |

> **Memory trick:** "SEC-C" — **S**hared credentials, **E**rror propagation, **C**hange management, **C**omputer operations/monitoring — the four RPA risk/control pairs.

## Emerging Technology Governance Checklist

| Governance Element | What It Covers |
|---|---|
| Risk assessment | Performed **before** deployment of any new technology |
| Documented business case | Justifies why the technology is being adopted |
| Extended IT General Controls (ITGCs) | Change management, access controls, computer operations — applied to AI models, blockchain nodes, RPA bots |
| Vendor/third-party risk management | Required when using external AI models or joining blockchain networks not fully controlled internally |
| Ongoing monitoring | Governance continues after go-live, not just at launch |
| Risk appetite alignment | Adoption decisions must match organizational risk tolerance |
| Ethics and explainability (AI-specific) | Can the organization explain why the model reached its conclusions? |

## Exam Traps to Avoid

1. **"The auditor can rely on the AI tool's output without further testing"** → WRONG. Always requires auditor evaluation
2. **"Correct a blockchain error by deleting/editing the original entry"** → WRONG. Use a reversing/offsetting entry
3. **"RPA bots need only security controls, not segregation of duties"** → WRONG. Shared credentials directly threaten segregation of duties
4. **"Smart contracts can be easily patched after deployment"** → WRONG. Often very difficult to change once live — pre-deployment testing is critical
5. **"Public/permissionless blockchains are the norm in enterprise financial reporting"** → WRONG. Permissioned/private blockchains are far more common and controllable
6. **Vocabulary mixing** — an RPA scenario using blockchain vocabulary (e.g., "consensus mechanism") in an answer choice is usually a trap — eliminate it

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| AI | Artificial Intelligence |
| ML | Machine Learning |
| NLP | Natural Language Processing |
| RPA | Robotic Process Automation |
| DLT | Distributed Ledger Technology |
| ITGC | IT General Controls |
| ERP | Enterprise Resource Planning |
| SOC | System and Organization Controls |
| CPA | Certified Public Accountant |
| ISC | Information Systems and Controls |
| NIST | National Institute of Standards and Technology |
| COBIT | Control Objectives for Information and Related Technologies |
| AICPA | American Institute of Certified Public Accountants |
| ISACA | Information Systems Audit and Control Association |

## Homework: Gleim SU 6.3 MCQ Focus Areas

1. Why AI/ML outputs still require auditor evaluation (black box, bias)
2. Blockchain error correction — reversing/offsetting entry vs. deletion
3. RPA shared-credential risk and segregation-of-duties impact
4. Emerging technology governance elements — risk assessment, business case, extended ITGCs, vendor risk, explainability
