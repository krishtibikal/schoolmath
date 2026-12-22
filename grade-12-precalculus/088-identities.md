# Chapter 88 — Trigonometric Identities and Equations
*Grade 12 Precalculus*

## Learning Goals
By the end of this chapter you will be able to:
- Convert between degrees and radians and use arc length l = rθ and sector area ½r²θ.
- Use the unit circle to find exact values of the six trigonometric functions of any angle, and use reduction rules.
- State the domain, range, period and graph of each trigonometric function, including amplitude and phase shift.
- Prove and apply the Pythagorean, reciprocal and quotient identities.
- Use the sum, difference, double-angle, triple-angle, half-angle, product-to-sum and sum-to-product formulas.
- Verify trigonometric identities with algebraic strategies and prove "prove that" statements.
- Solve trigonometric equations on an interval and write the **general solution**.
- Model periodic phenomena with sine and cosine.

## Vocabulary
**radian**, **arc length**, **sector**, **unit circle**, **reference angle**, **coterminal angles**, **period**, **amplitude**, **phase shift**, **identity**, **sinusoid**, **principal value**, **general solution**, **extraneous solution**, **double-angle formula**, **half-angle formula**, **product-to-sum formula**.

---

## 88.1 Measuring Angles: Degrees and Radians
One **radian** is the angle at the center of a circle that cuts off an arc equal in length to the radius. Since a full circle has arc length 2πr, a full turn is 2π radians.

**180° = π radians**, so 1° = π/180 rad and 1 rad = 180°/π ≈ 57.30°.

**Arc length and sector area.** For a circle of radius r and central angle θ **in radians**:
- arc length **l = rθ**;
- sector area **A = ½r²θ = ½ l r**.
These are just the fractions θ/2π of the circumference 2πr and the area πr².

**Example 88.1.** (a) 135° = 135 × π/180 = 3π/4 rad. (b) 5π/12 rad = 5 × 15° = 75°.

**Example 88.2.** A sector has radius 10 cm and central angle 135° = 3π/4.
l = 10 · 3π/4 = 7.5π ≈ **23.56 cm**; A = ½ · 100 · 3π/4 = 37.5π ≈ **117.81 cm²**.

**Example 88.3 (clock).** A minute hand 14 cm long moves for 20 minutes.

- It turns 20/60 of a full circle = 120° = 2π/3 rad.
- The tip travels l = 14 · 2π/3 = 28π/3 ≈ **29.32 cm**.

**Example 88.4 (pendulum).** A pendulum 75 cm long swings through 20° = π/9 rad. Its tip travels 75π/9 = 25π/3 ≈ **26.18 cm**.

---

## 88.2 The Unit Circle and the Six Functions
On the unit circle (radius 1, center at the origin), the point at angle θ (measured counterclockwise from the positive x-axis) is (cos θ, sin θ). Angles that differ by 2π are **coterminal** and have the same values.

![Unit circle](assets/ch088-unit-circle.svg)

The other functions are: tan θ = sin θ / cos θ, sec θ = 1/cos θ, csc θ = 1/sin θ, cot θ = cos θ / sin θ.

**Reference angles.** Every angle has a reference angle in [0, π/2] between its terminal side and the x-axis. Values equal those of the reference angle up to sign. Sign rule: **A**ll positive in QI, **S**ine in QII, **T**angent in QIII, **C**osine in QIV.

![Signs of the trigonometric functions](assets/ch088-astc.svg)

**Exact values to know by heart.**

| θ | 0 | π/6 (30°) | π/4 (45°) | π/3 (60°) | π/2 (90°) |
|---|---|---|---|---|---|
| sin θ | 0 | 1/2 | √2/2 | √3/2 | 1 |
| cos θ | 1 | √3/2 | √2/2 | 1/2 | 0 |
| tan θ | 0 | √3/3 | 1 | √3 | undefined |

Memory trick: sin of 0°, 30°, 45°, 60°, 90° is √0/2, √1/2, √2/2, √3/2, √4/2; cos is the same list backwards.

**Example 88.5.** Find sin(5π/6), cos(4π/3), tan(7π/4), sec(π/3), csc(−π/2).
- 5π/6 is in QII with reference π/6: sin = **1/2**.
- 4π/3 is in QIII with reference π/3: cos = **−1/2**.
- 7π/4 is in QIV: sin = −√2/2, cos = √2/2, so tan = **−1**.
- cos(π/3) = 1/2, so sec = **2**.
- sin(−π/2) = −1, so csc = **−1**.

### Reduction rules (functions of related angles)
For any θ:
- sin(−θ) = −sin θ, cos(−θ) = cos θ, tan(−θ) = −tan θ (sine and tangent are odd, cosine is even);
- sin(π − θ) = sin θ, cos(π − θ) = −cos θ;
- sin(π + θ) = −sin θ, cos(π + θ) = −cos θ, tan(π + θ) = tan θ;
- sin(π/2 − θ) = cos θ, cos(π/2 − θ) = sin θ (co-function identities);
- sin(π/2 + θ) = cos θ, cos(π/2 + θ) = −sin θ.

**Example 88.6.** sin 570° = sin(360° + 210°) = sin 210° = −1/2.

- cos(−300°) = cos 300° = cos 60° = 1/2.
- tan 225° = tan 45° = 1.
- sec 240° = 1/cos 240° = 1/(−1/2) = −2.

### Domains, ranges and periods
| Function | Domain | Range | Period |
|---|---|---|---|
| sin x | ℝ | [−1, 1] | 2π |
| cos x | ℝ | [−1, 1] | 2π |
| tan x | x ≠ π/2 + nπ | ℝ | π |
| cot x | x ≠ nπ | ℝ | π |
| sec x | x ≠ π/2 + nπ | (−∞, −1] ∪ [1, ∞) | 2π |
| csc x | x ≠ nπ | (−∞, −1] ∪ [1, ∞) | 2π |

### Graphs of sine and cosine
y = A sin(B(x − C)) + D has amplitude |A|, period 2π/|B|, phase shift C and midline y = D.

![Sine and cosine graphs](assets/ch088-graphs.svg)

**Example 88.7.** Graph y = 3 sin(2x − π/3) + 1.

- Factor: 3 sin(2(x − π/6)) + 1.
- Amplitude 3, period π, phase shift π/6 to the right, midline y = 1.
- One cycle begins at x = π/6 at the midline and rises to a maximum 4 at x = π/6 + π/4 = 5π/12.
- The range is [−2, 4].

![Phase shift and amplitude](assets/ch088-phase.svg)

---

## 88.3 Fundamental Identities
An **identity** is an equation true for every value for which both sides are defined.

**Pythagorean identity.** The point (cos θ, sin θ) lies on x² + y² = 1, so

**sin²θ + cos²θ = 1.**

Dividing by cos²θ gives **1 + tan²θ = sec²θ**; dividing by sin²θ gives **1 + cot²θ = csc²θ**.

![Pythagorean identity](assets/ch088-pythag.svg)

**Example 88.8.** If sin θ = 3/5 and θ is in QII, find cos θ and tan θ.
cos²θ = 1 − 9/25 = 16/25. In QII cosine is negative: cos θ = **−4/5**. tan θ = (3/5)/(−4/5) = **−3/4**.

**Example 88.9.** Given tan θ = −5/12 with θ in QIV, find sec θ and sin θ.
sec²θ = 1 + 25/144 = 169/144; in QIV cosine is positive so sec θ = **13/12**, cos θ = 12/13, sin θ = tan θ · cos θ = **−5/13**.

### Verifying identities
Work on **one side** (usually the more complicated), rewrite in sin and cos, combine fractions, factor, and use Pythagorean identities. Never "move terms across" the equals sign.

**Example 88.10.** Prove tan x + cot x = sec x csc x.
tan x + cot x = sin x/cos x + cos x/sin x = (sin²x + cos²x)/(sin x cos x) = 1/(sin x cos x) = (1/cos x)(1/sin x) = sec x csc x. ∎

**Example 88.11.** Simplify (1 − cos²x)/sin x = sin²x/sin x = **sin x**.

**Example 88.12.** Prove (1 − cos x)/sin x = sin x/(1 + cos x).
Multiply the left side top and bottom by (1 + cos x): (1 − cos²x)/[sin x (1 + cos x)] = sin²x/[sin x(1 + cos x)] = sin x/(1 + cos x). ∎ (This "multiply by the conjugate" idea is used constantly.)

**Example 88.13.** Prove sec θ − cos θ = sin θ tan θ.
sec θ − cos θ = 1/cos θ − cos θ = (1 − cos²θ)/cos θ = sin²θ/cos θ = sin θ · (sin θ/cos θ) = sin θ tan θ. ∎

**Example 88.14.** Prove (sin θ + csc θ)² + (cos θ + sec θ)² = 7 + tan²θ + cot²θ.
Expand: sin²θ + 2 + csc²θ + cos²θ + 2 + sec²θ = (sin²θ + cos²θ) + 4 + (1 + cot²θ) + (1 + tan²θ) = 1 + 4 + 2 + tan²θ + cot²θ = 7 + tan²θ + cot²θ. ∎

---

## 88.4 Sum and Difference Formulas
- sin(A ± B) = sin A cos B ± cos A sin B
- cos(A ± B) = cos A cos B ∓ sin A sin B
- tan(A ± B) = (tan A ± tan B)/(1 ∓ tan A tan B)

**Why cos(A − B) works.** Place points P = (cos A, sin A) and Q = (cos B, sin B) on the unit circle.

![The chord proof of cos(A − B)](assets/ch088-sumformula.svg)

The distance PQ² = (cos A − cos B)² + (sin A − sin B)² = 2 − 2(cos A cos B + sin A sin B). By the law of cosines (Chapter 90) with central angle A − B, PQ² = 2 − 2cos(A − B). Equating gives **cos(A − B) = cos A cos B + sin A sin B**.

**Deriving the rest.**
- Replace B by −B (cos is even, sin is odd): cos(A + B) = cos A cos B − sin A sin B.
- sin(A + B) = cos(π/2 − A − B) = cos((π/2 − A) − B) = cos(π/2 − A)cos B + sin(π/2 − A) sin B = **sin A cos B + cos A sin B**.
- Replace B by −B for sin(A − B).
- Divide sin(A + B) by cos(A + B) and divide top and bottom by cos A cos B for tan(A + B).

**Example 88.15.** cos 75° = cos(45° + 30°) = (√2/2)(√3/2) − (√2/2)(1/2) = **(√6 − √2)/4** ≈ 0.2588.

**Example 88.16.** sin A = 4/5, cos B = 5/13, with A, B in QI. Then cos A = 3/5, sin B = 12/13.
sin(A + B) = (4/5)(5/13) + (3/5)(12/13) = 56/65.
cos(A + B) = (3/5)(5/13) − (4/5)(12/13) = −33/65.

**Example 88.17.** Prove cos(x + y)cos(x − y) = cos²x − sin²y.
Left side = (cos x cos y − sin x sin y)(cos x cos y + sin x sin y) = cos²x cos²y − sin²x sin²y = cos²x(1 − sin²y) − (1 − cos²x) sin²y = cos²x − cos²x sin²y − sin²y + cos²x sin²y = cos²x − sin²y. ∎

### Product-to-sum and sum-to-product
Adding and subtracting the sum/difference formulas gives:
- sin A cos B = ½[sin(A + B) + sin(A − B)]
- cos A cos B = ½[cos(A − B) + cos(A + B)]
- sin A sin B = ½[cos(A − B) − cos(A + B)]

Setting C = A + B, D = A − B turns these around:
- sin C + sin D = 2 sin((C + D)/2) cos((C − D)/2)
- sin C − sin D = 2 cos((C + D)/2) sin((C − D)/2)
- cos C + cos D = 2 cos((C + D)/2) cos((C − D)/2)
- cos C − cos D = −2 sin((C + D)/2) sin((C − D)/2)

**Example 88.18.** sin 75° cos 15° = ½[sin 90° + sin 60°] = ½(1 + √3/2) = **(2 + √3)/4** ≈ 0.933.
sin 75° + sin 15° = 2 sin 45° cos 30° = 2(√2/2)(√3/2) = **√6/2** ≈ 1.225.

**Example 88.19.** Prove (sin 5x − sin 3x)/(cos 5x + cos 3x) = tan x.
Numerator: 2 cos 4x sin x. Denominator: 2 cos 4x cos x. The ratio is sin x/cos x = tan x. ∎

---

## 88.5 Double-, Triple- and Half-Angle Formulas
Setting B = A in the sum formulas:
- sin 2x = 2 sin x cos x
- cos 2x = cos²x − sin²x = 2cos²x − 1 = 1 − 2sin²x
- tan 2x = 2 tan x / (1 − tan²x)

Solving the cos 2x forms for the squares gives the **power-reducing / half-angle** formulas:
sin²x = (1 − cos 2x)/2, cos²x = (1 + cos 2x)/2, and sin(x/2) = ±√((1 − cos x)/2), cos(x/2) = ±√((1 + cos x)/2) (sign by quadrant of x/2); tan(x/2) = (1 − cos x)/sin x = sin x/(1 + cos x).

![Key identities](assets/ch088-cheat.svg)

**Triple angle** (from sin(2x + x) and cos(2x + x)):
- sin 3x = 3 sin x − 4 sin³x
- cos 3x = 4 cos³x − 3 cos x
- tan 3x = (3 tan x − tan³x)/(1 − 3 tan²x)

**Example 88.20.** For sin θ = 3/5 in QII (cos θ = −4/5): sin 2θ = 2(3/5)(−4/5) = **−24/25**; cos 2θ = 1 − 2(9/25) = **7/25**.

**Example 88.21.** cos 22.5° = √((1 + cos 45°)/2) = √((2 + √2)/4) = **√(2 + √2)/2** ≈ 0.9239 (positive: 22.5° is in QI).

**Example 88.22.** If tan x = 3/4 and π < x < 3π/2, find sin(x/2), cos(x/2), tan(x/2).
x is in QIII so sin x = −3/5, cos x = −4/5. Since π/2 < x/2 < 3π/4, x/2 is in QII.
sin(x/2) = √((1 + 4/5)/2) = √(9/10) = **3/√10**; cos(x/2) = −√((1 − 4/5)/2) = **−1/√10**; tan(x/2) = **−3**.
Check: tan x = 2(−3)/(1 − 9) = 3/4 ✓.

**Example 88.23.** Prove sin x sin(60° − x) sin(60° + x) = ¼ sin 3x.
sin(60° − x) sin(60° + x) = sin²60° − sin²x = ¾ − sin²x. So the product is sin x(¾ − sin²x) = ¼(3 sin x − 4 sin³x) = ¼ sin 3x. ∎

**Example 88.24.** Prove cos⁴x − sin⁴x = cos 2x.
cos⁴x − sin⁴x = (cos²x − sin²x)(cos²x + sin²x) = cos 2x · 1. ∎

---

## 88.6 Solving Trigonometric Equations
Strategy: isolate a trig function, solve for the angle using the unit circle, then add the period to list all solutions. Use identities or factoring when more than one function appears.

![Solving sin x = 1/2](assets/ch088-solve.svg)

**Example 88.25.** Solve 2 cos x + 1 = 0 on [0, 2π).

- cos x = −1/2 → x = **2π/3, 4π/3**.
- All real solutions: 2π/3 + 2πk, 4π/3 + 2πk.

**Example 88.26 (factoring).** Solve 2sin²x − sin x − 1 = 0.

- Let s = sin x: (2s + 1)(s − 1) = 0, so sin x = −1/2 or 1.
- On [0, 2π): **x = π/2, 7π/6, 11π/6**.

**Example 88.27 (identity substitution).** Solve cos 2x = cos x. Use cos 2x = 2cos²x − 1: 2c² − c − 1 = 0 → (2c + 1)(c − 1) = 0.

- c = 1 → x = 0.
- c = −1/2 → x = 2π/3, 4π/3. → x = 2π/3, 4π/3.
- Solutions: **0, 2π/3, 4π/3**.

**Example 88.28 (sin² to cos).** Solve 2cos²x + 3 sin x = 0.

- Write 2(1 − s²) + 3s = 0 → 2s² − 3s − 2 = 0 → (2s + 1)(s − 2) = 0.
- Reject s = 2 (impossible).
- Accept s = −1/2: **x = 7π/6, 11π/6**.

**Example 88.29 (sum to product).** Solve cos x + cos 3x = 0 on [0, 2π).

- 2 cos 2x cos x = 0.
- cos 2x = 0 → 2x = π/2 + kπ → x = π/4 + kπ/2: π/4, 3π/4, 5π/4, 7π/4.
- cos x = 0 → π/2, 3π/2.
- All six: **π/4, π/2, 3π/4, 5π/4, 3π/2, 7π/4**.

**Example 88.30 (a sin x + b cos x = c).** Solve √3 cos x + sin x = √2 on [0, 2π).

- Write the left side as R cos(x − α) with R = √(3 + 1) = 2 and tan α = 1/√3, so α = π/6: 2 cos(x − π/6) = √2 → cos(x − π/6) = √2/2 → x − π/6 = ±π/4 → **x = 5π/12 or 23π/12** (that is, −π/12 + 2π).

### General solutions
For integer n:
- sin x = sin α ⟺ **x = nπ + (−1)ⁿ α**
- cos x = cos α ⟺ **x = 2nπ ± α**
- tan x = tan α ⟺ **x = nπ + α**
In particular sin x = 0 ⟺ x = nπ; cos x = 0 ⟺ x = π/2 + nπ; tan x = 0 ⟺ x = nπ.

**Example 88.31.** General solution of sin x = −√3/2: α = −π/3, so x = nπ + (−1)ⁿ(−π/3).

- Within [0, 2π): n = 1 gives π + π/3 = 4π/3; n = 2 gives 2π − π/3 = 5π/3.

**Example 88.32.** General solution of 3 tan²x = 1. tan x = ±1/√3, so x = nπ ± π/6.

**Example 88.33.** Solve sin 2x = sin x. sin 2x − sin x = 0 → sin x (2 cos x − 1) = 0.

- Factor: sin x = 0 → x = nπ.
- Other factor: cos x = 1/2 → x = 2nπ ± π/3.
- On [0, 2π): **0, π/3, π, 5π/3**.

**Example 88.34 (tangent).** tan x = −1 repeats every π: x = 3π/4 + πk.

### Inverse trigonometric functions (preview)
Restricted domains make sine, cosine, tangent one-to-one: arcsin: [−1, 1] → [−π/2, π/2]; arccos: [−1, 1] → [0, π]; arctan: ℝ → (−π/2, π/2).
Examples: arcsin(−1/2) = −π/6; arccos(−√2/2) = 3π/4; arctan(√3) = π/3.
Careful: arcsin(sin x) = x only when x is in [−π/2, π/2]; for example arcsin(sin(5π/6)) = π/6. A full treatment, with graphs, identities and the tan⁻¹ sum formulas, is in **Chapter 89**.

---

## 88.7 Modeling with Sinusoids
**Example 88.35 (Ferris wheel).** A Ferris wheel's height (m) is h(t) = 10 − 8cos(πt/15), t in seconds (period 30 s; min 2 m at t = 0, max 18 m at t = 15). When is h = 14?

- Solve: cos(πt/15) = −1/2 → πt/15 = 2π/3 or 4π/3 → **t = 10 s and t = 20 s**.

![Ferris wheel height](assets/ch088-ferris.svg)

**Example 88.36 (tides).** The water depth at a harbor is d(t) = 5 + 2 sin(πt/6) meters, t in hours. A ship needs d ≥ 6.

- Solve: sin(πt/6) ≥ 1/2 → π/6 ≤ πt/6 ≤ 5π/6 → 1 ≤ t ≤ 5.
- Duration: the ship can enter for **4 hours** in each 12-hour cycle: from t = 1 to t = 5 (and again 13 to 17).

**Example 88.37 (maximum of a sum).** 3 sin x + 4 cos x = 5 sin(x + φ) with tan φ = 4/3, since √(3² + 4²) = 5.

- Maximum: **5**, reached where x + φ = π/2, i.e. x = arctan(3/4) ≈ 0.6435 rad.

---

## Common Mistakes
1. Treating sin(A + B) as sin A + sin B. It is not linear.
2. Writing sin²x as sin(x²) or forgetting that sin²x means (sin x)².
3. Losing solutions by dividing by a trig function (e.g. dividing by cos x removes the roots of cos x = 0). Factor instead.
4. Giving only the principal value when the question asks for all solutions, or forgetting that a general solution needs the integer n.
5. Not rejecting extraneous solutions after squaring both sides.
6. Using degree mode with radian values (and vice versa); using l = rθ with θ in degrees.
7. Choosing the wrong sign for a half-angle formula: decide the quadrant of x/2, not of x.
8. Proving an identity by "moving terms across" the equals sign or by assuming the result.

---

## Practice Sets

### Level A — Skills
1. Convert 225° and −150° to radians; convert 7π/6 and 5π/12 to degrees.
2. A sector has radius 6 cm and central angle 100°. Find its arc length and area. A circle's arc of length 11 cm subtends 2.2 rad at the center; find the radius.
3. Find exact values: sin(5π/6), cos(4π/3), tan(7π/4), sec(π/3), csc(−π/2).
4. Find sin 570°, cos(−300°), tan 225°, sec 240°, csc(11π/6).
5. Simplify: (a) sin x sec x (b) (1 − cos²x)/sin x (c) cos x tan x.
6. If sin θ = 3/5 and θ is in QII, find cos θ and tan θ. If tan θ = −5/12 in QIV, find sin θ and sec θ.
7. Find exact values of cos 75° and tan 75°.
8. If sin A = 4/5, cos B = 5/13 (A, B in QI), find sin(A + B) and cos(A + B).
9. If sin θ = 3/5 (θ in QII), find sin 2θ and cos 2θ.
10. Use a half-angle formula to find cos 22.5° exactly.
11. If tan x = 3/4 and π < x < 3π/2, find sin(x/2), cos(x/2) and tan(x/2).
12. Solve on [0, 2π): (a) sin x = √3/2 (b) 2 cos x + 1 = 0.
13. Give all real solutions of tan x = −1 and the general solution of sin x = −√3/2.
14. Evaluate arcsin(−1/2), arccos(−√2/2), arctan(√3).
15. State the amplitude, period, phase shift and range of y = 2 cos(3x − π) − 1.

### Level B — Applications
16. Prove (sin x + cos x)² = 1 + sin 2x.
17. Prove tan x + cot x = sec x csc x.
18. Prove (1 − cos x)/sin x = sin x/(1 + cos x) and sec θ − cos θ = sin θ tan θ.
19. Solve 2sin²x − sin x − 1 = 0 on [0, 2π).
20. Solve cos 2x = cos x on [0, 2π), and sin 2x = sin x on [0, 2π).
21. A Ferris wheel has height h(t) = 10 − 8cos(πt/15). Find the minimum and maximum heights and the times in [0, 30) when h = 14.
22. AC voltage is V = 170 sin(120πt) volts. Find the first time t > 0 at which V = 85.
23. A ball launched at 20 m/s travels range R = (v² sin 2θ)/g with g = 10 m/s². For what angles θ in (0°, 90°) is R = 20 m?
24. Evaluate sin 75° cos 15° and sin 75° + sin 15° using product/sum formulas.
25. A harbor's depth is d(t) = 5 + 2 sin(πt/6) m. For how many hours in each 12-hour cycle is d ≥ 6?
26. A pendulum 75 cm long swings through 20°. How far does its tip travel in one swing?

### Level C — Challenge / HOTS
27. Prove sin 3x = 3 sin x − 4 sin³x.
28. Solve sin x + cos x = 1 on [0, 2π).
29. Derive tan(A + B) = (tan A + tan B)/(1 − tan A tan B) from the sine and cosine sum formulas.
30. Solve 2sin²x = 3cos x on [0, 2π).
31. Prove sin x sin(60° − x) sin(60° + x) = ¼ sin 3x.
32. Prove (sin 5x − sin 3x)/(cos 5x + cos 3x) = tan x.
33. Prove cos²x + cos²(x + 2π/3) + cos²(x − 2π/3) = 3/2 for all x.
34. If A + B + C = π, prove tan A + tan B + tan C = tan A tan B tan C.
35. Solve √3 cos x + sin x = √2 on [0, 2π) and find the maximum value of 3 sin x + 4 cos x with the x at which it occurs.
36. Prove cos(x + y)cos(x − y) = cos²x − sin²y and use it (with x = 45°, y = 30°) to evaluate cos 75° cos 15°.

---

## Chapter Summary
- l = rθ and A = ½r²θ with θ in radians; 180° = π rad.
- (cos θ, sin θ) is the point on the unit circle; reference angles and ASTC give signs; reduction rules handle −θ, π ± θ, π/2 ± θ.
- sin²θ + cos²θ = 1, 1 + tan²θ = sec²θ, 1 + cot²θ = csc²θ.
- Sum/difference, double/triple-angle, half-angle, product-to-sum and sum-to-product formulas.
- Prove identities by working on one side.
- Solve equations on a period, then add 2πk (or πk for tangent); general solutions: x = nπ + (−1)ⁿα, 2nπ ± α, nπ + α; factor rather than divide; check for extraneous roots.
- Inverse trig functions have restricted ranges (see Chapter 89).

---

## Answer Key
1. 225° = 5π/4; −150° = −5π/6; 7π/6 = 210°; 5π/12 = 75°.
2. 100° = 5π/9; l = 6 · 5π/9 = 10π/3 ≈ 10.47 cm; A = ½ · 36 · 5π/9 = 10π ≈ 31.42 cm². r = l/θ = 11/2.2 = 5 cm.
3. 1/2; −1/2; −1; 2; −1.
4. −1/2; 1/2; 1; −2; −2.
5. (a) tan x (b) sin x (c) sin x.
6. cos θ = −4/5, tan θ = −3/4; sin θ = −5/13, sec θ = 13/12.
7. cos 75° = (√6 − √2)/4; tan 75° = tan(45° + 30°) = (1 + 1/√3)/(1 − 1/√3) = 2 + √3.
8. sin(A + B) = 56/65; cos(A + B) = −33/65.
9. sin 2θ = −24/25; cos 2θ = 7/25.
10. cos 22.5° = √(2 + √2)/2 ≈ 0.9239.
11. sin(x/2) = 3/√10, cos(x/2) = −1/√10, tan(x/2) = −3.
12. (a) π/3, 2π/3 (b) 2π/3, 4π/3.
13. x = 3π/4 + πk. sin x = −√3/2: x = nπ + (−1)ⁿ(−π/3), i.e. 4π/3 + 2πk or 5π/3 + 2πk.
14. −π/6; 3π/4; π/3.
15. Amplitude 2; period 2π/3; y = 2cos(3(x − π/3)) − 1 so phase shift π/3 right; range [−3, 1].
16. (sin x + cos x)² = sin²x + 2 sin x cos x + cos²x = 1 + sin 2x. ∎
17. See Example 88.10. ∎
18. Multiply by (1 + cos x) (Example 88.12); and sec θ − cos θ = (1 − cos²θ)/cos θ = sin θ tan θ. ∎
19. x = π/2, 7π/6, 11π/6.
20. cos 2x = cos x: 0, 2π/3, 4π/3. sin 2x = sin x: 0, π/3, π, 5π/3.
21. Minimum 2 m, maximum 18 m; h = 14 at t = 10 s and t = 20 s.
22. sin(120πt) = 1/2 → 120πt = π/6 → t = 1/720 s ≈ 0.0014 s.
23. 40 sin 2θ = 20 → sin 2θ = 1/2 → 2θ = 30° or 150° → θ = 15° or 75°.
24. (2 + √3)/4 ≈ 0.933; √6/2 ≈ 1.225.
25. 4 hours (t from 1 to 5 and 13 to 17).
26. 25π/3 ≈ 26.18 cm.
27. sin 3x = sin(2x + x) = 2 sin x cos²x + (1 − 2sin²x) sin x = 2s(1 − s²) + s − 2s³ = 3s − 4s³ with s = sin x. ∎
28. Write as √2 sin(x + π/4) = 1 → x + π/4 = π/4 or 3π/4 → x = 0, π/2.
29. tan(A + B) = (sin A cos B + cos A sin B)/(cos A cos B − sin A sin B); divide numerator and denominator by cos A cos B. ∎
30. 2(1 − c²) = 3c → 2c² + 3c − 2 = 0 → (2c − 1)(c + 2) = 0. c = 1/2 (c = −2 is impossible) → x = π/3, 5π/3.
31. See Example 88.23. ∎
32. See Example 88.19. ∎
33. Use cos²θ = (1 + cos 2θ)/2. The sum equals 3/2 + ½[cos 2x + cos(2x + 4π/3) + cos(2x − 4π/3)]; three cosines 120° apart sum to zero (cos 2x + 2 cos 2x cos(4π/3) = cos 2x − cos 2x = 0). ∎
34. tan C = −tan(A + B) = −(tan A + tan B)/(1 − tan A tan B). Multiply out: tan C − tan A tan B tan C = −tan A − tan B, which rearranges to the claim. ∎
35. x = 5π/12 or 23π/12; the maximum of 3 sin x + 4 cos x is 5, attained at x = arctan(3/4) ≈ 0.6435 rad (+ 2πk).
36. LHS = (cos x cos y − sin x sin y)(cos x cos y + sin x sin y) = cos²x − sin²y (Example 88.17). With x = 45°, y = 30°: cos 75° cos 15° = cos²45° − sin²30° = 1/2 − 1/4 = 1/4. (Check: 0.2588 × 0.9659 = 0.25.)
