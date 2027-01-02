# Episode 7 Cheat Sheet: Exam 2 Full Review

## Master Equation Reference

| # | Name | Equation | Variables | When to Use |
|---|------|----------|-----------|-------------|
| 1 | Interfacial free energy | γ = excess free energy per unit area | γ: interfacial energy (J/m²) | Comparing interface costs; predicting precipitate shape |
| 2 | Read-Shockley | γ_GB = γ₀ θ (A - ln θ) | γ₀: material constant (J/m²), θ: misorientation (rad), A: core energy param | Low-angle grain boundary energy vs. misorientation |
| 3 | Dihedral angle | cos(θ/2) = γ_GB / (2γ_SL) | θ: dihedral angle (°), γ_GB: grain boundary energy (J/m²), γ_SL: solid-liquid energy (J/m²) | Triple junction force balance; wetting analysis |
| 4 | Jackson alpha | α = ξ ΔH_f / (RT_m) | ξ: crystallographic factor (~1), ΔH_f: enthalpy of fusion (J/mol), R: 8.314 J/(mol·K), T_m: melting temp (K) | Predicting rough (α<2) vs. smooth (α>2) interface |
| 5 | Entropy of fusion | ΔS_f = L_f / T_m | L_f: latent heat (J/mol), T_m: melting temp (K) | Characterizing solid-liquid interface disorder |
| 6 | Partition coefficient | k₀ = C_S / C_L | C_S: solid composition, C_L: liquid composition (same units) | Reading phase diagram; starting point for Scheil |
| 7 | Lever rule | f_S = (C_L - C₀) / (C_L - C_S) | f_S: fraction solid, C₀: alloy composition, C_L, C_S: liquidus/solidus compositions | Equilibrium solidification (full diffusion in both phases) |
| 8 | Scheil equation | C_S* = k₀ C₀ (1-f_S)^(k₀-1) | C_S*: solid composition at interface (wt%), f_S: fraction solid, k₀: partition coeff, C₀: initial comp | Non-equilibrium solidification (no solid diffusion) |
| 9 | Constitutional supercooling | G/v ≥ -m_L C₀(1-k₀)/(D_L k₀) | G: temp gradient (K/m), v: velocity (m/s), m_L: liquidus slope (K/wt%), D_L: liquid diffusivity (m²/s) | Determining if planar front is stable |
| 10 | Steady-state solute profile | C_L(x) = (C₀/k₀)[1-(1-k₀)exp(-vx/D_L)] | x: distance from front (m), v: velocity (m/s), D_L: liquid diffusivity (m²/s) | Calculating liquid composition ahead of solidification front |
| 11 | Fick's First Law | J = -D dC/dx | J: flux (atoms/m²/s), D: diffusivity (m²/s), dC/dx: conc. gradient | Steady-state diffusion problems |
| 12 | Fick's Second Law | ∂C/∂t = D ∂²C/∂x² | C: concentration, t: time (s), x: position (m), D: diffusivity (m²/s) | Non-steady-state diffusion problems |
| 13 | Error function solution | C(x,t) = C_s - (C_s-C₀) erf(x/(2√(Dt))) | C_s: surface conc., C₀: initial conc., x: depth (m), t: time (s), D: diffusivity (m²/s) | Semi-infinite carburization/decarburization |
| 14 | Arrhenius | D = D₀ exp(-Q/(RT)) | D₀: pre-exponential (m²/s), Q: activation energy (J/mol), R: 8.314 J/(mol·K), T: temperature (K) | Calculating diffusivity at a given temperature |

## Term Flashcard Reference

| Term | One-Line Definition | Episode |
|------|---------------------|---------|
| Coherent interface | Perfect lattice match across boundary; low energy, high strain | 1 |
| Semi-coherent interface | Partial match with periodic misfit dislocations | 1 |
| Incoherent interface | No structural matching; high energy, low strain | 1 |
| Grain boundary | Boundary between same-phase grains differing in orientation | 1 |
| Low-angle GB | Misorientation <15°; described by dislocation arrays | 1 |
| High-angle GB | Misorientation >15°; disordered slab structure | 1 |
| Habit plane | Preferred crystallographic plane for precipitate formation | 1 |
| Misfit strain | Elastic strain from lattice parameter difference between precipitate and matrix | 1 |
| Interfacial free energy | Excess free energy per unit area of interface (J/m²) | 1 |
| Dihedral angle | Angle at triple junction governed by interfacial energy balance | 1 |
| Grain growth | Average grain size increase driven by reduction of total GB area | 1 |
| Undercooling | T_m minus actual liquid temperature; driving force for solidification | 2 |
| Homogeneous nucleation | Nucleation uniformly in bulk liquid; requires large undercooling | 2 |
| Heterogeneous nucleation | Nucleation on existing surfaces; requires less undercooling | 2 |
| Entropy of fusion | ΔS_f = L_f/T_m; disorder gained upon melting | 2 |
| Heat of fusion | Latent heat released on solidification (J/mol) | 2 |
| Jackson alpha factor | α = ξΔH_f/(RT_m); rough (<2) vs. smooth (>2) interface | 2 |
| Smooth interface | Atomically flat; faceted growth (high α) | 2 |
| Rough interface | Atomically disordered; non-faceted dendritic growth (low α) | 2 |
| Partition coefficient (k₀) | k₀ = C_S/C_L; solute distribution between solid and liquid | 3 |
| Liquidus | Phase diagram line above which material is all liquid | 3 |
| Solidus | Phase diagram line below which material is all solid | 3 |
| Lever rule | Equilibrium mass balance: f_S = (C_L-C₀)/(C_L-C_S) | 3 |
| Scheil equation | Non-equilibrium solidification: C_S* = k₀C₀(1-f_S)^(k₀-1) | 3 |
| Microsegregation | Microscale composition variation within grains or dendrites | 3 |
| Macrosegregation | Macroscale composition variation across a casting | 3 |
| Coring | Radial composition gradient within a grain (center lean, edge rich) | 3 |
| Constitutional supercooling | Liquid ahead of front below local liquidus due to solute enrichment | 4 |
| Critical G/v ratio | Threshold for planar front stability | 4 |
| Mushy zone | Semi-solid region where solid and liquid coexist | 4 |
| Planar front | Flat solidification front; stable when G/v is high enough | 4 |
| Cellular front | Elongated cells from mild constitutional supercooling | 4 |
| Dendritic front | Tree-like branching from strong constitutional supercooling | 4 |
| Boundary layer | Solute-enriched liquid zone ahead of front; thickness ~ D_L/v | 4 |
| Eutectic composition | Composition where liquid → two solid phases simultaneously | 5 |
| Regular eutectic | Both phases non-faceted; cooperative lamellar/rod growth | 5 |
| Irregular eutectic | One faceted phase; less organized microstructure | 5 |
| Non-equilibrium eutectic | Eutectic formed in off-eutectic alloy under Scheil conditions | 5 |
| Hypoeutectic | Composition left of eutectic point | 5 |
| Hypereutectic | Composition right of eutectic point | 5 |
| Fick's First Law | J = -D dC/dx; steady-state diffusive flux | 6 |
| Fick's Second Law | ∂C/∂t = D ∂²C/∂x²; non-steady-state diffusion | 6 |
| Diffusivity (D) | Proportionality constant in Fick's laws (m²/s) | 6 |
| Activation energy (Q) | Energy barrier for a diffusive jump (J/mol) | 6 |
| Arrhenius equation | D = D₀ exp(-Q/(RT)); temperature dependence of diffusivity | 6 |
| Error function | erf(z); appears in semi-infinite diffusion solutions | 6 |
| Interstitial diffusion | Small atoms through lattice gaps; faster than substitutional | 6 |
| Substitutional diffusion | Atoms jump into vacancies; slower, vacancy-dependent | 6 |

## HW7 Question Guide

| Q# | Topic | Key Equation(s) | Common Mistake |
|----|-------|-----------------|----------------|
| Q1 a,b,c | Interface types, GB energy, habit plane | Dihedral angle: cos(θ/2) = γ_GB/(2γ_SL) | Misclassifying interface type based on mismatch percentage |
| Q2 | Partition coefficient, lever rule, Scheil | Scheil: C_S* = k₀C₀(1-f_S)^(k₀-1) | Confusing Scheil (no solid diffusion) with lever rule (full equilibrium) |
| Q3 | Entropy of solidification, Jackson alpha | α = ξΔH_f/(RT_m) | Forgetting to use Kelvin for T_m; misinterpreting α threshold |
| Q4 | Non-equilibrium eutectic (Scheil) | Scheil equation applied to off-eutectic | Not recognizing that Scheil predicts eutectic even far from eutectic comp |
| Q5 | Temperature gradient, solidification velocity | G/v criterion | Confusing imposed gradient G with liquidus gradient |
| Q6 | Constitutional supercooling criterion | G/v ≥ -m_LC₀(1-k₀)/(D_Lk₀) | Sign error: m_L is negative, so -m_L is positive |
| Q7 | Solute profile at planar front | C_L(x) = (C₀/k₀)[1-(1-k₀)exp(-vx/D_L)] | Forgetting that at x=0, C_L = C₀/k₀ (not C₀) |

## Exam Day Checklist

- [ ] Can write Scheil equation from memory: C_S* = k₀C₀(1-f_S)^(k₀-1)
- [ ] Can write constitutional supercooling criterion from memory: G/v ≥ -m_LC₀(1-k₀)/(D_Lk₀)
- [ ] Can draw a binary eutectic phase diagram with all labels (liquidus, solidus, solvus, eutectic T, eutectic comp, alpha, beta)
- [ ] Know the Jackson alpha threshold: α < 2 = rough, α > 2 = smooth
- [ ] Know the error function argument: x / (2√(Dt)) — factor of 2 included
- [ ] Arrhenius: temperature in KELVIN (add 273.15 to Celsius)
- [ ] k₀ < 1 means solute rejected into liquid
- [ ] Calculator charged / batteries fresh
- [ ] Pencil, eraser, ruler for diagrams
- [ ] Read each problem FULLY before starting
- [ ] Draw a diagram for every solidification problem
- [ ] Label ALL axes on ALL graphs
- [ ] Show all work: equation → substitution → simplification → answer with units
- [ ] Check units at every step
- [ ] Breathe. You are ready.
