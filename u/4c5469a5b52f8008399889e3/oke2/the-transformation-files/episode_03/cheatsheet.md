---
channel: oke2
series: The Transformation Files
episode_number: 3
title: "The Partition Coefficient — Cheat Sheet"
created: 2026-03-24
---

# Episode 3 Cheat Sheet — The Partition Coefficient

---

## Core Definition

```
K = C_S / C_L
```

| Symbol | Meaning | Units |
|--------|---------|-------|
| K | Partition coefficient (segregation coefficient) | dimensionless |
| C_S | Solute concentration in SOLID at interface | wt% or mol fraction |
| C_L | Solute concentration in LIQUID at interface | wt% or mol fraction |

**Condition:** Evaluated at local equilibrium at the solid–liquid interface.

---

## What K Tells You

| K value | Meaning | Consequence |
|---------|---------|-------------|
| K < 1 | Solute prefers liquid | Solid depleted; liquid enriched as solidification proceeds |
| K = 1 | No preference | No partitioning; solid = liquid composition |
| K > 1 | Solute prefers solid | Liquid depleted of solute as solidification proceeds |

---

## Deriving K from a Phase Diagram

**For straight-line liquidus and solidus through T_m at C = 0:**

```
Step 1: Liquidus equation:   C_L = (T - T_m) / m_L
Step 2: Solidus equation:    C_S = (T - T_m) / m_S
Step 3: K = C_S / C_L = m_L / m_S    [the (T - T_m) terms cancel]
```

**Direct reading from diagram at temperature T:**
```
K = C_alpha / C_l
```
- C_alpha → read from SOLIDUS at T
- C_l → read from LIQUIDUS at T

---

## HW7 Q2 Answer (Three Lines)

1. Define: K = C_S / C_L (local equilibrium at interface)
2. Read: C_alpha from solidus, C_l from liquidus at temperature T → K = C_alpha / C_l
3. Simplify: For straight lines through T_m → K = m_L / m_S

---

## Real K Values to Know

| Solute | Matrix | K | Notes |
|--------|--------|---|-------|
| B | Si | ~0.8 | Zone refining for semiconductors |
| P | Si | ~0.35 | Zone refining for semiconductors |
| Cu | Al | ~0.17 | Al-4%Cu aerospace castings |
| C | Fe (delta) | ~0.19 | Steel billet centerline segregation |
| Mn | Fe | ~0.77 | Steel continuous casting |
| Sn | Cu | ~0.19 | Bronze castings; heavy coring |
| Re | Ni | ~0.6 | Turbine blade superalloys |
| W | Ni | ~0.7 | Turbine blade superalloys |

---

## Microsegregation vs Macrosegregation

```
MICRO                           MACRO
─────────────────────────────   ─────────────────────────────
Scale:    μm–hundreds of μm     Scale:    cm to m
Cause:    K ≠ 1 at interface    Cause:    bulk fluid flow / shrinkage
Name:     Coring                Example:  Centerline segregation
Visible:  Optical microscope    Visible:  Cross-section chemistry
Fix:      Homogenization anneal Fix:      PROCESS CONTROL (can't anneal)
```

**Coring profile (K < 1):**
- Dendrite CORE → lowest solute (first to solidify = K × C_0)
- Interdendritic → highest solute (last to solidify → eutectic composition)

**For Al-4%Cu (K = 0.17):**
- First solid: 0.17 × 4% = 0.68% Cu
- Last liquid approaches: ~33% Cu (eutectic)

---

## Key Vocab — One Line Each

| Term | One-Line Definition |
|------|-------------------|
| Partition coefficient K | Ratio of solute in solid to solute in liquid at the interface |
| Local equilibrium | Interface compositions obey the phase diagram even during non-equilibrium bulk solidification |
| Microsegregation | Compositional variation on the dendrite arm scale |
| Macrosegregation | Compositional variation on the casting scale; caused by fluid flow |
| Coring | Graded composition within a dendrite arm; dendrite core depleted in solute for K < 1 |
| Liquidus | Phase boundary above which only liquid is stable; slope m_L |
| Solidus | Phase boundary below which only solid (alpha) is stable; slope m_S |
| Zone refining | Purification by sweeping a molten zone to push K < 1 impurities to one end |
| Homogenization | High-temperature soak to remove microsegregation by solid-state diffusion |
| Eutectic composition | C_e — the composition where the eutectic reaction L → α + β occurs |

---

## Exam Tip

If you see "straight liquidus and solidus" on a diagram → K = m_L / m_S (slopes cancel T terms).
If you see a diagram with specific temperature marked → K = C_alpha / C_l (read the tie-line endpoints).
Both are equivalent; which you use depends on what the question gives you.
