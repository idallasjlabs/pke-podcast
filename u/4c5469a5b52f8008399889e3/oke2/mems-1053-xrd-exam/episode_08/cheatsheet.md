# XRD Exam Cheat Sheet — MEMS 1053 (Episodes 1-8)

---

## 13 Master Equations

| # | Name | Equation | Key Notes |
|---|------|----------|-----------|
| 1 | Bremsstrahlung λ_min | λ_min [nm] = 1.24 / V [kV] | hc/e = 1.24 keV·nm |
| 2 | Bragg's Law | 2d_hkl sin θ = nλ | n usually = 1; d and λ same units |
| 3 | d-spacing (cubic) | d = a / √(h²+k²+l²) | N = h²+k²+l²; d = a/√N |
| 4 | d-spacing (tetragonal) | 1/d² = (h²+k²)/a² + l²/c² | a = b ≠ c |
| 5 | d-spacing (orthorhombic) | 1/d² = h²/a² + k²/b² + l²/c² | a ≠ b ≠ c |
| 6 | Atomic scattering factor | f(sin θ/λ); f → Z at θ = 0 | Tabulated; decreases with angle |
| 7 | Structure factor | F_hkl = Σ f_m exp[2πi(hu_m+kv_m+lw_m)] | Complex number; sum over all atoms |
| 8 | Intensity from F | \|F\|² = (Re)² + (Im)² | F·F* = a² + b² |
| 9 | Relative intensity | I ∝ \|F\|² · p · LP · e^(−2M) | p = multiplicity; LP = Lorentz-pol. |
| 10 | LP factor | (1+cos²2θ) / (sin²θ · cosθ) | Large at low angles |
| 11 | Scherrer | B_t = 0.9λ / (t·cosθ) | **B_t in RADIANS!** t = crystallite size |
| 12 | Strain broadening | \|B_ε\| = 4ε tanθ | ε = Δd/d (microstrain) |
| 13 | Thermal shift | Δ(2θ) = −2α_L ΔT tanθ | Negative = peaks shift LEFT on heating |

**Williamson-Hall:** B cosθ = 0.9λ/t + 4ε sinθ (intercept → size, slope → strain)

---

## Selection Rules

| Structure | Rule | N Sequence |
|-----------|------|------------|
| cP (simple cubic) | All hkl | 1,2,3,4,5,6,8,9,10,11,12... |
| cI (BCC) | h+k+l = even | 2,4,6,8,10,12,14,16... |
| cF (FCC) | hkl unmixed (all odd OR all even) | 3,4,8,11,12,16,19,20... |
| Diamond cubic | FCC + h+k+l ≠ 4n+2 | 3,8,11,16,19,24,27... |
| Zinc-blende | FCC + motif (f_A ≠ f_B) | FCC set; some peaks weak |

**N = 7 and N = 15 are IMPOSSIBLE** (no integer h²+k²+l² solutions)

---

## Multiplicity (Cubic)

| {hkl} | p | {hkl} | p |
|--------|---|--------|---|
| {100} | 6 | {221} | 24 |
| {110} | 12 | {310} | 24 |
| {111} | 8 | {311} | 24 |
| {200} | 6 | {222} | 8 |
| {210} | 24 | {321} | 48 |
| {211} | 24 | | |
| {220} | 12 | | |

**Quick rule:** all-different nonzero → 48; two-same → 24; zero+two-equal → 12; two-zeros → 6; all-equal → 8

---

## 4 Calculation Templates

### T1: Index Cubic Powder Pattern
1. 2θ → θ → sin²θ for each peak
2. Divide all sin²θ by smallest → ratios
3. Match N sequence → lattice type (cP/cI/cF)
4. Assign hkl from N
5. a = λ√N / (2 sinθ) per peak → average

### T2: Structure Factor
1. List all (u,v,w) positions in unit cell
2. F = Σ f_m exp[2πi(hu+kv+lw)]
3. Use e^(nπi) = (−1)^n
4. Simplify → |F|² = Re² + Im²
5. Find conditions for |F|² = 0 (absences)

### T3: Thermal Expansion Peak Shift
1. d = a/√(h²+k²+l²)
2. θ = arcsin(λ/2d)
3. Δ(2θ) = −2α_L ΔT tanθ [radians]
4. Convert: degrees = radians × 180/π
5. New 2θ = old 2θ + Δ(2θ)

### T4: Scherrer Crystallite Size
1. **Convert FWHM to radians:** B_rad = B_deg × π/180
2. θ = (2θ)/2
3. t = 0.9λ / (B_rad · cosθ)
4. Sanity: 5 nm < t < 200 nm typical

---

## Top 10 Exam Traps

| # | Trap | Fix |
|---|------|-----|
| 1 | Using 2θ in Bragg's Law | Divide by 2 first! |
| 2 | Mixing Å and nm | Pick one; stay consistent |
| 3 | FWHM in degrees for Scherrer | Convert to radians (×π/180) |
| 4 | Assigning N = 7 | Impossible; gap 6→8 is normal |
| 5 | {100} p = 3 or 12 | p = 6 (include ± indices) |
| 6 | Thermal shift direction wrong | Heating → peaks shift LEFT (lower 2θ) |
| 7 | "Planes don't exist" | Planes exist; peak is forbidden |
| 8 | Factoring out f for NaCl/GaAs | Keep f_A, f_B separate |
| 9 | KCl = simple cubic | It is cF; f_K+ ≈ f_Cl- hides odd-hkl peaks |
| 10 | Crystallite = grain | Crystallite ≤ grain; Scherrer = coherent domain |

---

## Common Constants
- Cu Kα: λ = 1.5406 Å = 0.15406 nm
- Mo Kα: λ = 0.7107 Å = 0.07107 nm
- Co Kα: λ = 0.1789 nm
- hc/e = 1.24 keV·nm
- π/180 = 0.01745 (degree → radian conversion factor)
- 1 nm = 10 Å
