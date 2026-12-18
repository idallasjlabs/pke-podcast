---
topic: "The Structure Factor — What Controls Whether a Peak Exists"
episode: 4
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
feed: mems-1053-xrd-exam
chapter: "4-5"
hw_questions: ["Q2a", "Q2b", "Q2c"]
runtime_estimate_min: 40
created: "2026-03-26"
type: show_notes
---

# X-Ray Diffraction Unlocked — Episode 4
## The Structure Factor — What Controls Whether a Peak Exists

**Chapters 4-5 | HW6 Q2, Study Problem 5 | ~40 minutes**

---

## Executive Summary

This episode derives the structure factor F_hkl from first principles and uses it to explain why certain diffraction peaks are present and others are systematically absent. Starting with the atomic scattering factor f (the single-atom scattering amplitude), we build the full structure factor summation, derive selection rules for cP, cI (BCC), cF (FCC), and diamond cubic structures, and then apply these tools to four real crystal structures from HW6 Q2: Al, Ta, GaAs, and CaF2. The episode concludes with the NaCl vs KCl extinction paradox (Study Problem 5), demonstrating how nearly-equal scattering factors can make an FCC structure appear simple cubic.

---

## Key Takeaways

1. **The atomic scattering factor f equals Z at zero angle**: Every electron in an atom scatters in phase at forward angles, so f = Z. At higher angles, the electron cloud causes partial cancellation and f decreases. Heavier atoms always scatter more strongly.

2. **The structure factor is a complex sum over all atoms in the unit cell**: F_hkl = sum of f_m * exp(2*pi*i*(h*u_m + k*v_m + l*w_m)). Each atom contributes amplitude (f) and phase (from position). When the sum cancels to zero, the peak is absent.

3. **Selection rules are derived, not memorized**: cP has no absences; cI (BCC) requires h+k+l even; cF (FCC) requires h,k,l unmixed; diamond cubic adds h+k+l cannot equal 4n+2. Each rule follows directly from evaluating the structure factor using e^(n*pi*i) = (-1)^n.

4. **Multi-species structures produce intensity variations among allowed peaks**: For GaAs (zinc-blende), peaks where F depends on (f_Ga - f_As) are weak because Ga and As have similar Z. For CaF2 (fluorite), the eight fluoride ions create angle-dependent contributions that modulate peak intensities.

5. **The KCl paradox is an accidental extinction**: K+ and Cl- have nearly identical electron counts (18 each), so f_K approximately equals f_Cl. All-odd peaks depend on (f_K - f_Cl) and vanish, making KCl appear simple cubic. NaCl does not have this problem because f_Na (10 electrons) differs significantly from f_Cl (18 electrons).

---

## Episode Outline

| Timestamp | Section | Content |
|-----------|---------|---------|
| 0:00 | Cold Open | Why BCC iron has missing peaks — the structure factor as gatekeeper |
| 2:30 | Atomic Scattering Factor | Definition of f, Z-dependence, angular falloff, tabulated values, four real-world examples |
| 8:00 | Structure Factor Derivation | F_hkl equation, exponential and trigonometric forms, |F|^2, the e^(n*pi*i) = (-1)^n identity |
| 18:00 | Selection Rules | Full derivation for cP, cI (BCC), cF (FCC), and diamond cubic |
| 28:00 | Exam Corner — HW6 Q2 | Al (cF), Ta (cI), GaAs (zinc-blende), CaF2 (fluorite) — complete structure factors and |F|^2 |
| 35:00 | Study Problem 5 | NaCl vs KCl extinction paradox — why KCl appears simple cubic |
| 38:00 | Summary | Recap, preview of Episode 5 (intensity formula) |

---

## Equations Introduced

| # | Equation | Context |
|---|----------|---------|
| 1 | f = Z at sin(theta)/lambda = 0 | Forward-scattering limit |
| 2 | F_hkl = sum f_m * exp(2pi*i*(hu_m + kv_m + lw_m)) | Structure factor definition |
| 3 | F = sum f_m [cos(...) + i*sin(...)] | Trigonometric form |
| 4 | \|F\|^2 = a^2 + b^2 | Intensity proportionality |
| 5 | e^(n*pi*i) = (-1)^n | Key simplification identity |

---

## HW6 Q2 Summary Table

| Structure | Type | F (allowed) | F (forbidden) | Extinction Condition |
|-----------|------|-------------|---------------|---------------------|
| Al | cF | 4f_Al (unmixed) | 0 (mixed) | Mixed h,k,l |
| Ta | cI | 2f_Ta (h+k+l even) | 0 (h+k+l odd) | h+k+l = odd |
| GaAs | Zinc-blende | Varies: 4(f_Ga+f_As), 4(f_Ga-f_As), or 4*sqrt(f_Ga^2+f_As^2) | 0 (mixed) | Mixed h,k,l; (f_Ga-f_As) terms weak |
| CaF2 | Fluorite | 4f_Ca + 8f_F*(...) for all-even; 4f_Ca for all-odd | 0 (mixed) | Mixed h,k,l |

---

## Study Problem 5 Summary

| Property | NaCl | KCl |
|----------|------|-----|
| Cation electrons | Na+: 10 | K+: 18 |
| Anion electrons | Cl-: 18 | Cl-: 18 |
| f_cation vs f_anion | Very different | Nearly equal |
| All-odd hkl peaks | Present (weak) | Absent (F approaches 0) |
| Apparent symmetry | FCC (NaCl-type) | Simple cubic |
| Apparent a | ~5.64 A (true) | ~3.15 A (half true value) |

---

## Textbook References

- Cullity & Stock, *Elements of X-Ray Diffraction*, Chapters 4-5
- Cullity Appendix 3: Atomic scattering factor tables
- International Tables for Crystallography, Vol. A
- De Graef & McHenry, *Structure of Materials*, Chapters 11-12

---

## Preview of Episode 5

Episode 5 adds the remaining intensity factors: multiplicity p, the Lorentz-polarization (LP) factor, and the Debye-Waller temperature factor. Together with |F|^2, these allow construction of the complete ideal powder diffraction pattern. HW6 Q1 is fully worked.
