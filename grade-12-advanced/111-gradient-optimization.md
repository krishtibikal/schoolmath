# Chapter 111 — Gradient, Directional Derivatives and Optimization
*Grade 12+ Advanced · Multivariable Calculus*

## Learning Goals
By the end of this chapter you will be able to:
- Define **differentiability** of f(x, y), and use the **linearization** (tangent plane) and the **total differential** to approximate values and estimate errors.
- Compute the **gradient** ∇f and the **directional derivative** D_u f = ∇f · u, and explain why ∇f points in the direction of steepest ascent and is perpendicular to level curves/surfaces.
- Find **tangent planes and normal lines** to graphs z = f(x, y) and to level surfaces F(x, y, z) = c.
- Locate and classify **critical points** with the **second derivative test** (D = fₓₓf_yy − fₓ_y²).
- Find **absolute extrema** of a continuous function on a closed bounded region.
- Solve constrained optimization problems with **Lagrange multipliers**, including problems with two constraints, and apply them to geometry, economics and **least-squares** data fitting.

## Vocabulary
**differentiable**, **linearization**, **tangent plane**, **total differential**, **gradient**, **directional derivative**, **steepest ascent**, **level curve / level surface**, **normal vector / normal line**, **critical point**, **local maximum / minimum**, **saddle point**, **discriminant D (Hessian determinant)**, **absolute (global) extrema**, **closed and bounded region**, **constraint**, **Lagrange multiplier**, **least-squares line**.

*Prerequisites.* Chapter 110 (partial derivatives, chain rule); Chapters 94–95 (dot product, planes); Chapter 101 (single-variable optimization).

---

## 111.1 Differentiability, the Tangent Plane and Linear Approximation

For y = f(x) the tangent line gives the best linear approximation: f(x) ≈ f(a) + f′(a)(x − a). For z = f(x, y) the analogue is a **tangent plane**.

**Definition (differentiable).** f is **differentiable at (a, b)** if

  f(a + Δx, b + Δy) − f(a, b) = fₓ(a, b) Δx + f_y(a, b) Δy + ε₁Δx + ε₂Δy,

where ε₁, ε₂ → 0 as (Δx, Δy) → (0, 0). In words: near (a, b) the function is well approximated by a *plane*. If fₓ, f_y are continuous near (a, b), f is differentiable there (Chapter 110), and a differentiable function is continuous.

**Tangent plane to z = f(x, y)** at (a, b, f(a, b)):

  z − f(a, b) = fₓ(a, b)(x − a) + f_y(a, b)(y − b).

The function on the right is the **linearization** L(x, y) of f at (a, b), and f(x, y) ≈ L(x, y) for (x, y) near (a, b). The plane's normal vector is ⟨fₓ, f_y, −1⟩.

![Tangent plane to z = x² + y² at (1, 1, 2)](assets/ch111-tangent-plane.svg)

**Example 111.1 — Tangent plane.** For z = x² + y² at (1, 1, 2):

- fₓ = 2x = 2, f_y = 2y = 2
- Therefore: z − 2 = 2(x − 1) + 2(y − 1), i.e. **z = 2x + 2y − 2** (figure above).

**Example 111.2 — Linear approximation.** f(x, y) = √(x² + y²) at (3, 4):

- f = 5, fₓ = x/√(x² + y²) = 3/5, f_y = 4/5
- L(x, y) = 5 + 0.6(x − 3) + 0.8(y − 4)
- Estimate f(3.05, 3.96): L = 5 + 0.6(0.05) + 0.8(−0.04) = 5 + 0.03 − 0.032 = **4.998**
- The exact value is √24.9841 ≈ 4.99841 — an error of only 4 × 10⁻⁴.

### The total differential
Let Δz be the true change in z and **dz = fₓ dx + f_y dy** the linear estimate (dx = Δx, dy = Δy). For small changes Δz ≈ dz. This is the tool for **error propagation**.

**Example 111.3 — Error estimate.** A cylinder has radius r = 5 cm and height h = 12 cm, each measured with error at most 0.1 cm and 0.2 cm.

- V = πr²h
- dV = 2πrh dr + πr² dh = 2π(60)(0.1) + π(25)(0.2) = 12π + 5π = 17π ≈ **53.4 cm³** maximum error out of V = 300π ≈ 942 cm³ (about 5.7 %)
- Notice that the error in r contributes more than the error in h, because V is more sensitive to r.

---

## 111.2 The Directional Derivative and the Gradient

The partials fₓ, f_y measure the rate of change in the directions **i** and **j** only. How fast does f change if you walk in *any* direction?

**Definition.** Let u = ⟨u₁, u₂⟩ be a **unit vector**. The **directional derivative** of f at (a, b) in the direction u is

  D_u f(a, b) = lim (h→0) [ f(a + hu₁, b + hu₂) − f(a, b) ] / h.

(For u = **i** it gives fₓ, for u = **j** it gives f_y.) The **gradient** of f is the vector

  **∇f = ⟨fₓ, f_y⟩** (and ∇f = ⟨fₓ, f_y, f_z⟩ in three variables).

**Theorem 111.1.** If f is differentiable, then **D_u f = ∇f · u**.

*Proof.* Let g(h) = f(a + hu₁, b + hu₂). Then D_u f = g′(0). By the chain rule, g′(h) = fₓ·u₁ + f_y·u₂ (evaluated at the moving point). At h = 0: D_u f = fₓ(a, b)u₁ + f_y(a, b)u₂ = ∇f · u. ∎

If the given direction is not a unit vector, **normalize it first**: u = v/|v|.

**Example 111.4.** f(x, y) = x²y + xy³ at (1, 2) in the direction of v = ⟨3, −4⟩.

- fₓ = 2xy + y³ = 4 + 8 = 12
- f_y = x² + 3xy² = 1 + 12 = 13
- ∇f(1,2) = ⟨12, 13⟩
- u = ⟨3, −4⟩/5
- D_u f = (36 − 52)/5 = **−16/5 = −3.2** (f is decreasing in that direction).

**Example 111.5 — Three variables.** f = xyz at P(1, −1, 2) in the direction from P toward Q(3, 1, 1).

- ∇f = ⟨yz, xz, xy⟩ = ⟨−2, 2, −1⟩
- PQ = ⟨2, 2, −1⟩, |PQ| = 3, u = ⟨2/3, 2/3, −1/3⟩
- D_u f = (−4 + 4 + 1)/3 = **1/3**.

![Directional derivative on a contour plot](assets/ch111-directional.svg)

### Properties of the gradient

**Theorem 111.2.** Let f be differentiable at P with ∇f(P) ≠ 0. Then, with φ the angle between ∇f and u,

  D_u f = |∇f| cos φ.

Consequently:
1. The **maximum** value of D_u f is **|∇f|**, attained when u points **in the direction of ∇f** (φ = 0): the gradient points in the direction of **steepest ascent**, and its length is the steepest slope.
2. The **minimum** is **−|∇f|** in the direction **−∇f** (steepest descent).
3. D_u f = 0 when u ⟂ ∇f (φ = 90°): there is no change in the directions tangent to the level curve.

*Proof.* D_u f = ∇f · u = |∇f||u| cos φ = |∇f| cos φ, since |u| = 1. cos φ ranges over [−1, 1]. ∎

**Example 111.6.** f(x, y) = x eʸ at P(2, 0).

- ∇f = ⟨eʸ, x eʸ⟩ = ⟨1, 2⟩
- Maximum rate: |∇f| = **√5** in direction ⟨1, 2⟩/√5
- Minimum rate: −√5 in direction ⟨−1, −2⟩/√5
- Zero rate: directions ⟂ ∇f: ±⟨2, −1⟩/√5.

**Example 111.7 — A hill.** The height of a hill is h(x, y) = 1000 − 0.01x² − 0.02y² metres.

- At (60, 40): ∇h = ⟨−0.02x, −0.04y⟩ = ⟨−1.2, −1.6⟩
- A hiker heads uphill most steeply in direction ⟨−3, −4⟩/5 (toward the summit at the origin) with slope |∇h| = **2** (a 200 % grade!, units: metres per metre).

### The gradient is perpendicular to level curves

**Theorem 111.3.** If f is differentiable and ∇f(P) ≠ 0, then ∇f(P) is **perpendicular to the level curve (or level surface) through P**.

*Proof.* Let r(t) = ⟨x(t), y(t)⟩ be a smooth curve lying on the level curve f(x, y) = c, with r(t₀) = P. Then f(x(t), y(t)) = c for all t. Differentiating with the chain rule: fₓx′ + f_yy′ = 0, i.e. ∇f · r′(t₀) = 0. So ∇f is perpendicular to the tangent vector r′ of *every* curve on the level set — hence to the level set itself. ∎

![Gradient vectors are perpendicular to level curves](assets/ch111-gradient-contours.svg)

**Consequence.** The tangent line to the level curve f(x, y) = c at (a, b) is fₓ(a, b)(x − a) + f_y(a, b)(y − b) = 0. For f = x² + 4y² at (2, 1) (level 8): ∇f = ⟨4, 8⟩, tangent line 4(x − 2) + 8(y − 1) = 0, i.e. **x + 2y = 4**.

**Curves of steepest ascent.** A path that always moves in the direction of ∇f crosses every level curve at a right angle. For f = x² + 2y², the path satisfies dy/dx = f_y/fₓ = 4y/(2x) = 2y/x, so y = Cx² — the red curves in the figure.

![Gradient flow lines cross level curves at right angles](assets/ch111-gradient-flow.svg)

---

## 111.3 Tangent Planes and Normal Lines to Level Surfaces

If S is the level surface F(x, y, z) = c and P(x₀, y₀, z₀) ∈ S with ∇F(P) ≠ 0, then by Theorem 111.3, ∇F(P) is **normal to S** at P. So

  **tangent plane:** Fₓ(P)(x − x₀) + F_y(P)(y − y₀) + F_z(P)(z − z₀) = 0;
  **normal line:** (x, y, z) = (x₀, y₀, z₀) + s ∇F(P).

(The graph z = f(x, y) is the special case F = f(x, y) − z = 0, with ∇F = ⟨fₓ, f_y, −1⟩, consistent with Section 111.1.)

**Example 111.8.** Ellipsoid x² + 2y² + 3z² = 21 at (1, 2, 2).

- ∇F = ⟨2x, 4y, 6z⟩ = ⟨2, 8, 12⟩
- Tangent plane: 2(x − 1) + 8(y − 2) + 12(z − 2) = 0 ⇒ **x + 4y + 6z = 21**
- Normal line: (1 + s, 2 + 4s, 2 + 6s).

**Example 111.9 — A property of the cone.** Show that every tangent plane to the cone z² = x² + y² passes through the origin.

- With F = x² + y² − z², ∇F = ⟨2x₀, 2y₀, −2z₀⟩
- The tangent plane at (x₀, y₀, z₀) is x₀x + y₀y − z₀z = x₀² + y₀² − z₀² = 0, and (0, 0, 0) satisfies it. ∎

---

## 111.4 Local Maxima and Minima: The Second Derivative Test

f has a **local maximum** at (a, b) if f(x, y) ≤ f(a, b) for all (x, y) near (a, b); a **local minimum** if ≥.

**Theorem 111.4 (Fermat).** If f has a local extremum at (a, b) and the partials exist there, then **fₓ(a, b) = 0 and f_y(a, b) = 0** (equivalently ∇f = 0).

*Proof.* The one-variable function g(x) = f(x, b) has a local extremum at x = a, so g′(a) = fₓ(a, b) = 0. Same for y. ∎

A point where ∇f = 0 (or where a partial does not exist) is a **critical point**. Not every critical point is an extremum. A **saddle point** is a critical point that is a max in one direction and a min in another.

**Theorem 111.5 (Second Derivative Test).** Let (a, b) be a critical point of f, with continuous second partials near it, and set

  **D = fₓₓ f_yy − (fₓ_y)²** evaluated at (a, b).

- D > 0 and fₓₓ > 0 ⇒ **local minimum**.
- D > 0 and fₓₓ < 0 ⇒ **local maximum**.
- D < 0 ⇒ **saddle point**.
- D = 0 ⇒ **inconclusive**.

*Why it works.* Near the critical point, f is approximated by its second-order Taylor form ½[fₓₓ h² + 2fₓ_y hk + f_yy k²] with h = x − a, k = y − b. If fₓₓ ≠ 0, complete the square: fₓₓh² + 2fₓ_yhk + f_yyk² = fₓₓ(h + (fₓ_y/fₓₓ)k)² + (D/fₓₓ)k². Both squares are non-negative, so the sign of the quadratic form is the sign of fₓₓ when D > 0 (a bowl or a dome); when D < 0 the two terms have opposite signs (a saddle). ∎

![Contour patterns near a minimum, a maximum and a saddle](assets/ch111-classify-critical.svg)

(D is the determinant of the **Hessian matrix** [[fₓₓ, fₓ_y],[f_yₓ, f_yy]].)

**Example 111.10.** f = x³ + y³ − 3xy.

- fₓ = 3x² − 3y = 0 and f_y = 3y² − 3x = 0 ⇒ y = x² and x = y², so x = x⁴, x = 0 or 1: critical points (0, 0), (1, 1)
- fₓₓ = 6x, f_yy = 6y, fₓ_y = −3
- D = 36xy − 9.

- (0, 0): D = −9 < 0 ⇒ **saddle**.
- (1, 1): D = 27 > 0, fₓₓ = 6 > 0 ⇒ **local minimum**, f(1, 1) = **−1**.

**Example 111.11.** f = x⁴ + y⁴ − 4xy.

- fₓ = 4x³ − 4y = 0, f_y = 4y³ − 4x = 0 ⇒ y = x³, x = y³ = x⁹: x = 0, ±1
- Points (0,0), (1,1), (−1,−1)
- D = 144x²y² − 16
- (0, 0): D = −16 ⇒ saddle
- (±1, ±1): D = 128 > 0, fₓₓ = 12 > 0 ⇒ **local minima** with f = **−2**.

**When D = 0.** The test says nothing. At the origin, f = x² + y⁴, g = x² − y⁴ and h = x² + y³ all have D = 0 (since f_yy = 0 there). Direct inspection: f has a minimum (both terms ≥ 0); g has a saddle (g(x, 0) = x² ≥ 0 while g(0, y) = −y⁴ ≤ 0); h has a saddle (h(0, y) = y³ changes sign).

**Example 111.12 — A single critical point that is only a *local* maximum.** f(x, y) = 3xeʸ − x³ − e³ʸ. fₓ = 3eʸ − 3x² = 0 and f_y = 3xeʸ − 3e³ʸ = 0. From the second, x = e²ʸ; substitute in the first: eʸ = e⁴ʸ ⇒ y = 0, x = 1. D = fₓₓf_yy − fₓ_y² = (−6x)(3xeʸ − 9e³ʸ) − (3eʸ)² = (−6)(−6) − 9 = 27 > 0, fₓₓ = −6 < 0: a local maximum with f(1, 0) = 1. But f(−10, 0) = −30 + 1000 − 1 = 969 > 1, so it is **not** an absolute maximum — in two variables a single local max need not be global (unlike one variable, where a single critical point that is a local max is global on an interval).

---

## 111.5 Absolute Extrema on Closed Bounded Regions

**Extreme Value Theorem.** If f is continuous on a closed (contains its boundary) and bounded region D, then f attains an **absolute maximum and minimum** on D.

**Procedure.**
1. Find all critical points of f **inside** D; evaluate f there.
2. Find the extreme values of f **on the boundary** (parametrize each boundary piece to reduce to one variable; include the corners).
3. Compare: the largest value is the absolute maximum, the smallest is the absolute minimum.

![Procedure for a closed region](assets/ch111-closed-region.svg)

**Example 111.13 — Rectangle.** f(x, y) = x² − 2xy + 3y on D: 0 ≤ x ≤ 3, 0 ≤ y ≤ 2.
Interior: fₓ = 2x − 2y = 0, f_y = −2x + 3 = 0 ⇒ (3/2, 3/2); f = 9/4.
Boundary:
- y = 0: f = x², 0 ≤ x ≤ 3: values 0 (at x = 0) up to 9 (at x = 3).
- y = 2: f = x² − 4x + 6, vertex at x = 2: f(2, 2) = 2; endpoints f(0, 2) = 6, f(3, 2) = 3.
- x = 0: f = 3y: from 0 to 6.
- x = 3: f = 9 − 3y: from 9 down to 3.
Candidates: 2.25, 0, 9, 2, 6, 3. **Absolute max = 9 at (3, 0); absolute min = 0 at (0, 0).**

**Example 111.14 — Triangle.** f(x, y) = x² + y² − 3x − 2y on the triangle with vertices (0, 0), (4, 0), (0, 4).
Interior critical point: fₓ = 2x − 3 = 0, f_y = 2y − 2 = 0 ⇒ (3/2, 1), f = −13/4 = −3.25.
Edges: y = 0: f = x² − 3x, min at x = 3/2: −9/4; endpoints (0,0): 0, (4,0): 4. x = 0: f = y² − 2y, min at y = 1: −1; (0, 4): 8. Hypotenuse y = 4 − x: f = 2x² − 9x + 8; min at x = 9/4: f = −17/8 ≈ −2.125 at (9/4, 7/4).
**Absolute min = −13/4 at (3/2, 1); absolute max = 8 at (0, 4).**

**Example 111.15 — Disk.** f(x, y) = x² + 2y² on x² + y² ≤ 1.

- Interior: (0, 0), f = 0
- Boundary: x² = 1 − y², f = 1 + y², y ∈ [−1, 1]: min 1 at (±1, 0), max 2 at (0, ±1)
- **Absolute min 0, absolute max 2.**

---

## 111.6 Lagrange Multipliers: Optimization with a Constraint

Problem: optimize f(x, y) (or f(x, y, z)) subject to a **constraint** g(x, y) = k. Substitution works when g can be solved for a variable, but a more powerful and symmetric method exists.

**Geometric idea.** Imagine walking along the constraint curve g = k while watching the level curves of f. At a maximum of f on the curve, you cannot climb any higher by moving along the curve, which means the curve is **tangent to a level curve** of f (otherwise you would cross into higher levels). Two curves tangent ⇒ their normals are parallel ⇒ ∇f ∥ ∇g.

![Level lines of f = x + y touching the constraint circle](assets/ch111-lagrange-tangent.svg)

**Theorem 111.6 (Lagrange).** Suppose f and g have continuous partials and ∇g ≠ 0 on the constraint g = k. If f restricted to g = k has an extremum at P, then there is a number λ (the **Lagrange multiplier**) such that

  **∇f(P) = λ ∇g(P)**.

*Proof.* Let r(t) be any smooth curve in the constraint set with r(0) = P. Then F(t) = f(r(t)) has an extremum at t = 0, so F′(0) = ∇f(P) · r′(0) = 0. Also g(r(t)) = k gives ∇g(P) · r′(0) = 0. So both ∇f(P) and ∇g(P) are perpendicular to every tangent vector r′(0) of the constraint set; in the plane (or for one constraint in space) the tangent directions form a space whose perpendicular complement is one-dimensional, spanned by ∇g(P) ≠ 0. Hence ∇f(P) = λ∇g(P). ∎

**Method.** Solve the system ∇f = λ∇g and g = k (n + 1 equations, n + 1 unknowns x, y, (z,) λ); evaluate f at all solutions; compare. (On a closed bounded constraint set, the largest value is the maximum and the smallest the minimum.)

**Example 111.16 — Rectangle (figure).** Maximize f = xy subject to x + 2y = 6.

- ∇f = ⟨y, x⟩, ∇g = ⟨1, 2⟩
- y = λ, x = 2λ ⇒ x = 2y
- Constraint: 2y + 2y = 6 ⇒ y = 3/2, x = 3, **f = 9/2**
- (Check by substitution: f = (6 − 2y)y, maximal at y = 3/2 ✓.)

![Maximize xy subject to x + 2y = 6](assets/ch111-lagrange-rectangle.svg)

**Example 111.17 — Extremes on a circle.** f = x + y on x² + y² = 1:

- ⟨1, 1⟩ = λ⟨2x, 2y⟩ ⇒ x = y = 1/(2λ)
- Next: 2x² = 1, so (x, y) = ±(1/√2, 1/√2)
- **max √2, min −√2** (figure above).

**Example 111.18 — Closest point on a plane.** Minimize x² + y² + z² subject to x + 2y + 3z = 14.

- ⟨2x, 2y, 2z⟩ = λ⟨1, 2, 3⟩ ⇒ (x, y, z) = (λ/2)(1, 2, 3)
- Constraint: (λ/2)(1 + 4 + 9) = 14 ⇒ λ = 2, point **(1, 2, 3)**, squared distance 14, distance √14
- (Compare with the distance formula |14|/√14 = √14 ✓.)

**Example 111.19 — The box.** Among rectangular boxes of surface area 24 find the largest volume.

- Maximize V = xyz subject to 2(xy + yz + zx) = 24
- ∇V = ⟨yz, xz, xy⟩, ∇g = 2⟨y + z, x + z, x + y⟩
- Multiply the equations by x, y, z respectively: xyz = 2λx(y + z) = 2λy(x + z) = 2λz(x + y)
- Therefore: x(y + z) = y(x + z) ⇒ xz = yz ⇒ x = y (as z ≠ 0)
- Similarly y = z
- Therefore: x = y = z: 6x² = 24, x = 2, **V = 8** (a cube).

**Example 111.20 — An open box.** Minimum surface area S = xy + 2xz + 2yz of an open-top box with volume xyz = 32.

- ∇S = ⟨y + 2z, x + 2z, 2x + 2y⟩ = λ⟨yz, xz, xy⟩
- Multiply the first two by x and y: x(y + 2z) = λxyz = y(x + 2z) ⇒ x = y
- Multiply 1st by x and 3rd by z: x(y + 2z) = z(2x + 2y) ⇒ xy + 2xz = 2xz + 2yz ⇒ x = 2z (with y = x)
- Next: 2z·2z·z = 32 ⇒ z = 2, x = y = 4
- **S = 16 + 16 + 16 = 48.**

**Example 111.21 — Economics (Cobb–Douglas).** Production P(x, y) = x^(1/2) y^(1/2) with labor x and capital y costing 2 and 4 per unit, budget 2x + 4y = 40.

- ∇P = λ⟨2, 4⟩: ½√(y/x) = 2λ and ½√(x/y) = 4λ
- Dividing, y/x = 1/2, so y = x/2
- The budget gives 2x + 2x = 40 ⇒ x = 10, y = 5
- **P = √50 ≈ 7.07**
- (General fact: with P = xᵃy^(1−a) the optimal spend on x is the fraction a of the budget.)
- For P = x^0.6 y^0.4 with budget 3x + 5y = 120: x = 0.6(120)/3 = 24, y = 0.4(120)/5 = 9.6, P ≈ 16.64.

### Two constraints
To optimize f(x, y, z) subject to g(x, y, z) = k and h(x, y, z) = m, solve **∇f = λ∇g + μ∇h** together with both constraints.

**Example 111.22.** Extremes of f = x + y + z on the cylinder x² + y² = 2 and the plane x + z = 1.

- ⟨1, 1, 1⟩ = λ⟨2x, 2y, 0⟩ + μ⟨1, 0, 1⟩
- Third component: 1 = μ
- First: 1 = 2λx + 1 ⇒ λx = 0
- Second: 1 = 2λy ⇒ λ ≠ 0 ⇒ x = 0
- Next: y² = 2, y = ±√2, z = 1 − x = 1
- Values: f(0, √2, 1) = **1 + √2** (max) and f(0, −√2, 1) = **1 − √2** (min)
- (Check: on the constraint set f = x + y + 1 − x = 1 + y.)

---

## 111.7 Least Squares: Fitting a Line to Data

Given data (x₁, y₁), …, (xₙ, yₙ), find the line y = mx + b minimizing the **sum of squared vertical errors** S(m, b) = Σ (yᵢ − m xᵢ − b)². Setting ∂S/∂m = 0 and ∂S/∂b = 0 gives the **normal equations**:

  m Σxᵢ² + b Σxᵢ = Σxᵢyᵢ,  m Σxᵢ + n b = Σyᵢ.

(S is a quadratic bowl in (m, b); D = 4[nΣx² − (Σx)²] > 0 by the Cauchy–Schwarz inequality, so the critical point is a minimum.)

**Example 111.23.** Data (0, 1), (1, 2), (2, 2), (3, 4).

- n = 4, Σx = 6, Σy = 9, Σx² = 14, Σxy = 0 + 2 + 4 + 12 = 18
- Equations: 14m + 6b = 18, 6m + 4b = 9
- Solve: m = 0.9, b = 0.9
- **Best-fit line y = 0.9x + 0.9.**

---

## Common Mistakes
1. **Not normalizing the direction vector** before computing D_u f = ∇f · u. (u must have length 1.)
2. **Believing ∇f points along the level curve.** It is *perpendicular* to it.
3. **Using D > 0 alone**: you must also check the sign of fₓₓ to separate max from min.
4. **Concluding a saddle when D = 0**; D = 0 is inconclusive.
5. **Ignoring the boundary** in absolute extrema problems (corners too!).
6. **Lagrange: forgetting to evaluate f at all candidate points** (and to use the constraint equation).
7. **Dividing by a variable that could be 0** while solving the Lagrange system (check that case separately).
8. **Assuming a unique local max is the absolute max** — false in ℝ² (Example 111.12).

---

## Practice Sets

### Level A — Skills
1. Find ∇f at (1, 2) for f = x³y − 2y².
2. Find D_u f for f = ln(x² + y²) at (1, 1) in the direction ⟨1, −1⟩.
3. For f = √(x + 2y) find the maximal rate of change at (2, 1) and its direction.
4. Find D_u f for f = x² + y² + z² at (1, 2, 2) in the direction from that point toward the origin.
5. Find the tangent plane to z = eˣ cos y at (0, 0, 1).
6. Find the tangent plane to x² + y² + z² = 14 at (1, 2, 3).
7. Linearize f = x eʸ at (1, 0) and use it to estimate f(1.1, −0.05). Compare with the exact value.
8. Find and classify the critical point of f = x² + y² − 4x + 6y.
9. Classify the critical point of f = x² − 4xy + y² at the origin.
10. Find and classify the critical points of f = x³ − 12x + y².
11. Find the extreme values of f = 2x + 3y on the circle x² + y² = 13.
12. Find the absolute extrema of f = x² + y² − 2x on the disk x² + y² ≤ 4.

### Level B — Applications and Reasoning
13. A hill has height h(x, y) = 1000 − 0.01x² − 0.02y² (metres). At (60, 40), in which direction is the climb steepest? What is the slope in that direction? In which direction would you walk to stay at constant height?
14. Find the tangent line to the level curve x² + 4y² = 8 at (2, 1).
15. Find the point(s) on z = x² + y² where the tangent plane is parallel to the plane 2x + 4y − z = 1.
16. Show that every tangent plane to the cone z² = x² + y² passes through the origin.
17. Minimize the squared distance from the origin to the hyperbola xy = 1 (find the closest points).
18. An open-top box has volume 32 m³. Find the dimensions that minimize the surface area (material).
19. Find the dimensions of the largest-area rectangle with sides parallel to the axes that can be inscribed in the ellipse x²/a² + y²/b² = 1.
20. Find the absolute extrema of f = x² − xy + y² on the unit disk x² + y² ≤ 1.
21. Find the least-squares line through (1, 2), (2, 3), (3, 5), (4, 6).
22. A firm's output is P = x^0.6 y^0.4 with budget 3x + 5y = 120. Find the best (x, y) and P.
23. Maximize xyz subject to x + y + z = 12 and state the AM–GM inequality it illustrates.
24. Find and classify the critical points of f = sin x + sin y + sin(x + y) in 0 < x, y < π/2. (Hint: the symmetric point x = y = π/3.)

### Level C — Challenge / HOTS
25. Prove that ∇f is perpendicular to level curves (use r(t) on the curve and the chain rule).
26. Prove that the maximum value of D_u f is |∇f| and occurs in the direction of ∇f.
27. Prove the second derivative test (outline): complete the square in the quadratic form ½(fₓₓh² + 2fₓ_yhk + f_yyk²).
28. Classify the critical point (0, 0) of f = x² + y⁴, g = x² − y⁴, h = x² + y³ (all have D = 0).
29. Find and classify all critical points of f = 3x − x³ − 2y² + y⁴.
30. Find the extreme values of f = x + y + z subject to x² + y² = 2 and x + z = 1 (two constraints).
31. Among all triangles with a given perimeter 2s, prove the equilateral triangle has the largest area (Heron's formula + Lagrange multipliers, or AM–GM).
32. Show that f = 3xeʸ − x³ − e³ʸ has exactly one critical point, which is a local maximum but not an absolute maximum.

---

## Chapter Summary
- **Linearization:** f ≈ f(a, b) + fₓ(x − a) + f_y(y − b); tangent plane to a graph; **dz = fₓdx + f_ydy** for error estimates.
- **Gradient** ∇f = ⟨fₓ, f_y, (f_z)⟩; **D_u f = ∇f · u** (u a unit vector) = |∇f| cos φ.
- ∇f points to **steepest ascent**, has length equal to the steepest slope, and is **⟂ to level curves/surfaces**; tangent plane to F = c: ∇F(P) · (X − P) = 0.
- **Critical points:** ∇f = 0. **Second derivative test:** D = fₓₓf_yy − fₓ_y² (>0 & fₓₓ>0 min; >0 & fₓₓ<0 max; <0 saddle; =0 inconclusive).
- **Absolute extrema on a closed bounded region:** compare interior critical points, boundary extrema, and corners.
- **Lagrange:** ∇f = λ∇g with g = k (two constraints: ∇f = λ∇g + μ∇h); least squares uses ∂S/∂m = ∂S/∂b = 0.

---

## Answer Key

**Level A**
1. ∇f = ⟨3x²y, x³ − 4y⟩ = **⟨6, −7⟩** at (1, 2).
2. ∇f = ⟨2x, 2y⟩/(x² + y²) = ⟨1, 1⟩; u = ⟨1, −1⟩/√2; D_u f = **0** (u is tangent to the level curve x² + y² = 2).
3. ∇f = ⟨1, 2⟩/(2√(x + 2y)) = ⟨1, 2⟩/4 at (2, 1) (x + 2y = 4); max rate **√5/4 ≈ 0.559** in direction ⟨1, 2⟩/√5.
4. ∇f = ⟨2, 4, 4⟩; u = ⟨−1, −2, −2⟩/3; D_u f = (−2 − 8 − 8)/3 = **−6**.
5. fₓ = eˣcos y = 1, f_y = −eˣ sin y = 0: **z = 1 + x**.
6. **x + 2y + 3z = 14**.
7. f = 1, fₓ = eʸ = 1, f_y = x eʸ = 1: L = 1 + (x − 1) + y. L(1.1, −0.05) = 1 + 0.1 − 0.05 = **1.05**; exact 1.1e^(−0.05) ≈ **1.0463**.
8. fₓ = 2x − 4 = 0, f_y = 2y + 6 = 0 ⇒ (2, −3); D = 4 > 0, fₓₓ = 2 > 0 ⇒ **local (and absolute) minimum f = −13**.
9. fₓₓ = 2, f_yy = 2, fₓ_y = −4; D = 4 − 16 = −12 < 0 ⇒ **saddle**.
10. fₓ = 3x² − 12 = 0 ⇒ x = ±2
   - f_y = 2y = 0 ⇒ y = 0
   - D = 6x · 2 = 12x
   - (2, 0): D = 24 > 0, fₓₓ = 12 > 0 ⇒ **local min** f = −16
   - (−2, 0): D = −24 ⇒ **saddle**.
11. ⟨2, 3⟩ = λ⟨2x, 2y⟩ ⇒ (x, y) = (1/λ)(1, 3/2); x² + y² = 13 ⇒ (2, 3) or (−2, −3). **max 13 at (2, 3), min −13 at (−2, −3)**.
12. Interior: fₓ = 2x − 2 = 0, f_y = 2y = 0 ⇒ (1, 0), f = −1
   - Boundary x² + y² = 4: f = 4 − 2x, x ∈ [−2, 2]: 0 at x = 2 and 8 at x = −2
   - **Absolute min −1 at (1, 0); absolute max 8 at (−2, 0).**

**Level B**
13. ∇h = ⟨−1.2, −1.6⟩
   - Steepest climb direction ⟨−3, −4⟩/5 (toward the summit)
   - Slope |∇h| = **2**
   - Constant height: direction ⟂ ∇h: ±⟨4, −3⟩/5 (a tangent to the contour).
14. ∇f = ⟨2x, 8y⟩ = ⟨4, 8⟩ ⇒ 4(x − 2) + 8(y − 1) = 0 ⇒ **x + 2y = 4**.
15. ∇(x² + y² − z) = ⟨2x, 2y, −1⟩ ∥ ⟨2, 4, −1⟩ ⇒ x = 1, y = 2, z = 5. Point **(1, 2, 5)**.
16. See Example 111.9: plane x₀x + y₀y − z₀z = 0 passes through (0, 0, 0).
17. Minimize x² + y² s.t. xy = 1: ⟨2x, 2y⟩ = λ⟨y, x⟩ ⇒ 2x² = λxy = λ = 2y² ⇒ x² = y²
   - With xy = 1, (1, 1) and (−1, −1)
   - Minimum squared distance **2** (distance √2).
18. Result: **x = y = 4 m, height z = 2 m; minimal area 48 m²** (Example 111.20).
19. Maximize A = 4xy s.t. x²/a² + y²/b² = 1: x = a/√2, y = b/√2 gives **dimensions √2·a by √2·b, area 2ab**. (Lagrange: ⟨4y, 4x⟩ = λ⟨2x/a², 2y/b²⟩ ⇒ y²/b² = x²/a² = ½.)
20. Interior: fₓ = 2x − y = 0, f_y = −x + 2y = 0 ⇒ (0, 0), f = 0
   - Boundary x = cos θ, y = sin θ: f = 1 − ½ sin 2θ ∈ [½, 3/2]
   - **Absolute min 0 at (0,0); absolute max 3/2** at ±(1/√2, −1/√2).
21. Σx = 10, Σy = 16, Σx² = 30, Σxy = 47; 30m + 10b = 47, 10m + 4b = 16 ⇒ m = 1.4, b = 0.5: **y = 1.4x + 0.5**.
22. ∇P = λ⟨3, 5⟩ ⇒ the optimal spend on x is 60 % of the budget: 3x = 72 ⇒ **x = 24, y = 9.6**; P = 24^0.6 · 9.6^0.4 ≈ **16.64**.
23. ⟨yz, xz, xy⟩ = λ⟨1, 1, 1⟩ ⇒ x = y = z = 4, **max 64** (boundary values where a variable is 0 give 0). It illustrates AM–GM: (x + y + z)/3 ≥ (xyz)^(1/3), so xyz ≤ 4³ = 64.
24. fₓ = cos x + cos(x + y) = 0, f_y = cos y + cos(x + y) = 0 ⇒ cos x = cos y ⇒ x = y ⇒ cos x = −cos 2x = 1 − 2cos²x, i.e. 2c² + c − 1 = 0 with c = cos x ⇒ c = ½, x = π/3
   - Point (π/3, π/3): fₓₓ = −sin x − sin(x + y) = −√3, f_yy = −√3, fₓ_y = −sin(x + y) = −√3/2
   - D = 3 − 3/4 = 9/4 > 0, fₓₓ < 0 ⇒ **local (indeed absolute) maximum**, f = 3√3/2 ≈ 2.598.

**Level C**
25. If r(t) lies in f = c with r(t₀) = P, then d/dt f(r(t)) = ∇f · r′ = 0 at t₀: ∇f ⟂ every tangent vector of the level curve.
26. D_u f = |∇f| cos φ ≤ |∇f|, with equality iff φ = 0, i.e. u = ∇f/|∇f|. (Alternatively Cauchy–Schwarz: ∇f · u ≤ |∇f||u|.)
27. fₓₓh² + 2fₓ_yhk + f_yyk² = fₓₓ(h + (fₓ_y/fₓₓ)k)² + ((fₓₓf_yy − fₓ_y²)/fₓₓ)k²
   - If D > 0 both terms have the sign of fₓₓ (positive definite or negative definite)
   - If D < 0 they have opposite signs ⇒ the form takes both signs ⇒ saddle
   - (Then use Taylor's formula with remainder to pass from the quadratic form to f.)
28. All have fₓ = 2x, so x = 0, plus f_y = 4y³ (f, g up to sign) ⇒ y = 0
   - For h: 3y² = 0
   - **f = x² + y⁴: minimum (≥ 0 = f(0,0)); g = x² − y⁴: saddle (g > 0 on the x-axis, g < 0 on the y-axis); h = x² + y³: saddle (h(0, y) = y³ changes sign).**
29. fₓ = 3 − 3x² = 0 ⇒ x = ±1
   - f_y = −4y + 4y³ = 0 ⇒ y = 0, ±1
   - D = (−6x)(−4 + 12y²)
   - Points: (1, 0): D = 24 > 0, fₓₓ = −6 ⇒ **local max f = 2**
   - (−1, 0): D = −24 ⇒ **saddle**
   - (1, ±1): D = (−6)(8) = −48 ⇒ **saddles** (f = 1)
   - (−1, ±1): D = 48 > 0, fₓₓ = 6 ⇒ **local minima f = −3**.
30. Solved in Example 111.22: **max 1 + √2 at (0, √2, 1); min 1 − √2 at (0, −√2, 1)**.
31. Let the sides be a, b, c with a + b + c = 2s and put x = s − a, y = s − b, z = s − c
   - Then x + y + z = s and Area² = s·xyz
   - Maximize xyz s.t. x + y + z = s (Lagrange or AM–GM): x = y = z = s/3 ⇒ a = b = c = 2s/3, equilateral
   - Area² = s · s³/27 ⇒ Area = s²/(3√3).
32. Computation in Example 111.12: the unique critical point is (1, 0) (local max, D = 27, fₓₓ = −6), but f(−10, 0) = 969 > 1 = f(1, 0), so it is not an absolute maximum.
