---
topic: "Constitutional Supercooling and the Instability of Flat Fronts"
episode: 4
channel: oke2
series: "The Transformation Files"
feed: the-transformation-files
chapter: "4"
hw_questions: ["Q6", "Q7"]
runtime_estimate_min: 40
created: "2026-03-24"
type: show_notes
---

# The Transformation Files — Episode 4
## Constitutional Supercooling and the Instability of Flat Fronts

**Chapter 4 | HW7 Q6, Q7 | ~40 minutes**

---

## Executive Summary

This episode derives constitutional supercooling from first principles and connects it directly to the morphological instability of solidification fronts. The central argument is that solute rejection at the advancing front creates an enriched boundary layer that depresses the local liquidus temperature, and if the actual temperature gradient G is not steep enough relative to the front velocity v, the liquid ahead of the front becomes constitutionally supercooled — triggering the planar-to-cellular-to-dendritic morphological sequence seen in virtually every engineering casting. The two HW7 problems are worked completely: Q6 applies the CS criterion quantitatively and Q7 derives the steady-state solute profile C_L(x) = (C_0/K)[K + (1−K)exp(−vx/D_L)] from the moving-frame diffusion equation with full algebraic detail.

---

## Key Takeaways

1. **Constitutional supercooling is not thermal supercooling.** CS arises from solute enrichment depressing the LOCAL liquidus temperature below the actual temperature. Thermal supercooling requires only that the actual temperature falls below the BULK liquidus. CS requires a composition gradient — it cannot occur in a pure metal.

2. **The CS criterion depends on G/v, not G or v alone.** The relevant control variable is the ratio of temperature gradient to front velocity. Increasing G or decreasing v both push the system toward a stable planar front. This is why slow-pull Czochralski growth and zone refining avoid CS while fast casting does not.

3. **The interface composition at steady state is always C_0/K.** This result, derived from the mass balance boundary condition, is universal for all planar-front solidification at steady state. For K = 0.14 (Cu in Al), the interface concentration is over seven times the bulk concentration — massive enrichment that drives strong liquidus depression.

4. **The boundary layer thickness is D_L/v.** The enriched zone is confined to a region of thickness delta = D_L/v. Fast growth → thin layer but steep gradient. Slow growth → thick layer over wide zone. Both directions have implications for CS severity.

5. **Morphological transitions are a sequence, not a binary switch.** Increasing CS severity drives: planar → cellular → columnar dendritic → equiaxed dendritic. Each transition is controlled by the magnitude of (G/v) relative to the CS threshold and by the availability of heterogeneous nuclei ahead of the front.

---

## Concepts Explained

### Constitutional Supercooling (CS)

The condition where the liquid ahead of a solidification front is supercooled relative to its LOCAL liquidus temperature, due to solute enrichment depressing that liquidus. Occurs because solute with partition coefficient K < 1 is rejected into the liquid during solidification, creating a concentration gradient ahead of the front, which creates a liquidus temperature gradient that opposes the actual temperature gradient. When the actual gradient is insufficient, CS zone develops.

**Key distinction from thermal supercooling:** Thermal supercooling requires only T < T_liq(C_0). Constitutional supercooling requires T < T_liq(C_L(x)) where C_L(x) > C_0 due to solute enrichment.

**Examples:** Al-Cu casting (dendritic microstructure), Czochralski Si (CS prevented by design), steel continuous casting mushy zone, sea ice brine channel networks

### Constitutional Supercooling Criterion

CS occurs when:

```
G/v < -m_L × C_0 × (1 - K) / (D_L × K)
```

To maintain a PLANAR (stable) front:

```
G/v > -m_L × C_0 × (1 - K) / (D_L × K)
```

**Physical origin:** Derived by comparing the actual temperature gradient G at the interface to the liquidus temperature gradient at the interface (which equals m_L × dC_L/dx|₀ = m_L × (−v/D_L) × (C_0/K)(1−K)). CS onset occurs when G falls below the liquidus gradient magnitude.

### Diffusion Boundary Layer

The solute-enriched zone ahead of the solidification front. Thickness:

```
delta = D_L / v
```

The concentration decays from C_L(0) = C_0/K at the interface to C_0 in the bulk over a characteristic length delta. Physically: at distance ~3–4 × delta from the interface, the composition is essentially bulk.

### Morphological Regimes

| Regime | CS Severity | G/v Relative to Threshold | Key Feature |
|--------|------------|--------------------------|-------------|
| Planar | None | Above threshold | Stable flat front; self-stabilizing against perturbations |
| Cellular | Mild | Slightly below threshold | Regular scallop-shaped cells; solute in intercell grooves; no side branches |
| Columnar dendritic | Moderate to severe | Well below threshold | Primary arms + secondary branches; solute in interdendritic channels; preferred growth direction |
| Equiaxed dendritic | Severe or grain-refined | Far below threshold | Random-orientation dendrites nucleating ahead of front; equiaxed grain structure |

---

## CS Criterion Derivation (Qualitative Steps)

1. **Steady-state interface enrichment:** C_L(0) = C_0/K (derived from mass balance; see Q7)
2. **Liquidus temperature at any point x:** T_liq(x) = T_melt + m_L × C_L(x); since m_L < 0, T_liq decreases as C_L increases
3. **Liquidus temperature gradient at interface:** dT_liq/dx|₀ = m_L × dC_L/dx|₀ = m_L × (−v/D_L) × (C_0/K)(1−K); this is positive (liquidus rises away from interface into bulk)
4. **CS condition:** Actual temperature gradient G < liquidus temperature gradient magnitude → G < −m_L × (v/D_L) × (C_0/K)(1−K)
5. **Rearrange:** G/v < −m_L × C_0 × (1−K) / (D_L × K)

---

## HW7 Q7 Derivation — Full Solute Profile

### Assumptions (must state all)

1. Steady state in the moving reference frame
2. Planar interface (1D problem)
3. No convection in liquid
4. No back-diffusion in solid (D_S ≈ 0)
5. Constant D_L
6. Local equilibrium at interface: C_S(0) = K × C_L(0)

### Step-by-Step Derivation

**Step 1 — ODE in moving frame:**
```
D_L × d²C/dx² + v × dC/dx = 0
```
The v×dC/dx term arises from the frame transformation: in the moving frame, liquid appears to flow toward the interface at speed v (convective term).

**Step 2 — General solution:**
```
C_L(x) = A₁ + A₂ × exp(−vx/D_L)
```
Derived by substituting C' = u → first-order separable ODE → integrating twice.

**Step 3 — BC1 (far field, x → ∞):**
```
C_L(∞) = C_0  →  A₁ = C_0
```

**Step 4 — BC2 (mass balance at interface, x = 0):**
```
v × [C_L(0) − C_S(0)] = −D_L × dC_L/dx|₀
v × C_L(0)(1 − K) = v × A₂
→  A₂ = C_L(0)(1 − K)
```

**Step 5 — Solve for C_L(0):**
```
C_L(0) = C_0 + A₂ = C_0 + C_L(0)(1 − K)
C_L(0) × K = C_0
C_L(0) = C_0/K
```

**Step 6 — Find A₂ and write final result:**
```
A₂ = (C_0/K)(1 − K)

C_L(x) = C_0 + (C_0/K)(1 − K) × exp(−vx/D_L)

C_L(x) = (C_0/K) × [K + (1 − K) × exp(−vx/D_L)]
```

### Physical Interpretation

| Location | C_L | Interpretation |
|----------|-----|----------------|
| x = 0 (interface) | C_0/K | Maximum enrichment; always > C_0 for K < 1 |
| x = D_L/v (= delta) | C_0 + (C_0/K − C_0)/e ≈ C_0 + 0.37×(C_0/K − C_0) | Decayed to 37% of maximum enrichment above C_0 |
| x → ∞ (bulk) | C_0 | Bulk composition recovered |

---

## Boundary Layer Thickness — Numerical Examples

| System | D_L (m²/s) | v (m/s) | delta = D_L/v (m) | Notes |
|--------|-----------|---------|-------------------|-------|
| Cu in liquid Al, fast casting | 3×10⁻⁹ | 10⁻³ | 3 μm | Thin layer; fast growth |
| Cu in liquid Al, slow casting | 3×10⁻⁹ | 10⁻⁵ | 300 μm | Thick layer; more CS zone |
| Dopant in liquid Si (Czochralski) | 10⁻⁸ | 10⁻⁴ | 100 μm | Operating point for Czochralski |
| C in liquid Fe (continuous casting) | 2×10⁻⁸ | 0.02 | 1 μm | Extremely thin; drives wide mushy zone |

---

## Engineering Examples by Concept

### Constitutional Supercooling Examples

| Example | Mechanism | Consequence |
|---------|-----------|-------------|
| Al-Cu casting | Cu rejection → enriched layer → depressed liquidus → cellular/dendritic | Standard dendritic as-cast microstructure |
| Si Czochralski growth | Dopant rejection → CS prevented by high G/v | Planar interface → single-crystal wafer |
| Steel continuous casting | C rejection → wide CS zone → large mushy zone | Centerline segregation and porosity |
| Sea ice | Salt rejection → brine channels → hexagonal brine pocket arrays | Ecosystem habitat; visible from satellite |

### Morphological Transition Examples

| Morphology | Example System | Control Variable |
|-----------|---------------|-----------------|
| Planar | Zone-refined high-purity Si at v ~10⁻⁵ m/s | Very low v, steep G |
| Cellular | Fe-0.5wt%C at moderate G/v | Just below CS threshold |
| Columnar dendritic | Al-4wt%Cu permanent mold casting | Standard casting G/v |
| Equiaxed dendritic | Al alloy center with TiB₂ grain refiner | Severe CS + heterogeneous nuclei |

---

## Further Reading

| Resource | Notes |
|----------|-------|
| Porter, Easterling & Sherif, *Phase Transformations in Metals and Alloys*, Chapter 4 | Primary reference; full derivation of CS criterion and solute profiles |
| Kurz & Fisher, *Fundamentals of Solidification*, Chapters 3–4 | Advanced treatment of solute redistribution and morphological stability |
| DoITPoMS Cambridge — Solidification module | Interactive animations of CS and dendritic growth (verify URL before use) |
| ASM Handbook Vol. 15 — Casting | Practical microstructure reference for solidification morphologies |
