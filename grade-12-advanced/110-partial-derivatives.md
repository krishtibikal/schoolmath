# Chapter 110 — Functions of Several Variables and Partial Derivatives
*Grade 12+ Advanced · Multivariable Calculus*

## Learning Goals
By the end of this chapter you will be able to:
- Work with **functions of two and three variables**: find domains and ranges, and visualize them with graphs, **level curves** and **level surfaces** (contour maps).
- Evaluate **limits** of f(x, y), show that a limit **does not exist** by comparing paths, prove limits exist (substitution, squeeze, polar coordinates, ε–δ), and decide **continuity**.
- Define and compute **partial derivatives** from the limit definition and by rules; interpret them as slopes of slices and as rates of change.
- Compute **higher-order partial derivatives**, apply **Clairaut's theorem** (equality of mixed partials), and verify the Laplace, heat and wave equations.
- Apply the **chain rule** (all cases, with tree diagrams) and **implicit differentiation** (F(x, y) = 0, F(x, y, z) = 0).
- Use **Euler's theorem** for homogeneous functions and the cyclic relation for thermodynamic variables.

## Vocabulary
**function of two variables**, **domain**, **range**, **graph (surface)**, **level curve**, **contour map**, **level surface**, **limit (two variables)**, **path**, **continuity**, **partial derivative**, **mixed partial**, **Clairaut's theorem**, **Laplace equation**, **harmonic function**, **heat equation**, **wave equation**, **chain rule**, **tree diagram**, **implicit differentiation**, **homogeneous function**, **Euler's theorem**.

*Prerequisites.* Single-variable limits and derivatives (Chapters 99–100); implicit differentiation; vectors and surfaces in space (Chapters 94–95). The theme: **to differentiate a function of many variables, change one variable at a time.**

---

## 110.1 Functions of Several Variables

A **function of two variables** assigns to each ordered pair (x, y) in a set D ⊆ ℝ² (the **domain**) exactly one real number f(x, y). Examples: the area of a rectangle A = xy; the volume of a cone V = πr²h/3; the temperature T(x, y) at a point on a metal plate; the ideal gas pressure P = nRT/V (a function of T and V). A **function of three variables** f(x, y, z) assigns a number to each point of space (density, temperature in a room). We write z = f(x, y), and call x, y the **independent variables** and z the **dependent variable**.

Unless told otherwise, the **domain** is every point where the formula makes sense; the **range** is the set of output values.

**Example 110.1 — Domains.**
(a) f(x, y) = ln(x − y) + √y needs x − y > 0 and y ≥ 0, so the domain is {(x, y) : 0 ≤ y < x} — the part of the plane under the line y = x and on or above the x-axis (boundary line y = x excluded).
(b) g(x, y) = √(9 − x² − y²) needs x² + y² ≤ 9: the closed disk of radius 3. Its range is [0, 3].
(c) h(x, y) = √x · ln(4 − x² − y²): x ≥ 0 and x² + y² < 4: a right half-disk, with the curved edge excluded.

![Domain of sqrt(1 - x² - y²): the closed unit disk](assets/ch110-domain-disk.svg)

### The graph of f
The **graph** of f is the set of points (x, y, f(x, y)) in space — usually a surface above/below the domain (compare with the graph of y = f(x), a curve).

![Paraboloid z = x² + y²](assets/ch110-paraboloid.svg)

The graph of z = x² + y² is a **paraboloid** (a bowl). The graph of z = x² − y² is a **hyperbolic paraboloid** or **saddle**: it curves up along the x-direction and down along the y-direction.

![Saddle z = x² − y²](assets/ch110-saddle.svg)

---

## 110.2 Level Curves, Contour Maps and Level Surfaces

Drawing 3D surfaces by hand is hard. A simpler picture is a **contour map**: slice the surface with horizontal planes z = c and draw each slice's shadow in the xy-plane. A **level curve** of f is the set {(x, y) : f(x, y) = c}. A topographic map is exactly this: each contour line joins points of equal altitude. Weather maps use *isotherms* (equal temperature) and *isobars* (equal pressure) — these are level curves.

**Reading a contour map.** Where the level curves are **close together**, f changes quickly (steep); where they are far apart, f is nearly flat. Closed loops mark hills or pits; the pattern of two crossing curves (an "X") marks a saddle.

**Example 110.2 — Level curves of z = x² + y².** x² + y² = c is a circle of radius √c for c > 0, the single point (0,0) for c = 0 and empty for c < 0. Concentric circles: the radii √1, √2, √4... are *closer together* as c grows because z grows quadratically.

![Level curves of x² + y²](assets/ch110-contours-paraboloid.svg)

**Example 110.3 — Level curves of z = x² − y².** x² − y² = c is a hyperbola:

- Opening left/right for c > 0, up/down for c < 0, and for c = 0 the pair of lines y = ±x
- The crossing lines at the origin mark the saddle.

![Level curves of x² − y²](assets/ch110-contours-saddle.svg)

**Example 110.4 — More level curves.** For f(x, y) = y − x², the level curve f = c is y = x² + c, a family of parabolas, the same parabola shifted vertically. For f = xy: hyperbolas xy = c in quadrants I and III (c > 0) or II and IV (c < 0).

![A contour map with two hills (H = high)](assets/ch110-contour-map.svg)

### Level surfaces
For f(x, y, z), the set {f = c} is a **level surface**. 
- f = x² + y² + z²: concentric **spheres** of radius √c.
- f = x² + y² − z: **paraboloids** z = x² + y² − c (all the same bowl shifted).
- f = x² + y² − z²: c > 0, a hyperboloid of one sheet; c = 0, a cone; c < 0, a hyperboloid of two sheets.

---

## 110.3 Limits and Continuity

We say lim (x,y)→(a,b) f(x, y) = L if f(x, y) can be made as close to L as we like by taking (x, y) sufficiently close to (a, b), **but not equal to it**. Formally (ε–δ):

  for every ε > 0 there is δ > 0 such that 0 < √((x − a)² + (y − b)²) < δ ⇒ |f(x, y) − L| < ε.

**The crucial difference from one variable.** On a line there are only two ways to approach a point (from the left or the right). In the plane there are infinitely many **paths** — lines, parabolas, spirals. For the limit to exist, **every** path must give the same value.

### Method 1: direct substitution
Polynomials, rational functions (where denominator ≠ 0), exponentials, trigonometric and log functions are continuous on their domains, and sums, products, quotients, composites of continuous functions are continuous. So limits of such functions at points of their domain are found by substitution.

**Example 110.5.** lim (x,y)→(1,2) (x²y + 3xy − y²) = 2 + 6 − 4 = **4**.

### Method 2: the Two-Path Test (to show a limit does *not* exist)
If f(x, y) → L₁ along one path and → L₂ ≠ L₁ along another path into (a, b), then the limit does not exist.

**Example 110.6.** f(x, y) = (x² − y²)/(x² + y²) at (0, 0).

- Along the x-axis (y = 0): f = x²/x² = 1
- Along the y-axis (x = 0): f = −y²/y² = −1
- Different, so **no limit**.

**Example 110.7.** f(x, y) = xy/(x² + y²) at (0,0).

- Along the line y = mx: f = mx²/(x² + m²x²) = m/(1 + m²) — it depends on the slope m
- (m = 0 → 0; m = 1 → ½; m = −1 → −½; m = 3 → 3/10.)
- Therefore: **no limit**.

![Paths to the origin give different limits](assets/ch110-paths-limit.svg)

**Caution — lines are not enough.** For f(x, y) = xy²/(x² + y⁴): along every line y = mx, f = m²x³/(x² + m⁴x⁴) = m²x/(1 + m⁴x²) → 0. Yet along the *parabola* x = y², f = y⁴/(y⁴ + y⁴) = ½ → ½. So the limit **does not exist**, though every straight line gives 0. To *prove* a limit exists you need a different method:

### Method 3: Squeeze Theorem
**Example 110.8.** Show lim (x,y)→(0,0) x²y/(x² + y²) = 0.
Because x² ≤ x² + y², we have |x²y/(x² + y²)| ≤ |y|, and |y| → 0. By the squeeze theorem the limit is **0**. ∎

### Method 4: Polar coordinates
Put x = r cos θ, y = r sin θ. Then (x, y) → (0, 0) is r → 0⁺ *for every θ simultaneously*. If the expression is bounded in θ times a function of r that → 0, the limit exists.
For Example 110.8: x²y/(x² + y²) = r³cos²θ sin θ / r² = r cos²θ sin θ, and |r cos²θ sin θ| ≤ r → 0. ✓
**Example 110.9.** lim (x,y)→(0,0) sin(x² + y²)/(x² + y²). With u = x² + y² → 0⁺ this is lim sin u/u = **1**.

### Continuity
f is **continuous at (a, b)** if lim (x,y)→(a,b) f(x, y) = f(a, b) (the limit exists, the value exists, and they agree). Continuity on a region means continuity at every point of it.

**Example 110.10.** Define f(x, y) = sin(x² + y²)/(x² + y²) for (x, y) ≠ (0, 0).

- To make f continuous at the origin set **f(0, 0) = 1** (by Example 110.9)
- This "removes the discontinuity", exactly as in one variable.

*Warning.* A function can be continuous in each variable *separately* and still be discontinuous as a function of two variables (e.g. xy/(x² + y²), with f(0,0) = 0).

### An ε–δ proof
**Claim.** lim (x,y)→(0,0) x²y/(x² + y²) = 0. *Proof.* Given ε > 0, choose δ = ε. If 0 < √(x² + y²) < δ then |x²y/(x² + y²)| ≤ |y| ≤ √(x² + y²) < δ = ε. ∎

---

## 110.4 Partial Derivatives

Fix all variables but one and differentiate as in single-variable calculus. For f(x, y):

  fₓ(a, b) = ∂f/∂x (a, b) = lim (h→0) [ f(a + h, b) − f(a, b) ] / h,
  f_y(a, b) = ∂f/∂y (a, b) = lim (h→0) [ f(a, b + h) − f(a, b) ] / h.

Other notations: fₓ = ∂f/∂x = ∂z/∂x = f₁ = Dₓf. (The symbol ∂, "curly d" or "del", tells you other variables are being held fixed. In many textbooks you will also see ∂u/∂x; same meaning.)

**Rule.** To find ∂f/∂x, treat y (and z, …) as **constants** and differentiate with respect to x.

**Example 110.11 (from the definition).** f(x, y) = x² + 3xy at (1, 2).
fₓ(1, 2) = lim [ (1 + h)² + 3(1 + h)(2) − (1 + 6) ] / h = lim (1 + 2h + h² + 6 + 6h − 7)/h = lim (8h + h²)/h = **8**.
By the rule: fₓ = 2x + 3y → 2 + 6 = 8 ✓ and f_y = 3x → 3.

**Example 110.12.** f(x, y) = x³y² − 4xy + y⁴.

- fₓ = 3x²y² − 4y
- f_y = 2x³y − 4x + 4y³
- At (1, 2): fₓ = 12 − 8 = **4**
- f_y = 4 − 4 + 32 = **32**.

**Example 110.13 — Product and chain rules apply.** f(x, y) = eˣʸ sin(x + y):
fₓ = y eˣʸ sin(x + y) + eˣʸ cos(x + y), f_y = x eˣʸ sin(x + y) + eˣʸ cos(x + y).

**Example 110.14 — Three variables.** f(x, y, z) = x ln(yz) + yz². fₓ = ln(yz); f_y = x/y + z²; f_z = x/z + 2yz.

### Geometric meaning: slopes of slices
The plane y = b cuts the surface z = f(x, y) in a curve z = f(x, b). The number fₓ(a, b) is the **slope of the tangent line** to this curve at x = a. Similarly f_y(a, b) is the slope of the curve of the slice x = a, in the y-direction.

![Partial derivative as the slope of a slice](assets/ch110-partial-slice.svg)

### Interpretation as rates of change
fₓ(a, b) = rate of change of f as x increases while y is held at b. If T(x, y) is temperature, fₓ is the temperature gradient in the x-direction (°C per metre). If f = P(T, V) is gas pressure, ∂P/∂T is the rate pressure changes with temperature at constant volume.

**Example 110.15.** T(x, y) = 100/(1 + x² + 2y²) (in °C).

- At (1, 1), Tₓ = −200x/(1 + x² + 2y²)² = −200/16 = **−12.5 °C per unit**, and T_y = −400y/(…)² = **−25**
- Moving 1 unit in the +x-direction lowers T by about 12.5 °C
- In the +y-direction, about 25 °C.

### Existence of partials is not enough
Partials only look along the two coordinate axes. For f(x, y) = xy/(x² + y²), f(0,0) = 0, both partials exist at (0, 0) (f(x, 0) = 0, f(0, y) = 0, so fₓ = f_y = 0 there) — but f is not even continuous there (Example 110.7)! **Theorem (sufficient condition).** If fₓ and f_y exist near (a, b) and are continuous at (a, b), then f is **differentiable** there (see Chapter 111), in particular continuous.

---

## 110.5 Higher-Order Partial Derivatives and Clairaut's Theorem

Partial derivatives of partial derivatives: with z = f(x, y),

  (fₓ)ₓ = fₓₓ = ∂²f/∂x²,  (fₓ)_y = fₓ_y = ∂²f/∂y∂x,  (f_y)ₓ = f_yₓ = ∂²f/∂x∂y,  (f_y)_y = f_yy = ∂²f/∂y².

(The subscript order is "left to right" — fₓ_y means first x then y; the ∂ notation reads right to left.) A function of two variables has 2 first partials, 4 second partials, 8 third partials...

**Example 110.16.** f = x e^y + y³ sin x.

- fₓ = e^y + y³ cos x
- f_y = x e^y + 3y² sin x
- fₓₓ = −y³ sin x
- f_yy = x e^y + 6y sin x
- fₓ_y = e^y + 3y² cos x
- f_yₓ = e^y + 3y² cos x
- The two mixed partials are **equal**.

**Theorem 110.1 (Clairaut–Schwarz).** If f is defined on a disk containing (a, b) and fₓ_y and f_yₓ are both continuous on the disk, then fₓ_y(a, b) = f_yₓ(a, b).

*Idea of the proof.* Look at the "second difference" Δ = f(a + h, b + k) − f(a + h, b) − f(a, b + k) + f(a, b). Let g(x) = f(x, b + k) − f(x, b). Then Δ = g(a + h) − g(a) = h g′(ξ) (Mean Value Theorem) = h [fₓ(ξ, b + k) − fₓ(ξ, b)] = h k fₓ_y(ξ, η) (MVT again). By symmetry (exchanging roles) Δ = h k f_yₓ(ξ′, η′). So fₓ_y(ξ, η) = f_yₓ(ξ′, η′); let (h, k) → 0 and use continuity. ∎

**Practical gain.** You may differentiate in whichever order is easier. Also the equality can *fail* if the continuity hypothesis fails (Problem 32).

**Example 110.17 — Both orders.** For f(x, y) = x⁴y − 2x²y³:

- fₓ = 4x³y − 4xy³
- fₓ_y = 4x³ − 12xy²
- f_y = x⁴ − 6x²y²
- f_yₓ = 4x³ − 12xy² ✓.

### Famous PDEs
A function is **harmonic** if it satisfies **Laplace's equation** uₓₓ + u_yy = 0.

**Example 110.18.** u = ½ ln(x² + y²) = ln √(x² + y²) (for (x, y) ≠ 0).

- uₓ = x/(x² + y²), uₓₓ = (y² − x²)/(x² + y²)²
- u_y = y/(x² + y²), u_yy = (x² − y²)/(x² + y²)²
- Sum = **0** ✓
- (This is the electrostatic potential of a line charge.)

**Heat equation** u_t = k uₓₓ. **Example 110.19.** u = e^(−4kt) cos 2x: u_t = −4k u; uₓₓ = −4u, so u_t = k uₓₓ ✓.

**Wave equation** u_tt = c² uₓₓ. **Example 110.20.** u = sin(x − 2t): u_tt = −4 sin(x − 2t), uₓₓ = −sin(x − 2t), so u_tt = 4uₓₓ ✓ with c = 2 (a wave moving right at speed 2).

---

## 110.6 The Chain Rule

**Case 1 (one parameter).** If z = f(x, y) is differentiable and x = x(t), y = y(t) are differentiable, then

  dz/dt = (∂z/∂x)(dx/dt) + (∂z/∂y)(dy/dt).

*Why?* A small change dt moves x by x′dt and y by y′dt; the change in z is (approximately) the sum of the two effects: fₓ·dx + f_y·dy. (A rigorous proof uses differentiability, Chapter 111.)

**Example 110.21.** z = x²y + xy², x = sin 2t, y = cos t, at t = 0.

- At t = 0: x = 0, y = 1
- ∂z/∂x = 2xy + y² = 1
- ∂z/∂y = x² + 2xy = 0
- dx/dt = 2cos 2t = 2
- dy/dt = −sin t = 0
- Therefore: dz/dt = 1·2 + 0·0 = **2**.

**Case 2 (two parameters).** If z = f(x, y), x = x(s, t), y = y(s, t) then

  ∂z/∂s = (∂z/∂x)(∂x/∂s) + (∂z/∂y)(∂y/∂s),  ∂z/∂t = (∂z/∂x)(∂x/∂t) + (∂z/∂y)(∂y/∂t).

The **tree diagram**: draw a branch from z to each variable it depends on and from each of those to its own variables; label branches with the partial derivatives; **multiply down each path, add the paths** ending at the variable you want.

![Tree diagram for the chain rule](assets/ch110-chain-tree.svg)

**Example 110.22.** z = eˣ sin y, x = st², y = s²t. Then
∂z/∂s = eˣ sin y · t² + eˣ cos y · 2st = e^(st²) [ t² sin(s²t) + 2st cos(s²t) ],
∂z/∂t = eˣ sin y · 2st + eˣ cos y · s² = e^(st²) [ 2st sin(s²t) + s² cos(s²t) ].

**Example 110.23 — Polar coordinates.** If f(x, y) is differentiable and x = r cos θ, y = r sin θ then f_r = fₓ cos θ + f_y sin θ and f_θ = −r sin θ fₓ + r cos θ f_y.

- Squaring and adding: f_r² + f_θ²/r² = fₓ² + f_y²
- For f = x² + y² = r², f_r = 2r, f_θ = 0 and 4r² = (2x)² + (2y)² ✓.

**Example 110.24 — Three variables.** w = xy + yz + zx with x = t, y = t², z = t³:

- dw/dt = (y + z)·1 + (x + z)·2t + (y + x)·3t² = (t² + t³) + (t + t³)2t + (t² + t)3t²
- At t = 1: 2 + 4 + 6 = **12**
- (Check: w(t) = t³ + t⁵ + t⁴ ⇒ w′ = 3t² + 5t⁴ + 4t³ = 12 ✓.)

**Example 110.25 — Related rates with several variables.** A cone has radius r = 10 cm and height h = 15 cm; r increases at 2 cm/s and h decreases at 3 cm/s. V = πr²h/3, so dV/dt = (2πrh/3)(dr/dt) + (πr²/3)(dh/dt) = (2π·150/3)(2) + (π·100/3)(−3) = 200π − 100π = **100π ≈ 314 cm³/s** (the volume is increasing).

**Example 110.26 — Ideal gas.** P = 8.31 T/V (kPa, with V in litres). At T = 300 K, V = 100 L, T rises 0.1 K/s and V rises 0.2 L/s: dP/dt = 8.31 [ (1/V) dT/dt − (T/V²) dV/dt ] = 8.31[0.001 − 0.006] ≈ **−0.0416 kPa/s**.

---

## 110.7 Implicit Differentiation

If F(x, y) = 0 defines y as a differentiable function of x, differentiating F(x, y(x)) = 0 by the chain rule gives Fₓ + F_y · dy/dx = 0, so

  **dy/dx = −Fₓ / F_y**  (F_y ≠ 0).

If F(x, y, z) = 0 defines z = z(x, y) then

  **∂z/∂x = −Fₓ/F_z,  ∂z/∂y = −F_y/F_z**  (F_z ≠ 0).

**Example 110.27 — Folium of Descartes.** x³ + y³ = 6xy.

- F = x³ + y³ − 6xy, Fₓ = 3x² − 6y, F_y = 3y² − 6x
- dy/dx = −(3x² − 6y)/(3y² − 6x) = (2y − x²)/(y² − 2x)
- At (3, 3): (6 − 9)/(9 − 6) = **−1**.

**Example 110.28 — A surface.** x² + y² + z² = 3xyz at (1, 1, 1).

- F = x² + y² + z² − 3xyz: Fₓ = 2x − 3yz = −1, F_y = −1, F_z = −1
- Therefore: ∂z/∂x = −(−1)/(−1) = **−1**, ∂z/∂y = **−1**.

**Example 110.29 — Cyclic relation.** For the ideal gas pV = nRT:

- ∂p/∂V = −nRT/V², ∂V/∂T = nR/p, ∂T/∂p = V/(nR)
- The product is −nRT/(pV) = **−1**
- A common mistake is to think (∂p/∂V)(∂V/∂p) = 1 means the three-fold product is +1
- For three variables tied by one equation the **cyclic product** is −1.

---

## 110.8 Homogeneous Functions and Euler's Theorem

f is **homogeneous of degree n** if f(tx, ty) = tⁿ f(x, y) for all t > 0 (e.g. x³ + 3x²y is degree 3; √(x² + y²) is degree 1; (x² + y²)^(3/2) is degree 3).

**Theorem 110.2 (Euler).** If f is homogeneous of degree n and differentiable, then x fₓ + y f_y = n f.

*Proof.* Differentiate f(tx, ty) = tⁿ f(x, y) with respect to t using the chain rule: x fₓ(tx, ty) + y f_y(tx, ty) = n tⁿ⁻¹ f(x, y). Put t = 1. ∎

**Example 110.30.** f = x³ + 3x²y:

- fₓ = 3x² + 6xy, f_y = 3x²
- x fₓ + y f_y = (3x³ + 6x²y) + 3x²y = 3x³ + 9x²y = 3(x³ + 3x²y) = 3f ✓.

---

## Common Mistakes
1. **Using ordinary d instead of ∂** — and forgetting that ∂f/∂x holds y constant.
2. **"The limit along the lines is the same, so the limit exists."** Not enough: you must handle all paths (squeeze or polar coordinates).
3. **Treating y as a function of x** when computing ∂/∂x (unless implicit).
4. **Mixing up the order** in fₓ_y vs ∂²f/∂y∂x.
5. **Forgetting a branch** in the chain rule (each intermediate variable contributes a term).
6. **Sign in implicit formulas**: dy/dx = −Fₓ/F_y (note the minus).
7. **Assuming partials existing means f is continuous/differentiable.**
8. **Missing domain restrictions**, e.g. ln of a negative number or division by 0 on a curve.

---

## Practice Sets

### Level A — Skills
1. Find and sketch the domain of f(x, y) = ln(x − y) + √y.
2. Find the range of g(x, y) = √(9 − x² − y²).
3. Sketch the level curves of f(x, y) = y − x² for c = −1, 0, 1.
4. Describe the level surfaces of f(x, y, z) = x² + y² − z² for c > 0, c = 0, c < 0.
5. Evaluate lim (x,y)→(2,−1) (x²y + xy²).
6. Evaluate lim (x,y)→(0,0) [1 − cos(x² + y²)] / (x² + y²)².
7. Show lim (x,y)→(0,0) xy/(x² + 2y²) does not exist.
8. Find fₓ and f_y for f = x²y³ − 4y + x.
9. Find fₓ and f_y for f = ln(x² + 3y²).
10. Find all first partials of f = x e^(yz).
11. For f = x⁴y − 2x²y³ find fₓₓ, f_yy, fₓ_y, f_yₓ.
12. Find dy/dx if x² + xy + y² = 7.

### Level B — Applications and Reasoning
13. T(x, y) = 100/(1 + x² + 2y²). Describe the isotherms and find Tₓ and T_y at (1, 1). In which direction (+x or +y) does the temperature drop faster at (1, 1)?
14. Verify that u = e^(−4kt) cos 2x satisfies u_t = k uₓₓ.
15. Show that u = x³ − 3xy² is harmonic.
16. If z = f(x, y) with x = r cos θ, y = r sin θ, show f_r² + f_θ²/r² = fₓ² + f_y².
17. Let w = xy + yz + zx, x = t, y = t², z = t³. Find dw/dt at t = 1.
18. For z defined implicitly by eᶻ = xyz find ∂z/∂x.
19. Show that f(x, y) = x²y/(x⁴ + y²) has no limit at (0, 0).
20. Is f(x, y) = xy/√(x² + y²), f(0,0) = 0 continuous at (0, 0)? Find fₓ(0,0) and f_y(0,0). Is f differentiable there? (Hint: compare f(h, h) with the linear approximation 0.)
21. At T = 300 K and V = 100 L, an ideal gas with P = 8.31 T/V is heated at 0.1 K/s while V grows at 0.2 L/s. Find dP/dt.
22. A box has x = 3, y = 4, z = 5 and each dimension changes at ẋ = 1, ẏ = 2, ż = −1 (per second). Find dV/dt and the rate of change of the space diagonal.
23. Verify Euler's theorem for f = (x² + y²)^(3/2).
24. For the ideal gas pV = nRT show (∂p/∂V)(∂V/∂T)(∂T/∂p) = −1.

### Level C — Challenge / HOTS
25. Sketch a proof of Clairaut's theorem (use the second difference and the Mean Value Theorem).
26. Let f(x, y) = xy(x² − y²)/(x² + y²) for (x, y) ≠ (0,0), f(0,0) = 0. Compute fₓ(0, y) and f_y(x, 0), and show fₓ_y(0, 0) = −1 but f_yₓ(0, 0) = 1.
27. Show that f(x, y) = xy/(x² + y²), f(0,0) = 0, has both partial derivatives at (0,0) but is not continuous there.
28. Give a full ε–δ proof that lim (x,y)→(0,0) x²y/(x² + y²) = 0.
29. Show that u = f(x − ct) + g(x + ct) satisfies u_tt = c² uₓₓ for any twice-differentiable f, g.
30. Prove Euler's theorem; then prove x² fₓₓ + 2xy fₓ_y + y² f_yy = n(n − 1) f for a homogeneous function of degree n whose second partials are continuous.
31. Let z = f(x² − y²) with f differentiable. Show y zₓ + x z_y = 0.
32. Evaluate lim (x,y)→(0,0) x³y²/(x⁴ + y⁴) (justify).

---

## Chapter Summary
- A function z = f(x, y) has a **domain** in ℝ², a **graph** (surface), **level curves** f = c (contour map), and in three variables **level surfaces**.
- **Limits** need every path to agree: two different path limits ⇒ no limit. To prove a limit use substitution, squeeze or polar coordinates. f is continuous at a point if limit = value.
- **Partial derivatives** fₓ, f_y: differentiate in one variable holding the others fixed; geometric meaning: slope of a slice; rate of change in a coordinate direction.
- **Clairaut:** if the mixed partials are continuous, fₓ_y = f_yₓ. Laplace, heat and wave equations are PDEs built from second partials.
- **Chain rule:** multiply along branches, add across paths: dz/dt = fₓ x′ + f_y y′.
- **Implicit differentiation:** dy/dx = −Fₓ/F_y; ∂z/∂x = −Fₓ/F_z. Cyclic relation product = −1.
- **Euler's theorem:** x fₓ + y f_y = n f for homogeneous degree n.

---

## Answer Key

**Level A**
1. x − y > 0 and y ≥ 0: **{(x, y) : 0 ≤ y < x}**: the wedge between the x-axis (included) and the line y = x (excluded), in the first quadrant.
2. √ of numbers in [0, 9] ⇒ **[0, 3]**.
3. y = x² + c: the parabola y = x² shifted by c: c = 0 (vertex at origin), c = 1 (vertex at (0, 1)), c = −1 (vertex at (0, −1)).
4. c > 0: hyperboloid of one sheet; c = 0: cone z² = x² + y²; c < 0: hyperboloid of two sheets (x² + y² = z² + c).
5. Substitute: 4(−1) + 2(1) = **−2**.
6. With u = x² + y² → 0, (1 − cos u)/u² → **½** (since (1 − cos u)/u² = (sin²(u/2) · 2)/u² → 2·(1/4) = ½).
7. Along y = mx: m/(1 + 2m²). m = 0 gives 0, m = 1 gives 1/3: different values ⇒ DNE.
8. fₓ = 2xy³ + 1; f_y = 3x²y² − 4.
9. fₓ = 2x/(x² + 3y²); f_y = 6y/(x² + 3y²).
10. fₓ = e^(yz); f_y = xz e^(yz); f_z = xy e^(yz).
11. fₓₓ = 12x²y − 4y³; f_yy = −12x²y; fₓ_y = f_yₓ = 4x³ − 12xy².
12. (2x + y) + (x + 2y) y′ = 0 ⇒ **y′ = −(2x + y)/(x + 2y)**.

**Level B**
13. Isotherms: 1 + x² + 2y² = 100/c, ellipses x² + 2y² = const centred at the origin (longer in the x-direction by a factor √2). Tₓ(1, 1) = **−12.5**, T_y(1, 1) = **−25**: it drops faster in the +y-direction (steeper because 2y² has the larger coefficient).
14. u_t = −4k u; uₓ = −2e^(−4kt) sin 2x; uₓₓ = −4e^(−4kt) cos 2x = −4u; k uₓₓ = −4ku = u_t ✓.
15. uₓₓ = 6x, u_yy = −6x; sum = 0 ✓.
16. f_r = fₓ cos θ + f_y sin θ
   - f_θ = −r sin θ fₓ + r cos θ f_y
   - f_r² + f_θ²/r² = (fₓ cos θ + f_y sin θ)² + (−fₓ sin θ + f_y cos θ)² = fₓ² + f_y² (cross terms cancel; cos² + sin² = 1).
17. dw/dt = 3t² + 5t⁴ + 4t³ → **12** at t = 1.
18. F = xyz − eᶻ: Fₓ = yz, F_z = xy − eᶻ. ∂z/∂x = −yz/(xy − eᶻ) = **yz/(eᶻ − xy)**.
19. Along y = 0: 0; along y = x²: x⁴/(2x⁴) = ½. Different ⇒ DNE.
20. |xy|/√(x² + y²) ≤ (r²/2)/r = r/2 → 0: continuous
   - fₓ(0,0) = lim f(h,0)/h = 0 = f_y(0,0)
   - If f were differentiable, f(h, h) would equal 0 + o(√(2)|h|), but f(h, h) = |h|/√2, so f(h, h)/(√2|h|) = ½ ↛ 0: **not differentiable** at 0.
21. 8.31 (0.001 − 0.006) = **−0.0416 kPa/s**.
22. dV/dt = yz ẋ + xz ẏ + xy ż = 20 + 30 − 12 = **38 per second**; d = √50, ḋ = (xẋ + yẏ + zż)/d = (3 + 8 − 5)/√50 = 6/√50 ≈ **0.849 per second**.
23. fₓ = 3x√(x² + y²), f_y = 3y√(x² + y²); x fₓ + y f_y = 3(x² + y²)^(3/2) = 3f ✓ (degree 3).
24. As in Example 110.29: product = −nRT/(pV) = −1 (using pV = nRT).

**Level C**
25. See the second-difference argument in Theorem 110.1: Δ = f(a + h, b + k) − f(a + h, b) − f(a, b + k) + f(a, b) = hk fₓ_y(ξ, η) = hk f_yₓ(ξ′, η′); divide by hk, let (h,k) → 0 using continuity.
26. For (x, y) ≠ 0 compute fₓ = y(x⁴ + 4x²y² − y⁴)/(x² + y²)², so fₓ(0, y) = −y
   - f_y(x, 0) = x
   - Next: fₓ_y(0, 0) = d/dy[fₓ(0, y)] at 0 = **−1**
   - f_yₓ(0, 0) = d/dx [f_y(x, 0)] at 0 = **+1**
   - (Mixed partials are not continuous at 0, so Clairaut does not apply.)
27. f(x, 0) = 0 = f(0, y) so fₓ(0, 0) = f_y(0, 0) = 0
   - However: along y = x, f = ½ for x ≠ 0 while f(0, 0) = 0
   - The limit along y = x is ½ ≠ f(0,0) so f is not continuous.
28. See "An ε–δ proof" in Section 110.3 (δ = ε).
29. Let ξ = x − ct, η = x + ct
   - u_tt = c² f″(ξ) + c² g″(η) (since ∂ξ/∂t = −c gives (−c)² f″ and ∂η/∂t = c gives c² g″)
   - uₓₓ = f″(ξ) + g″(η)
   - Therefore: u_tt = c² uₓₓ.
30. Euler: shown in Theorem 110.2
   - For the second statement, differentiate x fₓ + y f_y = n f with respect to x and y: fₓ + x fₓₓ + y f_yₓ = n fₓ and f_y + x fₓ_y + y f_yy = n f_y
   - Multiply the first by x, the second by y and add: x fₓ + x² fₓₓ + xy f_yₓ + y f_y + xy fₓ_y + y² f_yy = n(x fₓ + y f_y) = n² f
   - Using Clairaut and x fₓ + y f_y = n f: x² fₓₓ + 2xy fₓ_y + y² f_yy = n² f − n f = **n(n − 1) f**.
31. zₓ = 2x f′, z_y = −2y f′; y zₓ + x z_y = 2xy f′ − 2xy f′ = 0 ✓.
32. |x³y²| ≤ r⁵ (since |x| ≤ r, |y| ≤ r) and x⁴ + y⁴ ≥ r⁴/2 (because x⁴ + y⁴ ≥ (x² + y²)²/2). So |f| ≤ 2r → 0. Limit **0**.
