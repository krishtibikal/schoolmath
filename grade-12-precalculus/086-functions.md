# Chapter 86 — Advanced Functions and Inverses
*Grade 12 Precalculus*

## Learning Goals
By the end of this chapter you will be able to:
- Describe relations and functions with the language of Cartesian products, domain, codomain and range.
- Find domains and ranges, and work with the standard real functions (modulus, signum, greatest integer, piecewise).
- Add, subtract, multiply and divide functions, and state the domain of each result.
- Recognize even and odd functions and split any function into an even part and an odd part.
- Describe and apply transformations: shifts, stretches, reflections, f(|x|) and |f(x)|.
- Build composite functions and find their domains; decompose a composite into simpler functions.
- Decide whether a function is one-to-one and find its inverse algebraically and graphically; prove (f ∘ g)⁻¹ = g⁻¹ ∘ f⁻¹.
- Use the Division Algorithm, Remainder Theorem, Factor Theorem, Rational Root Theorem and the relation between zeros and coefficients to analyze polynomials.
- Find vertical, horizontal and slant asymptotes and holes of rational functions.
- Use exponential and logarithmic functions as inverses, prove the log laws, and solve exponential and logarithmic equations.

## Vocabulary
**Cartesian product**, **relation**, **domain**, **codomain**, **range**, **piecewise function**, **modulus (absolute value) function**, **signum function**, **greatest integer (floor) function**, **composition**, **one-to-one (injective)**, **horizontal line test**, **inverse function**, **even / odd function**, **end behavior**, **zero (root)**, **multiplicity**, **Division Algorithm**, **Remainder Theorem**, **Factor Theorem**, **rational root**, **vertical / horizontal / slant asymptote**, **hole**, **logarithm**, **change of base**.

---

## 86.1 Relations and Functions: the Language
Before we study fancy functions, we fix the language. In many books these ideas begin with *sets* and the *Cartesian product*; in U.S. courses they usually begin with "input–output rules". They are the same idea.

**Cartesian product.** For sets A and B, **A × B** is the set of all ordered pairs (a, b) with a ∈ A and b ∈ B. If A has m elements and B has n elements, then A × B has **mn** elements.

**Relation.** A **relation from A to B** is any subset R of A × B. We write a R b when (a, b) ∈ R.

**Function.** A function f from A to B (written f: A → B) is a relation in which **every** element of A appears as the first member of **exactly one** pair. We call A the **domain**, B the **codomain**, and the set of actual outputs {f(a) : a ∈ A} the **range** (the range is a subset of the codomain, and may be smaller).

**Example 86.1.** Let A = {1, 2, 3} and B = {a, b}.
- A × B has 3 × 2 = 6 pairs: (1,a), (1,b), (2,a), (2,b), (3,a), (3,b).
- Every subset of A × B is a relation, so there are 2⁶ = **64** relations from A to B.
- A function must choose one of the 2 outputs for each of the 3 inputs, so there are 2³ = **8** functions from A to B. In general there are n^m functions from an m-element set to an n-element set.

**Vertical line test.** A graph in the plane is the graph of a function exactly when every vertical line meets it at most once (one output per input).

**Example 86.2.** Is {(1, 2), (2, 3), (3, 2), (4, 5)} a function?

- Yes: no first coordinate repeats (the output 2 appearing twice is allowed).
- Second set: {(1, 2), (1, 3)} is not a function, since the input 1 has two outputs.

---

## 86.2 Function Notation, Domain and Range
We write y = f(x). When a function is given by a formula and no domain is stated, the **natural domain** is the largest set of real numbers for which the formula makes sense.

Three restrictions to check for real-valued functions:
1. No division by zero.
2. No even root (√, ⁴√) of a negative number.
3. The input of a logarithm must be positive.

**Example 86.3.** Find the domain of (a) f(x) = √(2x − 6), (b) g(x) = (x + 1)/(x² − 9), (c) h(x) = ln(5 − x), (d) k(x) = √(x² − 5x + 6).
(a) Need 2x − 6 ≥ 0 → x ≥ 3. Domain [3, ∞).
(b) Need x² − 9 ≠ 0 → x ≠ 3 and x ≠ −3. Domain: all reals except ±3.
(c) Need 5 − x > 0 → x < 5. Domain (−∞, 5).
(d) Need (x − 2)(x − 3) ≥ 0. A sign chart gives x ≤ 2 or x ≥ 3. Domain (−∞, 2] ∪ [3, ∞).

**Example 86.4.** If f(x) = 3x² − 2x + 1, find f(−2) and f(a + 1).
f(−2) = 3(4) + 4 + 1 = **17**.
f(a + 1) = 3(a + 1)² − 2(a + 1) + 1 = 3a² + 6a + 3 − 2a − 2 + 1 = **3a² + 4a + 2**.

### Finding the range
Three dependable methods:
1. **Complete the square** for quadratics.
2. **Solve for x** in terms of y and see which y are possible.
3. **Use the graph / known bounds** (|sin x| ≤ 1, x² ≥ 0, ...).

**Example 86.5.** Find the range of (a) f(x) = x² − 4x + 1, (b) g(x) = (2x + 1)/(x − 3), (c) h(x) = √(9 − x²).
(a) f(x) = (x − 2)² − 3 ≥ −3, and every value ≥ −3 is attained. Range **[−3, ∞)**.
(b) Put y = (2x + 1)/(x − 3). Then xy − 3y = 2x + 1, so x(y − 2) = 3y + 1 and x = (3y + 1)/(y − 2). This exists for every y ≠ 2. Range **all reals except 2** (this is the horizontal asymptote).
(c) The domain is [−3, 3]. There 0 ≤ 9 − x² ≤ 9 so 0 ≤ h ≤ 3. Range **[0, 3]** (the upper half of a circle of radius 3).

---

## 86.3 Standard Real Functions
Every serious calculus course keeps a small "zoo" of basic functions. You should recognize each graph at a glance.

| Function | Rule | Domain | Range |
|---|---|---|---|
| Identity | f(x) = x | ℝ | ℝ |
| Constant | f(x) = c | ℝ | {c} |
| Modulus (absolute value) | f(x) = \|x\| = x if x ≥ 0, −x if x < 0 | ℝ | [0, ∞) |
| Signum | sgn x = 1 if x > 0, 0 if x = 0, −1 if x < 0 | ℝ | {−1, 0, 1} |
| Greatest integer (floor) | ⌊x⌋ (some books write [x]) = greatest integer ≤ x | ℝ | ℤ |
| Reciprocal | f(x) = 1/x | ℝ∖{0} | ℝ∖{0} |
| Square root | f(x) = √x | [0, ∞) | [0, ∞) |
| Quadratic / cubic | x², x³ | ℝ | [0, ∞) ; ℝ |

**Greatest integer function.** ⌊3.7⌋ = 3, ⌊−2.3⌋ = −3 (not −2!), ⌊5⌋ = 5. On each interval [n, n + 1) the function is the constant n, so its graph is a staircase with jumps at every integer.

**Example 86.6.** Solve ⌊x⌋ = −2. We need −2 ≤ x < −1: the solution set is **[−2, −1)**.
Solve ⌊2x − 1⌋ = 3: 3 ≤ 2x − 1 < 4 → 4 ≤ 2x < 5 → **2 ≤ x < 2.5**.

### Algebra of functions
If f and g have domains D_f and D_g, then
- (f ± g)(x) = f(x) ± g(x) and (fg)(x) = f(x)g(x) have domain D_f ∩ D_g;
- (f/g)(x) = f(x)/g(x) has domain {x ∈ D_f ∩ D_g : g(x) ≠ 0}.

**Example 86.7.** f(x) = √(x − 1) and g(x) = √(5 − x). D_f = [1, ∞), D_g = (−∞, 5].
(f + g) and (fg) have domain [1, 5]. (f/g)(x) = √((x − 1)/(5 − x)) has domain **[1, 5)**, because g(5) = 0.

---

## 86.4 Piecewise, Even and Odd Functions
A **piecewise function** uses different rules on different parts of the domain.

**Example 86.8.** f(x) = x + 2 if x < 1; f(x) = x² if x ≥ 1.

- Evaluate: f(−3) = −1, f(1) = 1, f(4) = 16.
- Jump: at x = 1 the left piece approaches 3 but f(1) = 1, so the graph has a jump.

![Piecewise function with a jump](assets/ch086-piecewise.svg)

**Even and odd functions.** f is **even** if f(−x) = f(x) for all x in the domain (graph symmetric about the y-axis) and **odd** if f(−x) = −f(x) (graph symmetric about the origin). The domain must itself be symmetric about 0.

![Even and odd functions](assets/ch086-parity.svg)

**Example 86.9.** Classify (a) x² (b) x³ − x (c) x² + x (d) |x|·x (e) cos x + x sin x.
(a) (−x)² = x²: even. (b) (−x)³ − (−x) = −(x³ − x): odd. (c) f(−x) = x² − x equals neither f(x) nor −f(x): **neither**. (d) (−x)|−x| = −x|x|: odd. (e) cos(−x) + (−x)sin(−x) = cos x + x sin x: even.

**Even–odd decomposition.** Every function whose domain is symmetric can be written uniquely as even + odd:
f(x) = ½[f(x) + f(−x)] + ½[f(x) − f(−x)].
For f(x) = 2x³ − 3x² + x: even part −3x², odd part 2x³ + x. For f(x) = eˣ the parts are cosh x = (eˣ + e⁻ˣ)/2 and sinh x = (eˣ − e⁻ˣ)/2.

---

## 86.5 Transformations of Graphs
Starting from y = f(x), the graph of y = a·f(b(x − h)) + k is obtained by:
- shifting **right h**, **up k** (h, k can be negative);
- stretching vertically by |a| and reflecting in the x-axis if a < 0;
- compressing horizontally by 1/|b| (reflecting in the y-axis if b < 0).

**Why it works:** y = f(x − h) gives the same output at x = h that f gave at x = 0, so every point moves h units to the right.

**Example 86.10.** Describe g(x) = −2|x + 1| + 3.

- Start with |x|: shift left 1, stretch vertically by 2, reflect in the x-axis, shift up 3.
- The vertex is (−1, 3) and the graph opens downward.

![Transformations of the square root function](assets/ch086-transform.svg)

**Two "absolute value" transformations.**
- **y = |f(x)|:** keep the part of the graph above the x-axis and reflect the part below it upward.
- **y = f(|x|):** keep the part for x ≥ 0 and replace the part for x < 0 by its mirror image in the y-axis (the result is always even).

**Example 86.11.** Compare |f(x)| and f(|x|) for f(x) = x − 2.

- |f(x)| = |x − 2| has a V at (2, 0).
- f(|x|) = |x| − 2 has a V at (0, −2) and x-intercepts ±2.

**Example 86.12 (order matters).** Describe y = 3f(2x) versus y = f(2x) + 3 for f(x) = x².

- The first is 3·4x² = 12x², a vertical stretch of the compressed graph.
- The second is 4x² + 3: compress, then shift up 3.
- The order "stretch/compress first, shift last" is the safe rule.

---

## 86.6 Composition of Functions
The **composite** (f ∘ g)(x) = f(g(x)): apply g first, then f. The domain consists of x in the domain of g such that g(x) is in the domain of f.

![Composition machine](assets/ch086-composition.svg)

**Example 86.13.** Let f(x) = 2x − 3 and g(x) = x² + 1.
- (f ∘ g)(x) = 2(x² + 1) − 3 = **2x² − 1**.
- (g ∘ f)(x) = (2x − 3)² + 1 = **4x² − 12x + 10**.
- (g ∘ f)(2) = g(1) = 2, while (f ∘ g)(2) = 7.
- Conclusion: composition is **not commutative**.

**Example 86.14 (domains).** f(x) = √x, g(x) = x − 4. (f ∘ g)(x) = √(x − 4): domain x ≥ 4. (g ∘ f)(x) = √x − 4: domain x ≥ 0.
For f(x) = 1/(x − 1), g(x) = 1/x: (f ∘ g)(x) = 1/(1/x − 1) = x/(1 − x). Domain: x ≠ 0 (g undefined) and x ≠ 1 (then g(x) = 1, which f cannot accept). Note that simplifying first would hide x ≠ 0.

**Example 86.15 (decomposing).** h(x) = (3x² + 1)⁵ = f(g(x)) with g(x) = 3x² + 1 and f(u) = u⁵.

- Likewise √(ln x) = f(g(x)) with g = ln x, f = √.
- Decomposing is the first step of the chain rule in calculus.

**Example 86.16 (application).** A circular ripple has radius r(t) = 3t cm at time t seconds.

- Its area is A(r) = πr².
- Compose: A(r(t)) = π(3t)² = 9πt².
- At t = 2: 36π ≈ 113.1 cm².

**Associativity.** Composition is associative: (f ∘ g) ∘ h = f ∘ (g ∘ h), because both send x to f(g(h(x))). The identity function I(x) = x satisfies f ∘ I = I ∘ f = f.

---

## 86.7 Inverse Functions
Functions f and g are **inverses** if f(g(x)) = x and g(f(x)) = x. We write g = f⁻¹. (Note f⁻¹(x) is not 1/f(x).) The inverse "undoes" f: it swaps inputs and outputs, so (a, b) on f means (b, a) on f⁻¹. Domain of f⁻¹ = range of f, and range of f⁻¹ = domain of f.

A function has an inverse function only if it is **one-to-one (injective)**: no output is repeated. Graphically, every horizontal line meets the graph at most once. Algebraically: f(x₁) = f(x₂) ⟹ x₁ = x₂.

![Horizontal line test](assets/ch086-hlt.svg)

**Finding an inverse.** 1) Write y = f(x). 2) Swap x and y. 3) Solve for y. 4) State the domain.

**Example 86.17.** f(x) = x³ − 4.

- Swap: x = y³ − 4 → y = ∛(x + 4).
- Inverse: f⁻¹(x) = **∛(x + 4)**.
- Check: f(f⁻¹(x)) = (∛(x + 4))³ − 4 = x ✓.

**Example 86.18 (rational).** f(x) = (2x + 1)/(x − 3).

- Swap: x = (2y + 1)/(y − 3) → xy − 3x = 2y + 1 → y(x − 2) = 3x + 1 → **f⁻¹(x) = (3x + 1)/(x − 2)**.
- Domain of f⁻¹: x ≠ 2, which matches the range found in Example 86.5(b).

**Example 86.19 (restricting the domain).** f(x) = x² − 4x + 1 is not one-to-one, but on x ≥ 2 it is.

- Complete the square: y = (x − 2)² − 3.
- Swap and solve: x = (y − 2)² − 3 → y = 2 + √(x + 3) (choose + because y ≥ 2).
- Inverse: f⁻¹(x) = 2 + √(x + 3), domain x ≥ −3.

**Example 86.20 (exponential).** f(x) = eˣ + 1 has range (1, ∞).

- Swap: x = e^y + 1 → y = ln(x − 1).
- Inverse: f⁻¹(x) = ln(x − 1), domain x > 1.

**Graphical fact:** the graphs of f and f⁻¹ are mirror images across the line y = x.

![f and its inverse](assets/ch086-inverse.svg)

**Theorem (inverse of a composite).** If f and g are invertible, then (f ∘ g)⁻¹ = g⁻¹ ∘ f⁻¹.
*Proof.* (g⁻¹ ∘ f⁻¹)((f ∘ g)(x)) = g⁻¹(f⁻¹(f(g(x)))) = g⁻¹(g(x)) = x, and similarly in the other order. ∎ (Socks and shoes: you put on socks then shoes, but undo shoes first.)
**Example 86.21.** f(x) = 2x + 1, g(x) = x³.

- f ∘ g = 2x³ + 1, with inverse ∛((x − 1)/2).
- Compare: g⁻¹(f⁻¹(x)) = ∛((x − 1)/2). ✓

---

## 86.8 Polynomial Functions
A polynomial p(x) = aₙxⁿ + … + a₀ has **end behavior** decided by its leading term aₙxⁿ: for even n both ends go the same way (up if aₙ > 0); for odd n the ends go opposite ways.

**Division Algorithm.** For polynomials p(x) and d(x) ≠ 0 there are unique q(x), r(x) with p(x) = d(x)·q(x) + r(x), where deg r < deg d (or r = 0). This is the polynomial version of Euclid's division lemma a = bq + r.

**Example 86.22 (long division).** Divide x⁴ + 2x³ − x + 5 by x² + x − 1.
x² · (x² + x − 1) = x⁴ + x³ − x². Subtract: x³ + x² − x + 5. Then x · (x² + x − 1) = x³ + x² − x. Subtract: **5**.
So quotient x² + x, remainder 5. Check: (x² + x − 1)(x² + x) + 5 = x⁴ + 2x³ + 0x² − x + 5 ✓.

**Remainder Theorem:** the remainder when p(x) is divided by (x − c) is p(c). (More generally, the remainder on division by ax + b is p(−b/a).)
**Factor Theorem:** (x − c) is a factor of p(x) exactly when p(c) = 0.

**Example 86.23.** Factor p(x) = x³ − 2x² − 5x + 6. Test c = 3: 27 − 18 − 15 + 6 = 0 ✓. Synthetic division by (x − 3):

3 | 1  −2  −5   6
  |     3   3  −6
  | 1   1  −2   0

So p(x) = (x − 3)(x² + x − 2) = (x − 3)(x + 2)(x − 1). Zeros: 3, −2, 1.

**Example 86.24 (remainder).** p(x) = 2x³ − 3x² + x − 5 divided by (x − 2): remainder p(2) = 16 − 12 + 2 − 5 = **1**.

**Example 86.25 (unknowns).** If p(x) = x³ + ax² + bx + 6 has (x − 2) as a factor and leaves remainder 3 when divided by (x − 3), find a and b.
p(2) = 0: 8 + 4a + 2b + 6 = 0 → 2a + b = −7.
p(3) = 3: 27 + 9a + 3b + 6 = 3 → 3a + b = −10.
Subtract: a = −3, then b = −1. So p(x) = x³ − 3x² − x + 6. Check p(2) = 8 − 12 − 2 + 6 = 0 ✓, p(3) = 27 − 27 − 3 + 6 = 3 ✓.

**Rational Root Theorem.** If p(x) = aₙxⁿ + … + a₀ has integer coefficients and p(r/s) = 0 with r/s in lowest terms, then r divides a₀ and s divides aₙ.
**Example 86.26.** p(x) = 2x³ − 3x² − 11x + 6.

- Candidates ±1, ±2, ±3, ±6, ±½, ±3/2.
- Try 3: 54 − 27 − 33 + 6 = 0 ✓.
- Divide: 2x³ − 3x² − 11x + 6 = (x − 3)(2x² + 3x − 2) = (x − 3)(2x − 1)(x + 2).
- Zeros: **3, ½, −2**.

**Zeros and coefficients (Vieta).** For a cubic ax³ + bx² + cx + d with zeros α, β, γ:
α + β + γ = −b/a, αβ + βγ + γα = c/a, αβγ = −d/a.
Check with Example 86.26: sum 3 + ½ − 2 = 3/2 = −(−3)/2 ✓; pairs 3/2 − 6 − 1 = −11/2 = c/a ✓; product −3 = −6/2 ✓.

**Descartes' Rule of Signs.** The number of positive zeros equals the number of sign changes in p(x), or is less than it by an even number; the same applies to p(−x) for negative zeros. For 2x³ − 3x² − 11x + 6 the signs are + − − +: two changes (2 or 0 positive zeros). p(−x) = −2x³ − 3x² + 11x + 6: − − + +, one change (1 negative zero). Matches 3, ½ (positive) and −2.

**Fundamental Theorem of Algebra.** A degree-n polynomial has exactly n complex zeros counting multiplicity. For real coefficients, non-real zeros come in conjugate pairs.

**Example 86.27.** Find all zeros of x⁴ − 2x³ + 6x² − 8x + 8 given that 1 + i is a zero.

- Conjugate zero: 1 − i is also a zero.
- Quadratic factor: (x − 1 − i)(x − 1 + i) = x² − 2x + 2.
- Divide: x⁴ − 2x³ + 6x² − 8x + 8 = (x² − 2x + 2)(x² + 4).
- Zeros: **1 ± i, ±2i**.

**Multiplicity.** A zero of even multiplicity touches the x-axis (and turns); odd multiplicity crosses.

![Zeros and multiplicity](assets/ch086-polyzeros.svg)

---

## 86.9 Rational Functions
A rational function is f(x) = p(x)/q(x).
- **Vertical asymptotes:** zeros of q(x) that are not also zeros of p(x). A common factor gives a **hole** instead.
- **Horizontal asymptote:** compare degrees. deg p < deg q → y = 0; deg p = deg q → y = ratio of leading coefficients; deg p > deg q → none.
- **Slant (oblique) asymptote:** exists when deg p = deg q + 1; divide to find the line.

**Example 86.28.** f(x) = (x + 1)/(x − 2).

- Vertical asymptote: x = 2.
- Horizontal asymptote: degrees equal with leading coefficients 1 and 1, so y = 1.
- Zero: x = −1.
- y-intercept: −1/2.

![Rational function with asymptotes](assets/ch086-rational.svg)

**Example 86.29.** f(x) = 3x²/(x² − 4): vertical asymptotes x = 2 and x = −2; horizontal asymptote y = 3.

**Example 86.30 (hole).** g(x) = (x² − x − 6)/(x² − 2x − 3) = (x − 3)(x + 2)/[(x − 3)(x + 1)].

- The factor (x − 3) cancels: **hole** at x = 3, where the reduced value is (3 + 2)/(3 + 1) = 5/4, so the hole is (3, 5/4).
- Vertical asymptote x = −1, horizontal asymptote y = 1, x-intercept −2, y-intercept 2.

**Example 86.31 (slant).** f(x) = (x² + 1)/(x − 1).

- Divide: x² + 1 = (x − 1)(x + 1) + 2, so f(x) = x + 1 + 2/(x − 1).
- As |x| → ∞ the fraction tends to 0, so the graph approaches the slant asymptote **y = x + 1**.
- The vertical asymptote is x = 1.

![Slant asymptote](assets/ch086-slant.svg)

**Rational inequality.** Solve (x − 1)/(x + 2) ≥ 0. Critical values x = 1 (numerator zero, included) and x = −2 (denominator zero, excluded). Sign chart: positive for x < −2, negative on (−2, 1), positive for x > 1. Solution: **(−∞, −2) ∪ [1, ∞)**.

(Splitting a rational function into simpler fractions, "partial fractions", is a key tool in integration and appears in the calculus chapters.)

---

## 86.10 Exponential and Logarithmic Functions
y = bˣ (b > 0, b ≠ 1) and y = log_b x are inverses: log_b(bˣ) = x and b^(log_b x) = x for x > 0.

**Laws of logarithms (and why).** Let M = b^m and N = b^n, so m = log_b M and n = log_b N.
- MN = b^(m+n), so **log_b(MN) = log_b M + log_b N**.
- M/N = b^(m−n), so **log_b(M/N) = log_b M − log_b N**.
- Mᵖ = b^(mp), so **log_b(Mᵖ) = p·log_b M**.
- **Change of base:** let y = log_b x, so x = bʸ. Take log_a of both sides: log_a x = y·log_a b, hence **log_b x = log_a x / log_a b** (ln x / ln b is the common choice). In particular log_a b · log_b a = 1.

![Exponential and logarithm](assets/ch086-explog.svg)

**Example 86.32.** Solve 5ˣ = 40: x = ln 40 / ln 5 ≈ 3.689/1.609 ≈ **2.292**.

**Example 86.33.** Solve log₂ x + log₂(x − 2) = 3.

- Combine: log₂[x(x − 2)] = 3 → x² − 2x = 8 → (x − 4)(x + 2) = 0.
- x = −2 is rejected (log of a negative), so **x = 4**.

**Example 86.34 (hidden quadratic).** Solve 4ˣ − 3·2ˣ − 4 = 0.

- Let u = 2ˣ > 0: u² − 3u − 4 = 0 → (u − 4)(u + 1) = 0.
- u = −1 is impossible, so 2ˣ = 4 and **x = 2**.

**Example 86.35 (different bases).** Solve 3^(2x−1) = 7ˣ.

- Take ln: (2x − 1) ln 3 = x ln 7 → x(2 ln 3 − ln 7) = ln 3 → x = ln 3/(2 ln 3 − ln 7) ≈ **4.371**.

**Example 86.36 (quotient of logs).** Solve log(x + 1) − log(x − 1) = 1 (base 10).

- Clear the logs: (x + 1)/(x − 1) = 10 → x + 1 = 10x − 10 → x = 11/9.
- Check: both x + 1 and x − 1 are positive, so **x = 11/9**.

**Example 86.37 (growth).** $1,500 at 4% compounded yearly: A = 1500(1.04)ᵗ. Doubling: 1.04ᵗ = 2 → t = ln 2/ln 1.04 ≈ 17.67 years.

**Example 86.38 (continuous growth).** $2,000 at 5% compounded continuously, A = 2000e^(0.05t).

- Solve for tripling: e^(0.05t) = 3, so t = ln 3/0.05 ≈ **21.97 years**.

**Example 86.39 (half-life).** Carbon-14 has half-life 5730 years: N = N₀(½)^(t/5730). A bone retains 30% of its C-14.

- Solve: (½)^(t/5730) = 0.3 → t = 5730·ln 0.3/ln 0.5 ≈ **9,953 years**.

**Example 86.40 (decibels).** Sound level L = 10 log(I/I₀) dB. Doubling the intensity adds 10 log 2 ≈ **3.01 dB**.

---

## Common Mistakes
1. Writing f⁻¹(x) = 1/f(x). The inverse is a different function.
2. Forgetting to check domains after composing or solving log equations (extraneous roots).
3. Shifting the wrong way: f(x − 3) moves the graph **right**.
4. Canceling a common factor in a rational function and forgetting the hole.
5. Assuming f ∘ g = g ∘ f.
6. Writing ⌊−2.3⌋ = −2. The floor goes **down**: it is −3.
7. Believing "(x − c) is a factor if p(−c) = 0". It is p(**c**) = 0.
8. Using log(M + N) = log M + log N. Only products become sums.
9. Reading the horizontal asymptote as a value the graph can never reach: a rational function may cross it (it just approaches it at the ends).

---

## Practice Sets

### Level A — Skills
1. If A = {1, 2, 3, 4} and B = {x, y, z}, find |A × B|, the number of relations from A to B, and the number of functions from A to B.
2. Which of these are functions? (a) {(1, 5), (2, 5), (3, 6)} (b) {(1, 5), (1, 6)} (c) the graph of x² + y² = 4.
3. For f(x) = 3x² − 2x + 1 find f(−2) and f(a + 1).
4. Find the domain: (a) √(2x − 6) (b) (x + 1)/(x² − 9) (c) ln(5 − x) (d) √(x² − 5x + 6).
5. Find the range: (a) f(x) = x² − 4x + 1 (b) g(x) = (2x + 1)/(x − 3) (c) h(x) = √(9 − x²).
6. Evaluate ⌊4.9⌋, ⌊−0.5⌋, ⌊−3⌋ and solve ⌊x⌋ = 4 and ⌊2x − 1⌋ = 3.
7. For f(x) = √(x − 1), g(x) = √(5 − x) state the domains of f + g, fg and f/g.
8. Classify as even, odd or neither: x⁴ − 3x² + 1, x⁵ + x, x² + x, x|x|, cos x + x sin x.
9. If f(x) = 2x − 3 and g(x) = x² + 1, find (f ∘ g)(x), (g ∘ f)(x) and (g ∘ f)(2).
10. Find the inverse of f(x) = (2x + 1)/(x − 3) and of f(x) = x³ − 4.
11. Describe the transformations of g(x) = −2|x + 1| + 3 and give its vertex. Sketch y = |x − 2| and y = |x| − 2.
12. Divide x⁴ + 2x³ − x + 5 by x² + x − 1. Find the quotient and remainder.
13. Factor x³ − 2x² − 5x + 6 completely and list the zeros. Find the remainder when 2x³ − 3x² + x − 5 is divided by x − 2.
14. Find all asymptotes (vertical, horizontal or slant) and holes of: (a) 3x²/(x² − 4) (b) (x² − x − 6)/(x² − 2x − 3) (c) (x² + 1)/(x − 1).
15. Evaluate: log₃ 81, log₂(1/8), log 0.001. Solve 5ˣ = 40 to three decimals.

### Level B — Applications
16. For f(x) = x + 2 (x < 1), f(x) = x² (x ≥ 1) find f(−3), f(1), f(4) and the left-hand and right-hand values near x = 1.
17. A ripple's radius is r = 3t cm. Write its area as a function of t and find the area at t = 2 s.
18. Fahrenheit from Celsius: F = (9/5)C + 32. Find the inverse and convert 86°F.
19. $1,500 earns 4% interest compounded yearly. After how many years does it reach $3,000? Repeat for continuous compounding at 4%.
20. A box is made from a 12 in. square by cutting x-inch squares from the corners. Show V(x) = x(12 − 2x)², find its domain, and compute V(1), V(2), V(3).
21. The average cost per item is C(n) = (500 + 4n)/n dollars. Find C(100) and the horizontal asymptote; interpret it.
22. If p(x) = x³ + ax² + bx + 6 has (x − 2) as a factor and leaves remainder 3 when divided by (x − 3), find a and b.
23. Use the Rational Root Theorem to factor 2x³ − 3x² − 11x + 6 and verify the three Vieta relations for its zeros.
24. A culture of 500 bacteria triples every 4 hours. Write N(t) and find when N = 40,500.
25. A bone has 10% of its original carbon-14. Estimate its age (half-life 5730 years).
26. A sound has intensity 1000 times the threshold I₀. Find its level in dB.

### Level C — Challenge / HOTS
27. Show that f(x) = (2x + 1)/(x − 2) is its own inverse.
28. Find the inverse of f(x) = x² − 4x + 1 for x ≥ 2 and state its domain.
29. Find all zeros of x⁴ − 5x² + 4, and all zeros of x⁴ − 2x³ + 6x² − 8x + 8 given that 1 + i is one.
30. Solve log₂ x + log₂(x − 2) = 3, and solve 4ˣ − 3·2ˣ − 4 = 0.
31. Prove that the composition of two odd functions is odd. What is the composition of an even and an odd function?
32. If f(x) + 2f(1 − x) = x² for all x, find f(x).
33. Prove: (a) if f is increasing and invertible, then f⁻¹ is increasing; (b) log_a b · log_b a = 1; (c) a^(log_b c) = c^(log_b a).
34. Show that f(x) = x + 1/x (x > 0) has a horizontal-line failure (is not one-to-one) and find the interval on which it is one-to-one and the inverse there.

---

## Chapter Summary
- Relation = subset of A × B; function = each input has exactly one output; |A|=m, |B|=n gives nᵐ functions.
- Domain restrictions: denominators ≠ 0, even roots ≥ 0, log arguments > 0. Range: complete the square or solve for x.
- Floor function: ⌊x⌋ = greatest integer ≤ x; ⌊−2.3⌋ = −3.
- (f ± g), fg have domain D_f ∩ D_g; f/g also needs g ≠ 0.
- y = a·f(b(x − h)) + k: shift (h, k), stretch/reflect by a and b; |f(x)| and f(|x|) are two more moves.
- Even: f(−x) = f(x); odd: f(−x) = −f(x); every function is even + odd.
- (f ∘ g)(x) = f(g(x)); not commutative; (f ∘ g)⁻¹ = g⁻¹ ∘ f⁻¹.
- Inverse: swap x and y, solve; exists only for one-to-one functions; graph reflects over y = x.
- p = dq + r; Factor Theorem: p(c) = 0 ⇔ (x − c) is a factor; remainder = p(c); Rational Root Theorem; Vieta; Descartes.
- Rational functions: vertical asymptotes and holes from the denominator, horizontal from degrees, slant when deg p = deg q + 1.
- Exponentials and logs are inverses; check solutions for domain; log laws come from exponent laws.

---

## Answer Key
1. |A × B| = 12; relations: 2¹² = 4096; functions: 3⁴ = 81.
2. (a) Function. (b) Not a function (input 1 has two outputs). (c) Not a function (a vertical line x = 0 meets the circle twice).
3. f(−2) = 17; f(a + 1) = 3a² + 4a + 2.
4. (a) x ≥ 3 (b) all reals except x = ±3 (c) x < 5 (d) x ≤ 2 or x ≥ 3.
5. (a) [−3, ∞) (b) all reals except 2 (c) [0, 3].
6. 4, −1, −3; ⌊x⌋ = 4 ⇒ 4 ≤ x < 5; ⌊2x − 1⌋ = 3 ⇒ 2 ≤ x < 2.5.
7. f + g and fg: [1, 5]; f/g: [1, 5).
8. even; odd; neither; odd; even.
9. (f ∘ g)(x) = 2x² − 1; (g ∘ f)(x) = 4x² − 12x + 10; (g ∘ f)(2) = 2.
10. f⁻¹(x) = (3x + 1)/(x − 2); f⁻¹(x) = ∛(x + 4).
11. Left 1, vertical stretch 2, reflect in x-axis, up 3; vertex (−1, 3), opens down. |x − 2|: V at (2, 0). |x| − 2: V at (0, −2), x-intercepts ±2.
12. Quotient x² + x, remainder 5.
13. (x − 3)(x + 2)(x − 1); zeros 3, −2, 1. Remainder 1.
14. (a) VA x = ±2, HA y = 3. (b) hole (3, 5/4); VA x = −1; HA y = 1. (c) VA x = 1; slant y = x + 1.
15. 4; −3; −3; x ≈ 2.292.
16. f(−3) = −1, f(1) = 1, f(4) = 16; as x → 1 from the left f → 3, from the right f → 1 (jump).
17. A(t) = 9πt²; A(2) = 36π ≈ 113.1 cm².
18. C = (5/9)(F − 32); 86°F = 30°C.
19. Yearly: t = ln 2 / ln 1.04 ≈ 17.67 years. Continuous: 1500e^(0.04t) = 3000 → t = ln 2/0.04 ≈ 17.33 years.
20. V = x(12 − 2x)²; domain 0 < x < 6; V(1) = 100, V(2) = 128, V(3) = 108 in³.
21. C(100) = 900/100 = $9; y = 4. Average cost approaches $4 per item as production grows (the fixed $500 is spread over more items).
22. a = −3, b = −1.
23. 2x³ − 3x² − 11x + 6 = (x − 3)(2x − 1)(x + 2); zeros 3, ½, −2. Sum 3/2 = −b/a; pairs sum −11/2 = c/a; product −3 = −d/a.
24. N(t) = 500·3^(t/4). 3^(t/4) = 81 = 3⁴ → t = 16 hours.
25. (½)^(t/5730) = 0.1 → t = 5730·ln 10/ln 2 ≈ 19,035 years.
26. L = 10 log(1000) = 30 dB.
27. f(f(x)) = [2(2x+1)/(x−2) + 1]/[(2x+1)/(x−2) − 2] = [(4x+2+x−2)/(x−2)]/[(2x+1−2x+4)/(x−2)] = 5x/5 = x, so f⁻¹ = f.
28. f⁻¹(x) = 2 + √(x + 3), domain x ≥ −3.
29. (x² − 1)(x² − 4) = 0 → x = ±1, ±2. Second: 1 ± i, ±2i.
30. x = 4 (x = −2 is extraneous); x = 2.
31. If f, g are odd: (f ∘ g)(−x) = f(g(−x)) = f(−g(x)) = −f(g(x)). Even ∘ odd is even: f(g(−x)) = f(−g(x)) = f(g(x)).
32. Replace x by 1 − x: f(1 − x) + 2f(x) = (1 − x)². Eliminate f(1 − x): −3f(x) = x² − 2(1 − x)², so f(x) = (x² − 4x + 2)/3. Check: f(0) + 2f(1) = 2/3 − 2/3 = 0 ✓.
33. (a) If x < y but f⁻¹(x) ≥ f⁻¹(y), applying the increasing f gives x ≥ y, a contradiction. (b) Let log_b a = t, so a = bᵗ; then log_a b = 1/t by change of base. (c) Take log_b of each side: log_b c · log_b a on both sides.
34. f(1/2) = f(2) = 2.5, so not one-to-one on x > 0. On x ≥ 1 it is increasing: from y = x + 1/x, x² − yx + 1 = 0, x = (y + √(y² − 4))/2 (take + for x ≥ 1). Inverse: f⁻¹(x) = (x + √(x² − 4))/2, domain x ≥ 2.
