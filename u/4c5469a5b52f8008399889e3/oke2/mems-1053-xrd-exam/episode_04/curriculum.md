---
topic: "The Structure Factor — What Controls Whether a Peak Exists"
episode: 4
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
feed: mems-1053-xrd-exam
chapter: "4-5"
hw_questions: ["Q2a", "Q2b", "Q2c"]
bloom_levels: ["Remember", "Understand", "Apply", "Analyze"]
prerequisites:
  - "Bragg's Law and d-spacing calculations (Episode 2)"
  - "Miller index notation and cubic crystal systems (Episode 3)"
  - "Complex number arithmetic (magnitude, conjugate, Euler's formula)"
  - "Indexing cubic powder patterns — N = h^2+k^2+l^2 method (Episode 3)"
  - "14 Bravais lattices and the distinction between lattice and basis"
created: "2026-03-26"
---

# Curriculum: Episode 4 — The Structure Factor — What Controls Whether a Peak Exists

## Learning Objectives

By the end of this episode, the listener will be able to:

| # | Objective | Bloom Level |
|---|-----------|-------------|
| LO1 | Define the atomic scattering factor f, explain its dependence on Z and sin(theta)/lambda, and look up values from tabulated data | Remember / Understand |
| LO2 | Derive the structure factor F_hkl from first principles for an arbitrary unit cell and express it in both exponential and trigonometric form | Understand / Apply |
| LO3 | Calculate |F_hkl|^2 from F = a + ib and explain why intensity is proportional to |F|^2 | Apply |
| LO4 | Derive the selection rules (systematic absences) for cP, cI, cF, and diamond cubic structures directly from the structure factor | Analyze |
| LO5 | Compute F_hkl and |F|^2 for real multi-atom structures: Al (cF), Ta (cI), GaAs (zinc-blende), CaF2 (fluorite) | Apply / Analyze |
| LO6 | Explain the NaCl vs KCl extinction paradox and connect it to nearly-equal scattering factors | Analyze |
| LO7 | Work through all parts of HW6 Q2 and Study Problem 5 from scratch | Apply |

---

## Episode Arc

| Part | Title | Time (approx.) | Content |
|------|-------|----------------|---------|
| 1 | Cold Open + Hook | 0:00 – 2:30 | Why some peaks vanish — the hidden hand of the structure factor |
| 2 | Atomic Scattering Factor | 2:30 – 8:00 | Definition of f, Z-dependence, angular falloff, tabulated values |
| 3 | Structure Factor Derivation | 8:00 – 18:00 | F_hkl summation, exponential and trigonometric forms, |F|^2, the e^(n*pi*i) identity |
| 4 | Selection Rules | 18:00 – 28:00 | Systematic absences for cP, cI (BCC), cF (FCC), diamond cubic — full derivation of each |
| 5 | Exam Corner — HW6 Q2 | 28:00 – 38:00 | Al, Ta, GaAs, CaF2 structure factors; Study Problem 5 NaCl vs KCl |
| 6 | Summary + Outro | 38:00 – 40:00 | Recap of all LOs, preview of Episode 5 |

---

## Skill Progression

```
RECALL atomic scattering factor definition and Z-dependence
  → DERIVE structure factor F_hkl from atom positions
    → EVALUATE exponential terms using e^(n*pi*i) = (-1)^n
      → DETERMINE systematic absence conditions for each Bravais lattice
        → CALCULATE |F|^2 for real crystal structures (Al, Ta, GaAs, CaF2)
          → EXPLAIN why KCl appears simple cubic while NaCl does not
            → SOLVE HW6 Q2 and Study Problem 5 completely
```

---

## Key Equations Introduced

| Equation | Purpose |
|----------|---------|
| f = Z at sin(theta)/lambda = 0 | Forward-scattering limit of atomic scattering factor |
| F_hkl = sum_m f_m * exp(2*pi*i*(h*u_m + k*v_m + l*w_m)) | Structure factor definition |
| F = sum f_m [cos(2pi(hu+kv+lw)) + i*sin(2pi(hu+kv+lw))] | Trigonometric form |
| \|F\|^2 = a^2 + b^2 = F * F* | Intensity proportionality |
| e^(n*pi*i) = (-1)^n | Key identity for simplifying structure factor |

---

## HW6 Q2 Coverage Map

| Sub-part | Structure | Key Result | Points |
|----------|-----------|------------|--------|
| Q2a | Al (cF) | F = 4f_Al (unmixed); 0 (mixed) | Structure factor derivation |
| Q2a | Ta (cI) | F = 2f_Ta (h+k+l even); 0 (odd) | Structure factor derivation |
| Q2a | GaAs (zinc-blende) | F = (f_Ga + f_As * e^(i*pi*(h+k+l)/2)) * FCC factor | Two-species derivation |
| Q2a | CaF2 (fluorite) | F = FCC_Ca + 8-fluorine contribution | Multi-sublattice |
| Q2b | All | \|F\|^2 for N = h^2+k^2+l^2 up to 12 | Numerical evaluation |
| Q2c | All | Algebraic rules for forbidden reflections | Selection rules |

---

## Study Problem 5 Coverage

| Aspect | NaCl | KCl |
|--------|------|-----|
| Cation Z_eff | Na+: 10 electrons | K+: 18 electrons |
| Anion Z_eff | Cl-: 18 electrons | Cl-: 18 electrons |
| f_cation vs f_anion | Very different | Nearly equal |
| All-odd hkl peaks | Present (weak) | Absent (appear extinct) |
| Apparent lattice | FCC (NaCl type, a ~ 5.64 A) | Simple cubic (a ~ 3.15 A) |
