# The Transformation Files -- Master Equation Sheet

*MEMS 1063 Phase Transformations in Metals and Alloys -- Exam 2 Study Guide*

**Textbook:** Porter, D.A., Easterling, K.E., & Sherif, M.Y. (2022). *Phase Transformations in Metals and Alloys* (4th ed.). CRC Press. ISBN 9780367430344.

---

## Chapter 2: Diffusion

### Fick's First Law

$$J = -D \frac{dC}{dx}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| J | Diffusion flux | mol/m^2*s | Amount of material crossing 1 m^2 of cross-section per second |
| D | Diffusivity | m^2/s | Atomic mobility in this host at this temperature |
| dC/dx | Concentration gradient | mol/m^4 | Spatial rate of change of composition |

**Physical meaning:** At steady state, the flux of atoms is proportional to the negative concentration gradient. Atoms flow from high concentration to low concentration. Analogous to Fourier's law of heat conduction (q = -k dT/dx).

**When to use:** Steady-state diffusion only -- composition profile is not changing with time.

---

### Fick's Second Law

$$\frac{\partial C}{\partial t} = D \frac{\partial^2 C}{\partial x^2}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| dC/dt | Time derivative of concentration | mol/m^3*s | Rate at which composition changes at a fixed point |
| D | Diffusivity | m^2/s | Assumed constant (concentration-independent) |
| d^2C/dx^2 | Second spatial derivative | mol/m^5 | Curvature of the concentration profile |

**Physical meaning:** Where the profile is concave up (valley), concentration increases over time -- valleys fill in. Where the profile is concave down (peak), concentration decreases -- peaks erode. Derived from Fick's First Law plus conservation of mass.

**When to use:** Non-steady-state (transient) diffusion -- composition profile is evolving with time.

---

### Error Function Solution (Semi-Infinite Solid)

$$\frac{C(x,t) - C_0}{C_s - C_0} = 1 - \text{erf}\!\left(\frac{x}{2\sqrt{Dt}}\right)$$

Equivalent form:

$$C(x,t) = C_s - (C_s - C_0) \, \text{erf}\!\left(\frac{x}{2\sqrt{Dt}}\right)$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| C(x,t) | Concentration at depth x after time t | wt% | The unknown we solve for |
| C_0 | Initial bulk concentration | wt% | Composition before diffusion begins |
| C_s | Surface concentration | wt% | Held constant at x = 0 (boundary condition) |
| x | Depth from surface | m | Must convert from mm |
| t | Time | s | Must convert from hours |
| D | Diffusivity at temperature T | m^2/s | From Arrhenius equation |
| 2*sqrt(Dt) | Diffusion length | m | Characteristic penetration depth |
| erf | Error function | dimensionless | Tabulated; erf(0) = 0, erf(inf) = 1 |

**Boundary conditions satisfied:**
- At x = 0: erf(0) = 0, so C(0,t) = C_s
- At x -> inf: erf(inf) = 1, so C(inf,t) = C_0
- At t = 0: erf(x/0) = erf(inf) = 1, so C(x,0) = C_0

**Key erf values (memorize):**

| z | erf(z) |
|---|--------|
| 0 | 0.000 |
| 0.25 | 0.276 |
| 0.50 | 0.520 |
| 0.75 | 0.711 |
| 1.00 | 0.843 |
| 1.25 | 0.923 |
| 1.50 | 0.966 |
| 2.00 | 0.995 |

---

### Arrhenius Diffusivity

$$D = D_0 \exp\!\left(\frac{-Q}{RT}\right)$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| D | Diffusivity | m^2/s | What we calculate at temperature T |
| D_0 | Pre-exponential factor | m^2/s | Jump attempt frequency * geometry; ~temperature-independent |
| Q | Activation energy | J/mol | Energy barrier for one atomic jump |
| R | Universal gas constant | 8.314 J/mol*K | Always 8.314 |
| T | Absolute temperature | K | Must convert: T[K] = T[C] + 273 |

**Linearized form (Arrhenius plot):**

$$\ln D = \ln D_0 - \frac{Q}{R} \cdot \frac{1}{T}$$

Plot ln(D) on y-axis vs. 1/T on x-axis: slope = -Q/R, intercept = ln(D_0).

**Physical meaning:** Diffusivity increases exponentially with temperature because more atoms have sufficient thermal energy to overcome the activation barrier Q. Always use Kelvin.

---

### Activation Energy from Two Measurements

$$Q = \frac{-R \cdot \ln(D_1/D_2)}{1/T_1 - 1/T_2}$$

| Variable | Name | Units |
|----------|------|-------|
| Q | Activation energy (to find) | J/mol |
| R | 8.314 | J/mol*K |
| D_1, D_2 | Diffusivities at T_1 and T_2 | m^2/s |
| T_1, T_2 | Temperatures in Kelvin | K |

**Sign check:** Q must always be positive. If T_1 < T_2, then D_1 < D_2, ln(D_1/D_2) < 0, and the double negative gives Q > 0.

---

### Homogenization Time

$$t_{\text{hom}} \approx \frac{(\lambda/2)^2}{\pi^2 D_S}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| t_hom | Homogenization time | s | Time to substantially smooth composition fluctuation |
| lambda | Secondary dendrite arm spacing | m | Full wavelength of composition wave |
| lambda/2 | Half-spacing | m | Diffusion distance required (core to boundary) |
| pi^2 ~ 9.87 | Geometric factor | -- | From Fourier series solution |
| D_S | Solid-state diffusivity at T_hom | m^2/s | From Arrhenius equation |

**Scaling rules:**
- t_hom proportional to lambda^2 -- halving DAS cuts time by 4x
- t_hom proportional to 1/D_S -- increasing T by 50 C can reduce time by 2-5x

---

## Chapter 3: Crystal Interfaces

### Interfacial Free Energy

$$\gamma = \frac{\Delta G_{\text{interface}}}{A}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| gamma | Interfacial free energy | J/m^2 | Energy penalty per unit area of interface |
| Delta_G_interface | Excess Gibbs free energy | J | Total excess energy due to interface |
| A | Interfacial area | m^2 | Area of the interface |

**Physical meaning:** Systems minimize total interfacial area to reduce total energy, driving precipitate coarsening and grain growth. Typical values: coherent 10-200 mJ/m^2, semi-coherent 200-500 mJ/m^2, incoherent 500-1000 mJ/m^2.

---

### Misfit Parameter

$$\delta = \frac{d_\beta - d_\alpha}{d_\alpha}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| delta | Misfit parameter | dimensionless | Fractional difference in interplanar spacing |
| d_beta | Precipitate interplanar spacing | m, nm, or A | Spacing in the beta precipitate phase |
| d_alpha | Matrix interplanar spacing | m, nm, or A | Spacing in the alpha matrix phase |

**Physical meaning:** Positive delta means precipitate spacing exceeds matrix. Controls dislocation spacing at semi-coherent interfaces and the rate of coherency strain energy accumulation.

---

### Misfit Dislocation Spacing

$$D = \frac{b}{\delta}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| D | Misfit dislocation spacing | m or nm | Distance between adjacent misfit dislocations |
| b | Burgers vector magnitude | m or nm | Unit slip distance; for FCC metals b = a/sqrt(2) |
| delta | Misfit parameter | dimensionless | From misfit parameter equation |

**Physical meaning:** Higher mismatch (larger delta) -> smaller D -> more dislocations per unit length -> higher structural contribution to interfacial energy.

---

### Semi-Coherent Interfacial Energy

$$\gamma_{\text{semi}} = \gamma_{\text{chemical}} + \gamma_{\text{structural}}$$

where:

$$\gamma_{\text{structural}} \propto \frac{1}{D} = \frac{\delta}{b}$$

**Physical meaning:** Coherent interfaces have gamma_structural = 0. Semi-coherent interfaces have both chemical and structural contributions. Incoherent interfaces have both maximized.

---

### Read-Shockley Model (Low-Angle Grain Boundary Energy)

$$\gamma_{GB} = \gamma_0 \theta (A - \ln \theta)$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| gamma_GB | Grain boundary energy | J/m^2 | Energy per unit area |
| gamma_0 | Material-dependent constant | J/m^2 | Related to elastic properties |
| theta | Misorientation angle | radians | Angle between adjacent grains |
| A | Core energy parameter | dimensionless | Material constant |

**Physical meaning:** Valid for low-angle grain boundaries (theta < ~15 degrees) where the boundary is an array of dislocations. Energy increases roughly linearly at small angles, then saturates at the high-angle transition.

---

### Dihedral Angle (Triple Junction)

$$\cos\!\left(\frac{\theta}{2}\right) = \frac{\gamma_{GB}}{2\gamma_{SL}}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| theta | Dihedral angle | degrees or radians | Angle at the triple junction |
| gamma_GB | Grain boundary energy | J/m^2 | Energy of the grain boundary |
| gamma_SL | Solid-liquid or solid-solid interfacial energy | J/m^2 | Energy of the other two interfaces |

**Physical meaning:** Small dihedral angle (approaching 0) means the second phase wets the grain boundary. Large angle (approaching 180) means compact particles that do not spread along boundaries.

---

### Classical Nucleation Barrier

$$\Delta G^* = \frac{16}{3} \pi \frac{\gamma^3}{(\Delta G_v)^2}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| Delta_G* | Nucleation activation energy | J | Height of the free energy barrier for critical nucleus |
| gamma | Interfacial energy | J/m^2 | Appears CUBED -- the critical scaling relationship |
| Delta_G_v | Volumetric driving force | J/m^3 | Free energy difference per unit volume |

**Physical meaning:** Halving gamma reduces Delta_G* by a factor of 8. This is why coherent interfaces (low gamma) produce profuse nucleation -- the gamma^3 scaling dominates. Explains Ostwald's Rule of Stages.

---

### Jackson Alpha Factor

$$\alpha = \frac{\xi \Delta H_f}{R T_m}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| alpha | Jackson alpha factor | dimensionless | Predicts rough vs. faceted interface |
| xi | Crystallographic factor | dimensionless | ~1 for close-packed planes |
| Delta_H_f | Molar enthalpy of fusion | J/mol | Heat released on solidification |
| R | Gas constant | 8.314 J/mol*K | |
| T_m | Equilibrium melting temperature | K | |

**Physical meaning:** alpha < 2: rough interface, dendritic growth (metals: Al, Cu, Fe). alpha > 2: faceted interface, geometric crystal faces (Si, Bi, diamond).

---

## Chapter 4: Solidification

### Entropy of Fusion

$$\Delta S_f = \frac{L_f}{T_m} = \frac{\Delta H_f}{T_m}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| Delta_S_f | Entropy of fusion | J/mol*K | Disorder gained when solid melts |
| L_f | Latent heat of fusion | J/mol | Enthalpy change on melting |
| T_m | Melting temperature | K | Equilibrium melting point |

**Richard's Rule:** For simple metals (FCC, BCC, HCP), Delta_S_f ~ R = 8.314 J/mol*K. Silicon (Delta_S_f = 3.31R) violates this rule due to covalent bonding.

---

### Equilibrium Partition Coefficient

$$k_0 = \frac{C_S}{C_L}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| k_0 | Partition coefficient | dimensionless | Ratio of solid to liquid composition at interface |
| C_S | Solid composition at solidus | wt% | |
| C_L | Liquid composition at liquidus | wt% | |

**Physical meaning:** For K < 1, the solid rejects solute into the liquid. Cu in Al: K = 0.17 (strong rejection). Ni in Fe: K ~ 0.95 (weak rejection). Read directly from the phase diagram.

---

### Lever Rule (Solid Fraction)

$$f_S = \frac{C_L - C_0}{C_L - C_S}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| f_S | Fraction solid | dimensionless | Mass fraction of solid at current temperature |
| C_L | Liquid composition | wt% | At current temperature |
| C_0 | Overall alloy composition | wt% | |
| C_S | Solid composition | wt% | At current temperature |

**Physical meaning:** Assumes complete diffusion in both solid and liquid -- full thermodynamic equilibrium. Idealized case; real solidification rarely achieves this.

---

### Scheil Equation (Non-Equilibrium Solidification)

$$C_S^* = k_0 \, C_0 \, (1 - f_S)^{k_0 - 1}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| C_S* | Instantaneous solid composition at interface | wt% | Composition of the solid forming right now |
| k_0 | Partition coefficient | dimensionless | |
| C_0 | Initial alloy composition | wt% | |
| f_S | Fraction solid | dimensionless | 0 to 1 |

**Assumptions:** No diffusion in solid, complete mixing in liquid, local equilibrium at interface. As f_S -> 1, C_S* diverges -- physically, the last liquid reaches eutectic composition.

**Key result for Al-4%Cu:** First solid at 0.68 wt% Cu (K*C_0). Eutectic forms at f_S ~ 0.92 when liquid reaches 33 wt% Cu.

---

### Constitutional Supercooling Criterion

For a stable planar front (avoid CS):

$$\frac{G}{v} \geq \frac{-m_L \cdot C_0 \cdot (1-k_0)}{D_L \cdot k_0}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| G | Temperature gradient in liquid | K/m | Rate of temperature increase moving away from interface |
| v | Front velocity | m/s | Speed of advancing solid-liquid interface |
| m_L | Liquidus slope | K/wt% | Negative for systems where solute depresses liquidus |
| C_0 | Bulk alloy composition | wt% | |
| k_0 | Partition coefficient | dimensionless | |
| D_L | Diffusivity of solute in liquid | m^2/s | |

**Physical meaning:** When G/v drops below the critical value, the liquid ahead of the front is constitutionally supercooled. The planar front breaks down: first into cells, then into dendrites.

**Control strategies:** Increase G (steeper gradient) or decrease v (slower growth) to maintain stability. Increasing K toward 1 or increasing D_L also helps.

---

### Steady-State Solute Profile at Planar Front

$$C_L(x) = \frac{C_0}{k_0}\left[k_0 + (1-k_0) \, e^{-vx/D_L}\right]$$

Equivalent form:

$$C_L(x) = C_0 + \frac{C_0}{k_0}(1-k_0) \, e^{-vx/D_L}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| C_L(x) | Liquid concentration at position x | wt% | Solute profile ahead of front |
| x | Distance from interface into liquid | m | x = 0 at interface |
| C_0 | Bulk alloy composition | wt% | Value at x -> infinity |
| k_0 | Partition coefficient | dimensionless | |
| v | Front velocity | m/s | |
| D_L | Liquid diffusivity | m^2/s | |
| C_0/k_0 | Interface concentration | wt% | Maximum enrichment; always > C_0 for K < 1 |
| D_L/v | Boundary layer thickness (delta) | m | Characteristic decay length |

**Key locations:**
- x = 0 (interface): C_L = C_0/k_0
- x = D_L/v (one boundary layer): 37% of maximum excess enrichment remains
- x -> infinity: C_L = C_0

**Derived from:** D_L * d^2C/dx^2 + v * dC/dx = 0 (steady-state diffusion in moving reference frame) with boundary conditions C_L(infinity) = C_0 and mass balance at interface.

---

### Diffusion Boundary Layer Thickness

$$\delta = \frac{D_L}{v}$$

| Variable | Name | Units | Physical Meaning |
|----------|------|-------|-----------------|
| delta | Boundary layer thickness | m | e-folding length of exponential solute decay |
| D_L | Liquid diffusivity | m^2/s | Higher D_L -> thicker layer |
| v | Front velocity | m/s | Higher v -> thinner layer |

---

### Coherency Strain Energy vs. Dislocation Energy (Coherency Loss Criterion)

$$E_{\text{coherency}} \approx \frac{8}{3} \pi G \delta^2 r^3 \cdot f$$

$$E_{\text{dislocation}} \approx \frac{G b^2}{2(1-\nu)} \cdot 2\pi r \cdot \ln\!\left(\frac{r}{b}\right)$$

**Key scaling:** E_coherency proportional to r^3, E_dislocation proportional to r. Because r^3 grows faster than r, there is always a crossover radius r_crit where coherency is lost.

**Consequence:** Smaller delta -> r_crit is larger -> precipitates stay coherent to larger sizes. This is why Ni superalloy compositions are tuned for minimum delta.

---

## Quick Reference Table

| Equation | Formula | When to Use |
|----------|---------|-------------|
| Fick's First Law | J = -D dC/dx | Steady-state flux calculation |
| Fick's Second Law | dC/dt = D d^2C/dx^2 | Transient diffusion setup |
| Error Function Solution | (C-C_0)/(C_s-C_0) = 1-erf(x/2*sqrt(Dt)) | Find C(x,t) with constant surface BC |
| Arrhenius | D = D_0 exp(-Q/RT) | Calculate D at any temperature |
| Q Extraction | Q = -R ln(D_1/D_2) / (1/T_1 - 1/T_2) | Find Q from two measurements |
| Homogenization Time | t_hom = (lambda/2)^2 / (pi^2 D_S) | Time to eliminate coring |
| Interfacial Energy | gamma = Delta_G / A | Define interface energy |
| Misfit Parameter | delta = (d_beta - d_alpha) / d_alpha | Calculate lattice mismatch |
| Dislocation Spacing | D = b / delta | Spacing of misfit dislocations |
| Semi-coherent Energy | gamma_semi = gamma_chem + gamma_struct | Interface energy decomposition |
| Read-Shockley | gamma_GB = gamma_0 theta (A - ln theta) | Low-angle grain boundary energy |
| Dihedral Angle | cos(theta/2) = gamma_GB / (2 gamma_SL) | Triple junction geometry |
| Nucleation Barrier | Delta_G* = (16pi/3) gamma^3 / (Delta_Gv)^2 | Nucleation kinetics; Ostwald's Rule |
| Jackson Alpha | alpha = xi Delta_H_f / (R T_m) | Predict rough vs. faceted interface |
| Entropy of Fusion | Delta_S_f = L_f / T_m | Disorder on melting; Richard's Rule |
| Partition Coefficient | k_0 = C_S / C_L | Solute rejection at interface |
| Lever Rule | f_S = (C_L - C_0) / (C_L - C_S) | Equilibrium fraction solid |
| Scheil Equation | C_S* = k_0 C_0 (1-f_S)^(k_0-1) | Non-equilibrium microsegregation |
| CS Criterion | G/v >= -m_L C_0 (1-k_0) / (D_L k_0) | Planar front stability |
| Solute Profile | C_L(x) = (C_0/k_0)[k_0+(1-k_0)exp(-vx/D_L)] | Steady-state enrichment ahead of front |
| Boundary Layer | delta = D_L / v | Solute decay length |
| Coherency Loss | E_coherency ~ r^3 vs E_dislocation ~ r | When precipitate loses coherency |

---

*Master Equation Sheet -- The Transformation Files | OKE2 | 2026-03-24*
