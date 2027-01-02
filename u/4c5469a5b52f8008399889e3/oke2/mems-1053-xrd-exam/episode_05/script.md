---
channel: oke2
series: "X-Ray Diffraction Unlocked"
episode: 5
title: "Diffraction Intensities — Multiplicity, LP Factor, and Ideal Powder Patterns"
persona: Professor T
runtime_estimate_min: 35
created: "2026-03-26"
type: script
---

# Episode 5 Script: Diffraction Intensities — Multiplicity, LP Factor, and Ideal Powder Patterns

---

## COLD OPEN

[PROFESSOR_T]: In Episode Four, we answered the most fundamental question in X-ray diffraction: does this peak exist? The structure factor gave us a yes-or-no answer for every set of Miller indices. If F sub hkl equals zero, the peak is absent. If it is nonzero, the peak is allowed.

[pause]

[PROFESSOR_T]: But knowing that a peak exists is only half the story. The other half — and this is the half that lets you actually identify materials, do quantitative phase analysis, and build reference patterns — is knowing how strong each peak is. Why is the 111 peak of aluminum the strongest line on the pattern while the 222 is barely visible? Why do most of the intense peaks in any powder pattern cluster at low two-theta angles? Why do peaks get weaker when you heat your sample?

[pause]

[PROFESSOR_T]: The answers to all three of those questions come from the complete relative intensity formula. And that formula has five factors, not just one. The structure factor squared is the most famous, but multiplicity, the Lorentz-polarization factor, absorption, and the Debye-Waller temperature factor all play critical roles. If you ignore any of them, your predicted pattern will not match experiment.

[pause]

[PROFESSOR_T]: Welcome back to X-Ray Diffraction Unlocked. I am Professor T, and in Episode Five we are dissecting every factor in the intensity equation, building the tools to construct an ideal powder diffraction pattern from scratch, and then working through HW6 Question 1 — a complete seven-peak indexing problem that confirms a body-centered cubic Bravais lattice — in full, step-by-step detail.

[pause]

[PROFESSOR_T]: Let us begin with the master equation.

---

## PART 1 — THE COMPLETE INTENSITY FORMULA

[PROFESSOR_T]: Here is the equation.

[pause]

[PROFESSOR_T]: I sub hkl is proportional to... the absolute value of F sub hkl, squared... times p sub hkl... times L-P of theta... times A... times e to the power of negative two M.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: I sub hkl is the integrated intensity of the diffraction peak with Miller indices h, k, l. This is what the detector measures — the total area under the peak, not just the height. Integrated intensity is the physically meaningful quantity because peak shapes can vary.

[pause]

[PROFESSOR_T]: The absolute value of F sub hkl, squared — that is the structure factor squared. We derived this in Episode Four. It encodes the arrangement of atoms in the unit cell and their scattering power. It determines which peaks are allowed and gives a baseline intensity for each one. For a BCC metal, the structure factor squared is four f squared for allowed reflections where h plus k plus l is even, and zero for forbidden reflections where h plus k plus l is odd. For FCC, it is sixteen f squared when h, k, l are unmixed.

[pause]

[PROFESSOR_T]: p sub hkl is the multiplicity factor. This counts how many equivalent planes in the family curly-brace hkl contribute to the same powder diffraction peak. In a random polycrystalline powder, all equivalent planes that have the same d-spacing pile their intensity into one peak. More equivalent planes means a stronger peak. We will spend a good amount of time on this.

[pause]

[PROFESSOR_T]: L-P of theta is the Lorentz-polarization factor. It combines two geometric and physical corrections into one angular-dependent function. It is largest at low angles and decreases at high angles. This single factor explains why so many strong peaks appear at small two-theta.

[pause]

[PROFESSOR_T]: A is the absorption factor. For the standard flat-plate diffractometer geometry with an effectively infinite-thickness sample, A is a constant — the same for every peak. So in relative intensity calculations, it cancels out. We will note it exists and then set it aside.

[pause]

[PROFESSOR_T]: And e to the power of negative two M is the Debye-Waller temperature factor. It accounts for the fact that atoms are not sitting still at their ideal lattice positions — they are vibrating thermally. Those vibrations reduce the coherent scattering intensity, and they reduce it more severely at high angles and at higher temperatures.

[pause]

[PROFESSOR_T]: So five factors, each with a distinct physical origin. Let us go through them one at a time, starting with multiplicity.

---

## PART 2 — MULTIPLICITY FACTOR p

[PROFESSOR_T]: Imagine you have a perfect single crystal and you rotate it in the X-ray beam. You would observe one diffraction spot for each specific plane — one spot for (100), a different spot for (010), another for (001), another for (bar-1 0 0), and so on. Each plane diffracts independently at its own orientation.

[pause]

[PROFESSOR_T]: Now grind that crystal into a fine powder. You have billions of randomly oriented crystallites. For every crystallite that happens to have its (100) plane at the Bragg angle, there is statistically another crystallite whose (010) plane is at the Bragg angle, and another with (001), and another with (bar-1 0 0), and so on. All of these planes have exactly the same d-spacing because in a cubic crystal, d sub 100 equals d sub 010 equals d sub 001. So all of their diffracted beams appear at exactly the same two-theta angle. They pile up into one peak.

[pause]

[PROFESSOR_T]: The multiplicity factor p counts how many of these equivalent planes there are. It is the number of planes in the family curly-brace hkl that are related by the symmetry of the crystal system.

[pause]

[PROFESSOR_T]: Let me walk through the key cubic cases.

[pause]

[PROFESSOR_T]: The family curly-brace 100 in the cubic system. The equivalent planes are: (100), (010), (001), (bar-1 0 0), (0 bar-1 0), (0 0 bar-1). That is six planes. So p equals 6 for curly-brace 100 in cubic.

[pause]

[PROFESSOR_T]: Think about why it is six. You have three axes — a, b, c — and for each axis you can point the normal in the positive or negative direction. Three axes times two directions equals six.

[pause]

[PROFESSOR_T]: The family curly-brace 110. Now you are picking two axes out of three and giving each a plus or minus sign. The equivalent planes include (110), (1 bar-1 0), (bar-1 1 0), (bar-1 bar-1 0), (101), (10 bar-1), (bar-1 0 1), (bar-1 0 bar-1), (011), (0 1 bar-1), (0 bar-1 1), (0 bar-1 bar-1). That is twelve planes. p equals 12.

[pause]

[PROFESSOR_T]: The family curly-brace 111. Here all three indices are nonzero and equal. The equivalent planes are: (111), (1 1 bar-1), (1 bar-1 1), (bar-1 1 1), (bar-1 bar-1 1), (bar-1 1 bar-1), (1 bar-1 bar-1), (bar-1 bar-1 bar-1). That is eight planes. p equals 8.

[pause]

[PROFESSOR_T]: Now here is an important one that trips students up. The family curly-brace 200. In a cubic crystal, d sub 200 equals a divided by the square root of 4, which equals a over 2. This is a different d-spacing from d sub 100, which is a over 1 — or simply a. So curly-brace 200 is a separate family from curly-brace 100. The multiplicity of curly-brace 200 is the same as curly-brace 100 — it is 6 — because (200), (020), (002), (bar-2 0 0), (0 bar-2 0), (0 0 bar-2) are the six equivalent planes.

[pause]

[PROFESSOR_T]: For a general curly-brace hkl in the cubic system where h, k, and l are all different and all nonzero, the multiplicity is 48. That is the highest possible in cubic symmetry. You are choosing three different magnitudes for three axes and assigning each a plus or minus sign. Three factorial times two to the third power equals 6 times 8 equals 48.

[pause]

[PROFESSOR_T]: Let me give you a quick reference table for cubic multiplicity.

[pause]

[PROFESSOR_T]: Curly-brace 100: p equals 6. Curly-brace 110: p equals 12. Curly-brace 111: p equals 8. Curly-brace 200: p equals 6. Curly-brace 210: p equals 24. Curly-brace 211: p equals 24. Curly-brace 220: p equals 12. Curly-brace 221 or equivalently curly-brace 300: p equals — well, curly-brace 221 has p equals 24, and curly-brace 300 has p equals 6. Curly-brace 310: p equals 24. Curly-brace 311: p equals 24. Curly-brace 222: p equals 8. And the general curly-brace hkl with all indices different and nonzero: p equals 48.

[pause]

[PROFESSOR_T]: Now for lower-symmetry crystal systems, the multiplicities are lower because there is less symmetry to generate equivalent planes.

[pause]

[PROFESSOR_T]: In the tetragonal system, the a and b axes are equivalent but c is unique. So curly-brace 100 tetragonal gives (100), (010), (bar-1 0 0), (0 bar-1 0) — that is only 4, because (001) is not equivalent to (100) when c is different from a. And curly-brace 001 tetragonal has p equals 2 — just (001) and (00 bar-1).

[pause]

[PROFESSOR_T]: In the orthorhombic system, all three axes are different. Curly-brace 100 orthorhombic has p equals 2 — just (100) and (bar-1 0 0). Each axis gives only two equivalent planes.

[pause]

[PROFESSOR_T]: This brings us directly to Study Problem 7. Let me lay out the multiplicity comparison.

[pause]

[PROFESSOR_T]: For the family curly-brace 100. Orthorhombic: p equals 2. Tetragonal: p equals 4. Cubic: p equals 6.

[PROFESSOR_T]: For curly-brace 110. Orthorhombic: p equals 4. Tetragonal: p equals 4. Cubic: p equals 12.

[PROFESSOR_T]: For curly-brace 111. Orthorhombic: p equals 8. Tetragonal: p equals 8. Cubic: p equals 8.

[pause]

[PROFESSOR_T]: Wait — why is curly-brace 111 the same across all three? Because in curly-brace 111, all three indices are the same magnitude and nonzero. Even in orthorhombic, you still get all eight sign permutations: (111), (1 1 bar-1), (1 bar-1 1), and so on. The magnitude of each index is 1 for all three axes, and the sign permutations are independent of axis length. So p equals 8 regardless of crystal system.

[pause]

[PROFESSOR_T]: For curly-brace 120. Orthorhombic: p equals 4. Because (120), (bar-1 2 0), (1 bar-2 0), (bar-1 bar-2 0) — four planes, and (210) is NOT equivalent because a and b are different. Tetragonal: p equals 8. Because a and b are equivalent, so (120) and (210) are now equivalent. Cubic: p equals 24. All permutations of positions and signs.

[pause]

[PROFESSOR_T]: For curly-brace 321. Orthorhombic: p equals 8. All three indices are different and nonzero; you get 2 to the third power sign permutations but no axis permutations. Tetragonal: p equals 16. You get sign permutations plus the a-b swap. Cubic: p equals 48. Full permutation group.

[pause]

[PROFESSOR_T]: The exam takeaway is this. Multiplicity depends on crystal system symmetry and on the specific hkl values. Higher symmetry means higher multiplicity. Cubic has the most; triclinic has the least. And for a powder diffraction peak, higher multiplicity means stronger intensity, all else being equal.

---

## PART 3 — THE LORENTZ-POLARIZATION FACTOR

[PROFESSOR_T]: The second intensity correction is the Lorentz-polarization factor, usually written as LP. It combines two separate physical effects into one function of angle.

[pause]

[PROFESSOR_T]: Here is the equation.

[pause]

[PROFESSOR_T]: L-P equals... open parenthesis... 1 plus cosine squared of 2-theta... close parenthesis... divided by... open parenthesis... sine squared of theta... times cosine of theta... close parenthesis.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: The numerator — 1 plus cosine squared of 2-theta — is the polarization factor. When X-rays scatter from electrons, the scattered beam becomes partially polarized. At a scattering angle of 2-theta equals zero, there is no polarization effect — the full intensity is preserved. At 2-theta equals 90 degrees, the polarization loss is maximum. The factor 1 plus cosine squared of 2-theta captures this angular dependence. By itself, the polarization factor varies between 1 at two-theta equals zero and 2 at two-theta equals zero — actually, let me be precise. At two-theta equals zero, cosine squared of zero is 1, so the numerator is 1 plus 1 equals 2. At two-theta equals 90 degrees, cosine squared of 180 — wait, cosine of 90 degrees is zero. Cosine squared of 90 degrees is zero. So the numerator is 1 plus 0 equals 1. So the polarization factor alone drops from 2 to 1 as two-theta goes from 0 to 90 degrees. That is a factor-of-two reduction.

[pause]

[PROFESSOR_T]: The denominator — sine squared theta times cosine theta — is the Lorentz factor. It accounts for two geometric effects in a powder diffractometer. First, the fraction of randomly oriented crystallites whose planes happen to be within the angular acceptance of the Bragg condition — this fraction depends on angle. Second, the rate at which the diffraction cone sweeps through the detector. Combined, the Lorentz factor is proportional to 1 divided by sine squared theta times cosine theta.

[pause]

[PROFESSOR_T]: Now here is the critical behavior. At low angles — say theta equals 5 degrees — sine squared of 5 degrees is very small, about 0.0076, and cosine of 5 degrees is about 0.996. So the denominator is about 0.0076. The LP factor is roughly 2 divided by 0.0076, which is about 263. That is a very large number.

[pause]

[PROFESSOR_T]: At theta equals 40 degrees, sine squared of 40 is about 0.413, cosine of 40 is about 0.766. The denominator is about 0.316. The numerator: cosine of 80 degrees is about 0.174, so cosine squared is 0.030, and 1 plus 0.030 equals 1.030. LP is about 1.030 divided by 0.316, which is about 3.3.

[pause]

[PROFESSOR_T]: So LP drops from roughly 263 at theta equals 5 to about 3.3 at theta equals 40. That is nearly a factor of 80 decrease. This is why so many of the strongest peaks in any powder pattern appear at low two-theta angles. Even if the structure factor squared and multiplicity are moderate, the enormous LP factor at low angles inflates those peak intensities dramatically.

[pause]

[PROFESSOR_T]: Conversely, peaks at high two-theta may have large structure factor squared values, but the LP factor is so small that their observed intensity is reduced. This is a very common source of confusion for students. A peak can have a large F squared and still be weak if it falls at high angle.

[pause]

[PROFESSOR_T]: For your exam, remember two things about LP. First, it peaks strongly at low angles. Second, it is always computed and included in any quantitative intensity calculation.

---

## PART 4 — THE DEBYE-WALLER TEMPERATURE FACTOR

[PROFESSOR_T]: The final major correction is the Debye-Waller factor, also called the temperature factor. This one is physically intuitive but mathematically important.

[pause]

[PROFESSOR_T]: Here is the equation.

[pause]

[PROFESSOR_T]: The temperature factor is e to the power of negative 2 M.

[pause]

[PROFESSOR_T]: Where M equals... 8 pi squared... times angle-bracket u squared angle-bracket... times sine squared of theta... divided by lambda squared.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: The quantity angle-bracket u squared angle-bracket is the mean square displacement of atoms from their equilibrium lattice positions. The angle brackets denote a thermal average. This is a measure of how far atoms vibrate from their ideal positions due to thermal energy. Units are Angstroms squared or nanometers squared.

[pause]

[PROFESSOR_T]: At absolute zero, atoms still have zero-point motion — quantum mechanics guarantees that — so angle-bracket u squared angle-bracket is never exactly zero. But it is small. As temperature increases, thermal vibrations grow larger, and angle-bracket u squared angle-bracket increases.

[pause]

[PROFESSOR_T]: Typical values. For copper at room temperature, 293 Kelvin, angle-bracket u squared angle-bracket is about 0.019 Angstroms squared. For aluminum at 293 Kelvin, it is about 0.026 Angstroms squared. Aluminum vibrates more because it is lighter. For tungsten at 293 Kelvin, it is about 0.003 Angstroms squared — tungsten is heavy and stiff, so it vibrates less.

[pause]

[PROFESSOR_T]: Now look at the angular dependence. M contains sine squared of theta in the numerator. So M is smallest at low angles and largest at high angles. Since the factor is e to the negative 2 M, it is closest to 1 at low angles — meaning almost no reduction — and decreases most at high angles.

[pause]

[PROFESSOR_T]: This makes physical sense. High-angle diffraction corresponds to scattering from planes with small d-spacing. Small d-spacing means the measurement is sensitive to the precise positions of atoms. If atoms are jiggling around by an amount comparable to d, the coherent scattering is severely degraded. At low angles, the d-spacing is large, and the atomic vibrations are a small fraction of d, so the effect is minimal.

[pause]

[PROFESSOR_T]: The practical consequence is this: when you heat a sample and collect XRD data at elevated temperature, the high-angle peaks lose intensity faster than the low-angle peaks. This is directly observable and is used in high-temperature diffraction experiments to measure thermal parameters.

[pause]

[PROFESSOR_T]: For most room-temperature exam calculations, the Debye-Waller factor is close to 1 for low-to-moderate angle peaks and might reduce high-angle peak intensities by 10 to 20 percent. It is often omitted in simplified calculations unless specifically asked for. But you must know it exists and understand its physical origin.

[pause]

[PROFESSOR_T]: Let me give you four real-world examples where these intensity factors matter in practice.

[pause]

[PROFESSOR_T]: Example one. ICDD Powder Diffraction File cards. The International Centre for Diffraction Data maintains a database of over 384,000 reference patterns. Each card lists two-theta positions, d-spacings, and relative intensities normalized so the strongest peak is 100 percent. Those relative intensities are calculated using exactly the formula we have been discussing: structure factor squared times multiplicity times LP. They are the ideal powder pattern.

[pause]

[PROFESSOR_T]: Example two. Rietveld refinement. This is the modern workhorse technique in powder diffraction. Instead of analyzing individual peaks, you fit the entire observed pattern to a structural model simultaneously. The model predicts the intensity of every peak using F squared, p, LP, and the Debye-Waller factor. The refinement adjusts the lattice parameters, atomic positions, and thermal displacement parameters until the calculated pattern matches the observed one. It is the most powerful method for extracting structural information from powder data.

[pause]

[PROFESSOR_T]: Example three. Thin film texture analysis. If your sample is not a random powder but has preferred orientation — for example, a thin film where the grains tend to align with a specific crystallographic direction perpendicular to the surface — then the observed intensities deviate from the ideal pattern. Some peaks are enhanced, others suppressed. By comparing the observed intensities to the calculated random-powder intensities, you can quantify the degree and type of texture. Without knowing the ideal intensities, you could not do this analysis.

[pause]

[PROFESSOR_T]: Example four. High-temperature in-situ XRD. When you heat a steel sample in a diffractometer and track the pattern as it transforms from ferrite to austenite, the Debye-Waller factor becomes important. As temperature rises, all peaks weaken — but the high-angle peaks weaken faster. If you do not account for this, you might mistakenly interpret the intensity changes as a change in phase fraction when they are really just thermal effects.

---

## PART 5 — CONSTRUCTING THE IDEAL POWDER PATTERN

[PROFESSOR_T]: Now let us put all the pieces together and construct an ideal powder pattern from scratch. This is the procedure for building the reference pattern that goes onto an ICDD card.

[pause]

[PROFESSOR_T]: Step one. List all allowed reflections. Use the structure factor selection rules from Episode Four. For BCC, h plus k plus l must be even. For FCC, h, k, l must be unmixed. For simple cubic, all h, k, l are allowed. Write out every set of Miller indices up to some reasonable N value — say N equals 20 or 25.

[pause]

[PROFESSOR_T]: Step two. Calculate the two-theta position for each allowed reflection using Bragg's Law. Two d sine theta equals lambda. You need the lattice parameter a to get d sub hkl, and you need the X-ray wavelength lambda. Solve for theta, then report two-theta.

[pause]

[PROFESSOR_T]: Step three. Calculate the structure factor squared, absolute value of F sub hkl squared. For a simple elemental BCC metal, this is 4 f squared for all allowed peaks. But f depends on sine theta divided by lambda, so it is different for each peak. Look up f from the atomic scattering factor tables at the appropriate value of sine theta over lambda.

[pause]

[PROFESSOR_T]: Step four. Multiply by the multiplicity p and the LP factor at that theta. Look up p from the multiplicity table. Compute LP from the formula.

[pause]

[PROFESSOR_T]: Step five. Normalize. Find the peak with the largest value of the product — that becomes 100 percent. Express every other peak as a percentage of the strongest.

[pause]

[PROFESSOR_T]: The result is the ideal powder diffraction pattern. It tells you the peak positions and relative intensities that a perfect random powder of this material would produce. Any deviation from this pattern in your experimental data is physically meaningful — it could indicate texture, strain, nanocrystalline broadening, or a different phase.

---

## EXAM CORNER — HW6 QUESTION 1: COMPLETE INDEXING OF A BCC PATTERN

[PROFESSOR_T]: Alright. Time for the Exam Corner. We are working through HW6 Question 1 in complete detail. This is a full indexing problem with intensity analysis, and it is exactly the kind of problem you will see on the exam.

[pause]

[PROFESSOR_T]: Here is the problem statement. A powder diffraction pattern of a cubic material using copper K-alpha radiation with lambda equals 1.542 Angstroms shows seven diffraction maxima at the following theta values: 14.89 degrees, 21.31 degrees, 26.43 degrees, 30.93 degrees, 35.08 degrees, 39.01 degrees, and 42.84 degrees. Determine the Bravais lattice and calculate the lattice parameter.

[pause]

[PROFESSOR_T]: Step one. Calculate d sub hkl for each peak using Bragg's Law. d equals lambda divided by 2 sine theta.

[pause]

[PROFESSOR_T]: For peak one, theta equals 14.89 degrees. Sine of 14.89 degrees equals 0.2569. d equals 1.542 divided by 2 times 0.2569 equals 1.542 divided by 0.5138 equals 3.001 Angstroms. Let me round that. d sub 1 equals 3.001 Angstroms.

[pause]

[PROFESSOR_T]: For peak two, theta equals 21.31 degrees. Sine of 21.31 equals 0.3635. d equals 1.542 divided by 0.7270 equals 2.121 Angstroms.

[pause]

[PROFESSOR_T]: For peak three, theta equals 26.43 degrees. Sine of 26.43 equals 0.4451. d equals 1.542 divided by 0.8902 equals 1.732 Angstroms.

[pause]

[PROFESSOR_T]: For peak four, theta equals 30.93 degrees. Sine of 30.93 equals 0.5140. d equals 1.542 divided by 1.0280 equals 1.500 Angstroms.

[pause]

[PROFESSOR_T]: For peak five, theta equals 35.08 degrees. Sine of 35.08 equals 0.5747. d equals 1.542 divided by 1.1494 equals 1.341 Angstroms.

[pause]

[PROFESSOR_T]: For peak six, theta equals 39.01 degrees. Sine of 39.01 equals 0.6294. d equals 1.542 divided by 1.2588 equals 1.225 Angstroms.

[pause]

[PROFESSOR_T]: For peak seven, theta equals 42.84 degrees. Sine of 42.84 equals 0.6799. d equals 1.542 divided by 1.3598 equals 1.134 Angstroms.

[pause]

[PROFESSOR_T]: Step two. Calculate sine squared theta for each peak and form ratios.

[pause]

[PROFESSOR_T]: Sine squared of 14.89 equals 0.06600. Sine squared of 21.31 equals 0.13213. Sine squared of 26.43 equals 0.19811. Sine squared of 30.93 equals 0.26420. Sine squared of 35.08 equals 0.33028. Sine squared of 39.01 equals 0.39614. Sine squared of 42.84 equals 0.46225.

[pause]

[PROFESSOR_T]: Now form the ratios by dividing each sine squared value by the smallest one — 0.06600.

[pause]

[PROFESSOR_T]: Peak one: 0.06600 divided by 0.06600 equals 1.000. Peak two: 0.13213 divided by 0.06600 equals 2.002. Peak three: 0.19811 divided by 0.06600 equals 3.002. Peak four: 0.26420 divided by 0.06600 equals 4.003. Peak five: 0.33028 divided by 0.06600 equals 5.004. Peak six: 0.39614 divided by 0.06600 equals 6.002. Peak seven: 0.46225 divided by 0.06600 equals 7.004.

[pause]

[PROFESSOR_T]: The ratios are 1, 2, 3, 4, 5, 6, 7. These are NOT the N values yet. Let me explain why.

[pause]

[PROFESSOR_T]: Step three. Assign N values and determine the Bravais lattice.

[pause]

[PROFESSOR_T]: Remember that N equals h squared plus k squared plus l squared. The possible N values for cubic crystals are: 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12, 13, 14, 16... Notice that N equals 7 is impossible — there is no combination of integers h, k, l such that h squared plus k squared plus l squared equals 7.

[pause]

[PROFESSOR_T]: Our ratio sequence is 1, 2, 3, 4, 5, 6, 7. If these were the actual N values, N equals 7 would appear, which is impossible. So the ratios cannot be the N values directly. We need to multiply by a common factor.

[pause]

[PROFESSOR_T]: Try multiplying every ratio by 2. We get: 2, 4, 6, 8, 10, 12, 14. Now check — are all of these valid N values? N equals 2: that is 110, yes. N equals 4: that is 200, yes. N equals 6: that is 211, yes. N equals 8: that is 220, yes. N equals 10: that is 310, yes. N equals 12: that is 222, yes. N equals 14: that is 321, yes. All valid.

[pause]

[PROFESSOR_T]: Furthermore, every N value is even. What does that mean? In a BCC crystal, the selection rule is h plus k plus l must be even. Look at each assigned hkl: 110 — h plus k plus l equals 2, even. 200 — sum equals 2, even. 211 — sum equals 4, even. 220 — sum equals 4, even. 310 — sum equals 4, even. 222 — sum equals 6, even. 321 — sum equals 6, even. Every single reflection satisfies h plus k plus l equals even, and there are no reflections with h plus k plus l odd.

[pause]

[PROFESSOR_T]: This pattern — all N values are even, meaning all h plus k plus l sums are even — is the signature of a body-centered cubic Bravais lattice, cI. The Bravais lattice is BCC.

[pause]

[PROFESSOR_T]: Let me emphasize why it is not FCC. For FCC, the selection rule is h, k, l all even or all odd. The allowed N values would be 3, 4, 8, 11, 12, 16, 19, 20... Our sequence is 2, 4, 6, 8, 10, 12, 14. N equals 2 and N equals 6 are NOT in the FCC sequence, so this cannot be FCC.

[pause]

[PROFESSOR_T]: And it is not simple cubic either. For simple cubic, all N values from 1 onward are allowed — 1, 2, 3, 4, 5, 6, 8... But we have N starting at 2 with no N equals 1. The first peak of a simple cubic material would be at N equals 1, which would correspond to a sine squared theta ratio of 0.5 times our first ratio. We do not observe that peak. So simple cubic is ruled out.

[pause]

[PROFESSOR_T]: Step four. Calculate the lattice parameter a from each peak.

[pause]

[PROFESSOR_T]: Using a equals d times the square root of N.

[pause]

[PROFESSOR_T]: Peak one, N equals 2: a equals 3.001 times the square root of 2 equals 3.001 times 1.4142 equals 4.244 Angstroms.

[PROFESSOR_T]: Peak two, N equals 4: a equals 2.121 times the square root of 4 equals 2.121 times 2 equals 4.242 Angstroms.

[PROFESSOR_T]: Peak three, N equals 6: a equals 1.732 times the square root of 6 equals 1.732 times 2.4495 equals 4.243 Angstroms.

[PROFESSOR_T]: Peak four, N equals 8: a equals 1.500 times the square root of 8 equals 1.500 times 2.8284 equals 4.243 Angstroms.

[PROFESSOR_T]: Peak five, N equals 10: a equals 1.341 times the square root of 10 equals 1.341 times 3.1623 equals 4.241 Angstroms.

[PROFESSOR_T]: Peak six, N equals 12: a equals 1.225 times the square root of 12 equals 1.225 times 3.4641 equals 4.244 Angstroms.

[PROFESSOR_T]: Peak seven, N equals 14: a equals 1.134 times the square root of 14 equals 1.134 times 3.7417 equals 4.243 Angstroms.

[pause]

[PROFESSOR_T]: All seven values of a cluster tightly around 4.243 Angstroms. The average is a equals 4.243 Angstroms. The consistency across all peaks confirms our indexing is correct and the material is indeed cubic.

[pause]

[PROFESSOR_T]: For reference, a lattice parameter of 4.243 Angstroms with BCC structure is consistent with several possible materials. Chromium is BCC with a equals 2.884 Angstroms — too small. Tungsten is BCC with a equals 3.165 — also too small. But body-centered cubic barium has a lattice parameter of 5.025 — too large. Without additional information such as density or chemical composition, we would need to cross-reference with the ICDD database. But the structural determination — BCC with a equals 4.243 Angstroms — is complete.

[pause]

[PROFESSOR_T]: Now let me discuss the multiplicity for these peaks, because that is the bridge between this indexing problem and the intensity formula we covered today.

[pause]

[PROFESSOR_T]: For the 110 peak: multiplicity p equals 12. For 200: p equals 6. For 211: p equals 24. For 220: p equals 12. For 310: p equals 24. For 222: p equals 8. For 321: p equals 48.

[pause]

[PROFESSOR_T]: Notice that the 321 peak has the highest multiplicity of all — 48. Yet experimentally, if you looked at this pattern, the 321 peak would not necessarily be the strongest, because it occurs at the highest two-theta angle where the LP factor is smallest and the Debye-Waller factor has the largest attenuation. The final intensity is always the product of all factors, not any single one.

[pause]

[PROFESSOR_T]: And that is the complete solution to HW6 Q1. You have the Bravais lattice — cI, body-centered cubic. You have the hkl assignment for all seven peaks. You have the lattice parameter — a equals 4.243 Angstroms. And you understand how multiplicity connects to the intensity formula.

[pause]

[PROFESSOR_T]: Before we close, let me briefly address Study Problem 6. Study Problem 6 asks you to write the relative intensity formula for a powder XRD diffractometer. The answer is exactly what we covered at the start of this episode.

[pause]

[PROFESSOR_T]: Here is the equation.

[pause]

[PROFESSOR_T]: I sub hkl is proportional to... the absolute value of F sub hkl, squared... times p sub hkl... times the quantity 1 plus cosine squared 2-theta... divided by the quantity sine squared theta times cosine theta... times e to the power of negative 2 M.

[pause]

[PROFESSOR_T]: That is the complete formula. The absorption factor A is omitted because for a flat-plate diffractometer with infinite sample thickness, it is constant and cancels in relative intensity calculations.

---

## CLOSING

[PROFESSOR_T]: Let me summarize what you need to own from this episode.

[pause]

[PROFESSOR_T]: One. The complete intensity formula: I proportional to F squared times p times LP times e to the minus 2M. Every factor has a physical origin and an angular dependence.

[pause]

[PROFESSOR_T]: Two. Multiplicity counts equivalent planes. In cubic: curly-brace 100 gives 6, curly-brace 110 gives 12, curly-brace 111 gives 8. Lower-symmetry systems have lower multiplicity. Study Problem 7 tests this across crystal systems.

[pause]

[PROFESSOR_T]: Three. The LP factor peaks at low angles. This is why many strong peaks appear at small two-theta. At high angles, LP is small, reducing observed intensity even when F squared is large.

[pause]

[PROFESSOR_T]: Four. The Debye-Waller factor reduces intensity at high angles and at high temperatures. It captures the effect of thermal atomic vibrations on coherent scattering.

[pause]

[PROFESSOR_T]: Five. You know how to construct an ideal powder pattern: list allowed reflections, calculate two-theta, compute F squared times p times LP, normalize to 100 percent.

[pause]

[PROFESSOR_T]: Six. HW6 Q1 is a complete indexing problem. The N-value sequence 2, 4, 6, 8, 10, 12, 14 — all even — uniquely identifies cI, body-centered cubic. The lattice parameter is 4.243 Angstroms.

[pause]

[PROFESSOR_T]: In Episode Six, we will put this all to work on practical applications — phase identification using the ICDD database, the Scherrer equation for crystallite size measurement, microstrain broadening, and thermal expansion effects on peak positions. The intensity foundation you built today makes all of that possible.

[pause]

[PROFESSOR_T]: I am Professor T. Study hard, check your units, and never forget that N equals 7 is impossible. See you in Episode Six.
