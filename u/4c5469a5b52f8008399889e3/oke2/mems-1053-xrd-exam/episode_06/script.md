---
channel: oke2
series: "X-Ray Diffraction Unlocked — MEMS 1053 Exam Study Guide"
episode: 6
title: "Powder XRD Applications — Phase ID, Peak Broadening, and Thermal Effects"
persona: Professor T
runtime_estimate_min: 35
created: "2026-03-26"
type: script
---

# Episode 6 Script: Powder XRD Applications — Phase ID, Peak Broadening, and Thermal Effects

---

## COLD OPEN

[PROFESSOR_T]: Over the last five episodes, we have built an entire X-ray diffraction toolkit from the ground up. We can generate X-rays, apply Bragg's Law, index cubic powder patterns, calculate structure factors, and predict relative intensities. Today we take that toolkit into the field. Episode Six is about what you actually do with powder XRD in a real laboratory and on a real exam.

[pause]

[PROFESSOR_T]: Here is the scenario. You walk into a lab. Someone hands you a powder XRD pattern of an unknown material. They say, tell me what this is. How big are the crystallites? Is there residual strain? And by the way, this sample was measured at eight hundred Kelvin — how does that affect the peak positions compared to room temperature?

[pause]

[PROFESSOR_T]: Those are the four questions we are going to answer today. Phase identification using the ICDD database. Crystallite size from the Scherrer equation. Microstrain broadening and the Williamson-Hall plot. And thermal expansion effects on peak positions. Two full homework problems worked in complete detail — HW7 Question 1 on indexing an unknown sulfur compound, and HW6 Question 3 slash Study Problem six on thermal expansion of aluminum.

[pause]

[PROFESSOR_T]: Let's go.

---

## PART 1 — PHASE IDENTIFICATION WITH THE ICDD DATABASE

[PROFESSOR_T]: The single most common application of powder X-ray diffraction is phase identification. You have an unknown material. You run it through the diffractometer. You get a pattern of peaks at specific two-theta positions with specific relative intensities. And then you need to figure out what you are looking at.

[pause]

[PROFESSOR_T]: The tool that makes this possible is the ICDD — the International Centre for Diffraction Data. Let me spell that out because you will see this acronym on the exam. I-C-D-D. International Centre for Diffraction Data.

[pause]

[PROFESSOR_T]: The ICDD maintains a massive database of reference diffraction patterns called PDF cards. PDF here stands for Powder Diffraction File — not the document format you are thinking of. Each PDF card contains a complete fingerprint for one specific material. As of today, the database contains over three hundred eighty-four thousand reference patterns. That is three hundred eighty-four thousand different materials, each with a unique diffraction fingerprint.

[pause]

[PROFESSOR_T]: Let me tell you what is on a PDF card. Each card lists the material name and chemical formula. The crystal system — cubic, tetragonal, hexagonal, and so on. The lattice parameters a, b, and c with their angles. And most importantly, a list of two-theta peak positions with their corresponding relative intensities, expressed as I over I-zero, where I-zero is the intensity of the strongest peak normalized to one hundred.

[pause]

[PROFESSOR_T]: The search and match procedure works like this. Step one — you measure the powder pattern of your unknown. Step two — you identify the two-theta positions and relative intensities of your strongest peaks. Step three — you search the ICDD database for materials whose strongest peaks match yours. Step four — you compare the full pattern, not just the strongest peaks, to confirm the match. Modern software does this automatically, but you need to understand the principle because the exam will test it manually.

[pause]

[PROFESSOR_T]: Think of it like a fingerprint database for criminals. Every material has a unique set of peak positions and intensities, just like every person has unique fingerprints. The ICDD is the FBI fingerprint database for crystals.

[pause]

[PROFESSOR_T]: Let me give you four real-world examples where phase identification is critical. First — failure analysis. A turbine blade cracks in service. You grind up a sample from the crack surface, run powder XRD, and identify corrosion products. Is it iron oxide? Which iron oxide — hematite, magnetite, or goethite? The PDF card tells you. Second — quality control in pharmaceutical manufacturing. You need to confirm that your drug crystallized in the correct polymorph. Different polymorphs have different bioavailability, so the wrong crystal structure means the drug does not work as intended. Third — geological identification. A mining company sends you an unknown mineral. Powder XRD against the ICDD database identifies it in minutes. Fourth — forensic analysis. Trace evidence from a crime scene — paint chips, soil samples, mineral fragments — all identifiable by their diffraction fingerprints.

[pause]

---

### EXAM CORNER — HW7 Q1: Indexing an Unknown Cubic Sulfur Compound

[PROFESSOR_T]: Now let's work HW7 Question 1. This is a phase identification problem combined with cubic indexing, and it is exactly the kind of problem that shows up on the exam.

[pause]

[PROFESSOR_T]: Here is the setup. You are given a powder XRD pattern of an unknown binary cubic compound. The problem tells you this compound is abundant in nature and is an important industrial source of sulfur. The radiation is copper K-alpha with wavelength lambda equals 1.5418 Angstroms. You are asked to index the peaks, determine the hkl indices, identify the Bravais lattice, and calculate the lattice parameter.

[pause]

[PROFESSOR_T]: The hint is that this may be pyrite — iron disulfide, FeS2 — or a similar cubic sulfide.

[pause]

[PROFESSOR_T]: Here is the systematic approach. First, you take the measured two-theta values from the pattern and convert them to theta by dividing by two. Then you calculate sine-squared-theta for each peak. Then you form the ratios of sine-squared-theta values. For a cubic crystal, sine-squared-theta is proportional to N, where N equals h-squared plus k-squared plus l-squared. So the ratios of sine-squared-theta should be ratios of small integers.

[pause]

[PROFESSOR_T]: If the ratios come out as 3, 4, 8, 11, 12, 16, 19, 20 — that is an FCC pattern where h, k, l must be all odd or all even. If they come out as 2, 4, 6, 8, 10, 12, 14 — that is BCC where h plus k plus l must be even. If they come out as 1, 2, 3, 4, 5, 6, 8 — that is simple cubic with all reflections present.

[pause]

[PROFESSOR_T]: Pyrite, FeS2, crystallizes in a cubic structure with space group P a 3-bar. It is a primitive cubic Bravais lattice — but with a complex motif. The lattice parameter for pyrite is approximately 5.418 Angstroms. Once you calculate a from each indexed peak using a equals lambda times square root of N divided by two sine theta, and they all converge to approximately 5.42 Angstroms, you have strong evidence for pyrite.

[pause]

[PROFESSOR_T]: The critical thing to remember — and this is what separates good answers from great answers on the exam — is that the Bravais lattice tells you which peaks can exist, but the motif can cause additional absences through the structure factor. Pyrite has a complex motif with iron and sulfur atoms at specific fractional coordinates, so some peaks that the Bravais lattice allows may still be absent or very weak due to destructive interference from the motif. Always check your indexing against the full pattern, not just the first few peaks.

[pause]

---

## PART 2 — THE SCHERRER EQUATION: CRYSTALLITE SIZE FROM PEAK BROADENING

[PROFESSOR_T]: Now we shift from what the peak positions tell you to what the peak shapes tell you. And the most important thing peak shapes tell you is how big your crystallites are.

[pause]

[PROFESSOR_T]: Here is the physical picture. When X-rays diffract from a crystal, each atomic plane contributes a scattered wave. In a large crystal — say, a micron or more — there are thousands and thousands of planes contributing. The constructive interference is extremely sharp, and you get a narrow peak. But in a small crystal — say, ten nanometers — there are only a few dozen planes contributing. The constructive interference is less precise. The peak is broader.

[pause]

[PROFESSOR_T]: Think of it like a choir. A choir of a thousand singers, all singing the same note, produces a pure, sharp tone. A choir of five singers produces a fuzzier, broader tone. Same frequency, but less precision. Fewer contributing planes means a broader diffraction peak.

[pause]

[PROFESSOR_T]: The equation that quantifies this relationship is the Scherrer equation. Here is the equation.

[pause]

[PROFESSOR_T]: B sub t... equals... 0.9 times lambda... divided by... t times cosine theta.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: B sub t is the full width at half maximum of the diffraction peak — the FWHM. You measure the peak height, go halfway down, and measure how wide the peak is at that level. This is the broadening due to finite crystallite size. And here is the critical point — B sub t must be expressed in radians. I will come back to this trap in a moment.

[pause]

[PROFESSOR_T]: The 0.9 is the Scherrer constant, also called the shape factor. It depends slightly on the assumed crystallite shape. For roughly spherical crystallites, 0.9 is the standard value. Some textbooks use 0.94 or even 1.0, but for this course, use 0.9.

[pause]

[PROFESSOR_T]: Lambda is the X-ray wavelength — 1.5418 Angstroms for copper K-alpha.

[pause]

[PROFESSOR_T]: t is the crystallite size — specifically, the size of a single coherently diffracting domain. Let me be very clear about this. The crystallite size t is NOT the same as the grain size. A single grain under the optical microscope can contain many crystallite domains separated by low-angle boundaries, stacking faults, or twin boundaries. Each domain diffracts coherently, but different domains are slightly misoriented. So t from the Scherrer equation is almost always smaller than or equal to the grain size. On the exam, if they ask for crystallite size, use the Scherrer equation. If they ask for grain size, you need microscopy.

[pause]

[PROFESSOR_T]: Theta is the Bragg angle — half of the measured two-theta position.

[pause]

[PROFESSOR_T]: And here is the trap that gets everyone on the exam — B sub t must be in radians, not degrees. If you measure your peak width in degrees, you must convert it before using this equation. The conversion is B in radians equals B in degrees times pi over 180. If you forget this conversion, your crystallite size will be off by a factor of about 57, which is 180 over pi. That is not a small error. Your answer will be completely wrong.

[pause]

[PROFESSOR_T]: Let me rearrange the equation for you since the exam usually asks you to find t. Solving for crystallite size gives t equals 0.9 times lambda, divided by B sub t times cosine theta. Plug in lambda in Angstroms, B sub t in radians, and theta in degrees or radians — just be consistent with your cosine function — and you get t in Angstroms. Convert to nanometers if needed.

[pause]

[PROFESSOR_T]: The Scherrer equation is valid for crystallite sizes from roughly 5 nanometers up to about 200 nanometers. Below 5 nanometers, the concept of a well-defined crystal lattice starts to break down — you are approaching the amorphous regime. Above 200 nanometers, the peak broadening from crystallite size becomes smaller than the instrumental broadening of the diffractometer itself, and you cannot reliably extract size information.

[pause]

[PROFESSOR_T]: Four real-world examples. First — nanocrystalline metals produced by ball milling. You take iron powder and mill it for hours. The Scherrer analysis of the resulting XRD pattern shows crystallite sizes of 5 to 20 nanometers, confirmed independently by transmission electron microscopy. Second — catalytic nanoparticles. Platinum nanoparticles supported on carbon for fuel cells. Scherrer analysis from XRD is a routine quality control tool — if the crystallites are too large, the catalyst is less active. Third — pharmaceutical nanocrystals. Drug companies use milling to reduce particle size for better dissolution. Scherrer analysis verifies the process worked. Fourth — thin film characterization. A sputtered titanium nitride coating on a cutting tool. The Scherrer analysis of the TiN peaks tells you the columnar grain size in the coating.

[pause]

---

## PART 3 — MICROSTRAIN BROADENING AND THE WILLIAMSON-HALL PLOT

[PROFESSOR_T]: Crystallite size is not the only thing that broadens diffraction peaks. There is a second source of broadening that is physically quite different — microstrain.

[pause]

[PROFESSOR_T]: What is microstrain? It is non-uniform strain within the crystal. Not the uniform strain you get from pulling a tensile specimen — that shifts the peak position but does not broaden it. Microstrain is the local variation in d-spacing caused by crystal defects — dislocations, point defect clusters, vacancies, stacking faults. Some regions of the crystal are slightly compressed, some are slightly expanded. The d-spacing varies from point to point within the same crystal. And because different d-spacings diffract at slightly different angles, the peak broadens.

[pause]

[PROFESSOR_T]: Here is the equation for strain broadening. Here is the equation.

[pause]

[PROFESSOR_T]: The absolute value of B sub epsilon... equals... 4 times epsilon... times tangent theta.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: B sub epsilon is the peak broadening due to microstrain, in radians.

[pause]

[PROFESSOR_T]: Epsilon is the microstrain — a dimensionless quantity equal to delta-d over d, the fractional variation in d-spacing. Typical values in heavily deformed metals are on the order of 10 to the minus 3, or 0.1 percent.

[pause]

[PROFESSOR_T]: Tangent theta is the tangent of the Bragg angle. And here is the crucial insight — strain broadening increases with tangent theta, meaning it gets larger at higher diffraction angles. Compare this with size broadening from the Scherrer equation, which goes as one over cosine theta. One over cosine theta is relatively flat — it increases only slowly with angle. But tangent theta increases much more steeply, especially above 60 or 70 degrees two-theta.

[pause]

[PROFESSOR_T]: This different angular dependence is the key to separating the two effects. If you measure broadening at multiple peaks across a range of two-theta, you can tell whether the broadening is dominated by size or by strain based on how it changes with angle.

[pause]

[PROFESSOR_T]: The tool for doing this separation is the Williamson-Hall plot. Here is the equation.

[pause]

[PROFESSOR_T]: B times cosine theta... equals... 0.9 times lambda divided by t... plus... 4 times epsilon times sine theta.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: This is just the sum of size broadening and strain broadening, both multiplied by cosine theta to put them into a common form. The left side is B cosine theta, where B is the total measured broadening in radians. The right side has two terms. The first term, 0.9 lambda over t, is a constant — it does not depend on theta. The second term, 4 epsilon sine theta, increases linearly with sine theta.

[pause]

[PROFESSOR_T]: So if you plot B cosine theta on the y-axis versus sine theta on the x-axis, you should get a straight line. The y-intercept is 0.9 lambda over t — from which you extract the crystallite size t. The slope is 4 epsilon — from which you extract the microstrain epsilon.

[pause]

[PROFESSOR_T]: If the data points fall on a horizontal line with zero slope, there is no strain broadening — all the broadening is from crystallite size. If the data points show a strong positive slope, strain broadening is dominant. In practice, most real samples show some of both.

[pause]

[PROFESSOR_T]: One important practical note. Before you can apply the Williamson-Hall analysis, you must subtract the instrumental broadening. Every diffractometer has a finite resolution that contributes to peak width even for a perfect, strain-free, large-grained sample. You measure a standard reference material — like a NIST silicon standard with known large crystallite size and no strain — and use its peak widths as the instrumental baseline. The sample broadening is the total broadening minus the instrumental broadening, typically done in quadrature: B sample squared equals B total squared minus B instrument squared.

[pause]

---

## PART 4 — THERMAL EXPANSION EFFECTS ON PEAK POSITION

[PROFESSOR_T]: The last major topic for today is what happens to diffraction peaks when you heat your sample. This is not about broadening — it is about peak shift. And the physical chain is beautifully simple.

[pause]

[PROFESSOR_T]: Step one — you heat the material. Step two — the lattice expands. Step three — the d-spacings increase. Step four — by Bragg's Law, larger d means you need a smaller angle to satisfy two-d-sine-theta equals lambda. Step five — the peaks shift to lower two-theta. That is it. Heating shifts peaks to the left.

[pause]

[PROFESSOR_T]: Let me give you the quantitative equation. We start by differentiating Bragg's Law. Two-d-sine-theta equals lambda. Lambda is fixed — the X-ray source does not change. So the differential is two times delta-d times sine theta plus two times d times cosine theta times delta-theta equals zero. Rearranging gives delta two-theta equals negative two times delta-d over d times tangent theta.

[pause]

[PROFESSOR_T]: Now we connect delta-d over d to thermal expansion. For a cubic crystal, d-spacing scales directly with lattice parameter a. And the fractional change in a due to heating is alpha sub L times delta T, where alpha sub L is the linear coefficient of thermal expansion and delta T is the temperature change.

[pause]

[PROFESSOR_T]: So we substitute delta-d over d equals alpha sub L times delta T. And we get the thermal peak shift equation. Here is the equation.

[pause]

[PROFESSOR_T]: Delta 2-theta... equals... negative 2... times alpha sub L... times delta T... times tangent theta.

[pause]

[PROFESSOR_T]: Let me break that down.

[pause]

[PROFESSOR_T]: Delta two-theta is the shift in the diffraction angle, in radians. Remember — the result comes out in radians. To convert to degrees, multiply by 180 over pi.

[pause]

[PROFESSOR_T]: The negative sign tells you the direction. Positive delta T means heating. Negative delta two-theta means the peak moves to lower angle — to the left on the diffractogram. This makes physical sense — larger d, smaller angle needed for diffraction.

[pause]

[PROFESSOR_T]: Alpha sub L is the linear coefficient of thermal expansion, in units of inverse Kelvin — K to the minus one. For aluminum, alpha sub L is 23 times 10 to the minus 6 per Kelvin. For copper, it is about 17 times 10 to the minus 6. For iron, about 12 times 10 to the minus 6. For silicon, only about 2.6 times 10 to the minus 6. Ceramics and covalent materials expand less than metals.

[pause]

[PROFESSOR_T]: Delta T is the temperature change in Kelvin.

[pause]

[PROFESSOR_T]: Tangent theta is the tangent of the Bragg angle. Notice that high-angle peaks shift more than low-angle peaks for the same temperature change. This makes sense — tangent theta increases steeply at high angles, so the peak shift effect is magnified.

[pause]

[PROFESSOR_T]: Four real-world examples. First — in-situ high-temperature XRD on steel. As you heat the sample through the austenite transformation temperature, you watch the BCC ferrite peaks shift left and eventually disappear, while FCC austenite peaks appear and grow. The peak positions at each temperature give you the lattice parameter at that temperature, and from that, the thermal expansion coefficient. Second — thermal barrier coatings on turbine blades. The mismatch between thermal expansion of the coating and the substrate creates stresses during thermal cycling. XRD peak shifts at different temperatures measure these stresses directly. Third — electronic packaging. A silicon chip bonded to a copper lead frame. The different thermal expansion coefficients create thermal mismatch stress during soldering. XRD at elevated temperature quantifies the stress state. Fourth — ceramic sintering. During sintering of alumina at 1600 degrees Celsius, the peak positions shift predictably with temperature, but any anomalous shift indicates a phase transformation or chemical reaction.

[pause]

---

### EXAM CORNER — HW6 Q3 / STUDY PROBLEM vi: THERMAL EXPANSION OF ALUMINUM

[PROFESSOR_T]: Now let's work HW6 Question 3, which is also Study Problem six. This is a thermal expansion calculation that is extremely likely to appear on the exam, so pay close attention to every step.

[pause]

[PROFESSOR_T]: Here is the problem. We have aluminum with a linear coefficient of thermal expansion alpha sub L equal to 23 times 10 to the minus 6 per Kelvin. The room temperature lattice parameter is a equals 0.405 nanometers. The X-ray source is copper K-alpha with lambda equals 1.5412 Angstroms, which is 0.15412 nanometers. We heat the aluminum from room temperature, 293 Kelvin, to 800 Kelvin. Find the shift of the 2-2-0 peak.

[pause]

[PROFESSOR_T]: Step one — find the d-spacing of the 2-2-0 planes at room temperature. Using d sub h-k-l equals a divided by the square root of h-squared plus k-squared plus l-squared. For 2-2-0, that is a divided by the square root of 4 plus 4 plus 0, which is a divided by the square root of 8, which is a divided by 2.8284.

[pause]

[PROFESSOR_T]: Plugging in a equals 0.405 nanometers, d sub 2-2-0 equals 0.405 divided by 2.8284, which gives 0.14320 nanometers.

[pause]

[PROFESSOR_T]: Step two — find the Bragg angle theta at room temperature. From Bragg's Law, sine theta equals lambda divided by two times d. Sine theta equals 0.15412 divided by two times 0.14320. That is 0.15412 divided by 0.28640, which gives 0.5382. Therefore theta equals the arc-sine of 0.5382, which is 32.58 degrees. The two-theta position at room temperature is 65.16 degrees.

[pause]

[PROFESSOR_T]: Step three — calculate the temperature change. Delta T equals 800 minus 293, which is 507 Kelvin.

[pause]

[PROFESSOR_T]: Step four — apply the thermal peak shift equation. Delta two-theta in radians equals negative 2 times alpha sub L times delta T times tangent theta.

[pause]

[PROFESSOR_T]: Let me plug in every number. Negative 2, times 23 times 10 to the minus 6, times 507, times tangent of 32.58 degrees. Tangent of 32.58 degrees is 0.6401.

[pause]

[PROFESSOR_T]: Working through the multiplication. Negative 2 times 23 times 10 to the minus 6 is negative 46 times 10 to the minus 6. Times 507 gives negative 0.02332. Times 0.6401 gives negative 0.01493 radians.

[pause]

[PROFESSOR_T]: Step five — convert from radians to degrees. Delta two-theta in degrees equals negative 0.01493 times 180 over pi, which equals negative 0.01493 times 57.296, which gives negative 0.855 degrees. Let us call it negative 0.85 degrees.

[pause]

[PROFESSOR_T]: Step six — interpret the result. The negative sign means the peak shifts to lower two-theta — to the left. The room-temperature two-theta position was 65.16 degrees. Subtract 0.85 degrees, and the new two-theta at 800 Kelvin is approximately 64.31 degrees.

[pause]

[PROFESSOR_T]: Let me state the physical meaning one more time. When you heat aluminum from room temperature to 800 Kelvin, the lattice expands. The 2-2-0 d-spacing increases. The Bragg angle required for diffraction decreases. The 2-2-0 peak shifts from 65.16 degrees two-theta down to approximately 64.31 degrees two-theta — a shift of about 0.85 degrees to the left. On a diffractogram, you would see the peak visibly slide toward lower angle.

[pause]

[PROFESSOR_T]: And here is a sanity check. A shift of 0.85 degrees in two-theta is easily measurable on a modern diffractometer, which typically has angular resolution of 0.01 to 0.02 degrees. So this is a real, measurable effect. High-temperature XRD routinely detects thermal expansion this way.

[pause]

---

## WRAP-UP AND EXAM PREP

[PROFESSOR_T]: Let me pull together everything we covered today into an exam-ready summary.

[pause]

[PROFESSOR_T]: Three equations. Three types of peak information. The Scherrer equation tells you crystallite size from peak width. The strain broadening equation tells you microstrain from peak width. The thermal shift equation tells you lattice expansion from peak position. Peak width gives you microstructure. Peak position gives you lattice parameter and thermal behavior.

[pause]

[PROFESSOR_T]: Here are the top exam traps from this episode. Trap number one — B sub t in the Scherrer equation must be in radians. If the problem gives you FWHM in degrees, convert first. B radians equals B degrees times pi over 180. Forget this and your answer is wrong by a factor of 57.

[pause]

[PROFESSOR_T]: Trap number two — crystallite size from the Scherrer equation is not the same as grain size. The crystallite size is the coherent scattering domain. Grains are usually larger. If the exam asks for grain size, you need microscopy, not Scherrer.

[pause]

[PROFESSOR_T]: Trap number three — thermal expansion shifts peaks to lower two-theta. The sign is negative. If you get a positive shift for heating, check your signs.

[pause]

[PROFESSOR_T]: Trap number four — the thermal shift equation gives results in radians. Do not forget to convert to degrees if the problem asks for the shift in degrees.

[pause]

[PROFESSOR_T]: Trap number five — size broadening and strain broadening have different angular dependences. Size broadening goes as one over cosine theta. Strain broadening goes as tangent theta. The Williamson-Hall plot exploits this difference. If the exam asks you to separate size and strain, you must use Williamson-Hall, not just the Scherrer equation alone.

[pause]

[PROFESSOR_T]: In Episode Seven, we are going to tackle complex crystal structures — perovskites, ordered alloys, and superlattices. We will calculate structure factors for BaTiO3, FePt, and CaF2, and we will see how superstructure reflections reveal atomic ordering. That episode covers HW7 Questions 2 and 3.

[pause]

[PROFESSOR_T]: For now, make sure you can state and use all three equations from today. Practice the radians conversion until it is automatic. Work through the aluminum thermal expansion problem on your own with a fresh piece of paper. If your answer comes out to negative 0.85 degrees, you are ready.

[pause]

[PROFESSOR_T]: This is Professor T. Go study. I will see you in Episode Seven.

[pause]
