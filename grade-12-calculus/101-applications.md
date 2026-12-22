# Chapter 101 — Applications of Derivatives
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- State, prove (in outline) and apply the Extreme Value Theorem, Rolle's Theorem and the Mean Value Theorem, and use them to prove inequalities and monotonicity.
- Find critical numbers; determine where a function is increasing or decreasing; apply the first derivative test.
- Use the second derivative for concavity, inflection points and the second derivative test.
- Find absolute (global) extrema on a closed interval (Candidates Test).
- Write tangent and normal lines, including tangents parallel to a given line.
- Solve optimization and rate-of-change/related-rates problems from words.
- Approximate values using differentials and linearization; compute absolute, relative and percentage errors.
- Evaluate indeterminate limits with L'Hôpital's Rule.
- Analyze motion: velocity, speed, acceleration, displacement and distance.

## Vocabulary
**rate of change**, **critical number** (critical point), **strictly increasing/decreasing**, **monotonic**, **local (relative) extremum**, **absolute (global) extremum**, **concave up/down**, **inflection point**, **first/second derivative test**, **Rolle's Theorem**, **Mean Value Theorem (MVT)**, **Extreme Value Theorem**, **optimization**, **related rates**, **tangent**, **normal**, **linearization**, **differential**, **absolute error**, **relative error**, **percentage error**, **L'Hôpital's Rule**.

---

## 101.1 Existence Theorems

> **Extreme Value Theorem (EVT).** If f is continuous on a closed interval [a, b], then f has an absolute maximum and an absolute minimum on [a, b].

> **Rolle's Theorem.** If f is continuous on [a, b], differentiable on (a, b), and f(a) = f(b), then f′(c) = 0 for some c in (a, b).

![Rolle's Theorem](assets/ch101-rolle.svg)

*Why (outline).* By the EVT, f has a maximum and a minimum on [a, b]. If both occur at the endpoints, then (since f(a) = f(b)) f is constant and f′ = 0 everywhere. Otherwise an extremum occurs at an interior point c, and at an interior extremum the derivative must be 0 (Fermat's Theorem, 64.2). ∎

> **Mean Value Theorem (MVT, Lagrange).** If f is continuous on [a, b] and differentiable on (a, b), there is a c in (a, b) with
> **f′(c) = [f(b) − f(a)] / (b − a).**

*Why.* Subtract the secant line: g(x) = f(x) − f(a) − [(f(b) − f(a))/(b − a)](x − a). Then g(a) = g(b) = 0, so Rolle gives g′(c) = 0, i.e. f′(c) equals the secant slope. ∎

Meaning: somewhere the instantaneous rate equals the average rate. If you drive 150 miles in 2 hours, at some moment your speedometer read exactly 75 mph.

**Example 101.1.** f(x) = x²/2 + 0.5 on [0, 3].

- Average rate: (5 − 0.5)/3 = 1.5.
- Since f′(x) = x, f′(c) = 1.5 gives **c = 1.5**.
- The tangent at c is parallel to the secant.

![Mean Value Theorem](assets/ch101-mvt.svg)

**Example 101.2 — Using MVT for inequalities.** Show |sin a − sin b| ≤ |a − b|. By MVT, sin a − sin b = cos(c)(a − b) for some c, and |cos c| ≤ 1.

**Example 101.3 — Verify Rolle.** f(x) = sin 2x on [0, π/2]. f(0) = f(π/2) = 0, f is smooth, and f′(x) = 2 cos 2x = 0 gives **c = π/4**.

**Example 101.4 — Two corollaries of the MVT.**
(a) *If f′(x) = 0 on an interval, then f is constant there.* For x₁ < x₂, f(x₂) − f(x₁) = f′(c)(x₂ − x₁) = 0.
(b) *If f′(x) > 0 on an interval, then f is strictly increasing;* f′(x) < 0 gives strictly decreasing. (Same formula: the sign of f(x₂) − f(x₁) is the sign of f′(c).)
Part (a) shows two antiderivatives of the same function differ by a constant (Chapter 102).

**Example 101.5 — A root-counting argument.** Show x³ − 3x + k = 0 cannot have two roots in [0, 1], whatever k is.

- If it had two roots r₁ < r₂ in [0, 1], Rolle's Theorem on f(x) = x³ − 3x + k would give f′(c) = 3(c² − 1) = 0 for some c ∈ (r₁, r₂) ⊂ (0, 1).
- But 3(c² − 1) < 0 on (0, 1), a contradiction.

---

## 101.2 Increasing and Decreasing Functions; Critical Numbers
A **critical number** of f is a number c in the domain where f′(c) = 0 or f′(c) does not exist. Local extrema can occur only at critical numbers (**Fermat's Theorem**: an interior local extremum where f is differentiable has f′ = 0).

> **f′ > 0 on an interval ⇒ f strictly increasing. f′ < 0 ⇒ f strictly decreasing.** (f′ ≥ 0 everywhere, with f′ = 0 only at isolated points, still gives strictly increasing.)

![f and its derivative](assets/ch101-incdec.svg)

**Example 101.6 — Strictly increasing.** Show f(x) = x³ − 3x² + 3x − 100 is strictly increasing on ℝ. f′(x) = 3x² − 6x + 3 = 3(x − 1)² ≥ 0, with equality only at x = 1, so f is strictly increasing everywhere.

**Example 101.7 — Trig.** On [0, 2π], find where f(x) = sin x + cos x is increasing and decreasing.

- Differentiate: f′ = cos x − sin x = √2 cos(x + π/4).
- Increasing: f′ > 0 when x + π/4 lies in (−π/2, π/2) (mod 2π), that is on [0, π/4) and (5π/4, 2π].
- Decreasing on (π/4, 5π/4).

> **First Derivative Test.** At a critical number c: if f′ changes from + to −, f(c) is a **local max**; from − to +, a **local min**; no sign change, no extremum.

**Example 101.8.** f(x) = x³ − 3x. f′ = 3x² − 3 = 3(x − 1)(x + 1), critical numbers −1 and 1. Test points: f′(−2) = 9 > 0, f′(0) = −3 < 0, f′(2) = 9 > 0.

![Sign chart](assets/ch101-signchart.svg)

So f increases on (−∞, −1), decreases on (−1, 1), increases on (1, ∞): **local max f(−1) = 2, local min f(1) = −2**.

![Critical points of the cubic](assets/ch101-extrema.svg)

**Not every critical number is an extremum.** For f(x) = x³, f′(0) = 0 but f′ > 0 on both sides, so there is no extremum at 0.

**Example 101.9.** Find the extrema of f(x) = x e⁻ˣ.

- Differentiate: f′(x) = e⁻ˣ(1 − x), zero at x = 1.
- Sign of f′: positive for x < 1 and negative for x > 1.
- **Local (and absolute) maximum f(1) = 1/e ≈ 0.368.**

---

## 101.3 Concavity and the Second Derivative
- f″ > 0 ⇒ f′ increasing ⇒ graph **concave up** (holds water).
- f″ < 0 ⇒ **concave down**.
- An **inflection point** is where the concavity changes (f″ changes sign).

> **Second Derivative Test.** If f′(c) = 0: f″(c) > 0 ⇒ local min; f″(c) < 0 ⇒ local max; f″(c) = 0 ⇒ inconclusive (use the first derivative test).

**Example 101.10.** f(x) = x³ − 3x². f′ = 3x² − 6x = 3x(x − 2), f″ = 6x − 6.

- Critical numbers 0 and 2. f″(0) = −6 < 0 → **local max f(0) = 0**; f″(2) = 6 > 0 → **local min f(2) = −4**.
- f″ = 0 at x = 1 and changes sign → **inflection point (1, −2)**.

![Concavity and inflection](assets/ch101-concavity.svg)

**Example 101.11 — Inconclusive.** f(x) = x⁴ − 4x³:

- Differentiate: f′ = 4x²(x − 3), so the critical numbers are 0 and 3.
- Second derivative: f″ = 12x² − 24x.
- At x = 3: f″(3) = 36 > 0 → local min f(3) = −27.
- At x = 0: f″(0) = 0 is inconclusive.
- First-derivative test at 0: f′ < 0 on both sides of 0, so **no extremum** at 0.

### Curve-sketching checklist
Domain and intercepts → asymptotes (limits, Ch. 62) → f′ (increase/decrease, extrema) → f″ (concavity, inflection) → plot key points → sketch. Remember: the graph of f′ shows the slope of f; the graph of f″ shows the slope of f′.

---

## 101.4 Absolute Extrema on a Closed Interval — the Candidates Test
1. Find all critical numbers in (a, b). 2. Evaluate f at those and at a and b. 3. Largest = absolute max; smallest = absolute min.

**Example 101.12.** f(x) = x³ − 3x on [−3, 3].

- Candidates: f(−3) = −18, f(−1) = 2, f(1) = −2, f(3) = 18.
- **Absolute max 18 at x = 3; absolute min −18 at x = −3.**

**Example 101.13 — A smaller interval.** The same function on [−2, 3]:

- Candidates: f(−2) = −2, f(−1) = 2, f(1) = −2, f(3) = 18.
- Absolute max 18 at x = 3; absolute min **−2, attained at both x = −2 and x = 1**.

![Absolute extrema on a closed interval](assets/ch101-absext.svg)

**Example 101.14.** f(x) = x − 2 sin x on [0, π]. f′ = 1 − 2cos x = 0 at x = π/3. f(0) = 0, f(π/3) = π/3 − √3 ≈ −0.685, f(π) = π ≈ 3.14. **Absolute min π/3 − √3; absolute max π.**

On an *open* or unbounded interval a continuous function need not have extrema (e.g., x on (0, 1)); the EVT needs a closed, bounded interval.

---

## 101.5 Optimization
**Strategy:** (1) Draw and label. (2) Write the quantity to optimize. (3) Use constraints to get a function of ONE variable, with its domain. (4) Find critical numbers and test (candidates or derivative tests). (5) Answer the question asked, with units.

**Example 101.15 — Fence.** 100 m of fencing encloses a rectangular pen along a straight river (no fence along the river). Let w be the width (two sides), so the length is 100 − 2w and
A(w) = w(100 − 2w), 0 < w < 50. A′(w) = 100 − 4w = 0 → w = 25. A″ = −4 < 0 → maximum. **Dimensions 25 m × 50 m, area 1250 m².**

![Optimization of area](assets/ch101-optimization.svg)

**Example 101.16 — Open box.** Cut squares of side x from the corners of a 12 cm by 12 cm sheet and fold up.

- V(x) = x(12 − 2x)², 0 < x < 6.
- V′(x) = (12 − 2x)² − 4x(12 − 2x) = (12 − 2x)(12 − 6x).
- So x = 2 (x = 6 is an endpoint).
- V(2) = 2·8² = **128 cm³**, the maximum (V = 0 at both ends).

**Example 101.17 — Closest point.** Find the point on y = √x closest to (4, 0).

- Minimize D = (x − 4)² + x (the square of the distance has the same minimizer).
- Differentiate: D′ = 2(x − 4) + 1 = 0 → x = 3.5, D = 0.25 + 3.5 = 3.75.
- Distance: √15/2 ≈ 1.94.

**Example 101.18 — Rectangle in a circle.** Of all rectangles inscribed in a circle of radius R, the square has the largest area.

- Let the rectangle have half-width x: the half-height is √(R² − x²) and A = 4x√(R² − x²).
- Maximize A² = 16x²(R² − x²): d/dx = 16(2xR² − 4x³) = 0 → x² = R²/2, so the half-sides are equal: a **square of side R√2 and area 2R²**.

**Example 101.19 — Cylinder of fixed volume (a can).** A closed cylindrical can must hold V = 1000 cm³. Minimize the material.

- Surface area: S = 2πr² + 2πrh with h = V/(πr²): S = 2πr² + 2V/r.
- S′ = 4πr − 2V/r² = 0 → r³ = V/(2π), r = (500/π)^(1/3) ≈ 5.42 cm.
- Then h = V/(πr²) = 2r ≈ 10.84 cm: **the minimum-area can has height equal to its diameter**.
- Check: S″ = 4π + 4V/r³ > 0, a minimum, with S ≈ 553.6 cm².

**Example 101.20 — Cone in a sphere.** Find the cone of maximum volume inscribed in a sphere of radius R. Let the cone's height be H (vertex at the top of the sphere).

- Its base radius satisfies ρ² = R² − (H − R)² = 2RH − H², so V = (π/3)(2RH − H²)H = (π/3)(2RH² − H³).
- V′ = (π/3)(4RH − 3H²) = 0 → **H = 4R/3**.
- Then V = (π/3)(8R²/9)(4R/3) = 32πR³/81, which is **8/27** of the sphere's volume (4πR³/3).

**Example 101.21 — Window.** A Norman window is a rectangle topped by a semicircle, with total perimeter 10 m. Let r be the radius and h the height of the rectangle:

- 2r + 2h + πr = 10, so h = (10 − (2 + π)r)/2.
- The area is A = 2rh + πr²/2 = 10r − (2 + π/2)r².
- A′ = 0 gives **r = 10/(4 + π) ≈ 1.40 m**, A_max = 50/(4 + π) ≈ **7.00 m²**.

**Example 101.22 — Profit.** P(x) = −2x² + 120x − 500 (in dollars, x items).

- Differentiate: P′ = −4x + 120 = 0 → x = 30.
- Check: P″ = −4 < 0.
- **Maximum profit P(30) = $1300.**

---

## 101.6 Rate of Change and Related Rates
If y = f(x), then dy/dx is the rate of change of y with respect to x. Example: the area A = πr² of a circle changes at dA/dr = 2πr per unit of radius; at r = 5 cm that is 10π ≈ 31.4 cm²/cm.

When several quantities change with time, they are linked by an equation. Differentiate that equation **with respect to t** (chain rule!), *then* substitute the instant's values.

**Steps:** draw, name variables, write the relation, differentiate in t, substitute, solve, include units. **Do not substitute changing values before differentiating.**

**Example 101.23 — Circle.** The radius of a circular oil spill grows at 0.7 cm/s.

- How fast is the area growing when r = 10 cm?
- A = πr² → dA/dt = 2πr dr/dt = 2π(10)(0.7) = **14π ≈ 44 cm²/s**.

**Example 101.24 — Sliding ladder.** A 13 ft ladder leans on a wall; its base slides away at dx/dt = 2 ft/s. How fast does the top slide down when x = 5?
x² + y² = 169 → 2x x′ + 2y y′ = 0 → y′ = −(x/y)x′. At x = 5, y = 12: **y′ = −(5/12)(2) = −5/6 ft/s** (down).

![Ladder](assets/ch101-ladder.svg)

**Example 101.25 — Balloon.** A spherical balloon is inflated at dV/dt = 100 cm³/s. How fast is the radius growing at r = 10 cm?
V = (4/3)πr³ → dV/dt = 4πr² dr/dt → dr/dt = 100/(4π·100) = **1/(4π) ≈ 0.080 cm/s**.

**Example 101.26 — Conical tank.** Water pours into an inverted cone (height 12 cm, top radius 6 cm) at 3 cm³/s.

- How fast is the water level rising when the depth is 4 cm?
- At depth h the surface radius is h/2, so V = (1/3)π(h/2)²h = πh³/12. dV/dt = (πh²/4)dh/dt → dh/dt = 3/(π·16/4) = **3/(4π) ≈ 0.239 cm/s**.

---

## 101.7 Tangents and Normals
The tangent to y = f(x) at (x₀, y₀) has slope f′(x₀): **y − y₀ = f′(x₀)(x − x₀)**; the normal has slope −1/f′(x₀).

![Tangent and normal to y = x²](assets/ch101-tannorm.svg)

**Example 101.27 — Tangent parallel to a given line.** Find the tangent to y = x² − 4x + 5 parallel to y = 2x + 7.

- Slope 2 ⇒ 2x − 4 = 2 ⇒ x = 3, y = 2.
- Tangent: y − 2 = 2(x − 3), i.e. **y = 2x − 4**.

**Example 101.28 — Horizontal and vertical tangents.** For y = x³ − 3x, y′ = 0 at x = ±1:

- Horizontal tangents: y = −2 (at x = 1) and y = 2 (at x = −1).
- A vertical tangent occurs where dy/dx is infinite (dx/dy = 0), e.g. x² + y² = 25 at (±5, 0).

**Example 101.29 — Tangent from an outside point.** Tangent lines to y = x² through (1, −3):

- Tangent at x = a: y = a² + 2a(x − a).
- Substitute (1, −3): a² − 2a − 3 = 0, so a = 3 or −1.
- Lines: y = 6x − 9 and y = −2x − 1.

---

## 101.8 Approximations, Differentials and Errors

### Linear approximation
Near x = a, the tangent line approximates f: **L(x) = f(a) + f′(a)(x − a)**. If Δx is small, **Δy ≈ dy = f′(x) dx**, where dx = Δx is the *differential* of x.

![Differential dy versus Δy](assets/ch101-differential.svg)

**Example 101.30.** f(x) = √x at a = 4:

- L(x) = 2 + (x − 4)/4.
- So √4.1 ≈ 2 + 0.1/4 = **2.025** (true value 2.02485…).

![Linearization](assets/ch101-linearization.svg)

For concave-down f the tangent line lies *above* the graph, so the estimate is an over-estimate (here, 2.025 > 2.02485).

**Example 101.31.** Approximate √25.3.

- Let f(x) = √x, x = 25, Δx = 0.3. dy = (1/(2√25))(0.3) = 0.03.
- So √25.3 ≈ 5 + 0.03 = **5.03** (true 5.0299).

**Example 101.32 — Cube root.** Approximate (26.57)^(1/3): take x = 27, Δx = −0.43, f′ = 1/(3·27^(2/3)) = 1/27. dy = −0.43/27 ≈ −0.0159, so ≈ 3 − 0.0159 = **2.984** (true 2.9840).

### Errors
If x is measured with an error Δx, the error in y = f(x) is approximately dy = f′(x)Δx.
- **Absolute error** in y: Δy ≈ dy.  **Relative error:** Δy/y ≈ dy/y.  **Percentage error:** (Δy/y)·100%.

**Example 101.33.** The edge of a cube is measured as 5 cm with an error of 0.02 cm.

- For V = x³: dV = 3x² dx = 3(25)(0.02) = **1.5 cm³**.
- Relative error: dV/V = 1.5/125 = 0.012 = **1.2%** (that is, 3 times the 0.4% error in the edge).

**Example 101.34.** The radius of a sphere is 9 cm with error 0.03 cm.

- For V = (4/3)πr³: dV = 4πr² dr = 4π(81)(0.03) ≈ **30.5 cm³**.
- Relative error: 3(dr/r) = 3(0.03/9) = 1%.

---

## 101.9 L'Hôpital's Rule
If lim f/g gives **0/0 or ∞/∞** and lim f′/g′ exists (or is ±∞), then **lim f/g = lim f′/g′.**

**Example 101.35.** lim (x→0) (eˣ − 1)/x = lim eˣ/1 = **1**.
**Example 101.36.** lim (x→0) (x − sin x)/x³ → (1 − cos x)/(3x²) → sin x/(6x) → **1/6**.
**Example 101.37.** lim (x→∞) ln x / x → (1/x)/1 → **0**: logs grow slower than any power.
For 0·∞ forms, rewrite as a fraction: lim (x→0⁺) x ln x = lim ln x/(1/x) = lim (1/x)/(−1/x²) = lim (−x) = **0**.
**Example 101.38 — ∞ − ∞.** lim (x→0) (1/x − 1/sin x) = lim (sin x − x)/(x sin x) → (cos x − 1)/(sin x + x cos x) → (−sin x)/(2cos x − x sin x) → **0**.
**Example 101.39 — 1^∞.** L = lim (x→∞) x^(1/x):

- Take ln: ln L = lim (ln x)/x = 0, so **L = 1**.
- Similarly lim (x→0) (cos x)^(1/x²): ln = ln(cos x)/x² → (−tan x)/(2x) → −1/2, so the limit is **e^(−1/2)**.

---

## 101.10 Motion
Position s(t), velocity v = s′, acceleration a = s″. **Speed = |v|.** The particle speeds up when v and a have the same sign, slows when opposite.

- **Displacement** = s(b) − s(a). **Total distance** = add up |movement| between turning points (v = 0).

**Example 101.40.** s(t) = t³ − 6t² + 9t on [0, 4]. v = 3(t − 1)(t − 3).

- Turning points t = 1, 3. s(0) = 0, s(1) = 4, s(3) = 0, s(4) = 4.
- Displacement = 4.
- Total distance = 4 + 4 + 4 = **12**.

---

## Common Mistakes
- **Assuming f′(c) = 0 means extremum** (x³ at 0).
- **Ignoring endpoints** when finding absolute extrema.
- **Assuming f″(c) = 0 means an inflection point.** The concavity must actually change (x⁴ at 0 has no inflection).
- **Substituting numbers before differentiating** in related rates.
- **Using L'Hôpital when the form is not 0/0 or ∞/∞,** e.g., lim (x→0) (x + 1)/(x + 2) = 1/2, not 1/1 by differentiating. Differentiate numerator and denominator *separately* — it is not the quotient rule.
- **Optimizing without checking the domain** or answering with a variable instead of the quantity asked.
- **Applying Rolle/MVT** without verifying continuity on [a, b] and differentiability on (a, b), or reporting a c outside (a, b).
- **Using differentials with a large Δx**, or forgetting the units/sign of the error.
- **Confusing "increasing" with "f′ > 0 at every point."** Strictly increasing functions can have f′ = 0 at isolated points (x³ at 0).

---

## Practice Sets

### Level A — Skills
1. Find the critical numbers of f(x) = x³ − 6x² + 9x + 1.
2. For the same f, give intervals of increase/decrease and all local extrema.
3. For the same f, find where it is concave up/down and the inflection point.
4. Find the absolute max and min of f(x) = x³ − 3x on [0, 2].
5. Find the number c guaranteed by the MVT for f(x) = x³ on [0, 2].
6. Find the linearization of f(x) = eˣ at 0 and use it to estimate e^0.1.
7. Evaluate lim (x→0) (e^(2x) − 1)/x and lim (x→∞) ln x / x.
8. Use the second derivative test (or first derivative test if needed) on f(x) = x⁴ − 4x³.
9. If f′(x) = (x − 1)(x + 2)², where does f have local extrema?
10. Find lim (x→0) (1 − cos x)/x².
11. Show that f(x) = x³ − 3x² + 3x − 100 is strictly increasing on ℝ.
12. On [0, 2π], find where f(x) = sin x + cos x is increasing.
13. Use differentials to approximate √25.3.
14. Use differentials to approximate (26.57)^(1/3).
15. Find the rate of change of the area of a circle with respect to its radius when r = 5 cm.
16. Verify Rolle's Theorem for f(x) = sin 2x on [0, π/2].
17. Find the tangent line to y = x² − 4x + 5 that is parallel to the line y = 2x + 7.
18. Find lim (x→0) (x − sin x)/x³ and lim (x→0⁺) x ln x.
19. Find the local maximum of f(x) = x e⁻ˣ.
20. Find the absolute extrema of f(x) = x − 2 sin x on [0, π].

### Level B — Applications
21. 200 m of fencing encloses a rectangular field along a straight river (no fence on the river). Find the maximum area and the dimensions.
22. An open-top box is made from a 12 cm × 12 cm sheet by cutting squares from the corners. Find the maximum volume.
23. A 13 ft ladder's base slides away from the wall at 2 ft/s. How fast is the top descending when the base is 5 ft out?
24. A spherical balloon is inflated at 100 cm³/s. How fast is the radius increasing when r = 10 cm?
25. s(t) = t³ − 6t² + 9t on [0, 4]: find the displacement and total distance.
26. Find the point on y = √x closest to (4, 0), and the minimum distance.
27. A closed cylindrical can must hold 1000 cm³. Find the radius and height that minimize the surface area, and the minimum area.
28. Show that among rectangles inscribed in a circle of radius R, the square has maximum area.
29. Show that the cone of maximum volume inscribed in a sphere of radius R has height 4R/3, and that its volume is 8/27 of the sphere's.
30. The sum of two positive numbers is 16. Find them if the sum of their squares is minimum.
31. The edge of a cube is measured as 5 cm with an error of 0.02 cm. Estimate the error and the percentage error in the volume.
32. Water pours into an inverted cone (height 12 cm, top radius 6 cm) at 3 cm³/s. How fast is the water level rising when the depth is 4 cm?
33. A company's profit is P(x) = −2x² + 120x − 500 dollars for x items. Find the production level for maximum profit and the maximum profit.
34. Find the point on the curve y = x² nearest to (0, 3) and the minimum distance.
35. A Norman window (rectangle topped by a semicircle) has perimeter 10 m. Find the radius that gives maximum area, and the area.
36. Verify the MVT for f(x) = x³ − 5x² − 3x on [1, 3].

### Level C — Challenge / HOTS
37. Prove that among all rectangles with a fixed perimeter P, the square has the greatest area.
38. Use the MVT to prove |sin a − sin b| ≤ |a − b| for all real a, b.
39. For f(x) = x³ + ax² + bx, find a and b so that f has an inflection point at x = 1 and a local maximum at x = −1.
40. A 6 ft person walks away from a 15 ft lamppost at 4 ft/s. How fast is the length of the shadow increasing, and how fast is the tip of the shadow moving?
41. Prove that tan x > x for 0 < x < π/2 (consider f(x) = tan x − x).
42. Prove: if f′(x) = 0 for all x in an interval, then f is constant on the interval. Deduce that two functions with equal derivatives differ by a constant.
43. Show that x³ − 3x + k = 0 has at most one root in [0, 1], for every real k.
44. Prove that the minimum-surface-area closed cylinder of fixed volume has h = 2r.
45. Evaluate lim (x→0) (1/x − 1/sin x) and lim (x→0) (cos x)^(1/x²).
46. Find the area of the largest rectangle with base on the x-axis and upper vertices on y = 12 − x².
47. Show that the function g(x) = x^(1/x) (x > 0) has its maximum at x = e. Which is larger, e^π or π^e?
48. Two sides of a triangle have fixed lengths a and b; the angle θ between them varies. Show the area is maximum when θ = 90°.

---

## Chapter Summary
- EVT, Rolle and MVT guarantee extrema and a point where instantaneous rate = average rate; MVT ⇒ sign of f′ gives monotonicity, and f′ = 0 ⇒ constant.
- Critical numbers: f′ = 0 or DNE. First derivative test (sign change) classifies them; Candidates Test finds absolute extrema.
- f″ gives concavity; inflection where concavity changes; second derivative test for f′(c) = 0.
- Optimization: one-variable model, domain, critical points. Related rates: differentiate with respect to t first.
- Tangent: y − y₀ = f′(x₀)(x − x₀); normal slope −1/f′(x₀).
- Linearization L(x) = f(a) + f′(a)(x − a); dy = f′(x)dx; relative error dy/y; L'Hôpital for 0/0 and ∞/∞.
- Motion: v = s′, a = s″; displacement vs. distance.

---

## Answer Key
1. f′ = 3x² − 12x + 9 = 3(x − 1)(x − 3) → **x = 1, 3**.
2. Increasing on (−∞, 1) and (3, ∞); decreasing on (1, 3). Local max f(1) = 5; local min f(3) = 1.
3. f″ = 6x − 12: concave down for x < 2, concave up for x > 2; inflection point **(2, 3)**.
4. f(0) = 0, f(1) = −2, f(2) = 2 → absolute max **2** at x = 2; absolute min **−2** at x = 1.
5. 3c² = (8 − 0)/2 = 4 → c = 2/√3 ≈ **1.155**.
6. L(x) = 1 + x; e^0.1 ≈ **1.1** (true 1.10517).
7. **2**; **0**.
8. Critical numbers 0, 3; f″(3) = 36 > 0 → local min f(3) = −27; f″(0) = 0 inconclusive, f′ ≤ 0 on both sides → no extremum at 0.
9. x = 1: f′ changes − to + → local min. x = −2: (x + 2)² ≥ 0 so f′ does not change sign → no extremum.
10. 1/2 (two applications of L'Hôpital: sin x/(2x) → 1/2).
11. f′ = 3(x − 1)² ≥ 0, equal to zero only at x = 1 ⇒ strictly increasing.
12. f′ = cos x − sin x > 0 on **[0, π/4) ∪ (5π/4, 2π]** (decreasing on (π/4, 5π/4)).
13. dy = (1/(2·5))(0.3) = 0.03 → **5.03**.
14. dy = (1/27)(−0.43) ≈ −0.0159 → **2.984**.
15. dA/dr = 2πr = **10π ≈ 31.4 cm²/cm**.
16. f(0) = f(π/2) = 0; f′ = 2cos 2x = 0 → **c = π/4** ∈ (0, π/2).
17. 2x − 4 = 2 → x = 3, y = 2: **y = 2x − 4**.
18. **1/6**; **0**.
19. f′ = e⁻ˣ(1 − x): local (absolute) maximum f(1) = **1/e ≈ 0.368**.
20. Candidates f(0) = 0, f(π/3) = π/3 − √3 ≈ −0.685, f(π) = π: min **π/3 − √3**, max **π**.
21. w(200 − 2w): w = 50, length 100; **5000 m²**.
22. **128 cm³** (x = 2 cm).
23. **5/6 ft/s** downward.
24. **1/(4π) ≈ 0.080 cm/s**.
25. Displacement **4**; total distance **12**.
26. x = 3.5 → point (3.5, √3.5) ≈ (3.5, 1.87); distance √15/2 ≈ **1.94**.
27. r = (500/π)^(1/3) ≈ **5.42 cm**, h = 2r ≈ **10.84 cm**, S ≈ **553.6 cm²**.
28. See Example 101.18: A = 4x√(R² − x²) is maximal at x = R/√2, giving a square of side R√2 and area 2R².
29. See Example 101.20: H = 4R/3, V = 32πR³/81 = (8/27)(4πR³/3).
30. x² + (16 − x)²: derivative 4x − 32 = 0 → x = 8: **8 and 8** (sum of squares 128).
31. dV = 3(25)(0.02) = **1.5 cm³**; percentage error 1.5/125 = **1.2%**.
32. **3/(4π) ≈ 0.239 cm/s**.
33. x = 30 items, **P = $1300**.
34. D² = x² + (x² − 3)², derivative 2x(2x² − 5) = 0 → x = ±√(5/2) = ±√10/2; D² = 5/2 + 1/4 = 11/4, D = **√11/2 ≈ 1.66**. Points (±√10/2, 5/2).
35. r = 10/(4 + π) ≈ **1.40 m**; A = 50/(4 + π) ≈ **7.00 m²**.
36. Average slope −10; 3c² − 10c − 3 = −10 ⇒ c = 1 or 7/3; **c = 7/3**.
37. Width w, length P/2 − w, A = w(P/2 − w); A′ = P/2 − 2w = 0 → w = P/4, so the length is also P/4, a square; A″ = −2 < 0 → maximum.
38. MVT on the interval between a and b gives sin a − sin b = cos(c)(a − b), and |cos c| ≤ 1.
39. f″ = 6x + 2a = 0 at x = 1 → a = −3. f′ = 3x² − 6x + b; f′(−1) = 9 + b = 0 → b = −9. Check: f′ = 3(x + 1)(x − 3) changes + to − at −1 ✓. **a = −3, b = −9**.
40. Let x be the person's distance, s the shadow length: s/6 = (x + s)/15 → s = 2x/3 → ds/dt = (2/3)(4) = **8/3 ft/s**. The tip is at x + s = 5x/3, moving at **20/3 ft/s**.
41. f′ = sec²x − 1 = tan²x > 0 on (0, π/2), so f is increasing; f(0) = 0 ⇒ tan x − x > 0.
42. For x₁ < x₂ in the interval, MVT: f(x₂) − f(x₁) = f′(c)(x₂ − x₁) = 0. If f′ = g′, apply this to f − g.
43. Same argument as Example 101.5: two roots in [0, 1] would force f′(c) = 3(c² − 1) = 0 for some c in (0, 1), impossible.
44. S = 2πr² + 2V/r; S′ = 0 ⇒ V = 2πr³; since V = πr²h, h = 2r; S″ > 0 ⇒ minimum.
45. **0** and **e^(−1/2)** (Examples 101.38, 101.39).
46. A(x) = 2x(12 − x²), A′ = 24 − 6x² = 0 → x = 2; A = 4·8 = **32** (width 4, height 8).
47. ln g = (ln x)/x; derivative (1 − ln x)/x²: positive for x < e, negative for x > e, so max at e. Hence e^(1/e) > π^(1/π); raising to the power eπ gives e^π > π^e. So **e^π is larger** (≈ 23.14 vs 22.46).
48. A = ½ab sin θ; dA/dθ = ½ab cos θ = 0 → θ = 90°; A″ = −½ab sin θ < 0, a maximum of ab/2.
