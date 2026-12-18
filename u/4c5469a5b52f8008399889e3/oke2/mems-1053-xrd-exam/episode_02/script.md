# Episode 2 — Bragg's Law and the Reciprocal Lattice

## COLD OPEN

[PROFESSOR_T]: You point an X-ray beam at a copper sample. The detector sweeps through angles and picks up four sharp peaks. Four numbers on a screen. And from those four numbers alone, you can determine the crystal structure, measure the lattice parameter to four decimal places, and identify the material with certainty. That is the power of Bragg's Law.
[pause]
[PROFESSOR_T]: Welcome back to X-Ray Diffraction Unlocked. I am Professor T, and this is Episode 2 — Bragg's Law and the Reciprocal Lattice.
[pause]
[PROFESSOR_T]: Last episode, we covered how X-rays are generated — the tube, characteristic radiation, copper K-alpha at 1.5406 angstroms. Today, we answer the next question: what happens when those X-rays hit a crystal? How do we go from a beam of photons to a diffraction pattern? And how does that pattern encode the atomic structure of the material?
[pause]
[PROFESSOR_T]: This episode covers Bragg's Law derivation, d-spacing calculations for cubic crystals, the reciprocal lattice concept, and the Ewald sphere construction. We will work through HW5 questions 2 and 3 in full, plus the study problems. Let us get into it.
[pause]

## LEARNING OBJECTIVES

[PROFESSOR_T]: By the end of this episode, you will be able to do four things.
[pause]
[PROFESSOR_T]: First, state Bragg's Law and define every variable with units.
[PROFESSOR_T]: Second, calculate d-spacings for cubic crystals and combine that with Bragg's Law to predict peak positions.
[PROFESSOR_T]: Third, explain what the reciprocal lattice is and how it connects real-space planes to diffraction conditions.
[PROFESSOR_T]: Fourth, use the Ewald sphere to determine which planes are diffracting at any given moment.
[pause]
[PROFESSOR_T]: These are the foundations for everything that follows in this course. Every intensity calculation, every pattern indexing problem, every phase identification — it all starts here.
[pause]

## PART A — BRAGG'S LAW DERIVATION

[PROFESSOR_T]: Let us derive Bragg's Law from first principles. This is a geometric argument, and it is beautifully simple.
[pause]
[PROFESSOR_T]: Picture a crystal. You have layers of atoms arranged in parallel planes. These are the crystallographic planes we label with Miller indices — (hkl). The perpendicular distance between adjacent planes is d, the interplanar spacing.
[pause]
[PROFESSOR_T]: Now send in an X-ray beam. It hits the crystal at an angle theta, measured between the incoming beam and the plane surface. Not the normal to the surface — the surface itself. This is the Bragg angle.
[pause]
[PROFESSOR_T]: Some X-ray photons scatter off the first plane. Some penetrate deeper and scatter off the second plane. For the scattered waves to add up constructively — to produce a diffraction peak — the waves from the two planes must be perfectly in phase. That means their path difference must be an integer number of wavelengths.
[pause]
[PROFESSOR_T]: Let us calculate that path difference. Draw two parallel rays hitting two adjacent planes. The ray that goes to the second plane travels an extra distance. Using basic trigonometry, the extra path going down to the second plane is d times sine theta. And the extra path coming back up is also d times sine theta. Total extra path: 2d sine theta.
[pause]
[PROFESSOR_T]: For constructive interference, this path difference must equal a whole number of wavelengths. That gives us Bragg's Law.
[pause]
[PROFESSOR_T]: Here is the equation.
[pause]
[PROFESSOR_T]: 2 times d... times sine theta... equals n times lambda.
[pause]
[PROFESSOR_T]: Let me break that down.
[pause]
[PROFESSOR_T]: d is the interplanar spacing — the perpendicular distance between adjacent (hkl) planes, measured in angstroms or nanometers.
[PROFESSOR_T]: theta is the Bragg angle — the angle between the incident X-ray beam and the diffracting plane surface, measured in degrees.
[PROFESSOR_T]: n is the order of diffraction — a positive integer. In nearly all practical XRD work, we set n equal to 1. Higher orders are absorbed into the Miller indices themselves — the second-order reflection from (100) planes is the same as the first-order reflection from (200) planes.
[PROFESSOR_T]: lambda is the X-ray wavelength, measured in the same length units as d. For copper K-alpha, lambda equals 1.5406 angstroms, or equivalently 0.15406 nanometers.
[pause]
[PROFESSOR_T]: Now here is a critical practical point that trips up students on every exam. The diffractometer does not measure theta. It measures 2-theta — twice the Bragg angle. This is the angle between the incident beam direction and the diffracted beam direction. When you read a peak position from an XRD trace, you are reading 2-theta. You must divide by 2 before plugging into Bragg's Law.
[pause]
[PROFESSOR_T]: I will say that again because it is worth burning into memory. The diffractometer reads 2-theta. Bragg's Law uses theta. Divide by 2 first. Always.
[pause]
[PROFESSOR_T]: There is one more important constraint hidden in Bragg's Law. Sine of theta can never exceed 1. That means 2d sine theta can never exceed 2d. So for diffraction to occur with a given wavelength lambda, you need d to be at least lambda divided by 2.
[pause]
[PROFESSOR_T]: Here is the equation.
[pause]
[PROFESSOR_T]: d... is greater than or equal to... lambda divided by 2.
[pause]
[PROFESSOR_T]: Let me break that down.
[pause]
[PROFESSOR_T]: This is the minimum detectable spacing constraint. If the planes are spaced closer together than half the X-ray wavelength, no Bragg angle exists that satisfies the equation. Those planes are invisible to your diffractometer. For copper K-alpha at 1.5406 angstroms, the minimum detectable d-spacing is about 0.77 angstroms. That is small enough to see most crystal planes in metals and ceramics, which is one reason copper radiation is so widely used.
[pause]

## PART B — D-SPACING FOR CUBIC CRYSTALS

[PROFESSOR_T]: Bragg's Law connects d-spacing to diffraction angle. But what determines d-spacing in the first place? The crystal structure. Specifically, the lattice parameter and the Miller indices of the plane.
[pause]
[PROFESSOR_T]: For cubic crystals — and this course focuses heavily on cubic systems — the relationship is elegant and simple.
[pause]
[PROFESSOR_T]: Here is the equation.
[pause]
[PROFESSOR_T]: d... sub h-k-l... equals a... divided by... the square root of... h squared plus k squared plus l squared.
[pause]
[PROFESSOR_T]: Let me break that down.
[pause]
[PROFESSOR_T]: d sub h-k-l is the interplanar spacing for the (hkl) family of planes, in angstroms or nanometers.
[PROFESSOR_T]: a is the cubic lattice parameter — the edge length of the unit cell, in the same units as d.
[PROFESSOR_T]: h, k, and l are the Miller indices of the plane. They are integers.
[pause]
[PROFESSOR_T]: The quantity h squared plus k squared plus l squared comes up so often that we give it a shorthand: capital N. So d equals a divided by the square root of N.
[pause]
[PROFESSOR_T]: Let me give you some N values. For the (100) planes, N equals 1. For (110), N equals 2. For (111), N equals 3. For (200), N equals 4. For (210), N equals 5. For (211), N equals 6. Now here is something important: N equals 7 is impossible. There is no combination of integers h, k, l that gives h squared plus k squared plus l squared equals 7. So if you ever calculate an N value of 7 in an indexing problem, you have made an error. The sequence continues at 8, which is (220), then 9 for (300) or (221), then 10, 11, 12, and so on.
[pause]
[PROFESSOR_T]: Now let us combine the d-spacing formula with Bragg's Law. If we substitute d equals a over root N into 2d sine theta equals lambda, setting n equal to 1, we get a combined equation that directly predicts peak positions from lattice parameter and Miller indices.
[pause]
[PROFESSOR_T]: Here is the equation.
[pause]
[PROFESSOR_T]: sine theta... equals lambda... times the square root of... h squared plus k squared plus l squared... divided by... 2 times a.
[pause]
[PROFESSOR_T]: Let me break that down.
[pause]
[PROFESSOR_T]: This equation tells you exactly where each (hkl) peak will appear in a diffraction pattern. Given the wavelength lambda and the lattice parameter a, you can predict the Bragg angle for every allowed reflection. Or, running it in reverse, given measured peak positions you can determine a.
[pause]
[PROFESSOR_T]: Let me work a quick example. Copper is face-centered cubic with a lattice parameter of 3.6149 angstroms. What is the d-spacing for the (111) planes?
[pause]
[PROFESSOR_T]: d sub 1-1-1 equals 3.6149 divided by the square root of 1 squared plus 1 squared plus 1 squared. That is 3.6149 divided by the square root of 3, which is 3.6149 divided by 1.7321, which equals 2.087 angstroms.
[pause]
[PROFESSOR_T]: And at what 2-theta angle would this peak appear using copper K-alpha radiation? Sine theta equals 1.5406 divided by 2 times 2.087. That is 1.5406 divided by 4.174, which equals 0.3691. Theta equals the inverse sine of 0.3691, which is 21.65 degrees. So 2-theta equals 43.30 degrees. If you look up the copper XRD pattern, the (111) peak sits right at 43.3 degrees 2-theta. The math works.
[pause]

## PART C — THE RECIPROCAL LATTICE

[PROFESSOR_T]: Now we enter more abstract territory. The reciprocal lattice is one of those concepts that seems unnecessarily mathematical the first time you encounter it, but once it clicks, it transforms how you think about diffraction.
[pause]
[PROFESSOR_T]: Here is the core idea. Every set of crystal planes in real space — every (hkl) family — has a spacing d. In reciprocal space, we represent that family of planes as a single point, located at a distance 1 over d from the origin, in a direction perpendicular to those planes.
[pause]
[PROFESSOR_T]: Think of it as a mapping. Real space has planes. Reciprocal space has points. Closely spaced planes in real space map to points far from the origin in reciprocal space. Widely spaced planes map to points close to the origin.
[pause]
[PROFESSOR_T]: Why do we do this? Because diffraction conditions become geometric in reciprocal space. Instead of solving equations, you can just look at a picture and see which planes are diffracting.
[pause]
[PROFESSOR_T]: The reciprocal lattice has its own set of basis vectors. We call them a-star, b-star, and c-star. They are defined by a set of orthogonality conditions: a dot a-star equals 1, a dot b-star equals 0, b dot a-star equals 0, and so on. Each real-space basis vector is perpendicular to two of the reciprocal basis vectors, and has a specific dot product with the third.
[pause]
[PROFESSOR_T]: For cubic crystals, things simplify enormously. Since a, b, and c are all equal to a and mutually perpendicular, the reciprocal lattice vectors are simply a-star equals 1 over a, b-star equals 1 over a, c-star equals 1 over a. The reciprocal lattice of a cubic crystal with parameter a is itself a cubic lattice with parameter 1 over a.
[pause]
[PROFESSOR_T]: Here is the equation.
[pause]
[PROFESSOR_T]: a-star... equals 1... divided by a.
[pause]
[PROFESSOR_T]: Let me break that down.
[pause]
[PROFESSOR_T]: a-star is the magnitude of the reciprocal lattice vector along the a-axis direction, in units of inverse length — typically inverse angstroms or inverse nanometers.
[PROFESSOR_T]: a is the real-space lattice parameter, in angstroms or nanometers.
[pause]
[PROFESSOR_T]: For copper with a equals 3.6149 angstroms, the reciprocal lattice parameter a-star equals 1 divided by 3.6149, which is 0.2766 inverse angstroms. Every reciprocal lattice point is located at position h times a-star, k times b-star, l times c-star — and its distance from the origin is exactly the square root of h squared plus k squared plus l squared, times a-star, which equals 1 over d sub h-k-l. The reciprocal lattice encodes all the information about d-spacings in a single geometric framework.
[pause]

## PART D — THE EWALD SPHERE

[PROFESSOR_T]: Now for the construction that brings it all together: the Ewald sphere. This is how you visualize which planes satisfy Bragg's condition for a given experimental setup.
[pause]
[PROFESSOR_T]: Here is how you construct it. Draw the incident X-ray beam as a vector with magnitude 1 over lambda, pointing in the beam direction. The tip of this vector sits at the origin of reciprocal space. Now draw a sphere centered at the tail of the vector — this sphere has radius 1 over lambda.
[pause]
[PROFESSOR_T]: The Ewald sphere passes through the origin of the reciprocal lattice by construction. Any other reciprocal lattice point that happens to sit exactly on the surface of this sphere satisfies Bragg's condition. The diffracted beam direction points from the center of the sphere to that reciprocal lattice point.
[pause]
[PROFESSOR_T]: Let me make this concrete. For copper K-alpha with lambda equals 1.5406 angstroms, the Ewald sphere has a radius of 1 divided by 1.5406, which is 0.649 inverse angstroms. The reciprocal lattice of copper has a spacing of 0.277 inverse angstroms. So the sphere is roughly two and a half times larger than the reciprocal lattice spacing. That means only a few reciprocal lattice points sit on or near the sphere at any given crystal orientation. This is why single-crystal diffraction patterns show only a few spots at a time.
[pause]
[PROFESSOR_T]: Now here is the key insight: when you rotate the crystal, you rotate the reciprocal lattice. Different reciprocal lattice points sweep through the Ewald sphere surface, and different planes come into diffraction condition. In a powder sample, you have crystallites at all possible orientations simultaneously, which is equivalent to rotating the reciprocal lattice through all angles. Every plane that can satisfy Bragg's condition will produce a peak.
[pause]
[PROFESSOR_T]: One more comparison that shows up on exams. In electron diffraction, the wavelength is much shorter — around 0.004 nanometers for 100 kV electrons, compared to 0.154 nanometers for copper K-alpha X-rays. That makes the Ewald sphere radius about 40 times larger. A much larger sphere is much flatter relative to the reciprocal lattice spacing. So in electron diffraction, the sphere intersects many reciprocal lattice points simultaneously, and you see many diffraction spots in a single pattern. This is why electron diffraction patterns show a regular grid of spots while X-ray diffraction typically shows only a few spots from a single crystal.
[pause]

## FOUR REAL-WORLD EXAMPLES

[PROFESSOR_T]: Let us ground all of this with four real-world examples spanning different materials classes.
[pause]

### Example 1 — Copper Powder XRD

[PROFESSOR_T]: Example one: copper powder XRD, the textbook standard. You run a powder diffraction scan on a copper sample with Cu K-alpha radiation and observe peaks at 2-theta values of approximately 43.3, 50.4, 74.1, and 89.9 degrees. Using Bragg's Law, you convert each 2-theta to d: 2.088, 1.808, 1.278, and 1.090 angstroms. Forming the ratio of d-squared values, you find they correspond to N values of 3, 4, 8, and 11 — which is exactly the sequence for FCC. The (hkl) assignments are (111), (200), (220), and (311). From each peak, you compute a, and all four values cluster around 3.615 angstroms. Textbook copper. This is HW5 Q3, and we will work through every step in the Exam Corner.
[pause]

### Example 2 — Phase Identification by Peak Position

[PROFESSOR_T]: Example two: phase identification using peak positions. Suppose you have two cubic materials — aluminum with a equals 4.050 angstroms and nickel with a equals 3.524 angstroms. Both are FCC. Both show the same sequence of allowed N values: 3, 4, 8, 11, 12. But because their lattice parameters differ, their peaks appear at different 2-theta positions. Aluminum's (111) peak appears at 38.5 degrees 2-theta; nickel's (111) appears at 44.5 degrees. Same crystal structure, different lattice parameter, different peak positions. This is how powder XRD identifies phases — not just the pattern of peaks, but their precise positions. In a mixed sample, you would see both sets of peaks superimposed.
[pause]

### Example 3 — Single-Crystal Electron Diffraction and the Ewald Sphere

[PROFESSOR_T]: Example three: electron diffraction and the Ewald sphere geometry. When a transmission electron microscope sends a 200 kV electron beam through a thin crystalline sample, the electron wavelength is about 0.0025 nanometers. The Ewald sphere radius is 1 over 0.0025, which is 400 inverse nanometers. For a typical metal with lattice parameter 0.3 nanometers, the reciprocal lattice spacing is about 3.3 inverse nanometers. The Ewald sphere radius is over 100 times the reciprocal lattice spacing. At that ratio, the sphere surface is essentially flat over many reciprocal lattice points. So you see an entire plane of spots simultaneously — a beautiful regular grid that directly shows you the reciprocal lattice of the zone axis you are looking down. This is why electron diffraction is so powerful for crystallographic orientation mapping.
[pause]

### Example 4 — Neutron Diffraction and Bragg's Law Universality

[PROFESSOR_T]: Example four: neutron diffraction. Bragg's Law is not specific to X-rays. It applies to any wave scattered by a periodic structure. Thermal neutrons from a reactor have wavelengths in the range of 0.1 to 0.3 nanometers — the same range as X-rays. So neutron diffraction follows the exact same Bragg's Law with the same d-spacings and the same geometry. The difference is in what scatters the neutrons: the nucleus rather than the electron cloud. This means neutron diffraction can distinguish between elements that look identical to X-rays — like iron and cobalt, which have nearly equal electron counts — and it can locate light atoms like hydrogen that are invisible to X-rays. Same Bragg's Law, different scattering physics, complementary information.
[pause]

## EXAM CORNER

[PROFESSOR_T]: Time for the Exam Corner. This is where we work through actual homework problems step by step, exactly as you would on the exam.
[pause]

### HW5 Q2 — State Bragg's Law and Define Variables

[PROFESSOR_T]: HW5, question 2 asks you to state Bragg's Law and define all variables with their units. This is a definition question — it tests LO-1. Here is how to write a complete answer.
[pause]
[PROFESSOR_T]: Bragg's Law states that constructive interference of X-rays diffracted from parallel crystallographic planes occurs when the path difference equals an integer number of wavelengths.
[pause]
[PROFESSOR_T]: Here is the equation.
[pause]
[PROFESSOR_T]: 2 times d... times sine theta... equals n times lambda.
[pause]
[PROFESSOR_T]: Let me break that down.
[pause]
[PROFESSOR_T]: d is the interplanar spacing — the perpendicular distance between adjacent parallel (hkl) planes. Units: angstroms or nanometers.
[PROFESSOR_T]: theta is the Bragg angle — the angle between the incident X-ray beam and the surface of the diffracting plane. Units: degrees or radians.
[PROFESSOR_T]: n is the diffraction order — a positive integer, typically set to 1 in practice because higher-order reflections are equivalent to first-order reflections from higher-index planes.
[PROFESSOR_T]: lambda is the wavelength of the incident X-ray beam. Units: angstroms or nanometers, matching d.
[pause]
[PROFESSOR_T]: Write all of that on the exam and you have full marks. Do not forget units. Do not forget to specify that theta is measured from the plane surface, not the normal.
[pause]

### HW5 Q3 — Indexing a Cu XRD Trace

[PROFESSOR_T]: HW5, question 3 is the big one. You are given a Cu K-alpha XRD trace of copper showing four peaks. You need to find d-spacings, assign Miller indices, and calculate the lattice parameter. Let us work through this step by step.
[pause]
[PROFESSOR_T]: The problem states: copper K-alpha radiation, lambda equals 1.5406 angstroms. The literature lattice parameter for copper is a equals 3.6149 angstroms. You observe four peaks in the diffraction trace.
[pause]

#### Step 1 — Read 2-Theta and Convert to Theta

[PROFESSOR_T]: Step 1: read the 2-theta values from the trace and divide by 2 to get theta. The four peaks are at approximately 2-theta equals 43.30, 50.45, 74.13, and 89.93 degrees. Dividing each by 2 gives theta values of 21.65, 25.22, 37.07, and 44.97 degrees.
[pause]

#### Step 2 — Calculate d-Spacings

[PROFESSOR_T]: Step 2: apply Bragg's Law to find d for each peak. Rearranging: d equals lambda divided by 2 sine theta.
[pause]
[PROFESSOR_T]: For peak 1: d equals 1.5406 divided by 2 times sine 21.65 degrees. Sine of 21.65 degrees is 0.3689. So d equals 1.5406 divided by 0.7378, which equals 2.088 angstroms.
[pause]
[PROFESSOR_T]: For peak 2: sine of 25.22 degrees is 0.4264. d equals 1.5406 divided by 0.8528, which equals 1.807 angstroms.
[pause]
[PROFESSOR_T]: For peak 3: sine of 37.07 degrees is 0.6027. d equals 1.5406 divided by 1.2054, which equals 1.278 angstroms.
[pause]
[PROFESSOR_T]: For peak 4: sine of 44.97 degrees is 0.7071. d equals 1.5406 divided by 1.4142, which equals 1.090 angstroms.
[pause]

#### Step 3 — Find N Values and Assign hkl

[PROFESSOR_T]: Step 3: determine the N values. For a cubic crystal, d equals a over root N, so N equals a squared over d squared. But we do not need to know a yet. We can find the ratios. If we compute 1 over d squared for each peak, the ratios of those values should be in the ratio of their N values — integers.
[pause]
[PROFESSOR_T]: 1 over d-squared: peak 1 gives 0.2293. Peak 2 gives 0.3062. Peak 3 gives 0.6126. Peak 4 gives 0.8418.
[pause]
[PROFESSOR_T]: Now divide each by the smallest value, 0.2293. Peak 1: 0.2293 divided by 0.2293 equals 1.00. Peak 2: 0.3062 divided by 0.2293 equals 1.34. Peak 3: 0.6126 divided by 0.2293 equals 2.67. Peak 4: 0.8418 divided by 0.2293 equals 3.67.
[pause]
[PROFESSOR_T]: Those ratios are 1.00, 1.33, 2.67, 3.67. They are not integers. This is the key step where students get stuck. The trick is to recognize that these ratios are in the pattern 3, 4, 8, 11 — not 1, 2, 3, 4. The lowest N value present is 3, not 1. Multiply each ratio by 3: 3.00, 4.00, 8.00, 11.00. Now those are integers: 3, 4, 8, 11.
[pause]
[PROFESSOR_T]: Why does the pattern start at N equals 3? Because copper is FCC — face-centered cubic. The FCC selection rule requires h, k, l to be all odd or all even. The allowed N values are 3, 4, 8, 11, 12, 16, 19, 20, and so on. N equals 1, 2, 5, 6, 7 are forbidden for FCC.
[pause]
[PROFESSOR_T]: Now assign Miller indices. N equals 3 means h squared plus k squared plus l squared equals 3: that is (111). N equals 4 means h squared plus k squared plus l squared equals 4: that is (200). N equals 8: that is (220). N equals 11: that is (311).
[pause]
[PROFESSOR_T]: Summary so far.
[pause]
[PROFESSOR_T]: Peak 1: 2-theta equals 43.30 degrees, d equals 2.088 angstroms, N equals 3, hkl is (111).
[PROFESSOR_T]: Peak 2: 2-theta equals 50.45 degrees, d equals 1.807 angstroms, N equals 4, hkl is (200).
[PROFESSOR_T]: Peak 3: 2-theta equals 74.13 degrees, d equals 1.278 angstroms, N equals 8, hkl is (220).
[PROFESSOR_T]: Peak 4: 2-theta equals 89.93 degrees, d equals 1.090 angstroms, N equals 11, hkl is (311).
[pause]

#### Step 4 — Calculate Lattice Parameter

[PROFESSOR_T]: Step 4: calculate the lattice parameter from each peak. Since d equals a over root N, then a equals d times root N.
[pause]
[PROFESSOR_T]: From peak 1: a equals 2.088 times root 3 equals 2.088 times 1.7321 equals 3.616 angstroms.
[PROFESSOR_T]: From peak 2: a equals 1.807 times root 4 equals 1.807 times 2.0000 equals 3.614 angstroms.
[PROFESSOR_T]: From peak 3: a equals 1.278 times root 8 equals 1.278 times 2.8284 equals 3.615 angstroms.
[PROFESSOR_T]: From peak 4: a equals 1.090 times root 11 equals 1.090 times 3.3166 equals 3.615 angstroms.
[pause]
[PROFESSOR_T]: All four values cluster tightly around 3.615 angstroms, which matches the literature value of 3.6149 angstroms. The small variations come from reading peak positions off the trace — higher-angle peaks generally give more precise lattice parameters, as we will discuss in a later episode.
[pause]
[PROFESSOR_T]: That is the complete HW5 Q3 solution. Read 2-theta, convert to theta, compute d from Bragg's Law, find N ratios, recognize FCC pattern, assign hkl, compute a. Practice this procedure until it is automatic.
[pause]

### Study Problem iv — Reciprocal Lattice for [001] Zone

[PROFESSOR_T]: Study problem iv asks you to draw the reciprocal lattice points for the [001] zone of a cubic crystal with a equals 0.5 nanometers, using iron K-alpha radiation.
[pause]
[PROFESSOR_T]: The [001] zone means we are looking down the c-axis. The reciprocal lattice points visible in this zone have l equals 0 — they are (hk0) points. The reciprocal lattice parameter is a-star equals 1 over a equals 1 over 0.5, which is 2.0 inverse nanometers.
[pause]
[PROFESSOR_T]: The reciprocal lattice points form a square grid with spacing 2.0 inverse nanometers. For the Ewald sphere, we need the radius: iron K-alpha has lambda equals 0.1937 nanometers, so the sphere radius is 1 over 0.1937, which equals 5.16 inverse nanometers.
[pause]
[PROFESSOR_T]: Draw a circle of radius 5.16 inverse nanometers passing through the origin, with the grid of reciprocal lattice points at 2.0 inverse nanometer intervals. Any grid point that falls on or very close to the circle satisfies Bragg's condition. At this geometry, the (100), (010), (110), (200), (020), and several other low-index points can reach the sphere. The drawing shows you which reflections are accessible — and if a point is off the sphere, rotating the crystal (rotating the grid) can bring it on.
[pause]

## SUMMARY

[PROFESSOR_T]: Let us pull everything together.
[pause]
[PROFESSOR_T]: Bragg's Law — 2d sine theta equals n lambda — is the fundamental equation of X-ray diffraction. It relates the spacing between crystal planes to the angle at which X-rays constructively interfere. Remember: the diffractometer measures 2-theta, not theta. Divide by 2.
[pause]
[PROFESSOR_T]: For cubic crystals, d-spacing is a over root N where N equals h squared plus k squared plus l squared. Combining with Bragg's Law gives sine theta equals lambda root N over 2a. This lets you predict exactly where every peak will appear — or work backward from measured peaks to determine the crystal structure and lattice parameter.
[pause]
[PROFESSOR_T]: The reciprocal lattice maps every family of planes (hkl) to a point in reciprocal space at distance 1 over d from the origin. For cubic crystals, the reciprocal lattice is also cubic with parameter 1 over a.
[pause]
[PROFESSOR_T]: The Ewald sphere, with radius 1 over lambda, provides a geometric test for diffraction. Whenever a reciprocal lattice point touches the sphere, that (hkl) reflection is active. Rotating the crystal rotates the reciprocal lattice through the sphere, bringing different planes into diffraction condition.
[pause]
[PROFESSOR_T]: And the practical bottom line: the indexing procedure. Measure 2-theta, compute d, form ratios, identify N values, assign hkl, compute a. Practice this procedure with HW5 Q3 until you can do it in your sleep. It will appear on the exam.
[pause]

## OUTRO

[PROFESSOR_T]: That wraps Episode 2. Next time, in Episode 3, we go deeper into crystal systems, Miller index notation, and the systematic procedure for indexing powder patterns — including how to tell FCC from BCC from simple cubic just by looking at which peaks are present and which are absent.
[pause]
[PROFESSOR_T]: If anything from today's episode was unclear, go back and re-listen to the Bragg's Law derivation section — once you truly internalize that geometric argument, everything else follows. Work through HW5 Q3 on your own before looking at the solution, then compare your steps to what we did here.
[pause]
[PROFESSOR_T]: This has been Professor T. Keep studying, keep calculating, and I will see you in the next episode.
[pause]
