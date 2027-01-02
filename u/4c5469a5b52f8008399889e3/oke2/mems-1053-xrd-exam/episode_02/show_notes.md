# Episode 2 — Bragg's Law and the Reciprocal Lattice | Show Notes

## Series

X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide

## Episode Summary

Professor T derives Bragg's Law from the geometric path-difference argument, works through d-spacing calculations for cubic crystals, introduces the reciprocal lattice and Ewald sphere constructions, and fully solves HW5 Q2 and Q3 (indexing a copper powder XRD pattern).

---

## Key Concepts Covered

### Bragg's Law
- Geometric derivation: path difference between X-rays scattered from adjacent planes = 2d sin(theta)
- Constructive interference condition: 2d sin(theta) = n * lambda
- Critical note: diffractometer reads 2-theta, not theta — always divide by 2
- Minimum detectable spacing constraint: d >= lambda/2 (because sin(theta) <= 1)

### D-Spacing for Cubic Crystals
- d_hkl = a / sqrt(h^2 + k^2 + l^2) = a / sqrt(N)
- N values: 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12... (N = 7 is impossible)
- Combined form: sin(theta) = lambda * sqrt(N) / (2a)
- Worked example: Cu (111), d = 2.087 A, 2-theta = 43.30 degrees

### Reciprocal Lattice
- Each (hkl) plane family maps to a point at distance 1/d from the origin
- Reciprocal lattice vectors: a*, b*, c* with orthogonality conditions
- For cubic: a* = 1/a; reciprocal lattice is also cubic
- Closely spaced planes (small d) -> far from origin in reciprocal space

### Ewald Sphere
- Sphere of radius 1/lambda centered on the incident beam vector
- Diffraction occurs when a reciprocal lattice point touches the sphere
- Rotating crystal rotates reciprocal lattice through the sphere
- Powder = all orientations simultaneously -> all accessible reflections appear

---

## Equations Referenced

| Equation | Form |
|----------|------|
| Bragg's Law | 2d sin(theta) = n * lambda |
| D-spacing (cubic) | d_hkl = a / sqrt(h^2 + k^2 + l^2) |
| Combined form | sin(theta) = lambda * sqrt(h^2 + k^2 + l^2) / (2a) |
| Minimum spacing | d >= lambda / 2 |
| Reciprocal parameter (cubic) | a* = 1/a |
| Ewald sphere radius | R = 1/lambda |

---

## Real-World Examples

1. **Copper powder XRD** — Four peaks at 43.3, 50.4, 74.1, 89.9 degrees 2-theta indexed to (111), (200), (220), (311) with a = 3.615 A
2. **Phase identification** — Al vs Ni: same FCC peak sequence, different 2-theta positions due to different lattice parameters
3. **Electron diffraction** — Ewald sphere radius >> reciprocal lattice spacing, so many spots visible simultaneously (flat sphere approximation)
4. **Neutron diffraction** — Same Bragg's Law, different scattering mechanism (nucleus vs. electron cloud), complementary to X-rays

---

## Homework Coverage

| Problem | Topic | Status |
|---------|-------|--------|
| HW5 Q2 | State Bragg's Law, define all variables with units | Fully worked |
| HW5 Q3a | Calculate d-spacings from 4 Cu XRD peaks | Fully worked |
| HW5 Q3b | Assign (hkl) Miller indices to each peak | Fully worked |
| HW5 Q3c | Calculate lattice parameter a from each peak | Fully worked |
| Study Prob iv | Reciprocal lattice for [001] zone, Ewald sphere with Fe K-alpha | Discussed |

---

## Study Tips

- The 2-theta vs theta trap is the single most common exam error. Write "divide by 2" at the top of every problem.
- Practice the indexing procedure (2-theta -> d -> 1/d^2 ratios -> N -> hkl -> a) until it is automatic.
- When ratios are not integers, multiply by the smallest integer that makes them all integers (usually 3 for FCC).
- N = 7 is impossible — use this as an error check.

---

## Coming Next

Episode 3: Crystal Systems, Miller Indices, and Indexing Powder Patterns — including the full systematic procedure and how to distinguish FCC, BCC, and simple cubic from peak sequences.
