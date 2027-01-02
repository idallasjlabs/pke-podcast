---
channel: oke2
series: The Transformation Files
episode_number: 3
title: "The Partition Coefficient — How Solute Gets Trapped"
stage: Athena
chapter: "4"
hw_questions:
  - HW7 Q2
runtime_estimate_min: 25
created: 2026-03-24
tags:
  - solidification
  - partition-coefficient
  - microsegregation
  - macrosegregation
  - phase-diagrams
  - coring
  - zone-refining
  - MEMS1063
  - exam2
---

# The Transformation Files — Episode 3
## The Partition Coefficient — How Solute Gets Trapped

**Series:** The Transformation Files | MEMS 1063 Exam 2 Study Guide
**Chapter:** 4 | **HW Coverage:** HW7 Q2
**Runtime:** ~25 minutes

---

## Episode Summary

When a metal alloy solidifies, solute atoms are not distributed equally between the solid and liquid phases. The partition coefficient K quantifies exactly how much a solute prefers the liquid over the solid (or vice versa). In this episode, Professor T builds the complete conceptual and mathematical framework for K: its definition, its derivation from phase diagram geometry, and its engineering consequences at two scales — microsegregation (dendrite-arm scale) and macrosegregation (casting scale). The episode closes with a full narrated derivation of HW7 Q2.

---

## Learning Objectives

After this episode you will be able to:

1. Define K = C_S / C_L and explain the local equilibrium assumption at the solid–liquid interface
2. Derive K = m_L / m_S from a binary phase diagram with straight liquidus and solidus lines
3. Read K directly from a phase diagram as K = C_alpha / C_l at temperature T
4. Distinguish microsegregation (coring) from macrosegregation by length scale, mechanism, and remedy
5. Solve HW7 Q2 in full algebraic form with physical interpretation

---

## Key Concepts Covered

| Concept | Definition | Significance |
|---------|------------|--------------|
| Partition coefficient K | C_S/C_L at interface under local equilibrium | Governs all solute redistribution during solidification |
| K < 1 | Solute prefers liquid; solid depleted | Most engineering solutes — Cu in Al, C in Fe, B in Si |
| K = m_L/m_S | Slope ratio for straight-line phase diagrams | Allows K calculation directly from diagram geometry |
| Microsegregation / Coring | Compositional gradient within a dendrite arm (μm scale) | Causes non-uniform properties; corrected by homogenization anneal |
| Macrosegregation | Compositional variation across a casting (cm–m scale) | Cannot be annealed out; requires process control |
| Local equilibrium | Interface compositions follow equilibrium phase diagram | Key assumption enabling K to be read from the phase diagram |
| Zone refining | Repeated molten-zone passes exploit K < 1 to purify material | Silicon: 9-nines purity for semiconductors |

---

## Key Equations

### Partition Coefficient Definition
```
K = C_S / C_L
```
- C_S = solute concentration in solid at interface [wt% or mol fraction]
- C_L = solute concentration in liquid at interface [wt% or mol fraction]
- Evaluated under local equilibrium at the solid–liquid interface

### Geometric Reading from Phase Diagram
```
K = C_alpha / C_l
```
- C_alpha = equilibrium solid composition at temperature T (read from solidus)
- C_l = equilibrium liquid composition at temperature T (read from liquidus)

### Algebraic Derivation (Straight-Line Diagram)
```
Liquidus:  C_L = (T - T_m) / m_L
Solidus:   C_S = (T - T_m) / m_S
K = C_S/C_L = m_L / m_S
```
- m_L = slope of liquidus [°C / wt%]
- m_S = slope of solidus [°C / wt%]
- (T - T_m) term cancels; K is temperature-independent for straight-line diagrams

---

## Real-World K Values Referenced

| System | Solute | K | Application |
|--------|--------|---|-------------|
| Silicon | Boron (B) | ~0.8 | Semiconductor zone refining |
| Silicon | Phosphorus (P) | ~0.35 | Semiconductor zone refining |
| Al-Cu | Copper (Cu) | ~0.17 | Aerospace castings, 2024 Al alloy |
| Steel (delta-Fe) | Carbon (C) | ~0.19 | Continuous casting, centerline segregation |
| Steel | Manganese (Mn) | ~0.77 | Continuous casting |
| Ni superalloy | Rhenium (Re) | ~0.6 | Single-crystal turbine blades |
| Ni superalloy | Tungsten (W) | ~0.7 | Directionally solidified blades |
| Ni superalloy | Tantalum (Ta) | ~0.88 | DS blade alloy design |
| Cu-Sn (bronze) | Tin (Sn) | ~0.19 | Bronze castings, historical cannon |

---

## HW7 Q2 — Solution Walkthrough

**Given:** Binary eutectic phase diagram with straight liquidus and solidus lines, both passing through T_m at C = 0. Parameters: T_m, T_e, C_e, C_s (= C_alpha at temperature T), C_l.

**Find:** K

**Solution:**

1. **Definition:** K = C_S / C_L (local equilibrium at interface)
2. **Read from diagram at temperature T:** C_S = C_alpha (from solidus), C_L = C_l (from liquidus)
3. **Direct answer:** K = C_alpha / C_l
4. **Algebraic form using straight-line geometry:**
   - C_L = (T - T_m) / m_L
   - C_S = (T - T_m) / m_S
   - K = m_L / m_S (the (T - T_m) factors cancel)

**Physical check:** m_S more negative than m_L (steeper solidus) → |m_S| > |m_L| → K = m_L/m_S < 1 for typical solute-depressing systems. Confirms solute enrichment in liquid. Correct.

---

## Microsegregation vs Macrosegregation

| Property | Microsegregation | Macrosegregation |
|----------|-----------------|-----------------|
| Length scale | Dendrite arm spacing (μm–hundreds of μm) | Casting dimension (cm–m) |
| Cause | Non-equilibrium solidification; K ≠ 1 | Bulk fluid flow, shrinkage, convection |
| Observable | Optical microscope, electron microprobe | Chemical analysis across cross-section |
| Remedy | Homogenization anneal (solid-state diffusion) | Process control (stirring, soft reduction); cannot anneal |
| Example | Al-Cu coring; Cu-Sn bronze | Steel billet centerline; Ni superalloy freckles |

---

## Further Reading

- Porter, Easterling & Sherif — *Phase Transformations in Metals and Alloys*, 3rd ed., Chapter 4
- Kurz & Fisher — *Fundamentals of Solidification*, Chapter 2
- W.G. Pfann — "Zone Melting," *Transactions AIME*, 1952
- ASM Handbook Vol. 15: Casting
- MEMS 1063 Lecture Notes, Chapter 4
- HW7 Problem Set, Question 2

---

## Coming Up: Episode 4

**The Scheil Equation — Non-Equilibrium Solidification in Detail**
We take K from this episode and derive the Scheil equation: C_S* = K·C_0·(1-f_S)^(K-1). This describes the full composition profile as a function of fraction solidified under the assumption of no diffusion in the solid and complete mixing in the liquid. Essential for predicting the final as-cast composition distribution.
