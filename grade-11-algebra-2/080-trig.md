# Chapter 80 — Trigonometric Functions and the Unit Circle
*Grade 11 · Algebra II*

## Learning Goals
By the end of this chapter you will be able to:
- Measure angles in degrees and radians and convert between them.
- Use right-triangle ratios and the special triangles to find exact trig values.
- Extend sine, cosine and tangent to all angles with the unit circle.
- Use reference angles and quadrant signs to evaluate trig functions.
- Graph sinusoids and identify amplitude, period, midline and shift; model periodic phenomena.
- Use the Pythagorean identity and the angle-sum formulas.
- Solve basic trigonometric equations.
- Work with all six trigonometric functions (sec, cosec, cot included), their domains and ranges.
- Use double-, triple- and half-angle formulas and convert products to sums and back.
- Write the general solution of trigonometric equations.

## Vocabulary
**general solution**, **principal solution**, **cosecant (cosec)**, **secant**, **cotangent**, **product-to-sum**, **sum-to-product**, **radian**, **unit circle**, **initial / terminal side**, **reference angle**, **sine, cosine, tangent**, **periodic**, **period**, **amplitude**, **midline**, **phase shift**, **identity**, **arc length**.

---

## 80.1 Angles and Radians
An angle in standard position has its vertex at the origin and starts on the positive x-axis. Counterclockwise rotation is positive; clockwise is negative.

A **radian** is the angle that cuts off an arc equal in length to the radius.

![Radian definition](assets/ch080-radian.svg)

The full circle has circumference 2πr, so it contains 2πr ÷ r = 2π radians:

**360° = 2π rad, 180° = π rad.**

- Degrees → radians: multiply by π/180.
- Radians → degrees: multiply by 180/π.

**Example 80.1.** 150° = 150·π/180 = **5π/6**. And 72° = 2π/5.

**Example 80.2.** 7π/4 = 7·180°/4 = **315°**.

**Arc length.** With θ in radians, **s = rθ**. This is why radians are natural: no conversion factor is needed.

**Example 80.3.** A clock's minute hand is 6 in long. In 20 minutes it turns 1/3 of a circle, θ = 2π/3, and its tip travels s = 6·2π/3 = **4π ≈ 12.57 in**.

---

## 80.2 Right-Triangle Trigonometry
For an acute angle θ in a right triangle:

- sin θ = opposite/hypotenuse, cos θ = adjacent/hypotenuse, tan θ = opposite/adjacent (**SOH–CAH–TOA**).

![3-4-5 triangle ratios](assets/ch080-right-triangle.svg)

**Example 80.4.** A right triangle has legs 5 and 12 (opposite and adjacent to θ). The hypotenuse is 13, so sin θ = 5/13, cos θ = 12/13, tan θ = 5/12.

### Special triangles
- **45°–45°–90°**: sides 1, 1, √2 → sin 45° = cos 45° = √2/2, tan 45° = 1.
- **30°–60°–90°**: sides 1, √3, 2 → sin 30° = 1/2, cos 30° = √3/2, tan 30° = √3/3, and sin 60° = √3/2, cos 60° = 1/2, tan 60° = √3.

---

## 80.3 The Unit Circle
The **unit circle** has radius 1 and center at the origin. For an angle θ in standard position, the terminal side meets the circle at the point

**(cos θ, sin θ),** and tan θ = sin θ / cos θ (cos θ ≠ 0).

This defines the functions for *every* angle, not just acute ones, and agrees with the right-triangle definitions (hypotenuse = 1).

![Unit circle](assets/ch080-unit-circle.svg)

### Quadrant signs
The point's x-coordinate is cos θ and y-coordinate is sin θ, so the signs follow the quadrant.

![Quadrant signs](assets/ch080-quadrants.svg)

### Reference angles
The **reference angle** is the acute angle between the terminal side and the x-axis. Trig values equal those of the reference angle, up to the sign from the quadrant.

![Reference angle for 150°](assets/ch080-reference.svg)

**Example 80.5.** Find sin 210°, cos 5π/4 and tan 120°.
- 210° is in QIII with reference angle 30°; sine is negative there: sin 210° = **−1/2**.
- 5π/4 = 225° is in QIII with reference angle π/4; cosine negative: **−√2/2**.
- 120° is in QII, reference angle 60°; tangent negative: tan 120° = **−√3**.

**Periodicity.** Adding 2π gives the same point: sin(θ + 2π) = sin θ and cos(θ + 2π) = cos θ. Tangent repeats every π.

### The six trigonometric functions
Besides sine, cosine and tangent there are three reciprocal functions:

- **cosec θ = 1/sin θ** (sin θ ≠ 0), **sec θ = 1/cos θ** (cos θ ≠ 0), **cot θ = cos θ/sin θ = 1/tan θ** (sin θ ≠ 0).

| Function | Domain | Range | Period |
|---|---|---|---|
| sin | all reals | [−1, 1] | 2π |
| cos | all reals | [−1, 1] | 2π |
| tan | x ≠ (2n + 1)π/2 | all reals | π |
| cosec | x ≠ nπ | (−∞, −1] ∪ [1, ∞) | 2π |
| sec | x ≠ (2n + 1)π/2 | (−∞, −1] ∪ [1, ∞) | 2π |
| cot | x ≠ nπ | all reals | π |

![The six trigonometric functions](assets/ch080-six-functions.svg)

The graph of tangent has vertical asymptotes wherever cos x = 0 and repeats every π.

![Graph of tan x](assets/ch080-tan-graph.svg)

Dividing sin²θ + cos²θ = 1 by cos²θ and by sin²θ gives two more identities: **1 + tan²θ = sec²θ** and **1 + cot²θ = cosec²θ**.

**Example 80.4a.** If tan θ = −5/12 and θ is in QIV, find the other five functions.
The hypotenuse is 13. In QIV sine is negative and cosine positive: sin θ = −5/13, cos θ = 12/13, cosec θ = −13/5, sec θ = 13/12, cot θ = −12/5.

**Example 80.4b (arc length).** In a circle, a 60° central angle cuts an arc of 37.4 cm (use π = 22/7). Find the radius.
θ = π/3, so r = s/θ = 37.4 × 3 × 7/22 = **35.7 cm**.

---

## 80.4 Graphs of Sine and Cosine
Plotting y = sin θ and y = cos θ from the unit circle gives smooth waves with period 2π, range [−1, 1].

![Sine and cosine graphs](assets/ch080-sin-cos.svg)

**General sinusoid:** y = A sin(B(x − C)) + D (same for cosine).
- **Amplitude** |A|; **period** 2π/|B|; **phase shift** C; **midline** y = D.

**Example 80.6.** y = 2 sin(2x) + 1: amplitude 2, period 2π/2 = π, midline y = 1, range [−1, 3].

![Transformed sine](assets/ch080-transformed-sine.svg)

**Example 80.7 (Ferris wheel).** A wheel of radius 25 ft has its center 30 ft above ground and turns once every 60 s. Starting at the bottom, the height is
h(t) = 30 − 25 cos(πt/30).
- Max height 55 ft, min 5 ft; period 2π/(π/30) = 60 s.
- At t = 10: h = 30 − 25 cos(π/3) = 30 − 12.5 = **17.5 ft**.
- h = 42.5 when cos(πt/30) = −1/2 → πt/30 = 2π/3 → **t = 20 s**.

**Example 80.8 (writing a model).** Amplitude 5, period 4π, midline y = −2: B = 2π/4π = 1/2, so **y = 5 sin(x/2) − 2**.

---

## 80.5 Identities and Equations

### Pythagorean identity
The point (cos θ, sin θ) is on the unit circle, so x² + y² = 1 gives

**sin²θ + cos²θ = 1.**

**Example 80.9.** If sin θ = 3/5 and θ is in QII, cos² θ = 1 − 9/25 = 16/25. Cosine is negative in QII, so cos θ = −4/5 and tan θ = −3/4.

### Angle-sum formulas
- sin(A ± B) = sin A cos B ± cos A sin B
- cos(A ± B) = cos A cos B ∓ sin A sin B

**Example 80.10.** sin 75° = sin(45° + 30°) = (√2/2)(√3/2) + (√2/2)(1/2) = **(√6 + √2)/4**.

The tangent versions: **tan(A ± B) = (tan A ± tan B)/(1 ∓ tan A tan B)**.

The unit circle shows where the cosine formula comes from. Points P and Q at angles A and B have chord PQ² = 2 − 2cos(A − B) by the law of cosines, and PQ² = (cos A − cos B)² + (sin A − sin B)² by the distance formula; equate them.

![Proof of the cosine difference formula](assets/ch080-sum-formula.svg)

### Multiple-angle formulas
Setting A = B gives the **double-angle** formulas:

- sin 2θ = 2 sin θ cos θ
- cos 2θ = cos²θ − sin²θ = 2cos²θ − 1 = 1 − 2sin²θ
- tan 2θ = 2 tan θ/(1 − tan²θ)

![sin 2x against sin x](assets/ch080-double-angle.svg)

Combining the sum formula with the double-angle formulas gives the **triple-angle** formulas:

- sin 3θ = 3 sin θ − 4 sin³θ
- cos 3θ = 4cos³θ − 3 cos θ
- tan 3θ = (3 tan θ − tan³θ)/(1 − 3tan²θ)

Solving cos 2θ = 2cos²θ − 1 and cos 2θ = 1 − 2sin²θ for the squares gives the **half-angle** formulas: cos²(θ/2) = (1 + cos θ)/2 and sin²(θ/2) = (1 − cos θ)/2. The sign of sin(θ/2) or cos(θ/2) is decided by the quadrant of θ/2.

**Example 80.10a.** Prove sin 3θ = 3 sin θ − 4 sin³θ.
sin 3θ = sin(2θ + θ) = sin 2θ cos θ + cos 2θ sin θ = 2 sin θ cos²θ + (1 − 2sin²θ) sin θ = 2 sin θ(1 − sin²θ) + sin θ − 2 sin³θ = 3 sin θ − 4 sin³θ.

**Example 80.10b.** If tan x = 3/4 and x is in QIII, find sin(x/2) and cos(x/2).
In QIII cos x = −4/5, so x/2 lies in QII. sin(x/2) = √((1 + 4/5)/2) = **3/√10** and cos(x/2) = −√((1 − 4/5)/2) = **−1/√10**.

### Product-to-sum and sum-to-product
Adding and subtracting the sum and difference formulas gives:

- 2 sin A cos B = sin(A + B) + sin(A − B)
- 2 cos A sin B = sin(A + B) − sin(A − B)
- 2 cos A cos B = cos(A + B) + cos(A − B)
- 2 sin A sin B = cos(A − B) − cos(A + B)

Writing C = A + B and D = A − B gives **sin C + sin D = 2 sin((C + D)/2) cos((C − D)/2)**, **sin C − sin D = 2 cos((C + D)/2) sin((C − D)/2)**, **cos C + cos D = 2 cos((C + D)/2) cos((C − D)/2)**, **cos C − cos D = −2 sin((C + D)/2) sin((C − D)/2)**.

**Example 80.10c.** Evaluate sin 75° sin 15°.
= ½[cos 60° − cos 90°] = ½(½ − 0) = **1/4**.

**Example 80.10d.** Prove cos 20° cos 40° cos 80° = 1/8.
Multiply and divide by sin 20°: sin 20° cos 20° = ½ sin 40°; then ½ sin 40° cos 40° = ¼ sin 80°; then ¼ sin 80° cos 80° = ⅛ sin 160° = ⅛ sin 20°. Dividing by sin 20° gives **1/8**.

### Solving trigonometric equations
**Example 80.11.** Solve 2 sin x − 1 = 0 on [0, 2π). sin x = 1/2 → x = **π/6, 5π/6**.

**Example 80.12.** Solve 2cos²x − cos x − 1 = 0 on [0, 2π). Factor: (2 cos x + 1)(cos x − 1) = 0.
cos x = −1/2 → x = 2π/3, 4π/3; cos x = 1 → x = 0. **Solutions: 0, 2π/3, 4π/3.**

### General solutions
A **principal solution** lies in [0, 2π). A **general solution** lists every solution, using an integer n:

- sin x = 0 ⇒ x = nπ; cos x = 0 ⇒ x = (2n + 1)π/2; tan x = 0 ⇒ x = nπ.
- **sin x = sin α ⇒ x = nπ + (−1)ⁿα**
- **cos x = cos α ⇒ x = 2nπ ± α**
- **tan x = tan α ⇒ x = nπ + α**

![General solution of sin x = 1/2](assets/ch080-general-solution.svg)

**Example 80.13.** Solve sin x = −√3/2.
sin x = sin(−π/3), so x = nπ + (−1)ⁿ(−π/3) = **nπ + (−1)ⁿ⁺¹π/3**.

**Example 80.14.** Solve cos 2x = 1/2.
cos 2x = cos(π/3) → 2x = 2nπ ± π/3 → **x = nπ ± π/6**.

**Example 80.15.** Solve tan x = √3. x = **nπ + π/3**.

**Example 80.16.** Solve 2cos²x + 3 sin x = 3.
2 − 2sin²x + 3 sin x = 3 → 2sin²x − 3 sin x + 1 = 0 → (2 sin x − 1)(sin x − 1) = 0.
sin x = 1/2 → x = nπ + (−1)ⁿπ/6. sin x = 1 → x = 2nπ + π/2.

**Example 80.17.** Solve sin x + sin 3x + sin 5x = 0.
Group sin 5x + sin x = 2 sin 3x cos 2x. So sin 3x(2cos 2x + 1) = 0. sin 3x = 0 → x = nπ/3. cos 2x = −1/2 → 2x = 2nπ ± 2π/3 → x = nπ ± π/3, already contained in nπ/3. **x = nπ/3.**

**Example 80.18.** Solve sin x + cos x = 1.
√2 sin(x + π/4) = 1 → sin(x + π/4) = sin(π/4) → x + π/4 = mπ + (−1)ᵐπ/4. Even m = 2k gives x = 2kπ; odd m = 2k + 1 gives x = 2kπ + π/2. **x = 2kπ or 2kπ + π/2.**

---

## Common Mistakes
1. Leaving a calculator in degree mode when the problem is in radians (or vice versa).
2. Using the reference angle itself instead of attaching the quadrant sign.
3. Writing the period as B instead of 2π/B.
4. Taking the positive square root for cos θ without checking the quadrant.
5. Believing sin(A + B) = sin A + sin B. (Test A = B = 90°: sin 180° = 0, but 1 + 1 = 2.)
6. Finding only one solution of sin x = k; there is almost always a second in [0, 2π).
7. Forgetting "+ nπ" or "+ 2nπ" in a general solution, or using x = 2nπ ± α for a sine equation.
8. Dividing an equation by sin x or cos x and so losing the solutions where it is zero; factor instead.
9. Choosing the wrong sign for a half-angle formula: decide from the quadrant of θ/2.

---

## Practice Sets

### Level A — Skills
1. Convert to radians: 45°, 210°, 330°.
2. Convert to degrees: 2π/3, 7π/4, 5π/12.
3. A circle has radius 8. Find the arc length for a central angle of 3π/4.
4. Give exact values: (a) sin 150° (b) cos 225° (c) tan 300° (d) sin(−30°).
5. Give exact values: (a) cos(5π/3) (b) sin(7π/6) (c) tan(3π/4).
6. A right triangle has opposite side 5 and adjacent side 12. Find sin θ, cos θ, tan θ.
7. If sin θ = −4/5 and θ is in QIII, find cos θ and tan θ.
8. Give amplitude, period and midline: (a) y = 2 sin(3x) + 1 (b) y = −4 cos(x/2).
9. Solve 2 cos x = √3 on [0, 2π).
10. Solve tan x = −1 on [0, 2π).

### Level B — Applications
11. For the Ferris wheel h(t) = 30 − 25 cos(πt/30): find the height at t = 45 s, and the first time the rider is 52.5 ft high (to the nearest 0.1 s).
12. Tide depth (m) is d(t) = 7 − 3 cos(πt/6), t in hours after low tide. Find the depth at t = 2, the period, and the highest depth.
13. A pendulum's tip is 40 cm from the pivot and swings through an angle of 36°. How long is the arc it travels?
14. Write a sine function with amplitude 5, period 4π and midline y = −2. Is that unique?
15. Verify the identity tan x · cos x = sin x, and show sin²x/(1 − cos x) = 1 + cos x.
16. Find the exact value of sin 15°.
17. Solve 2 sin²x + sin x − 1 = 0 on [0, 2π).

### Level C — Challenge
18. If sin θ + cos θ = 1/2, find sin θ cos θ.
19. If sin θ = 3/5 and θ is in QII, find sin 2θ and cos 2θ (use cos 2θ = cos²θ − sin²θ).
20. Find the exact area of a regular hexagon inscribed in a circle of radius 1.
21. Find the period of y = sin(3x) + cos(2x).
22. Solve sin x = cos x on [0, 2π) and explain geometrically.
23. If tan θ = −5/12 and θ is in QIV, find cosec θ, sec θ and cot θ.
24. State the domain and range of y = sec x and y = cot x.
25. Find the exact values of sin 105°, cos 15° and tan 75°.
26. A wheel of radius 35 cm turns at 300 revolutions per minute. How fast is a point on its rim moving, in m/s?
27. Prove cos 3θ = 4cos³θ − 3cos θ.
28. Write 2 sin 5θ cos 3θ as a sum, and cos 7x + cos 3x as a product.
29. Prove that cos 20° cos 40° cos 80° = 1/8.
30. If tan x = 3/4 and x is in QIII, find sin(x/2), cos(x/2) and tan(x/2).
31. Find the general solution of sin x = −√3/2.
32. Find the general solution of cos 3x = cos x.
33. Solve sin x + sin 3x + sin 5x = 0 (general solution).
34. Solve 3tan²x = 1 (general solution).
35. If tan A = 1/2 and tan B = 1/3, find A + B for acute A, B.
36. Find the maximum and minimum values of 3 sin x + 4 cos x.

---

## Chapter Summary
- 180° = π rad; s = rθ.
- Unit circle: (cos θ, sin θ); tan θ = sin θ/cos θ; use reference angles and quadrant signs.
- Memorize 30°, 45°, 60° values; everything else follows by symmetry.
- y = A sin(B(x − C)) + D: amplitude |A|, period 2π/|B|, midline D.
- sin²θ + cos²θ = 1; sin(A + B) = sin A cos B + cos A sin B.
- Trig equations: solve for the function value, then list all angles in the interval.
- cosec = 1/sin, sec = 1/cos, cot = 1/tan; 1 + tan²θ = sec²θ, 1 + cot²θ = cosec²θ.
- cos 2θ = cos²θ − sin²θ = 2cos²θ − 1 = 1 − 2sin²θ; sin 3θ = 3 sin θ − 4 sin³θ; cos 3θ = 4cos³θ − 3 cos θ.
- Products turn into sums (2 sin A cos B = sin(A + B) + sin(A − B), etc.) and sums into products.
- General solutions: sin x = sin α ⇒ x = nπ + (−1)ⁿα; cos x = cos α ⇒ x = 2nπ ± α; tan x = tan α ⇒ x = nπ + α.

---

## Answer Key
1. π/4, 7π/6, 11π/6.
2. 120°, 315°, 75°.
3. s = 8·3π/4 = 6π ≈ 18.85.
4. (a) 1/2 (b) −√2/2 (c) −√3 (d) −1/2.
5. (a) 1/2 (b) −1/2 (c) −1.
6. Hypotenuse 13: sin θ = 5/13, cos θ = 12/13, tan θ = 5/12.
7. cos² = 9/25, QIII → cos θ = −3/5; tan θ = (−4/5)/(−3/5) = 4/3.
8. (a) amplitude 2, period 2π/3, midline y = 1 (b) amplitude 4 (reflected), period 4π, midline y = 0.
9. cos x = √3/2 → x = π/6, 11π/6.
10. x = 3π/4, 7π/4.
11. h(45) = 30 − 25 cos(3π/2) = 30 − 0 = 30 ft. For 52.5: 25 cos = −22.5 → cos(πt/30) = −0.9 → πt/30 = π − 0.4510 = 2.6906 → t ≈ 25.7 s (first time).
12. d(2) = 7 − 3 cos(π/3) = 5.5 m. Period 2π/(π/6) = 12 h. Highest depth 10 m (at t = 6).
13. θ = 36° = π/5; s = 40·π/5 = 8π ≈ 25.1 cm.
14. y = 5 sin(x/2) − 2. Not unique: a shifted sine, or cosine with a phase shift, e.g. y = 5 cos(x/2 − π/2) − 2, gives the same curve.
15. tan x cos x = (sin x/cos x)·cos x = sin x. And sin²x/(1 − cos x) = (1 − cos²x)/(1 − cos x) = (1 − cos x)(1 + cos x)/(1 − cos x) = 1 + cos x (cos x ≠ 1).
16. sin(45° − 30°) = (√2/2)(√3/2) − (√2/2)(1/2) = (√6 − √2)/4 ≈ 0.2588.
17. (2 sin x − 1)(sin x + 1) = 0 → sin x = 1/2: π/6, 5π/6; sin x = −1: 3π/2.
18. Square: 1 + 2 sin θ cos θ = 1/4 → sin θ cos θ = −3/8.
19. cos θ = −4/5. sin 2θ = 2(3/5)(−4/5) = −24/25. cos 2θ = 16/25 − 9/25 = 7/25.
20. Six congruent triangles, each with area ½·1·1·sin 60° = √3/4. Total 6·√3/4 = 3√3/2 ≈ 2.598.
21. Periods 2π/3 and π; the least common multiple is 2π.
22. Divide by cos x: tan x = 1 → x = π/4, 5π/4. Geometrically, the points on the unit circle where x = y, along the line y = x.
23. cos θ = 12/13, sin θ = −5/13: cosec θ = −13/5, sec θ = 13/12, cot θ = −12/5.
24. sec x: domain x ≠ (2n + 1)π/2, range (−∞, −1] ∪ [1, ∞). cot x: domain x ≠ nπ, range all reals.
25. sin 105° = sin(60° + 45°) = (√6 + √2)/4; cos 15° = cos(45° − 30°) = (√6 + √2)/4; tan 75° = tan(45° + 30°) = (1 + 1/√3)/(1 − 1/√3) = (√3 + 1)/(√3 − 1) = **2 + √3**.
26. ω = 300·2π/60 = 10π rad/s; v = rω = 0.35·10π = 3.5π ≈ **11.0 m/s**.
27. cos 3θ = cos 2θ cos θ − sin 2θ sin θ = (2cos²θ − 1)cos θ − 2 sin²θ cos θ = 2cos³θ − cos θ − 2(1 − cos²θ)cos θ = 4cos³θ − 3cos θ.
28. 2 sin 5θ cos 3θ = sin 8θ + sin 2θ. cos 7x + cos 3x = 2 cos 5x cos 2x.
29. See Example 80.10d: multiply and divide by sin 20° and apply sin 2θ = 2 sin θ cos θ three times; result 1/8.
30. From Example 80.10b: sin(x/2) = 3/√10, cos(x/2) = −1/√10, tan(x/2) = −3.
31. x = nπ + (−1)ⁿ⁺¹π/3.
32. 3x = 2nπ ± x → x = nπ or x = nπ/2; together **x = nπ/2**.
33. sin 3x(2cos 2x + 1) = 0 → **x = nπ/3**.
34. tan x = ±1/√3 → **x = nπ ± π/6**.
35. tan(A + B) = (5/6)/(1 − 1/6) = 1 → A + B = **45°** (π/4).
36. 3 sin x + 4 cos x = 5 sin(x + φ) with tan φ = 4/3, so max **5**, min **−5**.
