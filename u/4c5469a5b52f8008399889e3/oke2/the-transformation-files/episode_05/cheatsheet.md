---
channel: oke2
series: "The Transformation Files"
episode: 5
title: "Episode 5 Cheat Sheet — Eutectic and Off-Eutectic Solidification"
created: "2026-03-24"
type: cheatsheet
---

# Episode 5 Cheat Sheet

## THE SCHEIL EQUATION

```
C_S* = K × C_0 × (1 - f_S)^(K-1)
```

| Symbol | Meaning | Units | Value for Al-4%Cu |
|--------|---------|-------|-------------------|
| C_S* | Composition of solid forming NOW | wt% | calculated |
| K | Partition coefficient (C_S/C_L at interface) | dimensionless | 0.17 |
| C_0 | Initial bulk alloy composition | wt% | 4 wt% Cu |
| f_S | Fraction solid already formed | dimensionless (0→1) | variable |

### Scheil Calculation: Al-4%Cu (K=0.17, C_0=4%)

| f_S (fraction solid) | C_S* (wt% Cu in new solid) | C_L (wt% Cu in liquid) |
|----------------------|---------------------------|------------------------|
| 0.00 | **0.68** | 4.00 |
| 0.50 | ~1.21 | ~7.1 |
| 0.80 | ~2.62 | ~15.4 |
| 0.90 | ~4.3 | ~24.7 |
| 0.921 | ~5.6 | **33.0 = C_eutectic** |
| >0.921 | eutectic reaction | eutectic reaction |

**First solid:** C_S*(f_S=0) = K × C_0 = 0.17 × 4 = **0.68 wt% Cu**

**Eutectic triggers at:** f_S ≈ 0.921 (92.1% solid, 7.9% liquid remaining)

**Why:** D_S ≈ 10⁻¹³ m²/s vs D_L ≈ 3×10⁻⁹ m²/s → no back-diffusion → liquid enriches to 33% Cu

---

## SCHEIL ASSUMPTIONS (memorize all 3)

1. **Perfect mixing in liquid** — composition is uniform throughout liquid at all times
2. **No back-diffusion in solid** — solid retains composition at time of formation (D_S = 0)
3. **Local equilibrium at interface** — C_S / C_L = K at the solid-liquid interface

---

## EUTECTIC EXAMPLES TABLE

| System | Temp (°C) | Eutectic Comp | Microstructure | Industrial Use |
|--------|-----------|---------------|----------------|----------------|
| Al-Si | 577 | 12.6 wt% Si | Anomalous (Chinese script); fibrous with Sr/Na mod | A356, A380 castings |
| Al-Cu | 548.2 | 33 wt% Cu | α-Al + Al₂Cu (theta) lamellae | 2xxx series, cylinder heads |
| Pb-Sn | 183 | 61.9 wt% Sn | Fine regular lamellae | Solder (now Pb-free) |
| Fe-C | 1148 | 4.3 wt% C | Ledeburite (austenite+Fe₃C) or austenite+graphite | White iron, gray iron |

---

## HYPOEUTECTIC vs. HYPEREUTECTIC

| | Hypoeutectic | Eutectic | Hypereutectic |
|--|--------------|----------|---------------|
| **Location** | Left of eutectic | At eutectic | Right of eutectic |
| **First phase** | Primary α | α+β simultaneously | Primary β (or intermetallic) |
| **Examples** | Al-4%Cu, Al-7%Si | Al-12.6%Si | Al-18%Si, white iron |
| **Final micro** | Primary α + interdendritic eutectic | 100% eutectic | Primary β particles + eutectic matrix |

---

## THREE INGOT ZONES

| Zone | Location | Grain Type | Key Driver |
|------|----------|------------|------------|
| **Chill zone** | At mold wall | Fine equiaxed | High undercooling, many nuclei |
| **Columnar zone** | Interior, growing inward | Elongated, directional | Competitive growth, high G |
| **Equiaxed zone** | Center | Equiaxed dendrites | Low G/V; equiaxed nucleation |

**CET controlled by:** thermal gradient G, solidification velocity V, grain refiners (Al-Ti-B), stirring

---

## GIBBS PHASE RULE (at constant pressure)

```
F = C - P + 1
```

Eutectic: C=2 (binary), P=3 (L + α + β), → **F = 2 - 3 + 1 = 0** (invariant)

---

## HW7 Q4 ANSWER OUTLINE (4 parts)

| Part | Content |
|------|---------|
| A | Equilibrium predicts NO eutectic in Al-4%Cu (lever rule, perfect back-diffusion) |
| B | Reality: D_S << D_L by 4-5 orders of magnitude; no back-diffusion occurs in real casting |
| C | Scheil equation predicts: liquid enriches to 33% Cu at f_S ≈ 0.92 |
| D | Eutectic reaction (L → α-Al + Al₂Cu) triggers in interdendritic channels → eutectic microstructure |

---

## KEY NUMBERS FOR AL-Cu SYSTEM

| Quantity | Value |
|----------|-------|
| Eutectic temperature | 548.2 °C |
| Eutectic composition | 33 wt% Cu |
| Partition coefficient K (Cu in Al) | 0.17 |
| Liquidus of Al-4%Cu | ~648 °C |
| D_S (Cu in Al-solid) | ~10⁻¹³ m²/s |
| D_L (Cu in Al-liquid) | ~3×10⁻⁹ m²/s |
| f_S at eutectic trigger (Al-4%Cu, Scheil) | ~0.921 |
| Eutectic fraction in Al-4%Cu (Scheil) | ~5-10 vol% |
