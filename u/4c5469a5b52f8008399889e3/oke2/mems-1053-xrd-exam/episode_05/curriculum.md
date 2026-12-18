---
channel: oke2
series: "X-Ray Diffraction Unlocked"
episode: 5
title: "Diffraction Intensities — Multiplicity, LP Factor, and Ideal Powder Patterns"
chapter: "4-5"
hw_questions:
  - HW6_Q1
  - StudyProb6
  - StudyProb7
runtime_estimate_min: 35
created: "2026-03-26"
type: curriculum
bloom_levels: [remember, understand, apply, analyze]
---

# Episode 5 Curriculum: Diffraction Intensities — Multiplicity, LP Factor, and Ideal Powder Patterns

## Overview

The structure factor (Episode 4) answers whether a peak exists. This episode answers how strong it is. The complete relative intensity formula for a powder diffractometer combines five factors: the structure factor squared, multiplicity, the Lorentz-polarization factor, absorption, and the Debye-Waller temperature factor. Each factor is derived, interpreted physically, and applied to construct an ideal powder pattern matching the ICDD reference card format. HW6 Q1 is worked in full — a complete indexing and Bravais lattice determination for a seven-peak BCC pattern.

---

## Learning Objectives (Bloom's Taxonomy)

### Remember
- State the complete intensity formula: I_hkl proportional to |F_hkl|^2 * p_hkl * LP(theta) * A * e^(-2M)
- Recall multiplicity values for common cubic families: {100}=6, {110}=12, {111}=8, {200}=6
- State the LP formula: LP = (1 + cos^2(2theta)) / (sin^2(theta) * cos(theta))
- State the Debye-Waller factor: e^(-2M) where M = 8*pi^2 * <u^2> * sin^2(theta) / lambda^2

### Understand
- Explain why powder peaks at low 2theta tend to be strong (LP factor peaks at low angles)
- Explain why high-angle peaks diminish faster at elevated temperature (Debye-Waller)
- Explain the physical origin of multiplicity: equivalent planes that all satisfy Bragg's condition at the same 2theta in a random powder
- Distinguish the Lorentz factor (geometric, fraction of crystallites diffracting) from the polarization factor (partial polarization of scattered beam)

### Apply
- Calculate multiplicity for any {hkl} family in cubic, tetragonal, and orthorhombic systems
- Compute LP(theta) for a given Bragg angle
- Construct a relative intensity table for a known crystal structure: list allowed hkl, compute 2theta, |F|^2, p, LP, normalize to 100%
- Complete HW6 Q1: index seven peaks, determine BCC Bravais lattice, calculate lattice parameter

### Analyze
- Explain why the N-value sequence 2, 4, 6, 8, 10, 12, 14 uniquely identifies cI (BCC) rather than cP or cF
- Analyze how the Debye-Waller factor and LP factor compete at high angles
- Compare ideal calculated intensities with experimental values and identify sources of discrepancy (texture, absorption, microabsorption)
- Evaluate why ICDD reference cards normalize to the strongest peak = 100%

---

## Five-Part Episode Arc

### Part 1 — The Complete Intensity Formula (Cold Open + Motivation)
**Duration:** ~5 min
**Content:**
- Reconnect to Episode 4: structure factor tells us IF a peak appears
- This episode tells us HOW STRONG each peak is
- State the full formula: I_hkl proportional to |F_hkl|^2 * p * LP * A * e^(-2M)
- Name each factor: structure factor squared, multiplicity, Lorentz-polarization, absorption, temperature factor
- Why this matters: without intensity information, you cannot identify phases or do quantitative analysis

### Part 2 — Multiplicity Factor p
**Duration:** ~8 min
**Content:**
- Physical origin: in a powder (random orientations), all planes of the family {hkl} contribute to the same cone of diffraction
- Cubic system multiplicity table:
  - {100}: 6 (three axes, positive and negative each)
  - {110}: 12 (six face diagonals, positive and negative)
  - {111}: 8 (four body diagonals, positive and negative)
  - {200}: 6 (same as {100})
  - {hk0} with h not equal to k: 24
  - {hkl} general (all different, none zero): 48
- Tetragonal: lower symmetry reduces p (e.g., {100} tetragonal: p = 4, {001}: p = 2)
- Orthorhombic: even lower symmetry, each axis independent
- Study Problem 7: tabulate p for {100}, {110}, {111}, {120}, {321} across orthorhombic, tetragonal, cubic

### Part 3 — Lorentz-Polarization (LP) Factor
**Duration:** ~7 min
**Content:**
- LP = (1 + cos^2(2theta)) / (sin^2(theta) * cos(theta))
- Two separate physical effects combined:
  - Polarization factor: (1 + cos^2(2theta))/2 — X-rays become partially polarized on scattering, reducing intensity at intermediate angles
  - Lorentz factor: 1/(2 * sin^2(theta) * cos(theta)) — geometric factor accounting for fraction of crystallites satisfying Bragg condition and angular sweep rate
- Combined: LP peaks strongly at low angles and falls off at high angles
- Practical consequence: many strong peaks cluster at small 2theta
- Numerical example: LP at theta=10 degrees vs theta=40 degrees vs theta=80 degrees

### Part 4 — Debye-Waller (Temperature) Factor
**Duration:** ~5 min
**Content:**
- e^(-2M) where M = 8 * pi^2 * <u^2> * sin^2(theta) / lambda^2
- <u^2> = mean square atomic displacement (thermal vibration amplitude)
- At T=0, e^(-2M) = 1 (no reduction)
- As temperature increases, <u^2> increases, e^(-2M) decreases
- High-angle peaks affected most severely (sin^2(theta) factor)
- Typical <u^2> values: Cu at 293K: 0.019 A^2, Al at 293K: 0.026 A^2
- Real-world: explains why high-angle peaks in high-temperature XRD are noticeably weaker

### Part 5 — Constructing the Ideal Powder Pattern + Exam Corner
**Duration:** ~10 min
**Content:**
- Five-step recipe for building the ICDD reference card pattern:
  1. List all allowed reflections (pass structure factor selection rules)
  2. Calculate 2theta from Bragg's Law for each hkl
  3. Calculate |F|^2 using f values from tables at appropriate sin(theta)/lambda
  4. Multiply by p * LP(theta)
  5. Normalize strongest peak to 100%
- Brief mention of absorption factor A (constant for flat plate geometry with infinite thickness)
- EXAM CORNER: HW6 Q1 full walkthrough
  - Seven maxima: theta = 14.89, 21.31, 26.43, 30.93, 35.08, 39.01, 42.84 degrees
  - lambda = 1.542 Angstroms (Cu K-alpha)
  - Calculate d, sin^2(theta), ratios
  - N values: 2, 4, 6, 8, 10, 12, 14 — all even → cI (BCC)
  - Assign hkl: 110, 200, 211, 220, 310, 222, 321
  - Calculate a from each peak, average
  - Study Problem 6: write the relative intensity formula

---

## Key Equations

| # | Equation | Context |
|---|---------|---------|
| 1 | I_hkl ∝ \|F_hkl\|^2 * p * LP(theta) * A * e^(-2M) | Complete relative intensity |
| 2 | LP = (1 + cos^2(2theta)) / (sin^2(theta) * cos(theta)) | Lorentz-polarization factor |
| 3 | e^(-2M), M = 8pi^2 <u^2> sin^2(theta)/lambda^2 | Debye-Waller temperature factor |
| 4 | d_hkl = a / sqrt(h^2 + k^2 + l^2) | d-spacing (cubic) |
| 5 | 2d sin(theta) = lambda | Bragg's Law |

---

## Connections to Previous Episodes

| Episode | Topic | Connection |
|---------|-------|-----------|
| 3 | Indexing Powder Patterns | HW6 Q1 uses the same indexing procedure; this episode adds the intensity dimension |
| 4 | Structure Factor | \|F\|^2 is just one factor in the intensity formula; multiplicity and LP modify what you observe |
| 2 | Bragg's Law | Every 2theta calculation in the ideal pattern starts from 2d sin(theta) = n lambda |

---

## Four Real-World Examples

1. **ICDD PDF Cards** — Every reference card lists 2theta, d, and relative intensity I/I_0; these are the ideal pattern (|F|^2 * p * LP normalized)
2. **Rietveld Refinement** — Modern technique that fits the complete observed pattern to a structural model, extracting lattice parameters, atomic positions, and thermal displacement parameters simultaneously
3. **Thin Film Texture** — Preferred orientation (not random powder) changes observed intensities relative to the ideal pattern; some peaks are enhanced, others suppressed
4. **High-Temperature XRD** — As temperature increases, Debye-Waller factor causes all peaks to decrease, especially high-angle peaks; used to measure thermal expansion and study phase transformations in situ
