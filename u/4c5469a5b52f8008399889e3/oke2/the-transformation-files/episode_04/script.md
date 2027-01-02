---
topic: "Constitutional Supercooling and the Instability of Flat Fronts"
episode: 4
channel: oke2
series: "The Transformation Files"
feed: the-transformation-files
chapter: "4"
speakers:
  host: "PROFESSOR_T"
word_count: 5200
estimated_duration_minutes: 40
created: "2026-03-24"
---

# Script: Episode 4 — Constitutional Supercooling and the Instability of Flat Fronts

---

## COLD OPEN

[PROFESSOR_T]: Welcome to The Transformation Files. I am Professor T, and I want you to start today with a picture.

[PROFESSOR_T]: You are making lemonade ice pops. You have water with lemon juice dissolved in it — a solution. You put the mold in the freezer and the water starts to freeze from the outside in. As the ice front advances inward, the ice that forms is almost pure water. The ice does not want the lemon juice. So all of that lemon juice gets pushed ahead of the freezing front, into the remaining liquid.

[PROFESSOR_T]: Now here is the important part. That liquid ahead of the front is now richer in lemon juice than the bulk of the pop. And that lemon-juice-rich liquid has a lower freezing point than pure water. The solute has depressed the liquidus temperature.

[PROFESSOR_T]: So ask yourself: is that liquid ahead of the front supercooled? That is — is its temperature below its own local liquidus? Well, it depends on how cold your freezer is. If your freezer is aggressive — if you have a steep enough temperature gradient — then even though the liquid ahead of the front has a depressed liquidus, the actual temperature in your freezer is still above that depressed liquidus. The front stays flat. Stable. Planar.

[PROFESSOR_T]: But if your freezer is not cold enough — if the temperature gradient in the liquid ahead of the front is too shallow — then the liquid ahead of the interface is simultaneously enriched in solute AND at a temperature below its own local liquidus. That liquid is supercooled. Not because the temperature dropped below the bulk liquidus, but because the solute enrichment pulled the liquidus down below the actual temperature. The liquid wants to solidify — and it does — in little fingers, spikes, dendrites, any protrusion that sticks into the supercooled zone and grows.

[PROFESSOR_T]: That is constitutional supercooling. And it is why almost every engineering alloy solidifies with a dendritic microstructure instead of a flat planar front. Today we are going to derive it from scratch, work through both HW7 Q6 and Q7, and by the end of this episode you will understand exactly why flat fronts are unstable and what controls the morphology your casting ends up with.

[PROFESSOR_T]: Let us get into it.

[pause]

---

## LEARNING OBJECTIVES

[PROFESSOR_T]: Before we dive in, here are five things you will be able to do when we are done.

[PROFESSOR_T]: One: you will be able to define constitutional supercooling precisely and explain why it is fundamentally different from thermal supercooling. Not just the words — the physics.

[PROFESSOR_T]: Two: you will be able to derive the criterion for constitutional supercooling onset — the condition on G over v that determines whether your front stays flat or goes unstable. We will build it from the solute profile, not just memorize it.

[PROFESSOR_T]: Three: you will be able to describe the four morphological regimes that result from increasing degrees of constitutional supercooling severity: planar, cellular, columnar dendritic, and equiaxed dendritic. And you will understand the mechanism driving each transition.

[PROFESSOR_T]: Four: you will be able to derive the steady-state solute concentration profile in the liquid ahead of the front — C-L of x — from the diffusion equation in a moving reference frame, narrating every single algebraic step. This is HW7 Q7.

[PROFESSOR_T]: And five: you will be able to work through HW7 Q6 and Q7 in exam-ready form. These are the two questions on your Exam 2 study guide that come from Chapter 4, and we are doing both of them completely.

[PROFESSOR_T]: Let us start with the definition.

[pause]

---

## PART 1: CONSTITUTIONAL SUPERCOOLING — DEFINITION

[PROFESSOR_T]: Constitutional supercooling. Let me give you the technical definition first, and then we will unpack it piece by piece.

[PROFESSOR_T]: Constitutional supercooling is the condition in which the liquid ahead of a solidification front is supercooled relative to its LOCAL liquidus temperature — not the bulk liquidus temperature, but the local liquidus temperature set by the local solute concentration at that point in the liquid. This supercooling arises because solute rejected at the advancing front enriches the liquid in a boundary layer ahead of the interface, and that enrichment depresses the local liquidus temperature below the actual temperature.

[PROFESSOR_T]: Now let me make sure that lands. Think about it this way.

[PROFESSOR_T]: You have a binary alloy — let us say aluminum with a few weight percent of copper. The partition coefficient K for copper in aluminum is less than one. That means when solid forms, the solid wants less copper than the liquid. So copper is rejected into the liquid as the front advances. The result: the liquid right at the interface gets richer and richer in copper. Copper depresses the liquidus in aluminum. So the local liquidus temperature right at the interface — and in the liquid just ahead of it — is lower than the bulk liquidus temperature.

[PROFESSOR_T]: Now suppose there is a temperature gradient in the system. The solid is cold, the liquid is hot. Temperature increases as we move away from the interface into the liquid. The actual temperature at any point in the liquid is T(x). The local liquidus temperature at that same point is T_liq(x), which is set by the local copper concentration at x.

[PROFESSOR_T]: Constitutional supercooling occurs when there is a zone — a region of x — where T(x) is LESS than T_liq(x). The liquid is below its own local melting point. It wants to solidify. Any protrusion of the front into that zone will grow spontaneously.

[PROFESSOR_T]: Now here is where it gets interesting. Compare this to thermal supercooling.

[PROFESSOR_T]: Thermal supercooling is simpler. It occurs when the actual temperature drops below the equilibrium liquidus temperature of the BULK alloy — the liquidus at the nominal alloy composition C_0. No composition gradient required. Just temperature below the bulk melting point. That happens in pure metals during rapid quenching, or in alloys far from an interface. It is an entirely different beast.

[PROFESSOR_T]: Constitutional supercooling, by contrast, requires three ingredients: solute, a partition coefficient K less than one, and a solidification front that is moving fast enough — or a temperature gradient shallow enough — that the enriched boundary layer is not suppressed.

[PROFESSOR_T]: Let me pause and make sure this lands with four real engineering examples.

[pause]

[PROFESSOR_T]: Example one: aluminum-copper casting. As the Al-Cu casting solidifies, copper is rejected ahead of the front. The copper-rich liquid has a lower liquidus than the nominal alloy. If the temperature gradient in the casting is shallow — which it often is in the interior of a large casting — the liquid ahead of the front is constitutionally supercooled. The result: cellular or dendritic microstructure throughout the casting. This is the standard as-cast microstructure of engineering Al-Cu alloys.

[PROFESSOR_T]: Example two: silicon Czochralski crystal growth. This is the process used to grow single-crystal silicon wafers for semiconductor devices. In Czochralski growth, a seed crystal is rotated and slowly pulled from a melt. Dopant atoms — phosphorus, boron — are rejected into the melt as the crystal grows. The entire art of Czochralski process control is maintaining a sufficiently large G over v — a large temperature gradient relative to pull rate — to PREVENT constitutional supercooling. If CS occurs, the crystal surface goes unstable, cellular subgrain structure forms, and the crystal is ruined. Czochralski is a demonstration that avoiding CS is an engineering design problem, not just a textbook curiosity.

[PROFESSOR_T]: Example three: steel continuous casting mushy zone. In the continuous casting of steel, there is a wide mushy zone — a region where solid and liquid coexist. That mushy zone is a direct consequence of constitutional supercooling. The carbon rejected ahead of the solidifying shell creates a wide CS region. The result is a complex dendritic network trapping carbon in interdendritic channels, which causes centerline segregation and centerline porosity in continuously cast steel billets. Managing this mushy zone — through electromagnetic stirring, spray water cooling patterns, and casting speed control — is a major engineering challenge in steel production.

[PROFESSOR_T]: Example four: sea ice. When seawater freezes, it forms nearly pure ice — salt is rejected into the remaining brine. That brine has a depressed freezing point. Constitutional supercooling in the brine ahead of the ice front creates hexagonal arrays of brine pockets and brine channels — visible from satellite imagery as a texture pattern in Arctic and Antarctic sea ice. The brine channel networks drain downward due to the density difference between brine and ice, creating a biological habitat for cold-adapted microorganisms. Constitutional supercooling shapes ecosystems as well as engineering alloys.

[pause]

---

## PART 2: THE CONSTITUTIONAL SUPERCOOLING CRITERION

[PROFESSOR_T]: Now let us derive the criterion for constitutional supercooling. This is HW7 Q6, and it is worth understanding thoroughly — not just memorizing the formula, but knowing where it comes from.

[PROFESSOR_T]: The criterion is: G divided by v must be less than negative m_L times C_0 times quantity one minus K, all divided by D_L times K.

[PROFESSOR_T]: In mathematical form: G/v less than minus m_L times C_0 times (1 minus K), divided by (D_L times K).

[PROFESSOR_T]: Or equivalently: to AVOID constitutional supercooling and maintain a planar front, G over v must be GREATER than that quantity.

[PROFESSOR_T]: Now, where does this come from? Let me walk you through the qualitative derivation step by step.

[PROFESSOR_T]: Step one: we know from the solute profile derivation — which we will do completely in Part 4 — that at steady state, the concentration in the liquid at the interface is C_L of zero equals C_0 divided by K. That is the interface enrichment. If K is less than one, C_0 over K is greater than C_0. The liquid at the front is enriched.

[PROFESSOR_T]: Step two: the liquidus temperature at any point x in the liquid is T_liq of x equals T_melt plus m_L times C_L of x, where T_melt is the melting point of the pure solvent and m_L is the slope of the liquidus line on the phase diagram. Note: for solute-depressing systems — most engineering alloys — m_L is negative. As C_L increases, T_liq decreases.

[PROFESSOR_T]: Step three: because the liquid ahead of the interface is enriched in solute relative to the bulk, and because that enrichment decays exponentially with distance x, the liquidus temperature profile in the liquid is not flat. Right at the interface, x equals zero, the liquidus is depressed by the maximum amount. As we move away from the interface into the bulk liquid, the liquidus temperature recovers back to the bulk liquidus.

[PROFESSOR_T]: This means the liquidus temperature INCREASES as we move away from the interface. The liquidus temperature gradient at the interface is:

[PROFESSOR_T]: dT_liq over dx, evaluated at x equals zero, equals m_L times dC_L over dx, evaluated at x equals zero.

[PROFESSOR_T]: From the exponential profile: dC_L over dx at x equals zero equals the gradient of (C_0 over K) times (1 minus K) times exp(minus v x over D_L), which at x equals zero gives minus v over D_L times C_0 over K times (1 minus K).

[PROFESSOR_T]: So: dT_liq over dx at x equals zero equals m_L times minus v over D_L times C_0 over K times (1 minus K).

[PROFESSOR_T]: Because m_L is negative, and (1 minus K) is positive for K less than one, this quantity is positive — the liquidus temperature increases as we move away from the interface. That is exactly what we said: the depressed-liquidus zone is right at the interface and recovers into the bulk.

[PROFESSOR_T]: Step four: constitutional supercooling occurs when the ACTUAL temperature gradient G at the interface is less steep than the liquidus temperature gradient at the interface. In other words, the actual temperature is rising more slowly with distance than the liquidus temperature. There is a region where actual temperature is below local liquidus.

[PROFESSOR_T]: The condition for constitutional supercooling onset is:

[PROFESSOR_T]: G is less than the liquidus temperature gradient magnitude, which gives us:

[PROFESSOR_T]: G less than minus m_L times v over D_L times C_0 over K times (1 minus K).

[PROFESSOR_T]: Rearranging, dividing both sides by v:

[PROFESSOR_T]: G over v less than minus m_L times C_0 times (1 minus K) divided by D_L times K.

[PROFESSOR_T]: That is the constitutional supercooling criterion. Let me now read each symbol aloud with its units and physical meaning so this is completely clear.

[pause]

[PROFESSOR_T]: G — the temperature gradient in the liquid at the solidification front. Units: Kelvin per meter. This is the rate at which temperature increases as we move away from the interface into the liquid. High G means aggressive cooling — steep temperature gradient. Low G means the temperature is nearly uniform in the liquid near the front.

[PROFESSOR_T]: v — the front velocity. Units: meters per second. How fast the solidification front is advancing. Higher v means the front moves faster, rejects solute faster, builds up a richer boundary layer faster.

[PROFESSOR_T]: m_L — the slope of the liquidus line on the binary phase diagram. Units: Kelvin per weight percent, or equivalently Kelvin per unit concentration. This is NEGATIVE for most engineering alloys — adding solute depresses the liquidus. The more negative m_L, the more strongly the solute depresses the liquidus and the more likely CS is.

[PROFESSOR_T]: C_0 — the bulk alloy composition, the nominal alloy concentration. Units: weight percent or whatever concentration units are consistent with m_L. Higher C_0 means more solute to reject, richer boundary layer, stronger liquidus depression.

[PROFESSOR_T]: K — the partition coefficient, dimensionless. K equals C_S over C_L at equilibrium. For K less than one, solute is preferentially rejected into the liquid. As K approaches zero, the solute is almost entirely in the liquid — maximum rejection. As K approaches one, no rejection occurs and there is no CS. K controls how much solute is rejected per unit of solidification.

[PROFESSOR_T]: D_L — the diffusion coefficient of the solute in the liquid. Units: meters squared per second. Higher D_L means faster diffusion — solute can diffuse away from the interface faster, the boundary layer is thinner, CS is less severe. D_L appears in the denominator: low diffusivity worsens CS.

[PROFESSOR_T]: Now let me give you four examples of how to think about this criterion physically.

[pause]

[PROFESSOR_T]: Example one: Al-Cu casting. Typical values — m_L approximately minus two and a half Kelvin per weight percent, C_0 equals four weight percent copper, K approximately 0.14, D_L approximately 3 times ten to the minus nine meters squared per second. The right-hand side of the criterion evaluates to approximately 1.6 times ten to the eighth Kelvin per square meter. For a typical casting with G around 10 to the fourth Kelvin per meter and v around 10 to the minus three meters per second, G over v is 10 to the seventh. That is less than 1.6 times 10 to the eighth — constitutionally supercooled. The dendritic microstructure we see in Al-Cu castings is exactly what this criterion predicts.

[PROFESSOR_T]: Example two: Czochralski silicon. The entire operating envelope of the Czochralski process is designed to keep G over v above the CS threshold. By pulling slowly — v around 10 to the minus 4 meters per second — and maintaining a steep temperature gradient — G around 10 to the 6 Kelvin per meter — the process achieves G over v around 10 to the 10, which is well above the CS threshold for typical dopant concentrations. Single crystal silicon is the proof that the criterion works.

[PROFESSOR_T]: Example three: zone refining for high-purity materials. Zone refining deliberately uses very slow front velocities and steep temperature gradients — maximum G over v — to maintain a planar front and sweep impurities progressively to one end of the ingot. The entire technology depends on staying below the CS threshold throughout the process.

[PROFESSOR_T]: Example four: directional solidification of turbine blade superalloys. Single-crystal or directionally solidified turbine blade casting uses carefully controlled furnace withdrawal rates and mold heating to maintain G over v conditions that favor columnar dendritic growth in a controlled direction, without allowing equiaxed nucleation ahead of the front. The condition is: enough CS for efficient solidification, not so much CS that equiaxed grains nucleate ahead of the columnar front.

[pause]

---

## PART 3: MORPHOLOGICAL TRANSITIONS

[PROFESSOR_T]: Now here is where it gets interesting. Constitutional supercooling does not just cause instability — it causes a specific sequence of morphological transitions as severity increases. Let me walk through each one.

[PROFESSOR_T]: The morphological transition sequence is: planar, then cellular, then columnar dendritic, then equiaxed dendritic. Each one occurs at increasing severity of constitutional supercooling — that is, at decreasing G over v relative to the CS threshold.

[PROFESSOR_T]: Planar: G over v is above the CS threshold. No constitutional supercooling exists. The front is thermodynamically stable against any perturbation. If a small protrusion forms, it sticks into a region where the liquid is NOT supercooled — the protrusion sees a liquidus temperature above its actual temperature. It melts back. The planar front is self-stabilizing. This is the regime of zone refining and Czochralski growth.

[PROFESSOR_T]: Cellular: G over v is just below the CS threshold. Mild constitutional supercooling. The planar front is slightly unstable. Small perturbations grow but are constrained — the sides of any protrusion are not as supercooled as the tip, so the protrusion stays rounded. The result is a regular array of slightly elongated cells — scallop-shaped, rounded at the tips, with solute-rich grooves between them. No side branches. Think of it as a corrugated surface, like an egg carton. The cells all grow in the same direction — the heat flow direction — and the microstructure is a bundle of parallel rounded columns.

[PROFESSOR_T]: Columnar dendritic: G over v is significantly below the CS threshold. Moderate to severe constitutional supercooling. The cells become unstable — the tips sharpen, side branches form. These are dendrites. Primary arms grow into the liquid along preferred crystallographic directions — usually the easy-growth directions for the crystal structure, such as the one-zero-zero directions in cubic metals. Secondary arms branch off the primary arms, and tertiary arms may branch off secondary arms. The liquid trapped between the dendritic arms is solute-rich. The dendritic array grows with a preferred overall direction aligned with heat flow, but each dendrite grows along its crystallographic easy-growth direction. This is the dominant microstructure in most engineering castings.

[PROFESSOR_T]: Equiaxed dendritic: very severe constitutional supercooling, or additional heterogeneous nucleation ahead of the columnar front, typically aided by grain refiners. In this regime, constitutional supercooling creates a large undercooled zone far ahead of the advancing front. Heterogeneous nuclei — grain refiner particles such as TiB_2 in aluminum alloys — activate in this undercooled zone and grow as equiaxed dendrites with no preferred orientation relative to the mold or the heat flow direction. The result: a fine, randomly oriented equiaxed grain structure throughout the casting, which is generally the preferred microstructure for uniform mechanical properties.

[PROFESSOR_T]: Let me give you the four canonical examples — one for each regime.

[pause]

[PROFESSOR_T]: Example one — planar: zone-refined high-purity silicon at very slow growth rates — pull rates of order 10 to the minus 5 meters per second or slower — with steep temperature gradients in an RF-heated zone. No dopants, no solute, or extremely low impurity levels, so the CS threshold is very high and easily exceeded. Planar front maintained throughout the zone refining pass. This is the technology that enabled the semiconductor industry.

[PROFESSOR_T]: Example two — cellular: Fe-0.5 weight percent carbon cast under moderate temperature gradients. At low carbon content and moderate G over v, the system is just below the CS threshold and produces a cellular microstructure. The intercell channels trap carbon-rich liquid that solidifies last and creates a network of slightly higher-carbon regions in the microstructure. This is visible in polished and etched sections of lightly alloyed steels cast under controlled conditions.

[PROFESSOR_T]: Example three — columnar dendritic: Al-4 weight percent Cu as-cast in a permanent mold. This is the standard engineering casting case. The G over v ratio in the interior of the mold is well below the CS threshold for this alloy composition and partition coefficient. Columnar dendrites grow from the mold wall inward, with primary arms along the heat extraction direction and secondary arms branching at characteristic spacings. The secondary dendrite arm spacing — SDAS — is determined by coarsening kinetics and is a key microstructural length scale for mechanical properties.

[PROFESSOR_T]: Example four — equiaxed dendritic: the center of a large aluminum alloy ingot with grain refiner addition. Grain refiners — typically master alloys containing TiB_2 particles — are added to the melt before pouring. As the solidification front advances inward from the mold wall, a large constitutionally supercooled zone develops ahead of it. The TiB_2 particles in that zone act as heterogeneous nuclei and activate, growing as equiaxed dendrites with random orientations. The result: a fine equiaxed grain structure in the ingot center, which is much more isotropic and homogeneous than the columnar dendritic structure near the mold walls. Commercial aluminum alloy forgings and extrusions start from ingots with this equiaxed center structure.

[pause]

---

## EXAM CORNER: HW7 Q6

[PROFESSOR_T]: Let me pause here and work through HW7 Q6 directly.

[PROFESSOR_T]: The question asks you to apply the constitutional supercooling criterion. You will be given a set of material parameters — G, v, m_L, C_0, K, D_L — and you need to determine whether constitutional supercooling occurs, and possibly calculate the critical front velocity or temperature gradient that marks the onset of CS.

[PROFESSOR_T]: Here is the exam-ready approach for any CS criterion question.

[PROFESSOR_T]: Step one: write the criterion explicitly. CS occurs when G over v is less than the quantity negative m_L times C_0 times (1 minus K), all divided by D_L times K. Write this on your paper first.

[PROFESSOR_T]: Step two: evaluate the right-hand side. Plug in the given values of m_L, C_0, K, and D_L. Remember that m_L is negative for most alloys — check the sign carefully. The entire right-hand side should evaluate to a positive number, because negative m_L times positive (1 minus K) divided by positive D_L times K gives a positive result. Units: Kelvin per meter squared, divided by — wait, let me be careful here. G is in Kelvin per meter. v is in meters per second. G over v is in Kelvin times seconds per meter squared. The right-hand side must have the same units — that is Kelvin per meter, divided by meters per second, which is Kelvin times seconds per meter squared. Check your units.

[PROFESSOR_T]: Step three: evaluate G over v from the given values and compare to the right-hand side. If G over v is less than the right-hand side: constitutional supercooling occurs. If G over v is greater: planar front is stable.

[PROFESSOR_T]: Step four: if asked for the critical velocity v_crit or critical gradient G_crit, set the two sides equal and solve.

[PROFESSOR_T]: Common errors to avoid. First: getting the sign of m_L wrong. m_L is negative — if the problem gives you the magnitude, make sure you apply the negative sign before plugging in. Second: confusing K with 1/K — the formula has C_0 over K implicitly in the derivation; in the criterion as stated, K appears in the denominator on the right-hand side. Third: using the wrong units for D_L — it must be in meters squared per second, consistent with the rest of the equation.

[pause]

---

## PART 4: HW7 Q7 — FULL DERIVATION OF THE STEADY-STATE SOLUTE PROFILE

[PROFESSOR_T]: Now we come to the centerpiece of this episode: the full derivation of the steady-state solute concentration profile in the liquid ahead of the solidification front. This is HW7 Q7, and I am going to narrate every single algebraic step. Do not rush this. Follow each step and make sure it makes sense before we move to the next one.

[PROFESSOR_T]: The result we are going to derive is:

[PROFESSOR_T]: C_L of x equals C_0 over K, times the quantity K plus (1 minus K) times exp(minus v times x divided by D_L).

[PROFESSOR_T]: Where x is the distance ahead of the interface, x equals zero at the interface and x increases into the liquid. This tells us the solute concentration in the liquid at every point ahead of the advancing front.

[PROFESSOR_T]: Before we start the math, let me state all the assumptions explicitly. In a derivation problem, listing your assumptions is not optional — it is part of the answer.

[pause]

[PROFESSOR_T]: Assumption one: steady state. We are looking at the concentration profile in the reference frame of the moving interface, and we are assuming that this profile is not changing in time. The interface has been moving at constant velocity long enough that the solute profile has reached a constant shape. Mathematically: the partial derivative of C with respect to t, in the moving frame, is zero.

[PROFESSOR_T]: Assumption two: planar interface. We are treating the solidification front as flat — no cellular or dendritic morphology. This is a one-dimensional problem in the direction perpendicular to the interface.

[PROFESSOR_T]: Assumption three: no convection in the liquid. The liquid is stationary except for the motion associated with solidification. We neglect stirring, buoyancy-driven convection, and Marangoni flows. Diffusion is the only mass transport mechanism.

[PROFESSOR_T]: Assumption four: no back-diffusion in the solid. The diffusion coefficient of the solute in the solid, D_S, is approximately zero. Once solute is incorporated into the solid, it stays there. This is the limiting case that gives the maximum solute enrichment in the liquid. It is a good approximation for most alloys where diffusion in the solid is orders of magnitude slower than in the liquid.

[PROFESSOR_T]: Assumption five: constant D_L. The diffusion coefficient of the solute in the liquid does not depend on concentration or temperature within the boundary layer. It is a constant.

[PROFESSOR_T]: Assumption six: local equilibrium at the interface. The solid and liquid phases at the interface are in local thermodynamic equilibrium. This means the relationship between the solid and liquid compositions at the interface is given by the equilibrium partition coefficient: C_S at zero equals K times C_L at zero.

[pause]

[PROFESSOR_T]: With all assumptions stated, let us begin the derivation.

[PROFESSOR_T]: STEP ONE: Write the diffusion equation in the moving reference frame.

[PROFESSOR_T]: In the lab frame — the frame fixed to the mold — the diffusion equation for solute in the liquid is the standard Fick's second law:

[PROFESSOR_T]: partial C over partial t equals D_L times the second partial derivative of C with respect to x squared.

[PROFESSOR_T]: But we want to work in the frame of the moving interface. Define the coordinate x as the distance measured FROM the interface — so x equals zero at the interface at all times, and x is positive into the liquid. In this moving frame, with the front moving at constant velocity v, the transformation from the lab coordinate X to the moving coordinate x is: x equals X minus v times t.

[PROFESSOR_T]: When we transform the diffusion equation into this moving frame, we get an extra term. The time derivative in the lab frame becomes, in the moving frame: partial C over partial t in the lab frame equals partial C over partial t in the moving frame MINUS v times partial C over partial x.

[PROFESSOR_T]: At STEADY STATE in the moving frame, partial C over partial t in the moving frame equals zero. So the diffusion equation becomes:

[PROFESSOR_T]: Zero equals D_L times d squared C over dx squared PLUS v times dC over dx.

[PROFESSOR_T]: Or rearranging: D_L times C double-prime plus v times C-prime equals zero.

[PROFESSOR_T]: Let me pause and make sure that v times dC over dx term makes sense physically. Think about it this way: in the moving frame, the undisturbed liquid far from the interface appears to be flowing TOWARD the interface at speed v. This is analogous to a convective term in the diffusion-advection equation. The solute is being swept toward the front by this apparent flow, even as diffusion tries to spread it out. At steady state, these two effects balance — giving us the exponential profile.

[pause]

[PROFESSOR_T]: STEP TWO: Solve the ordinary differential equation.

[PROFESSOR_T]: We have: D_L times C double-prime plus v times C-prime equals zero.

[PROFESSOR_T]: This is a second-order linear homogeneous ODE with constant coefficients. Let us substitute C-prime equals u to reduce it to a first-order equation.

[PROFESSOR_T]: D_L times u-prime plus v times u equals zero.

[PROFESSOR_T]: Separate variables: du over u equals minus v over D_L times dx.

[PROFESSOR_T]: Integrate both sides: ln(u) equals minus v over D_L times x plus constant.

[PROFESSOR_T]: Therefore: u equals A times exp(minus v times x over D_L), where A is an arbitrary constant.

[PROFESSOR_T]: Since u equals C-prime, we integrate once more to get C:

[PROFESSOR_T]: C_L of x equals A_1 plus A_2 times exp(minus v times x divided by D_L).

[PROFESSOR_T]: This is the general solution. A_1 and A_2 are two arbitrary constants that we will determine from the boundary conditions. There are two constants and we need two boundary conditions.

[pause]

[PROFESSOR_T]: STEP THREE: Apply boundary condition one — the far-field condition.

[PROFESSOR_T]: As x approaches infinity — far away from the interface, deep in the bulk liquid — the concentration must return to the nominal alloy composition C_0. The solute enrichment only exists in the boundary layer near the interface.

[PROFESSOR_T]: lim as x goes to infinity of C_L(x) equals C_0.

[PROFESSOR_T]: Apply this to the general solution: as x goes to infinity, the exponential term exp(minus v x over D_L) goes to zero (because v, x, and D_L are all positive). So in the limit, C_L of x goes to A_1.

[PROFESSOR_T]: Therefore: A_1 equals C_0.

[PROFESSOR_T]: The general solution becomes: C_L of x equals C_0 plus A_2 times exp(minus v times x divided by D_L).

[PROFESSOR_T]: We have used the first boundary condition. We now have one unknown left: A_2.

[pause]

[PROFESSOR_T]: STEP FOUR: Apply boundary condition two — the interface mass balance.

[PROFESSOR_T]: At the interface — x equals zero — we apply the mass balance condition. The rate at which the solidification front sweeps up solute must equal the rate at which diffusion carries that solute away into the liquid.

[PROFESSOR_T]: Consider a unit area of the interface moving at velocity v. In a small time dt, the interface sweeps a volume v times dt of liquid and converts it to solid. The amount of solute that was in that liquid volume is C_L(0) times v times dt. The amount of solute that ends up in the solid is C_S(0) times v times dt. The difference — the REJECTED solute — must be carried away by diffusion:

[PROFESSOR_T]: Rate of rejection equals C_L(0) minus C_S(0), times v.

[PROFESSOR_T]: The diffusive flux away from the interface — Fick's first law — is minus D_L times dC_L over dx, evaluated at x equals zero. The negative sign is because flux is in the negative x direction (away from interface, into the bulk liquid that is ahead of it at positive x... wait — let me be precise here.

[PROFESSOR_T]: Actually, let me set up the signs carefully. x is positive pointing into the liquid — away from the solid and away from the interface. The concentration gradient at x equals zero is negative: concentration is highest at x equals zero and decreases as we move into the liquid. So dC_L over dx at x equals zero is negative. The diffusive flux in the positive-x direction — into the liquid — is minus D_L times (negative gradient), which is positive. Solute flows away from the interface into the liquid. That is correct physically.

[PROFESSOR_T]: The mass balance at steady state — solute rejected equals solute diffused away:

[PROFESSOR_T]: v times (C_L(0) minus C_S(0)) equals minus D_L times dC_L over dx, evaluated at x equals zero.

[PROFESSOR_T]: From assumption six, local equilibrium: C_S(0) equals K times C_L(0).

[PROFESSOR_T]: Substitute: v times (C_L(0) minus K times C_L(0)) equals minus D_L times dC_L over dx at x equals zero.

[PROFESSOR_T]: Factor the left side: v times C_L(0) times (1 minus K) equals minus D_L times dC_L over dx at x equals zero.

[PROFESSOR_T]: Now compute dC_L over dx from our partial solution: C_L(x) equals C_0 plus A_2 times exp(minus v x over D_L).

[PROFESSOR_T]: Differentiate: dC_L over dx equals A_2 times (minus v over D_L) times exp(minus v x over D_L).

[PROFESSOR_T]: At x equals zero: dC_L over dx at zero equals A_2 times (minus v over D_L).

[PROFESSOR_T]: Substitute into the mass balance: v times C_L(0) times (1 minus K) equals minus D_L times A_2 times (minus v over D_L).

[PROFESSOR_T]: Simplify the right side: minus D_L times A_2 times (minus v over D_L) equals A_2 times v.

[PROFESSOR_T]: So: v times C_L(0) times (1 minus K) equals A_2 times v.

[PROFESSOR_T]: Divide both sides by v (assuming v is not zero): A_2 equals C_L(0) times (1 minus K).

[PROFESSOR_T]: We now know A_2 in terms of C_L(0). But what is C_L(0)?

[pause]

[PROFESSOR_T]: STEP FIVE: Solve for C_L(0) — the interface concentration.

[PROFESSOR_T]: From our partial solution: C_L(x) equals C_0 plus A_2 times exp(minus v x over D_L).

[PROFESSOR_T]: At x equals zero: C_L(0) equals C_0 plus A_2.

[PROFESSOR_T]: Substitute A_2 equals C_L(0) times (1 minus K):

[PROFESSOR_T]: C_L(0) equals C_0 plus C_L(0) times (1 minus K).

[PROFESSOR_T]: Rearrange — bring the C_L(0) term on the right to the left side:

[PROFESSOR_T]: C_L(0) minus C_L(0) times (1 minus K) equals C_0.

[PROFESSOR_T]: Factor C_L(0) on the left: C_L(0) times [1 minus (1 minus K)] equals C_0.

[PROFESSOR_T]: Simplify the bracket: 1 minus 1 plus K equals K.

[PROFESSOR_T]: So: C_L(0) times K equals C_0.

[PROFESSOR_T]: Therefore: C_L(0) equals C_0 divided by K.

[PROFESSOR_T]: This is the interface composition at steady state. For K less than one, C_0 over K is greater than C_0 — the interface is enriched, exactly as we expected.

[PROFESSOR_T]: Let me pause and make sure this lands. C_0 over K is a fundamental result in solidification theory. It says that no matter what the alloy composition is, at steady state, the liquid concentration right at the interface is always C_0 over K. If K equals 0.1, the interface concentration is TEN TIMES the bulk composition. Massive enrichment. That enrichment is what drives the liquidus depression that causes constitutional supercooling.

[pause]

[PROFESSOR_T]: STEP SIX: Find A_2 and write the final result.

[PROFESSOR_T]: A_2 equals C_L(0) times (1 minus K) equals (C_0 divided by K) times (1 minus K).

[PROFESSOR_T]: The full solute profile is:

[PROFESSOR_T]: C_L(x) equals C_0 plus (C_0 over K) times (1 minus K) times exp(minus v times x divided by D_L).

[PROFESSOR_T]: This can be rearranged to a cleaner form. Factor out C_0 over K:

[PROFESSOR_T]: C_L(x) equals (C_0 over K) times [K plus (1 minus K) times exp(minus v times x divided by D_L)].

[PROFESSOR_T]: Or equivalently, using the identity: K plus (1 minus K) times exp(−vx/D_L) equals 1 minus (1 minus K) times (1 minus exp(−vx/D_L)):

[PROFESSOR_T]: C_L(x) equals (C_0 over K) times [1 minus (1 minus K) times (1 minus exp(minus v times x divided by D_L))].

[PROFESSOR_T]: All three forms are equivalent. For the exam, any of them is acceptable, but the second form — (C_0/K) times [K + (1-K)exp(−vx/D_L)] — is the most transparent.

[pause]

---

## PHYSICAL INTERPRETATION OF THE SOLUTE PROFILE

[PROFESSOR_T]: Now here is where it gets interesting. We have the equation. Let us extract every bit of physical meaning from it.

[PROFESSOR_T]: Check one: at x equals zero, the interface. Substitute x equals zero: exp(0) equals one. C_L(0) equals (C_0 over K) times [K plus (1 minus K) times one] equals (C_0 over K) times [K plus 1 minus K] equals (C_0 over K) times one equals C_0 over K. Consistent. The interface is enriched to C_0 over K.

[PROFESSOR_T]: Check two: as x goes to infinity, far into the bulk liquid. The exponential term exp(minus vx over D_L) goes to zero. C_L goes to (C_0 over K) times [K plus 0] equals (C_0 over K) times K equals C_0. The bulk composition is recovered far from the interface. Consistent with our first boundary condition.

[PROFESSOR_T]: Check three: the characteristic decay length. The concentration decays from C_0 over K at the interface back to C_0 in the bulk. The decay length is the argument of the exponential: D_L over v. This is the diffusion boundary layer thickness delta. Its units are (meters squared per second) divided by (meters per second) equals meters. It tells you how thick the enriched zone is. At a distance of about three to four times delta from the interface, the concentration is essentially back to C_0.

[PROFESSOR_T]: Let me give you four numerical examples of the boundary layer thickness, because this is a calculation that can appear in problems.

[pause]

[PROFESSOR_T]: Example one: copper in liquid aluminum during a fast casting. D_L for copper in liquid aluminum is approximately 3 times ten to the minus nine meters squared per second. Front velocity v equals 1 millimeter per second, or 10 to the minus 3 meters per second. Boundary layer thickness delta equals D_L over v equals 3 times 10 to the minus 9 divided by 10 to the minus 3 equals 3 times 10 to the minus 6 meters — 3 micrometers. Extremely thin. The solute pile-up is confined to a 3-micrometer zone.

[PROFESSOR_T]: Example two: copper in liquid aluminum at a slow growth rate. Same D_L, but v equals 10 to the minus 5 meters per second — very slow solidification. Delta equals 3 times 10 to the minus 9 divided by 10 to the minus 5 equals 3 times 10 to the minus 4 meters — 300 micrometers. Now the boundary layer is 100 times thicker. At slow growth rates, the solute can diffuse away more effectively, but the boundary layer extends much further into the liquid — which actually means more liquid is affected by the depressed liquidus, and constitutional supercooling over a wider region.

[PROFESSOR_T]: Example three: dopant in Czochralski silicon. D_L for a typical dopant in liquid silicon is approximately 10 to the minus 8 meters squared per second. Front velocity v equals 10 to the minus 4 meters per second. Delta equals 10 to the minus 8 divided by 10 to the minus 4 equals 10 to the minus 4 meters — 100 micrometers. This is the operating boundary layer in a Czochralski puller.

[PROFESSOR_T]: Example four: carbon in liquid iron during continuous casting. D_L for carbon in liquid iron is approximately 2 times 10 to the minus 8 meters squared per second. Front velocity in continuous casting is approximately 0.02 meters per second. Delta equals 2 times 10 to the minus 8 divided by 0.02 equals 10 to the minus 6 meters — 1 micrometer. Vanishingly thin. This means the carbon pile-up ahead of the solidification front in continuous casting is extremely concentrated in an incredibly thin zone, producing the strong local liquidus depression responsible for the wide mushy zone in continuous casting.

[pause]

---

## EXAM CORNER: HW7 Q7

[PROFESSOR_T]: Let me now summarize what HW7 Q7 is asking and what the exam-ready answer looks like.

[PROFESSOR_T]: HW7 Q7 asks you to derive the steady-state solute concentration profile in the liquid ahead of a planar solidification front. The answer is the derivation we just did — all six steps.

[PROFESSOR_T]: Here is what your exam answer must contain, in this order.

[PROFESSOR_T]: First: state all assumptions. Steady state. Planar interface. No convection. No back-diffusion in solid. Constant D_L. Local equilibrium at interface (C_S = K × C_L).

[PROFESSOR_T]: Second: write the diffusion equation in the moving reference frame: D_L times C double-prime plus v times C-prime equals zero. Explain where the v times C-prime term comes from — the frame transformation.

[PROFESSOR_T]: Third: write the general solution: C_L(x) equals A_1 plus A_2 times exp(minus v x over D_L).

[PROFESSOR_T]: Fourth: apply the far-field boundary condition (x goes to infinity, C_L goes to C_0) to find A_1 equals C_0.

[PROFESSOR_T]: Fifth: apply the interface mass balance at x equals zero — solute rejected equals diffusive flux — combined with local equilibrium C_S(0) equals K × C_L(0) — to find A_2 equals C_L(0) times (1 minus K).

[PROFESSOR_T]: Sixth: solve for C_L(0). Show all algebra: C_L(0) equals C_0 over K. Therefore A_2 equals (C_0 over K) times (1 minus K).

[PROFESSOR_T]: Seventh: write the final profile: C_L(x) equals (C_0 over K) times [K plus (1 minus K) times exp(minus vx over D_L)].

[PROFESSOR_T]: Eighth: physical interpretation — interface concentration C_L(0) equals C_0 over K; bulk composition recovered at infinity; boundary layer thickness delta equals D_L over v.

[PROFESSOR_T]: If you write those eight items clearly and correctly, with the algebra shown, you will get full marks.

[pause]

---

## SUMMARY

[PROFESSOR_T]: Let me bring everything together.

[PROFESSOR_T]: Today we covered constitutional supercooling — the condition where solute enrichment ahead of a solidification front depresses the local liquidus below the actual temperature, creating a zone where the liquid spontaneously wants to solidify. This is fundamentally different from thermal supercooling, which requires no composition gradient.

[PROFESSOR_T]: We derived the CS criterion: G over v less than negative m_L times C_0 times (1 minus K), divided by D_L times K. To prevent CS and maintain a planar front, you need a large temperature gradient, a slow front velocity, a large partition coefficient, a high diffusivity, or a low solute content.

[PROFESSOR_T]: We traced the morphological transition sequence from planar to cellular to columnar dendritic to equiaxed dendritic, with the driving mechanism at each step being increasing severity of constitutional supercooling.

[PROFESSOR_T]: And we derived from first principles the steady-state solute profile: C_L(x) equals C_0 over K times the quantity K plus (1 minus K) times exp(minus vx over D_L). Every step came from the diffusion equation, two boundary conditions, and the local equilibrium assumption. The interface concentration is C_0 over K. The boundary layer thickness is D_L over v.

[PROFESSOR_T]: For your exam: know the CS criterion, know the derivation procedure for the solute profile, and be able to interpret both physically.

[pause]

---

## FURTHER READING

[PROFESSOR_T]: Three resources to go deeper.

[PROFESSOR_T]: First: Porter, Easterling, and Sherif, Phase Transformations in Metals and Alloys, Chapter 4. This is your primary textbook for this episode. The full derivation of the solute profile, the CS criterion, and the morphological stability analysis are all there.

[PROFESSOR_T]: Second: Kurz and Fisher, Fundamentals of Solidification. The advanced treatment. Chapter 3 on solute redistribution and Chapter 4 on morphological stability. If you are going into casting research, this is essential.

[PROFESSOR_T]: Third: the DoITPoMS Cambridge teaching resources — search for the solidification module. They have interactive animations of the CS boundary layer and the planar-to-cellular transition that are excellent for building intuition. Verify the URL before using — DoITPoMS modules move occasionally.

---

## OUTRO

[PROFESSOR_T]: That is Episode 4 of The Transformation Files. I am Professor T. You now understand why flat solidification fronts are unstable, how solute enrichment creates constitutional supercooling, and how to derive the solute profile from scratch.

[PROFESSOR_T]: Episode 5 covers the kinetics of solidification — nucleation rates, growth rates, and the temperature-time transformation diagrams that tie them together.

[PROFESSOR_T]: Good luck on Exam 2. You have got this.

[pause]
