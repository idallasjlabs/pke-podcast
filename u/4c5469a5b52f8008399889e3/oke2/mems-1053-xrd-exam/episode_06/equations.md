---
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
episode: 6
title: "Equations Reference — Powder XRD Applications"
format: equations
created: "2026-03-26"
---

# Episode 6 Equations Reference
## Powder XRD Applications — Phase ID, Peak Broadening, and Thermal Effects | MEMS 1053

---

## Equation 1 — Scherrer Equation (Crystallite Size from Peak Broadening)

### LaTeX

$$B_t = \frac{0.9 \, \lambda}{t \, \cos\theta}$$

### Spoken Form
"B sub t equals 0.9 times lambda, divided by, t times cosine theta."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| B_t | Full Width at Half Maximum (FWHM) | **radians** | Measured peak width at half the peak height |
| 0.9 | Scherrer constant (shape factor) | dimensionless | Assumes approximately spherical crystallites |
| lambda | X-ray wavelength | nm or Angstroms | Must match units used for t |
| t | Crystallite size | nm or Angstroms | Size of the coherent scattering domain (NOT grain size) |
| theta | Bragg angle | radians or degrees | Half the measured 2theta diffraction angle |

### Applicability
- Valid for crystallites in the range ~5-200 nm
- Above ~200 nm, peak broadening is dominated by instrument resolution, not crystallite size
- Below ~5 nm, the concept of a crystal lattice begins to break down

### Critical Trap
**B_t must be in radians.** If the FWHM is measured in degrees (as most instruments report), convert before using: B_rad = B_deg x (pi / 180).

### Rearranged for Crystallite Size
$$t = \frac{0.9 \, \lambda}{B_t \, \cos\theta}$$

---

## Equation 2 — Microstrain Broadening

### LaTeX

$$B_\varepsilon = 4 \, \varepsilon \, \tan\theta$$

### Alternate Form
$$B_\varepsilon = 2 \, \frac{\Delta d}{d} \, \tan\theta$$

### Spoken Form
"B sub epsilon equals 4 times epsilon times tangent theta."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| B_epsilon | Strain-induced broadening | radians | Additional peak width due to microstrain |
| epsilon | Microstrain | dimensionless | Non-uniform strain = delta_d / d; arises from dislocations, vacancies, stacking faults |
| theta | Bragg angle | degrees or radians | Half the measured 2theta diffraction angle |
| delta_d / d | Fractional change in d-spacing | dimensionless | Local variation in interplanar spacing |

### Key Distinction from Size Broadening
- **Size broadening** scales with **1/cos(theta)** — relatively constant across all angles
- **Strain broadening** scales with **tan(theta)** — increases significantly at high angles
- This different angular dependence is the basis of the Williamson-Hall separation method

---

## Equation 3 — Williamson-Hall Equation (Separating Size and Strain)

### LaTeX

$$B \cos\theta = \frac{0.9 \, \lambda}{t} + 4 \, \varepsilon \, \sin\theta$$

### Spoken Form
"B times cosine theta equals 0.9 times lambda divided by t, plus 4 times epsilon times sine theta."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| B | Total measured broadening (FWHM) | radians | Combined size + strain broadening |
| cos(theta) | Cosine of Bragg angle | dimensionless | Projection factor |
| 0.9 lambda / t | Size contribution | radians | y-intercept of the plot |
| 4 epsilon sin(theta) | Strain contribution | radians | Slope term |

### Plotting Procedure
1. Measure B (FWHM in radians) and theta for multiple peaks
2. Plot B cos(theta) on the y-axis vs. sin(theta) on the x-axis
3. Fit a straight line
4. **Intercept** = 0.9 lambda / t --> solve for crystallite size t
5. **Slope** = 4 epsilon --> solve for microstrain epsilon

### Applicability
- Requires multiple well-resolved peaks across a range of 2theta
- Assumes isotropic size and strain (anisotropic materials need modified methods)
- Instrument broadening must be subtracted before applying

---

## Equation 4 — Thermal Peak Shift (from Lattice Expansion)

### LaTeX

$$\Delta(2\theta) = -2 \, \alpha_L \, \Delta T \, \tan\theta$$

### Spoken Form
"Delta 2-theta equals negative 2 times alpha sub L times delta T times tangent theta."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| delta(2theta) | Shift in diffraction angle | **radians** (convert to degrees: multiply by 180/pi) | How far the peak moves on the diffractometer |
| -2 | Sign and geometric factor | — | Negative sign means heating shifts peaks LEFT (lower 2theta) |
| alpha_L | Linear coefficient of thermal expansion | K^-1 | Fractional length change per degree |
| delta_T | Temperature change | K | T_final - T_initial |
| tan(theta) | Tangent of Bragg angle | dimensionless | High-angle peaks shift more than low-angle peaks |

### Derivation Chain
1. Start with Bragg's Law: 2d sin(theta) = lambda
2. Differentiate: 2 delta_d sin(theta) + 2d cos(theta) delta_theta = 0
3. Rearrange: delta(2theta) = -2 (delta_d / d) tan(theta)
4. Substitute delta_d / d = alpha_L delta_T
5. Result: delta(2theta) = -2 alpha_L delta_T tan(theta)

### Sign Convention
- **Heating (delta_T > 0):** delta(2theta) is NEGATIVE --> peaks shift to LOWER 2theta (LEFT)
- **Cooling (delta_T < 0):** delta(2theta) is POSITIVE --> peaks shift to HIGHER 2theta (RIGHT)

---

## Equation 5 — Linear Coefficient of Thermal Expansion

### LaTeX

$$\alpha_L = \frac{1}{L}\frac{\Delta L}{\Delta T}$$

### For Cubic Crystals

$$\frac{\Delta a}{a} = \alpha_L \, \Delta T$$

### Spoken Form
"Alpha sub L equals one over L times delta L over delta T."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| alpha_L | Linear coefficient of thermal expansion | K^-1 | Fractional length change per kelvin |
| L | Original length (or lattice parameter) | m or nm | Reference dimension at initial temperature |
| delta_L | Change in length | m or nm | Expansion (positive) or contraction (negative) |
| delta_T | Temperature change | K | T_final - T_initial |

### Representative Values

| Material | alpha_L (x 10^-6 K^-1) |
|----------|-------------------------|
| Aluminum | 23 |
| Copper | 17 |
| Iron (alpha) | 12 |
| Silicon | 2.6 |
| Alumina (Al2O3) | 8 |
| Tungsten | 4.5 |

---

## Equation 6 — d-Spacing (Cubic, for Reference)

### LaTeX

$$d_{hkl} = \frac{a}{\sqrt{h^2 + k^2 + l^2}}$$

### Spoken Form
"d sub h-k-l equals a divided by the square root of h-squared plus k-squared plus l-squared."

### Used In This Episode
- Calculating d_220 for the Al thermal expansion problem
- Indexing the unknown sulfur compound in HW7 Q1

---

## Quick Reference Card

| Equation | What It Gives You | Watch Out For |
|----------|-------------------|---------------|
| Scherrer | Crystallite size from FWHM | B_t must be in RADIANS |
| Strain broadening | Microstrain from FWHM | Different angular dependence than size |
| Williamson-Hall | Separate size AND strain | Need multiple peaks; subtract instrument broadening |
| Thermal shift | Peak movement from heating | Result in radians; convert to degrees |
| Thermal expansion | Lattice parameter change | alpha_L units are K^-1, NOT per degree C (but numerically same) |
