---
topic: "Constitutional Supercooling and the Instability of Flat Fronts"
episode: 4
channel: oke2
series: "The Transformation Files"
feed: the-transformation-files
chapter: "4"
hw_questions: ["Q6", "Q7"]
bloom_levels: ["Remember", "Understand", "Apply", "Analyze", "Evaluate"]
prerequisites:
  - "Binary phase diagrams — liquidus, solidus, partition coefficient K"
  - "Fick's second law and the diffusion equation"
  - "Steady-state solutions to ODEs (exponential decay form)"
  - "Mass balance at moving interfaces"
  - "Basic solidification terminology (front velocity, temperature gradient)"
  - "Concepts of supercooling and undercooling"
created: "2026-03-24"
---

# Curriculum: Episode 4 — Constitutional Supercooling and the Instability of Flat Fronts

## Learning Objectives

By the end of this episode, the listener will be able to:

| # | Objective | Bloom Level |
|---|-----------|-------------|
| LO1 | Define constitutional supercooling and distinguish it from thermal supercooling by identifying the role of solute enrichment in depressing the local liquidus temperature | Remember / Understand |
| LO2 | Derive the criterion for the onset of constitutional supercooling: G/v < -m_L × C_0 × (1−K) / (D_L × K), and explain the physical meaning of each term | Understand / Analyze |
| LO3 | Describe the four morphological regimes — planar, cellular, columnar dendritic, equiaxed dendritic — and explain the mechanism driving each transition as constitutional supercooling severity increases | Understand / Apply |
| LO4 | Derive from first principles the steady-state solute concentration profile in the liquid ahead of a solidification front: C_L(x) = (C_0/K) × [K + (1−K) × exp(−vx/D_L)], including every algebraic step and the physical meaning of each boundary condition | Analyze / Evaluate |
| LO5 | Work through HW7 Q6 (constitutional supercooling criterion — quantitative application) and HW7 Q7 (full derivation of steady-state solute profile) in exam-ready form | Apply / Analyze |

---

## Episode Arc

| Part | Title | Time (approx.) | Content |
|------|-------|----------------|---------|
| 1 | Cold Open + Hook | 0:00 – 2:30 | Lemonade ice pop analogy; preview of constitutional supercooling as the instability that shapes nearly every engineering alloy |
| 2 | Learning Objectives | 2:30 – 4:00 | Five objectives stated explicitly; exam connection to HW7 Q6 and Q7 |
| 3 | Constitutional Supercooling — Definition | 4:00 – 14:00 | Technical definition; comparison to thermal supercooling; lemonade analogy restated rigorously; four engineering examples |
| 4 | CS Criterion Derivation | 14:00 – 22:00 | Qualitative derivation of G/v < −m_L × C_0 × (1−K) / (D_L × K); physical meaning of each term; four examples of criterion application |
| 5 | Morphological Transitions | 22:00 – 28:00 | Planar → cellular → columnar dendritic → equiaxed dendritic; mechanism for each; four canonical examples |
| 6 | Exam Corner — HW7 Q6 | 28:00 – 32:00 | Full worked solution; how to apply the criterion; common errors flagged |
| 7 | HW7 Q7 — Full Derivation of Solute Profile | 32:00 – 42:00 | Every algebraic step narrated; six steps from ODE setup to final result; physical interpretation of C_L(x) |
| 8 | Exam Corner — HW7 Q7 | 42:00 – 44:00 | Exam-ready answer summary; key results to memorize |
| 9 | Summary + Further Reading + Outro | 44:00 – 45:00 | Recap of all LOs; further reading; signoff |

---

## Skill Progression

```
RECALL the definition of supercooling
  → DISTINGUISH constitutional from thermal supercooling
    → IDENTIFY the role of the partition coefficient K in solute enrichment
      → DERIVE the steady-state interface composition C_L(0) = C_0/K
        → DERIVE the full solute profile C_L(x) = (C_0/K)[K + (1-K)exp(-vx/D_L)]
          → APPLY the CS criterion G/v < -m_L × C_0 × (1-K)/(D_L × K)
            → CONNECT CS severity to morphological regime (planar/cellular/dendritic)
              → SOLVE HW7 Q6 and Q7 from scratch
```

---

## Key Concepts

| # | Concept | Definition | Episode Section |
|---|---------|------------|-----------------|
| 1 | Constitutional supercooling (CS) | Condition where liquid ahead of the solidification front is supercooled relative to its LOCAL liquidus temperature due to solute enrichment depressing that liquidus — NOT due to the temperature being below the bulk liquidus | Part 3 |
| 2 | Thermal supercooling | Supercooling caused solely by the actual temperature dropping below the equilibrium liquidus temperature of the BULK alloy composition; no composition gradient involved | Part 3 |
| 3 | Partition coefficient K | K = C_S / C_L at the interface at equilibrium; for K < 1, solute is rejected into the liquid during solidification; most engineering alloys have K < 1 | Part 3 |
| 4 | Diffusion boundary layer (delta) | The solute-enriched zone of thickness delta = D_L / v ahead of the solidification front; the region within which the solute concentration decays from C_0/K back to C_0 | Part 3 & 4 |
| 5 | Constitutional supercooling criterion | G/v < −m_L × C_0 × (1−K) / (D_L × K); the condition under which the actual temperature gradient G is insufficient to prevent CS; CS onset triggers morphological instability | Part 4 |
| 6 | Planar solidification front | Flat solid-liquid interface; stable only when G/v exceeds the CS threshold; requires very slow growth, high temperature gradient, or low solute content | Part 5 |
| 7 | Cellular solidification | Mild CS; the planar interface develops regular scallop-shaped cells with solute trapped in the intercell channels; no side branches | Part 5 |
| 8 | Columnar dendritic solidification | Moderate to severe CS; cells develop primary arms and then secondary side branches; grows preferentially along easy-growth crystallographic directions; solute trapped in interdendritic channels | Part 5 |
| 9 | Equiaxed dendritic solidification | Severe CS or additional nucleation ahead of the front (grain refiner); dendrites with random orientations grow independently; equiaxed grain structure after solidification is complete | Part 5 |
| 10 | Steady-state solute profile | C_L(x) = (C_0/K) × [K + (1−K) × exp(−vx/D_L)]; derived from the diffusion equation in the moving reference frame at steady state; describes the solute concentration in the liquid as a function of distance x ahead of the interface | Part 7 |
| 11 | Interface composition | C_L(0) = C_0/K; the solute concentration in the liquid directly at the solidification front under steady-state conditions; always enriched above C_0 for K < 1 | Part 7 |
| 12 | Moving reference frame | Coordinate system that moves with the solidification front at velocity v; converts the time-dependent diffusion equation in the lab frame to a steady-state ODE in the moving frame, with a convective v × dC/dx term | Part 7 |

---

## Free References

| Resource | URL / Location | Notes |
|----------|---------------|-------|
| Porter, Easterling & Sherif, *Phase Transformations in Metals and Alloys* | Textbook, Chapter 4 | Primary reference — solidification chapter; CS criterion and solute profiles derived in full |
| Kurz & Fisher, *Fundamentals of Solidification* | Textbook | Advanced reference; detailed treatment of morphological stability and dendritic growth |
| DoITPoMS Cambridge — Solidification | https://www.doitpoms.ac.uk/tlplib/solidification/index.php | **UNVERIFIED URL** — confirm before use; covers CS and dendrite formation with animations |
| MIT OpenCourseWare 3.40J | https://ocw.mit.edu | **UNVERIFIED — search for 3.40J or equivalent solidification module** |
| ASM Handbook Vol. 15 — Casting | American Society for Metals | Reference for practical solidification microstructures and casting defects |
