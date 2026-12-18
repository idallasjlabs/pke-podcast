# Episode 3 Show Notes: Systems Development Life Cycle (SDLC)

## Episode Summary

This gap-fill episode drills into the systems development life cycle (SDLC), focusing on the distinctions candidates most commonly miss: the sequential phases of the traditional waterfall model, how Agile methodology differs in structure and control implementation, the role and timing of user acceptance testing (UAT), and the change management controls — including segregation of duties — that protect financial reporting integrity during system implementation.

**Gleim Study Unit:** 1.3 — Systems Development Life Cycle
**Exam Section:** Information Systems and Controls (ISC)
**Coverage Type:** Gap-fill (targeted precision on commonly missed distinctions)

## Key Takeaways

1. **Waterfall SDLC is sequential:** planning → analysis → design → development → testing → implementation → maintenance — each phase completes before the next begins
2. **Agile is iterative:** short sprints (1-4 weeks), cross-functional teams, evolving requirements — controls exist but are implemented differently than in waterfall
3. **Three testing levels, don't confuse them:** unit testing (developer, individual components) → system/integration testing (technical, whole system) → user acceptance testing (business users, real-world validation, final gate before go-live)
4. **Change management controls** include formal approval, segregation of duties, pre-deployment testing, documented migration approval, rollback plans, and post-implementation review
5. **Design effectiveness vs. operating effectiveness** applies to IT controls just as it does to manual controls in AUD — a segregation-of-duties policy that isn't backed by actual access restrictions is a paper control, not an operating one

## Key Concepts Explained

### Waterfall SDLC Phases (Sequential)
1. Planning / Feasibility
2. Analysis (requirements definition, signed off by business users)
3. Design (system and technical architecture)
4. Development (coding/configuration)
5. Testing
6. Deployment / Implementation (go-live)
7. Maintenance

### Waterfall vs. Agile
| | Waterfall | Agile |
|---|-----------|-------|
| **Structure** | Sequential, linear phases | Iterative, short sprints (1-4 weeks) |
| **Requirements** | Fixed upfront | Expected to evolve with feedback |
| **Documentation** | Heavy, phase-gated sign-offs | Lighter, built into sprint cadence |
| **Best Fit** | Stable, well-defined requirements | Rapidly changing business needs |
| **Control Implementation** | Phase-gate approvals | Sprint-level demos/sign-offs |

### Three Levels of Testing
| Level | Performed By | Validates |
|-------|-------------|-----------|
| **Unit Testing** | Developers | Individual components in isolation |
| **System/Integration Testing** | IT/technical staff | Components working together technically |
| **User Acceptance Testing (UAT)** | Business users | Real-world business scenarios before go-live |

### Change Management Controls
- Formal change request and approval process
- Segregation of duties (developers cannot unilaterally deploy their own code to production)
- Pre-deployment testing, including UAT where appropriate
- Documented approval before production migration
- Rollback / contingency plan
- Post-implementation review

## Exam Tips

- The exact number of named waterfall phases can vary by source (5-7) — the tested concept is the **sequential, linear** nature, not a fixed phase count
- Don't assume Agile means "no controls" — it means controls are implemented differently (e.g., sprint-level sign-offs)
- UAT ≠ system testing — UAT is business validation; system testing is technical integration
- A developer with the ability to migrate their own code to production, with no independent review, is a textbook segregation-of-duties weakness
- A policy without an enforced access restriction is a **design** control that fails on **operating effectiveness**

## MCQ Practice Themes (Gleim SU 1.3)

1. Waterfall SDLC phase sequencing and identification
2. Waterfall vs. Agile structural and control differences
3. Change management control weaknesses (segregation of duties, missing UAT, missing approvals)

## References

- [AICPA CPA Exam Blueprints — ISC Section](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)
- [NIST Special Publication 800-64 Rev. 2 — Security Considerations in the SDLC](https://csrc.nist.gov/pubs/sp/800/64/r2/final)
- [ISACA — Change Management and IT Governance Resources](https://www.isaca.org/resources/it-governance)
- [COSO Internal Control–Integrated Framework](https://www.coso.org/guidance-on-ic)
- [Project Management Institute — Agile Practice Guide Overview](https://www.pmi.org/pmbok-guide-standards/practice-guides/agile)

## Next Episode

**Episode 4:** Business Process Automation and ERP Systems — enterprise resource planning integration, automated process risks, and robotic process automation (RPA) vs. traditional integration (Gleim SU 1.4)
