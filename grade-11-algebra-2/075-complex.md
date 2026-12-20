# Chapter 75 — Complex Numbers and Quadratics
*Grade 11 · Algebra II*

## Learning Goals
By the end of this chapter you will be able to:
- Convert complex numbers between rectangular (Cartesian) and polar form, and use the Argand plane (the complex plane).
- Multiply, divide and raise to powers in polar form, and apply De Moivre's theorem.
- Find all n-th roots of a complex number, including the roots of unity.
- Use conjugate and modulus properties, including the triangle inequality.
- Define the imaginary unit i and simplify powers of i and square roots of negative numbers.
- Add, subtract, multiply and divide complex numbers; use conjugates and find moduli.
- Represent complex numbers and operations on the complex plane.
- Solve any quadratic equation by factoring, square roots, completing the square, or the quadratic formula.
- Use the discriminant to predict the number and kind of solutions.
- Build a quadratic from its roots, factor over the complex numbers, and use sum/product of roots.
- Rewrite quadratics in vertex form and interpret them in context.

## Vocabulary
**imaginary unit**, **imaginary number**, **complex number**, **real part**, **imaginary part**, **complex conjugate**, **modulus**, **complex plane**, **discriminant**, **completing the square**, **quadratic formula**, **vertex form**, **root / zero**, **Fundamental Theorem of Algebra**, **Argand plane**, **argument (amplitude)**, **principal argument**, **polar form**, **De Moivre's theorem**, **n-th root of unity**.

---

## 75.1 The Imaginary Unit
No real number squares to −1, because squares of real numbers are never negative. Mathematicians therefore *define* a new number:

**i = √−1, so i² = −1.**

A **complex number** is a number of the form **a + bi** where a and b are real. a is the **real part**, b the **imaginary part**. Every real number is complex (b = 0), and a number such as 4i (a = 0) is called *imaginary*.

**Square roots of negatives.** For n > 0: √−n = i√n.

**Example 75.1.** Simplify √−48.
√−48 = i√48 = i·√(16·3) = **4i√3**.

### Powers of i
i¹ = i, i² = −1, i³ = i²·i = −i, i⁴ = (i²)² = 1. Then the pattern repeats every four powers.

![Powers of i cycle](assets/ch075-powers-of-i.svg)

**Example 75.2.** Simplify i²⁷ and i⁵⁰.
- 27 = 4·6 + 3, so i²⁷ = (i⁴)⁶·i³ = 1·(−i) = **−i**.
- 50 = 4·12 + 2, so i⁵⁰ = i² = **−1**.

**Why it works:** i⁴ = 1, so every block of four factors of i contributes a factor of 1 and only the remainder matters.

---

## 75.2 Arithmetic with Complex Numbers
Treat i like a variable, but replace i² with −1. Add or subtract **real parts with real parts, imaginary with imaginary**.

**Example 75.3.** (3 + 2i) + (5 − 7i) = 8 − 5i. And (3 + 2i) − (5 − 7i) = −2 + 9i.

**Multiplication** uses the Distributive Property (FOIL).

**Example 75.4.** (2 + 3i)(4 − i) = 8 − 2i + 12i − 3i² = 8 + 10i + 3 = **11 + 10i**.

**Squaring.** (2 + 5i)² = 4 + 20i + 25i² = **−21 + 20i**.

### Conjugates and Division
The **conjugate** of a + bi is a − bi. Their product is always real:
(a + bi)(a − bi) = a² − (bi)² = **a² + b²**.

**Example 75.5.** (3 + 2i)(3 − 2i) = 9 + 4 = 13.

To divide, multiply numerator and denominator by the conjugate of the denominator — exactly like rationalizing a radical.

**Example 75.6.** (5 + i)/(2 − 3i) = (5 + i)(2 + 3i) / [(2 − 3i)(2 + 3i)]
= (10 + 15i + 2i + 3i²)/13 = (7 + 17i)/13 = **7/13 + (17/13)i**.

### The Complex Plane and Modulus
Plot a + bi at the point (a, b): the horizontal axis is **real**, the vertical axis is **imaginary**. The **modulus** is the distance from the origin: |a + bi| = √(a² + b²).

![Complex plane](assets/ch075-complex-plane.svg)

**Example 75.7.** |3 + 2i| = √13. The conjugate 3 − 2i is the *reflection across the real axis*, and has the same modulus.

**Geometry of operations.** Adding complex numbers is vector addition. **Multiplying by i rotates a point 90° counterclockwise** about the origin: i(3 + i) = 3i + i² = −1 + 3i.

![Multiplying by i](assets/ch075-rotation.svg)

**The parallelogram rule.** The point z + w is the fourth vertex of the parallelogram with vertices 0, z and w. For example (5 + i) + (2 + 3i) = 7 + 4i.

![Parallelogram rule for addition](assets/ch075-parallelogram.svg)

### Properties of the conjugate and the modulus
Write z̄ for the conjugate of z. For all complex z, w:

1. conj(z + w) = z̄ + w̄, conj(zw) = z̄·w̄, conj(z/w) = z̄/w̄.
2. z·z̄ = |z|², and z + z̄ = 2 Re z, z − z̄ = 2i Im z.
3. z is real exactly when z = z̄; z is purely imaginary exactly when z = −z̄ (and z ≠ 0).
4. |zw| = |z||w|, |z/w| = |z|/|w|, |z̄| = |z|.
5. **Triangle inequality:** |z + w| ≤ |z| + |w| (one side of a triangle is at most the sum of the other two).
6. The multiplicative inverse is 1/z = z̄/|z|².

**Example 75.7a.** Find the multiplicative inverse of 3 − 4i.
|3 − 4i|² = 25, so 1/(3 − 4i) = (3 + 4i)/25 = **3/25 + (4/25)i**.

**Example 75.7b.** If z = 2 + i and w = 1 − 3i, verify |zw| = |z||w|.
zw = 2 − 6i + i − 3i² = 5 − 5i, so |zw| = 5√2. And |z||w| = √5·√10 = √50 = 5√2 ✓.

---

## 75.2A Polar Form and the Argand Plane
The complex plane is also called the **Argand plane**. Every point can be located by its distance r from the origin and the angle θ measured counterclockwise from the positive real axis.

- **modulus** r = |z| = √(a² + b²).
- **argument (amplitude)** θ = arg z, with tan θ = b/a, with the quadrant of (a, b) deciding the angle. The **principal argument** lies in (−π, π].

From a = r cos θ and b = r sin θ:

**z = r(cos θ + i sin θ)**, often shortened to **r cis θ**.

![Polar form](assets/ch075-polar.svg)

**Example 75.7c.** Write z = 1 + i√3 in polar form.
r = √(1 + 3) = 2. tan θ = √3, point is in quadrant I, so θ = 60° = π/3.
**z = 2(cos 60° + i sin 60°).**

**Example 75.7d.** Write z = −1 − i in polar form.
r = √2. tan θ = 1 but the point is in quadrant III, so θ = −135° (= 225°) = −3π/4.
**z = √2(cos(−3π/4) + i sin(−3π/4)).** A common error is writing θ = 45° by using tan⁻¹ blindly.

### Multiplying and dividing in polar form
If z₁ = r₁ cis θ₁ and z₂ = r₂ cis θ₂, the sum-of-angles identities give

**z₁z₂ = r₁r₂ cis(θ₁ + θ₂)**, **z₁/z₂ = (r₁/r₂) cis(θ₁ − θ₂)**.

So multiplication *multiplies moduli and adds arguments*. That is why multiplying by i (r = 1, θ = 90°) rotates 90°.

![Multiplication in polar form](assets/ch075-multiplication.svg)

**Example 75.7e.** z = √2 cis 45° and w = 2 cis 60°. Then zw = 2√2 cis 105°, and z/w = (√2/2) cis(−15°).

### De Moivre's theorem
For any integer n, **(cos θ + i sin θ)ⁿ = cos nθ + i sin nθ**; hence (r cis θ)ⁿ = rⁿ cis nθ.

**Example 75.7f.** Compute (1 + i)⁸.
1 + i = √2 cis 45°. So (1 + i)⁸ = (√2)⁸ cis 360° = 16 · 1 = **16**.

**Example 75.7g.** Compute (√3 − i)⁶.
√3 − i = 2 cis(−30°). Then 2⁶ cis(−180°) = 64(−1) = **−64**.

### n-th roots of a complex number and roots of unity
To solve zⁿ = r cis θ, note that adding 2πk to the argument does not change the number. The n distinct roots are

**z_k = r^(1/n) · cis((θ + 2πk)/n), k = 0, 1, …, n − 1.**

They lie on a circle of radius r^(1/n) and are equally spaced, forming a regular n-gon.

**Example 75.7h.** Find the cube roots of 8.
8 = 8 cis 0, so z_k = 2 cis(120°k): 2, 2 cis 120° = −1 + i√3, 2 cis 240° = −1 − i√3.

**Example 75.7i.** Find the cube roots of i.
i = cis 90°. Then z_k = cis((90° + 360°k)/3) = cis 30°, cis 150°, cis 270° = (√3/2 + i/2), (−√3/2 + i/2), −i.

**Roots of unity.** The n-th roots of 1 are ωᵏ with ω = cis(2π/n). They satisfy 1 + ω + ω² + … + ωⁿ⁻¹ = 0 and ω is a root of zⁿ − 1 = 0. For n = 3: 1, ω, ω² where ω = (−1 + i√3)/2, ω² = ω̄, and 1 + ω + ω² = 0.

![Roots of unity](assets/ch075-roots-unity.svg)

**Example 75.7j.** Show that (1 + ω)³ = −1 for ω = cis 120°.
1 + ω = −ω² (since 1 + ω + ω² = 0). So (1 + ω)³ = −ω⁶ = −(ω³)² = −1 ✓.

---

## 75.3 Solving Quadratic Equations
A quadratic equation can always be written ax² + bx + c = 0 (a ≠ 0). Four tools:

1. **Factoring** (zero product property). 2. **Square roots** (for x² = k or (x − h)² = k). 3. **Completing the square.** 4. **Quadratic formula.**

### Completing the square
To rewrite x² + bx, add (b/2)². The area model shows why: x² + 6x is a square with a corner missing, and the missing 3 × 3 square has area 9.

![Completing the square](assets/ch075-complete-square.svg)

**Example 75.8.** Solve x² − 8x + 3 = 0.
x² − 8x = −3 → x² − 8x + 16 = −3 + 16 → (x − 4)² = 13 → x = 4 ± √13.

**Example 75.9 (complex roots).** Solve x² + 6x + 13 = 0.
(x + 3)² = −4 → x + 3 = ±2i → **x = −3 ± 2i**.

### The Quadratic Formula
Completing the square on ax² + bx + c = 0 gives

**x = (−b ± √(b² − 4ac)) / (2a).**

**Why it works:** divide by a, move c/a, add (b/2a)² to both sides: (x + b/2a)² = (b² − 4ac)/4a², then take square roots.

**Example 75.10.** Solve 2x² − 4x + 5 = 0.
a = 2, b = −4, c = 5. b² − 4ac = 16 − 40 = −24.
x = (4 ± √−24)/4 = (4 ± 2i√6)/4 = **1 ± (√6/2)i**.

### The Discriminant
D = b² − 4ac (real coefficients) predicts the solutions:

| D | Solutions | Graph |
|---|---|---|
| D > 0 | two distinct real | crosses x-axis twice |
| D = 0 | one real (double) | touches x-axis |
| D < 0 | two complex, conjugates | never reaches x-axis |

![Discriminant](assets/ch075-discriminant.svg)

When D < 0 the parabola never meets the x-axis, so the roots do not appear on it. They are the conjugate pair that completing the square produces. For y = x² − 2x + 5 = (x − 1)² + 4 the roots are 1 ± 2i.

![A parabola with no real roots](assets/ch075-no-real-roots.svg)

**Example 75.11.** For 3x² − 5x + 2: D = 25 − 24 = 1 > 0 (two real; D is a perfect square so they are rational: x = 1 and 2/3).

---

## 75.4 Roots, Factors and Vertex Form
**Sum and product of roots.** If r₁, r₂ are the roots of ax² + bx + c = 0, then
r₁ + r₂ = −b/a and r₁·r₂ = c/a.

**Example 75.12 (building from roots).** Find the monic quadratic with roots 2 + i and 2 − i.
Sum = 4, product = 4 + 1 = 5 → **x² − 4x + 5**.

**Complex Conjugate Root Theorem.** If a polynomial with *real* coefficients has root a + bi, then a − bi is also a root.

**Factoring over the complex numbers.** x² + 9 = (x + 3i)(x − 3i), a sum of squares — impossible over the reals but easy here. Similarly x⁴ − 16 = (x² + 4)(x − 2)(x + 2) = (x − 2)(x + 2)(x − 2i)(x + 2i).

**Fundamental Theorem of Algebra.** A polynomial of degree n has exactly n complex roots (counting multiplicity). A quadratic therefore always has two.

### Vertex form
Completing the square converts y = ax² + bx + c into y = a(x − h)² + k, with vertex (h, k) and axis x = h.

**Example 75.13.** y = x² − 4x + 3 = (x − 2)² − 1. Vertex (2, −1); roots x = 1, 3; y-intercept 3.

![Vertex form graph](assets/ch075-vertex-form.svg)

**Example 75.14 (projectile).** A ball's height is h(t) = −16t² + 64t + 5 (feet).
h = −16(t² − 4t) + 5 = −16(t − 2)² + 64 + 5 = −16(t − 2)² + 69.
Maximum height **69 ft at t = 2 s**. It lands when h = 0: t = (64 + √(4096 + 320))/32 = (64 + √4416)/32 ≈ **4.08 s**.

---

## Common Mistakes
1. Writing √−4·√−9 = √36 = 6. First convert: (2i)(3i) = 6i² = **−6**.
2. Leaving i² in an answer: 3 + 4i² must become 3 − 4 = −1.
3. Dividing by a complex number without multiplying by the conjugate.
4. Dropping the ± in the quadratic formula, or forgetting to divide *all* of the numerator by 2a.
5. Completing the square with a ≠ 1 without first factoring a out of the x-terms.
6. Saying x² + 9 = 0 has "no solutions" — it has two complex ones, ±3i.
7. Reading the argument straight from tan⁻¹(b/a) without checking the quadrant.
8. Forgetting that zⁿ = w has **n** roots, not one: list k = 0, 1, …, n − 1.
9. Adding moduli when multiplying (they multiply) or multiplying arguments (they add).

---

## Practice Sets

### Level A — Skills
1. Simplify √−72.
2. Simplify i⁴³ and i¹⁰⁰.
3. Compute: (a) (4 − 3i) + (−1 + 8i) (b) (6 + 2i) − (9 − 5i).
4. Multiply: (a) (3 − 2i)(1 + 4i) (b) (2 + 5i)².
5. Divide: (6 + 2i)/(1 − 3i).
6. Find |−5 + 12i|.
7. Solve: (a) x² + 49 = 0 (b) 3x² + 27 = 0.
8. Solve x² − 10x + 34 = 0.
9. Solve x² + 10x − 3 = 0 by completing the square.
10. Solve 2x² + 3x + 5 = 0 with the quadratic formula.
11. Compute the discriminant and describe the roots: (a) 3x² − 5x + 2 (b) x² − 6x + 9 (c) x² + x + 1.

### Level B — Applications
12. Write the monic quadratic with roots 3 + 2i and 3 − 2i.
13. For x² − 4x + 9 = 0, find the sum and product of the roots, then solve and check.
14. A ball's height is h = −16t² + 48t + 4. Find its maximum height, when it lands, and whether it ever reaches 50 ft.
15. A rectangle's length is 3 cm more than its width and its area is 54 cm². Find its dimensions.
16. Factor over the complex numbers: (a) x² + 25 (b) x⁴ − 16.
17. For x² + 6x + k = 0, find the values of k giving two real roots, one real root, and two complex roots.
18. Write y = 2x² − 12x + 22 in vertex form, give the vertex, and find its roots.

### Level C — Challenge
19. Prove that for z = a + bi and w = c + di, the conjugate of zw equals (conjugate of z)(conjugate of w).
20. Solve x⁴ + 5x² − 36 = 0 over the complex numbers.
21. Find real numbers a and b with (a + bi)² = 3 + 4i. Then list both square roots of 3 + 4i.
22. Solve (x + 1)² + 4(x + 1) + 13 = 0 using the substitution u = x + 1.
23. Write −√3 + i in polar form.
24. Use De Moivre's theorem to compute (1 − i)¹⁰.
25. Find all fourth roots of 16 and plot them.
26. Find all cube roots of −8 in rectangular form.
27. Simplify (cos 25° + i sin 25°)⁴ (cos 20° + i sin 20°)³ and write the answer as cis θ.
28. Prove |z + w|² = |z|² + |w|² + 2 Re(z·w̄) and use it to prove the triangle inequality.
29. Find the least positive integer n for which ((1 + i)/(1 − i))ⁿ = 1.
30. If z = cis 20°, find z³ + 1/z³.
31. If ω is a complex cube root of unity, evaluate (1 + ω − ω²)³ + (1 − ω + ω²)³.

---

## Chapter Summary
- i² = −1; powers of i cycle with period 4.
- Complex numbers a + bi add by parts, multiply by distributing, and divide using conjugates.
- |a + bi| = √(a² + b²); multiplying by i rotates 90° counterclockwise.
- Every quadratic has two complex roots; the discriminant b² − 4ac says whether they are two real, one real, or two non-real conjugates.
- Roots sum to −b/a and multiply to c/a; real polynomials have complex roots in conjugate pairs.
- Vertex form a(x − h)² + k comes from completing the square and shows the max/min directly.
- Polar form z = r cis θ with r = |z|, θ = arg z (check the quadrant); products multiply moduli and add arguments.
- De Moivre: (r cis θ)ⁿ = rⁿ cis nθ. The n-th roots of r cis θ are r^(1/n) cis((θ + 2πk)/n), k = 0, …, n − 1, spaced evenly on a circle.
- The n-th roots of unity sum to 0; |z + w| ≤ |z| + |w|.

---

## Answer Key
1. 6i√2.
2. i⁴³ = i³ = −i; i¹⁰⁰ = 1.
3. (a) 3 + 5i (b) −3 + 7i.
4. (a) 3 + 12i − 2i − 8i² = 11 + 10i (b) −21 + 20i.
5. (6 + 2i)(1 + 3i)/10 = (6 + 18i + 2i − 6)/10 = 20i/10 = 2i.
6. 13.
7. (a) x = ±7i (b) x² = −9 → x = ±3i.
8. D = 100 − 136 = −36 → x = (10 ± 6i)/2 = 5 ± 3i.
9. (x + 5)² = 28 → x = −5 ± 2√7.
10. D = 9 − 40 = −31 → x = (−3 ± i√31)/4.
11. (a) D = 1: two rational real roots (b) D = 0: one real double root x = 3 (c) D = −3: two complex roots.
12. x² − 6x + 13.
13. Sum 4, product 9. x = (4 ± √−20)/2 = 2 ± i√5. Check: sum 4; product 4 + 5 = 9 ✓.
14. Vertex t = 1.5: h = 40 ft max. Lands when 4t² − 12t − 1 = 0 → t = (3 + √10)/2 ≈ 3.08 s. Reaching 50 ft needs 16t² − 48t + 46 = 0, D = −640 < 0, so never.
15. w² + 3w − 54 = 0 → (w + 9)(w − 6) = 0 → width 6 cm, length 9 cm.
16. (a) (x + 5i)(x − 5i) (b) (x − 2)(x + 2)(x − 2i)(x + 2i).
17. D = 36 − 4k: two real if k < 9; one real if k = 9; complex if k > 9.
18. 2(x − 3)² + 4. Vertex (3, 4). Roots: (x − 3)² = −2 → x = 3 ± i√2 (parabola opens up with vertex above the axis, so no real roots).
19. zw = (ac − bd) + (ad + bc)i, so its conjugate is (ac − bd) − (ad + bc)i. Also (a − bi)(c − di) = ac − adi − bci + bdi² = (ac − bd) − (ad + bc)i. They match.
20. (x² + 9)(x² − 4) = 0 → x = ±2, ±3i.
21. a² − b² = 3 and 2ab = 4 → ab = 2. a = 2, b = 1 works (4 − 1 = 3). Square roots: 2 + i and −2 − i.
22. u² + 4u + 13 = 0 → u = −2 ± 3i → x = u − 1 = −3 ± 3i.
23. r = 2, quadrant II, tan θ = −1/√3 → θ = 150°. z = 2(cos 150° + i sin 150°).
24. 1 − i = √2 cis(−45°). (√2)¹⁰ = 32, angle −450° ≡ −90°. Result 32 cis(−90°) = **−32i**.
25. 16 cis(360°k/4) with modulus 2: 2, 2i, −2, −2i (corners of a square).
26. −8 = 8 cis 180°, so 2 cis(60° + 120°k): 1 + i√3, −2, 1 − i√3.
27. cis(100° + 60°) = cis 160° = cos 160° + i sin 160° ≈ −0.940 + 0.342i.
28. |z + w|² = (z + w)(z̄ + w̄) = |z|² + |w|² + zw̄ + z̄w = |z|² + |w|² + 2 Re(zw̄). Since Re(u) ≤ |u|, 2 Re(zw̄) ≤ 2|z||w|, so |z + w|² ≤ (|z| + |w|)²; take square roots.
29. (1 + i)/(1 − i) = i, and iⁿ = 1 first at n = **4**.
30. z³ = cis 60°, 1/z³ = cis(−60°), sum = 2 cos 60° = **1**.
31. 1 + ω = −ω², so 1 + ω − ω² = −2ω²; and 1 + ω² = −ω, so 1 − ω + ω² = −2ω. Cubes: −8ω⁶ = −8 and −8ω³ = −8. Sum **−16**.
