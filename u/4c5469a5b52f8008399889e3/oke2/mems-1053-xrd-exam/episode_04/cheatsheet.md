---
topic: "The Structure Factor — What Controls Whether a Peak Exists"
episode: 4
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
type: cheatsheet
created: "2026-03-26"
---

# Cheatsheet: Episode 4 — The Structure Factor

---

## Key Terms — One-Line Definitions

| Term | Definition |
|------|-----------|
| **Atomic scattering factor (f)** | Ratio of X-ray amplitude scattered by one atom to that scattered by one electron; f = Z at sin(theta)/lambda = 0; decreases with angle |
| **Structure factor (F_hkl)** | Complex-valued sum of scattered waves from all atoms in the unit cell for reflection (hkl); intensity proportional to \|F\|^2 |
| **Systematic absence** | A reflection for which F_hkl = 0 exactly due to crystal symmetry; the peak is completely missing |
| **Selection rule** | Algebraic condition on h,k,l that determines whether a reflection is allowed or forbidden |
| **Extinction condition** | The condition under which F = 0; the complement of the selection rule |
| **Constructive interference** | Waves add in phase; F is large; peak is strong |
| **Destructive interference** | Waves cancel; if complete, F = 0 and peak is absent |
| **Motif (basis)** | Set of atoms associated with each lattice point; crystal = lattice + motif |
| **Bravais lattice** | One of 14 translational symmetry types; centering determines systematic absences |

---

## Master Equations

### Structure Factor

```
F_hkl = SUM_m  f_m * exp(2*pi*i*(h*u_m + k*v_m + l*w_m))
```

### Trigonometric Form

```
F = SUM_m  f_m * [cos(2*pi*(hu+kv+lw)) + i*sin(2*pi*(hu+kv+lw))]
F = a + ib
```

### Intensity

```
|F|^2 = a^2 + b^2 = F * F*_conjugate
I_hkl  proportional to  |F_hkl|^2
```

### Key Identity

```
e^(n*pi*i) = (-1)^n     (n integer)

n even  -->  +1
n odd   -->  -1
```

---

## Selection Rules Table

| Lattice | Symbol | Atom Positions | F (allowed) | F (forbidden) | Selection Rule | First Allowed N |
|---------|--------|---------------|-------------|---------------|---------------|-----------------|
| Simple cubic | cP | (0,0,0) | f | — | ALL hkl allowed | 1,2,3,4,5,6,8... |
| BCC | cI | (0,0,0), (1/2,1/2,1/2) | 2f | 0 | h+k+l = even | 2,4,6,8,10,12... |
| FCC | cF | (0,0,0), (1/2,1/2,0), (1/2,0,1/2), (0,1/2,1/2) | 4f | 0 | h,k,l unmixed | 3,4,8,11,12,16... |
| Diamond | cF+motif | FCC + (1/4,1/4,1/4) | 8f or 4f*sqrt(2) | 0 | FCC rules + h+k+l != 4n+2 | 3,8,11,16,19... |

---

## Common |F|^2 Values

| Structure | Allowed |F|^2 | Notes |
|-----------|---------|-------|-------|
| cP (1 atom) | f^2 | Same for all hkl |
| cI / BCC (monatomic) | 4f^2 | h+k+l even only |
| cF / FCC (monatomic) | 16f^2 | Unmixed hkl only |
| Diamond cubic | 64f^2 (h+k+l=4n) or 32f^2 (h+k+l=odd) | (200), (222) absent |

---

## HW6 Q2 Quick Reference

### Al (cF, a = 4.05 A)

| hkl | N | F | |F|^2 |
|-----|---|---|------|
| 111 | 3 | 4f_Al | 16f_Al^2 |
| 200 | 4 | 4f_Al | 16f_Al^2 |
| 220 | 8 | 4f_Al | 16f_Al^2 |
| 311 | 11 | 4f_Al | 16f_Al^2 |
| 222 | 12 | 4f_Al | 16f_Al^2 |

### Ta (cI, a = 3.30 A)

| hkl | N | F | |F|^2 |
|-----|---|---|------|
| 110 | 2 | 2f_Ta | 4f_Ta^2 |
| 200 | 4 | 2f_Ta | 4f_Ta^2 |
| 211 | 6 | 2f_Ta | 4f_Ta^2 |
| 220 | 8 | 2f_Ta | 4f_Ta^2 |
| 310 | 10 | 2f_Ta | 4f_Ta^2 |
| 222 | 12 | 2f_Ta | 4f_Ta^2 |

### GaAs (zinc-blende, a = 5.65 A)

| hkl | N | h+k+l | Motif Factor | |F|^2 |
|-----|---|-------|-------------|------|
| 111 | 3 | 3 (odd) | f_Ga + i*f_As | 16(f_Ga^2 + f_As^2) |
| 200 | 4 | 2 (4n+2) | f_Ga - f_As | 16(f_Ga - f_As)^2 |
| 220 | 8 | 4 (4n) | f_Ga + f_As | 16(f_Ga + f_As)^2 |
| 311 | 11 | 5 (odd) | f_Ga - i*f_As | 16(f_Ga^2 + f_As^2) |
| 222 | 12 | 6 (4n+2) | f_Ga - f_As | 16(f_Ga - f_As)^2 |

### CaF2 (fluorite, a = 5.46 A)

| hkl | N | h,k,l parity | F |
|-----|---|-------------|---|
| 111 | 3 | all odd | 4f_Ca (F^- sum = 0) |
| 200 | 4 | all even | 4f_Ca + 8f_F |
| 220 | 8 | all even | 4f_Ca + 8f_F |
| 311 | 11 | all odd | 4f_Ca |
| 222 | 12 | all even | 4f_Ca - 8f_F |

---

## NaCl vs KCl Paradox

| | NaCl | KCl |
|---|------|-----|
| Cation e^- | 10 | 18 |
| Anion e^- | 18 | 18 |
| f_cat - f_an | ~-8 (large) | ~0 |
| All-odd peaks | PRESENT (weak) | ABSENT |
| Apparent lattice | FCC, a ~ 5.64 A | cP, a ~ 3.15 A |
| Reality | Both are NaCl-type FCC |

**Exam rule**: When f_A approximately equals f_B, peaks that depend on (f_A - f_B) vanish. The apparent symmetry increases and the apparent lattice parameter decreases.

---

## Exam Traps

1. **F = 0 does not mean the planes do not exist** — it means the atoms scatter waves that perfectly cancel for those planes
2. **Mixed indices** means some even and some odd — not "different values"
3. **Diamond cubic is NOT just FCC** — the (1/4,1/4,1/4) motif atom creates additional extinctions
4. **For multi-species structures, you cannot factor out f** — each species has its own scattering factor
5. **|F|^2, not |F|** — intensity is proportional to the square, not the magnitude
6. **KCl is FCC, not simple cubic** — the apparent simple cubic pattern is an accidental extinction from f_K+ approximately equaling f_Cl-
