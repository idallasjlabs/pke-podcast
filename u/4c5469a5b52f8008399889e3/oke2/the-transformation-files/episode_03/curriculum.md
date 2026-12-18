---
channel: oke2
series: The Transformation Files
feed: the-transformation-files
episode_number: 3
title: "The Partition Coefficient — How Solute Gets Trapped"
chapter: "4"
hw_questions:
  - HW7 Q2
bloom_level_primary: Apply
bloom_level_secondary: Analyze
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

# Curriculum: Episode 3 — The Partition Coefficient

## Learning Objectives

By the end of this episode, the student will be able to:

1. **Define** the partition coefficient K = C_S / C_L and articulate its physical meaning at the solid–liquid interface under local equilibrium. *(Remember/Understand)*
2. **Derive** the expression for K from a binary phase diagram with straight liquidus and solidus lines using slope ratios and similar-triangle geometry. *(Apply)*
3. **Distinguish** microsegregation from macrosegregation by length scale, origin, and engineering consequence. *(Analyze)*
4. **Interpret** K values for real alloy systems (Si, Al-Cu, steel, Ni superalloys) to predict segregation severity. *(Analyze)*
5. **Solve** HW7 Q2 by reading equilibrium compositions from a binary phase diagram and computing K algebraically. *(Apply)*
6. **Predict** the direction of solute partitioning given K < 1 vs K > 1. *(Apply)*

---

## Five-Part Episode Arc

### Part 1 — Cold Open & Motivation (0:00–2:00)
The saltwater-ice analogy establishes intuition: ice rejected from freezing seawater is purer than the ocean. This is K in everyday life. The episode frames K as the governing number for how impure a casting, a semiconductor wafer, or a turbine blade will be.

### Part 2 — Definition and Physical Meaning of K (2:00–8:00)
- Formal definition: K = C_S / C_L
- Units: dimensionless (concentration ratio)
- Local equilibrium at the interface assumption
- What K < 1 means: solute prefers liquid, gets pushed ahead of the solidification front
- What K = 1 means: no partitioning preference
- What K > 1 means: solute prefers solid
- Four real-world examples with K values (zone refining Si, Al-Cu castings, steel continuous casting, Ni superalloy turbine blades)

### Part 3 — Deriving K from the Phase Diagram (8:00–15:00)
- Reading C_S (solidus composition) and C_L (liquidus composition) at temperature T
- Direct geometric reading: K = C_alpha / C_l at any temperature T in the two-phase region
- For straight-line liquidus and solidus through T_m at C = 0: K = m_L / m_S (slope ratio)
- Similar-triangle derivation step by step
- Why K is approximately constant for straight-line diagrams (temperature-independent)

### Part 4 — Microsegregation vs Macrosegregation (15:00–21:00)
- Microsegregation: compositional variation on dendrite-arm-spacing scale (μm to hundreds of μm)
  - Coring: graded composition within a single dendrite (K < 1 → Cu-poor core, Cu-rich interdendritic)
  - Remedy: homogenization anneal
- Macrosegregation: compositional variation on casting scale (cm to m)
  - Driven by bulk fluid flow, shrinkage flow, buoyancy-driven convection
  - Examples: steel billet centerline segregation, Ni superalloy freckles
  - Harder to correct than microsegregation
- Four examples for each category

### Part 5 — Exam Corner: HW7 Q2 Full Derivation (21:00–25:00)
- Walk through the binary eutectic phase diagram step by step
- Identify T_m, T_e, C_e, C_s (C_alpha), C_l at temperature T
- State definition, read values from diagram, write K = C_s / C_l
- Express using similar triangles for the general formula
- Summary, further reading, outro

---

## Skill Progression

| Skill | Prerequisite | This Episode | Next Episode |
|-------|-------------|--------------|--------------|
| Phase diagram reading | Episode 1 (liquidus/solidus) | Apply to extract C_S, C_L | Scheil equation uses K as input |
| Binary equilibrium | Episode 2 (lever rule) | K under local equilibrium | Non-equilibrium solidification |
| Concentration ratios | Basic algebra | K = C_S/C_L derivation | Scheil: C_S* = K·C_0·(1-f_S)^(K-1) |
| Segregation concepts | None | Micro vs macro distinction | Homogenization kinetics |

---

## Key Concepts (8+)

1. **Partition coefficient (K)** — dimensionless ratio C_S/C_L at the solid–liquid interface; quantifies how strongly an element partitions between phases
2. **Local equilibrium** — the assumption that compositions at the interface follow the equilibrium phase diagram, even during non-equilibrium bulk solidification
3. **Microsegregation / Coring** — compositional gradients within individual dendrites; length scale of dendrite arm spacing; corrected by homogenization
4. **Macrosegregation** — large-scale compositional variation (cm–m) from bulk fluid flow and shrinkage; not easily corrected by annealing
5. **Liquidus line** — phase diagram boundary above which only liquid is stable; slope m_L
6. **Solidus line** — phase diagram boundary below which only solid is stable; slope m_S
7. **Zone refining** — purification technique exploiting K < 1 by repeatedly sweeping a molten zone through a solid rod to sweep impurities to one end
8. **Homogenization anneal** — high-temperature soak to remove microsegregation by solid-state diffusion
9. **Dendrite arm spacing (DAS)** — characteristic length scale of the dendritic microstructure; determines diffusion distance for microsegregation correction
10. **Eutectic composition (C_e)** — the composition at the eutectic point; last liquid to solidify in hypoeutectic alloys; often enriched in segregated solute

---

## References

- Porter, Easterling & Sherif, *Phase Transformations in Metals and Alloys*, 3rd ed., Chapter 4
- Kurz & Fisher, *Fundamentals of Solidification*, Chapter 2 (partition coefficient derivation)
- W.G. Pfann, "Zone Melting," *Transactions AIME*, 1952 (original zone refining paper)
- ASM Handbook Vol. 15: Casting (microsegregation and macrosegregation)
- MEMS 1063 Lecture Notes, Chapter 4
- HW7 Problem Set, Question 2
