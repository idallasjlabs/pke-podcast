---
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
episode: 7
title: "Complex Structures — Perovskites, Ordered Alloys, and Superlattices"
format: show_notes
agent: Athena
created: "2026-03-26"
---

# Episode 7 Show Notes
## Complex Structures — Perovskites, Ordered Alloys, and Superlattices
**Series:** X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide
**Chapters:** 5, 10 | **Runtime:** ~40 min | **Date:** 2026-03-26

---

## Episode Summary

This episode extends the structure factor formalism to multi-species crystal structures: BaTiO3 perovskite (cubic and tetragonal phases), FePt L1₀ ordered alloy with superstructure reflections, and polymer-nanoparticle superlattices with interstitial site analysis. Every structure factor is derived term by term, extinction conditions are identified, and relative intensities are calculated including multiplicity and LP corrections. HW7 Q2 and Q3 are worked in full.

---

## Core Equations

### Equation 1 — BaTiO3 Cubic Structure Factor

$$F_{hkl} = f_{Ba} + f_{Ti} e^{i\pi(h+k+l)} + f_O \left[ e^{i\pi(h+k)} + e^{i\pi(h+l)} + e^{i\pi(k+l)} \right]$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| F_hkl | Structure factor for reflection (hkl) | electron units |
| f_Ba, f_Ti, f_O | Atomic scattering factors for Ba, Ti, O | electrons |
| h, k, l | Miller indices | dimensionless |

**Key result:** No systematic absences (primitive cubic lattice), but motif causes strong intensity variation.

---

### Equation 2 — Tetragonal d-Spacing

$$\frac{1}{d^2} = \frac{h^2 + k^2}{a^2} + \frac{l^2}{c^2}$$

| Symbol | Definition | Units |
|--------|-----------|-------|
| d | Interplanar spacing | Å or nm |
| a, c | Tetragonal lattice parameters | Å or nm |
| h, k, l | Miller indices | dimensionless |

**Applied to BaTiO3:** a = 3.992 Å, c = 4.036 Å → first peak (001) at 2θ = 22.0°, second peak (100) at 2θ = 22.3°.

---

### Equation 3 — FePt L1₀ Structure Factor

$$F_{hkl} = f_{Fe}\left[1 + e^{i\pi(h+k)}\right] + f_{Pt}\left[e^{i\pi(k+l)} + e^{i\pi(h+l)}\right]$$

| Condition | F_hkl | Reflection Type |
|-----------|-------|-----------------|
| h+k odd | 0 | Extinct |
| h+k even, h+k+l even | 2f_Fe + 2f_Pt | Fundamental |
| h+k even, h+k+l odd | 2f_Fe − 2f_Pt | Superstructure |

---

### Equation 4 — Relative Intensity Ratio

$$\frac{I_1}{I_2} = \frac{|F_1|^2 \cdot p_1 \cdot LP_1}{|F_2|^2 \cdot p_2 \cdot LP_2}$$

**Applied to tetragonal BaTiO3:** I(001)/I(100) ≈ 0.51 (controlled by multiplicity: p₀₀₁ = 2, p₁₀₀ = 4).

---

### Equation 5 — Goldschmidt Tolerance Factor

$$t = \frac{R_A + R_X}{\sqrt{2}(R_B + R_X)}$$

| Symbol | Definition |
|--------|-----------|
| R_A | Radius of A-site cation (Ba²⁺) |
| R_B | Radius of B-site cation (Ti⁴⁺) |
| R_X | Radius of anion (O²⁻) |
| t | Tolerance factor (ideal cubic: t = 1) |

---

### Equation 6 — Interstitial Site Radius Ratios

| Site Type | r/R Ratio | Max Nanoparticle Radius (R = 0.354 nm) |
|-----------|-----------|----------------------------------------|
| Tetrahedral | 0.225 | 0.080 nm |
| Octahedral | 0.414 | 0.147 nm |

Nanoparticle radius = 0.25 nm → too large for either site → lattice expansion required.

---

## Worked Homework Problems

### HW7 Q2 — BaTiO3 Perovskite

| Part | Problem | Result |
|------|---------|--------|
| (a) | Structure factor for cubic BaTiO3; systematic absences? | F derived with 5 atoms; no systematic absences from cP lattice |
| (b) | First two 2θ values for tetragonal phase, Cu Kα | (001): 22.0°; (100): 22.3° |
| (c) | Relative intensity I(001)/I(100) | ≈ 0.51 (multiplicity-dominated) |
| (d) | Estimate a from ionic radii | a = √2 × (R_Ba + R_O) = 3.90 Å vs. experimental 4.00 Å |

### HW7 Q3 — FePt L1₀ Ordered Alloy

| Part | Problem | Result |
|------|---------|--------|
| (a) | Structure factor for L1₀ FePt | F = f_Fe[1 + e^(iπ(h+k))] + f_Pt[e^(iπ(k+l)) + e^(iπ(h+l))] |
| (b) | Extinction conditions | Absent when h+k = odd |
| (c) | What if f_Fe = f_Pt? | Superstructure peaks vanish; pattern matches disordered FCC |

### Study Problem iv — FePt Reflection Classification

| Type | Condition | Examples |
|------|-----------|----------|
| Fundamental | h+k even, h+k+l even | (111), (200), (220), (311) |
| Superstructure | h+k even, h+k+l odd | (001), (110), (201), (112) |
| Absent | h+k odd | (100), (010), (011), (210) |

---

## Real-World Applications

1. **BaTiO3 capacitors** — Cubic-to-tetragonal phase transition detected by XRD peak splitting; ferroelectric phase used in multilayer ceramic capacitors (MLCCs)
2. **FePt thin films for HAMR** — L1₀ ordering confirmed by superstructure reflections; critical for heat-assisted magnetic recording in next-gen hard disk drives
3. **Gold nanoparticle superlattices** — Self-assembled FCC or BCC arrangements characterized by small-angle XRD for photonic and catalytic applications
4. **Pharmaceutical cocrystals** — New crystal structures with two molecular species identified by appearance of new diffraction peaks distinct from either pure component

---

## Key Takeaways

1. Multi-species crystals need full structure factors with different f values per atom type — cannot factor out a single f
2. Primitive cubic lattice → no systematic absences, but motif causes intensity variation
3. Tetragonal distortion splits cubic peaks: use 1/d² = (h²+k²)/a² + l²/c²
4. Superstructure reflections ∝ (f_A − f_B)² vanish when f_A = f_B → ordering invisible
5. Interstitial site capacity: r_tet/R = 0.225, r_oct/R = 0.414; oversized guests expand the lattice

---

## Connections to Previous Episodes

| Episode | Topic | Connection |
|---------|-------|------------|
| 4 | Structure Factor Basics | Extended from single-species to multi-species motifs |
| 4 | NaCl vs KCl | Same f_A ≈ f_B concept explains KCl looking simple cubic |
| 5 | Multiplicity and LP | Applied to tetragonal BaTiO3 intensity ratio |
| 2 | Bragg's Law | Used with tetragonal d-spacing to find 2θ values |

---

## Study Resources

- **Cullity & Stock** — Chapter 5 (structure factor for complex crystals), Chapter 10 (powder methods)
- **DeGraef & McHenry** — Chapters 11-12 (diffraction from multi-atom bases)
- **Appendix 3** — Atomic scattering factor tables (needed for numerical F calculations)
