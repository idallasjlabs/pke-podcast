---
topic: "Constitutional Supercooling and the Instability of Flat Fronts"
episode: 4
channel: oke2
series: "The Transformation Files"
type: equations_reference
created: "2026-03-24"
---

# Equations Reference: Episode 4 — Constitutional Supercooling

---

## Equation 1: Constitutional Supercooling Criterion

### Name
Constitutional supercooling (CS) onset criterion — condition for morphological instability of a planar solidification front

### LaTeX

CS occurs when:
$$\frac{G}{v} < \frac{-m_L \cdot C_0 \cdot (1-K)}{D_L \cdot K}$$

To maintain a planar (stable) front — avoid CS:
$$\frac{G}{v} > \frac{-m_L \cdot C_0 \cdot (1-K)}{D_L \cdot K}$$

### Plain-Text Spoken Version
"G divided by v is less than negative m-sub-L times C-sub-zero times the quantity one minus K, all divided by D-sub-L times K"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| G | Temperature gradient in liquid at the solidification front | K/m | Rate of temperature increase moving away from the interface into the liquid; high G means aggressive cooling from mold or heat sink |
| v | Front velocity | m/s | Speed at which the solid-liquid interface advances; set by heat extraction rate |
| m_L | Slope of the liquidus line on the binary phase diagram | K/wt% (or K per unit concentration) | NEGATIVE for systems where solute depresses the liquidus (most engineering alloys); quantifies how much the liquidus temperature drops per unit concentration increase |
| C_0 | Bulk alloy composition | wt% (consistent with m_L units) | Nominal alloy concentration; the composition far from any solidification front; higher C_0 means more solute to reject and stronger liquidus depression |
| K | Partition coefficient | Dimensionless | K = C_S/C_L at interface equilibrium; for K < 1, solute is rejected into the liquid; (1−K) is the fraction rejected; small K (near 0) means almost all solute is rejected |
| D_L | Diffusivity of solute in liquid | m²/s | Controls how fast solute can diffuse away from the interface; high D_L means enrichment dissipates quickly and CS is less severe |

### Derivation Summary (Qualitative)

1. Steady-state interface enrichment: C_L(0) = C_0/K (from Equation 3)
2. Liquidus temperature profile ahead of front: T_liq(x) = T_melt + m_L × C_L(x); since m_L < 0, T_liq increases as x increases (liquidus rises away from interface)
3. Liquidus temperature gradient at x = 0:
   dT_liq/dx|₀ = m_L × dC_L/dx|₀ = m_L × (−v/D_L) × (C_0/K)(1−K)
4. CS condition: actual gradient G is less than liquidus gradient magnitude:
   G < −m_L × (v/D_L) × (C_0/K)(1−K)
5. Rearranging: G/v < −m_L × C_0 × (1−K) / (D_L × K)

### Notes
- The RHS is always positive: m_L < 0, C_0 > 0, (1−K) > 0 for K < 1, D_L > 0, K > 0
- G/v must be compared to the RHS — both have units of K·s/m²
- Increasing G (steeper gradient) or decreasing v (slower growth) pushes toward stability
- Increasing K toward 1 → RHS approaches 0 → easier to avoid CS (less rejection)
- Increasing D_L → larger RHS denominator → smaller RHS → easier to avoid CS (faster diffusion)
- This form assumes steady-state, planar front, no convection — same assumptions as Equation 3

---

## Equation 2: Diffusion Equation in the Moving Reference Frame

### Name
Steady-state diffusion equation in the frame of the moving solidification front

### LaTeX
$$D_L \frac{d^2 C}{dx^2} + v \frac{dC}{dx} = 0$$

### Origin (Lab-frame to Moving-frame transformation)

Lab frame (unsteady):
$$\frac{\partial C}{\partial t} = D_L \frac{\partial^2 C}{\partial X^2}$$

Moving frame transformation: x = X − vt; at steady state (∂C/∂t|moving = 0):
$$D_L \frac{d^2 C}{dx^2} + v \frac{dC}{dx} = 0$$

### Plain-Text Spoken Version
"D-sub-L times C double-prime plus v times C-prime equals zero"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| D_L | Liquid diffusivity | m²/s | Diffusion coefficient of solute in the liquid phase |
| v | Front velocity | m/s | Velocity of the solidification front; enters as the apparent advection velocity in the moving frame |
| C | Solute concentration | wt% or mol/m³ | Concentration of solute in the liquid at position x |
| x | Distance from interface | m | x = 0 at the interface; x > 0 into the liquid |

### Notes
- The v × dC/dx term is the key feature of the moving-frame formulation; it represents the apparent convective transport of liquid toward the interface as seen from the moving frame
- Physical interpretation: in the moving frame, liquid appears to flow toward the interface at speed v; diffusion (D_L × d²C/dx²) opposes this by spreading the solute; at steady state these balance
- This ODE is second-order, linear, homogeneous with constant coefficients; general solution is exponential
- Setting C' = u reduces to a first-order separable ODE: D_L × u' + v × u = 0 → u = A × exp(−vx/D_L) → C = A₁ + A₂ × exp(−vx/D_L)

---

## Equation 3: Steady-State Solute Profile (HW7 Q7 Final Result)

### Name
Steady-state solute concentration profile in the liquid ahead of the solidification front

### LaTeX

$$C_L(x) = \frac{C_0}{K} \left[ K + (1-K) \, e^{-vx/D_L} \right]$$

Equivalent forms:

$$C_L(x) = C_0 + \frac{C_0}{K}(1-K) \, e^{-vx/D_L}$$

$$C_L(x) = \frac{C_0}{K} \left[ 1 - (1-K)\left(1 - e^{-vx/D_L}\right) \right]$$

### Plain-Text Spoken Version
"C-L of x equals C-sub-zero divided by K, times the quantity K plus (1 minus K) times e to the power of negative v times x over D-sub-L"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| C_L(x) | Solute concentration in liquid at position x | wt% | The concentration profile in the liquid ahead of the front |
| x | Distance from interface into liquid | m | x = 0 at the solid-liquid interface; x > 0 into the liquid |
| C_0 | Bulk alloy composition | wt% | Nominal alloy concentration; value at x → ∞ |
| K | Partition coefficient | Dimensionless | Controls magnitude of enrichment at interface |
| v | Front velocity | m/s | Higher v → thinner boundary layer |
| D_L | Liquid diffusivity | m²/s | Higher D_L → thicker boundary layer |
| C_0/K | Interface concentration | wt% | Maximum enrichment; always > C_0 for K < 1 |
| D_L/v | Boundary layer thickness (delta) | m | Characteristic decay length of the exponential |

### Profile Behavior at Key Locations

| Location | Substitution | Result | Interpretation |
|----------|-------------|--------|---------------|
| x = 0 (interface) | exp(0) = 1 | C_0/K × [K + (1−K)] = C_0/K | Interface enriched to C_0/K; maximum enrichment |
| x = D_L/v (= delta) | exp(−1) ≈ 0.368 | C_0 + 0.368 × (C_0/K − C_0) | 37% of maximum excess enrichment above C_0 |
| x → ∞ | exp(−∞) = 0 | C_0/K × K = C_0 | Bulk composition recovered; no enrichment |

---

## Equation 4: Full Step-by-Step Derivation of the Solute Profile

### Assumptions
1. Steady state: ∂C/∂t = 0 in the moving frame
2. Planar interface: one-dimensional problem
3. No convection in liquid: transport by diffusion only
4. No back-diffusion in solid: D_S ≈ 0
5. Constant D_L (independent of concentration and position)
6. Local equilibrium at interface: C_S(0) = K × C_L(0)

### Derivation Steps

**Step 1: ODE in moving frame**
$$D_L C'' + v C' = 0$$
Source: steady-state Fick's second law in a frame moving at velocity v (lab-frame unsteady term cancels at steady state, leaving the convective term v × dC/dx).

**Step 2: General solution**
Let C' = u → D_L u' + v u = 0 → u = A × exp(−vx/D_L)
Integrate:
$$C_L(x) = A_1 + A_2 \, e^{-vx/D_L}$$
Two arbitrary constants A₁ and A₂ require two boundary conditions.

**Step 3: Boundary Condition 1 — Far field (x → ∞)**
$$\lim_{x \to \infty} C_L(x) = C_0 \implies A_1 = C_0$$
Updated solution:
$$C_L(x) = C_0 + A_2 \, e^{-vx/D_L}$$

**Step 4: Boundary Condition 2 — Mass balance at interface (x = 0)**

Rate of solute rejection = diffusive flux carrying solute away:
$$v [C_L(0) - C_S(0)] = -D_L \left.\frac{dC_L}{dx}\right|_0$$

Apply local equilibrium C_S(0) = K × C_L(0):
$$v \cdot C_L(0)(1-K) = -D_L \cdot A_2 \cdot \left(-\frac{v}{D_L}\right) = v \cdot A_2$$

Cancel v:
$$A_2 = C_L(0)(1-K)$$

**Step 5: Solve for interface concentration C_L(0)**

At x = 0:
$$C_L(0) = C_0 + A_2 = C_0 + C_L(0)(1-K)$$
$$C_L(0) - C_L(0)(1-K) = C_0$$
$$C_L(0)[1-(1-K)] = C_0$$
$$C_L(0) \cdot K = C_0$$
$$\boxed{C_L(0) = \frac{C_0}{K}}$$

**Step 6: Find A₂ and write the complete solution**
$$A_2 = \frac{C_0}{K}(1-K)$$

$$\boxed{C_L(x) = \frac{C_0}{K}\left[K + (1-K)\,e^{-vx/D_L}\right]}$$

---

## Equation 5: Diffusion Boundary Layer Thickness

### Name
Diffusion boundary layer thickness (characteristic decay length of solute profile)

### LaTeX
$$\delta = \frac{D_L}{v}$$

### Plain-Text Spoken Version
"delta equals D-sub-L divided by v"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| delta (δ) | Boundary layer thickness | m | The e-folding length of the exponential solute decay; at x = delta, the excess concentration above C_0 has fallen to 1/e ≈ 37% of its maximum value |
| D_L | Liquid diffusivity | m²/s | Controls how fast solute diffuses away from the interface; higher D_L → thicker layer |
| v | Front velocity | m/s | Controls how fast solute is deposited at the interface; higher v → thinner layer |

### Notes
- Units check: [m²/s] / [m/s] = [m] ✓
- Physical interpretation: delta is the length scale over which the solute concentration returns from C_0/K at the interface to C_0 in the bulk; at x = 3–4 × delta, concentration is essentially C_0
- Fast growth (large v) → thin layer (small delta): solute rejection rate high, diffusion cannot keep up, enrichment is concentrated near interface
- Slow growth (small v) → thick layer (large delta): enrichment extends further into the liquid, creating a larger constitutionally supercooled zone ahead of the front
- The boundary layer thickness appears directly in the exponent of the solute profile: exp(−vx/D_L) = exp(−x/delta)

---

## Summary: Equations and Their Exam Relevance

| Equation | Exam Use Case |
|----------|---------------|
| G/v < −m_L × C_0 × (1−K) / (D_L × K) | HW7 Q6: given parameters, determine if CS occurs; calculate critical v_crit or G_crit |
| D_L d²C/dx² + v dC/dx = 0 | HW7 Q7 Step 1: starting point for the full derivation; must state assumptions before writing this |
| C_L(x) = A₁ + A₂ exp(−vx/D_L) | HW7 Q7 Step 2: general solution; required intermediate step |
| C_L(0) = C_0/K | HW7 Q7 Step 5: interface enrichment result; also appears in the CS criterion derivation |
| C_L(x) = (C_0/K)[K + (1−K)exp(−vx/D_L)] | HW7 Q7 Final result: full steady-state solute profile |
| delta = D_L/v | Boundary layer thickness; used in numerical estimates and physical interpretation |
