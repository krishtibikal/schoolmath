# Chapter 89 — Inverse Trigonometric Functions
*Grade 12 Precalculus*

## Learning Goals
By the end of this chapter you will be able to:
- Explain why sine, cosine, tangent and the other trig functions need restricted domains to have inverses, and state the **principal value branch** of each inverse.
- Evaluate inverse trig expressions exactly and sketch the graphs of all six inverse functions.
- Use the properties: f(f⁻¹(x)) = x, f⁻¹(f(x)) = x on the principal branch only, sin⁻¹(−x) = −sin⁻¹x, sin⁻¹x + cos⁻¹x = π/2, and their companions.
- Evaluate composites such as sin⁻¹(sin x), cos(sin⁻¹x) and tan(2 tan⁻¹x) with and without a calculator.
- Simplify expressions using the substitution x = tan θ, x = sin θ, x = cos 2θ and the formulas for 2 tan⁻¹x and 2 sin⁻¹x.
- Apply the tan⁻¹x ± tan⁻¹y formulas correctly, including the xy > 1 caveat.
- Prove inverse trig identities and solve inverse trig equations, rejecting extraneous solutions.

## Vocabulary
**inverse trigonometric function**, **arcsine / sin⁻¹**, **principal value branch**, **principal value**, **domain restriction**, **range**, **composite**, **identity**, **extraneous solution**.

---

## 89.1 Why We Need Restricted Domains
A function has an inverse only if it is **one-one and onto** (Chapter 87). But sin x repeats every 2π, so sin x = 1/2 has infinitely many solutions (π/6, 5π/6, π/6 + 2π, …). To define an inverse we **restrict** the domain to an interval on which the function is one-one and still takes every value in its range. Any such interval is a **branch**; the convention (almost every textbook) chooses the one nearest the origin, the **principal value branch**.

| Function | Principal branch (restricted domain of the trig function) | Inverse | Domain of inverse | Range of inverse (principal values) |
|---|---|---|---|---|
| sin | [−π/2, π/2] | sin⁻¹ (arcsin) | [−1, 1] | [−π/2, π/2] |
| cos | [0, π] | cos⁻¹ (arccos) | [−1, 1] | [0, π] |
| tan | (−π/2, π/2) | tan⁻¹ (arctan) | ℝ | (−π/2, π/2) |
| cot | (0, π) | cot⁻¹ (arccot) | ℝ | (0, π) |
| sec | [0, π] − {π/2} | sec⁻¹ (arcsec) | ℝ − (−1, 1), i.e. |x| ≥ 1 | [0, π] − {π/2} |
| csc | [−π/2, π/2] − {0} | csc⁻¹ (arccsc) | |x| ≥ 1 | [−π/2, π/2] − {0} |

**Notation warning.** sin⁻¹x means "the angle whose sine is x", **not** 1/sin x = (sin x)⁻¹ = csc x. Write (sin x)⁻¹ or csc x for the reciprocal.

**Meaning.** y = sin⁻¹x ⟺ sin y = x **and** y ∈ [−π/2, π/2]. The answer to "what is sin⁻¹ of …" is always an angle, always in the range above.

---

## 89.2 The Graphs
Since the graph of f⁻¹ is the mirror image of the graph of f in the line y = x, we obtain the inverse graphs by reflecting the restricted trig graphs.

### sin⁻¹ x
![Graph of sin⁻¹ x](assets/ch089-arcsin.svg)

Domain [−1, 1], range [−π/2, π/2]. It is increasing, odd (sin⁻¹(−x) = −sin⁻¹x), with sin⁻¹0 = 0, sin⁻¹1 = π/2, sin⁻¹(−1) = −π/2.

### cos⁻¹ x
![Graph of cos⁻¹ x](assets/ch089-arccos.svg)

Domain [−1, 1], range [0, π]. It is decreasing, **not** odd: cos⁻¹(−x) = π − cos⁻¹x; cos⁻¹1 = 0, cos⁻¹0 = π/2, cos⁻¹(−1) = π.

### tan⁻¹ x
![Graph of tan⁻¹ x](assets/ch089-arctan.svg)

Domain ℝ, range (−π/2, π/2). Increasing and odd, with horizontal asymptotes y = ±π/2: lim x→∞ tan⁻¹x = π/2.

### cot⁻¹, sec⁻¹ and csc⁻¹
![The other three inverse functions](assets/ch089-others.svg)

- cot⁻¹x: domain ℝ, range (0, π), decreasing, asymptotes y = 0 and y = π, with cot⁻¹0 = π/2.
- sec⁻¹x: |x| ≥ 1, range [0, π] − {π/2}; sec⁻¹1 = 0, sec⁻¹(−1) = π.
- csc⁻¹x: |x| ≥ 1, range [−π/2, π/2] − {0}; csc⁻¹1 = π/2, csc⁻¹(−1) = −π/2.
Because sec y = 1/cos y: **sec⁻¹x = cos⁻¹(1/x)**, **csc⁻¹x = sin⁻¹(1/x)**, and **cot⁻¹x = π/2 − tan⁻¹x** (for all real x, with range (0, π)). (Some textbooks define cot⁻¹ with a different branch; this book uses the (0, π) branch.)

---

## 89.3 Evaluating Inverse Trig Functions
**Procedure.** To evaluate f⁻¹(x): find the angle in the principal range whose function value is x.

**Example 89.1.** sin⁻¹(√3/2) = **π/3** (sin π/3 = √3/2, and π/3 ∈ [−π/2, π/2]).

- Check: sin⁻¹(−1/2) = **−π/6** (not 7π/6 or 11π/6: those are outside the range).

**Example 89.2.** cos⁻¹(1/2) = π/3. cos⁻¹(−1/2) = **2π/3** (in [0, π], not −π/3). cos⁻¹(−√2/2) = 3π/4.

**Example 89.3.** tan⁻¹(1) = π/4; tan⁻¹(−1) = **−π/4**; tan⁻¹(√3) = π/3; tan⁻¹(−1/√3) = −π/6.

**Example 89.4.** cot⁻¹(1) = π/4; cot⁻¹(−1) = 3π/4 (range (0, π)); cot⁻¹(0) = π/2.

**Example 89.5.** sec⁻¹(2) = cos⁻¹(1/2) = π/3; sec⁻¹(−2) = cos⁻¹(−1/2) = 2π/3; csc⁻¹(√2) = sin⁻¹(1/√2) = π/4; csc⁻¹(−√2) = −π/4; csc⁻¹(−2) = −π/6.

**Example 89.6 (undefined).** sin⁻¹(2) and cos⁻¹(−3/2) are undefined (outside [−1, 1]); sec⁻¹(1/2) is undefined (inside (−1, 1)).

**Example 89.7 (degrees).** Principal values of cos⁻¹(−1/2) and tan⁻¹(−1) are 120° and −45°.

**Example 89.8.** Find the domain of f(x) = sin⁻¹(2x − 1). Need −1 ≤ 2x − 1 ≤ 1 ⇒ 0 ≤ x ≤ 1: domain **[0, 1]**.

---

## 89.4 Composites: f(f⁻¹(x)) and f⁻¹(f(x))
Two rules, one trap:
1. **sin(sin⁻¹x) = x for every x in [−1, 1]** (and similarly cos(cos⁻¹x) = x on [−1, 1]; tan(tan⁻¹x) = x for all real x).
2. **sin⁻¹(sin x) = x only when x ∈ [−π/2, π/2]** (similarly cos⁻¹(cos x) = x only for x ∈ [0, π]; tan⁻¹(tan x) = x only for x ∈ (−π/2, π/2)). For any other x, first reduce to an angle in the principal range with the same sine (or cosine, tangent).

![The composite sin⁻¹(sin x) is a zigzag, sin(sin⁻¹ x) is a segment](assets/ch089-composites.svg)

**Example 89.9.** sin⁻¹(sin(π/3)) = π/3 (in range). sin⁻¹(sin(2π/3)): sin(2π/3) = sin(π/3), so the answer is **π/3**. 

**Example 89.10.** cos⁻¹(cos(7π/6)): cos(7π/6) = −√3/2 = cos(5π/6) and 5π/6 ∈ [0, π], so the answer is **5π/6**.

**Example 89.11.** tan⁻¹(tan(3π/4)) = tan⁻¹(−1) = **−π/4**.

**Example 89.12.** sin⁻¹(sin 4):

- Range: 4 rad ≈ 229° is outside [−π/2, π/2]; sin 4 = sin(π − 4) and π − 4 ≈ −0.858 ∈ [−π/2, π/2], so the answer is **π − 4 ≈ −0.858**.

**Example 89.13.** sin(sin⁻¹(3/5)) = 3/5.

- Also sin(cos⁻¹(3/5)): let θ = cos⁻¹(3/5), θ ∈ [0, π], cos θ = 3/5 so sin θ = +√(1 − 9/25) = **4/5** (positive since θ ∈ [0, π]).

**Example 89.14 (triangle method).** tan(sin⁻¹(5/13)).

- Let θ = sin⁻¹(5/13): draw a right triangle with opposite 5, hypotenuse 13, adjacent 12.
- tan θ = **5/12**.
- Note: for a negative argument remember the range: sin⁻¹(−5/13) lies in QIV, so cos is still positive and tan(sin⁻¹(−5/13)) = −5/12.

**Example 89.15.** cos(tan⁻¹(3/4)) = **4/5** (3-4-5 triangle). cos(2 tan⁻¹(3/4)) = (1 − 9/16)/(1 + 9/16) = **7/25**.

**Example 89.16.** sin(2 sin⁻¹(3/5)) = 2 · (3/5)(4/5) = **24/25**.

**Example 89.17.** sin(tan⁻¹3 + tan⁻¹2): tan⁻¹3 + tan⁻¹2 = 3π/4 (see 103.7), and sin(3π/4) = **√2/2**.

- (Check with the sum formula: sin(A + B) = (3/√10)(1/√5) + (1/√10)(2/√5) = 5/√50 = √2/2 ✓.)

**Example 89.18.** Find sin(tan⁻¹x + cot⁻¹x). Because tan⁻¹x + cot⁻¹x = π/2 (next section), sin(π/2) = **1**.

---

## 89.5 Properties and Identities
**Property 1 (negatives).** For x in the domain:
- sin⁻¹(−x) = −sin⁻¹x; tan⁻¹(−x) = −tan⁻¹x; csc⁻¹(−x) = −csc⁻¹x (odd functions);
- cos⁻¹(−x) = π − cos⁻¹x; sec⁻¹(−x) = π − sec⁻¹x; cot⁻¹(−x) = π − cot⁻¹x.

*Proof of cos⁻¹(−x) = π − cos⁻¹x.* Let θ = cos⁻¹x ∈ [0, π]. Then cos(π − θ) = −cos θ = −x and π − θ ∈ [0, π], so cos⁻¹(−x) = π − θ. ∎

**Property 2 (reciprocals).** For |x| ≥ 1: sin⁻¹(1/x) = csc⁻¹x; cos⁻¹(1/x) = sec⁻¹x; for x > 0, tan⁻¹(1/x) = cot⁻¹x (for x < 0, tan⁻¹(1/x) = cot⁻¹x − π).

**Property 3 (complementary angles).**
- **sin⁻¹x + cos⁻¹x = π/2** for x ∈ [−1, 1];
- **tan⁻¹x + cot⁻¹x = π/2** for x ∈ ℝ;
- **sec⁻¹x + csc⁻¹x = π/2** for |x| ≥ 1.

![sin⁻¹x + cos⁻¹x = π/2 in a right triangle](assets/ch089-complement.svg)

*Proof of the first.* Let θ = sin⁻¹x, so x = sin θ with θ ∈ [−π/2, π/2]. Then x = cos(π/2 − θ), and π/2 − θ ∈ [0, π], the principal range of cos⁻¹, so cos⁻¹x = π/2 − θ. ∎ (For 0 < x < 1 this is the statement that the two acute angles of a right triangle sum to 90°.)

**Property 4 (conversions between forms).** For 0 ≤ x < 1, with θ = sin⁻¹x (so the triangle has opposite x, hypotenuse 1, adjacent √(1 − x²)):
sin⁻¹x = cos⁻¹√(1 − x²) = tan⁻¹(x/√(1 − x²)).
Similarly tan⁻¹x = sin⁻¹(x/√(1 + x²)) = cos⁻¹(1/√(1 + x²)) for x ≥ 0.

**Example 89.19.** sin⁻¹(1/2) + cos⁻¹(1/2) = π/6 + π/3 = π/2 ✓. Evaluate sin⁻¹(0.8) + cos⁻¹(0.8) = π/2 ≈ 1.5708 without computing either.

**Example 89.20.** cos⁻¹(−1/2) = π − cos⁻¹(1/2) = π − π/3 = 2π/3 ✓.

**Example 89.21.** Prove that sin⁻¹(3/5) + sin⁻¹(5/13) = sin⁻¹(56/65).

- Let A = sin⁻¹(3/5), B = sin⁻¹(5/13): cos A = 4/5, cos B = 12/13.
- sin(A + B) = (3/5)(12/13) + (4/5)(5/13) = 56/65, and A + B ≈ 36.87° + 22.62° = 59.49° ∈ [−90°, 90°], so A + B = sin⁻¹(56/65).
- The range check is essential.

---

## 89.6 Double-Angle Forms and the tan⁻¹ Sum Formulas

### Formulas for 2 tan⁻¹ x
Put x = tan θ with θ ∈ (−π/2, π/2); then 2θ = 2 tan⁻¹x, and
- sin 2θ = 2x/(1 + x²),
- cos 2θ = (1 − x²)/(1 + x²),
- tan 2θ = 2x/(1 − x²).
Therefore, **on the right ranges**:
- **2 tan⁻¹x = sin⁻¹(2x/(1 + x²))** for |x| ≤ 1;
- **2 tan⁻¹x = cos⁻¹((1 − x²)/(1 + x²))** for x ≥ 0;
- **2 tan⁻¹x = tan⁻¹(2x/(1 − x²))** for |x| < 1.
Outside these ranges the left side is out of the principal range of the right-hand function and a correction like π − (…) is needed (for x > 1: 2 tan⁻¹x = π − sin⁻¹(2x/(1 + x²)) = π + tan⁻¹(2x/(1 − x²))).

**Example 89.22.** x = 0.3: 2 tan⁻¹0.3 = 0.5829 = sin⁻¹(0.6/1.09) = cos⁻¹(0.91/1.09) = tan⁻¹(0.6/0.91) ✓ (all 0.5829).

- For x = 2 (> 1): 2 tan⁻¹2 = 2.2143 = π − sin⁻¹(4/5) (not sin⁻¹(4/5) = 0.9273).

### Formulas for 2 sin⁻¹ x
With x = sin θ, 2θ has sin 2θ = 2x√(1 − x²), so **2 sin⁻¹x = sin⁻¹(2x√(1 − x²))** for |x| ≤ 1/√2 (then 2θ ∈ [−π/2, π/2]); for 1/√2 ≤ x ≤ 1 use π − sin⁻¹(2x√(1 − x²)). Similarly **3 sin⁻¹x = sin⁻¹(3x − 4x³)** for |x| ≤ 1/2 and **2 cos⁻¹x = cos⁻¹(2x² − 1)** for x ∈ [0, 1].

**Example 89.23.** 2 sin⁻¹(1/2) = π/3 = sin⁻¹(2 · ½ · √3/2) = sin⁻¹(√3/2) ✓ (valid since 1/2 ≤ 1/√2).

### The sum and difference formulas
**tan⁻¹x + tan⁻¹y = tan⁻¹((x + y)/(1 − xy))** when xy < 1;
**= π + tan⁻¹((x + y)/(1 − xy))** when xy > 1 and x, y > 0;
**= −π + tan⁻¹((x + y)/(1 − xy))** when xy > 1 and x, y < 0.
**tan⁻¹x − tan⁻¹y = tan⁻¹((x − y)/(1 + xy))** when xy > −1.

*Why the caveat?* tan(A + B) = (x + y)/(1 − xy) only fixes A + B modulo π. The sum A + B lies in (−π, π), whereas tan⁻¹ returns values in (−π/2, π/2); the sum leaves that interval exactly when xy > 1.

![tan⁻¹x + tan⁻¹y: the xy < 1 and xy > 1 cases](assets/ch089-arctansum.svg)

**Example 89.24.** tan⁻¹(1/2) + tan⁻¹(1/3): xy = 1/6 < 1, so = tan⁻¹((5/6)/(5/6)) = tan⁻¹1 = **π/4**.

**Example 89.25.** tan⁻¹2 + tan⁻¹3: xy = 6 > 1 with x, y > 0, so = π + tan⁻¹(5/(1 − 6)) = π + tan⁻¹(−1) = π − π/4 = **3π/4**.

- (Using the first formula blindly would give −π/4: wrong, since both angles are positive.)

**Example 89.26.** tan⁻¹(1/4) + tan⁻¹(2/9) = tan⁻¹((1/4 + 2/9)/(1 − 2/36)) = tan⁻¹((17/36)/(34/36)) = tan⁻¹(1/2) ≈ 0.4636.

**Example 89.27.** Prove 2 tan⁻¹(1/3) + tan⁻¹(1/7) = π/4.

- Double: 2 tan⁻¹(1/3) = tan⁻¹((2/3)/(1 − 1/9)) = tan⁻¹(3/4).
- Add: tan⁻¹(3/4) + tan⁻¹(1/7) = tan⁻¹((3/4 + 1/7)/(1 − 3/28)) = tan⁻¹((25/28)/(25/28)) = tan⁻¹1 = π/4. ∎

**Example 89.28 (Machin-type).** 4 tan⁻¹(1/5) − tan⁻¹(1/239) = π/4 (used historically to compute π; check numerically: 4(0.19740) − 0.0041841 = 0.785398 ✓).

**Example 89.29.** tan⁻¹(1/2) + tan⁻¹(1/5) + tan⁻¹(1/8) = π/4:

- Check: tan⁻¹(1/2) + tan⁻¹(1/5) = tan⁻¹((7/10)/(9/10)) = tan⁻¹(7/9).
- Add: tan⁻¹(7/9) + tan⁻¹(1/8) = tan⁻¹((65/72)/(65/72)) = tan⁻¹1 = π/4 ✓.

---

## 89.7 Simplification Problems
**The standard substitutions.** x = tan θ for √(1 + x²); x = sin θ for √(1 − x²); x = cos θ for √(1 − x²) when the cos⁻¹ form is natural; x = a tan θ for √(a² + x²); x = a sin θ for √(a² − x²); and x = cos 2θ for expressions like √((1 − x)/(1 + x)) or √(1 + x), √(1 − x). Always track the interval of θ so that the final inverse has the right branch.

**Example 89.30.** Simplify tan⁻¹(x/√(a² − x²)), |x| < a. Put x = a sin θ, θ ∈ (−π/2, π/2): √(a² − x²) = a cos θ (positive), so the argument is tan θ and the expression equals θ = **sin⁻¹(x/a)**.

- (Numerically a = 2, x = 0.6: 0.3047 ✓.)

**Example 89.31.** Simplify tan⁻¹((√(1 + x²) − 1)/x), x ≠ 0.

- Put x = tan θ, θ ∈ (−π/2, π/2) − {0}: (sec θ − 1)/tan θ = (1 − cos θ)/sin θ = tan(θ/2).
- So the expression equals θ/2 = **½ tan⁻¹x**.
- (Check x = 0.7: 0.30536 = ½(0.61073) ✓.)

**Example 89.32.** Simplify cos⁻¹((1 − x²)/(1 + x²)).

- With x = tan θ, the argument is cos 2θ.
- For x ≥ 0, 2θ ∈ [0, π), so the result is **2 tan⁻¹x**.
- For x < 0, 2θ ∈ (−π, 0) is outside [0, π] and the result is **−2 tan⁻¹x**.

**Example 89.33.** Simplify tan⁻¹(√(1 − cos x)/√(1 + cos x)), 0 < x < π.

- Since (1 − cos x)/(1 + cos x) = tan²(x/2) and tan(x/2) > 0, the expression is tan⁻¹(tan(x/2)) = **x/2** (since 0 < x/2 < π/2).

**Example 89.34.** Simplify cot⁻¹[(√(1 + sin x) + √(1 − sin x))/(√(1 + sin x) − √(1 − sin x))], 0 < x < π/4.

- Write 1 ± sin x = (cos(x/2) ± sin(x/2))².
- For 0 < x < π/4 both cos(x/2) ± sin(x/2) are positive, so the fraction is [2 cos(x/2)]/[2 sin(x/2)] = cot(x/2).
- The result is cot⁻¹(cot(x/2)) = **x/2** (x/2 ∈ (0, π/2) ⊂ (0, π)).

**Example 89.35.** Simplify tan⁻¹((cos x − sin x)/(cos x + sin x)), −π/4 < x < 3π/4:

- Divide top and bottom by cos x (when cos x ≠ 0): tan⁻¹((1 − tan x)/(1 + tan x)) = tan⁻¹(tan(π/4 − x)) = **π/4 − x** (valid because π/4 − x ∈ (−π/2, π/2) for −π/4 < x < 3π/4).

**Example 89.36.** Simplify sin⁻¹(2x√(1 − x²)) for 1/√2 < x < 1.

- With x = sin θ, θ ∈ (π/4, π/2): 2θ ∈ (π/2, π) is outside the principal range, so sin⁻¹(sin 2θ) = π − 2θ: result **π − 2 sin⁻¹x**.

**Example 89.37.** Show that tan⁻¹ x + tan⁻¹(1/x) = π/2 for x > 0 and −π/2 for x < 0. (For x > 0, tan⁻¹(1/x) = cot⁻¹x; add and use Property 3.)

**Example 89.38.** Evaluate sin⁻¹(sin(5π/6)) + cos⁻¹(cos(5π/6)) = π/6 + 5π/6 = **π**.

---

## 89.8 Solving Inverse Trigonometric Equations
Strategy: apply a trig function to both sides or combine inverses with the sum formulas, solve, and **check every solution** in the original equation (extraneous roots arise from range restrictions).

**Example 89.39.** Solve tan⁻¹2x + tan⁻¹3x = π/4.

- Take tan: (2x + 3x)/(1 − 6x²) = 1 ⇒ 6x² + 5x − 1 = 0 ⇒ (6x − 1)(x + 1) = 0 ⇒ x = 1/6 or x = −1.
- Reject x = −1: 6x² = 6 > 1 and x < 0, so the sum is −π + tan⁻¹(1) = −3π/4, which is not π/4.
- **Answer: x = 1/6** (check: tan⁻¹(1/3) + tan⁻¹(1/2) = π/4 ✓).

**Example 89.40.** Solve sin⁻¹x + sin⁻¹(1 − x) = cos⁻¹x.

- Use cos⁻¹x = π/2 − sin⁻¹x: the equation becomes sin⁻¹(1 − x) = cos⁻¹x − sin⁻¹x = π/2 − 2 sin⁻¹x.
- Take sines: 1 − x = cos(2 sin⁻¹x) = 1 − 2x² ⇒ 2x² − x = 0 ⇒ x = 0 or x = 1/2.
- Check x = 0: 0 + π/2 = π/2 = cos⁻¹0 ✓.
- Check x = 1/2: π/6 + π/6 = π/3 = cos⁻¹(1/2) ✓.
- **x = 0 or 1/2.**

**Example 89.41.** Solve tan⁻¹((x − 1)/(x − 2)) + tan⁻¹((x + 1)/(x + 2)) = π/4.

- By the sum formula (checking xy < 1): [(x−1)(x+2) + (x+1)(x−2)]/[(x−2)(x+2) − (x−1)(x+1)] = (2x² − 4)/(−3) = 1 ⇒ 2x² − 4 = −3 ⇒ x² = 1/2 ⇒ **x = ±1/√2**; both check numerically (sum = 0.7854).

**Example 89.42.** Solve 2 tan⁻¹(cos x) = tan⁻¹(2 csc x).

- Using 2 tan⁻¹u = tan⁻¹(2u/(1 − u²)): 2cos x/(1 − cos²x) = 2/sin x ⇒ 2cos x/sin²x = 2/sin x ⇒ cos x = sin x ⇒ **x = π/4** (check: 2 tan⁻¹(0.7071) = 1.2310 = tan⁻¹(2.828) ✓, and 1.2310 < π/2).

**Example 89.43.** Solve sin⁻¹x = 2 cos⁻¹x. Let c = cos⁻¹x, then sin⁻¹x = π/2 − c = 2c ⇒ c = π/6 ⇒ x = cos(π/6) = **√3/2**.

**Example 89.44.** Solve 3 sin⁻¹((2x)/(1 + x²)) − 4 cos⁻¹((1 − x²)/(1 + x²)) + 2 tan⁻¹((2x)/(1 − x²)) = π/3 for 0 ≤ x < 1.

- Simplify each term: 2 tan⁻¹x on all three (by 103.6), so (3 − 4 + 2)(2 tan⁻¹x) = 2 tan⁻¹x = π/3 ⇒ tan⁻¹x = π/6 ⇒ **x = 1/√3**.

---

## Common Mistakes
1. Writing sin⁻¹x = 1/sin x. It is the angle whose sine is x.
2. Giving an answer outside the principal range: sin⁻¹(−1/2) = −π/6, not 11π/6; cos⁻¹(−1/2) = 2π/3, not 4π/3 or −2π/3.
3. Assuming sin⁻¹(sin x) = x for every x (true only on [−π/2, π/2]).
4. Using tan⁻¹x + tan⁻¹y = tan⁻¹((x + y)/(1 − xy)) when xy > 1 (a ±π correction is needed).
5. Assuming cos⁻¹(−x) = −cos⁻¹x (the correct rule is π − cos⁻¹x).
6. Forgetting to check solutions of inverse trig equations (extraneous roots) and to confirm that the final angle is in the correct branch.
7. Taking √(1 − x²) with the wrong sign: in the range of sin⁻¹ and tan⁻¹, cos is ≥ 0; in the range of cos⁻¹, sin is ≥ 0.
8. Using 2 tan⁻¹x = sin⁻¹(2x/(1 + x²)) for |x| > 1.

---

## Practice Sets

### Level A — Skills
1. Find the principal values: (a) sin⁻¹(√3/2) (b) sin⁻¹(−1/2) (c) cos⁻¹(1/2) (d) cos⁻¹(−1/2).
2. Find: (a) tan⁻¹(1) (b) tan⁻¹(−1) (c) tan⁻¹(√3) (d) cot⁻¹(−1).
3. Find: (a) sec⁻¹(2) (b) sec⁻¹(−2) (c) csc⁻¹(√2) (d) csc⁻¹(−2).
4. State the domain of sin⁻¹(2x − 1) and of cos⁻¹(x² − 1).
5. Evaluate: sin⁻¹(sin(π/3)), sin⁻¹(sin(2π/3)), cos⁻¹(cos(7π/6)), tan⁻¹(tan(3π/4)).
6. Evaluate sin(cos⁻¹(3/5)), tan(sin⁻¹(5/13)), cos(tan⁻¹(3/4)).
7. Evaluate sin(2 sin⁻¹(3/5)) and cos(2 tan⁻¹(3/4)).
8. Evaluate sin⁻¹(1/2) + cos⁻¹(1/2) and sin⁻¹(0.8) + cos⁻¹(0.8).
9. Find sin(tan⁻¹x + cot⁻¹x).
10. Evaluate tan⁻¹(1/2) + tan⁻¹(1/3).
11. Evaluate tan⁻¹2 + tan⁻¹3.
12. Evaluate sin⁻¹(sin(5π/6)) + cos⁻¹(cos(5π/6)).
13. Evaluate sin⁻¹(sin 4) (4 radians).
14. Express sin⁻¹(3/5) as a tan⁻¹ and as a cos⁻¹.

### Level B — Applications
15. Prove cos⁻¹(−x) = π − cos⁻¹x.
16. Prove sin⁻¹x + cos⁻¹x = π/2.
17. Show that sin⁻¹(3/5) + sin⁻¹(5/13) = sin⁻¹(56/65).
18. Show that tan⁻¹(1/4) + tan⁻¹(2/9) = tan⁻¹(1/2).
19. Prove 2 tan⁻¹(1/3) + tan⁻¹(1/7) = π/4.
20. Simplify tan⁻¹(x/√(a² − x²)), |x| < a.
21. Simplify tan⁻¹((√(1 + x²) − 1)/x), x ≠ 0.
22. Simplify tan⁻¹(√(1 − cos x)/√(1 + cos x)), 0 < x < π.
23. Simplify tan⁻¹((cos x − sin x)/(cos x + sin x)), −π/4 < x < 3π/4.
24. Express 2 tan⁻¹(0.3) as sin⁻¹ and cos⁻¹; then evaluate 2 tan⁻¹2 and compare with sin⁻¹(2x/(1 + x²)) at x = 2.
25. Solve tan⁻¹2x + tan⁻¹3x = π/4.
26. Solve sin⁻¹x = 2 cos⁻¹x.
27. A 10-foot ladder leans against a wall with its base 6 feet from the wall. Find the angle with the ground to the nearest tenth of a degree using an inverse trig function, and the angle at the top.
28. A kite string of length 50 m makes an angle θ with the ground with the kite at height 30 m. Find θ = sin⁻¹(3/5) in degrees, and verify tan θ = 3/4.

### Level C — Challenge / HOTS
29. Solve sin⁻¹x + sin⁻¹(1 − x) = cos⁻¹x.
30. Solve tan⁻¹((x − 1)/(x − 2)) + tan⁻¹((x + 1)/(x + 2)) = π/4.
31. Solve 2 tan⁻¹(cos x) = tan⁻¹(2 csc x).
32. Simplify cot⁻¹[(√(1 + sin x) + √(1 − sin x))/(√(1 + sin x) − √(1 − sin x))], 0 < x < π/4.
33. Prove tan⁻¹x + tan⁻¹(1/x) = π/2 for x > 0 and = −π/2 for x < 0.
34. Show that 2 sin⁻¹x = sin⁻¹(2x√(1 − x²)) for |x| ≤ 1/√2, and find the correct expression for 1/√2 < x ≤ 1.
35. Prove 3 sin⁻¹x = sin⁻¹(3x − 4x³) for |x| ≤ 1/2.
36. Prove tan⁻¹(1/2) + tan⁻¹(1/5) + tan⁻¹(1/8) = π/4.
37. Verify numerically that 4 tan⁻¹(1/5) − tan⁻¹(1/239) = π/4 (Machin).
38. Show that tan(π/4 + ½cos⁻¹(a/b)) + tan(π/4 − ½cos⁻¹(a/b)) = 2b/a, and evaluate for a = 3, b = 5.
39. For x > 1, show 2 tan⁻¹x = π − sin⁻¹(2x/(1 + x²)).
40. Solve 3 sin⁻¹(2x/(1 + x²)) − 4 cos⁻¹((1 − x²)/(1 + x²)) + 2 tan⁻¹(2x/(1 − x²)) = π/3 for 0 ≤ x < 1.

---

## Chapter Summary
- Principal branches: sin⁻¹: [−1, 1] → [−π/2, π/2]; cos⁻¹: [−1, 1] → [0, π]; tan⁻¹: ℝ → (−π/2, π/2); cot⁻¹: ℝ → (0, π); sec⁻¹: |x| ≥ 1 → [0, π] − {π/2}; csc⁻¹: |x| ≥ 1 → [−π/2, π/2] − {0}.
- f(f⁻¹(x)) = x on the domain of f⁻¹; f⁻¹(f(x)) = x only on the principal branch.
- sin⁻¹(−x) = −sin⁻¹x; cos⁻¹(−x) = π − cos⁻¹x; tan⁻¹(−x) = −tan⁻¹x; sin⁻¹x + cos⁻¹x = π/2; tan⁻¹x + cot⁻¹x = π/2; sec⁻¹x + csc⁻¹x = π/2; sec⁻¹x = cos⁻¹(1/x), csc⁻¹x = sin⁻¹(1/x).
- 2 tan⁻¹x = sin⁻¹(2x/(1 + x²)) = cos⁻¹((1 − x²)/(1 + x²)) = tan⁻¹(2x/(1 − x²)) on the right ranges.
- tan⁻¹x + tan⁻¹y = tan⁻¹((x + y)/(1 − xy)) if xy < 1; add π if xy > 1 and x, y > 0.
- Simplify with substitutions x = tan θ, sin θ, cos 2θ; check the interval of θ; check solutions of equations.

---

## Answer Key
1. (a) π/3 (b) −π/6 (c) π/3 (d) 2π/3.
2. (a) π/4 (b) −π/4 (c) π/3 (d) 3π/4.
3. (a) π/3 (b) 2π/3 (c) π/4 (d) −π/6.
4. sin⁻¹(2x − 1): −1 ≤ 2x − 1 ≤ 1 ⇒ [0, 1]. cos⁻¹(x² − 1): 0 ≤ x² ≤ 2 ⇒ [−√2, √2].
5. π/3; π/3; 5π/6; −π/4.
6. 4/5; 5/12; 4/5.
7. 24/25; 7/25.
8. π/2; π/2 (≈ 1.5708).
9. sin(π/2) = 1.
10. π/4.
11. 3π/4.
12. π/6 + 5π/6 = π.
13. π − 4 ≈ −0.858.
14. sin⁻¹(3/5) = tan⁻¹(3/4) = cos⁻¹(4/5) ≈ 0.6435 rad (36.87°).
15. See Property 1.
16. See Property 3.
17. sin(A + B) = (3/5)(12/13) + (4/5)(5/13) = 56/65 and A + B ≈ 59.49° in [−90°, 90°].
18. xy = 1/18 < 1; (1/4 + 2/9)/(1 − 2/36) = (17/36)/(34/36) = 1/2.
19. See Example 89.27.
20. sin⁻¹(x/a).
21. ½ tan⁻¹x.
22. x/2.
23. π/4 − x.
24. 2 tan⁻¹0.3 = sin⁻¹(0.6/1.09) = cos⁻¹(0.91/1.09) ≈ 0.5829 (valid, |x| ≤ 1). For x = 2: 2 tan⁻¹2 ≈ 2.2143, while sin⁻¹(4/5) ≈ 0.9273: they differ; the correct relation is 2 tan⁻¹2 = π − 0.9273 = 2.2143.
25. x = 1/6 (reject x = −1).
26. c = cos⁻¹x: π/2 − c = 2c ⇒ c = π/6, x = √3/2.
27. cos θ = 6/10 ⇒ θ = cos⁻¹(0.6) ≈ 53.1°; the angle at the top is 90° − 53.1° = 36.9° = sin⁻¹(0.6).
28. θ = sin⁻¹(0.6) ≈ 36.87°; the horizontal distance is 40 m and tan θ = 30/40 = 3/4 ✓.
29. x = 0 or 1/2 (see Example 89.40).
30. x = ±1/√2 (see Example 89.41).
31. x = π/4 (see Example 89.42; the solution in (0, π/2) is x = π/4).
32. x/2.
33. For x > 0, 1/x > 0 and tan⁻¹(1/x) = cot⁻¹x; adding gives π/2. For x < 0 both terms are negative: tan⁻¹x = −tan⁻¹|x|, tan⁻¹(1/x) = −tan⁻¹(1/|x|), so the sum is −π/2. ∎
34. With x = sin θ, θ ∈ [−π/4, π/4], sin 2θ = 2x√(1 − x²) and 2θ ∈ [−π/2, π/2] ⇒ equality. For 1/√2 < x ≤ 1, 2θ ∈ (π/2, π] and sin⁻¹(sin 2θ) = π − 2θ, so sin⁻¹(2x√(1 − x²)) = π − 2 sin⁻¹x.
35. With x = sin θ, θ ∈ [−π/6, π/6], sin 3θ = 3x − 4x³ and 3θ ∈ [−π/2, π/2].
36. See Example 89.29.
37. 4 · 0.1973956 − 0.0041841 = 0.7853982 = π/4.
38. Let t = ½cos⁻¹(a/b): the sum is [(1 + tan t)² + (1 − tan t)²]/(1 − tan²t) = 2(1 + tan²t)/(1 − tan²t) = 2/cos 2t = 2b/a. For a = 3, b = 5: 10/3 ≈ 3.333.
39. x > 1 ⇒ 2 tan⁻¹x ∈ (π/2, π), and sin(2 tan⁻¹x) = 2x/(1 + x²) ∈ (0, 1); sin⁻¹ returns the acute angle θ with the same sine, and 2 tan⁻¹x = π − θ.
40. Each of sin⁻¹(2x/(1 + x²)), cos⁻¹((1 − x²)/(1 + x²)), tan⁻¹(2x/(1 − x²)) equals 2 tan⁻¹x for 0 ≤ x < 1, so (3 − 4 + 2)(2 tan⁻¹x) = π/3 ⇒ tan⁻¹x = π/6 ⇒ x = 1/√3.
