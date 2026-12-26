# Episode 2 — Bragg's Law and the Reciprocal Lattice | Equations

---

## 1. Bragg's Law

### LaTeX

$$2d\sin\theta = n\lambda$$

### Plain-Text Spoken Version

"2 times d sub h-k-l... times sine theta... equals n times lambda."

### Variable Definitions

| Symbol | Name | Units | Description |
|--------|------|-------|-------------|
| d | Interplanar spacing | A or nm | Perpendicular distance between adjacent (hkl) planes |
| theta | Bragg angle | degrees | Angle between incident beam and diffracting plane surface |
| n | Diffraction order | dimensionless (integer) | Usually set to 1; higher orders fold into Miller indices |
| lambda | X-ray wavelength | A or nm (same as d) | For Cu K-alpha: 1.5406 A |

### Key Constraints

- sin(theta) <= 1, therefore d >= lambda/2
- Diffractometer measures 2-theta; divide by 2 before applying this equation

---

## 2. D-Spacing for Cubic Crystals

### LaTeX

$$d_{hkl} = \frac{a}{\sqrt{h^2 + k^2 + l^2}}$$

### Alternative Form (LaTeX)

$$\frac{1}{d_{hkl}^2} = \frac{h^2 + k^2 + l^2}{a^2}$$

### Plain-Text Spoken Version

"d sub h-k-l... equals a... divided by... the square root of... h squared plus k squared plus l squared."

### Variable Definitions

| Symbol | Name | Units | Description |
|--------|------|-------|-------------|
| d_hkl | Interplanar spacing for (hkl) | A or nm | Spacing of a specific family of planes |
| a | Lattice parameter | A or nm | Edge length of cubic unit cell |
| h, k, l | Miller indices | dimensionless (integers) | Identify the crystallographic plane family |
| N = h^2+k^2+l^2 | Sum of squared indices | dimensionless | Shorthand; N = 7 is impossible for cubic |

---

## 3. Combined Bragg + D-Spacing (Cubic)

### LaTeX

$$\sin\theta = \frac{\lambda\sqrt{h^2 + k^2 + l^2}}{2a}$$

### Alternative Form (LaTeX)

$$\sin\theta = \frac{\lambda\sqrt{N}}{2a}$$

### Plain-Text Spoken Version

"sine theta... equals lambda... times the square root of... h squared plus k squared plus l squared... divided by... 2 times a."

### Variable Definitions

All variables as defined in Equations 1 and 2.

### Usage

- **Forward:** Given a and lambda, predict 2-theta for any (hkl)
- **Reverse:** Given measured 2-theta and lambda, determine a (after assigning N)

---

## 4. Minimum Detectable Spacing

### LaTeX

$$d \geq \frac{\lambda}{2}$$

### Plain-Text Spoken Version

"d... is greater than or equal to... lambda divided by 2."

### Derivation

From sin(theta) <= 1 applied to Bragg's Law: 2d sin(theta) = lambda implies d >= lambda/(2 sin(theta)) >= lambda/2.

### Practical Value

For Cu K-alpha (lambda = 1.5406 A): d_min = 0.770 A

---

## 5. Reciprocal Lattice Parameter (Cubic)

### LaTeX

$$a^* = \frac{1}{a}$$

### Plain-Text Spoken Version

"a-star... equals 1... divided by a."

### Variable Definitions

| Symbol | Name | Units | Description |
|--------|------|-------|-------------|
| a* | Reciprocal lattice parameter | A^-1 or nm^-1 | Spacing of reciprocal lattice points |
| a | Real-space lattice parameter | A or nm | Edge length of cubic unit cell |

---

## 6. Ewald Sphere Radius

### LaTeX

$$R = \frac{1}{\lambda}$$

### Plain-Text Spoken Version

"R... equals 1... divided by lambda."

### Variable Definitions

| Symbol | Name | Units | Description |
|--------|------|-------|-------------|
| R | Ewald sphere radius | A^-1 or nm^-1 | Radius of the Ewald construction sphere |
| lambda | X-ray wavelength | A or nm | Wavelength of incident radiation |

### Practical Values

| Radiation | lambda | R = 1/lambda |
|-----------|--------|-------------|
| Cu K-alpha | 1.5406 A | 0.649 A^-1 |
| Mo K-alpha | 0.7107 A | 1.407 A^-1 |
| Fe K-alpha | 1.9373 A | 0.516 A^-1 |
| 200 kV electrons | 0.0251 A | 39.8 A^-1 |

---

## 7. Lattice Parameter from Indexed Peak

### LaTeX

$$a = d_{hkl}\sqrt{h^2 + k^2 + l^2} = d_{hkl}\sqrt{N}$$

### Plain-Text Spoken Version

"a... equals d sub h-k-l... times the square root of N."

### Usage

After indexing each peak (assigning N), compute a from each and average for best estimate.
