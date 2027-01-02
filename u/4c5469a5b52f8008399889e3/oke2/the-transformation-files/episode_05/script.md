---
channel: oke2
series: "The Transformation Files"
episode: 5
title: "Eutectic and Off-Eutectic Solidification — Why Al-4%Cu Has Eutectic In It"
voice: PROFESSOR_T
created: "2026-03-24"
type: script
word_count_target: 4500
---

# Episode 5 Script: Eutectic and Off-Eutectic Solidification

---

## COLD OPEN

[PROFESSOR_T]: "Professor T, I have a question that's been bothering me since the lab."

"Go ahead."

"I have an Al-4%Cu alloy. I looked at the binary Al-Cu phase diagram, and the eutectic point is at 33 wt% copper. My alloy is only 4 percent copper — way to the left of the eutectic. So the eutectic reaction should never happen, right? But I just looked at my as-cast microstructure under the optical microscope, and I can clearly see eutectic constituent in the interdendritic regions. It's right there. How is eutectic showing up in an alloy that should never reach eutectic composition?"

That question, right there, is one of the sharpest questions I have heard in twenty years of teaching this material. Because the student is not wrong. The phase diagram does say the eutectic is at 33% copper. And the alloy IS only 4% copper. On paper, no eutectic should form. And yet — in every real Al-4%Cu casting ever made in the history of metallurgy — you will find eutectic in the interdendritic spaces.

Welcome to Episode 5 of The Transformation Files. I am Professor T. Today we are going to answer that student's question completely and rigorously. And to do it, we need one central tool: the Scheil equation. We are also going to cover eutectic microstructures, eutectic morphologies, hypoeutectic versus hypereutectic solidification, and the three-zone ingot structure. This is Chapter 4 territory, Study List items 4.3.2 and 4.3.3, and the centerpiece is HW7 Question 4.

Let us begin.

---

## PART 1: THE EUTECTIC REACTION — WHAT IT IS AND WHY IT IS SPECIAL

[PROFESSOR_T]: First, let us define the eutectic reaction precisely, because every exam question on this topic starts here.

The eutectic reaction is a specific invariant reaction in a binary phase diagram where a single liquid phase transforms simultaneously and cooperatively into two solid phases at a fixed temperature and a fixed composition. We write it as:

L → α + β

That arrow means the liquid decomposes into alpha phase and beta phase at the same moment, growing together in a cooperative fashion. Simultaneously. Not sequentially. Simultaneously.

Now, why is the eutectic reaction described as "invariant"? This is where the Gibbs Phase Rule becomes essential. The Gibbs Phase Rule states:

F equals C minus P plus 1

Where F is the number of degrees of freedom — meaning how many variables you can change independently while keeping all phases present. C is the number of components — for a binary system, C equals 2. P is the number of phases present. And the "plus 1" instead of "plus 2" is because we are working at constant pressure — atmospheric pressure in most casting scenarios.

At the eutectic point, we have three phases present simultaneously: liquid L, solid alpha, and solid beta. So P equals 3.

F equals 2 minus 3 plus 1 equals zero.

Zero degrees of freedom. That means you cannot change temperature, you cannot change any composition, while keeping all three phases present. The eutectic reaction is thermodynamically pinned. It happens at one specific temperature — the eutectic temperature — and one specific liquid composition — the eutectic composition. This is why we call it invariant.

Let me give you the plain-English analogy. Imagine you are at the triple point of water — that one unique pressure and temperature where ice, liquid water, and water vapor coexist simultaneously. You cannot move up or down in temperature or pressure without losing one of those phases. The eutectic point is the materials science equivalent of the triple point. You have three phases, zero wiggle room.

Now let me give you four real examples of eutectic systems that matter industrially — because the exam will expect you to know these, and knowing them concretely makes all the abstract theory stick.

Example one: The aluminum-silicon system. The eutectic is at 577 degrees Celsius and 12.6 weight percent silicon. This is the foundation of the entire aluminum foundry industry. Alloys like A380, 319, A356 are all based on the Al-Si eutectic system. The eutectic microstructure consists of aluminum-rich alpha phase and silicon particles. The silicon provides wear resistance; the aluminum matrix provides ductility. Because the eutectic composition has such a low melting point relative to pure aluminum — which melts at 660 degrees — these alloys have excellent fluidity for casting complex shapes. Every aluminum engine block, every aluminum wheel casting, exploits this eutectic.

Example two: The aluminum-copper system. The eutectic is at 548.2 degrees Celsius and 33 weight percent copper. The eutectic microstructure consists of alpha-aluminum and the intermetallic compound theta — Al2Cu. This is the system at the center of our episode today. The Al-Cu system is the basis for many high-strength aluminum alloys including the 2000 series.

Example three: The lead-tin system. The eutectic is at 183 degrees Celsius and 61.9 weight percent tin. You know this system as solder. The eutectic composition of Pb-Sn is the lowest melting point in the entire Pb-Sn system, which is exactly why it was used for decades in electronics soldering. You want to join components without melting them, so you want the joining material to melt as low as possible. Fine lamellar eutectic microstructure — alternating layers of lead-rich alpha and tin-rich beta at the micrometer scale.

Example four: The iron-carbon system. The eutectic is at 1148 degrees Celsius and 4.3 weight percent carbon. The product of this eutectic reaction is called ledeburite, and it consists of austenite plus iron carbide — Fe3C, also called cementite — in white iron, or austenite plus graphite in gray iron. The presence or absence of graphite versus carbide is controlled by silicon content and cooling rate. This eutectic is the basis of all cast iron metallurgy — an industry that has existed for over two thousand years.

Four systems. Four different temperature ranges. Four different industrial applications. One reaction: L → α + β at zero degrees of freedom.

---

## PART 2: EUTECTIC MICROSTRUCTURE — LAMELLAE, RODS, AND WHY THEY FORM

[PROFESSOR_T]: Now, what does eutectic microstructure actually look like, and why does it look that way?

When the eutectic reaction proceeds, the two solid phases grow cooperatively from the liquid. Alpha and beta grow together, side by side, because each phase is rejecting the other's preferred solute into the adjacent liquid, and the neighboring phase then picks up that solute. Alpha rejects the B-rich solute; beta is right there to absorb it. Beta rejects the A-rich solute; alpha is right there to absorb it. Short-range lateral diffusion in the thin liquid film between the growing phases drives this cooperative growth.

The resulting microstructure is either lamellar — alternating flat plates — or rod-shaped — one phase forming rods embedded in a matrix of the other. The Jackson-Hunt theory tells us which morphology forms based on the volume fractions of the two phases.

The rule of thumb: when both phases have roughly equal volume fractions — say, between 25% and 75% — lamellar structure tends to form because it minimizes total interfacial area. When one phase has a much smaller volume fraction — below about 25% — it tends to form rods, because a cylinder encloses more volume per unit surface area than a plate when the volume fraction is small. Rods minimize interfacial energy at low volume fractions.

But there is a complication: the crystal structure of each phase matters. Some phases have rough solid-liquid interfaces — these grow easily in any direction, no preferred facets — and we call these non-faceted phases. Other phases have smooth, faceted solid-liquid interfaces — these prefer to grow along specific crystallographic directions — and we call these faceted phases. When both phases are non-faceted, you get regular lamellar or rod structures. When one phase is faceted, you get irregular, often called "anomalous" eutectic structures.

Let me give you four examples of eutectic morphologies.

Example one: Lead-tin eutectic. Both phases — lead-rich alpha and tin-rich beta — have rough, non-faceted solid-liquid interfaces. The volume fractions are comparable. Result: beautiful regular fine lamellar structure. Spacing between lamellae on the order of one to ten micrometers, controlled by the growth rate. This is the textbook eutectic. It is so regular it looks almost crystallographic under the microscope.

Example two: Aluminum-silicon eutectic. Alpha-aluminum has a rough, non-faceted interface. Silicon, however, has the diamond cubic crystal structure and a highly faceted solid-liquid interface — meaning silicon "wants" to grow in specific crystallographic directions and resists growing in others. When silicon tries to grow as a faceted phase in a two-phase eutectic, it forms coarse, flake-like or needle-like plates with a microstructure described as "Chinese script" — an irregular, branching pattern. This is a classic anomalous eutectic. Foundrymen have known for a century that this coarse Si morphology is bad for mechanical properties — the sharp silicon flakes act as crack initiation sites. The solution is modification: adding sodium or strontium to the melt at parts-per-million levels poisons the preferred silicon growth directions, forcing silicon to grow in a fine, fibrous morphology that dramatically improves ductility.

Example three: Iron-carbon gray iron eutectic. Graphite grows in a highly anisotropic, faceted manner — it has a layered hexagonal crystal structure and grows fastest in the basal plane. In gray iron, this produces graphite flakes — flat, irregular flake structures that extend through the austenite matrix. The flake morphology is very detrimental to tensile strength because the flakes act as pre-existing cracks. Treating the melt with magnesium or cerium changes the graphite growth to nodular — spheroidal graphite — giving ductile iron, which has dramatically better mechanical properties.

Example four: Indium-bismuth eutectic. I include this one because it is beautiful. This is a low-melting eutectic alloy that has been used in laboratory demonstrations because it solidifies at around 72 degrees Celsius — hot water temperature. Both phases are metallic with rough interfaces. Under the microscope you can watch the lamellar eutectic grow in real time. The interlamellar spacing coarsens visibly as you decrease the growth rate. This is one of the only eutectic systems where you can directly observe the relationship between growth rate, undercooling, and spacing at the benchtop.

Four morphologies. The underlying physics is always cooperative growth, interfacial energy minimization, and the crystallographic nature of each phase.

---

## PART 3: THE HW7 Q4 PUZZLE — EQUILIBRIUM SAYS NO EUTECTIC. REALITY SAYS YES.

[PROFESSOR_T]: Now we arrive at the heart of this episode.

Let us set up the puzzle precisely. We have Al-4 weight percent copper. I want to walk through what the equilibrium phase diagram predicts, and then contrast it with what actually happens.

Under EQUILIBRIUM solidification, we use the lever rule at every temperature. Equilibrium means: at every temperature during cooling, the solid composition is perfectly homogeneous throughout — meaning solute has had infinite time to redistribute by diffusion back through all the solid that has already formed. This is the textbook assumption. Perfect diffusion everywhere. Lever rule applies at every temperature.

Start with Al-4%Cu at a temperature above the liquidus. We are fully liquid. Cool down. We hit the liquidus line at approximately 648 degrees Celsius. The first solid begins to form. By the lever rule, the first solid is much leaner in copper than the bulk — around 0.68 weight percent copper, because copper partitions preferentially into the liquid. K, the partition coefficient for copper in aluminum, is approximately 0.17. So the solid that forms first has only 17% of the copper concentration that the liquid has at the interface.

Continue cooling under equilibrium. As temperature drops, more solid forms. But — and this is the key assumption — we assume that diffusion in the solid is fast enough that the entire solid continuously re-equilibrates. Every time a new increment of solid forms with higher copper content than the average solid, the copper redistributes uniformly throughout all the solid. The composition of the whole solid tracks the solidus line.

At 548.2 degrees Celsius — the eutectic temperature — what does the lever rule tell us? The alloy at 4% Cu reaches the eutectic temperature before it is fully solidified. But wait — let us check: is the liquid composition ever reaching 33%? Under equilibrium solidification with perfect back-diffusion, the liquid composition does move rightward along the liquidus as temperature drops, but the solid also continuously absorbs copper. By the time the alloy reaches 548.2 degrees, the solid composition has been tracking the solidus — and the calculation shows that the alloy fully solidifies before the liquid composition reaches the eutectic composition of 33%.

In fact, for Al-4%Cu, at equilibrium, the alloy is fully solid just above 548.2°C. The eutectic reaction never occurs. The microstructure would be uniform alpha-aluminum solid solution with theta phase — Al2Cu — precipitated at grain boundaries. No eutectic lamellae. Clean, homogeneous, equilibrium structure.

But you put this in a mold, and you see eutectic. Why?

Because real castings are NOT equilibrium. Not even close.

---

## PART 4: THE SCHEIL EQUATION — THE TOOL FOR NON-EQUILIBRIUM SOLIDIFICATION

[PROFESSOR_T]: Here is the fundamental physical reality that equilibrium solidification ignores.

Diffusion in the solid state is enormously slower than diffusion in the liquid state. In liquid aluminum at 600 degrees Celsius, the diffusivity of copper is on the order of 3 × 10^-9 square meters per second. In solid alpha-aluminum just below the liquidus, the diffusivity of copper is on the order of 10^-13 to 10^-14 square meters per second. That is four to five orders of magnitude slower. One hundred thousand times slower.

In a real casting, the solidification front is moving at speeds that allow essentially no time for copper to diffuse back through the solid that has already formed. The solid freezes in place with whatever composition it had when it formed. It is locked in. The "back-diffusion" that equilibrium solidification assumes? It essentially does not happen.

This is the physical insight behind the Scheil equation. The Scheil equation — derived by Erich Scheil in 1942 — describes solidification under the following three assumptions. I want you to memorize these three assumptions because any exam that asks about the Scheil equation will expect you to state them.

Assumption one: Perfect mixing in the liquid at all times. The liquid is compositionally uniform throughout solidification. This is the easier assumption to accept — liquid diffusivities are high, and convection in real melts helps.

Assumption two: No back-diffusion in the solid. Once a layer of solid forms with a given composition, that composition is frozen. The solid cannot re-equilibrate. Zero diffusion in solid.

Assumption three: Local equilibrium at the solid-liquid interface. At the precise location of the interface, the compositions of the solid and liquid obey the equilibrium phase diagram tie-line. Specifically, C_S divided by C_L equals K — the partition coefficient.

With these three assumptions, you can derive the Scheil equation. The derivation is a mass balance: the solute rejected by each increment of solidifying solid must go entirely into the liquid. I will not derive it from scratch here — that is a Chapter 4 lecture derivation — but the result is:

C_S star equals K times C_0 times open parenthesis 1 minus f_S close parenthesis raised to the power of open parenthesis K minus 1 close parenthesis

Let me define every single symbol with its physical meaning and units, because on an exam you will need to use this equation, and you need to know what you are computing.

C_S star — this is the composition of the solid that is forming right now, at this instant. It is the composition of the newest layer of solid being added to the growing dendrite. Units: weight percent solute. In our case, weight percent copper.

K — this is the partition coefficient, also called the distribution coefficient. It is the ratio of the solute concentration in the solid to the solute concentration in the liquid at the solid-liquid interface, under the local equilibrium assumption. K equals C_S divided by C_L at the interface. For copper in aluminum, K equals 0.17. This is dimensionless. K is less than 1 for most solutes in metals, meaning solute prefers the liquid — the solid is leaner in solute than the liquid it grows from.

C_0 — this is the initial alloy composition. It is the bulk composition of the alloy you started with. Units: weight percent solute. In our problem, C_0 equals 4 weight percent copper.

f_S — this is the fraction solid already formed. It ranges from 0 at the very start of solidification to 1 when solidification is complete. It is dimensionless. At f_S equals 0, no solid has formed yet. At f_S equals 0.9, ninety percent of the volume is solid.

The exponent K minus 1: this is a negative number when K is less than 1 — which it almost always is. K minus 1 for copper in aluminum is 0.17 minus 1 equals negative 0.83. So the factor open parenthesis 1 minus f_S close parenthesis is raised to a negative exponent. As f_S increases — more solid forms — the factor (1 - f_S) gets smaller, and raising a small number to a negative exponent makes it larger. So C_S star increases as solidification proceeds. The later solid is richer in solute than the earlier solid. This makes physical sense: copper is being progressively enriched in the liquid, and each new layer of solid forms in equilibrium with that enriched liquid.

Now, the plain-English version of the Scheil equation: imagine you are building a crystal one layer at a time. Each layer you add has the composition K times whatever the liquid composition currently is. Because K is less than 1, each layer is leaner in copper than the liquid it came from. But the copper you rejected goes into the liquid, making the liquid richer. The next layer forms in equilibrium with this richer liquid, so it is richer than the previous layer. And so on. The early layers are lean; the late layers are rich. The last liquid — the dregs — is the richest of all.

---

## PART 5: THE SCHEIL CALCULATION FOR AL-4%Cu — STEP BY STEP

[PROFESSOR_T]: Now let us work through the numbers. This is the calculation you need for HW7 Q4 and for the exam.

Given: Al-4 weight percent copper. K equals 0.17. C_0 equals 4 weight percent Cu. C_eutectic equals 33 weight percent Cu.

Step one: What is the composition of the FIRST solid to form?

When f_S equals 0 — no solid has formed yet — the Scheil equation gives:

C_S star equals K times C_0 times (1 minus 0) raised to (K minus 1)

(1 minus 0) is 1. One raised to any power is 1. So:

C_S star equals 0.17 times 4 times 1 equals 0.68 weight percent copper.

The very first solid that nucleates has only 0.68% copper, even though the alloy has 4% copper. The solid is leaner. The remaining 3.32% copper that was rejected from that first layer goes into the liquid.

Step two: How does the solid composition evolve as solidification proceeds?

Let us calculate C_S star at several values of f_S:

At f_S equals 0: C_S star equals 0.68 wt% Cu (as calculated above)
At f_S equals 0.5 (halfway through): C_S star equals 0.17 times 4 times (0.5)^(negative 0.83) equals 0.68 times (0.5)^(negative 0.83)

Let me compute (0.5)^(negative 0.83). That equals 1 divided by (0.5)^0.83. (0.5)^0.83 equals approximately 0.56. So 1 divided by 0.56 equals approximately 1.78.

C_S star at f_S equals 0.5 equals 0.68 times 1.78 equals approximately 1.21 wt% Cu.

At f_S equals 0.8: C_S star equals 0.68 times (0.2)^(negative 0.83). (0.2)^0.83 is approximately 0.26. So 1 divided by 0.26 equals approximately 3.85. C_S star equals 0.68 times 3.85 equals approximately 2.62 wt% Cu.

At f_S equals 0.95: C_S star equals 0.68 times (0.05)^(negative 0.83). (0.05)^0.83 is approximately 0.074. So 1 divided by 0.074 equals approximately 13.5. C_S star equals 0.68 times 13.5 equals approximately 9.2 wt% Cu.

Notice the trend. The solid starts at 0.68% copper and rises steeply toward the end of solidification. The dendrite core — the first solid to form — is lean in copper. The dendrite arms — the later solid — are progressively richer.

Step three: When does the LIQUID reach the eutectic composition?

From the Scheil equation derivation, one can show that the liquid composition C_L is related to f_S by:

C_L equals C_0 divided by (1 minus f_S) raised to (1 minus K)

Actually, the more direct way: we want C_L to equal C_eutectic equals 33 wt% Cu.

Using the Scheil mass balance relationship: C_L equals C_0 times (1 minus f_S) raised to (K minus 1)

We set C_L equals 33:

33 equals 4 times (1 minus f_S) raised to (0.17 minus 1)

33 equals 4 times (1 minus f_S) raised to (negative 0.83)

Divide both sides by 4:

8.25 equals (1 minus f_S) raised to (negative 0.83)

Take both sides to the power of (negative 1 divided by 0.83), which is approximately negative 1.205:

(1 minus f_S) equals 8.25 raised to (negative 1.205)

8.25 raised to the 1.205 power: ln(8.25) is approximately 2.11. 2.11 times 1.205 equals approximately 2.54. e^2.54 equals approximately 12.7. So:

(1 minus f_S) equals 1 divided by 12.7 equals approximately 0.079

f_S equals approximately 0.921

So when approximately 92.1% of the alloy has solidified — when only about 7.9% liquid remains — that remaining liquid has reached the eutectic composition of 33 weight percent copper.

Step four: What happens next?

At this point, the remaining 7.9% liquid — now sitting in the interdendritic channels — has composition 33 weight percent copper. It is sitting at 548.2 degrees Celsius. The eutectic reaction triggers:

L → alpha-Al + theta (Al2Cu)

The eutectic reaction consumes all of the remaining interdendritic liquid. The product is a fine eutectic mixture of alpha-aluminum and Al2Cu, located in the interdendritic spaces.

This is why you see eutectic in an Al-4%Cu casting. The bulk alloy is hypoeutectic — nominally 4% copper. But non-equilibrium solidification, described by the Scheil equation, progressively enriches the interdendritic liquid until it reaches eutectic composition. The eutectic is NOT in the wrong place. It is exactly where the Scheil equation predicts: in the last liquid to solidify — the interdendritic channels.

The plain-English analogy: imagine you are making coffee, and you have a filter that only lets 17% of the coffee grounds through into the cup on each pour. You keep pouring water through the same grounds. The first cup is weak. Each successive cup gets stronger. By the time you reach the last few drops, the concentration in the filter is enormous. That is exactly what happens to copper in the interdendritic liquid. The solid filter — the dendrite — only accepts 17% of the copper in the liquid. The copper enriches in the remaining liquid with each pass. Eventually the last liquid is so rich in copper it undergoes the eutectic reaction.

Let me give you four real-world examples where Scheil behavior producing eutectic in sub-eutectic alloys is industrially critical.

Example one: Al-4%Cu in cylinder head castings. These are real automotive components. The interdendritic Al2Cu eutectic that forms via Scheil behavior affects fatigue crack initiation and thermal fatigue life. Engine designers must account for this eutectic constituent in their finite element models of thermal stress. Homogenization heat treatment at 495 to 505 degrees Celsius for 8 to 24 hours can partially dissolve the eutectic and reduce the compositional gradient — but even after homogenization, small pockets of Al2Cu remain unless the treatment is extremely long.

Example two: Al-Si casting alloys in simulation software. Modern casting simulation packages — ProCAST, MAGMAsoft, CALPHAD-based solidification simulators — implement the Scheil equation (or more sophisticated back-diffusion models) to predict the fraction eutectic, the solidification range, and the distribution of interdendritic liquid as a function of position in the casting. A casting engineer designing a complex Al-A380 component will run Scheil simulations to predict where the last liquid is located — because that is where shrinkage porosity forms, and where eutectic is thickest.

Example three: Gray cast iron. Cast iron typically has 2.5 to 3.5 weight percent carbon — which is well below the Fe-C eutectic at 4.3%. But Scheil behavior, combined with the effect of silicon (which raises the effective eutectic carbon content), means that even at 2.5% carbon, significant amounts of graphite-austenite eutectic form in the interdendritic spaces during solidification. Understanding the Scheil-predicted eutectic fraction is essential for predicting graphite distribution and final mechanical properties.

Example four: Bronze castings. Copper-tin alloys with tin contents of 5 to 10 percent — far below the Cu-Sn eutectic at approximately 13.5 percent tin — show significant Cu-Sn eutectic constituent in as-cast microstructure. The partition coefficient for tin in copper is approximately 0.19, very similar to copper in aluminum. The Scheil equation predicts that the last interdendritic liquid reaches eutectic composition even at 5% tin. Long homogenization anneals at 700 to 800 degrees Celsius are required to dissolve this eutectic and produce a more uniform tin distribution before working the bronze.

---

## PART 6: HYPOEUTECTIC AND HYPEREUTECTIC SOLIDIFICATION SEQUENCES

[PROFESSOR_T]: Now let us generalize from Al-4%Cu to the broader topic of hypoeutectic and hypereutectic solidification.

A hypoeutectic alloy has a composition to the LEFT of the eutectic point on the phase diagram. In the Al-Cu system, any alloy with less than 33 weight percent copper is hypoeutectic. Al-4%Cu is hypoeutectic. Al-10%Cu is hypoeutectic.

The solidification sequence for a hypoeutectic alloy is:

1. Cool from liquid into the two-phase region: L + α forms. Primary alpha-aluminum dendrites nucleate and grow. This primary alpha is the bulk of the microstructure.
2. As temperature falls, more alpha forms, and the remaining liquid composition moves rightward along the liquidus toward the eutectic composition.
3. At 548.2°C, the remaining liquid — wherever it is in the casting — reaches 33% copper and undergoes the eutectic reaction: L → α + θ.
4. Final microstructure: primary alpha dendrites, with interdendritic eutectic (fine lamellar α + Al2Cu) filling the spaces between the dendrites.

The more copper you add (still staying left of the eutectic), the more eutectic forms in the final microstructure. At 4% Cu, roughly 5-10% eutectic by Scheil. At 20% Cu, substantially more eutectic.

Now, a hypereutectic alloy has a composition to the RIGHT of the eutectic point. In the Al-Cu system, any alloy with more than 33 weight percent copper is hypereutectic.

The solidification sequence for a hypereutectic alloy is:

1. Cool from liquid: primary theta phase — Al2Cu — nucleates first, forming coarse primary intermetallic particles.
2. The remaining liquid composition moves leftward along the liquidus toward the eutectic composition.
3. At 548.2°C, the remaining liquid reaches the eutectic composition and the eutectic reaction occurs.
4. Final microstructure: coarse primary Al2Cu particles embedded in a matrix of fine eutectic.

Hypereutectic Al-Si alloys are actually used industrially — they appear in high-performance piston alloys where the primary silicon particles provide exceptional wear resistance. Racing engine pistons are often made from hypereutectic Al-Si with 16 to 25% silicon.

Let me give you four examples of each type.

Four hypoeutectic examples:

One — Al-4%Cu investment castings for aerospace structural parts. Primary alpha dendrites with interdendritic eutectic from Scheil. Must be homogenized before aging treatment.

Two — Hypoeutectic gray cast iron at 3.2% carbon. Large fraction of the microstructure is primary austenite dendrites; graphite-austenite eutectic fills interdendritic spaces. The carbon equivalent — CE equals C plus Si/3 — determines whether the alloy is hypo or hyper-eutectic.

Three — Hypoeutectic Pb-Sn solder at 40% tin (left of the 61.9% eutectic). Primary lead-rich alpha solidifies first, then eutectic fills in. This alloy has a mushy zone — it solidifies over a temperature range rather than sharply — which is why 40/60 solder is harder to work with than eutectic solder.

Four — Hypoeutectic Al-Si A356 alloy (7% silicon, below 12.6%). Primary alpha-aluminum dendrites form first. Eutectic fills interdendritic spaces. The eutectic silicon is modified with strontium to give fine fibrous morphology. This is one of the most important structural casting alloys in the world.

Four hypereutectic examples:

One — Hypereutectic Al-Si at 18% silicon (used in pistons). Primary silicon particles nucleate first; they are large, faceted, and hard. Modified with phosphorus additions to refine the primary silicon size. Eutectic matrix fills the rest.

Two — White cast iron at 4.8% carbon. Above the 4.3% eutectic. Primary cementite (Fe3C) forms first — extremely hard and brittle. Eutectic ledeburite fills in. Used for grinding balls and wear plates.

Three — Hypereutectic Pb-Sn at 80% tin. Primary tin-rich beta solidifies first. Eutectic fills in. Not practically useful for joining but important for phase diagram understanding.

Four — Hypereutectic Cu-P braze alloys. Copper-phosphorus brazing alloys can be hypereutectic; primary phases form first and the eutectic provides the liquid for capillary flow. Used for joining copper piping in HVAC systems.

---

## PART 7: THREE-ZONE INGOT STRUCTURE

[PROFESSOR_T]: Zooming out from the microscale of Scheil behavior to the macroscale of an entire casting, we encounter the classic three-zone structure of a solidified ingot.

When you pour a liquid metal into a mold and it solidifies, the result is not a structurally uniform solid. The solidification history is different at the mold wall versus the center of the casting, and this produces three distinct structural zones visible to the naked eye on a macroetched cross-section. These three zones are: the chill zone, the columnar zone, and the equiaxed zone.

Zone one: The chill zone. This is the outermost layer, directly in contact with the mold wall. When liquid metal contacts the cold mold surface, there is an enormous local heat extraction rate. The metal is severely undercooled near the wall. Many nuclei form simultaneously — both heterogeneous nucleation on the mold wall itself and possibly on oxide inclusions or other particles. Because so many nuclei form simultaneously in a thin layer, you get a very fine equiaxed grain structure at the surface. The grains are small, randomly oriented, and equiaxed. Thickness is typically a few millimeters to about a centimeter, depending on mold material and pour temperature.

Zone two: The columnar zone. Behind the chill layer, the temperature gradient in the solidifying metal is high and directed — pointing inward from the mold wall toward the center of the casting. Heat flows outward toward the wall. Grains that happen to be oriented with their fastest growth direction aligned with the heat flow direction — for FCC metals like aluminum, this is the <100> direction — grow faster than their neighbors and eventually "overgrow" and eliminate the misoriented grains. This competitive grain selection produces a columnar structure: long, elongated grains growing parallel to the heat flow direction, pointing inward from the mold surface. In the columnar zone, the thermal gradient G is high and the solidification velocity V is moderate. Properties are anisotropic in the columnar zone — the material is stiffer and stronger in the growth direction, weaker transverse to it.

Zone three: The equiaxed zone. At the center of the casting, the thermal gradient eventually drops to a low value, and the undercooling ahead of the advancing columnar front can become sufficient to nucleate new grains ahead of the front — a process called equiaxed nucleation. These new grains grow in all directions since there is no strong directional gradient to impose a preferred growth direction. The result is a central region of randomly oriented equiaxed grains. The transition from columnar to equiaxed is called the columnar-to-equiaxed transition, or CET, and it is controlled by the ratio of the thermal gradient G to the solidification rate V. Low G/V favors equiaxed; high G/V favors columnar.

Let me give you four real examples of how engineers manipulate the three-zone structure.

Example one: Steel ingots for rolling. A classical steel ingot shows all three zones clearly: thin chill layer, large columnar zone (often dominating the cross-section), small equiaxed center. The columnar grains run from the surface inward and meet at the center. The centerline is the last place to solidify, and it contains the highest concentration of rejected solute — this is macrosegregation. In large steel ingots, this centerline enrichment in carbon, sulfur, and phosphorus can cause centerline cracking and embrittlement in the final rolled product.

Example two: Aluminum direct-chill casting with grain refiners. In commercial aluminum semi-fabrication, grain refiners — typically Al-Ti-B master alloys — are added to the melt. The titanium diboride particles act as potent heterogeneous nucleation sites. This greatly increases the density of equiaxed nuclei ahead of the solidification front, promoting a much larger equiaxed zone at the expense of the columnar zone. The result is a more isotropic, more uniform billet with fewer segregation defects and better workability.

Example three: Nickel superalloy single crystal blades. This example shows what happens when you INTENTIONALLY control the three-zone structure to an extreme. For the highest-performance turbine blades, you want zero grain boundaries — because grain boundaries are the weakest link at high temperature. The process involves a spiral grain selector that allows only one grain — one crystal — to survive competitive growth in the columnar zone. The result is a perfectly single-crystal blade with the <001> direction aligned with the blade axis. These components require elaborate directional solidification furnaces. One single-crystal turbine blade can be worth $10,000 to $50,000. For intermediate performance, directionally solidified blades — also called DS blades — have a columnar structure with all columns aligned, eliminating transverse grain boundaries.

Example four: Continuous casting of steel slabs. In continuous casting — which produces the vast majority of steel in the world — the mold is water-cooled copper. Electromagnetic stirring and mold oscillation are used to control the CET location. Engineers deliberately promote a large columnar zone in thin slabs for certain applications — particularly high-quality electrical steel, where grain alignment is desired — but promote a more equiaxed center in structural steel to reduce centerline segregation. The columnar-to-equiaxed transition is actively managed as a quality control variable.

---

## PART 8: EXAM CORNER — HW7 Q4 MODEL ANSWER

[PROFESSOR_T]: All right. Let us put it together for the exam. Here is HW7 Question 4, and here is the model answer — the full, rigorous explanation that earns full marks.

The question: "The microstructure of a cast Al-4%Cu alloy shows eutectic constituent, while the binary equilibrium phase diagram states that the eutectic is at 33 wt% Cu. Explain why this off-eutectic alloy shows eutectic."

The model answer has four parts.

Part A — What equilibrium predicts:

Under equilibrium solidification, the lever rule applies at every temperature. For Al-4%Cu, the alloy falls in the hypoeutectic region (left of the 33% eutectic). Cooling from the liquidus, primary alpha-aluminum forms and the remaining liquid composition moves rightward along the liquidus. Under equilibrium conditions — assuming infinite solid-state diffusion — the solid continuously re-equilibrates by back-diffusion, and the alloy reaches the eutectic temperature with the last liquid at the eutectic composition of 33% Cu. However, for Al-4%Cu, this last-liquid fraction under equilibrium is essentially zero — the alloy is fully solidified before the eutectic temperature is reached. Therefore, equilibrium solidification predicts no eutectic microstructure in Al-4%Cu.

Part B — Why reality differs:

In real castings, solid-state diffusivity is orders of magnitude lower than liquid-state diffusivity. For copper in aluminum: D_S is approximately 10^-13 m^2/s versus D_L approximately 3 × 10^-9 m^2/s. The back-diffusion assumed by the lever rule cannot occur during casting. Each increment of solid that forms retains its composition — it is kinetically frozen.

Part C — The Scheil equation describes the actual behavior:

Under the Scheil assumptions — perfect liquid mixing, no solid back-diffusion, local equilibrium at the interface — the composition of the solid forming at fraction solid f_S is:

C_S* = K × C_0 × (1 - f_S)^(K-1)

Where K = 0.17 (partition coefficient for Cu in Al), C_0 = 4 wt% Cu, f_S = fraction solid.

The liquid composition continuously enriches in copper as solidification proceeds, following the liquidus line. The last liquid to solidify — trapped in the interdendritic channels — reaches the eutectic composition of 33 wt% Cu when approximately 92% of the alloy has solidified (f_S ≈ 0.92).

Part D — The eutectic reaction and final microstructure:

When the interdendritic liquid reaches 33 wt% Cu at 548.2°C, the eutectic reaction triggers:

L → α-Al + θ (Al2Cu)

The fine eutectic mixture of alpha-aluminum and Al2Cu forms in the interdendritic regions. The final microstructure consists of: cored alpha-aluminum dendrites (copper-lean cores, copper-rich outer layers — this is microsegregation or coring) surrounded by fine interdendritic eutectic of α-Al and Al2Cu.

Conclusion: The eutectic is present not because the bulk alloy composition is near the eutectic, but because non-equilibrium solidification — captured by the Scheil equation — enriches the interdendritic liquid to the eutectic composition regardless of the bulk composition.

This is the answer. Four parts. Equilibrium prediction → why it fails → Scheil equation with all terms defined → final microstructure. Any exam that asks this question will reward you for hitting all four parts.

---

## SUMMARY

[PROFESSOR_T]: Let us close with the five things to carry out of this episode.

One: The eutectic reaction is L → α + β, invariant at F = C - P + 1 = 2 - 3 + 1 = 0. It occurs at one specific temperature and one specific composition. The four canonical systems: Al-Si (577°C, 12.6% Si), Al-Cu (548.2°C, 33% Cu), Pb-Sn (183°C, 61.9% Sn), Fe-C (1148°C, 4.3% C).

Two: The Scheil equation is C_S* = K × C_0 × (1 - f_S)^(K-1). It applies when there is perfect liquid mixing and no solid back-diffusion. The early solid is lean in solute. The late solid is rich. The interdendritic liquid is enriched toward the eutectic.

Three: Even hypoeutectic alloys like Al-4%Cu will show eutectic in as-cast microstructure under real (non-equilibrium) solidification conditions. This is not an error in the phase diagram. The phase diagram is correct for equilibrium. The Scheil equation is correct for real castings.

Four: Eutectic morphology — lamellar versus rod — is controlled by volume fraction (roughly) and the faceted or non-faceted nature of each phase. Al-Si gives anomalous eutectic because Si is faceted; modification with Sr or Na gives fine fibrous Si.

Five: Ingot structure has three zones. Chill zone at the wall — fine equiaxed, rapid quench. Columnar zone — competitive growth, directional grains. Equiaxed center — low gradient, random nucleation. Engineers control the CET using thermal gradients, solidification rate, and grain refiners.

That is Episode 5. The Scheil equation is your engine for explaining why real castings behave differently from what the phase diagram predicts. Master it and you will be able to explain half the microstructural phenomena in Chapter 4.

---

## FURTHER READING

[PROFESSOR_T]: For further reading, Chapter 4 of Porter, Easterling, and Sherif covers the Scheil equation and eutectic solidification rigorously. For eutectic morphologies at deeper level, Kurz and Fisher's "Fundamentals of Solidification" Chapter 4 is the standard reference. ASM Handbook Volume 15, "Casting," contains an excellent practical treatment of eutectic and off-eutectic alloy behavior in industrial casting processes. Flemings' "Solidification Processing" from 1974 remains the canonical treatment of the Scheil equation derivation. And for the Fe-C eutectic specifically, "Cast Iron Metallurgy" by Stefanescu is outstanding.

---

## OUTRO

[PROFESSOR_T]: You have been listening to The Transformation Files — the study guide podcast for MEMS 1063 Exam 2. I am Professor T. Episode 6 will cover nucleation theory: homogeneous versus heterogeneous, the critical radius, and the role of undercooling. Until then, keep thinking about why the phase diagram tells you what is possible at equilibrium, and the Scheil equation tells you what actually happens in real life. Those two things together are the whole subject.

See you in Episode 6.
