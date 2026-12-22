# Chapter 124 — Combinatorial Proofs and Counting
*Grade 12+ Advanced · Combinatorics*

## Learning Goals
By the end of this chapter you will be able to:
- Prove identities by **bijection** and by **double counting** (instead of algebra).
- Apply the **pigeonhole principle** (simple and generalized) to existence problems.
- Use **inclusion–exclusion** to count unions, derangements, surjections and totients.
- Set up and solve **recurrence relations** (including Fibonacci, Hanoi, and linear homogeneous recurrences).
- Use **generating functions** to count and to solve recurrences.
- Define and count **Catalan numbers** in several guises.
- Explain the first ideas of **Ramsey theory**: R(3,3) = 6.

## Vocabulary
**bijection**, **combinatorial proof**, **double counting**, **binomial coefficient**, **lattice path**, **pigeonhole principle**, **inclusion–exclusion**, **derangement**, **surjection**, **recurrence relation**, **characteristic equation**, **generating function**, **Catalan number**, **Dyck path**, **Ramsey number**, **monochromatic**, **complete graph Kₙ**.

*This chapter builds on Chapter 108 (counting basics, Pascal's triangle, the Binomial Theorem), Chapter 118 (proof methods) and Chapter 077 (induction).*

---

## 124.1 The Principle: Count the Same Thing Two Ways

A **combinatorial proof** of an identity A = B shows that A and B are the sizes of the same finite set (or of two sets with a bijection between them). It often explains *why* an identity is true, where algebra can only verify that it is.

Two basic tools:
- **Bijection principle.** If f: X → Y is one-to-one and onto, then |X| = |Y|.
- **Double counting.** If you count a set in two different ways, the two answers are equal.

Recall: C(n, k) = n!/(k!(n − k)!) is the number of k-element subsets of an n-element set, and the number of arrangements of k identical objects of one kind and n − k of another in a row.

---

## 124.2 Bijective Proofs

### Subsets and binary strings
**Theorem 124.1.** A set with n elements has **2ⁿ** subsets; hence Σ_{k=0}^{n} C(n, k) = 2ⁿ.
*Proof.* Let S = {s₁, …, sₙ}. Map each subset A to the binary string b₁b₂…bₙ with bᵢ = 1 if sᵢ ∈ A and 0 otherwise. This is a bijection between subsets of S and binary strings of length n (inverse: read off the 1's). There are 2ⁿ strings (two choices per place). Sorting the subsets by size k gives the sum. ∎

### Symmetry
**Theorem 124.2.** C(n, k) = C(n, n − k).
*Proof.* The map A ↦ complement of A is a bijection from k-subsets to (n − k)-subsets. ∎

### Pascal's rule
**Theorem 124.3.** C(n, k) = C(n − 1, k − 1) + C(n − 1, k) for 1 ≤ k ≤ n − 1.
*Proof.* Count k-subsets of {1, …, n}. Those that contain n: choose the other k − 1 from {1, …, n − 1}: C(n − 1, k − 1). Those that do not contain n: choose all k from {1, …, n − 1}: C(n − 1, k). Every subset is of exactly one kind. ∎

![Pascal's triangle](assets/ch124-pascal.svg)

### Lattice paths
A **lattice path** from (0, 0) to (a, b) uses unit steps **R** (right) and **U** (up). Each path is a word with a R's and b U's, so the number of paths is C(a + b, a).

![Lattice paths](assets/ch124-lattice-paths.svg)

**Example 124.1.** Paths from (0, 0) to (5, 3): C(8, 3) = **56**.

- Paths passing through (2, 1): to (2, 1): C(3, 1) = 3
- From (2, 1) to (5, 3): C(5, 2) = 10
- Total 3 × 10 = **30**.

**Example 124.2 (Vandermonde's identity).** *Prove C(m + n, r) = Σ_{k} C(m, k)·C(n, r − k).*
Choose r people from a group of m men and n women. Count by the number k of men chosen: C(m, k) ways to pick the men, C(n, r − k) to pick the women. Summing over k gives all r-subsets. Check: C(8, 3) = 56 = C(5,0)C(3,3) + C(5,1)C(3,2) + C(5,2)C(3,1) + C(5,3)C(3,0) = 1 + 15 + 30 + 10. ✔ ∎

**Example 124.3 (hockey stick).** *Prove Σ_{i=r}^{n} C(i, r) = C(n + 1, r + 1).*
Count (r + 1)-subsets of {1, …, n + 1} by their largest element i + 1 (i from r to n): choose the other r elements from {1, …, i}: C(i, r). ∎ Check: C(2,2) + C(3,2) + C(4,2) + C(5,2) + C(6,2) = 1 + 3 + 6 + 10 + 15 = 35 = C(7, 3). ✔

**Example 124.4 (the committee with a chair).** *Prove k·C(n, k) = n·C(n − 1, k − 1).*
Count pairs (committee of k people, chair chosen from the committee). Left: choose the committee, then the chair: C(n, k)·k. Right: choose the chair (n ways), then the other k − 1 members from the remaining n − 1. ∎
*Consequence.* Σ_k k·C(n, k) = n·Σ C(n − 1, k − 1) = n·2ⁿ⁻¹: the total size of all subsets of an n-set.

**Example 124.5.** *Prove Σ_{k=0}^{n} C(n, k)² = C(2n, n).*
Apply Vandermonde with m = n, r = n and C(n, n − k) = C(n, k). Or directly: choose n people from n men and n women. n = 4: 1 + 16 + 36 + 16 + 1 = 70 = C(8, 4). ✔ ∎

**Example 124.6 (compositions).** *The number of ways to write n as an ordered sum of positive integers is 2ⁿ⁻¹.* Place n dots in a row; there are n − 1 gaps; choose any subset of gaps to cut. (Bijection: compositions ↔ subsets of {1, …, n − 1}.) For n = 4: 8 compositions: 4, 3+1, 1+3, 2+2, 2+1+1, 1+2+1, 1+1+2, 1+1+1+1. ✔

**Example 124.7 (stars and bars).** *The number of non-negative integer solutions of x₁ + ⋯ + x_k = n is C(n + k − 1, k − 1).*

- Arrange n stars and k − 1 bars in a row
- For x + y + z = 10: C(12, 2) = **66**.

---

## 124.3 Double Counting

**Example 124.8 (Handshake lemma).** In a graph with edge set E, Σ_v deg(v) = 2|E|.

- *Count pairs (vertex, incident edge):* each vertex v contributes deg(v) and each edge contributes 2, so the sum is 2|E|. Hence the number of odd-degree vertices is even (Chapter 108).

**Example 124.9 (a bipartite count).** In a class, every student likes exactly 3 of the 5 clubs, and every club is liked by exactly 18 students. How many students? *Count pairs (student, liked club):* 3s = 5 × 18 ⇒ s = **30**.

**Example 124.10.** *Show that the number of edges of Kₙ is C(n, 2) = n(n − 1)/2:* each of the n vertices has degree n − 1, so the degree sum is n(n − 1) = 2|E|.

**Example 124.11 (sum of divisors counting).** *Σ_{k=1}^{n} ⌊n/k⌋ = Σ_{m=1}^{n} d(m)* where d(m) is the number of divisors of m. Count pairs (k, m) with k | m, m ≤ n: for fixed k the multiples are ⌊n/k⌋; for fixed m the divisors are d(m). n = 6: ⌊6/1⌋ + ⌊6/2⌋ + … = 6 + 3 + 2 + 1 + 1 + 1 = 14; d(1..6) = 1 + 2 + 2 + 3 + 2 + 4 = 14. ✔

**Example 124.12 (Binomial theorem).** In (x + y)ⁿ, each term xᵏyⁿ⁻ᵏ arises by choosing x from k of the n factors: C(n, k) ways. (This is double counting terms of the expanded product.)

---

## 124.4 The Pigeonhole Principle

**Pigeonhole Principle.** If more than n objects are placed into n boxes, some box contains at least 2 objects.
**Generalized.** If N objects are placed into n boxes, some box contains at least **⌈N/n⌉** objects.
*Proof (contradiction).* If every box had at most ⌈N/n⌉ − 1 < N/n objects, the total would be < N. ∎

![Pigeonhole](assets/ch124-pigeonhole.svg)

**Example 124.13.** Among 27 students two have names starting with the same letter (26 letters). Among 100 people at least ⌈100/12⌉ = **9** share a birth month.

**Example 124.14 (difference divisible by n).** *Among any n + 1 integers two have a difference divisible by n.*

- The n + 1 remainders mod n lie in {0, …, n − 1}: n boxes
- Two integers share a remainder
- Their difference is divisible by n.

**Example 124.15 (a subset with sum divisible by n).** *Among any n integers a₁, …, aₙ some block of consecutive terms has a sum divisible by n.*

- Let S₀ = 0, S₁ = a₁, S₂ = a₁ + a₂, …, Sₙ = a₁ + ⋯ + aₙ: n + 1 partial sums
- By Example 124.14 two are congruent mod n, say Sᵢ ≡ Sⱼ with i < j
- Next: a_{i+1} + ⋯ + aⱼ = Sⱼ − Sᵢ is divisible by n. ∎

**Example 124.16 (geometry).** *Five points are in a 2 × 2 square. Two are within distance √2.*

- Cut into four unit squares
- Two of the five points share a unit square, and the diagonal of a unit square is √2. ∎

**Example 124.17 (n + 1 numbers from {1, …, 2n}).** *Choosing n + 1 numbers from {1, 2, …, 2n}, two are consecutive.*

- Boxes: {1,2}, {3,4}, …, {2n − 1, 2n}: n boxes
- Two chosen numbers share a box, so they are consecutive. ∎
- (Also: one divides another. Write each chosen number as 2ᵃ·m with m odd; there are only n odd m ≤ 2n − 1; two share m, so the smaller divides the larger.)

**Example 124.18 (Erdős–Szekeres).** *Any sequence of n² + 1 distinct reals contains an increasing or a decreasing subsequence of length n + 1.*

- For each term xᵢ let (aᵢ, bᵢ) be the lengths of the longest increasing and decreasing subsequences ending at xᵢ
- If all aᵢ, bᵢ ≤ n there are at most n² pairs, so two terms xᵢ, xⱼ (i < j) have the same pair
- However: if xᵢ < xⱼ then aⱼ ≥ aᵢ + 1, if xᵢ > xⱼ then bⱼ ≥ bᵢ + 1: contradiction. ∎
- The bound is sharp: 3, 2, 1, 6, 5, 4, 9, 8, 7 has 9 = 3² terms and longest monotone run 3.

---

## 124.5 Inclusion–Exclusion

### Two and three sets
|A ∪ B| = |A| + |B| − |A ∩ B|.
|A ∪ B ∪ C| = |A| + |B| + |C| − |A ∩ B| − |A ∩ C| − |B ∩ C| + |A ∩ B ∩ C|.

![Three-set Venn diagram](assets/ch124-venn3.svg)

**General principle.** For sets A₁, …, Aₙ:
|A₁ ∪ ⋯ ∪ Aₙ| = Σ|Aᵢ| − Σ|Aᵢ ∩ Aⱼ| + Σ|Aᵢ ∩ Aⱼ ∩ A_k| − ⋯ + (−1)ⁿ⁺¹|A₁ ∩ ⋯ ∩ Aₙ|.

*Proof.* Take an element x lying in exactly m ≥ 1 of the sets. In the right-hand side it is counted C(m, 1) − C(m, 2) + C(m, 3) − ⋯ + (−1)^{m+1}C(m, m) times. Since Σ_{j=0}^{m}(−1)ʲ C(m, j) = (1 − 1)ᵐ = 0, this equals C(m, 0) = 1. So every element of the union is counted exactly once, and elements outside are never counted. ∎

**Example 124.19.** How many integers 1–100 are divisible by 2, 3 or 5?

- |A₂| = 50
- |A₃| = 33
- |A₅| = 20
- |A₆| = 16
- |A₁₀| = 10
- |A₁₅| = 6
- |A₃₀| = 3
- Union = 50 + 33 + 20 − 16 − 10 − 6 + 3 = **74**
- Therefore: 100 − 74 = **26** integers in 1–100 are coprime to 30
- (For 1–1000 the count of integers coprime to 30 is 266.)

**Example 124.20 (Euler's φ).** φ(30) = 30(1 − 1/2)(1 − 1/3)(1 − 1/5) = 8 comes from inclusion–exclusion on "divisible by 2, 3, 5":

- 30 − 15 − 10 − 6 + 5 + 3 + 2 − 1 = 8
- In general φ(n) = n − Σ n/pᵢ + Σ n/(pᵢpⱼ) − ⋯ = n∏(1 − 1/pᵢ).

**Example 124.21 (derangements).** A **derangement** of {1, …, n} is a permutation with no fixed point. Let Aᵢ = permutations fixing i. |A_{i₁} ∩ ⋯ ∩ A_{iₖ}| = (n − k)!. So
Dₙ = n! − C(n, 1)(n − 1)! + C(n, 2)(n − 2)! − ⋯ = n! Σ_{k=0}^{n} (−1)ᵏ/k!.
D₁ = 0, D₂ = 1, D₃ = 2, **D₄ = 9**, **D₅ = 44**, D₆ = 265. Since Σ(−1)ᵏ/k! → 1/e, **Dₙ/n! → 1/e ≈ 0.368**: the chance that a random shuffle leaves nobody in their original place (the "hat-check problem") is about 37 %, almost regardless of n.

**Example 124.22 (surjections).** The number of onto functions from an n-set to a k-set is Σ_{j=0}^{k} (−1)ʲ C(k, j)(k − j)ⁿ.

- For n = 5, k = 3: 3⁵ − 3·2⁵ + 3·1⁵ = 243 − 96 + 3 = **150**
- For n = 6, k = 4: 4⁶ − 4·3⁶ + 6·2⁶ − 4 = 4096 − 2916 + 384 − 4 = **1560**.

**Example 124.23 (bounded solutions).** *Number of solutions of x + y + z = 10 with 0 ≤ x, y, z ≤ 5.*

- Total: C(12, 2) = 66
- Solutions with x ≥ 6: let x′ = x − 6: x′ + y + z = 4: C(6, 2) = 15
- The same for y, z
- Two variables ≥ 6 needs sum ≥ 12 > 10: none
- Therefore: 66 − 3·15 = **21**.

---

## 124.6 Recurrence Relations

A **recurrence** defines aₙ from earlier terms. Setting one up is itself a combinatorial proof: count by looking at the last step.

**Example 124.24 (Fibonacci tilings).** Let tₙ = number of ways to tile a 1 × n strip with squares (1 × 1) and dominoes (1 × 2).

- The last tile is a square (leaving 1 × (n − 1)) or a domino (leaving 1 × (n − 2)): **tₙ = tₙ₋₁ + tₙ₋₂**, t₁ = 1, t₂ = 2
- Therefore: tₙ = F_{n+1}: 1, 2, 3, 5, 8, 13, …, **t₁₀ = 89**.

**Example 124.25 (Tower of Hanoi).** To move n discs: move n − 1 discs aside, move the largest, move n − 1 back: **Tₙ = 2Tₙ₋₁ + 1**, T₁ = 1.

- Claim Tₙ = 2ⁿ − 1
- *Induction:* T₁ = 1 = 2¹ − 1, if Tₖ = 2ᵏ − 1 then Tₖ₊₁ = 2(2ᵏ − 1) + 1 = 2ᵏ⁺¹ − 1. ∎
- (64 discs need 2⁶⁴ − 1 moves.)

### Linear homogeneous recurrences with constant coefficients
For **aₙ = p·aₙ₋₁ + q·aₙ₋₂**, try aₙ = rⁿ: r² = pr + q (the **characteristic equation**).
- Distinct roots r₁ ≠ r₂: **aₙ = A r₁ⁿ + B r₂ⁿ**.
- Repeated root r: **aₙ = (A + Bn) rⁿ**.
(A, B from the starting values.) *Why:* if r₁, r₂ satisfy r² = pr + q, then both r₁ⁿ and r₂ⁿ satisfy the recurrence, and so does any combination; two free constants match two initial values.

**Example 124.26.** *aₙ = 5aₙ₋₁ − 6aₙ₋₂, a₀ = 1, a₁ = 4.* r² − 5r + 6 = 0 ⇒ r = 2, 3. aₙ = A·2ⁿ + B·3ⁿ; A + B = 1, 2A + 3B = 4 ⇒ B = 2, A = −1. **aₙ = 2·3ⁿ − 2ⁿ.** Check: a₂ = 5·4 − 6·1 = 14 = 18 − 4. ✔

**Example 124.27 (repeated root).** *aₙ = 4aₙ₋₁ − 4aₙ₋₂, a₀ = 1, a₁ = 3.* (r − 2)² = 0; aₙ = (A + Bn)2ⁿ; A = 1, 2(1 + B) = 3 ⇒ B = ½. **aₙ = (n + 2)·2ⁿ⁻¹.** Check: a₂ = 12 − 4 = 8 = 4·2. ✔

**Example 124.28 (Binet's formula).** Fₙ = Fₙ₋₁ + Fₙ₋₂:

- r² = r + 1 ⇒ r = φ = (1 + √5)/2, ψ = (1 − √5)/2
- With F₀ = 0, F₁ = 1: **Fₙ = (φⁿ − ψⁿ)/√5.** Because |ψ| < 1, Fₙ is the integer nearest φⁿ/√5
- E.g
- φ¹⁰/√5 ≈ 55.004, F₁₀ = 55.

**Example 124.29.** *aₙ = aₙ₋₁ + 2aₙ₋₂, a₀ = 0, a₁ = 1.*

- r² = r + 2 ⇒ r = 2, −1
- aₙ = A2ⁿ + B(−1)ⁿ
- A + B = 0, 2A − B = 1 ⇒ A = ⅓, B = −⅓
- **aₙ = (2ⁿ − (−1)ⁿ)/3:** 0, 1, 1, 3, 5, 11, 21, …
- (This counts tilings of a 2 × (n − 1) board by dominoes and 2 × 2 squares.)

**Example 124.30 (non-homogeneous, summing).** *aₙ = aₙ₋₁ + n, a₀ = 0*

- Gives aₙ = n(n + 1)/2 (unrolling)
- For aₙ = 2aₙ₋₁ + 1 (Hanoi) use the shift bₙ = aₙ + 1, which satisfies bₙ = 2bₙ₋₁.

---

## 124.7 Generating Functions

The **(ordinary) generating function** of a sequence a₀, a₁, a₂, … is the formal power series
**A(x) = a₀ + a₁x + a₂x² + ⋯.**
Convergence is irrelevant for our purposes: x is a bookkeeping device. (Compare Chapter 105 on series.)

**Key facts.**
- 1/(1 − x) = 1 + x + x² + ⋯ (all aₙ = 1).
- 1/(1 − x)ᵏ has coefficient C(n + k − 1, k − 1) at xⁿ (stars and bars).
- (1 + x)ⁿ = Σ C(n, k)xᵏ (Binomial Theorem).
- **Product rule:** the coefficient of xⁿ in A(x)B(x) is Σ aᵢbₙ₋ᵢ: choose i objects from "type A", n − i from "type B".

**Example 124.31 (counting with coins).** *In how many ways can 10 be paid using coins of 1, 2, 5 (order ignored)?*

- A coin of value 1 contributes (1 + x + x² + ⋯) = 1/(1 − x)
- Value 2 contributes 1/(1 − x²)
- Value 5 contributes 1/(1 − x⁵)
- The answer is the coefficient of x¹⁰ in 1/((1 − x)(1 − x²)(1 − x⁵)), which is **10**
- (Check by hand: fives used 0, 1, 2 give 6 + 3 + 1 = 10 ways.)

The coefficients of x⁰ … x¹⁰ are 1, 1, 2, 2, 3, 4, 5, 6, 7, 8, 10.

**Example 124.32 (Fibonacci).** Let F(x) = Σ Fₙxⁿ with F₀ = 0, F₁ = 1. The recurrence gives F(x) − x = xF(x) + x²F(x), so
**F(x) = x/(1 − x − x²).**
Expanding: x + x² + 2x³ + 3x⁴ + 5x⁵ + 8x⁶ + ⋯ ✔. Partial fractions with 1 − x − x² = (1 − φx)(1 − ψx) recover Binet's formula.

**Example 124.33 (solving a recurrence).** *aₙ = 3aₙ₋₁ − 2, a₀ = 5.* Let A(x) = Σaₙxⁿ: A − 5 = 3xA − 2x/(1 − x). So A(1 − 3x) = 5 − 2x/(1 − x) = (5 − 7x)/(1 − x), A = (5 − 7x)/((1 − x)(1 − 3x)). Partial fractions: A = 1/(1 − x) + 4/(1 − 3x) ⇒ aₙ = 1 + 4·3ⁿ. Check a₀ = 5, a₁ = 13 = 3·5 − 2. ✔

**Example 124.34 (partitions into distinct parts vs odd parts, Euler).** The generating function for partitions into **distinct parts** is ∏(1 + xᵏ) = ∏(1 − x²ᵏ)/(1 − xᵏ) = ∏ 1/(1 − x²ᵏ⁻¹), the GF for partitions into **odd parts**. So the two kinds of partition are equinumerous: e.g. n = 6: distinct parts 6, 5+1, 4+2, 3+2+1 (4 of them); odd parts 5+1, 3+3, 3+1+1+1, 1×6 (4 of them). ✔

---

## 124.8 Catalan Numbers

Define **Cₙ** as the number of **Dyck paths** of semilength n: paths from (0, 0) to (2n, 0) with steps U = (1, 1) and D = (1, −1) that never go below the axis.

![Catalan structures](assets/ch124-catalan.svg)

**Theorem 124.4 (the recurrence).** C₀ = 1 and **Cₙ₊₁ = Σ_{i=0}^{n} Cᵢ·Cₙ₋ᵢ.**
*Proof.* Take a Dyck path of semilength n + 1. Its first return to the axis splits it as U (path P₁) D (path P₂), where P₁ is a Dyck path of semilength i and P₂ one of semilength n − i, for a unique i ∈ {0, …, n}. The map is a bijection. ∎

**Values.** C₀ … C₈ = 1, 1, 2, 5, 14, 42, 132, 429, 1430. Check: C₄ = C₀C₃ + C₁C₂ + C₂C₁ + C₃C₀ = 5 + 2 + 2 + 5 = 14 ✔.

**Theorem 124.5 (closed form).** **Cₙ = C(2n, n)/(n + 1) = C(2n, n) − C(2n, n − 1).**
*Proof (reflection).* Count lattice paths from (0,0) to (n,n) that never go above the diagonal y = x (equivalent to Dyck paths). All paths: C(2n, n). A "bad" path touches y = x + 1. Reflect the part of the path *before* its first touch of y = x + 1 across that line: this is a bijection between bad paths and **all** paths from (−1, 1) to (n, n), which number C(2n, n − 1) (n + 1 right steps and n − 1 up steps). So Cₙ = C(2n, n) − C(2n, n − 1) = C(2n, n)/(n + 1). ∎
For n = 3: 20 − 15 = 5. ✔ And n = 5: C(10, 5)/6 = 252/6 = 42 ✔.

**Generating function.** c(x) = Σ Cₙxⁿ satisfies c = 1 + x c² (from the recurrence), so c(x) = (1 − √(1 − 4x))/(2x) = 1 + x + 2x² + 5x³ + 14x⁴ + ⋯.

**The same count in many places** (each is proved by showing that it obeys the same recurrence):
- Triangulations of a convex (n + 2)-gon into triangles: C_n. (A pentagon: C₃ = 5, drawn above; a hexagon: C₄ = 14.) *Recurrence:* the side AB lies in exactly one triangle ABV; V splits the polygon into two smaller polygons.
- Balanced strings of n pairs of parentheses: ((())), (()()), (())(), ()(()), ()()() for n = 3.
- Full binary trees with n + 1 leaves.
- Ways to multiply n + 1 factors with parentheses.
- Paths in the lattice that stay below the diagonal.
- Non-crossing handshakes of 2n people around a table.

**Example 124.35.** *Number of ways to fully parenthesize a·b·c·d:* C₃ = 5: ((ab)c)d, (a(bc))d, (ab)(cd), a((bc)d), a(b(cd)).

---

## 124.9 A First Look at Ramsey Theory

Ramsey theory is the study of order that is *forced* to appear in large enough structures: "complete disorder is impossible."

**Theorem 124.6 (the party problem; R(3, 3) = 6).** Among any 6 people, there are 3 who all know each other or 3 who are pairwise strangers. Equivalently: in any red/blue colouring of the edges of the complete graph K₆, there is a **monochromatic triangle**.

*Proof.* Pick a person v. v has 5 edges, each red or blue; by pigeonhole (generalized: ⌈5/2⌉ = 3) at least 3 have the same colour, say red to vertices a, b, c. If any of the edges ab, ac, bc is red, it makes a red triangle with v. Otherwise ab, ac, bc are all blue and form a blue triangle. ∎

![Ramsey proof sketch](assets/ch124-ramsey.svg)

**The number 6 is sharp.** Colour the edges of a pentagon red and its five diagonals blue (K₅). Each colour class is a 5-cycle, with no triangle. So 5 people are not enough: **R(3, 3) = 6.**

**Definition.** R(s, t) is the smallest N such that every red/blue colouring of the edges of K_N contains a red K_s or a blue K_t.
- Known values: R(3, 3) = 6, R(3, 4) = 9, R(3, 5) = 14, R(4, 4) = 18.
- R(5, 5) is unknown: 43 ≤ R(5, 5) ≤ 46. Erdős's joke: if aliens demand R(5, 5) or they destroy Earth, we should marshal all our computers; if they demand R(6, 6), we should attack the aliens.
- **Existence** (Ramsey's theorem): R(s, t) ≤ R(s − 1, t) + R(s, t − 1), giving R(s, t) ≤ C(s + t − 2, s − 1). Proof idea: same as Theorem 124.6 — pick a vertex; a pigeonhole argument on its red/blue edges.
- **Lower bound (Erdős, probabilistic):** R(k, k) > 2^{k/2} for k ≥ 3.

**Other Ramsey-type results.**
- **van der Waerden:** every 2-colouring of {1, …, 9} contains a monochromatic 3-term arithmetic progression, while {1, …, 8} can avoid it (RRBBRRBB).
- **Schur:** every 2-colouring of {1, …, 5} has a monochromatic solution to x + y = z (while {1, …, 4} does not: RBBR).
- **Erdős–Szekeres** (Example 124.18) and the pigeonhole principle itself are Ramsey-type: structure is forced by size.
- **Happy Ending problem:** among any 5 points in the plane with no three collinear, 4 form a convex quadrilateral; among 9 points, 5 form a convex pentagon.

---

## Common Mistakes
- "Proving" an identity by checking small cases; check is not proof.
- In a double count, counting objects with the wrong multiplicity (e.g. committee-and-chair: choosing chair *first* changes the count of the rest).
- Misidentifying pigeons and holes; the holes must **cover** every pigeon (every object must land in exactly one hole).
- In inclusion–exclusion, errors in signs or forgetting the triple intersection.
- Applying the characteristic-equation method to non-homogeneous recurrences, or using A r₁ⁿ + B r₂ⁿ for a double root.
- Using C(n, k) when order matters or ignoring that identical objects reduce the count.
- Stating R(3, 3) = 5: you need 6 people (5 is the largest N that can be coloured without a monochromatic triangle).

---

## Practice Set

### Level A — Skills
1. Give a bijective proof that C(n, k) = C(n, n − k) and that the number of subsets of an n-set with an even number of elements is 2ⁿ⁻¹ (n ≥ 1): hint: toggle element 1.
2. Count lattice paths from (0,0) to (5,3), and those that pass through (2,1).
3. How many of 27 students must share an initial letter? How many of 100 people must share a birth month?
4. |A| = 30, |B| = 25, |C| = 20, |A∩B| = 10, |A∩C| = 8, |B∩C| = 6, |A∩B∩C| = 3. Find |A∪B∪C|.
5. How many integers from 1 to 200 are divisible by 3, 5, or 7?
6. Compute D₅ and D₆, the numbers of derangements.
7. Solve aₙ = 5aₙ₋₁ − 6aₙ₋₂, a₀ = 1, a₁ = 4.
8. Solve aₙ = aₙ₋₁ + 2aₙ₋₂, a₀ = 0, a₁ = 1, and list the first six terms.
9. The Tower of Hanoi: write the recurrence, solve it, and prove the solution by induction.
10. Find the number of ways to pay 10 using coins 1, 2, 5, via a generating function.
11. Compute C₅ and list the five non-crossing ways of pairing 6 people (C₃) in a circle.
12. Verify Pascal's rule: C(10, 3) + C(10, 4) = C(11, 4).

### Level B — Applications
13. Prove k·C(n, k) = n·C(n − 1, k − 1) by double counting, and use it to evaluate Σ_k k·C(n, k).
14. Prove Σ_k C(n, k)² = C(2n, n) combinatorially; verify for n = 4.
15. Prove the hockey-stick identity and compute 1 + 3 + 6 + 10 + 15 + 21.
16. Show that choosing n + 1 numbers from {1, …, 2n} forces two that are consecutive, and also two with one dividing the other.
17. Show that 5 points in a 2 × 2 square contain two within distance √2.
18. Among any 6 integers there is a nonempty consecutive block with a sum divisible by 6. Prove it, and test with 4, 7, 11, 1, 3, 8.
19. Count the surjections from a 6-set onto a 4-set.
20. Prove the formula for φ(n) for n = 30 using inclusion–exclusion on divisibility by 2, 3, 5.
21. Prove that the number of tilings of a 1 × n strip with squares and dominoes obeys tₙ = tₙ₋₁ + tₙ₋₂; compute t₁₀.
22. Solve aₙ = 4aₙ₋₁ − 4aₙ₋₂, a₀ = 1, a₁ = 3.
23. Derive the generating function of the Fibonacci numbers and read off F₅.
24. Count the solutions to x + y + z = 10 with 0 ≤ x, y, z ≤ 5.

### Level C — Challenge / HOTS
25. Prove Cₙ = C(2n, n)/(n + 1) by the reflection argument; verify the recurrence C₄ = Σ CᵢC₃₋ᵢ.
26. Show that the number of triangulations of a convex (n + 2)-gon satisfies the Catalan recurrence.
27. Prove Erdős–Szekeres for n = 3 (10 distinct reals), and give a 9-term sequence with no monotone subsequence of length 4.
28. Prove R(3, 3) ≤ 6 and exhibit a colouring of K₅ without monochromatic triangle.
29. Show that {1, …, 8} can be 2-coloured with no monochromatic 3-term arithmetic progression.
30. Prove Dₙ = (n − 1)(Dₙ₋₁ + Dₙ₋₂) and use it to compute D₅ from D₃, D₄.

---

## Chapter Summary
- **Bijection** and **double counting** prove identities by showing both sides count one set: Pascal, Vandermonde, hockey stick, k·C(n, k) = n·C(n − 1, k − 1).
- **Pigeonhole:** N objects in n boxes ⇒ a box with ≥ ⌈N/n⌉; use remainders, partial sums, and cell partitions as "boxes".
- **Inclusion–exclusion:** alternate signs over intersections; applications to φ, derangements Dₙ = n! Σ(−1)ᵏ/k!, and surjections.
- **Recurrences:** set up by the last step; solve via the characteristic equation (r₁ⁿ, r₂ⁿ or (A + Bn)rⁿ).
- **Generating functions** turn convolution into multiplication and recurrences into algebra: F(x) = x/(1 − x − x²).
- **Catalan:** Cₙ = C(2n, n)/(n + 1); 1, 1, 2, 5, 14, 42, …; Dyck paths, triangulations, parentheses.
- **Ramsey:** R(3, 3) = 6; "total disorder is impossible in large systems."

---

## Answer Key

1. The complement map A ↦ S∖A is a bijection from k-subsets to (n − k)-subsets
   - For even subsets: toggling element 1 (add it if absent, remove it if present) changes the size parity, so it is a bijection between even and odd subsets
   - Each class has 2ⁿ/2 = 2ⁿ⁻¹ subsets.
2. C(8, 3) = **56**; through (2, 1): 3 × 10 = **30**.
3. ⌈27/26⌉ = **2**; ⌈100/12⌉ = **9**.
4. 30 + 25 + 20 − 10 − 8 − 6 + 3 = **54**.
5. Multiples of 3: 66; of 5: 40; of 7: 28; of 15: 13; of 21: 9; of 35: 5; of 105: 1. 66 + 40 + 28 − 13 − 9 − 5 + 1 = **108**.
6. D₅ = **44**; D₆ = **265** (D₆ = 5(44 + 9) = 265; or 720 − 720 + 360 − 120 + 30 − 6 + 1 = 265).
7. aₙ = **2·3ⁿ − 2ⁿ** (a₂ = 14, a₃ = 5·14 − 24 = 46 = 54 − 8 ✔).
8. aₙ = (2ⁿ − (−1)ⁿ)/3: **0, 1, 1, 3, 5, 11**.
9. Tₙ = 2Tₙ₋₁ + 1, T₁ = 1, so **Tₙ = 2ⁿ − 1** (induction: Example 124.25).
10. Coefficient of x¹⁰ in 1/((1 − x)(1 − x²)(1 − x⁵)) = **10**.
11. C₅ = C(10, 5)/6 = 252/6 = **42**. Pairings of 6 people around a circle without crossings: 5 (label the people 1–6: {12,34,56}, {12,36,45}, {14,23,56}, {16,23,45}, {16,25,34}).
12. C(10, 3) = 120, C(10, 4) = 210, sum 330 = C(11, 4). ✔
13. Pairs (committee of k, chair): C(n, k)·k = n·C(n − 1, k − 1). Σ_k k·C(n, k) = n·Σ_k C(n − 1, k − 1) = **n·2ⁿ⁻¹**.
14. Choose n people out of n men and n women: by Vandermonde Σ C(n, k)C(n, n − k) = C(2n, n), and C(n, n − k) = C(n, k)
   - n = 4: 1 + 16 + 36 + 16 + 1 = 70 = C(8, 4).
15. By the largest-element argument (Example 124.3). 1 + 3 + 6 + 10 + 15 + 21 = Σ_{i=2}^{7} C(i, 2) = C(8, 3) = **56**.
16. Boxes {1,2}, {3,4}, …, {2n − 1, 2n}: n boxes, n + 1 numbers ⇒ two share a box ⇒ consecutive
   - Divisibility: write each number as 2ᵃm, m odd
   - There are n odd values m ≤ 2n − 1, so two of the n + 1 numbers share m
   - The smaller divides the larger.
17. Split the square into four 1 × 1 squares; two points share a small square; the maximum distance in a unit square is its diagonal, √2.
18. Partial sums for 4, 7, 11, 1, 3, 8: S₀ = 0, S₁ = 4, S₂ = 11, S₃ = 22, S₄ = 23, S₅ = 26, S₆ = 34
   - Mod 6: 0, 4, 5, 4, 5, 2, 4
   - S₁ ≡ S₃ ⇒ a₂ + a₃ = 7 + 11 = 18, divisible by 6 ✔
   - In general: 7 partial sums but only 6 remainders, so two coincide, and their difference is a consecutive block.
19. 4⁶ − 4·3⁶ + 6·2⁶ − 4·1⁶ = 4096 − 2916 + 384 − 4 = **1560**.
20. Sets A₂, A₃, A₅ in {1, …, 30}: 15, 10, 6; pairs: 5, 3, 2; triple: 1. Union = 15 + 10 + 6 − 5 − 3 − 2 + 1 = 22; so φ(30) = 30 − 22 = **8**.
21. The last tile is a square (leaving tₙ₋₁ tilings) or a domino (leaving tₙ₋₂), exclusive cases. t₁ = 1, t₂ = 2, then 3, 5, 8, 13, 21, 34, 55, **t₁₀ = 89**.
22. **aₙ = (n + 2)2ⁿ⁻¹** (a₂ = 8, a₃ = 4·8 − 4·3 = 20 = 5·4 ✔).
23. F(x) − x = xF(x) + x²F(x) ⇒ F(x) = x/(1 − x − x²) = x + x² + 2x³ + 3x⁴ + **5x⁵** + ⋯: F₅ = **5**.
24. Total C(12, 2) = 66; subtract 3·C(6, 2) = 45 (one variable ≥ 6); no two variables can be ≥ 6. Answer **21**.
25. Reflection argument as in Theorem 124.5. C₄ = C₀C₃ + C₁C₂ + C₂C₁ + C₃C₀ = 5 + 2 + 2 + 5 = 14 = C(8, 4)/5 = 70/5 ✔.
26. For a convex polygon with vertices labelled 0, …, n + 1, edge (0, n + 1) lies in exactly one triangle with third vertex i + 1 for some i ∈ {0, …, n}
   - The triangle splits the polygon into an (i + 2)-gon and an (n − i + 1)-gon, giving Tₙ₊₁ = Σ TᵢTₙ₋ᵢ with the same initial value as Catalan (T₀ = 1 for the 2-gon "edge")
   - Therefore: Tₙ = Cₙ.
27. Proof: Example 124.18 with n = 3 (3² + 1 = 10). Sequence: 3, 2, 1, 6, 5, 4, 9, 8, 7 (longest increasing 3, longest decreasing 3).
28. Pigeonhole proof as in Theorem 124.6. K₅ colouring: pentagon edges red, diagonals blue (each is a 5-cycle).
29. Colour 1, 2, 5, 6 red and 3, 4, 7, 8 blue
   - A 3-term AP a, a + d, a + 2d inside {1, 2, 5, 6} would need d ∈ {1, …, 5}
   - Checking all triples (1,2,5), (1,2,6), (1,5,6), (2,5,6): none is an AP (differences 1,3 / 1,4 / 4,1 / 3,1)
   - The same check works for {3, 4, 7, 8}: (3,4,7), (3,4,8), (3,7,8), (4,7,8): none
   - Therefore: no monochromatic 3-AP.
30. Consider where the element n goes: it goes to position i ≠ n (n − 1 choices), and element i goes either to position n (then the remaining n − 2 elements form a derangement: Dₙ₋₂) or elsewhere (then relabel so i behaves like "n": Dₙ₋₁)
   - Therefore: Dₙ = (n − 1)(Dₙ₋₁ + Dₙ₋₂)
   - D₅ = 4(D₄ + D₃) = 4(9 + 2) = **44** ✔.
