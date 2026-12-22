# Chapter 71 — Functions and Transformations
*Grade 11 · Algebra 2*

## Learning Goals
By the end of this chapter you will be able to:
- Use function notation, and identify the domain and range of a function.
- Decide whether a relation is a function (mapping diagrams and the vertical line test).
- Recognize and graph the standard real functions: constant, identity, polynomial, rational, modulus (absolute value), signum, greatest integer (floor), square root and reciprocal.
- Describe and write transformations: shifts, reflections, stretches and shrinks (vertical and horizontal), and the graphs of |f(x)| and f(|x|).
- Identify even and odd functions algebraically and from symmetry, and use the even/odd decomposition.
- Compute average rate of change and interpret key features of graphs.
- Add, subtract, multiply, divide and compose functions, with domains.
- Decide when a function is one-one and onto, and find inverse functions.

## Vocabulary
**function**, **domain**, **codomain**, **range**, **function notation**, **real function**, **constant / identity function**, **modulus function**, **signum function**, **greatest integer (floor) function**, **parent function**, **transformation**, **translation**, **reflection**, **vertical stretch/shrink**, **even function**, **odd function**, **average rate of change**, **piecewise function**, **composition**, **one-one (injective)**, **onto (surjective)**, **inverse function**.

---

## 71.1 What Is a Function?
A **function** assigns to each input exactly one output. The set of allowed inputs is the **domain**; the set of outputs actually produced is the **range**; any set containing the range that we declare in advance is a **codomain**. We write f(x) (read "f of x") for the output when the input is x. (Chapter 70 develops the set-theoretic definition: a function is a relation in which every element of the domain has exactly one image.)

![Function machine and mapping diagrams](assets/ch071-function-machine.svg)

**Why it works:** If one input could give two outputs, the rule would be unpredictable. Requiring *exactly one* output makes f(3) a single, well-defined number.

**Vertical line test.** A graph is a function's graph if every vertical line meets it at most once.

![Vertical line test](assets/ch071-vertical-line-test.svg)

**Example 71.1 — Evaluating.** Let f(x) = 2x² − 3x + 1.

- Then f(4) = 2(16) − 12 + 1 = **21**, and f(−1) = 2 + 3 + 1 = **6**.
- Also f(a + 1) = 2(a+1)² − 3(a+1) + 1 = 2a² + 4a + 2 − 3a − 3 + 1 = **2a² + a**.

**Example 71.2 — Finding the domain.** Two restrictions cause trouble: *dividing by zero* and *even roots of negatives*.
- g(x) = 1/(x − 5): x ≠ 5, domain all reals except 5.
- h(x) = √(3x − 6): need 3x − 6 ≥ 0, so x ≥ 2, domain [2, ∞).
- k(x) = √(9 − x²)/(x − 1): need −3 ≤ x ≤ 3 and x ≠ 1, domain [−3, 1) ∪ (1, 3].

**Example 71.3 — Piecewise function.** f(x) = x + 2 if x < 1; x² if x ≥ 1.

- Then f(−4) = −2, f(1) = 1, f(3) = 9.
- Use the rule whose condition the input satisfies.

**Example 71.3b — Finding a range.** The range of f(x) = (x + 1)/(x − 3): set y = (x + 1)/(x − 3) and solve for x: x = (3y + 1)/(y − 1). A solution exists for every y ≠ 1, so the range is **all reals except 1**. (Compare the horizontal asymptote y = 1 in Chapter 73.)

---

## 71.2 The Standard Real Functions and Their Graphs
A **real function** has domain and range inside R. Here are the standard ones (their graphs are the "building blocks" for everything else).

**Constant function.** f(x) = c for every x. Domain R, range {c}; the graph is a horizontal line.
**Identity function.** f(x) = x. Domain R, range R; the line y = x through the origin at 45°.

![Constant and identity functions](assets/ch071-const-identity.svg)

**Polynomial function.** f(x) = a₀ + a₁x + … + aₙxⁿ (aₙ ≠ 0, n a whole number). Domain R. The constant, identity, linear (ax + b), quadratic (ax² + bx + c) and cubic functions are all polynomial functions (Chapter 72).

**Rational function.** f(x) = p(x)/q(x) with p, q polynomials and q(x) ≠ 0; the domain excludes the zeros of q. The simplest are y = 1/x (odd, domain and range R − {0}) and y = 1/x² (even, range (0, ∞)).

![Two basic rational functions](assets/ch071-rational-gallery.svg)

**Modulus (absolute value) function.** f(x) = |x| = x if x ≥ 0; −x if x < 0. Domain R, range [0, ∞); the graph is a V with vertex at the origin; |x| is even.

**Signum function.** f(x) = sgn x = |x|/x = 1 if x > 0; 0 if x = 0; −1 if x < 0. Domain R, range {−1, 0, 1}; sgn is odd, and |x| = x · sgn x.

![Modulus and signum functions](assets/ch071-modulus-signum.svg)

**Greatest integer (floor) function.** f(x) = ⌊x⌋ = the greatest integer that is less than or equal to x (also written [x]). Domain R, range Z. For x in [n, n + 1) with n an integer, ⌊x⌋ = n, so the graph is a staircase of horizontal steps of width 1, with a filled dot at the left end and an open dot at the right end of each step. The **fractional part** is {x} = x − ⌊x⌋, always in [0, 1).

![Greatest integer function](assets/ch071-greatest-integer.svg)

**Square root and cube root.** √x (domain [0, ∞), range [0, ∞)); ∛x (domain R, range R).

![Parent functions](assets/ch071-parent-functions.svg)

| Parent | Domain | Range |
|---|---|---|
| y = x | all reals | all reals |
| y = x² | all reals | y ≥ 0 |
| y = \|x\| | all reals | y ≥ 0 |
| y = √x | x ≥ 0 | y ≥ 0 |
| y = x³ | all reals | all reals |
| y = 1/x | x ≠ 0 | y ≠ 0 |
| y = ⌊x⌋ | all reals | integers |
| y = sgn x | all reals | {−1, 0, 1} |

**Example 71.4 — Floor values.** ⌊3.7⌋ = 3; ⌊−1.3⌋ = **−2** (not −1: −2 is the greatest integer ≤ −1.3); ⌊−4⌋ = −4. The fractional part {−1.3} = −1.3 − (−2) = 0.7.

**Example 71.5 — Solving a floor equation.** ⌊2x − 1⌋ = 3 means 3 ≤ 2x − 1 < 4, so 4 ≤ 2x < 5 and **2 ≤ x < 2.5**.

**Example 71.6 — Modulus equations and inequalities.**
- |2x − 3| = 5 → 2x − 3 = 5 or 2x − 3 = −5 → **x = 4 or x = −1**.
- |x − 2| < 3 means "the distance from x to 2 is less than 3": −3 < x − 2 < 3, so **−1 < x < 5**.
- |x + 1| ≥ 2 → x + 1 ≥ 2 or x + 1 ≤ −2 → **x ≥ 1 or x ≤ −3**.

**Example 71.7 — A ceiling model.** A car park charges ₹20 per hour *or part of an hour*. For t hours the charge is 20⌈t⌉ (⌈t⌉ is the least integer ≥ t; also equal to −⌊−t⌋). t = 2.3 gives 20 × 3 = **₹60**; t = 3 gives ₹60; t = 3.01 gives ₹80.

---

## 71.3 Key Features: Even, Odd, Rate of Change
**Key features** to describe a graph: intercepts; intervals where it is increasing/decreasing; maximum/minimum; symmetry; end behavior.

**Even and odd.** f is **even** if f(−x) = f(x) for every x in the domain (symmetric about the y-axis, like x² and |x|). f is **odd** if f(−x) = −f(x) (symmetric about the origin, like x³, 1/x and sgn x). The domain must be symmetric about 0 for either to make sense.

**Example 71.8.** f(x) = x⁴ − 3x²: f(−x) = x⁴ − 3x² = f(x) → **even**. g(x) = x³ + x: g(−x) = −x³ − x = −g(x) → **odd**. h(x) = x² + x: h(−x) = x² − x, neither → **neither**.

**Rules.** even + even = even; odd + odd = odd; even × even = even; odd × odd = **even**; even × odd = odd.
*Proof of "odd × odd = even":* if f, g are odd and h = fg, then h(−x) = f(−x)g(−x) = (−f(x))(−g(x)) = f(x)g(x) = h(x). ∎

**Even–odd decomposition.** Every function whose domain is symmetric about 0 is the sum of an even and an odd function:
f(x) = ½[f(x) + f(−x)] + ½[f(x) − f(−x)].
The first bracket is even, the second is odd (check by replacing x with −x). **Example 71.9:** for f(x) = x³ + x² + x + 1 the even part is x² + 1 and the odd part is x³ + x.

### Average rate of change
On [a, b] the average rate of change of f is **(f(b) − f(a)) / (b − a)** — the slope of the secant line.

**Example 71.10.** f(x) = x² on [1, 4]: (16 − 1)/(4 − 1) = **5**. On [0, 1]: (1 − 0)/1 = 1. The parabola gets steeper as x grows. For f(x) = x³ on [1, 3]: (27 − 1)/2 = **13**.

---

## 71.4 Transformations
Start with a parent y = f(x). Each change below moves every point of the graph.

| New function | Effect |
|---|---|
| y = f(x) + k | shift **up** k (down if k < 0) |
| y = f(x − h) | shift **right** h (left if h < 0) |
| y = −f(x) | reflect over the x-axis |
| y = f(−x) | reflect over the y-axis |
| y = a·f(x), \|a\| > 1 | vertical **stretch** by a |
| y = a·f(x), 0 < \|a\| < 1 | vertical **shrink** |
| y = f(bx), b > 1 | **horizontal shrink** by factor 1/b (x-coordinates divided by b) |
| y = f(x/c), c > 1 | horizontal **stretch** by factor c |
| y = \|f(x)\| | the parts below the x-axis are reflected above it |
| y = f(\|x\|) | keep the right half, then mirror it across the y-axis |

**Why it works:** Adding k to the output raises every point by k. But f(x − h) takes the value f(0) at x = h, so the whole picture slides *right* — inside changes act "backwards." Similarly f(2x) reaches any given output when x is *half* as large, so the picture is squeezed horizontally.

![Translations of y = x²](assets/ch071-translations.svg)

![Reflection and stretch of y = x²](assets/ch071-reflect-stretch.svg)

**Example 71.11.** Describe y = −2(x + 3)² + 5 from y = x².

- Order: shift left 3; stretch vertically by 2; reflect over the x-axis; shift up 5.
- Vertex **(−3, 5)**, opens down, maximum 5.

**Example 71.12.** Write y = |x| shifted right 4, reflected over the x-axis, and up 1: **y = −|x − 4| + 1**.

**Example 71.13 — Tracking a point.** If (2, 5) lies on y = f(x), then on y = 3f(x − 1) + 2 the point is (2 + 1, 3·5 + 2) = **(3, 17)**. Inside changes move x; outside changes move y. If (4, 8) is on y = f(x), then (2, 8) is on y = f(2x), and (8, −7) is on y = −f(x/2) + 1.

**Example 71.14 — |f(x)|.** y = |x² − 4|: the parabola x² − 4 dips below the x-axis between −2 and 2; reflecting that part upward gives 4 − x² on [−2, 2]. The graph touches zero at x = ±2, has a local maximum 4 at x = 0, and range [0, ∞). It is increasing on [−2, 0] and on [2, ∞), decreasing on (−∞, −2] and on [0, 2].

---

## 71.5 Algebra of Functions and Composition
Functions can be added, subtracted, multiplied, divided: (f + g)(x) = f(x) + g(x), and so on, with domain D_f ∩ D_g (plus g(x) ≠ 0 for f/g). **Composition** feeds one function into another: **(f ∘ g)(x) = f(g(x))**.

![Composition machine](assets/ch071-composition.svg)

**Domain of f ∘ g:** all x in the domain of g for which g(x) is in the domain of f.

**Example 71.15.** Let f(x) = 2x + 3 and g(x) = x².

- Then (f ∘ g)(x) = 2x² + 3 and (g ∘ f)(x) = (2x + 3)².
- At x = 2: f(g(2)) = f(4) = 11, but g(f(2)) = g(7) = 49.
- **Order matters.**

**Example 71.16 — Modeling.** A store takes 20% off, then you pay 8% tax.

- With d(p) = 0.8p and t(p) = 1.08p, the cost is t(d(p)) = 0.864p.
- A $50 item costs $43.20.

**Example 71.17 — Domain of a composition.** f(x) = √x, g(x) = x² − 9.

- f(g(x)) = √(x² − 9) needs x² ≥ 9: domain **(−∞, −3] ∪ [3, ∞)**.
- And g(f(x)) = x − 9 but only for x ≥ 0: domain **[0, ∞)**, even though the formula x − 9 alone looks defined everywhere.

**Example 71.18 — f ∘ g ≠ g ∘ f.** f(x) = x² + 1, g(x) = 2x − 3: (f ∘ g)(x) = (2x − 3)² + 1 = 4x² − 12x + 10, while (g ∘ f)(x) = 2(x² + 1) − 3 = 2x² − 1.

Composition **is associative**: (f ∘ g) ∘ h = f ∘ (g ∘ h), since both mean "apply h, then g, then f."

---

## 71.6 One-One, Onto, and Inverse Functions
A function f is **one-one (injective)** if different inputs always give different outputs: f(a) = f(b) ⇒ a = b. Graphically: every **horizontal** line meets the graph at most once. It is **onto (surjective)** if its range is the whole codomain: every y in the codomain equals f(x) for some x.

**Example 71.19.** f(x) = 3x + 2 is one-one: f(a) = f(b) → 3a + 2 = 3b + 2 → a = b.

- It is onto R: for any y, x = (y − 2)/3 gives f(x) = y.
- But g(x) = x² is **not** one-one on R, because g(2) = g(−2); and as a function R → R it is not onto, since no x gives −1.

An **inverse** f⁻¹ undoes f: f⁻¹(f(x)) = x and f(f⁻¹(x)) = x. It exists (as a function) exactly when f is **one-one and onto** its codomain (one-one on its range, if we take the range as the codomain).

**To find f⁻¹:** write y = f(x); swap x and y; solve for y.

**Example 71.20.** f(x) = 2x − 1.

- Swap: x = 2y − 1, so y = (x + 1)/2.
- **f⁻¹(x) = (x + 1)/2.** Check: f(f⁻¹(x)) = 2·(x+1)/2 − 1 = x ✓.

**Why it works:** Swapping x and y swaps the coordinates of every point, so the graphs are mirror images over the line y = x.

![Function and inverse](assets/ch071-inverse.svg)

**Example 71.21 — Restricting the domain.** f(x) = (x − 2)² + 1 is not one-one, but on x ≥ 2 it is.

- Swap: x = (y − 2)² + 1 → y = 2 + √(x − 1).
- **f⁻¹(x) = 2 + √(x − 1), x ≥ 1.**

**Example 71.22 — Inverse as a model.** Taxi fare C = 2.5 + 1.8m.

- Solving for m gives m = (C − 2.5)/1.8, the miles you can ride for fare C.
- For C = 29.5, m = **15** miles.

**Example 71.23 — Inverse of a composition.** (f ∘ g)⁻¹ = g⁻¹ ∘ f⁻¹ ("socks and shoes": undo the last step first). With f(x) = x + 2 and g(x) = 3x: f ∘ g = 3x + 2 has inverse (x − 2)/3; and g⁻¹(f⁻¹(x)) = (x − 2)/3 ✓.

---

## Common Mistakes
- Shifting the wrong way: y = (x + 3)² moves **left** 3.
- Writing f⁻¹(x) = 1/f(x). The inverse is **not** the reciprocal.
- Assuming f(a + b) = f(a) + f(b). For f(x) = x², f(1 + 2) = 9 but f(1) + f(2) = 5.
- Ignoring order in composition and in multi-step transformations (stretch/reflect *before* shifting).
- Forgetting domain restrictions when finding inverses of non-one-to-one functions.
- ⌊−1.3⌋ = −1 (wrong). The floor rounds **down**, so it is −2.
- Confusing "the range" with "the codomain", and cancelling a factor (x − 2) without recording that x ≠ 2.
- Treating |a + b| as |a| + |b|.

---

## Practice Sets

### Level A — Skills
1. Is {(1, 2), (2, 3), (3, 2), (4, 5)} a function? State domain and range.
2. If f(x) = 3x² − 2x + 1, find f(−2).
3. If g(x) = |x − 4| + 3, find g(1).
4. Find the domain of h(x) = √(x − 5).
5. Find the domain of k(x) = 1/(x + 3).
6. Describe y = (x + 4)² − 5 as a transformation of y = x²; give the vertex.
7. Write the equation of y = |x| shifted right 2, reflected over the x-axis, then up 1.
8. f(x) = 2x + 3, g(x) = x². Find (f ∘ g)(2) and (g ∘ f)(2).
9. Find the inverse of f(x) = (x − 5)/3.
10. Classify as even, odd, or neither: (a) x⁴ − 3x², (b) x³ + x, (c) x² + x.
11. Evaluate ⌊4.9⌋, ⌊−0.5⌋, ⌊7⌋, sgn(−8), sgn(0).
12. Solve |2x − 3| = 5, and solve |x − 2| < 3.
13. Give the domain and range of (a) f(x) = |x| + 2; (b) f(x) = ⌊x⌋; (c) f(x) = sgn x; (d) f(x) = 1/x².
14. Solve ⌊2x − 1⌋ = 3.

### Level B — Applications
15. A taxi charges $2.50 plus $1.80 per mile. (a) Write C(m) and its domain. (b) Find C(10). (c) Find the inverse and the miles for $29.50.
16. A ball's height is h(t) = −16t² + 48t + 4 (feet). Find its maximum height and when it occurs, and (to the nearest hundredth) when it lands.
17. Find the average rate of change of f(x) = x² on [1, 4], and of f(x) = x³ on [1, 3].
18. For f(x) = x + 2 if x < 1; x² if x ≥ 1, find f(−3), f(1), f(3).
19. For f(x) = −2(x − 1)² + 8 give the vertex, axis of symmetry, maximum, and x-intercepts.
20. A car park charges ₹20 per hour or part of an hour. Write the charge C(t) using the ceiling function and find C(2.3), C(3), C(3.01).
21. Write f(x) = x³ + x² + x + 1 as the sum of an even function and an odd function.
22. (4, 8) lies on y = f(x). Name a point on (a) y = f(2x); (b) y = −f(x/2) + 1.
23. For f(x) = x + 2 and g(x) = 3x show that (f ∘ g)⁻¹ = g⁻¹ ∘ f⁻¹.

### Level C — Challenge / HOTS
24. Find f⁻¹ for f(x) = (2x + 1)/(x − 3).
25. Restrict f(x) = (x − 2)² + 1 to x ≥ 2 and find the inverse with its domain.
26. (2, 5) is on y = f(x). Name a point on y = 2f(x − 3) + 1.
27. Show f(x) = x/(x² + 1) is odd.
28. f(x) = √x and g(x) = x² − 9. Find the domain of f ∘ g, and of g ∘ f.
29. Prove that every function f with a domain symmetric about 0 can be written as the sum of an even and an odd function.
30. Sketch y = |x² − 4|. State its zeros, its range, and the intervals where it is increasing.
31. Solve ⌊x⌋² − 5⌊x⌋ + 6 = 0.
32. Show that f(x) = 2x + 3 is one-one and onto R and find f⁻¹. Is g(x) = x² − 2x on [1, ∞) invertible? Find g⁻¹.
33. f(x) = x² + 1, g(x) = 2x − 3. Compute f ∘ g and g ∘ f and show they differ.
34. Prove that the product of two odd functions is even and that the sum of two odd functions is odd.

---

## Chapter Summary
- A function gives each input exactly one output; check with the vertical line test.
- Domain excludes division by zero and even roots of negatives.
- Standard real functions: constant, identity, polynomial, rational, modulus, signum, greatest integer (floor).
- y = a·f(x − h) + k: h shifts right, k shifts up, |a| stretches, a < 0 reflects; f(bx) squeezes horizontally.
- Even: f(−x) = f(x). Odd: f(−x) = −f(x). Every function is even + odd.
- Average rate of change = (f(b) − f(a))/(b − a).
- (f ∘ g)(x) = f(g(x)); order matters; the domain needs x ∈ D_g and g(x) ∈ D_f.
- Inverse: needs one-one (and onto the codomain); swap x and y and solve; graphs mirror over y = x; (f ∘ g)⁻¹ = g⁻¹ ∘ f⁻¹.

---

## Answer Key
1. Yes (each x appears once). Domain {1, 2, 3, 4}; range {2, 3, 5}.
2. 3(4) + 4 + 1 = **17**.
3. |−3| + 3 = **6**.
4. **x ≥ 5**.
5. **x ≠ −3**.
6. Left 4, down 5; vertex **(−4, −5)**.
7. **y = −|x − 2| + 1**.
8. f(g(2)) = f(4) = **11**; g(f(2)) = g(7) = **49**.
9. **f⁻¹(x) = 3x + 5**.
10. (a) even; (b) odd; (c) neither.
11. **4; −1; 7; −1; 0**.
12. |2x − 3| = 5: **x = 4 or x = −1**. |x − 2| < 3: **−1 < x < 5**.
13. (a) domain R, range **[2, ∞)**; (b) domain R, range **Z (integers)**; (c) domain R, range **{−1, 0, 1}**; (d) domain **R − {0}**, range **(0, ∞)**.
14. 3 ≤ 2x − 1 < 4 → **2 ≤ x < 2.5**.
15. (a) C(m) = 2.5 + 1.8m, m ≥ 0. (b) **$20.50**. (c) m = (C − 2.5)/1.8; **15 miles**.
16. Vertex at t = 48/32 = 1.5 s; max h = −36 + 72 + 4 = **40 ft**. Landing: t = (48 + √2560)/32 ≈ **3.08 s**.
17. **5**; (27 − 1)/2 = **13**.
18. f(−3) = **−1**; f(1) = **1**; f(3) = **9**.
19. Vertex (1, 8); axis x = 1; max 8; −2(x − 1)² = −8 → x = **−1 and 3**.
20. C(t) = 20⌈t⌉: C(2.3) = **₹60**, C(3) = **₹60**, C(3.01) = **₹80**.
21. Even part ½[f(x) + f(−x)] = **x² + 1**; odd part **x³ + x**. (Sum: x³ + x² + x + 1 ✓.)
22. (a) **(2, 8)** (x-coordinate halved); (b) f(x/2) is 8 when x/2 = 4, i.e. x = 8, so the point is **(8, −7)**.
23. f ∘ g = 3x + 2 has inverse (x − 2)/3; g⁻¹(x) = x/3, f⁻¹(x) = x − 2, so g⁻¹(f⁻¹(x)) = (x − 2)/3 ✓.
24. x = (2y + 1)/(y − 3) → xy − 3x = 2y + 1 → y(x − 2) = 3x + 1. **f⁻¹(x) = (3x + 1)/(x − 2)**, x ≠ 2.
25. **f⁻¹(x) = 2 + √(x − 1)**, domain x ≥ 1.
26. (2 + 3, 2·5 + 1) = **(5, 11)**.
27. f(−x) = −x/((−x)² + 1) = −x/(x² + 1) = −f(x). ✓
28. f ∘ g: x² − 9 ≥ 0 → **(−∞, −3] ∪ [3, ∞)**. g ∘ f: x ≥ 0 → **[0, ∞)**.
29. Define f_e(x) = [f(x) + f(−x)]/2 and f_o(x) = [f(x) − f(−x)]/2. Then f_e(−x) = f_e(x) (even), f_o(−x) = [f(−x) − f(x)]/2 = −f_o(x) (odd), and f_e + f_o = f. ∎
30. Zeros **x = ±2**; range **[0, ∞)**; increasing on **[−2, 0] and [2, ∞)**; decreasing on (−∞, −2] and [0, 2]; local maximum 4 at x = 0.
31. (⌊x⌋ − 2)(⌊x⌋ − 3) = 0 → ⌊x⌋ = 2 or 3 → **2 ≤ x < 4**.
32. One-one: 2a + 3 = 2b + 3 ⇒ a = b. Onto: x = (y − 3)/2. **f⁻¹(x) = (x − 3)/2**. g(x) = (x − 1)² − 1 is one-one on [1, ∞) with range [−1, ∞): yes invertible, **g⁻¹(x) = 1 + √(x + 1)**, x ≥ −1.
33. (f ∘ g)(x) = **4x² − 12x + 10**; (g ∘ f)(x) = **2x² − 1**; e.g. at x = 0: 10 vs −1.
34. Product: see Rules section (h(−x) = (−f)(−g) = fg). Sum of odd: (f + g)(−x) = −f(x) − g(x) = −(f + g)(x). ∎
