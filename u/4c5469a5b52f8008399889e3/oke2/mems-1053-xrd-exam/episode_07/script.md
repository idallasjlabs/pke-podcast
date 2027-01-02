---
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
episode: 7
title: "Complex Structures — Perovskites, Ordered Alloys, and Superlattices"
persona: Professor T
runtime_estimate_min: 40
created: "2026-03-26"
type: script
---

# Episode 7 Script: Complex Structures — Perovskites, Ordered Alloys, and Superlattices

---

## COLD OPEN

[PROFESSOR_T]: In Episodes Four and Five, we built the structure factor from the ground up and applied it to single-species crystals. BCC iron. FCC aluminum. Diamond cubic silicon. Beautiful, clean systems where every atom in the unit cell has the same scattering factor. But the real world is not that simple. Most materials that matter in engineering contain two, three, or more distinct atomic species sitting on different sites in the unit cell. And when those species have different scattering factors, the diffraction pattern carries a fingerprint that is far richer — and far more informative — than anything we have seen so far.

[pause]

[PROFESSOR_T]: Today we are going deep into three systems that appear directly on Homework Seven and Homework Six. First, barium titanate — BaTiO3 — the prototypical perovskite. A crystal with three different atomic species, five atoms in the unit cell, and a phase transition from cubic to tetragonal that splits peaks in the diffraction pattern. Second, iron platinum — FePt — in the L1 sub zero ordered alloy structure. A system where the ordering of atoms on specific sublattice sites creates superstructure reflections that vanish completely when the alloy is disordered. And third, a polymer-nanoparticle superlattice where we have to figure out whether nanoparticles can fit in interstitial sites and what crystal structure emerges.

[pause]

[PROFESSOR_T]: These three systems will test every piece of the structure factor machinery you have learned. You will need to write multi-species structure factors, evaluate complex exponentials term by term, find extinction conditions in systems with no simple selection rule, and calculate relative intensities including multiplicity and Lorentz-polarization corrections. This is the deep end of the pool.

[pause]

[PROFESSOR_T]: Welcome to Episode Seven of X-Ray Diffraction Unlocked. I am Professor T, and let's get started.

[pause]

---

## PART 1 — BaTiO3 PEROVSKITE: THE CUBIC PHASE

[PROFESSOR_T]: Barium titanate. BaTiO3. The poster child for perovskite crystal structures. Above one hundred and twenty-five degrees Celsius, BaTiO3 exists in a cubic phase with space group P m bar 3 m. That P tells you the lattice is primitive cubic — cP. No body centering. No face centering. Just a simple cubic lattice. But the motif — the group of atoms associated with each lattice point — is anything but simple.

[pause]

[PROFESSOR_T]: Here are the atomic positions in the unit cell. Barium sits at the origin: fractional coordinates zero, zero, zero. Titanium sits at the body center position: one-half, one-half, one-half. And oxygen occupies three face-center positions: one-half, one-half, zero. One-half, zero, one-half. And zero, one-half, one-half. That gives us five atoms total in the unit cell. One barium, one titanium, and three oxygens. The chemical formula BaTiO3 — one Ba, one Ti, three O — matches perfectly.

[pause]

[PROFESSOR_T]: Now, you might look at those oxygen positions and think: wait, those are exactly the face-center positions of an FCC lattice. And you would be right geometrically. But remember — this is NOT an FCC lattice. The lattice type is primitive cubic. The face-center positions are part of the motif, not part of the lattice translations. This distinction matters enormously because the selection rules for systematic absences come from the lattice type, not the motif. A primitive cubic lattice has no systematic absences at all. Every combination of h, k, l is allowed.

[pause]

[PROFESSOR_T]: So let us write the structure factor. I need to be very careful and deliberate here. Here is the equation.

[pause]

[PROFESSOR_T]: F sub hkl equals f sub Ba times the exponential of two pi i times the quantity h times zero plus k times zero plus l times zero. Plus f sub Ti times the exponential of two pi i times the quantity h times one-half plus k times one-half plus l times one-half. Plus f sub O times the exponential of two pi i times the quantity h times one-half plus k times one-half plus l times zero. Plus f sub O times the exponential of two pi i times the quantity h times one-half plus k times zero plus l times one-half. Plus f sub O times the exponential of two pi i times the quantity zero times h plus k times one-half plus l times one-half.

[pause]

[PROFESSOR_T]: Let me simplify that. The first term is just f sub Ba, because e to the power of zero equals one. The second term: two pi i times h over two plus k over two plus l over two simplifies to i times pi times the quantity h plus k plus l. So the titanium term is f sub Ti times e to the power of i times pi times the quantity h plus k plus l.

[pause]

[PROFESSOR_T]: For the three oxygen terms, the exponents simplify similarly. The first oxygen: two pi i times h over two plus k over two equals i times pi times the quantity h plus k. The second oxygen: i times pi times the quantity h plus l. The third oxygen: i times pi times the quantity k plus l.

[pause]

[PROFESSOR_T]: So our complete, simplified structure factor is: F sub hkl equals f sub Ba, plus f sub Ti times e to the power of i pi times the quantity h plus k plus l, plus f sub O times the quantity in square brackets: e to the power of i pi times the quantity h plus k, plus e to the power of i pi times the quantity h plus l, plus e to the power of i pi times the quantity k plus l. End square brackets.

[pause]

[PROFESSOR_T]: Let me break that down into what it means physically. Each of those exponential terms equals either plus one or minus one, depending on whether the argument of the exponential is an even or odd integer. When h plus k plus l is even, the titanium exponential equals plus one. When h plus k plus l is odd, it equals minus one. Same logic for each oxygen term.

[pause]

[PROFESSOR_T]: Let us evaluate F for a specific case to build intuition. Take h k l equals 1 0 0. For the titanium term: h plus k plus l equals one, which is odd, so e to the power of i pi times one equals minus one. Titanium contributes negative f sub Ti. For the first oxygen: h plus k equals one, odd, so minus one. For the second oxygen: h plus l equals one, odd, so minus one. For the third oxygen: k plus l equals zero, even, so plus one. The oxygen bracket sums to minus one minus one plus one equals minus one. So F of 1 0 0 equals f sub Ba minus f sub Ti minus f sub O.

[pause]

[PROFESSOR_T]: Is that zero? Almost certainly not. f sub Ba is about 56 at zero scattering angle, f sub Ti is about 22, f sub O is about 8. So F of 1 0 0 is roughly 56 minus 22 minus 8, which equals 26. Not zero. The peak is present, but it is weaker than it would be if all terms added constructively.

[pause]

[PROFESSOR_T]: Now try h k l equals 1 1 1. Titanium: h plus k plus l equals three, odd, minus one. First oxygen: h plus k equals two, even, plus one. Second oxygen: h plus l equals two, even, plus one. Third oxygen: k plus l equals two, even, plus one. The oxygen bracket sums to one plus one plus one equals three. So F of 1 1 1 equals f sub Ba minus f sub Ti plus 3 times f sub O. That is about 56 minus 22 plus 24 equals 58. A strong peak.

[pause]

[PROFESSOR_T]: And h k l equals 1 1 0. Titanium: h plus k plus l equals two, even, plus one. First oxygen: h plus k equals two, even, plus one. Second oxygen: h plus l equals one, odd, minus one. Third oxygen: k plus l equals one, odd, minus one. Oxygen bracket: plus one minus one minus one equals minus one. F of 1 1 0 equals f sub Ba plus f sub Ti minus f sub O. About 56 plus 22 minus 8 equals 70. Another strong peak.

[pause]

[PROFESSOR_T]: The critical point is this: because the lattice is primitive cubic, there are no systematic absences from the lattice. Every h k l reflection exists. But the motif — having three different atoms at different positions — causes the intensity to vary dramatically from peak to peak. Some reflections have F values where all terms add constructively and the peak is strong. Others have partial cancellation and the peak is weak. But none are exactly zero for arbitrary atomic scattering factors. This is the signature of a multi-species crystal on a primitive lattice.

[pause]

### Lattice Parameter from Ionic Radii

[PROFESSOR_T]: Homework Seven Question Two Part D asks you to estimate the cubic lattice parameter from ionic radii. Here is the physical picture. In the perovskite structure, the Ba two plus ion and the O two minus ion are in contact along the face diagonal of the cube. The face diagonal has length a times the square root of two. Along that diagonal, we fit one Ba diameter and one O diameter. So the face diagonal equals two times the quantity R sub Ba plus R sub O.

[pause]

[PROFESSOR_T]: Here is the equation. a equals two times the quantity R sub Ba plus R sub O, divided by the square root of two. Equivalently, a equals the square root of two times the quantity R sub Ba plus R sub O.

[pause]

[PROFESSOR_T]: Using standard ionic radii: R sub Ba two plus equals 0.136 nanometers. R sub O two minus equals 0.140 nanometers. So a equals the square root of two times the quantity 0.136 plus 0.140. That is 1.414 times 0.276. That gives a equals 0.390 nanometers, or 3.90 Angstroms.

[pause]

[PROFESSOR_T]: The experimental value is about 4.000 Angstroms. Our estimate of 3.90 Angstroms is within about two and a half percent. Not bad, but not perfect either. This discrepancy leads us to the Goldschmidt tolerance factor, defined as t equals the quantity R sub A plus R sub X, divided by the square root of two times the quantity R sub B plus R sub X. For an ideal cubic perovskite, t equals one. When t deviates from one, the structure distorts — tilting octahedra, changing bond angles. For BaTiO3, the tolerance factor is close to one but not exactly one, which is consistent with the fact that BaTiO3 only remains cubic above 125 degrees Celsius.

[pause]

---

## PART 2 — BaTiO3: THE TETRAGONAL PHASE

[PROFESSOR_T]: Below one hundred and twenty-five degrees Celsius, BaTiO3 undergoes a structural phase transition. The cubic symmetry breaks. The titanium ion shifts slightly along the c-axis relative to the oxygen cage, creating a permanent electric dipole. This is the origin of ferroelectricity in BaTiO3 — and it is why barium titanate is used in billions of capacitors worldwide.

[pause]

[PROFESSOR_T]: The tetragonal phase has space group P 4 slash m m m with lattice parameters a equals 3.992 Angstroms and c equals 4.036 Angstroms. Notice: c is slightly larger than a. The unit cell has stretched along one axis. This tetragonal distortion means that planes which were equivalent in the cubic phase — like (100) and (001) — now have different d-spacings. A single cubic peak splits into two tetragonal peaks.

[pause]

[PROFESSOR_T]: Here is the d-spacing equation for tetragonal crystals. One divided by d squared equals the quantity h squared plus k squared, all divided by a squared, plus l squared divided by c squared.

[pause]

[PROFESSOR_T]: Let me break that down. h, k, and l are the Miller indices. a and c are the tetragonal lattice parameters. The key difference from cubic: in cubic, a equals b equals c, so the formula collapses to one over d squared equals h squared plus k squared plus l squared, all over a squared. In tetragonal, a equals b but c is different, so the h and k terms share one parameter and the l term gets a different one.

[pause]

[PROFESSOR_T]: Now let us find the first two Bragg peaks — the two reflections with the largest d-spacing, which correspond to the smallest 2 theta angles.

[pause]

[PROFESSOR_T]: Candidate one: the (001) reflection. h equals zero, k equals zero, l equals one. One over d squared equals zero over a squared plus one over c squared. So d sub 001 equals c equals 4.036 Angstroms.

[pause]

[PROFESSOR_T]: Candidate two: the (100) reflection. h equals one, k equals zero, l equals zero. One over d squared equals one over a squared plus zero. So d sub 100 equals a equals 3.992 Angstroms.

[pause]

[PROFESSOR_T]: Since c is larger than a, d sub 001 is larger than d sub 100. Larger d means smaller 2 theta. So the first peak is (001) and the second peak is (100).

[pause]

[PROFESSOR_T]: Let me calculate the Bragg angles. Using Cu K alpha radiation: lambda equals 1.5412 Angstroms.

[pause]

[PROFESSOR_T]: For the first peak, (001): Bragg's Law gives sin of theta equals lambda divided by two times d. That is 1.5412 divided by two times 4.036. Let me work that out. The denominator is 8.072. So sin of theta equals 0.1909. Theta equals the arcsine of 0.1909, which is 11.00 degrees. Two theta equals 22.0 degrees.

[pause]

[PROFESSOR_T]: For the second peak, (100): sin of theta equals 1.5412 divided by two times 3.992. The denominator is 7.984. So sin of theta equals 0.1930. Theta equals 11.13 degrees. Two theta equals 22.3 degrees.

[pause]

[PROFESSOR_T]: So the first two peaks in tetragonal BaTiO3 appear at 2 theta of 22.0 degrees and 22.3 degrees. They are separated by only 0.3 degrees. In the cubic phase, these would be a single peak because d sub 100 would equal d sub 001. The splitting is a direct, measurable signature of the tetragonal distortion. This is how you detect the ferroelectric phase transition using X-ray diffraction — you watch one peak split into two as the sample cools through 125 degrees Celsius.

[pause]

### Relative Intensity Ratio

[PROFESSOR_T]: Homework Seven Question Two Part C asks for the relative intensity ratio of the first peak to the second peak. Relative intensity is proportional to the absolute value of F squared, times the multiplicity p, times the Lorentz-polarization factor LP.

[pause]

[PROFESSOR_T]: First, let me get the structure factors. We need the scattering factors at the relevant sin theta over lambda value. For both peaks, sin theta over lambda is approximately sin of 11 degrees divided by 1.5412. That is 0.1908 divided by 1.5412, which equals 0.124 inverse Angstroms. At this scattering angle, the atomic scattering factors are approximately: f sub Ba is about 50, f sub Ti is about 18, and f sub O is about 7. I am reading these from Cullity Appendix 3 — in an exam, you would be given a table or told to use specific values.

[pause]

[PROFESSOR_T]: For the (001) reflection: h equals 0, k equals 0, l equals 1. Let me evaluate each term. Titanium: e to the power of i pi times zero plus zero plus one equals e to the i pi equals minus one. Oxygen term one: e to the power of i pi times zero plus zero equals e to the zero equals plus one. Oxygen term two: e to the power of i pi times zero plus one equals e to the i pi equals minus one. Oxygen term three: e to the power of i pi times zero plus one equals e to the i pi equals minus one. The oxygen bracket is plus one minus one minus one equals minus one. So F of 001 equals f sub Ba minus f sub Ti minus f sub O. That is 50 minus 18 minus 7, which equals 25.

[pause]

[PROFESSOR_T]: The absolute value of F squared for (001) is 25 squared, which is 625.

[pause]

[PROFESSOR_T]: For the (100) reflection: h equals 1, k equals 0, l equals 0. Titanium: e to the power of i pi times one plus zero plus zero equals e to the i pi equals minus one. Oxygen term one: e to the power of i pi times one plus zero equals e to the i pi equals minus one. Oxygen term two: e to the power of i pi times one plus zero equals e to the i pi equals minus one. Oxygen term three: e to the power of i pi times zero plus zero equals e to the zero equals plus one. Oxygen bracket: minus one minus one plus one equals minus one. So F of 100 also equals f sub Ba minus f sub Ti minus f sub O, which equals 25.

[pause]

[PROFESSOR_T]: Interesting. The structure factors are identical for (001) and (100). This makes physical sense — in tetragonal symmetry, the motif arrangement produces the same scattering factor sum for these two reflections because the atom types at the corresponding positions contribute identically.

[pause]

[PROFESSOR_T]: So the absolute value of F squared is 625 for both peaks. They cancel out in the ratio.

[pause]

[PROFESSOR_T]: Next, multiplicity. In the tetragonal system, the (001) family includes (001) and (00 bar 1) — that is two equivalent planes. So p sub 001 equals 2. The (100) family includes (100), (010), (bar 1 0 0), and (0 bar 1 0) — four planes, because h and k are interchangeable in tetragonal symmetry but l is not equivalent to h or k. So p sub 100 equals 4.

[pause]

[PROFESSOR_T]: Finally, the LP factor. LP equals one plus cosine squared of 2 theta, all divided by sine squared of theta times cosine of theta. For peak one at 2 theta equals 22.0 degrees: LP equals one plus cosine squared of 22.0 degrees, divided by sine squared of 11.0 degrees times cosine of 11.0 degrees. Cosine of 22.0 degrees is 0.927. Cosine squared is 0.859. Numerator: 1.859. Sine of 11.0 degrees is 0.1908. Sine squared is 0.03641. Cosine of 11.0 degrees is 0.9816. Denominator: 0.03641 times 0.9816 equals 0.03574. LP equals 1.859 divided by 0.03574 equals 52.0.

[pause]

[PROFESSOR_T]: For peak two at 2 theta equals 22.3 degrees: the angle is so close to peak one that LP is essentially the same. LP is approximately 50.8. The difference is less than 3 percent.

[pause]

[PROFESSOR_T]: Now the ratio. I of peak one divided by I of peak two equals the absolute value of F sub 001 squared times p sub 001 times LP sub 001, all divided by the absolute value of F sub 100 squared times p sub 100 times LP sub 100. The F squared terms cancel. That leaves p sub 001 times LP sub 001 over p sub 100 times LP sub 100. That is 2 times 52.0 divided by 4 times 50.8. That is 104.0 divided by 203.2, which equals 0.51.

[pause]

[PROFESSOR_T]: So the first peak — the (001) reflection — has about half the intensity of the second peak — the (100) reflection. Even though (001) appears at slightly lower angle and has the same structure factor, its multiplicity is only 2 compared to 4. The multiplicity ratio dominates the intensity ratio here. Write that on your exam: when structure factors are equal, multiplicity controls relative intensity.

[pause]

---

## PART 3 — FePt L1 SUB ZERO ORDERED ALLOY

[PROFESSOR_T]: Now we move to a completely different system that illustrates one of the most powerful concepts in diffraction: superstructure reflections. Iron platinum — FePt — in the L1 sub zero ordered structure.

[pause]

[PROFESSOR_T]: L1 sub zero — that is the letter L, the number one, a subscript zero — is a specific crystal structure type also called the copper-gold one type. In this structure, the two atomic species occupy distinct sublattice sites in an ordered arrangement. For FePt, the iron atoms form layers in the a-b plane and the platinum atoms form layers offset by half a unit cell along c. The result is a tetragonal unit cell with space group P 4 slash m m m.

[pause]

[PROFESSOR_T]: The lattice parameters are a equals 3.85 Angstroms and c equals 3.71 Angstroms. Notice that c is less than a in FePt — the opposite of BaTiO3. The unit cell is compressed along the ordering direction.

[pause]

[PROFESSOR_T]: Here are the four atomic positions in the unit cell. Iron occupies two positions: zero comma zero comma zero, and one-half comma one-half comma zero. Platinum occupies two other positions: zero comma one-half comma one-half, and one-half comma zero comma one-half. Four atoms total. Two iron. Two platinum.

[pause]

[PROFESSOR_T]: Now let us write the structure factor term by term. Here is the equation.

[pause]

[PROFESSOR_T]: F sub hkl equals f sub Fe times the exponential of two pi i times the quantity h times zero plus k times zero plus l times zero, plus f sub Fe times the exponential of two pi i times the quantity h times one-half plus k times one-half plus l times zero, plus f sub Pt times the exponential of two pi i times the quantity h times zero plus k times one-half plus l times one-half, plus f sub Pt times the exponential of two pi i times the quantity h times one-half plus k times zero plus l times one-half.

[pause]

[PROFESSOR_T]: Simplifying each term. The first iron term: exponent is zero, so the term equals f sub Fe. The second iron term: the exponent becomes i times pi times the quantity h plus k. So: f sub Fe times e to the power of i pi times the quantity h plus k. The first platinum term: exponent becomes i pi times the quantity k plus l. So: f sub Pt times e to the power of i pi times the quantity k plus l. The second platinum term: exponent becomes i pi times the quantity h plus l. So: f sub Pt times e to the power of i pi times the quantity h plus l.

[pause]

[PROFESSOR_T]: The complete simplified structure factor is: F sub hkl equals f sub Fe times the quantity one plus e to the power of i pi times the quantity h plus k, plus f sub Pt times the quantity e to the power of i pi times the quantity k plus l, plus e to the power of i pi times the quantity h plus l.

[pause]

[PROFESSOR_T]: Let me break that down into two pieces. Define piece one — the iron piece — as one plus e to the power of i pi times the quantity h plus k. This equals 2 when h plus k is even, and equals 0 when h plus k is odd. Define piece two — the platinum piece — as e to the power of i pi times the quantity k plus l, plus e to the power of i pi times the quantity h plus l. Factor out: this equals e to the i pi l times the quantity e to the i pi k plus e to the i pi h. When h plus k is even, this simplifies to 2 times e to the i pi l times e to the i pi k. When h plus k is odd, the two terms inside have opposite sign and we need to be more careful.

[pause]

[PROFESSOR_T]: Let me just evaluate F for several important cases systematically.

[pause]

[PROFESSOR_T]: Case one: h plus k even, l even — for example (110) or (200). The iron piece equals 2. For the platinum piece, when h plus k is even and l is even: e to the i pi times the quantity k plus l equals plus or minus one depending on parity. Let me take (200). h equals 2, k equals 0, l equals 0. Iron piece: one plus e to the i pi times two equals one plus one equals two. Platinum piece: e to the zero plus e to the i pi times two equals one plus one equals two. F equals 2 f sub Fe plus 2 f sub Pt. This is a strong, fundamental reflection — same as you would get from a disordered FCC-like structure.

[pause]

[PROFESSOR_T]: Case two: h plus k even, l odd — for example (001) or (111). Take (001). h equals 0, k equals 0, l equals 1. Iron piece: one plus e to the zero equals two. Platinum piece: e to the i pi times one plus e to the i pi times one equals minus one plus minus one equals minus two. F equals 2 f sub Fe minus 2 f sub Pt.

[pause]

[PROFESSOR_T]: Stop right there. This is a superstructure reflection. In the fundamental reflections we got F proportional to f sub Fe plus f sub Pt. Here we get F proportional to f sub Fe minus f sub Pt. The intensity is proportional to the absolute value of f sub Fe minus f sub Pt, squared. This peak only exists because iron and platinum have different scattering factors. If they were the same — if f sub Fe equaled f sub Pt — then f sub Fe minus f sub Pt would be zero and this peak would vanish.

[pause]

[PROFESSOR_T]: Case three: h plus k odd — for example (100) or (010). Take (100). h equals 1, k equals 0, l equals 0. Iron piece: one plus e to the i pi times one equals one minus one equals zero. Platinum piece: e to the zero plus e to the i pi equals one minus one equals zero. F equals zero. This reflection is extinct.

[pause]

[PROFESSOR_T]: Case four: h plus k odd — another example, (011). h equals 0, k equals 1, l equals 1. Iron piece: one plus e to the i pi equals one minus one equals zero. Platinum piece: e to the i pi times two plus e to the i pi times one equals one minus one equals zero. F equals zero. Also extinct.

[pause]

[PROFESSOR_T]: So here is the pattern. Reflections with h plus k odd are systematically absent regardless of l. Among the surviving reflections where h plus k is even, those with h plus k plus l even give fundamental reflections with F proportional to f sub Fe plus f sub Pt, and those with h plus k plus l odd give superstructure reflections with F proportional to f sub Fe minus f sub Pt.

[pause]

### What Happens When f_A Equals f_B

[PROFESSOR_T]: Homework Seven Question Three Part C asks: what happens to the diffraction pattern if f sub Fe equals f sub Pt? Let us call both f. Then f sub Fe minus f sub Pt equals zero. All superstructure reflections vanish. The only surviving peaks have F proportional to f sub Fe plus f sub Pt equals two f. Those surviving peaks satisfy: h plus k even AND h plus k plus l even, which means l must also be even. The conditions h plus k even and l even together mean h, k, l are all even or all odd — which is exactly the selection rule for face-centered cubic.

[pause]

[PROFESSOR_T]: So when f sub A equals f sub B, the L1 sub zero ordered alloy produces exactly the same diffraction pattern as a disordered FCC alloy. The ordering becomes invisible to X-rays. This is the fundamental limitation of conventional XRD for detecting order in alloys where the two species have similar atomic numbers. To overcome this, you would need anomalous scattering — tuning the X-ray energy near an absorption edge of one species to artificially enhance the contrast between f sub A and f sub B.

[pause]

### Physical Significance

[PROFESSOR_T]: Why does anyone care about FePt ordering? Because the L1 sub zero ordered phase of FePt has enormous magnetocrystalline anisotropy — about 7 times 10 to the power of 6 joules per cubic meter. That is one of the highest values of any known material. This extreme anisotropy means each grain can store a magnetic bit in a thermally stable state at grain sizes down to about 3 nanometers. That is the key to next-generation hard disk drives using heat-assisted magnetic recording, or HAMR technology. The XRD superstructure reflections are how you confirm that your thin film deposition process has actually produced the desired L1 sub zero ordering rather than a disordered FCC film with poor magnetic properties.

[pause]

---

## PART 4 — POLYMER-NANOPARTICLE SUPERLATTICE

[PROFESSOR_T]: Our third system comes from Homework Six Question Three. Polymer spheres with a diameter of 0.707 nanometers self-assemble into an FCC arrangement. Then nanoparticles with a diameter of 0.5 nanometers are placed in interstitial sites. Let us work through the geometry.

[pause]

[PROFESSOR_T]: First: the FCC lattice parameter. In an FCC arrangement of identical spheres, the spheres touch along the face diagonal. The face diagonal has length a times the square root of two, and it spans four sphere radii — two full sphere diameters along that diagonal? No. It spans exactly four radii. So a times the square root of two equals four R. Therefore a equals four R divided by the square root of two, which equals two R times the square root of two. Equivalently, a equals the diameter times the square root of two. The diameter is 0.707 nanometers, so a equals 0.707 times 1.414 equals 1.000 nanometers. Clean, elegant number.

[pause]

[PROFESSOR_T]: Now, the sphere radius R equals 0.707 divided by 2 equals 0.354 nanometers.

[pause]

[PROFESSOR_T]: The nanoparticle has a radius of 0.25 nanometers. Can it fit in a tetrahedral interstitial site? The tetrahedral hole in FCC has a radius ratio of r sub tet over R sub sphere equals 0.225. So the maximum nanoparticle radius for a tetrahedral site is 0.225 times 0.354 equals 0.0796 nanometers. Our nanoparticle radius is 0.25 nanometers. That is more than three times too large. It absolutely does not fit in a tetrahedral site without distortion.

[pause]

[PROFESSOR_T]: What about the octahedral interstitial site? The octahedral hole radius ratio is r sub oct over R sub sphere equals 0.414. Maximum radius: 0.414 times 0.354 equals 0.147 nanometers. Our nanoparticle at 0.25 nanometers is still almost twice too large. It does not fit in the octahedral site either — at least not without expanding the lattice.

[pause]

[PROFESSOR_T]: So inserting these nanoparticles will force the polymer sphere lattice to expand. The new lattice parameter will be determined by the geometry of hard-sphere contact between the polymer sphere and the nanoparticle along the relevant direction.

[pause]

[PROFESSOR_T]: Now, the problem states one nanoparticle per polymer molecule — one per formula unit. In the FCC structure, there is one octahedral site per atom (at positions like one-half, zero, zero and equivalents). If we place one nanoparticle per polymer sphere in the octahedral sites, we get an arrangement where large spheres sit at FCC positions and small spheres sit at positions like one-half, zero, zero — shifted by half a lattice parameter along each axis edge. This is the rocksalt structure — the same arrangement as NaCl. Large spheres at the Na positions, nanoparticles at the Cl positions, or vice versa.

[pause]

[PROFESSOR_T]: The resulting superlattice has the NaCl structure type with two species. Its diffraction pattern follows the rocksalt structure factor, which means all-odd and all-even h k l reflections are present, but with different intensities depending on whether f sub polymer plus f sub nano or f sub polymer minus f sub nano dominates — exactly analogous to the NaCl versus KCl discussion from Episode Four.

[pause]

---

## PART 5 — EXAM CORNER

[PROFESSOR_T]: Time for the Exam Corner. We are going to walk through every part of Homework Seven Question Two and Question Three, plus the key FePt study problem. Some of this we have already covered in the main lecture, so I will reference those results and fill in any gaps.

[pause]

### HW7 Q2: BaTiO3

[PROFESSOR_T]: Question Two Part A: derive the structure factor for cubic BaTiO3 and determine if there are systematic absences. We did this in Part One. The answer is: F sub hkl equals f sub Ba plus f sub Ti times e to the i pi times the quantity h plus k plus l, plus f sub O times the bracket e to the i pi times h plus k, plus e to the i pi times h plus l, plus e to the i pi times k plus l, end bracket. There are no systematic absences because the lattice is primitive cubic and no combination of h k l makes F identically zero for all possible values of f sub Ba, f sub Ti, and f sub O. The motif causes intensity variation but not complete extinction.

[pause]

[PROFESSOR_T]: For the tetragonal phase: the structure factor expression is the same because the atom positions in fractional coordinates are the same. The tetragonal distortion changes the d-spacings and therefore the 2 theta positions, but the conditions for F equaling zero do not change. No new systematic absences appear.

[pause]

[PROFESSOR_T]: Question Two Part B: first two Bragg peaks for tetragonal BaTiO3. Covered in Part Two. First peak: (001) at 2 theta equals 22.0 degrees. Second peak: (100) at 2 theta equals 22.3 degrees. Separated by 0.3 degrees. These were a single peak in the cubic phase.

[pause]

[PROFESSOR_T]: Question Two Part C: relative intensity ratio. Covered in Part Two. I sub 001 over I sub 100 equals approximately 0.51. The structure factor magnitudes are equal. The ratio is controlled by the multiplicity difference: p sub 001 equals 2 versus p sub 100 equals 4, with a small LP correction.

[pause]

[PROFESSOR_T]: Question Two Part D: lattice constant from ionic radii. Covered in Part One. a equals the square root of two times the quantity R sub Ba plus R sub O equals the square root of two times 0.276 nanometers equals 0.390 nanometers or 3.90 Angstroms. Experimental value is 4.00 Angstroms. Discrepancy of about 2.5 percent, attributable to the idealized hard-sphere close-packing assumption and the tolerance factor not being exactly one.

[pause]

### HW7 Q3: FePt L1_0

[PROFESSOR_T]: Question Three Part A: structure factor for FePt. Covered in Part Three. F sub hkl equals f sub Fe times the quantity one plus e to the i pi times h plus k, end quantity, plus f sub Pt times the quantity e to the i pi times k plus l plus e to the i pi times h plus l, end quantity. Fundamental reflections occur when h plus k is even and h plus k plus l is even, giving F equals 2 f sub Fe plus 2 f sub Pt. Superstructure reflections occur when h plus k is even and h plus k plus l is odd, giving F equals 2 f sub Fe minus 2 f sub Pt.

[pause]

[PROFESSOR_T]: Question Three Part B: extinction conditions. Reflections are absent when h plus k is odd. In that case, the iron piece equals zero and the platinum piece also equals zero, making F equal to zero regardless of the scattering factor values. These are true systematic absences — they hold for any atom types.

[pause]

[PROFESSOR_T]: Question Three Part C: what happens when f sub A equals f sub B. Covered at the end of Part Three. All superstructure reflections vanish because they are proportional to f sub A minus f sub B. The surviving peaks match the FCC selection rule: h, k, l all even or all odd. The ordered L1 sub zero structure becomes indistinguishable from a disordered FCC solid solution by conventional XRD.

[pause]

### Study Problem iv: FePt Analysis

[PROFESSOR_T]: The study problem asks you to identify which reflections are superstructure peaks and which are fundamental. Here is the classification. Fundamental peaks: those with h plus k even and h plus k plus l even. Examples: (111), (200), (220), (311), (222). Their intensity goes as the quantity f sub Fe plus f sub Pt squared. Superstructure peaks: those with h plus k even and h plus k plus l odd. Examples: (001), (110), (201), (112). Their intensity goes as the quantity f sub Fe minus f sub Pt squared. Absent: all reflections with h plus k odd. Examples: (100), (010), (011), (210).

[pause]

[PROFESSOR_T]: The superstructure peaks are always weaker than the fundamentals because f sub Fe minus f sub Pt is smaller than f sub Fe plus f sub Pt for any positive scattering factors. The ratio of superstructure to fundamental intensity scales as the quantity f sub Fe minus f sub Pt over f sub Fe plus f sub Pt, all squared. For iron with Z equals 26 and platinum with Z equals 78 at forward scattering, that ratio is approximately 26 minus 78 over 26 plus 78, squared, which is minus 52 over 104 squared, which is 0.25. So the superstructure peaks have about 25 percent of the fundamental intensity. Clearly detectable.

[pause]

---

## WRAP-UP

[PROFESSOR_T]: Let me summarize what you need to take away from today.

[pause]

[PROFESSOR_T]: One. Multi-species crystal structures require you to write the full structure factor with different scattering factors for each atom type. You cannot factor out a single f.

[pause]

[PROFESSOR_T]: Two. Primitive cubic lattices have no systematic absences, but the motif controls intensity variation. In BaTiO3, every h k l reflection exists but with widely varying intensity.

[pause]

[PROFESSOR_T]: Three. Tetragonal distortion splits cubic peaks. Use the tetragonal d-spacing formula — one over d squared equals h squared plus k squared over a squared, plus l squared over c squared — to find the new peak positions.

[pause]

[PROFESSOR_T]: Four. Ordered alloys produce superstructure reflections proportional to f sub A minus f sub B. These vanish when f sub A equals f sub B, making the ordered structure look like a disordered FCC. Superstructure reflections are the direct experimental signature of chemical ordering.

[pause]

[PROFESSOR_T]: Five. Interstitial site analysis uses radius ratios: 0.225 for tetrahedral, 0.414 for octahedral. If the inserted particle is too large, the lattice must expand. One particle per formula unit in octahedral sites gives the rocksalt structure.

[pause]

[PROFESSOR_T]: For the exam: be ready to write structure factors for crystals with multiple atom types, evaluate them term by term for specific h k l, identify which reflections are strong, which are weak, and which are absent. The BaTiO3 and FePt problems are representative of what you will see.

[pause]

[PROFESSOR_T]: This has been Episode Seven of X-Ray Diffraction Unlocked. Next time, in Episode Eight, we bring everything together in a full exam review — every key equation, every calculation template, every common trap. That one you do not want to miss.

[pause]

[PROFESSOR_T]: Until then — good luck, study hard, and remember: the structure factor tells you everything.

[pause]
