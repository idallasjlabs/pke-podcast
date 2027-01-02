# Episode 2 — Bragg's Law and the Reciprocal Lattice | Cheatsheet

---

## Bragg's Law

```
2d sin(theta) = n * lambda
```

| Variable | Meaning | Units |
|----------|---------|-------|
| d | Interplanar spacing | A or nm |
| theta | Bragg angle (NOT 2-theta) | degrees |
| n | Diffraction order (usually 1) | integer |
| lambda | X-ray wavelength | A or nm |

**Cu K-alpha:** lambda = 1.5406 A = 0.15406 nm

**Trap:** Diffractometer reads **2-theta**. Divide by 2 before using Bragg's Law.

---

## D-Spacing (Cubic)

```
d_hkl = a / sqrt(h^2 + k^2 + l^2) = a / sqrt(N)
```

| N | (hkl) | N | (hkl) |
|---|-------|---|-------|
| 1 | (100) | 8 | (220) |
| 2 | (110) | 9 | (300), (221) |
| 3 | (111) | 10 | (310) |
| 4 | (200) | 11 | (311) |
| 5 | (210) | 12 | (222) |
| 6 | (211) | **7** | **IMPOSSIBLE** |

---

## Combined Form

```
sin(theta) = lambda * sqrt(N) / (2a)
```

Use to predict peak positions or determine a from measured peaks.

---

## Minimum Detectable Spacing

```
d >= lambda / 2
```

For Cu K-alpha: d_min = 0.77 A (since sin(theta) <= 1)

---

## Indexing Procedure (Cubic Powder Pattern)

1. Read 2-theta values from trace
2. Compute theta = (2-theta) / 2
3. Compute d = lambda / (2 sin(theta)) for each peak
4. Compute 1/d^2 for each peak
5. Form ratios: divide all 1/d^2 by the smallest
6. If ratios are not integers, multiply by smallest integer to clear fractions
7. Resulting integers = N values
8. Assign (hkl) from N
9. Compute a = d * sqrt(N) for each peak
10. Average a values

**FCC allowed N:** 3, 4, 8, 11, 12, 16, 19, 20...
**BCC allowed N:** 2, 4, 6, 8, 10, 12, 14...
**Simple cubic N:** 1, 2, 3, 4, 5, 6, 8, 9, 10...

---

## Reciprocal Lattice

| Concept | Formula |
|---------|---------|
| Mapping | (hkl) plane with spacing d -> point at distance 1/d from origin |
| Cubic reciprocal parameter | a* = 1/a |
| Point position | G_hkl = h*a* + k*b* + l*c* |
| Distance from origin | |G_hkl| = sqrt(N) * a* = 1/d_hkl |

**Key idea:** Closely spaced planes (small d) map to distant points; widely spaced planes (large d) map to nearby points.

---

## Ewald Sphere

| Property | Value |
|----------|-------|
| Radius | 1/lambda |
| Cu K-alpha radius | 0.649 A^-1 |
| Center | Tail of incident beam vector |
| Origin | Passes through reciprocal lattice origin |

**Diffraction condition:** Reciprocal lattice point lies on sphere surface.

**Powder sample:** All orientations present simultaneously -> all accessible reflections produce peaks.

**Electron diffraction:** Very large sphere radius (~400 nm^-1 at 200 kV) -> sphere is nearly flat -> many spots visible at once.

---

## Quick Reference: Cu Powder XRD (a = 3.6149 A)

| Peak | 2-theta | d (A) | N | (hkl) | a (A) |
|------|---------|-------|---|-------|-------|
| 1 | 43.30 | 2.088 | 3 | (111) | 3.616 |
| 2 | 50.45 | 1.807 | 4 | (200) | 3.614 |
| 3 | 74.13 | 1.278 | 8 | (220) | 3.615 |
| 4 | 89.93 | 1.090 | 11 | (311) | 3.615 |
