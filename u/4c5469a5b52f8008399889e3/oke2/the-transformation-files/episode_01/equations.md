---
topic: "Interfaces — The Boundaries That Define Materials"
episode: 1
channel: oke2
series: "The Transformation Files"
type: equations_reference
created: "2026-03-24"
---

# Equations Reference: Episode 1 — Interfaces

---

## Equation 1: Misfit Parameter

### Name
Misfit parameter (lattice mismatch)

### LaTeX
$$\delta = \frac{d_\beta - d_\alpha}{d_\alpha}$$

### Plain-Text Spoken Version
"delta equals d-sub-beta minus d-sub-alpha, all divided by d-sub-alpha"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| delta (δ) | Misfit parameter | Dimensionless | Fractional difference in interplanar spacing between the precipitate phase and the matrix phase; positive means precipitate spacing is larger |
| d_beta (d_β) | Precipitate interplanar spacing | m, nm, or Å | The spacing between atomic planes in the beta precipitate phase, measured in the direction of interest (perpendicular to the interface) |
| d_alpha (d_α) | Matrix interplanar spacing | m, nm, or Å | The spacing between atomic planes in the alpha matrix phase, measured in the same direction; must use same units as d_beta |

### Notes
- Delta is positive when the precipitate is larger than the matrix (precipitate would be compressed at a coherent interface)
- Delta is negative when the precipitate is smaller than the matrix (precipitate would be stretched)
- The sign determines whether the surrounding matrix is in tension or compression at a coherent interface
- This equation is evaluated for the planes parallel to the interface, not any plane
- Typical values: delta < 0.003 (0.3%) for highly engineered systems like Ni superalloys; delta ~ 0.01–0.05 (1–5%) for systems with significant mismatch

---

## Equation 2: Misfit Dislocation Spacing

### Name
Misfit dislocation spacing (Frank's rule for semi-coherent interfaces)

### LaTeX
$$D = \frac{b}{\delta}$$

### Plain-Text Spoken Version
"D equals b divided by delta"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| D | Misfit dislocation spacing | m or nm | The average distance between adjacent misfit dislocations in the dislocation array at the semi-coherent interface; inversely proportional to mismatch |
| b | Burgers vector magnitude | m or nm | The magnitude of the Burgers vector of the misfit dislocation; represents the unit slip distance; for FCC metals, b = a/√2 where a is the lattice parameter |
| delta (δ) | Misfit parameter | Dimensionless | From Equation 1; the fractional lattice spacing mismatch |

### Notes
- Derivation: to accommodate one Burgers vector of misfit per dislocation, and the cumulative misfit over a length D is delta * D, setting delta * D = b gives D = b/delta
- Higher mismatch (larger delta) → smaller D → more dislocations per unit length → higher structural contribution to interfacial energy
- Very small delta → very large D → the interface looks nearly coherent (dislocations spaced far apart)
- This is a one-dimensional expression; for a real two-dimensional interface, two sets of dislocations are needed for a complete misfit accommodation in two directions

---

## Equation 3: Semi-Coherent Interfacial Energy

### Name
Semi-coherent interfacial energy decomposition

### LaTeX
$$\gamma_\text{semi} = \gamma_\text{chemical} + \gamma_\text{structural}$$

where the structural contribution scales as:

$$\gamma_\text{structural} \propto \frac{1}{D} = \frac{\delta}{b}$$

### Plain-Text Spoken Version
"gamma-sub-semi equals gamma-sub-chemical plus gamma-sub-structural, where gamma-sub-structural is proportional to delta divided by b"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| gamma_semi (γ_semi) | Semi-coherent interfacial energy | J/m² or mJ/m² | Total energy per unit area of a semi-coherent interface; ranges 200–500 mJ/m² |
| gamma_chemical (γ_chem) | Chemical contribution to interfacial energy | J/m² or mJ/m² | Energy arising from unlike-neighbor bonds at the boundary; present in all interface types; depends on the bond energy difference between like and unlike neighbors |
| gamma_structural (γ_struct) | Structural contribution to interfacial energy | J/m² or mJ/m² | Energy arising from the elastic strain fields and core energies of the misfit dislocations; proportional to dislocation density (1/D = delta/b) |
| delta (δ) | Misfit parameter | Dimensionless | Controls the dislocation density and therefore gamma_structural |
| b | Burgers vector magnitude | m or nm | Controls the dislocation density denominator |

### Notes
- For a coherent interface: gamma_structural = 0; gamma = gamma_chemical only
- For an incoherent interface: both gamma_chemical and gamma_structural are maximized; there is no periodic dislocation structure, just complete disorder
- The structural contribution increases with increasing misfit and saturates when delta becomes large enough that the interface becomes fully incoherent
- The functional form of gamma_structural from dislocation theory (Read-Shockley approach) is: gamma_struct ∝ (G * b / 4 * pi * (1-nu)) * (1/D) * (A - ln(1/D)), where G is shear modulus and nu is Poisson's ratio — but the proportional form gamma_struct ∝ delta/b captures the essential physics for exam purposes

---

## Equation 4: Classical Nucleation Barrier

### Name
Homogeneous nucleation activation energy (classical nucleation theory, spherical nucleus)

### LaTeX
$$\Delta G^* = \frac{16}{3} \pi \frac{\gamma^3}{(\Delta G_v)^2}$$

### Plain-Text Spoken Version
"delta-G-star equals sixteen-thirds times pi times gamma-cubed, divided by delta-G-sub-v squared"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| ΔG* | Nucleation activation energy | J | The height of the free energy barrier that must be overcome to form a stable (critical) nucleus; lower values mean faster nucleation |
| 16/3 * pi | Geometric prefactor | Dimensionless | ≈ 16.76; arises from integrating the competition between volumetric free energy gain and surface energy cost for a sphere; specific to spherical nucleus assumption |
| gamma (γ) | Interfacial energy | J/m² | Energy per unit area of the nucleus-matrix interface; appears CUBED — this is the critical scaling relationship |
| ΔG_v | Volumetric free energy driving force | J/m³ | Free energy difference per unit volume between the parent phase and the nucleus; negative for a thermodynamically favorable phase; appears squared in the denominator |

### Notes
- Derivation: total free energy change for forming a spherical nucleus of radius r is delta-G(r) = (4/3)pi*r³ * delta-Gv + 4*pi*r² * gamma. Setting d(delta-G)/dr = 0 gives the critical radius r* = -2*gamma/delta-Gv, and substituting back gives delta-G* = (16/3)*pi*gamma³/(delta-Gv)²
- The gamma³ scaling is the key physical insight: halving gamma reduces delta-G* by a factor of 8
- The nucleation rate J ∝ exp(-delta-G*/kT); reducing delta-G* by a factor of 8 increases J by exp(8*delta-G*/kT) — an exponential speedup
- This is why coherent interfaces (low gamma) produce profuse nucleation: the reduction in gamma dramatically lowers delta-G*
- This expression is for homogeneous nucleation; heterogeneous nucleation at grain boundaries, dislocations, or free surfaces has a lower effective delta-G* by a factor f(theta) ≤ 1

---

## Equation 5: Critical Radius for Coherency Loss (Conceptual Scaling)

### Name
Critical radius for coherency loss

### LaTeX
The coherency strain energy for a spherical precipitate of radius r and misfit delta in a matrix with shear modulus G:

$$E_\text{coherency} \approx \frac{8}{3} \pi G \delta^2 r^3 \cdot f$$

The energy cost of introducing a circular misfit dislocation loop of radius r:

$$E_\text{dislocation} \approx \frac{G b^2}{2(1-\nu)} \cdot 2\pi r \cdot \ln\left(\frac{r}{b}\right)$$

Coherency is lost when E_coherency > E_dislocation; the critical radius r_crit satisfies E_coherency(r_crit) = E_dislocation(r_crit).

### Plain-Text Spoken Version
"The coherency strain energy scales as G times delta-squared times r-cubed. The dislocation energy scales as G times b-squared times r (linear in r). Coherency is lost at the critical radius where these two are equal."

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| r | Precipitate radius | m or nm | Radius of the spherical coherent precipitate |
| r_crit | Critical radius for coherency loss | m or nm | The precipitate radius above which it is energetically favorable to nucleate misfit dislocations and transition to a semi-coherent interface |
| G | Shear modulus of matrix | Pa | Elastic stiffness of the matrix; determines how much strain energy is stored per unit misfit |
| delta (δ) | Misfit parameter | Dimensionless | From Equation 1; higher mismatch → faster accumulation of coherency strain energy → smaller r_crit |
| b | Burgers vector magnitude | m or nm | Sets the energy scale of the dislocation; appears in the linear dislocation energy term |
| nu (ν) | Poisson's ratio | Dimensionless | Elastic constant of the matrix; typically 0.3 for metals |
| f | Eshelby factor | Dimensionless | A geometric factor depending on precipitate shape and elastic anisotropy |

### Notes
- The key physical insight does not require the exact prefactors: E_coherency ∝ r³ and E_dislocation ∝ r (linear). Because r³ grows faster than r, there is always a crossover radius r_crit
- Smaller delta → E_coherency grows more slowly (delta² prefactor) → r_crit is larger → precipitates can stay coherent to larger sizes
- This is why Ni superalloy compositions are tuned for minimum delta: r_crit is maximized, coherency is preserved to large precipitate sizes, and coherency strengthening is maximized
- No closed-form expression for r_crit in the general case; it must be evaluated numerically for a given alloy system
- For exam purposes: know the scaling argument (r³ vs. r), the physical consequence (coherency loss above r_crit), and the effect of delta on r_crit

---

## Summary: Equations and Their Exam Relevance

| Equation | Exam Use Case |
|----------|---------------|
| delta = (d_beta - d_alpha) / d_alpha | Calculate or estimate misfit from lattice parameters; step 1 in any interface problem |
| D = b / delta | Calculate dislocation spacing; qualitatively assess structural energy contribution |
| gamma_semi = gamma_chem + gamma_struct | Explain why semi-coherent has higher energy than coherent; Q1(c) answer foundation |
| delta-G* = (16pi/3) * gamma³ / (delta-Gv)² | Core equation for Q1(a): why metastable phase nucleates first (Ostwald's Rule of Stages) |
| E_coherency ∝ r³ vs E_dislocation ∝ r | Core scaling argument for Q1(b): why coherency is lost as precipitate grows |
