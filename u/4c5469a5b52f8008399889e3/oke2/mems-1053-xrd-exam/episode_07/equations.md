---
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
episode: 7
title: "Equations Reference — Complex Structures"
format: equations
created: "2026-03-26"
---

# Episode 7 Equations Reference
## Complex Structures — Chapters 5, 10 | MEMS 1053 XRD Exam

---

## Equation 1 — BaTiO3 Cubic Structure Factor

### LaTeX

$$F_{hkl} = f_{Ba} + f_{Ti}\,e^{i\pi(h+k+l)} + f_O\!\left[e^{i\pi(h+k)} + e^{i\pi(h+l)} + e^{i\pi(k+l)}\right]$$

### Spoken Form
"F sub h k l equals f sub Ba, plus f sub Ti times e to the power of i pi times the quantity h plus k plus l, plus f sub O times the bracket: e to the power of i pi times h plus k, plus e to the power of i pi times h plus l, plus e to the power of i pi times k plus l, end bracket."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| F_hkl | Structure factor | electron units | Complex amplitude of scattered wave from one unit cell |
| f_Ba | Barium scattering factor | electrons | Scattering amplitude of Ba at given sin(θ)/λ |
| f_Ti | Titanium scattering factor | electrons | Scattering amplitude of Ti at given sin(θ)/λ |
| f_O | Oxygen scattering factor | electrons | Scattering amplitude of O at given sin(θ)/λ |
| h, k, l | Miller indices | dimensionless | Identify the diffracting plane family |

### Applicability
Cubic perovskite BaTiO3 above 125°C. Space group Pm-3m. Atom positions: Ba(0,0,0), Ti(½,½,½), O(½,½,0), O(½,0,½), O(0,½,½). Same expression applies to tetragonal phase (same fractional coordinates).

### Derivation Note
Five-term structure factor from general formula F = Σ f_m exp(2πi(hu_m + kv_m + lw_m)). Each exponential simplifies because all fractional coordinates are 0 or ½, giving exp(inπ) = (−1)^n.

---

## Equation 2 — Tetragonal d-Spacing

### LaTeX

$$\frac{1}{d^2} = \frac{h^2 + k^2}{a^2} + \frac{l^2}{c^2}$$

### Spoken Form
"One divided by d squared equals h squared plus k squared, all divided by a squared, plus l squared divided by c squared."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| d | Interplanar spacing | Å or nm | Distance between adjacent (hkl) planes |
| a | Lattice parameter (a = b) | Å or nm | In-plane lattice parameter |
| c | Lattice parameter | Å or nm | Out-of-plane lattice parameter |
| h, k, l | Miller indices | dimensionless | Plane family identifier |

### Applicability
Tetragonal crystals (a = b ≠ c). Reduces to cubic formula when a = c.

### Key Application
Tetragonal BaTiO3: a = 3.992 Å, c = 4.036 Å.
- d₀₀₁ = c = 4.036 Å → 2θ = 22.0° (Cu Kα)
- d₁₀₀ = a = 3.992 Å → 2θ = 22.3° (Cu Kα)

---

## Equation 3 — FePt L1₀ Structure Factor

### LaTeX

$$F_{hkl} = f_{Fe}\!\left[1 + e^{i\pi(h+k)}\right] + f_{Pt}\!\left[e^{i\pi(k+l)} + e^{i\pi(h+l)}\right]$$

### Spoken Form
"F sub h k l equals f sub Fe times the quantity one plus e to the i pi times h plus k, end quantity, plus f sub Pt times the quantity e to the i pi times k plus l, plus e to the i pi times h plus l, end quantity."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| f_Fe | Iron scattering factor | electrons | Scattering from Fe atoms |
| f_Pt | Platinum scattering factor | electrons | Scattering from Pt atoms |

### Evaluation Summary

| h+k parity | h+k+l parity | Iron bracket | Pt bracket | F | Type |
|------------|-------------|-------------|-----------|---|------|
| Odd | Any | 0 | 0 | 0 | Extinct |
| Even | Even | 2 | +2 | 2(f_Fe + f_Pt) | Fundamental |
| Even | Odd | 2 | −2 | 2(f_Fe − f_Pt) | Superstructure |

### Derivation Note
Four-atom unit cell: Fe at (0,0,0) and (½,½,0); Pt at (0,½,½) and (½,0,½). Each exponential term evaluated using exp(inπ) = (−1)^n.

---

## Equation 4 — Relative Intensity Formula

### LaTeX

$$\frac{I_1}{I_2} = \frac{|F_1|^2 \cdot p_1 \cdot LP_1}{|F_2|^2 \cdot p_2 \cdot LP_2}$$

### Spoken Form
"I sub one divided by I sub two equals the absolute value of F sub one squared times p sub one times LP sub one, all divided by the absolute value of F sub two squared times p sub two times LP sub two."

### Variable Definitions

| Symbol | Name | Units |
|--------|------|-------|
| I | Integrated intensity | arbitrary (ratio is dimensionless) |
| \|F\|² | Structure factor squared | electron² |
| p | Multiplicity | dimensionless |
| LP | Lorentz-polarization factor | dimensionless |

### Application to BaTiO3 Tetragonal

| Peak | hkl | \|F\|² | p | LP | I (relative) |
|------|-----|--------|---|-----|-------------|
| 1st | 001 | 625 | 2 | 52.0 | 65,000 |
| 2nd | 100 | 625 | 4 | 50.8 | 127,000 |

Ratio: I(001)/I(100) = 65,000/127,000 ≈ **0.51**

---

## Equation 5 — Goldschmidt Tolerance Factor

### LaTeX

$$t = \frac{R_A + R_X}{\sqrt{2}\,(R_B + R_X)}$$

### Spoken Form
"t equals the quantity R sub A plus R sub X, all divided by the square root of two times the quantity R sub B plus R sub X."

### Variable Definitions

| Symbol | Name | Physical Meaning |
|--------|------|-----------------|
| t | Tolerance factor | Deviation from ideal cubic perovskite (t = 1 is ideal) |
| R_A | A-site cation radius | Large cation at corners (Ba²⁺: 0.136 nm) |
| R_B | B-site cation radius | Small cation at body center (Ti⁴⁺: 0.0605 nm) |
| R_X | Anion radius | Oxygen at face centers (O²⁻: 0.140 nm) |

### Related: Lattice Parameter Estimate

$$a = \sqrt{2}\,(R_A + R_X)$$

For BaTiO3: a = √2 × (0.136 + 0.140) = √2 × 0.276 = 0.390 nm = 3.90 Å. Experimental: 4.00 Å.

---

## Equation 6 — Interstitial Site Radius Ratios (FCC)

### Tetrahedral Site

$$r_{tet} = 0.225 \times R_{sphere}$$

### Octahedral Site

$$r_{oct} = 0.414 \times R_{sphere}$$

### Spoken Form
"The maximum radius that fits in a tetrahedral interstitial site equals 0.225 times the radius of the host sphere. The maximum radius for an octahedral site equals 0.414 times the host sphere radius."

### Variable Definitions

| Symbol | Name | Units |
|--------|------|-------|
| r_tet | Maximum guest radius for tetrahedral site | same as R |
| r_oct | Maximum guest radius for octahedral site | same as R |
| R_sphere | Host sphere radius | nm or Å |

### Application (HW6 Q3)
R_sphere = 0.354 nm. r_tet = 0.080 nm. r_oct = 0.147 nm. Nanoparticle r = 0.25 nm → too large for either site.

---

## Equation 7 — Superstructure-to-Fundamental Intensity Ratio

### LaTeX

$$\frac{I_{super}}{I_{fund}} \propto \left(\frac{f_A - f_B}{f_A + f_B}\right)^2$$

### Spoken Form
"The ratio of superstructure intensity to fundamental intensity is proportional to the quantity f sub A minus f sub B, divided by f sub A plus f sub B, all squared."

### Application
FePt at forward scattering: f_Fe ≈ 26, f_Pt ≈ 78. Ratio = (−52/104)² = 0.25. Superstructure peaks are about 25% of fundamental intensity.

### Physical Meaning
When f_A = f_B, the ratio is zero — superstructure peaks vanish and ordered structure looks like disordered FCC. Maximum contrast occurs when f_A and f_B differ most (large ΔZ).

---

## Equation 8 — Lorentz-Polarization Factor

### LaTeX

$$LP = \frac{1 + \cos^2(2\theta)}{\sin^2(\theta)\cos(\theta)}$$

### Spoken Form
"LP equals one plus cosine squared of two theta, all divided by sine squared of theta times cosine of theta."

### Numerical Values Used in This Episode

| 2θ (°) | LP |
|---------|-----|
| 22.0 | 52.0 |
| 22.3 | 50.8 |

Note: LP varies slowly at low angles — the 0.3° peak separation in BaTiO3 produces less than 3% LP difference.
