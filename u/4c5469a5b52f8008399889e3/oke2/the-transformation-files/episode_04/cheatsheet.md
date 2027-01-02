---
topic: "Constitutional Supercooling and the Instability of Flat Fronts"
episode: 4
channel: oke2
series: "The Transformation Files"
type: cheatsheet
created: "2026-03-24"
---

# Cheatsheet: Episode 4 — Constitutional Supercooling

---

## Key Terms — One-Line Definitions

| Term | Definition |
|------|-----------|
| **Constitutional supercooling (CS)** | Condition where liquid ahead of the solidification front is below its LOCAL liquidus temperature due to solute enrichment depressing that liquidus — NOT thermal supercooling |
| **Thermal supercooling** | Temperature drop below the BULK liquidus of the nominal alloy composition; requires no composition gradient; occurs in pure metals and in bulk undercooling |
| **Partition coefficient K** | K = C_S/C_L at interface equilibrium; for K < 1, solute is rejected into the liquid on solidification; K controls degree of enrichment |
| **Diffusion boundary layer (delta)** | Solute-enriched zone of thickness D_L/v ahead of the solidification front; region where C_L(x) > C_0 |
| **Planar solidification front** | Flat stable interface; requires G/v above the CS threshold; any protrusion melts back because it enters non-supercooled liquid |
| **Cellular solidification** | Mild CS; regular scallop-shaped cells without side branches; solute trapped in intercell grooves |
| **Columnar dendritic solidification** | Moderate to severe CS; primary arms + secondary branches; preferential crystallographic growth direction |
| **Equiaxed dendritic solidification** | Severe CS or grain refiner addition; randomly oriented dendrites nucleate ahead of front; equiaxed grain structure |
| **Interface composition** | C_L(0) = C_0/K; steady-state solute concentration at the solid-liquid interface; always enriched above C_0 for K < 1 |
| **Moving reference frame** | Coordinate system moving with the front at velocity v; converts time-dependent diffusion to a steady-state ODE with a convective v×dC/dx term |

---

## Equations Reference

### 1. Constitutional Supercooling Criterion

```
CS occurs when:
G/v < -m_L × C_0 × (1 - K) / (D_L × K)

To AVOID CS (maintain planar front):
G/v > -m_L × C_0 × (1 - K) / (D_L × K)
```

| Symbol | Meaning | Units |
|--------|---------|-------|
| G | Temperature gradient in liquid at the front | K/m |
| v | Front velocity | m/s |
| m_L | Slope of liquidus line (NEGATIVE for solute-depressing systems) | K/wt% |
| C_0 | Bulk alloy composition | wt% |
| K | Partition coefficient = C_S/C_L at interface | dimensionless |
| D_L | Diffusivity of solute in liquid | m²/s |

**Key facts:**
- m_L is NEGATIVE — watch the sign
- The RHS is a positive number (negative × negative = positive)
- Higher G, lower v, higher K, higher D_L all push toward stability
- CS is more severe for higher C_0, more negative m_L, lower K

---

### 2. Steady-State Solute Profile (HW7 Q7 result)

```
C_L(x) = (C_0/K) × [K + (1 - K) × exp(-vx/D_L)]
```

Equivalent forms:

```
C_L(x) = C_0 + (C_0/K)(1 - K) × exp(-vx/D_L)
C_L(x) = (C_0/K) × [1 - (1-K)(1 - exp(-vx/D_L))]
```

| Symbol | Meaning | Units |
|--------|---------|-------|
| x | Distance from interface into liquid (x = 0 at interface, x > 0 into liquid) | m |
| C_L(x) | Solute concentration in liquid at position x | wt% |
| C_0/K | Interface concentration (maximum enrichment) | wt% |
| D_L/v | Boundary layer thickness delta (decay length) | m |

**Profile checkpoints:**
- At x = 0: C_L(0) = C_0/K (enriched — always > C_0 for K < 1)
- At x = D_L/v: C_L = C_0 + (C_0/K − C_0) × e⁻¹ ≈ 37% of maximum enrichment above C_0
- At x → ∞: C_L → C_0 (bulk composition)

---

### 3. Diffusion Boundary Layer Thickness

```
delta = D_L / v
```

| Symbol | Meaning | Units |
|--------|---------|-------|
| delta | Boundary layer thickness; decay length of solute profile | m |
| D_L | Solute diffusivity in liquid | m²/s |
| v | Front velocity | m/s |

**Key fact:** Fast growth (large v) → thin layer (small delta). Slow growth (small v) → thick layer (large delta) → wider CS zone in the liquid.

---

### 4. Diffusion Equation in the Moving Frame (derivation starting point)

```
D_L × d²C/dx² + v × dC/dx = 0
```

This is the steady-state (∂C/∂t = 0) diffusion equation in the reference frame moving with the front at velocity v. The v × dC/dx term is the convective term from the frame transformation.

---

## Boundary Layer Thickness — Quick Reference Table

| System | D_L (m²/s) | v (m/s) | delta = D_L/v |
|--------|-----------|---------|---------------|
| Cu in liquid Al — fast casting | 3×10⁻⁹ | 10⁻³ | 3 μm |
| Cu in liquid Al — slow casting | 3×10⁻⁹ | 10⁻⁵ | 300 μm |
| Dopant in liquid Si (Czochralski) | 10⁻⁸ | 10⁻⁴ | 100 μm |
| C in liquid Fe (continuous casting) | 2×10⁻⁸ | 0.02 | 1 μm |

---

## Morphological Transition Summary

```
INCREASING CONSTITUTIONAL SUPERCOOLING SEVERITY
(decreasing G/v relative to CS threshold)

Planar
  → Cellular      (mild CS; scalloped cells, no branches)
    → Columnar dendritic  (moderate CS; primary arms + secondary branches)
      → Equiaxed dendritic  (severe CS + grain refiner; random orientation)
```

| Regime | Stability condition | Key microstructural feature |
|--------|--------------------|-----------------------------|
| Planar | G/v above CS threshold | Flat S/L interface; protrusions melt back |
| Cellular | G/v slightly below threshold | Rounded cells; solute in intercell grooves |
| Columnar dendritic | G/v well below threshold | Primary + secondary arms; interdendritic solute trapping |
| Equiaxed dendritic | Far below threshold + nuclei | Random grain orientation; uniform properties |

---

## HW7 Q6 — Answer Framework

**Question type:** Given G, v, m_L, C_0, K, D_L — determine if CS occurs; or find critical v_crit or G_crit.

**Steps:**
1. Write: G/v < −m_L × C_0 × (1−K) / (D_L × K)
2. Compute RHS with given values (confirm sign: should be positive)
3. Compute G/v
4. Compare: if G/v < RHS → CS occurs → dendritic/cellular morphology
5. For critical conditions: set G/v = RHS and solve for the unknown

**Watch out:** m_L is negative in the formula. If given magnitude, apply the negative sign.

---

## HW7 Q7 — Derivation Checklist

```
[ ] State all 6 assumptions (steady state, planar, no convection, D_S=0, const D_L, local equilibrium)
[ ] Write ODE: D_L C'' + v C' = 0
[ ] Write general solution: C_L(x) = A₁ + A₂ exp(-vx/D_L)
[ ] BC1 (x→∞): A₁ = C_0
[ ] BC2 (mass balance at x=0): v C_L(0)(1-K) = v A₂  →  A₂ = C_L(0)(1-K)
[ ] Solve for C_L(0): C_L(0) = C_0/K
[ ] Find A₂: A₂ = (C_0/K)(1-K)
[ ] Final result: C_L(x) = (C_0/K)[K + (1-K)exp(-vx/D_L)]
[ ] Physical check: C_L(0) = C_0/K ✓   C_L(∞) = C_0 ✓
```
