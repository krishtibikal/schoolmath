# Chapter 72 — Polynomial Functions and the Remainder Theorem
*Grade 11 · Algebra 2*

## Learning Goals
By the end of this chapter you will be able to:
- Add, subtract and multiply polynomials; recognize that they are closed under these operations.
- Describe the shape of a graph from the degree and leading coefficient.
- Find zeros, use multiplicity, and sketch graphs from factored form.
- Divide polynomials (long and synthetic division) and use the Remainder and Factor Theorems, with proofs.
- Use the Rational Root Theorem, factoring patterns, and relations between zeros and coefficients to find all zeros.
- State the Fundamental Theorem of Algebra and the conjugate-root theorem.
- Use a sign change to locate a zero.

*Complex numbers themselves are developed in Chapter 75, and the Binomial Theorem in Chapter 79; this chapter only uses them by reference.*

## Vocabulary
**polynomial**, **degree**, **leading coefficient**, **constant term**, **end behavior**, **zero (root)**, **multiplicity**, **division algorithm**, **Remainder Theorem**, **Factor Theorem**, **synthetic division**, **Rational Root Theorem**, **Fundamental Theorem of Algebra**, **sum and product of zeros**.

---

## 72.1 Polynomial Functions and Their Graphs
A **polynomial function** has the form P(x) = aₙxⁿ + … + a₁x + a₀ with whole-number exponents and aₙ ≠ 0. The **degree** is the highest exponent n; aₙ is the **leading coefficient**; a₀ is the constant term. A degree-1 polynomial is *linear*, degree 2 *quadratic*, degree 3 *cubic*, degree 4 *quartic*. (x⁻¹, √x, 2ˣ are **not** polynomials.)

Polynomials are *closed* under addition, subtraction and multiplication: the result is again a polynomial, and deg(PQ) = deg P + deg Q.

**Example 72.1.** (2x − 3)(x² + 4x − 5) = 2x³ + 8x² − 10x − 3x² − 12x + 15 = **2x³ + 5x² − 22x + 15**. A degree-1 times degree-2 product has degree 3.

### Shape and end behavior
A polynomial graph is smooth and unbroken. A degree-n polynomial has at most n zeros and at most n − 1 turning points. For large |x| the leading term dominates, so the ends of the graph depend only on the parity of the degree and the sign of aₙ.

![End behavior](assets/ch072-end-behavior.svg)

![Graphs of x, x³, x⁵ (odd) and x², x⁴ (even)](assets/ch072-degree-shapes.svg)

**Example 72.2.** f(x) = −2x⁵ + x² − 7: degree 5 (odd), leading coefficient negative → left end up, right end down.

**Why it works:** For x = 1000, −2x⁵ is about −2×10¹⁵, while x² is only 10⁶, so the lower terms barely matter.

---

## 72.2 Zeros, Factors and Multiplicity
A **zero** of P is an input r with P(r) = 0; it is an x-intercept of the graph. If P(x) = a(x − r₁)(x − r₂)…, the graph is easy to sketch.

**Example 72.3.** Sketch f(x) = (x + 2)(x − 1)(x − 3).

- Zeros −2, 1, 3.
- The y-intercept is f(0) = 2·(−1)·(−3) = 6.
- Degree 3, leading coefficient +1: down at far left, up at far right.

![Cubic with three zeros](assets/ch072-cubic-zeros.svg)

**Multiplicity.** If (x − r) appears k times, r has multiplicity k. Odd k: graph **crosses**; even k: graph **touches and turns**; k ≥ 3 also flattens at the axis.

![Multiplicity](assets/ch072-multiplicity.svg)

**Example 72.4.** f(x) = x²(x − 3)(x + 2)³ has zeros 0 (multiplicity 2, bounces), 3 (1, crosses), −2 (3, flattens and crosses). Degree = 2 + 1 + 3 = **6**.

**Example 72.5 — Quartic with a double zero.** f(x) = ¼(x + 2)²(x − 1)(x − 3): zeros −2 (double, touches), 1 and 3 (cross). Leading coefficient ¼ > 0 and degree 4: both ends up. y-intercept f(0) = ¼·4·3 = 3.

![Quartic with a double zero](assets/ch072-quartic-zeros.svg)

**Example 72.6 — Building a polynomial.** Find the cubic with zeros −1, 2, 4 passing through (0, 16).

- f(x) = a(x + 1)(x − 2)(x − 4).
- At 0: a·1·(−2)(−4) = 8a = 16, so a = 2.
- **f(x) = 2x³ − 10x² + 4x + 16.**

**Example 72.7 — Factoring patterns.** x⁴ − 5x² + 4 is quadratic in x²: (x² − 1)(x² − 4) = **(x − 1)(x + 1)(x − 2)(x + 2)**. Also x³ − 27 = (x − 3)(x² + 3x + 9) (difference of cubes) and 8x³ + 1 = (2x + 1)(4x² − 2x + 1) (sum of cubes). Factoring by grouping: x³ − 2x² − 9x + 18 = x²(x − 2) − 9(x − 2) = (x − 2)(x − 3)(x + 3).

---

## 72.3 Dividing Polynomials; Remainder and Factor Theorems
**Division algorithm.** For polynomials P(x) and D(x) ≠ 0 there are unique polynomials Q (quotient) and R (remainder) with

**P(x) = D(x)·Q(x) + R(x)**, where R = 0 or deg R < deg D.

**Example 72.8 — Long division.** Divide 6x³ − x² − 5x + 4 by 2x + 1.

- Divide the leading terms: 6x³ ÷ 2x = 3x²; subtract 3x²(2x + 1) = 6x³ + 3x² to get −4x² − 5x + 4.
- Next −4x² ÷ 2x = −2x; subtract −2x(2x + 1) = −4x² − 2x to get −3x + 4.
- Next −3x ÷ 2x = −3/2; subtract −3/2(2x + 1) = −3x − 3/2 to get 11/2.
- So 6x³ − x² − 5x + 4 = (2x + 1)(3x² − 2x − 3/2) + 11/2.

**Remainder Theorem.** When P(x) is divided by (x − a), the remainder is **P(a)**.
*Proof.* By the division algorithm P(x) = (x − a)Q(x) + R with R a constant (degree < 1). Put x = a: P(a) = 0·Q(a) + R = R. ∎

(More generally, dividing by (bx − a) leaves the remainder P(a/b).) In Example 72.8 the remainder is P(−½) = −¾ − ¼ + 5/2 + 4 = 11/2 ✓.

**Factor Theorem.** (x − a) is a factor of P(x) **if and only if** P(a) = 0.
*Proof.* By the Remainder Theorem, the remainder of P ÷ (x − a) is P(a); it is zero exactly when (x − a) divides P exactly. ∎

### Synthetic division
A shortcut for dividing by (x − a): write coefficients, bring down the first, then repeatedly multiply by a and add.

![Synthetic division](assets/ch072-synthetic.svg)

**Example 72.9.** (x³ − 2x² − 5x + 6) ÷ (x − 3): bottom row 1, 1, −2, **0**. Quotient x² + x − 2, remainder 0. So x³ − 2x² − 5x + 6 = (x − 3)(x − 1)(x + 2).

**Example 72.10 — Nonzero remainder.** (2x³ − 5x² + 3x − 7) ÷ (x − 2): 2 → −5 + 4 = −1 → 3 − 2 = 1 → −7 + 2 = −5.

- Quotient **2x² − x + 1**, remainder **−5**.
- Check: P(2) = 16 − 20 + 6 − 7 = −5 ✓.

**Example 72.11 — Finding a missing coefficient.** For (x − 2) to be a factor of x³ + kx² − x − 10 we need 8 + 4k − 2 − 10 = 0, so **k = 1**.

**Example 72.12 — Divisibility of xⁿ + 1.** For odd n, P(x) = xⁿ + 1 has P(−1) = (−1)ⁿ + 1 = 0, so (x + 1) divides xⁿ + 1; for x¹⁰¹ + 1 the remainder on division by x + 1 is 0.

**Example 72.13 — Remainder on a quadratic divisor.** P leaves remainder 3 on division by (x − 1) and 5 on division by (x − 2).

- The remainder on division by (x − 1)(x − 2) has degree ≤ 1, say ax + b.
- Then P(1) = a + b = 3 and P(2) = 2a + b = 5, so a = 2, b = 1: remainder **2x + 1**.

### Rational Root Theorem
If P has integer coefficients, every rational zero p/q (lowest terms) has **p dividing a₀** and **q dividing aₙ**.

*Why it works:* Put x = p/q in aₙxⁿ + … + a₀ = 0 and multiply by qⁿ: aₙpⁿ + … + a₀qⁿ = 0. Every term except aₙpⁿ has a factor q, so q divides aₙpⁿ; as p, q share no factor, q | aₙ. Similarly p | a₀.

**Example 72.14.** P(x) = 2x³ − 3x² − 8x + 12.

- Candidates ±{1, 2, 3, 4, 6, 12} and ±{½, 3/2}.
- Test x = 2: 16 − 12 − 16 + 12 = 0 ✓.
- Divide: 2x² + x − 6 = (2x − 3)(x + 2).
- Zeros **2, 3/2, −2**.

### Zeros and coefficients
If P(x) = x² + bx + c has zeros α, β then P(x) = (x − α)(x − β) = x² − (α + β)x + αβ, so α + β = −b and αβ = c. For a cubic ax³ + bx² + cx + d with zeros α, β, γ:

α + β + γ = −b/a, αβ + βγ + γα = c/a, αβγ = −d/a.

**Example 72.15.** x³ − 4x² + x + 6 has zeros −1, 2, 3: sum 4 = −(−4) ✓; pair-sum −2 − 3 + 6 = 1 ✓; product −6 = −6 ✓.

**Example 72.16.** x² − 5x + k has zeros that differ by 1. Zeros are 2 and 3 (sum 5, difference 1), so **k = 6**.

### Fundamental Theorem of Algebra (statement)
Every polynomial of degree n ≥ 1 has exactly n zeros in the complex numbers, counting multiplicity. If the coefficients are real, non-real zeros occur in **conjugate pairs** a ± bi (see Chapter 75). So a real polynomial of odd degree always has at least one real zero.

**Example 72.17.** A real cubic has zeros 3 and 1 + 2i; hence 1 − 2i too: (x − 3)(x² − 2x + 5) = **x³ − 5x² + 11x − 15**.

### Locating zeros: sign change
Polynomials are continuous, so if P(a) and P(b) have opposite signs, the graph must cross the x-axis between a and b (**Intermediate Value Theorem**).

**Example 72.18.** f(x) = x³ − 2x − 2: f(1) = −3 < 0 and f(2) = 2 > 0, so a zero lies in (1, 2). f(1.7) = −0.487 and f(1.8) = 0.232, so it lies in (1.7, 1.8), about 1.77.

![Sign change implies a zero](assets/ch072-sign-change.svg)

**Example 72.19 — Open-top box.** A 12 × 18 in. sheet has squares of side x cut from the corners: V = x(12 − 2x)(18 − 2x), 0 < x < 6. For V = 160: x³ − 15x² + 54x − 40 = 0; x = 1 is a root, leaving (x − 4)(x − 10). Valid: **x = 1 in or 4 in** (10 > 6).

---

## Common Mistakes
- Using (x + a) when the zero is a: the zero of (x + 3) is **−3**.
- Synthetic division with the wrong sign: dividing by (x + 2) uses a = **−2**.
- Forgetting a zero coefficient placeholder (x³ − 4 needs 1, 0, 0, −4).
- Claiming a polynomial "turns" at every zero; only even multiplicities touch and bounce.
- Using synthetic division for a divisor like x² + 1 (it only handles x − a).
- Forgetting that the Rational Root Theorem only lists *possible* rational zeros; each must be tested.
- Sign errors in Vieta: for ax³ + bx² + cx + d, the sum of zeros is −b/a, not b/a.

---

## Practice Sets

### Level A — Skills
1. State the degree, leading coefficient and end behavior of f(x) = −2x⁵ + x² − 7.
2. Multiply (2x − 3)(x² + 4x − 5).
3. Factor x³ − 27.
4. Factor 8x³ + 1.
5. Divide 2x³ − 5x² + 3x − 7 by x − 2 using synthetic division.
6. Use the Remainder Theorem: P(x) = x⁴ − 3x² + 2x − 1, find P(−2).
7. Is x − 1 a factor of x³ + 4x² + x − 6? Is x + 1?
8. Give the zeros with multiplicities and degree of f(x) = x²(x − 3)(x + 2)³.
9. Divide x³ + 2x² − 5x + 1 by x − 2 and verify the remainder with the Remainder Theorem.
10. Factor x³ − 2x² − 9x + 18 completely.
11. Find the remainder when 2x³ + 3x² − x + 4 is divided by 2x − 1.
12. Without dividing, find the sum and product of the zeros of x² − 7x + 12, then find the zeros.

### Level B — Applications
13. An open box is made from a 12 in. × 18 in. sheet by cutting squares of side x from each corner. Write V(x), state the domain, and find x when V = 160.
14. Find the cubic with zeros −1, 2, 4 whose graph passes through (0, 16).
15. Find all zeros of 2x³ − 3x² − 8x + 12.
16. Find k so that (x − 2) is a factor of x³ + kx² − x − 10.
17. Factor x⁴ − 5x² + 4 completely and describe the graph's x-intercepts and end behavior.
18. Verify the relations between zeros and coefficients for x³ − 6x² + 11x − 6.
19. Show that x + 1 is a factor of x¹⁰¹ + 1 but not of x¹⁰⁰ + 1.
20. Sketch f(x) = −(x + 1)²(x − 2): give zeros (with behavior), y-intercept and end behavior.

### Level C — Challenge / HOTS
21. Find all zeros of x⁴ − x³ − 7x² + x + 6.
22. Find a real cubic with zeros 3 and 1 + 2i.
23. Find the remainder when x¹⁰¹ + 2 is divided by x² − 1.
24. A polynomial P leaves remainder 3 on division by x − 1 and 5 on division by x − 2. Find the remainder on division by (x − 1)(x − 2).
25. Show that f(x) = x³ − 2x − 2 has a real zero between 1 and 2 and locate it to within 0.1.
26. Prove the Factor Theorem from the Remainder Theorem, and prove that if p/q is a rational zero (lowest terms) of a polynomial with integer coefficients then p | a₀.
27. If α, β are zeros of x² − 5x + 3, find α² + β² and 1/α + 1/β.
28. Show that x⁴ + 4 has no rational zeros, and that a real polynomial of odd degree must have a real zero.

---

## Chapter Summary
- End behavior is set by the leading term: even/odd degree, sign of aₙ.
- Zeros ↔ factors; odd multiplicity crosses, even multiplicity bounces.
- Division algorithm: P = D·Q + R with deg R < deg D.
- Remainder Theorem: remainder of P ÷ (x − a) is P(a). Factor Theorem: P(a) = 0 ⇔ (x − a) is a factor.
- Rational Root Theorem narrows candidate zeros to ±(factor of a₀)/(factor of aₙ).
- Zeros and coefficients: sum of zeros of ax² + bx + c is −b/a and product is c/a; cubic: −b/a, c/a, −d/a.
- A degree-n polynomial has n complex zeros; non-real zeros of real polynomials come in conjugate pairs. A sign change means a zero.
- Next: complex numbers (Chapter 75) and the Binomial Theorem (Chapter 79).

---

## Answer Key
1. Degree 5, leading coefficient −2; left end up, right end down.
2. **2x³ + 5x² − 22x + 15**.
3. **(x − 3)(x² + 3x + 9)**.
4. **(2x + 1)(4x² − 2x + 1)**.
5. Quotient **2x² − x + 1**, remainder **−5**.
6. 16 − 12 − 4 − 1 = **−1**.
7. P(1) = 1 + 4 + 1 − 6 = 0 → x − 1 **is** a factor. P(−1) = −1 + 4 − 1 − 6 = −4 → x + 1 is **not**.
8. 0 (mult. 2), 3 (mult. 1), −2 (mult. 3); degree **6**.
9. Synthetic with 2: 1, 4, 3, 7. Quotient **x² + 4x + 3**, remainder **7**; P(2) = 8 + 8 − 10 + 1 = 7 ✓.
10. (x − 2)(x² − 9) = **(x − 2)(x − 3)(x + 3)**.
11. P(½) = 2/8 + 3/4 − 1/2 + 4 = **9/2**.
12. Sum 7, product 12; (x − 3)(x − 4): zeros **3 and 4**.
13. V(x) = x(12 − 2x)(18 − 2x), 0 < x < 6; **x = 1 in or x = 4 in** (x = 10 rejected). Check: 4·4·10 = 160 ✓.
14. **f(x) = 2x³ − 10x² + 4x + 16**.
15. (x − 2)(2x − 3)(x + 2): zeros **2, 3/2, −2**.
16. 8 + 4k − 2 − 10 = 0 → **k = 1**.
17. **(x − 1)(x + 1)(x − 2)(x + 2)**; x-intercepts −2, −1, 1, 2 (all crossings); both ends up (even degree, positive leading coefficient).
18. Zeros 1, 2, 3: sum 6 = −(−6) ✓; pairs 2 + 3 + 6 = 11 ✓; product 6 = −(−6) ✓.
19. P(−1) = (−1)¹⁰¹ + 1 = 0 → factor. For x¹⁰⁰ + 1: P(−1) = 2 ≠ 0 → not a factor.
20. Zeros −1 (double, touches) and 2 (crosses); f(0) = −(1)(−2) = **2**; degree 3 with negative leading coefficient: left end up, right end down.
21. (x² − 1)(x² − x − 6) = (x − 1)(x + 1)(x − 3)(x + 2): zeros **1, −1, 3, −2**.
22. Conjugate 1 − 2i is also a zero: **x³ − 5x² + 11x − 15**.
23. Remainder ax + b with a + b = P(1) = 3 and −a + b = P(−1) = 1 → a = 1, b = 2: **x + 2**.
24. a + b = 3, 2a + b = 5 → a = 2, b = 1: **2x + 1**.
25. f(1) = −3, f(2) = 2 (sign change); f(1.7) = −0.487, f(1.8) = 0.232 → zero in **(1.7, 1.8)**.
26. See the proofs in §48.3: Factor Theorem follows from P(a) = remainder; for the Rational Root Theorem multiply aₙ(p/q)ⁿ + … + a₀ = 0 by qⁿ and note every term except a₀qⁿ contains a factor p, so p | a₀qⁿ and, as gcd(p, q) = 1, p | a₀. ∎
27. α + β = 5, αβ = 3: α² + β² = 25 − 6 = **19**; 1/α + 1/β = 5/3.
28. Rational candidates are ±1, ±2, ±4: 1 + 4 = 5, 16 + 4 = 20, 256 + 4 = 260 — none zero (x⁴ + 4 > 0 for all real x anyway). A real odd-degree polynomial has opposite end behaviors (one end up, one down), so the graph must cross the x-axis (sign change), or: non-real zeros come in pairs, so an odd count leaves a real one.
