---
channel: oke2
series: "The Transformation Files"
episode: 6
title: "Equations Reference — Diffusion"
format: equations
created: "2026-03-24"
---

# Episode 6 Equations Reference
## Diffusion — Chapter 2 | MEMS 1063 Exam 2

---

## Equation 1 — Fick's First Law

### LaTeX

$$J = -D \frac{dC}{dx}$$

### Spoken Form
"J equals negative D times the concentration gradient dC-over-dx."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| J | Diffusion flux | mol/m²·s or kg/m²·s | Amount of material crossing 1 m² of cross-section per second |
| D | Diffusivity / diffusion coefficient | m²/s | Atomic mobility in this host at this temperature |
| dC/dx | Concentration gradient | mol/m⁴ or kg/m⁴ | Spatial rate of change of composition |
| − sign | Direction convention | — | Flux flows DOWN the gradient (high → low concentration) |

### Applicability
**Steady-state diffusion only** — composition profile is not changing with time.

### Derivation Note
Analogous to Fourier's Law of heat conduction (q = −k × dT/dx) and Darcy's Law for fluid flow. The minus sign is universal across all gradient-driven transport phenomena.

---

## Equation 2 — Fick's Second Law

### LaTeX

$$\frac{\partial C}{\partial t} = D \frac{\partial^2 C}{\partial x^2}$$

### Spoken Form
"The time rate of change of concentration equals D times the second derivative of C with respect to x squared."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| ∂C/∂t | Time derivative of concentration | mol/m³·s | Rate at which composition changes at a fixed point |
| D | Diffusivity | m²/s | Assumed constant (concentration-independent) |
| ∂²C/∂x² | Second spatial derivative of C | mol/m⁵ | Curvature of the concentration profile at a point |

### Applicability
**Non-steady-state (transient) diffusion** — composition profile is evolving with time.

### Physical Interpretation
- Positive curvature (concave up, valley): ∂C/∂t > 0, concentration increases — valleys fill in
- Negative curvature (concave down, peak): ∂C/∂t < 0, concentration decreases — peaks are eroded
- D assumed independent of composition — valid for dilute solutions

### Derivation from First Law
Apply continuity (conservation of mass) to a volume element: ∂C/∂t = −∂J/∂x. Substitute Fick's First Law J = −D × ∂C/∂x: ∂C/∂t = ∂/∂x [D × ∂C/∂x] = D × ∂²C/∂x² (if D is constant).

---

## Equation 3 — Semi-Infinite Solid Solution (Error Function)

### LaTeX

$$\frac{C(x,t) - C_0}{C_s - C_0} = 1 - \text{erf}\!\left(\frac{x}{2\sqrt{Dt}}\right)$$

### Spoken Form
"C at position x and time t, minus C-naught, all divided by C-sub-s minus C-naught, equals one minus the error function of x divided by two times the square root of D-t."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| C(x,t) | Concentration at depth x after time t | wt% or mol/m³ | The unknown we solve for |
| C₀ | Initial bulk concentration | wt% | Composition before diffusion treatment begins |
| Cₛ | Surface concentration | wt% | Boundary condition — held constant at x = 0 |
| x | Depth from surface | **m** (must convert from mm) | Spatial coordinate measured inward from surface |
| t | Time | **s** (must convert from hours) | Duration of diffusion treatment |
| D | Diffusivity at temperature T | m²/s | Calculated from Arrhenius equation |
| 2√(Dt) | Diffusion length | m | Characteristic penetration depth |
| erf | Error function | dimensionless | Tabulated mathematical function |

### Boundary Conditions Satisfied
- At x = 0: erf(0) = 0, so C(0,t) = C₀ + (Cₛ−C₀)×1 = Cₛ ✓
- At x → ∞: erf(∞) = 1, so C(∞,t) = C₀ + (Cₛ−C₀)×0 = C₀ ✓
- At t = 0: erf(x/0) = erf(∞) = 1, so C(x,0) = C₀ ✓

### Error Function Definition

$$\text{erf}(z) = \frac{2}{\sqrt{\pi}} \int_0^z e^{-u^2}\, du$$

### Key erf Values (Memorize)

| z | erf(z) | Notes |
|---|--------|-------|
| 0 | 0.000 | Surface — full surface composition |
| 0.25 | 0.276 | |
| 0.50 | 0.520 | About half of composition change |
| 0.75 | 0.711 | |
| 1.00 | 0.843 | |
| 1.25 | 0.923 | |
| 1.50 | 0.966 | |
| 2.00 | 0.995 | Essentially fully unchanged below this depth |
| ∞ | 1.000 | Bulk — original composition |

---

## Equation 4 — Arrhenius Equation for Diffusivity

### LaTeX

$$D = D_0 \exp\!\left(\frac{-Q}{RT}\right)$$

### Spoken Form
"D equals D-naught times e to the negative Q over R T."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| D | Diffusivity | m²/s | What we calculate at temperature T |
| D₀ | Pre-exponential factor | m²/s | Jump attempt frequency × geometry; ~temperature-independent |
| Q | Activation energy | J/mol | Energy barrier for one atomic jump |
| R | Universal gas constant = 8.314 | J/mol·K | Always 8.314 — memorize |
| T | Absolute temperature | **K** (must convert: T[K] = T[°C] + 273) | Never use Celsius |
| exp | Natural exponential (e^x) | dimensionless | Always between 0 and 1 for negative argument |

### Linearized Form (Arrhenius Plot)

$$\ln D = \ln D_0 - \frac{Q}{R} \cdot \frac{1}{T}$$

Plot **ln(D)** on y-axis vs. **1/T** on x-axis:
- Slope = −Q/R → Q = −R × slope
- Intercept = ln(D₀) → D₀ = e^(intercept)

---

## Equation 5 — Activation Energy from Two D Measurements

### LaTeX

$$Q = \frac{-R \cdot \ln(D_1/D_2)}{1/T_1 - 1/T_2}$$

### Spoken Form
"Q equals negative R times the natural log of D-one over D-two, divided by one-over-T-one minus one-over-T-two."

### Variable Definitions

| Symbol | Definition | Units |
|--------|-----------|-------|
| Q | Activation energy (to find) | J/mol |
| R | 8.314 | J/mol·K |
| D₁ | Diffusivity measured at temperature T₁ | m²/s |
| D₂ | Diffusivity measured at temperature T₂ | m²/s |
| T₁, T₂ | Temperatures in **Kelvin** | K |

### Derivation
Write Arrhenius for each temperature, take natural log, subtract to eliminate ln(D₀):
- ln(D₁) − ln(D₂) = −Q/R × (1/T₁ − 1/T₂)
- Rearrange: Q = −R × [ln(D₁) − ln(D₂)] / (1/T₁ − 1/T₂) = −R × ln(D₁/D₂) / (1/T₁ − 1/T₂)

### Sign Check
- If T₁ < T₂ → D₁ < D₂ → D₁/D₂ < 1 → ln(D₁/D₂) < 0 → numerator is positive (two negatives) → Q > 0 ✓
- Q must always be **positive** — if negative, recheck sign of (1/T₁ − 1/T₂)

---

## Equation 6 — Homogenization Time

### LaTeX

$$t_{\text{hom}} \approx \frac{(\lambda/2)^2}{\pi^2 D_S}$$

### Spoken Form
"The homogenization time equals lambda-over-two squared, divided by pi-squared times D-sub-S."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| t_hom | Homogenization time | s | Time to substantially smooth composition fluctuation |
| λ | Secondary dendrite arm spacing | m | Full wavelength of composition wave from Scheil segregation |
| λ/2 | Half-spacing | m | Diffusion distance required (core to boundary) |
| π² ≈ 9.87 | Geometric factor | — | From Fourier series solution for sinusoidal profile |
| D_S | Solid-state diffusivity at T_hom | m²/s | Calculated from Arrhenius equation |

### Scaling Rules
- t_hom ∝ λ² — halving dendrite arm spacing cuts required time by **4×**
- t_hom ∝ 1/D_S — increasing T by 50°C can reduce time by **2–5×** via Arrhenius

### Practical Note
This equation gives the time to reduce composition amplitude to ~1/e (37%) of initial. For full homogenization (>95%), multiply t_hom by ~4 to 10. Industrial Al-Cu homogenization: 8–24 h at 460–520°C.

---

## Equation Summary Table

| Equation | Name | Use Case |
|----------|------|---------|
| J = −D × dC/dx | Fick's First Law | Steady-state flux calculation |
| ∂C/∂t = D × ∂²C/∂x² | Fick's Second Law | Transient diffusion setup |
| (C−C₀)/(Cₛ−C₀) = 1−erf(x/2√Dt) | Error function solution | Find C(x,t) with constant surface BC |
| D = D₀ exp(−Q/RT) | Arrhenius | Calculate D at any T |
| Q = −R × ln(D₁/D₂) / (1/T₁−1/T₂) | Q extraction | Find Q from two measurements |
| t_hom = (λ/2)² / (π²D_S) | Homogenization time | Time to eliminate coring |

---

*Equations Reference — Episode 6 | The Transformation Files | OKE2 | 2026-03-24*
