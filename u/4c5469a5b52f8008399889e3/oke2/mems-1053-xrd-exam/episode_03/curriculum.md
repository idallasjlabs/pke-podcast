---
topic: "Crystal Systems, Miller Indices, and Indexing Powder Patterns"
episode: 3
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
feed: mems-1053-xrd-exam
chapter: "3-4, 10"
hw_questions: ["HW6 Q1", "Study Problem ii", "Study Problem iii"]
bloom_levels: ["Remember", "Understand", "Apply", "Analyze"]
prerequisites:
  - "Bragg's Law derivation and application (Episode 2)"
  - "d-spacing formula for cubic crystals (Episode 2)"
  - "Basic crystallography: unit cells, lattice parameters"
  - "Trigonometry: sine, cosine, tangent, inverse functions"
  - "X-ray wavelengths: Cu K-alpha = 1.5406 Angstroms, Mo K-alpha = 0.7107 Angstroms"
created: "2026-03-26"
---

# Curriculum: Episode 3 — Crystal Systems, Miller Indices, and Indexing Powder Patterns

## Learning Objectives

By the end of this episode, the listener will be able to:

| # | Objective | Bloom Level |
|---|-----------|-------------|
| LO1 | Name the seven crystal systems and their defining symmetry constraints on lattice parameters | Remember |
| LO2 | Distinguish the 14 Bravais lattices and identify which centering types exist for each crystal system, with emphasis on cubic cP, cI, and cF | Understand |
| LO3 | Determine Miller indices (hkl) for a plane given axis intercepts, and use correct notation for planes, families, directions, and direction families | Apply |
| LO4 | Execute the complete 7-step procedure to index a cubic powder diffraction pattern: measure 2-theta, compute sin-squared-theta, form ratios, identify N pattern, assign hkl, calculate lattice parameter a, and average | Apply |
| LO5 | Distinguish cP, cI, and cF Bravais lattice types from the sequence of allowed N values in a powder pattern | Analyze |
| LO6 | Apply the Nelson-Riley extrapolation method to obtain a precision lattice parameter from multiple peak measurements | Apply |
| LO7 | Work through HW6 Q1 (7 peaks, Cu K-alpha, identify cI, compute a), Study Problem ii (verify cubic, find a), and Study Problem iii (find hkl for largest 2-theta) completely | Apply / Analyze |

---

## Episode Arc

| Part | Title | Time (approx.) | Content |
|------|-------|----------------|---------|
| 1 | Cold Open + Hook | 0:00 – 2:30 | Why N=7 is impossible — the mystery of the missing peak |
| 2 | Crystal Systems and Bravais Lattices | 2:30 – 10:00 | 7 crystal systems, 14 Bravais lattices, cubic family (cP, cI, cF) with metal examples |
| 3 | Miller Index Notation | 10:00 – 17:00 | (hkl), {hkl}, [uvw], <uvw>; intercept-to-index procedure; worked examples |
| 4 | Indexing Procedure Deep Dive | 17:00 – 27:00 | 7-step procedure, N-value tables for cP/cI/cF, equation narration for a = lambda*sqrt(N)/(2*sin(theta)) |
| 5 | Exam Corner — HW6 Q1 | 27:00 – 37:00 | Full 7-peak indexing: sin^2(theta), ratios, identify cI, assign all hkl, compute a for each peak, average |
| 6 | Study Problems ii and iii | 37:00 – 42:00 | Verify cubic from 3 peaks; find hkl for largest 2-theta with Cu vs Mo radiation |
| 7 | Nelson-Riley Extrapolation | 42:00 – 46:00 | Precision measurement, cos^2(theta)/sin(theta) plot, why high-angle peaks matter |
| 8 | Summary + Outro | 46:00 – 48:00 | Recap LOs, key formulae, preview Episode 4 |

---

## Skill Progression

```
RECALL 7 crystal systems and constraints
  → RECALL 14 Bravais lattices and centering types
    → APPLY Miller index procedure (intercepts → reciprocals → clear fractions)
      → APPLY 7-step indexing procedure on powder pattern data
        → ANALYZE N-value sequence to identify Bravais lattice type
          → APPLY Nelson-Riley extrapolation for precision a
            → SYNTHESIZE: solve HW6 Q1, Study Problems ii and iii end-to-end
```

---

## Key Equations

| # | Equation | Context |
|---|----------|---------|
| E1 | N = h² + k² + l² | Defines the N value for any set of Miller indices |
| E2 | sin²(theta) = lambda² * N / (4a²) | Relates diffraction angle to N and lattice parameter |
| E3 | a = lambda * sqrt(N) / (2 * sin(theta)) | Lattice parameter from a single peak |
| E4 | d_hkl = a / sqrt(h² + k² + l²) | d-spacing for cubic crystals |
| E5 | Nelson-Riley: plot a vs cos²(theta)/sin(theta), extrapolate to theta = 90° | Precision lattice parameter |

---

## N-Value Reference Table

| N | hkl | cP | cI (h+k+l even) | cF (unmixed) |
|---|-----|----|-----------------|--------------|
| 1 | 100 | yes | -- | -- |
| 2 | 110 | yes | yes | -- |
| 3 | 111 | yes | -- | yes |
| 4 | 200 | yes | yes | yes |
| 5 | 210 | yes | -- | -- |
| 6 | 211 | yes | yes | -- |
| 7 | -- | impossible | impossible | impossible |
| 8 | 220 | yes | yes | yes |
| 9 | 300/221 | yes | -- | -- |
| 10 | 310 | yes | yes | -- |
| 11 | 311 | yes | -- | yes |
| 12 | 222 | yes | yes | yes |
| 13 | 320 | yes | -- | -- |
| 14 | 321 | yes | yes | -- |
| 16 | 400 | yes | yes | yes |
| 19 | 331 | yes | -- | yes |
| 20 | 420 | yes | yes | yes |

---

## Exam Connection

| Assignment | Question | Points | Topic |
|------------|----------|--------|-------|
| HW6 | Q1 | Full | 7 diffraction maxima, Cu K-alpha, index pattern, identify cI, calculate a |
| Study Prob | ii | -- | Verify cubic from 3 given 2-theta values, find a |
| Study Prob | iii | -- | Cubic a = 0.408 nm, find hkl for largest 2-theta with Cu and Mo radiation |
