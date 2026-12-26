# Full Equation Reference — The Transformation Files (Episodes 1-7)

---

## 1. Interfacial Free Energy

**LaTeX:** $$\gamma = \frac{\Delta G_{\text{interface}}}{A}$$

**Plain text:** gamma = excess free energy per unit area of interface

**Variables:**
- γ (gamma): interfacial free energy (J/m²)
- ΔG_interface: excess Gibbs free energy due to interface (J)
- A: interfacial area (m²)

**Physical meaning:** The energy penalty the system pays for each square meter of interface. Systems minimize total interfacial area to reduce total energy, driving precipitate coarsening and grain growth.

**Source:** Porter, Easterling & Sherif (2022), Chapter 3, Section 3.1

**Episode:** Episode 1 — Crystal Interfaces and Microstructure

---

## 2. Read-Shockley Model (Low-Angle Grain Boundary Energy)

**LaTeX:** $$\gamma_{GB} = \gamma_0 \theta (A - \ln \theta)$$

**Plain text:** gamma_GB = gamma_0 times theta times (A minus natural log of theta)

**Variables:**
- γ_GB: grain boundary energy per unit area (J/m²)
- γ₀: material-dependent constant related to elastic properties (J/m²)
- θ (theta): misorientation angle (radians)
- A: dimensionless core energy parameter

**Physical meaning:** For low-angle grain boundaries (θ < ~15°), the boundary is an array of dislocations. Energy increases roughly linearly at small angles, then saturates as the boundary transitions to a high-angle structure where the dislocation model breaks down.

**Source:** Porter, Easterling & Sherif (2022), Chapter 3, Section 3.3

**Episode:** Episode 1 — Crystal Interfaces and Microstructure

---

## 3. Dihedral Angle at a Triple Junction

**LaTeX:** $$\cos\left(\frac{\theta}{2}\right) = \frac{\gamma_{GB}}{2\gamma_{SL}}$$

**Plain text:** cosine of (theta / 2) = gamma_GB / (2 times gamma_SL)

**Variables:**
- θ (theta): dihedral angle at the triple junction (degrees or radians)
- γ_GB: grain boundary energy (J/m²)
- γ_SL: solid-liquid or solid-solid interfacial energy (J/m²)

**Physical meaning:** At a triple junction where three interfaces meet, surface tension forces must balance. The dihedral angle reveals the ratio of grain boundary energy to interfacial energy. A small dihedral angle (approaching 0°) indicates the second phase wets the grain boundary. A large angle (approaching 180°) means the second phase forms compact particles that do not spread along boundaries.

**Source:** Porter, Easterling & Sherif (2022), Chapter 3, Section 3.4

**Episode:** Episode 1 — Crystal Interfaces and Microstructure

---

## 4. Jackson Alpha Factor

**LaTeX:** $$\alpha = \frac{\xi \Delta H_f}{R T_m}$$

**Plain text:** alpha = xi times delta H_f divided by (R times T_m)

**Variables:**
- α (alpha): Jackson alpha factor (dimensionless)
- ξ (xi): crystallographic factor, typically ~1 for close-packed planes (dimensionless)
- ΔH_f: molar enthalpy of fusion (J/mol)
- R: universal gas constant = 8.314 J/(mol·K)
- T_m: equilibrium melting temperature (K)

**Physical meaning:** Predicts the atomic structure of the solid-liquid interface. If α < 2, the interface is atomically rough with many available attachment sites — growth is non-faceted (dendritic), typical of metals like Al, Cu, Fe. If α > 2, the interface is atomically smooth — growth is faceted, typical of Si, Bi, and intermetallics.

**Source:** Porter, Easterling & Sherif (2022), Chapter 4, Section 4.2

**Episode:** Episode 2 — Solidification Fundamentals

---

## 5. Entropy of Fusion

**LaTeX:** $$\Delta S_f = \frac{L_f}{T_m} = \frac{\Delta H_f}{T_m}$$

**Plain text:** delta S_f = L_f / T_m = delta H_f / T_m

**Variables:**
- ΔS_f: entropy of fusion (J/(mol·K))
- L_f (or ΔH_f): latent heat of fusion (J/mol)
- T_m: equilibrium melting temperature (K)

**Physical meaning:** Quantifies the disorder gained when a solid melts. High ΔS_f materials (like Si) have highly ordered solid structures relative to their liquid — they tend to solidify with smooth, faceted interfaces. Low ΔS_f materials (like most metals) have relatively similar solid and liquid structures — they solidify with rough interfaces.

**Source:** Porter, Easterling & Sherif (2022), Chapter 4, Section 4.2

**Episode:** Episode 2 — Solidification Fundamentals

---

## 6. Equilibrium Partition Coefficient

**LaTeX:** $$k_0 = \frac{C_S}{C_L}$$

**Plain text:** k_0 = C_S / C_L

**Variables:**
- k₀: equilibrium partition coefficient (dimensionless)
- C_S: composition of solid at the solidus (wt% or at%)
- C_L: composition of liquid at the liquidus (wt% or at%)

**Physical meaning:** Read directly from the phase diagram at any temperature where solid and liquid coexist. For most binary systems where solute depresses the melting point, k₀ < 1, meaning the solid accepts less solute than the liquid — the solid rejects solute into the liquid during solidification. This is the origin of segregation.

**Source:** Porter, Easterling & Sherif (2022), Chapter 4, Section 4.3

**Episode:** Episode 3 — The Partition Coefficient

---

## 7. Lever Rule (Equilibrium Solidification)

**LaTeX:** $$f_S = \frac{C_L - C_0}{C_L - C_S}$$

**Plain text:** f_S = (C_L - C_0) / (C_L - C_S)

**Variables:**
- f_S: fraction of solid (dimensionless, 0 to 1)
- C_L: liquid composition at current temperature (wt%)
- C₀: overall alloy composition (wt%)
- C_S: solid composition at current temperature (wt%)

**Physical meaning:** Gives the mass fraction of solid at any temperature during equilibrium solidification. Assumes complete diffusion in both solid and liquid phases — full thermodynamic equilibrium maintained at every temperature. This is the idealized case; real solidification rarely achieves this because solid-state diffusion is too slow.

**Source:** Porter, Easterling & Sherif (2022), Chapter 4, Section 4.3

**Episode:** Episode 3 — The Partition Coefficient

---

## 8. Scheil Equation (Non-Equilibrium Solidification)

**LaTeX:** $$C_S^* = k_0 C_0 (1 - f_S)^{k_0 - 1}$$

**Plain text:** C_S* = k_0 times C_0 times (1 - f_S) raised to the power (k_0 - 1)

**Variables:**
- C_S*: composition of solid forming at the interface at fraction solid f_S (wt%)
- k₀: equilibrium partition coefficient (dimensionless)
- C₀: initial alloy composition (wt%)
- f_S: fraction of solid that has formed (dimensionless, 0 to 1)

**Physical meaning:** Describes microsegregation during solidification when there is no diffusion in the solid and complete mixing in the liquid. As f_S approaches 1, C_S* diverges — physically, the last liquid reaches the eutectic composition and solidifies as eutectic. This equation predicts coring (center of grain is solute-lean, edges are solute-rich) and the formation of non-equilibrium eutectic in off-eutectic alloys.

**Source:** Porter, Easterling & Sherif (2022), Chapter 4, Section 4.3

**Episode:** Episode 3 — The Partition Coefficient

---

## 9. Constitutional Supercooling Criterion

**LaTeX:** $$\frac{G}{v} \geq \frac{-m_L C_0 (1 - k_0)}{D_L k_0}$$

**Plain text:** G / v greater than or equal to (-m_L times C_0 times (1 - k_0)) / (D_L times k_0)

**Variables:**
- G: actual temperature gradient in liquid ahead of front (K/m)
- v: solidification velocity (m/s)
- m_L: slope of the liquidus line (K/wt%) — negative when solute depresses melting point
- C₀: initial alloy composition (wt%)
- k₀: equilibrium partition coefficient (dimensionless)
- D_L: diffusivity of solute in the liquid (m²/s)

**Physical meaning:** Defines the boundary between stable planar solidification and unstable (cellular/dendritic) solidification. When G/v drops below the critical value, the liquid ahead of the front is constitutionally supercooled — its actual temperature is below the local liquidus temperature due to solute enrichment. The planar front breaks down, first into cells, then into dendrites as the instability strengthens.

**Source:** Porter, Easterling & Sherif (2022), Chapter 4, Section 4.4

**Episode:** Episode 4 — Constitutional Supercooling

---

## 10. Steady-State Solute Profile Ahead of Planar Front

**LaTeX:** $$C_L(x) = \frac{C_0}{k_0}\left[1 - (1 - k_0)\exp\left(-\frac{vx}{D_L}\right)\right]$$

**Plain text:** C_L(x) = (C_0 / k_0) times [1 - (1 - k_0) times exp(-v times x / D_L)]

**Variables:**
- C_L(x): liquid composition at distance x ahead of the interface (wt%)
- x: distance from the solidification front into the liquid (m); x = 0 at the interface
- C₀: initial alloy composition (wt%)
- k₀: equilibrium partition coefficient (dimensionless)
- v: solidification velocity (m/s)
- D_L: diffusivity of solute in the liquid (m²/s)

**Physical meaning:** At steady state, solute rejected by the advancing planar front builds up an exponential profile in the liquid. At x = 0 (the interface), C_L = C₀/k₀. Far from the front (x → ∞), C_L → C₀. The characteristic decay length of the solute boundary layer is D_L/v.

**Source:** Porter, Easterling & Sherif (2022), Chapter 4, Section 4.4

**Episode:** Episode 4 — Constitutional Supercooling

---

## 11. Fick's First Law of Diffusion

**LaTeX:** $$J = -D \frac{dC}{dx}$$

**Plain text:** J = -D times dC/dx

**Variables:**
- J: diffusive flux (atoms/m²/s or mol/m²/s)
- D: diffusivity or diffusion coefficient (m²/s)
- dC/dx: concentration gradient (atoms/m⁴ or mol/m⁴)

**Physical meaning:** Under steady-state conditions (concentration profile does not change with time), the flux of atoms is proportional to the negative concentration gradient. Atoms flow from regions of high concentration to low concentration. The negative sign enforces this directionality.

**Source:** Porter, Easterling & Sherif (2022), Chapter 2, Section 2.2

**Episode:** Episode 6 — Diffusion

---

## 12. Fick's Second Law of Diffusion

**LaTeX:** $$\frac{\partial C}{\partial t} = D \frac{\partial^2 C}{\partial x^2}$$

**Plain text:** partial C / partial t = D times partial squared C / partial x squared

**Variables:**
- C: concentration (atoms/m³ or mol/m³ or wt%)
- t: time (s)
- x: position (m)
- D: diffusivity (m²/s), assumed constant

**Physical meaning:** For non-steady-state diffusion, the rate of concentration change at any point equals the diffusivity times the curvature (second spatial derivative) of the concentration profile. Where the profile is concave up, concentration increases over time. Where concave down, concentration decreases. This is the fundamental equation governing how concentration profiles evolve.

**Source:** Porter, Easterling & Sherif (2022), Chapter 2, Section 2.2

**Episode:** Episode 6 — Diffusion

---

## 13. Error Function Solution (Semi-Infinite Solid)

**LaTeX:** $$C(x,t) = C_s - (C_s - C_0)\,\text{erf}\!\left(\frac{x}{2\sqrt{Dt}}\right)$$

**Plain text:** C(x,t) = C_s - (C_s - C_0) times erf(x / (2 times square root of (D times t)))

**Variables:**
- C(x,t): concentration at position x and time t (wt% or at%)
- C_s: constant surface concentration (wt% or at%)
- C₀: initial uniform concentration of the solid (wt% or at%)
- x: distance from the surface (m)
- t: time (s)
- D: diffusivity (m²/s)
- erf: the error function, a standard mathematical function ranging from 0 to 1

**Physical meaning:** Solves Fick's Second Law for a semi-infinite solid with a constant surface concentration. At x = 0 (surface), erf(0) = 0, so C = C_s. Deep in the bulk (x → ∞), erf → 1, so C → C₀. The characteristic penetration depth is 2√(Dt). This solution is used for carburization, decarburization, and similar diffusion-controlled surface treatments.

**Source:** Porter, Easterling & Sherif (2022), Chapter 2, Section 2.2

**Episode:** Episode 6 — Diffusion

---

## 14. Arrhenius Equation for Diffusivity

**LaTeX:** $$D = D_0 \exp\!\left(-\frac{Q}{RT}\right)$$

**Plain text:** D = D_0 times exp(-Q / (R times T))

**Variables:**
- D: diffusivity at temperature T (m²/s)
- D₀: pre-exponential factor (m²/s) — captures jump frequency and geometry
- Q: activation energy for diffusion (J/mol)
- R: universal gas constant = 8.314 J/(mol·K)
- T: absolute temperature (K) — NOT Celsius

**Physical meaning:** Diffusivity increases exponentially with temperature because more atoms have sufficient thermal energy to overcome the activation barrier Q for a diffusive jump. Plotting ln(D) vs. 1/T gives a straight line with slope -Q/R, which is how activation energies are measured experimentally. Always use Kelvin for temperature.

**Source:** Porter, Easterling & Sherif (2022), Chapter 2, Section 2.3

**Episode:** Episode 6 — Diffusion
