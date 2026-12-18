---
channel: oke2
series: "The Transformation Files"
episode: 6
title: "Diffusion — The Engine Behind Every Phase Transformation"
chapter: "2"
hw_questions:
  - prob2.1
  - prob2.2
  - prob2.6
runtime_estimate_min: 35
created: "2026-03-24"
type: curriculum
bloom_levels: [remember, understand, apply, analyze]
---

# Episode 6 Curriculum: Diffusion — The Engine Behind Every Phase Transformation

## Overview

Every phase transformation studied in this series — precipitate nucleation and growth, constitutional supercooling, the Scheil equation, eutectic solidification — is rate-limited by atomic mobility. This episode builds the quantitative diffusion framework (Chapter 2) that underpins all of them: Fick's First and Second Laws, the Arrhenius temperature dependence of diffusivity, and the three principal diffusion mechanisms. Three full textbook problems are worked step by step.

---

## Learning Objectives (Bloom's Taxonomy)

### Remember
- State Fick's First Law: J = -D × dC/dx
- State Fick's Second Law: ∂C/∂t = D × ∂²C/∂x²
- Recall the Arrhenius form of diffusivity: D = D₀ × exp(-Q/RT)
- Name the three diffusion mechanisms: vacancy, interstitial, grain boundary
- Recall that erf(0) = 0, erf(∞) = 1, erf(0.5) ≈ 0.52, erf(1.0) ≈ 0.84

### Understand
- Explain why the negative sign appears in Fick's First Law
- Distinguish steady-state from non-steady-state diffusion
- Explain physically why interstitial diffusers (C, N) are faster than substitutional diffusers (Cu in Al)
- Explain why grain boundary diffusivity exceeds bulk diffusivity
- Explain the Arrhenius plot (ln D vs. 1/T) and its slope (-Q/R)

### Apply
- Calculate diffusivity D at a given temperature using D = D₀ × exp(-Q/RT)
- Apply the semi-infinite solid solution to find C(x,t) given C_s, C_0, D, t
- Extract activation energy Q from two measured D values at two temperatures
- Estimate homogenization time from secondary dendrite arm spacing and D_S

### Analyze
- Connect diffusion length 2√(Dt) to practical process parameters (time, temperature trade-off)
- Explain why the Scheil equation assumes D_S = 0 by comparing D_L and D_S magnitudes
- Analyze why age-hardened alloys (Al-Cu) are stable at room temperature but age at elevated temperature
- Compare carburization vs. nitriding in terms of mechanism and kinetics

---

## Five-Part Episode Arc

### Part 1 — Why Diffusion Is the Rate-Limiting Step (Cold Open + Motivation)
**Duration:** ~4 min
**Content:**
- Reconnect to Scheil equation assumption: no solid-state diffusion
- Reconnect to constitutional supercooling: diffusion boundary layer δ = D_L / v
- Reconnect to homogenization: coring eliminated by solid-state diffusion
- Motivational hook: every heat treatment schedule in industry is fundamentally a diffusion calculation
- Preview of the three equations students must own for Exam 2

### Part 2 — Fick's First Law: Steady-State Diffusion
**Duration:** ~6 min
**Content:**
- Derivation of flux concept: J [mol/m²·s]
- Every symbol read aloud with units and physical meaning
- Negative sign: flux opposes gradient (downhill diffusion)
- Four real-world examples:
  1. Carbon case hardening of steel gears
  2. Hydrogen through palladium membranes
  3. Copper through gold interconnects
  4. Oxygen through Al₂O₃ scale on turbine blade
- When to use First Law: composition profile constant in time (steady state)

### Part 3 — Fick's Second Law and the Error Function Solution
**Duration:** ~8 min
**Content:**
- Second Law derivation: continuity argument, divergence of flux
- Every symbol read aloud with units and physical meaning
- Boundary conditions for semi-infinite solid
- Error function introduced: definition, table values, physical meaning
- Diffusion length 2√(Dt): characteristic penetration distance
- Four real-world examples:
  1. Carburization profile evolution with time
  2. Boron doping in silicon wafers
  3. Homogenization of Al-Cu castings
  4. Ni-Cu diffusion couple analysis
- **Problem 2.1 worked in full** (carburization at 950°C, 4 hours, 1 mm depth)

### Part 4 — Temperature Dependence: Arrhenius Equation and Diffusion Mechanisms
**Duration:** ~10 min
**Content:**
- Arrhenius form: D = D₀ × exp(-Q/RT)
- Every symbol read aloud: D₀ [m²/s], Q [J/mol], R = 8.314 J/mol·K, T [K]
- Linearization: ln(D) vs. 1/T — slope = -Q/R, intercept = ln(D₀)
- Q calculation from two data points: derivation and formula
- Reference D₀ and Q table: C in γ-Fe, Fe self-diffusion, Cu in Al, Al self-diffusion
- Four Arrhenius examples with numerical D values
- Vacancy diffusion mechanism: substitutional atoms, higher Q, vacancy concentration
- Interstitial diffusion mechanism: C/N/H in smaller atoms, lower Q, no vacancy required
- Grain boundary diffusion: D_gb >> D_bulk, importance at low T
- Four mechanism examples each
- **Problem 2.2 worked in full** (activation energy from two temperatures)

### Part 5 — Exam Corner, Connections, and Wrap-Up
**Duration:** ~7 min
**Content:**
- **Problem 2.6 worked in full** (homogenization time, Al-Cu, λ = 100 μm)
- Connection back to solidification: D_L >> D_S magnitude comparison
- Connection to Scheil: why solid back-diffusion is negligible
- Connection to constitutional supercooling: δ = D_L / v
- Practical exam strategies: erf table use, unit consistency, Arrhenius log trick
- Summary of all 13 key terms
- Further reading recommendations

---

## Skill Progression

| Skill | Introduced | Reinforced | Assessed |
|-------|-----------|-----------|---------|
| Flux and concentration gradient concepts | Part 1 | Part 2 | Problem 2.1 |
| Applying Fick's First Law | Part 2 | — | — |
| Applying error function solution | Part 3 | Part 5 | Problem 2.1 |
| Arrhenius calculation | Part 4 | Part 5 | Problem 2.2 |
| Q extraction from two D values | Part 4 | Part 5 | Problem 2.2 |
| Homogenization time estimation | Part 3 | Part 5 | Problem 2.6 |
| Mechanism identification | Part 4 | Part 5 | Conceptual |
| Connecting diffusion to solidification | Part 1 | Part 5 | Integrative |

---

## Key Concepts (13)

1. **Diffusion flux (J)** — Rate of atom/mass transport per unit area per unit time [mol/m²·s]
2. **Diffusivity / diffusion coefficient (D)** — Proportionality constant in Fick's laws [m²/s]; Arrhenius temperature-dependent
3. **Concentration gradient (dC/dx)** — Spatial rate of composition change; driving force for diffusion [mol/m⁴]
4. **Fick's First Law** — J = -D × dC/dx; steady-state diffusion only
5. **Fick's Second Law** — ∂C/∂t = D × ∂²C/∂x²; transient (non-steady-state) diffusion
6. **Error function (erf)** — Mathematical function describing diffusion front spread; tabulated
7. **Diffusion length** — 2√(Dt); characteristic penetration distance in time t
8. **Arrhenius equation for D** — D = D₀ × exp(-Q/RT)
9. **Activation energy for diffusion (Q)** — Energy barrier for an atomic jump [J/mol or kJ/mol]
10. **Pre-exponential factor (D₀)** — Related to jump frequency and geometry [m²/s]
11. **Vacancy diffusion** — Substitutional atom exchanges with adjacent vacancy; slower, higher Q
12. **Interstitial diffusion** — Small atom (C, N, H) hops between interstitial sites; faster, lower Q
13. **Grain boundary diffusion** — Enhanced diffusion along disordered GB region; D_gb >> D_bulk

---

## Connections to Previous Episodes

| Previous Episode | Connection |
|-----------------|-----------|
| Episode 2 (Solidification Basics) | Solidification rate controlled by heat extraction AND solute diffusion in liquid |
| Episode 3 (Scheil Equation) | Scheil assumes D_S → 0 (no solid back-diffusion); now we know why quantitatively |
| Episode 4 (Constitutional Supercooling) | Diffusion boundary layer δ = D_L/v; D_L magnitude determines δ thickness |
| Episode 5 (Eutectic Solidification) | Lamellar spacing set by diffusion length during eutectic growth |

---

## References

- Porter, Easterling & Sherif, *Phase Transformations in Metals and Alloys*, 3rd ed., Chapter 2 (Problems 2.1, 2.2, 2.6)
- Callister & Rethwisch, *Materials Science and Engineering: An Introduction*, Chapter 5 (supplementary)
- Shewmon, *Diffusion in Solids*, 2nd ed. (advanced reference)
- NIST WebBook — tabulated diffusion data
- Smithells Metals Reference Book — D₀ and Q compilation
