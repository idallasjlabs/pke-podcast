---
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
episode: 7
title: "Complex Structures — Perovskites, Ordered Alloys, and Superlattices"
chapter: "5, 10"
hw_questions:
  - HW7_Q2
  - HW7_Q3
  - HW6_Q3d
  - StudyProb_iv
  - StudyProb_v
runtime_estimate_min: 40
created: "2026-03-26"
type: curriculum
bloom_levels: [remember, understand, apply, analyze]
---

# Episode 7 Curriculum: Complex Structures — Perovskites, Ordered Alloys, and Superlattices

## Overview

This episode extends the structure factor formalism from simple cubic, BCC, and FCC lattices to multi-species crystal structures where the motif contains atoms of different types. Three canonical systems are treated in full: BaTiO3 perovskite (cubic and tetragonal phases), FePt L1_0 ordered alloy (superstructure reflections and their physical origin), and polymer-nanoparticle superlattices (interstitial site analysis and emergent crystal symmetry). Each system demonstrates how motif complexity produces intensity modulation, partial cancellation, and superstructure peaks that go beyond simple lattice-type selection rules.

---

## Learning Objectives (Bloom's Taxonomy)

### Remember
- State the atomic positions in the cubic perovskite structure (ABX3): A at (0,0,0), B at (1/2,1/2,1/2), X at three face-center positions
- State the structure factor for BaTiO3 cubic: F = f_Ba + f_Ti × exp(iπ(h+k+l)) + f_O × [exp(iπ(h+k)) + exp(iπ(h+l)) + exp(iπ(k+l))]
- State the d-spacing formula for tetragonal crystals: 1/d² = (h²+k²)/a² + l²/c²
- Recall the FePt L1_0 atom positions: Fe at (0,0,0), (1/2,1/2,0); Pt at (0,1/2,1/2), (1/2,0,1/2)
- Recall interstitial site radius ratios: tetrahedral r/R = 0.225; octahedral r/R = 0.414

### Understand
- Explain why a primitive cubic lattice has no systematic absences but the motif can still cause partial intensity cancellation
- Explain the physical origin of superstructure reflections in ordered alloys: f_A ≠ f_B breaks the destructive interference that exists in the disordered state
- Explain why superstructure reflections vanish when f_A = f_B (disordered alloy mimics higher-symmetry FCC)
- Explain the tolerance factor concept and why ionic radii estimates deviate from experimental lattice parameters
- Distinguish between lattice-type extinctions and motif-dependent intensity modulation

### Apply
- Calculate the structure factor F_hkl for BaTiO3 in the cubic phase for any given (hkl)
- Calculate d-spacings and 2θ positions for tetragonal BaTiO3 using the tetragonal d-spacing formula
- Calculate relative intensities I(peak 1)/I(peak 2) using |F|² × p × LP
- Write and evaluate the structure factor for FePt L1_0 for arbitrary (hkl)
- Determine extinction conditions for FePt by analyzing when all terms in F vanish
- Calculate FCC lattice parameters from sphere diameters and assess interstitial site capacity

### Analyze
- Compare cubic vs. tetragonal BaTiO3 diffraction patterns: identify peak splitting from tetragonal distortion
- Analyze which reflections are superstructure peaks in FePt and which are fundamental (shared with disordered FCC)
- Evaluate whether a nanoparticle fits in a tetrahedral or octahedral interstitial site given size ratios
- Assess the validity of ionic radius estimates for perovskite lattice parameters

---

## Topics and Sequencing

### Part 1 — BaTiO3 Perovskite: Cubic Phase (15 min)
1. Perovskite ABX3 structure: Ba at corners, Ti at body center, O at face centers
2. Space group Pm-3m: primitive cubic lattice, 5-atom motif
3. Structure factor derivation term by term
4. Evaluation for specific (hkl): show no systematic absences but intensity variation
5. Lattice parameter from ionic radii: a = 2(R_Ba + R_O), tolerance factor discussion

### Part 2 — BaTiO3 Perovskite: Tetragonal Phase (10 min)
1. Phase transition at 125°C: cubic → tetragonal (ferroelectric)
2. Tetragonal parameters: a = 3.992 Å, c = 4.036 Å
3. d-spacing formula for tetragonal: 1/d² = (h²+k²)/a² + l²/c²
4. First two peaks: (001) at d = 4.036 Å, (100)/(010) at d = 3.992 Å
5. 2θ calculation with Cu Kα: 22.0° and 22.3°
6. Relative intensity: |F|² × p × LP for both peaks

### Part 3 — FePt L1_0 Ordered Alloy (10 min)
1. L1_0 structure: alternating Fe and Pt layers along c-axis
2. Four-atom unit cell: Fe at (0,0,0), (1/2,1/2,0); Pt at (0,1/2,1/2), (1/2,0,1/2)
3. Structure factor derivation and simplification
4. Extinction conditions: when do all four terms cancel?
5. Superstructure vs. fundamental reflections
6. What happens when f_Fe = f_Pt: recover FCC pattern
7. Physical significance: perpendicular magnetic anisotropy for data storage

### Part 4 — Polymer-Nanoparticle Superlattice (5 min)
1. FCC polymer spheres: diameter 0.707 nm → a = 1.000 nm
2. Interstitial site analysis: tetrahedral and octahedral radius ratios
3. 0.5 nm nanoparticles: too large for both sites → lattice expansion
4. One nanoparticle per formula unit → rocksalt-type superlattice

### Part 5 — Exam Corner (remainder)
1. HW7 Q2 complete (a, b, c, d): BaTiO3 structure factor, first two peaks, relative intensity, ionic radii estimate
2. HW7 Q3 complete (a, b, c): FePt structure factor, extinctions, f_A = f_B limit
3. Study Problem iv: FePt sub-parts
4. HW6 Q3d: polymer superlattice structure type

---

## Prerequisite Knowledge (from Episodes 1-6)
- Atomic scattering factors and their dependence on sin(θ)/λ (Episode 4)
- Structure factor formalism for simple structures: cP, cI, cF (Episode 4)
- Multiplicity, LP factor, and relative intensity formula (Episode 5)
- d-spacing formula for cubic systems (Episode 2)
- Bragg's Law and 2θ calculation (Episode 2)

---

## Assessment Alignment

| Problem | Topic | Bloom Level | Part |
|---------|-------|-------------|------|
| HW7 Q2a | BaTiO3 cubic structure factor, systematic absences | Apply | 1 |
| HW7 Q2b | Tetragonal d-spacing and first two 2θ values | Apply | 2 |
| HW7 Q2c | Relative intensity ratio I(#1)/I(#2) | Analyze | 2 |
| HW7 Q2d | Lattice parameter from ionic radii | Analyze | 1 |
| HW7 Q3a | FePt L1_0 structure factor derivation | Apply | 3 |
| HW7 Q3b | FePt extinction conditions | Apply | 3 |
| HW7 Q3c | FePt when f_A = f_B | Analyze | 3 |
| Study Prob iv | FePt superstructure analysis | Analyze | 3 |
| HW6 Q3d | Polymer-nanoparticle superlattice type | Apply | 4 |
