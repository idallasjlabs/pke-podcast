# Episode 8: XRD Exam Review — The Complete Session
## Script — Solo (Professor T)
---
[PROFESSOR_T]: Welcome to Episode eight of X-Ray Diffraction Unlocked. This is it. The complete exam review.
[PROFESSOR_T]: If you have been with me since Episode one, you have covered X-ray generation, Bragg's Law, crystal systems and powder pattern indexing, the structure factor, diffraction intensities, peak broadening, thermal expansion, and complex crystal structures. That is seven episodes. Seven weeks of material. All of Cullity and Stock Chapters three, four, five, and ten. All of HW five, six, and seven.
[PROFESSOR_T]: Today we bolt it all together. Five parts. Part A, master equation review — every equation, symbol by symbol, with units and physical meaning. Part B, selection rules and multiplicity — the complete cheat sheet. Part C, four calculation templates — the step-by-step procedures you will use on the exam. Part D, top ten exam traps — the mistakes I see year after year. Part E, three rapid practice problems worked start to finish.
[PROFESSOR_T]: Forty-five minutes. No filler. Every second counts. Let us begin.
[pause]
[PROFESSOR_T]: ---
[PROFESSOR_T]: PART A — MASTER EQUATION REVIEW
[PROFESSOR_T]: ---
[PROFESSOR_T]: Thirteen equations. I will state each one, define every symbol, give the units, and tell you when you need it. If you can write all thirteen from memory, you are ready for this exam.
[pause]
[PROFESSOR_T]: Equation number one. Bremsstrahlung minimum wavelength.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: lambda sub min, in nanometers, equals 1.24 divided by V, in kilovolts.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: lambda sub min is the shortest wavelength of X-rays that can be produced in the X-ray tube. Units: nanometers.
[PROFESSOR_T]: V is the accelerating voltage applied across the tube. Units: kilovolts.
[PROFESSOR_T]: The constant 1.24 comes from Planck's constant times the speed of light divided by the elementary charge. Specifically, h times c divided by e equals 1.24 keV times nanometers.
[PROFESSOR_T]: Physical meaning: when an electron gives up all of its kinetic energy in a single collision with the target, it produces the highest-energy, shortest-wavelength X-ray photon possible. That is your lambda sub min. No X-ray from that tube will have a wavelength shorter than this.
[PROFESSOR_T]: When to use it: anytime a problem gives you a tube voltage and asks for the short-wavelength limit, or when a problem asks whether a particular wavelength can be produced at a given voltage.
[pause]
[PROFESSOR_T]: Equation number two. Bragg's Law.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: Two times d sub hkl times sine of theta equals n times lambda.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: d sub hkl is the interplanar spacing for the set of planes with Miller indices h, k, l. Units: Angstroms or nanometers — just be consistent with lambda.
[PROFESSOR_T]: theta is the Bragg angle — the angle between the incident X-ray beam and the crystal planes. Units: degrees or radians.
[PROFESSOR_T]: n is the order of diffraction. It is a positive integer. In practice, we almost always set n equal to one and absorb higher orders into the Miller indices. So the (200) reflection is treated as n equals one for the (200) planes, not n equals two for the (100) planes.
[PROFESSOR_T]: lambda is the X-ray wavelength. Units: same as d — both in Angstroms, or both in nanometers. Never mix them.
[PROFESSOR_T]: Physical meaning: constructive interference happens when the path difference between X-rays reflected from adjacent crystal planes equals an integer number of wavelengths. That path difference is two times d times sine of theta.
[PROFESSOR_T]: This is the single most important equation in this course. Every diffraction problem starts here.
[pause]
[PROFESSOR_T]: Equation number three. d-spacing for cubic crystals.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: d sub hkl equals a divided by the square root of the quantity h squared plus k squared plus l squared.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: d sub hkl is the interplanar spacing. Units: same as a.
[PROFESSOR_T]: a is the cubic lattice parameter. Units: Angstroms or nanometers.
[PROFESSOR_T]: h, k, l are the Miller indices of the planes. Dimensionless integers.
[PROFESSOR_T]: The quantity h squared plus k squared plus l squared, I will call that N. So d equals a divided by the square root of N.
[PROFESSOR_T]: Physical meaning: in a cubic crystal, all you need is one lattice parameter a and the Miller indices to find any d-spacing. Combine this with Bragg's Law and you can predict every peak position in a cubic powder pattern.
[pause]
[PROFESSOR_T]: Equation number four. d-spacing for tetragonal crystals.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: One divided by d squared equals the quantity h squared plus k squared, all divided by a squared, plus l squared divided by c squared.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: a is the lattice parameter in the basal plane. c is the lattice parameter along the unique axis. Both in Angstroms or nanometers.
[PROFESSOR_T]: In a tetragonal crystal, a equals b, but c is different. So the h and k terms share one parameter, but l gets its own.
[PROFESSOR_T]: When to use it: BaTiO3 below 125 degrees Celsius is tetragonal — a equals 3.992 Angstroms, c equals 4.036 Angstroms. This came up in HW7 Q2.
[pause]
[PROFESSOR_T]: Equation number five. d-spacing for orthorhombic crystals.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: One divided by d squared equals h squared divided by a squared plus k squared divided by b squared plus l squared divided by c squared.
[PROFESSOR_T]: Three independent lattice parameters: a, b, and c. Each Miller index gets its own parameter. This is the most general orthogonal case. Cubic is the special case where a equals b equals c. Tetragonal is the special case where a equals b.
[pause]
[PROFESSOR_T]: Equation number six. Atomic scattering factor.
[PROFESSOR_T]: Here is the concept.
[PROFESSOR_T]: f is a function of sine of theta divided by lambda. It is tabulated, not calculated from a simple formula on the exam.
[PROFESSOR_T]: At forward scattering — meaning sine of theta divided by lambda equals zero — f equals Z, the atomic number. All Z electrons scatter perfectly in phase because there is zero path difference.
[PROFESSOR_T]: As sine of theta divided by lambda increases, f decreases. The electrons at different positions within the atom go progressively out of phase, reducing the total scattered amplitude.
[PROFESSOR_T]: Physical meaning: f tells you how strongly one atom scatters X-rays at a given angle. It is the building block of the structure factor. On the exam, if they give you f values, use them. If they say "use f as a variable," leave it symbolic.
[pause]
[PROFESSOR_T]: Equation number seven. The structure factor.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: F sub hkl equals the sum over all atoms m in the unit cell of f sub m times the exponential of two times pi times i times the quantity h times u sub m plus k times v sub m plus l times w sub m.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: F sub hkl is the structure factor for reflection hkl. It is a complex number — it has a real part and an imaginary part.
[PROFESSOR_T]: f sub m is the atomic scattering factor for atom m. Dimensionless.
[PROFESSOR_T]: u sub m, v sub m, w sub m are the fractional coordinates of atom m within the unit cell. They range from zero to one.
[PROFESSOR_T]: The exponential term gives the phase of the wave scattered by atom m relative to the origin.
[PROFESSOR_T]: The sum runs over every atom in one unit cell.
[PROFESSOR_T]: Physical meaning: the structure factor combines the scattering contributions from every atom in the unit cell, accounting for both their scattering power and their positions. When contributions cancel — destructive interference — F equals zero and the peak is absent. That is a systematic absence.
[PROFESSOR_T]: Key shortcut for evaluation: when the argument of the exponential is n times pi times i, where n is an integer, the exponential equals negative one raised to the power n. This is how you simplify structure factor expressions on the exam.
[pause]
[PROFESSOR_T]: Equation number eight. Intensity from the structure factor.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: The absolute value of F squared equals a squared plus b squared, where F equals a plus i times b.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: a is the real part of F. b is the imaginary part of F.
[PROFESSOR_T]: Equivalently, the absolute value of F squared equals F times F conjugate — F times the complex conjugate of F.
[PROFESSOR_T]: Physical meaning: the observed intensity is proportional to the absolute value of F squared, not to F itself. We lose the phase information. This is the famous "phase problem" of crystallography.
[PROFESSOR_T]: On the exam: once you have simplified F to the form a plus i b, square both parts and add. That is your answer.
[pause]
[PROFESSOR_T]: Equation number nine. The complete relative intensity formula.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: I sub hkl is proportional to the absolute value of F sub hkl squared, times p sub hkl, times the LP factor of theta, times e to the negative two M.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: The absolute value of F sub hkl squared is the structure factor squared — encodes atomic positions and scattering power.
[PROFESSOR_T]: p sub hkl is the multiplicity factor — the number of symmetry-equivalent planes that contribute to the same powder ring.
[PROFESSOR_T]: LP of theta is the Lorentz-polarization factor — a geometric and polarization correction.
[PROFESSOR_T]: e to the negative two M is the Debye-Waller temperature factor — accounts for thermal vibration of atoms.
[PROFESSOR_T]: On a typical exam, you will compute the absolute value of F squared and multiply by p and LP. The Debye-Waller factor is sometimes omitted or given.
[pause]
[PROFESSOR_T]: Equation number ten. The Lorentz-polarization factor.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: LP equals the quantity one plus cosine squared of two theta, all divided by the quantity sine squared of theta times cosine of theta.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: The numerator, one plus cosine squared of two theta, is the polarization factor. X-rays are partially polarized upon scattering.
[PROFESSOR_T]: The denominator, sine squared of theta times cosine of theta, is the Lorentz factor. It accounts for the geometric probability that a crystallite in a random powder is oriented to diffract, and for the angular spread of the diffraction peak.
[PROFESSOR_T]: Physical meaning: LP is large at low angles and drops off at high angles. This is why low-angle peaks tend to be strong even when the structure factor squared is modest.
[PROFESSOR_T]: Units: dimensionless.
[pause]
[PROFESSOR_T]: Equation number eleven. The Scherrer equation.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: B sub t equals 0.9 times lambda divided by the quantity t times cosine of theta.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: B sub t is the full width at half maximum, FWHM, of the diffraction peak due to finite crystallite size. Units: radians. I will say that again. Radians. Not degrees. If the problem gives you FWHM in degrees, you must convert to radians before using this equation: B sub rad equals B sub degrees times pi divided by 180.
[PROFESSOR_T]: 0.9 is the Scherrer constant — a shape-dependent factor near unity.
[PROFESSOR_T]: lambda is the X-ray wavelength. Same units as t.
[PROFESSOR_T]: t is the crystallite size — the dimension of the coherently diffracting domain. Units: same as lambda, typically Angstroms or nanometers.
[PROFESSOR_T]: theta is the Bragg angle.
[PROFESSOR_T]: Physical meaning: smaller crystallites produce broader peaks. This equation lets you estimate crystallite size from peak width. Valid range is roughly 5 to 200 nanometers. Above 200 nanometers, the broadening is smaller than the instrument resolution.
[PROFESSOR_T]: Critical distinction: t is crystallite size, not grain size. A single grain can contain multiple crystallites separated by low-angle boundaries or stacking faults.
[pause]
[PROFESSOR_T]: Equation number twelve. Strain broadening.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: The absolute value of B sub epsilon equals four times epsilon times tangent of theta.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: B sub epsilon is the peak broadening due to non-uniform microstrain. Units: radians.
[PROFESSOR_T]: epsilon is the microstrain — delta d divided by d — a dimensionless quantity representing the fractional variation in d-spacing within the sample.
[PROFESSOR_T]: theta is the Bragg angle.
[PROFESSOR_T]: Physical meaning: strain broadening increases with tangent of theta, which means it becomes more severe at higher angles. Compare this with Scherrer broadening, which increases with one over cosine of theta. The different angular dependence is how you separate size and strain contributions using a Williamson-Hall plot.
[PROFESSOR_T]: The Williamson-Hall equation combines both: B times cosine of theta equals 0.9 times lambda divided by t, plus four times epsilon times sine of theta. Plot B cosine theta on the y-axis versus sine theta on the x-axis. The intercept gives you the crystallite size. The slope gives you the strain.
[pause]
[PROFESSOR_T]: Equation number thirteen. Thermal expansion peak shift.
[PROFESSOR_T]: Here is the equation.
[PROFESSOR_T]: delta of two theta equals negative two times alpha sub L times delta T times tangent of theta.
[PROFESSOR_T]: Let me break that down.
[PROFESSOR_T]: delta of two theta is the shift in the peak position. Units: radians. Convert to degrees by multiplying by 180 divided by pi.
[PROFESSOR_T]: alpha sub L is the linear coefficient of thermal expansion. Units: inverse Kelvin, K to the negative one.
[PROFESSOR_T]: delta T is the temperature change. Units: Kelvin.
[PROFESSOR_T]: theta is the Bragg angle at the original temperature.
[PROFESSOR_T]: The negative sign is critical. When temperature increases, delta T is positive. Alpha sub L is positive. Tangent of theta is positive. So delta of two theta is negative — the peak shifts to lower two theta. This makes physical sense: higher temperature means larger lattice parameter, larger d-spacing, and from Bragg's Law, larger d means smaller theta.
[PROFESSOR_T]: When to use it: HW6 Q3 — aluminum (220) peak shift from 293 Kelvin to 800 Kelvin. That is the textbook application.
[pause]
[PROFESSOR_T]: That is all thirteen. Let me give you the quick count. Equations one through three — X-ray generation and basic geometry. Equations four and five — d-spacing for non-cubic systems. Equation six — atomic scattering. Equation seven — structure factor. Equation eight — converting complex F to intensity. Equations nine and ten — full intensity with multiplicity and LP. Equations eleven and twelve — peak broadening. Equation thirteen — thermal effects. Thirteen equations, and every single one could appear on your exam.
[pause]
[PROFESSOR_T]: ---
[PROFESSOR_T]: PART B — SELECTION RULES AND MULTIPLICITY
[PROFESSOR_T]: ---
[PROFESSOR_T]: Selection rules tell you which peaks are present in a diffraction pattern. Multiplicity tells you how many symmetry-equivalent planes contribute to each peak. Both are critical for interpreting powder patterns and calculating relative intensities.
[pause]
[PROFESSOR_T]: Selection rules. Five structures you must know.
[PROFESSOR_T]: Structure one. Simple cubic, cP. All hkl allowed. No systematic absences. Every combination of h, k, l produces a nonzero structure factor. The only real example is polonium.
[PROFESSOR_T]: Structure two. Body-centered cubic, cI, or BCC. The rule is h plus k plus l must equal an even number. If h plus k plus l is odd, the structure factor is zero and the peak is absent.
[PROFESSOR_T]: How to remember this: BCC has an atom at (0,0,0) and an atom at (one-half, one-half, one-half). The second atom contributes a phase factor of e to the i pi times h plus k plus l. If h plus k plus l is odd, this equals negative one, and the two contributions cancel perfectly. If h plus k plus l is even, this equals positive one, and they add.
[PROFESSOR_T]: The N sequence for BCC is: 2, 4, 6, 8, 10, 12, 14, 16. Those correspond to reflections (110), (200), (211), (220), (310), (222), (321), (400). Notice N equals 1 is absent — the (100) reflection is forbidden in BCC.
[PROFESSOR_T]: Structure three. Face-centered cubic, cF, or FCC. The rule is h, k, l must be unmixed — all three must be odd, or all three must be even. If they are mixed — some odd, some even — the structure factor is zero.
[PROFESSOR_T]: The N sequence for FCC is: 3, 4, 8, 11, 12, 16, 19, 20. Those correspond to (111), (200), (220), (311), (222), (400), (331), (420). Notice N equals 1, 2, 5, 6, 7, 9, 10, 13, 14, 15 are all absent.
[PROFESSOR_T]: Structure four. Diamond cubic. This is FCC with a two-atom motif at (0,0,0) and (one-quarter, one-quarter, one-quarter). The FCC rules apply first — h, k, l must be unmixed. Then an additional condition: if h plus k plus l equals four n plus two — meaning the sum is 2, 6, 10, 14 — the reflection is also forbidden.
[PROFESSOR_T]: So diamond cubic allows: h, k, l all odd with any sum, and h, k, l all even only when h plus k plus l does not equal four n plus two. The allowed N values are: 3, 8, 11, 16, 19, 24, 27. Notice N equals 4 is forbidden in diamond cubic but allowed in FCC — that is the (200) reflection, gone.
[PROFESSOR_T]: Structure five. Zinc-blende. Same geometry as diamond cubic, but with two different atom types — one at (0,0,0) and the other at (one-quarter, one-quarter, one-quarter). The FCC unmixed condition still applies. But because the two atoms have different scattering factors — f sub A is not equal to f sub B — some reflections that would be zero in diamond cubic are now merely weak. The structure factor for unmixed indices becomes f sub A plus or minus f sub B times a phase factor, so reflections like (200) can appear with an intensity proportional to the quantity f sub A minus f sub B squared.
[pause]
[PROFESSOR_T]: Now multiplicity. The multiplicity p sub hkl counts how many equivalent planes in a crystal system contribute to the same powder diffraction ring. For cubic systems, here is the complete table you need to memorize.
[PROFESSOR_T]: The {100} family — that includes (100), (010), (001) and their negatives — six planes total. p equals 6.
[PROFESSOR_T]: The {110} family — (110), (101), (011) and negatives — twelve planes. p equals 12.
[PROFESSOR_T]: The {111} family — (111) and negatives — eight planes. p equals 8.
[PROFESSOR_T]: The {200} family — same as {100} with doubled indices, same multiplicity. p equals 6.
[PROFESSOR_T]: The {210} family — twenty-four planes. p equals 24.
[PROFESSOR_T]: The {211} family — twenty-four planes. p equals 24.
[PROFESSOR_T]: The {220} family — same as {110}. p equals 12.
[PROFESSOR_T]: The {221} family — twenty-four planes. p equals 24.
[PROFESSOR_T]: The {310} family — twenty-four planes. p equals 24.
[PROFESSOR_T]: The {311} family — twenty-four planes. p equals 24.
[PROFESSOR_T]: The {222} family — same as {111}. p equals 8.
[PROFESSOR_T]: The {321} family — the general case where h, k, l are all different and nonzero — forty-eight planes. p equals 48.
[PROFESSOR_T]: The pattern: if all three indices are different and nonzero, p equals 48. If two are the same, p equals 24. If two are zero, p equals 6. If one is zero and the other two are equal, p equals 12. If all three are equal, p equals 8.
[pause]
[PROFESSOR_T]: ---
[PROFESSOR_T]: PART C — CALCULATION TEMPLATES
[PROFESSOR_T]: ---
[PROFESSOR_T]: Four templates. These are the exact procedures you will follow on the exam. Memorize the steps. Practice them until they are automatic.
[pause]
[PROFESSOR_T]: Template one. Index a cubic powder pattern.
[PROFESSOR_T]: You are given: a list of two theta values and the X-ray wavelength lambda.
[PROFESSOR_T]: You need to find: the Bravais lattice type, the hkl assignment for each peak, and the lattice parameter a.
[PROFESSOR_T]: Step one. For each peak, divide the two theta value by two to get theta. Then calculate sine squared of theta.
[PROFESSOR_T]: Step two. Divide every sine squared theta value by the smallest one. These ratios should come out close to simple integers or simple fractions of integers.
[PROFESSOR_T]: Step three. Identify the N sequence. If the ratios are 1, 2, 3, 4, 5, 6, 8 — all integers present except 7 — it is simple cubic, cP. If the ratios are 1, 2, 3, 4, 5, 6, 7 when multiplied by two to get all even — meaning 2, 4, 6, 8, 10, 12, 14 — it is body-centered cubic, cI. If the ratios are 3, 4, 8, 11, 12 — the unmixed sequence — it is face-centered cubic, cF.
[PROFESSOR_T]: Step four. Assign hkl to each peak. N equals 1 gives (100). N equals 2 gives (110). N equals 3 gives (111). N equals 4 gives (200). N equals 5 gives (210). N equals 6 gives (211). N equals 8 gives (220). N equals 9 gives (300) or (221). N equals 10 gives (310). N equals 11 gives (311). N equals 12 gives (222).
[PROFESSOR_T]: Step five. Calculate the lattice parameter from each peak: a equals lambda times the square root of N, all divided by two times sine of theta. Do this for every peak.
[PROFESSOR_T]: Step six. Average all the a values. Report the average as your best estimate of the lattice parameter.
[PROFESSOR_T]: Pro tip: the high-angle peaks give more accurate a values than the low-angle peaks, because the sine function is more sensitive to angle changes near 90 degrees. If you want the best precision, weight the high-angle values more heavily or use the Nelson-Riley extrapolation.
[pause]
[PROFESSOR_T]: Template two. Calculate the structure factor for a cubic crystal.
[PROFESSOR_T]: You are given: the crystal structure with atom positions in fractional coordinates.
[PROFESSOR_T]: You need to find: the structure factor F sub hkl, the absolute value of F squared, and the systematic absence conditions.
[PROFESSOR_T]: Step one. List every atom in the unit cell with its fractional coordinates u, v, w. Do not forget the atoms generated by the lattice centering — FCC has four lattice points, BCC has two, simple cubic has one.
[PROFESSOR_T]: Step two. Write out the structure factor sum: F sub hkl equals the sum of f sub m times e to the two pi i times the quantity h u sub m plus k v sub m plus l w sub m, for every atom m.
[PROFESSOR_T]: Step three. Evaluate the exponential terms. The key identity: e to the n pi i equals negative one to the power n, when n is an integer. So if h u plus k v plus l w is an integer, you get plus one or minus one.
[PROFESSOR_T]: Step four. Group and simplify. Factor out common terms. Combine the contributions.
[PROFESSOR_T]: Step five. Compute the absolute value of F squared. If F equals a plus i b, then the absolute value of F squared equals a squared plus b squared.
[PROFESSOR_T]: Step six. Identify the conditions when the absolute value of F squared equals zero. Those are your systematic absences. State them as selection rules — for example, "allowed when h plus k plus l is even."
[PROFESSOR_T]: Common pitfall for multi-species crystals: you cannot factor out a single f from the sum if the unit cell contains more than one type of atom. Each atom type has its own scattering factor. f sub A is not equal to f sub B.
[pause]
[PROFESSOR_T]: Template three. Calculate the thermal expansion peak shift.
[PROFESSOR_T]: You are given: the linear thermal expansion coefficient alpha sub L, the temperature change delta T, the hkl reflection, the lattice parameter at the starting temperature, and the X-ray wavelength.
[PROFESSOR_T]: You need to find: the shift in two theta and the new peak position.
[PROFESSOR_T]: Step one. Calculate d sub hkl at the starting temperature. For cubic: d equals a divided by the square root of h squared plus k squared plus l squared.
[PROFESSOR_T]: Step two. Find theta at the starting temperature from Bragg's Law: sine of theta equals lambda divided by two d. Then theta equals arcsine of that value.
[PROFESSOR_T]: Step three. Calculate the peak shift: delta of two theta equals negative two times alpha sub L times delta T times tangent of theta. This gives the shift in radians.
[PROFESSOR_T]: Step four. Convert to degrees: delta of two theta in degrees equals delta of two theta in radians times 180 divided by pi.
[PROFESSOR_T]: Step five. Calculate the new peak position: new two theta equals old two theta plus delta of two theta. Since delta of two theta is negative for a temperature increase, the peak moves to lower angles — to the left on the diffraction pattern.
[PROFESSOR_T]: Sanity check: heating should always shift peaks to the left. Cooling should shift peaks to the right. If your answer says otherwise, you made a sign error.
[pause]
[PROFESSOR_T]: Template four. Calculate crystallite size from the Scherrer equation.
[PROFESSOR_T]: You are given: the FWHM of a diffraction peak (usually in degrees), the two theta position of the peak, and the X-ray wavelength.
[PROFESSOR_T]: You need to find: the crystallite size t.
[PROFESSOR_T]: Step one. Convert the FWHM from degrees to radians. B sub rad equals B sub degrees times pi divided by 180. This step is critical. I cannot emphasize this enough. If you skip this step, your answer will be wrong by a factor of roughly 57.
[PROFESSOR_T]: Step two. Find theta. If you are given two theta, divide by two.
[PROFESSOR_T]: Step three. Apply the Scherrer equation: t equals 0.9 times lambda divided by the quantity B sub rad times cosine of theta.
[PROFESSOR_T]: Step four. Check units. If lambda is in Angstroms, t will be in Angstroms. If lambda is in nanometers, t will be in nanometers. Convert as needed — one nanometer equals ten Angstroms.
[PROFESSOR_T]: Step five. Sanity check. Crystallite sizes below about five nanometers or above about 200 nanometers are unusual for Scherrer analysis. If you get 0.5 nanometers, you probably forgot to convert degrees to radians.
[pause]
[PROFESSOR_T]: ---
[PROFESSOR_T]: PART D — TOP TEN EXAM TRAPS
[PROFESSOR_T]: ---
[PROFESSOR_T]: These are the ten mistakes I see most often. Every single one of these has cost students full marks on an exam. Know them. Avoid them.
[pause]
[PROFESSOR_T]: Trap number one. Two theta versus theta.
[PROFESSOR_T]: A lot of students read the two theta value directly off the diffractometer output and plug it straight into Bragg's Law. But Bragg's Law uses theta, not two theta. You must divide the diffractometer reading by two before calculating sine of theta.
[PROFESSOR_T]: The correct approach: if the peak is at two theta equals 65 degrees, then theta equals 32.5 degrees. Sine of 32.5 degrees equals 0.5373. Use that in Bragg's Law.
[pause]
[PROFESSOR_T]: Trap number two. Unit mismatch between lambda and d.
[PROFESSOR_T]: A lot of students mix Angstroms and nanometers in the same equation. Lambda in Angstroms and d in nanometers, or vice versa.
[PROFESSOR_T]: The correct approach: pick one unit system and stick with it. Cu K-alpha is 1.5406 Angstroms or 0.15406 nanometers. Use the same unit for d, for a, and for lambda throughout the entire problem.
[pause]
[PROFESSOR_T]: Trap number three. Scherrer equation with FWHM in degrees.
[PROFESSOR_T]: A lot of students plug the FWHM directly from the diffraction pattern into the Scherrer equation without converting to radians.
[PROFESSOR_T]: The correct approach: always convert first. B sub rad equals B sub degrees times pi divided by 180. A FWHM of 0.5 degrees becomes 0.00873 radians. That factor of 57 will destroy your answer if you skip it.
[pause]
[PROFESSOR_T]: Trap number four. N equals seven is impossible for cubic systems.
[PROFESSOR_T]: A lot of students assign N equals 7 to a peak in a powder pattern. But there is no combination of integers h, k, l where h squared plus k squared plus l squared equals seven. Try it. 2 squared plus 1 squared plus 1 squared equals 6. 2 squared plus 1 squared plus 2 squared equals 9. There is no way to get 7.
[PROFESSOR_T]: The correct approach: when you see a gap in the N sequence between 6 and 8, that is expected. It is not an error in your calculation. N goes 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12, 13, 14, 16. No 7, no 15.
[pause]
[PROFESSOR_T]: Trap number five. Multiplicity of {100} in cubic.
[PROFESSOR_T]: A lot of students write p equals 3, thinking of three planes: (100), (010), (001). Or p equals 12, confusing it with {110}.
[PROFESSOR_T]: The correct approach: {100} includes both positive and negative versions. (100), (bar 1 0 0), (010), (0 bar 1 0), (001), (0 0 bar 1). That is six planes. p equals 6.
[pause]
[PROFESSOR_T]: Trap number six. Direction of thermal expansion peak shift.
[PROFESSOR_T]: A lot of students calculate the magnitude of the peak shift correctly but get the direction wrong — they say the peak shifts to higher two theta upon heating.
[PROFESSOR_T]: The correct approach: heating increases the lattice parameter. Larger lattice parameter means larger d-spacing. Larger d means smaller sine of theta from Bragg's Law. Smaller theta means lower two theta. Peaks shift left on the pattern. The negative sign in the equation delta of two theta equals negative two times alpha sub L times delta T times tangent of theta encodes this automatically. Trust the sign.
[pause]
[PROFESSOR_T]: Trap number seven. Structure factor equals zero does not mean planes do not exist.
[PROFESSOR_T]: A lot of students say "the (100) planes do not exist in BCC." That is wrong. The (100) planes absolutely exist — they are a real set of lattice planes with a real d-spacing. The structure factor for (100) is zero in BCC because the atom at (one-half, one-half, one-half) produces a scattered wave that exactly cancels the wave from the atom at the origin. The planes exist. The diffraction peak does not.
[PROFESSOR_T]: The correct approach: say "the (100) reflection is systematically absent in BCC" or "the (100) peak is forbidden." Never say the planes do not exist.
[pause]
[PROFESSOR_T]: Trap number eight. Multi-species crystals — you cannot factor out f.
[PROFESSOR_T]: A lot of students write the structure factor for NaCl or GaAs as f times some expression. But Na and Cl have different scattering factors. Ga and As have different scattering factors.
[PROFESSOR_T]: The correct approach: keep each atom's scattering factor explicit. Write f sub Na for sodium and f sub Cl for chlorine. The structure factor will contain terms like f sub Na plus or minus f sub Cl. You can only factor out f when all atoms in the unit cell are the same element.
[pause]
[PROFESSOR_T]: Trap number nine. KCl looks simple cubic — but it is not.
[PROFESSOR_T]: A lot of students see a KCl diffraction pattern that has all integer N values and conclude that KCl has a simple cubic structure. It does not. KCl has the NaCl structure — face-centered cubic with a two-atom motif. But potassium ion K plus has 18 electrons and chloride ion Cl minus also has 18 electrons. Their scattering factors are nearly identical: f sub K is approximately equal to f sub Cl. So the reflections where the structure factor is proportional to f sub K minus f sub Cl have nearly zero intensity and effectively vanish. The remaining peaks follow the simple cubic N sequence.
[PROFESSOR_T]: The correct approach: state that KCl has the NaCl structure type with cF Bravais lattice, but the near-equality of f sub K and f sub Cl causes the all-odd hkl reflections to have negligible intensity, making the pattern appear as if the structure were simple cubic with a halved lattice parameter.
[pause]
[PROFESSOR_T]: Trap number ten. Scherrer gives crystallite size, not grain size.
[PROFESSOR_T]: A lot of students equate the Scherrer crystallite size with the grain size observed in a micrograph. But a grain can contain subgrains, domains, and other internal boundaries that break up the coherent scattering volume. The crystallite — the coherent diffraction domain — can be smaller than the grain.
[PROFESSOR_T]: The correct approach: call it "crystallite size" or "coherent domain size." Note that crystallite size is less than or equal to grain size. If the problem asks for grain size and gives you Scherrer data, you can say the Scherrer result provides a lower bound on the grain size.
[pause]
[PROFESSOR_T]: ---
[PROFESSOR_T]: PART E — RAPID PRACTICE PROBLEMS
[PROFESSOR_T]: ---
[PROFESSOR_T]: Three problems. I will work each one start to finish. Follow along with pencil and paper.
[pause]
[PROFESSOR_T]: Practice problem one. Powder pattern indexing.
[PROFESSOR_T]: You are given six diffraction peaks from a powder sample measured with Cu K-alpha radiation, lambda equals 1.5406 Angstroms. The two theta values are: 38.47, 44.67, 65.13, 78.23, 82.43, and 98.95 degrees.
[PROFESSOR_T]: Determine the Bravais lattice, assign hkl indices, and calculate the lattice parameter.
[PROFESSOR_T]: Step one. Calculate theta and sine squared theta for each peak.
[PROFESSOR_T]: Peak one: two theta equals 38.47, theta equals 19.235 degrees. Sine of 19.235 equals 0.3295. Sine squared equals 0.1086.
[PROFESSOR_T]: Peak two: two theta equals 44.67, theta equals 22.335 degrees. Sine of 22.335 equals 0.3799. Sine squared equals 0.1443.
[PROFESSOR_T]: Peak three: two theta equals 65.13, theta equals 32.565 degrees. Sine of 32.565 equals 0.5383. Sine squared equals 0.2898.
[PROFESSOR_T]: Peak four: two theta equals 78.23, theta equals 39.115 degrees. Sine of 39.115 equals 0.6307. Sine squared equals 0.3978.
[PROFESSOR_T]: Peak five: two theta equals 82.43, theta equals 41.215 degrees. Sine of 41.215 equals 0.6590. Sine squared equals 0.4343.
[PROFESSOR_T]: Peak six: two theta equals 98.95, theta equals 49.475 degrees. Sine of 49.475 equals 0.7602. Sine squared equals 0.5779.
[PROFESSOR_T]: Step two. Divide each sine squared theta by the smallest value, 0.1086.
[PROFESSOR_T]: Ratios: 1.00, 1.33, 2.67, 3.66, 4.00, 5.32.
[PROFESSOR_T]: These are not clean integers. Let me multiply by 3: 3.00, 3.99, 8.00, 10.99, 12.00, 15.97.
[PROFESSOR_T]: Rounding: 3, 4, 8, 11, 12, 16. That is the classic FCC sequence.
[PROFESSOR_T]: Step three. Bravais lattice: face-centered cubic, cF.
[PROFESSOR_T]: Step four. Assign hkl. N equals 3 gives (111). N equals 4 gives (200). N equals 8 gives (220). N equals 11 gives (311). N equals 12 gives (222). N equals 16 gives (400).
[PROFESSOR_T]: Step five. Calculate a from each peak using a equals lambda times the square root of N divided by two times sine of theta.
[PROFESSOR_T]: Peak one: a equals 1.5406 times the square root of 3 divided by two times 0.3295 equals 1.5406 times 1.7321 divided by 0.6590 equals 4.048 Angstroms.
[PROFESSOR_T]: Peak two: a equals 1.5406 times the square root of 4 divided by two times 0.3799 equals 1.5406 times 2 divided by 0.7598 equals 4.054 Angstroms.
[PROFESSOR_T]: Peak three: a equals 1.5406 times the square root of 8 divided by two times 0.5383 equals 1.5406 times 2.8284 divided by 1.0766 equals 4.047 Angstroms.
[PROFESSOR_T]: Peak four: a equals 1.5406 times the square root of 11 divided by two times 0.6307 equals 1.5406 times 3.3166 divided by 1.2614 equals 4.050 Angstroms.
[PROFESSOR_T]: Peak five: a equals 1.5406 times the square root of 12 divided by two times 0.6590 equals 1.5406 times 3.4641 divided by 1.3180 equals 4.048 Angstroms.
[PROFESSOR_T]: Peak six: a equals 1.5406 times the square root of 16 divided by two times 0.7602 equals 1.5406 times 4 divided by 1.5204 equals 4.052 Angstroms.
[PROFESSOR_T]: Step six. Average a: 4.048 plus 4.054 plus 4.047 plus 4.050 plus 4.048 plus 4.052, all divided by 6, equals 4.050 Angstroms.
[PROFESSOR_T]: This matches aluminum, which has a literature lattice parameter of 4.0494 Angstroms in an FCC structure. Problem solved.
[pause]
[PROFESSOR_T]: Practice problem two. Structure factor for BCC.
[PROFESSOR_T]: You are given a BCC metal — say, tungsten — with atoms at (0,0,0) and (one-half, one-half, one-half). Calculate the structure factor F sub hkl and the absolute value of F squared for the reflections (110), (200), and (111). All atoms are the same element with scattering factor f.
[PROFESSOR_T]: The structure factor is: F equals f times the quantity one plus e to the i pi times the quantity h plus k plus l.
[PROFESSOR_T]: For (110): h plus k plus l equals 1 plus 1 plus 0 equals 2, which is even. e to the 2 pi i equals 1. F equals f times the quantity 1 plus 1 equals 2 f. The absolute value of F squared equals 4 f squared.
[PROFESSOR_T]: For (200): h plus k plus l equals 2 plus 0 plus 0 equals 2, which is even. F equals f times the quantity 1 plus 1 equals 2 f. The absolute value of F squared equals 4 f squared.
[PROFESSOR_T]: For (111): h plus k plus l equals 1 plus 1 plus 1 equals 3, which is odd. e to the 3 pi i equals negative 1. F equals f times the quantity 1 minus 1 equals 0. The absolute value of F squared equals 0.
[PROFESSOR_T]: Results: (110) allowed with intensity proportional to 4 f squared. (200) allowed with intensity proportional to 4 f squared. (111) forbidden — consistent with the BCC selection rule that h plus k plus l must be even.
[PROFESSOR_T]: This confirms the selection rule by direct calculation. On the exam, you can either derive it from the structure factor like we just did, or state the rule and apply it. If the problem says "derive," you must show the structure factor work.
[pause]
[PROFESSOR_T]: Practice problem three. Thermal expansion peak shift.
[PROFESSOR_T]: You are given aluminum with cubic lattice parameter a equals 4.0494 Angstroms at 293 Kelvin. The linear thermal expansion coefficient alpha sub L equals 23.1 times 10 to the negative 6 per Kelvin. Cu K-alpha radiation, lambda equals 1.5406 Angstroms. Find the shift in the (220) peak when the sample is heated to 800 Kelvin.
[PROFESSOR_T]: Step one. Calculate d sub 220 at room temperature. d equals a divided by the square root of h squared plus k squared plus l squared equals 4.0494 divided by the square root of 4 plus 4 plus 0 equals 4.0494 divided by 2.8284 equals 1.4317 Angstroms.
[PROFESSOR_T]: Step two. Find theta at room temperature from Bragg's Law. Sine of theta equals lambda divided by two d equals 1.5406 divided by two times 1.4317 equals 1.5406 divided by 2.8634 equals 0.5381. Theta equals arcsine of 0.5381 equals 32.56 degrees.
[PROFESSOR_T]: Step three. Calculate delta T. Delta T equals 800 minus 293 equals 507 Kelvin.
[PROFESSOR_T]: Step four. Apply the peak shift formula. Delta of two theta equals negative 2 times alpha sub L times delta T times tangent of theta.
[PROFESSOR_T]: Tangent of 32.56 degrees equals 0.6394.
[PROFESSOR_T]: Delta of two theta equals negative 2 times 23.1 times 10 to the negative 6 times 507 times 0.6394.
[PROFESSOR_T]: Let me work through the arithmetic. 23.1 times 10 to the negative 6 times 507 equals 0.01171. Times 0.6394 equals 0.007489. Times negative 2 equals negative 0.01498 radians.
[PROFESSOR_T]: Step five. Convert to degrees. Negative 0.01498 times 180 divided by pi equals negative 0.858 degrees.
[PROFESSOR_T]: Step six. The original two theta was 2 times 32.56 equals 65.12 degrees. The new two theta is 65.12 minus 0.858 equals 64.26 degrees. The peak shifts about 0.86 degrees to the left — toward lower two theta — exactly as expected for thermal expansion.
[PROFESSOR_T]: Notice the direction: heating causes the peak to shift left. If your calculation gives a positive delta two theta for heating, check your signs immediately.
[pause]
[PROFESSOR_T]: ---
[PROFESSOR_T]: CLOSING
[PROFESSOR_T]: ---
[PROFESSOR_T]: That is everything. Thirteen equations. Five selection rules. A complete multiplicity table. Four calculation templates. Ten exam traps. Three fully worked problems.
[PROFESSOR_T]: You now have every tool you need for this exam. The pattern is there. The equations are there. The procedures are there. You have heard them, you have worked through them, and you understand why each one takes the form it does.
[PROFESSOR_T]: Here is my final advice. The night before the exam, write all thirteen equations on a blank sheet of paper from memory. If you can do that without looking anything up, you are ready. Then run through one problem of each type — indexing, structure factor, thermal shift, Scherrer. Fifteen minutes total. That is your warm-up.
[PROFESSOR_T]: On the exam itself: show every step. Write the equation first, then substitute values, then simplify. Label your units. Check your signs. And if a problem gives you two theta, divide by two before you do anything else.
[PROFESSOR_T]: You have put in the work. Seven episodes. Hundreds of equations. Dozens of problems. The math is not going to surprise you. The concepts are not going to surprise you.
[PROFESSOR_T]: Trust the math. Trust your preparation. Go show them what you know.
[PROFESSOR_T]: This has been Professor T. X-Ray Diffraction Unlocked, Episode eight — the complete exam review.
[PROFESSOR_T]: Good luck. You are going to do great.
