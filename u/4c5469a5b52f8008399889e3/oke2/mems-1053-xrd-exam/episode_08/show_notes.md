# Episode 8: XRD Exam Review — The Complete Session

## Executive Summary
This capstone episode is a comprehensive forty-five-minute exam review covering all material from Episodes 1 through 7 of X-Ray Diffraction Unlocked, corresponding to Cullity & Stock Chapters 3, 4, 5, and 10. Professor T narrates all 13 core equations symbol by symbol with units and physical meaning, presents the complete selection rules for five crystal structure types, walks through four exam calculation templates step-by-step, identifies the top 10 exam traps that cost students marks every year, and works three practice problems fully from start to finish (powder pattern indexing for FCC aluminum, structure factor derivation for BCC tungsten, and thermal expansion peak shift for aluminum 220).

## Key Takeaways
- All 13 equations must be memorized cold: from Bremsstrahlung lambda_min through thermal expansion peak shift
- The FCC N-sequence is 3, 4, 8, 11, 12, 16 — if your ratios do not produce clean integers, multiply by 3
- B_t in the Scherrer equation MUST be in radians — forgetting to convert from degrees gives answers wrong by a factor of ~57
- N = 7 and N = 15 are impossible for cubic systems (no integer solution to h^2 + k^2 + l^2 = 7 or 15)
- Thermal expansion always shifts peaks to LOWER 2theta (left on the pattern) — the negative sign in the formula encodes this
- Structure factor = 0 means the peak is absent, NOT that the crystal planes do not exist
- For multi-species crystals (NaCl, GaAs, BaTiO3), each atom type has its own scattering factor — you cannot factor out a single f
- KCl appears simple cubic because f_K+ ≈ f_Cl- (both have 18 electrons), not because its Bravais lattice is cP
- Scherrer gives crystallite size (coherent domain size), which is less than or equal to grain size
- On the exam: write the equation first, then substitute, then simplify; show all steps for partial credit

---

## Master Equation Reference

| # | Name | Equation | Key Variables | Units |
|---|------|----------|---------------|-------|
| 1 | Bremsstrahlung min wavelength | λ_min = 1.24 / V | λ_min: shortest wavelength (nm), V: tube voltage (kV) | nm, kV |
| 2 | Bragg's Law | 2d_hkl sin θ = nλ | d: interplanar spacing, θ: Bragg angle, n: order, λ: wavelength | Å or nm (consistent) |
| 3 | d-spacing (cubic) | d_hkl = a / √(h² + k² + l²) | a: lattice parameter, h,k,l: Miller indices | Å or nm |
| 4 | d-spacing (tetragonal) | 1/d² = (h² + k²)/a² + l²/c² | a,c: lattice parameters | Å or nm |
| 5 | d-spacing (orthorhombic) | 1/d² = h²/a² + k²/b² + l²/c² | a,b,c: lattice parameters | Å or nm |
| 6 | Atomic scattering factor | f(sin θ/λ) — tabulated; f = Z at forward scatter | f: scattering amplitude, Z: atomic number | dimensionless |
| 7 | Structure factor | F_hkl = Σ f_m exp(2πi(hu_m + kv_m + lw_m)) | f_m: scattering factor, (u,v,w): fractional coordinates | complex |
| 8 | Intensity from F | \|F\|² = a² + b² where F = a + ib | a: Re(F), b: Im(F) | dimensionless |
| 9 | Relative intensity | I_hkl ∝ \|F_hkl\|² · p_hkl · LP(θ) · e^(-2M) | p: multiplicity, LP: Lorentz-polarization, e^(-2M): Debye-Waller | relative |
| 10 | LP factor | LP = (1 + cos²2θ) / (sin²θ · cos θ) | θ: Bragg angle | dimensionless |
| 11 | Scherrer equation | B_t = 0.9λ / (t · cos θ) | B_t: FWHM (RADIANS!), t: crystallite size, λ: wavelength | radians, Å or nm |
| 12 | Strain broadening | \|B_ε\| = 4ε tan θ | B_ε: strain broadening (rad), ε: microstrain (Δd/d) | radians, dimensionless |
| 13 | Thermal expansion shift | Δ(2θ) = −2α_L ΔT tan θ | α_L: thermal expansion coeff (K⁻¹), ΔT: temp change (K) | radians → degrees |

---

## Selection Rules

| Structure | Symbol | Rule | Allowed hkl | N Sequence |
|-----------|--------|------|-------------|------------|
| Simple cubic | cP | All hkl allowed | Any h,k,l | 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12... |
| BCC | cI | h + k + l = even | Sum must be even | 2, 4, 6, 8, 10, 12, 14, 16... |
| FCC | cF | h,k,l unmixed | All odd OR all even | 3, 4, 8, 11, 12, 16, 19, 20... |
| Diamond cubic | cF + motif | FCC rules + h+k+l ≠ 4n+2 | Unmixed, sum ≠ 2,6,10,14... | 3, 8, 11, 16, 19, 24, 27... |
| Zinc-blende | cF + motif | FCC rules + motif conditions | Unmixed; weak when h+k+l = 4n+2 | Same as FCC but some peaks weak |

---

## Multiplicity Table (Cubic)

| {hkl} | p | Pattern |
|--------|---|---------|
| {100} | 6 | Two zeros |
| {110} | 12 | One zero, two equal |
| {111} | 8 | All equal |
| {200} | 6 | Two zeros |
| {210} | 24 | One zero, two different |
| {211} | 24 | Two equal, one different |
| {220} | 12 | One zero, two equal |
| {221} | 24 | Two equal, one different |
| {310} | 24 | One zero, two different |
| {311} | 24 | Two equal, one different |
| {222} | 8 | All equal |
| {321} | 48 | All different, all nonzero |

**Quick rule:** All different nonzero → 48. Two same → 24. One zero + two equal → 12. Two zeros → 6. All equal → 8.

---

## Calculation Templates

### Template 1: Index a Cubic Powder Pattern
1. Divide 2θ by 2 → θ; compute sin²θ for each peak
2. Divide all sin²θ by the smallest → ratios
3. Identify N sequence → Bravais lattice (cP: all integers; cI: even only; cF: 3,4,8,11,12...)
4. Assign hkl from N values
5. a = λ√N / (2 sin θ) for each peak
6. Average all a values

### Template 2: Structure Factor Calculation
1. List all atom positions (u,v,w) in unit cell
2. Write F = Σ f_m exp(2πi(hu + kv + lw))
3. Evaluate exponentials using e^(nπi) = (−1)^n
4. Group terms and simplify
5. |F|² = Re(F)² + Im(F)²
6. State conditions when |F|² = 0 (systematic absences)

### Template 3: Thermal Expansion Peak Shift
1. d_hkl = a / √(h² + k² + l²)
2. θ = arcsin(λ / 2d)
3. Δ(2θ) = −2 α_L ΔT tan θ (radians)
4. Convert to degrees: × 180/π
5. New 2θ = old 2θ + Δ(2θ) — negative means shift LEFT

### Template 4: Crystallite Size (Scherrer)
1. Convert FWHM to radians: B_rad = B_deg × π/180
2. θ = (2θ)/2
3. t = 0.9λ / (B_rad cos θ)
4. Check units (Å in → Å out; nm in → nm out)

---

## Top 10 Exam Traps

| # | Trap | What Students Do Wrong | Correct Approach |
|---|------|----------------------|-----------------|
| 1 | 2θ vs θ | Plug 2θ directly into Bragg's Law | Always divide diffractometer reading by 2 first |
| 2 | Unit mismatch | Mix Å and nm in same equation | Pick one unit system; stick with it throughout |
| 3 | Scherrer units | Use FWHM in degrees | Convert to radians first: B_rad = B_deg × π/180 |
| 4 | N = 7 impossible | Assign N = 7 to a peak | No solution exists for h²+k²+l² = 7; gap between 6 and 8 is normal |
| 5 | {100} multiplicity | Write p = 3 or p = 12 | p = 6 (include ± versions of each index) |
| 6 | Thermal shift direction | Say peaks shift to higher 2θ on heating | Heating → larger d → lower 2θ; peaks shift LEFT |
| 7 | F = 0 ≠ no planes | Say "planes don't exist" | Planes exist; the diffraction peak is forbidden (systematic absence) |
| 8 | Factor out f | Write f × (expression) for NaCl, GaAs | Each atom type has its own f; keep f_A and f_B separate |
| 9 | KCl = simple cubic? | Conclude KCl is cP from pattern | KCl is cF (NaCl type); f_K+ ≈ f_Cl- makes odd-hkl peaks vanish |
| 10 | Crystallite ≠ grain | Equate Scherrer size with grain size | Crystallite ≤ grain; Scherrer gives coherent domain size |

---

## Practice Problems Worked

### Problem 1: Powder Pattern Indexing (FCC Aluminum)
- **Given:** 6 peaks at 2θ = 38.47, 44.67, 65.13, 78.23, 82.43, 98.95° with Cu Kα (λ = 1.5406 Å)
- **Method:** sin²θ ratios × 3 → N = 3, 4, 8, 11, 12, 16 → FCC
- **hkl:** (111), (200), (220), (311), (222), (400)
- **Result:** a = 4.050 Å (literature: 4.0494 Å for Al)

### Problem 2: Structure Factor for BCC (Tungsten)
- **Given:** Atoms at (0,0,0) and (½,½,½); reflections (110), (200), (111)
- **Method:** F = f[1 + exp(iπ(h+k+l))]
- **Results:** (110): |F|² = 4f²; (200): |F|² = 4f²; (111): |F|² = 0 (forbidden)
- **Confirms:** BCC selection rule h+k+l = even

### Problem 3: Thermal Expansion Peak Shift (Al 220)
- **Given:** a = 4.0494 Å at 293 K, α_L = 23.1×10⁻⁶ K⁻¹, heated to 800 K
- **Method:** d₂₂₀ = 1.4317 Å → θ = 32.56° → Δ(2θ) = −2 × α_L × ΔT × tan θ
- **Result:** Δ(2θ) = −0.858° → new 2θ = 64.26° (shifted left, as expected)

---

## Episode Coverage Map

| Episode | Topic | Key Equations |
|---------|-------|---------------|
| 1 | X-Ray Generation & Properties | Eq 1 (λ_min) |
| 2 | Bragg's Law & Reciprocal Lattice | Eq 2 (Bragg), Eq 3 (d-spacing cubic) |
| 3 | Crystal Systems & Indexing | Eq 3 (d-spacing), Template 1 |
| 4 | Structure Factor | Eq 6 (f), Eq 7 (F_hkl), Eq 8 (|F|²) |
| 5 | Diffraction Intensities | Eq 9 (I_hkl), Eq 10 (LP) |
| 6 | Peak Broadening & Thermal Effects | Eq 11 (Scherrer), Eq 12 (strain), Eq 13 (thermal) |
| 7 | Complex Structures | Eq 4 (tetragonal), Eq 5 (orthorhombic), multi-species F |
| 8 | Full Exam Review (this episode) | All 13 equations + all templates |

## References
- Cullity, B.D. & Stock, S.R. *Elements of X-Ray Diffraction* (3rd ed.). Chapters 3, 4, 5, 10
- DeGraef, M. & McHenry, M.E. *Structure of Materials*. Chapters 11, 12
- UsefulEquations_XRD_2251.pdf (course equation sheet)
- International Tables for Crystallography, Vol. C (scattering factor tables)
