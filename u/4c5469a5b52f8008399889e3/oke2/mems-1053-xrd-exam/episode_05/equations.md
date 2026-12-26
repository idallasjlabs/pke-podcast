---
channel: oke2
series: "X-Ray Diffraction Unlocked"
episode: 5
title: "Equations Reference — Diffraction Intensities"
format: equations
created: "2026-03-26"
---

# Episode 5 Equations Reference
## Diffraction Intensities — Chapters 4-5 | MEMS 1053 XRD Exam

---

## Equation 1 — Complete Relative Intensity Formula

### LaTeX

$$I_{hkl} \propto |F_{hkl}|^2 \cdot p_{hkl} \cdot \frac{1 + \cos^2(2\theta)}{\sin^2(\theta) \cdot \cos(\theta)} \cdot e^{-2M}$$

### Spoken Form
"I sub hkl is proportional to the absolute value of F sub hkl, squared, times p sub hkl, times the quantity one plus cosine squared two-theta, divided by sine squared theta times cosine theta, times e to the power of negative two M."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| I_hkl | Integrated intensity | arbitrary | Total area under the diffraction peak for reflection hkl |
| \|F_hkl\|^2 | Structure factor squared | electrons^2 | Encodes atom positions and scattering power in the unit cell |
| p_hkl | Multiplicity factor | dimensionless | Number of equivalent planes {hkl} contributing to the same powder peak |
| (1+cos^2(2theta))/(sin^2(theta)*cos(theta)) | Lorentz-polarization factor | dimensionless | Combined geometric and polarization correction |
| e^(-2M) | Debye-Waller factor | dimensionless | Thermal vibration attenuation |

### Applicability
**Powder diffractometer with flat-plate geometry.** The absorption factor A is constant and cancels in relative intensity calculations. For monochromatic X-rays from a standard lab source (no monochromator polarization correction needed).

### Notes
- For a beam monochromator, the polarization factor becomes (1 + cos^2(2theta_M) * cos^2(2theta)) / (1 + cos^2(2theta_M)), where theta_M is the monochromator Bragg angle
- This formula gives RELATIVE intensities only — absolute intensity requires knowledge of incident beam flux, sample volume, etc.

---

## Equation 2 — Lorentz-Polarization Factor

### LaTeX

$$\text{LP}(\theta) = \frac{1 + \cos^2(2\theta)}{\sin^2(\theta) \cdot \cos(\theta)}$$

### Spoken Form
"L-P equals open parenthesis one plus cosine squared of two-theta close parenthesis, divided by sine squared of theta times cosine of theta."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| 1 + cos^2(2theta) | Polarization factor (numerator) | dimensionless | Partial polarization of X-rays upon scattering from electrons |
| sin^2(theta) | Part of Lorentz factor (denominator) | dimensionless | Related to fraction of crystallites satisfying Bragg condition |
| cos(theta) | Part of Lorentz factor (denominator) | dimensionless | Related to angular range and detector sweep rate |

### Applicability
Standard powder diffractometer geometry (Bragg-Brentano). No monochromator correction included.

### Derivation Note
- **Polarization factor** alone: (1 + cos^2(2theta)) / 2. Arises from Thomson scattering: unpolarized incident beam becomes partially polarized after scattering.
- **Lorentz factor** alone: 1 / (2 * sin^2(theta) * cos(theta)). Accounts for (a) fraction of crystallites within angular acceptance of Bragg condition and (b) rate at which reciprocal lattice point passes through Ewald sphere.
- Combined: LP = polarization * Lorentz = [(1 + cos^2(2theta))/2] * [1/(2 sin^2(theta) cos(theta))] — the constant 1/4 cancels in relative calculations.

---

## Equation 3 — Debye-Waller (Temperature) Factor

### LaTeX

$$e^{-2M}, \quad M = \frac{8\pi^2 \langle u^2 \rangle \sin^2(\theta)}{\lambda^2}$$

### Spoken Form
"e to the power of negative two M, where M equals eight pi squared, times angle-bracket u squared angle-bracket, times sine squared of theta, divided by lambda squared."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| M | Temperature factor exponent argument | dimensionless | Combines thermal vibration amplitude with diffraction geometry |
| <u^2> | Mean square atomic displacement | Angstroms^2 or nm^2 | Thermal average of squared displacement from equilibrium position |
| theta | Bragg angle | degrees or radians | Half the diffraction angle 2theta |
| lambda | X-ray wavelength | Angstroms or nm | Must match units of <u^2> |

### Applicability
All diffraction experiments. More significant at high temperatures and high angles. Often omitted in simplified room-temperature calculations unless specifically requested.

### Derivation Note
Arises from treating each atom as a harmonic oscillator about its equilibrium lattice position. The time-averaged scattering amplitude is reduced by the Fourier transform of the probability distribution of atomic positions, which for isotropic vibrations is a Gaussian with variance <u^2>. The result is an exponential damping factor that depends on sin^2(theta)/lambda^2.

---

## Equation 4 — Multiplicity (Cubic System, Key Families)

### No closed-form equation — determined by symmetry counting

### Spoken Form
"The multiplicity p of a family curly-brace hkl in the cubic system equals the number of distinct planes generated by all permutations and sign changes of the indices h, k, and l."

### Counting Rule

$$p = \frac{48}{n_{\text{repeat}}}$$

where 48 is the order of the cubic point group (m-3m) and n_repeat accounts for repeated indices and zeros.

| Condition | n_repeat | p |
|-----------|---------|---|
| All different, all nonzero (e.g., {321}) | 1 | 48 |
| Two equal, one different, all nonzero (e.g., {211}) | 2 | 24 |
| Two nonzero different, one zero (e.g., {210}) | 2 | 24 |
| Two equal nonzero, one zero (e.g., {110}) | 4 | 12 |
| All equal (e.g., {111}) | 6 | 8 |
| One nonzero, two zeros (e.g., {100}) | 8 | 6 |

### Applicability
Cubic system only. Tetragonal, hexagonal, orthorhombic, etc. have smaller point group orders and different multiplicity tables.

---

## Equation 5 — Lattice Parameter from Indexed Peak (Cubic)

### LaTeX

$$a = d_{hkl} \sqrt{h^2 + k^2 + l^2} = d_{hkl} \sqrt{N}$$

### Spoken Form
"a equals d sub hkl times the square root of h squared plus k squared plus l squared, which equals d sub hkl times the square root of N."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| a | Lattice parameter | Angstroms | Edge length of the cubic unit cell |
| d_hkl | Interplanar spacing | Angstroms | Distance between adjacent (hkl) planes |
| N | h^2 + k^2 + l^2 | dimensionless | Sum of squared Miller indices |

### Applicability
Cubic crystals only. For non-cubic systems, use the appropriate d-spacing formula (e.g., tetragonal: 1/d^2 = (h^2+k^2)/a^2 + l^2/c^2).

---

## Equation 6 — d-Spacing from Bragg's Law

### LaTeX

$$d_{hkl} = \frac{\lambda}{2\sin(\theta)}$$

### Spoken Form
"d sub hkl equals lambda divided by two sine theta."

### Variable Definitions

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| d_hkl | Interplanar spacing | Angstroms | Spacing between diffracting planes |
| lambda | X-ray wavelength | Angstroms | Wavelength of incident radiation |
| theta | Bragg angle | degrees | Half of the measured diffraction angle 2theta |

### Applicability
First-order diffraction (n=1). Derived from 2d sin(theta) = n*lambda with n=1.

---

## Equation 7 — sin^2(theta) Ratio Method for Indexing

### LaTeX

$$\frac{\sin^2(\theta_i)}{\sin^2(\theta_1)} = \frac{N_i}{N_1}$$

### Spoken Form
"Sine squared of theta sub i divided by sine squared of theta sub 1 equals N sub i divided by N sub 1."

### Variable Definitions

| Symbol | Name | Physical Meaning |
|--------|------|-----------------|
| theta_i | Bragg angle of peak i | Measured from diffraction pattern |
| theta_1 | Bragg angle of first peak | Reference (lowest-angle) peak |
| N_i | h^2+k^2+l^2 for peak i | To be determined by indexing |
| N_1 | h^2+k^2+l^2 for first peak | To be determined by indexing |

### Applicability
Cubic crystals only. The ratios of sin^2(theta) values are in the same ratio as the N values.

### Procedure
1. Calculate sin^2(theta) for each peak
2. Divide each by the smallest sin^2(theta)
3. If ratios are integers → those are the N values (check N=7 is absent)
4. If ratios are not integers → multiply by common factor (2 or 3) until all are valid N values
5. Match N sequence to known lattice types: cP, cI, cF
