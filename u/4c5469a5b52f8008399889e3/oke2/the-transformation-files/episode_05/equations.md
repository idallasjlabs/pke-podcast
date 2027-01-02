---
channel: oke2
series: "The Transformation Files"
episode: 5
title: "Episode 5 Equations Reference"
created: "2026-03-24"
type: equations
---

# Episode 5 Equations Reference

---

## Equation 1: Gibbs Phase Rule (constant pressure form)

### LaTeX

```latex
F = C - P + 1
```

### Symbolic Expansion

$$F = C - P + 1$$

### Spoken Form

"F equals C minus P plus one"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|------------------|
| F | Degrees of freedom | dimensionless | Number of intensive variables (temperature, composition) that can be independently varied while keeping all phases present |
| C | Number of components | dimensionless | Number of chemically independent species needed to describe all phases; for a binary alloy, C = 2 |
| P | Number of phases | dimensionless | Number of distinct phases simultaneously present in equilibrium |
| 1 | Constant | — | Replaces the "2" in the full Gibbs rule; the reduction by 1 comes from fixing pressure at 1 atm |

### Application to Eutectic

At the eutectic point in a binary system (C = 2) with three phases present (L + α + β, so P = 3):

```
F = 2 - 3 + 1 = 0
```

Zero degrees of freedom → the eutectic reaction is **invariant**: fixed temperature, fixed composition, no freedom to change either variable while all three phases coexist.

---

## Equation 2: Scheil Equation

### LaTeX

```latex
C_S^* = K \cdot C_0 \cdot (1 - f_S)^{(K-1)}
```

### Symbolic Expansion

$$C_S^* = K \cdot C_0 \cdot (1 - f_S)^{(K-1)}$$

### Spoken Form

"C S star equals K times C naught times the quantity one minus f S, raised to the power K minus one"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|------------------|
| C_S* | Instantaneous solid composition | wt% (or mol%) | The solute concentration in the layer of solid that is forming at this exact moment during solidification |
| K | Partition coefficient | dimensionless | Ratio of solute in solid to solute in liquid at the interface under local equilibrium: K = C_S / C_L; for K < 1, solute prefers liquid |
| C_0 | Initial alloy composition | wt% (or mol%) | The bulk solute concentration of the starting alloy before any solidification begins |
| f_S | Fraction solid | dimensionless, 0 ≤ f_S ≤ 1 | The fraction of the total alloy volume that has already solidified; f_S = 0 at the start, f_S = 1 at complete solidification |
| (K-1) | Exponent | dimensionless | For K < 1 (most solutes), K-1 is negative; raising (1-f_S) to a negative exponent causes C_S* to increase as f_S increases |

### Three Assumptions

1. **Perfect liquid mixing:** Liquid composition is spatially uniform at all times (D_L large + convection)
2. **No solid back-diffusion:** D_S = 0; each layer of solid retains its composition at time of formation
3. **Local equilibrium at interface:** C_S / C_L = K at the solid-liquid interface at all times

### Physical Interpretation

- When f_S = 0: C_S*(first solid) = K × C_0 (the very first solid is K times the liquid composition = K × C_0)
- As f_S increases toward 1: (1 - f_S) → 0 and C_S* → ∞ (physically terminated when last liquid reaches eutectic)
- The solid composition monotonically increases throughout solidification: early layers are lean, late layers are rich
- Solute rejected from each layer enriches the remaining liquid → later layers form in contact with progressively richer liquid

### Companion Expression: Liquid Composition

The Scheil equation also implies the following expression for the liquid composition at any fraction solid:

```latex
C_L = C_0 \cdot (1 - f_S)^{(K-1)}
```

$$C_L = C_0 \cdot (1 - f_S)^{(K-1)}$$

"C L equals C naught times the quantity one minus f S, raised to the power K minus one"

This follows directly from local equilibrium: C_S* = K × C_L, so C_L = C_S* / K = C_0 × (1 - f_S)^(K-1).

---

## Equation 3: Scheil — First Solid Composition

### LaTeX

```latex
C_S^*(f_S=0) = K \cdot C_0
```

### Spoken Form

"At fraction solid equals zero, C S star equals K times C naught"

### Application (Al-4%Cu)

```
C_S*(f_S=0) = 0.17 × 4 = 0.68 wt% Cu
```

The very first solid to nucleate contains only 0.68 wt% Cu, even though the alloy bulk is 4 wt% Cu.

---

## Equation 4: Fraction Solid at Eutectic Trigger (Scheil)

Solve for f_S when C_L = C_eutectic:

### LaTeX

```latex
f_{S,\text{eut}} = 1 - \left(\frac{C_{\text{eut}}}{C_0}\right)^{\frac{1}{K-1}}
```

### Spoken Form

"f S eutectic equals one minus the quantity C eutectic divided by C naught, all raised to the power one over K minus one"

### Derivation Steps

Set C_L = C_eutectic in the companion Scheil liquid expression:

```
C_eutectic = C_0 × (1 - f_S)^(K-1)
```

Divide both sides by C_0:

```
C_eutectic / C_0 = (1 - f_S)^(K-1)
```

Raise both sides to the power 1/(K-1):

```
(C_eutectic / C_0)^[1/(K-1)] = (1 - f_S)
```

Solve for f_S:

```
f_S,eut = 1 - (C_eutectic / C_0)^[1/(K-1)]
```

### Application (Al-4%Cu)

```
K = 0.17         → K-1 = -0.83      → 1/(K-1) = -1.205
C_eutectic = 33 wt% Cu
C_0 = 4 wt% Cu

(33/4) = 8.25
8.25^(-1.205) ≈ 0.079

f_S,eut = 1 - 0.079 = 0.921
```

**Result:** The eutectic reaction triggers when f_S ≈ 0.921 — after 92.1% of the alloy has solidified. Approximately 7.9% of the volume remains as liquid in the interdendritic channels, at composition 33 wt% Cu.

---

## Equation 5: Partition Coefficient Definition

### LaTeX

```latex
K = \frac{C_S}{C_L}\bigg|_{\text{interface}}
```

### Spoken Form

"K equals C S divided by C L, evaluated at the solid-liquid interface"

### Physical Meaning

K is derived from the binary phase diagram at a given temperature:

- At temperature T in the two-phase (L + α) region:
  - C_S = composition of alpha at temperature T (read from solidus line)
  - C_L = composition of liquid at temperature T (read from liquidus line)
  - K = C_S / C_L

For the **linear approximation** (constant K over the solidification range):

```
K ≈ slope of solidus / slope of liquidus  (for dilute solutions)
```

### Al-Cu System Values

| Temperature | C_S (solidus) | C_L (liquidus) | K |
|-------------|---------------|----------------|---|
| ~648°C | ~0.68% Cu | ~4% Cu | ~0.17 |
| ~600°C | ~2.8% Cu | ~16% Cu | ~0.175 |
| ~548.2°C | ~5.65% Cu | ~33% Cu | ~0.171 |

K ≈ 0.17 is a good constant approximation across the full solidification range for Al-Cu.
