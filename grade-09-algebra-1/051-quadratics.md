# Chapter 51 — Quadratic Functions and Equations
*Grade 9 · Algebra I*

## Learning Goals
By the end of this chapter you will be able to:
- Graph quadratic functions and identify vertex, axis of symmetry, intercepts and direction.
- Describe how a, h and k transform the parent graph y = x².
- Solve quadratic equations by factoring, square roots, completing the square and the quadratic formula.
- Use the discriminant to predict the number of real solutions.
- Rewrite quadratics in standard, factored and vertex forms and say what each reveals.
- Model and solve problems with projectiles, area and revenue.
- Solve a system of one linear and one quadratic equation.
- Derive the quadratic formula by completing the square, and solve by splitting the middle term.
- Find the sum and product of the roots, and decide the nature of roots (including finding k for equal roots).
- Solve equations reducible to quadratics (rational, radical, biquadratic) and check for extraneous roots.
- Translate word problems (numbers, ages, speed–time, work, geometry) into quadratic equations.

## Vocabulary
**quadratic function**, **parabola**, **vertex**, **axis of symmetry**, **zero (root, x-intercept)**, **standard form**, **factored form**, **vertex form**, **Zero Product Property**, **completing the square**, **quadratic formula**, **discriminant**, **maximum/minimum**, **imaginary number** (introduction).

---

## 51.1 Quadratic Functions and Their Graphs

A **quadratic function** has the form **f(x) = ax² + bx + c** (a ≠ 0). Its graph is a **parabola**.

- If **a > 0** the parabola opens up (vertex is a minimum); if **a < 0** it opens down (maximum).
- **Axis of symmetry:** x = −b/(2a). The vertex lies on this line.
- **y-intercept:** (0, c).
- **Zeros:** where f(x) = 0.

**Example 51.1.** f(x) = x² − 4x + 3.
- Axis: x = −(−4)/(2·1) = 2. Vertex y: f(2) = 4 − 8 + 3 = −1 → **vertex (2, −1)**.
- y-intercept (0, 3). Zeros: x² − 4x + 3 = (x − 1)(x − 3) → x = 1, 3.

![Anatomy of a parabola](assets/ch051-anatomy.svg)

**Example 51.2.** y = −2x² + 8x − 3.

- Axis: x = −8/(−4) = 2
- y = −8 + 16 − 3 = 5 → vertex **(2, 5)**, opens down, y-intercept −3, maximum value 5
- Domain: all reals; range y ≤ 5

### The role of a
Larger |a| makes the parabola narrower; smaller |a| makes it wider; negative a reflects it over the x-axis.

![Effect of a](assets/ch051-effect-a.svg)

### Three forms
| Form | Equation | Reveals |
|---|---|---|
| Standard | y = ax² + bx + c | y-intercept c |
| Factored | y = a(x − r)(x − s) | zeros r and s |
| Vertex | y = a(x − h)² + k | vertex (h, k) |

**Transformations (HSF.BF.B.3).** y = (x − h)² + k shifts y = x² right h and up k.

![Vertex form](assets/ch051-vertex-form.svg)

**Example 51.3.** Expand y = (x − 2)² + 3 = x² − 4x + 4 + 3 = **x² − 4x + 7**.
**Example 51.4.** Vertex form with vertex (−1, 4) through (1, −4): y = a(x + 1)² + 4; −4 = a·4 + 4 → a = −2. **y = −2(x + 1)² + 4**.

---

## 51.2 Solving by Factoring

**Zero Product Property:** if A·B = 0 then A = 0 or B = 0.

**Example 51.5.** x² − 5x + 6 = 0 → (x − 2)(x − 3) = 0 → **x = 2 or x = 3**.
**Example 51.6.** 2x² − x − 6 = 0 → (2x + 3)(x − 2) = 0 → **x = −3/2 or 2**.
**Example 51.7.** x² − 9x = 0 → x(x − 9) = 0 → **x = 0 or 9**. (Never divide by x — you would lose the solution 0.)

**Important:** the right side must be 0 before factoring. x² + x = 6 is *not* x(x + 1) = 6 → x = 6.

---

## 51.3 Solving with Square Roots

If x² = k with k ≥ 0, then x = ±√k.

**Example 51.8.** 3x² = 48 → x² = 16 → **x = ±4**.
**Example 51.9.** (x − 2)² = 25 → x − 2 = ±5 → **x = 7 or −3**.
**Example 51.10.** x² = 20 → x = ±√20 = **±2√5**.

---

## 51.4 Completing the Square

Rewrite x² + bx as (x + b/2)² − (b/2)². The area picture shows why: a square of side x plus two strips of width b/2 is missing a corner of area (b/2)².

![Completing the square](assets/ch051-complete-square.svg)

**Example 51.11.** Solve x² + 8x + 3 = 0.
1. x² + 8x = −3
2. Add (8/2)² = 16: x² + 8x + 16 = 13
3. (x + 4)² = 13 → x = −4 ± √13.

**Example 51.12.** Solve x² − 6x − 7 = 0: x² − 6x + 9 = 16 → (x − 3)² = 16 → x − 3 = ±4 → **x = 7 or −1**.

**Example 51.13 (finding the vertex).** y = x² + 4x + 1 = (x² + 4x + 4) − 4 + 1 = **(x + 2)² − 3** → vertex (−2, −3). When a ≠ 1, factor a out of the x-terms first.

---

## 51.5 The Quadratic Formula and the Discriminant

Completing the square on ax² + bx + c = 0 in general gives

**x = (−b ± √(b² − 4ac)) / (2a).**

The **discriminant D = b² − 4ac** decides:
- D > 0: two real solutions. D = 0: one real solution (a double root). D < 0: no real solutions.

![Discriminant](assets/ch051-discriminant.svg)

**Example 51.14.** 2x² + 3x − 4 = 0: a = 2, b = 3, c = −4; D = 9 + 32 = 41. x = (−3 ± √41)/4 ≈ 0.85 or −2.35.
**Example 51.15.** x² − 4x + 4 = 0: D = 16 − 16 = 0 → **x = 2** (one solution).
**Example 51.16.** 3x² − 2x + 5 = 0: D = 4 − 60 = −56 < 0 → **no real solutions**.

**Complex numbers (preview, HSN.CN.A.1).** Define i = √(−1). Then for D < 0 the formula gives complex numbers: for x² + 4 = 0, x = ±2i. The parabola never meets the x-axis, so these are not real zeros.

**Which method?** Factor if it is easy; square roots when there is no x-term (or a perfect square); the formula always works.

---

## 51.6 Modeling and Systems

**Example 51.17 (projectile).** A ball's height is h = −16t² + 64t + 5 (feet).

![Projectile](assets/ch051-projectile.svg)

- Maximum: t = −64/(2·−16) = 2 s; h(2) = −64 + 128 + 5 = **69 ft**.
- Lands when h = 0: t = (64 + √4416)/32 ≈ **4.08 s**.

**Example 51.18 (area).** A 60 ft fence encloses three sides of a rectangle against a barn: A = x(60 − 2x) = −2x² + 60x. Vertex at x = 15 → A = 15 · 30 = **450 ft²**.

**Example 51.19 (revenue).** Price p, sales 200 − 4p: R = p(200 − 4p). Maximum at p = 200/8 = 25 → R = 25·100 = **$2,500**.

**Example 51.20 (system).** y = x² − 4 and y = 2x − 1. Set equal: x² − 2x − 3 = 0 → (x − 3)(x + 1) = 0. Points: **(3, 5) and (−1, −3)**.

---

## 51.7 Deriving the Quadratic Formula and Splitting the Middle Term

**Derivation.** Start with ax² + bx + c = 0, a ≠ 0. Divide by a and complete the square:

x² + (b/a)x = −c/a
x² + (b/a)x + (b/2a)² = (b/2a)² − c/a
(x + b/2a)² = (b² − 4ac)/(4a²)

If b² − 4ac ≥ 0, take square roots: x + b/2a = ±√(b² − 4ac)/(2a), so **x = (−b ± √(b² − 4ac))/(2a)**. If b² − 4ac < 0 the right side is negative and no real x exists.

**Roots and zeros.** A number α is a **root** of the equation ax² + bx + c = 0 exactly when it is a **zero** of the polynomial ax² + bx + c, i.e. when the parabola y = ax² + bx + c crosses the x-axis at x = α. A quadratic equation has at most two roots.

**Splitting the middle term.** To factor ax² + bx + c, find two numbers with sum b and product ac, and split bx into those two terms.

**Example 51.21.** 6x² − x − 2 = 0.

- Find the pair: ac = −12, and the numbers with sum −1 and product −12 are −4 and 3
- Split the middle term and group: 6x² − 4x + 3x − 2 = 2x(3x − 2) + 1(3x − 2) = (3x − 2)(2x + 1)
- **x = 2/3 or x = −1/2.**

**Example 51.22.** 100x² − 20x + 1 = 0 → (10x − 1)² = 0 → **x = 1/10** (a repeated root; D = 0).

![Which method to use](assets/ch051-method-guide.svg)

---

## 51.8 Nature of Roots and Sum and Product of Roots

For ax² + bx + c = 0 with D = b² − 4ac:
- D > 0: two distinct real roots. D = 0: two equal real roots, x = −b/(2a). D < 0: no real roots.
- If α, β are the roots, **α + β = −b/a** and **αβ = c/a**; the equation is x² − (α + β)x + αβ = 0.

**Example 51.23.** 3x² − 4√3 x + 4 = 0: D = 48 − 48 = 0, so the roots are equal: x = 4√3/6 = 2√3/3.

**Example 51.24 (finding k).** For what k does 2x² + kx + 3 = 0 have equal roots? D = k² − 24 = 0 → **k = ±2√6**.

**Example 51.25.** (k + 1)x² − 2(k − 1)x + 1 = 0 has equal roots when D = 4(k − 1)² − 4(k + 1) = 4k(k − 3) = 0 → **k = 0 or k = 3**.

**Example 51.26.** A quadratic with roots 2 + √3 and 2 − √3: sum 4, product 4 − 3 = 1 → **x² − 4x + 1 = 0**.

---

## 51.9 Equations Reducible to Quadratics

**Example 51.27 (rational).** 1/x + 1/(x + 3) = 7/10.

- Multiply by 10x(x + 3): 10(2x + 3) = 7x(x + 3)
- 7x² + x − 30 = 0
- (7x + 15)(x − 2) = 0 (check: 7x² − 14x + 15x − 30 ✓)
- **x = 2 or x = −15/7.** Both satisfy the original (neither makes a denominator 0)

**Example 51.28 (radical).** √(2x + 3) = x.

- Square: 2x + 3 = x² → x² − 2x − 3 = 0 → x = 3 or −1
- Check: x = 3: √9 = 3 ✓; x = −1: √1 = 1 ≠ −1, so −1 is **extraneous**
- **x = 3.**

**Example 51.29 (biquadratic).** x⁴ − 13x² + 36 = 0. Let u = x²: u² − 13u + 36 = 0 → u = 4 or 9 → **x = ±2, ±3.**

---

## 51.10 Word Problems

![Park rectangle](assets/ch051-park-rectangle.svg)

**Example 51.30 (numbers).** Two numbers have sum 27 and product 182.

- Let one be x: x(27 − x) = 182 → x² − 27x + 182 = 0 → (x − 13)(x − 14) = 0
- **The numbers are 13 and 14.**

**Example 51.31 (speed).** A train travels 240 km at a uniform speed. If it were 10 km/h faster, the journey would take 2 hours less.

- Let the speed be x: 240/x − 240/(x + 10) = 2 → x² + 10x − 1200 = 0 → (x + 40)(x − 30) = 0
- **x = 30 km/h** (−40 rejected)

**Example 51.32 (stream).** A boat has speed 15 km/h in still water and goes 30 km upstream and 30 km back in 4½ hours.

- Stream speed v: 30/(15 − v) + 30/(15 + v) = 9/2 → v² = 25 → **v = 5 km/h**

**Example 51.33 (ages).** The sum of two ages is 25; four years ago the product of their ages was 60.

- Ages a and 25 − a: (a − 4)(21 − a) = 60 → a² − 25a + 144 = 0 → a = 9 or 16
- **The ages are 16 and 9.**

**Example 51.34 (work).** Two taps fill a tank in 4 h together. The smaller takes 6 h longer than the larger alone.

- Let the larger tap take x h: 1/x + 1/(x + 6) = 1/4 → x² − 2x − 24 = 0 → x = 6 (−4 rejected)
- **The taps take 6 h and 12 h.**

![Right triangle word problem](assets/ch051-right-triangle.svg)

**Example 51.35 (geometry).** A right triangle has sides x, 2x + 4 and 2x + 6 (the longest is the hypotenuse).

- Pythagoras: x² + (2x + 4)² = (2x + 6)² → x² − 8x − 20 = 0 → x = 10
- **Sides 10, 24, 26.**

**Example 51.36 (area).** The length of a rectangular park is 3 m more than twice its breadth and its area is 90 m².

- With breadth b: b(2b + 3) = 90 → 2b² + 3b − 90 = 0 → (2b + 15)(b − 6) = 0
- **b = 6 m, length 15 m.**

---

## Common Mistakes
1. Writing only +√k; square-root solutions come in pairs ±.
2. Using the factoring method when the right side is not zero.
3. Misreading signs in the formula: −b when b = −4 is +4.
4. Writing the vertex form with the wrong sign: (x + 2)² has h = −2.
5. Forgetting that √(b² − 4ac) covers the whole discriminant and 2a is the entire denominator.
6. Rejecting a context solution incorrectly (or keeping a negative time).
7. Squaring a radical equation and forgetting to check — extraneous roots appear.
8. Multiplying through by an expression containing x without checking that no root makes a denominator zero.
9. Taking α + β = b/a (sign lost): the sum of the roots is −b/a.
10. In 'equal roots' problems, accepting a value of k that makes a = 0 (then the equation is not quadratic).

---

## Practice Sets

### Level A — Skills
1. Solve by factoring: (a) x² − 5x + 6 = 0 (b) x² + 3x − 10 = 0 (c) 2x² − x − 6 = 0 (d) x² − 9x = 0
2. Solve with square roots: (a) 3x² = 48 (b) (x − 2)² = 25 (c) x² = 20
3. Solve by completing the square: (a) x² + 8x + 3 = 0 (b) x² − 6x − 7 = 0
4. Use the quadratic formula: (a) 2x² + 3x − 4 = 0 (b) x² − 4x + 4 = 0 (c) 3x² − 2x + 5 = 0
5. For each, find the vertex, axis, y-intercept and direction: (a) y = x² − 6x + 5 (b) y = −2x² + 8x − 3
6. (a) Expand y = (x − 2)² + 3. (b) Write y = x² + 4x + 1 in vertex form.
7. For f(x) = −x² + 4 find zeros, vertex, domain and range.
8. Use the discriminant to count real solutions: (a) x² − 6x + 9 = 0 (b) 2x² + x + 3 = 0 (c) x² + 5x + 2 = 0

### Level B — Applications
9. A ball's height is h = −16t² + 64t + 5. When is it 53 ft high? When does it land?
10. A rectangle has perimeter 36 and area 80. Find its dimensions.
11. The product of two consecutive positive integers is 156. Find them.
12. Revenue is R = p(200 − 4p). Find the price giving the maximum revenue, and that revenue.
13. 60 ft of fence enclose three sides of a rectangle next to a barn. Find the maximum area.
14. A right triangle has hypotenuse 13 and legs differing by 7. Find the legs.
15. A quadratic passes through (0, 3), (1, 6), (2, 11). Find its equation.

### Level C — Challenge
16. Show that the two roots of ax² + bx + c = 0 have sum −b/a and product c/a.
17. For what values of k does x² + 6x + k = 0 have (a) exactly one real solution (b) two real solutions?
18. Solve x⁴ − 5x² + 4 = 0 (hint: let u = x²).
19. Solve the system y = x² − 4, y = 2x − 1.
20. Find the quadratic with vertex (−1, 4) passing through (1, −4).

### Level A — Extension
21. Solve by splitting the middle term: (a) 6x² − x − 2 = 0 (b) 2x² + x − 300 = 0 (c) 100x² − 20x + 1 = 0.
22. Solve by completing the square: (a) x² − 3x + 1 = 0 (b) 2x² − 5x + 3 = 0.
23. Use the formula: x² + 2x − 4 = 0.
24. Find the nature of the roots: (a) 2x² − 4x + 3 = 0 (b) 3x² − 4√3x + 4 = 0 (c) 2x² − 6x + 3 = 0. Find the roots if real.
25. Find k so that the roots are equal: (a) kx² − 2kx + 6 = 0 (b) (k + 1)x² − 2(k − 1)x + 1 = 0 (c) x² + kx + 9 = 0.

### Level B — Extension
26. Solve 1/x + 1/(x + 3) = 7/10.
27. Solve (a) √(2x + 3) = x (b) x⁴ − 13x² + 36 = 0.
28. Two numbers have sum 27 and product 182. Find them.
29. A train travels 240 km at uniform speed. At 10 km/h faster it takes 2 h less. Find its speed.
30. A boat goes 30 km upstream and 30 km downstream in 4½ h; its still-water speed is 15 km/h. Find the stream speed.
31. The sum of two ages is 25; four years ago the product was 60. Find the ages.
32. Two taps fill a tank in 4 h together; one takes 6 h longer than the other alone. Find each time.
33. The sides of a right triangle are x, 2x + 4, 2x + 6. Find them.
34. A rectangular park has length 3 m more than twice its breadth and area 90 m². Find its dimensions.
35. The product of two consecutive positive odd integers is 143. Find them.
36. The legs of a right triangle differ by 7 and the hypotenuse is 13. Find the legs.

### Level C — HOTS
37. A rectangular plot has perimeter 60 m and area 200 m². Find its sides.
38. Find the sum and product of the roots of 2x² − 7x + 3 = 0, and form the equation whose roots are 2 ± √3.
39. Show that (x − a)(x − b) + (x − b)(x − c) + (x − c)(x − a) = 0 always has real roots.
40. One root of 2x² + kx − 6 = 0 is 2. Find k and the other root.
41. Show that x² + px − q² = 0 has real roots for all real p, q.
42. Derive the quadratic formula by completing the square.
43. The sum of a number and its reciprocal is 10/3. Find the number.
44. An aircraft covers 1500 km. If its speed were 250 km/h less, the flight would take 30 minutes longer. Find the speed.

---

## Chapter Summary
- f(x) = ax² + bx + c graphs as a parabola with axis x = −b/(2a).
- Standard form shows the y-intercept, factored form the zeros, vertex form the vertex.
- Solve by factoring (Zero Product Property), square roots, completing the square, or the formula x = (−b ± √(b² − 4ac))/(2a).
- D = b² − 4ac > 0, = 0, < 0 gives 2, 1, 0 real solutions.
- The vertex gives maximum/minimum values in applications.
- Intersections of a line and parabola come from setting expressions equal.
- Roots of the equation = zeros of the polynomial = x-intercepts of the parabola. α + β = −b/a, αβ = c/a.
- Equal roots ⇔ D = 0; always reject extraneous roots and impossible contexts (negative length, time, speed).

---

## Answer Key
1. (a) x = 2, 3 (b) (x + 5)(x − 2) → x = −5, 2 (c) x = 2, −3/2 (d) x = 0, 9
2. (a) x = ±4 (b) x = 7, −3 (c) x = ±2√5
3. (a) (x + 4)² = 13 → x = −4 ± √13 (b) x = 7, −1
4. (a) x = (−3 ± √41)/4 (b) x = 2 (c) D = −56 → no real solutions
5. (a) vertex (3, −4), axis x = 3, y-int 5, opens up (zeros 1, 5) (b) vertex (2, 5), axis x = 2, y-int −3, opens down
6. (a) x² − 4x + 7 (b) (x + 2)² − 3
7. Zeros ±2; vertex (0, 4); domain all reals; range y ≤ 4
8. (a) D = 0 → 1 (b) D = −23 → 0 (c) D = 17 → 2
9. h = 53: t² − 4t + 3 = 0 → t = 1 s and 3 s. Lands at t ≈ 4.08 s
10. w(18 − w) = 80 → w² − 18w + 80 = 0 → 8 and 10: **8 by 10**
11. n² + n − 156 = 0 → n = 12: **12 and 13**
12. p = $25, R = $2,500
13. 450 ft² (x = 15 ft, length 30 ft)
14. x² + (x + 7)² = 169 → x² + 7x − 60 = 0 → x = 5: legs **5 and 12**
15. y = x² + 2x + 3 (second differences 2 → a = 1; check: 1 + 2 + 3 = 6, 4 + 4 + 3 = 11)
16. Roots (−b ± √D)/(2a): sum = −2b/(2a) = −b/a; product = (b² − D)/(4a²) = 4ac/(4a²) = c/a.
17. D = 36 − 4k: (a) k = 9 (b) k < 9
18. u² − 5u + 4 = 0 → u = 1, 4 → x = ±1, ±2
19. x² − 2x − 3 = 0 → (3, 5) and (−1, −3)
20. y = −2(x + 1)² + 4
21. (a) x = 2/3 or −1/2 (b) 2x² − 24x + 25x − 300 = (x − 12)(2x + 25) → x = 12 or −25/2 (c) x = 1/10 (double)
22. (a) (x − 3/2)² = 5/4 → x = (3 ± √5)/2 (b) (x − 5/4)² = 1/16 → x = 3/2 or 1
23. D = 20: x = −1 ± √5
24. (a) D = −8 < 0, no real roots (b) D = 0, equal roots x = 2√3/3 (c) D = 12 > 0, distinct: x = (3 ± √3)/2
25. (a) D = 4k² − 24k = 0 → k = 6 (k = 0 gives no quadratic) (b) k = 0 or 3 (c) D = k² − 36 = 0 → k = ±6
26. x = 2 or −15/7
27. (a) x = 3 (−1 extraneous) (b) x = ±2, ±3
28. 13 and 14
29. 30 km/h
30. 5 km/h
31. 16 and 9
32. 6 h and 12 h
33. 10, 24, 26
34. breadth 6 m, length 15 m
35. x(x + 2) = 143 → x = 11 → 11 and 13
36. x² + (x + 7)² = 169 → x² + 7x − 60 = 0 → x = 5 → legs 5 and 12
37. l + b = 30, lb = 200 → l² − 30l + 200 = 0 → 10 m and 20 m
38. Sum 7/2, product 3/2; x² − 4x + 1 = 0
39. Expand: 3x² − 2(a + b + c)x + (ab + bc + ca) = 0; D = 4(a² + b² + c² − ab − bc − ca) = 2[(a − b)² + (b − c)² + (c − a)²] ≥ 0
40. 8 + 2k − 6 = 0 → k = −1; product of roots −3 → other root −3/2 (sum 1/2 ✓)
41. D = p² + 4q² ≥ 0
42. See Section 51.7.
43. x + 1/x = 10/3 → 3x² − 10x + 3 = 0 → x = 3 or 1/3
44. 1500/(x − 250) − 1500/x = 1/2 → x² − 250x − 750000 = 0 → x = 1000 km/h
