# Chapter 44 — Structure of Expressions and Equations
*Algebra 1*

## Learning Goals
By the end of this chapter you will be able to:
- Identify the parts of an expression (terms, factors, coefficients, degree) and explain what they mean in context.
- Use the properties of integer and rational exponents to rewrite expressions.
- Add, subtract and multiply polynomials and explain why the results are polynomials.
- Factor polynomials using GCF, grouping, trinomials, differences of squares and perfect squares.
- Solve quadratic equations by factoring, completing the square and the quadratic formula.
- Choose a form of an expression (standard, factored, vertex) that reveals a property you need.
- Create equations from words and rearrange formulas to isolate a quantity of interest.
- Locate and name points on the Cartesian plane (quadrants, abscissa, ordinate) and use reflections of points.
- Find zeroes of a polynomial, and use the Remainder Theorem and Factor Theorem (also called "zeroes of a polynomial").
- Use algebraic identities, including the cube identities, to expand, factor and evaluate.

## Vocabulary
**term**, **coefficient**, **constant**, **degree**, **polynomial**, **monomial**, **binomial**, **trinomial**, **like terms**, **standard form**, **factor**, **perfect square trinomial**, **difference of squares**, **Zero Product Property**, **completing the square**, **quadratic formula**, **discriminant**, **vertex form**, **rational exponent**, **literal equation**, **Cartesian plane**, **origin**, **quadrant**, **abscissa (x-coordinate)**, **ordinate (y-coordinate)**, **zero (root) of a polynomial**, **Remainder Theorem**, **Factor Theorem**, **identity**.

---

## 44.1 The Structure of an Expression
An **expression** is a combination of numbers, variables and operations. Its **terms** are the parts separated by + or − signs. A **coefficient** is the number multiplying a variable; a **constant** has no variable. The **degree** of a term is its exponent on the variable; the degree of a polynomial is the highest term degree.

![Anatomy of an expression](assets/ch044-anatomy.svg)

**Example 44.1.** In 4x² − 3x + 7: the terms are 4x², −3x and 7 (the sign belongs to the term).

- Coefficients: 4 and −3
- Constant: 7
- Degree: 2
- Notice the −3: subtraction is adding the opposite

**Interpreting structure (HSA-SSE.A.1).** Each piece of an expression tells a story.

**Example 44.2.** A deposit of P dollars earns interest at rate r per year. The balance after t years is P(1 + r)ᵗ.
- P is a *factor* — doubling the deposit doubles the balance.
- (1 + r) is the *growth factor* per year. If r = 0.05, the balance is multiplied by 1.05 each year, a 5% increase.
- t is the exponent: the number of times the growth factor is applied.

**Seeing expressions as built from simpler ones (HSA-SSE.A.2).** Treat a chunk as a single object.

**Example 44.3.** Factor x⁴ − 81. Write it as (x²)² − 9², a difference of squares:
x⁴ − 81 = (x² − 9)(x² + 9) = (x − 3)(x + 3)(x² + 9).
The factor x² + 9 cannot be factored further over the real numbers.

---

## 44.2 Exponents and Radicals
Properties for any nonzero a, b and integers m, n:

| Property | Example |
|---|---|
| aᵐ · aⁿ = aᵐ⁺ⁿ | x³ · x⁵ = x⁸ |
| aᵐ / aⁿ = aᵐ⁻ⁿ | y⁷ / y² = y⁵ |
| (aᵐ)ⁿ = aᵐⁿ | (z²)⁴ = z⁸ |
| (ab)ⁿ = aⁿbⁿ | (3x)² = 9x² |
| a⁰ = 1, a⁻ⁿ = 1/aⁿ | 5⁻² = 1/25 |

**Why it works:** x³ · x⁵ = (x·x·x)(x·x·x·x·x) = x⁸ — count the factors. Then x⁵ / x⁵ = 1 forces x⁰ = 1, and x² / x⁵ = x⁻³ = 1/x³.

**Rational exponents (HSN-RN.A.1).** We *define* a^(1/n) to be the nth root of a so that the exponent rules keep working: (a^(1/n))ⁿ = a^(n·(1/n)) = a¹. In general a^(m/n) = (ⁿ√a)ᵐ.

**Example 44.4.** (a) 8^(2/3) = (∛8)² = 2² = **4**. (b) 9^(−3/2) = 1/(√9)³ = 1/27. (c) 16^(3/4) = (⁴√16)³ = 2³ = 8.

**Example 44.5.** Simplify (2x³y⁻²)³ = 2³ · x⁹ · y⁻⁶ = **8x⁹ / y⁶**.

**Rational and irrational numbers (HSN-RN.B.3).** The sum or product of two rationals is rational. The sum of a rational and an irrational is irrational, and so is the product of a nonzero rational and an irrational. *Why:* if 3 + √2 = q were rational, then √2 = q − 3 would be rational — a contradiction. Beware: √2 · √2 = 2 is rational, so the product of two irrationals can be rational.

---

## 44.3 Polynomial Arithmetic
A **polynomial** is a sum of terms with whole-number exponents. **Add or subtract** by combining like terms (same variable part). When subtracting, distribute the negative sign.

**Example 44.6.** (2x² − 3x + 1) + (x² + 4x − 6) = **3x² + x − 5**.
(5x² − 2x + 4) − (3x² − 6x + 1) = 5x² − 2x + 4 − 3x² + 6x − 1 = **2x² + 4x + 3**.

**Multiply** with the Distributive Property: every term of the first polynomial multiplies every term of the second.

**Example 44.7.** (x + 3)(x + 2) = x² + 2x + 3x + 6 = **x² + 5x + 6**. The area model shows each partial product as a region.

![Area model for (x+3)(x+2)](assets/ch044-area-multiply.svg)

**Example 44.8.** (2x − 1)(x² + x + 4) = 2x³ + 2x² + 8x − x² − x − 4 = **2x³ + x² + 7x − 4**.

**Closure:** Adding, subtracting or multiplying polynomials always gives a polynomial — just as adding or multiplying integers always gives an integer. Division is *not* closed: 1 ÷ x is not a polynomial.

**Special products** (memorize and recognize):
- (a + b)² = a² + 2ab + b²   (a − b)² = a² − 2ab + b²
- (a + b)(a − b) = a² − b²

**Common Mistake:** (x + 4)² ≠ x² + 16. The middle term 2·x·4 = 8x is missing: (x + 4)² = x² + 8x + 16.

---

## 44.4 Factoring
Factoring reverses multiplication. Always start by pulling out the **GCF**.

**Example 44.9 (GCF).** 12x³ − 18x² = **6x²(2x − 3)**.

**Trinomials x² + bx + c.** Find two numbers with product c and sum b.

![Product-sum diamond](assets/ch044-diamond.svg)

**Example 44.10.** x² + 7x + 12 = (x + 3)(x + 4). For x² − 5x − 14, the numbers with product −14 and sum −5 are −7 and 2: **(x − 7)(x + 2)**.

**Trinomials ax² + bx + c (a ≠ 1).** Find two numbers with product a·c and sum b, split the middle term, then group.

**Example 44.11.** 6x² + 5x − 6: a·c = −36; the numbers 9 and −4 have sum 5.
6x² + 9x − 4x − 6 = 3x(2x + 3) − 2(2x + 3) = **(2x + 3)(3x − 2)**.

**Difference of squares:** a² − b² = (a + b)(a − b). The picture shows why: remove a b×b corner from an a×a square and rearrange the rest into an (a + b) by (a − b) rectangle.

![Difference of squares](assets/ch044-diff-squares.svg)

**Example 44.12.** 49x² − 16 = (7x)² − 4² = **(7x − 4)(7x + 4)**.

**Perfect square trinomial:** a² ± 2ab + b² = (a ± b)². **Example 44.13.** 4x² − 20x + 25 = (2x)² − 2(2x)(5) + 5² = **(2x − 5)²**.

**Factoring by grouping.** **Example 44.14.** x³ − 2x² + 3x − 6 = x²(x − 2) + 3(x − 2) = **(x − 2)(x² + 3)**.

**Strategy:** GCF first → count terms (2: difference of squares; 3: trinomial; 4: grouping) → check by multiplying.

---

## 44.5 Solving Quadratic Equations
A **quadratic equation** has the form ax² + bx + c = 0 (a ≠ 0).

### Factoring and the Zero Product Property
If A · B = 0 then A = 0 or B = 0. *Why:* a product of two nonzero numbers is never zero. The equation must equal **0** first.

**Example 44.15.** x² − 5x + 6 = 0 → (x − 2)(x − 3) = 0 → x = 2 or x = 3.
**Example 44.16.** 2x² + x = 6 → 2x² + x − 6 = 0 → (2x − 3)(x + 2) = 0 → **x = 3/2 or x = −2**.

The solutions are the x-intercepts of the graph y = x² − 2x − 3 = (x − 3)(x + 1), which crosses the x-axis at −1 and 3 and has its vertex on the axis of symmetry x = 1.

![Parabola with roots](assets/ch044-parabola.svg)

### Completing the square
To make x² + bx a perfect square, add (b/2)². The picture shows x² + 6x as a square with a missing 3×3 corner.

![Completing the square](assets/ch044-complete-square.svg)

**Example 44.17.** Solve x² + 6x − 7 = 0.
x² + 6x = 7 → x² + 6x + 9 = 16 → (x + 3)² = 16 → x + 3 = ±4 → **x = 1 or x = −7**.

**Example 44.18 (a ≠ 1).** Solve 2x² − 12x + 4 = 0.

- Divide by 2: x² − 6x + 2 = 0
- x² − 6x + 9 = 7
- (x − 3)² = 7
- **x = 3 ± √7**

### The quadratic formula
Completing the square on ax² + bx + c = 0 gives **x = (−b ± √(b² − 4ac)) / 2a**. The **discriminant** D = b² − 4ac tells the number of real solutions: D > 0 → two; D = 0 → one; D < 0 → none.

**Example 44.19.** x² − 4x − 1 = 0: D = 16 + 4 = 20, x = (4 ± √20)/2 = **2 ± √5**.
**Example 44.20.** x² + 2x + 5 = 0: D = 4 − 20 = −16 < 0, so there is no real solution (the parabola never touches the x-axis).

![Choosing a method](assets/ch044-quad-methods.svg)

---

## 44.6 Choosing the Best Form (HSA-SSE.B.3, B.4)
| Form | Example | Reveals |
|---|---|---|
| Standard | x² − 2x − 8 | y-intercept (−8) |
| Factored | (x − 4)(x + 2) | zeros (4 and −2) |
| Vertex | (x − 1)² − 9 | minimum value −9 at x = 1 |

**Example 44.21.** Rewrite y = x² + 4x + 1 by completing the square: y = (x² + 4x + 4) − 4 + 1 = **(x + 2)² − 3**. Since a square is never negative, the minimum is −3 at x = −2.

**Exponential forms.** 2^(3t) = (2³)ᵗ = 8ᵗ. A balance 5000(1.06)ᵗ grows 6% per year; since 1.06^(1/12) ≈ 1.00487, that equals about 0.487% per month.

**Geometric series (SSE.B.4).** For a₁ = first term and ratio r ≠ 1: Sₙ = a₁(1 − rⁿ)/(1 − r). **Example 44.22.** 3 + 6 + 12 + 24 + 48 = 3(1 − 2⁵)/(1 − 2) = 3(−31)/(−1) = **93**.

---

## 44.7 Creating and Rearranging Equations
**Example 44.23 (HSA-CED.A.1).** A rectangle is 3 m longer than twice its width and has area 65 m².

- Let w = width: w(2w + 3) = 65 → 2w² + 3w − 65 = 0 → (2w + 13)(w − 5) = 0 → w = 5 (reject −13/2)
- Dimensions **5 m by 13 m**

**Literal equations (HSA-CED.A.4).** Solve for the variable you need, treating the others as numbers.

**Example 44.24.** A = ½h(b₁ + b₂), solve for b₁: 2A = h(b₁ + b₂) → 2A/h = b₁ + b₂ → **b₁ = 2A/h − b₂**.

**Justifying steps (HSA-REI.A.1).** Every step in solving should be a property you can name: distribute, combine like terms, add the same number to both sides, factor, apply the Zero Product Property. Always check solutions in the original equation and in context.

---

## 44.8 The Cartesian Plane
Every equation and function in this course is drawn on the **Cartesian plane**, named after René Descartes. Two number lines cross at right angles at a common zero point, the **origin** O. The horizontal line is the **x-axis**, the vertical line is the **y-axis**. Distances right of O and above O are positive; left and below are negative.

The position of any point is described by an **ordered pair** (x, y). The first number x, the **abscissa** (x-coordinate), is the signed distance from the y-axis; the second number y, the **ordinate** (y-coordinate), is the signed distance from the x-axis. Order matters: (3, 2) and (2, 3) are different points.

The axes cut the plane into four **quadrants**, numbered counterclockwise starting at the upper right.

![The four quadrants](assets/ch044-cartesian-quadrants.svg)

| Location | Sign pattern | Example |
|---|---|---|
| Quadrant I | (+, +) | (3, 2) |
| Quadrant II | (−, +) | (−4, 3) |
| Quadrant III | (−, −) | (−3, −2) |
| Quadrant IV | (+, −) | (2, −4) |
| On the x-axis | (x, 0) | (5, 0) |
| On the y-axis | (0, y) | (0, −6) |
| Origin | (0, 0) | O |

Points on an axis belong to **no** quadrant.

**Example 44.25 (naming locations).** State where each point lies: (a) (−5, 2) (b) (4, −7) (c) (0, −3) (d) (−6, 0) (e) (−1, −1).
(a) x < 0, y > 0 → Quadrant II. (b) x > 0, y < 0 → Quadrant IV. (c) x = 0 → on the y-axis. (d) y = 0 → on the x-axis. (e) both negative → Quadrant III.

**Example 44.26 (plotting a figure).** Plot A(−3, 2), B(1, 2), C(1, −1), D(−3, −1) and join them in order.

- The points A and B share y = 2, so AB is horizontal with length |1 − (−3)| = 4
- Points B and C share x = 1, so BC is vertical with length |2 − (−1)| = 3
- The figure is a rectangle with area 4 × 3 = **12 square units**

**Reflections.** Reflecting a point in the y-axis changes the sign of x; in the x-axis changes the sign of y; in the origin changes both.

![Reflection of a triangle in the y-axis](assets/ch044-reflect-triangle.svg)

**Example 44.27.** Reflect P(−4, 5) (a) in the x-axis, (b) in the y-axis, (c) in the origin.
(a) (−4, −5) (b) (4, 5) (c) (4, −5).

**Example 44.28 (using the sign rules).** For what values of k does the point (k − 3, 2k + 4) lie on the y-axis? In Quadrant III?
On the y-axis the abscissa is 0: k − 3 = 0 → k = 3 (the point is (0, 10)). In Quadrant III both coordinates are negative: k − 3 < 0 and 2k + 4 < 0 → k < 3 and k < −2, so **k < −2**.

---

## 44.9 Zeroes of a Polynomial, the Remainder and Factor Theorems
A **zero** (or root) of a polynomial p(x) is a number c with p(c) = 0. Graphically, a real zero is an x-intercept. A linear polynomial ax + b has exactly one zero, −b/a; a quadratic has at most two; a cubic at most three; in general a polynomial of degree n has at most n zeroes.

**Example 44.29.** p(x) = 3x − 7 has zero 7/3 since 3(7/3) − 7 = 0.

- The polynomial q(x) = x² − 5x + 6 = (x − 2)(x − 3) has zeroes 2 and 3
- The polynomial x² + 1 has no real zero

### Remainder Theorem
**Theorem.** When a polynomial p(x) is divided by x − c, the remainder is p(c).

*Proof.* By division, p(x) = (x − c)·q(x) + r, where the remainder r is a constant (its degree is less than the degree 1 of x − c). Put x = c: p(c) = 0·q(c) + r = r. ∎

**Example 44.30.** Find the remainder when p(x) = x³ − 2x² + 5x − 3 is divided by x − 2.

- Remainder = p(2) = 8 − 8 + 10 − 3 = **7**
- For division by x + 1 = x − (−1), p(x) = 2x³ − 3x² + x − 5 leaves p(−1) = −2 − 3 − 1 − 5 = **−11**

### Factor Theorem
**Theorem.** x − c is a factor of p(x) if and only if p(c) = 0.

*Proof.* If x − c divides p(x), the remainder is 0, so p(c) = 0. Conversely if p(c) = 0 then the remainder is 0, so x − c is a factor. ∎

**Example 44.31.** Show that x − 1 is a factor of x³ − 6x² + 11x − 6 and factor the polynomial completely.
p(1) = 1 − 6 + 11 − 6 = 0, so x − 1 is a factor. Divide: x³ − 6x² + 11x − 6 = (x − 1)(x² − 5x + 6) = **(x − 1)(x − 2)(x − 3)**. *Strategy:* test the divisors of the constant term (±1, ±2, ±3, ±6 here) in the polynomial.

**Example 44.32 (finding an unknown).** Find k if x + 2 is a factor of x³ + 3x² + kx + 6.
p(−2) = −8 + 12 − 2k + 6 = 10 − 2k = 0 → **k = 5**.

**Example 44.33.** Factor x³ − 7x + 6.

- p(1) = 1 − 7 + 6 = 0, so x³ − 7x + 6 = (x − 1)(x² + x − 6)
- = **(x − 1)(x − 2)(x + 3)**

### Algebraic identities
An **identity** is true for *every* value of the variables (unlike an equation, which is true only for some). Besides the special products of Section 44.3:

- (a + b + c)² = a² + b² + c² + 2ab + 2bc + 2ca
- (a + b)³ = a³ + 3a²b + 3ab² + b³   (a − b)³ = a³ − 3a²b + 3ab² − b³
- a³ + b³ = (a + b)(a² − ab + b²)   a³ − b³ = (a − b)(a² + ab + b²)
- a³ + b³ + c³ − 3abc = (a + b + c)(a² + b² + c² − ab − bc − ca)

*Why the cube identity works:* (a + b)³ = (a + b)(a² + 2ab + b²) = a³ + 2a²b + ab² + a²b + 2ab² + b³ = a³ + 3a²b + 3ab² + b³.

**Example 44.34.** (a) (2x − y + 3)² = 4x² + y² + 9 − 4xy − 6y + 12x.

- (b) (2x + 3)(4x² − 6x + 9) = (2x)³ + 3³ = **8x³ + 27**
- (c) 103 × 97 = (100 + 3)(100 − 3) = 10000 − 9 = **9991**
- (d) 105³ = (100 + 5)³ = 1,000,000 + 150,000 + 7,500 + 125 = **1,157,625**

**Example 44.35 (a consequence).** If a + b + c = 0, then a³ + b³ + c³ = 3abc, because the identity's right side contains the factor (a + b + c) = 0. Thus (−12)³ + 7³ + 5³ = 3(−12)(7)(5) = **−1260**, with no cubing needed.

---

## Common Mistakes
1. (a + b)² = a² + b² — forgetting the middle term 2ab.
2. Distributing a subtraction only to the first term: −(x − 3) = −x + 3, not −x − 3.
3. Solving x² = 9x by dividing by x, which loses the solution x = 0. Factor instead.
4. Using the Zero Product Property when the right side is not 0 (e.g., (x − 2)(x − 3) = 6 does *not* give x = 8 or x = 9).
5. Forgetting the ± when taking a square root.
6. Sign errors in the quadratic formula: −b when b is negative becomes positive.
7. Writing coordinates as (y, x), or calling a point on an axis a member of a quadrant.
8. Applying the Remainder Theorem to x + 3 with c = 3 instead of c = −3.
9. Treating (a + b)³ as a³ + b³ (the middle terms 3a²b + 3ab² are missing).

---

## Practice Sets

### Level A — Skills
1. For 5x³ − 2x² + x − 9, list the terms, coefficients, constant and degree.
2. Simplify: (a) 3x²·4x⁵ (b) (2a³b)³ (c) 12x⁷y² / (4x²y) (d) (x⁻²)³ · x⁸.
3. Evaluate: (a) 27^(2/3) (b) 16^(−3/4) (c) 49^(1/2) (d) 8^(−2/3).
4. Compute: (a) (3x² − 2x + 5) + (x² + 6x − 8) (b) (4x² − x + 3) − (2x² − 5x − 7).
5. Multiply: (a) (x + 4)(x − 7) (b) (2x − 3)(x + 5) (c) (x − 2)(x² + 3x − 1) (d) (3x + 2)² (e) (x − 6)(x + 6).
6. Factor completely: (a) 6x² + 9x (b) x² − 5x − 14 (c) 2x² + 7x + 3 (d) 25x² − 49 (e) x² + 10x + 25 (f) x³ + 3x² − 4x − 12 (g) 3x² − 12.
7. Solve by factoring: (a) x² − x − 12 = 0 (b) 2x² + 5x = 3 (c) x² = 9x.
8. Solve by completing the square: x² + 8x + 3 = 0.
9. Use the quadratic formula on 2x² − 3x − 4 = 0, and find the discriminant of x² + 2x + 5.
10. Rewrite y = x² − 6x + 5 in vertex form and in factored form. Name the vertex and the zeros.

### Level B — Applications
11. A rectangle's length is 3 more than twice its width and its area is 65. Find its dimensions.
12. A ball's height is h = −16t² + 48t + 64 feet after t seconds. (a) When does it hit the ground? (b) What is its maximum height?
13. A $1,200 deposit earns 4% interest compounded annually, so the balance is 1200(1.04)ᵗ. (a) Find the balance after 5 years. (b) Find the equivalent monthly growth rate.
14. Solve V = (1/3)πr²h for h.
15. A square of side (x + 5) has a square of side 3 cut out. Write the remaining area as a product of two binomials.
16. A shop sells 200 − 5p items per day at price p dollars. Revenue is p(200 − 5p). What price maximizes revenue, and what is the maximum?

### Level C — Challenge
17. Prove that (n + 1)² − n² is always odd for any integer n.
18. For what value of k does x² + 6x + k = 0 have exactly one solution?
19. Factor completely: x⁴ − 13x² + 36.
20. Write a quadratic with integer coefficients whose solutions are −3 and 5/2.

### More Practice — Coordinates, Zeroes and Identities
21. **[A]** State the quadrant or axis for each point: (3, −5), (−2, −7), (0, 4), (−6, 0), (−1, 2), (8, 9).
22. **[A]** Plot A(−3, 2), B(1, 2), C(1, −1), D(−3, −1). Name the figure ABCD and find its perimeter and area.
23. **[A]** Write the image of P(−4, 5) after reflection in (a) the x-axis (b) the y-axis (c) the origin.
24. **[B]** A(1, 0), B(5, 0) and C(5, 4) are three vertices of a square ABCD. Find D and the area of the square.
25. **[B]** For what values of k does the point (k − 3, 2k + 4) lie (a) on the x-axis, (b) on the y-axis?
26. **[A]** Find the zero of 3x − 7 and the zeroes of x² − 5x + 6.
27. **[A]** Find the remainder when x³ − 2x² + 5x − 3 is divided by x − 2.
28. **[B]** Show that x − 1 is a factor of x³ − 6x² + 11x − 6, and factor it completely.
29. **[B]** Find k so that x + 2 is a factor of x³ + 3x² + kx + 6.
30. **[A]** Expand: (a) (x + 2)³ (b) (2a − 3b)³. Evaluate 103 × 97 and 105³ with identities.
31. **[B]** Factor 27x³ + 64y³ and 8a³ − 125.
32. **[C]** Prove that if x + y + z = 0 then x³ + y³ + z³ = 3xyz, and use it to evaluate (−12)³ + 7³ + 5³.
33. **[C]** The polynomial x³ + ax² + bx − 6 has factors x − 2 and x + 3. Find a and b, then find the third factor.

---

## Chapter Summary
- Terms, coefficients and factors carry meaning; seeing structure lets you factor and simplify.
- Exponent rules extend to negative and rational exponents: a^(m/n) = (ⁿ√a)ᵐ.
- Polynomials are closed under +, −, ×.
- Factor: GCF → trinomial / difference of squares / perfect square / grouping.
- Quadratics: factor (set = 0), complete the square, or use x = (−b ± √(b² − 4ac)) / 2a.
- Standard form shows the y-intercept, factored form the zeros, vertex form the extreme value.
- Cartesian plane: (abscissa, ordinate); quadrants I–IV have sign patterns (+,+), (−,+), (−,−), (+,−); axis points belong to no quadrant.
- Remainder Theorem: p(x) ÷ (x − c) leaves p(c). Factor Theorem: x − c is a factor ⇔ p(c) = 0.
- Cube identities: (a ± b)³, a³ ± b³, and a³ + b³ + c³ − 3abc = (a + b + c)(a² + b² + c² − ab − bc − ca).

---

## Answer Key
1. Terms: 5x³, −2x², x, −9. Coefficients 5, −2, 1. Constant −9. Degree 3.
2. (a) 12x⁷ (b) 8a⁹b³ (c) 3x⁵y (d) x².
3. (a) 9 (b) 1/8 (c) 7 (d) 1/4.
4. (a) 4x² + 4x − 3 (b) 2x² + 4x + 10.
5. (a) x² − 3x − 28 (b) 2x² + 7x − 15 (c) x³ + x² − 7x + 2 (d) 9x² + 12x + 4 (e) x² − 36.
6. (a) 3x(2x + 3) (b) (x − 7)(x + 2) (c) (2x + 1)(x + 3) (d) (5x − 7)(5x + 7) (e) (x + 5)² (f) (x + 3)(x − 2)(x + 2) (g) 3(x − 2)(x + 2).
7. (a) x = 4 or −3 (b) (2x − 1)(x + 3) = 0 → x = 1/2 or −3 (c) x(x − 9) = 0 → x = 0 or 9.
8. (x + 4)² = 13 → x = −4 ± √13.
9. x = (3 ± √41)/4. Discriminant of x² + 2x + 5 is −16 (no real solutions).
10. y = (x − 3)² − 4 = (x − 1)(x − 5). Vertex (3, −4); zeros 1 and 5.
11. Width 5, length 13.
12. (a) −16(t − 4)(t + 1) = 0 → t = 4 s (b) vertex t = 1.5: h = 100 ft.
13. (a) 1200(1.04)⁵ ≈ $1,459.98 (b) 1.04^(1/12) ≈ 1.00327 → about 0.327% per month.
14. h = 3V / (πr²).
15. (x + 5)² − 9 = (x + 5 − 3)(x + 5 + 3) = (x + 2)(x + 8).
16. R = −5p² + 200p, vertex p = 20; R = 20 · 100 = $2,000.
17. (n + 1)² − n² = 2n + 1, which is one more than an even number, so it is odd.
18. D = 36 − 4k = 0 → k = 9.
19. (x² − 4)(x² − 9) = (x − 2)(x + 2)(x − 3)(x + 3).
20. (x + 3)(2x − 5) = 2x² + x − 15.
21. (3, −5): IV. (−2, −7): III. (0, 4): y-axis. (−6, 0): x-axis. (−1, 2): II. (8, 9): I.
22. Rectangle with sides 4 and 3: perimeter 14, area 12.
23. (a) (−4, −5) (b) (4, 5) (c) (4, −5).
24. D = (1, 4). Side 4, area 16.
25. (a) y = 0: 2k + 4 = 0 → k = −2 (point (−5, 0)). (b) x = 0: k = 3 (point (0, 10)).
26. 7/3; zeroes 2 and 3.
27. p(2) = 8 − 8 + 10 − 3 = 7.
28. p(1) = 0; quotient x² − 5x + 6; (x − 1)(x − 2)(x − 3).
29. p(−2) = 10 − 2k = 0 → k = 5.
30. (a) x³ + 6x² + 12x + 8 (b) 8a³ − 36a²b + 54ab² − 27b³; 103 × 97 = 9991; 105³ = 1,157,625.
31. (3x + 4y)(9x² − 12xy + 16y²); (2a − 5)(4a² + 10a + 25).
32. x³ + y³ + z³ − 3xyz = (x + y + z)(x² + y² + z² − xy − yz − zx) = 0 when x + y + z = 0. Here −12 + 7 + 5 = 0, so the sum is 3(−12)(7)(5) = −1260 (check: −1728 + 343 + 125 = −1260).
33. p(2) = 4a + 2b + 2 = 0 → 2a + b = −1
   - p(−3) = 9a − 3b − 33 = 0 → 3a − b = 11
   - Add: a = 2, b = −5
   - Factor: p(x) = x³ + 2x² − 5x − 6 = (x − 2)(x + 3)(x + 1), so the third factor is **x + 1**.
