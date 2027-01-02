---
channel: oke2
series: The Transformation Files
episode_number: 3
title: "Equations Reference — The Partition Coefficient"
created: 2026-03-24
---

# Equations Reference: Episode 3 — The Partition Coefficient

---

## Equation 1: Definition of the Partition Coefficient

### LaTeX
```latex
K = \frac{C_S}{C_L}
```

### Rendered
$$K = \frac{C_S}{C_L}$$

### Spoken Form
"K equals C-sub-S divided by C-sub-L."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| K | Partition coefficient (segregation coefficient) | dimensionless | Ratio of solute concentration in solid to liquid at the interface |
| C_S | Solute concentration in solid at interface | wt% or mol fraction | How much solute is in the solid phase right at the freezing front |
| C_L | Solute concentration in liquid at interface | wt% or mol fraction | How much solute is in the liquid phase right at the freezing front |

### Conditions
- Evaluated at LOCAL EQUILIBRIUM at the solid–liquid interface
- Both C_S and C_L are at the same temperature T and the same physical location (the interface)
- Compositions read from the equilibrium phase diagram (solidus gives C_S, liquidus gives C_L)

### Physical Interpretation
- K < 1: Solid is depleted in solute relative to liquid. Solute is rejected into the liquid during solidification.
- K = 1: No partitioning. Solid and liquid have the same composition at the interface.
- K > 1: Solid is enriched in solute relative to liquid. Solute is absorbed into the solid preferentially.

---

## Equation 2: K from Phase Diagram Geometric Reading

### LaTeX
```latex
K = \frac{C_\alpha}{C_l}
```

### Rendered
$$K = \frac{C_\alpha}{C_l}$$

### Spoken Form
"K equals C-sub-alpha divided by C-sub-l."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| C_alpha (C_α) | Solidus composition at temperature T | wt% | Equilibrium solid composition read from the solidus at temperature T by constructing a horizontal tie line |
| C_l | Liquidus composition at temperature T | wt% | Equilibrium liquid composition read from the liquidus at temperature T by the same tie line |

### How to Read Values from the Phase Diagram
1. Identify temperature T in the two-phase (solid + liquid) region
2. Draw a horizontal tie line at temperature T
3. The LEFT intersection of the tie line with the solidus = C_alpha
4. The RIGHT intersection of the tie line with the liquidus = C_l
5. K = C_alpha / C_l

---

## Equation 3: Liquidus Line Equation (Straight-Line Approximation)

### LaTeX
```latex
T = T_m + m_L \cdot C_L \quad \Rightarrow \quad C_L = \frac{T - T_m}{m_L}
```

### Rendered
$$T = T_m + m_L \cdot C_L \qquad \Rightarrow \qquad C_L = \frac{T - T_m}{m_L}$$

### Spoken Form
"Temperature equals T-m plus m-sub-L times C-sub-L. Rearranged: C-sub-L equals the quantity T minus T-m, all divided by m-sub-L."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| T | Current temperature | °C or K | The temperature at which we are evaluating compositions |
| T_m | Melting point of pure solvent A | °C or K | The temperature at which C = 0 (pure A melts); the y-intercept of both liquidus and solidus |
| m_L | Slope of the liquidus | °C / wt% | Rate at which the liquidus temperature changes per unit composition; negative for solute-depressing elements |
| C_L | Equilibrium liquid composition at T | wt% | Solute content of the liquid at temperature T under equilibrium |

### Note
m_L is negative for typical systems where the solute lowers the melting point (eutectic-forming systems). (T - T_m) is also negative because T < T_m during solidification. Negative divided by negative = positive composition. Physically consistent.

---

## Equation 4: Solidus Line Equation (Straight-Line Approximation)

### LaTeX
```latex
T = T_m + m_S \cdot C_S \quad \Rightarrow \quad C_S = \frac{T - T_m}{m_S}
```

### Rendered
$$T = T_m + m_S \cdot C_S \qquad \Rightarrow \qquad C_S = \frac{T - T_m}{m_S}$$

### Spoken Form
"Temperature equals T-m plus m-sub-S times C-sub-S. Rearranged: C-sub-S equals the quantity T minus T-m, all divided by m-sub-S."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| m_S | Slope of the solidus | °C / wt% | Rate at which the solidus temperature changes per unit composition; negative and larger in magnitude than m_L for K < 1 systems |
| C_S | Equilibrium solid composition at T | wt% | Solute content of the solid at temperature T under equilibrium |

---

## Equation 5: K from Slope Ratio (HW7 Q2 Final Result)

### LaTeX — Derivation
```latex
K = \frac{C_S}{C_L}
  = \frac{\dfrac{T - T_m}{m_S}}{\dfrac{T - T_m}{m_L}}
  = \frac{m_L}{m_S}
```

### Rendered
$$K = \frac{C_S}{C_L} = \frac{\dfrac{T - T_m}{m_S}}{\dfrac{T - T_m}{m_L}} = \frac{m_L}{m_S}$$

### Spoken Form
"K equals C-sub-S over C-sub-L. Substituting the line equations: K equals the fraction with (T minus T-m) over m-sub-S in the numerator, and (T minus T-m) over m-sub-L in the denominator. The (T minus T-m) terms cancel. Final result: K equals m-sub-L divided by m-sub-S."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| m_L | Slope of liquidus | °C / wt% | Gentle negative slope — how fast the liquidus drops per wt% solute added |
| m_S | Slope of solidus | °C / wt% | Steep negative slope (larger magnitude than m_L for K<1) — how fast the solidus drops per wt% solute added |
| (T - T_m) | Temperature below T_m | °C or K | Cancels algebraically — K is temperature-independent for straight-line diagrams |

### Key Insight
The (T - T_m) factor cancels, which means **K is constant at all temperatures** in the two-phase region for straight-line liquidus and solidus. This is a special property of the straight-line approximation. For curved lines, K varies with temperature.

### Conditions for This Form
- Both liquidus and solidus are straight lines
- Both lines pass through T_m at composition C = 0
- Valid for the two-phase alpha + liquid region only (between T_m and T_e)

---

## Equation 6: First Solid Composition

### LaTeX
```latex
C_{S,\text{first}} = K \cdot C_0
```

### Rendered
$$C_{S,\text{first}} = K \cdot C_0$$

### Spoken Form
"C-sub-S-first equals K times C-sub-zero."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| C_{S,first} | Composition of first solid to form | wt% | Solute content of the very first solid nucleus; lowest solute content solid in a K<1 alloy |
| K | Partition coefficient | dimensionless | As defined above |
| C_0 | Nominal alloy composition | wt% | Overall alloy composition before solidification begins |

### Example
Al-4%Cu: C_{S,first} = 0.17 × 4% = 0.68% Cu. The first dendrite cores are almost entirely aluminum with only 0.68% copper.

---

## Summary of All Equations

| # | Equation | Use Case |
|---|----------|----------|
| 1 | K = C_S / C_L | Definition; apply whenever you have both interface compositions |
| 2 | K = C_alpha / C_l | Read directly from tie line at temperature T on the phase diagram |
| 3 | C_L = (T - T_m) / m_L | Compute liquidus composition algebraically from temperature |
| 4 | C_S = (T - T_m) / m_S | Compute solidus composition algebraically from temperature |
| 5 | K = m_L / m_S | **HW7 Q2 answer** — straight-line diagrams, slopes cancel T term |
| 6 | C_{S,first} = K·C_0 | Compute composition of first solid in a casting |
