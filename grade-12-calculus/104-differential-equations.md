# Chapter 104 — Differential Equations
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Find the **order** and **degree** of a differential equation and recognize when degree is not defined.
- Verify that a function is a solution; distinguish general and particular solutions.
- **Form** a differential equation by eliminating the arbitrary constants of a family of curves.
- Sketch and interpret slope fields, and sketch solution curves through given points.
- (BC) Approximate solutions with Euler's method.
- Solve **variable-separable**, **homogeneous** and **linear first-order** equations (integrating factor), with and without initial conditions.
- Model exponential growth/decay, Newton's law of cooling, mixing problems, orthogonal trajectories and logistic growth.
- Interpret equilibrium solutions and long-term behavior.

## Vocabulary
**differential equation**, **order**, **degree**, **ordinary DE**, **general solution** (family of curves), **particular solution**, **arbitrary constant**, **initial condition**, **slope field** (direction field), **solution curve**, **variable separable**, **homogeneous function / homogeneous DE**, **linear first-order DE**, **integrating factor (I.F.)**, **Euler's method**, **step size**, **exponential growth/decay**, **half-life**, **doubling time**, **logistic model**, **carrying capacity**, **equilibrium solution**, **orthogonal trajectories**.

---

## 104.1 What Is a Differential Equation?
A **differential equation** (DE) is an equation containing a function and its derivatives. Instead of asking "what number x?", it asks "what *function* y?"

Examples: dy/dx = 3y, dy/dx = x − y, d²y/dx² + y = 0, dP/dt = 0.02P(1 − P/500).

Because only one independent variable appears, these are **ordinary** differential equations (ODEs). (Equations with partial derivatives are PDEs and are not studied here.)

**Why DEs matter:** Rates of change are easier to observe than formulas. "The population grows at a rate proportional to its size" is a DE; solving it gives the formula for the population.

### Order and Degree
- The **order** is the order of the *highest derivative* in the equation.
- The **degree** is the *power of the highest-order derivative* once the equation is written as a polynomial in the derivatives (no fractional powers or derivatives inside sin, eˣ, log…). If the equation cannot be written as a polynomial in the derivatives, **the degree is not defined**.

| Equation | Order | Degree |
|---|---|---|
| dy/dx + 5y = 0 | 1 | 1 |
| d²y/dx² + 3(dy/dx)² = 0 | 2 | 1 |
| (d²y/dx²)² + (dy/dx)³ + y = 0 | 2 | 2 |
| d³y/dx³ + 2(d²y/dx²)² + dy/dx = 0 | 3 | 1 |
| [1 + (dy/dx)²]^(3/2) = d²y/dx² | 2 | 2 (square both sides: (1 + y′²)³ = y″²) |
| dy/dx + sin(dy/dx) = 0 | 1 | not defined (not polynomial in y′) |
| y″ + e^(y′) = 0 | 2 | not defined |

**Example 104.1.** Find order and degree of x (d²y/dx²)³ + (dy/dx)⁴ + y = 0.
The highest derivative is d²y/dx² (order 2) raised to the power 3, so **order 2, degree 3**. (Note that the degree concerns the highest-*order* derivative, not the highest power that appears anywhere: (dy/dx)⁴ does not set the degree.)

---

## 104.2 General and Particular Solutions
A **solution** is a function that makes the equation true. The **general solution** of an nth-order DE contains **n arbitrary constants** (a family of curves). An initial condition such as y(0) = 4 picks one **particular solution**.

**Example 104.2 — Verifying a solution.** Show y = x − 1 + 2e⁻ˣ solves dy/dx = x − y.

- Differentiate: dy/dx = 1 − 2e⁻ˣ.
- Right side: x − y = x − (x − 1 + 2e⁻ˣ) = 1 − 2e⁻ˣ ✓.

**Example 104.3.** y = Ce^(3x) solves dy/dx = 3y for every C:

- Differentiate: dy/dx = 3Ce^(3x) = 3y ✓.
- If y(0) = 4 then C = 4, so y = 4e^(3x).

**Example 104.4 (second order).** Show y = A cos 2x + B sin 2x solves y″ + 4y = 0.
y′ = −2A sin 2x + 2B cos 2x; y″ = −4A cos 2x − 4B sin 2x = −4y ✓. Two constants for a second-order equation.

![A general solution is a family of curves](assets/ch104-family.svg)

### Forming a Differential Equation
Given a family of curves with n arbitrary constants, **differentiate n times** and **eliminate the constants** to get a DE of order n having that family as general solution.

**Example 104.5 (one constant).** Eliminate C from the family y = Cx².

- Differentiate: y′ = 2Cx, so C = y′/(2x).
- Substitute: y = (y′/(2x))x² = xy′/2 → **x dy/dx = 2y**.

**Example 104.6 (two constants).** Family y = ae^(3x) + be^(−x).
y′ = 3ae^(3x) − be^(−x); y″ = 9ae^(3x) + be^(−x).
Eliminate a and b: y′ + y = 4ae^(3x) and y″ + y′ = 12ae^(3x), so y″ + y′ = 3(y′ + y) (both a and b are gone), i.e. **y″ − 2y′ − 3y = 0**. (Shortcut: the exponents 3 and −1 are the roots of r² − 2r − 3 = 0.) Check: 9a e^(3x) + b e^(−x) − 6ae^(3x) + 2be^(−x) − 3ae^(3x) − 3be^(−x) = 0 ✓.

**Example 104.7 (parabolas y² = 4ax).** Differentiate: 2yy′ = 4a. Substitute 4a = y²/x: 2yy′ = y²/x → **y = 2xy′** (for y ≠ 0).

**Example 104.8 (circles touching the x-axis at the origin).** x² + (y − a)² = a² → x² + y² = 2ay.

- Differentiate: 2x + 2yy′ = 2ay′, so a = (x + yy′)/y′.
- Substitute: x² + y² = 2y(x + yy′)/y′ → (x² + y²)y′ = 2xy + 2y²y′ → **(x² − y²) dy/dx = 2xy**.

**Example 104.9 (one constant, two terms).** Family y = a sin(x + b): two constants, so differentiate twice: y′ = a cos(x + b), y″ = −a sin(x + b) = −y, giving **y″ + y = 0**.

---

## 104.3 Slope Fields
A DE dy/dx = f(x, y) tells us the **slope** of the solution curve at *every point* (x, y), even before we know the solution. A **slope field** draws a short line segment with that slope at a grid of points.

**Example 104.10.** For dy/dx = x − y:
- At (0, 0): slope 0. At (2, 0): slope 2. At (0, 2): slope −2. At (1, 1): slope 0.
- Slope is 0 everywhere along the line y = x (the **nullcline**). Above it (y > x) slopes are negative; below it they are positive.

To sketch a solution, start at the initial point and follow the segments, always tangent to them. The red curve is the solution through (0, 1): y = x − 1 + 2e⁻ˣ.

![Slope field for dy/dx = x − y](assets/ch104-slope-field.svg)

**Reading slope fields**
- If the slope depends only on x, segments in each vertical column are parallel (dy/dx = g(x)).
- If it depends only on y, segments in each horizontal row are parallel (autonomous equation).
- Solution curves can never cross, because each point has just one slope (when the conditions of the existence–uniqueness theorem hold).
- Horizontal segments mark equilibrium solutions or turning points.

---

## 104.4 Euler's Method (BC)
When we cannot solve a DE exactly, we follow the slope field in small steps. With step size h:

**x_(n+1) = xₙ + h,  y_(n+1) = yₙ + h · f(xₙ, yₙ).**

This uses the tangent line (local linearization) to move from one point to the next.

**Example 104.11.** dy/dx = x + y, y(0) = 1, h = 0.5. Estimate y(2).

| n | xₙ | yₙ | slope = xₙ + yₙ | yₙ₊₁ = yₙ + 0.5·slope |
|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 1.5 |
| 1 | 0.5 | 1.5 | 2 | 2.5 |
| 2 | 1 | 2.5 | 3.5 | 4.25 |
| 3 | 1.5 | 4.25 | 5.75 | 7.125 |

So y(2) ≈ **7.125**. The exact solution y = 2eˣ − x − 1 gives y(2) = 2e² − 3 ≈ 11.78. Euler's method **underestimates** here because the solution is concave up (tangent lines lie below the curve). A smaller h gives a better approximation.

![Euler's method](assets/ch104-euler.svg)

**Example 104.12 (the effect of h).** For dy/dx = y, y(0) = 1, the exact y(1) = e ≈ 2.71828.

- Euler with h = 0.25: (1.25)⁴ = 2.4414.
- Euler with h = 0.5: (1.5)² = 2.25.
- Euler with h = 1: 2.
- Each halving of h roughly halves the error.

---

## 104.5 Variable Separable Equations
A DE is **separable** if it can be written dy/dx = g(x)·h(y). Then put all y's on one side and all x's on the other, and integrate:

**(1/h(y)) dy = g(x) dx  ⟹  ∫ dy/h(y) = ∫ g(x) dx.**

**Why it works:** By the Chain Rule, if y is a function of x, ∫ (1/h(y)) (dy/dx) dx = ∫ (1/h(y)) dy. So integrating both sides with respect to x is legitimate.

**Steps:** (1) Separate. (2) Integrate both sides — put **+C on one side only**. (3) Solve for y if possible. (4) Use the initial condition.

**Example 104.13.** dy/dx = 2xy, y(0) = 3.
- Separate and integrate: dy/y = 2x dx → ln|y| = x² + C → y = Ae^(x²).
- Initial condition: y(0) = 3 gives A = 3. **y = 3e^(x²)**. Check: y′ = 3e^(x²)·2x = 2x·y ✓.

![Separable equation steps](assets/ch104-separable.svg)

**Example 104.14.** dy/dx = x/y², y(0) = 2. y² dy = x dx → y³/3 = x²/2 + C; at (0, 2): C = 8/3. y³ = 3x²/2 + 8 → **y = ∛(1.5x² + 8)**.

**Example 104.15.** dy/dx = x e^(−y), y(0) = 0. eʸ dy = x dx → eʸ = x²/2 + C; C = 1. **y = ln(x²/2 + 1)**.

**Example 104.16 (finite-time blow-up).** dy/dx = y², y(0) = 1. dy/y² = dx → −1/y = x + C; C = −1, so **y = 1/(1 − x)**, valid for x < 1 and → ∞ as x → 1⁻.

**Example 104.17 (trigonometric inverse).** Solve (1 + x²) dy = (1 + y²) dx.
Separate: dy/(1 + y²) = dx/(1 + x²). Integrate: tan⁻¹ y = tan⁻¹ x + C. Using tan(A − B) we can write this as **(y − x)/(1 + xy) = C′**. With y(0) = 1, C = π/4 and **y = (1 + x)/(1 − x)**.

**Example 104.18.** dy/dx = e^(x + y). Write as e^(−y) dy = eˣ dx → −e^(−y) = eˣ + C → **eˣ + e^(−y) = C′**, i.e. y = −ln(C′ − eˣ).

**Example 104.19.** x y dy/dx = (x + 2)(y + 2): y/(y + 2) dy = (x + 2)/x dx → ∫ (1 − 2/(y + 2)) dy = ∫ (1 + 2/x) dx → y − 2 ln|y + 2| = x + 2 ln|x| + C.

**Warning:** The constant function y = 0 for dy/dx = 2xy is covered by A = 0. Always check whether dividing by h(y) lost a constant solution.

---

## 104.6 Homogeneous Differential Equations
A function F(x, y) is **homogeneous of degree n** if F(λx, λy) = λⁿF(x, y). Examples: x² + y², xy, x/y (degree 2, 2, 0).
A first-order DE dy/dx = F(x, y) is **homogeneous** if F is homogeneous of degree 0, i.e. it depends only on the ratio y/x: dy/dx = g(y/x).

**Method:** Put **y = vx**, so dy/dx = v + x dv/dx. The equation becomes x dv/dx = g(v) − v, which is *separable*:
**dv/(g(v) − v) = dx/x.** Integrate, then replace v by y/x.

**Why it works:** the slope depends only on the direction from the origin, so the slope field is constant along every ray through the origin; the substitution v = y/x names the ray.

![Slope is constant along each ray through the origin](assets/ch104-homogeneous.svg)

**Example 104.20.** dy/dx = (x + y)/x, y(1) = 2. Put y = vx: v + x v′ = 1 + v → x v′ = 1 → v = ln|x| + C. So y = x ln|x| + Cx. y(1) = 2 gives C = 2: **y = x(ln x + 2)**.

**Example 104.21.** dy/dx = (x² + y²)/(xy), y(1) = 1. y = vx:

- Separate: v + x v′ = (1 + v²)/v → x v′ = 1/v → v dv = dx/x.
- Integrate: v²/2 = ln|x| + C → y² = 2x²(ln|x| + C).
- Initial condition y(1) = 1: C = 1/2.
- **y² = x²(2 ln x + 1)**, so y = x√(2 ln x + 1).

**Example 104.22.** Solve (x² − y²) dy/dx = 2xy (the circle family of Example 104.8).
dy/dx = 2xy/(x² − y²) = 2v/(1 − v²) with y = vx. x v′ = 2v/(1 − v²) − v = v(1 + v²)/(1 − v²).
Separate: (1 − v²)/(v(1 + v²)) dv = dx/x. Partial fractions: 1/v − 2v/(1 + v²). Integrate: ln|v| − ln(1 + v²) = ln|x| + c → v/(1 + v²) = Cx → xy/(x² + y²) = Cx → **x² + y² = ky**, circles through the origin tangent to the x-axis ✓ (this is the family we started from).

**Example 104.23.** Solve dy/dx = y/x + tan(y/x), y(1) = π/6. y = vx:

- Separate and integrate: x v′ = tan v → cot v dv = dx/x → ln|sin v| = ln|x| + c → sin(y/x) = Cx. = dx/x → ln|sin v| = ln|x| + c → sin(y/x) = Cx.
- At (1, π/6): C = 1/2, so **sin(y/x) = x/2**, y = x sin⁻¹(x/2).

**How to recognize homogeneous DEs:** replace x → λx, y → λy; if λ cancels completely, substitute y = vx. (If the DE is homogeneous in dx/dy form, x = vy is easier.)

---

## 104.7 Linear First-Order Differential Equations
A **linear** first-order DE has the standard form

**dy/dx + P(x) y = Q(x)**,

where P and Q are functions of x only (or constants). (Also dx/dy + P(y)x = Q(y).)

### Integrating factor
Multiply both sides by **I.F. = e^(∫P dx)**. Because (I.F.)′ = P·(I.F.), the left side becomes the derivative of a product:

d/dx [ y · e^(∫P dx) ] = Q · e^(∫P dx).

Integrate: **y · e^(∫P dx) = ∫ Q · e^(∫P dx) dx + C.**

**Why it works:** the integrating factor is chosen exactly so that the left side is the product-rule derivative of y·(I.F.); the DE then reduces to one integration.

**Example 104.24.** dy/dx + 2y = e^(−x), y(0) = 1. P = 2, I.F. = e^(2x).
(y e^(2x))′ = e^(−x)·e^(2x) = eˣ → y e^(2x) = eˣ + C → y = e^(−x) + Ce^(−2x). y(0) = 1: 1 = 1 + C → C = 0. **y = e^(−x)**.

**Example 104.25 (standardize first).** x dy/dx + 2y = x², x > 0, y(1) = 1. Divide by x: dy/dx + (2/x)y = x. I.F. = e^(2 ln x) = x².
(x² y)′ = x³ → x²y = x⁴/4 + C → y = x²/4 + C/x². y(1) = 1: C = 3/4. **y = x²/4 + 3/(4x²)**.

**Example 104.26.** dy/dx + y tan x = sec x, y(0) = 0. I.F. = e^(∫tan x dx) = e^(ln|sec x|) = sec x. (y sec x)′ = sec²x → y sec x = tan x + C → y = sin x + C cos x. y(0) = 0: **y = sin x**.

**Example 104.27 (family of solutions).** y′ + y = x. I.F. = eˣ:

- Integrate: (yeˣ)′ = xeˣ → yeˣ = (x − 1)eˣ + C → **y = x − 1 + Ce^(−x)**.
- Steady state: all the curves approach the line y = x − 1 as x grows.
- Transient: the Ce^(−x) part dies out.

![Solutions of y′ + y = x approach y = x − 1](assets/ch104-linear-if.svg)

**Example 104.28 (x as a function of y).** y dx − (x + 2y²) dy = 0: dx/dy − x/y = 2y, I.F. = e^(−∫dy/y) = 1/y: (x/y)′ = 2 → x/y = 2y + C → **x = 2y² + Cy**.

---

## 104.8 Exponential Growth and Decay
If a quantity changes at a rate **proportional to itself**, dy/dt = ky, then separating gives dy/y = k dt, ln|y| = kt + C, so

**y = y₀ e^(kt).**

- k > 0: growth. k < 0: decay.
- **Doubling time** = ln 2 / k. **Half-life** = ln 2 / |k|.

![Exponential growth and decay](assets/ch104-exponential.svg)

**Example 104.29 (bacteria).** A culture has 500 cells and doubles every 3 hours.

- Model: y = 500·2^(t/3) = 500e^(kt) with k = (ln 2)/3. = 500e^(kt) with k = (ln 2)/3.
- After 10 h: ≈ **5,040** cells.

**Example 104.30 (population).** A city's population is 100,000 in 1990 and 200,000 in 2000. Assuming growth proportional to size, find the population in 2010.

- Doubling in 10 years means the population doubles again: **400,000**.

**Example 104.31 (radioactive decay).** If 10% of a substance decays in 5 years, find its half-life. 0.9 = e^(5k) → k = ln 0.9/5 ≈ −0.02107; half-life = ln 2/0.02107 ≈ **32.9 years**.

**Example 104.32 (carbon dating).** C-14 has half-life 5730 years, so k = −ln 2/5730. A sample has 30% of its original C-14: t = ln(1/0.3)/(ln 2/5730) ≈ **9,953 years**.

**Example 104.33 (continuous compounding).** Money grows at rate dA/dt = rA. At r = 8% per year it doubles in ln 2/0.08 ≈ **8.66 years**.

### Newton's Law of Cooling
The temperature T of an object changes at a rate proportional to the *difference* from the surroundings A: **dT/dt = −k(T − A).** This is both separable and linear; the substitution u = T − A turns it into exponential decay: **T = A + (T₀ − A)e^(−kt).**

**Example 104.34.** Coffee at 90 °C in a 20 °C room cools to 70 °C in 10 min.

- Model: 50 = 70e^(−10k), so k = (ln 1.4)/10 ≈ 0.0336., so k = (ln 1.4)/10 ≈ 0.0336.
- It reaches 40 °C when 20 = 70e^(−kt): t = ln 3.5/k ≈ **37.2 min**.

### Mixing problems
If a tank holds Q(t) kg of salt, then dQ/dt = (rate in) − (rate out).

**Example 104.35.** A 100-L tank contains 10 kg of salt. Pure water enters at 5 L/min and the well-mixed solution leaves at 5 L/min.

- Concentration Q/100, so dQ/dt = −5·Q/100 = −Q/20, Q = 10e^(−t/20).
- Q = 2 kg when e^(−t/20) = 1/5: t = 20 ln 5 ≈ **32.2 min**.

**Example 104.36 (a limit).** A 100-L tank of pure water receives brine of 0.5 kg/L at 4 L/min, with the mixture leaving at 4 L/min. dQ/dt = 2 − 0.04Q — linear with I.F. e^(0.04t) — giving Q = 50(1 − e^(−0.04t)). The salt approaches **50 kg** (the equilibrium where in = out), and at t = 25 min Q = 50(1 − e⁻¹) ≈ **31.6 kg**.

![Approach to a limit (tank, RC circuit): Q = Q∞(1 − e^(−t/τ))](assets/ch104-approach.svg)

### Orthogonal trajectories
A curve that meets every member of a family at right angles is an **orthogonal trajectory**. Find the DE of the family, replace dy/dx by −dx/dy (the negative reciprocal slope), and solve.

**Example 104.37.** Family y = Cx²:

- y′ = 2y/x.
- Orthogonal slope −x/(2y): 2y dy = −x dx → **x²/2 + y² = C′** (ellipses).

---

## 104.9 Logistic Growth
Populations cannot grow exponentially forever. The **logistic equation** limits growth by a **carrying capacity K**:

**dP/dt = kP(1 − P/K),**  solution  **P(t) = K / (1 + Ae^(−kt)),  A = (K − P₀)/P₀.**

**Why it works:** When P is small, 1 − P/K ≈ 1 and growth is nearly exponential. As P → K the factor → 0 and growth stops. The equation is separable (partial fractions: 1/(P(1 − P/K)) = 1/P + 1/(K − P)).

**Key features**
- Equilibrium solutions: P = 0 (unstable) and P = K (stable). If 0 < P < K, P increases toward K; if P > K, P decreases toward K.
- lim P(t) = K as t → ∞.
- Growth rate dP/dt is **largest at P = K/2**, where the graph has its **inflection point**; there the rate equals kK/4.

![Logistic growth](assets/ch104-logistic.svg)

The graph of dP/dt versus P is a downward parabola with zeros at 0 and K and its peak at K/2:

![Logistic rate curve](assets/ch104-logistic-rate.svg)

**Example 104.38.** dP/dt = 0.3P(1 − P/1200), P(0) = 200.
- K = 1200, k = 0.3, A = (1200 − 200)/200 = 5, so P = 1200/(1 + 5e^(−0.3t)).
- P(10) ≈ **960.8**. Fastest growth at P = 600 with rate 0.3·600·(1/2) = **90 per unit time**.
- P = 900 when 1 + 5e^(−0.3t) = 4/3 → e^(−0.3t) = 1/15 → t = ln 15/0.3 ≈ **9.03**.

---

## Common Mistakes
1. Adding +C to both sides (or forgetting it); losing the constant solution when dividing by h(y).
2. Writing ∫ dy/y = ln y without absolute values, and losing sign information.
3. Putting x-terms and y-terms on the same side and integrating "mixed" terms.
4. In Euler's method, using the *new* slope instead of the slope at the *start* of the step.
5. Confusing the logistic rate maximum (P = K/2) with the limiting value (P = K).
6. Using T = T₀e^(−kt) for cooling instead of T = A + (T₀ − A)e^(−kt).
7. Assuming solution curves in a slope field can cross.
8. Degree: counting the power of a lower-order derivative, or giving a degree when the equation is not polynomial in the derivatives.
9. Linear DEs: forgetting to divide by the coefficient of y′ before reading P(x); the I.F. uses P from the **standard form**.
10. Homogeneous DEs: after y = vx, forgetting that dy/dx = v + x dv/dx (not just x dv/dx).
11. Forming DEs: not eliminating *all* constants, or differentiating fewer times than the number of constants.

---

## Practice Sets

### Level A — Skills
1. Find the order and degree: (a) d³y/dx³ + 2(d²y/dx²)² + dy/dx = 0 (b) (y′)³ + y″ + 5y = 0 (c) y′ + sin y′ = 0 (d) [1 + (y′)²]^(3/2) = 4y″ (e) x²y″ + (y′)⁴ = ln x.
2. Show y = Ce^(3x) solves dy/dx = 3y, then find the solution with y(0) = 4.
3. Show that y = A cos 2x + B sin 2x is a solution of y″ + 4y = 0.
4. Form the DE of the family y = ax² + b.
5. Form the DE of the family y = ae^(3x) + be^(−x).
6. Solve dy/dx = 6x²y with y(0) = 5.
7. Solve dy/dx = x/y with y(0) = −3.
8. Solve dy/dx = y/x for x > 0 with y(1) = 2.
9. Solve dy/dx = y² cos x with y(0) = 1.
10. If dy/dt = 0.2y and y(0) = 50, find y(10).
11. For dy/dx = y − x, compute the slope at (0, 0), (1, 0), (1, 2), (2, 2), (0, −1). Along which line is the slope 0?
12. Use Euler's method with h = 0.5 for dy/dx = x − y, y(0) = 1, to estimate y(1). Compare with the exact value y(1) = 2/e.
13. A population obeys dP/dt = 0.1P(1 − P/800). Identify K, the population at which growth is fastest, and the growth rate there.
14. Solve dy/dx = x e^(−y) with y(0) = 0.
15. Solve the homogeneous DE dy/dx = (x + y)/x with y(1) = 2.
16. Solve the linear DE dy/dx + 2y = e^(−x) with y(0) = 1.
17. Solve x dy/dx + 2y = x² (x > 0) with y(1) = 1.
18. Solve dy/dx + y tan x = sec x with y(0) = 0.
19. Find the general solution of dy/dx = e^(x + y).
20. Solve (1 + x²) dy = (1 + y²) dx with y(0) = 1.

### Level B — Applications
21. A culture starts with 500 bacteria and doubles every 3 hours. Write P(t) and find the time to reach 10,000.
22. A fossil contains 30% of its original carbon-14 (half-life 5730 years). How old is it?
23. Coffee at 90 °C in a 20 °C room is 70 °C after 10 minutes. When will it reach 40 °C?
24. For dP/dt = 0.3P(1 − P/1200), P(0) = 200, find P(10) and the time when P = 900.
25. $2000 is invested at 5% continuously compounded interest: dA/dt = 0.05A. Find the value after 10 years and the doubling time.
26. A quantity satisfies dy/dt = ky with y(2) = 6 and y(5) = 48. Find k and y(0).
27. The population of a town was 100,000 in 1990 and 200,000 in 2000, with growth proportional to size. Find the population in 2010.
28. If 10% of a radioactive substance decays in 5 years, how long until half decays?
29. A 100-L tank holds 10 kg of salt. Pure water enters at 5 L/min and the mixture leaves at 5 L/min. When does the tank contain 2 kg of salt?
30. A 100-L tank of pure water receives brine of 0.5 kg/L at 4 L/min while 4 L/min leaves. Find Q(t), the limit of Q, and Q(25).
31. Show that the family of circles touching the x-axis at the origin satisfies (x² − y²) dy/dx = 2xy, and solve this equation by y = vx.
32. Find the curve through (0, 1) for which the slope at any point equals the ordinate plus the product of abscissa and ordinate.
33. Use Euler's method with h = 0.25 for dy/dx = y, y(0) = 1, to estimate y(1), and compare with e.
34. Solve y dx − (x + 2y²) dy = 0 (treat x as the dependent variable).

### Level C — Challenge / HOTS
35. For dy/dt = y(y − 2), find the equilibrium solutions and classify each as stable or unstable.
36. A population obeys dP/dt = 0.04P − 0.0001P². Find the carrying capacity and the maximum growth rate.
37. Find the family of curves orthogonal (perpendicular) to y = Cx².
38. Solve dy/dx = y², y(0) = 1, and explain what happens at x = 1.
39. Prove that the substitution y = vx turns any homogeneous equation dy/dx = g(y/x) into a separable one, and solve dy/dx = y/x + tan(y/x), y(1) = π/6.
40. Derive the integrating-factor formula: show that d/dx[y e^(∫P dx)] = e^(∫P dx)(y′ + Py).
41. The slope of a curve at (x, y) equals y/x² and the curve passes through (1, 2). Find its equation.
42. Show that the function y = e^x(A cos x + B sin x) satisfies y″ − 2y′ + 2y = 0, and form the DE of y = a e^(2x) + b e^(−3x).
43. In Newton's law dT/dt = −k(T − A), show that the *excess temperature* T − A decays exponentially and find when it has halved, in terms of k.
44. Show that dP/dt = kP(1 − P/K) has P(t) = K/(1 + Ae^(−kt)) as its solution by separating variables and using partial fractions.

---

## Chapter Summary
- Order = highest derivative; degree = its power (when polynomial). The general solution has as many constants as the order; forming a DE = eliminate the constants.
- A slope field shows dy/dx at every point; solution curves follow it and never cross.
- Euler's method: y_new = y + h·f(x, y).
- Separable: dy/h(y) = g(x) dx; integrate both sides, include one +C, then use the initial condition.
- Homogeneous: dy/dx = g(y/x); put y = vx ⟹ separable.
- Linear: y′ + Py = Q; I.F. = e^(∫P dx); y·I.F. = ∫ Q·I.F. dx + C.
- dy/dt = ky ⟹ y = y₀e^(kt); doubling time ln 2/k, half-life ln 2/|k|.
- Newton's cooling: T = A + (T₀ − A)e^(−kt). Mixing: dQ/dt = in − out.
- Logistic: P = K/(1 + Ae^(−kt)); fastest growth at P = K/2; limit K.

---

## Answer Key
1. (a) order 3, degree 1 (b) order 2, degree 1 (c) order 1, degree not defined (d) squaring: 16y″² = (1 + y′²)³ → order 2, degree 2 (e) order 2, degree 1.
2. y′ = 3Ce^(3x) = 3y ✓; y = 4e^(3x)
3. y″ = −4A cos 2x − 4B sin 2x = −4y ✓
4. y′ = 2ax, y″ = 2a ⟹ **x y″ = y′** (i.e. x d²y/dx² − dy/dx = 0)
5. **y″ − 2y′ − 3y = 0** (roots 3 and −1)
6. y = 5e^(2x³)
7. y = −√(x² + 9)
8. y = 2x
9. y = 1/(1 − sin x)
10. 50e² ≈ 369.45
11. Slopes: 0, −1, 1, 0, −1; slope is 0 along y = x
12. Euler: y(0.5) = 0.5, y(1) ≈ 0.5; exact 2/e ≈ 0.736 (Euler underestimates)
13. K = 800; fastest at P = 400; rate = 20
14. y = ln(x²/2 + 1)
15. y = x(ln x + 2)
16. y = e^(−x)
17. y = x²/4 + 3/(4x²)
18. y = sin x
19. e^(−y) = C − eˣ, i.e. y = −ln(C − eˣ)
20. tan⁻¹ y = tan⁻¹ x + π/4 ⟹ y = (1 + x)/(1 − x)
21. P(t) = 500·2^(t/3); t = 3 log₂ 20 ≈ 12.97 hours
22. ≈ 9,953 years
23. ≈ 37.2 minutes
24. P(10) ≈ 960.8; P = 900 at t ≈ 9.03
25. 2000e^(0.5) ≈ $3,297.44; doubling time ln 2/0.05 ≈ 13.86 years
26. e^(3k) = 8 → k = ln 2 ≈ 0.693; y(0) = 6/4 = 1.5
27. 400,000
28. ≈ 32.9 years
29. 20 ln 5 ≈ 32.2 min
30. Q = 50(1 − e^(−0.04t)); limit 50 kg; Q(25) ≈ 31.6 kg
31. From x² + (y − a)² = a²: x² + y² = 2ay ⟹ (x² − y²)y′ = 2xy (Example 104.8). Solving with y = vx gives x² + y² = ky (Example 104.22).
32. y′ = y(1 + x) ⟹ ln y = x + x²/2 (y(0) = 1) ⟹ y = e^(x + x²/2)
33. (1.25)⁴ ≈ 2.4414 vs e ≈ 2.7183 (underestimate)
34. x = 2y² + Cy (I.F. 1/y)
35. y = 0 stable (y′ < 0 just above 0 and > 0 just below); y = 2 unstable
36. dP/dt = 0.04P(1 − P/400): K = 400; maximum rate at P = 200 is 0.04·200·½ = 4
37. x²/2 + y² = C (ellipses)
38. y = 1/(1 − x); defined for x < 1 and y → ∞ as x → 1⁻ (blow-up in finite time)
39. y = vx ⟹ x v′ = g(v) − v ⟹ dv/(g(v) − v) = dx/x. For g(v) = v + tan v: cot v dv = dx/x ⟹ sin(y/x) = Cx; with y(1) = π/6, C = 1/2 ⟹ y = x sin⁻¹(x/2)
40. d/dx[y e^(∫P)] = y′e^(∫P) + y·P e^(∫P) = e^(∫P)(y′ + Py) by the product and chain rules
41. dy/y = dx/x² ⟹ ln y = −1/x + C; y(1) = 2 ⟹ C = ln 2 + 1 ⟹ y = 2e^(1 − 1/x)
42. y′ = e^x[(A + B) cos x + (B − A) sin x]; y″ = e^x[2B cos x − 2A sin x]; y″ − 2y′ + 2y = 0 ✓ (characteristic roots 1 ± i). For y = ae^(2x) + be^(−3x): y″ + y′ − 6y = 0
43. Let u = T − A: du/dt = −ku, so u = u₀e^(−kt); half at t = ln 2/k
44. 1/(P(1 − P/K)) = 1/P + 1/(K − P) ⟹ ln|P/(K − P)| = kt + c ⟹ P/(K − P) = Ce^(kt) ⟹ P = K/(1 + Ae^(−kt)) with A = 1/C
