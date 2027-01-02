---
topic: "The Structure Factor — What Controls Whether a Peak Exists"
episode: 4
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
feed: mems-1053-xrd-exam
chapter: "4-5"
speakers:
  host: "PROFESSOR_T"
word_count: 5200
estimated_duration_minutes: 40
created: "2026-03-26"
---

# Script: Episode 4 — The Structure Factor — What Controls Whether a Peak Exists

---

## COLD OPEN

[PROFESSOR_T]: Welcome back to X-Ray Diffraction Unlocked. I am Professor T, and today we tackle the single most important concept that separates beginners from experts in powder diffraction.

[PROFESSOR_T]: Here is the puzzle. You run a powder XRD scan on BCC iron. You calculate d-spacings for every possible set of Miller indices. You expect peaks at (100), (110), (111), (200), (210), (211), and so on. But when you look at the actual diffraction pattern, half the peaks are missing. The (100) peak — gone. The (111) peak — gone. The (210) — gone. They simply do not exist. Bragg's Law is satisfied. The d-spacings are real. The crystal planes exist. But the peaks are absent.

[PROFESSOR_T]: Now you do the same experiment on FCC copper. Different set of peaks are missing. The (100) — gone. The (110) — gone. The (210) — gone. But this time the (111) is present and strong.

[PROFESSOR_T]: Why? What is the gatekeeper that decides which peaks live and which peaks die? The answer is the structure factor, and it is what this entire episode is about.

[PROFESSOR_T]: Let us get into it.

[pause]

---

## LEARNING OBJECTIVES

[PROFESSOR_T]: Here is what you will be able to do by the end of this episode. There are seven objectives.

[PROFESSOR_T]: One: define the atomic scattering factor f and explain why it equals the atomic number Z at zero angle and decreases with increasing angle.

[PROFESSOR_T]: Two: derive the structure factor F sub h-k-l from first principles for any unit cell.

[PROFESSOR_T]: Three: calculate the magnitude squared of F and connect it to diffracted intensity.

[PROFESSOR_T]: Four: derive the selection rules for simple cubic, BCC, FCC, and diamond cubic structures directly from the structure factor — not memorize them, derive them.

[PROFESSOR_T]: Five: compute F and F-squared for real crystal structures: aluminum, tantalum, gallium arsenide, and calcium fluoride.

[PROFESSOR_T]: Six: explain the NaCl versus KCl extinction paradox.

[PROFESSOR_T]: And seven: work through all of HW6 Question 2 and Study Problem 5 completely.

[PROFESSOR_T]: Let us start with the atom.

[pause]

---

## PART 1: THE ATOMIC SCATTERING FACTOR

[PROFESSOR_T]: Before we can understand how a unit cell scatters X-rays, we need to understand how a single atom scatters X-rays. That is the atomic scattering factor, denoted lowercase f.

[PROFESSOR_T]: Here is the definition. The atomic scattering factor f is the ratio of the amplitude of X-rays scattered by one atom to the amplitude scattered by a single free electron. It is dimensionless.

[PROFESSOR_T]: Now, an atom is not a point. It is a cloud of Z electrons distributed over a volume roughly one Angstrom in diameter. When X-rays hit this cloud, every electron scatters. At zero scattering angle — meaning the forward direction, where sin theta divided by lambda equals zero — all Z electrons scatter perfectly in phase. Their waves add up constructively. So at zero angle, f equals Z. For aluminum, f equals 13. For iron, f equals 26. For copper, f equals 29.

[PROFESSOR_T]: But as the scattering angle increases — as sin theta divided by lambda gets larger — the electrons at different positions within the atom scatter with slightly different path lengths. They start going out of phase. The waves partially cancel. So f decreases with angle. At high angles, f can drop to a fraction of Z.

[PROFESSOR_T]: Where do you find these values? They are tabulated. The International Tables for Crystallography have them. Cullity Appendix 3 has them. You look up the element, you look up the value of sin theta divided by lambda, and you read off f.

[PROFESSOR_T]: One critical point: heavier atoms scatter more strongly because they have more electrons. This is why heavy-atom methods work in crystallography. A single uranium atom (Z equals 92) scatters X-rays 92 times more strongly at zero angle than a single electron, and roughly 7 times more strongly than an aluminum atom.

[PROFESSOR_T]: Let me give you four real-world connections.

[PROFESSOR_T]: One: in steel, iron has f equals 26 while carbon has f equals 6. Carbon contributes so little to the diffraction pattern that you essentially cannot detect interstitial carbon by conventional XRD — the iron signal overwhelms it.

[PROFESSOR_T]: Two: in semiconductors like gallium arsenide, gallium has Z equals 31 and arsenic has Z equals 33. Their scattering factors are close, which makes certain reflections very weak. We will see exactly why in the Exam Corner.

[PROFESSOR_T]: Three: in ceramics like aluminum oxide, the oxygen atoms (Z equals 8) scatter much less than the aluminum atoms (Z equals 13), so the diffraction pattern is dominated by the aluminum sublattice positions.

[PROFESSOR_T]: Four: in thin film analysis, if you deposit a nanometer-thick gold film (Z equals 79) on a silicon substrate (Z equals 14), the gold reflections can be visible even from an extremely thin layer because gold scatters so much more strongly per atom.

[pause]

---

## PART 2: THE STRUCTURE FACTOR — DERIVATION

[PROFESSOR_T]: Now we are ready for the main event. The structure factor.

[PROFESSOR_T]: The question we are answering is this: given a unit cell with atoms at known positions, what is the total amplitude and phase of the X-ray wave scattered by that unit cell for a particular reflection h-k-l?

[PROFESSOR_T]: Each atom in the unit cell scatters a wave. That wave has an amplitude — determined by f — and a phase — determined by the atom's position within the unit cell. The structure factor is the sum of all these waves.

[PROFESSOR_T]: Here is the equation.

[pause]

[PROFESSOR_T]: F sub h-k-l... equals the sum over all atoms m in the unit cell... of f sub m... times e to the power of... 2 pi i... times the quantity... h times u sub m... plus k times v sub m... plus l times w sub m.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: F sub h-k-l is the structure factor for the reflection with Miller indices h, k, l. It is a complex number with both a real part and an imaginary part.

[PROFESSOR_T]: The sum runs over every atom m in the unit cell. If you have four atoms in the unit cell, you have four terms.

[PROFESSOR_T]: f sub m is the atomic scattering factor of atom m. If atom m is aluminum, f sub m is the scattering factor of aluminum at that particular angle.

[PROFESSOR_T]: u sub m, v sub m, w sub m are the fractional coordinates of atom m within the unit cell. These are numbers between 0 and 1. An atom at the corner of the unit cell has coordinates 0, 0, 0. An atom at the body center has coordinates one-half, one-half, one-half.

[PROFESSOR_T]: The exponential term, e to the 2 pi i times something, is a complex phase factor. It encodes how much the wave scattered by atom m is shifted in phase relative to the origin of the unit cell.

[PROFESSOR_T]: Now I want to write this in trigonometric form, because that is how you will actually compute it on an exam.

[pause]

[PROFESSOR_T]: F equals the sum over all atoms m... of f sub m... times the quantity... cosine of 2 pi times h u plus k v plus l w... plus i times sine of 2 pi times h u plus k v plus l w.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: This is just Euler's formula applied to the exponential. The real part of each atom's contribution is f sub m times cosine of the phase angle. The imaginary part is f sub m times sine of the phase angle. If we call the total real part a and the total imaginary part b, then F equals a plus i times b.

[PROFESSOR_T]: And now the key result for intensity. The diffracted intensity is proportional to the magnitude squared of the structure factor.

[pause]

[PROFESSOR_T]: The magnitude squared of F... equals a squared... plus b squared.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: a is the sum of all the real parts: sum of f sub m times cosine of 2 pi times h u plus k v plus l w. b is the sum of all the imaginary parts: sum of f sub m times sine of 2 pi times h u plus k v plus l w. You square each, add them, and that gives you the magnitude squared. Equivalently, magnitude squared of F equals F times F-conjugate, where F-conjugate is a minus i b.

[PROFESSOR_T]: If the magnitude squared of F is zero, the intensity is zero. The peak is absent. That is a systematic absence.

[PROFESSOR_T]: Now, before we derive the selection rules, let me give you the single most useful identity for simplifying structure factor calculations.

[pause]

[PROFESSOR_T]: e to the power of n pi i... equals negative one... raised to the power n.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: When n is an integer — and in structure factor calculations it always will be — the exponential e to the n pi i simplifies to negative one to the n. If n is even, this equals positive one. If n is odd, this equals negative one. This identity will save you enormous amounts of work. Memorize it.

[pause]

---

## PART 3: SELECTION RULES — DERIVED FROM SCRATCH

[PROFESSOR_T]: Now we derive the selection rules for each Bravais lattice. We are not memorizing a table. We are computing the structure factor and finding when it equals zero.

### Simple Cubic (cP)

[PROFESSOR_T]: Start with the simplest case. Simple cubic, symbol cP. The only example at room temperature is polonium. One atom in the unit cell at position 0, 0, 0.

[PROFESSOR_T]: The structure factor has only one term. F equals f times e to the power of 2 pi i times h times 0 plus k times 0 plus l times 0. That is f times e to the zero, which is f times 1, which is just f.

[PROFESSOR_T]: The magnitude squared of F equals f squared. It is never zero — as long as there is an atom, f is positive. Therefore, every reflection is allowed. No systematic absences. Simple cubic allows all h-k-l. That is the baseline.

[pause]

### Body-Centered Cubic (cI / BCC)

[PROFESSOR_T]: Now, body-centered cubic. Symbol cI. Examples: tungsten, molybdenum, alpha-iron, tantalum. Two atoms per unit cell: one at 0, 0, 0 and one at one-half, one-half, one-half.

[PROFESSOR_T]: The structure factor has two terms.

[pause]

[PROFESSOR_T]: F equals f times e to the power of 2 pi i times h times 0 plus k times 0 plus l times 0... plus f times e to the power of 2 pi i times h times one-half plus k times one-half plus l times one-half.

[pause]

[PROFESSOR_T]: The first exponential is e to the zero, which equals 1. The second exponential simplifies.

[PROFESSOR_T]: 2 pi i times the quantity h plus k plus l divided by 2 equals pi i times h plus k plus l. And we just learned that e to the n pi i equals negative one to the n. Here n equals h plus k plus l.

[PROFESSOR_T]: So F equals f times the quantity 1 plus negative one to the power h plus k plus l.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: If h plus k plus l is even: negative one to an even power is positive one. So F equals f times 1 plus 1, which is 2f. The magnitude squared is 4 f squared. Peak is present and strong.

[PROFESSOR_T]: If h plus k plus l is odd: negative one to an odd power is negative one. So F equals f times 1 minus 1, which is zero. The magnitude squared is zero. Peak is absent.

[PROFESSOR_T]: Selection rule for BCC: h plus k plus l must be even. If h plus k plus l is odd, the reflection is systematically absent.

[PROFESSOR_T]: Check the first few reflections. (100): h plus k plus l equals 1, odd — absent. (110): equals 2, even — present. (111): equals 3, odd — absent. (200): equals 2, even — present. (210): equals 3, odd — absent. (211): equals 4, even — present.

[PROFESSOR_T]: The first six allowed BCC reflections are (110), (200), (211), (220), (310), (222). That matches exactly what you see in the powder pattern.

[pause]

### Face-Centered Cubic (cF / FCC)

[PROFESSOR_T]: Now face-centered cubic. Symbol cF. Examples: copper, aluminum, nickel, gold, gamma-iron. Four atoms per unit cell: at 0,0,0 — one-half, one-half, 0 — one-half, 0, one-half — and 0, one-half, one-half.

[PROFESSOR_T]: The structure factor has four terms. Let me write it out.

[pause]

[PROFESSOR_T]: F equals f times e to the power of 2 pi i times 0... plus f times e to the power of 2 pi i times h times one-half plus k times one-half... plus f times e to the power of 2 pi i times h times one-half plus l times one-half... plus f times e to the power of 2 pi i times k times one-half plus l times one-half.

[pause]

[PROFESSOR_T]: Simplifying each exponential using our identity. The first term is 1. The second term is e to pi i times h plus k, which equals negative one to the power h plus k. The third is negative one to the power h plus l. The fourth is negative one to the power k plus l.

[PROFESSOR_T]: So F equals f times the quantity 1 plus negative-one-to-the-(h+k) plus negative-one-to-the-(h+l) plus negative-one-to-the-(k+l).

[pause]

[PROFESSOR_T]: Now let us evaluate this for two cases.

[PROFESSOR_T]: Case one: h, k, l are all odd or all even — what we call unmixed indices. If all are odd: h plus k is even, h plus l is even, k plus l is even. Each negative-one term equals positive one. F equals f times 1 plus 1 plus 1 plus 1, which is 4f. Magnitude squared is 16 f squared. Strong peak.

[PROFESSOR_T]: If all are even: same result. All sums are even, all terms are plus one. F equals 4f.

[PROFESSOR_T]: Case two: mixed indices — some even, some odd. Take h equals 1, k equals 0, l equals 0, the (100) reflection. h plus k equals 1, odd — that term is negative one. h plus l equals 1, odd — negative one. k plus l equals 0, even — positive one. F equals f times 1 minus 1 minus 1 plus 1, which equals zero.

[PROFESSOR_T]: You can verify that any combination of mixed indices gives F equals zero. The four terms always sum to zero when the indices are mixed.

[PROFESSOR_T]: Selection rule for FCC: h, k, l must be unmixed — all even or all odd. Mixed indices are forbidden.

[PROFESSOR_T]: The first allowed FCC reflections: (111) with N equals 3, (200) with N equals 4, (220) with N equals 8, (311) with N equals 11, (222) with N equals 12. Notice the characteristic FCC sequence: 3, 4, 8, 11, 12, 16, 19, 20.

[pause]

### Diamond Cubic

[PROFESSOR_T]: Diamond cubic. Silicon, germanium, diamond carbon. This is FCC with a two-atom motif: one atom at 0, 0, 0 and a second at one-quarter, one-quarter, one-quarter, both on the FCC lattice.

[PROFESSOR_T]: The structure factor becomes F equals f times the FCC geometric sum times the quantity 1 plus e to the power of 2 pi i times h plus k plus l divided by 4.

[PROFESSOR_T]: That second factor is 1 plus e to the power of pi i times h plus k plus l divided by 2.

[PROFESSOR_T]: First, the FCC selection rule still applies: mixed indices are forbidden. But among the unmixed reflections, we get an additional condition.

[PROFESSOR_T]: When h plus k plus l equals 4n — a multiple of 4 — the extra phase factor equals 1 plus 1, which is 2. F equals 4f times 2 equals 8f. Strong.

[PROFESSOR_T]: When h plus k plus l equals 4n plus 2 — that is, 2 times an odd number — the extra factor equals 1 plus negative 1, which is zero. F is zero. These reflections are additionally extinct.

[PROFESSOR_T]: When h plus k plus l is odd — which means all odd indices — the extra factor is 1 plus e to the power of pi i divided by 2 times an odd number, giving a complex number. The magnitude squared works out to 2, so F magnitude is 4f times root 2, and magnitude squared is 32 f squared. Present but weaker than the 4n case.

[PROFESSOR_T]: The diamond cubic selection rule: FCC rules apply, plus h plus k plus l cannot equal 4n plus 2. This eliminates the (200) reflection where h plus k plus l equals 2, and the (222) reflection where h plus k plus l equals 6.

[PROFESSOR_T]: The allowed diamond cubic sequence is: (111) with N equals 3, (220) with N equals 8, (311) with N equals 11, (400) with N equals 16, (331) with N equals 19. Notice (200) and (222) are gone compared to FCC.

[pause]

---

## PART 4: EXAM CORNER — HW6 Q2 COMPLETE

[PROFESSOR_T]: Exam corner. We are now going to work through HW6 Question 2 in full. Four crystal structures: aluminum, tantalum, gallium arsenide, and calcium fluoride. For each, we derive the structure factor, state the extinction conditions, and compute the magnitude squared of F.

[pause]

### Aluminum (cF)

[PROFESSOR_T]: Aluminum. Face-centered cubic. Lattice parameter a equals 4.05 Angstroms. All atoms are aluminum. The FCC positions are 0,0,0 — one-half, one-half, 0 — one-half, 0, one-half — and 0, one-half, one-half.

[PROFESSOR_T]: We already derived this. F equals 4 f sub Al when h, k, l are unmixed. F equals zero when h, k, l are mixed.

[PROFESSOR_T]: Extinction condition: h, k, l must not be mixed.

[PROFESSOR_T]: Allowed reflections with N up to 12: (111) N=3, F-squared = 16 f-Al-squared. (200) N=4, F-squared = 16 f-Al-squared. (220) N=8, F-squared = 16 f-Al-squared. (311) N=11, F-squared = 16 f-Al-squared. (222) N=12, F-squared = 16 f-Al-squared.

[PROFESSOR_T]: Every allowed reflection has the same F-squared value: 16 f-Al-squared. The only difference between peaks comes from the multiplicity and LP factor — not the structure factor. That is characteristic of a monatomic FCC structure.

[pause]

### Tantalum (cI)

[PROFESSOR_T]: Tantalum. Body-centered cubic. Lattice parameter a equals 3.30 Angstroms. Two tantalum atoms at BCC positions: 0,0,0 and one-half, one-half, one-half.

[PROFESSOR_T]: We already derived this too. F equals 2 f sub Ta when h plus k plus l is even. F equals zero when h plus k plus l is odd.

[PROFESSOR_T]: Extinction condition: h plus k plus l must be even.

[PROFESSOR_T]: Allowed reflections with N up to 12: (110) N=2, F-squared = 4 f-Ta-squared. (200) N=4, F-squared = 4 f-Ta-squared. (211) N=6, F-squared = 4 f-Ta-squared. (220) N=8, F-squared = 4 f-Ta-squared. (310) N=10, F-squared = 4 f-Ta-squared. (222) N=12, F-squared = 4 f-Ta-squared.

[PROFESSOR_T]: Again, every allowed reflection has the same F-squared: 4 f-Ta-squared. Same story — monatomic BCC structure, uniform structure factor for all allowed peaks.

[pause]

### Gallium Arsenide (Zinc-Blende, cF)

[PROFESSOR_T]: Now gallium arsenide. Zinc-blende structure. This is where it gets interesting because we have two different atomic species.

[PROFESSOR_T]: The zinc-blende structure is FCC with a two-atom motif: gallium at 0, 0, 0 and arsenic at one-quarter, one-quarter, one-quarter, both placed on the FCC lattice.

[PROFESSOR_T]: The full set of atoms in the unit cell: four gallium atoms at the FCC positions and four arsenic atoms at the FCC positions shifted by one-quarter, one-quarter, one-quarter. Eight atoms total.

[PROFESSOR_T]: The structure factor separates into two parts.

[pause]

[PROFESSOR_T]: F sub h-k-l equals the quantity f sub Ga plus f sub As times e to the power of pi i times h plus k plus l divided by 2... times the FCC geometric factor.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: The FCC geometric factor is the sum 1 plus negative-one-to-the-(h+k) plus negative-one-to-the-(h+l) plus negative-one-to-the-(k+l). We already know this equals 4 for unmixed indices and 0 for mixed indices.

[PROFESSOR_T]: So mixed indices are still forbidden. The FCC extinction rule carries through.

[PROFESSOR_T]: For unmixed indices, we need to evaluate f sub Ga plus f sub As times e to the power of pi i times h plus k plus l divided by 2.

[PROFESSOR_T]: There are three sub-cases.

[PROFESSOR_T]: Case one: h plus k plus l equals 4n — a multiple of 4. Examples: (200) has h+k+l=2... wait, let me be precise. (220) has h+k+l=4. (400) has h+k+l=4. The exponential is e to the power of pi i times 4n divided by 2, which is e to 2n pi i, which equals 1. So the motif factor is f sub Ga plus f sub As. F equals 4 times the quantity f sub Ga plus f sub As. Magnitude squared equals 16 times f-Ga plus f-As squared. Strong.

[PROFESSOR_T]: Case two: h plus k plus l equals 4n plus 2 — like (200) with h+k+l=2, or (222) with h+k+l=6. The exponential is e to pi i times an odd integer, which equals negative one. The motif factor is f sub Ga minus f sub As. F equals 4 times f-Ga minus f-As. Magnitude squared equals 16 times f-Ga minus f-As squared. These are present but weak because gallium and arsenic have similar Z values — Z equals 31 versus 33.

[PROFESSOR_T]: Case three: h plus k plus l is odd — all odd unmixed like (111) with h+k+l=3, or (311) with h+k+l=5. The exponential is e to the power of pi i times an odd number divided by 2, which is plus or minus i. The motif factor is f-Ga plus or minus i times f-As. The magnitude squared is f-Ga-squared plus f-As-squared. F-squared equals 16 times the quantity f-Ga-squared plus f-As-squared. These are strong because there is no cancellation.

[PROFESSOR_T]: Notice: if gallium and arsenic had the same f — if f-Ga equaled f-As — then case two would give F equals zero. The structure would look like diamond cubic. The two-species nature of the motif is what makes those extra peaks visible.

[pause]

### Calcium Fluoride (Fluorite)

[PROFESSOR_T]: Calcium fluoride. Fluorite structure. This one has the most atoms.

[PROFESSOR_T]: The structure: calcium ions sit on the FCC lattice positions — 0,0,0 and the three face centers. Fluoride ions sit at all eight tetrahedral interstitial sites. The fractional coordinates of the eight fluoride ions are: one-quarter, one-quarter, one-quarter — three-quarters, three-quarters, one-quarter — three-quarters, one-quarter, three-quarters — one-quarter, three-quarters, three-quarters — three-quarters, three-quarters, three-quarters — one-quarter, one-quarter, three-quarters — one-quarter, three-quarters, one-quarter — and three-quarters, one-quarter, one-quarter.

[PROFESSOR_T]: Four calcium and eight fluoride per unit cell. Twelve atoms total.

[PROFESSOR_T]: The structure factor is F equals the FCC sum for calcium plus the sum over all eight fluoride positions.

[PROFESSOR_T]: The calcium contribution is straightforward: 4 f sub Ca when unmixed, zero when mixed. Same as any FCC.

[PROFESSOR_T]: For the fluoride contribution, the eight tetrahedral sites can be written as all permutations of plus-or-minus one-quarter, plus-or-minus one-quarter, plus-or-minus one-quarter. The sum over the eight sites gives:

[PROFESSOR_T]: The fluoride geometric sum equals 8 times the product of cosine of pi h divided by 2, times cosine of pi k divided by 2, times cosine of pi l divided by 2.

[PROFESSOR_T]: When h, k, l are all even: each cosine is cosine of an integer times pi, which is plus or minus 1. The product gives plus or minus 1 times 8.

[PROFESSOR_T]: When h, k, l are all odd: each cosine is cosine of an odd multiple of pi divided by 2, which is zero. The fluoride contribution vanishes.

[PROFESSOR_T]: Wait — let me be more careful. When h, k, l are all odd, cosine of pi times an-odd-number divided by 2 equals zero. So the fluoride sum is zero for all-odd unmixed reflections. The structure factor reduces to just the calcium FCC term: F equals 4 f sub Ca.

[PROFESSOR_T]: When h, k, l are all even: the fluoride sum is 8 f sub F times negative-one to the power h-plus-k-plus-l divided by 2. Combined with the calcium FCC term, F equals 4 f sub Ca plus 8 f sub F times negative-one to the h-plus-k-plus-l divided by 2.

[PROFESSOR_T]: Extinction condition: mixed indices are forbidden — the FCC lattice centering still applies. Among unmixed: no additional systematic absences, but the intensities vary depending on whether the fluoride term adds to or subtracts from the calcium term.

[pause]

---

## PART 5: STUDY PROBLEM 5 — NaCl vs KCl

[PROFESSOR_T]: Now the NaCl versus KCl paradox. This is Study Problem 5 and it is a classic exam topic.

[PROFESSOR_T]: Both NaCl and KCl have the rock salt structure. The Na or K ions sit on one FCC sublattice, and the Cl ions sit on another FCC sublattice offset by one-half, 0, 0 — or equivalently, one-half, one-half, one-half relative to the first.

[PROFESSOR_T]: The structure factor for the NaCl structure type is F equals the FCC geometric factor times the quantity f-cation plus f-anion times e to the power of pi i times h plus k plus l.

[PROFESSOR_T]: For unmixed indices: the FCC factor is 4.

[PROFESSOR_T]: When h, k, l are all even: e to pi i times an even number is positive one. F equals 4 times the quantity f-cation plus f-anion. Strong peak. The two sublattices scatter in phase.

[PROFESSOR_T]: When h, k, l are all odd: e to pi i times an odd number is negative one. F equals 4 times the quantity f-cation minus f-anion. This peak exists only if the cation and anion scatter differently.

[PROFESSOR_T]: Now here is the paradox.

[PROFESSOR_T]: For NaCl: sodium has 10 electrons as Na-plus. Chlorine has 18 electrons as Cl-minus. f sub Na is approximately 10 at forward scattering, f sub Cl is approximately 18. The difference f-Na minus f-Cl is roughly negative 8. So the all-odd reflections have F equals 4 times negative 8, giving magnitude squared equals 1024. The peaks are present. They are weaker than the all-even peaks — where F equals 4 times 28, magnitude squared equals 12,544 — but they are clearly visible.

[PROFESSOR_T]: For KCl: potassium has 18 electrons as K-plus. Chlorine has 18 electrons as Cl-minus. f sub K is approximately 18, f sub Cl is approximately 18. The difference f-K minus f-Cl is approximately zero. So the all-odd reflections have F approximately equal to zero. Those peaks vanish.

[PROFESSOR_T]: The result: KCl produces a diffraction pattern with only all-even reflections. The first peak is (200), then (220), then (222). The N sequence is 4, 8, 12, 16, 20. That is exactly the sequence you would expect from a simple cubic lattice with lattice parameter a divided by 2. KCl appears to be simple cubic with half the true lattice parameter.

[PROFESSOR_T]: But KCl is not simple cubic. It is FCC NaCl-type. The illusion arises because the two sublattice scatterers are nearly identical. The X-rays cannot tell potassium from chlorine.

[PROFESSOR_T]: NaCl does not have this problem. The sodium and chlorine sublattices scatter very differently, so the all-odd peaks are present, the full FCC NaCl lattice is revealed, and you measure the true lattice parameter of approximately 5.64 Angstroms.

[PROFESSOR_T]: The exam takeaway: when the atoms on different sublattices have similar scattering factors, peaks that depend on the difference f-A minus f-B become weak or invisible. The apparent crystal symmetry increases. The apparent lattice parameter decreases. This is an accidental extinction, not a systematic one — but on an exam, you must recognize it and explain the physics.

[pause]

---

## SUMMARY

[PROFESSOR_T]: Let me bring it all together.

[PROFESSOR_T]: The atomic scattering factor f measures how strongly an atom scatters X-rays. It equals Z at zero angle and decreases at higher angles.

[PROFESSOR_T]: The structure factor F sub h-k-l sums the scattered waves from every atom in the unit cell, with each wave weighted by f and phase-shifted by the atom's position.

[PROFESSOR_T]: The diffracted intensity is proportional to magnitude squared of F. If F is zero, the peak is absent — that is a systematic absence.

[PROFESSOR_T]: The key identity: e to the n pi i equals negative one to the n. Use it everywhere.

[PROFESSOR_T]: Selection rules from the structure factor: simple cubic has no absences. BCC requires h plus k plus l even. FCC requires h, k, l unmixed. Diamond cubic adds the condition that h plus k plus l cannot equal 4n plus 2.

[PROFESSOR_T]: For multi-species structures — gallium arsenide, calcium fluoride, NaCl — the structure factor involves sums and differences of different f values. Peaks that depend on f-A minus f-B are weak when the species are similar, as in the KCl paradox.

[PROFESSOR_T]: In the next episode, we build on this by adding multiplicity, the Lorentz-polarization factor, and the temperature factor to construct the complete intensity formula. The structure factor tells you which peaks exist. The intensity formula tells you how tall each peak is.

[PROFESSOR_T]: Until then, practice deriving these structure factors from scratch. Do not memorize the selection rules — derive them. If you can write F equals the sum, evaluate the exponentials, and simplify, you will never forget the rules.

[PROFESSOR_T]: This has been Professor T with X-Ray Diffraction Unlocked. Keep diffracting.

[pause]
