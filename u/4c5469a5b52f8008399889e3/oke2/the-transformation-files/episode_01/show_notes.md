---
topic: "Interfaces — The Boundaries That Define Materials"
episode: 1
channel: oke2
series: "The Transformation Files"
feed: the-transformation-files
chapter: "3"
hw_questions: ["Q1a", "Q1b", "Q1c"]
runtime_estimate_min: 35
created: "2026-03-24"
type: show_notes
---

# The Transformation Files — Episode 1
## Interfaces — The Boundaries That Define Materials

**Chapter 3 | HW7 Q1 | ~35 minutes**

---

## Executive Summary

This episode establishes the foundational taxonomy of crystal interfaces — coherent, semi-coherent, and incoherent — and connects interface type directly to interfacial energy, nucleation kinetics, and the precipitation sequence observed in real alloy systems. The central argument is that the nucleation barrier scales as the cube of interfacial energy, which means even modest reductions in gamma (achieved by forming coherent interfaces) produce dramatic reductions in the nucleation barrier. This explains Ostwald's Rule of Stages, coherency loss during precipitate growth, and all three parts of HW7 Q1.

---

## Key Takeaways

1. **Interface type controls nucleation**: The nucleation barrier delta-G* scales as gamma-cubed. Coherent interfaces have gamma ~10–200 mJ/m²; incoherent interfaces are ~500–1000 mJ/m². The factor of ~5–50x difference in gamma becomes a factor of ~125–125,000x difference in the nucleation barrier. This is the most important quantitative insight in this episode.

2. **Ostwald's Rule of Stages is a nucleation argument, not a thermodynamics argument**: Metastable phases form first not because they are stable, but because their structural similarity to the matrix allows them to form coherent or semi-coherent interfaces with much lower gamma. The gamma-cubed term in delta-G* overwhelms the smaller driving force.

3. **Coherency is lost as precipitates grow because strain energy scales as r³**: A coherent precipitate stores volumetric elastic strain energy proportional to r³. The cost of introducing a circumferential misfit dislocation scales as r (linear). Above a critical radius r_crit, the system saves energy by nucleating dislocations. The interface transitions from coherent to semi-coherent.

4. **Semi-coherent interfaces have two energy contributions**: Chemical (unlike-neighbor bonds, present in all interface types) and structural (dislocation core energies and strain fields). The structural contribution scales as delta/b — higher misfit means more dislocations per unit area means higher energy.

5. **Engineering alloys exploit interface type deliberately**: Nickel superalloys are designed with gamma-prime lattice parameter mismatch delta < 0.3% so precipitates remain coherent to large sizes, maximizing the coherency strengthening contribution at high temperature. Al-Cu precipitation heat treatment exploits the GP zone / theta-double-prime / theta-prime / theta sequence for peak-aged strength.

---

## Concepts Explained

### Coherent Interface
A boundary between two crystalline phases with perfect lattice registry — every atom on one side corresponds to an atom on the other. Crystal planes are continuous across the interface. The interfacial energy has only a chemical contribution (unlike-neighbor bonds). Typical energy: 10–200 mJ/m². The coherency is maintained by elastic strain distributed through the adjacent lattice.

**Examples:** GP zones in Al-Cu, gamma-prime in Ni superalloys (early stage), thin Al2O3 films on Al (early oxidation), martensite lath boundaries (early stage)

### Semi-Coherent Interface
A boundary with partial lattice registry maintained through a periodic network of misfit dislocations. Between dislocations, the lattice is locally coherent. At dislocation cores, registry is broken. Energy has chemical + structural contributions. Dislocation spacing D = b/delta. Typical energy: 200–500 mJ/m².

**Examples:** theta-prime in Al-Cu (>~10 nm), gamma-prime after extended aging in Ni superalloys, carbides in tempered martensite, pearlite colony boundaries

### Incoherent Interface
A boundary with no crystallographic registry. Structurally disordered transition zone. Both chemical and high structural energy contributions. Isotropic (no preferred orientation relationship). Typical energy: 500–1000 mJ/m².

**Examples:** equilibrium theta (Al2Cu), slag inclusions in steel, high-angle grain boundaries in polycrystalline Al, graphite flakes in gray cast iron

### Misfit Parameter (delta)
delta = (d_beta - d_alpha) / d_alpha. Dimensionless. Fractional difference in interplanar spacing between precipitate and matrix. Controls dislocation spacing (D = b/delta) and rate of coherency strain energy accumulation.

### Ostwald's Rule of Stages
The least thermodynamically stable phase (closest free energy to the parent) forms first during a precipitation reaction. Reason: structural similarity to the matrix → coherent or semi-coherent interface → low gamma → nucleation barrier delta-G* ∝ gamma³ is dramatically smaller.

### Nucleation Barrier (delta-G*)
delta-G* = (16/3) * pi * gamma³ / (delta-Gv)². Activation energy for forming a critical nucleus. Scales as gamma cubed. Lower interfacial energy → exponentially faster nucleation rate ∝ exp(-delta-G*/kT).

### Critical Radius for Coherency Loss (r_crit)
The precipitate size at which total elastic coherency strain energy (∝ r³) equals the energy cost of introducing the first circumferential misfit dislocation (∝ r). Above r_crit, coherency is lost and the interface becomes semi-coherent. Smaller delta → larger r_crit.

### Coherency Strain Energy
Elastic strain energy stored in the matrix surrounding a coherent precipitate due to the lattice mismatch accommodated elastically. Scales as precipitate volume (∝ r³). Drives coherency loss at large precipitate sizes.

---

## Equations Reference

| Equation | Expression | What It Tells You |
|----------|-----------|-------------------|
| Misfit parameter | delta = (d_beta - d_alpha) / d_alpha | Fractional lattice mismatch |
| Dislocation spacing | D = b / delta | Spacing between misfit dislocations; higher mismatch → closer dislocations |
| Semi-coherent energy | gamma_semi = gamma_chem + gamma_struct | Two contributions; structural ∝ delta/b |
| Nucleation barrier | delta-G* = (16pi/3) * gamma³ / (delta-Gv)² | Scales as gamma³ — the key scaling relationship |
| Coherency loss | E_strain ∝ r³, E_disloc ∝ r → critical r_crit | Geometric argument, not a closed-form equation |

---

## HW7 Q1 Answer Summary

**Q1(a) [6 pts]:** Ostwald's Rule of Stages. Metastable beta-prime has crystal structure similar to alpha matrix → coherent/semi-coherent interface → low gamma. Nucleation barrier delta-G* ∝ gamma³, so lower gamma wins even with smaller driving force delta-Gv. Beta-prime nucleates orders of magnitude faster than stable beta.

**Q1(b) [3 pts]:** Coherency strain energy scales as r³ (volume). Cost of introducing misfit dislocation scales as r (linear). At r_crit these are equal. Above r_crit, the system lowers energy by nucleating dislocations → interface becomes semi-coherent. Smaller delta → larger r_crit.

**Q1(c) [3 pts]:** Coherent: perfect registry, no structural dislocations, strain distributed in adjacent volume, gamma = gamma_chem only, 10–200 mJ/m². Semi-coherent: periodic dislocation array spaced D = b/delta, strain localized at dislocation cores, gamma = gamma_chem + gamma_struct where gamma_struct ∝ delta/b, 200–500 mJ/m².

---

## Further Reading

| Resource | Notes |
|----------|-------|
| Porter, Easterling & Sherif — *Phase Transformations in Metals and Alloys*, Ch. 3 | Primary reference. Read before exam. |
| DoITPoMS Cambridge — Precipitation Strengthening | URL: https://www.doitpoms.ac.uk/tlplib/precipitation_strenghtening/index.php — **UNVERIFIED: confirm before use** |
| MIT OpenCourseWare 3.40J (or equivalent) | URL: https://ocw.mit.edu — **UNVERIFIED: search for current course number** |
| ASM Handbook Vol. 9 — Metallography and Microstructures | TEM micrographs of all interface types discussed |
