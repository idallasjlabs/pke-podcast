---
topic: "Crystal Systems, Miller Indices, and Indexing Powder Patterns"
episode: 3
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
feed: mems-1053-xrd-exam
chapter: "3-4, 10"
speakers:
  host: "PROFESSOR_T"
word_count: 5200
estimated_duration_minutes: 48
created: "2026-03-26"
---

# Script: Episode 3 — Crystal Systems, Miller Indices, and Indexing Powder Patterns

---

## COLD OPEN

[PROFESSOR_T]: Welcome back to X-Ray Diffraction Unlocked. I am Professor T, and today we tackle the single most important practical skill in powder X-ray diffraction: indexing a powder pattern. By the end of this episode, you will be able to take a list of measured two-theta values, convert them into Miller indices, identify whether the crystal is simple cubic, body-centered cubic, or face-centered cubic, and calculate the lattice parameter to four significant figures.

[PROFESSOR_T]: But first, a puzzle. Try to find three integers — h, k, and l — such that h squared plus k squared plus l squared equals seven.

[pause]

[PROFESSOR_T]: Take your time. Try zero, one, two, three in any combination. One plus one plus five? Five is not a perfect square root — we need h, k, l to be integers, and we need h squared plus k squared plus l squared to equal seven. Try every combination. You will not find one. It is mathematically impossible. No set of three integers squared can sum to seven. That means N equals seven never appears in a cubic diffraction pattern. If you are indexing a pattern and you assign N equals seven to a peak, you have made an error. Period. That is your first exam trap, and we have not even started yet.

[PROFESSOR_T]: Let us get into it.

[pause]

---

## PART 1: THE SEVEN CRYSTAL SYSTEMS

[PROFESSOR_T]: Every crystalline material belongs to one of exactly seven crystal systems. These seven systems are defined by the symmetry constraints on the unit cell parameters — the three edge lengths a, b, and c, and the three angles alpha, beta, and gamma.

[PROFESSOR_T]: Let me list them from lowest symmetry to highest.

[PROFESSOR_T]: Number one: triclinic. No constraints. a is not equal to b, b is not equal to c, and all three angles alpha, beta, gamma are different and not equal to ninety degrees. Maximum freedom, minimum symmetry. Very few engineering materials crystallize this way.

[PROFESSOR_T]: Number two: monoclinic. Two of the three angles are ninety degrees, but the third — typically beta — is not. a, b, c are all different.

[PROFESSOR_T]: Number three: orthorhombic. All three angles are ninety degrees, but a, b, and c are all different.

[PROFESSOR_T]: Number four: tetragonal. All three angles are ninety degrees, and a equals b, but c is different. Think of it as a stretched or compressed cube.

[PROFESSOR_T]: Number five: trigonal, also called rhombohedral. a equals b equals c, and alpha equals beta equals gamma, but the angles are not ninety degrees. Think of a cube that has been pulled along the body diagonal.

[PROFESSOR_T]: Number six: hexagonal. a equals b, c is different, alpha equals beta equals ninety degrees, gamma equals one hundred twenty degrees.

[PROFESSOR_T]: And number seven: cubic. The most symmetric system. a equals b equals c, alpha equals beta equals gamma equals ninety degrees. One lattice parameter — a — describes the entire unit cell.

[pause]

[PROFESSOR_T]: For this course, we focus almost entirely on the cubic system, because most metals and many ceramics and semiconductors are cubic. But you should know all seven for the exam.

---

## PART 2: THE 14 BRAVAIS LATTICES

[PROFESSOR_T]: Within those seven crystal systems, Auguste Bravais proved in 1848 that there are exactly fourteen unique ways to arrange lattice points in three-dimensional space. These are the fourteen Bravais lattices.

[PROFESSOR_T]: The centering types are: P for primitive — one lattice point per unit cell. I for body-centered — from the German Innenzentriert — one lattice point at each corner plus one in the center of the cell, two points per cell. F for face-centered — one lattice point at each corner plus one in the center of each face, four points per cell. C for base-centered — lattice points at corners plus centers of two opposite faces. And R for rhombohedral.

[PROFESSOR_T]: Not every centering type exists in every crystal system. Nature does not allow redundant combinations. For example, there is no face-centered tetragonal lattice — it reduces to a body-centered tetragonal lattice with a smaller unit cell.

[PROFESSOR_T]: In the cubic system, three Bravais lattices exist.

[PROFESSOR_T]: First: cP, cubic primitive, also called simple cubic. One atom per lattice point at the corners. The only element that crystallizes in cP at standard conditions is polonium. That is it. One element. Polonium.

[pause]

[PROFESSOR_T]: Second: cI, cubic body-centered, or BCC. Lattice points at corners and the body center. Two lattice points per unit cell. Examples: tungsten, molybdenum, chromium, vanadium, niobium, tantalum, and iron at room temperature — alpha iron, ferrite. BCC metals dominate the refractory metals.

[PROFESSOR_T]: Third: cF, cubic face-centered, or FCC. Lattice points at corners and face centers. Four lattice points per unit cell. Examples: copper, aluminum, nickel, gold, silver, platinum, lead, and iron above 912 degrees Celsius — gamma iron, austenite. FCC metals dominate the ductile engineering metals.

[pause]

[PROFESSOR_T]: There is also the diamond cubic structure — silicon, germanium, diamond carbon — which is an FCC Bravais lattice with a two-atom motif. We will discuss the implications of that motif for diffraction in Episode 4 when we cover the structure factor.

---

## PART 3: MILLER INDEX NOTATION

[PROFESSOR_T]: Now we need the language to describe planes and directions in a crystal. That language is Miller indices.

[PROFESSOR_T]: There are four notations you must know.

[PROFESSOR_T]: Notation one: parentheses around h, k, l — written as open parenthesis, h, k, l, close parenthesis. This denotes a specific crystallographic plane. Example: (1, 1, 0) is one specific plane in the crystal.

[PROFESSOR_T]: Notation two: curly braces around h, k, l — written as open brace, h, k, l, close brace. This denotes the family of all equivalent planes related by the crystal symmetry. In a cubic crystal, {1, 1, 0} includes (1, 1, 0), (1, 0, 1), (0, 1, 1), and their negatives — twelve planes total.

[PROFESSOR_T]: Notation three: square brackets around u, v, w — written as open bracket, u, v, w, close bracket. This denotes a specific crystallographic direction. Example: [1, 1, 1] is the body diagonal of a cubic unit cell.

[PROFESSOR_T]: Notation four: angle brackets around u, v, w — written as open angle bracket, u, v, w, close angle bracket. This denotes the family of all equivalent directions. In cubic, <1, 1, 0> includes [1, 1, 0], [1, 0, 1], [0, 1, 1], and their negatives.

[pause]

[PROFESSOR_T]: Now, the procedure to find the Miller indices of a plane. This is a five-step recipe.

[PROFESSOR_T]: Step one: identify where the plane intercepts the three crystallographic axes — the a-axis, the b-axis, and the c-axis. Write these intercepts as fractions of the lattice parameters: a over a, b over b, c over c, which simplifies to pure numbers.

[PROFESSOR_T]: Step two: take the reciprocals of these intercepts.

[PROFESSOR_T]: Step three: clear fractions by multiplying through by the smallest common integer.

[PROFESSOR_T]: Step four: the result is (h, k, l).

[PROFESSOR_T]: Step five: if an intercept is at infinity — meaning the plane is parallel to that axis — the reciprocal of infinity is zero.

[pause]

[PROFESSOR_T]: Let me do a worked example. A plane intercepts the a-axis at a over 2, the b-axis at b, and is parallel to the c-axis — so it never intercepts c.

[PROFESSOR_T]: Intercepts in units of lattice parameters: one half, one, infinity.

[PROFESSOR_T]: Reciprocals: two, one, zero.

[PROFESSOR_T]: No fractions to clear. The Miller indices are (2, 1, 0). We call this the two-one-zero plane.

[PROFESSOR_T]: Negative intercepts produce negative Miller indices. We write a bar over the number. Spoken aloud, we say "bar h" or "h-bar." A plane intercepting the negative a-axis at minus a, the b-axis at b, and parallel to c would be bar-one, one, zero.

[pause]

---

## PART 4: INDEXING CUBIC POWDER PATTERNS — THE 7-STEP PROCEDURE

[PROFESSOR_T]: This is the core skill of this episode. You will use this procedure on HW6 Q1, on Study Problem ii, and almost certainly on the exam. Learn it cold.

[PROFESSOR_T]: The key equation that makes indexing possible comes from combining Bragg's Law with the cubic d-spacing formula. Let me state it.

[PROFESSOR_T]: Here is the equation.

[pause]

[PROFESSOR_T]: sine squared theta equals lambda squared times N, divided by 4 times a squared.

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: Sine squared theta — that is the sine of the Bragg angle theta, squared. Dimensionless.

[PROFESSOR_T]: Lambda — the X-ray wavelength. Units of Angstroms or nanometers.

[PROFESSOR_T]: N — this is h squared plus k squared plus l squared for the reflecting plane. N is always a positive integer. Dimensionless.

[PROFESSOR_T]: a — the cubic lattice parameter. Same length units as lambda.

[PROFESSOR_T]: The key insight: for a cubic crystal, sine squared theta is proportional to N. Every peak in the pattern gives a different N, and the ratio of any two sine-squared-theta values equals the ratio of the corresponding N values. That ratio must be a ratio of integers.

[pause]

[PROFESSOR_T]: Here is the seven-step procedure.

[PROFESSOR_T]: Step 1: Measure the two-theta position of every peak in the pattern. Divide each by two to get theta.

[PROFESSOR_T]: Step 2: Calculate sine squared theta for each peak.

[PROFESSOR_T]: Step 3: Form the ratio of each sine-squared-theta value to the smallest sine-squared-theta value. These ratios should come out close to simple integer ratios.

[PROFESSOR_T]: Step 4: Identify the sequence of N values. This is where you determine the Bravais lattice type. The allowed N sequences are different for cP, cI, and cF. Let me state them.

[pause]

[PROFESSOR_T]: For cP — simple cubic — all positive integers that can be expressed as h squared plus k squared plus l squared are allowed. The sequence is: N equals 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12, 13, 14, 16, and so on. Notice N equals 7 and N equals 15 are missing — those are mathematically impossible.

[PROFESSOR_T]: For cI — BCC — only reflections where h plus k plus l is even are allowed. This gives N equals 2, 4, 6, 8, 10, 12, 14, 16, and so on. All even N values. When you divide by the smallest N, the ratios look like 1, 2, 3, 4, 5, 6, 7, 8.

[PROFESSOR_T]: For cF — FCC — only reflections where h, k, and l are all even or all odd are allowed. This gives N equals 3, 4, 8, 11, 12, 16, 19, 20, and so on. The ratios relative to the first peak look like 3, 4, 8, 11, 12, 16 — which simplifies to 1, 1.33, 2.67, 3.67, 4, 5.33. That uneven pattern is the fingerprint of FCC.

[pause]

[PROFESSOR_T]: Step 5: Assign the hkl indices to each peak based on the N values. N equals 1 is (1, 0, 0). N equals 2 is (1, 1, 0). N equals 3 is (1, 1, 1). N equals 4 is (2, 0, 0). N equals 5 is (2, 1, 0). N equals 6 is (2, 1, 1). N equals 8 is (2, 2, 0). N equals 9 is (3, 0, 0) or (2, 2, 1). N equals 10 is (3, 1, 0). N equals 11 is (3, 1, 1). N equals 12 is (2, 2, 2). N equals 14 is (3, 2, 1).

[PROFESSOR_T]: Step 6: Calculate the lattice parameter from each peak. Here is the equation.

[pause]

[PROFESSOR_T]: a equals lambda times the square root of N, divided by 2 times sine theta.

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: a — the lattice parameter you are solving for. Units of Angstroms or nanometers.

[PROFESSOR_T]: Lambda — X-ray wavelength. For copper K-alpha, lambda equals 1.5406 Angstroms.

[PROFESSOR_T]: Square root of N — the square root of h squared plus k squared plus l squared for that peak. Dimensionless.

[PROFESSOR_T]: Sine theta — the sine of the Bragg angle for that peak. Dimensionless.

[PROFESSOR_T]: You get one value of a from each peak. They should all agree closely — within a few hundredths of an Angstrom.

[PROFESSOR_T]: Step 7: Average all the a values. That is your best estimate of the lattice parameter.

[pause]

---

## PART 5: EXAM CORNER — HW6 Q1

[PROFESSOR_T]: Time for the Exam Corner. We are working through HW6 Question 1 completely. This is the most important indexing problem in the course. Follow every step.

[PROFESSOR_T]: The problem gives us seven diffraction maxima from a powder pattern taken with copper K-alpha radiation. Lambda equals 1.5406 Angstroms. The seven theta values are: 14.89 degrees, 21.31 degrees, 26.43 degrees, 30.93 degrees, 35.08 degrees, 39.01 degrees, and 42.84 degrees.

[PROFESSOR_T]: We need to index the pattern, determine the Bravais lattice, and find the lattice parameter.

[pause]

[PROFESSOR_T]: Step 1: The theta values are already given, so we proceed directly.

[PROFESSOR_T]: Step 2: Calculate sine squared theta for each peak. I will go through all seven.

[PROFESSOR_T]: Peak 1: theta equals 14.89 degrees. Sine of 14.89 degrees equals 0.2570. Sine squared theta equals 0.0660.

[PROFESSOR_T]: Peak 2: theta equals 21.31 degrees. Sine of 21.31 degrees equals 0.3635. Sine squared theta equals 0.1321.

[PROFESSOR_T]: Peak 3: theta equals 26.43 degrees. Sine of 26.43 degrees equals 0.4451. Sine squared theta equals 0.1981.

[PROFESSOR_T]: Peak 4: theta equals 30.93 degrees. Sine of 30.93 degrees equals 0.5140. Sine squared theta equals 0.2642.

[PROFESSOR_T]: Peak 5: theta equals 35.08 degrees. Sine of 35.08 degrees equals 0.5748. Sine squared theta equals 0.3304.

[PROFESSOR_T]: Peak 6: theta equals 39.01 degrees. Sine of 39.01 degrees equals 0.6294. Sine squared theta equals 0.3961.

[PROFESSOR_T]: Peak 7: theta equals 42.84 degrees. Sine of 42.84 degrees equals 0.6796. Sine squared theta equals 0.4619.

[pause]

[PROFESSOR_T]: Step 3: Form ratios to the smallest value. Divide each sine squared theta by 0.0660.

[PROFESSOR_T]: Peak 1: 0.0660 divided by 0.0660 equals 1.00.

[PROFESSOR_T]: Peak 2: 0.1321 divided by 0.0660 equals 2.00.

[PROFESSOR_T]: Peak 3: 0.1981 divided by 0.0660 equals 3.00.

[PROFESSOR_T]: Peak 4: 0.2642 divided by 0.0660 equals 4.00.

[PROFESSOR_T]: Peak 5: 0.3304 divided by 0.0660 equals 5.00.

[PROFESSOR_T]: Peak 6: 0.3961 divided by 0.0660 equals 6.00.

[PROFESSOR_T]: Peak 7: 0.4619 divided by 0.0660 equals 7.00.

[pause]

[PROFESSOR_T]: Look at those ratios. One, two, three, four, five, six, seven. Clean integers. That means the N values are proportional to 1, 2, 3, 4, 5, 6, 7.

[PROFESSOR_T]: Step 4: Now — which Bravais lattice gives the pattern 1, 2, 3, 4, 5, 6, 7?

[PROFESSOR_T]: If this were cP, all N values are allowed, and the sequence would be N equals 1, 2, 3, 4, 5, 6, 8. But wait — the ratio 7 appears here, and N equals 7 is impossible. So these cannot be the actual N values if we assume the first ratio corresponds to N equals 1.

[PROFESSOR_T]: Here is the key insight. What if the first peak does not correspond to N equals 1? What if the first allowed reflection has a higher N value? For cI — BCC — the allowed N values are 2, 4, 6, 8, 10, 12, 14. When we divide by the smallest, we get 1, 2, 3, 4, 5, 6, 7. That matches our ratios exactly.

[pause]

[PROFESSOR_T]: So the actual N values are: 2, 4, 6, 8, 10, 12, 14. The Bravais lattice is cI — body-centered cubic — BCC.

[PROFESSOR_T]: Step 5: Assign hkl indices. N equals 2 is (1, 1, 0). N equals 4 is (2, 0, 0). N equals 6 is (2, 1, 1). N equals 8 is (2, 2, 0). N equals 10 is (3, 1, 0). N equals 12 is (2, 2, 2). N equals 14 is (3, 2, 1).

[PROFESSOR_T]: Confirm: for every assigned hkl, h plus k plus l is even. (1, 1, 0): sum is 2, even. Check. (2, 0, 0): sum is 2, even. Check. (2, 1, 1): sum is 4, even. Check. (2, 2, 0): sum is 4, even. Check. (3, 1, 0): sum is 4, even. Check. (2, 2, 2): sum is 6, even. Check. (3, 2, 1): sum is 6, even. Check. All consistent with BCC selection rules.

[pause]

[PROFESSOR_T]: Step 6: Calculate the lattice parameter from each peak using a equals lambda times the square root of N divided by 2 times sine theta.

[PROFESSOR_T]: Peak 1: a equals 1.5406 times the square root of 2, divided by 2 times 0.2570. a equals 1.5406 times 1.4142, divided by 0.5140. a equals 2.1786 divided by 0.5140. a equals 4.238 Angstroms.

[PROFESSOR_T]: Peak 2: a equals 1.5406 times the square root of 4, divided by 2 times 0.3635. a equals 1.5406 times 2, divided by 0.7270. a equals 3.0812 divided by 0.7270. a equals 4.238 Angstroms.

[PROFESSOR_T]: Peak 3: a equals 1.5406 times the square root of 6, divided by 2 times 0.4451. a equals 1.5406 times 2.4495, divided by 0.8902. a equals 3.7735 divided by 0.8902. a equals 4.238 Angstroms.

[PROFESSOR_T]: Peak 4: a equals 1.5406 times the square root of 8, divided by 2 times 0.5140. a equals 1.5406 times 2.8284, divided by 1.0280. a equals 4.3573 divided by 1.0280. a equals 4.238 Angstroms.

[PROFESSOR_T]: Peak 5: a equals 1.5406 times the square root of 10, divided by 2 times 0.5748. a equals 1.5406 times 3.1623, divided by 1.1496. a equals 4.8717 divided by 1.1496. a equals 4.238 Angstroms.

[PROFESSOR_T]: Peak 6: a equals 1.5406 times the square root of 12, divided by 2 times 0.6294. a equals 1.5406 times 3.4641, divided by 1.2588. a equals 5.3367 divided by 1.2588. a equals 4.239 Angstroms.

[PROFESSOR_T]: Peak 7: a equals 1.5406 times the square root of 14, divided by 2 times 0.6796. a equals 1.5406 times 3.7417, divided by 1.3592. a equals 5.7644 divided by 1.3592. a equals 4.240 Angstroms.

[pause]

[PROFESSOR_T]: Step 7: Average. The seven values of a are 4.238, 4.238, 4.238, 4.238, 4.238, 4.239, and 4.240 Angstroms. The average is 4.238 Angstroms.

[PROFESSOR_T]: The material is body-centered cubic with a lattice parameter of 4.238 Angstroms. For reference, the lattice parameter of BCC chromium is 2.884 Angstroms, tungsten is 3.165 Angstroms, and niobium is 3.301 Angstroms. At 4.238 Angstroms, this is likely barium — BCC barium has a equals 5.02 Angstroms — actually, let me reconsider. A BCC metal with a equals 4.24 Angstroms is not one of the common refractory metals. For the exam, the important thing is that you correctly identified the Bravais lattice and computed a. The material identification is secondary.

[pause]

---

## PART 6: STUDY PROBLEMS

[PROFESSOR_T]: Let us work through the two study problems.

[PROFESSOR_T]: Study Problem ii: You are given three two-theta values for a crystal — two-theta sub 100 equals 29.78 degrees, two-theta sub 220 equals 93.24 degrees, and two-theta sub 310 equals 108.70 degrees. The question asks: is this crystal cubic? And if so, find the lattice parameter a.

[PROFESSOR_T]: Notice something important. The subscripts — 100, 220, 310 — are already given. That is the hkl assignment. So we do not need to index from scratch. We just need to verify consistency.

[PROFESSOR_T]: For the crystal to be cubic, the lattice parameter a calculated from each peak must be the same value. Let me check.

[PROFESSOR_T]: Peak (1, 0, 0): two-theta equals 29.78 degrees, so theta equals 14.89 degrees. N equals 1. Using a equals lambda times the square root of N divided by 2 times sine theta: assuming copper K-alpha, a equals 1.5406 times 1 divided by 2 times 0.2570. a equals 1.5406 divided by 0.5140 equals 2.997 Angstroms.

[PROFESSOR_T]: Peak (2, 2, 0): two-theta equals 93.24 degrees, so theta equals 46.62 degrees. N equals 8. a equals 1.5406 times the square root of 8 divided by 2 times sine of 46.62 degrees. Sine of 46.62 degrees equals 0.7267. a equals 1.5406 times 2.8284 divided by 1.4534. a equals 4.3573 divided by 1.4534 equals 2.997 Angstroms.

[PROFESSOR_T]: Peak (3, 1, 0): two-theta equals 108.70 degrees, so theta equals 54.35 degrees. N equals 10. a equals 1.5406 times the square root of 10 divided by 2 times sine of 54.35 degrees. Sine of 54.35 degrees equals 0.8124. a equals 1.5406 times 3.1623 divided by 1.6248. a equals 4.8717 divided by 1.6248 equals 2.998 Angstroms.

[PROFESSOR_T]: All three values of a agree: 2.997, 2.997, 2.998 Angstroms. The crystal is confirmed cubic with a equals 2.998 Angstroms. That is very close to niobium at 3.301 — actually, it could be iron BCC at 2.866 — the exact identification depends on what precision the problem expects.

[pause]

[PROFESSOR_T]: Study Problem iii: A cubic crystal has a equals 0.408 nanometers. Find the hkl of the reflection with the largest two-theta value using copper K-alpha radiation, then using molybdenum K-alpha radiation.

[PROFESSOR_T]: The largest two-theta corresponds to the largest sine-theta, which approaches 1 as theta approaches 90 degrees. From Bragg's Law, sine theta equals lambda times the square root of N divided by 2a. The maximum N is the largest integer satisfying sine theta less than or equal to 1, so N must satisfy lambda times the square root of N divided by 2a less than or equal to 1. Rearranging: N less than or equal to 4 a squared divided by lambda squared.

[PROFESSOR_T]: For copper K-alpha, lambda equals 0.15406 nanometers. N max equals 4 times 0.408 squared divided by 0.15406 squared. That is 4 times 0.166464 divided by 0.023734. That is 0.665856 divided by 0.023734 equals 28.05. So the largest possible N is 28. Is N equals 28 achievable? h squared plus k squared plus l squared equals 28: that is (4, 2, 2) since 16 plus 4 plus 4 equals 24 — no. Try (5, 1, 1): 25 plus 1 plus 1 equals 27. Try (4, 3, 1): 16 plus 9 plus 1 equals 26. N equals 28 is not possible — cannot form 28 from three squared integers. N equals 27: (5, 1, 1) gives 27? No, 25 plus 1 plus 1 equals 27 — yes! (5, 1, 1). But wait — check if (3, 3, 3) also gives 27: 9 plus 9 plus 9 equals 27, yes. So N equals 27 with hkl equals (5, 1, 1) or (3, 3, 3). The highest N with Cu K-alpha is N equals 27, hkl is (5, 1, 1) or (3, 3, 3).

[PROFESSOR_T]: For molybdenum K-alpha, lambda equals 0.07107 nanometers. N max equals 4 times 0.408 squared divided by 0.07107 squared. That is 0.665856 divided by 0.005051 equals 131.8. N max is 131. We need the largest N less than or equal to 131 that can be expressed as h squared plus k squared plus l squared. That is a much larger number, and many high-index planes are accessible. N equals 131 — check: is 131 expressible? 11 squared plus 3 squared plus 1 squared equals 121 plus 9 plus 1 equals 131. Yes. hkl is (11, 3, 1).

[PROFESSOR_T]: The physical lesson: molybdenum K-alpha has a shorter wavelength, so it can access many more reflections — higher N values, higher two-theta angles — giving more data for lattice parameter determination.

[pause]

---

## PART 7: NELSON-RILEY EXTRAPOLATION

[PROFESSOR_T]: The lattice parameters we calculated from individual peaks in HW6 Q1 were remarkably consistent. But in real experimental data, they will not agree perfectly. Systematic errors — specimen displacement, absorption, divergence — cause small errors in the measured two-theta values. These errors are larger at low angles and smaller at high angles.

[PROFESSOR_T]: Nelson and Riley showed that the error in the calculated lattice parameter is approximately proportional to a specific function of theta. Here is the equation.

[pause]

[PROFESSOR_T]: The Nelson-Riley function equals cosine squared theta divided by sine theta, plus cosine squared theta divided by theta.

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: Cosine squared theta — the cosine of the Bragg angle, squared. Dimensionless.

[PROFESSOR_T]: Sine theta — the sine of the Bragg angle. Dimensionless.

[PROFESSOR_T]: Theta in the second term — the Bragg angle in radians.

[PROFESSOR_T]: The procedure: calculate a from each peak. Plot a on the y-axis against the Nelson-Riley function on the x-axis. Fit a straight line. Extrapolate to where the Nelson-Riley function equals zero — which corresponds to theta equals 90 degrees. The y-intercept of that line is the best estimate of a.

[PROFESSOR_T]: Why does this work? At theta equals 90 degrees, sine theta equals 1 and the systematic errors vanish. By extrapolating to that limit, you eliminate the systematic errors without needing to actually measure a peak at 90 degrees — which is physically impossible.

[PROFESSOR_T]: The practical lesson: always trust your high-angle peaks more than your low-angle peaks. If you only have time to carefully remeasure a few peaks, remeasure the ones at the highest two-theta values.

[pause]

---

## FOUR REAL-WORLD EXAMPLES

[PROFESSOR_T]: Example one: Phase identification of steel. You receive a powder XRD pattern from a steel sample. If you see N values of 2, 4, 6, 8, 10, 12, 14 — that is BCC ferrite, alpha iron, with a around 2.87 Angstroms. If you see N values of 3, 4, 8, 11, 12, 16 — that is FCC austenite, gamma iron, with a around 3.59 Angstroms. If both sets appear, your steel contains both phases — a retained austenite problem. This is the first test in metallurgical failure analysis.

[PROFESSOR_T]: Example two: Quality control of pharmaceutical crystals. A drug company synthesizes a new polymorph of an active pharmaceutical ingredient. The unit cell dimensions from powder XRD confirm the correct crystal form. If the lattice parameter shifts by even 0.01 Angstroms, it is a different polymorph — potentially with different dissolution kinetics and bioavailability.

[PROFESSOR_T]: Example three: High-entropy alloys. A researcher creates an equimolar alloy of five elements — say, Cr, Mn, Fe, Co, Ni. Powder XRD shows a single set of FCC peaks. The presence of only one set of peaks confirms a single-phase solid solution. If additional peaks appear, there is a secondary phase — and the alloy is not a true single-phase high-entropy alloy.

[PROFESSOR_T]: Example four: The study problem we just worked. Verifying that a crystal is cubic from just three peaks. This is a real laboratory skill — you measure a few peaks, check that a is consistent, and confirm the crystal system before committing to a full data collection.

[pause]

---

## SUMMARY AND OUTRO

[PROFESSOR_T]: Let me recap what we covered today.

[PROFESSOR_T]: We walked through the seven crystal systems — triclinic through cubic — and the fourteen Bravais lattices, with focus on cP, cI, and cF in the cubic system.

[PROFESSOR_T]: We learned Miller index notation: parentheses for a specific plane, curly braces for a family of planes, square brackets for a direction, angle brackets for a family of directions. And we practiced the intercept-to-reciprocal procedure for finding hkl.

[PROFESSOR_T]: We mastered the seven-step indexing procedure: measure two-theta, calculate sine squared theta, form ratios, identify the N pattern, assign hkl, calculate a from each peak, and average.

[PROFESSOR_T]: We worked HW6 Q1 completely — seven peaks, identified cI with N values 2, 4, 6, 8, 10, 12, 14, all seven hkl assignments confirmed, lattice parameter a equals 4.238 Angstroms.

[PROFESSOR_T]: We solved Study Problem ii — confirmed cubic by checking that a is consistent across three peaks — and Study Problem iii — found the highest-N reflection accessible with Cu versus Mo radiation.

[PROFESSOR_T]: And we covered Nelson-Riley extrapolation for precision lattice parameter measurement.

[PROFESSOR_T]: Next episode — Episode 4 — we go inside the structure factor. That is where we derive why BCC is missing odd h-plus-k-plus-l reflections and why FCC is missing mixed-index reflections. The selection rules we used today as recipes — in Episode 4, you will understand where they come from.

[PROFESSOR_T]: Until then, practice the indexing procedure until it is automatic. You should be able to do it in your sleep. This is Professor T. Keep diffracting.

[pause]
