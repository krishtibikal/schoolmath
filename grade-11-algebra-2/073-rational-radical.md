# Chapter 73 — Rational and Radical Functions
*Grade 11 · Algebra 2*

## Learning Goals
By the end of this chapter you will be able to:
- Simplify, multiply, divide, add and subtract rational expressions.
- Rewrite rational expressions using long division.
- Find domain, intercepts, holes and asymptotes of rational functions and graph them.
- Solve rational equations and identify extraneous solutions.
- Use rational exponents and radical notation interchangeably.
- Graph and solve radical equations and check for extraneous solutions.
- Model situations with rates, work, and formulas.
- Prove and use the laws of exponents and radicals, and rationalize denominators.
- Recognize the graphs of y = 1/x² and compare √x with ∛x.

## Vocabulary
**rational expression**, **rational function**, **vertical asymptote**, **horizontal asymptote**, **slant asymptote**, **hole (removable discontinuity)**, **least common denominator**, **extraneous solution**, **radical**, **index**, **radicand**, **rational exponent**, **radical function**.

---

## 73.1 Rational Expressions
A **rational expression** is a ratio of polynomials. Like fractions, it is undefined when the denominator is 0.

**Simplifying:** factor, then cancel common factors (never terms).

**Example 73.1.** (x² − 9)/(x² + x − 6) = (x − 3)(x + 3)/((x + 3)(x − 2)) = **(x − 3)/(x − 2)**, with x ≠ −3, 2. The restriction x ≠ −3 stays even after cancelling.

**Multiplying/dividing:** multiply numerators and denominators; to divide, multiply by the reciprocal.

**Example 73.2.** (x² − 1)/(x + 2) · (x² + 2x)/(x − 1) = (x − 1)(x + 1)/(x + 2) · x(x + 2)/(x − 1) = **x(x + 1)**, x ≠ −2, 1.

**Adding/subtracting:** use the **least common denominator (LCD)**.

**Example 73.3.** 3/(x − 2) + 5/(x + 1) = [3(x + 1) + 5(x − 2)]/((x − 2)(x + 1)) = **(8x − 7)/((x − 2)(x + 1))**.

**Why it works:** Rewriting each fraction with the LCD multiplies top and bottom by the same nonzero factor, which equals 1, so the value is unchanged.

### Rewriting by long division
**Example 73.4.** (x² + 3x − 1)/(x − 2): divide → x + 5 with remainder 9, so the expression equals **x + 5 + 9/(x − 2)**. Check: (x − 2)(x + 5) + 9 = x² + 3x − 10 + 9 ✓. This form reveals the **slant asymptote y = x + 5**.

![Slant asymptote](assets/ch073-slant.svg)

### Partial fractions (a first look)
Reversing addition splits one fraction into simpler ones. **Example 73.4b.** Write (5x + 1)/((x − 1)(x + 2)) as A/(x − 1) + B/(x + 2). Then 5x + 1 = A(x + 2) + B(x − 1). Put x = 1: 6 = 3A, so A = 2. Put x = −2: −9 = −3B, so B = 3. Result: **2/(x − 1) + 3/(x + 2)** (check: 2(x + 2) + 3(x − 1) = 5x + 1 ✓).

---

## 73.2 Graphing Rational Functions
The basic function y = 1/x has vertical asymptote x = 0 and horizontal asymptote y = 0. Transformations move the asymptotes: y = 1/(x − h) + k has asymptotes **x = h** and **y = k**.

![Reciprocal with shifted asymptotes](assets/ch073-reciprocal.svg)

**Example 73.5.** y = 1/(x − 2) + 1: VA x = 2, HA y = 1. x-intercept: 1/(x − 2) = −1 → x = 1. y-intercept: −½ + 1 = ½.

For f(x) = P(x)/Q(x) in lowest terms:
- **Vertical asymptotes** at zeros of Q.
- **Holes** at zeros of a factor cancelled from both P and Q.
- **Horizontal asymptote:** deg P < deg Q → y = 0; deg P = deg Q → y = ratio of leading coefficients; deg P > deg Q → none (slant if the difference is 1).
- **x-intercepts** at zeros of P.

**Example 73.6.** f(x) = (2x + 1)/(x − 4): VA x = 4; degrees equal so HA y = 2; x-intercept −½.

**Hole vs. asymptote.** (x² − 4)/(x − 2) simplifies to x + 2 with a **hole** at (2, 4). But (x − 1)/(x − 2) has nothing to cancel, so x = 2 is a vertical asymptote.

![Hole versus vertical asymptote](assets/ch073-hole-asymptote.svg)

**The family y = 1/xⁿ.** For y = 1/x² the domain is x ≠ 0 and the range is **y > 0**. The function is even (symmetric about the y-axis), with VA x = 0 and HA y = 0; both branches lie above the x-axis. By contrast y = 1/x is odd, with branches in quadrants I and III and range y ≠ 0.

![y = 1/x²](assets/ch073-reciprocal-squared.svg)

**Example 73.6b — Reading a graph.** f(x) = 1/(x + 1)² − 2: VA x = −1, HA y = −2, range y > −2, no symmetry about the origin but symmetric about the line x = −1.

---

## 73.3 Solving Rational Equations
Multiply both sides by the LCD to clear fractions, solve, then **check** every answer against the denominators.

**Example 73.7.** 2/x + 1/3 = 1. Multiply by 3x: 6 + x = 3x → x = **3**. Check: 2/3 + 1/3 = 1 ✓.

**Example 73.8 — No solution.** x/(x − 3) = 3/(x − 3) + 2.

- Multiply by (x − 3): x = 3 + 2(x − 3) → x = 3.
- But x = 3 makes a denominator 0, so it is **extraneous**: **no solution**.

**Example 73.9.** x/(x + 2) + 3/(x − 1) = 5/((x + 2)(x − 1)). Multiply by the LCD: x(x − 1) + 3(x + 2) = 5 → x² + 2x + 1 = 0 → **x = −1** (valid).

### Rates and work
If a job takes t hours, the rate is 1/t of the job per hour. Rates add.

**Example 73.10.** Pam paints a room in 6 h, Sam in 3 h. Together: 1/6 + 1/3 = 1/t → t = **2 h**.

![Work rates](assets/ch073-work-rates.svg)

**Example 73.11 — Average cost.** Fixed cost $500 plus $8 per item: average cost C(x) = (500 + 8x)/x. For C = 10: 500 + 8x = 10x → x = **250 items**. As x grows, C(x) → 8, the horizontal asymptote.

---

## 73.4 Radicals and Rational Exponents
**Definition:** a^(1/n) = ⁿ√a, and **a^(m/n) = (ⁿ√a)^m**. The properties of integer exponents continue to hold.

![Rational exponents](assets/ch073-rational-exponents.svg)

**Why it works:** (a^(1/n))ⁿ = a^(n/n) = a, which is exactly what ⁿ√a means. So a^(1/n) must be the n-th root.

**Example 73.12.** 27^(2/3) = (∛27)² = 9. 32^(−2/5) = 1/(⁵√32)² = 1/4. √72 = √(36·2) = **6√2**. ∛54 = ∛(27·2) = **3∛2**.

**Example 73.13.** x^(1/2)·x^(1/3) = x^(1/2 + 1/3) = **x^(5/6)**. And (4x⁶)^(3/2) = 4^(3/2)·x⁹ = **8x⁹** (x ≥ 0).

### Laws of exponents (with reasons)
For a, b > 0 and rational p, q:
1. aᵖ · aᵠ = aᵖ⁺ᵠ — *for positive integers* p, q, count factors: (a·a·…)(a·a·…) has p + q factors. For a⁰ define a⁰ = 1 so that aᵖ·a⁰ = aᵖ; for a⁻ᵖ define 1/aᵖ so that aᵖ·a⁻ᵖ = a⁰ = 1.
2. (aᵖ)ᵠ = aᵖᵠ — q copies of aᵖ multiply to a to the power p·q.
3. aᵖ/aᵠ = aᵖ⁻ᵠ — follows from 1 and a⁻ᵠ = 1/aᵠ.
4. (ab)ᵖ = aᵖbᵖ — rearrange the factors.

*Why a^(1/n) is the n-th root:* by law 2, (a^(1/n))ⁿ = a, so a^(1/n) is the positive number whose n-th power is a. Then a^(m/n) = (a^(1/n))^m = (ⁿ√a)^m.

**Example 73.13b — Proving a radical law.** √a · √b = √(ab) for a, b ≥ 0, because (√a·√b)² = (√a)²(√b)² = ab, and √a·√b ≥ 0. Notice that √(a + b) ≠ √a + √b: for a = 9, b = 16, √25 = 5 but 3 + 4 = 7.

### Rationalizing the denominator
Multiply top and bottom by a suitable conjugate (a form of 1) so that no radical remains below.
- 6/√3 = 6√3/3 = **2√3**.
- 1/(√5 − √3) = (√5 + √3)/((√5 − √3)(√5 + √3)) = **(√5 + √3)/2**, using (a − b)(a + b) = a² − b².
- 2/(3 + √7) = 2(3 − √7)/(9 − 7) = **3 − √7**.

---

## 73.5 Radical Functions and Equations
The function y = √(x − h) + k is y = √x shifted: domain x ≥ h, range y ≥ k.

![Radical function](assets/ch073-radical.svg)

**Square root vs. cube root.** √x has domain and range [0, ∞); ∛x has domain and range all reals and is odd (∛(−x) = −∛x). On (0, 1), ∛x > √x; on (1, ∞), √x > ∛x; they meet at (0, 0) and (1, 1).

![Comparing √x and ∛x](assets/ch073-radical-compare.svg)

**Solving radical equations:** isolate the radical, raise both sides to the power, solve, and **check**. Squaring can introduce extraneous solutions (since (−2)² = 2²).

**Example 73.14.** √(2x + 1) = 5 → 2x + 1 = 25 → **x = 12** ✓.

**Example 73.15 — Extraneous.** √(x + 6) = x.

- Squaring: x + 6 = x² → x² − x − 6 = 0 → x = 3 or −2.
- Check x = 3: √9 = 3 ✓.
- x = −2: √4 = 2 ≠ −2 ✗.
- Only **x = 3**.

![Extraneous solution](assets/ch073-extraneous.svg)

**Example 73.16 — Two radicals.** √(x + 5) + √x = 5.

- Isolate: √(x + 5) = 5 − √x → x + 5 = 25 − 10√x + x → 10√x = 20 → √x = 2 → x = **4**.
- Check: 3 + 2 = 5 ✓.

**Example 73.17 — Modeling.** A pendulum has period T = 2π√(L/9.8). For L = 2.45 m: T = 2π√0.25 = π ≈ **3.14 s**.

---

## Common Mistakes
- Cancelling terms: (x + 3)/3 ≠ x. Only factors cancel.
- Forgetting to check solutions of rational and radical equations.
- Adding denominators: 1/a + 1/b ≠ 1/(a + b).
- Saying (x + y)^(1/2) = x^(1/2) + y^(1/2).
- Treating a hole as an asymptote (or vice versa).
- Writing √(x²) = x; the correct statement is √(x²) = |x|.

---

## Practice Sets

### Level A — Skills
1. Simplify (x² − 9)/(x² + x − 6) and state the restrictions.
2. Multiply (x² − 1)/(x + 2) · (x² + 2x)/(x − 1).
3. Divide (x² + 5x + 6)/(x − 1) ÷ (x + 2)/(x² − 1).
4. Add 3/(x − 2) + 5/(x + 1).
5. Subtract x/(x − 3) − 2/(x + 3).
6. Solve 2/x + 1/3 = 1.
7. Solve x/(x − 3) = 3/(x − 3) + 2.
8. Simplify √72 and ∛54.
9. Evaluate 27^(2/3), 32^(−2/5), and (4x⁶)^(3/2) for x ≥ 0.
10. Solve √(2x + 1) = 5.
11. Solve √(x + 7) = x + 1.
12. Find the asymptotes of f(x) = (2x + 1)/(x − 4).
13. State the domain and range of y = √(x − 3) + 2.

### Level B — Applications
14. A works alone in 4 h, B alone in 12 h. How long working together? A pipe fills a tank in 5 h while a drain empties it in 20 h; how long to fill with both open?
15. A boat goes 15 mph in still water. In a 3 mph current it travels 36 mi upstream and 36 mi back. Total time?
16. A product has average cost C(x) = (500 + 8x)/x. How many items give an average cost of $10? What does C approach as x grows?
17. A pendulum of length L = 2.45 m has period T = 2π√(L/9.8). Find T.
18. Two resistors, 6 Ω and 12 Ω, are in parallel: 1/R = 1/R₁ + 1/R₂. Find R.

### Level C — Challenge
19. Solve √(x + 5) + √x = 5.
20. Solve x/(x + 2) + 3/(x − 1) = 5/((x + 2)(x − 1)).
21. Write a rational function with vertical asymptotes x = 2 and x = −1, an x-intercept at 3, horizontal asymptote y = 0, and a hole at x = 5.
22. Use long division to write (x² + 3x − 1)/(x − 2) in the form quotient + remainder/divisor and give the slant asymptote.
23. Rationalize: (a) 6/√3; (b) 1/(√5 − √3); (c) 2/(3 + √7).
24. Split (5x + 1)/((x − 1)(x + 2)) into partial fractions.
25. State domain, range and symmetry of f(x) = 1/x² and of g(x) = 1/(x + 1)² − 2.
26. Prove that √a·√b = √(ab) for a, b ≥ 0, and show by example that √(a + b) ≠ √a + √b.
27. Compare √x and ∛x for x = 1/8, 1, 8; for which x is ∛x > √x?
28. Solve 1/(x − 1) + 1/(x + 1) = 2/(x² − 1) and say what happens to the candidate.
29. Simplify (x^(2/3) · x^(−1/2))^6 and evaluate 8^(−4/3).
30. Solve √(3x + 1) − √(x − 1) = 2.

---

## Chapter Summary
- Simplify by factoring and cancelling factors; keep original restrictions.
- Add with an LCD; divide by multiplying by the reciprocal.
- VA at zeros of the denominator (after cancelling); holes at cancelled zeros; HA by comparing degrees.
- Solve rational and radical equations, then check for extraneous solutions.
- a^(m/n) = (ⁿ√a)^m.
- y = √(x − h) + k has domain x ≥ h and range y ≥ k.

---

## Answer Key
1. **(x − 3)/(x − 2)**, x ≠ −3, 2.
2. **x(x + 1)**, x ≠ −2, 1.
3. **(x + 3)(x + 1)**, x ≠ 1, −2, −1.
4. **(8x − 7)/((x − 2)(x + 1))**.
5. [x(x + 3) − 2(x − 3)]/(x² − 9) = **(x² + x + 6)/(x² − 9)**.
6. **x = 3**.
7. x = 3 is extraneous: **no solution**.
8. **6√2**; **3∛2**.
9. **9**; **1/4**; **8x⁹**.
10. **x = 12**.
11. x² + x − 6 = 0 → x = 2 or −3; −3 fails. **x = 2**.
12. VA **x = 4**, HA **y = 2**.
13. Domain **x ≥ 3**, range **y ≥ 2**.
14. 1/4 + 1/12 = 1/3 → **3 h**. 1/5 − 1/20 = 3/20 → **20/3 h ≈ 6.67 h**.
15. 36/12 + 36/18 = 3 + 2 = **5 h**.
16. **250 items**; C approaches **$8**.
17. **π ≈ 3.14 s**.
18. 1/R = 1/6 + 1/12 = 3/12 → **R = 4 Ω**.
19. **x = 4**.
20. **x = −1**.
21. f(x) = (x − 3)(x − 5)/((x − 2)(x + 1)(x − 5)). (VAs at 2, −1; hole at x = 5; HA y = 0.)
22. **x + 5 + 9/(x − 2)**; slant asymptote **y = x + 5**.
23. (a) **2√3**; (b) **(√5 + √3)/2**; (c) **3 − √7**.
24. **2/(x − 1) + 3/(x + 2)**.
25. f: domain x ≠ 0, range **y > 0**, even. g: domain x ≠ −1, range **y > −2**, symmetric about x = −1 (VA x = −1, HA y = −2).
26. (√a√b)² = ab and √a√b ≥ 0, so √a√b = √(ab). Counterexample: a = 9, b = 16: √25 = 5 ≠ 3 + 4 = 7.
27. x = 1/8: √x ≈ 0.354, ∛x = 0.5; x = 1: both 1; x = 8: √x ≈ 2.83, ∛x = 2. ∛x > √x for **0 < x < 1**.
28. Multiply by x² − 1: (x + 1) + (x − 1) = 2 → x = 1, which makes a denominator 0: **no solution** (extraneous).
29. (x^(1/6))⁶ = **x**; 8^(−4/3) = 1/(∛8)⁴ = **1/16**.
30. √(3x + 1) = 2 + √(x − 1) → 2x − 2 = 4√(x − 1) → √(x − 1) = 0 or 2 → **x = 1 or x = 5**; both check.
