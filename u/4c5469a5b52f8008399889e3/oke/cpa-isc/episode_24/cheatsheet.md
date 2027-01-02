# Episode 24 Cheat Sheet: ISC Master Cross-Series Review

## Highest-Yield Item Per Series — Know Cold

| Series | Episodes | Highest-Yield Item |
|---|---|---|
| 1. Information Systems and Data Management | 1–4 | TPS captures, MIS summarizes, DSS analyzes for decisions; data lakes are schema-on-read, data warehouses are schema-on-write |
| 2. IT Infrastructure and Networks | 5–8 | IDS detects/alerts, IPS detects/blocks; customer always retains data/access responsibility under the shared responsibility model regardless of IaaS/PaaS/SaaS |
| 3. IT General and Application Controls | 9–12 | Four ITGC categories (access, change management, computer operations, program development) must be effective before any application control can be relied upon |
| 4. Security and Privacy | 13–16 | Authentication = who you are; Authorization = what you can do; controller determines purpose/means, processor acts on instruction |
| 5. SOC Engagements | 17–20 | Type 1 = design only, as of a point in time; Type 2 = design + operating effectiveness, over a period (auditor-preferred) |
| 6. Data Governance, Emerging Tech | 21–24 | Data Owner is accountable; Data Steward and Data Custodian execute; continuous auditing = auditor, continuous monitoring = management |

## Combined Exam Traps — Across the Whole Podcast

| # | Trap | Correct Framing |
|---|------|-----------------|
| 1 | "The DSS just generates the routine daily report" | That's MIS — DSS supports unstructured/semi-structured decisions with models and analytics |
| 2 | "The data lake requires a strict schema before loading" | Wrong — that's a data warehouse; lakes are schema-on-read |
| 3 | "IDS blocks malicious traffic" | Wrong — IDS only detects and alerts; IPS is the one that blocks |
| 4 | "SaaS means the customer has no security responsibility" | Wrong — the customer always owns their own data and access management under the shared responsibility model |
| 5 | "The control's design was solid, so the auditor can rely on it" | Not sufficient — operating effectiveness must also be tested, especially for automated/ITGC-dependent controls |
| 6 | "A SOC 1 Type 1 report is just as good as a Type 2 for reliance purposes" | Wrong — Type 1 is design-only at a point in time; Type 2 tests operating effectiveness over a period and is preferred |
| 7 | "Getting the SOC 1 report is the end of the auditor's work" | Wrong — the user auditor must still verify CUECs (Complementary User Entity Controls) are implemented at the user entity |
| 8 | "The Data Steward is accountable when data quality fails" | Wrong — the Data Owner is accountable; Steward/Custodian execute day-to-day work |
| 9 | "A cloud host that stores data on the client's instructions is a data controller" | Wrong — that's a processor; the controller determines purpose and means |
| 10 | "An RPA bot needs less access governance than a human employee" | Wrong — bots inherit the same access as the human user they're modeled on, and can execute errors at machine speed |

## Key Acronyms — Full Cross-Series Index

| Acronym | Full Name |
|---------|-----------|
| ISC | Information Systems and Controls |
| AUD | Auditing and Attestation |
| FAR | Financial Accounting and Reporting |
| REG | Taxation and Regulation |
| BAR | Business Analysis and Reporting |
| TCP | Tax Compliance and Planning |
| TPS | Transaction Processing System |
| MIS | Management Information System |
| DSS | Decision Support System |
| SDLC | Systems Development Life Cycle |
| ERP | Enterprise Resource Planning |
| RPA | Robotic Process Automation |
| OSI | Open Systems Interconnection (model) |
| LAN / WAN | Local Area Network / Wide Area Network |
| VPN | Virtual Private Network |
| IDS / IPS | Intrusion Detection System / Intrusion Prevention System |
| IaaS / PaaS / SaaS | Infrastructure as a Service / Platform as a Service / Software as a Service |
| BCP / DRP | Business Continuity Planning / Disaster Recovery Planning |
| RTO / RPO | Recovery Time Objective / Recovery Point Objective |
| ITGC | IT General Controls |
| CIA (triad) | Confidentiality, Integrity, Availability |
| MFA | Multi-Factor Authentication |
| SSO | Single Sign-On |
| PKI | Public Key Infrastructure |
| GDPR | General Data Protection Regulation |
| CCPA | California Consumer Privacy Act |
| SOC | System and Organization Controls |
| ICFR | Internal Control over Financial Reporting |
| CUEC | Complementary User Entity Control |
| KRI / KPI | Key Risk Indicator / Key Performance Indicator |
| AI / ML | Artificial Intelligence / Machine Learning |
| AICPA | American Institute of Certified Public Accountants |
| NASBA | National Association of State Boards of Accountancy |
| CPA | Certified Public Accountant |

## Quick Reference: The Two AUD Bridges

### Bridge 1 — ITGC Reliance in an Integrated Audit
| Step | What Happens |
|------|-------------|
| 1 | Auditor wants to rely on an automated/IT-dependent control (e.g., three-way match, system-calculated depreciation) to cut substantive testing |
| 2 | Auditor must first test the four ITGC categories supporting that control: access, change management, computer operations, program development |
| 3 | If ITGCs are effective → reliance on the automated control is supportable |
| 4 | If ITGCs are ineffective → reliance is NOT supportable; auditor must increase substantive testing |

### Bridge 2 — SOC Report Reliance
| Step | What Happens |
|------|-------------|
| 1 | Client (user entity) uses a service organization (e.g., payroll processor, cloud host) for something relevant to financial reporting |
| 2 | User auditor obtains a SOC 1 report — Type 2 preferred (operating effectiveness over a period) |
| 3 | User auditor evaluates whether CUECs described in the report are actually implemented at the user entity |
| 4 | User auditor considers scope, period covered, and any exceptions/qualifications in the service auditor's report |
| 5 | Only after all of this can the auditor rely on the SOC 1 report as evidence, instead of visiting the service organization directly |

## Final Review Focus — Exam-Day Readiness (Not Just SU 6.4)

1. **Pull your Gleim performance report** and identify your lowest-scoring series across all six — spend remaining review time there, not on material you've already mastered
2. **Drill interleaved testlets** — mix questions from multiple series in one sitting to simulate the real exam's non-sequential structure
3. **Re-verify the accountability vs. responsibility distinction** — it appears in ITGC segregation of duties (Series 3) and data governance roles (Series 6) under different names
4. **Re-verify Type 1 vs. Type 2 logic** — it appears in SOC engagements (Series 5) and echoes the design-vs-operating-effectiveness distinction from ITGC testing (Series 3)
5. **Rehearse both AUD bridges out loud** — ITGC reliance and SOC report reliance are exactly the kind of cross-section concept CPA Evolution likes to test
6. **Confirm your state board's licensure requirements** — 150-hour rule, experience verification, and ethics exam requirements vary by state; look this up directly rather than assuming
