# Episode 24 Show Notes: ISC Comprehensive Review — Putting It All Together

## Episode Summary

The series finale and podcast finale. Professor Matilda Reyes and the host close out the entire 24-episode CPA ISC (Information Systems and Controls) Exam Prep podcast with a rapid-fire, segment-by-segment recap across all six series — Information Systems and Data Management, IT Infrastructure and Networks, IT General and Application Controls, Security and Privacy, SOC Engagements, and Data Governance/Emerging Technology. The episode includes a fully integrated three-series practice scenario, explicit connections to AUD (Auditing and Attestation), and closes with a genuine celebration: this candidate has now completed AUD, FAR (Financial Accounting and Reporting), REG (Taxation and Regulation), and ISC — all four CPA Exam sections — through this podcast.

**Gleim Study Unit:** 6.4 — Comprehensive Review
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **Series 1 (Information Systems and Data Management):** TPS/MIS/DSS (Transaction Processing Systems/Management Information Systems/Decision Support Systems) hierarchy; databases (schema-on-write) vs. data lakes (schema-on-read); SDLC (Systems Development Life Cycle) phases; RPA (Robotic Process Automation) bots inherit human-level access risk
2. **Series 2 (IT Infrastructure and Networks):** IDS detects/alerts vs. IPS detects/blocks; IaaS/PaaS/SaaS shared responsibility model — customer always owns data and access management; RTO (Recovery Time Objective, how long you can be down) vs. RPO (Recovery Point Objective, how much data loss is tolerable)
3. **Series 3 (IT General and Application Controls):** Four ITGC (IT General Controls) categories — access, change management, computer operations, program development; design effectiveness (would it work) vs. operating effectiveness (did it actually work, consistently, over the period)
4. **Series 4 (Security and Privacy):** CIA triad (Confidentiality/Integrity/Availability); authentication (who you are) vs. authorization (what you can do); symmetric vs. asymmetric encryption and PKI (Public Key Infrastructure); GDPR/CCPA controller vs. processor distinction
5. **Series 5 (SOC Engagements):** SOC 1 (ICFR-relevant) vs. SOC 2 (Trust Services Criteria) vs. SOC 3 (general-use); Type 1 (design only) vs. Type 2 (design + operating effectiveness, preferred); complementary user entity controls (CUECs) require verification at the user entity
6. **Series 6 (Data Governance, Emerging Technology):** Data Owner (accountable) vs. Steward/Custodian (execution); continuous auditing (auditor-performed) vs. continuous monitoring (management-performed); AI/ML, blockchain, and RPA control considerations
7. **Cross-section connections to AUD:** ITGC testing is the prerequisite for relying on automated controls in an integrated audit; SOC 1 report reliance requires evaluating CUECs, scope, period, and any noted exceptions — never a substitute for the user auditor's own judgment

## Key Concepts Explained

### The Six-Series Map
| Series | Episodes | Core Topics |
|---|---|---|
| 1. Information Systems and Data Management | 1–4 | TPS/MIS/DSS, databases/warehouses/data lakes, SDLC, ERP/RPA |
| 2. IT Infrastructure and Networks | 5–8 | Hardware/software/cloud, OSI model, LAN/WAN/VPN/firewalls/IDS/IPS, IaaS/PaaS/SaaS, BCP/DRP/RTO/RPO |
| 3. IT General and Application Controls | 9–12 | Four ITGC categories, input/processing/output controls, segregation of duties, design vs. operating effectiveness |
| 4. Security and Privacy | 13–16 | CIA triad, authentication/authorization/MFA/SSO, encryption/PKI, GDPR/CCPA |
| 5. SOC Engagements | 17–20 | SOC 1/2/3, Type 1 vs. Type 2, subservice organizations, CUECs |
| 6. Data Governance, Emerging Tech, Comprehensive Review | 21–24 | Data governance roles, data quality/lineage, continuous auditing/monitoring, AI/blockchain/RPA, this comprehensive review |

### Recurring Trap Language Across ISC
| Pattern | Where It Appears |
|---|---|
| Accountability vs. responsibility (Owner vs. Steward/Custodian) | Data governance, segregation of duties |
| "Detects/alerts" vs. "detects/blocks" | Network security (IDS vs. IPS) |
| Design effectiveness vs. operating effectiveness | ITGC testing, SOC report types (Type 1 vs. Type 2) |
| "Who determines purpose and means" (controller) vs. "who processes on instruction" (processor) | Privacy regulations (GDPR/CCPA) |

### Integrated Scenario Recap
Meridian Manufacturing outsources payroll to a service organization and wants to rely on an automated three-way match (purchase order/receiving report/invoice) to reduce substantive testing over accounts payable. The auditor holds a SOC 1 Type 2 report from the payroll provider describing a complementary user entity control (CUEC) requiring Meridian to review and approve payroll register changes. During fieldwork, the auditor finds three undocumented, unauthorized changes to the AP matching logic.
- **ITGC conclusion (Series 3):** The undocumented changes are a change-management (ITGC) failure. The auditor cannot rely on the automated three-way match regardless of its design and must increase substantive testing over accounts payable.
- **SOC reliance conclusion (Series 5):** A Type 2 report is the right type to have obtained, but obtaining it isn't sufficient — the auditor must verify Meridian is actually performing the CUEC (reviewing/approving payroll register changes) before relying on the payroll provider's control environment.
- **Data governance conclusion (Series 6):** The Controller, as Data Owner of the general ledger domain, is accountable for any resulting data quality issue, even though a Steward or Custodian would perform the technical remediation.

## Exam Tips

- Practice **topic-switching** — the real exam interleaves series within a single testlet, not in the order you studied them
- Review Gleim performance data and **remediate any series scoring below 75%** before exam day
- Watch for the **same trap patterns wearing different disguises** across series — accountability vs. responsibility, and design vs. operating effectiveness, repeat throughout ISC
- A SOC 1 Type 2 report is preferred over Type 1, but reading it is only half the job — CUEC verification at the user entity is the other half
- ITGCs are the foundation: no effective ITGCs, no reliance on the automated controls built on top of them

## MCQ Practice Themes (Gleim SU 6.4)

1. Cross-series integrated scenarios (e.g., an ITGC failure that blocks reliance on an automated control, layered with SOC report and data governance judgment in the same fact pattern)
2. High-weight area prioritization — ITGCs, security/privacy, and SOC engagements carry substantial weight across the ISC blueprint
3. Recognizing recurring trap language across series — accountability/responsibility splits, Type 1/Type 2, design/operating effectiveness
4. ISC-to-AUD bridges — ITGC reliance in an integrated audit and SOC 1 report reliance with CUEC evaluation

## References

- [AICPA & CIMA — CPA Exam Blueprints (ISC Section)](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)
- [AICPA — CPA Evolution: Core and Discipline Model](https://www.aicpa.org/becomeacpa/cpaevolution)
- [NASBA — CPA Exam Score Releases](https://www.nasba.org/exams/cpaexam/scorereleases/)
- [AICPA — CPA Licensure Requirements Overview](https://www.aicpa.org/becomeacpa/licensure)
- [NASBA — State Boards of Accountancy Directory](https://www.nasba.org/stateboards/)

## Next Episode

**None — this is the series finale and the podcast finale.** This closes all 24 episodes of the CPA ISC Exam Prep podcast, and it closes this candidate's full Uniform CPA Examination preparation journey: AUD, FAR, REG, and ISC — all three Core sections plus their chosen Discipline section — all four have now been prepared through this podcast series.

**Congratulations.** Whatever stage of testing or licensure you're at right now, completing structured prep across all four CPA Exam sections is a genuine achievement. Practical next steps: watch for your score release through your state board's or NASBA's (National Association of State Boards of Accountancy) candidate portal once you've sat for any remaining sections, and when all four are passed, begin the state-specific CPA licensure application process — generally the 150-hour education requirement, all four exam sections passed, verified relevant work experience signed off by a licensed CPA, and in some states a separate ethics exam. Confirm the exact requirements with your own state board of accountancy, since they vary.

For context — and for any candidate who finds this podcast next — Information Systems and Controls (ISC) was one of three Discipline section choices under the CPA Evolution model. The other two, Business Analysis and Reporting (BAR) and Tax Compliance and Planning (TCP), remain there for anyone charting a different path. This candidate chose ISC, and six series later, that choice paid off.
