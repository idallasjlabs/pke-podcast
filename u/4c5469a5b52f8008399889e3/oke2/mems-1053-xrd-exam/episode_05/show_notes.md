---
channel: oke2
series: "X-Ray Diffraction Unlocked"
episode: 5
title: "Diffraction Intensities — Multiplicity, LP Factor, and Ideal Powder Patterns"
format: show_notes
agent: Athena
created: "2026-03-26"
---

# Episode 5 Show Notes
## Diffraction Intensities — Multiplicity, LP Factor, and Ideal Powder Patterns
**Series:** X-Ray Diffraction Unlocked — MEMS 1053 XRD Exam Study Guide
**Chapters:** 4-5 (Cullity) | **Runtime:** ~35 min | **Date:** 2026-03-26

---

## Episode Summary

The structure factor (Episode 4) determines whether a peak exists. This episode determines how strong it is. The complete relative intensity formula for a powder diffractometer — I proportional to |F|^2 * p * LP * e^(-2M) — is dissected factor by factor: the multiplicity p (equivalent planes contributing to one powder peak), the Lorentz-polarization factor LP (angular dependence that boosts low-angle peaks), and the Debye-Waller temperature factor (thermal vibration attenuation at high angles). The ideal powder pattern construction procedure is presented step by step, and HW6 Q1 is worked in full — a seven-peak BCC indexing problem yielding a = 4.243 Angstroms.

---

## Core Equations

### Equation 1 — Complete Relative Intensity Formula

$$I_{hkl} \propto |F_{hkl}|^2 \cdot p_{hkl} \cdot \text{LP}(\theta) \cdot A \cdot e^{-2M}$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| I_hkl | Integrated intensity of peak hkl | arb. units |
| \|F_hkl\|^2 | Structure factor squared | electrons^2 |
| p_hkl | Multiplicity factor | dimensionless |
| LP(theta) | Lorentz-polarization factor | dimensionless |
| A | Absorption factor (constant for flat plate) | dimensionless |
| e^(-2M) | Debye-Waller temperature factor | dimensionless |

**When to use:** Calculating or comparing relative peak intensities in any powder diffraction pattern.

---

### Equation 2 — Lorentz-Polarization Factor

$$\text{LP} = \frac{1 + \cos^2(2\theta)}{\sin^2(\theta) \cdot \cos(\theta)}$$

| Symbol | Definition |
|--------|-----------|
| 1 + cos^2(2theta) | Polarization factor — partial polarization of scattered X-rays |
| sin^2(theta) * cos(theta) | Lorentz factor — geometric fraction of crystallites diffracting |

**Key behavior:** LP peaks strongly at low angles (LP ~ 263 at theta = 5 deg) and falls to small values at high angles (LP ~ 3.3 at theta = 40 deg). This explains why strong peaks cluster at low 2theta.

---

### Equation 3 — Debye-Waller (Temperature) Factor

$$e^{-2M}, \quad M = \frac{8\pi^2 \langle u^2 \rangle \sin^2(\theta)}{\lambda^2}$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| <u^2> | Mean square atomic displacement (thermal vibration) | Angstroms^2 |
| theta | Bragg angle | degrees |
| lambda | X-ray wavelength | Angstroms |

**Key behavior:** Reduces intensity most at high angles and high temperatures. At room temperature, effect is ~10-20% for high-angle peaks.

---

## Multiplicity Quick Reference (Cubic)

| Family {hkl} | p | Reason |
|---------------|---|--------|
| {100} | 6 | 3 axes x 2 signs |
| {110} | 12 | 3 axis-pairs x 4 sign combos |
| {111} | 8 | 2^3 sign permutations |
| {200} | 6 | Same form as {100} |
| {210} | 24 | 3! permutations x 2^2 signs (one index = 0) |
| {211} | 24 | 3 permutations of which index is repeated x 2^3 signs |
| {220} | 12 | Same form as {110} |
| {310} | 24 | Same form as {210} |
| {222} | 8 | Same form as {111} |
| {321} (general) | 48 | 3! x 2^3 = full cubic point group |

---

## HW6 Q1 — Complete Worked Solution Summary

**Given:** 7 peaks at theta = 14.89, 21.31, 26.43, 30.93, 35.08, 39.01, 42.84 deg; lambda = 1.542 Angstroms

| Peak | theta (deg) | d (Angstroms) | sin^2(theta) | Ratio | N | hkl | a (Angstroms) |
|------|------------|---------------|-------------|-------|---|-----|---------------|
| 1 | 14.89 | 3.001 | 0.06600 | 1.00 | 2 | 110 | 4.244 |
| 2 | 21.31 | 2.121 | 0.13213 | 2.00 | 4 | 200 | 4.242 |
| 3 | 26.43 | 1.732 | 0.19811 | 3.00 | 6 | 211 | 4.243 |
| 4 | 30.93 | 1.500 | 0.26420 | 4.00 | 8 | 220 | 4.243 |
| 5 | 35.08 | 1.341 | 0.33028 | 5.00 | 10 | 310 | 4.241 |
| 6 | 39.01 | 1.225 | 0.39614 | 6.00 | 12 | 222 | 4.244 |
| 7 | 42.84 | 1.134 | 0.46225 | 7.00 | 14 | 321 | 4.243 |

**Result:** Bravais lattice = cI (BCC). Average a = **4.243 Angstroms**.
**Key reasoning:** Ratios 1:2:3:4:5:6:7 with N=7 impossible forces multiply by 2 → N = 2,4,6,8,10,12,14 (all even) → h+k+l always even → BCC.

---

## Study Problems Covered

- **Study Problem 6:** Write the relative intensity formula for a powder XRD diffractometer → I ∝ |F|^2 * p * LP * e^(-2M)
- **Study Problem 7:** Multiplicity of {100}, {110}, {111}, {120}, {321} in orthorhombic, tetragonal, and cubic systems (full table provided in episode)

---

## Connections to Other Episodes

| Episode | Connection |
|---------|-----------|
| Ep 2 — Bragg's Law | Every 2theta calculation uses 2d sin(theta) = lambda |
| Ep 3 — Indexing | HW6 Q1 uses the same indexing procedure; this episode adds the intensity dimension |
| Ep 4 — Structure Factor | |F|^2 is one factor among five; multiplicity and LP modify the observed pattern |
| Ep 6 — Applications | Phase ID, Scherrer equation, and thermal effects all build on the intensity foundation |

---

## Key Takeaways

1. **Five factors** determine peak intensity: |F|^2, multiplicity p, LP factor, absorption A, Debye-Waller e^(-2M)
2. **Multiplicity** depends on crystal symmetry — cubic has the highest values; triclinic the lowest
3. **LP factor** peaks at low angles — explains clustering of strong peaks at small 2theta
4. **Debye-Waller** attenuates high-angle peaks more, especially at elevated temperature
5. **Ideal pattern construction:** list allowed hkl → calculate 2theta → compute |F|^2 * p * LP → normalize to 100%
6. **BCC signature:** N values are all even (h+k+l always even); sequence 2,4,6,8,10,12,14...
