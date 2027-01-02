# Episode 3 Cheat Sheet: Systems Development Life Cycle (SDLC)

## Waterfall SDLC — Sequential Phases

| # | Phase | What Happens | Memory Cue |
|---|-------|-------------|------------|
| 1 | Planning / Feasibility | Decide if the project is worth doing | **Plan** |
| 2 | Analysis | Define detailed requirements, get user sign-off | **Analyze** |
| 3 | Design | System and technical architecture | **Design** |
| 4 | Development | Build/configure the system | **Develop** |
| 5 | Testing | Verify the system works correctly | **Test** |
| 6 | Deployment / Implementation | Go-live | **Deploy** |
| 7 | Maintenance | Ongoing support and fixes | **Maintain** |

> **Mnemonic:** "**P**lease **A**lways **D**esign **D**ecent **T**ests **D**uring **M**aintenance" — Planning, Analysis, Design, Development, Testing, Deployment, Maintenance

> **Key concept, not just the list:** Waterfall is **sequential** — no phase starts before the prior one completes. Exact phase count (5-7) varies by source; the sequencing concept is what's tested.

## Waterfall vs. Agile

| | Waterfall | Agile |
|---|-----------|-------|
| **Approach** | Sequential, linear | Iterative, incremental (sprints) |
| **Requirements** | Fixed upfront | Evolve with feedback |
| **Sprint length** | N/A | Typically 1-4 weeks |
| **Documentation** | Heavy | Lighter, sprint-integrated |
| **Controls** | Phase-gate sign-offs | Sprint-level demos/approvals — still real controls, different form |

## Three Levels of Testing — Don't Confuse These

| Level | Who | What |
|-------|-----|------|
| **Unit Testing** | Developer | Individual component, in isolation |
| **System/Integration Testing** | IT/technical staff | All components working together |
| **User Acceptance Testing (UAT)** | Business users | Real-world scenarios — final gate before go-live |

> **Memory trick:** Unit = "does my piece work?" System = "do all the pieces work together?" UAT = "does this actually solve the business problem?"

## Change Management Controls Checklist

| Control | Purpose |
|---------|---------|
| Formal change request/approval | No unauthorized changes |
| Segregation of duties | Developer ≠ deployer |
| Pre-deployment testing (incl. UAT) | Catch errors before go-live |
| Documented migration approval | Audit trail for production changes |
| Rollback/contingency plan | Recover quickly if the change fails |
| Post-implementation review | Confirm objectives met, capture lessons learned |

## Exam Traps to Avoid

1. **Memorizing one exact phase count for waterfall** → WRONG focus. The tested concept is sequencing, not a magic number of phases
2. **"Agile has no controls"** → WRONG. Controls are implemented differently (sprint-level sign-offs), not absent
3. **UAT confused with system/integration testing** → WRONG. UAT = business users; system testing = technical, whole-system
4. **A written segregation-of-duties policy assumed sufficient on its own** → WRONG. Must be backed by actual access restrictions (operating effectiveness, not just design)
5. **Waterfall assumed to be the "correct" or "required" methodology** → WRONG. Both waterfall and Agile are valid; fit depends on requirement stability

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| SDLC | Systems Development Life Cycle |
| UAT | User Acceptance Testing |

## Homework: Gleim SU 1.3 MCQ Focus Areas

1. Correctly sequence the waterfall SDLC phases
2. Distinguish Agile from waterfall (structure, flexibility, control implementation)
3. Identify change management control weaknesses (segregation of duties, missing UAT/approvals)
