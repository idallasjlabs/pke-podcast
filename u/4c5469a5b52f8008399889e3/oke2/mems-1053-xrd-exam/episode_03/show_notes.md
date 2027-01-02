---
topic: "Crystal Systems, Miller Indices, and Indexing Powder Patterns"
episode: 3
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
feed: mems-1053-xrd-exam
chapter: "3-4, 10"
hw_questions: ["HW6 Q1", "Study Problem ii", "Study Problem iii"]
runtime_estimate_min: 48
created: "2026-03-26"
type: show_notes
---

# X-Ray Diffraction Unlocked — Episode 3
## Crystal Systems, Miller Indices, and Indexing Powder Patterns

**Chapters 3-4, 10 | HW6 Q1, Study Problems ii & iii | ~48 minutes**

---

## Executive Summary

This episode teaches the complete practical procedure for indexing a cubic powder diffraction pattern — the single most important calculation skill for the XRD exam. Starting from the seven crystal systems and fourteen Bravais lattices, we build through Miller index notation to the full seven-step indexing procedure. The core insight is that sin-squared-theta is proportional to N = h-squared + k-squared + l-squared for cubic crystals, and the sequence of allowed N values uniquely identifies the Bravais lattice type: cP (all N), cI (even N only), or cF (unmixed indices only). HW6 Q1 is worked completely with all seven peaks indexed as cI (BCC), yielding a = 4.238 Angstroms.

---

## Key Takeaways

1. **N = 7 is impossible**: No combination of three integers squared sums to 7. If your indexing produces N = 7, you have made an error. Same for N = 15.

2. **The N-value sequence is the fingerprint of the Bravais lattice**: cP gives 1, 2, 3, 4, 5, 6, 8...; cI gives 2, 4, 6, 8, 10, 12, 14...; cF gives 3, 4, 8, 11, 12, 16, 19, 20... Learn these sequences cold.

3. **BCC ratios look deceptively simple**: When you divide cI N-values by the smallest (2), you get 1, 2, 3, 4, 5, 6, 7 — which looks like cP with N = 1, 2, 3, 4, 5, 6, 7. The trick is recognizing that N = 7 is impossible, so the actual N values must be 2, 4, 6, 8, 10, 12, 14.

4. **Each peak independently gives a lattice parameter**: a = lambda * sqrt(N) / (2 sin theta). All values should agree closely. Scatter indicates either incorrect indexing or non-cubic crystal.

5. **Nelson-Riley extrapolation eliminates systematic errors**: Plot a vs. cos-squared-theta / sin-theta + cos-squared-theta / theta. Extrapolate to theta = 90 degrees. High-angle peaks are always more reliable.

6. **Mo K-alpha accesses far more reflections than Cu K-alpha**: Shorter wavelength means larger maximum N, more peaks, better lattice parameter determination. Cu is standard, but Mo gives more data.

---

## Homework Problems Covered

### HW6 Q1 — Full Indexing (Exam Corner)
- **Given**: 7 peaks at theta = 14.89, 21.31, 26.43, 30.93, 35.08, 39.01, 42.84 degrees; Cu K-alpha
- **Result**: cI (BCC), N = 2, 4, 6, 8, 10, 12, 14; hkl = (110), (200), (211), (220), (310), (222), (321); a = 4.238 Angstroms
- **Key trick**: Ratios 1:2:3:4:5:6:7 with "N = 7" appearing means multiply all by 2 to get true N values

### Study Problem ii — Verify Cubic
- **Given**: 2-theta values for (100), (220), (310)
- **Method**: Calculate a from each peak; if all agree, crystal is cubic
- **Result**: a = 2.997-2.998 Angstroms from all three peaks — confirmed cubic

### Study Problem iii — Maximum Accessible N
- **Given**: a = 0.408 nm; find highest hkl with Cu K-alpha and Mo K-alpha
- **Result**: Cu gives N_max = 27, hkl = (511) or (333); Mo gives N_max = 131, hkl = (11,3,1)

---

## Crystal Systems Quick Reference

| # | System | Constraints | Bravais Lattices |
|---|--------|-------------|-----------------|
| 1 | Triclinic | a != b != c; alpha != beta != gamma != 90 | P |
| 2 | Monoclinic | a != b != c; alpha = gamma = 90; beta != 90 | P, C |
| 3 | Orthorhombic | a != b != c; alpha = beta = gamma = 90 | P, C, I, F |
| 4 | Tetragonal | a = b != c; alpha = beta = gamma = 90 | P, I |
| 5 | Trigonal | a = b = c; alpha = beta = gamma != 90 | R |
| 6 | Hexagonal | a = b != c; alpha = beta = 90; gamma = 120 | P |
| 7 | Cubic | a = b = c; alpha = beta = gamma = 90 | P, I, F |

---

## Miller Index Notation

| Notation | Meaning | Example |
|----------|---------|---------|
| (hkl) | Specific plane | (110) — one plane |
| {hkl} | Family of equivalent planes | {110} — 12 planes in cubic |
| [uvw] | Specific direction | [111] — body diagonal |
| <uvw> | Family of equivalent directions | <110> — 12 directions in cubic |

---

## Equations Used This Episode

| Equation | Use |
|----------|-----|
| sin^2(theta) = lambda^2 * N / (4a^2) | Relates peak position to N value |
| a = lambda * sqrt(N) / (2 sin theta) | Lattice parameter from single peak |
| d_hkl = a / sqrt(N) | d-spacing for cubic |
| N = h^2 + k^2 + l^2 | Definition of N |
| Nelson-Riley: f(theta) = cos^2(theta)/sin(theta) + cos^2(theta)/theta | Extrapolation function |

---

## Next Episode Preview

**Episode 4: The Structure Factor — What Controls Whether a Peak Exists**
- Why BCC is missing h+k+l = odd peaks (structure factor derivation)
- Why FCC is missing mixed-index peaks
- Atomic scattering factor f and its angle dependence
- HW6 Q2: Structure factors for Al, Ta, GaAs, CaF2
