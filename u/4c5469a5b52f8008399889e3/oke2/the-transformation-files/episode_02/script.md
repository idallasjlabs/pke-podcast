---
episode: 2
title: "Solidification Fundamentals — From Liquid to Solid"
series: "The Transformation Files: MEMS 1063 Exam 2 Study Guide"
channel: oke2
persona: Professor T
target_runtime_min: 30
word_count_target: 3500
created: "2026-03-24"
voices:
  host: "George (JBFqnCBsd6RMkjVDRZzb)"
  expert: "Matilda (XrExE9yKIg1WjnnlVkGX)"
---

# Script: Episode 2 — Solidification Fundamentals

---

## COLD OPEN

[PROFESSOR_T]: Picture two crucibles sitting side by side in a furnace. One holds molten aluminum — shiny, lightweight, the metal in your soda can. The other holds molten silicon — the foundation of every computer chip ever made. Both are pure. Both are at their melting points. You cut the power. Both liquids begin to solidify.

[pause]

[PROFESSOR_T]: The aluminum grows like a forest of tiny metallic snowflakes — branching, fractal, three-dimensional dendrites reaching in every direction, their arms splitting and re-splitting until the melt is gone. If you could see it in slow motion, it would look like time-lapse footage of frost forming on a winter window.

[pause]

[PROFESSOR_T]: The silicon grows completely differently. It grows as flat, geometrically perfect crystal faces — smooth planes of atoms stacking onto a surface that looks more like it was cut by a diamond saw than grown from a melt. Semiconductor engineers spend enormous amounts of money and precision engineering to maintain those flat faces. That flatness is not an accident. It is a thermodynamic necessity.

[pause]

[PROFESSOR_T]: Here is the question you should be asking: both are pure metals. Both are solidifying. Why do they look so radically different?

[pause]

[PROFESSOR_T]: The answer fits in a single ratio. Divide the entropy of fusion by the gas constant. For aluminum, you get 1.37. For silicon, you get 3.31. That number — called the Jackson alpha factor — predicts everything about the morphology. Below about two, you get rough interfaces, dendritic growth, equiaxed grains. Above about two, you get smooth, faceted interfaces, crystal faces.

[pause]

[PROFESSOR_T]: Today we are going to derive that ratio from first principles, apply it to four materials, derive the heat balance equation at a moving solidification front, and work through two homework problems — HW7 Question 3 and HW7 Question 5 — completely and from scratch. By the end of this episode, you will be able to pick up any material, look up two numbers, and tell me exactly what its solidification microstructure will look like. Let's begin.

---

## SECTION 1: INTRODUCING THE THERMODYNAMIC SETUP

[PROFESSOR_T]: Welcome to The Transformation Files, Episode 2: Solidification Fundamentals — From Liquid to Solid. I am Professor T, and today we are working through Chapter 4 of your Porter and Easterling text. This is Exam 2 material. These concepts will appear on your exam, and today we are going to make sure you own them.

[pause]

[PROFESSOR_T]: Before we jump into entropy, let me set the physical scene. When a liquid solidifies, atoms that were moving freely in the melt must organize themselves onto a crystal lattice. That process releases energy — the latent heat of fusion. And it changes the entropy of the system — because the ordered crystal has less entropy than the disordered liquid.

[pause]

[PROFESSOR_T]: Now, where exactly does the liquid become solid? At the solid-liquid interface. That interface is a few atoms thick. And the character of that interface — whether it is rough and disordered or smooth and ordered — determines everything about how the solid grows: the shape, the speed, the morphology of the final microstructure.

[pause]

[PROFESSOR_T]: So our first job is to quantify the entropy change at that interface. That brings us to the entropy of solidification.

---

## SECTION 2: ENTROPY OF FUSION

[PROFESSOR_T]: Let me give you the technical definition first, and then the plain-English version.

[pause]

[PROFESSOR_T]: Technically: the entropy of fusion, written delta S sub f, is the change in entropy per mole when a substance transitions from liquid to solid at the equilibrium melting temperature. Its units are joules per mole per kelvin — J divided by mol times K.

[pause]

[PROFESSOR_T]: Plain English: it measures how much the system "becomes more ordered" when it solidifies. Big delta S f means the liquid was very disordered relative to the solid — a lot of entropy is destroyed in the solidification event. Small delta S f means the liquid and solid were already fairly similar in their disorder — not much changes.

[pause]

[PROFESSOR_T]: Now, how do we calculate it? We use the condition of thermodynamic equilibrium at the melting point. At the melting temperature T sub m, the solid and liquid are in equilibrium. That means the Gibbs free energy change for solidification is exactly zero.

[pause]

[PROFESSOR_T]: Recall from your thermodynamics: delta G equals delta H minus T times delta S. At equilibrium, delta G equals zero. So we can write:

[pause]

[PROFESSOR_T]: Zero equals delta H minus T sub m times delta S sub f.

[pause]

[PROFESSOR_T]: Solving for delta S sub f: delta S sub f equals delta H divided by T sub m. And delta H for solidification is the latent heat of fusion, L sub f — the enthalpy released per mole when the liquid becomes solid. So:

[pause]

[PROFESSOR_T]: Delta S sub f equals L sub f divided by T sub m. [pause] Write that down. Delta S sub f equals L sub f over T sub m. Units: L sub f in joules per mole, T sub m in kelvin, so delta S sub f in joules per mole per kelvin. That is Equation 1 for today.

---

## SECTION 3: RICHARD'S RULE

[PROFESSOR_T]: Now I want to introduce a powerful empirical observation called Richard's Rule. It says this: for simple metals — metals with close-packed structures, meaning FCC, BCC, or HCP — the entropy of fusion is approximately equal to the gas constant R.

[pause]

[PROFESSOR_T]: R equals 8.314 joules per mole per kelvin. That is a number you must have memorized by exam day.

[pause]

[PROFESSOR_T]: Why does Richard's Rule hold? Technical version: simple metallic melts have only translational disorder — the atoms are not networked, not covalently bonded, not polymeric. When they melt, they lose positional order but not much else. That level of disorder corresponds to roughly R of entropy.

[pause]

[PROFESSOR_T]: Plain English: simple metals are not that different as liquids compared to solids. The atoms in solid aluminum and liquid aluminum are both "blob-like" — no directionality, no network, no complex bonding. So the entropy jump on solidification is modest, roughly R.

[pause]

[PROFESSOR_T]: Silicon, on the other hand, is covalently bonded. In the solid, those tetrahedral sp3 bonds are highly directional and highly ordered. In the liquid, that bond network largely breaks down. So melting silicon destroys a lot more order than melting aluminum — and the entropy of fusion is much larger than R.

[pause]

[PROFESSOR_T]: This tells us something important: delta S sub f divided by R is a measure of how "non-metallic" a material's bonding is. And that ratio has a name: the Jackson alpha factor.

---

## SECTION 4: THE JACKSON ALPHA FACTOR

[PROFESSOR_T]: The Jackson alpha factor is defined as: alpha equals delta S sub f divided by R. [pause] That is Equation 2. Alpha equals delta S sub f divided by R. Dimensionless — no units.

[pause]

[PROFESSOR_T]: Technically: alpha is the ratio of the entropy cost of creating an ordered interface to the entropy gain from atomic attachment at that interface. When alpha is small, the thermodynamic cost of having a disordered, rough interface is low — and the interface prefers to be rough. When alpha is large, the system strongly prefers an ordered, flat interface to minimize entropy.

[pause]

[PROFESSOR_T]: Plain English: alpha tells us whether the solid-liquid interface "wants" to be rough and bumpy — easy for atoms to attach anywhere — or smooth and flat — atoms can only attach at specific steps and kinks.

[pause]

[PROFESSOR_T]: The critical threshold is alpha approximately equal to 2. Below 2: rough interface. Above 2: faceted interface.

[pause]

[PROFESSOR_T]: And here is what rough versus faceted means for the microstructure you see in real materials.

[pause]

[PROFESSOR_T]: A rough interface means atoms can attach at essentially any site on the interface surface. Growth is isotropic — equally easy in all directions. The result is dendritic microstructures: branching, fractal, snowflake-like crystals growing in all directions. This is what you see in cast aluminum, cast steel, cast nickel superalloys — almost all industrial metal castings.

[pause]

[PROFESSOR_T]: A faceted interface means atoms can only attach at specific atomic steps and ledges on the interface. Growth is anisotropic — dramatically different rates in different crystallographic directions. The result is crystal faces — smooth, flat planes. You get geometric shapes: octahedra, cubes, prisms. This is what you see in silicon crystal growth, in bismuth home-grown crystals, in ice, in diamond.

[pause]

[PROFESSOR_T]: Let me give you four real-world examples for each, because I want these cases burned into your memory.

[pause]

[PROFESSOR_T]: Example one for rough interfaces: aluminum castings. Alpha equals 1.37 for aluminum — well below 2. Every automotive engine block, every aerospace forging, every aluminum wheel starts as a casting where aluminum dendrites are growing simultaneously from hundreds of nucleation sites, their arms reaching out, eventually impinging on each other to form the grain structure. The dendritic morphology directly controls the mechanical properties. Coarser dendrites, weaker part. Finer dendrites, stronger part.

[pause]

[PROFESSOR_T]: Example two for rough interfaces: copper. Alpha for copper is around 1.15 — also well below 2. When you cast copper tubing or electrical wire stock, you get the same dendritic solidification, which is why copper has those characteristic grain structures visible in metallographic sections.

[pause]

[PROFESSOR_T]: Example three for rough interfaces: iron and steel. Iron's alpha is about 1.25. The solidification of steel in a continuous casting mold forms a dendritic solidified shell that grows inward from the cooled mold walls. Engineers control the dendrite arm spacing — called DAS — to control microsegregation and mechanical properties.

[pause]

[PROFESSOR_T]: Example four for rough interfaces: nickel superalloys used in turbine blades. Even in directional solidification, nickel's alpha is low enough that the interface is rough and growth is dendritic. Engineers use the directionality of thermal gradients — not the interface faceting — to control grain orientation.

[pause]

[PROFESSOR_T]: Now let me give you four examples for faceted interfaces — alpha greater than 2.

[pause]

[PROFESSOR_T]: Example one for faceted interfaces: silicon. Alpha equals 3.31. In Czochralski crystal growth — the dominant process for making semiconductor wafers — silicon grows with flat {111} and {100} crystal faces. The interface is atomically flat. This is not a problem to be engineered around; it is a thermodynamic guarantee from silicon's high alpha value. The flatness of the growth interface is what allows engineers to grow single-crystal silicon ingots up to 300 millimeters in diameter and one meter long with essentially no grain boundaries.

[pause]

[PROFESSOR_T]: Example two for faceted interfaces: bismuth. Alpha equals 2.5 — borderline faceted. Bismuth forms what are called hopper crystals: beautiful stepped cubic structures where the corners and edges grow faster than the face centers, leaving hollow, staircase-like faces. You can literally grow these crystals at home by melting bismuth (melting point 271 degrees Celsius) on a hot plate and letting it cool slowly. They have been used in thermometers, fusible alloys for fire sprinkler systems, and as lead replacement in some pharmaceutical applications.

[pause]

[PROFESSOR_T]: Example three for faceted interfaces: gallium. Alpha equals 2.2 — borderline. Gallium is remarkable because it melts at 29.8 degrees Celsius — right around body temperature. If you hold a piece of solid gallium in your gloved hand, it melts. And when it resolidifies, it forms unusual faceted droplets with a strong tendency to grow as flat-faced crystals. Gallium alloys are used in liquid metal electronics, stretchable circuits, and thermal interface materials precisely because you can cycle them through their melting point under mild conditions.

[pause]

[PROFESSOR_T]: Example four for faceted interfaces: germanium. Alpha is around 3.2, similar to silicon. Germanium also grows with faceted interfaces in the Czochralski process. This is historically significant — germanium was the first semiconductor used in transistors (the Bell Labs transistor, 1947) and its faceted crystal growth was a critical enabling technology.

[pause]

[PROFESSOR_T]: So we now have two equations and the conceptual framework. Let me bring them together before we move to the heat balance.

[pause]

[PROFESSOR_T]: Equation 1: Delta S sub f equals L sub f over T sub m.
Equation 2: Alpha equals delta S sub f over R.
Rule: Alpha less than approximately 2 gives rough interface, dendritic growth. Alpha greater than approximately 2 gives faceted interface, crystal faces.

[pause]

[PROFESSOR_T]: These two equations are the core of HW7 Question 3. Let's work through that problem right now, completely.

---

## SECTION 5: HW7 QUESTION 3 — EXAM CORNER

[PROFESSOR_T]: HW7 Question 3 asks you to calculate the entropy of fusion and the Jackson alpha factor for several elements, and then predict whether each will show a rough or faceted solid-liquid interface. Let us work through all four materials in the problem.

[pause]

[PROFESSOR_T]: Starting with aluminum. The given data are: L sub f equals 10,670 joules per mole — that is the molar latent heat. T sub m equals 933 kelvin — that is the melting temperature in kelvin. Note: if they give you Celsius, add 273.15 to convert. Always work in kelvin.

[pause]

[PROFESSOR_T]: Step 1: Calculate delta S sub f for aluminum.

[pause]

[PROFESSOR_T]: Delta S sub f equals L sub f divided by T sub m. Plugging in: 10,670 joules per mole divided by 933 kelvin. Let me do that arithmetic: 10,670 divided by 933. That is approximately 11.4. Units: joules per mole per kelvin. So delta S sub f for aluminum equals 11.4 joules per mole per kelvin.

[pause]

[PROFESSOR_T]: Step 2: Calculate alpha for aluminum.

[pause]

[PROFESSOR_T]: Alpha equals delta S sub f divided by R. Delta S sub f is 11.4, R is 8.314. So alpha equals 11.4 divided by 8.314, which equals 1.37.

[pause]

[PROFESSOR_T]: Step 3: Interpret. Alpha equals 1.37. That is less than 2. Therefore: ROUGH interface. And the predicted solidification morphology is dendritic. Aluminum solidifies dendritically. This is exactly what we observe — every aluminum casting in the world shows dendritic microstructure.

[pause]

[PROFESSOR_T]: Now silicon. Given: L sub f equals 46,440 joules per mole. T sub m equals 1,687 kelvin.

[pause]

[PROFESSOR_T]: Step 1: Delta S sub f equals 46,440 divided by 1,687 equals 27.5 joules per mole per kelvin.

[pause]

[PROFESSOR_T]: Step 2: Alpha equals 27.5 divided by 8.314 equals 3.31.

[pause]

[PROFESSOR_T]: Step 3: Interpret. Alpha equals 3.31. That is greater than 2. Therefore: FACETED interface. Silicon grows as geometrically flat crystal faces. This is exactly what enables the semiconductor industry — Czochralski growth of flat silicon wafers is only possible because silicon's interface is thermodynamically required to be flat.

[pause]

[PROFESSOR_T]: Notice the contrast: aluminum at 11.4 joules per mole per kelvin — close to R at 8.314. Silicon at 27.5 joules per mole per kelvin — more than three times R. This is the quantitative expression of the difference between a simple close-packed metal and a covalently bonded semiconductor.

[pause]

[PROFESSOR_T]: Now let's do bismuth. Given: L sub f equals 11,300 joules per mole. T sub m equals 544 kelvin. Note that 544 kelvin is 271 degrees Celsius — bismuth has a relatively low melting point for a metal.

[pause]

[PROFESSOR_T]: Step 1: Delta S sub f equals 11,300 divided by 544 equals 20.8 joules per mole per kelvin.

[pause]

[PROFESSOR_T]: Step 2: Alpha equals 20.8 divided by 8.314 equals 2.50.

[pause]

[PROFESSOR_T]: Step 3: Interpret. Alpha equals 2.50. That is greater than 2, but only marginally. This puts bismuth in the borderline faceted regime. In practice, bismuth shows faceted behavior — the hopper crystals I described earlier — but the distinction between rough and faceted is less sharp at these borderline alpha values. On your exam, if alpha equals 2.5, say "borderline faceted" and mention the tendency toward hopper or stepped crystal growth.

[pause]

[PROFESSOR_T]: Finally, gallium. Given: L sub f equals 5,590 joules per mole. T sub m equals 303 kelvin. That is 29.85 degrees Celsius — gallium melts just above room temperature.

[pause]

[PROFESSOR_T]: Step 1: Delta S sub f equals 5,590 divided by 303 equals 18.4 joules per mole per kelvin.

[pause]

[PROFESSOR_T]: Step 2: Alpha equals 18.4 divided by 8.314 equals 2.21.

[pause]

[PROFESSOR_T]: Step 3: Interpret. Alpha equals 2.21. Just barely above 2. This is borderline faceted. Gallium shows some faceting tendency, particularly in its unusual droplet morphology, but the interface behavior is not as cleanly faceted as silicon or germanium.

[pause]

[PROFESSOR_T]: Let me read you the complete results table for HW7 Q3. This table is your answer.

[pause]

[PROFESSOR_T]: Aluminum: L sub f = 10,670 J/mol. T sub m = 933 K. Delta S sub f = 11.4 J/mol·K. Alpha = 1.37. Interface: ROUGH. Morphology: Dendritic.

[pause]

[PROFESSOR_T]: Silicon: L sub f = 46,440 J/mol. T sub m = 1,687 K. Delta S sub f = 27.5 J/mol·K. Alpha = 3.31. Interface: FACETED. Morphology: Flat crystal faces.

[pause]

[PROFESSOR_T]: Bismuth: L sub f = 11,300 J/mol. T sub m = 544 K. Delta S sub f = 20.8 J/mol·K. Alpha = 2.50. Interface: Borderline FACETED. Morphology: Hopper crystals.

[pause]

[PROFESSOR_T]: Gallium: L sub f = 5,590 J/mol. T sub m = 303 K. Delta S sub f = 18.4 J/mol·K. Alpha = 2.21. Interface: Borderline faceted. Morphology: Unusual faceted droplets.

[pause]

[PROFESSOR_T]: Before we move on, let me flag three exam traps in this type of problem. Trap number one: unit mismatch on L sub f. In HW7 Q3, L sub f is given in joules per mole — that is what you need for entropy calculations. But in HW7 Q5, L sub f is given in joules per kilogram — that is what goes into the heat balance equation. Do not mix these. The units tell you which formula you are using.

[pause]

[PROFESSOR_T]: Trap number two: make sure T sub m is in kelvin, not Celsius. If the problem gives you the melting point as 660 degrees Celsius for aluminum, you must convert: 660 plus 273 equals 933 kelvin. Always kelvin.

[pause]

[PROFESSOR_T]: Trap number three: the threshold alpha of 2 is approximate. If you get an alpha of 1.95 or 2.05, you are in a grey zone. On an exam, say "borderline" and explain your reasoning. If you get 1.37 or 3.31, the answer is unambiguous.

[pause]

[PROFESSOR_T]: That is HW7 Q3. Now let's build the heat balance equation for the solidification front and then work through HW7 Q5.

---

## SECTION 6: HEAT BALANCE AT THE SOLIDIFICATION FRONT

[PROFESSOR_T]: When the solid-liquid interface moves forward into the liquid at velocity v, it releases latent heat at the interface. That heat has to go somewhere. In a typical casting, the solid is cooler than the interface, so heat flows backward through the solid — away from the interface and toward the cold mold wall. The temperature gradient in the solid is what drives that heat flux.

[pause]

[PROFESSOR_T]: Let me write the physical statement as an equation. The rate of heat conducted away through the solid equals the rate of heat generated by the moving interface. This is a steady-state energy balance at the interface.

[pause]

[PROFESSOR_T]: Equation 3: K sub S times dT over dx equals rho times L sub f times v. [pause] Let me read every symbol, unit, and physical meaning before we combine them.

[pause]

[PROFESSOR_T]: K sub S: the thermal conductivity of the solid. Units are watts per meter per kelvin, written W divided by m times K. Physical meaning: how readily the solid conducts heat. High K sub S means heat moves quickly through the solid. For aluminum, K sub S is about 225 W per m per K — aluminum is an excellent thermal conductor. That is why aluminum heatsinks work so well.

[pause]

[PROFESSOR_T]: dT over dx: the temperature gradient in the solid at the solid-liquid interface. Units are kelvin per meter, or equivalently degrees Celsius per meter. Physical meaning: how steeply the temperature rises as you move from the interface back into the bulk solid. This is what drives Fourier's law of heat conduction — heat flows from hot to cold, and the steeper the gradient, the faster it flows. Note that in a solidifying system, temperature increases as you move away from the interface into the solid, because the cold mold wall is at the back. So dT over dx is positive — temperature increases moving away from the interface.

[pause]

[PROFESSOR_T]: Rho: the density of the material. Units are kilograms per cubic meter, kg per m cubed. Physical meaning: how much mass is packed into each cubic meter of material. For aluminum, rho equals 2,700 kg per m cubed.

[pause]

[PROFESSOR_T]: L sub f: the latent heat of fusion per unit mass. Important — in this equation, L sub f is in joules per kilogram, not joules per mole. We switched units from the entropy calculation. Units: J per kg. Physical meaning: how much energy is released per kilogram of aluminum when it solidifies. For aluminum, L sub f equals 398,000 joules per kilogram.

[pause]

[PROFESSOR_T]: v: the velocity of the solidification front. Units are meters per second, m per s. Physical meaning: how fast the interface advances into the liquid. If v equals 0.001 meters per second, the interface moves 1 millimeter every second.

[pause]

[PROFESSOR_T]: Now let us put the equation together. K sub S times dT over dx equals rho times L sub f times v. Let's check the units. Left side: W per m per K times K per m — that simplifies to W per m squared. Right side: kg per m cubed times J per kg times m per s — that simplifies to J per m squared per second, which equals W per m squared. Units balance. Good.

[pause]

[PROFESSOR_T]: Rearranging for the temperature gradient: dT over dx equals rho times L sub f times v, all divided by K sub S. [pause] That is Equation 3, solved for the temperature gradient. Write it: dT over dx equals rho L sub f v over K sub S.

[pause]

[PROFESSOR_T]: Physical intuition: the right side is the heat generated per unit area per unit time — rho L sub f v — divided by the thermal conductivity. Higher density, higher latent heat, or faster interface velocity means more heat to remove per second, which requires a steeper gradient in the solid. Higher thermal conductivity means each degree of gradient removes more heat, so you need less gradient to carry the same heat flux.

[pause]

[PROFESSOR_T]: Let me give you four real-world examples of how this heat balance plays out in actual solidification processes. I want you to see that the temperature gradient G equals dT over dx is a process design variable — engineers set it deliberately.

[pause]

[PROFESSOR_T]: Example one: sand casting. Sand is an excellent thermal insulator. When molten aluminum is poured into a sand mold, heat is removed slowly. The temperature gradient G in the solidifying shell is typically 0.1 to 1 kelvin per millimeter. Low gradient, slow solidification velocity. The result: coarse dendrite arm spacing, maybe 100 to 500 micrometers. Coarser microstructure means more microsegregation and lower mechanical properties compared to finer-microstructure alternatives. Sand casting is cheap but not the highest-performance option.

[pause]

[PROFESSOR_T]: Example two: directional solidification of single-crystal nickel superalloy turbine blades. Here engineers use a heated radiation baffle to impose a steep, controlled temperature gradient G of 5 to 10 kelvin per millimeter in the solidifying casting. Combined with a withdrawal rate that sets the solidification velocity, the process produces either directionally solidified columnar grains or, with a grain selector, a single crystal with no grain boundaries at all. Single-crystal turbine blades can operate at higher temperatures because there are no grain boundaries to creep. The gradient G is the controlled variable in this process.

[pause]

[PROFESSOR_T]: Example three: laser powder bed fusion — this is metal additive manufacturing, what most people call 3D printing with metal. The laser melts a small pool of metal powder, which then solidifies as the laser moves on. The temperature gradients at the edge of that melt pool are extraordinary — estimated at 10 to the 4th up to 10 to the 6th kelvin per millimeter. These are three to six orders of magnitude larger than sand casting. The result: extremely fine solidification microstructure, sub-micron cell sizes in some alloys, and highly non-equilibrium compositions. This is why additive manufactured metals have unique properties compared to cast or wrought equivalents.

[pause]

[PROFESSOR_T]: Example four: continuous casting of steel. The heat balance at the surface of the continuous cast strand is critical for quality control. If the temperature gradient at the solidified shell is too low, the shell is thin and may rupture — you get what the industry calls a "breakout," which is molten steel pouring onto the casting floor. Engineers target G of roughly 1 to 5 kelvin per millimeter at the mold exit to maintain adequate shell thickness. Shell thickness after a given length of mold travel follows from the integral of this heat balance.

[pause]

[PROFESSOR_T]: That is the conceptual and physical foundation of Equation 3. Now let's use it to solve HW7 Question 5.

---

## SECTION 7: HW7 QUESTION 5 — EXAM CORNER

[PROFESSOR_T]: HW7 Question 5 says: "Estimate the temperature gradient that needs to be maintained within solid aluminum so that a planar solidification front moves into liquid aluminum maintained at its melting point at a velocity of 0.001 meters per second."

[pause]

[PROFESSOR_T]: Let us list every given quantity and assign it to the correct symbol and units.

[pause]

[PROFESSOR_T]: K sub S: thermal conductivity of solid aluminum. Given or from tables: 225 watts per meter per kelvin. Some sources give 220 — your textbook may differ by a few percent. Use whatever value your problem statement provides. Here we use 225.

[pause]

[PROFESSOR_T]: Rho: density of aluminum. 2,700 kilograms per cubic meter. That is a standard material property you should recognize.

[pause]

[PROFESSOR_T]: L sub f: latent heat of aluminum per kilogram. 398,000 joules per kilogram. Note: this is the gravimetric latent heat, not the molar latent heat. These are different quantities. The molar latent heat was 10,670 joules per mole. The gravimetric latent heat is 398,000 joules per kilogram. They are consistent — divide 398,000 by 1000 grams per mole times 26.98 grams per mole and you recover approximately the same energy per mole — but the units matter for which equation you are using.

[pause]

[PROFESSOR_T]: v: solidification front velocity. 0.001 meters per second. That is 1 millimeter per second — a reasonable velocity for controlled laboratory solidification experiments.

[pause]

[PROFESSOR_T]: Now apply Equation 3: dT over dx equals rho times L sub f times v, all divided by K sub S.

[pause]

[PROFESSOR_T]: Numerator: rho times L sub f times v. That is 2,700 kilograms per m cubed, times 398,000 joules per kilogram, times 0.001 meters per second.

[pause]

[PROFESSOR_T]: Let me do this step by step. First: 2,700 times 398,000. Let me break this down: 2,700 times 400,000 equals 1,080,000,000. Subtract 2,700 times 2,000 which is 5,400,000. So 2,700 times 398,000 equals 1,080,000,000 minus 5,400,000 equals 1,074,600,000. Units at this point: kilograms per m cubed times joules per kilogram equals joules per m cubed, but we have not yet multiplied by velocity.

[pause]

[PROFESSOR_T]: Now multiply by v equals 0.001 meters per second. 1,074,600,000 times 0.001 equals 1,074,600. Units: joules per m cubed times meters per second equals joules per m squared per second equals watts per m squared.

[pause]

[PROFESSOR_T]: Denominator: K sub S equals 225 watts per meter per kelvin.

[pause]

[PROFESSOR_T]: dT over dx equals 1,074,600 watts per m squared divided by 225 watts per meter per kelvin. Units: watts per m squared divided by watts per m per K equals K per m. Good — the answer is in kelvin per meter, which is exactly what we want for a temperature gradient.

[pause]

[PROFESSOR_T]: Numerically: 1,074,600 divided by 225. Let me compute: 225 times 4,000 equals 900,000. 1,074,600 minus 900,000 equals 174,600. 225 times 700 equals 157,500. 174,600 minus 157,500 equals 17,100. 225 times 76 equals 17,100. So 4,000 plus 700 plus 76 equals 4,776.

[pause]

[PROFESSOR_T]: dT over dx equals 4,776 kelvin per meter. [pause] That is your answer. Round to 4,780 K per m, or equivalently, 4.78 K per millimeter.

[pause]

[PROFESSOR_T]: Let me say that in physical terms so you feel what this number means. For every millimeter you travel into the solid away from the interface, the temperature must be higher by approximately 4.78 degrees Celsius. If you are standing at the interface at 660 degrees Celsius — the melting point of aluminum — and you walk one millimeter into the solid, the temperature is 660 plus 4.78, which is 664.78 degrees Celsius. Walk another millimeter: 669.6 degrees Celsius. This gradient persists back into the solid for the entire thickness of the solidified material.

[pause]

[PROFESSOR_T]: Plain English analogy: it is like a conveyor belt of heat. The interface is continuously generating latent heat as atoms lock onto the crystal. The temperature gradient in the solid is the "slope" of the ramp that this heat slides down on its way to the cold mold wall. If the ramp is too shallow — gradient too small — heat backs up and the interface temperature rises above the melting point, stalling solidification. The gradient must be steep enough that heat flows away exactly as fast as the interface generates it.

[pause]

[PROFESSOR_T]: One more physical check: 4.78 K per millimeter is in the range of laboratory directional solidification experiments and controlled casting. Compare to our real-world examples: sand casting at 0.1–1 K/mm (our gradient is higher, corresponding to a faster-than-sand-casting solidification velocity), and directional solidification turbine blades at 5–10 K/mm (we are just below that range). The number makes physical sense. Always sanity-check your answers against the real-world examples in your head.

[pause]

[PROFESSOR_T]: Let me also state what the problem is NOT asking. The problem says the liquid is at its melting point — no undercooling in the liquid. This means all the heat removal happens through the solid. If there were undercooling in the liquid, some latent heat would be conducted into the liquid as well, and the heat balance would be modified. For this problem, that complication is absent. The full heat removal is through the solid gradient.

[pause]

[PROFESSOR_T]: That is HW7 Q5, fully worked, with units, physical meaning, and a sanity check.

---

## SECTION 8: SUMMARY AND KEY TAKEAWAYS

[PROFESSOR_T]: Let me summarize everything we covered today. You have three equations and one rule.

[pause]

[PROFESSOR_T]: Equation 1: Delta S sub f equals L sub f divided by T sub m. Units: J per mol per K. This is how you calculate the entropy of solidification from latent heat and melting temperature.

[pause]

[PROFESSOR_T]: Equation 2: Alpha equals delta S sub f divided by R. Dimensionless. This is the Jackson alpha factor — the number that predicts interface roughness.

[pause]

[PROFESSOR_T]: Rule: alpha less than approximately 2 gives a rough interface and dendritic growth. Alpha greater than approximately 2 gives a faceted interface and crystal faces.

[pause]

[PROFESSOR_T]: Equation 3: dT over dx equals rho times L sub f times v, divided by K sub S. Units: K per m. This is the heat balance at the solidification front that tells you how steep the temperature gradient must be in the solid to sustain a given front velocity.

[pause]

[PROFESSOR_T]: And Richard's Rule: for simple metals, delta S sub f is approximately equal to R, giving alpha approximately 1. This is why most metals have rough interfaces and solidify dendritically.

[pause]

[PROFESSOR_T]: The four materials from HW7 Q3: aluminum at alpha equals 1.37, rough, dendritic. Silicon at alpha equals 3.31, faceted, flat faces. Bismuth at alpha equals 2.50, borderline faceted, hopper crystals. Gallium at alpha equals 2.21, borderline faceted, unusual droplet morphology.

[pause]

[PROFESSOR_T]: The answer to HW7 Q5: temperature gradient for aluminum solidifying at 0.001 meters per second is approximately 4,776 kelvin per meter, or 4.78 K per mm.

[pause]

[PROFESSOR_T]: The three exam traps: unit mismatch on L sub f — joules per mole for entropy, joules per kilogram for heat balance. Temperature in kelvin, not Celsius. And borderline alpha values require nuanced answers.

---

## SECTION 9: FURTHER READING

[PROFESSOR_T]: If you want to go deeper — and I encourage it if you are interested in materials processing — here are your resources.

[pause]

[PROFESSOR_T]: For the authoritative academic treatment of solidification morphology and the Jackson model: Kurz and Fisher, "Fundamentals of Solidification," Fourth Edition, Chapters 1 and 2. This is the classic research-level text in the field. If you want to understand where the Jackson alpha derivation comes from — the statistical mechanics behind it — that is where you go.

[pause]

[PROFESSOR_T]: For your coursework: Porter, Easterling, and Sheratt, "Phase Transformations in Metals and Alloys," Chapter 4. That is the primary text for your course and directly maps to what I covered today.

[pause]

[PROFESSOR_T]: For industrial context: ASM Handbook Volume 15, Casting. This is where working engineers look up solidification parameters for specific alloys — including thermal conductivity, density, latent heat, and temperature gradient data for hundreds of alloys.

[pause]

[PROFESSOR_T]: For free online interactive learning: DoITPoMS at the University of Cambridge has a Solidification Teaching and Learning Package. The URL is www.doitpoms.ac.uk slash tlplib slash solidification slash index dot php. I will include this in the show notes, but please verify it is still active — URLs change. [FLAG UNVERIFIED]

[pause]

[PROFESSOR_T]: For video lectures: search YouTube for "NPTEL phase transformations solidification." NPTEL — the National Programme on Technology Enhanced Learning — has an excellent free lecture series on phase transformations that covers solidification in depth. The lectures are by Indian Institute of Technology professors and are excellent for exam preparation.

[pause]

[PROFESSOR_T]: And finally — grow some bismuth crystals. Seriously. You can buy bismuth metal online, melt it in a steel can on a hot plate, let a crust form on top, then carefully pour out the remaining liquid. Bismuth hopper crystals form on the inside of that crust. They are geometrically beautiful, they are a direct consequence of alpha equals 2.5, and once you have grown them with your own hands, you will never forget the Jackson alpha factor. That is my challenge to you.

---

## OUTRO

[PROFESSOR_T]: This is Professor T, wrapping up Episode 2 of The Transformation Files. We covered solidification fundamentals: entropy of fusion, Richard's Rule, the Jackson alpha factor, rough versus faceted interfaces, and the heat balance at the solidification front. You can now solve HW7 Q3 and HW7 Q5 from scratch, explain the physics behind them, and connect the math to real manufacturing processes from sand castings to semiconductor wafers to turbine blades.

[pause]

[PROFESSOR_T]: In Episode 3, we go deeper into solidification morphology — specifically nucleation theory. Why does a liquid metal need to be cooled below its melting point before it solidifies? What determines how many grains you get? We will derive the critical nucleus size and the nucleation undercooling, and work through the next set of homework problems.

[pause]

[PROFESSOR_T]: Until then: practice the calculations. Check your units every single time. And remember — alpha less than 2, rough interface. Alpha greater than 2, faceted. That single comparison predicts the microstructure of every material that has ever solidified. Good luck on Exam 2.

[pause]

[END OF EPISODE]
