---
topic: "X-Ray Generation and Properties"
episode: 1
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
created: "2026-03-26"
---

# Show Notes: Episode 1 — X-Ray Generation and Properties

---

## Episode Summary

Professor T covers the fundamentals of X-ray generation and properties for MEMS 1053. Starting with the discovery of X-rays by Roentgen in 1895, the episode explains what X-rays are, how they are produced in laboratory X-ray tubes, the difference between Bremsstrahlung (white) radiation and characteristic radiation, Moseley's Law, and the four ways X-rays interact with matter. The episode concludes with a complete worked solution to HW5 Question 1, covering minimum wavelength calculation, white radiation definition, and the Co K-alpha doublet averaging explanation.

---

## Key Concepts

### What Are X-Rays?
- Electromagnetic radiation with wavelengths 0.01 -- 10 nm (0.1 -- 100 A)
- Wavelength comparable to interatomic spacings in crystals (0.1 -- 0.5 nm), enabling diffraction
- Historical milestones: Roentgen (1895), Laue (1912), Bragg (1913)

### X-Ray Tube Operation
- **Cathode**: heated tungsten filament emits electrons (thermionic emission)
- **Anode (target)**: metal that produces X-rays when bombarded (Cu, Mo, Cr, Co, Fe)
- **Accelerating voltage**: 20 -- 50 kV typical, determines electron kinetic energy

### Two Types of X-Ray Emission
1. **Bremsstrahlung (white radiation)**: continuous spectrum from electron deceleration by nuclei; has a sharp short-wavelength cutoff at lambda_min
2. **Characteristic radiation**: discrete spectral lines from inner-shell electron transitions; K-alpha (L to K) and K-beta (M to K)

### K-Alpha Doublet
- K-alpha-1: 2p(3/2) to 1s transition (stronger, ~2x intensity)
- K-alpha-2: 2p(1/2) to 1s transition (weaker)
- Reported wavelength is the intensity-weighted average: lambda_Ka = (2*lambda_Ka1 + lambda_Ka2) / 3

### Moseley's Law
- sqrt(nu) = C(Z - sigma): characteristic frequency scales with atomic number
- Higher Z = shorter wavelength = higher energy characteristic X-rays
- Foundation of X-ray fluorescence (XRF) element identification

### X-Ray Interactions with Matter
1. **Absorption** (photoelectric effect): photon absorbed, core electron ejected
2. **Thomson scattering** (coherent/elastic): same wavelength, definite phase — responsible for diffraction
3. **Compton scattering** (incoherent/inelastic): wavelength increases, phase lost — contributes to background
4. **Fluorescence**: absorbed X-ray causes secondary characteristic emission — raises background

### Source and Filter Selection
- **Beta-filter**: removes K-beta while transmitting K-alpha (e.g., Ni filter for Cu radiation)
- **Co source for Fe-alloys**: Co K-alpha energy is below the Fe K-absorption edge, preventing fluorescence
- **Cu source problem with Fe**: Cu K-alpha energy exceeds Fe K-edge, causing intense fluorescence background

---

## Equations

| Equation | Variables | Use |
|----------|-----------|-----|
| lambda_min = hc / eV = 1.24 / V(kV) nm | V = accelerating voltage (kV) | Short-wavelength limit of X-ray tube |
| sqrt(nu) = C(Z - sigma) | nu = frequency, Z = atomic number, sigma ~ 1 for K-alpha | Moseley's Law — relate characteristic X-ray frequency to element |
| lambda_Ka = (2*lambda_Ka1 + lambda_Ka2) / 3 | Ka1, Ka2 = individual doublet wavelengths | Weighted-average K-alpha wavelength |

---

## Real-World Examples

1. **Hospital X-ray imaging**: tungsten anode, 50--100 kV, Bremsstrahlung for absorption contrast imaging
2. **Airport security scanners**: same principle as medical X-rays, materials classified by atomic number and density
3. **Synchrotron light sources**: 10^12x brighter than lab tubes, tunable wavelength, used for protein crystallography
4. **XRF analyzers**: handheld devices using fluorescence + Moseley's Law to identify alloy composition in seconds

---

## Homework Problems Covered

### HW5 Q1 (8 points)
- **Q1a** (3 pts): lambda_min at 40 kV = 0.031 nm; does NOT change with target material
- **Q1b** (2 pts): white radiation = continuous Bremsstrahlung spectrum from electron deceleration
- **Q1c** (3 pts): Co recommended for Fe-alloys (avoids fluorescence); 0.179026 nm = weighted average of K-alpha doublet

---

## Key Takeaways

1. X-ray wavelengths match atomic spacings — that is why diffraction works
2. Bremsstrahlung = continuous spectrum; characteristic radiation = discrete peaks
3. lambda_min = 1.24 / V(kV) nm — depends only on voltage, NOT target material
4. Moseley's Law: sqrt(nu) proportional to (Z - sigma) — higher Z gives shorter wavelength
5. Choose your X-ray source to avoid sample fluorescence — Co for Fe-alloys

---

## References

- Cullity & Stock, *Elements of X-Ray Diffraction*, 3rd ed., Chapter 3
- De Graef & McHenry, *Structure of Materials*, Chapters 11--12
- MEMS 1053 Week 7 Lectures (L18--L19)
