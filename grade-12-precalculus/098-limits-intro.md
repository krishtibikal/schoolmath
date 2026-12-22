# Chapter 98 — Limits (Introduction)
*Grade 12 Precalculus*

## Learning Goals
By the end of this chapter you will be able to:
- Explain what lim x→a f(x) = L means, estimate limits from tables and graphs, and state the ε–δ definition.
- Evaluate limits using the limit laws and algebraic techniques (factoring, rationalizing, conjugates).
- Prove and use the special limits (sin x)/x → 1, (1 − cos x)/x → 0, (eˣ − 1)/x → 1, ln(1 + x)/x → 1 and (1 + 1/n)ⁿ → e.
- Use the Squeeze Theorem.
- Use one-sided limits and decide when a limit does not exist.
- Determine continuity, classify discontinuities, and apply the Intermediate Value Theorem.
- Evaluate infinite limits and limits at infinity, and connect them to asymptotes.
- Connect limits to instantaneous rate of change (secant lines → tangent lines).

## Vocabulary
**limit**, **one-sided limit**, **ε–δ definition**, **continuous**, **removable discontinuity**, **jump discontinuity**, **infinite discontinuity**, **vertical asymptote**, **horizontal asymptote**, **indeterminate form**, **Intermediate Value Theorem**, **Squeeze Theorem**, **instantaneous rate of change**, **Euler's number e**.

---

## 98.1 The Idea of a Limit
**lim x→a f(x) = L** means: f(x) gets as close to L as we like by taking x close enough to a (but x ≠ a). The value f(a) itself, or whether it exists, does not matter.

**Example 98.1.** f(x) = (x² − 4)/(x − 2) is undefined at x = 2.

- For x ≠ 2, factor: (x − 2)(x + 2)/(x − 2) = x + 2.
- So f has the graph of y = x + 2 with a **hole** at (2, 4), and lim x→2 f(x) = **4**.

![A limit at a hole](assets/ch098-hole.svg)

### Numerical estimates
**Example 98.2.** Estimate lim x→0 (sin x)/x (x in radians).

- Evaluate at x = ±0.1, ±0.01, ±0.001: the values are 0.998334, 0.999983, 0.9999998.
- They approach **1** from both sides.

![Table of values](assets/ch098-table.svg)

A table suggests a limit but does not prove it; algebra or a theorem is needed.

### The ε–δ definition (a first look)
lim x→a f(x) = L means: **for every ε > 0 there is a δ > 0 such that 0 < |x − a| < δ implies |f(x) − L| < ε.** ε is the tolerance allowed around L; δ is how close x must be to a to guarantee it.

![The epsilon-delta picture](assets/ch098-epsdelta.svg)

**Example 98.3.** Prove lim x→3 (2x − 1) = 5. |(2x − 1) − 5| = 2|x − 3| < ε whenever |x − 3| < ε/2, so **δ = ε/2** works.

**Example 98.4.** Prove lim x→2 x² = 4.

- |x² − 4| = |x − 2||x + 2|.
- If |x − 2| < 1 then 1 < x < 3 and |x + 2| < 5, so |x² − 4| < 5|x − 2|.
- Choose **δ = min(1, ε/5)**.

---

## 98.2 Limit Laws
If lim f = L and lim g = M (as x → a), then:
- lim (f ± g) = L ± M; lim (c·f) = cL; lim (f·g) = LM;
- lim (f/g) = L/M if M ≠ 0;
- lim fⁿ = Lⁿ; lim ⁿ√f = ⁿ√L (L ≥ 0 if n even).
For polynomials and rational functions with nonzero denominator, **direct substitution** works: lim x→a f(x) = f(a).

**Example 98.5.** lim x→2 (3x² − x) = 3(4) − 2 = **10**.

---

## 98.3 Algebraic Techniques
If substitution gives 0/0 (an **indeterminate form**), simplify first.

**Factoring.** Example 98.6: lim x→−2 (x² + 3x + 2)/(x + 2) = lim (x + 1)(x + 2)/(x + 2) = lim (x + 1) = **−1**.
Example 98.7: lim x→1 (x³ − 1)/(x − 1) = lim (x² + x + 1) = **3**. In general lim x→a (xⁿ − aⁿ)/(x − a) = n aⁿ⁻¹.
Example 98.8: lim x→2 (x² + x − 6)/(x − 2) = lim (x + 3) = **5**.

**Rationalizing.** Example 98.9: lim x→0 (√(x + 4) − 2)/x. Multiply by the conjugate:
(√(x + 4) − 2)(√(x + 4) + 2) / [x(√(x + 4) + 2)] = x / [x(√(x + 4) + 2)] = 1/(√(x + 4) + 2) → 1/4.
The limit is **1/4**.
Example 98.10: lim x→0 (√(x + 9) − 3)/x = **1/6** (same idea).

**Complex fractions.** Example 98.11: lim h→0 (1/(2 + h) − 1/2)/h. Combine: (2 − (2 + h))/(2(2 + h)h) = −h/(2h(2 + h)) = −1/(2(2 + h)) → **−1/4**.

**Special limits.** lim x→0 (sin x)/x = 1 and lim x→0 (1 − cos x)/x = 0.
Example 98.12: lim x→0 (sin 3x)/x = lim 3·(sin 3x)/(3x) = **3**.
Example 98.13: lim x→0 (sin 5x)/(sin 2x) = lim [(sin 5x)/(5x)]·[(2x)/(sin 2x)]·(5/2) = **5/2**.
Example 98.14: lim x→0 (tan 3x)/(sin 5x) = (3/5)·(1/cos 0) = **3/5**.

---

## 98.4 The Squeeze Theorem and sin x / x
**Squeeze Theorem.** If g(x) ≤ f(x) ≤ h(x) near a (except possibly at a) and lim g = lim h = L, then lim f = L.

![The squeeze](assets/ch098-squeeze.svg)

**Example 98.15 (x sin(1/x)).** −|x| ≤ x sin(1/x) ≤ |x| and both bounds → 0, so lim x→0 x sin(1/x) = **0**.

- (Without the factor x the limit of sin(1/x) does not exist: it oscillates between −1 and 1 infinitely often.)

**Proof that lim x→0 (sin x)/x = 1.** For 0 < x < π/2, compare areas in the unit circle: triangle OAP < sector OAP < triangle OAT, i.e.
½ sin x < ½ x < ½ tan x.
Divide by ½ sin x: 1 < x/sin x < 1/cos x, so cos x < (sin x)/x < 1. As x → 0⁺, cos x → 1, so by the squeeze (sin x)/x → 1; since (sin x)/x is even the left-hand limit is the same. ∎

![Squeezing sin x / x](assets/ch098-sinsqueeze.svg)

**Consequence.** (1 − cos x)/x² = (sin²x)/(x²(1 + cos x)) → 1·(1/2) = **1/2**, so (1 − cos x)/x = x · (1 − cos x)/x² → 0.

---

## 98.5 The Number e and Exponential Limits
**Definition of e.** (1 + 1/n)ⁿ increases toward a limit as n → ∞: 2.5937 (n = 10), 2.7169 (n = 1000), 2.71828 (n = 10⁶). This limit is **e ≈ 2.718281828**.

**Compound interest.** $1000 at 5% for 10 years: monthly compounding gives 1000(1 + 0.05/12)¹²⁰ ≈ $1647.01; continuous compounding gives 1000e^0.5 ≈ $1648.72. More frequent compounding has a ceiling.

**Standard limits** (proved in calculus; the first by substituting x = 1/n):
- lim x→∞ (1 + 1/x)ˣ = e; more generally lim x→∞ (1 + k/x)ˣ = eᵏ.
- lim x→0 (eˣ − 1)/x = 1;
- lim x→0 ln(1 + x)/x = 1;
- lim x→0 (aˣ − 1)/x = ln a.

Numerical evidence: (e^0.001 − 1)/0.001 = 1.0005; ln(1.001)/0.001 = 0.9995; (2^0.001 − 1)/0.001 = 0.6934 ≈ ln 2.

**Example 98.16.** lim x→∞ (1 + 2/x)ˣ = **e²** ≈ 7.389.
**Example 98.17.** lim x→0 (e^(3x) − 1)/x = 3 · lim (e^(3x) − 1)/(3x) = **3**.
**Example 98.18.** lim x→0 (eˣ − 1 − x)/x² = **1/2** (use the series eˣ = 1 + x + x²/2 + …; numerically 0.50017 at x = 0.001).

---

## 98.6 One-Sided Limits
lim x→a⁻ is the limit from the left; lim x→a⁺ from the right. The two-sided limit exists **only if both one-sided limits exist and are equal**.

**Example 98.19.** f(x) = x + 1 for x < 2; f(x) = 6 − x for x ≥ 2.

- Left limit: 3.
- Right limit: 4.
- Since 3 ≠ 4, lim x→2 f(x) **does not exist** (a **jump**).

![Jump discontinuity](assets/ch098-jump.svg)

**Example 98.20 (parking fees).** A garage charges $5 for the first hour (or part) and $3 for each additional hour (or part).

- Piecewise: C(t) = 5 for 0 < t ≤ 1 and 8 for 1 < t ≤ 2.
- Left limit: as t → 1⁻, C → 5.
- Right limit: as t → 1⁺, C → 8.
- The limit at t = 1 does not exist.

**Example 98.21 (absolute value).** lim x→0 |x|/x: from the right |x|/x = 1, from the left −1. The limit **does not exist**.

---

## 98.7 Continuity
f is **continuous at a** if (1) f(a) is defined, (2) lim x→a f(x) exists, and (3) the limit equals f(a). Types of discontinuity:
- **Removable:** the limit exists but differs from f(a) or f(a) is undefined (a hole).
- **Jump:** one-sided limits differ.
- **Infinite:** f → ±∞ (vertical asymptote).

Polynomials, sines, cosines, exponentials are continuous everywhere; rational functions are continuous except where the denominator is 0. Sums, products, quotients (denominator ≠ 0) and **compositions** of continuous functions are continuous.

**Example 98.22.** Find k so f(x) = x² + k (x < 2), f(x) = 3x − 1 (x ≥ 2) is continuous.

- Left limit 4 + k; f(2) = 5.
- Need 4 + k = 5, so **k = 1**.

**Example 98.23 (removing a hole).** f(x) = (x² − 9)/(x − 3) for x ≠ 3. Define f(3) = 6 to make f continuous: lim x→3 (x + 3) = 6.

**Example 98.24.** Is f(x) = sin x/x for x ≠ 0, f(0) = 1 continuous at 0? Yes: lim sin x/x = 1 = f(0).

**Intermediate Value Theorem.** If f is continuous on [a, b] and N is between f(a) and f(b), then f(c) = N for some c in [a, b].

![The Intermediate Value Theorem](assets/ch098-ivt.svg)

**Example 98.25.** f(x) = x³ + x − 1: f(0) = −1 < 0 < f(1) = 1, so there is a root in (0, 1).

- Since f(0.5) = −0.375 < 0, the root is in (0.5, 1).
- Bisection narrows it to **≈ 0.6823**.

**Example 98.26.** cos x = x has a solution in (0, 1): g(x) = cos x − x has g(0) = 1 > 0 and g(1) = cos 1 − 1 < 0; the root is **≈ 0.7391**.

---

## 98.8 Infinite Limits and Vertical Asymptotes
lim x→a f(x) = ∞ means f grows without bound near a. The line x = a is then a **vertical asymptote**.

**Example 98.27.** f(x) = 1/(x − 1)². Near x = 1 the denominator is a tiny positive number, so lim x→1 f(x) = **+∞**.
For g(x) = 1/(x − 1): lim x→1⁺ = +∞ but lim x→1⁻ = −∞, so the two-sided limit does not exist.

![Vertical asymptote](assets/ch098-vertical.svg)

---

## 98.9 Limits at Infinity
lim x→∞ f(x) = L means f(x) → L as x grows without bound; y = L is a **horizontal asymptote**. For rational functions, divide numerator and denominator by the highest power of x in the denominator; terms like c/xⁿ → 0.

**Example 98.28.** lim x→∞ (3x² + 1)/(5x² − x) = lim (3 + 1/x²)/(5 − 1/x) = **3/5**.
**Example 98.29.** lim x→∞ (4x + 1)/(x² + 3) = lim (4/x + 1/x²)/(1 + 3/x²) = **0**.
**Example 98.30.** lim x→∞ (2x + 1)/(x + 1) = **2**.
**Example 98.31.** lim x→∞ (√(x² + 3x) − x) = lim 3x/(√(x² + 3x) + x) = 3/(√(1 + 3/x) + 1) = **3/2**.

![A horizontal asymptote](assets/ch098-infinity.svg)

**Rule of thumb for rational functions** (degree of numerator n, of denominator m): n < m gives 0; n = m gives the ratio of leading coefficients; n > m gives ±∞ (and a slant asymptote when n = m + 1, Chapter 86).

**Application.** Population P(t) = 1000t/(t + 4) rabbits. P(96) = 960 and lim t→∞ P(t) = 1000, the carrying capacity.

---

## 98.10 Limits and Rates of Change
Average rate of change of f over [a, a + h] is the slope of a **secant line**: (f(a + h) − f(a))/h. The **instantaneous rate** is the limit as h → 0: the slope of the **tangent line**. (This limit is the derivative, studied in Calculus.)

**Example 98.32.** f(x) = x² at a = 1: ((1 + h)² − 1)/h = (2h + h²)/h = 2 + h → **2** as h → 0.

![Secants approaching the tangent](assets/ch098-secant.svg)

**Example 98.33 (physics).** A falling ball has s(t) = 5t² m. Average velocity on [2, 2 + h]: (5(2 + h)² − 20)/h = 20 + 5h → **20 m/s** at t = 2.

**Example 98.34.** The slope of f(x) = √x at x = 4: (√(4 + h) − 2)/h = 1/(√(4 + h) + 2) → **1/4**. (Numerically 0.2500000 at h = 10⁻⁶.)

**Preview (L'Hôpital's Rule, calculus).** For 0/0 or ∞/∞ forms, lim f/g = lim f′/g′ when the right side exists. For example lim x→0 sin x/x = lim cos x/1 = 1. (We proved this limit without calculus above, which is needed because L'Hôpital uses the derivative of sin x, which itself depends on this limit.)

---

## Common Mistakes
1. Believing lim x→a f(x) must equal f(a). That is true only if f is continuous.
2. Substituting and writing 0/0 = 0 (or 1). 0/0 means "simplify more".
3. Saying a limit "= ∞" is a number. It describes unbounded behavior; the limit technically does not exist.
4. Ignoring one-sided limits at jumps and absolute values.
5. Canceling terms instead of factors.
6. Evaluating limits at infinity by "plugging in ∞". Divide by the highest power instead.
7. Using (sin x)/x → 1 with x in degrees. It requires radians.
8. Thinking (1 + 1/x)ˣ → 1 because 1 + 1/x → 1: the exponent also grows, and the result is e.

---

## Practice Sets

### Level A — Skills
1. Use a table to estimate lim x→3 (x² − 9)/(x − 3), then confirm algebraically.
2. Evaluate lim x→2 (3x² − x).
3. Evaluate lim x→1 (x³ − 1)/(x − 1).
4. Evaluate lim x→0 (√(x + 4) − 2)/x.
5. Evaluate lim x→−2 (x² + 3x + 2)/(x + 2).
6. Evaluate (a) lim x→∞ (3x² + 1)/(5x² − x) (b) lim x→∞ (4x + 1)/(x² + 3).
7. Evaluate (a) lim x→0 (sin 3x)/x (b) lim x→0 (tan x)/x.
8. For f(x) = x + 1 (x < 2), 6 − x (x ≥ 2): find both one-sided limits at 2, f(2), and say whether lim x→2 f(x) exists.
9. Find lim x→1⁺ 1/(x − 1) and lim x→1⁻ 1/(x − 1).
10. Classify the discontinuity at the given point: (a) (x² − 1)/(x − 1) at x = 1 (b) 1/(x − 2) at x = 2 (c) the piecewise f in Problem 8 at x = 2.
11. Evaluate lim x→2 (x² + x − 6)/(x − 2) and lim x→0 (√(x + 9) − 3)/x.
12. Evaluate lim x→0 (sin 5x)/(sin 2x) and lim x→0 (tan 3x)/(sin 5x).
13. Evaluate lim x→0 (e^(3x) − 1)/x and lim x→∞ (1 + 2/x)ˣ.

### Level B — Applications
14. Find k so that f(x) = x² + k (x < 2), 3x − 1 (x ≥ 2) is continuous.
15. A ball falls s(t) = 5t² m. Find the average velocity on [2, 2 + h] and the instantaneous velocity at t = 2.
16. A population is P(t) = 1000t/(t + 4). Find P(96) and lim t→∞ P(t).
17. A drug concentration is C(t) = 5t/(t² + 1) mg/L. Find lim t→∞ C(t) and interpret.
18. Show f(x) = x³ + x − 1 has a root in (0.5, 1).
19. A garage charges $5 for the first hour or part and $3 per additional hour or part. Find lim t→1⁻ C(t) and lim t→1⁺ C(t).
20. Find the slope of the tangent to f(x) = √x at x = 4 as a limit.
21. $1000 is invested at 5% for 10 years. Compare monthly compounding with continuous compounding.
22. Define f(3) so that f(x) = (x² − 9)/(x − 3) is continuous at 3.
23. Show that cos x = x has a solution in (0, 1).
24. Evaluate lim x→0 |x|/x, or show it does not exist.
25. Evaluate lim x→∞ (√(x² + 3x) − x).
26. A circle of radius r has area A(r) = πr². Find the instantaneous rate dA/dr at r = 3 as a limit of (A(3 + h) − A(3))/h.

### Level C — Challenge / HOTS
27. Evaluate lim x→0 (1 − cos x)/x².
28. Evaluate lim x→∞ (√(x² + x) − x).
29. Show lim x→0 x sin(1/x) = 0 (squeeze theorem).
30. Prove from the definition that lim x→3 (2x − 1) = 5: for each ε > 0, find δ.
31. Prove from the definition that lim x→2 x² = 4 (find δ in terms of ε).
32. Prove that lim x→0 (sin x)/x = 1 using the area inequality ½ sin x < ½ x < ½ tan x.
33. Show that lim x→0 sin(1/x) does not exist.
34. Evaluate lim x→0 (1 − cos 2x)/(x sin x).
35. Does f(x) = (x³ − 8)/(x − 2) have a removable discontinuity at x = 2? Find lim and define f(2) to repair it.
36. A continuous function f maps [0, 1] into [0, 1]. Prove that f(c) = c for some c in [0, 1] (a fixed point). (Hint: apply the IVT to g(x) = f(x) − x.)

---

## Chapter Summary
- lim x→a f(x) = L describes where f is heading, not the value at a. Formally: for each ε there is a δ.
- Substitute first; if 0/0, factor or rationalize.
- Two-sided limit exists ⇔ both one-sided limits exist and agree.
- Squeeze Theorem; sin x/x → 1 (radians); (1 − cos x)/x² → 1/2; (1 + 1/x)ˣ → e; (eˣ − 1)/x → 1; ln(1 + x)/x → 1.
- Continuous: f(a) defined, limit exists, equals f(a). Types: removable, jump, infinite. IVT guarantees roots.
- Infinite limits → vertical asymptotes; limits at infinity → horizontal asymptotes.
- Instantaneous rate of change = limit of secant slopes.

---

## Answer Key
1. Values near x = 3 approach 6 (e.g. x = 2.99 gives 5.99, x = 3.01 gives 6.01); algebraically (x + 3) → 6.
2. 10.
3. 3.
4. 1/4.
5. −1.
6. (a) 3/5 (b) 0.
7. (a) 3 (b) 1 (tan x/x = (sin x/x)(1/cos x) → 1·1).
8. Left limit 3; right limit 4; f(2) = 4; the limit does not exist.
9. +∞; −∞.
10. (a) removable (hole at (1, 2)) (b) infinite (vertical asymptote) (c) jump.
11. 5; 1/6.
12. 5/2; 3/5.
13. 3; e² ≈ 7.389.
14. k = 1.
15. 20 + 5h m/s; 20 m/s.
16. P(96) = 96000/100 = 960; limit 1000.
17. 0: the drug is eventually cleared from the body.
18. f(0.5) = −0.375 < 0 and f(1) = 1 > 0; f is continuous, so by the IVT a root lies in (0.5, 1) (≈ 0.6823).
19. 5 and 8 (so the limit at t = 1 does not exist).
20. (√(4 + h) − 2)/h = 1/(√(4 + h) + 2) → 1/4.
21. Monthly: 1000(1 + 0.05/12)¹²⁰ ≈ $1647.01; continuous: 1000e^0.5 ≈ $1648.72.
22. f(3) = 6.
23. g(x) = cos x − x: g(0) = 1 > 0, g(1) = cos 1 − 1 ≈ −0.46 < 0; by the IVT a root exists (≈ 0.7391).
24. Right-hand limit 1, left-hand limit −1: does not exist.
25. 3/2.
26. (π(3 + h)² − 9π)/h = π(6 + h) → 6π ≈ 18.85 (the circumference 2πr at r = 3).
27. Multiply by (1 + cos x): (1 − cos²x)/(x²(1 + cos x)) = (sin x/x)²/(1 + cos x) → 1/2.
28. Multiply by the conjugate: x/(√(x² + x) + x) = 1/(√(1 + 1/x) + 1) → 1/2.
29. −|x| ≤ x sin(1/x) ≤ |x| and both bounds → 0, so the limit is 0.
30. |(2x − 1) − 5| = 2|x − 3| < ε whenever |x − 3| < ε/2, so δ = ε/2 works.
31. δ = min(1, ε/5) (see Example 98.4).
32. See Section 98.4: dividing by ½ sin x gives cos x < (sin x)/x < 1 and squeeze. ∎
33. Along x = 1/(nπ), sin(1/x) = 0; along x = 1/(π/2 + 2nπ), sin(1/x) = 1. Both sequences → 0 but give different limits (0 and 1), so the limit does not exist.
34. 1 − cos 2x = 2 sin²x, so the quotient is 2 sin²x/(x sin x) = 2 (sin x)/x → 2.
35. For x ≠ 2, (x³ − 8)/(x − 2) = x² + 2x + 4 → 12. Defining f(2) = 12 removes the discontinuity.
36. g(x) = f(x) − x is continuous with g(0) = f(0) ≥ 0 and g(1) = f(1) − 1 ≤ 0 (since f maps into [0, 1]). If either is 0 we are done; otherwise g changes sign and the IVT gives c with g(c) = 0, i.e. f(c) = c.
