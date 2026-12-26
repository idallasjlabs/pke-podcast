---
topic: "Crystal Systems, Miller Indices, and Indexing Powder Patterns"
episode: 3
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
type: equations_reference
created: "2026-03-26"
---

# Equations Reference: Episode 3 — Crystal Systems, Miller Indices, and Indexing Powder Patterns

---

## Equation 1: N Value Definition

### Name
N value (sum of squared Miller indices)

### LaTeX
$$N = h^2 + k^2 + l^2$$

### Plain-Text Spoken Version
"N equals h squared plus k squared plus l squared"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| N | N value | Dimensionless (positive integer) | The sum of the squares of the Miller indices for a given reflection; determines the d-spacing and diffraction angle for cubic crystals |
| h, k, l | Miller indices | Dimensionless (integers) | The three integers that identify a specific crystallographic plane |

### Notes
- N can take values 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12, 13, 14, 16, 17, 18, 19, 20...
- N = 7 and N = 15 are impossible — no combination of three squared integers sums to these values
- Multiple hkl combinations can give the same N (e.g., N = 9: (300) and (221))

---

## Equation 2: Cubic Indexing Master Equation

### Name
Sine-squared-theta relation for cubic crystals

### LaTeX
$$\sin^2\theta = \frac{\lambda^2 N}{4a^2}$$

### Plain-Text Spoken Version
"sine squared theta equals lambda squared times N, divided by 4 times a squared"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| sin^2(theta) | Sine squared of Bragg angle | Dimensionless | The square of the sine of the Bragg angle for a given peak |
| lambda | X-ray wavelength | Angstroms or nm | The wavelength of the incident X-ray radiation; Cu K-alpha = 1.5406 Angstroms; Mo K-alpha = 0.7107 Angstroms |
| N | N value | Dimensionless | h^2 + k^2 + l^2 for the reflecting plane |
| a | Lattice parameter | Same units as lambda | The cubic unit cell edge length |

### Notes
- This equation is derived by combining Bragg's Law (2d sin theta = lambda) with the cubic d-spacing formula (d = a / sqrt(N))
- The key property: sin^2(theta) is directly proportional to N, with the proportionality constant lambda^2 / (4a^2) being the same for all peaks
- This proportionality is the basis for the ratio method used in indexing

---

## Equation 3: Lattice Parameter from Single Peak

### Name
Lattice parameter calculation for cubic crystals

### LaTeX
$$a = \frac{\lambda \sqrt{N}}{2\sin\theta}$$

### Plain-Text Spoken Version
"a equals lambda times the square root of N, divided by 2 times sine theta"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| a | Lattice parameter | Angstroms or nm | The cubic unit cell edge length being determined |
| lambda | X-ray wavelength | Angstroms or nm | Incident radiation wavelength; must use same units as desired for a |
| sqrt(N) | Square root of N | Dimensionless | Square root of h^2 + k^2 + l^2 for the peak being analyzed |
| sin(theta) | Sine of Bragg angle | Dimensionless | Sine of the Bragg angle theta (not 2-theta!) for the peak |

### Notes
- This is the rearrangement of Equation 2 solved for a
- Apply this to every peak after assigning N values — all calculated a values must agree for the indexing to be correct
- If a values scatter significantly, the N assignments are wrong or the crystal is not cubic
- Average all a values for the best estimate

---

## Equation 4: d-Spacing for Cubic Crystals

### Name
Interplanar spacing for cubic crystal system

### LaTeX
$$d_{hkl} = \frac{a}{\sqrt{h^2 + k^2 + l^2}} = \frac{a}{\sqrt{N}}$$

### Plain-Text Spoken Version
"d sub h-k-l equals a divided by the square root of h squared plus k squared plus l squared"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| d_hkl | Interplanar spacing | Angstroms or nm | The perpendicular distance between adjacent (hkl) planes |
| a | Lattice parameter | Same units as d | The cubic unit cell edge length |
| h, k, l | Miller indices | Dimensionless | Integers identifying the crystallographic plane |
| N | N value | Dimensionless | h^2 + k^2 + l^2 |

### Notes
- This formula applies ONLY to cubic crystals (a = b = c, all angles 90 degrees)
- For tetragonal: 1/d^2 = (h^2 + k^2)/a^2 + l^2/c^2
- For orthorhombic: 1/d^2 = h^2/a^2 + k^2/b^2 + l^2/c^2
- Higher N means smaller d-spacing means larger diffraction angle

---

## Equation 5: Maximum Accessible N Value

### Name
Maximum N value for a given wavelength and lattice parameter

### LaTeX
$$N_{\max} = \left\lfloor \frac{4a^2}{\lambda^2} \right\rfloor$$

### Plain-Text Spoken Version
"N max equals the floor of 4 times a squared, divided by lambda squared"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| N_max | Maximum N value | Dimensionless | The largest N value for which sin(theta) <= 1 |
| a | Lattice parameter | Angstroms or nm | Cubic unit cell edge length |
| lambda | X-ray wavelength | Same units as a | Incident radiation wavelength |
| floor() | Floor function | -- | Round down to nearest integer |

### Notes
- Derived from the constraint sin(theta) <= 1 applied to Equation 2
- Not every integer up to N_max is achievable — must verify that N can be expressed as h^2 + k^2 + l^2
- Shorter wavelength (e.g., Mo vs Cu) gives much larger N_max and more accessible reflections
- Example: a = 0.408 nm, Cu K-alpha: N_max = 28; Mo K-alpha: N_max = 131

---

## Equation 6: Nelson-Riley Extrapolation Function

### Name
Nelson-Riley function for precision lattice parameter determination

### LaTeX
$$f(\theta) = \frac{\cos^2\theta}{\sin\theta} + \frac{\cos^2\theta}{\theta}$$

### Plain-Text Spoken Version
"f of theta equals cosine squared theta divided by sine theta, plus cosine squared theta divided by theta"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| f(theta) | Nelson-Riley function | Dimensionless | A function that captures the systematic error dependence on diffraction angle |
| cos^2(theta) | Cosine squared of Bragg angle | Dimensionless | Square of cosine of the Bragg angle |
| sin(theta) | Sine of Bragg angle | Dimensionless | Sine of the Bragg angle |
| theta | Bragg angle | Radians (in the second term) | The Bragg angle; must be in radians for the second term |

### Notes
- Procedure: calculate a from each peak using Equation 3; plot a (y-axis) vs f(theta) (x-axis); fit a straight line; y-intercept (where f = 0, corresponding to theta = 90 degrees) is the best estimate of a
- The function approaches zero as theta approaches 90 degrees, where systematic errors vanish
- High-angle peaks (large theta) give f(theta) closer to zero and therefore more accurate a values
- This method eliminates systematic errors from specimen displacement, absorption, and beam divergence without requiring measurement at theta = 90 degrees (which is physically impossible)
