---
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
episode: 6
title: "Powder XRD Applications Cheat Sheet"
format: cheatsheet
created: "2026-03-26"
---

# Episode 6 Cheat Sheet — Powder XRD Applications
**MEMS 1053 XRD Exam | Chapter 10**

---

## PHASE IDENTIFICATION (ICDD DATABASE)

| Item | Detail |
|------|--------|
| **ICDD** | International Centre for Diffraction Data |
| **PDF cards** | Powder Diffraction File — 384,000+ reference patterns |
| **Card contents** | Material, formula, crystal system, a/b/c, 2theta positions, I/I0 |
| **Procedure** | Measure pattern --> search ICDD --> confirm full-pattern match |

---

## SCHERRER EQUATION (Crystallite Size from Peak Width)

$$t = \frac{0.9 \, \lambda}{B_t \, \cos\theta}$$

| Variable | What It Is | Units | Watch Out |
|----------|-----------|-------|-----------|
| t | Crystallite size | nm or A | NOT grain size |
| B_t | FWHM of peak | **RADIANS** | Convert from degrees: B_rad = B_deg x pi/180 |
| lambda | X-ray wavelength | nm or A | 1.5418 A for Cu K-alpha |
| theta | Bragg angle | deg | = (2theta)/2 |

**Valid range:** ~5-200 nm
**Above 200 nm:** instrument broadening dominates; Scherrer cannot help

### Quick Conversion
B_rad = B_deg x 0.01745

---

## STRAIN BROADENING

$$B_\varepsilon = 4 \, \varepsilon \, \tan\theta$$

| Variable | What It Is | Units |
|----------|-----------|-------|
| B_epsilon | Strain broadening | radians |
| epsilon | Microstrain = delta_d / d | dimensionless |

**Key:** Strain broadening ~ tan(theta) [grows steeply at high angle]
**Compare:** Size broadening ~ 1/cos(theta) [grows slowly]

---

## WILLIAMSON-HALL PLOT (Separate Size and Strain)

$$B\cos\theta = \frac{0.9\lambda}{t} + 4\varepsilon\sin\theta$$

**How to use:**
1. Measure FWHM (in radians) for multiple peaks
2. Subtract instrumental broadening (quadrature: B_sample^2 = B_total^2 - B_inst^2)
3. Plot B cos(theta) [y-axis] vs sin(theta) [x-axis]
4. **Intercept** = 0.9 lambda / t --> solve for t
5. **Slope** = 4 epsilon --> solve for epsilon

| Observation | Interpretation |
|-------------|---------------|
| Flat line (slope ~ 0) | No strain; all broadening from size |
| Strong positive slope | Strain-dominated broadening |
| Mixed | Both size and strain present |

---

## THERMAL PEAK SHIFT

$$\Delta(2\theta) = -2 \, \alpha_L \, \Delta T \, \tan\theta$$

| Variable | What It Is | Units |
|----------|-----------|-------|
| delta(2theta) | Peak shift | **radians** (convert: x 180/pi for degrees) |
| alpha_L | Linear thermal expansion coefficient | K^-1 |
| delta_T | T_final - T_initial | K |
| tan(theta) | Tangent of Bragg angle | — |
| Negative sign | Heating = peaks shift LEFT (lower 2theta) | — |

### alpha_L Values (Memorize for Exam)

| Material | alpha_L (x 10^-6 K^-1) |
|----------|-------------------------|
| **Al** | **23** |
| Cu | 17 |
| Fe (alpha) | 12 |
| Si | 2.6 |
| Al2O3 | 8 |

---

## WORKED EXAMPLE: Al (220) PEAK SHIFT (HW6 Q3)

**Setup:** Al, alpha_L = 23e-6 K^-1, a = 0.405 nm, Cu K-alpha, 293 K --> 800 K

| Step | Formula | Numbers | Result |
|------|---------|---------|--------|
| 1. d_220 | a / sqrt(8) | 0.405 / 2.828 | 0.14320 nm |
| 2. sin(theta) | lambda / 2d | 0.15412 / 0.28640 | 0.5382 |
| 3. theta | arcsin(0.5382) | — | 32.58 deg |
| 4. 2theta_RT | 2 x theta | — | 65.16 deg |
| 5. delta_T | 800 - 293 | — | 507 K |
| 6. tan(theta) | tan(32.58) | — | 0.6401 |
| 7. delta(2theta) | -2 x 23e-6 x 507 x 0.6401 | — | **-0.0149 rad** |
| 8. Convert | x 180/pi | — | **-0.85 deg** |
| 9. New 2theta | 65.16 - 0.85 | — | **64.31 deg** |

---

## EXAM TRAPS (Episode 6)

| # | Trap | Fix |
|---|------|-----|
| 1 | **B_t in degrees instead of radians** | B_rad = B_deg x pi/180. Error factor: ~57x |
| 2 | **Crystallite size = grain size** | NO. Crystallite <= grain. Scherrer gives crystallite (coherent domain) |
| 3 | **Positive peak shift for heating** | Sign is NEGATIVE. Heating = expand = lower 2theta = LEFT |
| 4 | **Thermal shift in radians not converted** | Multiply by 180/pi if answer needed in degrees |
| 5 | **Using only Scherrer when strain present** | Use Williamson-Hall to separate size and strain |
| 6 | **Pyrite indexing: assuming simple FCC/BCC** | Pyrite is cP with complex motif; motif causes extra absences |

---

## DECISION TREE: What Does My XRD Data Tell Me?

```
Peak POSITIONS known?
  |
  +--> Phase ID: compare to ICDD database
  +--> Index pattern: find Bravais lattice + lattice parameter
  +--> Temperature shift: use thermal expansion equation

Peak WIDTHS known?
  |
  +--> Single peak: Scherrer equation (crystallite size only)
  +--> Multiple peaks: Williamson-Hall (separate size + strain)
  +--> Compare to instrument standard to subtract instrument broadening
```
