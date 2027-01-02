---
topic: "X-Ray Generation and Properties"
episode: 1
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
feed: mems-1053-xrd-exam
chapter: "3"
speakers:
  host: "PROFESSOR_T"
word_count: 4200
estimated_duration_minutes: 30
created: "2026-03-26"
---

# Script: Episode 1 — X-Ray Generation and Properties

---

## COLD OPEN

[PROFESSOR_T]: Welcome to X-Ray Diffraction Unlocked. I am Professor T, and this is the MEMS 1053 Exam Study Guide — a podcast series built specifically to help you master X-ray diffraction for your upcoming exam.

[PROFESSOR_T]: Let me start with a question. In 1895, a physicist named Wilhelm Conrad Roentgen was working with cathode ray tubes in his laboratory in Wurzburg, Germany. He noticed that a fluorescent screen across the room was glowing — even though the tube was covered with black cardboard. Something invisible was passing through the cardboard, through the air, and hitting that screen. Roentgen called them X-rays. X for unknown. He did not know what they were.

[PROFESSOR_T]: Within weeks, Roentgen took the first X-ray image of a human hand — his wife's hand. You could see the bones. You could see the ring on her finger. The world was stunned. Roentgen won the very first Nobel Prize in Physics in 1901. But it took seventeen more years before Max von Laue proved that X-rays are electromagnetic waves — by diffracting them through a crystal. And one year after that, in 1913, William Henry Bragg and his son William Lawrence Bragg showed how to use X-ray diffraction to determine crystal structures. That is where our story begins.

[PROFESSOR_T]: Today, in Episode 1, we cover X-ray generation and properties — everything you need to understand about what X-rays are, how we make them, and how they interact with matter. And at the end, we will work through HW5 Question 1 completely, step by step.

[PROFESSOR_T]: Let us get into it.

[pause]

---

## LEARNING OBJECTIVES

[PROFESSOR_T]: Here is what you will be able to do by the end of this episode.

[PROFESSOR_T]: One — you will be able to describe what X-rays are and why their wavelength range makes them perfect for probing crystal structures.

[PROFESSOR_T]: Two — you will be able to explain how an X-ray tube works, including the difference between Bremsstrahlung and characteristic radiation.

[PROFESSOR_T]: Three — you will be able to calculate the minimum wavelength produced by an X-ray tube at any accelerating voltage.

[PROFESSOR_T]: Four — you will be able to identify characteristic lines — K-alpha and K-beta — and recall the wavelengths for common anode materials.

[PROFESSOR_T]: Five — you will be able to explain Moseley's Law and how it connects characteristic X-ray frequency to atomic number.

[PROFESSOR_T]: Six — you will be able to describe the four ways X-rays interact with matter: absorption, Thomson scattering, Compton scattering, and fluorescence.

[PROFESSOR_T]: And seven — you will be able to explain why we choose specific X-ray sources and filters for specific materials — including why cobalt is recommended for iron alloys.

[PROFESSOR_T]: That is seven objectives, and every single one maps to something on HW5 or the exam. Let us begin with the fundamentals.

[pause]

---

## PART A: WHAT ARE X-RAYS?

[PROFESSOR_T]: X-rays are electromagnetic radiation. They are exactly the same kind of wave as visible light, radio waves, and gamma rays — but with much shorter wavelengths. X-rays occupy the wavelength range from about 0.01 nanometers to 10 nanometers. That is 0.1 Angstroms to 100 Angstroms.

[PROFESSOR_T]: Now here is why that matters for us. The spacing between atoms in crystals — the interplanar spacing, d — is typically in the range of 0.1 to 0.5 nanometers. That is 1 to 5 Angstroms. And the X-rays we use in diffractometers — copper K-alpha at 1.54 Angstroms, molybdenum K-alpha at 0.71 Angstroms — fall right in that range. The wavelength of the X-ray is comparable to the spacing between atomic planes. That is the fundamental requirement for diffraction. If the wavelength were much larger or much smaller than the atomic spacings, you would not get a diffraction pattern. Period.

[PROFESSOR_T]: Think of it like water waves passing through a harbor entrance. If the wavelength of the water wave is comparable to the width of the opening, the wave diffracts — it bends around the edges and spreads out. If the wavelength is much smaller than the opening, the wave goes straight through with no bending. X-rays and crystals work the same way. The wavelength has to match the length scale of the structure.

[PROFESSOR_T]: One more fundamental fact. The energy of an X-ray photon is related to its wavelength by E equals h times c divided by lambda. For copper K-alpha at 1.54 Angstroms, that energy is about 8 kiloelectron volts. For molybdenum K-alpha, it is about 17.4 kiloelectron volts. These are high-energy photons — far more energetic than visible light, which sits at about 2 to 3 electron volts.

[pause]

---

## PART B: THE X-RAY TUBE

[PROFESSOR_T]: Now let us talk about how we generate X-rays in the laboratory. The device is called an X-ray tube, and the principle is straightforward.

[PROFESSOR_T]: An X-ray tube has three essential components. First, a cathode — a heated tungsten filament that emits electrons by thermionic emission. Second, a metal anode — the target — which is the material that will produce the X-rays. Common targets include copper, molybdenum, chromium, cobalt, and iron. Third, a high voltage applied between the cathode and anode — typically 20 to 50 kilovolts — that accelerates the emitted electrons toward the target at enormous speed.

[PROFESSOR_T]: When those high-speed electrons slam into the metal target, two things happen. Two distinct physical processes, each producing X-rays. Let me take them one at a time.

[pause]

[PROFESSOR_T]: The first process is called Bremsstrahlung. That is a German word meaning braking radiation. When a fast electron passes close to an atomic nucleus in the target, the electric field of the nucleus decelerates the electron — it slows down, it changes direction. That deceleration causes the electron to emit an X-ray photon. The energy of that photon can be anything from nearly zero up to the full kinetic energy of the incoming electron. The result is a continuous spectrum of X-ray wavelengths. This continuous spectrum is also called white radiation — by analogy with white light, which contains all wavelengths of visible light.

[PROFESSOR_T]: There is a critical feature of this continuous spectrum: it has a sharp cutoff at the short-wavelength side. There is a minimum wavelength — a shortest possible wavelength — and it occurs when an incoming electron converts all of its kinetic energy into a single photon in one collision. No electron can produce a photon with more energy than it carries.

[PROFESSOR_T]: That gives us the minimum wavelength formula.

[PROFESSOR_T]: Here is the equation.

[pause]

[PROFESSOR_T]: lambda... sub min... equals h times c... divided by... e times V.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: lambda sub min is the minimum X-ray wavelength. This is the shortest wavelength the tube can produce — the highest-energy photon possible.

[PROFESSOR_T]: h is Planck's constant — 6.626 times 10 to the minus 34 joule-seconds.

[PROFESSOR_T]: c is the speed of light — 2.998 times 10 to the 8 meters per second.

[PROFESSOR_T]: e is the elementary charge — 1.602 times 10 to the minus 19 coulombs.

[PROFESSOR_T]: V is the accelerating voltage in volts — the potential difference between cathode and anode.

[PROFESSOR_T]: When you combine the constants, you get a beautifully simple result. Here is the equation.

[pause]

[PROFESSOR_T]: lambda sub min... in nanometers... equals 1.24... divided by... V in kilovolts.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: This says that if you run your X-ray tube at 40 kilovolts, the shortest wavelength you can produce is 1.24 divided by 40, which equals 0.031 nanometers, or 0.31 Angstroms. And here is the critical insight — notice that this formula contains only h, c, e, and V. The target material does not appear. Lambda sub min does not depend on whether the target is molybdenum, chromium, copper, or anything else. It depends only on the voltage. If you switch from a molybdenum target to a chromium target and keep the voltage at 40 kilovolts, lambda sub min stays exactly the same: 0.031 nanometers.

[PROFESSOR_T]: That is the key point for HW5 Q1 part a.

[pause]

[PROFESSOR_T]: Now, the second process. Characteristic radiation. This is completely different from Bremsstrahlung. When an incoming electron has enough energy, it can knock out an inner-shell electron from a target atom — specifically, a K-shell electron. That leaves a vacancy in the K-shell. The atom is now in an excited state. An electron from a higher shell drops down to fill that vacancy, and in doing so, it emits an X-ray photon with a very specific energy — the energy difference between the two shells.

[PROFESSOR_T]: If the electron drops from the L-shell to the K-shell, we call the emitted X-ray K-alpha. If it drops from the M-shell to the K-shell, we call it K-beta. These are discrete spectral lines — sharp peaks superimposed on the continuous Bremsstrahlung background.

[PROFESSOR_T]: The K-alpha line is by far the most intense — it is the workhorse of X-ray diffraction. For copper, K-alpha has a wavelength of 1.5406 Angstroms. For molybdenum, it is 0.7107 Angstroms. For cobalt, it is 1.7889 Angstroms. For chromium, it is 2.2910 Angstroms.

[PROFESSOR_T]: Now, a subtle but important detail. The K-alpha line is actually a doublet — it consists of two very closely spaced lines called K-alpha-1 and K-alpha-2. The K-alpha-1 line arises from the 2p-three-halves to 1s transition, and K-alpha-2 from the 2p-one-half to 1s transition. K-alpha-1 is about twice as intense as K-alpha-2. When people report a single K-alpha wavelength, they are giving you the intensity-weighted average.

[PROFESSOR_T]: Here is the equation.

[pause]

[PROFESSOR_T]: lambda... sub K alpha... equals... the quantity 2 times lambda sub K alpha 1... plus lambda sub K alpha 2... all divided by 3.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: lambda sub K alpha is the reported weighted-average wavelength — the number you see in tables.

[PROFESSOR_T]: lambda sub K alpha 1 is the wavelength of the stronger line.

[PROFESSOR_T]: lambda sub K alpha 2 is the wavelength of the weaker line.

[PROFESSOR_T]: The factor of 2 in the numerator reflects that K-alpha-1 is approximately twice as intense as K-alpha-2.

[PROFESSOR_T]: For cobalt, lambda K-alpha-1 is 0.178897 nanometers and lambda K-alpha-2 is 0.179285 nanometers. Plugging in: 2 times 0.178897 plus 0.179285, all divided by 3, gives 0.179026 nanometers. That is exactly the value stated in the homework. The apparent discrepancy between 0.179026 and the individual doublet wavelengths is simply that 0.179026 is the weighted average, not either individual line.

[PROFESSOR_T]: That is the key point for HW5 Q1 part c.

[pause]

---

## PART C: MOSELEY'S LAW

[PROFESSOR_T]: In 1913, Henry Moseley made a remarkable discovery. He measured the characteristic X-ray frequencies of many elements and found a beautifully simple relationship.

[PROFESSOR_T]: Here is the equation.

[pause]

[PROFESSOR_T]: The square root of nu... equals a constant C... times the quantity Z minus sigma.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: nu is the frequency of the characteristic X-ray line — in hertz.

[PROFESSOR_T]: C is a proportionality constant that depends on which spectral series you are considering — K, L, or M.

[PROFESSOR_T]: Z is the atomic number of the target element.

[PROFESSOR_T]: sigma is a screening constant — it accounts for the partial shielding of the nuclear charge by other electrons. For the K-alpha line, sigma is approximately 1.

[PROFESSOR_T]: What Moseley's Law tells us is powerful. The characteristic X-ray frequency increases smoothly with atomic number. Higher Z means higher-energy characteristic X-rays — shorter wavelengths. That is why copper, with Z equals 29, gives K-alpha at 1.54 Angstroms, while molybdenum, with Z equals 42, gives K-alpha at 0.71 Angstroms. Higher atomic number, shorter wavelength.

[PROFESSOR_T]: Moseley's Law also means that if you measure the characteristic X-ray emission from an unknown target, you can identify the element. This is the foundation of X-ray fluorescence spectroscopy — a technique used every day in factories, art museums, and geological surveys.

[pause]

---

## PART D: X-RAY INTERACTIONS WITH MATTER

[PROFESSOR_T]: Once X-rays are generated, they leave the tube and enter the sample — or the detector, or a filter, or anything in their path. There are four main ways X-rays interact with matter. You need to know all four.

[PROFESSOR_T]: Number one: absorption. This is the photoelectric effect. An X-ray photon is absorbed by an atom, and a core electron is ejected. The photon disappears entirely — its energy is transferred to the electron and to the atom. Absorption is the dominant interaction at longer wavelengths and for heavier elements. It follows Beer's Law — the intensity drops exponentially with thickness.

[PROFESSOR_T]: Number two: Thomson scattering. Also called coherent scattering or elastic scattering. The X-ray photon interacts with an electron in the atom and is re-emitted with the same wavelength and a definite phase relationship. This is the scattering mechanism responsible for X-ray diffraction. When we say X-rays diffract from crystals, we mean Thomson scattering from the electrons of the atoms, with the scattered waves adding constructively at specific angles.

[PROFESSOR_T]: Number three: Compton scattering. Also called incoherent scattering or inelastic scattering. The X-ray photon collides with a loosely bound electron, transferring some of its energy to the electron. The scattered photon has a longer wavelength than the incident photon — it has lost energy. Because the wavelength changes, the phase relationship is lost. Compton scattering does not contribute to diffraction peaks — it contributes to the diffuse background in your diffraction pattern.

[PROFESSOR_T]: Number four: fluorescence. When an X-ray photon is absorbed by an atom and ejects a core electron, a higher-shell electron drops down to fill the vacancy — and in doing so, emits its own characteristic X-ray. This secondary X-ray emission is called fluorescence. Fluorescence raises the overall background intensity in your diffraction pattern, reducing your signal-to-noise ratio.

[PROFESSOR_T]: Now — and this is critical for the exam — fluorescence is the reason we care about which X-ray source we use for which material.

[PROFESSOR_T]: When you use copper K-alpha radiation to study iron alloys, the energy of the Cu K-alpha photons is just above the K-absorption edge of iron. That means every iron atom in your sample is efficiently absorbing the incident X-rays and re-emitting fluorescent X-rays in all directions. Your diffraction peaks are sitting on top of a massive fluorescent background. The signal-to-noise ratio is terrible.

[PROFESSOR_T]: The solution is to use a cobalt X-ray source instead. Cobalt K-alpha has a wavelength of 0.1789 nanometers — its energy falls below the iron K-absorption edge. Iron atoms do not fluoresce efficiently when irradiated with cobalt K-alpha. The background drops dramatically, and your diffraction peaks become sharp and clean.

[PROFESSOR_T]: There is an alternative approach — using a beta filter. A beta filter is a thin foil of an element with an absorption edge that falls between the K-alpha and K-beta lines of your source. For copper radiation, the filter is nickel. A nickel foil strongly absorbs Cu K-beta but transmits Cu K-alpha, giving you a nearly monochromatic beam. But a beta filter does not solve the fluorescence problem — for that, you need to change the source.

[pause]

---

## FOUR REAL-WORLD EXAMPLES

[PROFESSOR_T]: Let me ground all of this in four real-world applications. I give you four examples every episode, and here they are for X-ray generation.

[PROFESSOR_T]: Example one: hospital X-ray imaging. When you break your arm and get an X-ray at the hospital, the machine uses a tungsten anode running at 50 to 100 kilovolts. It relies primarily on Bremsstrahlung — white radiation. The continuous spectrum passes through your body, and different tissues absorb different amounts. Bone absorbs more than muscle, which absorbs more than fat. The transmitted X-rays hit a detector and produce an image. No diffraction involved — just differential absorption.

[PROFESSOR_T]: Example two: airport security scanners. The X-ray machines at airport security work on exactly the same principle as medical X-rays. A tungsten anode produces Bremsstrahlung radiation. The X-rays pass through your luggage, and different materials — metal, plastic, organic matter, liquids — absorb different amounts. The detector produces a color-coded image where materials are classified by their effective atomic number and density.

[PROFESSOR_T]: Example three: synchrotron light sources. A synchrotron is a particle accelerator where electrons travel at nearly the speed of light in a circular path. When those electrons are deflected by magnets, they emit extremely intense, highly collimated X-ray beams. Synchrotron X-rays can be ten to the twelfth times brighter than a laboratory X-ray tube. And they are tunable — you can select any wavelength you want. Synchrotrons are used for protein crystallography, materials science, and even imaging ancient manuscripts.

[PROFESSOR_T]: Example four: X-ray fluorescence analyzers. XRF analyzers are handheld devices used in factories, scrapyards, and geological surveys. You point the device at a metal sample, it fires X-rays at the surface, and the sample fluoresces — emitting its own characteristic X-rays. The device measures those fluorescent X-ray energies and, using Moseley's Law, identifies exactly which elements are present and in what concentrations. You can tell the difference between grade 304 and grade 316 stainless steel in two seconds. That is Moseley's Law at work.

[pause]

---

## EXAM CORNER: HW5 Q1

[PROFESSOR_T]: Now we are going to work through HW5 Question 1 completely. This is worth 8 points. Three parts: a, b, and c. Let us take them one at a time.

[pause]

[PROFESSOR_T]: Part a. The question asks: what is the wavelength of the short-wavelength-limit X-rays emitted from an X-ray source operated at 40 kilovolts when a molybdenum target is used? Does this change when a chromium target is used?

[PROFESSOR_T]: We use the minimum wavelength formula. Here is the equation.

[pause]

[PROFESSOR_T]: lambda... sub min... equals 1.24... divided by... V in kilovolts.

[pause]

[PROFESSOR_T]: V is 40 kilovolts. So lambda sub min equals 1.24 divided by 40.

[PROFESSOR_T]: That gives us 0.031 nanometers.

[PROFESSOR_T]: Converting to Angstroms: 0.031 nanometers times 10 Angstroms per nanometer equals 0.31 Angstroms.

[PROFESSOR_T]: Now the second part of the question: does this change when you switch to a chromium target? The answer is no. Lambda sub min depends only on the accelerating voltage V. It does not depend on the target material. The formula contains only fundamental constants — h, c, and e — plus V. Switching from molybdenum to chromium at the same voltage gives exactly the same lambda sub min of 0.031 nanometers.

[PROFESSOR_T]: The physical reason is simple. Lambda sub min corresponds to the case where an electron loses all its kinetic energy in a single collision, producing one photon. The kinetic energy is eV — electron charge times voltage. The target material affects the efficiency and the characteristic lines, but not the maximum possible photon energy.

[PROFESSOR_T]: Three points earned.

[pause]

[PROFESSOR_T]: Part b. The question asks: what is meant by the term white radiation?

[PROFESSOR_T]: White radiation is the continuous part of the X-ray emission spectrum. It is the Bremsstrahlung radiation — the continuous distribution of wavelengths produced when fast electrons are decelerated by interactions with the nuclei of the target material. It is called white radiation by analogy with white light, which contains a continuous distribution of visible wavelengths. The white radiation spectrum extends from lambda sub min — the short-wavelength limit we just calculated — all the way to very long wavelengths. The intensity rises from zero at lambda sub min, peaks at roughly 1.5 times lambda sub min, and then gradually decreases at longer wavelengths.

[PROFESSOR_T]: Two points earned.

[pause]

[PROFESSOR_T]: Part c. This is the most involved part — 3 points. The question tells us that a cobalt source is recommended for studying iron alloys to reduce fluorescence. The Co K-alpha wavelength is stated as 0.179026 nanometers. But based on the electron configuration of cobalt, the L-to-K transitions give wavelengths of 0.178897 nanometers and 0.179285 nanometers. Explain the discrepancy.

[PROFESSOR_T]: There are two things to explain here. First, why cobalt for iron alloys. Second, the wavelength discrepancy.

[PROFESSOR_T]: Why cobalt for iron alloys. When you irradiate an iron-containing sample with X-rays, fluorescence occurs if the incident X-ray energy exceeds the K-absorption edge of iron. The K-edge of iron corresponds to a wavelength of about 0.1743 nanometers. Copper K-alpha at 0.15406 nanometers has a shorter wavelength — higher energy — than the iron K-edge. That means copper K-alpha efficiently excites iron fluorescence, flooding your detector with background radiation. Cobalt K-alpha at 0.1789 nanometers has a longer wavelength — lower energy — than the iron K-edge. It does not excite iron fluorescence. So the background drops and your diffraction peaks become much cleaner. That is why cobalt is recommended.

[PROFESSOR_T]: Now, the wavelength discrepancy. The value 0.179026 nanometers is not either of the two individual K-alpha lines. It is the intensity-weighted average of K-alpha-1 and K-alpha-2. The K-alpha-1 line at 0.178897 nanometers is approximately twice as intense as the K-alpha-2 line at 0.179285 nanometers. The weighted average is calculated as follows.

[PROFESSOR_T]: Here is the equation.

[pause]

[PROFESSOR_T]: lambda sub K alpha equals the quantity 2 times 0.178897... plus 0.179285... all divided by 3.

[pause]

[PROFESSOR_T]: That gives: 0.357794 plus 0.179285 equals 0.537079. Divided by 3 equals 0.179026 nanometers. Exactly the stated value.

[PROFESSOR_T]: The physical reason for the doublet is spin-orbit coupling. The L-shell has two sub-levels — 2p one-half and 2p three-halves — with slightly different energies due to the interaction between the electron's orbital angular momentum and its spin. The transition from 2p three-halves to 1s gives K-alpha-1 — shorter wavelength, higher energy, and twice the statistical weight because there are four states in the 2p three-halves sub-level compared to two in the 2p one-half sub-level. That two-to-one intensity ratio is why the weighted average uses the formula with the factor of 2.

[PROFESSOR_T]: Three points earned. Full marks on Q1.

[pause]

---

## SUMMARY

[PROFESSOR_T]: Let me tie it all together with five key takeaways.

[PROFESSOR_T]: One — X-rays are electromagnetic radiation with wavelengths of 0.01 to 10 nanometers. We use them for diffraction because their wavelength matches atomic spacings in crystals.

[PROFESSOR_T]: Two — X-ray tubes produce two types of radiation. Bremsstrahlung is the continuous spectrum produced by electron deceleration. Characteristic radiation consists of discrete spectral lines produced by inner-shell electron transitions.

[PROFESSOR_T]: Three — the minimum wavelength depends only on accelerating voltage: lambda sub min equals 1.24 divided by V in kilovolts. It does not depend on the target material.

[PROFESSOR_T]: Four — Moseley's Law shows that the square root of characteristic X-ray frequency is proportional to Z minus sigma. Higher atomic number means shorter characteristic wavelength.

[PROFESSOR_T]: Five — fluorescence is the enemy of good diffraction data. Choose your X-ray source so that its K-alpha energy falls below the K-absorption edge of the elements in your sample. For iron alloys, use cobalt. For copper radiation, use a nickel beta-filter to remove K-beta.

[pause]

---

## OUTRO

[PROFESSOR_T]: That is Episode 1 — X-Ray Generation and Properties. We covered the nature of X-rays, the X-ray tube, Bremsstrahlung and characteristic radiation, the minimum wavelength formula, Moseley's Law, X-ray interactions with matter, filter selection, and worked through all three parts of HW5 Q1.

[PROFESSOR_T]: In Episode 2, we will dive into Bragg's Law and the reciprocal lattice. We will derive the Bragg equation from scratch, learn how to calculate d-spacings for cubic crystals, and work through HW5 Q2 and Q3. That is the heart of diffraction geometry.

[PROFESSOR_T]: Until then — study smart, stay curious, and remember: the wavelength has to match the structure.

[PROFESSOR_T]: This has been Professor T. See you in Episode 2.

[pause]
