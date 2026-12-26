---
topic: "The Structure Factor — What Controls Whether a Peak Exists"
episode: 4
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
type: equations_reference
created: "2026-03-26"
---

# Equations Reference: Episode 4 — The Structure Factor

---

## Equation 1: Atomic Scattering Factor (Forward Scattering Limit)

### Name
Atomic scattering factor at zero angle

### LaTeX
$$f\bigg|_{\sin\theta/\lambda = 0} = Z$$

### Plain-Text Spoken Version
"f evaluated at sin-theta divided by lambda equals zero... equals Z, the atomic number"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| f | Atomic scattering factor | Dimensionless (electron units) | Ratio of amplitude scattered by one atom to amplitude scattered by one free electron |
| Z | Atomic number | Dimensionless | Number of electrons in the neutral atom; at zero angle, all Z electrons scatter in phase |
| theta (θ) | Bragg angle | Degrees or radians | Half the diffraction angle 2θ |
| lambda (λ) | X-ray wavelength | Angstroms or nm | Wavelength of the incident X-ray beam |

### Notes
- At sin(theta)/lambda = 0, all electrons scatter in phase regardless of their spatial distribution
- As sin(theta)/lambda increases, f decreases because electrons at different positions go out of phase
- Values are tabulated in International Tables for Crystallography and Cullity Appendix 3
- Common values at sin(theta)/lambda = 0: Al = 13, Fe = 26, Cu = 29, Si = 14
- For ions, use the electron count of the ion: Na+ has 10 electrons (f = 10), Cl- has 18 electrons (f = 18)

---

## Equation 2: Structure Factor (Exponential Form)

### Name
Structure factor for reflection (hkl)

### LaTeX
$$F_{hkl} = \sum_{m=1}^{N} f_m \, \exp\!\bigl[2\pi i\,(h\,u_m + k\,v_m + l\,w_m)\bigr]$$

### Plain-Text Spoken Version
"F sub h-k-l equals the sum over all atoms m in the unit cell of f sub m times e to the power of 2 pi i times the quantity h times u sub m plus k times v sub m plus l times w sub m"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| F_hkl | Structure factor | Electron units (complex) | Resultant amplitude and phase of X-rays scattered by one unit cell for reflection (hkl) |
| f_m | Atomic scattering factor of atom m | Electron units | Scattering amplitude of the m-th atom at the relevant sin(theta)/lambda |
| h, k, l | Miller indices | Dimensionless (integers) | Identify the diffracting plane family |
| u_m, v_m, w_m | Fractional coordinates of atom m | Dimensionless (0 to 1) | Position of atom m within the unit cell expressed as fractions of the lattice parameters a, b, c |
| N | Number of atoms in unit cell | Dimensionless | Total count of atoms in one conventional unit cell |
| i | Imaginary unit | — | sqrt(-1) |

### Notes
- F_hkl is a complex number: it has both magnitude and phase
- The phase of each atom's contribution is determined entirely by its position (u,v,w) and the reflection indices (h,k,l)
- The amplitude of each atom's contribution is its scattering factor f_m
- Different atomic species contribute different f values — you cannot factor f out of the sum for multi-species crystals
- For a monatomic crystal with all atoms identical, f can be factored out: F = f * (geometric sum)

---

## Equation 3: Structure Factor (Trigonometric Form)

### Name
Structure factor in real and imaginary parts

### LaTeX
$$F_{hkl} = \sum_{m} f_m \bigl[\cos 2\pi(hu_m + kv_m + lw_m) + i\,\sin 2\pi(hu_m + kv_m + lw_m)\bigr] = a + ib$$

### Plain-Text Spoken Version
"F equals the sum over all atoms m of f sub m times the quantity cosine of 2 pi times h-u plus k-v plus l-w, plus i times sine of 2 pi times h-u plus k-v plus l-w. This equals a plus i times b."

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| a | Real part of F | Electron units | Sum of f_m * cos(phase) for all atoms; represents the in-phase component |
| b | Imaginary part of F | Electron units | Sum of f_m * sin(phase) for all atoms; represents the out-of-phase component |

### Notes
- This is Euler's formula applied to the exponential form
- This form is preferred for hand calculations on exams
- a = sum of f_m * cos(2*pi*(hu_m + kv_m + lw_m))
- b = sum of f_m * sin(2*pi*(hu_m + kv_m + lw_m))

---

## Equation 4: Intensity from Structure Factor

### Name
Structure factor magnitude squared

### LaTeX
$$|F_{hkl}|^2 = a^2 + b^2 = F_{hkl} \cdot F_{hkl}^*$$

### Plain-Text Spoken Version
"The magnitude squared of F sub h-k-l equals a squared plus b squared, which also equals F times F-conjugate"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| \|F_hkl\|^2 | Structure factor magnitude squared | Electron units squared | Proportional to the diffracted intensity for reflection (hkl) |
| a | Real part of F | Electron units | See Equation 3 |
| b | Imaginary part of F | Electron units | See Equation 3 |
| F* | Complex conjugate of F | Electron units | a - ib; obtained by replacing i with -i |

### Notes
- Intensity I_hkl is proportional to |F_hkl|^2 (times multiplicity, LP factor, temperature factor)
- |F|^2 is always real and non-negative
- If |F|^2 = 0, the peak is systematically absent
- For monatomic FCC: |F|^2 = 16f^2 for all allowed reflections
- For monatomic BCC: |F|^2 = 4f^2 for all allowed reflections

---

## Equation 5: Exponential Identity

### Name
Euler identity for integer multiples of pi

### LaTeX
$$e^{n\pi i} = (-1)^n \quad \text{for integer } n$$

### Plain-Text Spoken Version
"e to the power of n pi i equals negative one raised to the power n, where n is any integer"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| n | Integer | Dimensionless | Any positive, negative, or zero integer |

### Notes
- This is the single most important identity for simplifying structure factor calculations
- When n is even: e^(n*pi*i) = +1
- When n is odd: e^(n*pi*i) = -1
- In BCC structure factor: n = h+k+l
- In FCC structure factor: n = h+k, h+l, or k+l
- Special case: e^(2*pi*i*m) = 1 for any integer m (full rotation in complex plane)

---

## Equation 6: BCC Structure Factor

### Name
Structure factor for body-centered cubic (monatomic)

### LaTeX
$$F_{hkl} = f\bigl[1 + (-1)^{h+k+l}\bigr] = \begin{cases} 2f & h+k+l \text{ even} \\ 0 & h+k+l \text{ odd} \end{cases}$$

### Plain-Text Spoken Version
"F equals f times the quantity 1 plus negative-one to the power h plus k plus l. This equals 2f when h plus k plus l is even, and zero when h plus k plus l is odd."

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| f | Atomic scattering factor | Electron units | Same element at both BCC positions |

### Notes
- Derived from atoms at (0,0,0) and (1/2,1/2,1/2)
- |F|^2 = 4f^2 for all allowed reflections
- First allowed reflections: (110), (200), (211), (220), (310), (222)
- N sequence: 2, 4, 6, 8, 10, 12, 14...

---

## Equation 7: FCC Structure Factor

### Name
Structure factor for face-centered cubic (monatomic)

### LaTeX
$$F_{hkl} = f\bigl[1 + (-1)^{h+k} + (-1)^{h+l} + (-1)^{k+l}\bigr] = \begin{cases} 4f & h,k,l \text{ all even or all odd} \\ 0 & h,k,l \text{ mixed} \end{cases}$$

### Plain-Text Spoken Version
"F equals f times the quantity 1 plus negative-one-to-the-h-plus-k plus negative-one-to-the-h-plus-l plus negative-one-to-the-k-plus-l. This equals 4f when h, k, l are all even or all odd — unmixed — and zero when they are mixed."

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| f | Atomic scattering factor | Electron units | Same element at all four FCC positions |

### Notes
- Derived from atoms at (0,0,0), (1/2,1/2,0), (1/2,0,1/2), (0,1/2,1/2)
- |F|^2 = 16f^2 for all allowed reflections
- "Unmixed" means all indices have the same parity (all even or all odd)
- "Mixed" means at least one index has different parity from the others
- First allowed reflections: (111), (200), (220), (311), (222)
- N sequence: 3, 4, 8, 11, 12, 16, 19, 20...

---

## Equation 8: Diamond Cubic Structure Factor

### Name
Structure factor for diamond cubic (Si, Ge, C-diamond)

### LaTeX
$$F_{hkl} = f \cdot S_{FCC} \cdot \bigl[1 + e^{i\pi(h+k+l)/2}\bigr]$$

where $S_{FCC} = 1 + (-1)^{h+k} + (-1)^{h+l} + (-1)^{k+l}$

### Plain-Text Spoken Version
"F equals f times the FCC geometric sum times the quantity 1 plus e to the power of i pi times h plus k plus l divided by 2"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| S_FCC | FCC geometric factor | Dimensionless | = 4 for unmixed, 0 for mixed |

### Notes
- Two-atom motif at (0,0,0) and (1/4,1/4,1/4) on FCC lattice
- Mixed indices: F = 0 (FCC rule still applies)
- h+k+l = 4n (unmixed): |F|^2 = 64f^2 (strongest)
- h+k+l = odd, all odd (unmixed): |F|^2 = 32f^2 (intermediate)
- h+k+l = 4n+2 (unmixed): |F|^2 = 0 (additional extinction)
- Absent compared to FCC: (200) where h+k+l=2, (222) where h+k+l=6
- First allowed: (111), (220), (311), (400), (331), (422)

---

## Equation 9: Rock Salt (NaCl-type) Structure Factor

### Name
Structure factor for NaCl-type structure

### LaTeX
$$F_{hkl} = S_{FCC} \cdot \bigl[f_{\text{cat}} + f_{\text{an}} \cdot (-1)^{h+k+l}\bigr]$$

### Plain-Text Spoken Version
"F equals the FCC geometric factor times the quantity f-cation plus f-anion times negative-one to the power h plus k plus l"

### Variables

| Symbol | Name | Units | Physical Meaning |
|--------|------|-------|-----------------|
| f_cat | Cation scattering factor | Electron units | e.g., f_Na+ or f_K+ |
| f_an | Anion scattering factor | Electron units | e.g., f_Cl- |

### Notes
- Cation at (0,0,0) + FCC; anion at (1/2,1/2,1/2) + FCC
- Mixed indices: F = 0 (FCC centering)
- All even (unmixed): F = 4(f_cat + f_an) — strong
- All odd (unmixed): F = 4(f_cat - f_an) — depends on species difference
- KCl paradox: f_K+ approximately equals f_Cl- so all-odd peaks vanish; pattern appears simple cubic
- NaCl: f_Na+ (10e) differs from f_Cl- (18e) so all-odd peaks are present but weak
