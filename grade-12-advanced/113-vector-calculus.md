# Chapter 113 — Vector Calculus
*Grade 12+ Advanced · Multivariable / Vector Calculus*

## Learning Goals
By the end of this chapter you will be able to:
- Describe and sketch vector fields, and recognise gradient (potential) fields.
- Evaluate line integrals of scalar functions ∫ f ds and of vector fields ∫ F · dr (work), in any parametrisation.
- State and use the **Fundamental Theorem for Line Integrals**; test whether a field is **conservative** and find a **potential function**.
- State, prove (for simple regions) and use **Green's theorem**, including area formulas.
- Compute the **curl** and **divergence** of a field and interpret them physically.
- Parametrise surfaces; compute surface area, scalar surface integrals and **flux** integrals.
- State and apply **Stokes' theorem** and the **Divergence (Gauss) theorem**, and see all four big theorems as one idea.

## Vocabulary
**vector field**, **gradient field**, **potential function**, **conservative field**, **flow line**, **line integral**, **arc-length element ds**, **work**, **circulation**, **path independence**, **simply connected region**, **Green's theorem**, **positively oriented boundary**, **curl** (∇ × F), **divergence** (∇ · F), **irrotational**, **incompressible (solenoidal)**, **parametric surface**, **normal vector**, **surface element dS**, **orientation**, **flux**, **Stokes' theorem**, **Divergence (Gauss) theorem**, **closed surface**.

*Prerequisites:* vector algebra, dot and cross products (Chapter 094), 3-D lines and planes (Chapter 095), vector-valued functions and arc length (Chapter 109), partial derivatives and the gradient, and multiple integrals (Chapter 112).

---

## 113.1 Vector Fields

A **vector field** assigns a vector to every point of a region: in the plane F(x, y) = ⟨P(x, y), Q(x, y)⟩, in space F(x, y, z) = ⟨P, Q, R⟩. Think of wind velocity on a weather map, the force of gravity at each point of space, or the electric field around a charge. (A scalar field, like temperature, assigns a *number* to each point.)

We draw a vector field by placing, at sample points, an arrow of the vector F at that point.

![Three vector fields: radial, rotation, saddle](assets/ch113-fields.svg)

- **F = ⟨x, y⟩** points directly away from the origin (a source).
- **F = ⟨−y, x⟩** is perpendicular to the position vector ⟨x, y⟩ — a rigid counter-clockwise rotation about the origin.
- **F = ⟨x, −y⟩** flows in along the y-axis and out along the x-axis (a saddle).

**Gradient fields.** If f(x, y, z) is a scalar function then **∇f = ⟨f_x, f_y, f_z⟩** is a vector field. It points in the direction of steepest increase of f and is perpendicular to the level curves/surfaces of f.

![∇f is perpendicular to level curves](assets/ch113-gradient.svg)

A field F that equals ∇f for some f is called **conservative**, and f is its **potential function** (physicists use −f, so that force = −∇(potential energy)). Gravity and electrostatic fields are conservative; the rotation field ⟨−y, x⟩ is not (we prove this below).

**Flow lines (integral curves)** are curves r(t) with r′(t) = F(r(t)): the path a particle follows when carried by the field. For F = ⟨−y, x⟩ they are circles about the origin.

**Example 113.1.** For f(x, y) = x² + y², ∇f = ⟨2x, 2y⟩ = 2⟨x, y⟩: the radial field, pointing away from the minimum at the origin and perpendicular to the circular level curves.

---

## 113.2 Line Integrals of Scalar Functions

Let C be a smooth curve r(t) = ⟨x(t), y(t), z(t)⟩, a ≤ t ≤ b, and f a scalar function. Chop C into small arcs of length Δs and form Σ f(Pᵢ*) Δs. The limit is the **line integral (with respect to arc length)**

  ∫_C f ds = ∫ₐᵇ f(r(t)) |r′(t)| dt,

since ds = |r′(t)| dt (Chapter 109). Interpretations: with f = 1 it is the length of C; with f = linear density λ it is the mass of a wire; with f = height it is the area of a "fence" over C.

Properties: independent of the parametrisation, and **independent of direction** (reversing C does not change ∫_C f ds because Δs is always positive).

**Example 113.2.** Evaluate ∫_C (x² + y² + z²) ds along the helix r(t) = ⟨cos t, sin t, t⟩, 0 ≤ t ≤ 2π.

*Solution.* r′ = ⟨−sin t, cos t, 1⟩, |r′| = √2. On C, x² + y² + z² = 1 + t². So
∫_C f ds = ∫₀^{2π} (1 + t²) √2 dt = √2 [t + t³/3]₀^{2π} = **√2 (2π + 8π³/3)**.

**Example 113.3 (mass of a wire).** The helix above has density λ = z. Its mass is ∫₀^{2π} t √2 dt = **2√2 π²**.

---

## 113.3 Line Integrals of Vector Fields: Work and Circulation

If a constant force F moves an object along a straight displacement d, the work is W = F · d. For a variable field along a curve C: split C into tiny displacements dr = r′(t) dt, take the component of F along each, and add:

  **∫_C F · dr = ∫ₐᵇ F(r(t)) · r′(t) dt.**

![Line integral: F · dr along C](assets/ch113-lineint.svg)

In components F = ⟨P, Q, R⟩, dr = ⟨dx, dy, dz⟩, so

  ∫_C F · dr = ∫_C P dx + Q dy + R dz.

Also ∫_C F · dr = ∫_C (F · T) ds, where T = r′/|r′| is the unit tangent: it adds up the *tangential* component of F.

Key facts:
- **Direction matters:** ∫_{−C} F · dr = −∫_C F · dr.
- It does not depend on the parametrisation, only on the oriented curve.
- For a **closed curve** the integral is written ∮_C F · dr and called the **circulation** of F around C.
- Additivity: ∫_{C₁ ∪ C₂} = ∫_{C₁} + ∫_{C₂}.

**Example 113.4 (work depends on the path).** Let F = ⟨x², xy⟩. Compute ∫_C F · dr from (0, 0) to (1, 1) along (a) the parabola y = x², (b) the line y = x.

*Solution.* (a) r(t) = ⟨t, t²⟩, r′ = ⟨1, 2t⟩, F = ⟨t², t³⟩. F · r′ = t² + 2t⁴. ∫₀¹ = 1/3 + 2/5 = **11/15**.
(b) r(t) = ⟨t, t⟩, r′ = ⟨1, 1⟩, F = ⟨t², t²⟩. F · r′ = 2t². ∫₀¹ = **2/3**.
The two values differ (11/15 ≠ 10/15), so this field is *not* conservative.

**Example 113.5 (circulation).** F = ⟨−y, x⟩ around the unit circle r = ⟨cos t, sin t⟩ (counter-clockwise):

- F · r′ = sin²t + cos²t = 1, so ∮ = **2π**
- Along the circle the field is always tangent — it "pushes" the whole way round.

---

## 113.4 The Fundamental Theorem for Line Integrals; Conservative Fields

> **Theorem (FTC for line integrals).** If F = ∇f is a continuous gradient field and C is a smooth curve from A to B, then
>   ∫_C ∇f · dr = f(B) − f(A).

*Proof.* With r(t), a ≤ t ≤ b, the chain rule gives d/dt f(r(t)) = ∇f(r(t)) · r′(t). Hence ∫_C ∇f · dr = ∫ₐᵇ (d/dt) f(r(t)) dt = f(r(b)) − f(r(a)) by the one-variable FTC. ∎

**Consequences.**
1. **Path independence:** the integral depends only on the endpoints.
2. **Closed paths:** ∮_C ∇f · dr = 0 (A = B).
3. Conversely, if ∮_C F · dr = 0 for *every* closed curve in an open connected region, then F is conservative (define f(P) = ∫ from a fixed base point to P — well defined by path independence — and differentiate). So *path independence ⇔ zero circulation on closed curves ⇔ F is a gradient field.*

![Three paths from A to B give the same value if F is conservative](assets/ch113-paths.svg)

**Testing for a conservative field.** If F = ⟨P, Q⟩ = ∇f with continuous second derivatives then P = f_x, Q = f_y, and the equality of mixed partials f_xy = f_yx forces

  ∂P/∂y = ∂Q/∂x   (plane),

and in space (for F = ⟨P, Q, R⟩) **curl F = 0**: R_y = Q_z, P_z = R_x, Q_x = P_y.

These conditions are *necessary*. They are also **sufficient when the domain is simply connected** (no holes: every closed loop can shrink to a point) — e.g. all of ℝ² or ℝ³, a disk, a ball.

**Finding a potential function.** Integrate P with respect to x to get f = ∫ P dx + g(y, z); differentiate in y and compare with Q to find g_y, and so on. In practice: guess, check by differentiating.

**Example 113.6.** F = ⟨2xy, x² + z, y + 2z⟩. Show F is conservative, find f, and compute the work from (0, 0, 0) to (1, 2, 3).

*Solution.*

- P_y = 2x = Q_x ✓, P_z = 0 = R_x ✓, Q_z = 1 = R_y ✓, so curl F = 0 on ℝ³ and F is conservative
- From f_x = 2xy: f = x²y + g(y, z)
- Next: f_y = x² + g_y = x² + z ⇒ g_y = z ⇒ g = yz + h(z)
- Next: f_z = y + h′ = y + 2z ⇒ h = z²
- Therefore: **f = x²y + yz + z²**
- Work = f(1, 2, 3) − f(0, 0, 0) = 2 + 6 + 9 = **17**.

**Example 113.7 (a field with curl 0 that is *not* conservative).** F = ⟨−y, x⟩/(x² + y²) on ℝ² \ {(0, 0)}. Here P_y = (y² − x²)/(x² + y²)² = Q_x, so "curl = 0", but around the unit circle ∮ F · dr = ∫₀^{2π} (sin²t + cos²t) dt = **2π ≠ 0**. So F is not conservative: the domain has a hole at the origin, is not simply connected, and the test fails to be sufficient. (F = ∇θ, where θ is the polar angle — which is not single-valued around the origin.)

---

## 113.5 Green's Theorem

Green's theorem converts a line integral around a closed plane curve into a double integral over the region it encloses (Chapter 112).

A simple closed curve C bounding a region D is **positively oriented** if D lies on the *left* as you traverse C (counter-clockwise for a region without holes). We write C = ∂D.

> **Green's Theorem.** Let D be a region bounded by a piecewise-smooth, simple closed, positively oriented curve C, and let P, Q have continuous partial derivatives on an open set containing D. Then
>   ∮_C P dx + Q dy = ∬_D (∂Q/∂x − ∂P/∂y) dA.

![Green's theorem: boundary circulation equals area integral; holes are handled by orienting inner boundaries clockwise](assets/ch113-green.svg)

**Proof for a region that is both Type I and Type II.** It suffices to show two separate identities.

(i) ∮_C P dx = −∬_D ∂P/∂y dA. Write D = {a ≤ x ≤ b, g₁(x) ≤ y ≤ g₂(x)}. The boundary is the bottom curve y = g₁(x) traversed left to right, the top curve y = g₂(x) traversed right to left, and vertical sides (on which dx = 0). So
∮ P dx = ∫ₐᵇ P(x, g₁(x)) dx − ∫ₐᵇ P(x, g₂(x)) dx.
On the other hand, by the FTC in y,
∬_D ∂P/∂y dA = ∫ₐᵇ [P(x, g₂(x)) − P(x, g₁(x))] dx.
These are negatives of each other ✓.

(ii) ∮_C Q dy = ∬_D ∂Q/∂x dA. Write D = {c ≤ y ≤ d, h₁(y) ≤ x ≤ h₂(y)}. Up the right curve x = h₂(y) and down the left curve x = h₁(y):
∮ Q dy = ∫_c^d Q(h₂(y), y) dy − ∫_c^d Q(h₁(y), y) dy = ∬_D ∂Q/∂x dA.
Adding (i) and (ii) gives the theorem. Regions that can be cut into such pieces follow by adding, because the integrals along the interior cuts cancel (each is traversed twice, in opposite directions). ∎

**Regions with holes.** Orient the outer boundary counter-clockwise and each inner boundary *clockwise* (keeping D on the left); Green's theorem still holds with the full boundary ∂D.

**Example 113.8.** Evaluate ∮_C xy dx + x² dy where C is the boundary of the triangle with vertices (0, 0), (1, 0), (0, 1), counter-clockwise.

*Solution.* P = xy, Q = x²; ∂Q/∂x − ∂P/∂y = 2x − x = x. ∬_D x dA = ∫₀¹ x (1 − x) dx = **1/6**.
*Check directly:* along (0,0)→(1,0): y = 0, dy = 0 ⇒ 0. Along (1,0)→(0,1): x = 1 − t, y = t: ∫₀¹ (1 − t)(1 − 2t) dt = 1 − 3/2 + 2/3 = 1/6. Along (0,1)→(0,0): x = 0 ⇒ 0. Total **1/6** ✓.

**Example 113.9 (a counter-clockwise circle).** ∮_C 3y dx + 2x dy over the unit circle: Q_x − P_y = 2 − 3 = −1, so the integral is −(area) = **−π**.

**Area by Green's theorem.** Choose P, Q so that Q_x − P_y = 1:

  **Area(D) = ∮_C x dy = −∮_C y dx = ½ ∮_C (x dy − y dx).**

**Example 113.10 (area of an ellipse).** r(t) = ⟨a cos t, b sin t⟩, 0 ≤ t ≤ 2π.

- x dy − y dx = (a cos t · b cos t + b sin t · a sin t) dt = ab dt
- Area = ½ ∫₀^{2π} ab dt = **πab**.

---

## 113.6 Curl and Divergence

For F = ⟨P, Q, R⟩ define the **del** operator ∇ = ⟨∂/∂x, ∂/∂y, ∂/∂z⟩.

**Curl:**
  curl F = ∇ × F = ⟨R_y − Q_z, P_z − R_x, Q_x − P_y⟩ (the determinant with rows **i j k**; ∂/∂x ∂/∂y ∂/∂z; P Q R).

**Divergence:**
  div F = ∇ · F = P_x + Q_y + R_z.

**Meaning.**
- **div F** is the net rate of outflow per unit volume at a point: positive at a *source*, negative at a *sink*, 0 for an **incompressible** (solenoidal) flow.
- **curl F** measures local rotation: curl F points along the axis about which a tiny paddle wheel spins fastest (right-hand rule), and |curl F| is twice the angular speed. If curl F = 0 the field is **irrotational**.

![Curl: a paddle wheel spins in a rotation field but only partly in shear](assets/ch113-curl.svg)

![Divergence: a source and a sink](assets/ch113-div.svg)

**Example 113.11.** For F = ⟨−y, x⟩ (as a 3-D field with R = 0): curl F = ⟨0, 0, 1 − (−1)⟩ = ⟨0, 0, 2⟩, div F = 0. The rotation field has a constant spin of 2 and no sources. For F = ⟨x, y⟩, div = 2, curl = 0.

**Example 113.12.** F = ⟨xy, yz, zx⟩: div F = y + z + x; curl F = ⟨0 − y, 0 − z, 0 − x⟩ = **⟨−y, −z, −x⟩**.

**Two key identities** (for C² fields):
- **curl(∇f) = 0** — gradient fields are irrotational.
- **div(curl F) = 0** — curls are incompressible.

*Proof of the first:* the components are f_zy − f_yz, f_xz − f_zx, f_yx − f_xy, each 0 by equality of mixed partials. The second is similar: div(curl F) = (R_y − Q_z)_x + (P_z − R_x)_y + (Q_x − P_y)_z = 0 (all mixed partials cancel in pairs). ∎

Also useful: ∇ · (f F) = f ∇ · F + ∇f · F, and the **Laplacian** ∇²f = div(∇f) = f_xx + f_yy + f_zz.

**Vector forms of Green's theorem.** With F = ⟨P, Q⟩ viewed in 3-D, curl F · k = Q_x − P_y, so
- **circulation form:** ∮_C F · T ds = ∬_D (curl F · k) dA;
- **flux form:** ∮_C F · n ds = ∬_D div F dA, where n is the outward unit normal (take Green's theorem with P → −Q, Q → P).
These are the 2-D versions of Stokes' theorem and the Divergence theorem.

---

## 113.7 Parametric Surfaces and Surface Integrals

A **parametric surface** is the image of r(u, v) = ⟨x(u, v), y(u, v), z(u, v)⟩ for (u, v) in a parameter region D.

- Graph z = g(x, y): r(x, y) = ⟨x, y, g(x, y)⟩.
- Sphere of radius a: r(φ, θ) = ⟨a sin φ cos θ, a sin φ sin θ, a cos φ⟩, 0 ≤ φ ≤ π, 0 ≤ θ ≤ 2π.
- Cone z = u: r(u, v) = ⟨u cos v, u sin v, u⟩.

The **tangent vectors** r_u = ∂r/∂u and r_v = ∂r/∂v span the tangent plane, and **r_u × r_v** is a normal vector.

![Parametric surface with tangent vectors and normal](assets/ch113-surface.svg)

A small parameter rectangle Δu × Δv maps to a near-parallelogram with sides r_u Δu and r_v Δv, whose area is |r_u × r_v| Δu Δv (just as the Jacobian in Chapter 112). So

  **dS = |r_u × r_v| du dv.**

> **Surface area:** A(S) = ∬_D |r_u × r_v| dA.
> **Scalar surface integral:** ∬_S f dS = ∬_D f(r(u, v)) |r_u × r_v| dA.

For a graph z = g(x, y): r_x × r_y = ⟨−g_x, −g_y, 1⟩ and dS = √(1 + g_x² + g_y²) dA.

**Example 113.13 (cone).** The cone r(u, v) = ⟨u cos v, u sin v, u⟩, 0 ≤ u ≤ 1, 0 ≤ v ≤ 2π.

- r_u = ⟨cos v, sin v, 1⟩
- r_v = ⟨−u sin v, u cos v, 0⟩
- r_u × r_v = ⟨−u cos v, −u sin v, u⟩
- |r_u × r_v| = u√2.

![Cone parametrisation](assets/ch113-cone.svg)

Area = ∫₀^{2π} ∫₀¹ u√2 du dv = **√2 π**, agreeing with πrℓ = π · 1 · √2 ✓.

**Example 113.14 (paraboloid).** Area of z = x² + y² for z ≤ 1: dS = √(1 + 4x² + 4y²) dA, so A = ∫₀^{2π} ∫₀¹ √(1 + 4r²) r dr dθ = 2π · (1/12)[(1 + 4r²)^{3/2}]₀¹ = **(π/6)(5√5 − 1) ≈ 5.33**.

**Example 113.15 (sphere).** For the sphere r(φ, θ) above, |r_φ × r_θ| = a² sin φ. Then A = ∫₀^{2π} ∫₀^π a² sin φ dφ dθ = **4πa²**, and ∬ x² dS on the unit sphere = ∫₀^{2π} ∫₀^π (sin φ cos θ)² sin φ dφ dθ = (4/3)(π) = **4π/3** (by symmetry ∬ x² = ∬ y² = ∬ z² = ⅓ · 4π).

---

## 113.8 Flux: Surface Integrals of Vector Fields

A surface is **orientable** if one can choose a continuous unit normal n at every point ("two-sided"). Choosing n is choosing an **orientation**. For a closed surface the convention is the **outward** normal; for a graph, the **upward** normal.

![A closed surface with outward normals](assets/ch113-divergence.svg)

The **flux** of F across the oriented surface S is the volume of fluid crossing S per unit time (for velocity F):

  **∬_S F · n dS = ∬_D F(r(u, v)) · (r_u × r_v) du dv**

when r_u × r_v points in the chosen direction n (otherwise change the sign). Combining n dS = (r_u × r_v) du dv absorbs the factor |r_u × r_v|.

**Graph formula.** For S: z = g(x, y), upward orientation, and F = ⟨P, Q, R⟩:
  ∬_S F · n dS = ∬_D (−P g_x − Q g_y + R) dA.

**Example 113.16.** Flux of F = ⟨x, y, z⟩ outward through the sphere of radius a.

- On the sphere n = ⟨x, y, z⟩/a, so F · n = (x² + y² + z²)/a = a
- Flux = a · 4πa² = **4πa³**
- (For a = 1: 4π.)

**Example 113.17 (paraboloid).** The flux of F = ⟨x, y, z⟩ through the paraboloid z = x² + y², z ≤ 1, with the **outward (downward)** normal.

- With r(u, v) = ⟨u cos v, u sin v, u²⟩: r_u × r_v = ⟨−2u² cos v, −2u² sin v, u⟩ (upward), F · (r_u × r_v) = −2u³ + u³ = −u³
- The outward normal is the opposite, so flux = ∫₀^{2π} ∫₀¹ u³ du dv = **π/2**
- (We confirm this by the Divergence theorem in Problem 21.)

---

## 113.9 Stokes' Theorem

Green's theorem is the case of a flat surface in the xy-plane. **Stokes' theorem** lifts it to curved surfaces in space.

> **Stokes' Theorem.** Let S be an oriented, piecewise-smooth surface bounded by a simple closed curve C = ∂S, whose orientation agrees with that of S by the **right-hand rule** (thumb along n, fingers curl along C). If F has continuous partial derivatives on a region containing S, then
>   ∮_C F · dr = ∬_S (∇ × F) · n dS.

![Stokes' theorem: right-hand rule](assets/ch113-stokes.svg)

**Meaning.** The circulation of F around the rim equals the total "microscopic rotation" (curl) accumulated across the surface: each small patch contributes its own tiny circulation; adjacent patches cancel along shared edges, leaving only the rim.

**Consequence.** ∬_S (∇ × F) · n dS depends only on the boundary curve: every surface with the same rim gives the same flux of the curl. In particular the flux of a curl through a *closed* surface is 0.

**Why it is true (graph surface).** Let S: z = g(x, y) over D, upward n, F = ⟨P, Q, R⟩. On C, dz = g_x dx + g_y dy, so
∮_C F · dr = ∮_{∂D} (P + R g_x) dx + (Q + R g_y) dy.
Apply Green's theorem to this planar integral, using the chain rule ∂/∂x[Q(x, y, g)] = Q_x + Q_z g_x, ∂/∂y[P(x, y, g)] = P_y + P_z g_y, and similarly for R(x, y, g). The mixed second derivatives R g_xy appear twice with opposite signs and cancel, leaving
∬_D [ −(R_y − Q_z) g_x − (P_z − R_x) g_y + (Q_x − P_y) ] dA,
which is exactly ∬_D curl F · ⟨−g_x, −g_y, 1⟩ dA = ∬_S curl F · n dS. ∎

**Example 113.18 (verify Stokes).** F = ⟨z, x, y⟩ and S the part of the plane x + y + z = 1 in the first octant, upward normal. Then curl F = ⟨1 − 0, 1 − 0, 1 − 0⟩ = ⟨1, 1, 1⟩.

![Stokes check on the plane x + y + z = 1](assets/ch113-stokes-plane.svg)

*Surface side:* z = 1 − x − y, g_x = g_y = −1, so ⟨−g_x, −g_y, 1⟩ = ⟨1, 1, 1⟩. curl F · ⟨1, 1, 1⟩ = 3. ∬_D 3 dA = 3 · (area of triangle 0 ≤ x, 0 ≤ y, x + y ≤ 1) = 3 · ½ = **3/2**.
*Boundary side:* C goes (1,0,0) → (0,1,0) → (0,0,1) → (1,0,0) (counter-clockwise seen from above). On each edge ∫ F · dr: edge 1: r = ⟨1 − t, t, 0⟩, r′ = ⟨−1, 1, 0⟩, F = ⟨0, 1 − t, t⟩, F · r′ = 1 − t, integral ½. Edge 2: r = ⟨0, 1 − t, t⟩, r′ = ⟨0, −1, 1⟩, F = ⟨t, 0, 1 − t⟩, F · r′ = 1 − t, integral ½. Edge 3: r = ⟨t, 0, 1 − t⟩, r′ = ⟨1, 0, −1⟩, F = ⟨1 − t, t, 0⟩, F · r′ = 1 − t, integral ½. Total **3/2** ✓.

**Example 113.19 (a hemisphere).** F = ⟨−y, x, z⟩, S = the upper unit hemisphere with outward normal, C the unit circle in the xy-plane counter-clockwise.

- curl F = ⟨0, 0, 2⟩
- Surface side: curl F · n = 2 n_z, and ∬_S n_z dS = area of the projection onto the xy-plane = π, so the flux is **2π**
- Boundary side: ∮ −y dx + x dy = ∫₀^{2π} (sin²t + cos²t) dt = **2π** ✓
- (Note how any surface with this rim — the flat disk, say — gives the same answer, which is often a shortcut.)

---

## 113.10 The Divergence (Gauss) Theorem

> **Divergence Theorem.** Let E be a solid region bounded by a closed, piecewise-smooth surface S = ∂E with **outward** unit normal n. If F has continuous partial derivatives on a region containing E, then
>   ∬_S F · n dS = ∭_E (∇ · F) dV.

**Meaning.** The net outflow through the boundary equals the total of all sources inside: div F measures source strength per unit volume.

![Closed surface E with outward normals](assets/ch113-divergence.svg)

**Why it is true (one component).** For F = ⟨0, 0, R⟩ and E = {(x, y) ∈ D, u₁(x, y) ≤ z ≤ u₂(x, y)}:
∭_E ∂R/∂z dV = ∬_D [R(x, y, u₂) − R(x, y, u₁)] dA (FTC in z).
The surface integral ∬_S R n_z dS has contributions from the top (n_z dS = +dA), the bottom (n_z dS = −dA), and the vertical sides (n_z = 0), giving the same expression. The components P and Q are handled the same way for regions simple in x and y; general solids are sums of such pieces. ∎

**Example 113.20 (verify).** F = ⟨x³, y³, z³⟩ on the unit ball.

- div F = 3(x² + y² + z²) = 3ρ²
- ∭ = ∫₀^{2π} ∫₀^π ∫₀¹ 3ρ² · ρ² sin φ dρ dφ dθ = 3 · (1/5) · 2 · 2π = **12π/5**
- The surface integral: n = ⟨x, y, z⟩, F · n = x⁴ + y⁴ + z⁴
- ∬ = 3 ∬ x⁴ dS (by symmetry) = 3 · (4π/5) = 12π/5 ✓.

**Example 113.21 (closed cylinder).** F = ⟨x, y, z⟩ on x² + y² ≤ 1, 0 ≤ z ≤ 2:

- div F = 3, volume 2π, flux = **6π**
- Directly: side F · n = x² + y² = 1 over area 4π ⇒ 4π
- Top z = 2: F · k = 2 over area π ⇒ 2π
- Bottom z = 0: F · (−k) = 0
- Total 6π ✓.

**Volume formula.** With F = ⟨x, y, z⟩ (div = 3): Vol(E) = ⅓ ∬_S ⟨x, y, z⟩ · n dS. For a sphere: ⅓ · a · 4πa² = 4πa³/3 ✓.

**Physical laws.**
- **Gauss's law:** for the electric field E = q r/|r|³ of a point charge, div E = 0 away from the origin and flux through any closed surface enclosing q is **4πq** (take the region between the surface and a tiny sphere around q; the divergence theorem shows the two fluxes are equal).
- **Continuity equation** ∂ρ/∂t + ∇ · (ρv) = 0 (conservation of mass), obtained by applying the divergence theorem to an arbitrary small volume.

---

## 113.11 One Idea, Four Theorems

| Theorem | Statement | Dimension |
|---|---|---|
| FTC | ∫ₐᵇ f′(x) dx = f(b) − f(a) | interval and its 2 endpoints |
| FTC for line integrals | ∫_C ∇f · dr = f(B) − f(A) | curve and its endpoints |
| Green | ∮_{∂D} P dx + Q dy = ∬_D (Q_x − P_y) dA | region and its boundary curve |
| Stokes | ∮_{∂S} F · dr = ∬_S curl F · n dS | surface and its boundary curve |
| Divergence | ∬_{∂E} F · n dS = ∭_E div F dV | solid and its boundary surface |

All have the form **(integral of a derivative over a region) = (integral of the original quantity over its boundary)**. In differential-forms language they are all the single statement ∫_Ω dω = ∫_{∂Ω} ω (the generalised Stokes theorem).

---

## Common Mistakes
1. **Wrong orientation.** Reversing the curve flips the sign of ∫ F · dr; Green and Stokes need the *positive* orientation (region on the left / right-hand rule). Flux through a closed surface uses the *outward* normal.
2. **Confusing ds with dt.** For scalar integrals, ds = |r′(t)| dt; do not forget |r′|. (For ∫ F · dr use r′ itself, not its length.)
3. **Applying the conservative test on a domain with a hole** (Example 113.7) — curl F = 0 is not enough.
4. **Forgetting the cross product factor**: dS ≠ du dv; it is |r_u × r_v| du dv.
5. **Using Green/Stokes/Divergence when the field is not smooth inside** (a singularity at the origin, e.g. q r/|r|³ over a surface enclosing the origin): the theorem does not apply to the full region.
6. **Mixing flux and circulation**: flux uses F · n (normal component, surface integral); circulation uses F · T (tangent component, line integral).
7. **Treating ∇ × F as a scalar or ∇ · F as a vector.** Curl is a vector; divergence is a scalar.
8. **Sign slips for the curl components**: the middle component is P_z − R_x (not R_x − P_z).

---

## Practice Sets

### Level A — Skills
1. Compute div F and curl F for F = ⟨x²y, xz, y²z⟩.
2. Find ∇f for f(x, y, z) = x²y + sin z.
3. Evaluate ∫_C (x + y) ds where C is the line segment from (0, 0) to (3, 4).
4. Evaluate ∮_C F · dr for F = ⟨y, −x⟩ around the unit circle, counter-clockwise.
5. Show that F = ⟨3x²y, x³ + 1⟩ is conservative; find f and evaluate ∫_C F · dr from (0, 0) to (2, 1).
6. Show that F = ⟨y cos x, sin x + 2y⟩ is conservative and evaluate the work from (0, 0) to (π/2, 2).
7. Use Green's theorem to evaluate ∮_C 3y dx + 2x dy, C the unit circle counter-clockwise.
8. Verify curl(∇f) = 0 for f = xyz.
9. Find the flux of F = ⟨x, y, z⟩ outward through the sphere x² + y² + z² = 4.
10. Show F = ⟨eˣ cos y, −eˣ sin y⟩ is conservative; find a potential and evaluate ∫ F · dr from (0, 0) to (1, π/2).
11. Find the area of the part of the plane 2x + 3y + 6z = 12 in the first octant, by a surface integral.
12. For the cone r(u, v) = ⟨u cos v, u sin v, u⟩, compute r_u × r_v and its magnitude.

### Level B — Applications
13. Find the work done by F = ⟨−y, x, z⟩ along the helix r(t) = ⟨cos t, sin t, t⟩, 0 ≤ t ≤ 2π.
14. A wire in the shape of the helix r(t) = ⟨cos t, sin t, t⟩, 0 ≤ t ≤ 2π, has density λ = z. Find its mass.
15. Use Green's theorem to evaluate ∮_C xy dx + (x + y) dy, where C is the boundary of the unit square [0, 1]², counter-clockwise.
16. Use Green's theorem to evaluate ∮_C (x² − y) dx + (x + y²) dy around the unit circle, counter-clockwise.
17. Use Stokes' theorem to evaluate ∮_C F · dr for F = ⟨y, z, x⟩ and C the unit circle in the xy-plane, counter-clockwise (seen from above).
18. Use the Divergence theorem to find the flux of F = ⟨x², y², z²⟩ outward through the surface of the unit cube [0, 1]³.
19. Use the Divergence theorem to find the outward flux of F = ⟨x, y, z⟩ through the closed cylinder x² + y² ≤ 1, 0 ≤ z ≤ 2.
20. Evaluate ∬_S z dS over the upper hemisphere of radius a.
21. Let S be the paraboloid z = x² + y² (0 ≤ z ≤ 1) and F = ⟨x, y, z⟩. Use the Divergence theorem (closing S with the disk z = 1) to find the flux through S with the outward (downward) normal.
22. Show that F = ⟨y², x²⟩ is not conservative, and compute ∫_C F · dr from (0, 0) to (1, 1) along y = x and along y = x² to illustrate.
23. Find a potential for F = ⟨y + z, x + z, x + y⟩ and compute the work from (0, 0, 0) to (1, 2, 3).

### Level C — Challenge / HOTS
24. **Prove** that div(curl F) = 0 for any C² field F.
25. **Prove** that if ∫_C F · dr is path independent in a region then ∮ F · dr = 0 for every closed curve in the region (and conversely).
26. **Explain** why F = ⟨−y, x⟩/(x² + y²) has curl 0 but ∮ F · dr = 2π on the unit circle, and why Green's theorem does not apply to the disk. What does Green's theorem say for a region between the unit circle and a larger circle (with the origin inside the hole)?
27. **Gauss's law.** For E = q r/|r|³, show div E = 0 for r ≠ 0, compute the flux through a sphere of radius a centred at the origin, and use the Divergence theorem to deduce that the flux through any closed surface enclosing the origin is 4πq.
28. Use Green's theorem to find the area enclosed by the astroid x = cos³t, y = sin³t, 0 ≤ t ≤ 2π.
29. Let F = ⟨−y, x, z⟩ and S the upper unit hemisphere. Verify Stokes' theorem by computing both sides (one side using the flat disk instead of S).
30. Use the Divergence theorem with F = ⟨x, y, z⟩ to show that the volume of a ball of radius a is 4πa³/3, and explain why the same formula gives, for any closed surface S enclosing E, V = ⅓ ∬_S r · n dS.

---

## Chapter Summary
- **Vector field** F = ⟨P, Q, R⟩; gradient field F = ∇f is conservative with potential f.
- **Scalar line integral** ∫_C f ds = ∫ f(r(t)) |r′(t)| dt; **vector line integral** ∫_C F · dr = ∫ F(r(t)) · r′(t) dt = ∫ P dx + Q dy + R dz (work, circulation).
- **FTC for line integrals:** ∫_C ∇f · dr = f(B) − f(A); conservative ⇔ path independent ⇔ ∮ = 0; test P_y = Q_x (curl F = 0) on a simply connected domain.
- **Green:** ∮_{∂D} P dx + Q dy = ∬_D (Q_x − P_y) dA; area = ½ ∮ (x dy − y dx).
- **Curl** ∇ × F = ⟨R_y − Q_z, P_z − R_x, Q_x − P_y⟩; **div** ∇ · F = P_x + Q_y + R_z; curl ∇f = 0; div curl F = 0.
- **Surfaces:** dS = |r_u × r_v| du dv; area = ∬ |r_u × r_v| dA; flux ∬ F · n dS = ∬ F · (r_u × r_v) dA.
- **Stokes:** ∮_{∂S} F · dr = ∬_S curl F · n dS. **Divergence:** ∬_{∂E} F · n dS = ∭_E div F dV.
- All are instances of (integral of the derivative over a region) = (integral of the function over its boundary).

---

## Answer Key
**Level A**
1. div F = ∂(x²y)/∂x + ∂(xz)/∂y + ∂(y²z)/∂z = 2xy + 0 + y² = **2xy + y²**. curl F = ⟨R_y − Q_z, P_z − R_x, Q_x − P_y⟩ = ⟨2yz − x, 0 − 0, z − x²⟩ = **⟨2yz − x, 0, z − x²⟩**.
2. **∇f = ⟨2xy, x², cos z⟩**.
3. r(t) = ⟨3t, 4t⟩, |r′| = 5: ∫₀¹ (7t)(5) dt = **35/2**.
4. F · r′ = sin t · (−sin t) − cos t · cos t = −1, so ∮ = **−2π**.
5. P_y = 3x² = Q_x ✓. f = x³y + y (f_x = 3x²y, f_y = x³ + 1). Value f(2, 1) − f(0, 0) = 8 + 1 = **9**.
6. P_y = cos x = Q_x ✓. f = y sin x + y². f(π/2, 2) − f(0, 0) = 2 + 4 = **6**.
7. Q_x − P_y = 2 − 3 = −1; ∬ −1 dA = **−π**.
8. ∇f = ⟨yz, xz, xy⟩; curl = ⟨x − x, y − y, z − z⟩ = **0**.
9. div F = 3; ∭ 3 dV = 3 · (4/3)π · 8 = **32π** (also F · n = 2, area 16π ⇒ 32π).
10. P_y = −eˣ sin y = Q_x ✓; f = eˣ cos y. f(1, π/2) − f(0, 0) = e · 0 − 1 = **−1**.
11. Solve for z: z = (12 − 2x − 3y)/6, g_x = −1/3, g_y = −1/2, dS = √(1 + 1/9 + 1/4) dA = (7/6) dA
   - The projected triangle has legs 6 and 4, area 12
   - Area = (7/6)(12) = **14**.
12. r_u = ⟨cos v, sin v, 1⟩, r_v = ⟨−u sin v, u cos v, 0⟩; r_u × r_v = **⟨−u cos v, −u sin v, u⟩**, magnitude **u√2**.

**Level B**
13. F · r′ = (−sin t)(−sin t) + cos t · cos t + t · 1 = 1 + t. ∫₀^{2π} (1 + t) dt = **2π + 2π² = 2π(1 + π)**.
14. ∫₀^{2π} t · √2 dt = √2 (2π)²/2 = **2√2 π²**.
15. Q_x − P_y = 1 − x; ∬ (1 − x) dA = 1 − ½ = **1/2**.
16. Q_x − P_y = 1 − (−1) = 2; ∬ 2 dA = **2π**.
17. curl F = ⟨0 − 1, 0 − 1, 0 − 1⟩ = ⟨−1, −1, −1⟩. Use the flat disk, n = k: curl F · k = −1; flux = −π. Direct check: ∮ y dx = ∫ sin t (−sin t) dt = −π. **−π**.
18. div F = 2(x + y + z); ∭ = 2 · 3 · ½ = **3**.
19. div F = 3; volume 2π ⇒ **6π**.
20. z = a cos φ, dS = a² sin φ dφ dθ: ∫₀^{2π} ∫₀^{π/2} a cos φ · a² sin φ dφ dθ = 2π a³ · ½ = **πa³**.
21. ∭ div F dV = 3 · Vol
   - Vol = ∬_{r≤1} (1 − r²) dA = 2π (½ − ¼) = π/2
   - Total flux 3π/2
   - Lid: z = 1, n = k, F · k = 1, area π ⇒ π
   - Paraboloid flux = 3π/2 − π = **π/2** (matches Example 113.17).
22. curl: Q_x − P_y = 2x − 2y ≠ 0, so not conservative
   - Along y = x: r = ⟨t, t⟩, F = ⟨t², t²⟩, F · r′ = 2t² ⇒ 2/3
   - Along y = x²: r = ⟨t, t²⟩, F = ⟨t⁴, t²⟩, F · r′ = t⁴ + 2t³ ⇒ 1/5 + 1/2 = 7/10
   - The values **2/3 ≠ 7/10** differ.
23. P_y = 1 = Q_x, P_z = 1 = R_x, Q_z = 1 = R_y
   - f = xy + yz + xz (check: f_x = y + z, f_y = x + z, f_z = y + x)
   - Work = f(1, 2, 3) = 2 + 6 + 3 = **11**.

**Level C**
24. div(curl F) = ∂/∂x(R_y − Q_z) + ∂/∂y(P_z − R_x) + ∂/∂z(Q_x − P_y) = R_yx − Q_zx + P_zy − R_xy + Q_xz − P_yz = 0, since the mixed partials are equal for C² functions (R_yx = R_xy, Q_zx = Q_xz, P_zy = P_yz).
25. (⇒) For a closed curve C, split at two points A, B into C₁ (A→B) and C₂ (B→A)
   - Then ∮_C = ∫_{C₁} + ∫_{C₂} = ∫_{C₁} − ∫_{−C₂} = 0 by path independence (both C₁ and −C₂ go from A to B)
   - (⇐) If C₁, C₂ both go from A to B then C₁ followed by −C₂ is closed, so ∫_{C₁} − ∫_{C₂} = 0.
26. P_y = Q_x everywhere except the origin, so curl = 0 there, but ∮ = ∫ 1 dt = 2π
   - The field is undefined at the origin (inside the disk), so Green's hypothesis (continuous derivatives on all of D) fails
   - For the annulus 1 ≤ r ≤ R, apply Green with outer circle counter-clockwise and inner clockwise: 0 = ∮_outer − ∮_inner(ccw), so both circles give 2π: the circulation around any curve enclosing the origin once is 2π.
27. With r = ⟨x, y, z⟩, ρ = |r|: ∂/∂x(x/ρ³) = 1/ρ³ − 3x²/ρ⁵
   - Sum = 3/ρ³ − 3ρ²/ρ⁵ = 0
   - On the sphere |r| = a, E · n = q/a², flux = (q/a²)(4πa²) = **4πq**
   - If S encloses the origin, take a small sphere S_ε inside it
   - On the region between them div E = 0 so by the Divergence theorem (outer outward, inner inward) flux(S) − flux(S_ε) = 0, hence flux(S) = 4πq.
28. dx = −3cos²t sin t dt, dy = 3 sin²t cos t dt
   - x dy − y dx = 3 cos⁴t sin²t + 3 sin⁴t cos²t = 3 sin²t cos²t (cos²t + sin²t) = 3 sin²t cos²t
   - A = ½ ∫₀^{2π} 3 sin²t cos²t dt = (3/2) ∫₀^{2π} (sin²2t)/4 dt = (3/8) · π = **3π/8**.
29. curl F = ⟨0, 0, 2⟩
   - Flat disk (same boundary): ∬ 2 dA = 2π
   - Boundary: ∮ −y dx + x dy = 2π
   - Hemisphere: ∬ 2 n_z dS = 2 · (projected area π) = 2π
   - All three agree: **2π**.
30. With F = ⟨x, y, z⟩, div F = 3, so ∭_E 3 dV = 3V = ∬_S F · n dS = ∬_S r · n dS ⇒ V = ⅓ ∬_S r · n dS
   - On the sphere of radius a, r · n = a and area 4πa², so V = ⅓ a · 4πa² = **4πa³/3**
   - The formula holds for any closed surface because the Divergence theorem holds for any such E.
