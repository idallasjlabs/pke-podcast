# Episode 7: Exam 2 Full Review — The Transformation Files

## Executive Summary
This bonus episode is a comprehensive fifty-minute review covering all material from Episodes 1 through 6 of The Transformation Files, corresponding to Chapters 2, 3, and 4 of Porter, Easterling, and Sherif's *Phase Transformations in Metals and Alloys* (4th ed., 2022). Professor T walks through a master glossary of 40+ key terms, narrates all 14 core equations symbol by symbol with units, provides targeted exam strategy and common-mistake analysis, and works five practice problems step-by-step covering interfaces, partition coefficient/Scheil, Jackson alpha, constitutional supercooling, and diffusion. The episode closes with a curated further reading list and a confidence-building send-off.

## Key Takeaways
- The Scheil equation and constitutional supercooling criterion are the two highest-yield equations for Exam 2 — memorize them cold
- k₀ < 1 means solute is rejected into the liquid; the last liquid to solidify is always solute-rich
- The lever rule (equilibrium) and Scheil equation (no solid diffusion) give fundamentally different predictions — read the problem statement to know which to apply
- Jackson alpha < 2 means rough interface and non-faceted dendritic growth; alpha > 2 means smooth faceted growth
- The constitutional supercooling criterion has a sign subtlety: m_L is negative, so -m_L is positive, making the right-hand side positive
- Always convert temperature to Kelvin before using the Arrhenius equation
- The error function argument is x / (2√(Dt)) — the factor of 2 is critical
- Draw the phase diagram for every solidification problem, even if the problem does not provide one
- Label all axes on all diagrams — unlabeled axes lose points
- Show all work step-by-step for partial credit; write the equation first, then substitute values
- Semi-coherent interfaces accommodate mismatch with periodic misfit dislocations (typically 1-25% mismatch range)
- The characteristic diffusion length 2√(Dt) tells you how far a concentration profile has penetrated at time t

## Concept Summaries

### Interfaces (Episode 1 Review)
Crystal interfaces are classified by their degree of lattice matching: coherent (full match, low energy, high strain), semi-coherent (partial match with misfit dislocations), and incoherent (no matching, high energy, low strain). Grain boundaries separate grains of the same phase with different orientations — low-angle boundaries (< ~15 degrees) are arrays of dislocations described by the Read-Shockley model, while high-angle boundaries have a disordered slab structure. Interfacial free energy gamma (J/m²) drives microstructural evolution: precipitate shape, grain growth, and wetting behavior. The dihedral angle at triple junctions is governed by the balance of interfacial energies.

### Solidification Fundamentals (Episode 2 Review)
Solidification begins with nucleation — the formation of tiny solid particles in the undercooled liquid. Homogeneous nucleation requires large undercooling; heterogeneous nucleation on existing surfaces requires much less. The entropy of fusion ΔS_f = L_f / T_m determines the character of the solid-liquid interface. The Jackson alpha factor α = ξ ΔH_f / (RT_m) predicts whether the interface is atomically rough (α < 2, non-faceted dendritic growth, typical of metals) or smooth (α > 2, faceted growth, typical of semiconductors).

### Partition Coefficient (Episode 3 Review)
The equilibrium partition coefficient k₀ = C_S / C_L describes how solute partitions between solid and liquid at equilibrium. For k₀ < 1, the solid rejects solute. The lever rule gives phase fractions under full equilibrium (complete diffusion in both phases). The Scheil equation C_S* = k₀ C₀ (1 - f_S)^(k₀-1) describes non-equilibrium solidification with no solid diffusion and complete liquid mixing, predicting microsegregation and coring. As f_S approaches 1, the last liquid reaches the eutectic composition.

### Constitutional Supercooling (Episode 4 Review)
Solute rejected at the solidification front creates a composition profile in the liquid that depresses the local liquidus temperature. If the actual temperature gradient G is not steep enough, the liquid ahead of the front is below its liquidus — constitutionally supercooled. The criterion for stability: G/v ≥ -m_L C₀ (1-k₀) / (D_L k₀). Below this critical G/v, the planar front breaks down into cellular, then dendritic morphology. The steady-state solute profile C_L(x) = (C₀/k₀)[1 - (1-k₀)exp(-vx/D_L)] describes solute distribution ahead of the front.

### Eutectic Solidification (Episode 5 Review)
The eutectic reaction transforms liquid directly into two solid phases at an invariant temperature. Regular eutectics (both phases non-faceted) produce cooperative lamellar or rod microstructures. Irregular eutectics (one faceted phase) produce less organized structures. Off-eutectic alloys solidify as primary phase plus eutectic. Under non-equilibrium (Scheil) conditions, even alloys far from the eutectic composition produce some eutectic in the last liquid to solidify, because solute rejection continuously enriches the remaining liquid toward the eutectic composition.

### Diffusion (Episode 6 Review)
Fick's First Law J = -D dC/dx describes steady-state diffusive flux down the concentration gradient. Fick's Second Law ∂C/∂t = D ∂²C/∂x² describes how concentration profiles evolve with time. The error function solution C(x,t) = C_s - (C_s - C₀)erf(x/(2√(Dt))) solves the semi-infinite diffusion problem. Diffusivity follows Arrhenius behavior: D = D₀ exp(-Q/(RT)), with D₀ the pre-exponential factor and Q the activation energy. Interstitial diffusion (C, N, H in metals) is faster than substitutional diffusion (which requires vacancies).

## All Equations (Quick Reference)

| # | Name | Equation | Key Units |
|---|------|----------|-----------|
| 1 | Interfacial free energy | γ = excess free energy per unit area | J/m² |
| 2 | Read-Shockley model | γ_GB = γ₀ θ (A - ln θ) | J/m², θ in radians |
| 3 | Dihedral angle | cos(θ/2) = γ_GB / (2γ_SL) | γ in J/m², θ in degrees |
| 4 | Jackson alpha factor | α = ξ ΔH_f / (RT_m) | dimensionless |
| 5 | Entropy of fusion | ΔS_f = L_f / T_m | J/(mol·K) |
| 6 | Partition coefficient | k₀ = C_S / C_L | dimensionless |
| 7 | Lever rule | f_S = (C_L - C₀) / (C_L - C_S) | dimensionless |
| 8 | Scheil equation | C_S* = k₀ C₀ (1-f_S)^(k₀-1) | wt% |
| 9 | Constitutional supercooling | G/v ≥ -m_L C₀(1-k₀) / (D_L k₀) | K·s/m² |
| 10 | Steady-state solute profile | C_L(x) = (C₀/k₀)[1-(1-k₀)exp(-vx/D_L)] | wt% |
| 11 | Fick's First Law | J = -D dC/dx | atoms/(m²·s) |
| 12 | Fick's Second Law | ∂C/∂t = D ∂²C/∂x² | — |
| 13 | Error function solution | C(x,t) = C_s - (C_s-C₀)erf(x/(2√(Dt))) | wt% or at% |
| 14 | Arrhenius equation | D = D₀ exp(-Q/(RT)) | m²/s |

## Exam Strategy
- **Topic weighting (approximate):** Interfaces ~20%, Partition coefficient/Scheil ~15%, Entropy/Jackson alpha ~15%, Non-equilibrium eutectic ~15%, Constitutional supercooling ~20%, Diffusion ~15%
- **Memorize cold:** Scheil equation and constitutional supercooling criterion
- **Common mistakes to avoid:**
  - Forgetting k₀ < 1 means solute rejected into liquid
  - Confusing Scheil (no solid diffusion) vs. lever rule (full equilibrium)
  - Getting the sign wrong on constitutional supercooling (m_L is negative)
  - Forgetting to convert °C to K for Arrhenius
  - Using wrong erf argument (must be x/(2√(Dt)))
- **Draw the phase diagram** for every solidification problem
- **Label all axes** on all diagrams
- **Show all work** — equation first, then substitution, then simplification
- **Work in consistent units** from the start

## Practice Problems Summary

| # | Topic | Problem | Answer |
|---|-------|---------|--------|
| 1 | Interfaces | 3% mismatch Cu-Zn precipitate; dihedral angle = 60° | Semi-coherent; γ_GB/γ_SL = 1.732 |
| 2 | Scheil | C₀ = 2 wt%, k₀ = 0.3, find C_S* at f_S = 0.9 | C_S* ≈ 3.01 wt% |
| 3 | Jackson alpha | Al: ΔH_f = 10.7 kJ/mol, T_m = 933 K | α ≈ 1.38 → rough interface |
| 4 | Constitutional supercooling | Sn-0.5wt%Bi, k₀=0.0066, m_L=-2.9, D_L=3×10⁻⁹, v=5×10⁻⁵ | G_crit ≈ 3.64×10⁶ K/m |
| 5 | Diffusion | C in Fe at 1000°C, find D and depth for C=0.6 wt% at t=1hr | D ≈ 2.94×10⁻¹¹ m²/s; x ≈ 0.387 mm |

## Further Reading
- Porter, D.A., Easterling, K.E., and Sherif, M.Y. *Phase Transformations in Metals and Alloys* (4th ed.). CRC Press, 2022. Chapters 2, 3, 4.
- ASM International. *ASM Handbook Volume 9: Metallography and Microstructures*.
- ASM International. *ASM Handbook Volume 15: Casting*.
- Kurz, W. and Fisher, D.J. *Fundamentals of Solidification*. Trans Tech Publications.
- Philibert, J. *Atom Movements: Diffusion and Mass Transport in Solids*. EDP Sciences.
- Glicksman, M.E. *Principles of Solidification*. Springer.

## Episode Metadata
- Episode: 7 of 7
- Series: The Transformation Files — MEMS 1063 Exam 2 Study Guide
- Format: Solo (Professor T)
- Runtime: ~50 min
- Chapters: 2, 3, 4 (All)
