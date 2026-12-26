---
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
episode: 7
title: "Complex Structures Cheat Sheet"
format: cheatsheet
created: "2026-03-26"
---

# Episode 7 Cheat Sheet — Complex Structures
**MEMS 1053 XRD Exam | Chapters 5, 10**

---

## BaTiO3 PEROVSKITE — STRUCTURE SUMMARY

| Property | Cubic Phase | Tetragonal Phase |
|----------|------------|------------------|
| Space group | Pm-3m | P4/mmm |
| Lattice type | cP (primitive cubic) | tP (primitive tetragonal) |
| Temp range | Above 125°C | Below 125°C |
| Parameters | a = b = c ≈ 4.00 Å | a = 3.992 Å, c = 4.036 Å |
| Systematic absences | None | None |
| Character | Paraelectric | Ferroelectric |

### Atom Positions (both phases, fractional coordinates)

| Atom | Position(s) |
|------|------------|
| Ba | (0, 0, 0) |
| Ti | (½, ½, ½) |
| O₁ | (½, ½, 0) |
| O₂ | (½, 0, ½) |
| O₃ | (0, ½, ½) |

### Structure Factor

$$F_{hkl} = f_{Ba} + f_{Ti}\,e^{i\pi(h+k+l)} + f_O\!\left[e^{i\pi(h+k)} + e^{i\pi(h+l)} + e^{i\pi(k+l)}\right]$$

### Quick Evaluation Table (cubic)

| hkl | Ti term | O bracket | F expression |
|-----|---------|-----------|--------------|
| 100 | −f_Ti | −f_O | f_Ba − f_Ti − f_O |
| 110 | +f_Ti | −f_O | f_Ba + f_Ti − f_O |
| 111 | −f_Ti | +3f_O | f_Ba − f_Ti + 3f_O |
| 200 | +f_Ti | +3f_O | f_Ba + f_Ti + 3f_O |

**Rule of thumb:** e^(iπn) = +1 if n even, −1 if n odd.

---

## TETRAGONAL d-SPACING FORMULA

$$\frac{1}{d^2} = \frac{h^2 + k^2}{a^2} + \frac{l^2}{c^2}$$

### First Two Peaks of Tetragonal BaTiO3 (Cu Kα, λ = 1.5412 Å)

| Rank | hkl | d (Å) | 2θ (°) | p | |F|² | Note |
|------|-----|-------|--------|---|-----|------|
| 1st | 001 | 4.036 | 22.0 | 2 | 625 | Largest d → lowest 2θ |
| 2nd | 100 | 3.992 | 22.3 | 4 | 625 | Split from cubic (100)/(001) |

**Intensity ratio:** I(001)/I(100) ≈ 0.51 (dominated by multiplicity ratio 2/4)

---

## FePt L1₀ ORDERED ALLOY — STRUCTURE SUMMARY

| Property | Value |
|----------|-------|
| Space group | P4/mmm |
| Structure type | L1₀ (CuAu-I type) |
| a | 3.85 Å |
| c | 3.71 Å (c < a) |
| Atoms/cell | 4 (2 Fe + 2 Pt) |

### Atom Positions

| Atom | Position 1 | Position 2 |
|------|-----------|-----------|
| Fe | (0, 0, 0) | (½, ½, 0) |
| Pt | (0, ½, ½) | (½, 0, ½) |

### Structure Factor

$$F_{hkl} = f_{Fe}\!\left[1 + e^{i\pi(h+k)}\right] + f_{Pt}\!\left[e^{i\pi(k+l)} + e^{i\pi(h+l)}\right]$$

### Reflection Classification

| Condition | F_hkl | Type | Examples |
|-----------|-------|------|----------|
| h+k = odd | **0** | **Extinct** | (100), (010), (011), (210) |
| h+k even, h+k+l even | 2f_Fe + 2f_Pt | **Fundamental** | (111), (200), (220), (311) |
| h+k even, h+k+l odd | 2f_Fe − 2f_Pt | **Superstructure** | (001), (110), (201), (112) |

### If f_Fe = f_Pt:
- Superstructure peaks **vanish** (proportional to f_A − f_B = 0)
- Surviving peaks match **FCC selection rules** (h,k,l all even or all odd)
- Ordered structure becomes **indistinguishable** from disordered FCC by conventional XRD

---

## SUPERSTRUCTURE REFLECTION CONCEPT

**Definition:** Diffraction peaks that appear ONLY because of chemical ordering — they require f_A ≠ f_B.

| Property | Fundamental Peaks | Superstructure Peaks |
|----------|------------------|---------------------|
| Intensity ∝ | (f_A + f_B)² | (f_A − f_B)² |
| Present in disordered alloy? | Yes | No |
| Relative strength | Strong | Weak |
| What they prove | Crystal exists | Crystal is ordered |

**Intensity ratio:** I_super / I_fund ≈ [(f_A − f_B)/(f_A + f_B)]²

For FePt (Z_Fe = 26, Z_Pt = 78): ratio ≈ (52/104)² = 0.25

---

## INTERSTITIAL SITE ANALYSIS (FCC)

| Site Type | Radius Ratio r/R | Count per FCC atom | Position Example |
|-----------|------------------|--------------------|------------------|
| Tetrahedral | 0.225 | 2 | (¼, ¼, ¼) |
| Octahedral | 0.414 | 1 | (½, 0, 0) |

### Polymer Superlattice (HW6 Q3)

| Quantity | Value |
|----------|-------|
| Polymer sphere diameter | 0.707 nm |
| Sphere radius R | 0.354 nm |
| FCC lattice parameter a | 1.000 nm |
| Nanoparticle radius | 0.250 nm |
| Max r for tetrahedral site | 0.080 nm → **too small** |
| Max r for octahedral site | 0.147 nm → **too small** |
| Result | Lattice must expand |
| 1 NP per formula unit in oct sites | **Rocksalt (NaCl) structure** |

---

## EXTINCTION CONDITIONS — MASTER TABLE

| Structure | Lattice | Absences | Allowed hkl |
|-----------|---------|----------|-------------|
| cP (simple cubic) | Primitive | None | All |
| cI (BCC) | Body-centered | h+k+l = odd | h+k+l even |
| cF (FCC) | Face-centered | Mixed hkl | All even or all odd |
| Diamond cubic | cF + motif | Mixed + h+k+l = 4n+2 | Unmixed, h+k+l ≠ 4n+2 |
| BaTiO3 (cP) | Primitive | None (motif varies intensity) | All (with varying |F|²) |
| FePt L1₀ | Primitive tet. | h+k = odd | h+k even |

---

## IONIC RADII → LATTICE PARAMETER (PEROVSKITE)

$$a = \sqrt{2}\,(R_A + R_X)$$

Ba-O contact along face diagonal. For BaTiO3: a = √2 × (0.136 + 0.140) = 3.90 Å (expt: 4.00 Å).

**Tolerance factor:** t = (R_A + R_X) / [√2 × (R_B + R_X)]. Ideal cubic: t = 1.

---

## EXAM QUICK-REFERENCE

**To write a multi-species structure factor:**
1. List all atom positions (u, v, w) and their species
2. Write F = Σ f_m × exp(2πi(hu_m + kv_m + lw_m))
3. Simplify using e^(inπ) = (−1)^n
4. Group terms by species
5. Evaluate for specific (hkl) to find |F|² values

**To find extinction conditions:**
- Set each species group = 0 and solve for h, k, l parity
- True absences: F = 0 regardless of f values
- Motif-dependent: F can be small but not identically zero
