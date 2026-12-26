---
channel: oke2
series: "The Transformation Files"
episode: 6
title: "Diffusion — The Engine Behind Every Phase Transformation"
format: show_notes
agent: Athena
created: "2026-03-24"
---

# Episode 6 Show Notes
## Diffusion — The Engine Behind Every Phase Transformation
**Series:** The Transformation Files — MEMS 1063 Exam 2 Study Guide
**Chapter:** 2 | **Runtime:** ~35 min | **Date:** 2026-03-24

---

## Episode Summary

Every phase transformation in materials science — nucleation, growth, solidification, homogenization — is rate-limited by atomic diffusion. This episode builds the complete diffusion toolkit required for Exam 2: Fick's First and Second Laws, the error function solution for transient diffusion, the Arrhenius temperature dependence of diffusivity, three physical diffusion mechanisms, and full worked solutions to textbook problems 2.1, 2.2, and 2.6.

---

## Core Equations

### Equation 1 — Fick's First Law (Steady-State)

$$J = -D \frac{dC}{dx}$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| J | Diffusion flux | mol/m²·s or kg/m²·s |
| D | Diffusivity (diffusion coefficient) | m²/s |
| dC/dx | Concentration gradient | mol/m⁴ |
| − sign | Flux flows DOWN the gradient (high → low C) | — |

**When to use:** Composition profile is constant in time (steady state).

---

### Equation 2 — Fick's Second Law (Transient)

$$\frac{\partial C}{\partial t} = D \frac{\partial^2 C}{\partial x^2}$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| ∂C/∂t | Time rate of change of concentration at fixed x | mol/m³·s |
| D | Diffusivity (assumed concentration-independent) | m²/s |
| ∂²C/∂x² | Second spatial derivative of C (curvature of profile) | mol/m⁵ |

**When to use:** Composition profile is evolving with time (transient / non-steady-state).

---

### Equation 3 — Semi-Infinite Solid Solution (constant surface concentration)

$$\frac{C(x,t) - C_0}{C_s - C_0} = 1 - \text{erf}\!\left(\frac{x}{2\sqrt{Dt}}\right)$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| C(x,t) | Concentration at depth x after time t | wt% or mol/m³ |
| C₀ | Initial bulk concentration | wt% |
| Cₛ | Surface concentration (held constant) | wt% |
| x | Depth from surface | m |
| t | Time | s |
| D | Diffusivity at temperature T | m²/s |
| 2√(Dt) | Diffusion length — characteristic penetration distance | m |
| erf | Error function (tabulated) | dimensionless |

**Key erf values:**

| z | erf(z) |
|---|--------|
| 0 | 0 |
| 0.25 | 0.276 |
| 0.50 | 0.520 |
| 0.75 | 0.711 |
| 1.00 | 0.843 |
| 1.25 | 0.923 |
| 1.50 | 0.966 |
| 2.00 | 0.995 |
| ∞ | 1.000 |

---

### Equation 4 — Arrhenius Equation for D

$$D = D_0 \exp\!\left(\frac{-Q}{RT}\right)$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| D₀ | Pre-exponential factor | m²/s |
| Q | Activation energy for diffusion | J/mol (or kJ/mol) |
| R | Universal gas constant = 8.314 | J/mol·K |
| T | Absolute temperature | K (never °C) |

**Linearized form (Arrhenius plot):**

$$\ln D = \ln D_0 - \frac{Q}{R} \cdot \frac{1}{T}$$

Plot ln(D) vs. 1/T → straight line with slope = −Q/R, intercept = ln(D₀)

---

### Equation 5 — Activation Energy from Two D Measurements

$$Q = \frac{-R \cdot \ln(D_1/D_2)}{1/T_1 - 1/T_2}$$

**Derivation:** Write Arrhenius for T₁ and T₂, subtract to eliminate ln(D₀), rearrange.

---

### Equation 6 — Homogenization Time (Problem 2.6 type)

$$t_{\text{hom}} \approx \frac{(\lambda/2)^2}{\pi^2 D_S}$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| λ | Secondary dendrite arm spacing | m |
| λ/2 | Half-spacing — diffusion distance required | m |
| D_S | Solid-state diffusivity at homogenization temperature | m²/s |
| π² ≈ 9.87 | From Fourier analysis of composition wave | — |

---

## Reference Diffusivity Data (D₀ and Q)

| System | Mechanism | D₀ (m²/s) | Q (kJ/mol) | Notes |
|--------|-----------|-----------|-----------|-------|
| C in γ-Fe (austenite) | Interstitial | 2.0 × 10⁻⁵ | 142 | Carburization basis |
| Fe self-diffusion in γ-Fe | Vacancy | 4.9 × 10⁻⁵ | 284 | Sintering, grain growth |
| Cu in Al | Vacancy | 6.5 × 10⁻⁵ | 136 | Age hardening basis |
| Al self-diffusion | Vacancy | 1.7 × 10⁻⁴ | 142 | Recovery, recrystallization |

---

## Diffusion Mechanism Comparison

| Mechanism | Diffusing Species | Activation Energy Q | Speed | Requires Vacancy? | Key Temp. Range |
|-----------|-----------------|--------------------|----|---|---|
| Vacancy (substitutional) | Metal atoms in metal host (Cu in Al, Fe in Fe) | High (100–300 kJ/mol) | Slow | Yes | High T (>0.5 Tm) |
| Interstitial | C, N, H in metal | Low (~23–142 kJ/mol) | Fast | No | Moderate T |
| Grain boundary | Any species along GB | Very low (< bulk Q) | Very fast | No | Low to moderate T |

---

## Worked Problem Solutions

### Problem 2.1 — Carburization at 950°C, 4 Hours, 1 mm Depth

**Given:** C₀ = 0.2 wt%, Cₛ = 1.0 wt%, T = 950°C = 1223 K, t = 4 h = 14,400 s, x = 1 mm = 0.001 m

**Step 1 — Calculate D(950°C):**
- Exponent = −142,000 / (8.314 × 1223) = −142,000 / 10,168 = −13.96
- D = 2.0 × 10⁻⁵ × e^(−13.96) = 2.0 × 10⁻⁵ × 8.6 × 10⁻⁷ = **1.72 × 10⁻¹¹ m²/s**

**Step 2 — Calculate Dt:**
- Dt = 1.72 × 10⁻¹¹ × 14,400 = **2.47 × 10⁻⁷ m²**

**Step 3 — Calculate diffusion length:**
- √(Dt) = √(2.47 × 10⁻⁷) = 4.97 × 10⁻⁴ m
- 2√(Dt) = **9.94 × 10⁻⁴ m ≈ 0.994 mm**

**Step 4 — Argument of erf:**
- z = x / 2√(Dt) = 0.001 / 0.000994 = **1.006**

**Step 5 — Look up erf(1.006):**
- erf(1.0) = 0.843; interpolate → erf(1.006) ≈ **0.847**

**Step 6 — Calculate C:**
- (C − 0.2) / (1.0 − 0.2) = 1 − 0.847 = 0.153
- C − 0.2 = 0.153 × 0.8 = 0.122
- **C = 0.322 wt% C** ✓

---

### Problem 2.2 — Activation Energy from Two D Values

**Given:** D₁ = 5.9 × 10⁻¹² m²/s at T₁ = 900°C = 1173 K; D₂ = 2.3 × 10⁻¹¹ m²/s at T₂ = 1000°C = 1273 K

**Step 1 — ln(D₁/D₂):**
- D₁/D₂ = 5.9 × 10⁻¹² / 2.3 × 10⁻¹¹ = 0.2565
- ln(0.2565) = **−1.360**

**Step 2 — 1/T₁ − 1/T₂:**
- 1/1173 = 8.525 × 10⁻⁴ K⁻¹
- 1/1273 = 7.855 × 10⁻⁴ K⁻¹
- Difference = **6.70 × 10⁻⁵ K⁻¹**

**Step 3 — Solve for Q:**
- Q = −R × (−1.360) / (6.70 × 10⁻⁵)
- Q = 8.314 × 1.360 / 6.70 × 10⁻⁵
- Q = 11.31 / 6.70 × 10⁻⁵
- **Q = 168,800 J/mol ≈ 169 kJ/mol** ✓

---

### Problem 2.6 — Homogenization of Al-4Cu, λ = 100 μm at 500°C

**Given:** λ = 100 μm = 10⁻⁴ m, T = 500°C = 773 K, D₀ = 6.5 × 10⁻⁵ m²/s, Q = 136 kJ/mol

**Step 1 — Calculate D_S at 500°C:**
- Exponent = −136,000 / (8.314 × 773) = −136,000 / 6,427 = −21.16
- e^(−21.16) ≈ 6.4 × 10⁻¹⁰
- D_S = 6.5 × 10⁻⁵ × 6.4 × 10⁻¹⁰ = **4.16 × 10⁻¹⁴ m²/s**

**Step 2 — Apply homogenization formula:**
- (λ/2)² = (5 × 10⁻⁵)² = 2.5 × 10⁻⁹ m²
- π² × D_S = 9.87 × 4.16 × 10⁻¹⁴ = 4.11 × 10⁻¹³ m²/s
- t_hom = 2.5 × 10⁻⁹ / 4.11 × 10⁻¹³ = **6,080 s ≈ 101 min**

**Answer: ~100 minutes (theoretical); industry uses 8–24 h for full homogenization + margin** ✓

---

## Connections to Previous Episodes

| Episode | Topic | Diffusion Connection |
|---------|-------|---------------------|
| Ep 3 — Scheil | D_S = 0 assumption | D_L / D_S ≈ 10⁸ at melting point — assumption quantitatively justified |
| Ep 4 — Constitutional Supercooling | δ = D_L / v | Liquid diffusivity D_L determines boundary layer thickness |
| Ep 5 — Eutectic Solidification | Lamellar spacing | Eutectic spacing set by diffusion length during cooperative growth |
| Ep 7 (next) — Precipitation | Nucleation and growth | Precipitate growth rate ∝ D; TTT diagrams shaped by Arrhenius D(T) |

---

## Key Terms Quick Reference

| Term | Definition |
|------|-----------|
| Diffusion flux J | Moles of atoms crossing 1 m² per second |
| Diffusivity D | Mobility of diffusing species; m²/s; Arrhenius T-dependent |
| Concentration gradient dC/dx | Spatial rate of composition change; driving force for diffusion |
| Fick's First Law | J = −D × dC/dx; steady-state only |
| Fick's Second Law | ∂C/∂t = D × ∂²C/∂x²; transient diffusion |
| Error function erf(z) | Tabulated function describing diffusion front shape |
| Diffusion length | 2√(Dt); characteristic depth of diffusion in time t |
| Arrhenius equation | D = D₀ exp(−Q/RT) |
| Activation energy Q | Energy barrier for atomic jump; J/mol |
| Pre-exponential D₀ | Jump frequency × geometry; m²/s |
| Vacancy diffusion | Substitutional atom swaps with vacancy; slower, higher Q |
| Interstitial diffusion | Small atom hops between interstitial sites; faster, lower Q |
| Grain boundary diffusion | Enhanced diffusion along GB; D_gb >> D_bulk |

---

## Exam Strategy Notes

1. **Always convert to Kelvin** before computing D(T). T[K] = T[°C] + 273.
2. **Always convert x to meters** and t to seconds before plugging into the erf solution.
3. **Check sign of Q**: activation energy must be positive. If you get negative Q, recheck sign convention in 1/T₁ − 1/T₂.
4. **Memorize erf values**: erf(0) = 0, erf(0.5) ≈ 0.52, erf(1.0) ≈ 0.843, erf(∞) = 1.
5. **Diffusion length sanity check**: compute 2√(Dt) and compare to x. If x >> 2√(Dt), the concentration at x is essentially unchanged (C ≈ C₀). If x << 2√(Dt), the concentration is close to Cₛ.
6. **Homogenization scaling**: t ∝ λ². Finer dendrites = faster homogenization — remember this for conceptual questions.

---

*Show Notes generated by Athena — Episode 6 | The Transformation Files | OKE2*
