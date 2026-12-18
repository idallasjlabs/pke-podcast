---
topic: "Crystal Systems, Miller Indices, and Indexing Powder Patterns"
episode: 3
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
feed: mems-1053-xrd-exam
type: cheatsheet
created: "2026-03-26"
---

# Cheatsheet: Episode 3 — Crystal Systems, Miller Indices, and Indexing Powder Patterns

---

## N-Value Table for Cubic Lattices (N = 1 through 20)

| N | hkl | cP (all) | cI (h+k+l even) | cF (unmixed) | Diamond (unmixed, h+k+l != 4n+2) |
|---|-----|----------|-----------------|--------------|----------------------------------|
| 1 | 100 | yes | -- | -- | -- |
| 2 | 110 | yes | yes | -- | -- |
| 3 | 111 | yes | -- | yes | yes |
| 4 | 200 | yes | yes | yes | yes |
| 5 | 210 | yes | -- | -- | -- |
| 6 | 211 | yes | yes | -- | -- |
| 7 | -- | **impossible** | **impossible** | **impossible** | **impossible** |
| 8 | 220 | yes | yes | yes | yes |
| 9 | 300, 221 | yes | -- | -- | -- |
| 10 | 310 | yes | yes | -- | -- |
| 11 | 311 | yes | -- | yes | yes |
| 12 | 222 | yes | yes | yes | -- (h+k+l=6=4*1+2) |
| 13 | 320 | yes | -- | -- | -- |
| 14 | 321 | yes | yes | -- | -- |
| 15 | -- | **impossible** | **impossible** | **impossible** | **impossible** |
| 16 | 400 | yes | yes | yes | yes |
| 17 | 410, 322 | yes | -- | -- | -- |
| 18 | 411, 330 | yes | yes | -- | -- |
| 19 | 331 | yes | -- | yes | yes |
| 20 | 420 | yes | yes | yes | yes |

**Impossible N values**: 7, 15, 23, 28 (no integer solution to h^2 + k^2 + l^2)

---

## Indexing Procedure — 7 Steps

```
STEP 1: Measure 2-theta for each peak. Divide by 2 to get theta.

STEP 2: Calculate sin^2(theta) for each peak.

STEP 3: Form ratios: sin^2(theta_i) / sin^2(theta_1) for each peak.
        These should approximate simple integer ratios.

STEP 4: Identify the N-value sequence:
        ┌─────────────────────────────────────────────────────┐
        │ If ratios are 1:2:3:4:5:6:8...        → could be cP │
        │ If ratios are 1:2:3:4:5:6:7...        → multiply    │
        │   by 2 → N = 2,4,6,8,10,12,14         → cI (BCC)   │
        │ If ratios are 1:1.33:2.67:3.67:4:5.33  → cF (FCC)   │
        │   (equivalently N = 3:4:8:11:12:16)                 │
        └─────────────────────────────────────────────────────┘
        KEY: if "N=7" appears in your ratios, you probably have
        cI and need to double all N values.

STEP 5: Assign hkl to each peak from the N-value table above.

STEP 6: Calculate a from each peak:
        a = lambda * sqrt(N) / (2 * sin(theta))

STEP 7: Average all a values for the best estimate.
```

---

## Selection Rules Summary

| Lattice | Condition for allowed reflection | First 6 N values |
|---------|----------------------------------|-------------------|
| cP | All hkl allowed | 1, 2, 3, 4, 5, 6 |
| cI (BCC) | h + k + l = even | 2, 4, 6, 8, 10, 12 |
| cF (FCC) | h, k, l all odd OR all even (unmixed) | 3, 4, 8, 11, 12, 16 |
| Diamond | FCC rules AND h+k+l != 4n+2 | 3, 4, 8, 11, 16, 19 |

---

## Key Equations

### Cubic Indexing Master Equation
```
sin^2(theta) = lambda^2 * N / (4 * a^2)

where N = h^2 + k^2 + l^2
```

### Lattice Parameter from Single Peak
```
a = lambda * sqrt(N) / (2 * sin(theta))
```

### d-Spacing for Cubic
```
d_hkl = a / sqrt(h^2 + k^2 + l^2) = a / sqrt(N)
```

### Maximum Accessible N
```
N_max = floor(4 * a^2 / lambda^2)
```

### Nelson-Riley Extrapolation Function
```
f(theta) = cos^2(theta)/sin(theta) + cos^2(theta)/theta

Procedure: plot a_calculated vs f(theta), extrapolate to f = 0 (theta = 90 deg)
Y-intercept = true lattice parameter a
```

---

## Miller Index Procedure (Plane to hkl)

```
1. Find intercepts on a, b, c axes (in units of lattice parameter)
2. Take reciprocals
3. Clear fractions (multiply by LCD)
4. Result = (h k l)

Example:
  Intercepts: 1/2, 1, infinity
  Reciprocals: 2, 1, 0
  Miller indices: (2 1 0)

Special case: intercept = infinity → reciprocal = 0 (plane is parallel to that axis)
Special case: negative intercept → bar notation: (bar-1, 1, 0)
```

---

## Notation Quick Reference

| Symbol | Name | Meaning |
|--------|------|---------|
| (hkl) | Plane | One specific crystallographic plane |
| {hkl} | Family of planes | All symmetry-equivalent planes |
| [uvw] | Direction | One specific crystallographic direction |
| <uvw> | Family of directions | All symmetry-equivalent directions |

---

## Common Cubic Metal Lattice Parameters

| Metal | Structure | a (Angstroms) |
|-------|-----------|---------------|
| Po | cP | 3.359 |
| W | cI | 3.165 |
| Mo | cI | 3.147 |
| Cr | cI | 2.884 |
| Fe (alpha) | cI | 2.866 |
| Nb | cI | 3.301 |
| Ta | cI | 3.303 |
| Cu | cF | 3.615 |
| Al | cF | 4.049 |
| Ni | cF | 3.524 |
| Au | cF | 4.078 |
| Ag | cF | 4.086 |
| Pt | cF | 3.924 |
| Fe (gamma) | cF | 3.591 |
| Si | diamond | 5.431 |
| Ge | diamond | 5.658 |

---

## Exam Traps

1. **N = 7 is impossible** — if your ratios produce 7, you have cI (multiply all N by 2)
2. **2-theta vs theta** — diffractometer reads 2-theta; always divide by 2 before using Bragg's Law
3. **cI ratios look like integers 1:2:3...** — do not assume cP; check if N = 7 appears
4. **cF ratios are non-integer** — 1:1.33:2.67... is the FCC fingerprint
5. **Consistency check**: every a value from Step 6 must agree; if they do not, re-examine N assignments
6. **High-angle peaks** give more accurate a values — use Nelson-Riley for precision
