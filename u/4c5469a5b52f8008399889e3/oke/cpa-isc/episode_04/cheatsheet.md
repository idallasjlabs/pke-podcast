# Episode 4 Cheat Sheet: Business Process Automation and ERP Systems

## ERP — The Integration Model

| Concept | Description |
|---------|-------------|
| **Enterprise Resource Planning (ERP)** | Integrated suite managing finance, HR, procurement, inventory, manufacturing, sales via one shared database |
| **Shared Master Data** | Same customer/vendor/chart-of-accounts records used across every module |
| **Straight-Through Processing** | One transaction flows automatically across modules with no manual re-entry |
| **Before ERP** | Siloed systems requiring manual reconciliation and re-keying |

> **Mnemonic:** "One Database, One Business" — ERP's whole value proposition in four words.

## Risks and Controls — Highly Automated Environments

| Risk | Description | Control |
|------|-------------|---------|
| **Concentration Risk** | One error/unauthorized change propagates across many processes | Configuration change controls, exception reports |
| **Access Risk (SoD)** | Broad access → one user creates vendor AND approves payment | Role-based access control (RBAC), automated SoD matrices |
| **Stale Access** | Access no longer matches current job role | Periodic access recertification |
| **Automated Control Consistency** | Applies to 100% of transactions — great if correct, bad if misconfigured | Configuration testing + change management (not sampling) |

> **Key distinction from AUD:** Manual controls → test a **sample** (humans are inconsistent). Automated controls → test **configuration and change history** (machines are consistent — for better or worse).

## RPA vs. Traditional System Integration

| | RPA (Robotic Process Automation) | Traditional Integration |
|---|-----------------------------------|--------------------------|
| **Operates At** | Presentation/UI layer | Data/system layer |
| **Mechanism** | Bot mimics human clicking/typing on screens | APIs / middleware exchange data directly |
| **Requires System Changes?** | No | Yes |
| **Speed/Cost to Implement** | Fast, low-cost | Slower, more structural |

> **Test:** Does the scenario describe something "logging in," "clicking," or "typing" into a screen? → RPA. Does it describe systems "exchanging data" with no visible screen interaction? → Integration.

## Exam Traps to Avoid

1. **Calling RPA "system integration"** → WRONG. RPA mimics a human at the UI layer; it doesn't connect systems at the data layer
2. **"ERP eliminates the need for segregation of duties"** → WRONG. Access still must be deliberately restricted and configured (RBAC)
3. **Assuming automated controls need only be tested once and never again** → WRONG. Any unauthorized configuration change requires re-testing
4. **Describing vendor-creation + payment-approval access as a "benefit"** → WRONG. That's a classic segregation-of-duties weakness/fraud risk
5. **Treating ERP modules as independently auditable** → WRONG. A single weakness can affect multiple financial statement areas due to integration

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ERP | Enterprise Resource Planning |
| RPA | Robotic Process Automation |
| API | Application Programming Interface |
| RBAC | Role-Based Access Control |
| ITGC | IT General Controls |
| SoD | Segregation of Duties |

## Homework: Gleim SU 1.4 MCQ Focus Areas

1. ERP integration model — shared database, straight-through processing
2. Automation-specific risks and controls (concentration risk, RBAC, SoD conflicts)
3. RPA vs. traditional system integration — presentation layer vs. data layer

## Series 1 Complete

Episodes 1-4 cover the full foundation of Gleim ISC Study Unit 1: information systems components → data management → SDLC → business process automation and ERP. Series 2 begins with Episode 5 on IT infrastructure and cloud computing (Gleim SU 2.1).
