---
channel: oke2
series: "The Transformation Files"
episode: 5
title: "Eutectic and Off-Eutectic Solidification — Why Al-4%Cu Has Eutectic In It"
chapter: "4"
study_list: ["4.3.2", "4.3.3"]
hw_questions: ["HW7 Q4"]
runtime_estimate_min: 35
created: "2026-03-24"
type: show_notes
format: athena
---

# Episode 5 Show Notes
## The Transformation Files — MEMS 1063 Exam 2 Study Guide

**Episode:** 5 of 10
**Runtime:** ~35 minutes
**Chapter Coverage:** Chapter 4 — Solidification
**Study List:** 4.3.2 (Eutectic Solidification), 4.3.3 (Non-Equilibrium Solidification / Scheil)
**Homework:** HW7 Q4

---

## What This Episode Answers

A student asks: *"I have an Al-4%Cu alloy. The eutectic is at 33 wt% Cu. So why does my as-cast microstructure show eutectic?"*

The answer requires understanding the difference between equilibrium solidification (lever rule) and non-equilibrium solidification (Scheil equation). This episode builds that understanding from the ground up.

---

## Learning Objectives

By the end of this episode you should be able to:

1. Define the eutectic reaction (L → α + β) and apply the Gibbs Phase Rule to confirm F = 0
2. State the three assumptions of the Scheil equation
3. Apply the Scheil equation: C_S* = K × C_0 × (1 - f_S)^(K-1)
4. Explain why Al-4%Cu produces eutectic microstructure under non-equilibrium solidification
5. Distinguish lamellar from rod eutectic morphologies
6. Describe hypoeutectic vs. hypereutectic solidification sequences
7. Identify and explain the three zones in a solidified ingot
8. Construct a full model answer to HW7 Q4

---

## Core Concepts

### The Eutectic Reaction

- **Reaction:** L → α + β (liquid decomposes simultaneously into two solid phases)
- **Invariant:** Gibbs Phase Rule gives F = C − P + 1 = 2 − 3 + 1 = **0**
- Zero degrees of freedom: fixed temperature AND fixed composition

| System | Eutectic Temp (°C) | Eutectic Comp | Notes |
|--------|-------------------|---------------|-------|
| Al-Si | 577 | 12.6 wt% Si | Most common foundry alloy basis |
| Al-Cu | 548.2 | 33 wt% Cu | Central to HW7 Q4 |
| Pb-Sn | 183 | 61.9 wt% Sn | Classic solder |
| Fe-C | 1148 | 4.3 wt% C | Ledeburite; basis of cast iron |

---

### The Scheil Equation

**Formula:**

```
C_S* = K × C_0 × (1 - f_S)^(K-1)
```

**Symbol definitions:**

| Symbol | Meaning | Units |
|--------|---------|-------|
| C_S* | Composition of solid forming right now | wt% solute |
| K | Partition coefficient (C_S / C_L at interface) | dimensionless |
| C_0 | Initial bulk alloy composition | wt% solute |
| f_S | Fraction solid already formed | dimensionless (0 to 1) |

**Three assumptions (must memorize):**
1. Perfect mixing in the liquid at all times
2. No back-diffusion in the solid (D_S ≈ 0)
3. Local equilibrium at the solid-liquid interface (C_S / C_L = K)

---

### HW7 Q4 — Why Al-4%Cu Shows Eutectic

**System:** Al-4 wt% Cu | K = 0.17 | C_eutectic = 33 wt% Cu

**Step 1 — First solid composition:**
```
C_S*(f_S=0) = 0.17 × 4 × 1 = 0.68 wt% Cu
```

**Step 2 — Solid composition at 50% and 80% solidified:**
```
f_S = 0.50 → C_S* ≈ 1.21 wt% Cu
f_S = 0.80 → C_S* ≈ 2.62 wt% Cu
f_S = 0.95 → C_S* ≈ 9.2 wt% Cu
```

**Step 3 — When does liquid reach eutectic composition?**
```
Set C_L = 33 wt% → solve for f_S
Result: f_S ≈ 0.921 (about 92% solidified)
```

**Step 4 — Eutectic reaction:**
When ~7.9% of liquid remains, trapped in interdendritic channels, it has reached 33 wt% Cu at 548.2°C → eutectic reaction triggers → fine α-Al + Al2Cu forms

**Key physical reason:** D_S ≈ 10⁻¹³ m²/s vs D_L ≈ 3×10⁻⁹ m²/s (difference of ~10,000×). Solid cannot back-diffuse. Copper enriches progressively in remaining liquid until eutectic composition is reached.

---

### Eutectic Morphologies

| Morphology | Condition | Example |
|------------|-----------|---------|
| Lamellar | Both phases non-faceted; similar volume fractions | Pb-Sn, In-Bi |
| Rod | One phase small volume fraction (<25%) | Some Al-alloy eutectics |
| Anomalous (Chinese script) | One phase faceted (e.g., Si) | Al-Si (unmodified) |
| Nodular/Fibrous | Faceted phase modified by trace additions | Al-Si + Sr or Na |

---

### Hypoeutectic vs. Hypereutectic

| Type | Composition | First Phase to Solidify | Example |
|------|-------------|------------------------|---------|
| Hypoeutectic | Left of eutectic | Primary α | Al-4%Cu, Al-7%Si |
| Eutectic | At eutectic | α + β simultaneously | Al-12.6%Si |
| Hypereutectic | Right of eutectic | Primary β (or intermetallic) | Al-18%Si, white iron |

---

### Three-Zone Ingot Structure

| Zone | Location | Grain Shape | Formation Mechanism |
|------|----------|-------------|---------------------|
| Chill zone | Mold wall | Fine equiaxed | Rapid quench; many nuclei; high undercooling |
| Columnar zone | Between wall and center | Elongated, directional | Competitive growth; <100> oriented grains survive |
| Equiaxed zone | Center | Equiaxed | Low thermal gradient; equiaxed nucleation ahead of columnar front |

**Columnar-to-Equiaxed Transition (CET):** promoted by low G/V ratio, grain refiners (Al-Ti-B), electromagnetic stirring.

---

## The Four-Part Model Answer (HW7 Q4)

> Use this exact four-part structure on the exam.

**Part A — Equilibrium prediction:** Under lever rule with perfect back-diffusion, Al-4%Cu fully solidifies before the liquid reaches 33% Cu. No eutectic expected.

**Part B — Why reality differs:** D_S << D_L by ~4-5 orders of magnitude. Solid cannot re-equilibrate by back-diffusion during casting. Each layer of solid is frozen at its formation composition.

**Part C — Scheil equation:** C_S* = K × C_0 × (1 − f_S)^(K−1). K = 0.17, C_0 = 4%. Interdendritic liquid enriches to 33% Cu at f_S ≈ 0.92.

**Part D — Eutectic forms:** Remaining ~8% liquid at 33% Cu triggers eutectic reaction at 548.2°C → interdendritic α-Al + Al2Cu eutectic. Final microstructure: cored dendrites + interdendritic eutectic.

---

## Glossary Quick Reference

| Term | Definition |
|------|------------|
| Eutectic reaction | L → α + β; invariant, F = 0 |
| Scheil equation | Describes solid composition under no-back-diffusion assumption |
| Partition coefficient K | C_S / C_L at interface; <1 means solute prefers liquid |
| Microsegregation | Compositional variation at dendrite arm spacing scale |
| Coring | Cu-lean dendrite core, Cu-rich outer layers |
| Hypoeutectic | Composition left of eutectic; primary α first |
| Hypereutectic | Composition right of eutectic; primary β first |
| CET | Columnar-to-equiaxed transition |
| Ledeburite | Fe-C eutectic microstructure (austenite + Fe₃C or graphite) |

---

## Further Reading

- Porter, Easterling & Sherif — *Phase Transformations in Metals and Alloys*, 3rd ed. — Chapter 4
- Kurz & Fisher — *Fundamentals of Solidification*, 4th ed. — Chapters 2, 4
- Flemings — *Solidification Processing* (1974) — Scheil derivation
- ASM Handbook Vol. 15 — *Casting* — Eutectic morphologies
- MEMS 1063 Lecture Notes — Chapter 4 slides
