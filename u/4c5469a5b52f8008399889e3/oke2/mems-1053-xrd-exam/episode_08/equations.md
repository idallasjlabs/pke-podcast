# Full Equation Reference — X-Ray Diffraction Unlocked (Episodes 1-8)

---

## 1. Bremsstrahlung Minimum Wavelength

**Plain text:** lambda_min [nm] = 1.24 / V [kV]

**Variables:**
- λ_min: shortest X-ray wavelength producible at voltage V (nm)
- V: accelerating voltage across the X-ray tube (kV)
- 1.24: the constant hc/e expressed in keV·nm

**Physical meaning:** The maximum-energy X-ray photon is produced when an electron converts all its kinetic energy into a single photon. This sets the short-wavelength cutoff of the Bremsstrahlung spectrum.

**Source:** Cullity & Stock, Chapter 3

**Episode:** Episode 1 — X-Ray Generation and Properties

---

## 2. Bragg's Law

**Plain text:** 2 d_hkl sin(theta) = n lambda

**Variables:**
- d_hkl: interplanar spacing for planes (hkl) (Å or nm)
- θ (theta): Bragg angle — angle between incident beam and crystal planes (degrees or radians)
- n: order of diffraction (positive integer, usually 1)
- λ (lambda): X-ray wavelength (same units as d)

**Physical meaning:** Constructive interference occurs when the path difference between X-rays scattered from adjacent lattice planes equals an integer number of wavelengths. This is the fundamental condition for diffraction.

**Source:** Cullity & Stock, Chapter 3

**Episode:** Episode 2 — Bragg's Law and the Reciprocal Lattice

---

## 3. d-Spacing for Cubic Crystals

**Plain text:** d_hkl = a / sqrt(h^2 + k^2 + l^2)

**Variables:**
- d_hkl: interplanar spacing (Å or nm)
- a: cubic lattice parameter (Å or nm)
- h, k, l: Miller indices (dimensionless integers)
- N = h² + k² + l²

**Physical meaning:** In a cubic crystal, a single lattice parameter a determines all interplanar spacings. Combined with Bragg's Law, this predicts every peak position in a cubic powder pattern.

**Source:** Cullity & Stock, Chapter 3

**Episode:** Episode 2 — Bragg's Law and the Reciprocal Lattice

---

## 4. d-Spacing for Tetragonal Crystals

**Plain text:** 1/d^2 = (h^2 + k^2)/a^2 + l^2/c^2

**Variables:**
- d: interplanar spacing (Å or nm)
- a: lattice parameter in the basal plane (Å or nm)
- c: lattice parameter along the unique axis (Å or nm)
- h, k, l: Miller indices

**Physical meaning:** Tetragonal crystals have a = b but c ≠ a. The h and k indices share one parameter while l uses a different one, reflecting the reduced symmetry compared to cubic.

**Source:** Cullity & Stock, Chapter 10; DeGraef & McHenry, Chapter 12

**Episode:** Episode 7 — Complex Structures (BaTiO3 tetragonal phase)

---

## 5. d-Spacing for Orthorhombic Crystals

**Plain text:** 1/d^2 = h^2/a^2 + k^2/b^2 + l^2/c^2

**Variables:**
- d: interplanar spacing (Å or nm)
- a, b, c: three independent lattice parameters (Å or nm)
- h, k, l: Miller indices

**Physical meaning:** The most general orthogonal case. Each Miller index is scaled by its own lattice parameter. Cubic (a = b = c) and tetragonal (a = b ≠ c) are special cases.

**Source:** Cullity & Stock, Chapter 10

**Episode:** Episode 8 — XRD Exam Review

---

## 6. Atomic Scattering Factor

**Plain text:** f = f(sin(theta)/lambda); f → Z at sin(theta)/lambda = 0

**Variables:**
- f: atomic scattering factor (dimensionless)
- θ (theta): Bragg angle
- λ (lambda): X-ray wavelength
- Z: atomic number (number of electrons for neutral atom)

**Physical meaning:** Measures how strongly an atom scatters X-rays at a given angle relative to a single free electron. At zero angle, all electrons scatter in phase and f = Z. At higher angles, destructive interference among electron positions reduces f.

**Source:** Cullity & Stock, Chapter 4; International Tables Vol. C

**Episode:** Episode 4 — The Structure Factor

---

## 7. Structure Factor

**Plain text:** F_hkl = sum over m of [f_m * exp(2*pi*i*(h*u_m + k*v_m + l*w_m))]

**Variables:**
- F_hkl: structure factor for reflection (hkl) (complex number)
- f_m: atomic scattering factor for atom m (dimensionless)
- u_m, v_m, w_m: fractional coordinates of atom m in the unit cell (0 to 1)
- h, k, l: Miller indices
- i: imaginary unit

**Physical meaning:** The structure factor sums the scattered wave contributions from every atom in the unit cell, accounting for both amplitude (f_m) and phase (determined by atom position). When contributions destructively interfere, F = 0 and the reflection is systematically absent.

**Key identity:** exp(nπi) = (−1)^n for integer n

**Source:** Cullity & Stock, Chapter 4

**Episode:** Episode 4 — The Structure Factor

---

## 8. Intensity from Structure Factor

**Plain text:** |F|^2 = a^2 + b^2 where F = a + ib

**Variables:**
- |F|²: squared modulus of the structure factor (dimensionless)
- a: real part of F (= Re(F))
- b: imaginary part of F (= Im(F))

**Physical meaning:** Observed diffraction intensity is proportional to |F|², not F itself. The phase information is lost in the measurement — this is the crystallographic "phase problem."

**Source:** Cullity & Stock, Chapter 4

**Episode:** Episode 4 — The Structure Factor

---

## 9. Complete Relative Intensity Formula

**Plain text:** I_hkl proportional to |F_hkl|^2 * p_hkl * LP(theta) * exp(-2M)

**Variables:**
- I_hkl: relative integrated intensity of reflection (hkl)
- |F_hkl|²: structure factor squared
- p_hkl: multiplicity factor (number of symmetry-equivalent planes)
- LP(θ): Lorentz-polarization factor
- exp(−2M): Debye-Waller temperature factor; M = 8π² ⟨u²⟩ sin²θ/λ²

**Physical meaning:** Four factors determine observed peak intensity: (1) what atoms are where (F), (2) how many equivalent planes contribute (p), (3) geometric and polarization corrections (LP), and (4) thermal vibration effects (Debye-Waller).

**Source:** Cullity & Stock, Chapter 4-5

**Episode:** Episode 5 — Diffraction Intensities

---

## 10. Lorentz-Polarization Factor

**Plain text:** LP = (1 + cos^2(2*theta)) / (sin^2(theta) * cos(theta))

**Variables:**
- LP: combined Lorentz-polarization factor (dimensionless)
- θ (theta): Bragg angle

**Physical meaning:** Numerator (1 + cos²2θ) is the polarization correction — scattered X-rays are partially polarized. Denominator (sin²θ · cosθ) is the Lorentz factor — accounts for the fraction of crystallites in diffracting orientation and the angular width of the diffraction peak. LP is large at low angles, explaining why low-angle peaks tend to be strong.

**Source:** Cullity & Stock, Chapter 4

**Episode:** Episode 5 — Diffraction Intensities

---

## 11. Scherrer Equation

**Plain text:** B_t = 0.9 * lambda / (t * cos(theta))

**Variables:**
- B_t: FWHM of diffraction peak due to size broadening (**RADIANS**, not degrees)
- 0.9: Scherrer constant (shape-dependent, near unity)
- λ (lambda): X-ray wavelength (Å or nm)
- t: crystallite size — coherent scattering domain dimension (same units as λ)
- θ (theta): Bragg angle

**Physical meaning:** Finite crystallite size causes peak broadening. Smaller crystallites produce broader peaks. Rearranged to find crystallite size: t = 0.9λ/(B_t cosθ). Valid for t ≈ 5–200 nm. Note: t is crystallite size, NOT grain size.

**Conversion:** B_rad = B_degrees × π/180

**Source:** Cullity & Stock, Chapter 10

**Episode:** Episode 6 — Powder XRD Applications

---

## 12. Strain Broadening

**Plain text:** |B_epsilon| = 4 * epsilon * tan(theta)

**Variables:**
- B_ε: peak broadening due to microstrain (radians)
- ε (epsilon): microstrain = Δd/d (dimensionless)
- θ (theta): Bragg angle

**Physical meaning:** Non-uniform strain from dislocations, vacancies, and stacking faults causes d-spacing variations that broaden peaks. Strain broadening grows with tanθ (high-angle sensitivity), unlike size broadening which grows with 1/cosθ. This angular dependence allows separation via Williamson-Hall analysis.

**Williamson-Hall:** B cosθ = 0.9λ/t + 4ε sinθ (plot B cosθ vs sinθ; intercept = size, slope = strain)

**Source:** Cullity & Stock, Chapter 10

**Episode:** Episode 6 — Powder XRD Applications

---

## 13. Thermal Expansion Peak Shift

**Plain text:** delta(2*theta) = -2 * alpha_L * delta_T * tan(theta)

**Variables:**
- Δ(2θ): shift in peak position (radians; convert to degrees by ×180/π)
- α_L: linear coefficient of thermal expansion (K⁻¹)
- ΔT: temperature change (K)
- θ (theta): Bragg angle at the starting temperature

**Physical meaning:** Heating expands the lattice → d increases → 2θ decreases (peaks shift LEFT). The negative sign encodes this: positive ΔT gives negative Δ(2θ). The shift is proportional to tanθ, so high-angle peaks shift more than low-angle peaks.

**Source:** Cullity & Stock, Chapter 10

**Episode:** Episode 6 — Powder XRD Applications
