---
episode: 2
title: "Solidification Fundamentals — Equations Reference"
series: "The Transformation Files: MEMS 1063 Exam 2 Study Guide"
created: "2026-03-24"
---

# Equations Reference — Episode 2: Solidification Fundamentals

---

## Equation 1: Entropy of Solidification

### LaTeX

$$\Delta S_f = \frac{L_f}{T_m}$$

### Plain Text

```
ΔS_f = L_f / T_m
```

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| ΔS_f | Entropy of fusion | J/mol·K | Entropy change per mole when liquid becomes solid at T_m; always positive (solid is more ordered than liquid) |
| L_f | Molar latent heat of fusion | J/mol | Enthalpy released per mole of material when liquid solidifies at constant T and P; always positive for solidification |
| T_m | Melting temperature | K | Equilibrium temperature at which solid and liquid coexist; MUST be in Kelvin |

### Derivation Source

At equilibrium: ΔG = 0 = ΔH - T_m · ΔS_f → ΔS_f = ΔH/T_m = L_f/T_m

### Notes

- L_f in this equation is in **J/mol** (molar basis). Do not confuse with the gravimetric L_f [J/kg] used in the heat balance equation.
- T_m must be in Kelvin. Convert Celsius: T_K = T_C + 273.15
- ΔS_f is always positive (solidification reduces entropy; the magnitude is ΔS_f)

---

## Equation 2: Jackson Alpha Factor

### LaTeX

$$\alpha = \frac{\Delta S_f}{R}$$

### Plain Text

```
α = ΔS_f / R
```

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| α | Jackson alpha factor | dimensionless | Ratio of entropy of fusion to gas constant; quantifies interface ordering tendency |
| ΔS_f | Entropy of fusion | J/mol·K | From Equation 1 |
| R | Universal gas constant | J/mol·K | R = 8.314 J/mol·K; reference entropy scale for one degree of translational freedom per mole |

### Decision Rule

| α value | Interface type | Growth morphology |
|---------|----------------|-------------------|
| α < ~2 | Rough (disordered) | Dendritic, equiaxed |
| α ≈ 2 (1.8–2.2) | Borderline | Transitional; label as "borderline" on exam |
| α > ~2 | Faceted (ordered) | Crystal faces, hopper forms |

### Notes

- Richard's Rule: for simple metals (FCC/BCC/HCP), ΔS_f ≈ R, so α ≈ 1
- Jackson's original derivation (1958) used a lattice model of the interface; α emerges as a stability parameter
- The threshold of ~2 is approximate and may shift slightly with the coordination fraction ξ for different crystal planes; the value 2 is the standard exam threshold

---

## Equation 3: Heat Balance at the Solidification Front

### LaTeX

$$K_S \cdot \frac{dT}{dx} = \rho \cdot L_f \cdot v$$

Rearranged for temperature gradient:

$$\frac{dT}{dx} = \frac{\rho \cdot L_f \cdot v}{K_S}$$

### Plain Text

```
K_S · (dT/dx) = ρ · L_f · v

Solved for temperature gradient:
dT/dx = (ρ · L_f · v) / K_S
```

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| K_S | Thermal conductivity of solid | W/m·K | Rate of heat conduction per unit area per unit temperature gradient; higher K_S = better conductor |
| dT/dx | Temperature gradient in solid | K/m | Spatial slope of temperature profile in solid at the interface, pointing away from interface; drives heat flux by Fourier's law |
| ρ | Density of solid | kg/m³ | Mass per unit volume; converts volumetric latent heat release to mass-specific terms |
| L_f | Latent heat of fusion | J/kg | Energy released per kilogram on solidification; **gravimetric basis** (J/kg), NOT molar (J/mol) |
| v | Solidification front velocity | m/s | Speed at which the solid-liquid interface advances into the liquid |

### Dimensional Analysis (Unit Check)

```
Left side:  [W/m·K] · [K/m]            = W/m²
Right side: [kg/m³] · [J/kg] · [m/s]   = J/m²·s = W/m²  ✓
```

### Physical Interpretation

The left side (K_S · dT/dx) is the heat flux conducted away through the solid [W/m²], via Fourier's law: q = -K · dT/dx (sign convention: heat flows from hot to cold, so the negative sign gives positive flux in the direction away from the hot interface).

The right side (ρ · L_f · v) is the rate of latent heat generated per unit interface area [W/m²]: each unit volume (ρ kg/m³) of material solidifying releases L_f J/kg, and the interface sweeps through volume at rate v m/s per unit cross-section.

At steady state, these are equal: latent heat generation = heat conduction rate.

### Conditions for This Form

- Liquid is maintained at exactly T_m (no undercooling in liquid) — all heat must be removed through the solid
- Steady-state (interface velocity v is constant)
- One-dimensional heat flow (planar front, heat flows perpendicular to interface)
- No heat flow into the liquid (if liquid is undercooled, a modified two-sided heat balance applies — not required for this course at this stage)

### Typical Material Values for Aluminum

| Property | Symbol | Value | Units |
|----------|--------|-------|-------|
| Thermal conductivity (solid) | K_S | 225 | W/m·K |
| Density | ρ | 2,700 | kg/m³ |
| Latent heat (gravimetric) | L_f | 398,000 | J/kg |
| Latent heat (molar) | L_f | 10,670 | J/mol |
| Melting temperature | T_m | 933 | K (660°C) |

---

## Summary: All Episode 2 Equations

| # | Equation | Use Case | Key Units |
|---|----------|----------|-----------|
| 1 | ΔS_f = L_f / T_m | Calculate entropy of fusion | L_f in J/mol; T_m in K; ΔS_f in J/mol·K |
| 2 | α = ΔS_f / R | Predict interface roughness | Dimensionless; R = 8.314 J/mol·K |
| 3 | dT/dx = (ρ · L_f · v) / K_S | Calculate required temperature gradient | L_f in J/kg; result in K/m |

---

## Constants

| Constant | Symbol | Value | Units |
|----------|--------|-------|-------|
| Universal gas constant | R | 8.314 | J/mol·K |
| Jackson alpha threshold (rough/faceted boundary) | α_c | ~2 | dimensionless |

---

## Common Conversion Notes

- **Celsius to Kelvin:** T_K = T_C + 273.15 (use 273 for exam approximation)
- **K/m to K/mm:** divide by 1,000
- **J/mol to J/kg:** divide by molar mass in kg/mol (e.g., Al: 0.02698 kg/mol → 10,670 / 0.02698 ≈ 395,400 J/kg; slight discrepancy from rounding in tabulated values)
