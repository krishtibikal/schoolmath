# Chapter 96 — Parametric Equations; The Complex Plane
*Grade 12 Precalculus*

## Learning Goals
By the end of this chapter you will be able to:
- Graph and interpret parametric equations and eliminate the parameter.
- Model motion (lines, circles, projectiles, cycloids, Lissajous figures) with parametric equations.
- Do arithmetic with complex numbers, including conjugates, division and square roots of complex numbers.
- Use the properties of modulus and conjugate, including the triangle inequality.
- Represent complex numbers in the plane and in polar form, and describe simple loci.
- Multiply, divide and raise complex numbers to powers using polar form (De Moivre's Theorem).
- Find nth roots of complex numbers, use the cube roots of unity (1 + ω + ω² = 0), and solve quadratics with complex solutions.

## Vocabulary
**parameter**, **parametric equations**, **orientation**, **eliminating the parameter**, **cycloid**, **Lissajous figure**, **imaginary unit**, **complex number**, **conjugate**, **modulus**, **argument**, **principal argument**, **polar form**, **locus**, **De Moivre's Theorem**, **root of unity**, **discriminant**.

---

## 96.1 Parametric Equations
Instead of y as a function of x, give both coordinates as functions of a **parameter** t (often time): x = f(t), y = g(t). The curve is traced as t increases, giving it an **orientation**. Parametric equations can describe curves that fail the vertical line test (circles) and carry extra information (speed and direction).

**Example 96.1 (line).** x = 1 + 2t, y = 3 − t. Solve x for t: t = (x − 1)/2.

- Then y = 3 − (x − 1)/2 = −x/2 + 7/2.
- A line with slope −1/2, passing through (1, 3) at t = 0.

**Example 96.2 (parabola).** x = t + 1, y = t². Then t = x − 1 and y = (x − 1)².

**Example 96.3 (ellipse).** x = 3 cos t, y = 2 sin t. Use cos²t + sin²t = 1: (x/3)² + (y/2)² = 1, i.e. x²/9 + y²/4 = 1.

- The point starts at (3, 0) and moves counterclockwise, completing a loop when t = 2π.

![Parametric ellipse](assets/ch096-ellipse.svg)

**Standard parametrizations.**
- Segment from (x₁, y₁) to (x₂, y₂): x = x₁ + (x₂ − x₁)t, y = y₁ + (y₂ − y₁)t, 0 ≤ t ≤ 1.
- Circle, center (h, k), radius r: x = h + r cos t, y = k + r sin t.
- Ellipse: x = h + a cos t, y = k + b sin t.
- Cycloid (a point on a rolling wheel of radius 1): x = t − sin t, y = 1 − cos t.
- Any graph y = f(x): x = t, y = f(t).

**Example 96.4 (circular motion).** x = 5 cos 2t, y = 5 sin 2t has radius 5 and period 2π/2 = π; its speed is radius × angular rate = 5·2 = 10 units per second.

**Example 96.5 (restricting the parameter).** x = cos t, y = sin t for 0 ≤ t ≤ π is only the upper semicircle; the point goes from (1, 0) to (−1, 0).

- The same curve with t in [0, 2π] is the full circle.
- Eliminating the parameter loses this information, so always state the range of x and y.

**Example 96.6 (a different parametrization).** x = t², y = t⁴ is only the part of y = x² with x ≥ 0.

- And x = t³, y = t⁶ gives all of y = x².
- Both eliminate to y = x² but trace different portions.

### Projectile motion
**Example 96.7.** A ball is launched with x = 20t, y = 24t − 5t² (meters, seconds).
- Lands when y = 0: t(24 − 5t) = 0 → t = **4.8 s**.
- Range: x = 20(4.8) = **96 m**.
- Max height at t = 24/10 = 2.4 s: y = 24(2.4) − 5(2.4)² = 57.6 − 28.8 = **28.8 m**, at x = 48 m.
- Eliminating t: y = 1.2x − x²/80, a parabola.

![Projectile path](assets/ch096-projectile.svg)

**Example 96.8 (launch at an angle).** A ball is thrown at 30 m/s at 40° above the horizontal: x = 30 cos 40° · t, y = 30 sin 40° · t − 4.9t².

- It lands at T = 2(30 sin 40°)/9.8 ≈ **3.94 s**, range ≈ **90.4 m**, and rises to (30 sin 40°)²/(2·9.8) ≈ **18.97 m**.

### Two famous curves
**The cycloid** x = t − sin t, y = 1 − cos t is the path of a point on the rim of a rolling wheel. One arch has width 2π (the circumference), height 2, area 3π (three times the wheel's area) and arc length 8.

![Cycloid](assets/ch096-cycloid.svg)

**Lissajous figures** x = sin(at), y = sin(bt) combine two oscillations; x = sin 3t, y = sin 2t gives a knotted loop and closes after t = 2π.

![Lissajous figure](assets/ch096-lissajous.svg)

---

## 96.2 Complex Numbers
Define the imaginary unit **i** with i² = −1. A complex number is z = a + bi (a, b real; a is the real part Re z, b the imaginary part Im z). Add and subtract by combining like parts; multiply by the distributive property with i² = −1. Two complex numbers are equal when both parts are equal.

Powers of i cycle with period 4: i¹ = i, i² = −1, i³ = −i, i⁴ = 1.

**Example 96.9.** i²⁷ = i^(24+3) = i³ = **−i**; i¹⁰⁰ = **1**; i⁻⁵ = 1/i⁵ = 1/i = **−i**.

**Example 96.10.** (2 + 3i)(1 − 4i) = 2 − 8i + 3i − 12i² = 2 − 5i + 12 = **14 − 5i**.

**Conjugate:** the conjugate of z = a + bi is z̄ = a − bi. Then z·z̄ = a² + b², a real number. Use this to divide:

**Example 96.11.** (3 + 4i)/(1 − 2i) = (3 + 4i)(1 + 2i)/((1 − 2i)(1 + 2i)) = (3 + 6i + 4i − 8)/5 = (−5 + 10i)/5 = **−1 + 2i**.

**Example 96.12.** (2 + 3i)/(4 − i) = (2 + 3i)(4 + i)/17 = (5 + 14i)/17 ≈ **0.294 + 0.824i**.

**Example 96.13 (quadratics).** x² − 4x + 13 = 0 → x = (4 ± √(16 − 52))/2 = (4 ± 6i)/2 = **2 ± 3i**.

- Discriminant: for ax² + bx + c = 0, D = b² − 4ac decides the roots.
- D > 0: two real roots.
- D = 0: one repeated real root.
- D < 0: two complex conjugate roots.
- Complex roots of real polynomials come in conjugate pairs.

**Example 96.14 (square root of a complex number).** Find √(3 + 4i).

- Let (x + yi)² = 3 + 4i: x² − y² = 3 and 2xy = 4.
- Since |z| = 5, x² + y² = 5, giving x² = 4, y² = 1.
- With xy > 0: **±(2 + i)**.
- Check: (2 + i)² = 4 + 4i − 1 = 3 + 4i ✓.
- Similarly √(−5 + 12i) = ±(2 + 3i) and √(−8 − 6i) = ±(1 − 3i).

### Conjugate rules
- conj(z + w) = z̄ + w̄ and conj(zw) = z̄ w̄, conj(zⁿ) = (z̄)ⁿ.
- z + z̄ = 2 Re z and z − z̄ = 2i Im z; z is real exactly when z = z̄.
- This is why non-real roots of real polynomials come in pairs: if p(z) = 0 then p(z̄) = conj(p(z)) = 0.

---

## 96.3 The Complex Plane and Polar Form
Plot z = a + bi at the point (a, b): the horizontal axis is the **real axis**, the vertical axis the **imaginary axis** (the Argand plane). The **modulus** |z| = √(a² + b²) is the distance from the origin; the **argument** θ is the angle from the positive real axis. The **principal argument** lies in (−π, π].

![Complex plane](assets/ch096-complex.svg)

**Polar form:** z = r(cos θ + i sin θ) = r cis θ, with r = |z|.

**Example 96.15.** |3 + 4i| = 5.

- For 1 + i: r = √2, θ = 45°, so 1 + i = √2 cis 45°.
- For −√3 + i: r = 2, in QII, θ = 150°.
- For 1 − i: r = √2, principal argument −45°.

### Properties of modulus
- |zw| = |z||w|, |z/w| = |z|/|w|, |zⁿ| = |z|ⁿ, |z̄| = |z|, z z̄ = |z|².
- **Triangle inequality:** |z + w| ≤ |z| + |w| (the third side of a triangle is shorter than the sum of the other two); also |z − w| ≥ ||z| − |w||.
- Arg(zw) = Arg z + Arg w (mod 2π).

**Example 96.16.** |(1 + 2i)(3 − 4i)| = |11 + 2i| = √125 = 5√5 = √5 · 5 = |1 + 2i||3 − 4i| ✓.

**Distance** between z₁ and z₂ is |z₁ − z₂|. Example: |(2 + 3i) − (5 − i)| = |−3 + 4i| = 5; their midpoint is 3.5 + i.

### Loci
**Example 96.17.** |z − 2| = 3 is the circle of radius 3 centered at 2.

- |z − 1| = |z + i| is the set of points equidistant from 1 and −i: the perpendicular bisector, the line y = −x. Re z = 2 is a vertical line.
- Arg z = π/4 is a ray.

### Multiplication is rotation and scaling
If z₁ = r₁ cis θ₁ and z₂ = r₂ cis θ₂, then

**z₁z₂ = r₁r₂ cis(θ₁ + θ₂)** and **z₁/z₂ = (r₁/r₂) cis(θ₁ − θ₂).**

**Why it works:** (cos α + i sin α)(cos β + i sin β) = (cos α cos β − sin α sin β) + i(sin α cos β + cos α sin β) = cos(α + β) + i sin(α + β), by the sum formulas of Chapter 88.

Multiplying by i = cis 90° rotates by 90° counterclockwise: i(3 + i) = −1 + 3i.

![Multiplication by i](assets/ch096-rotate.svg)

**Example 96.18.** Rotate 2 + i by 60° counterclockwise: multiply by cis 60° = ½ + (√3/2)i.
(2 + i)(½ + (√3/2)i) = 1 + √3 i + ½ i − (√3/2) = (1 − √3/2) + (√3 + ½)i ≈ **0.134 + 2.232i**.

**Example 96.19 (Euler's formula).** Writing cis θ = e^(iθ) (justified in calculus via power series) turns the product rule into the exponent rule e^(iα)e^(iβ) = e^(i(α+β)).

- At θ = π: **e^(iπ) + 1 = 0**.

**Example 96.20 (powers spiral).** The powers of z = 0.9 cis 30° (r < 1) spiral inward; the powers of 1.1 cis 30° spiral outward, turning 30° each step.

![Powers of a complex number](assets/ch096-power-spiral.svg)

---

## 96.4 De Moivre's Theorem and Roots
**(r cis θ)ⁿ = rⁿ cis(nθ).**

**Example 96.21.** (1 + i)⁸ = (√2)⁸ cis 360° = 16·1 = **16**. Check: (1 + i)² = 2i, (2i)² = −4, (−4)² = 16 ✓.
(1 + i)¹⁰ = (√2)¹⁰ cis 450° = 32 cis 90° = **32i**.

**Example 96.22.** (−1 + √3 i)⁶: r = 2, θ = 120°; 2⁶ cis 720° = **64**.

**nth roots.** The n nth roots of r cis θ are

**ⁿ√r · cis((θ + 360°k)/n), k = 0, 1, …, n − 1,**

spaced 360°/n apart on a circle of radius ⁿ√r.

**Example 96.23.** Cube roots of 1 (r = 1, θ = 0):

- cis 0° = 1, cis 120° = −½ + (√3/2)i, cis 240° = −½ − (√3/2)i. They form an equilateral triangle on the unit circle.

![Cube roots of unity](assets/ch096-roots.svg)

**Example 96.24.** Solve z³ = 8: z = 2 cis(0°, 120°, 240°) = **2, −1 + √3 i, −1 − √3 i**.

**Cube roots of unity.** With ω = cis 120° = −½ + (√3/2)i: ω³ = 1, ω² = ω̄ = −½ − (√3/2)i, and **1 + ω + ω² = 0** (since ω³ − 1 = (ω − 1)(1 + ω + ω²) = 0 and ω ≠ 1). So the roots of x³ − 1 = 0 are 1, ω, ω².

**Example 96.25.** Since 1 + ω = −ω², (1 + ω)⁶ = ω¹² = **1**. And 1 + ω² = −ω, so (1 + ω²)³ = (−ω)³ = **−1**.

**Fifth roots of unity.** The five roots cis(72°k) lie on a regular pentagon; they sum to 0 and cos 72° = (√5 − 1)/4 ≈ 0.309.

![Fifth roots of unity](assets/ch096-fifth-roots.svg)

**Example 96.26.** Fourth roots of −16 = 16 cis 180°: 2 cis(45° + 90°k) = **√2 + √2 i, −√2 + √2 i, −√2 − √2 i, √2 − √2 i**.

The **Fundamental Theorem of Algebra:** a degree-n polynomial has exactly n complex roots (with multiplicity).

**Example 96.27.** Roots of z² + 2z + 5 = 0: z = (−2 ± 4i)/2 = **−1 ± 2i**. Their sum is −2 and product 5, matching Vieta's formulas (Chapter 86).

---

## Common Mistakes
1. Using √(−4)·√(−4) = √16 = 4. Write √(−4) = 2i first: (2i)(2i) = −4.
2. Forgetting to multiply numerator **and** denominator by the conjugate.
3. Adding arguments when adding complex numbers: arguments add only when **multiplying**.
4. Choosing the wrong quadrant for θ (same issue as polar coordinates).
5. Listing only one nth root.
6. Dropping the parameter's interval: the curve x = cos t, y = sin t on [0, π] is only a semicircle.
7. Believing |z + w| = |z| + |w|; this holds only when z and w have the same argument.
8. Treating i as an ordinary positive or negative number: complex numbers are not ordered, so "2 + i > 1" is meaningless.

---

## Practice Sets

### Level A — Skills
1. Simplify i²⁷, i¹⁰⁰ and i⁻⁵.
2. Compute (2 + 3i)(1 − 4i) and (3 + 4i)/(1 − 2i).
3. Find |3 + 4i|, |−5 + 12i| and the conjugate of 3 + 4i.
4. Solve x² − 4x + 13 = 0.
5. Write 1 + i and −√3 + i in polar form.
6. Compute (1 + i)⁸ using De Moivre's Theorem.
7. Eliminate the parameter: x = t + 1, y = t².
8. Eliminate the parameter: x = 3 cos t, y = 2 sin t.
9. Give parametric equations for the segment from (1, 3) to (5, 11).
10. Give parametric equations for the circle with center (2, −1) and radius 3.
11. Compute (1 + 2i)³ and (1 − i)⁴.
12. Find √(3 + 4i) and √(−5 + 12i).
13. Write (1 + i)/(1 − i) in simplest form.

### Level B — Applications
14. For x = 20t, y = 24t − 5t², find the landing time, range and maximum height.
15. A particle moves with x = 2t, y = t² − 4 (t ≥ 0). When and where does it cross the x-axis?
16. A point moves as x = 5 cos 2t, y = 5 sin 2t. Find its period and speed.
17. An electrical impedance is Z = 3 + 4i ohms and the voltage is 10 V. Find |Z| and the current I = 10/Z.
18. Rotate 2 + i by 60° counterclockwise.
19. Find the distance and midpoint between 2 + 3i and 5 − i.
20. A ball is thrown at 30 m/s at 40° (g = 9.8 m/s²). Find the time of flight, range and maximum height.
21. Compute (−1 + √3 i)⁶ and (1 + i)¹⁰.
22. Describe the loci: |z − 2| = 3, |z − 1| = |z + i|, Re z = 2.
23. Solve z² + 2z + 5 = 0 and check with Vieta's formulas.
24. Compute (2 + 3i)/(4 − i).
25. Compute |(1 + 2i)(3 − 4i)| two ways.
26. Find the point on the cycloid x = t − sin t, y = 1 − cos t at t = π/2.

### Level C — Challenge / HOTS
27. Find all cube roots of 8.
28. Find all fourth roots of −16 in a + bi form.
29. A cubic with real coefficients has roots 1 and 2 − i. Find the cubic.
30. For the cycloid x = t − sin t, y = 1 − cos t, find the point at t = π and the width of one arch (t from 0 to 2π).
31. Let ω be a complex cube root of unity. Prove 1 + ω + ω² = 0 and simplify (1 + ω)⁶ and (1 + ω²)³.
32. Prove the triangle inequality |z + w| ≤ |z| + |w| using z w̄ + z̄ w ≤ 2|z||w|.
33. Show that the five fifth roots of unity sum to zero and that cos 72° = (√5 − 1)/4.
34. Find all complex z with z² = −8 − 6i.
35. Show that if z + 1/z = 1 then z = cis(±60°) and z⁶ = 1.
36. Eliminate the parameter from x = t − 1/t, y = t + 1/t and identify the curve.

---

## Chapter Summary
- Parametric equations give x and y as functions of t; eliminate t using algebra or cos² + sin² = 1; state the parameter range.
- Projectile: x = v₀ₓt, y = v₀ᵧt − ½gt²; cycloid x = t − sin t, y = 1 − cos t.
- i² = −1; divide with the conjugate; D < 0 gives conjugate complex roots; conj(zw) = z̄w̄.
- |a + bi| = √(a² + b²); z = r cis θ; |zw| = |z||w|; |z + w| ≤ |z| + |w|.
- Multiply: multiply moduli, add arguments. Powers: (r cis θ)ⁿ = rⁿ cis nθ.
- nth roots are equally spaced on a circle; roots of unity sum to 0 (1 + ω + ω² = 0).

---

## Answer Key
1. −i; 1; −i.
2. 14 − 5i; −1 + 2i.
3. 5; 13; 3 − 4i.
4. x = 2 ± 3i.
5. √2 cis 45°; 2 cis 150°.
6. 16.
7. y = (x − 1)².
8. x²/9 + y²/4 = 1.
9. x = 1 + 4t, y = 3 + 8t, 0 ≤ t ≤ 1.
10. x = 2 + 3 cos t, y = −1 + 3 sin t, 0 ≤ t ≤ 2π.
11. (1 + 2i)³ = −11 − 2i; (1 − i)⁴ = (−2i)² = −4.
12. ±(2 + i); ±(2 + 3i).
13. (1 + i)²/2 = 2i/2 = i.
14. 4.8 s; 96 m; 28.8 m.
15. y = 0 when t = 2: at (4, 0).
16. Period π; speed 10.
17. |Z| = 5 Ω; I = 10(3 − 4i)/25 = 1.2 − 1.6i A (|I| = 2 A).
18. ≈ 0.134 + 2.232i.
19. Distance 5; midpoint 3.5 + i.
20. T ≈ 3.94 s; range ≈ 90.4 m; max height ≈ 18.97 m.
21. 64; 32i.
22. Circle center 2, radius 3; the line y = −x (perpendicular bisector of 1 and −i); the vertical line x = 2.
23. z = −1 ± 2i; sum −2 = −b/a, product 5 = c/a.
24. (5 + 14i)/17 ≈ 0.294 + 0.824i.
25. (1 + 2i)(3 − 4i) = 11 + 2i, modulus √125 ≈ 11.18; and √5 · 5 = 11.18.
26. (π/2 − 1, 1) ≈ (0.571, 1).
27. 2, −1 + √3 i, −1 − √3 i.
28. z⁴ = 16 cis 180°: 2 cis(45° + 90°k) = √2 + √2 i, −√2 + √2 i, −√2 − √2 i, √2 − √2 i.
29. 2 + i is also a root: (x − 1)(x² − 4x + 5) = x³ − 5x² + 9x − 5.
30. (π, 2) (the top of the arch); width 2π.
31. ω³ = 1, ω ≠ 1 → (ω − 1)(1 + ω + ω²) = 0 → 1 + ω + ω² = 0. 1 + ω = −ω², so (1 + ω)⁶ = ω¹² = 1; 1 + ω² = −ω, so (1 + ω²)³ = −ω³ = −1.
32. |z + w|² = (z + w)(z̄ + w̄) = |z|² + |w|² + (z w̄ + z̄ w) and z w̄ + z̄ w = 2 Re(z w̄) ≤ 2|z w̄| = 2|z||w|. So |z + w|² ≤ (|z| + |w|)². ∎
33. The roots satisfy z⁵ − 1 = (z − 1)(z⁴ + z³ + z² + z + 1), so the other four sum to −1 and all five sum to 0. Real parts: 1 + 2cos 72° + 2cos 144° = 0. With c = cos 72°, cos 144° = 2c² − 1, so 1 + 2c + 2(2c² − 1) = 0 → 4c² + 2c − 1 = 0 → c = (−1 + √5)/4 ≈ 0.309 ✓.
34. z² = −8 − 6i: |z|² = 10 and x² − y² = −8 → x² = 1, y² = 9; 2xy = −6 so xy < 0: z = ±(1 − 3i).
35. z² − z + 1 = 0 → z = (1 ± i√3)/2 = cis(±60°). Then z⁶ = cis(±360°) = 1.
36. x² = t² − 2 + 1/t² and y² = t² + 2 + 1/t², so y² − x² = 4: the hyperbola y²/4 − x²/4 = 1 (opening up and down; both branches, t ≠ 0).
