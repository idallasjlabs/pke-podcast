---
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
episode: 6
title: "Powder XRD Applications — Phase ID, Peak Broadening, and Thermal Effects"
chapter: "10"
hw_questions:
  - HW6_Q3
  - HW7_Q1
  - study_problem_vi
runtime_estimate_min: 35
created: "2026-03-26"
type: curriculum
bloom_levels: [remember, understand, apply, analyze]
---

# Episode 6 Curriculum: Powder XRD Applications — Phase ID, Peak Broadening, and Thermal Effects

## Overview

This episode bridges theory and practice. You now know how to generate X-rays (Episode 1), apply Bragg's Law (Episode 2), index cubic patterns (Episode 3), compute structure factors (Episode 4), and calculate relative intensities (Episode 5). Episode 6 puts all of that to work: identifying unknown phases using the ICDD database, extracting crystallite size from peak broadening via the Scherrer equation, separating size and strain broadening with a Williamson-Hall plot, and predicting how thermal expansion shifts peak positions. Two homework problems are worked in full: HW7 Q1 (indexing an unknown cubic sulfur compound) and HW6 Q3 / Study Problem vi (thermal expansion of Al).

---

## Learning Objectives (Bloom's Taxonomy)

### Remember
- State the Scherrer equation: B_t = 0.9 lambda / (t cos theta)
- State the strain broadening equation: B_epsilon = 4 epsilon tan(theta)
- State the thermal peak shift equation: delta(2theta) = -2 alpha_L delta_T tan(theta)
- Recall that the ICDD database contains 384,000+ reference PDF cards
- Recall that B_t in the Scherrer equation must be in radians, not degrees
- Recall that heating shifts peaks to lower 2theta (left shift)

### Understand
- Explain why smaller crystallites produce broader diffraction peaks
- Distinguish crystallite size (coherent scattering domain) from grain size
- Explain why size broadening scales with 1/cos(theta) while strain broadening scales with tan(theta)
- Explain physically why lattice expansion from heating shifts peaks to lower 2theta
- Explain the search/match procedure for phase identification using ICDD cards
- Explain why the Scherrer equation is valid only for crystallites in the ~5-200 nm range

### Apply
- Calculate crystallite size from measured FWHM using the Scherrer equation (with degree-to-radian conversion)
- Calculate the 2theta shift of a specific (hkl) peak due to thermal expansion
- Index an unknown cubic powder pattern and identify the compound using ICDD data
- Construct a Williamson-Hall plot from multi-peak broadening data

### Analyze
- Separate size and strain contributions to peak broadening using the Williamson-Hall method
- Determine whether observed broadening is dominated by size or strain effects
- Evaluate whether peak shifts are consistent with expected thermal expansion coefficients
- Critically assess whether Scherrer analysis is applicable to a given sample

---

## Episode Outline

### Part 1 — Phase Identification with the ICDD Database (~8 min)
- What is the ICDD and the PDF (Powder Diffraction File)?
- Anatomy of a PDF card: material, formula, crystal system, lattice parameters, 2theta positions, I/I0
- Search/match procedure: measure, search, match
- Real-world examples: failure analysis, quality control, unknown phase ID
- **Exam Corner (HW7 Q1):** Index the unknown cubic sulfur compound

### Part 2 — The Scherrer Equation: Crystallite Size from Peak Broadening (~8 min)
- Physical origin: finite crystal size limits constructive interference
- Equation narration with full symbol-by-symbol breakdown
- CRITICAL TRAP: B_t must be in radians
- Crystallite size vs. grain size distinction
- Valid range: ~5-200 nm
- Four real-world examples

### Part 3 — Microstrain Broadening and the Williamson-Hall Plot (~8 min)
- Physical origin: non-uniform strain from dislocations, vacancies, stacking faults
- Strain broadening equation narration
- Key insight: different angular dependences of size vs. strain broadening
- Williamson-Hall method: plot B cos(theta) vs. sin(theta)
- Intercept gives size, slope gives microstrain

### Part 4 — Thermal Expansion Effects on Peak Position (~8 min)
- Physical chain: heating -> lattice expansion -> d increases -> 2theta decreases
- Derivation from differentiating Bragg's Law
- Thermal peak shift equation narration
- **Exam Corner (HW6 Q3 / Study Problem vi):** Al (220) peak shift from 293 K to 800 K

### Wrap-Up and Exam Prep (~3 min)
- Summary of the three broadening/shift equations
- Top exam traps for this episode
- Connection to Episode 7 (complex structures)

---

## Key Equations

| # | Name | Equation | Key Notes |
|---|------|----------|-----------|
| 1 | Scherrer Equation | B_t = 0.9 lambda / (t cos theta) | B_t in RADIANS; t = crystallite size, not grain size |
| 2 | Strain Broadening | B_epsilon = 4 epsilon tan(theta) | epsilon = microstrain = delta_d / d |
| 3 | Williamson-Hall | B cos(theta) = 0.9 lambda / t + 4 epsilon sin(theta) | Linear plot separates size and strain |
| 4 | Thermal Peak Shift | delta(2theta) = -2 alpha_L delta_T tan(theta) | Result in radians; multiply by 180/pi for degrees |
| 5 | Linear Thermal Expansion | delta_a / a = alpha_L delta_T | alpha_L in K^-1 |

---

## Worked Problems

### HW7 Q1 — Unknown Cubic Sulfur Compound
- **Given:** Powder XRD pattern of unknown binary cubic compound, Cu K-alpha (lambda = 1.5418 A)
- **Task:** Index peaks, determine hkl, identify Bravais lattice, calculate lattice parameter
- **Approach:** Systematic cubic indexing (sin^2 theta ratios), compare to ICDD for pyrite (FeS2) or similar

### HW6 Q3 / Study Problem vi — Thermal Expansion of Al
- **Given:** Al, alpha_L = 23 x 10^-6 K^-1, a_RT = 0.405 nm, Cu K-alpha, heat from 293 K to 800 K
- **Task:** Find the shift of the (220) peak
- **Answer:** delta(2theta) = -0.854 degrees (peak shifts from ~65.16 to ~64.31 degrees)

---

## Prerequisite Knowledge
- Bragg's Law and d-spacing calculations (Episode 2)
- Cubic indexing procedure (Episode 3)
- Structure factor and selection rules (Episode 4)
- Relative intensity formula (Episode 5)
