---
topic: "Interfaces — The Boundaries That Define Materials"
episode: 1
channel: oke2
series: "The Transformation Files"
type: cheatsheet
created: "2026-03-24"
---

# Cheatsheet: Episode 1 — Interfaces

---

## Key Terms — One-Line Definitions

| Term | Definition |
|------|-----------|
| **Coherent interface** | Boundary with perfect lattice registry; crystal planes continuous across; only chemical energy contribution; ~10–200 mJ/m² |
| **Semi-coherent interface** | Boundary with partial registry via periodic misfit dislocation network; chemical + structural energy; ~200–500 mJ/m² |
| **Incoherent interface** | Boundary with no crystallographic registry; disordered; chemical + high structural energy; ~500–1000 mJ/m² |
| **Misfit parameter (delta)** | delta = (d_beta − d_alpha) / d_alpha; dimensionless fraction of lattice spacing difference between precipitate and matrix |
| **Misfit dislocation** | Edge dislocation at a semi-coherent interface that accommodates lattice mismatch that can no longer be elastically sustained |
| **Interfacial energy (gamma)** | Energy per unit area of a boundary [J/m² or mJ/m²]; determines height of nucleation barrier |
| **Coherency strain energy** | Elastic strain energy stored in the matrix surrounding a coherent precipitate due to constrained misfit; scales as r³ |
| **Ostwald's Rule of Stages** | The least stable (most matrix-like) phase forms first because it has the lowest interfacial energy and therefore the lowest nucleation barrier |
| **Metastable phase** | Phase not at global thermodynamic equilibrium; lower free energy than parent but higher than stable phase; kinetically trapped |
| **Critical radius (r_crit)** | Precipitate radius above which elastic strain energy exceeds cost of introducing misfit dislocations; coherency is lost above this size |
| **Nucleation barrier (delta-G*)** | Activation energy for forming a critical nucleus; delta-G* = (16pi/3) * gamma³ / (delta-Gv)²; scales as gamma³ |
| **Dislocation spacing (D)** | D = b / delta; spacing between adjacent misfit dislocations at a semi-coherent interface |

---

## Equations Reference

### 1. Misfit Parameter

```
delta = (d_beta - d_alpha) / d_alpha
```

| Symbol | Meaning | Units |
|--------|---------|-------|
| delta | Misfit parameter (dimensionless) | — |
| d_beta | Interplanar spacing of precipitate phase | m, nm, or Å |
| d_alpha | Interplanar spacing of matrix phase | m, nm, or Å |

**Key fact:** Positive delta → precipitate lattice spacing is larger than matrix.

---

### 2. Misfit Dislocation Spacing

```
D = b / delta
```

| Symbol | Meaning | Units |
|--------|---------|-------|
| D | Spacing between misfit dislocations | m or nm |
| b | Burgers vector magnitude of misfit dislocation | m or nm |
| delta | Misfit parameter | dimensionless |

**Key fact:** Higher mismatch (larger delta) → closer dislocations (smaller D) → higher structural energy.

---

### 3. Semi-Coherent Interfacial Energy

```
gamma_semi = gamma_chemical + gamma_structural
```

| Symbol | Meaning |
|--------|---------|
| gamma_semi | Total semi-coherent interfacial energy [mJ/m²] |
| gamma_chemical | Chemical contribution: unlike-neighbor bonds; present in all interface types |
| gamma_structural | Structural contribution: dislocation core and strain field energy; ∝ delta/b |

---

### 4. Nucleation Barrier

```
delta-G* = (16/3) * pi * gamma³ / (delta-Gv)²
```

| Symbol | Meaning | Units |
|--------|---------|-------|
| delta-G* | Nucleation activation energy | J |
| 16pi/3 | Geometric prefactor for spherical nucleus | ≈ 16.76 (dimensionless) |
| gamma | Interfacial energy | J/m² |
| delta-Gv | Volumetric free energy driving force (negative for favorable phase) | J/m³ |

**Key fact:** gamma is CUBED. Halving gamma reduces delta-G* by 8x. This is why coherent interfaces enable much faster nucleation.

---

### 5. Coherency Loss (Conceptual)

```
E_coherency_strain ~ C * delta² * G * r³   (scales as r³)
E_dislocation ~ A * G * b * r              (scales as r, linear)

Coherency lost when E_coherency_strain > E_dislocation
→ occurs at r_crit
```

| Symbol | Meaning |
|--------|---------|
| r | Precipitate radius |
| r_crit | Critical radius above which coherency is lost |
| G | Shear modulus of matrix |
| delta | Misfit parameter |
| b | Burgers vector |

**Key fact:** Smaller delta → larger r_crit → precipitates can stay coherent longer.

---

## Interface Type Comparison Table

| Property | Coherent | Semi-Coherent | Incoherent |
|----------|----------|---------------|------------|
| Lattice registry | Perfect | Partial (between dislocations) | None |
| Structural defects at boundary | None | Misfit dislocation network | Full disorder |
| Strain location | Distributed in adjacent volume | Localized at dislocation cores | None in adjacent volume |
| Energy contributions | Chemical only | Chemical + Structural | Chemical + Structural (max) |
| Gamma range | 10–200 mJ/m² | 200–500 mJ/m² | 500–1000 mJ/m² |
| Nucleation barrier | Lowest | Intermediate | Highest |
| Anisotropy | Yes | Yes | No (isotropic) |
| Example | GP zones in Al-Cu | theta-prime in Al-Cu | theta (Al2Cu) in Al-Cu |

---

## HW7 Q1 Answer Summary

### Q1(a) [6 pts] — Why does metastable beta-prime form first?

**Answer:** Ostwald's Rule of Stages. Metastable beta-prime is structurally similar to the alpha matrix → can form coherent/semi-coherent interface → lower gamma. Nucleation barrier delta-G* ∝ gamma³. Even with smaller driving force delta-Gv, the much lower gamma³ gives beta-prime a dramatically lower delta-G* → faster nucleation. Beta-prime forms first.

**Key equation:** delta-G* = (16pi/3) * gamma³ / (delta-Gv)²

---

### Q1(b) [3 pts] — Why does coherency convert to semi-coherent as precipitate grows?

**Answer:** Elastic coherency strain energy scales as r³ (volume). Energy cost of introducing misfit dislocation scales as r (linear). At small r, dislocation cost exceeds strain energy savings — coherency maintained. As r grows, r³ term dominates. At r_crit, total strain energy equals dislocation cost. Above r_crit, system lowers energy by nucleating misfit dislocations → interface becomes semi-coherent.

**Key scaling:** E_strain ∝ r³ vs. E_dislocation ∝ r

---

### Q1(c) [3 pts] — Compare coherent vs. semi-coherent structure and energy

| Aspect | Coherent | Semi-Coherent |
|--------|----------|---------------|
| Atomic structure | Perfect lattice registry across boundary | Periodic dislocation array; locally coherent patches between dislocations |
| Dislocation content | Zero | Misfit dislocations spaced D = b/delta |
| Strain distribution | Elastic strain distributed through adjacent lattice | Strain localized at dislocation cores |
| Energy formula | gamma = gamma_chem | gamma = gamma_chem + gamma_struct (gamma_struct ∝ delta/b) |
| Energy range | 10–200 mJ/m² | 200–500 mJ/m² |

---

## Precipitation Sequence in Al-Cu (Ostwald's Rule in Action)

```
Supersaturated alpha-Al
    → GP zones (coherent, Cu discs on {100})           [lowest gamma, forms first]
    → theta-double-prime (coherent, tetragonal plates)
    → theta-prime (semi-coherent)
    → theta / Al2Cu (incoherent, equilibrium)           [highest gamma, forms last]

Each step: increasing thermodynamic stability, increasing interfacial energy,
           increasing nucleation barrier, later appearance during aging
```
