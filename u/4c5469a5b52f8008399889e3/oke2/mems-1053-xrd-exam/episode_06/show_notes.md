---
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
episode: 6
title: "Powder XRD Applications — Phase ID, Peak Broadening, and Thermal Effects"
format: show_notes
agent: Athena
created: "2026-03-26"
---

# Episode 6 Show Notes
## Powder XRD Applications — Phase ID, Peak Broadening, and Thermal Effects
**Series:** X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide
**Chapter:** 10 | **Runtime:** ~35 min | **Date:** 2026-03-26

---

## Episode Summary

This episode puts your XRD toolkit to work on four practical applications: identifying unknown phases with the ICDD database, measuring crystallite size with the Scherrer equation, separating size and strain broadening with the Williamson-Hall method, and predicting peak shifts from thermal expansion. Two homework problems are worked in full: HW7 Q1 (indexing an unknown cubic sulfur compound) and HW6 Q3 / Study Problem vi (thermal expansion peak shift in aluminum).

---

## Core Equations

### Equation 1 — Scherrer Equation (Crystallite Size)

$$B_t = \frac{0.9 \, \lambda}{t \, \cos\theta}$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| B_t | Full Width at Half Maximum (FWHM) | **radians** |
| lambda | X-ray wavelength | Angstroms or nm |
| t | Crystallite size (coherent scattering domain) | Angstroms or nm |
| theta | Bragg angle | degrees |

**CRITICAL:** B_t must be in radians. Convert from degrees: B_rad = B_deg x pi/180.

---

### Equation 2 — Microstrain Broadening

$$B_\varepsilon = 4 \, \varepsilon \, \tan\theta$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| B_epsilon | Strain-induced broadening | radians |
| epsilon | Microstrain (delta_d / d) | dimensionless |
| theta | Bragg angle | degrees |

**Key insight:** Strain broadening scales with tan(theta); size broadening scales with 1/cos(theta).

---

### Equation 3 — Williamson-Hall Plot

$$B \cos\theta = \frac{0.9\lambda}{t} + 4\varepsilon \sin\theta$$

Plot B cos(theta) vs. sin(theta):
- **Intercept** = 0.9 lambda / t --> crystallite size
- **Slope** = 4 epsilon --> microstrain

---

### Equation 4 — Thermal Peak Shift

$$\Delta(2\theta) = -2 \, \alpha_L \, \Delta T \, \tan\theta$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| delta(2theta) | Peak shift | radians (convert to degrees: x 180/pi) |
| alpha_L | Linear thermal expansion coefficient | K^-1 |
| delta_T | Temperature change | K |
| theta | Bragg angle | degrees |
| negative sign | Heating shifts peaks LEFT (lower 2theta) | — |

---

## Worked Problems

### HW7 Q1 — Unknown Cubic Sulfur Compound

**Given:** Powder XRD of unknown binary cubic compound, Cu K-alpha (1.5418 A)
**Approach:**
1. Measure 2theta positions, convert to sin^2(theta)
2. Form ratios to identify N = h^2 + k^2 + l^2 values
3. Determine Bravais lattice from N-value pattern
4. Calculate a = lambda sqrt(N) / (2 sin theta) for each peak
5. Compare a to known values (pyrite FeS2: a ~ 5.418 A)
6. Note: complex motif can cause additional absences beyond Bravais lattice rules

---

### HW6 Q3 / Study Problem vi — Al (220) Peak Shift

**Given:** Al, alpha_L = 23 x 10^-6 K^-1, a = 0.405 nm, Cu K-alpha (0.15412 nm), heat 293 K to 800 K

| Step | Calculation | Result |
|------|------------|--------|
| d_220 | 0.405 / sqrt(8) | 0.14320 nm |
| sin(theta) | 0.15412 / (2 x 0.14320) | 0.5382 |
| theta | arcsin(0.5382) | 32.58 deg |
| 2theta (RT) | 2 x 32.58 | 65.16 deg |
| delta_T | 800 - 293 | 507 K |
| tan(theta) | tan(32.58) | 0.6401 |
| delta(2theta) rad | -2 x 23e-6 x 507 x 0.6401 | -0.01493 rad |
| delta(2theta) deg | -0.01493 x 180/pi | **-0.855 deg** |
| 2theta (800 K) | 65.16 - 0.85 | **~64.31 deg** |

**Result:** Peak shifts 0.85 deg to the LEFT (lower 2theta).

---

## Key Concepts

### Phase Identification (ICDD)
- ICDD = International Centre for Diffraction Data
- 384,000+ reference PDF (Powder Diffraction File) cards
- Each card: material, formula, crystal system, lattice parameters, 2theta positions, I/I0
- Search/match: measure pattern, search database, confirm match

### Crystallite Size vs. Grain Size
- Scherrer equation gives **crystallite size** = coherent scattering domain
- This is NOT grain size (grains can contain multiple crystallite domains)
- Valid range: ~5-200 nm
- Above 200 nm: instrument-limited broadening dominates

### Williamson-Hall Method
- Separates size and strain contributions to broadening
- Requires multiple peaks across a range of 2theta
- Must subtract instrumental broadening first (quadrature subtraction)

---

## Exam Traps

| # | Trap | Consequence |
|---|------|-------------|
| 1 | B_t in Scherrer must be in RADIANS | Wrong by factor of ~57 if using degrees |
| 2 | Scherrer gives crystallite size, not grain size | Conceptual error on short-answer questions |
| 3 | Thermal expansion: negative sign means lower 2theta | Sign error if you forget |
| 4 | Thermal shift equation gives RADIANS | Must convert to degrees for final answer |
| 5 | Size broadening ~ 1/cos(theta), strain ~ tan(theta) | Different angular dependence is basis of Williamson-Hall |

---

## Real-World Applications Mentioned

1. **Failure analysis** — identify corrosion products (hematite vs. magnetite vs. goethite) by ICDD match
2. **Nanocrystalline metals** — ball-milled iron: Scherrer shows 5-20 nm crystallites
3. **Phase ID of corrosion products** — match powder pattern to iron oxides in ICDD
4. **In-situ high-temperature XRD on steel** — track austenite-to-martensite transformation via peak shifts
5. **Pharmaceutical QC** — confirm correct polymorph by diffraction fingerprint
6. **Solar cell silicon** — residual strain measured by peak broadening

---

## Connections to Other Episodes

| Episode | Connection |
|---------|-----------|
| Ep 1 | Cu K-alpha wavelength used in all calculations |
| Ep 2 | Bragg's Law is the starting point for thermal shift derivation |
| Ep 3 | Cubic indexing procedure used in HW7 Q1 |
| Ep 4 | Structure factor explains additional absences in pyrite beyond Bravais rules |
| Ep 5 | Relative intensity (I/I0) used in ICDD PDF cards for phase matching |
| Ep 7 | Complex structures: BaTiO3, FePt (next episode) |

---

## Further Reading

- Cullity & Stock, *Elements of X-Ray Diffraction*, Chapter 10: Particle Size Determination and Line Broadening
- ICDD website: www.icdd.com
- Williamson, G.K. & Hall, W.H. (1953), Acta Metallurgica 1, 22-31 — original Williamson-Hall paper
