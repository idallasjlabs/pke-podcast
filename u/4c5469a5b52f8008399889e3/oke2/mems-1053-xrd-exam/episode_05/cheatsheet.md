---
channel: oke2
series: "X-Ray Diffraction Unlocked"
episode: 5
title: "Diffraction Intensities Cheat Sheet"
format: cheatsheet
created: "2026-03-26"
---

# Episode 5 Cheat Sheet — Diffraction Intensities
**MEMS 1053 XRD Exam | Chapters 4-5 (Cullity)**

---

## THE COMPLETE INTENSITY FORMULA

$$I_{hkl} \propto |F_{hkl}|^2 \cdot p_{hkl} \cdot \text{LP}(\theta) \cdot e^{-2M}$$

| Factor | Symbol | What It Does | Angular Trend |
|--------|--------|-------------|---------------|
| Structure factor squared | \|F\|^2 | Encodes atom arrangement + scattering power | Decreases (f drops with angle) |
| Multiplicity | p | Counts equivalent planes piling into one peak | Constant per hkl family |
| Lorentz-polarization | LP | Geometric + polarization corrections | **Peaks at low angles** |
| Debye-Waller | e^(-2M) | Thermal vibration attenuation | **Decreases at high angles** |
| Absorption | A | Sample absorption correction | Constant (flat plate) — cancels |

---

## MULTIPLICITY TABLE — CUBIC

| {hkl} | N = h^2+k^2+l^2 | p (cubic) | Pattern |
|--------|------------------|-----------|---------|
| {100} | 1 | **6** | 3 axes x 2 signs |
| {110} | 2 | **12** | 3 pairs x 4 signs |
| {111} | 3 | **8** | 2^3 sign combos |
| {200} | 4 | **6** | same as {100} |
| {210} | 5 | **24** | 3! perms x 2^2 signs |
| {211} | 6 | **24** | 3 perms x 2^3 signs |
| {220} | 8 | **12** | same as {110} |
| {221} | 9 | **24** | |
| {300} | 9 | **6** | same as {100} |
| {310} | 10 | **24** | same as {210} |
| {311} | 11 | **24** | same as {211} |
| {222} | 12 | **8** | same as {111} |
| {320} | 13 | **24** | same as {210} |
| {321} | 14 | **48** | 3! x 2^3 (general) |

**Rule:** General {hkl} with all different, all nonzero → p = 48 (maximum in cubic)

---

## MULTIPLICITY COMPARISON ACROSS CRYSTAL SYSTEMS (Study Problem 7)

| {hkl} | Orthorhombic | Tetragonal | Cubic |
|--------|-------------|-----------|-------|
| {100} | 2 | 4 | 6 |
| {110} | 4 | 4 | 12 |
| {111} | 8 | 8 | 8 |
| {120} | 4 | 8 | 24 |
| {321} | 8 | 16 | 48 |

**Key insight:** {111} has p=8 in ALL systems because only sign permutations matter (all indices same magnitude).

---

## LORENTZ-POLARIZATION FACTOR

$$\text{LP} = \frac{1 + \cos^2(2\theta)}{\sin^2(\theta) \cdot \cos(\theta)}$$

| Component | Formula | Physical Origin |
|-----------|---------|----------------|
| Polarization | (1 + cos^2(2theta)) / 2 | Partial polarization of scattered X-rays |
| Lorentz | 1 / (2 sin^2(theta) cos(theta)) | Fraction of crystallites diffracting + sweep rate |

### LP Quick Values

| theta (deg) | 2theta (deg) | LP (approx) |
|-------------|-------------|-------------|
| 5 | 10 | ~263 |
| 10 | 20 | ~66 |
| 15 | 30 | ~28 |
| 20 | 40 | ~15 |
| 30 | 60 | ~6.0 |
| 40 | 80 | ~3.3 |
| 45 | 90 | ~2.8 |

**Exam takeaway:** LP is HUGE at low angles, small at high angles. This is WHY strong peaks cluster at low 2theta.

---

## DEBYE-WALLER (TEMPERATURE) FACTOR

$$e^{-2M}, \quad M = \frac{8\pi^2 \langle u^2 \rangle \sin^2\theta}{\lambda^2}$$

| Material | T (K) | <u^2> (Angstroms^2) |
|----------|-------|---------------------|
| Cu | 293 | 0.019 |
| Al | 293 | 0.026 |
| W | 293 | 0.003 |

**Rules:**
- Higher T → larger <u^2> → more attenuation
- Higher theta → larger sin^2(theta) → more attenuation
- Light atoms vibrate more → larger <u^2>
- Stiff/heavy atoms vibrate less → smaller <u^2>

---

## IDEAL POWDER PATTERN CONSTRUCTION — 5 STEPS

| Step | Action | Tool |
|------|--------|------|
| 1 | List all allowed hkl (selection rules) | Structure factor from Ep 4 |
| 2 | Calculate 2theta for each hkl | Bragg's Law: 2d sin(theta) = lambda |
| 3 | Calculate \|F\|^2 at each angle | f from scattering factor tables |
| 4 | Multiply by p x LP(theta) | Multiplicity table + LP formula |
| 5 | Normalize strongest = 100% | Division |

**Result = ICDD reference card pattern**

---

## BCC IDENTIFICATION FROM POWDER PATTERN

**Signature:** N values are ALL EVEN → 2, 4, 6, 8, 10, 12, 14...

**Selection rule:** h + k + l = even (required for nonzero F)

**Comparison:**

| Lattice | N sequence | First 7 allowed N |
|---------|-----------|-------------------|
| cP (simple) | 1,2,3,4,5,6,8... | 1, 2, 3, 4, 5, 6, 8 |
| cI (BCC) | 2,4,6,8,10,12,14... | 2, 4, 6, 8, 10, 12, 14 |
| cF (FCC) | 3,4,8,11,12,16,19... | 3, 4, 8, 11, 12, 16, 19 |

**N = 7 is impossible** (no integer h,k,l satisfy h^2+k^2+l^2 = 7)

---

## HW6 Q1 QUICK REFERENCE

| Peak | theta | hkl | N | d (A) | a (A) | p |
|------|-------|-----|---|-------|-------|---|
| 1 | 14.89 | 110 | 2 | 3.001 | 4.244 | 12 |
| 2 | 21.31 | 200 | 4 | 2.121 | 4.242 | 6 |
| 3 | 26.43 | 211 | 6 | 1.732 | 4.243 | 24 |
| 4 | 30.93 | 220 | 8 | 1.500 | 4.243 | 12 |
| 5 | 35.08 | 310 | 10 | 1.341 | 4.241 | 24 |
| 6 | 39.01 | 222 | 12 | 1.225 | 4.244 | 8 |
| 7 | 42.84 | 321 | 14 | 1.134 | 4.243 | 48 |

**Bravais lattice:** cI (BCC) | **a = 4.243 Angstroms**
