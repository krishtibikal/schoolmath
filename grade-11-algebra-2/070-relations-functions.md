# Chapter 70 — Relations and Functions
*Grade 11 · Algebra 2*

## Learning Goals
By the end of this chapter you will be able to:
- Form ordered pairs and Cartesian products of sets, and count them.
- Define a relation from one set to another and find its domain, codomain and range.
- Represent relations by roster form, arrow diagrams and graphs.
- Decide whether a relation is a function by the "exactly one output" test, the arrow-diagram test and the vertical line test.
- Find the domain and range of real functions and evaluate piecewise-defined functions.
- Add, subtract, multiply and divide functions and find the domain of the result.

## Vocabulary
**ordered pair**, **Cartesian product A × B**, **relation**, **domain**, **codomain**, **range (image)**, **arrow diagram**, **function (mapping)**, **image / pre-image**, **real function**, **one-one**, **onto**, **piecewise function**, **sum/difference/product/quotient of functions**.

---

## 70.1 Ordered Pairs and the Cartesian Product
An **ordered pair** (a, b) is a pair in which the order matters: (a, b) = (c, d) exactly when a = c **and** b = d. So (2, 5) ≠ (5, 2). Think of coordinates: (2, 5) and (5, 2) are different points.

**Definition.** For non-empty sets A and B, the **Cartesian product**
**A × B = { (a, b) : a ∈ A and b ∈ B }.**

**Example 70.1.** A = {1, 2, 3}, B = {a, b}. Then
A × B = {(1, a), (1, b), (2, a), (2, b), (3, a), (3, b)}, which has 3 × 2 = **6** pairs, while
B × A = {(a, 1), (a, 2), (a, 3), (b, 1), (b, 2), (b, 3)}. The two products have the same number of elements but are **different sets**: A × B ≠ B × A (unless A = B).

![A × B drawn as a grid](assets/ch070-cartesian-product.svg)

**Counting rule.** n(A × B) = n(A) · n(B). Reason: for each of the n(A) choices of first entry there are n(B) choices of second entry.

**Example 70.2 — Recovering the sets.** If A × B = {(p, q), (p, r), (m, q), (m, r)}, the first entries are p and m, the second entries are q and r. So **A = {p, m}, B = {q, r}**.

**Example 70.3 — Equal ordered pairs.** If (x + 1, y − 2) = (3, 1), then x + 1 = 3 and y − 2 = 1, so **x = 2, y = 3**.

**Example 70.4 — The plane.** R × R = {(x, y) : x, y ∈ R} is the set of all points of the coordinate plane. Likewise A × A for A = {1, 2, 3, 4, 5} is the 5 × 5 grid of 25 lattice points.

**Property.** A × (B ∩ C) = (A × B) ∩ (A × C), and A × (B ∪ C) = (A × B) ∪ (A × C). (A proof of the first is Problem 28.)

---

## 70.2 Relations
**Definition.** A **relation** R from a set A to a set B is any subset of A × B. If (a, b) ∈ R we write a R b and say "b is the **image** of a" (a is a **pre-image** of b).

- The **domain** of R is the set of all first entries.
- The **codomain** is the set B (the set we are allowed to land in).
- The **range** of R is the set of second entries that actually occur. Range ⊆ codomain.

**Example 70.5.** Let A = {1, 2, 3, 4, 5} and R = {(x, y) : y = x + 1, x, y ∈ A}. Check each x: y = 2, 3, 4, 5 and 6; but 6 ∉ A. So
R = {(1, 2), (2, 3), (3, 4), (4, 5)}. Domain = **{1, 2, 3, 4}**, range = **{2, 3, 4, 5}**, codomain = {1, 2, 3, 4, 5}.

![The relation y = x + 1 inside A × A](assets/ch070-relation-grid.svg)

**How many relations are there?** If n(A) = m and n(B) = n, then A × B has mn elements, and every subset of it is a relation, so the number of relations from A to B is **2^(mn)**. For n(A) = 2 and n(B) = 3 that is 2⁶ = **64**.

**Example 70.6.** A = {1, 2}, B = {1, 2, 3}. How many relations contain the pair (1, 1)? Fix (1, 1) in R; the other 5 pairs are free: 2⁵ = **32**.

**Ways to show a relation.** (i) Roster form — the set of pairs. (ii) Set-builder form — a rule, e.g. {(x, y) : y = x²}. (iii) **Arrow diagram** — draw A and B as ovals and an arrow from each a to each related b. (iv) Graph — plot the pairs.

---

## 70.3 Functions
A **function** is a relation in which every element of the domain is related to **exactly one** element of the codomain.

**Definition.** A function f from A to B (f : A → B) assigns to **each** x ∈ A a **unique** y ∈ B, written y = f(x). A is the **domain**, B the **codomain**, and the set of actual outputs {f(x) : x ∈ A} is the **range**.

Two conditions must both hold:
1. **Everyone gets an arrow** — no element of the domain is left without an image.
2. **No one gets two arrows** — each element has only one image.

(Several inputs *may* share one output; that is allowed.)

![Which arrow diagrams are functions?](assets/ch070-arrow-diagrams.svg)

In the picture, the first two are functions; in the third, 1 has two images and 3 has none, so it is **not** a function.

**Example 70.7.** Which of these are functions from {1, 2, 3}?
(a) {(1, 2), (2, 3), (3, 2)} — **yes**: each input appears once (two inputs may share the output 2).
(b) {(1, 2), (1, 3), (2, 2), (3, 2)} — **no**: 1 has two images.
(c) {(1, 5), (2, 6)} — **no** (as a function on {1, 2, 3}): 3 has no image. (It *is* a function on the smaller domain {1, 2}.)

### Domain, codomain, range
![Domain, codomain and range](assets/ch070-domain-range.svg)

For f(x) = x² on the domain {1, 2, 3, 4} with codomain {1, 4, 9, 16, 25}: range = {1, 4, 9, 16}. The number 25 is in the codomain but is not an output, so range ⊊ codomain.

### Vertical line test
A set of points in the plane is the graph of a function of x exactly when **every vertical line meets it at most once** (Chapter 71). The circle x² + y² = 25 fails the test (x = 3 meets it at y = 4 and y = −4), but the upper half y = √(25 − x²) passes.

### Counting functions
A function chooses an image for each of the n(A) inputs independently from n(B) possibilities, so the number of functions A → B is **n(B)^n(A)**. For A = {1, 2, 3}, B = {a, b} that is 2³ = **8**.

**One-one and onto.** f is **one-one** (injective) if different inputs give different outputs; **onto** (surjective) if the range equals the whole codomain. The number of one-one functions from A (m elements) to B (n elements) is n(n − 1)…(n − m + 1), and zero if m > n. For the 8 functions {1, 2, 3} → {a, b}: none is one-one (3 inputs, 2 outputs), and 6 are onto (all except the two constant functions).

---

## 70.4 Real Functions: Domain and Range
A **real function** has domain and range inside R and is usually given by a formula; unless told otherwise the **domain is the largest set of real numbers for which the formula makes sense**.

Rules: no division by 0; no even root of a negative number; the argument of a logarithm must be positive.

**Example 70.8 — Domains.**
(a) f(x) = 1/(x² − 9): need x² ≠ 9, so domain **R − {−3, 3}**.
(b) f(x) = √(x − 2): need x − 2 ≥ 0, domain **[2, ∞)**.
(c) f(x) = √(9 − x²): need x² ≤ 9, domain **[−3, 3]**.
(d) f(x) = √(x − 1)/(x − 5): need x ≥ 1 and x ≠ 5, domain **[1, 5) ∪ (5, ∞)**.
(e) f(x) = √(x² − 1): need x² ≥ 1, domain **(−∞, −1] ∪ [1, ∞)**.

**Example 70.9 — Ranges.**
(a) f(x) = x² + 1: since x² ≥ 0, f(x) ≥ 1 and every value ≥ 1 occurs; range **[1, ∞)**.
(b) f(x) = |x| − 3: range **[−3, ∞)**.
(c) f(x) = √(9 − x²): 9 − x² runs over [0, 9], so f runs over **[0, 3]** (upper half of the circle x² + y² = 9).
(d) f(x) = 1/(x − 2): domain R − {2}; y = 1/(x − 2) gives x = 2 + 1/y, which exists for every y ≠ 0, so range **R − {0}**.

**Example 70.10 — The "find x in terms of y" method.** Range of f(x) = (x + 1)/(x − 3).

- Put y = (x + 1)/(x − 3) and solve for x: yx − 3y = x + 1, so x(y − 1) = 3y + 1 and x = (3y + 1)/(y − 1).
- This exists for every y ≠ 1, so the range is **R − {1}** (and the domain is R − {3}).

**Example 70.11 — A removable gap.** f(x) = (x² − 4)/(x − 2) has domain R − {2}.

- For x ≠ 2 it equals x + 2, whose values cover every real number except 2 + 2 = 4.
- Range **R − {4}**.
- Notice f is *not* the same function as g(x) = x + 2 (domain R); functions are equal only when they have the same domain and the same rule.

**Example 70.12 — Range with a discriminant.** Range of f(x) = 3x/(x² + 1).

- Put y = 3x/(x² + 1): yx² − 3x + y = 0.
- For a real x we need discriminant ≥ 0: 9 − 4y² ≥ 0, so |y| ≤ 3/2.
- Range **[−3/2, 3/2]**; the maximum 3/2 occurs at x = 1.

Graphs of some standard real functions — constant, identity, modulus, signum, greatest integer, polynomial and rational — are collected in Chapter 71, Section 71.2.

![Some standard real functions](assets/ch070-standard-graphs.svg)

---

## 70.5 Piecewise Functions
A **piecewise function** uses different formulas on different parts of its domain. Evaluate by finding which condition the input meets.

**Example 70.13.** f(x) = x + 2 for x < 1 and f(x) = x² for x ≥ 1.

- Then f(−3) = −1, f(1) = 1, f(3) = 9.
- The left piece approaches 3 as x → 1 but is not defined at 1 (open circle at (1, 3)); the right piece starts at (1, 1) (filled).

![Graph of a piecewise function](assets/ch070-piecewise.svg)

**Example 70.14 — Modulus as a piecewise function.** |x| = x if x ≥ 0; −x if x < 0. Hence |x − 2| + |x + 1|:
- For x < −1: −(x − 2) − (x + 1) = **1 − 2x**
- For −1 ≤ x < 2: (2 − x) + (x + 1) = **3**
- For x ≥ 2: (x − 2) + (x + 1) = **2x − 1**
The "break points" are where each modulus changes sign.

**Example 70.15 — A mobile plan.** A plan charges ₹200 for up to 100 minutes and then ₹1.50 for each extra minute: C(x) = 200 for 0 ≤ x ≤ 100; C(x) = 200 + 1.5(x − 100) for x > 100. C(60) = ₹200, C(160) = 200 + 90 = **₹290**. For a bill of ₹350: 200 + 1.5(x − 100) = 350 gives x = **200 minutes**.

---

## 70.6 Algebra of Real Functions
If f and g are real functions with domains D_f and D_g, define on D_f ∩ D_g:
- **(f + g)(x) = f(x) + g(x)**, **(f − g)(x) = f(x) − g(x)**
- **(fg)(x) = f(x)·g(x)**, **(cf)(x) = c·f(x)**
- **(f/g)(x) = f(x)/g(x)**, with the extra requirement **g(x) ≠ 0**.

**Example 70.16.** Let f(x) = x² and g(x) = 2x + 1 (both defined on R). Then
(f + g)(x) = x² + 2x + 1; (f − g)(x) = x² − 2x − 1; (fg)(x) = 2x³ + x²; (f/g)(x) = x²/(2x + 1) with domain R − {−½}.

**Example 70.17 — Different domains.** f(x) = √x has domain [0, ∞); g(x) = √(4 − x) has domain (−∞, 4]. Then f + g, f − g, fg all have domain [0, 4]; f/g has domain [0, 4) because g(4) = 0.

**Example 70.18 — A functional equation.** If f(x) = (x − 1)/(x + 1) then f(1/x) = (1/x − 1)/(1/x + 1) = (1 − x)/(1 + x) = **−f(x)**.

(Composition and inverses are in Chapter 71.)

---

## Common Mistakes
- Thinking (a, b) = (b, a). Order matters in ordered pairs and in A × B.
- Forgetting that a relation is any **subset** of A × B; a function is the special kind with exactly one arrow from each input.
- Confusing "two inputs with the same output" (allowed) with "one input with two outputs" (not allowed).
- Calling the codomain the range. The range is only the outputs actually reached.
- Cancelling (x − 2) in (x² − 4)/(x − 2) and forgetting x ≠ 2 is still excluded from the domain.
- Using the wrong piece of a piecewise function at the boundary (check whether the inequality is < or ≤).
- Forgetting g(x) ≠ 0 in the domain of f/g.

---

## Practice Sets

### Level A — Skills
1. Let A = {1, 2}, B = {3, 4, 5}. Write A × B and B × A. How many elements does each have?
2. If A × B = {(p, q), (p, r), (m, q), (m, r)}, find A and B.
3. If (x + 1, y − 2) = (3, 1), find x and y.
4. A = {1, 2, 3, 4, 5} and R = {(x, y) : y = x + 1}. Write R in roster form and give its domain, codomain and range.
5. How many relations are there from a set with 2 elements to a set with 3 elements?
6. Which of the following are functions from {1, 2, 3} to {a, b, c}? (a) {(1, a), (2, b), (3, a)}; (b) {(1, a), (1, b), (2, c)}; (c) {(1, a), (2, b)}.
7. If f(x) = 2x² − 3x + 1, find f(0), f(2), f(−1) and f(a + 1).
8. Find the domain of (a) 1/(x² − 9); (b) √(x − 2); (c) √(9 − x²); (d) √(x − 1)/(x − 5); (e) √(x² − 1).
9. Find the range of (a) x² + 1; (b) |x| − 3; (c) √(9 − x²).
10. Is x² + y² = 25 the graph of a function of x? Is y = √(25 − x²)?
11. If f(x) = x + 2 for x < 1 and x² for x ≥ 1, find f(−3), f(1), f(3).
12. For f(x) = x², g(x) = 2x + 1 find f + g, f − g, fg, f/g and state the domain of f/g.

### Level B — Applications
13. A mobile plan costs ₹200 for up to 100 minutes plus ₹1.50 per extra minute. Write C(x), find C(60), C(160) and the minutes used when the bill is ₹350.
14. The Fahrenheit reading is F = (9/5)C + 32. Find F(37), F(−40) and the Celsius temperature at which water boils (F = 212).
15. How many functions are there from {1, 2, 3} to {a, b}? How many are one-one? How many are onto?
16. f(x) = (x² − 4)/(x − 2). State its domain, simplify, and find its range. Is f the same function as g(x) = x + 2?
17. A linear function f(x) = ax + b satisfies f(0) = −1 and f(1) = 1. Find a, b and then f(2), f(−1).
18. A rectangle has perimeter 40 m. Express its area A as a function of its width w, and state the domain and range.
19. Evaluate ⌊3.7⌋, ⌊−2.1⌋, ⌊5⌋ and solve ⌊x⌋ = 3.
20. Write |x − 2| + |x + 1| without modulus signs and sketch the three pieces.

### Level C — Challenge / HOTS
21. Find the range of f(x) = 3x/(x² + 1).
22. f : R → R satisfies f(x + y) = f(x) + f(y) for all x, y, and f(1) = 3. Find f(0), f(2), f(n) for n ∈ N, and f(−1).
23. If f(x) = (x − 1)/(x + 1), show that f(1/x) = −f(x).
24. For f(x) = √x and g(x) = √(4 − x) find the domains of f + g and f/g.
25. A has 3 elements and B has 4. How many relations, how many functions, and how many one-one functions are there from A to B?
26. Find the range of f(x) = (x + 1)/(x − 3).
27. Show that f(x) = ⌊x⌋ + ⌊−x⌋ equals 0 when x is an integer and −1 otherwise.
28. Prove A × (B ∩ C) = (A × B) ∩ (A × C).
29. A = {1, 2}, B = {1, 2, 3}. How many relations from A to B contain the pair (1, 1)?
30. Let A = B = {1, 2, 3}. Give a relation containing (1, 1), (2, 2), (3, 3) that is **not** a function, and one that is a function.

---

## Chapter Summary
- (a, b) = (c, d) ⇔ a = c and b = d. A × B has n(A)·n(B) ordered pairs and A × B ≠ B × A in general.
- A relation from A to B is any subset of A × B: there are 2^(mn) of them.
- A function is a relation in which each element of the domain has exactly one image. Range ⊆ codomain. Number of functions: n(B)^n(A).
- Real functions: exclude division by 0, even roots of negatives and non-positive logarithm arguments from the domain.
- To find a range, solve y = f(x) for x and see which y give a valid x.
- (f ± g), fg have domain D_f ∩ D_g; f/g also needs g(x) ≠ 0.

---

## Answer Key
1. A × B = **{(1,3),(1,4),(1,5),(2,3),(2,4),(2,5)}**; B × A = **{(3,1),(3,2),(4,1),(4,2),(5,1),(5,2)}**; each has **6** elements.
2. **A = {p, m}, B = {q, r}**.
3. **x = 2, y = 3**.
4. R = **{(1,2),(2,3),(3,4),(4,5)}**; domain {1, 2, 3, 4}; range {2, 3, 4, 5}; codomain {1, 2, 3, 4, 5}.
5. 2^(2·3) = **64**.
6. (a) **yes**; (b) no (1 has two images and 3 has none); (c) **no** (3 has no image).
7. f(0) = **1**; f(2) = 8 − 6 + 1 = **3**; f(−1) = 2 + 3 + 1 = **6**; f(a + 1) = 2(a + 1)² − 3(a + 1) + 1 = **2a² + a**.
8. (a) **R − {−3, 3}**; (b) **[2, ∞)**; (c) **[−3, 3]**; (d) **[1, 5) ∪ (5, ∞)**; (e) **(−∞, −1] ∪ [1, ∞)**.
9. (a) **[1, ∞)**; (b) **[−3, ∞)**; (c) **[0, 3]**.
10. x² + y² = 25: **no** (x = 3 gives y = ±4). y = √(25 − x²): **yes**, domain [−5, 5], range [0, 5].
11. **−1, 1, 9**.
12. (f + g)(x) = **x² + 2x + 1**; (f − g)(x) = **x² − 2x − 1**; (fg)(x) = **2x³ + x²**; (f/g)(x) = **x²/(2x + 1)**, domain **R − {−½}**.
13. C(x) = 200 (0 ≤ x ≤ 100); 200 + 1.5(x − 100) (x > 100). C(60) = **₹200**; C(160) = **₹290**; 350 → **200 minutes**.
14. F(37) = 66.6 + 32 = **98.6**; F(−40) = −72 + 32 = **−40** (the scales agree); F = 212 → (9/5)C = 180 → **C = 100**.
15. **8** functions; **0** one-one; **6** onto.
16. Domain **R − {2}**; for x ≠ 2, f(x) = x + 2; range **R − {4}**. **Not** the same function as g, whose domain is all of R (g(2) = 4 but f(2) is undefined).
17. b = −1 and a + b = 1 → a = 2: **f(x) = 2x − 1**; f(2) = **3**; f(−1) = **−3**.
18. 2w + 2l = 40 → l = 20 − w; **A(w) = w(20 − w)**, domain **0 < w < 20**, range **(0, 100]** (maximum 100 at w = 10, a square).
19. ⌊3.7⌋ = **3**; ⌊−2.1⌋ = **−3**; ⌊5⌋ = **5**; ⌊x⌋ = 3 ⇔ **3 ≤ x < 4**.
20. **1 − 2x** (x < −1); **3** (−1 ≤ x < 2); **2x − 1** (x ≥ 2). Sketch: a line of slope −2 falling to the height 3, a horizontal segment at height 3, then a line of slope 2 rising (V-shape with a flat bottom).
21. **[−3/2, 3/2]** (Example 70.12).
22. f(0) = f(0 + 0) = 2f(0) → **f(0) = 0**; f(2) = f(1) + f(1) = **6**; f(n) = **3n** (add f(1) n times); 0 = f(1 + (−1)) = f(1) + f(−1) → **f(−1) = −3**.
23. See Example 70.18.
24. f + g: **[0, 4]**; f/g: **[0, 4)**.
25. Relations: 2¹² = **4096**; functions: 4³ = **64**; one-one: 4 · 3 · 2 = **24**.
26. **R − {1}** (Example 70.10).
27. If x is an integer, ⌊x⌋ = x and ⌊−x⌋ = −x, sum **0**. If x = n + f with n an integer and 0 < f < 1, ⌊x⌋ = n and −x = −n − f lies between −n − 1 and −n, so ⌊−x⌋ = −n − 1, sum **−1**.
28. (a, b) ∈ A × (B ∩ C) ⇔ a ∈ A and b ∈ B and b ∈ C ⇔ (a ∈ A and b ∈ B) and (a ∈ A and b ∈ C) ⇔ (a, b) ∈ (A × B) ∩ (A × C). ∎
29. **32**.
30. Not a function: R = {(1,1),(2,2),(3,3),(1,2)} (1 has two images). A function: R = {(1,1),(2,2),(3,3)} (the identity function on {1, 2, 3}).
