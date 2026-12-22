# Chapter 109 — Vector-Valued Functions and Space Curves
*Grade 12+ Advanced · Multivariable Calculus*

## Learning Goals
By the end of this chapter you will be able to:
- Describe a space curve by a **vector-valued function** r(t) = ⟨x(t), y(t), z(t)⟩, sketch it, and parametrize curves given as intersections of surfaces.
- Take **limits, derivatives and integrals** of r(t) component by component, and apply the sum, scalar, dot-product, cross-product and chain rules.
- Find the **tangent vector**, **unit tangent vector T(t)**, tangent line and normal plane to a curve.
- Compute **arc length** and re-parametrize a curve by arc length.
- Define and compute **curvature κ**, the **principal normal N**, the **binormal B**, the **osculating plane/circle**, and **torsion τ**.
- Analyze **motion in space**: velocity, speed, acceleration, the tangential and normal components of acceleration, projectile motion and uniform circular motion.
- Prove the key facts: |r| constant ⇒ r ⟂ r′; the formula κ = |r′ × r″| / |r′|³; angular momentum is conserved under a central force.

## Vocabulary
**vector-valued function**, **space curve**, **parametrization**, **orientation**, **smooth curve**, **tangent vector**, **unit tangent vector T**, **normal plane**, **arc length**, **arc-length parameter s**, **curvature κ**, **radius of curvature**, **principal unit normal N**, **binormal B**, **TNB (Frenet–Serret) frame**, **osculating plane**, **osculating circle**, **torsion τ**, **velocity**, **speed**, **acceleration**, **tangential component aᴛ**, **normal component aɴ**, **central force**.

*Prerequisites.* Vectors, dot and cross products, lines in space (Chapters 94–95); parametric equations (Chapter 96); derivatives and integrals (Chapters 100 and 102). In single-variable calculus a function sends a number to a number. Here a function sends a number t (usually *time*) to a **vector**, so its output moves through space and traces a curve. Everything you know about derivatives will carry over — *one component at a time*.

---

## 109.1 Vector-Valued Functions and Space Curves

A **vector-valued function** of one variable is a rule r that assigns to each t in some interval I a vector

  r(t) = ⟨x(t), y(t), z(t)⟩ = x(t) **i** + y(t) **j** + z(t) **k**.

The three real functions x(t), y(t), z(t) are the **component functions**. The **domain** of r is the set of t for which *all three* components are defined. If we place the tail of r(t) at the origin, its tip (the point (x(t), y(t), z(t))) moves as t changes and traces out a **space curve** C. The equations x = x(t), y = y(t), z = z(t) are the **parametric equations** of C.

**Example 109.1 — Domain.** Find the domain of r(t) = ⟨√(4 − t²), ln(t + 1), 1/(t − 1)⟩.

*Solution.*

- √(4 − t²) needs −2 ≤ t ≤ 2
- ln(t + 1) needs t > −1
- 1/(t − 1) needs t ≠ 1
- Intersecting: −1 < t ≤ 2 with t ≠ 1, i.e. **(−1, 1) ∪ (1, 2]**. ∎

### Familiar curves in vector form

| Curve | r(t) | Notes |
|---|---|---|
| Line through P₀ with direction d | P₀ + t d = ⟨x₀ + ta, y₀ + tb, z₀ + tc⟩ | Chapter 95 |
| Circle of radius a in the xy-plane | ⟨a cos t, a sin t, 0⟩ | counter-clockwise |
| Circle of radius a in the plane z = c | ⟨a cos t, a sin t, c⟩ | |
| Circular **helix** | ⟨a cos t, a sin t, b t⟩ | coils around the z-axis, rising b units per radian |
| Ellipse | ⟨a cos t, b sin t, 0⟩ | |
| **Twisted cubic** | ⟨t, t², t³⟩ | |
| Graph y = f(x) in the plane | ⟨t, f(t)⟩ | |

![Helix with position and tangent](assets/ch109-helix-tangent.svg)

The helix ⟨cos t, sin t, t/4⟩ in the figure above lies on the cylinder x² + y² = 1 (because cos²t + sin²t = 1) and climbs steadily. This is the "shadow" idea: the xy-shadow of the curve is a circle, while the z-component adds height.

![Twisted cubic](assets/ch109-twisted-cubic.svg)

### Curves as intersections of surfaces
A curve is often described as the intersection of two surfaces. To parametrize it, pick a convenient parameter for one surface (usually an angle) and then solve for the remaining variable using the second surface.

**Example 109.2 — Cylinder and plane.** Parametrize the curve where the cylinder x² + y² = 1 meets the plane z = y + 2.

*Solution.* The cylinder gives x = cos t, y = sin t, 0 ≤ t ≤ 2π. The plane gives z = y + 2 = 2 + sin t. So

  r(t) = ⟨cos t, sin t, 2 + sin t⟩, 0 ≤ t ≤ 2π.

The curve is an **ellipse** (a tilted circle): a plane section of a cylinder. ∎

**Example 109.3 — Paraboloid and plane.** Parametrize the intersection of z = x² + y² with the plane z = 2x.

*Solution.* Substituting, x² + y² = 2x, i.e. (x − 1)² + y² = 1: a circle in the xy-shadow with centre (1, 0) and radius 1. Put x = 1 + cos t, y = sin t, then z = 2x = 2 + 2cos t:

  r(t) = ⟨1 + cos t, sin t, 2 + 2 cos t⟩. ∎

**Different parametrizations, same curve.** ⟨cos 2t, sin 2t⟩ traces the unit circle twice as fast as ⟨cos t, sin t⟩. The *curve* is the same set of points, but the *function* differs (speed and orientation differ). Later (Section 109.5) we will see how to measure what is intrinsic to the curve itself.

---

## 109.2 Limits and Continuity of r(t)

The limit of a vector-valued function is taken **componentwise**:

  lim (t→a) r(t) = ⟨ lim x(t), lim y(t), lim z(t) ⟩,

provided all three limits exist. Equivalently, lim r(t) = **L** means |r(t) − **L**| → 0 as t → a (the *distance* between the moving tip and the point L goes to 0). The two definitions agree because |r(t) − L| = √((x − L₁)² + (y − L₂)² + (z − L₃)²) is small exactly when all three coordinate differences are small.

r is **continuous at a** if lim (t→a) r(t) = r(a); equivalently, if each component is continuous at a. A continuous r traces a curve with no breaks.

**Example 109.4.** Evaluate lim (t→0) ⟨ sin 3t / t, (eᵗ − 1)/t, cos t ⟩.

*Solution.*

- Each component separately: lim sin 3t / t = 3 · lim sin 3t / (3t) = 3
- lim (eᵗ − 1)/t = 1
- lim cos t = 1
- Answer: **⟨3, 1, 1⟩**. ∎

---

## 109.3 The Derivative: Tangent Vectors

Define the derivative exactly as in one variable:

  r′(t) = lim (h→0) [ r(t + h) − r(t) ] / h

if the limit exists. The numerator r(t + h) − r(t) is a vector — it points along the **secant** from the point at time t to the point at time t + h. Dividing by h > 0 keeps its direction, and as h → 0 the secant swings to the **tangent** line.

![Secant lines approaching the tangent](assets/ch109-secant-tangent.svg)

**Theorem 109.1 (Differentiate componentwise).** If r(t) = ⟨x(t), y(t), z(t)⟩ and x, y, z are differentiable, then

  r′(t) = ⟨x′(t), y′(t), z′(t)⟩.

*Proof.* Since the limit of a vector is the vector of limits, [r(t + h) − r(t)]/h = ⟨ (x(t + h) − x(t))/h, … ⟩ has limit ⟨x′, y′, z′⟩. ∎

**Definitions.** If r′(t) exists and r′(t) ≠ 0, then r′(t) is the **tangent vector** to the curve at the point P = r(t) — it is tangent to the curve and points in the direction of increasing t. The **unit tangent vector** is

  T(t) = r′(t) / |r′(t)|.

The **tangent line** at t = t₀ is  L(u) = r(t₀) + u · r′(t₀)  (u ∈ ℝ). The plane through r(t₀) perpendicular to r′(t₀) is the **normal plane**. A curve is **smooth** if r′ is continuous and never 0 (no cusps, no stopping).

**Example 109.5 — Tangent line and normal plane.** For r(t) = ⟨t, t², t³⟩ (the twisted cubic) find T(1), the tangent line and the normal plane at the point (1, 1, 1).

*Solution.* r′(t) = ⟨1, 2t, 3t²⟩, so r′(1) = ⟨1, 2, 3⟩, |r′(1)| = √14, and T(1) = ⟨1, 2, 3⟩/√14.
Tangent line: ⟨x, y, z⟩ = ⟨1, 1, 1⟩ + u⟨1, 2, 3⟩.
Normal plane: 1(x − 1) + 2(y − 1) + 3(z − 1) = 0, i.e. **x + 2y + 3z = 6**. ∎

**Example 109.6 — Where does the tangent line hit a plane?** Where does the tangent line to the twisted cubic at t = 1 meet the plane z = 0?

*Solution.*

- Points on the line: (1 + u, 1 + 2u, 1 + 3u)
- Setting z = 0 gives u = −1/3, so the point is **(2/3, 1/3, 0)**. ∎

**Example 109.7 — Angle between two curves.** The curves r₁(t) = ⟨t, t², t³⟩ and r₂(t) = ⟨sin t, sin 2t, t⟩ both pass through the origin (at t = 0). Find the angle between them there.

*Solution.* r₁′(0) = ⟨1, 0, 0⟩ and r₂′(t) = ⟨cos t, 2 cos 2t, 1⟩, so r₂′(0) = ⟨1, 2, 1⟩. The angle between curves is the angle between their tangents:
cos θ = (1·1 + 0 + 0)/(1 · √6) = 1/√6, so θ = cos⁻¹(1/√6) ≈ **65.9°**. ∎

### Differentiation rules
Let u, v be differentiable vector functions, f a differentiable scalar function, c a constant.

1. d/dt [u + v] = u′ + v′
2. d/dt [c u] = c u′
3. d/dt [f(t) u(t)] = f′ u + f u′
4. d/dt [u · v] = u′ · v + u · v′
5. d/dt [u × v] = u′ × v + u × v′   (**keep the order** — the cross product is not commutative)
6. d/dt [u(f(t))] = f′(t) u′(f(t))   (chain rule)

*Proof of rule 4.* Write u = ⟨u₁, u₂, u₃⟩ etc. Then u · v = u₁v₁ + u₂v₂ + u₃v₃ and the ordinary product rule on each term gives (u₁′v₁ + u₁v₁′) + … = u′ · v + u · v′. Rule 5 follows the same way from the component formula for the cross product (each component is a sum of products of components). ∎

**Example 109.8 — Both ways.** Let u = ⟨t, t², 1⟩ and v = ⟨1, t, t³⟩. Compute d/dt (u · v) by the product rule and directly.

*Solution.* Directly: u · v = t + t³ + t³ = t + 2t³, so the derivative is 1 + 6t². By rule 4: u′ = ⟨1, 2t, 0⟩, v′ = ⟨0, 1, 3t²⟩; u′·v = 1 + 2t² + 0 = 1 + 2t²; u·v′ = 0 + t² + 3t² = 4t²; sum = 1 + 6t². ✓ ∎

### A key geometric fact

**Theorem 109.2.** If |r(t)| = c is constant, then r(t) · r′(t) = 0: the position vector is perpendicular to the tangent vector.

*Proof.* r · r = |r|² = c². Differentiate both sides using rule 4: r′ · r + r · r′ = 2 r · r′ = 0. ∎

*Meaning.* A particle that stays on a sphere centered at the origin always moves *tangent to the sphere*, perpendicular to the radius. The same argument shows: **if a vector function u(t) has constant length, then u ⟂ u′.** This will give us T ⟂ T′ (hence the normal vector) in Section 109.6.

---

## 109.4 Integrals of Vector-Valued Functions

Integrate componentwise:

  ∫ₐᵇ r(t) dt = ⟨ ∫ₐᵇ x(t) dt, ∫ₐᵇ y(t) dt, ∫ₐᵇ z(t) dt ⟩.

The Fundamental Theorem of Calculus holds: if R′(t) = r(t) then ∫ₐᵇ r(t) dt = R(b) − R(a). Indefinite integrals carry a **constant vector** C = ⟨C₁, C₂, C₃⟩.

**Example 109.9.** Compute ∫₀^(π/2) ⟨cos t, sin 2t, t⟩ dt.

*Solution.*

- [sin t]₀^(π/2) = 1
- ∫ sin 2t dt = [−½ cos 2t]₀^(π/2) = −½(−1) + ½(1) = 1
- ∫ t dt = π²/8
- Answer: **⟨1, 1, π²/8⟩**. ∎

**Example 109.10 — Recovering a path.** A particle has velocity v(t) = ⟨2t, 3t², 4t³⟩ and starts at r(0) = ⟨1, 2, 3⟩. Find r(t).

*Solution.*

- r(t) = ∫ v dt = ⟨t² + C₁, t³ + C₂, t⁴ + C₃⟩
- The initial condition gives C = ⟨1, 2, 3⟩, so **r(t) = ⟨t² + 1, t³ + 2, t⁴ + 3⟩**. ∎

**Example 109.11 — Two-stage initial value problem.** a(t) = ⟨6t, 2, cos t⟩, v(0) = ⟨0, 1, 0⟩, r(0) = ⟨0, 0, 0⟩.

*Solution.*

- v = ⟨3t² + A, 2t + B, sin t + C⟩
- v(0) = ⟨A, B, C⟩ = ⟨0, 1, 0⟩ gives v(t) = ⟨3t², 2t + 1, sin t⟩
- Next: r = ⟨t³ + D₁, t² + t + D₂, −cos t + D₃⟩ and r(0) = 0 forces D₁ = 0, D₂ = 0, D₃ = 1, hence **r(t) = ⟨t³, t² + t, 1 − cos t⟩**. ∎

---

## 109.5 Arc Length

Cut the curve between t = a and t = b into small pieces at t₀ = a < t₁ < … < tₙ = b and join consecutive points with chords. The chord length is |r(tᵢ) − r(tᵢ₋₁)| ≈ |r′(tᵢ)| Δt. Summing and letting the pieces shrink gives the **arc length**.

![Arc length as a limit of polygon lengths](assets/ch109-arclength-polygon.svg)

**Definition / Theorem 109.3.** For a smooth curve r(t), a ≤ t ≤ b, traced once,

  L = ∫ₐᵇ |r′(t)| dt = ∫ₐᵇ √( x′(t)² + y′(t)² + z′(t)² ) dt.

(The speed |r′| times dt is a tiny displacement; integrating adds them all.) **Special cases:** for a plane graph y = f(x), L = ∫ √(1 + f′(x)²) dx; for a polar curve see Chapter 96.

**Example 109.12 — Helix.** One turn of r(t) = ⟨3 cos t, 3 sin t, 4t⟩, 0 ≤ t ≤ 2π.

*Solution.*

- r′ = ⟨−3 sin t, 3 cos t, 4⟩, |r′| = √(9 + 16) = 5, so L = 5 · 2π = **10π ≈ 31.4**
- (Unroll the cylinder: the helix becomes the hypotenuse of a right triangle with legs 2π·3 = 6π and 2π·4 = 8π, hypotenuse 10π ✓.) ∎

**Example 109.13 — A tidy integrand.** r(t) = ⟨2t, t², ln t⟩, 1 ≤ t ≤ e.

*Solution.*

- r′ = ⟨2, 2t, 1/t⟩
- |r′|² = 4 + 4t² + 1/t² = (2t + 1/t)² (check: 4t² + 4 + 1/t² ✓)
- Therefore: |r′| = 2t + 1/t and L = ∫₁^e (2t + 1/t) dt = [t² + ln t]₁^e = (e² + 1) − 1 = **e²** ≈ 7.389. ∎

**Example 109.14 — The cycloid.** One arch of x = t − sin t, y = 1 − cos t (a wheel of radius 1 rolling), 0 ≤ t ≤ 2π.

*Solution.*

- x′ = 1 − cos t
- y′ = sin t
- |r′|² = 2 − 2cos t = 4 sin²(t/2)
- Therefore: |r′| = 2 sin(t/2) (≥ 0 on [0, 2π]) and L = [−4 cos(t/2)]₀^(2π) = 4 + 4 = **8**
- (The arch is 4 times the wheel's diameter.) ∎

**Example 109.15 — A graph.** y = x^(3/2), 0 ≤ x ≤ 4.

- y′ = (3/2)x^(1/2), so 1 + y′² = 1 + 9x/4
- L = ∫₀⁴ √(1 + 9x/4) dx = (8/27)[(1 + 9x/4)^(3/2)]₀⁴ = (8/27)(10√10 − 1) ≈ **9.073**. ∎

### Arc-length parametrization
Fix a base point t = a and define the **arc-length function**

  s(t) = ∫ₐᵗ |r′(u)| du.

By the Fundamental Theorem, ds/dt = |r′(t)| > 0 for a smooth curve, so s is strictly increasing and can be inverted: t = t(s). Substituting gives r(s) (the same curve parametrized by distance travelled). **Why bother?** In this parametrization |dr/ds| = 1: you move at unit speed, so the parameter has an *intrinsic* geometric meaning, independent of how fast a particular motion happens to traverse the curve.

**Example 109.16.** Reparametrize the conical spiral r(t) = ⟨eᵗ cos t, eᵗ sin t, eᵗ⟩ by arc length measured from t = 0.

*Solution.* r′ = eᵗ⟨cos t − sin t, sin t + cos t, 1⟩, |r′|² = e²ᵗ[(cos t − sin t)² + (sin t + cos t)² + 1] = e²ᵗ(2 + 1) = 3e²ᵗ, so |r′| = √3 eᵗ. Then s = ∫₀ᵗ √3 eᵘ du = √3(eᵗ − 1), so eᵗ = 1 + s/√3 and t = ln(1 + s/√3). Substituting:

  r(s) = ⟨ (1 + s/√3) cos(ln(1 + s/√3)), (1 + s/√3) sin(ln(1 + s/√3)), 1 + s/√3 ⟩. ∎

---

## 109.6 Curvature

How sharply does a curve bend? A straight line does not bend (κ = 0); a small circle bends a lot; a large circle only a little. We measure bending by how fast the **direction of the tangent** turns *per unit of distance travelled*.

**Definition.** The **curvature** of a smooth curve is

  κ = |dT/ds|,

the magnitude of the rate of change of the unit tangent with respect to arc length.

Since we usually have t rather than s, use the chain rule dT/dt = (dT/ds)(ds/dt):

  **κ(t) = |T′(t)| / |r′(t)|.**

**Example 109.17 — A circle of radius a.** r(t) = ⟨a cos t, a sin t⟩.

- r′ = ⟨−a sin t, a cos t⟩
- |r′| = a
- T = ⟨−sin t, cos t⟩
- T′ = ⟨−cos t, −sin t⟩
- |T′| = 1
- Therefore: κ = 1/a: **a circle of radius a has constant curvature 1/a**
- The reciprocal R = 1/κ is the **radius of curvature**.

### A more usable formula

**Theorem 109.4.** κ(t) = |r′(t) × r″(t)| / |r′(t)|³.

*Proof.* Write v = |r′| = ds/dt, so r′ = v T. Differentiating, r″ = v′T + vT′. Take the cross product with r′ = vT:

  r′ × r″ = vT × (v′T + vT′) = vv′ (T × T) + v² (T × T′) = v² (T × T′),

since T × T = 0. Because T has constant length 1, T ⟂ T′ (Theorem 109.2), so |T × T′| = |T||T′| sin 90° = |T′|. Hence |r′ × r″| = v²|T′|, and κ = |T′|/v = |r′ × r″|/v³. ∎

**Corollary (plane graph).** For y = f(x), take r(x) = ⟨x, f(x), 0⟩; then r′ × r″ = ⟨0, 0, f″⟩ and

  **κ(x) = |f″(x)| / (1 + f′(x)²)^(3/2).**

(For a *nearly flat* graph, f′ ≈ 0 and κ ≈ |f″| — the second derivative *is* the curvature to first approximation.)

**Example 109.18 — Twisted cubic.** r = ⟨t, t², t³⟩ at t = 1.

- r′ = ⟨1, 2, 3⟩, r″ = ⟨0, 2, 6⟩
- r′ × r″ = ⟨2·6 − 3·2, 3·0 − 1·6, 1·2 − 2·0⟩ = ⟨6, −6, 2⟩, |r′ × r″| = √76 = 2√19, |r′|³ = 14√14, so κ = 2√19/(14√14) = √266/98 ≈ **0.166**. ∎

**Example 109.19 — A graph.** y = sin x at x = π/2:

- y′ = 0, y″ = −1, κ = 1/1 = **1** (at the top of the sine hump it bends like a unit circle)
- For y = x² at x = 1: κ = 2/(1 + 4)^(3/2) = 2/(5√5) ≈ **0.179**.

**Example 109.20 — Helix.** For r = ⟨a cos t, a sin t, bt⟩: r′ = ⟨−a sin t, a cos t, b⟩, r″ = ⟨−a cos t, −a sin t, 0⟩; |r′| = √(a² + b²); r′ × r″ = ⟨ab sin t, −ab cos t, a²⟩, so |r′ × r″| = a√(a² + b²). Therefore

  **κ = a/(a² + b²)** (constant).

When b = 0 we recover the circle, κ = 1/a ✓. Stretching the helix (larger b) *reduces* the curvature.

### The osculating circle
At a point P of a plane curve, the circle that (i) touches the curve at P, (ii) has the same tangent there, (iii) lies on the concave side, and (iv) has radius 1/κ is called the **osculating circle** ("kissing circle"). It is the best circular approximation to the curve near P — better than the tangent line, which matches only direction. Its centre is at distance 1/κ from P in the direction of the normal N.

![Osculating circle of a parabola](assets/ch109-osculating-circle.svg)

**Example 109.21 — Maximum curvature.** For y = x² the curvature is κ(x) = 2/(1 + 4x²)^(3/2).

- Its maximum occurs at the vertex x = 0 where κ = 2 (radius of curvature ½)
- Far from the vertex, κ → 0 because the parabola looks nearly straight.

![Curvature of the parabola](assets/ch109-curvature-graph.svg)

**Example 109.22 — y = eˣ.** κ(x) = eˣ/(1 + e²ˣ)^(3/2).

- Log-differentiate: d/dx ln κ = 1 − 3e²ˣ/(1 + e²ˣ) = (1 − 2e²ˣ)/(1 + e²ˣ)
- This is zero when e²ˣ = 1/2, i.e. x = −½ ln 2 ≈ −0.347
- There κ = (1/√2)/(3/2)^(3/2) = **2√3/9 ≈ 0.385**, the maximum.

---

## 109.7 The TNB Frame, Osculating Plane and Torsion

For a smooth curve, T has constant length 1, so by Theorem 109.2 T′ ⟂ T. If T′ ≠ 0 (i.e., κ ≠ 0) define the **principal unit normal** and the **binormal**

  N(t) = T′(t)/|T′(t)|,  B(t) = T(t) × N(t).

At each point the three vectors T, N, B are mutually perpendicular unit vectors forming a right-handed moving frame — the **TNB (Frenet–Serret) frame**. N points to the *inside of the bend* (toward the centre of the osculating circle).

![TNB frame on the helix](assets/ch109-tnb-frame.svg)

* The plane through P spanned by T and N (normal vector B) is the **osculating plane**: the plane that most closely contains the curve near P.
* The plane spanned by N and B (normal vector T) is the **normal plane**.
* The plane spanned by T and B (normal vector N) is the **rectifying plane**.

**Torsion.** The binormal B is constant exactly when the curve stays in one plane. How fast B turns measures how much the curve **twists out of** its osculating plane. One shows that dB/ds is parallel to N; write dB/ds = −τ N. The number τ is the **torsion**. It can be computed by

  τ = [ (r′ × r″) · r‴ ] / |r′ × r″|².

(τ > 0 for a right-handed helix, τ < 0 for left-handed; τ = 0 for every plane curve.) The **Frenet–Serret formulas** summarize the frame's motion:

  dT/ds = κN,  dN/ds = −κT + τB,  dB/ds = −τN.

**Example 109.23 — TNB for the helix.** r = ⟨cos t, sin t, t⟩. r′ = ⟨−sin t, cos t, 1⟩, |r′| = √2, so

  T = ⟨−sin t, cos t, 1⟩/√2. T′ = ⟨−cos t, −sin t, 0⟩/√2, |T′| = 1/√2, so N = ⟨−cos t, −sin t, 0⟩ — it points horizontally straight at the z-axis.
  B = T × N = ⟨sin t, −cos t, 1⟩/√2.
Curvature: κ = |T′|/|r′| = (1/√2)/√2 = ½ (agrees with a/(a² + b²) = 1/2). Torsion: r″ = ⟨−cos t, −sin t, 0⟩, r‴ = ⟨sin t, −cos t, 0⟩, r′ × r″ = ⟨sin t, −cos t, 1⟩, (r′ × r″) · r‴ = 1, |r′ × r″|² = 2, so **τ = ½**. In general the helix ⟨a cos t, a sin t, bt⟩ has κ = a/(a² + b²) and τ = b/(a² + b²). ∎

**Example 109.24 — Osculating plane of the twisted cubic.** At (1, 1, 1): B is parallel to r′ × r″ = ⟨6, −6, 2⟩ ∥ ⟨3, −3, 1⟩.

- The osculating plane: 3(x − 1) − 3(y − 1) + (z − 1) = 0, i.e. **3x − 3y + z = 1**
- (Check: the point (1,1,1) gives 3 − 3 + 1 = 1 ✓; the tangent direction ⟨1,2,3⟩ gives 3 − 6 + 3 = 0 ✓, so the plane contains the tangent line.)
- The torsion there is τ = (r′ × r″) · r‴ / |r′ × r″|² with r‴ = ⟨0, 0, 6⟩: = 12/76 = **3/19**. ∎

---

## 109.8 Motion in Space

If r(t) is a particle's position at time t, then

* **velocity** v(t) = r′(t), a vector tangent to the path;
* **speed** |v(t)| = ds/dt;
* **acceleration** a(t) = v′(t) = r″(t);
* **distance travelled** from t = a to t = b is ∫ₐᵇ |v(t)| dt (this is the arc length — not the displacement r(b) − r(a)).

**Example 109.25.** r(t) = ⟨cos 2t, sin 2t, 3t⟩. v = ⟨−2 sin 2t, 2 cos 2t, 3⟩, speed = √(4 + 9) = √13 (constant), a = ⟨−4 cos 2t, −4 sin 2t, 0⟩, |a| = 4.

### Uniform circular motion
For r(t) = ⟨R cos ωt, R sin ωt⟩: v = ⟨−Rω sin ωt, Rω cos ωt⟩, speed = Rω, a = −ω² r. The acceleration points toward the centre with magnitude ω²R = v²/R — the **centripetal acceleration**. Note |a| ≠ 0 even though the *speed* is constant: acceleration measures change of **velocity**, a vector.

![Uniform circular motion](assets/ch109-uniform-circular.svg)

### Projectile motion
With only gravity acting (acceleration ⟨0, −g⟩, g = 9.8 m/s²), launch from height h₀ with speed v₀ at angle α above the horizontal. Integrating twice:

  v(t) = ⟨v₀ cos α, v₀ sin α − gt⟩,  r(t) = ⟨ (v₀ cos α)t, h₀ + (v₀ sin α)t − ½gt² ⟩.

![Projectile](assets/ch109-projectile.svg)

From h₀ = 0: flight time T = 2v₀ sin α/g, **range** R = v₀² sin 2α/g (maximal for α = 45°), **maximum height** H = v₀² sin²α/(2g).

**Example 109.26.** A ball is launched from the ground with v₀ = 50 m/s at α = 30°.

- T = 2(50)(0.5)/9.8 ≈ **5.10 s**
- R = 2500 · sin 60°/9.8 ≈ **220.9 m**
- H = 2500 · 0.25/19.6 ≈ **31.9 m**.

**Example 109.27 — From a height.** From 2 m high, v₀ = 20 m/s, α = 40°.

- Vertical: 2 + 20 sin 40° t − 4.9t² = 0 gives t = (12.856 + √(12.856² + 4·4.9·2))/9.8 ≈ **2.77 s** (positive root)
- Horizontal distance = 20 cos 40° · 2.77 ≈ **42.5 m**.

### Tangential and normal components of acceleration
Because v = |v| T, differentiating gives

  a = (d|v|/dt) T + |v| T′ = (d|v|/dt) T + κ|v|² N.

So  **a = aᴛ T + aɴ N**  with

  aᴛ = d|v|/dt = (r′ · r″)/|r′|  (speeding up or slowing down),
  aɴ = κ|v|² = |r′ × r″|/|r′|  (turning).

There is **no B-component**: acceleration always lies in the osculating plane. Since T ⟂ N, |a|² = aᴛ² + aɴ², so aɴ = √(|a|² − aᴛ²) can be found without computing κ.

**Example 109.28.** r = ⟨t, t², t³⟩ at t = 1:

- r′ = ⟨1, 2, 3⟩, r″ = ⟨0, 2, 6⟩
- aᴛ = (0 + 4 + 18)/√14 = 22/√14 ≈ **5.88**
- aɴ = |r′ × r″|/|r′| = 2√19/√14 ≈ **2.33**
- Check: aᴛ² + aɴ² = 484/14 + 76/14 = 40 = |r″|² = 4 + 36 ✓.

**Example 109.29 — A car on a curve.** A 1200 kg car drives at constant 25 m/s on a circular bend of radius 150 m.

- Next: aᴛ = 0 and aɴ = v²/R = 625/150 ≈ **4.17 m/s²**, requiring a sideways (friction) force F = m aɴ = **5000 N**
- Doubling the speed quadruples the required force — which is why speed limits on bends matter.

### Newton's law and central forces (Kepler's second law)
Newton's second law F = m a. If the force always points toward (or away from) the origin, F ∥ r (a **central force**, e.g. gravity from the Sun), then r × r″ = 0. Now

  d/dt (r × r′) = r′ × r′ + r × r″ = 0 + 0,

so **r × r′ = constant vector** (angular momentum per unit mass). Consequences: (i) the motion stays in a fixed plane (perpendicular to the constant vector); (ii) the area swept by r per unit time, ½|r × r′|, is constant — **Kepler's second law**: planets sweep out equal areas in equal times.

---

## Common Mistakes
1. **Differentiating the length instead of the vector.** |r′| (speed) is not |r|′; and d|v|/dt (tangential acceleration) is not |a|.
2. **Treating arc length as displacement.** Distance travelled = ∫|r′| dt, not |r(b) − r(a)|.
3. **Forgetting to divide by |r′|.** T = r′/|r′|, not r′; curvature is |T′|/|r′|, not |T′|.
4. **Using the wrong curvature formula**: κ = |f″|/(1 + f′²)^(3/2), not |f″| (the exponent 3/2 matters).
5. **Cross-product order**: d/dt(u × v) = u′ × v + u × v′, never v′ × u.
6. **Claiming that constant speed means zero acceleration.** Circular motion at constant speed has aɴ = v²/R ≠ 0.
7. **Confusing a curve with a parametrization.** ⟨cos 2t, sin 2t⟩ and ⟨cos t, sin t⟩ are different functions for the same set of points.
8. **Dropping the constant vector** in vector integrals (an arbitrary *vector* C, with three constants).

---

## Practice Sets

### Level A — Skills
1. Find the domain of r(t) = ⟨ ln(t + 1), √(4 − t²), 1/(t − 1) ⟩.
2. Evaluate lim (t→0) ⟨ sin 3t / t, (eᵗ − 1)/t, cos t ⟩ and lim (t→∞) ⟨ (2t + 1)/(t − 3), e^(−t), 1/t ⟩.
3. Differentiate r(t) = ⟨ t e^(2t), cos 3t, t³ ⟩.
4. For r(t) = ⟨ eᵗ, e^(−t), √2 t ⟩ find r′(0), |r′(t)|, T(0) and the tangent line at t = 0.
5. Compute ∫₀^(π/2) ⟨ cos t, sin 2t, t ⟩ dt.
6. Find r(t) if r′(t) = ⟨ 2t, 3t², 4t³ ⟩ and r(0) = ⟨ 1, 2, 3 ⟩.
7. Find the length of r(t) = ⟨ 3 cos t, 3 sin t, 4t ⟩ for 0 ≤ t ≤ 2π.
8. Find the curvature of a circle of radius 5, and of y = x² at x = 1.
9. For r(t) = ⟨ cos 2t, sin 2t, 3t ⟩ find velocity, speed and acceleration.
10. Parametrize the intersection of the paraboloid z = x² + y² with the plane z = 2x.
11. For u = ⟨ t, t², 1 ⟩ and v = ⟨ 1, t, t³ ⟩ verify the product rule for u · v.
12. Find the normal plane to the helix r(t) = ⟨ cos t, sin t, t ⟩ at t = π.

### Level B — Applications and Reasoning
13. Reparametrize r(t) = ⟨ eᵗ cos t, eᵗ sin t, eᵗ ⟩ by arc length from t = 0 and find the length for 0 ≤ t ≤ ln 2.
14. Find the curvature of the plane spiral r(t) = ⟨ eᵗ cos t, eᵗ sin t ⟩. What happens as t → ∞?
15. For the twisted cubic ⟨t, t², t³⟩ at t = 1 find (a) κ, (b) the osculating plane, (c) τ.
16. Find the point of maximum curvature on y = eˣ and the maximum value.
17. A ball is thrown with v₀ = 40 m/s at 35° above the horizontal from ground level. Find the time of flight, range and maximum height (g = 9.8).
18. A ball is hit from 2 m above ground at 20 m/s and 40°. When and how far from the start does it land?
19. For r(t) = ⟨ 2t, t², ⅓t³ ⟩ find aᴛ and aɴ at general t. What is |a|?
20. Prove that for the graph y = f(x), κ = |f″|/(1 + f′²)^(3/2).
21. A 1200 kg car travels at 25 m/s on a circular bend of radius 150 m. Find aɴ and the friction force needed.
22. Show that if |r(t)| is constant then r ⟂ r′. Give a physical interpretation.
23. Show that a particle moving with constant speed has a ⟂ v. Then explain why the aᴛ-component is zero.
24. Find where the tangent line to the twisted cubic at t = 1 meets the plane z = 0.

### Level C — Challenge / HOTS
25. Prove Kepler's second law: if r″ ∥ r then r × r′ is constant, hence the motion is planar and sweeps equal areas in equal times.
26. Prove that a smooth curve with κ ≡ 0 is a straight line.
27. Prove that the helix ⟨a cos t, a sin t, bt⟩ has κ = a/(a² + b²) and τ = b/(a² + b²) (so τ/κ = b/a is constant — Lancret's theorem).
28. Show that the osculating circle of y = x² at the vertex has radius ½ and centre (0, ½). Where does the osculating circle at x = 1 have its centre? (Use κ and N.)
29. Find the length of r(t) = ⟨ √2 t, eᵗ, e^(−t) ⟩ for 0 ≤ t ≤ 1.
30. Using dT/ds = κN and dB/ds = −τN, prove dN/ds = −κT + τB.
31. Show that the Archimedean spiral r(t) = ⟨ t cos t, t sin t ⟩ has κ = (t² + 2)/(t² + 1)^(3/2). What is the limiting behaviour as t → ∞?
32. For the ellipse ⟨ a cos t, b sin t ⟩ with a > b show the curvature at (a, 0) is a/b² and at (0, b) is b/a². For a = 5, b = 3 evaluate both, and say where the ellipse is "sharpest".

---

## Chapter Summary
- **r(t) = ⟨x, y, z⟩** traces a space curve; limits, derivatives and integrals are **componentwise**.
- r′(t) is the **tangent vector** (velocity); T = r′/|r′|; the tangent line is r(t₀) + u r′(t₀).
- Rules: product, dot-product and cross-product rules; **|r| const ⇒ r ⟂ r′**.
- **Arc length** L = ∫|r′| dt; s(t) = ∫|r′|; the arc-length parametrization has unit speed.
- **Curvature** κ = |T′|/|r′| = |r′ × r″|/|r′|³; for graphs κ = |f″|/(1 + f′²)^(3/2); circle κ = 1/a.
- **N = T′/|T′|, B = T × N**; osculating plane ⟂ B; torsion τ = (r′ × r″)·r‴/|r′ × r″|².
- **Motion:** v = r′, a = r″ = aᴛT + aɴN with aᴛ = d|v|/dt, aɴ = κ|v|²; projectile range v₀² sin 2α/g; central forces conserve r × r′.

---

## Answer Key

**Level A**
1. t + 1 > 0, 4 − t² ≥ 0, t ≠ 1 ⇒ **(−1, 1) ∪ (1, 2]**.
2. First: **⟨3, 1, 1⟩**. Second: **⟨2, 0, 0⟩** (since (2t + 1)/(t − 3) → 2).
3. **r′ = ⟨ e^(2t)(1 + 2t), −3 sin 3t, 3t² ⟩**.
4. r′ = ⟨eᵗ, −e^(−t), √2⟩
   - r′(0) = ⟨1, −1, √2⟩
   - |r′|² = e²ᵗ + e^(−2t) + 2 = (eᵗ + e^(−t))², so **|r′| = eᵗ + e^(−t)** (= 2 at 0)
   - T(0) = ⟨½, −½, √2/2⟩
   - Tangent line ⟨1, 1, 0⟩ + u⟨1, −1, √2⟩.
5. **⟨1, 1, π²/8⟩**.
6. **r = ⟨t² + 1, t³ + 2, t⁴ + 3⟩**.
7. |r′| = 5, so **10π**.
8. **1/5**; and **2/(5√5) ≈ 0.179**.
9. v = ⟨−2 sin 2t, 2 cos 2t, 3⟩; speed **√13**; a = ⟨−4 cos 2t, −4 sin 2t, 0⟩ (|a| = 4).
10. x² + y² = 2x ⇒ (x − 1)² + y² = 1: **r = ⟨1 + cos t, sin t, 2 + 2cos t⟩**, 0 ≤ t ≤ 2π.
11. u·v = t + 2t³ ⇒ derivative 1 + 6t²; u′·v + u·v′ = (1 + 2t²) + 4t² = 1 + 6t² ✓.
12. At t = π: point (−1, 0, π), r′ = ⟨0, −1, 1⟩. Normal plane: −(y − 0) + (z − π) = 0, i.e. **z − y = π**.

**Level B**
13. |r′| = √3 eᵗ; s = √3(eᵗ − 1); t = ln(1 + s/√3). For 0 ≤ t ≤ ln 2, s = √3(2 − 1) = **√3 ≈ 1.732**.
14. r′ = eᵗ⟨cos t − sin t, sin t + cos t⟩, |r′| = √2 eᵗ
   - r″ = eᵗ⟨−2 sin t, 2 cos t⟩
   - r′ × r″ (z-component) = e²ᵗ[(cos t − sin t)(2cos t) + (sin t + cos t)(2 sin t)] = 2e²ᵗ
   - Therefore: κ = 2e²ᵗ/(2√2 e³ᵗ) = **e^(−t)/√2**, → 0 as t → ∞ (the spiral flattens out as it expands).
15. (a) **√266/98 ≈ 0.166**; (b) **3x − 3y + z = 1**; (c) **τ = 3/19**.
16. κ(x) = eˣ/(1 + e²ˣ)^(3/2); max at **x = −½ ln 2**, κ_max = **2√3/9 ≈ 0.385** (point (−0.347, 0.707)).
17. T = 2(40) sin 35°/9.8 ≈ **4.68 s**; R = 1600 sin 70°/9.8 ≈ **153.4 m**; H = 1600 sin²35°/19.6 ≈ **26.9 m**.
18. Solve 2 + 12.856t − 4.9t² = 0: t ≈ **2.77 s**; distance 20 cos 40° · 2.77 ≈ **42.5 m**.
19. r′ = ⟨2, 2t, t²⟩, |r′| = √(4 + 4t² + t⁴) = **t² + 2**
   - r″ = ⟨0, 2, 2t⟩, |a|² = 4 + 4t²
   - aᴛ = d|v|/dt = **2t**
   - aɴ = √(4 + 4t² − 4t²) = **2**
   - |a| = 2√(1 + t²).
20. Outline: r = ⟨x, f(x), 0⟩; r′ = ⟨1, f′, 0⟩, r″ = ⟨0, f″, 0⟩; r′ × r″ = ⟨0, 0, f″⟩; |r′| = √(1 + f′²); apply Theorem 109.4.
21. aɴ = 625/150 ≈ **4.17 m/s²**; F = 1200 · 4.17 = **5000 N**.
22. Outline: differentiate r · r = c²: 2r · r′ = 0. Physically, a particle on a sphere centred at the origin always moves tangent to the sphere.
23. |v|² = v · v is constant ⇒ 0 = d/dt(v · v) = 2 v · a ⇒ a ⟂ v. In a = aᴛT + aɴN, aᴛ = d|v|/dt = 0 (speed is constant), so a is purely normal.
24. **(2/3, 1/3, 0)**.

**Level C**
25. d/dt (r × r′) = r′ × r′ + r × r″ = 0 + r × r″ = 0 because r″ ∥ r
   - Therefore: r × r′ = **h** constant
   - r ⟂ **h** always ⇒ r lies in the plane through the origin perpendicular to **h** (planar motion)
   - In time dt the position vector sweeps a thin triangle of area ½|r × r′ dt| = ½|**h**| dt — constant per unit time.
26. κ = |T′|/|r′| = 0 ⇒ T′ = 0 ⇒ T = constant unit vector **d**. Then r′ = |r′| **d**, so r(t) = r(a) + (∫|r′|) **d**, i.e. the curve is a straight line in direction **d**.
27. r′ = ⟨−a sin t, a cos t, b⟩
   - r″ = ⟨−a cos t, −a sin t, 0⟩
   - r‴ = ⟨a sin t, −a cos t, 0⟩
   - r′ × r″ = ⟨ab sin t, −ab cos t, a²⟩
   - |r′ × r″| = a√(a² + b²)
   - |r′|³ = (a² + b²)^(3/2) ⇒ κ = a/(a² + b²)
   - (r′ × r″) · r‴ = a²b sin²t + a²b cos²t + 0 = a²b
   - τ = a²b/(a²(a² + b²)) = b/(a² + b²)
   - Ratio τ/κ = b/a.
28. y = x²: κ(0) = 2 ⇒ R = ½
   - At the vertex the normal N = ⟨0, 1⟩, so centre = (0, 0) + ½⟨0, 1⟩ = **(0, ½)**
   - At x = 1: y′ = 2, y″ = 2, κ = 2/5^(3/2) ⇒ R = 5√5/2 ≈ 5.59
   - Tangent ⟨1, 2⟩/√5, N = ⟨−2, 1⟩/√5 (points to the concave side)
   - Centre = (1, 1) + (5√5/2)⟨−2, 1⟩/√5 = (1, 1) + ⟨−5, 5/2⟩ = **(−4, 7/2)**.
29. r′ = ⟨√2, eᵗ, −e^(−t)⟩; |r′|² = 2 + e²ᵗ + e^(−2t) = (eᵗ + e^(−t))²; L = ∫₀¹ (eᵗ + e^(−t)) dt = e − e^(−1) = **2 sinh 1 ≈ 2.350**.
30. B = T × N is the third vector of an orthonormal frame, so N = B × T
   - Differentiate: dN/ds = (dB/ds) × T + B × (dT/ds) = (−τN) × T + B × (κN) = −τ(N × T) + κ(B × N)
   - Since T × N = B, N × T = −B, and B × N = −T (right-handed frame)
   - Therefore: dN/ds = τB − κT ✓.
31. r′ = ⟨cos t − t sin t, sin t + t cos t⟩, |r′|² = 1 + t²
   - r″ = ⟨−2 sin t − t cos t, 2 cos t − t sin t⟩
   - z-component of r′ × r″ = (cos t − t sin t)(2cos t − t sin t) − (sin t + t cos t)(−2 sin t − t cos t) = 2 + t²
   - Therefore: κ = (t² + 2)/(1 + t²)^(3/2) ≈ 1/t for large t (the spiral's turns become almost circular of radius ≈ t).
32. r′ = ⟨−a sin t, b cos t⟩, r″ = ⟨−a cos t, −b sin t⟩, z-comp of cross = ab
   - κ = ab/(a² sin²t + b² cos²t)^(3/2)
   - At t = 0 (point (a,0)): ab/b³ = **a/b²**
   - At t = π/2 (point (0,b)): ab/a³ = **b/a²**
   - For a = 5, b = 3: **5/9 ≈ 0.556** and **3/25 = 0.12**
   - The ellipse is sharpest at the ends of the major axis.
