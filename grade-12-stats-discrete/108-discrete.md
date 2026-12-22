# Chapter 108 — Combinatorics, Graph Theory, Number Theory
*Grade 12 (Advanced)*

## Learning Goals
By the end of this chapter you will be able to:
- Count outcomes with the Multiplication Principle, permutations and combinations.
- Count arrangements with repeated items and use inclusion–exclusion and the pigeonhole principle.
- Use Pascal's triangle and the Binomial Theorem to expand (x + y)ⁿ.
- Model situations with graphs; use degrees, the Handshake Lemma, paths, circuits, and trees.
- Decide when an Euler circuit or Euler path exists.
- Use divisibility, primes, gcd and the Euclidean algorithm.
- Compute with modular arithmetic, modular inverses and Fermat's Little Theorem.
- Explain a small example of RSA encryption.
- Count circular arrangements and arrangements with restrictions (together, apart, positional).
- Use the general and middle terms of the binomial expansion to find a specific coefficient or term.
- Prove statements by the Principle of Mathematical Induction.
- Decide whether a relation is reflexive, symmetric and transitive, and describe the equivalence classes it produces.
- Use Euclid's division lemma, the HCF × LCM identity, and prove that √2 is irrational.

## Vocabulary
**Multiplication Principle**, **factorial**, **permutation**, **combination**, **binomial coefficient**, **inclusion–exclusion**, **pigeonhole principle**, **graph**, **vertex**, **edge**, **degree**, **path**, **circuit**, **Euler circuit**, **tree**, **spanning tree**, **planar graph**, **prime**, **gcd**, **modular arithmetic**, **congruence**, **modular inverse**, **circular permutation**, **general term**, **Principle of Mathematical Induction**, **relation**, **equivalence relation**, **equivalence class**, **Euclid's division lemma**, **HCF**, **LCM**, **irrational number**.

---

## 108.1 Counting

### The Multiplication Principle
If a task has stages with m₁, m₂, …, mₖ choices, the whole task can be done in **m₁ · m₂ ⋯ mₖ** ways.

**Example 108.1.** 3 shirts, 2 pants and 2 pairs of shoes. How many outfits?

- Multiply the choices: 3 × 2 × 2 = **12 outfits**
- A tree diagram lists them: each branch multiplies the count

![Counting tree](assets/ch108-counting-tree.svg)

**Example 108.2.** A plate has 3 different letters followed by 3 digits (digits may repeat).

- Letters: 26 · 25 · 24 = 15,600
- Digits: 10³ = 1,000
- Total = **15,600,000**

### Factorials, permutations, combinations
n! = n(n − 1)⋯2·1, with 0! = 1. There are n! ways to arrange n distinct objects in a row.

- **Permutations** (order matters): P(n, r) = n!/(n − r)!.
- **Combinations** (order does not matter): C(n, r) = n!/(r!(n − r)!).

**Why C(n, r) divides by r!:** each group of r objects can be ordered r! ways, and all of those orderings were counted in P(n, r).

**Example 108.3.** Choose 3 of 10 students.

- President, VP and secretary: P(10, 3) = 10·9·8 = **720**
- 3-person committee: C(10, 3) = 720/6 = **120**

**Example 108.4.** A poker hand: C(52, 5) = **2,598,960**.

**Example 108.5 (mixed).** A committee of 4 is formed from 5 men and 6 women with exactly 2 women.

- Choose the men and women: C(5, 2)·C(6, 2)
- Evaluate: 10 · 15 = **150**

### Circular Permutations
Arrangements around a circle are the same if one is a rotation of the other. Fix one object to kill the rotations, then arrange the rest in a line: **n distinct objects can be arranged around a circle in (n − 1)! ways.**

![Circular arrangements](assets/ch108-circular.svg)

**Example 108.5b.** Circular arrangements.

- 6 people around a round table: 5! = **120**
- If two particular people must sit together, treat them as one block (5 units around the circle, 4! ways)
- Order the pair in 2 ways: 2·4! = **48**
- 4 men and 4 women alternately around a table: fix a man, arrange the other 3 men (3! ways), place the women in the 4 gaps (4! ways): **144**
- A necklace of 6 distinct beads can also be turned over, so the count halves: 5!/2 = **60**

### Restricted Arrangements
Strategy: glue together what must be adjacent, count the gluing, then count the internal orders; for "never together," subtract from the total.

**Example 108.5c (together).** Arrangements of TRIANGLE (8 distinct letters) with the 3 vowels I, A, E together.

- Treat the vowels as one block (6 units: 6! ways)
- Order them inside (3! ways)
- Multiply: 6!·3! = **4,320**
- For EQUATION (all 5 vowels together): 4!·5! = **2,880** of the 8! = 40,320 arrangements

**Example 108.5d (positions).** Even 4-digit numbers using distinct digits from {0, 1, 2, 3, 4, 5}.

- Choose the last digit (0, 2, 4) first
- Last digit 0: 5·4·3 = 60
- Last digit 2 or 4: 4·4·3 = 48 each (first digit not 0 and not the last)
- Total 60 + 96 = **156**

**Example 108.5e (committees).** Three committee problems.

- From 6 men and 5 women choose 3 men and 2 women: C(6,3)·C(5,2) = 20·10 = **200**
- A committee of 4 from 7 men and 6 women with at least one woman: C(13,4) − C(7,4) = 715 − 35 = **680**
- At least 3 boys when choosing 5 from 6 boys and 4 girls: C(6,3)C(4,2) + C(6,4)C(4,1) + C(6,5) = 120 + 60 + 6 = **186**

**Example 108.5f (geometry).** Counting diagonals and triangles.

- Diagonals of a decagon: C(10, 2) − 10 = **35**
- Triangles from 8 points of which exactly 3 are collinear: C(8,3) − C(3,3) = **55**

**Identities.** C(n, r) = C(n, n − r); C(n, r) + C(n, r − 1) = C(n + 1, r); P(n, r) = C(n, r)·r!.

### Arrangements with repeated items
The number of distinct arrangements of n objects with n₁, n₂, … identical copies is n!/(n₁! n₂! ⋯).

**Example 108.6b.** MATHEMATICS has 11 letters with M, A, T each twice.

- Divide out repeats: 11!/(2!·2!·2!)
- **= 4,989,600**

**Example 108.6.** MISSISSIPPI has 11 letters: M×1, I×4, S×4, P×2.

- Divide out repeats: 11!/(1!·4!·4!·2!)
- **= 34,650**

### Pascal's triangle and the Binomial Theorem
The entries C(n, k) form Pascal's triangle, and C(n, k) = C(n − 1, k − 1) + C(n − 1, k).

![Pascal's triangle](assets/ch108-pascal.svg)

**Binomial Theorem:** (x + y)ⁿ = Σ C(n, k) xⁿ⁻ᵏ yᵏ (k = 0 to n).

**Why it works:** in (x + y)(x + y)⋯(x + y), a term xⁿ⁻ᵏyᵏ arises by choosing y from k of the n factors, which can be done C(n, k) ways.

**General term.** The (r + 1)-th term of (x + y)ⁿ is **T_(r+1) = C(n, r) xⁿ⁻ʳ yʳ**. **Middle term:** if n is even there is one middle term, T_(n/2 + 1); if n is odd there are two, T_((n+1)/2) and T_((n+3)/2). The coefficients are symmetric and largest in the middle.

![Binomial coefficients, n = 10](assets/ch108-binomial-coeffs.svg)

**Example 108.6c (specific term).** In (x² + 1/x)⁹:

- General term: T_(r+1) = C(9, r)(x²)⁹⁻ʳ(1/x)ʳ = C(9, r)x^(18−3r)
- The term free of x has 18 − 3r = 0, r = 6: **C(9,6) = 84**
- The coefficient of x⁶: 18 − 3r = 6, r = 4: **126**

**Example 108.6d (middle terms).** In (2x + 3)⁷ (n odd, two middle terms):

- T₄ = C(7,3)(2x)⁴(3)³ = **15,120x⁴**
- T₅ = C(7,4)(2x)³(3)⁴ = **22,680x³**

**Example 108.6e (expansion).** (2x − 1/x)⁶ = 64x⁶ − 192x⁴ + 240x² − 160 + 60/x² − 12/x⁴ + 1/x⁶.

**Example 108.6f (approximation and divisibility).**

- Expand: 99⁴ = (100 − 1)⁴ = 10⁸ − 4·10⁶ + 6·10⁴ − 4·10² + 1 = **96,059,601**
- Approximate: (1.01)⁵ ≈ 1 + 0.05 + 0.001 + 0.00001 = 1.05101
- Also 9ⁿ⁺¹ − 8n − 9 is divisible by 64: write 9ⁿ⁺¹ = (1 + 8)ⁿ⁺¹ = 1 + 8(n + 1) + 64(…)

**Sum of even-indexed coefficients** of (1 + x)¹⁰ is 2⁹ = 512 (use x = 1 and x = −1).

**Example 108.7.** Expand (x + 2)⁴.

- Binomial terms: x⁴ + 4(2)x³ + 6(4)x² + 4(8)x + 16
- **= x⁴ + 8x³ + 24x² + 32x + 16**

Setting x = y = 1 shows that each row sums to 2ⁿ (the number of subsets of an n-set).

### Inclusion–Exclusion and Pigeonhole
|A ∪ B| = |A| + |B| − |A ∩ B|, and for three sets, add back the triple overlap.

![Inclusion–exclusion](assets/ch108-inclusion.svg)

**Example 108.8.** How many integers from 1 to 200 are divisible by 3 or 5?

- Count multiples: ⌊200/3⌋ = 66, ⌊200/5⌋ = 40, ⌊200/15⌋ = 13
- Inclusion–exclusion: Total = 66 + 40 − 13 = **93**
- So 200 − 93 = 107 are divisible by neither

**Pigeonhole Principle:** if more than k·m objects are placed into m boxes, some box has more than k objects. In particular, n + 1 objects in n boxes force a box with two.

**Example 108.9.** Among any 13 people, two share a birth month (13 people, 12 months).

---

## 108.1b Mathematical Induction
To prove P(n) for all integers n ≥ n₀:
1. **Base case:** verify P(n₀).
2. **Inductive step:** assume P(k) (the **inductive hypothesis**) and prove P(k + 1).
Then P(n) holds for all n ≥ n₀, like dominoes: the first falls, and each falling domino knocks over the next.

![Induction as dominoes](assets/ch108-induction.svg)

**Example 108.7b.** Prove 1 + 2 + … + n = n(n + 1)/2.

- Base: n = 1 gives 1 = 1
- Step: if the sum to k is k(k + 1)/2, then the sum to k + 1 is k(k + 1)/2 + (k + 1) = (k + 1)(k + 2)/2
- This is the formula for k + 1. ∎

**Example 108.7c (divisibility).** Prove 6 | 7ⁿ − 1.

- Base: 7 − 1 = 6
- Step: if 7ᵏ − 1 = 6m then 7ᵏ⁺¹ − 1 = 7(6m + 1) − 1 = 42m + 6 = 6(7m + 1). ∎

**Example 108.7d (inequality).** Prove n! > 2ⁿ for n ≥ 4.

- Base: 24 > 16
- Step: (k + 1)! = (k + 1)k! > (k + 1)2ᵏ > 2·2ᵏ since k + 1 ≥ 5 > 2. ∎
- (The claim fails for n = 1, 2, 3, which is why the base case is n = 4.)

**Example 108.7e.** Prove Σ 1/(k(k + 1)) = n/(n + 1).

- Base: 1/2 = 1/2
- Step: k/(k + 1) + 1/((k + 1)(k + 2)) = (k² + 2k + 1)/((k + 1)(k + 2)) = (k + 1)/(k + 2). ∎
- Also 1³ + … + n³ = (n(n + 1)/2)² and 1² + … + n² = n(n + 1)(2n + 1)/6

---

## 108.1c Relations and Equivalence Classes
A **relation** R from A to B is a subset of A × B. If A has 3 elements, there are 2⁹ = 512 relations on A. A relation R on A is
- **Reflexive** if (a, a) ∈ R for all a (there are 2⁶ = 64 reflexive relations on a 3-set).
- **Symmetric** if (a, b) ∈ R ⇒ (b, a) ∈ R (also 2⁶ = 64).
- **Transitive** if (a, b), (b, c) ∈ R ⇒ (a, c) ∈ R.
An **equivalence relation** is all three. It splits A into disjoint **equivalence classes** that cover A.

![Equivalence classes mod 3](assets/ch108-equiv-classes.svg)

**Example 108.7f.** "a ≡ b (mod 3)" on {1, …, 10} is an equivalence relation with classes {3, 6, 9}, {1, 4, 7, 10}, {2, 5, 8}.

**Example 108.7g.** "a < b" on ℝ is not reflexive or symmetric (so not equivalence). "a | b" on positive integers is reflexive and transitive but not symmetric. "Same birthday" is an equivalence relation.

**Example 108.7h.** R = {(a, b): |a − b| is even} on ℤ is an equivalence relation with two classes (evens, odds).

---

## 108.2 Graph Theory
A **graph** G consists of **vertices** (points) and **edges** (links between vertices). The **degree** of a vertex is the number of edges at it. A **path** is a sequence of edges joining a sequence of vertices; a **circuit** is a path that starts and ends at the same vertex.

### Handshake Lemma
**The sum of all degrees = 2 × (number of edges)**, since each edge has two ends. Therefore the number of odd-degree vertices is always even.

**Example 108.10.** A graph has degrees 4, 3, 3, 2, 2. The sum is 14, so there are **7 edges**.

### Euler paths and circuits
An **Euler circuit** uses every edge exactly once and returns to the start. A connected graph has an Euler circuit **iff every vertex has even degree**. It has an Euler path (not closed) **iff exactly 0 or 2 vertices have odd degree**.

**Why it works:** each time a path passes *through* a vertex it uses one edge in and one out, so interior vertices need even degree. Only the start and end may be odd.

**Example 108.11 (Königsberg).** Euler modeled the seven bridges as a graph with four land masses A, B, C, D. The degrees are 5, 3, 3, 3 — all odd — so no walk crosses every bridge exactly once.

![Königsberg bridges graph](assets/ch108-konigsberg.svg)

**Example 108.12.** K₅ (every pair of 5 vertices joined):

- Edges: 5·4/2 = 10
- Every vertex has degree 4, so it has an Euler circuit
- In general Kₙ has C(n, 2) edges

### Trees
A **tree** is a connected graph with no circuits. A tree with n vertices has exactly **n − 1 edges**. A **spanning tree** of a connected graph uses all vertices and enough edges to stay connected without a circuit.

![A graph and a spanning tree](assets/ch108-graph-tree.svg)

**Example 108.13.** The graph above has 5 vertices and 8 edges. How many edges must be removed to leave a spanning tree?

- Count: a spanning tree keeps 4 edges, so 4 edges must be removed

### Planar graphs
A graph drawn in the plane with no crossing edges is **planar**. Euler's formula: **V − E + F = 2** (F counts the outer face too). For a cube, V = 8, E = 12, F = 6: 8 − 12 + 6 = 2 ✓.

---

## 108.3 Number Theory

### Divisibility, primes and gcd
a | b means b = a·k for some integer k. Every integer n > 1 has a **unique prime factorization** (Fundamental Theorem of Arithmetic). There are infinitely many primes: if p₁, …, pₖ were all of them, then p₁p₂⋯pₖ + 1 has a prime factor not on the list — a contradiction.

The **greatest common divisor** gcd(a, b) can be found by the **Euclidean algorithm**, based on gcd(a, b) = gcd(b, a mod b).

**Example 108.14.** gcd(252, 198):
252 = 1·198 + 54; 198 = 3·54 + 36; 54 = 1·36 + 18; 36 = 2·18 + 0. So **gcd = 18**.

![Euclidean algorithm](assets/ch108-euclid.svg)

Working backwards gives a **Bézout identity**: 18 = 54 − 36 = 54 − (198 − 3·54) = 4·54 − 198 = 4(252 − 198) − 198 = **4·252 − 5·198**. Check: 1008 − 990 = 18 ✓. Also lcm(a, b) = ab/gcd(a, b) = 252·198/18 = 2,772.

### Euclid's Division Lemma and HCF × LCM
**Euclid's division lemma:** for integers a and b > 0 there are unique q and r with **a = bq + r, 0 ≤ r < b.** The Euclidean algorithm repeats it until the remainder is 0 (the last non-zero remainder is the HCF). For example 455 = 42·10 + 35.

For positive integers, **HCF(a, b) × LCM(a, b) = a × b.**

**Example 108.14b.** HCF(306, 657) = 9. Find the LCM.

- LCM = 306·657/9 = **22,338**
- If HCF = 9, LCM = 360 and one number is 72, the other is 9·360/72 = **45**
- (For three numbers this product rule does *not* hold: LCM(12, 15, 21) = 420 and HCF = 3.)

**Example 108.14c (terminating decimals).** p/q in lowest terms has a terminating decimal expansion iff q = 2ᵐ5ⁿ.

- 13/3125 = 0.00416 terminates (3125 = 5⁵)
- 17/8 = 2.125 terminates
- 29/343 (7³) does not terminate
- 77/210 = 11/30 does not terminate

### Irrationality of √2
Suppose √2 = a/b in lowest terms (gcd(a, b) = 1). Then a² = 2b², so a² is even, hence a is even, a = 2c. Then 4c² = 2b², b² = 2c², so b is even too. Both even contradicts lowest terms. Hence **√2 is irrational.** The same proof shows √p is irrational for every prime p, and that 3 + 2√5 is irrational (if it equaled a rational r, then √5 = (r − 3)/2 would be rational).

### Modular arithmetic
a ≡ b (mod m) means m divides a − b; both have the same remainder when divided by m. Congruences can be added, subtracted and multiplied:
if a ≡ b and c ≡ d (mod m), then a + c ≡ b + d, ac ≡ bd.

![Clock arithmetic](assets/ch108-modular.svg)

**Example 108.15.** Find 2¹⁰⁰ mod 7.

- Since 2³ = 8 ≡ 1, and 100 = 3·33 + 1
- Rewrite: 2¹⁰⁰ = (2³)³³ · 2
- Reduce: ≡ 1³³ · 2 ≡ **2**

**Modular inverse.** a has an inverse mod m exactly when gcd(a, m) = 1. **Example 108.16.** Solve 5x ≡ 3 (mod 17). Since 5 · 7 = 35 ≡ 1, the inverse of 5 is 7, so x ≡ 7 · 3 = 21 ≡ **4**. Check: 5 · 4 = 20 ≡ 3 ✓.

**Fermat's Little Theorem.** If p is prime and p ∤ a, then aᵖ⁻¹ ≡ 1 (mod p).
**Example 108.17.** Find 7¹⁰⁰ mod 13.

- 7¹² ≡ 1, and 100 = 12·8 + 4
- Reduce: 7¹⁰⁰ ≡ 7⁴ = 2401 = 13·184 + 9
- **→ 9**

### A toy RSA example
Public-key encryption uses the difficulty of factoring. Choose primes p = 5, q = 11, so n = 55 and φ = (p − 1)(q − 1) = 40. Pick e = 3 (gcd(3, 40) = 1); then d = 27, because 3 · 27 = 81 ≡ 1 (mod 40).
- Encrypt message m = 4: c = 4³ = 64 ≡ **9** (mod 55).
- Decrypt: 9²⁷ mod 55 = **4** ✓.
Real RSA uses primes with hundreds of digits, so factoring n to find d is infeasible.

---

## Common Mistakes
1. Using permutations when order does not matter (or combinations when it does).
2. Forgetting to divide by the factorials of repeated letters.
3. In inclusion–exclusion, forgetting to subtract the overlap.
4. Using n edges for a tree on n vertices (it is n − 1).
5. Claiming an Euler circuit exists without checking that the graph is connected.
6. Reducing exponents mod m instead of mod φ(m) (or p − 1).
7. Dividing both sides of a congruence by a number that is not invertible mod m.
8. Writing 0! = 0; the correct value is 0! = 1.

---

## Practice Sets

### Level A — Skills
1. A wardrobe has 4 shirts, 3 pants and 2 hats. How many outfits (one of each)?
2. Compute P(10, 3) and C(10, 3).
3. How many distinct arrangements of the letters of BANANA are there?
4. Expand (x + 2)⁴ using the Binomial Theorem.
5. A graph has vertex degrees 4, 3, 3, 2, 2. How many edges does it have?
6. Find gcd(462, 330) and lcm(462, 330).
7. Find 2¹⁰⁰ mod 7 and 3⁴⁵ mod 7.
8. Solve 5x ≡ 3 (mod 17).

### Level B — Applications
9. A committee of 4 is chosen from 5 men and 6 women with exactly 2 women. How many committees?
10. A license plate has 3 different letters followed by 3 digits. How many plates?
11. How many integers from 1 to 200 are divisible by 3 or 5?
12. What is the smallest number of integers that guarantees two have the same remainder when divided by 7?
13. How many edges does K₈ have? Does K₆ have an Euler circuit? Does K₄?
14. A tree has 10 vertices. How many edges does it have? What is the sum of its degrees?
15. Using the toy RSA key n = 55, e = 3, d = 27, encrypt the message 8.
16. Find the remainder when 7¹⁰⁰ is divided by 13.

### Level C — Challenge
17. Prove that each row of Pascal's triangle sums to 2ⁿ in two ways: with the Binomial Theorem and with a counting argument.
18. Prove that every graph has an even number of vertices of odd degree.
19. In how many ways can 6 people sit around a round table, if rotations count as the same seating?
20. Prove there are infinitely many primes.
21. How many arrangements of TRIANGLE have all three vowels together?
22. In how many ways can 8 people sit at a round table if two particular people must sit together?
23. How many ways can 4 men and 4 women sit alternately around a round table?
24. Find the number of even 4-digit numbers with distinct digits from {0, 1, 2, 3, 4, 5}.
25. Find the term free of x in (x² + 1/x)⁹ and the coefficient of x⁶.
26. Write the two middle terms of (2x + 3)⁷.
27. Compute 99⁴ by the binomial theorem.
28. Prove by induction that 1 + 2 + … + n = n(n + 1)/2.
29. Prove by induction that 6 divides 7ⁿ − 1 for all n ≥ 1.
30. Prove by induction that n! > 2ⁿ for all n ≥ 4.
31. Prove by induction that Σ 1/(k(k + 1)) = n/(n + 1).
32. On A = {1, …, 10}, define a R b iff a ≡ b (mod 3). Show R is an equivalence relation and list the classes.
33. Is "a divides b" on the positive integers an equivalence relation? Explain.
34. State Euclid's division lemma and use it to find gcd(4052, 12576).
35. HCF(306, 657) = 9. Find LCM(306, 657). If HCF = 9, LCM = 360 and one number is 72, find the other.
36. Without long division decide which terminate: 13/3125, 17/8, 29/343, 77/210.
37. Prove that √2 is irrational and that 3 + 2√5 is irrational.
38. Number of diagonals in a decagon; triangles from 8 points with 3 collinear.
39. From 6 men and 5 women choose a committee of 3 men and 2 women; and, from 7 men and 6 women choose 4 with at least one woman.
40. Prove 9ⁿ⁺¹ − 8n − 9 is divisible by 64 for n ≥ 1.

---

## Chapter Summary
- Multiplication Principle; P(n, r) = n!/(n − r)!; C(n, r) = n!/(r!(n − r)!).
- Repeated items: n!/(n₁!n₂!⋯). Binomial Theorem: (x + y)ⁿ = Σ C(n, k)xⁿ⁻ᵏyᵏ.
- |A ∪ B| = |A| + |B| − |A ∩ B|; pigeonhole: n + 1 objects in n boxes.
- Σ deg = 2E. Euler circuit ⇔ connected with all degrees even. Tree: n vertices, n − 1 edges. V − E + F = 2.
- Euclidean algorithm: gcd(a, b) = gcd(b, a mod b); Bézout: gcd = ax + by.
- Circular: (n − 1)! (and half for necklaces). T_(r+1) = C(n, r)xⁿ⁻ʳyʳ; middle term(s).
- Induction: base case + (P(k) ⇒ P(k + 1)). Equivalence relation: reflexive, symmetric, transitive → partition into classes.
- Euclid: a = bq + r; HCF × LCM = product (two numbers); p/q terminates iff q = 2ᵐ5ⁿ; √p is irrational.
- Modular arithmetic respects +, −, ×. Fermat: aᵖ⁻¹ ≡ 1 (mod p). RSA: c = mᵉ mod n, m = cᵈ mod n.

---

## Answer Key
1. 4 · 3 · 2 = **24**.
2. P(10, 3) = **720**; C(10, 3) = **120**.
3. 6!/(3!·2!) = 720/12 = **60**.
4. **x⁴ + 8x³ + 24x² + 32x + 16**.
5. Sum = 14 → **7 edges**.
6. Euclidean algorithm:
   - 462 = 1·330 + 132; 330 = 2·132 + 66; 132 = 2·66 → gcd = **66**
   - lcm = 462·330/66 = **2,310**
7. Powers mod n:
   - 2¹⁰⁰ ≡ **2**
   - 3⁴⁵: 3⁶ ≡ 1 and 45 = 6·7 + 3, so 3⁴⁵ ≡ 27 ≡ **6**
8. **x ≡ 4 (mod 17)**.
9. C(5,2)·C(6,2) = **150**.
10. 26·25·24·1000 = **15,600,000**.
11. 66 + 40 − 13 = **93**.
12. There are 7 possible remainders, so **8** integers.
13. C(8,2) = **28** edges. K₆ has all degrees 5 (odd) → **no** Euler circuit. K₄ has degrees 3 → **no**.
14. **9 edges**; degree sum = **18**.
15. 8³ = 512 = 9·55 + 17 → **17**. (Check: 17²⁷ ≡ 8 mod 55.)
16. 7¹² ≡ 1 (mod 13), 100 = 12·8 + 4, 7⁴ = 2401 ≡ **9**.
17. Binomial Theorem with x = y = 1: (1 + 1)ⁿ = ΣC(n, k) = 2ⁿ. Counting: each subset of an n-set has some size k, and there are C(n, k) subsets of size k; there are 2ⁿ subsets in total (each element is in or out).
18. Σ deg = 2E is even. A sum of integers is even only if it has an even number of odd terms.
19. Fix one person to remove rotations; arrange the other 5 in a line: 5! = **120**.
20. Suppose p₁, …, pₖ are all primes. N = p₁p₂⋯pₖ + 1 leaves remainder 1 on division by each pᵢ, so no pᵢ divides N. But N > 1 has a prime factor, which is not on the list — contradiction.
21. 6!·3! = **4,320**.
22. Treat the pair as one block: 6!·2 = **1,440**.
23. 3!·4! = **144**.
24. Even numbers by last digit:
   - Last digit 0: 5·4·3 = 60
   - Last digit 2 or 4: 4·4·3 each
   - Total **156**
25. r = 6 gives C(9,6) = **84**; r = 4 gives coefficient **126**.
26. T₄ = **15,120x⁴**; T₅ = **22,680x³**.
27. (100 − 1)⁴ = **96,059,601**.
28. Base 1 = 1; step k(k + 1)/2 + (k + 1) = (k + 1)(k + 2)/2.
29. Base 6; 7ᵏ⁺¹ − 1 = 7(7ᵏ − 1) + 6, both terms divisible by 6.
30. Base 4! = 24 > 16; (k + 1)! = (k + 1)k! > (k + 1)2ᵏ > 2ᵏ⁺¹.
31. Base 1/2; k/(k + 1) + 1/((k + 1)(k + 2)) = (k + 1)/(k + 2).
32. Reflexive (a − a = 0), symmetric (3 | a − b ⇒ 3 | b − a), transitive (a − b and b − c divisible by 3 ⇒ a − c); classes {3, 6, 9}, {1, 4, 7, 10}, {2, 5, 8}.
33. No: it is reflexive and transitive but not symmetric (2 | 4 but 4 ∤ 2).
34. Euclidean algorithm:
   - 12576 = 3·4052 + 420; 4052 = 9·420 + 272; 420 = 1·272 + 148
   - 272 = 1·148 + 124; 148 = 1·124 + 24; 124 = 5·24 + 4; 24 = 6·4
   - Result: gcd **4**
35. LCM = 306·657/9 = **22,338**; other number = 9·360/72 = **45**.
36. 13/3125 (5⁵) and 17/8 (2³) terminate; 29/343 (7³) and 77/210 = 11/30 (factor 3) do not.
37. See the proof in 71.3 (a and b both even; and if 3 + 2√5 = r then √5 = (r − 3)/2 is rational, contradiction).
38. C(10, 2) − 10 = **35**; C(8, 3) − 1 = **55**.
39. C(6,3)·C(5,2) = **200**; C(13,4) − C(7,4) = **680**.
40. (1 + 8)ⁿ⁺¹ = 1 + 8(n + 1) + C(n+1, 2)8² + …; so 9ⁿ⁺¹ − 8n − 9 = 64[C(n+1,2) + 8C(n+1,3) + …].
