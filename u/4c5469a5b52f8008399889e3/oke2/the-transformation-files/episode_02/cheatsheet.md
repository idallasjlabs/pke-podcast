---
episode: 2
title: "Solidification Fundamentals — Cheat Sheet"
series: "The Transformation Files: MEMS 1063 Exam 2 Study Guide"
created: "2026-03-24"
---

# Episode 2 Cheat Sheet — Solidification Fundamentals

## Core Equations

### 1. Entropy of Solidification
```
ΔS_f = L_f / T_m        [J/mol·K]

L_f = molar latent heat [J/mol]
T_m = melting temperature [K]   ← MUST be Kelvin
```

### 2. Jackson Alpha Factor
```
α = ΔS_f / R            [dimensionless]

R = 8.314 J/mol·K (gas constant)

α < ~2  →  ROUGH interface  →  Dendritic growth
α > ~2  →  FACETED interface →  Crystal faces
```

### 3. Heat Balance at Solidification Front
```
K_S · (dT/dx) = ρ · L_f · v

Rearranged:
dT/dx = (ρ · L_f · v) / K_S       [K/m]

K_S  = thermal conductivity of solid [W/m·K]
dT/dx = temperature gradient in solid [K/m]
ρ    = density [kg/m³]
L_f  = latent heat [J/kg]  ← J per kg (not per mol!)
v    = solidification velocity [m/s]
```

---

## Richard's Rule

For simple metals (FCC, BCC, HCP):

```
ΔS_f ≈ R = 8.314 J/mol·K   →   α ≈ 1   →   ROUGH
```

Covalently bonded materials (Si, Ge) violate Richard's Rule: ΔS_f >> R

---

## HW7 Q3 — Full Answers

| Material | L_f (J/mol) | T_m (K) | ΔS_f (J/mol·K) | α    | Interface     | Morphology          |
|----------|-------------|---------|-----------------|------|---------------|---------------------|
| **Al**   | 10,670      | 933     | **11.4**        | **1.37** | Rough     | Dendritic           |
| **Si**   | 46,440      | 1,687   | **27.5**        | **3.31** | Faceted   | Flat crystal faces  |
| **Bi**   | 11,300      | 544     | **20.8**        | **2.50** | Borderline | Hopper crystals    |
| **Ga**   | 5,590       | 303     | **18.4**        | **2.21** | Borderline | Unusual facets     |

**Calculations shown:**
- Al: 10670 ÷ 933 = 11.4 → 11.4 ÷ 8.314 = 1.37
- Si: 46440 ÷ 1687 = 27.5 → 27.5 ÷ 8.314 = 3.31
- Bi: 11300 ÷ 544 = 20.8 → 20.8 ÷ 8.314 = 2.50
- Ga: 5590 ÷ 303 = 18.4 → 18.4 ÷ 8.314 = 2.21

---

## HW7 Q5 — Full Answer

**Problem:** Temperature gradient in solid Al for v = 0.001 m/s, liquid at melting point.

**Given:**
```
K_S = 225 W/m·K
ρ   = 2,700 kg/m³
L_f = 398,000 J/kg
v   = 0.001 m/s
```

**Solution:**
```
dT/dx = (2700 × 398,000 × 0.001) / 225
      = 1,074,600 / 225
      = 4,776 K/m
      ≈ 4.78 K/mm
```

**Meaning:** Temperature rises ~4.78°C per mm into the solid away from the interface.

---

## Exam Traps

| Trap | Wrong | Correct |
|------|-------|---------|
| L_f units for entropy | J/kg | **J/mol** |
| L_f units for heat balance | J/mol | **J/kg** |
| Temperature for T_m | Celsius | **Kelvin** (add 273.15) |
| Alpha right at 2.0 | Call it rough or faceted definitively | Say **"borderline"** |
| Heat flow direction | Into liquid | **Through solid** (liquid is at T_m, no gradient in liquid) |

---

## Interface Morphology Summary

```
Low α (metals):                    High α (covalent):
α ≈ 1 (Al, Cu, Fe, Ni)            α > 2 (Si, Ge, Bi)
     ↓                                    ↓
Rough interface                    Faceted interface
Atoms attach anywhere              Atoms need steps/kinks
Isotropic growth                   Anisotropic growth
Dendrites / equiaxed grains        Crystal faces / hopper forms
Most castings, welds               Semiconductor wafers, Bi crystals
```

---

## Temperature Gradient Benchmarks (Context)

| Process | G (K/mm) | Microstructure Result |
|---------|----------|----------------------|
| Sand casting | 0.1–1 | Coarse dendrites, low performance |
| Permanent mold casting | 1–5 | Finer dendrites |
| Directional solidification (turbine blades) | 5–10 | Columnar / single crystal |
| Laser powder bed fusion (AM) | 10^4–10^6 | Ultra-fine, non-equilibrium |
| HW7 Q5 answer | **4.78** | Between sand cast and directional solidification |

---

## Constants to Memorize

```
R  = 8.314 J/mol·K         (gas constant)
ρ_Al = 2,700 kg/m³          (density of aluminum)
T_m(Al) = 933 K = 660°C    (melting point)
```
