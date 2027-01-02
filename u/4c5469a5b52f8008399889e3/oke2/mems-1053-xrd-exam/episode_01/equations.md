---
topic: "X-Ray Generation and Properties"
episode: 1
channel: oke2
type: equations
created: "2026-03-26"
---

# Equations: Episode 1 — X-Ray Generation and Properties

---

## Equation 1: Minimum Wavelength (Fundamental Form)

### LaTeX

$$\lambda_{\min} = \frac{hc}{eV}$$

### Plain-Text Spoken Version

> lambda sub min equals h times c divided by e times V.

### Variable Definitions

| Variable | Name | Units | Description |
|----------|------|-------|-------------|
| lambda_min | Minimum wavelength | m (or nm) | Shortest X-ray wavelength producible at voltage V |
| h | Planck's constant | 6.626 x 10^-34 J*s | Fundamental quantum constant |
| c | Speed of light | 2.998 x 10^8 m/s | Speed of electromagnetic radiation in vacuum |
| e | Elementary charge | 1.602 x 10^-19 C | Magnitude of charge on one electron |
| V | Accelerating voltage | V (volts) | Potential difference between cathode and anode |

### Physical Meaning

The minimum wavelength corresponds to the maximum-energy X-ray photon an electron can produce: when all of the electron's kinetic energy (eV) is converted into a single photon (energy = hc/lambda) in one collision. This sets an absolute lower bound on the wavelength. Because only fundamental constants and voltage appear, lambda_min is independent of the target material.

---

## Equation 2: Minimum Wavelength (Convenient Form)

### LaTeX

$$\lambda_{\min} \text{ [nm]} = \frac{1.24}{V \text{ [kV]}}$$

### Plain-Text Spoken Version

> lambda sub min in nanometers equals 1.24 divided by V in kilovolts.

### Variable Definitions

| Variable | Name | Units | Description |
|----------|------|-------|-------------|
| lambda_min | Minimum wavelength | nm | Shortest wavelength from the X-ray tube |
| V | Accelerating voltage | kV | Tube operating voltage in kilovolts |

### Physical Meaning

This is the working form of the minimum wavelength equation with constants pre-combined. At 40 kV: lambda_min = 1.24/40 = 0.031 nm = 0.31 A. At 30 kV: lambda_min = 1.24/30 = 0.0413 nm = 0.413 A. The result does NOT depend on the target element — only on V.

---

## Equation 3: Moseley's Law

### LaTeX

$$\sqrt{\nu} = C(Z - \sigma)$$

### Plain-Text Spoken Version

> The square root of nu equals a constant C times the quantity Z minus sigma.

### Variable Definitions

| Variable | Name | Units | Description |
|----------|------|-------|-------------|
| nu | Characteristic X-ray frequency | Hz (s^-1) | Frequency of the characteristic spectral line |
| C | Proportionality constant | Hz^(1/2) | Depends on which spectral series (K, L, M) |
| Z | Atomic number | dimensionless | Number of protons in the target atom |
| sigma | Screening constant | dimensionless | Shielding by inner electrons; sigma ~ 1 for K-alpha |

### Physical Meaning

Moseley's Law reveals that the characteristic X-ray frequency is a smooth, predictable function of atomic number. The square root relationship arises from hydrogen-like energy levels: the K-shell energy scales as (Z - sigma)^2, and since photon energy is proportional to frequency, the frequency scales as (Z - sigma)^2, and the square root of frequency is linear in (Z - sigma). This law allows identification of elements from their X-ray emission spectra and is the theoretical basis for X-ray fluorescence (XRF) spectroscopy.

---

## Equation 4: K-Alpha Weighted Average

### LaTeX

$$\lambda_{K\alpha} = \frac{2\lambda_{K\alpha_1} + \lambda_{K\alpha_2}}{3}$$

### Plain-Text Spoken Version

> lambda sub K alpha equals the quantity 2 times lambda sub K alpha 1 plus lambda sub K alpha 2, all divided by 3.

### Variable Definitions

| Variable | Name | Units | Description |
|----------|------|-------|-------------|
| lambda_Ka | Weighted-average K-alpha wavelength | nm (or A) | The commonly reported single K-alpha value |
| lambda_Ka1 | K-alpha-1 wavelength | nm (or A) | From 2p(3/2) to 1s transition; stronger line |
| lambda_Ka2 | K-alpha-2 wavelength | nm (or A) | From 2p(1/2) to 1s transition; weaker line |

### Physical Meaning

The K-alpha emission is actually a doublet due to spin-orbit coupling splitting the L-shell into two sub-levels (2p1/2 and 2p3/2). K-alpha-1 is approximately twice as intense as K-alpha-2 because the 2p(3/2) sub-level has 4 degenerate states while 2p(1/2) has 2. The reported "K-alpha" wavelength is the intensity-weighted average, with K-alpha-1 weighted twice. For Co: (2 x 0.178897 + 0.179285) / 3 = 0.179026 nm.

---

## Equation 5: Photon Energy-Wavelength Relationship

### LaTeX

$$E = \frac{hc}{\lambda}$$

### Plain-Text Spoken Version

> E equals h times c divided by lambda.

### Variable Definitions

| Variable | Name | Units | Description |
|----------|------|-------|-------------|
| E | Photon energy | J (or eV) | Energy of one X-ray photon |
| h | Planck's constant | 6.626 x 10^-34 J*s | Fundamental quantum constant |
| c | Speed of light | 2.998 x 10^8 m/s | Speed of light in vacuum |
| lambda | Wavelength | m (or nm, A) | Wavelength of the X-ray photon |

### Physical Meaning

The fundamental relationship between electromagnetic wave energy and wavelength. Shorter wavelength means higher energy. For Cu K-alpha (1.54 A = 0.154 nm): E ~ 8.04 keV. For Mo K-alpha (0.71 A): E ~ 17.4 keV. This equation connects the minimum wavelength formula to conservation of energy: when eV = hc/lambda_min, all kinetic energy becomes one photon.
