# Chapter 100 — Derivatives: Rules and Techniques
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Define the derivative as a limit (first principles) and interpret it as slope of a tangent and instantaneous rate of change.
- Differentiate polynomials, roots, trig, exponential and logarithmic functions, deriving the basic ones from the definition.
- Apply the sum, product, quotient and chain rules, alone and in combination.
- Prove that differentiability implies continuity, and decide differentiability of piecewise and absolute-value functions.
- Use implicit differentiation, logarithmic differentiation (including f(x)^g(x)) and parametric differentiation.
- Differentiate inverse functions and inverse trigonometric functions, including with trigonometric substitutions.
- Compute second-order (and higher) derivatives of explicit, implicit and parametric functions, and prove differential-equation identities.
- Write tangent and normal lines, and verify Rolle's Theorem and the Mean Value Theorem for given functions.

## Vocabulary
**derivative**, **difference quotient**, **first principles** (the *ab initio* method), **secant line**, **tangent line**, **normal line**, **instantaneous rate of change**, **differentiable**, **power rule**, **product rule**, **quotient rule**, **chain rule**, **implicit differentiation**, **logarithmic differentiation**, **parametric equations**, **parameter**, **second-order derivative**, **velocity**, **acceleration**, **Rolle's Theorem**, **Mean Value Theorem (Lagrange's MVT)**.

---

## 100.1 The Derivative as a Limit
The **slope of the secant line** through (a, f(a)) and (a + h, f(a + h)) is the **difference quotient**

  [f(a + h) − f(a)] / h.

As h → 0 the secant line rotates toward the **tangent line**. We define the **derivative of f at a**:

  f′(a) = lim (h→0) [f(a + h) − f(a)] / h  (equivalently lim (x→a) [f(x) − f(a)]/(x − a)).

Meaning: (1) the slope of the tangent line at x = a; (2) the **instantaneous rate of change** of f at a. Notations: f′(x), dy/dx, d/dx[f(x)], Dy. Computing f′ directly from this limit is called differentiating **from first principles**.

![Secant lines approaching a tangent](assets/ch100-secants.svg)

**Example 100.1 — From the definition.** f(x) = x². Then
[ (x + h)² − x² ] / h = (2xh + h²)/h = 2x + h → **2x**. So f′(1) = 2: the tangent at (1, 1) has slope 2 (see the figure).

**Example 100.2.** f(x) = √x. Multiply by the conjugate:
(√(x + h) − √x)/h = 1/(√(x + h) + √x) → **1/(2√x)** (x > 0).

**Example 100.3 — Quadratic.** f(x) = 2x² + 3x. [2(x + h)² + 3(x + h) − 2x² − 3x]/h = (4xh + 2h² + 3h)/h = 4x + 2h + 3 → **4x + 3**.

**Example 100.4 — Reciprocal.** f(x) = 1/x. [1/(x + h) − 1/x]/h = [x − (x + h)]/[hx(x + h)] = −1/[x(x + h)] → **−1/x²**.

**Example 100.5 — Units.** If s(t) is position in meters and t is in seconds, s′(t) is velocity in m/s. The units of a derivative are (units of y) per (unit of x).

### Tangent and normal lines
Tangent at x = a: **y − f(a) = f′(a)(x − a)**. The **normal line** is perpendicular, with slope −1/f′(a) (when f′(a) ≠ 0); if f′(a) = 0 the normal is the vertical line x = a.

**Example 100.6.** f(x) = x³ − 3x at x = 2:

- f(2) = 2, f′(x) = 3x² − 3, f′(2) = 9.
- Tangent: y − 2 = 9(x − 2), i.e. **y = 9x − 16**.
- Normal: y − 2 = −(1/9)(x − 2).

![Tangent line to a cubic](assets/ch100-tangent.svg)

---

## 100.2 Basic Rules
Let c and n be constants.

| Rule | Formula |
|---|---|
| Constant | d/dx[c] = 0 |
| Power | d/dx[xⁿ] = n·xⁿ⁻¹ (any real n) |
| Constant multiple | d/dx[c f] = c f′ |
| Sum/difference | d/dx[f ± g] = f′ ± g′ |

**Why the power rule works.** For a positive integer n, (x + h)ⁿ − xⁿ = n xⁿ⁻¹h + (terms with h² or higher), so dividing by h and letting h → 0 gives n xⁿ⁻¹. (Equivalent to the limit (xⁿ − aⁿ)/(x − a) → n aⁿ⁻¹ of Chapter 99.) For n = 3: (x + h)³ − x³ = 3x²h + 3xh² + h³ → 3x².

*Proof of the sum rule.* [(f + g)(x + h) − (f + g)(x)]/h = [f(x + h) − f(x)]/h + [g(x + h) − g(x)]/h → f′ + g′ by the algebra of limits. ∎

**Example 100.7.** d/dx[4x³ − 5x² + 7x − 2] = 12x² − 10x + 7.

**Example 100.8 — Rewrite first.** f(x) = 3√x − 2/x² + π = 3x^(1/2) − 2x⁻² + π.
f′(x) = (3/2)x^(−1/2) + 4x⁻³ = **3/(2√x) + 4/x³**.

### Motion
For position s(t): **velocity v = s′**, **acceleration a = s″** (second derivative: see 63.8).

**Example 100.9.** s(t) = t³ − 6t² + 9t. v = 3t² − 12t + 9 = 3(t − 1)(t − 3), a = 6t − 12.

- The object is at rest at t = 1 and t = 3.
- At t = 2: v = −3 (moving backward), a = 0.

---

## 100.3 Product and Quotient Rules

> **Product rule (Leibniz):** (f g)′ = f′g + f g′.  **Quotient rule:** (f/g)′ = (f′g − f g′)/g².

*Proof of the product rule.* f(x + h)g(x + h) − f(x)g(x) = f(x + h)[g(x + h) − g(x)] + g(x)[f(x + h) − f(x)]. Divide by h and let h → 0, using continuity of f (differentiable ⇒ continuous, 63.9): f(x)g′(x) + g(x)f′(x). ∎

*Proof of the quotient rule.* Write f/g = f·(1/g) and use d/dx(1/g) = −g′/g² (from the chain rule below), then apply the product rule: f′/g − fg′/g² = (f′g − fg′)/g². ∎

**Why not (fg)′ = f′g′?** Take f = g = x: fg = x², derivative 2x, but f′g′ = 1. The product rule adds the effect of each factor changing while the other is held fixed (think of a rectangle of area f·g growing in both side lengths).

**Example 100.10.** d/dx[(x² + 3)(x³ − x)] = 2x(x³ − x) + (x² + 3)(3x² − 1) = **5x⁴ + 6x² − 3**.
Check: expand to x⁵ + 2x³ − 3x → 5x⁴ + 6x² − 3 ✓.

**Example 100.11.** d/dx[x² / (x + 1)] = [2x(x + 1) − x²·1]/(x + 1)² = **(x² + 2x)/(x + 1)²**.

**Example 100.12.** d/dx[(x² + 1)/(x − 1)] = [2x(x − 1) − (x² + 1)]/(x − 1)² = **(x² − 2x − 1)/(x − 1)²**.

**Example 100.13 — Values.** If f(1) = 2, f′(1) = 3, g(1) = 4, g′(1) = −1, then (fg)′(1) = 3·4 + 2·(−1) = **10** and (f/g)′(1) = (3·4 − 2·(−1))/4² = **7/8**.

---

## 100.4 Trigonometric, Exponential and Logarithmic Functions

| f(x) | f′(x) | f(x) | f′(x) |
|---|---|---|---|
| sin x | cos x | eˣ | eˣ |
| cos x | −sin x | aˣ | aˣ ln a |
| tan x | sec² x | ln x | 1/x |
| sec x | sec x tan x | log_a x | 1/(x ln a) |
| cot x | −csc² x | | |
| csc x | −csc x cot x | | |

**Derivations from first principles** (using the limits of Chapter 99).

- **sin x:** [sin(x + h) − sin x]/h = sin x·(cos h − 1)/h + cos x·(sin h)/h → sin x·0 + cos x·1 = **cos x**.
- **cos x:** [cos(x + h) − cos x]/h = cos x·(cos h − 1)/h − sin x·(sin h)/h → **−sin x**.
- **eˣ:** (e^(x + h) − eˣ)/h = eˣ·(eʰ − 1)/h → eˣ·1 = **eˣ**.
- **ln x:** [ln(x + h) − ln x]/h = (1/h) ln(1 + h/x) = (1/x)·ln(1 + h/x)/(h/x) → **1/x**.
- **tan x:** quotient rule on sin x / cos x: (cos² x + sin² x)/cos² x = **sec² x**. The other reciprocal functions are similar.
- **aˣ:** aˣ = e^(x ln a), so by the chain rule the derivative is aˣ ln a.

**Example 100.14.** d/dx[eˣ cos x] = eˣ cos x − eˣ sin x = **eˣ(cos x − sin x)**.

**Example 100.15.** d/dx[x ln x] = ln x + x·(1/x) = **ln x + 1**.

**Example 100.16.** d/dx[ln(sec x + tan x)] = (sec x tan x + sec² x)/(sec x + tan x) = sec x(tan x + sec x)/(sec x + tan x) = **sec x**.

![Derivative rules summary](assets/ch100-rules.svg)

---

## 100.5 The Chain Rule

> If y = f(u) and u = g(x), then **dy/dx = f′(g(x)) · g′(x)** (derivative of the outside, evaluated at the inside, times derivative of the inside).

**Why it works:** dy/dx = (dy/du)(du/dx): rates multiply. If a car is twice as fast as a bike and the bike is 3 times as fast as a walker, the car is 6 times as fast as the walker. (Formally, Δy/Δx = (Δy/Δu)(Δu/Δx), and Δu → 0 as Δx → 0 because g is continuous.)

**Example 100.17.** d/dx[(3x² + 1)⁵] = 5(3x² + 1)⁴ · 6x = **30x(3x² + 1)⁴**.

**Example 100.18.** d/dx[sin(x²)] = cos(x²) · 2x = **2x cos(x²)**.

![sin(x²) and its derivative](assets/ch100-chain.svg)

**Example 100.19.** d/dx[e^(−3x)] = **−3e^(−3x)**; d/dx[ln(x² + 1)] = 2x/(x² + 1).

**Example 100.20 — Several rules together.** h(x) = x² sin(3x). Product, then chain:
h′ = 2x sin(3x) + x² · 3cos(3x) = **2x sin 3x + 3x² cos 3x**.

**Example 100.21 — Nested chain.** d/dx[sin(cos(x²))] = cos(cos(x²)) · (−sin(x²)) · 2x = **−2x sin(x²) cos(cos(x²))**.

**Example 100.22 — Evaluating at a point.** If h(x) = f(g(x)), g(2) = 5, g′(2) = 3, f′(5) = −4, then h′(2) = f′(5)·g′(2) = **−12**.

---

## 100.6 Implicit, Logarithmic and Parametric Differentiation

### Implicit differentiation
When y is not isolated, differentiate both sides with respect to x, treating y as a function of x (so d/dx[y²] = 2y·y′), then solve for y′.

**Example 100.23 — A circle.** x² + y² = 25. 2x + 2y y′ = 0, so **y′ = −x/y**.

- Slope at (3, 4): **−3/4**.
- Tangent: y − 4 = −(3/4)(x − 3).

![Tangent to a circle](assets/ch100-implicit.svg)

**Example 100.24.** Find y′ for x² + xy + y² = 7 at (1, 2).

- Differentiate both sides: 2x + y + x y′ + 2y y′ = 0
- Collect y′ terms: y′(x + 2y) = −(2x + y)
- Solve: y′ = −(2x + y)/(x + 2y)
- Substitute (1, 2): y′ = −(2 + 2)/(1 + 4)
- **y′ = −4/5**

**Example 100.25 — Folium of Descartes.** Find y′ for x³ + y³ = 3xy, and the slope at (3/2, 3/2).

- Differentiate: 3x² + 3y² y′ = 3y + 3x y′
- Collect y′ terms: y′(y² − x) = y − x²
- Solve: **y′ = (y − x²)/(y² − x)**
- At (3/2, 3/2): (1.5 − 2.25)/(2.25 − 1.5)
- **Slope = −1**

### Logarithmic differentiation
Useful for variable exponents and for long products/quotients: take ln of both sides, differentiate implicitly.

**Example 100.26.** Differentiate y = xˣ.

- Take ln: ln y = x ln x
- Differentiate: y′/y = ln x + 1
- Multiply by y: **y′ = xˣ(ln x + 1)**
- At x = 2: 4(1 + ln 2) ≈ **6.77**

**Example 100.27 — f(x)^g(x).** Differentiate y = x^(sin x).

- Take ln: ln y = sin x · ln x
- Differentiate: y′/y = cos x ln x + sin x / x
- Multiply by y: **y′ = x^(sin x)[cos x ln x + (sin x)/x]**
- Likewise, (sin x)ˣ has derivative (sin x)ˣ[ln sin x + x cot x]

**Example 100.28 — Product/quotient.** Differentiate y = √[(x − 1)(x − 2)/(x − 3)].

- Take ln: ln y = ½[ln(x − 1) + ln(x − 2) − ln(x − 3)]
- Differentiate: y′/y = ½[1/(x − 1) + 1/(x − 2) − 1/(x − 3)]
- **y′ = (y/2)[1/(x − 1) + 1/(x − 2) − 1/(x − 3)]**

**Example 100.29 — Both variable.** Find y′ if x^y = y^x.

- Take ln: y ln x = x ln y
- Differentiate: y′ ln x + y/x = ln y + (x/y) y′
- Collect y′ terms: y′(ln x − x/y) = ln y − y/x
- **y′ = y(x ln y − y)/[x(y ln x − x)]**

### Parametric differentiation
If x = x(t) and y = y(t) (t is the **parameter**), then by the chain rule

> **dy/dx = (dy/dt)/(dx/dt)**, provided dx/dt ≠ 0.

**Example 100.30.** x = at², y = 2at. dx/dt = 2at, dy/dt = 2a, so **dy/dx = 1/t**.

**Example 100.31 — Ellipse.** x = 3 cos t, y = 2 sin t. dy/dx = 2cos t/(−3 sin t) = −(2/3)cot t. At t = π/4: **−2/3**, and the point is (3/√2, √2).

![Tangent to a parametric ellipse](assets/ch100-parametric.svg)

**Example 100.32 — Cycloid.** x = a(θ − sin θ), y = a(1 − cos θ). dx/dθ = a(1 − cos θ), dy/dθ = a sin θ, so dy/dx = sin θ/(1 − cos θ) = **cot(θ/2)**.

---

## 100.7 Inverse Functions and Inverse Trigonometric Functions
If g = f⁻¹, then **g′(b) = 1/f′(g(b))**.

| f(x) | f′(x) | Domain |
|---|---|---|
| sin⁻¹ x | 1/√(1 − x²) | −1 < x < 1 |
| cos⁻¹ x | −1/√(1 − x²) | −1 < x < 1 |
| tan⁻¹ x | 1/(1 + x²) | all real x |
| cot⁻¹ x | −1/(1 + x²) | all real x |
| sec⁻¹ x | 1/(\|x\|√(x² − 1)) | \|x\| > 1 |
| csc⁻¹ x | −1/(\|x\|√(x² − 1)) | \|x\| > 1 |

![Inverse sine and its derivative](assets/ch100-arcsin.svg)

**Example 100.33.** Derive (sin⁻¹ x)′: y = sin⁻¹ x ⇒ sin y = x ⇒ cos y · y′ = 1 ⇒ y′ = 1/cos y = 1/√(1 − x²) (cos y ≥ 0 because y ∈ [−π/2, π/2]).

**Example 100.34.** Derive (tan⁻¹ x)′:

- Differentiate tan y = x: sec² y · y′ = 1 ⇒ y′ = 1/(1 + tan² y) = **1/(1 + x²)**.
- Chain-rule variant: d/dx[tan⁻¹(2x)] = 2/(1 + 4x²).

**Example 100.35 — Chain.** d/dx[sin⁻¹(x²)] = 2x/√(1 − x⁴).

**Example 100.36 — Simplify first by a substitution.** Differentiate y = tan⁻¹[2x/(1 − x²)].

- Put x = tan θ: 2x/(1 − x²) = tan 2θ, so y = 2θ = 2 tan⁻¹ x (for |x| < 1), and **y′ = 2/(1 + x²)**.
- Similar case, x = sin θ: sin⁻¹(2x√(1 − x²)) = 2 sin⁻¹ x for |x| < 1/√2, with derivative 2/√(1 − x²).
- Similar case, x = tan θ: cos⁻¹[(1 − x²)/(1 + x²)] = 2 tan⁻¹ x (x ≥ 0), with derivative 2/(1 + x²).

---

## 100.8 Second-Order (and Higher) Derivatives
f″ = (f′)′ = d²y/dx² is the second derivative; f‴ the third. For position, a = s″. In Chapter 101, f″ measures concavity.

**Example 100.37.** y = x² ln x. y′ = 2x ln x + x; y″ = 2 ln x + 2 + 1 = **2 ln x + 3**.

**Example 100.38 — A differential-equation identity.** If y = 500e^(7x) + 600e^(−7x), then y″ = 49·500e^(7x) + 49·600e^(−7x) = **49y**.

**Example 100.39 — Implicit second derivative.** x² + y² = 25: y′ = −x/y. y″ = −(y − x y′)/y² = −(y + x²/y)/y² = −(y² + x²)/y³ = **−25/y³**.

**Example 100.40 — Parametric second derivative.** For x = a(θ − sin θ), y = a(1 − cos θ): dy/dx = cot(θ/2), so
d²y/dx² = [d/dθ(dy/dx)]/(dx/dθ) = [−½ csc²(θ/2)]/[a(1 − cos θ)] = **−1/[a(1 − cos θ)²]** = −1/(4a sin⁴(θ/2)).

**Example 100.41 — Prove (1 − x²)y″ − x y′ = 0 for y = sin⁻¹ x.** y′ = (1 − x²)^(−1/2), so √(1 − x²)·y′ = 1.

- Differentiate: √(1 − x²)·y″ − x y′/√(1 − x²) = 0.
- Multiply by √(1 − x²): (1 − x²)y″ − x y′ = 0. ∎

**Example 100.42 — x = sin t, y = sin pt.** Show (1 − x²)y″ − x y′ + p² y = 0. Here dy/dx = p cos pt / cos t, and y″ = [(−p² sin pt cos t + p cos pt sin t)/cos² t]/cos t. Multiply by 1 − x² = cos² t: (1 − x²)y″ = −p² sin pt + p cos pt tan t, while x y′ = p cos pt tan t. Subtracting gives −p² sin pt = −p² y, so (1 − x²)y″ − x y′ + p² y = 0. ∎

---

## 100.9 Differentiability and Continuity

> **Theorem.** If f is differentiable at a, then f is continuous at a.

*Proof.* For x ≠ a, f(x) − f(a) = [(f(x) − f(a))/(x − a)]·(x − a). Let x → a: the right side → f′(a)·0 = 0. Hence lim f(x) = f(a). ∎

The **converse is false**: |x| is continuous at 0 but not differentiable there (the one-sided derivatives are −1 and +1). Derivatives fail to exist at:
- a **corner** (e.g., |x| at 0: slopes −1 and +1 from either side),
- a **cusp** (x^(2/3) at 0),
- a **vertical tangent** (x^(1/3) at 0),
- a **discontinuity**.

![Where derivatives fail](assets/ch100-nondiff.svg)

![Corner versus smooth](assets/ch100-corner.svg)

For piecewise functions, test **left-hand derivative = right-hand derivative** at the join: lim (h→0⁻) and lim (h→0⁺) of [f(a + h) − f(a)]/h.

**Example 100.43.** f(x) = { x², x ≤ 1; ax + b, x > 1 }.

- For differentiability at 1 we need (i) continuity: a + b = 1, (ii) equal slopes: a = 2.
- So **a = 2, b = −1**.

**Example 100.44 — |x − 2|.** Continuous everywhere.

- Right-hand derivative at 2: lim (h→0⁺) |h|/h = 1.
- Left-hand derivative at 2: lim (h→0⁻) |h|/h = −1.
- Not differentiable at 2 (a corner).
- Likewise |x − 1| + |x − 2| fails to be differentiable exactly at x = 1 and x = 2.

**Example 100.45 — x|x|.** f′(0) = lim (h→0) h|h|/h = lim |h| = 0, so x|x| **is** differentiable at 0, with f′(0) = 0.

**Example 100.46 — A subtle case.** f(x) = x² sin(1/x), f(0) = 0.

- At 0: [f(h) − f(0)]/h = h sin(1/h) → 0 by Squeeze, so f′(0) = 0.
- But for x ≠ 0, f′(x) = 2x sin(1/x) − cos(1/x), which has no limit as x → 0: the derivative exists everywhere yet is not continuous at 0.

**The derivative function.** The sign of f′ tells whether f rises or falls, and f′ = 0 at flat tangents.

![f and its derivative](assets/ch100-f-fprime.svg)

---

## 100.10 Rolle's Theorem and the Mean Value Theorem (Verification)
(The theorems and their consequences are developed fully in Chapter 101; here we practise the verification exercises that asks.)

> **Rolle's Theorem.** If f is (i) continuous on [a, b], (ii) differentiable on (a, b), (iii) f(a) = f(b), then f′(c) = 0 for some c in (a, b).
> **Mean Value Theorem (MVT, Lagrange).** If f satisfies (i) and (ii) only, then f′(c) = [f(b) − f(a)]/(b − a) for some c in (a, b).

**To verify:** check the hypotheses, then solve f′(c) = 0 (or = the average slope) and confirm c lies *inside* (a, b).

**Example 100.47 — Rolle.** f(x) = x² − 5x + 6 on [2, 3].

- Polynomial, so continuous and differentiable.
- Check endpoints: f(2) = f(3) = 0.
- Solve f′(x) = 2x − 5 = 0 ⇒ **c = 5/2** ∈ (2, 3). ✓

**Example 100.48 — MVT.** f(x) = x³ − 5x² − 3x on [1, 3]. f(1) = −7, f(3) = −27, average slope = −10. f′(x) = 3x² − 10x − 3 = −10 ⇒ 3x² − 10x + 7 = 0 ⇒ x = 1 or 7/3. Only **c = 7/3** lies in the open interval (1, 3).

**Example 100.49 — When it does not apply.** f(x) = [x] on [5, 9]:

- Rolle fails: f(5) = 5 and f(9) = 9 differ, and f is not continuous at 6, 7, 8.
- Also f(x) = |x| on [−1, 1] has f(−1) = f(1) but f′(0) fails to exist, so Rolle's conclusion fails (f′ is never 0): hypothesis (ii) is essential.

---

## Common Mistakes
- **Product-of-derivatives error:** (fg)′ ≠ f′g′, and (f/g)′ ≠ f′/g′.
- **Forgetting the chain rule:** d/dx[sin 3x] = 3cos 3x, not cos 3x.
- **Power rule on exponentials:** d/dx[eˣ] = eˣ, not x·eˣ⁻¹; d/dx[2ˣ] = 2ˣ ln 2. And d/dx[xˣ] is neither x·xˣ⁻¹ nor xˣ ln x: use logarithmic differentiation.
- **Forgetting y′ in implicit differentiation.**
- **Sign errors in the quotient rule:** numerator is f′g − fg′ (order matters).
- **Differentiating a constant like π² or e³ as if variable:** they have derivative 0.
- **Thinking continuous ⇒ differentiable.** Only the reverse is true.
- **Applying Rolle/MVT without checking continuity on [a, b] and differentiability on (a, b)**, or accepting a c outside (a, b).
- **Parametric slope upside down:** dy/dx = (dy/dt)/(dx/dt), not dx/dt over dy/dt; and the second derivative divides by dx/dt again.

---

## Practice Sets

### Level A — Skills
1. Differentiate 4x³ − 5x² + 7x − 2.
2. Differentiate 3√x − 2/x² + π.
3. Differentiate (x² + 3)(x³ − x).
4. Differentiate x²/(x + 1).
5. Differentiate sin(3x²).
6. Differentiate eˣ cos x.
7. Differentiate x ln x.
8. Differentiate (2x + 1)⁶.
9. Differentiate tan(2x).
10. Find dy/dx at (1, 2) for x² + xy + y² = 7.
11. Use first principles to differentiate f(x) = 2x² + 3x.
12. Use first principles to show d/dx[cos x] = −sin x.
13. Differentiate sin⁻¹(x²).
14. Differentiate x^(sin x) (x > 0).
15. Differentiate ln(sec x + tan x).
16. Differentiate tan⁻¹[2x/(1 − x²)] for |x| < 1.
17. Find dy/dx if x = at², y = 2at.
18. Find d²y/dx² for y = x² ln x.
19. Differentiate sin(cos(x²)).
20. Differentiate y = √[(x − 1)(x − 2)/(x − 3)] using logarithms.

### Level B — Applications
21. Write the tangent line to y = √x at x = 9.
22. A particle has s(t) = t³ − 6t² + 9t (m, s). Find v(2), a(2), and when it is at rest.
23. Find the normal line to y = x² at (1, 1).
24. A population is P(t) = 1000e^(0.05t). Find P′(10) with units.
25. Find a and b so that f(x) = { x², x ≤ 1; ax + b, x > 1 } is differentiable at x = 1.
26. Verify Rolle's Theorem for f(x) = x² − 5x + 6 on [2, 3]. Explain why it does not apply to f(x) = [x] on [5, 9].
27. Verify the Mean Value Theorem for f(x) = x³ − 5x² − 3x on [1, 3].
28. For x = a(θ − sin θ), y = a(1 − cos θ) find dy/dx and d²y/dx².
29. If y = 500e^(7x) + 600e^(−7x), show that d²y/dx² = 49y.
30. Show that f(x) = |x − 2| is continuous but not differentiable at x = 2. Find all points where f(x) = |x − 1| + |x − 2| is not differentiable.
31. Find the derivative of (sin x)ˣ.
32. Find the tangent line to x³ + y³ = 3xy at (3/2, 3/2).
33. If f(1) = 2, f′(1) = 3, g(1) = 4, g′(1) = −1, find (fg)′(1) and (f/g)′(1).
34. If x = a(cos θ + θ sin θ), y = a(sin θ − θ cos θ), find dy/dx.
35. Find the tangent line to the ellipse x = 3 cos t, y = 2 sin t at t = π/4.

### Level C — Challenge / HOTS
36. Find the derivative of xˣ at x = 2.
37. Use the limit definition to show d/dx[1/x] = −1/x².
38. f(x) = x³ + x. Find (f⁻¹)′(2).
39. Find all points on y = x³ − 3x with a horizontal tangent.
40. Find equations of both tangent lines to y = x² that pass through (1, −3).
41. Prove that a function differentiable at a point is continuous there. Is f(x) = |x| a counterexample to the converse? Explain.
42. If x^y = y^x, find dy/dx.
43. If y = sin⁻¹ x, prove (1 − x²)y″ − x y′ = 0.
44. Let f(x) = x² sin(1/x) (x ≠ 0), f(0) = 0. Show f is differentiable at 0 but f′ is not continuous at 0.
45. If x = sin t and y = sin pt, prove (1 − x²)y″ − x y′ + p²y = 0.
46. Find d²y/dx² for x² + y² = 25 and express it in terms of y only.
47. Show that d/dx[cos⁻¹((1 − x²)/(1 + x²))] = 2/(1 + x²) for x > 0, using the substitution x = tan θ.

---

## Chapter Summary
- f′(a) = lim [f(a + h) − f(a)]/h: tangent slope and instantaneous rate of change; derive derivatives of xⁿ, sin, cos, eˣ, ln from first principles.
- Power, sum, constant-multiple, product, quotient and chain rules; derivatives of trig, exponential, log and inverse trig functions.
- Implicit differentiation: differentiate both sides, include y′, solve. Log differentiation for variable exponents and long products. Parametric: dy/dx = (dy/dt)/(dx/dt).
- Tangent line: y − f(a) = f′(a)(x − a). Velocity = s′, acceleration = s″; second derivatives for explicit, implicit and parametric forms.
- Differentiable ⇒ continuous, but corners, cusps and vertical tangents are not differentiable.
- Rolle: f(a) = f(b) ⇒ f′(c) = 0. MVT: f′(c) = (f(b) − f(a))/(b − a). Check the hypotheses and that c lies in (a, b).

---

## Answer Key
1. 12x² − 10x + 7.
2. 3/(2√x) + 4/x³.
3. 5x⁴ + 6x² − 3.
4. (x² + 2x)/(x + 1)².
5. 6x cos(3x²).
6. eˣ(cos x − sin x).
7. ln x + 1.
8. 12(2x + 1)⁵.
9. 2 sec²(2x).
10. y′ = −(2x + y)/(x + 2y) = **−4/5**.
11. [2(x + h)² + 3(x + h) − 2x² − 3x]/h = 4x + 2h + 3 → **4x + 3**.
12. [cos(x + h) − cos x]/h = cos x·(cos h − 1)/h − sin x·(sin h)/h → cos x·0 − sin x·1 = **−sin x**.
13. 2x/√(1 − x⁴).
14. x^(sin x)[cos x ln x + (sin x)/x].
15. **sec x**.
16. 2/(1 + x²) (put x = tan θ: the expression equals 2θ).
17. 1/t.
18. y′ = 2x ln x + x; y″ = **2 ln x + 3**.
19. −2x sin(x²) cos(cos(x²)).
20. y′ = (y/2)[1/(x − 1) + 1/(x − 2) − 1/(x − 3)].
21. f(9) = 3, f′(9) = 1/6 → y = 3 + (x − 9)/6.
22. v = 3t² − 12t + 9 → v(2) = −3 m/s; a = 6t − 12 → a(2) = 0 m/s²; at rest at t = 1 s and t = 3 s.
23. Tangent slope 2, normal slope −1/2: y − 1 = −(1/2)(x − 1), i.e. y = −x/2 + 3/2.
24. P′(t) = 50e^(0.05t); P′(10) = 50e^0.5 ≈ **82.4 people per time unit** (units of P per unit of t).
25. Continuity: a + b = 1; slope: a = 2 → **a = 2, b = −1**.
26. f(2) = f(3) = 0, polynomial; f′(c) = 2c − 5 = 0 gives **c = 5/2** ∈ (2, 3). [x] is discontinuous at 6, 7, 8 and f(5) = 5 ≠ 9 = f(9), so Rolle's hypotheses fail.
27. Average slope (−27 − (−7))/2 = −10; 3c² − 10c − 3 = −10 ⇒ c = 1 or 7/3; **c = 7/3** ∈ (1, 3).
28. dy/dx = sin θ/(1 − cos θ) = cot(θ/2); d²y/dx² = **−1/[a(1 − cos θ)²]**.
29. y″ = 49·500e^(7x) + 49·600e^(−7x) = 49y.
30. For |x − 2|: left derivative −1, right derivative +1 ⇒ not differentiable at 2, though continuous. |x − 1| + |x − 2| is not differentiable at **x = 1 and x = 2**.
31. (sin x)ˣ[ln(sin x) + x cot x].
32. Slope (y − x²)/(y² − x) = −1 at (3/2, 3/2): **y = −x + 3**.
33. (fg)′(1) = 3·4 + 2·(−1) = **10**; (f/g)′(1) = (12 + 2)/16 = **7/8**.
34. dx/dθ = aθ cos θ, dy/dθ = aθ sin θ ⇒ dy/dx = **tan θ**.
35. At t = π/4 the point is (3/√2, √2) with slope −2/3: **y − √2 = −(2/3)(x − 3/√2)**, i.e. y = −(2/3)x + 2√2.
36. xˣ(1 + ln x) at 2 = 4(1 + ln 2) ≈ **6.77**.
37. [1/(x + h) − 1/x]/h = [x − (x + h)]/[hx(x + h)] = −1/[x(x + h)] → −1/x².
38. f(1) = 2 so f⁻¹(2) = 1; f′(1) = 4; (f⁻¹)′(2) = **1/4**.
39. f′ = 3x² − 3 = 0 → x = ±1: points (−1, 2) and (1, −2).
40. Tangent at x = a: y = a² + 2a(x − a). Through (1, −3): −3 = a² + 2a − 2a² → a² − 2a − 3 = 0 → a = 3 or a = −1. Lines: **y = 6x − 9** and **y = −2x − 1**.
41. Proof in 63.9. |x| is continuous at 0 but not differentiable there (left/right derivatives −1 and 1), so yes: it shows continuity does not imply differentiability.
42. Take logs: y ln x = x ln y, giving y′ = y(x ln y − y)/[x(y ln x − x)].
43. See Example 100.41.
44. f′(0) = lim h sin(1/h) = 0. For x ≠ 0, f′(x) = 2x sin(1/x) − cos(1/x); the cos(1/x) term oscillates, so lim (x→0) f′(x) does not exist, hence f′ is not continuous at 0.
45. See Example 100.42.
46. y′ = −x/y, y″ = −(y² + x²)/y³ = **−25/y³**.
47. Put x = tan θ (0 < θ < π/2): (1 − x²)/(1 + x²) = cos 2θ, so cos⁻¹(…) = 2θ = 2 tan⁻¹ x. Its derivative is **2/(1 + x²)**.
