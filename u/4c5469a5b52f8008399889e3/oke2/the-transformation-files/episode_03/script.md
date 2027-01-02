---
channel: oke2
series: The Transformation Files
episode_number: 3
title: "The Partition Coefficient — How Solute Gets Trapped"
persona: Professor T
target_runtime_min: 25
word_count_target: 3500+
created: 2026-03-24
---

# Script: Episode 3 — The Partition Coefficient — How Solute Gets Trapped

---

## COLD OPEN

[PROFESSOR_T]: Picture yourself standing on a frozen lake in January. That ice beneath your feet — if you melted it and tested it — would be purer water than the ocean water it came from. You already know this intuitively if you've ever made ice cubes from tap water and noticed the faint white cloudiness in the center. The dissolved minerals in the water didn't want to enter the solid phase. They got pushed out. They got rejected.

[PROFESSOR_T]: Now here's the question that separates a materials scientist from everyone else: by exactly how much? Not "a little purer" or "a lot purer" — but precisely, quantitatively, how much purer is the solid than the liquid it came from at the moment of freezing?

[PROFESSOR_T]: Materials scientists have a number for that. It's called the partition coefficient, and it's written as the letter K. And K is not just an interesting curiosity. K governs the purity of every silicon chip in your phone. K determines the compositional banding in every aluminum casting. K is the reason steel billets crack at their centerline. K is the reason engineers spend millions of dollars designing nickel superalloy turbine blades with exquisite care about which elements go where.

[PROFESSOR_T]: Welcome to The Transformation Files. I'm Professor T. This is Episode 3: The Partition Coefficient — How Solute Gets Trapped. We're working through MEMS 1063, Chapter 4, and today we're building the conceptual and mathematical foundation for the entire non-equilibrium solidification story. By the end of this episode, you will be able to define K, derive it directly from a binary phase diagram, distinguish microsegregation from macrosegregation, and walk through HW7 Question 2 step by step. Let's go.

---

## SECTION 1: WHAT IS THE PARTITION COEFFICIENT?

[PROFESSOR_T]: Let's start with the definition. The partition coefficient K is defined as:

K equals C-sub-S divided by C-sub-L.

[PROFESSOR_T]: Technically: K = C_S / C_L. C_S is the concentration of solute in the solid at the interface. C_L is the concentration of solute in the liquid at the interface. Both are measured at the same location — the solid–liquid interface — and at the same moment in time.

[PROFESSOR_T]: Now, the plain-English version: K tells you the ratio of how concentrated the solute is in the solid versus the liquid, right at the freezing front, right now. It's a ratio. It's dimensionless. And it's evaluated under what we call local equilibrium — meaning we assume that even though the bulk casting is solidifying in a non-equilibrium way, the two phases right at the interface are in equilibrium with each other, obeying the phase diagram.

[PROFESSOR_T]: Let me say that again because it's subtle and important. The rest of the solid might be compositionally graded and out of equilibrium. But at the interface itself — that infinitesimally thin plane where liquid touches solid — we assume equilibrium. That's the local equilibrium assumption. It's the reason we can use phase diagrams to get K even during non-equilibrium processing.

[PROFESSOR_T]: Now let's think about what the value of K tells you.

[PROFESSOR_T]: Case one: K is less than 1. This means C_S is less than C_L. The solid has less solute than the liquid at the interface. The solute prefers to be in the liquid. It gets pushed ahead of the solidification front. As solidification proceeds, the liquid in front of the interface gets enriched in solute. The solid that forms is depleted. Classic example: copper in aluminum. K for copper in aluminum is approximately 0.17. The solid aluminum that first forms has only about 17% of the copper concentration of the liquid it came from. Most of the copper stays in the liquid.

[PROFESSOR_T]: Case two: K equals 1. The solid and liquid have the same composition at the interface. There's no preference. No partitioning. No segregation. This is the ideal case that never quite exists in real alloys, but it's the reference point.

[PROFESSOR_T]: Case three: K is greater than 1. The solid is enriched relative to the liquid. The solute prefers the solid phase. It gets swept into the solid and depleted from the liquid. This is less common for typical engineering solutes but it does occur — for example, chromium in iron has K slightly above 1 at certain compositions.

[PROFESSOR_T]: The analogy I want you to hold onto: imagine you're running a nightclub with a velvet rope. K is the ratio of how hard it is to get into the solid versus the liquid. If K is 0.17, the solid is a very exclusive club — only 17% as many solute atoms get in compared to the liquid. If K is 1, the bouncer doesn't care — everyone gets in equally. If K is greater than 1, the solid is actually preferentially admitting solute atoms — it's got a VIP list for solute.

---

## SECTION 2: FOUR REAL-WORLD EXAMPLES OF K IN ACTION

[PROFESSOR_T]: I promised you four real-world examples and I always deliver. Let's go through them, because these are the kinds of examples that show up on exams and in your career.

[PROFESSOR_T]: Example one: Zone refining of silicon. This is arguably one of the most important industrial applications of the partition coefficient ever developed, and it earned a place in materials science history. In silicon, the partition coefficient for boron is approximately 0.8 — close to 1 but less than 1. For phosphorus, K is approximately 0.35. For most metallic impurities in silicon, K is even smaller — often in the range of 0.01 to 0.001.

[PROFESSOR_T]: The technique is called zone refining, invented by William Pfann at Bell Labs in 1952. Here's how it works. You take a rod of silicon. You melt a narrow zone — a thin disk of liquid — and slowly pass that zone from one end of the rod to the other. As the zone moves, it's like a snowplow for impurities. Because K is less than 1, every time the zone solidifies behind it, the solid it leaves is purer than the liquid was. The impurities stay in the liquid zone and keep traveling toward the end of the rod. You pass the zone dozens of times. The impurities pile up at one end. You cut that end off and discard it. What's left can reach 99.9999999% purity — that's nine nines — in silicon for semiconductor devices. The entire microelectronics revolution depends on this concept. And the concept is K.

[PROFESSOR_T]: Example two: Aluminum-copper alloys. Specifically Al-4 weight percent Cu, which is close to the composition of 2024 aluminum alloy, one of the most widely used aerospace structural alloys. K for copper in aluminum is approximately 0.17. This is a strongly partitioning system.

[PROFESSOR_T]: When an Al-4%Cu casting begins to solidify, the very first solid that forms has a copper content of K times C_0 — that's 0.17 times 4 percent — which equals only 0.68 weight percent copper. The first solid is dramatically depleted in copper. As solidification continues, the remaining liquid gets progressively enriched in copper. The last liquid to solidify, right between the dendrite arms, can approach the eutectic composition of 33 weight percent copper. We go from 0.68% in the first solid to 33% in the last — that's a factor of nearly 50 variation in composition within a single microstructure. You can literally see this under an optical microscope. It shows up as banding, called coring, in the etched microstructure.

[PROFESSOR_T]: Example three: Steel in continuous casting. This is an industrial process that produces hundreds of millions of tons of steel per year. K for carbon in delta-iron — the high-temperature body-centered cubic phase — is approximately 0.19. K for manganese is approximately 0.77. K for sulfur is approximately 0.05 — sulfur is extremely strongly partitioned to the liquid.

[PROFESSOR_T]: Because carbon and sulfur have K well below 1, they concentrate in the last liquid to solidify — which is the center of the continuously cast billet, where the liquid pool persists longest. This is called centerline segregation. The billet center becomes enriched in carbon and sulfur. In high-strength steels — the kind used in pipelines and structural applications — this centerline segregation is a source of centerline cracking during subsequent rolling and forming. It's a major engineering problem. Understanding K is fundamental to designing processes that mitigate it.

[PROFESSOR_T]: Example four: Single-crystal nickel superalloy turbine blades. These are the blades in jet engines that operate at temperatures above the melting point of aluminum, in a highly oxidizing, high-stress environment. They're made from complex alloys with 10 or more elements. K values in nickel superalloys are carefully engineered. Rhenium — which is one of the most expensive alloying elements — has K approximately 0.6 in these alloys. Tungsten has K approximately 0.7. Tantalum has K approximately 0.88.

[PROFESSOR_T]: The directional solidification process used to grow these blades as single crystals means that all these elements with K not equal to 1 will segregate across the width of the dendrite arms during solidification. The resulting compositional gradients affect the local mechanical properties, oxidation resistance, and creep behavior of the blade. Engineers run detailed solidification models, input these K values, and design the alloy composition and casting process to minimize the segregation. The difference between a blade that survives 25,000 hours of service and one that fails in 5,000 hours can come down to controlling K.

---

## SECTION 3: DERIVING K FROM THE BINARY PHASE DIAGRAM

[PROFESSOR_T]: Now I'm going to show you where K comes from mathematically. This is the heart of HW7 Q2, so pay close attention. We're going to derive K from the geometry of a binary phase diagram with straight liquidus and solidus lines.

[PROFESSOR_T]: Let's set up the diagram. We have a binary alloy system: component A on the left side, component B on the right. The horizontal axis is composition — let's call it C, in weight percent of B, going from 0 on the left to 100 on the right. The vertical axis is temperature, going up.

[PROFESSOR_T]: At the far left, at composition C = 0, we have the melting point of pure A. Call it T_m. This is the starting point for both the liquidus and the solidus. In a system with straight-line liquidus and solidus, both lines start at the same point: (C = 0, T = T_m). They slope downward as we add more B. The liquidus slopes down with slope m_L. The solidus slopes down with slope m_S. They meet again at the eutectic point: (C_e, T_e).

[PROFESSOR_T]: Now here is the key geometric fact. Because the liquidus and solidus are straight lines, and because they both pass through the same point (T_m at C = 0), we can write their equations simply.

[PROFESSOR_T]: The liquidus line: Temperature T equals T_m plus m_L times C. Here, m_L is a negative number — the liquidus slopes downward. So as C increases, T decreases.

[PROFESSOR_T]: The solidus line: Temperature T equals T_m plus m_S times C. Again, m_S is negative, and because the solidus lies below the liquidus for a typical solute-depressing system, the solidus has a steeper negative slope than the liquidus — meaning m_S is more negative than m_L.

[PROFESSOR_T]: Now let me rearrange those two equations to express the equilibrium composition as a function of temperature.

[PROFESSOR_T]: From the liquidus: C_L equals (T minus T_m) divided by m_L. Let me say each symbol aloud. C_L is the equilibrium liquid composition at temperature T, in weight percent. T is the current temperature in Kelvin or Celsius. T_m is the melting point of pure A in the same units. m_L is the slope of the liquidus line in units of degrees per weight percent. Because m_L is negative and T is less than T_m, the quantity (T minus T_m) is negative, and divided by m_L (also negative) gives a positive composition. Good — that makes sense.

[PROFESSOR_T]: From the solidus: C_S equals (T minus T_m) divided by m_S. Same story — C_S is the equilibrium solid composition at temperature T in weight percent. m_S is the slope of the solidus in degrees per weight percent.

[PROFESSOR_T]: Now we compute K. K equals C_S divided by C_L. Let's substitute:

K equals [(T minus T_m) divided by m_S] divided by [(T minus T_m) divided by m_L].

[PROFESSOR_T]: The factor (T minus T_m) appears in both numerator and denominator — it cancels out. What remains is:

K equals m_L divided by m_S.

[PROFESSOR_T]: That is the beautiful result. For a phase diagram with straight liquidus and solidus lines both passing through T_m at C = 0:

K equals m_L divided by m_S.

[PROFESSOR_T]: The partition coefficient is simply the ratio of the slope of the liquidus to the slope of the solidus. Both slopes are negative numbers. If the solidus has a steeper slope (more negative, larger magnitude), then |m_L| is smaller than |m_S|, so K = m_L / m_S is a number between 0 and 1. Which makes sense — a steeper solidus relative to the liquidus means the solidus composition at any temperature is less than the liquidus composition.

[PROFESSOR_T]: The analogy: if you and a friend both start at the same point on a hill (T_m at C = 0) and walk downhill at different rates — your friend walks steeply (solidus) and you walk gently (liquidus) — then at any given elevation (temperature T), your friend has walked less horizontal distance (lower C_S) and you have walked more (higher C_L). The ratio of your distances is K = m_L / m_S. K less than 1 because your friend went steeper.

[PROFESSOR_T]: There is also a direct geometric reading approach that doesn't require algebra, and this is what you'll do in a homework or exam problem where you're given a diagram with specific values. At temperature T in the two-phase solid-plus-liquid region, you draw a horizontal tie line. The tie line intersects the solidus at C_alpha — the equilibrium solid composition. It intersects the liquidus at C_l — the equilibrium liquid composition. Then:

K equals C_alpha divided by C_l.

[PROFESSOR_T]: That's it. Read C_alpha off the solidus. Read C_l off the liquidus. Divide. That's K at that temperature.

[PROFESSOR_T]: And the important insight: for straight-line diagrams, this ratio is constant at every temperature in the two-phase region. K doesn't change as the temperature changes because the ratio m_L/m_S is fixed. For curved liquidus and solidus lines, K varies with temperature — but the definition K = C_S/C_L always holds.

---

## SECTION 4: MICROSEGREGATION VS MACROSEGREGATION

[PROFESSOR_T]: We've defined K and derived it. Now let's talk about what K causes. There are two categories of compositional non-uniformity that arise from K not equaling 1 during solidification. They operate at completely different length scales. They have different causes and different remedies. You need to be able to distinguish them clearly for Exam 2.

[PROFESSOR_T]: The first category is microsegregation. Micro means small. The length scale of microsegregation is the dendrite arm spacing — which is typically on the order of tens to hundreds of micrometers. That's 10 to 500 microns. You can resolve microsegregation with an optical microscope or an electron microprobe.

[PROFESSOR_T]: Here's the mechanism. When a dendrite grows into the undercooled liquid, the first solid to form — the tip of the dendrite and its trunk — has composition K times C_0, where C_0 is the nominal alloy composition. For Al-4%Cu, K = 0.17, so the first solid has 0.68% Cu. The remaining liquid is enriched. As the dendrite arms thicken, the next solid to form has slightly higher copper — because the liquid it's in equilibrium with is richer in copper. The last solid to form, deep in the interdendritic channels, is the most copper-rich. This creates a radial composition gradient within each dendrite arm: depleted in solute at the core, enriched at the surface. This is called coring.

[PROFESSOR_T]: Coring is microsegregation. The word "coring" comes from the analogy to an apple core — the center of the dendrite is compositionally distinct from the outside, just like the core of an apple is different from the flesh.

[PROFESSOR_T]: The consequence of coring: the alloy has non-uniform mechanical properties, corrosion resistance, and heat treatment response. The interdendritic regions, being enriched in solute, may be at or above the eutectic composition and may contain brittle eutectic phases. The cores are soft and depleted. This heterogeneity is bad for structural applications.

[PROFESSOR_T]: The remedy for microsegregation: homogenization annealing. You heat the casting to a high temperature — just below the eutectic temperature — and hold it there for a long time. The composition gradient drives solid-state diffusion. Over hours to tens of hours, the solute redistributes and the microstructure becomes more uniform. For Al-4%Cu, the homogenization anneal is typically at about 515 degrees Celsius for 8 to 24 hours.

[PROFESSOR_T]: Four examples of microsegregation:

[PROFESSOR_T]: One: Al-4%Cu ingot. Coring visible under optical microscope. Cu-poor dendrite cores at 0.68% Cu, Cu-rich interdendritic regions approaching 33% Cu near the eutectic. Homogenization at 515°C for 8–24 hours restores uniformity.

[PROFESSOR_T]: Two: Bronze (Cu-Sn alloys). K for tin in copper is approximately 0.19. Bronze castings therefore show heavy coring. The dendrite cores are tin-poor and ductile. The interdendritic regions are tin-rich and brittle. This gives bronze castings non-uniform ductility. Long homogenization anneals at 700–800 degrees Celsius are required, which historically made high-quality bronze production an art form.

[PROFESSOR_T]: Three: Nickel superalloy castings. As discussed, K for rhenium, tungsten, and tantalum deviates from 1, creating compositional gradients across dendrite arm spacings of 100–500 microns. These gradients affect the local gamma-prime strengthening phase distribution. Solution heat treatment at temperatures near the solidus — called solutioning — partially homogenizes these gradients.

[PROFESSOR_T]: Four: Steel welds. In the weld fusion zone, solidification occurs rapidly from the weld pool. K for carbon, sulfur, and phosphorus means these elements segregate to the last-to-solidify interdendritic regions. In high-carbon steels, this microsegregation creates locally brittle martensite or carbide-rich zones along the grain boundaries — the source of hydrogen-induced cracking in welded high-strength steels.

[PROFESSOR_T]: Now, the second category: macrosegregation. Macro means large. The length scale of macrosegregation is the casting itself — centimeters to meters. You cannot fix macrosegregation with a homogenization anneal. The diffusion distances are too large. If a billet is one meter across and the center is enriched in carbon, you'd need millions of years of solid-state diffusion to homogenize it. Macrosegregation is essentially permanent unless you remelt or mechanically break it up.

[PROFESSOR_T]: The mechanism of macrosegregation is bulk fluid flow. During solidification, three things move liquid around on the macroscopic scale: one, thermosolutal convection — solute-enriched liquid near the solidification front is often less dense (or more dense, depending on the alloy) and rises or falls due to buoyancy; two, shrinkage-driven flow — most alloys contract when they solidify, so liquid is drawn inward toward the solidifying front, carrying solute with it; three, deformation of the mushy zone — in direct chill casting, mechanical forces can squeeze solute-rich liquid out of the mushy zone.

[PROFESSOR_T]: In each case, the result is that the macroscopic composition varies across the cross-section of the casting. The center may be enriched or depleted in solute depending on the sign of K and the dominant flow mechanism.

[PROFESSOR_T]: Four examples of macrosegregation:

[PROFESSOR_T]: One: Steel continuous casting centerline segregation. Carbon, sulfur, and phosphorus — all with K well below 1 — concentrate in the last-to-solidify liquid at the billet center. Centerline carbon concentrations can be 1.5 to 2 times the nominal steel composition. This is the primary source of centerline cracking in high-strength line pipe steel. Mitigated by electromagnetic stirring and soft reduction, which mechanically break up the solute-rich zone.

[PROFESSOR_T]: Two: Aluminum direct chill casting inverse segregation. In some aluminum alloys, the outer surface of the billet is enriched in solute — the opposite of what you might expect from a simple K argument. This happens because shrinkage draws solute-rich liquid from the interior toward the already-solidified outer shell. The outer shell solidified first, was depleted in solute, but then solute-rich liquid was pumped back into it from the shrinking interior.

[PROFESSOR_T]: Three: Nickel superalloy "freckles." In directionally solidified nickel superalloy castings, a convective instability can develop in the mushy zone. Solute-rich, low-density liquid becomes buoyantly unstable and rises through the mushy zone in channels, displacing solid dendrites. The result is a channel — a "freckle" — that runs vertically through the casting, enriched in solute and surrounded by abnormal microstructure. Freckles are a rejection criterion for single-crystal turbine blade castings. A single freckle can cause a blade to be scrapped. The conditions for freckle formation depend on alloy composition, withdrawal rate, and — yes — the partition coefficients of the alloying elements.

[PROFESSOR_T]: Four: Bronze cannon macrosegregation. Historical note. Before the advent of modern casting technology, bronze cannons cast as solid cylinders showed severe macrosegregation. The bore — which was drilled out after casting — often intersected the most segregated region, where tin had concentrated at the center due to shrinkage flow. The non-uniform composition led to non-uniform mechanical properties and was associated with catastrophic bore failures. Skilled founders learned through empirical trial and error to manage this — they were unknowingly controlling macrosegregation driven by K.

---

## SECTION 5: EXAM CORNER — HW7 Q2 FULL DERIVATION

[PROFESSOR_T]: All right. Exam Corner. This is where we take everything we've built and apply it to an actual homework problem. HW7 Question 2. Let's walk through it together, step by step, with every detail narrated so you can follow in your head without the diagram in front of you.

[PROFESSOR_T]: The setup: You are given a binary eutectic phase diagram. The two components are A and B. The horizontal axis is composition — weight percent B — going from 0 on the left (pure A) to 100 on the right (pure B). The vertical axis is temperature. The diagram has a eutectic point at some composition C_e and temperature T_e.

[PROFESSOR_T]: The key feature of this particular diagram is that both the liquidus line — the line above which only liquid is stable — and the solidus line — the boundary of the alpha-phase solid region on the left side of the diagram — are straight lines. They are not curved. They are linear.

[PROFESSOR_T]: Both lines start at the same point: T_m on the vertical axis at composition C = 0. That is the melting point of pure A. The liquidus slopes down to the right at slope m_L, reaching the eutectic point at (C_e, T_e). The solidus for the alpha phase also slopes down to the right at slope m_S, reaching the maximum solid solubility of B in A at the eutectic temperature.

[PROFESSOR_T]: The question asks you to derive an expression for the partition coefficient K.

[PROFESSOR_T]: Step one: State the definition. K is defined as C_S divided by C_L. Here, C_S is the equilibrium concentration of B in the solid alpha phase at the solid–liquid interface, and C_L is the equilibrium concentration of B in the liquid at the interface. Both are evaluated at the same temperature T, which lies between T_m and T_e — that is, in the two-phase alpha-plus-liquid region.

[PROFESSOR_T]: Step two: Read the compositions from the diagram. At temperature T, draw a horizontal tie line. This tie line spans the two-phase region. On the left, it intersects the solidus — that intersection point gives us C_alpha, the solidus composition at T. On the right, it intersects the liquidus — that intersection gives us C_l, the liquidus composition at T. These are the equilibrium compositions of the solid and liquid phases at temperature T.

[PROFESSOR_T]: So we can write: K equals C_alpha divided by C_l. Where C_alpha is read from the solidus at temperature T, and C_l is read from the liquidus at temperature T. This is your direct answer from the phase diagram reading.

[PROFESSOR_T]: Step three: Express algebraically using the straight-line geometry. Because both lines are straight and both pass through the point (C = 0, T = T_m), we can write the equation of each line.

[PROFESSOR_T]: The liquidus: T equals T_m plus m_L times C_l. Rearranging for C_l: C_l equals (T minus T_m) divided by m_L.

[PROFESSOR_T]: The solidus: T equals T_m plus m_S times C_alpha. Rearranging for C_alpha: C_alpha equals (T minus T_m) divided by m_S.

[PROFESSOR_T]: Step four: Substitute into K.

K equals C_alpha divided by C_l.

K equals [(T minus T_m) divided by m_S] divided by [(T minus T_m) divided by m_L].

[PROFESSOR_T]: The factor (T minus T_m) cancels from numerator and denominator. We are left with:

K equals m_L divided by m_S.

[PROFESSOR_T]: This is the final algebraic result. The partition coefficient equals the slope of the liquidus divided by the slope of the solidus. For a system where K is less than 1 — which means solute B depresses the melting point more strongly in the solid than in the liquid — m_S is more negative than m_L, so the magnitude of m_S is greater than the magnitude of m_L, and m_L / m_S is a positive number less than 1.

[PROFESSOR_T]: Step five: Physical interpretation. K equals m_L divided by m_S tells us that K is determined entirely by the geometry of the phase diagram. It is a material property — it depends on the specific elements involved and their thermodynamic interaction. It does not depend on the temperature T (for this straight-line diagram). It does not depend on how fast you're solidifying. It is a fixed ratio that characterizes the partitioning preference of the solute between the two phases.

[PROFESSOR_T]: Step six: Sanity check. If the liquidus and solidus have the same slope — m_L equals m_S — then K equals 1. No partitioning. That would mean the two-phase region on the phase diagram is infinitely narrow (or the lines are parallel and coincide). Makes sense. The more the slopes differ — the wider the two-phase region — the further K is from 1, and the more severely the solute partitions.

[PROFESSOR_T]: That is the complete solution to HW7 Q2. Let me give you the three-sentence summary version that you can write on an exam in under a minute:

[PROFESSOR_T]: Define K = C_S/C_L under local equilibrium. At temperature T in the two-phase region, read C_alpha from the solidus and C_l from the liquidus; K = C_alpha/C_l. For straight-line liquidus and solidus through T_m at C = 0, this simplifies to K = m_L/m_S.

---

## SUMMARY

[PROFESSOR_T]: Let's bring it all home. Three major takeaways from today.

[PROFESSOR_T]: One: The partition coefficient K equals C_S divided by C_L. It's the ratio of solute concentration in solid to solute concentration in liquid at the interface, under local equilibrium. K less than 1 means solute prefers liquid — it gets pushed ahead of the solidification front, enriching the remaining liquid and depleting the forming solid. For straight-line phase diagrams, K equals m_L divided by m_S — the slope ratio of the two lines.

[PROFESSOR_T]: Two: Microsegregation happens at the scale of dendrite arm spacings — tens to hundreds of microns. It's called coring. The dendrite core is depleted in solute for K less than 1 — the first solid to form is the poorest in solute. Interdendritic regions are enriched. You fix it with a homogenization anneal. Macrosegregation happens at the scale of the whole casting — centimeters to meters. It's driven by bulk fluid flow and shrinkage. You cannot fix it by annealing. You have to design the process to prevent it.

[PROFESSOR_T]: Three: K is not an abstract number. It's a handle on real engineering problems: semiconductor purity, casting quality, steel defects, turbine blade design. When you know K, you know how the solute will distribute. When you know how the solute will distribute, you can design the process to control it.

---

## FURTHER READING

[PROFESSOR_T]: If you want to go deeper, here are the references I recommend.

[PROFESSOR_T]: Porter, Easterling, and Sherif — Phase Transformations in Metals and Alloys, Third Edition, Chapter 4. This is your textbook. The derivation we did today is in there, along with worked examples. Read it.

[PROFESSOR_T]: Kurz and Fisher — Fundamentals of Solidification. This is the graduate-level treatment. Chapter 2 covers the partition coefficient and the derivation from phase diagram geometry in detail. If you're going to work in solidification processing, you need this book on your shelf.

[PROFESSOR_T]: The original zone refining paper: W.G. Pfann, "Zone Melting," Transactions of the AIME, 1952. Four pages long. Readable. Changed the world. Worth your time.

[PROFESSOR_T]: ASM Handbook Volume 15: Casting. Covers both microsegregation and macrosegregation with industrial examples and micrographs. If you ever work in casting manufacturing, this is your reference.

---

## OUTRO

[PROFESSOR_T]: You now have K in your toolkit. You can define it, derive it, and apply it. You know why the silicon in your phone is nine-nines pure. You know why your Al-Cu casting has compositional banding under the microscope. You know why steel billets crack at the center. You know how to answer HW7 Q2.

[PROFESSOR_T]: Next episode, we're going to take K and build the Scheil equation — the non-equilibrium solidification model that tells you the full composition profile as a function of fraction solidified. If today was "what is K," next episode is "what happens to a casting when we USE K and stop assuming equilibrium in the bulk." It's where the story gets really good.

[PROFESSOR_T]: I'm Professor T. This is The Transformation Files for MEMS 1063. Study hard. Sleep enough. And remember: every time you freeze water, you're doing a solidification experiment with K approximately equal to 0.003 for sodium chloride in ice. The ice rejects almost all the salt. That's physics. That's materials science. That's K.

[PROFESSOR_T]: See you next time.

---
*End of Script — Episode 3*
*Word count target: 3500+ words | Estimated runtime: ~25 min*
