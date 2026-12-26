---
channel: oke2
series: "The Transformation Files"
episode: 6
title: "Diffusion Cheat Sheet"
format: cheatsheet
created: "2026-03-24"
---

# Episode 6 Cheat Sheet — Diffusion
**MEMS 1063 Exam 2 | Chapter 2**

---

## THE TWO FICK'S LAWS

| Law | Equation | When to Use |
|-----|---------|------------|
| **First Law** | J = −D × (dC/dx) | Steady state — profile not changing with time |
| **Second Law** | ∂C/∂t = D × ∂²C/∂x² | Transient — profile evolving with time |

**Units:** J [mol/m²·s] · D [m²/s] · dC/dx [mol/m⁴] · C [mol/m³ or wt%]

---

## SEMI-INFINITE SOLID SOLUTION (most common exam equation)

$$\frac{C(x,t) - C_0}{C_s - C_0} = 1 - \text{erf}\!\left(\frac{x}{2\sqrt{Dt}}\right)$$

- **C₀** = initial bulk composition (throughout material before treatment)
- **Cₛ** = surface composition (held constant; boundary condition)
- **x** = depth [**meters**]
- **t** = time [**seconds**]
- **D** = diffusivity [m²/s] at temperature T
- **2√(Dt)** = diffusion length — memorize this expression

### erf Table (Exam Essential)

| z | erf(z) | | z | erf(z) |
|---|--------|-|---|--------|
| 0 | 0 | | 1.00 | 0.843 |
| 0.25 | 0.276 | | 1.25 | 0.923 |
| 0.50 | 0.520 | | 1.50 | 0.966 |
| 0.75 | 0.711 | | 2.00 | 0.995 |

**Memory anchors:** erf(0) = 0 · erf(0.5) ≈ 0.52 · erf(1.0) ≈ 0.84 · erf(∞) = 1

---

## ARRHENIUS EQUATION

$$D = D_0 \exp\!\left(\frac{-Q}{RT}\right)$$

- **D₀** = pre-exponential [m²/s]
- **Q** = activation energy [J/mol] — always positive
- **R** = 8.314 J/mol·K — memorize
- **T** = **Kelvin** — ALWAYS convert (T[K] = T[°C] + 273)

### Q from Two Measurements (Problem 2.2 type)

$$Q = \frac{-R \cdot \ln(D_1/D_2)}{1/T_1 - 1/T_2}$$

**Sign check:** If D₁ < D₂ and T₁ < T₂, then D₁/D₂ < 1, ln is negative, denominator is positive → Q is positive. ✓

---

## REFERENCE D₀ AND Q VALUES

| System | D₀ (m²/s) | Q (kJ/mol) | Mechanism | Key Application |
|--------|----------|-----------|---------|--------------|
| C in γ-Fe | 2.0 × 10⁻⁵ | 142 | Interstitial | Carburizing |
| Fe self-diff. in γ-Fe | 4.9 × 10⁻⁵ | 284 | Vacancy | Sintering, grain growth |
| Cu in Al | 6.5 × 10⁻⁵ | 136 | Vacancy | Age hardening |
| Al self-diff. | 1.7 × 10⁻⁴ | 142 | Vacancy | Recovery, creep |

---

## HOMOGENIZATION TIME

$$t_{\text{hom}} \approx \frac{(\lambda/2)^2}{\pi^2 \cdot D_S}$$

- **λ** = secondary dendrite arm spacing [m]
- **D_S** = solid diffusivity at homogenization T [m²/s]
- **π²** ≈ 9.87
- **Scaling rule:** t ∝ λ² — halving dendrite arm spacing cuts time by **4×**

---

## DIFFUSION MECHANISMS

| Mechanism | Diffuser | Q | Speed | Vacancy? |
|-----------|---------|---|-------|---------|
| **Vacancy** | Substitutional metals | High | Slow | Yes |
| **Interstitial** | C, N, H | Low | Fast | No |
| **Grain boundary** | Any along GB | Very low | Very fast | No |

**Interstitial is faster because:** no vacancy required + lower Q + more available jump sites

---

## WORKED PROBLEM ANSWERS

### Problem 2.1 — Carburization (950°C, 4 h, x = 1 mm)
- Given: C₀ = 0.2 wt%, Cₛ = 1.0 wt%, T = 1223 K, t = 14,400 s
- D = 1.72 × 10⁻¹¹ m²/s
- Dt = 2.47 × 10⁻⁷ m² → 2√(Dt) = 9.94 × 10⁻⁴ m
- z = 0.001 / 0.000994 = 1.006 → erf(1.006) ≈ 0.847
- **(C − 0.2)/(0.8) = 0.153 → C = 0.322 wt% C**

### Problem 2.2 — Find Q from two D values
- D₁ = 5.9 × 10⁻¹² at 1173 K; D₂ = 2.3 × 10⁻¹¹ at 1273 K
- ln(D₁/D₂) = −1.360
- 1/T₁ − 1/T₂ = 6.70 × 10⁻⁵ K⁻¹
- **Q = 8.314 × 1.360 / 6.70 × 10⁻⁵ = 169 kJ/mol**

### Problem 2.6 — Homogenization (Al-4Cu, λ = 100 μm, 500°C)
- D_S(500°C) = 6.5 × 10⁻⁵ × exp(−21.16) = 4.16 × 10⁻¹⁴ m²/s
- (λ/2)² = 2.5 × 10⁻⁹ m²
- **t_hom = 2.5 × 10⁻⁹ / (9.87 × 4.16 × 10⁻¹⁴) ≈ 6,080 s ≈ 100 min**
- Industry uses 8–24 h for full homogenization with margin

---

## COMMON EXAM MISTAKES

| Mistake | Fix |
|---------|-----|
| Using T in °C in Arrhenius | Always add 273: T[K] = T[°C] + 273 |
| Using x in mm in erf solution | Convert: x[m] = x[mm] / 1000 |
| Using t in hours | Convert: t[s] = t[h] × 3600 |
| Q comes out negative | Recheck 1/T₁ − 1/T₂ sign — should be positive if T₁ < T₂ |
| Wrong D system | Identify mechanism: interstitial (C,N,H) vs. substitutional (metals) |
| Forgetting π² in homogenization | t_hom = (λ/2)² / (π² × D_S), NOT (λ/2)²/D_S |

---

## CONNECTION TO SOLIDIFICATION (Exam Integrative Questions)

| Solidification Concept | Diffusion Connection |
|----------------------|---------------------|
| Scheil equation (D_S = 0) | D_L / D_S ≈ 10⁸ at melting point — assumption valid |
| Constitutional supercooling δ = D_L/v | Liquid diffusivity sets boundary layer thickness |
| Homogenization after casting | t ∝ (λ/2)² / D_S — finer dendrites → faster |
| Age hardening (Al-Cu) | D_Cu too small at RT to form precipitates; significant at 130–180°C |

---

*Cheat Sheet — Episode 6 | The Transformation Files | OKE2 | 2026-03-24*
