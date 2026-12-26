---
topic: "Interfaces — The Boundaries That Define Materials"
episode: 1
channel: oke2
series: "The Transformation Files"
feed: the-transformation-files
chapter: "3"
speakers:
  host: "PROFESSOR_T"
word_count: 4800
estimated_duration_minutes: 35
created: "2026-03-24"
---

# Script: Episode 1 — Interfaces — The Boundaries That Define Materials

---

## COLD OPEN

[PROFESSOR_T]: Welcome to The Transformation Files. I'm Professor T, and today we are opening with a puzzle.

[PROFESSOR_T]: Picture two aluminum alloys. Both are Al-4 weight percent copper. Both are heat treated — solution treated, quenched, aged. But the first one is aged just slightly, only a few minutes at 130 degrees Celsius. The second one is aged for weeks at 200 degrees Celsius. The first alloy is dramatically stronger. And here is the kicker: the strengthening precipitates in the first alloy are so small and so diffuse that you cannot even see them clearly in a transmission electron microscope unless you know exactly what to look for. The second alloy has large, clearly visible particles of the equilibrium phase — aluminum two copper, or theta — scattered everywhere.

[PROFESSOR_T]: Why is the first alloy stronger? The precipitates are smaller. There is less of them by volume. By almost every intuitive metric, you would expect the second alloy to win. But it does not. And the reason — the deep reason — is the interface.

[PROFESSOR_T]: In the first alloy, the precipitates are called Guinier-Preston zones. GP zones. Flat copper-rich discs, only a few atomic planes thick, lying on the {1,0,0} planes of the aluminum matrix. They are coherent. Every atom on the precipitate side of the boundary lines up perfectly with an atom on the matrix side. No disruption. No disorder. The interface itself is nearly invisible crystallographically. But that coherency comes with a cost — elastic strain — and that strain field is what interacts with moving dislocations and produces the strength.

[PROFESSOR_T]: In the second alloy, the equilibrium theta phase has grown large. It has its own crystal structure. The interface between theta and the aluminum matrix is incoherent. Disordered. High energy. A moving dislocation reaches the particle, finds an incoherent boundary, loops around it by the Orowan mechanism, and moves on. The barrier per unit volume is far lower.

[PROFESSOR_T]: The interface type — coherent, semi-coherent, or incoherent — determines the energy of the boundary, which determines how hard the phase is to nucleate, which determines when it appears in the precipitation sequence, which determines the mechanical properties of your alloy. That is what this episode is about.

[PROFESSOR_T]: Let us get into it.

[pause]

---

## LEARNING OBJECTIVES

[PROFESSOR_T]: Before we dive in, let me tell you exactly what you will be able to do by the end of this episode. There are five objectives, and they build on each other.

[PROFESSOR_T]: One: you will be able to define coherent, semi-coherent, and incoherent interfaces and tell them apart by lattice registry — what happens to the crystal planes as you cross the boundary.

[PROFESSOR_T]: Two: you will be able to explain how interfacial energy — the energy per unit area of the boundary — varies across these three types and why. Not just memorize numbers, but explain the physics behind why coherent interfaces are low energy and incoherent interfaces are high energy.

[PROFESSOR_T]: Three: you will be able to apply Ostwald's Rule of Stages to explain why metastable phases nucleate before stable phases. This is the key to understanding the entire precipitation sequence in Al-Cu and nickel superalloys.

[PROFESSOR_T]: Four: you will be able to explain why coherent precipitates eventually lose coherency as they grow — why they transition to semi-coherent interfaces — and connect that to the concept of a critical radius.

[PROFESSOR_T]: And five: you will be able to work through all three parts of HW7 Question 1 from scratch. That is twelve points. We will go through every part, every sentence of the answer, and connect it back to the physics.

[PROFESSOR_T]: Let us start at the beginning.

[pause]

---

## PART 1: COHERENT INTERFACES

[PROFESSOR_T]: The first interface type is the coherent interface.

[PROFESSOR_T]: Here is the rigorous definition: a coherent interface is a boundary between two crystalline phases where every atom on one side of the boundary can be placed in correspondence with an atom on the other side. The crystal planes are continuous across the interface. There is perfect lattice registry. The atomic positions match — or nearly match — across the boundary.

[PROFESSOR_T]: Now let me make sure that lands. Think about it this way: imagine you have two stacks of oranges at a market. One stack is slightly smaller oranges, one stack is slightly larger. If you line them up side by side and every orange in one row is directly adjacent to an orange in the other row, with no gaps and no dislocations in the pattern — that is coherent. The rows are in registry.

[PROFESSOR_T]: Now here is where it gets interesting: what does coherency cost and what does it require?

[PROFESSOR_T]: To maintain that perfect registry when the two phases have different natural lattice parameters, the lattices on one or both sides must be elastically strained. The precipitate is forced to adopt the same in-plane spacing as the matrix, or vice versa. That stores elastic strain energy in the surrounding crystal. The precipitate is, in a sense, squeezed or stretched to fit. That elastic strain energy is the coherency strain energy, and it scales with the volume of the precipitate — proportional to r cubed for a spherical precipitate of radius r.

[PROFESSOR_T]: The interfacial energy for a coherent interface has only one contribution: the chemical contribution. This arises because atoms right at the boundary have some neighbors from the wrong phase — unlike bonds. No structural contribution, because there are no dislocations, no broken symmetry, no disordered region. Coherent interfacial energy is low: roughly 10 to 200 millijoules per square meter.

[PROFESSOR_T]: Let me give you the four canonical examples.

[PROFESSOR_T]: Example one: GP zones in aluminum-copper. Flat copper-rich disc-shaped clusters lying on the {1,0,0} planes of the face-centered cubic aluminum matrix. Formed in the very early stages of aging. The copper atoms simply substitute onto aluminum lattice sites — the structure is continuous. This is the textbook coherent interface.

[PROFESSOR_T]: Example two: gamma-prime precipitates in nickel superalloys. Gamma-prime is the L1-2 ordered phase — nickel-three aluminum or nickel-three titanium. It has the same face-centered cubic lattice as the gamma matrix, just with chemical ordering. The lattice parameter mismatch is deliberately engineered to be below 0.3 percent. The result: perfectly coherent interfaces that persist to large precipitate sizes. This is why nickel superalloys are so strong at high temperature.

[PROFESSOR_T]: Example three: thin alumina films on aluminum metal. In the very early stages of oxidation, the native oxide layer that forms on aluminum is thin enough to be elastically strained into registry with the aluminum substrate. Coherent. As the film thickens, that strain becomes unsustainable and the oxide eventually loses coherency. But in that early stage — coherent.

[PROFESSOR_T]: Example four: martensite lath boundaries in the early stage of martensite formation. The martensite inherits the crystal lattice of the austenite parent phase by a diffusionless shear transformation. At the lath boundary, particularly in the early stage of transformation before significant relaxation, the lattice correspondence is maintained. The habit plane boundary has coherency character.

[PROFESSOR_T]: Let me pause and make sure this lands. Coherent means: perfect registry, elastic strain stored in the surrounding lattice, low interfacial energy because there are no structural defects at the boundary, only chemical unlike-neighbor bonds.

[pause]

---

## PART 2: SEMI-COHERENT INTERFACES

[PROFESSOR_T]: The second type is the semi-coherent interface.

[PROFESSOR_T]: Here is the rigorous definition: a semi-coherent interface is a boundary where partial lattice registry is maintained through the introduction of a periodic network of misfit dislocations. Between the dislocations, the lattice is locally coherent. At the dislocation cores, the registry is broken. The dislocations accommodate the lattice parameter mismatch that can no longer be elastically sustained.

[PROFESSOR_T]: Think about it this way: imagine the same two stacks of oranges — but now the size difference is larger. You try to keep them lined up, but every ten rows or so, you are forced to insert an extra orange on one side to take up the slack. Those extra oranges are your misfit dislocations. Between insertions, the rows are in registry. At the insertions, they are not. That is semi-coherent.

[PROFESSOR_T]: The key quantitative relationship here is the misfit parameter, delta. Delta equals the difference in interplanar spacing d-sub-beta minus d-sub-alpha, divided by d-sub-alpha. It is dimensionless. It tells you the fractional size difference between the two lattices.

[PROFESSOR_T]: When delta is small, the coherent elastic strain is small and the crystal can sustain coherency over large areas. When delta grows — either because the inherent mismatch is large, or because the precipitate has grown to a size where the total elastic strain energy is too large — dislocations nucleate at the interface to relieve that strain. The spacing between those misfit dislocations is D equals b divided by delta, where b is the Burgers vector magnitude of the dislocation.

[PROFESSOR_T]: Now here is where it gets interesting for the interfacial energy. Semi-coherent interfaces have two contributions to their energy. First, the chemical contribution — exactly as in the coherent case, unlike-neighbor bonds at the boundary. Second, the structural contribution — energy stored in the dislocation cores, the strain fields of the dislocations, the broken registry regions. The structural contribution is proportional to the dislocation density, which is one over D, which is delta over b. So higher mismatch means more dislocations, means higher structural energy, means higher total interfacial energy.

[PROFESSOR_T]: Semi-coherent interfacial energies fall in the range of 200 to 500 millijoules per square meter. Higher than coherent. Lower than incoherent.

[PROFESSOR_T]: The four examples.

[PROFESSOR_T]: Example one: theta-prime precipitates in Al-Cu beyond approximately 10 nanometers. As the precipitate grows past the critical radius for coherency loss, the elastic strain energy stored around the coherent precipitate exceeds the cost of introducing misfit dislocations. Dislocations nucleate. The interface transitions to semi-coherent.

[PROFESSOR_T]: Example two: gamma-prime precipitates in nickel superalloys after extended high-temperature aging or when the lattice mismatch is not as tightly controlled. The precipitates coarsen. At large sizes, even the engineered low mismatch cannot be fully accommodated elastically. Misfit dislocations appear. The interface becomes semi-coherent.

[PROFESSOR_T]: Example three: carbide precipitates in tempered martensite. During tempering of quenched steel, carbides precipitate out of the supersaturated martensite. In the early to intermediate stages, the carbides maintain partial registry with the martensite matrix through misfit dislocations — a semi-coherent boundary.

[PROFESSOR_T]: Example four: pearlite colony boundaries. In pearlite, the ferrite and cementite lamellae grow together in a cooperative manner. The boundary between the ferrite and cementite phases in a pearlite colony has a specific crystallographic orientation relationship — the Pitsch-Petch relationship — and the interface has semi-coherent character with structural contributions from the misfit dislocation content along certain planes.

[pause]

---

## PART 3: INCOHERENT INTERFACES

[PROFESSOR_T]: The third type is the incoherent interface.

[PROFESSOR_T]: Rigorous definition: an incoherent interface is a boundary between two phases where there is no crystallographic registry. The atomic planes on one side bear no correspondence to the atomic planes on the other. The boundary is structurally disordered — a region of atomic chaos, if you will — where atoms are packed as best they can in the transition zone but without any systematic lattice relationship.

[PROFESSOR_T]: The plain-English version: think of a brick wall next to a rubble pile. The bricks are ordered. The rubble is disordered. Where they meet, there is no pattern, no correspondence, just a transition zone. That is incoherent.

[PROFESSOR_T]: Incoherent interfaces have the highest energy of the three types: 500 to 1000 millijoules per square meter. Why? Because you have both chemical contributions — even more of them, since atoms at the disordered boundary have many unlike neighbors — and structural contributions from the completely disrupted lattice at the boundary. There is no registry to preserve, so there is no elastic strain in the adjacent crystal. But the boundary region itself is a zone of high disorder and high local strain.

[PROFESSOR_T]: One important consequence: incoherent interfaces are isotropic. Because there is no crystallographic relationship, the interfacial energy does not depend on orientation. Coherent and semi-coherent interfaces, by contrast, are anisotropic — the energy depends strongly on which crystallographic planes are in contact.

[PROFESSOR_T]: The four examples.

[PROFESSOR_T]: Example one: the equilibrium theta phase — aluminum two copper — in an aged Al-Cu alloy. This is the stable phase. It has a body-centered tetragonal crystal structure completely different from the face-centered cubic aluminum matrix. By the time theta forms, the precipitate has grown large enough that any coherency is long gone. The interface is fully incoherent. This is why theta precipitates coarsen rapidly — the high interfacial energy drives Ostwald ripening.

[PROFESSOR_T]: Example two: slag inclusions in steel. These are non-metallic oxide or sulfide particles that form during solidification. They have completely different crystal structures from the iron matrix. The interface is incoherent. These inclusions are actually exploited in free-machining steels — the incoherent boundary makes them easy to fracture and helps break up the chips.

[PROFESSOR_T]: Example three: high-angle grain boundaries in polycrystalline aluminum. When two aluminum grains are misoriented by more than roughly 15 degrees, the grain boundary no longer has any ordered dislocation structure that can accommodate the misorientation. The boundary becomes a disordered, incoherent zone. High grain boundary energy. Easy diffusion pathway.

[PROFESSOR_T]: Example four: graphite flakes in gray cast iron. The graphite has a hexagonal crystal structure; the iron matrix is body-centered cubic or face-centered cubic depending on composition and temperature. The interface between the graphite flake and the iron matrix is fully incoherent. The graphite flakes act as stress concentrators in tension precisely because of this incoherent, sharp interface geometry.

[pause]

---

## PART 4: THE EQUATIONS — READING EVERY SYMBOL ALOUD

[PROFESSOR_T]: Now we need to talk about the mathematics. Do not skip this section. Every symbol means something physical, and understanding what each symbol means is what lets you reconstruct the equations from first principles on an exam rather than trying to remember them by rote.

[PROFESSOR_T]: Equation one: the misfit parameter.

[PROFESSOR_T]: Delta equals open parenthesis d-sub-beta minus d-sub-alpha close parenthesis divided by d-sub-alpha.

[PROFESSOR_T]: Let me define every symbol. Delta — Greek letter delta, lowercase — is the misfit parameter. It is dimensionless. It represents the fractional difference in lattice spacing between the precipitate phase and the matrix phase in the plane of the interface.

[PROFESSOR_T]: d-sub-beta is the interplanar spacing of the beta precipitate phase in the direction perpendicular to the interface. Units: meters, or nanometers, or Angstroms — as long as you are consistent with d-sub-alpha.

[PROFESSOR_T]: d-sub-alpha is the interplanar spacing of the alpha matrix phase in the same direction. Same units as d-sub-beta.

[PROFESSOR_T]: So delta is positive when the precipitate lattice spacing is larger than the matrix. Negative when it is smaller. The sign tells you whether the precipitate is compressed or the matrix is stretched at a coherent interface.

[PROFESSOR_T]: Think about it this way: if you are baking bread and your dough is 5% larger than your baking pan, delta equals 0.05. That is 5 percent misfit. Your bread is going to be compressed to fit the pan — that is coherency strain. If the misfit gets too large, your bread tears — that is coherency loss.

[pause]

[PROFESSOR_T]: Equation two: the misfit dislocation spacing.

[PROFESSOR_T]: D equals b divided by delta.

[PROFESSOR_T]: D — capital D — is the spacing between adjacent misfit dislocations at the semi-coherent interface. Units: meters or nanometers.

[PROFESSOR_T]: b — lowercase b — is the magnitude of the Burgers vector of the misfit dislocation. The Burgers vector is the unit displacement that characterizes an edge dislocation. For face-centered cubic metals, the relevant Burgers vector is typically a/2 times the direction [1,1,0], which has magnitude a times the square root of 2 divided by 2, where a is the lattice parameter. Units: meters or nanometers.

[PROFESSOR_T]: delta is our misfit parameter from equation one.

[PROFESSOR_T]: Now here is where it gets interesting: notice what this equation tells you. If delta is large — high mismatch — then D is small. The dislocations are closely spaced. The interface has a high dislocation density. That means high structural contribution to interfacial energy. Conversely, if delta is very small, D is very large — the dislocations are far apart — and the interface looks more like a coherent one with only occasional dislocations.

[PROFESSOR_T]: Think about it this way: if your dough is 2% too big for the pan, you only need a small cut here and there to make it fit. If your dough is 20% too big, you need cuts every centimeter. More cuts — more dislocations — more energy.

[pause]

[PROFESSOR_T]: Equation three: the interfacial energy of a semi-coherent interface.

[PROFESSOR_T]: Gamma-sub-semi equals gamma-sub-chemical plus gamma-sub-structural.

[PROFESSOR_T]: Gamma — lowercase Greek letter gamma — is the interfacial energy. Units: joules per square meter, or millijoules per square meter.

[PROFESSOR_T]: Gamma-sub-chemical is the chemical contribution to interfacial energy. This exists at all interface types. It arises from the fact that atoms at the boundary have unlike nearest neighbors — bonds that are not their thermodynamic preference. It is always positive. For coherent interfaces, this is the only contribution.

[PROFESSOR_T]: Gamma-sub-structural is the structural contribution. This arises from the elastic strain fields and core energies of the misfit dislocations. It is proportional to the dislocation density, which is 1 over D, which from equation two is delta over b. So gamma-sub-structural scales as delta over b. Higher misfit — more dislocations per unit area — higher structural energy.

[PROFESSOR_T]: The implication is crucial: as a precipitate grows and transitions from coherent to semi-coherent, the interfacial energy jumps up. The system pays a structural energy cost in exchange for relieving the volumetric elastic coherency strain energy.

[pause]

[PROFESSOR_T]: Equation four: the nucleation barrier.

[PROFESSOR_T]: Delta-G-star equals sixteen-thirds times pi times gamma-cubed divided by the quantity delta-G-sub-v squared.

[PROFESSOR_T]: Let me read every symbol.

[PROFESSOR_T]: Delta-G-star is the activation energy for nucleation — the height of the free energy barrier that must be crossed to form a stable nucleus. Units: joules, or electron-volts. This is the key quantity that determines how fast nucleation occurs. Lower delta-G-star means faster nucleation.

[PROFESSOR_T]: The sixteen-thirds pi is a geometric prefactor that comes from assuming a spherical nucleus and integrating the competition between volume free energy gain and surface energy cost. It is a pure number: approximately 16.76.

[PROFESSOR_T]: Gamma — lowercase Greek letter gamma — is the interfacial energy per unit area. Units: joules per square meter. Now pay attention: this term is cubed. The nucleation barrier scales as the CUBE of the interfacial energy. This is not a linear relationship. If you can halve gamma — say by forming a coherent interface instead of an incoherent one — you reduce the nucleation barrier by a factor of eight. One-half cubed is one-eighth. That is a dramatic reduction. This is why interface type so powerfully controls what phase nucleates first.

[PROFESSOR_T]: Delta-G-sub-v is the volumetric free energy driving force for nucleation — the free energy difference per unit volume between the parent phase and the nucleus. Units: joules per cubic meter. It is negative for a phase that is thermodynamically favorable relative to the parent (the system wants to form the phase). The denominator has delta-G-sub-v squared, so it is always positive in the denominator.

[PROFESSOR_T]: Now here is the critical insight for Ostwald's Rule of Stages. For a metastable phase like GP zones, delta-G-sub-v is smaller in magnitude than for the stable equilibrium theta phase — GP zones are less thermodynamically stable, so they have a smaller driving force. BUT their interfacial energy gamma is dramatically lower because they can form a coherent interface with the matrix. And because gamma is cubed in the numerator, the much smaller gamma wins. The metastable phase has a LOWER nucleation barrier even though it has a smaller driving force. It nucleates first.

[pause]

[PROFESSOR_T]: Equation five: critical radius for coherency loss.

[PROFESSOR_T]: There is no clean closed-form equation here that you need to memorize — the physical argument is what matters.

[PROFESSOR_T]: A coherent spherical precipitate of radius r stores elastic coherency strain energy proportional to r-cubed — proportional to its volume. As r increases, this volumetric energy grows without bound.

[PROFESSOR_T]: The energy cost of introducing a misfit dislocation loop of circumference 2-pi-r at the interface scales as r — linear in radius.

[PROFESSOR_T]: At small r, the r-cubed term is smaller than the r term — coherency is maintained because the energy cost of the dislocation is worse than the cost of holding the strain. As r increases, the r-cubed term grows faster. At a critical radius r-sub-crit, the total elastic strain energy equals the energy cost of introducing one circumferential misfit dislocation. Above r-sub-crit, it is energetically favorable to nucleate the dislocation. Coherency is lost.

[PROFESSOR_T]: Think about it this way: it is like inflating a balloon inside a rigid tube. At small sizes, the balloon pressure is manageable. As it grows, the pressure builds until the balloon tears the tube — that tearing is the nucleation of the misfit dislocation.

[PROFESSOR_T]: Smaller misfit delta means slower accumulation of coherency strain — the balloon pressure builds more slowly — so r-sub-crit is larger for low-mismatch systems. This is why nickel superalloys are engineered with delta less than 0.3 percent: the gamma-prime precipitates can grow to large sizes while remaining coherent.

[pause]

---

## PART 5: OSTWALD'S RULE OF STAGES — THE BIG PICTURE

[PROFESSOR_T]: Now we have all the pieces to understand Ostwald's Rule of Stages, and then we can go straight into the exam corner.

[PROFESSOR_T]: Ostwald's Rule of Stages states: in a precipitation reaction, the phase that forms first is not necessarily the most thermodynamically stable phase. The first phase to appear is the least stable phase — the one whose free energy is closest to that of the parent phase — because it has the smallest nucleation barrier.

[PROFESSOR_T]: Let me make sure this lands. Why does the least stable phase have the smallest nucleation barrier? Two reasons.

[PROFESSOR_T]: First, structural compatibility. The metastable phase typically has a crystal structure similar to the parent matrix. This means it can form a coherent or semi-coherent interface. Lower gamma. And since delta-G-star scales as gamma-cubed, even a modest reduction in gamma produces a dramatic reduction in the nucleation barrier.

[PROFESSOR_T]: Second, even though the metastable phase has a smaller thermodynamic driving force delta-G-sub-v, the gamma-cubed term dominates. The math works out in favor of the metastable phase.

[PROFESSOR_T]: The result is a precipitation sequence. In Al-Cu: Supersaturated solid solution → GP zones (coherent, disc-shaped Cu clusters) → theta-double-prime (coherent, tetragonal, {001} plates) → theta-prime (semi-coherent) → theta (incoherent, equilibrium Al2Cu). Each phase appears in order of increasing stability and increasing interfacial energy. Each phase has a higher nucleation barrier than the previous one. They appear in sequence as the driving force builds and as the earlier phases coarsen or dissolve.

[PROFESSOR_T]: Now let's go to the exam.

[pause]

---

## EXAM CORNER: HW7 QUESTION 1 — ALL THREE PARTS

[PROFESSOR_T]: This is the Exam Corner. We are going to work through HW7 Question 1 in full. There are three parts: part a for six points, part b for three points, and part c for three points. Twelve points total. I am going to read each question, think through the answer out loud, and give you the written answer.

[pause]

### HW7 Q1 Part (a) — 6 Points

[PROFESSOR_T]: Here is part a. Quote: "Consider precipitation of a solid phase from a supersaturated alpha phase at a temperature in a two-phase field where the equilibrium phase diagram predicts evidence of alpha-phase with a reduced solute concentration and a beta-phase. Briefly explain why a metastable beta-prime phase with a crystal structure different from the thermodynamically stable beta-phase forms first in the early stages of the precipitation reaction." End quote.

[PROFESSOR_T]: Six points. Let me think through what they are asking.

[PROFESSOR_T]: They are asking why the metastable phase forms FIRST — before the stable equilibrium phase. This is Ostwald's Rule of Stages. The answer has two components: nucleation rate is controlled by delta-G-star, and delta-G-star is dominated by the gamma-cubed term.

[PROFESSOR_T]: Now here is where it gets interesting: the metastable beta-prime has a crystal structure different from the stable beta — that is what the question says — but SIMILAR to the alpha matrix. If it has a crystal structure similar to the alpha matrix, it can form a coherent or semi-coherent interface. Lower gamma. Much lower delta-G-star.

[PROFESSOR_T]: Even though beta-prime is less stable than beta (its free energy is closer to the parent phase — smaller magnitude delta-G-sub-v), the gamma-cubed dominates the nucleation barrier.

[PROFESSOR_T]: Let me pause and make sure this lands with the full written answer.

[PROFESSOR_T]: Written answer: Ostwald's Rule of Stages governs this precipitation sequence. The nucleation barrier for homogeneous nucleation is given by delta-G-star equals sixteen-thirds pi gamma-cubed divided by delta-G-sub-v squared. The metastable beta-prime phase has a crystal structure more closely related to the alpha matrix than the stable beta phase does. This structural similarity allows beta-prime to form a coherent or semi-coherent interface with the alpha matrix, resulting in a much lower interfacial energy gamma compared to the incoherent interface that would be required for the stable beta phase.

[PROFESSOR_T]: Because the nucleation barrier scales as gamma-cubed, even a factor of two reduction in gamma reduces delta-G-star by a factor of eight. The much lower interfacial energy of beta-prime more than compensates for its smaller volumetric driving force delta-G-sub-v. Therefore, the nucleation rate — which scales as exp(negative delta-G-star divided by kT) — is orders of magnitude higher for beta-prime than for beta. Beta-prime forms first, even though it is less stable thermodynamically.

[PROFESSOR_T]: Example from the Al-Cu system: GP zones and theta-double-prime form before the equilibrium theta phase because their coherent interfaces with the face-centered cubic aluminum matrix give them dramatically lower nucleation barriers.

[pause]

### HW7 Q1 Part (b) — 3 Points

[PROFESSOR_T]: Part b. Quote: "Why do coherent interfaces formed between a product beta-phase and the parent alpha-phase tend to lose coherency — that is, convert to semi-coherent interfaces — as they grow?" End quote.

[PROFESSOR_T]: Three points. This is about the critical radius for coherency loss.

[PROFESSOR_T]: The argument is an energy balance between two competing terms that scale differently with precipitate size.

[PROFESSOR_T]: Term one: elastic coherency strain energy. For a coherent precipitate with misfit delta, the strain energy stored in the surrounding matrix scales as the volume of the precipitate — proportional to r-cubed. As the precipitate grows, this term grows as r-cubed.

[PROFESSOR_T]: Term two: the energy cost of introducing a circumferential misfit dislocation loop at the interface. This scales as the circumference of the dislocation — proportional to r (linear in radius). Per unit area, this is a constant cost for the dislocation.

[PROFESSOR_T]: At small r, the r-cubed term is small relative to the cost of the dislocation. Coherency is maintained because introducing a dislocation would cost more energy than it saves. As r grows, the r-cubed elastic strain term grows faster than the r dislocation cost term. At a critical radius r-sub-crit, the total accumulated coherency strain energy equals the energy cost of the first circumferential misfit dislocation. Above r-sub-crit, the system lowers its total free energy by nucleating misfit dislocations. Coherency is lost. The interface becomes semi-coherent.

[PROFESSOR_T]: Written answer: A coherent precipitate stores elastic coherency strain energy proportional to its volume, which scales as r-cubed. The energy cost of introducing a misfit dislocation at the interface scales as r (linear). At small precipitate sizes, coherency is maintained because the dislocation energy cost exceeds the strain energy saved. As the precipitate grows, the volumetric strain energy increases as r-cubed and eventually exceeds the cost of introducing the dislocation network. At this critical radius r-sub-crit, it becomes energetically favorable to nucleate misfit dislocations, relieving the coherency strain at the expense of introducing structural disorder at the interface. The interface transitions from coherent to semi-coherent.

[PROFESSOR_T]: Note: smaller misfit delta leads to slower accumulation of coherency strain energy, and therefore a larger r-sub-crit. This is why nickel superalloy compositions are engineered to keep the gamma/gamma-prime lattice parameter mismatch below 0.3 percent — the precipitates can remain coherent to much larger sizes, maximizing the coherency strengthening contribution.

[pause]

### HW7 Q1 Part (c) — 3 Points

[PROFESSOR_T]: Part c. Quote: "Describe the main differences and key features of the structure and contributions to the interfacial energy for coherent and semi-coherent interfaces. Use sketches and equations as needed." End quote.

[PROFESSOR_T]: Three points. This is a direct compare-and-contrast of the two interface types.

[PROFESSOR_T]: Let me build this answer systematically.

[PROFESSOR_T]: Coherent interface — structure: perfect atomic registry across the boundary. Every atom on the beta side has a corresponding atom on the alpha side. The lattice planes are continuous. There are no structural defects at the boundary itself. The crystal is strained to maintain this registry — the elastic coherency strain is distributed through the adjacent lattice volume, not concentrated at the boundary. The interface is atomically sharp and can be defined crystallographically.

[PROFESSOR_T]: Coherent interface — energy: only one contribution — the chemical contribution. Gamma-coherent equals gamma-chemical. This arises from the unlike nearest-neighbor bonds at the boundary: alpha-beta bonds at the interface are energetically less favorable than alpha-alpha or beta-beta bonds. Typical values: 10 to 200 millijoules per square meter. The energy is anisotropic — depends on the crystallographic orientation of the interface plane.

[PROFESSOR_T]: Semi-coherent interface — structure: partial lattice registry maintained through a regular network of misfit dislocations. Between the dislocations, the atomic planes are locally in registry — locally coherent patches. At the dislocation cores, the registry breaks down — localized regions of atomic disruption. The dislocations are spaced a distance D equals b divided by delta apart. The misfit is accommodated discretely at the dislocation cores rather than being distributed uniformly through the lattice.

[PROFESSOR_T]: Semi-coherent interface — energy: two contributions. Gamma-semi equals gamma-chemical plus gamma-structural. The chemical contribution is the same as in the coherent case — unlike-neighbor bonds. The structural contribution arises from the elastic strain fields and core energies of the misfit dislocations. The structural contribution is proportional to the dislocation density, one over D, which equals delta over b. So gamma-structural scales linearly with misfit. Total semi-coherent energy: 200 to 500 millijoules per square meter.

[PROFESSOR_T]: The key differences in tabular form for your written answer: coherent has zero structural dislocations, semi-coherent has a periodic dislocation array. Coherent stores strain in the adjacent volume, semi-coherent localizes strain at dislocation cores. Coherent has one energy term, semi-coherent has two. Coherent energy is lower (10–200 mJ/m²), semi-coherent energy is higher (200–500 mJ/m²). Coherent tends to form first during precipitation, semi-coherent develops as precipitates grow past the critical radius.

[pause]

---

## SUMMARY RECAP

[PROFESSOR_T]: Let us bring it all together.

[PROFESSOR_T]: We covered three interface types today. Coherent: perfect registry, only chemical energy contribution, 10 to 200 millijoules per square meter. Semi-coherent: partial registry via misfit dislocation network, chemical plus structural energy, 200 to 500 millijoules per square meter. Incoherent: no registry, disordered boundary, highest energy at 500 to 1000 millijoules per square meter.

[PROFESSOR_T]: We covered the key equations. Misfit parameter delta equals d-beta minus d-alpha over d-alpha. Dislocation spacing D equals b over delta. Semi-coherent energy equals chemical plus structural, where structural scales as delta over b. Nucleation barrier delta-G-star scales as gamma-cubed — the cube of interfacial energy — which is why interface type so powerfully controls nucleation.

[PROFESSOR_T]: We covered Ostwald's Rule of Stages: the metastable phase forms first because its coherent or semi-coherent interface with the matrix gives it a dramatically lower gamma, which translates to a dramatically lower delta-G-star through the gamma-cubed relationship. Even with a smaller driving force, the metastable phase wins the nucleation race.

[PROFESSOR_T]: We covered coherency loss: as a precipitate grows, the r-cubed coherency strain energy eventually exceeds the linear cost of introducing misfit dislocations. Above the critical radius, the interface transitions to semi-coherent.

[PROFESSOR_T]: And we worked through HW7 Q1 in full — all twelve points. Part a: Ostwald's Rule, gamma-cubed dominates the nucleation barrier. Part b: r-cubed strain energy versus r dislocation cost, critical radius argument. Part c: compare-and-contrast coherent versus semi-coherent, structure and energy contributions for each.

[PROFESSOR_T]: Go back and look at that opening puzzle now. Why are GP zones stronger per unit volume than equilibrium theta? GP zones are coherent — their strain fields interact with every dislocation that tries to pass through the alloy. Theta is incoherent — dislocations simply loop around it. The interface type determines the strengthening mechanism. The interface type determines the strengthening magnitude. That is why we start here.

[pause]

---

## FURTHER READING

[PROFESSOR_T]: Before I let you go, the further reading for this episode.

[PROFESSOR_T]: Primary reference: Porter, Easterling, and Sherif — "Phase Transformations in Metals and Alloys" — Chapter 3. This is the bible for this material. Read the chapter on interfaces before your next exam. The diagrams in that chapter are worth more than anything I can say verbally.

[PROFESSOR_T]: DoITPoMS from Cambridge University has a module on precipitation strengthening. The URL is doitpoms.ac.uk — search for precipitation strengthening. I have flagged that URL as unverified — please confirm it resolves before exam week.

[PROFESSOR_T]: MIT OpenCourseWare has materials science thermodynamics and kinetics courses — search for course 3.40J or the equivalent current course number. I have flagged that reference as unverified as well.

[PROFESSOR_T]: ASM Handbook Volume 9 — Metallography and Microstructures — has excellent transmission electron micrographs of all the interface types we discussed. If you are a visual learner, that volume will cement the concepts.

[pause]

---

## OUTRO

[PROFESSOR_T]: That is Episode 1 of The Transformation Files. Next episode we will go deeper into nucleation kinetics — the full time-temperature-transformation picture — and start building the framework for understanding why heat treatment sequences are designed the way they are.

[PROFESSOR_T]: I am Professor T. Study hard. Go back and re-derive the nucleation barrier equation from scratch — if you can do that without looking at your notes, you understand this material.

[PROFESSOR_T]: See you in Episode 2.

[pause]
