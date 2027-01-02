---
topic: "X-Ray Generation and Properties"
episode: 1
channel: oke2
type: cheatsheet
created: "2026-03-26"
---

# Cheatsheet: X-Ray Generation and Properties

---

## Core Equations

### Minimum Wavelength (Short-Wavelength Limit)

```
lambda_min = hc / eV = 1.24 / V(kV)   [nm]
```

- Depends ONLY on voltage V — NOT on target material
- At 40 kV: lambda_min = 0.031 nm = 0.31 A

### Moseley's Law

```
sqrt(nu) = C (Z - sigma)
```

- nu = characteristic frequency, Z = atomic number, sigma ~ 1 (K-alpha)
- Higher Z --> higher frequency --> shorter wavelength

### K-Alpha Weighted Average

```
lambda_Ka = (2 * lambda_Ka1 + lambda_Ka2) / 3
```

- K-alpha-1 is ~2x more intense than K-alpha-2 (spin-orbit splitting)

---

## X-Ray Tube Diagram (Schematic)

```
  Cathode (W filament)           Anode (target metal)
       |                              |
       |    electrons --->            |
       |    (accelerated by V)        |
       |                         _____|_____
       |========================|  Cu/Mo/Cr |
       |    high voltage V      |  target   |
       |                        |___________|
                                     |
                                X-rays out
                              (Bremsstrahlung
                            + characteristic)
```

- Cathode: thermionic emission from heated W filament
- Electrons accelerated across voltage gap (20--50 kV)
- Two emission mechanisms at target: Bremsstrahlung (continuous) + characteristic (discrete)

---

## Characteristic Wavelengths Table

| Target | Z  | K-alpha (A) | K-alpha (nm) | K-beta (A) | Common Use |
|--------|----|-------------|-------------|------------|------------|
| Cr     | 24 | 2.2910      | 0.22910     | 2.0849     | Large d-spacings |
| Fe     | 26 | 1.9373      | 0.19373     | 1.7566     | Specialized |
| Co     | 27 | 1.7902      | 0.17903     | 1.6208     | Fe-alloys (avoids fluorescence) |
| Cu     | 29 | 1.5406      | 0.15406     | 1.3922     | Most common lab XRD |
| Mo     | 42 | 0.7107      | 0.07107     | 0.6323     | High-energy, less absorption |

---

## Beta-Filter Recommendations

| X-Ray Source | Beta-Filter Element | Filter Z | Principle |
|-------------|--------------------|---------|----|
| Cr (Z=24)   | V (Z=23)           | 23      | V K-edge between Cr K-alpha and K-beta |
| Fe (Z=26)   | Mn (Z=25)          | 25      | Mn K-edge between Fe K-alpha and K-beta |
| Co (Z=27)   | Fe (Z=26)          | 26      | Fe K-edge between Co K-alpha and K-beta |
| Cu (Z=29)   | Ni (Z=28)          | 28      | Ni K-edge between Cu K-alpha and K-beta |
| Mo (Z=42)   | Zr (Z=40)          | 40      | Zr K-edge between Mo K-alpha and K-beta |

**Rule**: beta-filter element has Z = Z_source - 1 (or - 2 for Mo)

---

## X-Ray Interactions with Matter

| Interaction | Type | Wavelength Change | Phase | Role in XRD |
|------------|------|-------------------|-------|-------------|
| Absorption | Photoelectric | Photon destroyed | — | Sample attenuation |
| Thomson | Coherent/elastic | Same | Preserved | **Diffraction** (constructive interference) |
| Compton | Incoherent/inelastic | Longer | Lost | Background noise |
| Fluorescence | Secondary emission | New characteristic | Random | Background noise |

---

## Why Co for Fe-Alloys?

```
Fe K-edge:     0.1743 nm  (absorption threshold)
Cu K-alpha:    0.1541 nm  (SHORTER --> HIGHER energy --> ABOVE Fe K-edge --> FLUORESCENCE!)
Co K-alpha:    0.1789 nm  (LONGER --> LOWER energy --> BELOW Fe K-edge --> NO fluorescence)
```

**Rule**: source K-alpha wavelength must be LONGER than sample K-edge to avoid fluorescence.

---

## HW5 Q1 Quick Answers

| Part | Answer | Points |
|------|--------|--------|
| a | lambda_min = 1.24/40 = 0.031 nm. No change for different target. | 3 |
| b | White radiation = continuous Bremsstrahlung spectrum (lambda_min to infinity) | 2 |
| c | 0.179026 nm = weighted avg of K-alpha doublet: (2*0.178897 + 0.179285)/3. Co avoids Fe fluorescence. | 3 |

---

## Key Constants

| Constant | Symbol | Value |
|----------|--------|-------|
| Planck's constant | h | 6.626 x 10^-34 J*s |
| Speed of light | c | 2.998 x 10^8 m/s |
| Elementary charge | e | 1.602 x 10^-19 C |
| hc/e conversion | — | 1.24 keV*nm |
