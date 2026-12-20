# Chapter 76 — Sequences and Series
*Grade 11 · Algebra II*

## Learning Goals
By the end of this chapter you will be able to:
- Describe a sequence as a function whose domain is the positive integers.
- Write sequences with explicit and recursive rules, and translate between them.
- Recognize and model arithmetic and geometric sequences.
- Use sigma notation and find sums of finite arithmetic and geometric series.
- Decide when an infinite geometric series converges, and find its sum.
- Apply series to loans, savings, growth and bouncing-ball problems.
- Insert arithmetic and geometric means, use the harmonic progression, and prove and apply AM ≥ GM ≥ HM.
- Sum the special series Σn, Σn² and Σn³, and arithmetic-geometric series.

## Vocabulary
**sequence (progression)**, **A.P.**, **G.P.**, **H.P.**, **arithmetic mean (AM)**, **geometric mean (GM)**, **harmonic mean (HM)**, **arithmetic-geometric series**, **telescoping**, **term**, **explicit formula**, **recursive formula**, **common difference**, **common ratio**, **series**, **partial sum**, **sigma notation**, **converge**, **diverge**, **infinite geometric series**.

---

## 76.1 Sequences as Functions
A **sequence** is an ordered list of numbers a₁, a₂, a₃, …. It is a function a(n) whose input is the position n = 1, 2, 3, … and whose output is the **term** aₙ.

- An **explicit formula** gives aₙ directly from n.
- A **recursive formula** gives the first term(s) and a rule using earlier terms.

**Example 76.1.** Explicit: aₙ = n² − 2n gives −1, 0, 3, 8, 15, …

**Example 76.2.** Recursive: a₁ = 3, aₙ = 2aₙ₋₁ − 1 gives 3, 5, 9, 17, 33, …
(5 = 2·3 − 1, 9 = 2·5 − 1, …). To find a₁₀₀ recursively you would need all 99 earlier terms, which is why explicit formulas are valuable.

The Fibonacci numbers 1, 1, 2, 3, 5, 8, … are recursive: aₙ = aₙ₋₁ + aₙ₋₂.

---

## 76.2 Arithmetic Sequences
In an **arithmetic sequence** consecutive terms differ by a constant **d**.

- Recursive: aₙ = aₙ₋₁ + d
- Explicit: **aₙ = a₁ + (n − 1)d**

![Arithmetic sequence graph](assets/ch076-arithmetic.svg)

**Why it works:** to reach term n from term 1 you add d exactly (n − 1) times. The graph is a set of points on a line with slope d, so an arithmetic sequence is a *linear* function on the integers.

**Example 76.3.** For 7, 12, 17, …: d = 5, aₙ = 7 + 5(n − 1) = 5n + 2. Then a₂₀ = 102.

**Example 76.4.** An arithmetic sequence has a₄ = 19 and a₁₀ = 43. Find aₙ.
From a₁₀ − a₄ = 6d = 24 → d = 4. Then a₁ = 19 − 3·4 = 7, so **aₙ = 4n + 3**.

---

## 76.3 Geometric Sequences
In a **geometric sequence** each term is the previous term times a constant **r**.

- Recursive: aₙ = r·aₙ₋₁
- Explicit: **aₙ = a₁·rⁿ⁻¹**

![Geometric sequence graph](assets/ch076-geometric.svg)

A geometric sequence is an *exponential* function on the integers. If r > 1 it grows; if 0 < r < 1 it decays; if r < 0 the terms alternate in sign.

**Example 76.5.** 5, 15, 45, … has r = 3. a₆ = 5·3⁵ = 1215.

**Example 76.6.** A geometric sequence has a₂ = 12 and a₅ = 96. Then a₅/a₂ = r³ = 8, so r = 2 and a₁ = 6. **aₙ = 6·2ⁿ⁻¹**.

**Example 76.7 (compound interest).** $2000 invested at 5% annual interest multiplies by 1.05 each year: aₙ = 2000(1.05)ⁿ. After 10 years: 2000(1.05)¹⁰ ≈ **$3257.79**.

---

## 76.4 Series and Sigma Notation
A **series** is the sum of the terms of a sequence. The **partial sum** is Sₙ = a₁ + a₂ + … + aₙ.

**Sigma notation:** Σₖ₌₁ⁿ aₖ means "add aₖ for k = 1, 2, …, n".

**Example 76.8.** Σₖ₌₁⁵ (2k − 1) = 1 + 3 + 5 + 7 + 9 = 25.

### Arithmetic series
Write the sum forwards and backwards; every vertical pair adds to a₁ + aₙ.

![Gauss pairing](assets/ch076-gauss.svg)

**Sₙ = n(a₁ + aₙ)/2** (n terms times the average of the first and last).

**Example 76.9.** Add 7 + 12 + … + 102 (20 terms): S₂₀ = 20(7 + 102)/2 = **1090**.

**Example 76.10.** Σₖ₌₁⁵⁰ (3k + 1): a₁ = 4, a₅₀ = 151, S = 50(155)/2 = **3875**.

### Geometric series
Let S = a₁ + a₁r + … + a₁rⁿ⁻¹. Then rS = a₁r + … + a₁rⁿ. Subtract: S − rS = a₁ − a₁rⁿ, so

**Sₙ = a₁(1 − rⁿ)/(1 − r)** (r ≠ 1).

**Example 76.11.** 3 + 6 + 12 + … (8 terms): S₈ = 3(1 − 2⁸)/(1 − 2) = 3·255 = **765**.

---

## 76.5 Infinite Geometric Series
When |r| < 1, rⁿ → 0 as n grows, so the partial sums settle to a limit:

**S = a₁/(1 − r)**.

If |r| ≥ 1 the series **diverges** (the sums do not settle). Every non-zero arithmetic series diverges.

![Partial sums converging](assets/ch076-convergence.svg)

**Example 76.12.** 12 + 4 + 4/3 + … has r = 1/3, so S = 12/(1 − 1/3) = **18**.

The picture below makes ½ + ¼ + ⅛ + … = 1 visible: each piece fills half of what is left of a unit square.

![Geometric series in a square](assets/ch076-geo-series.svg)

**Example 76.13 (repeating decimals).** 0.272727… = 0.27 + 0.0027 + … with a₁ = 0.27, r = 0.01: S = 0.27/0.99 = 27/99 = **3/11**.

**Example 76.14 (bouncing ball).** A ball dropped from 10 ft rebounds 60% of its previous height each bounce. Total distance: 10 (first fall) + 2(6 + 3.6 + …) = 10 + 2·6/(1 − 0.6) = 10 + 30 = **40 ft**.

**Example 76.15 (savings).** Deposits of $100 at the end of each month earn 0.5% per month. After 24 months the deposits form a geometric series: 100(1.005)²³ + … + 100 = 100(1.005²⁴ − 1)/0.005 ≈ **$2543.20**.

**Example 76.16 (depreciation).** A car worth $24,000 loses 15% of its value each year, so its value is vₙ = 24000(0.85)ⁿ. After 5 years: 24000(0.85)⁵ ≈ $10,649. Since r = 0.85 is between 0 and 1, this is geometric *decay*.

**Example 76.17 (recursive to explicit).** The rule a₁ = 5, aₙ = aₙ₋₁ + 3 adds 3 each step, so it is arithmetic with d = 3 and aₙ = 5 + 3(n − 1) = 3n + 2. The rule a₁ = 5, aₙ = 3aₙ₋₁ multiplies by 3, so it is geometric: aₙ = 5·3ⁿ⁻¹.

### Summary of formulas
![Sequence and series formulas](assets/ch076-formulas.svg)

---

## 76.6 Means: AM, GM and HM
**Inserting means.** Numbers placed between a and b so that the whole list is a progression are called *means*.

- **Arithmetic means.** Inserting n AMs between a and b gives an A.P. with n + 2 terms, so d = (b − a)/(n + 1). The single AM of a and b is A = (a + b)/2.
- **Geometric means.** Inserting n GMs gives a G.P. with r = (b/a)^(1/(n+1)). The single GM of positive a, b is G = √(ab).

**Example 76.18.** Insert 4 AMs between 3 and 23.
d = (23 − 3)/5 = 4, giving 3, **7, 11, 15, 19**, 23.

**Example 76.19.** Insert 3 GMs between 1 and 16.
r⁴ = 16 → r = 2, giving 1, **2, 4, 8**, 16.

### Harmonic progression (H.P.)
Numbers are in H.P. when their *reciprocals* form an A.P. So the n-th term is **hₙ = 1/(a + (n − 1)d)**, where a, d belong to the reciprocal A.P. The **harmonic mean** of a and b is H = 2ab/(a + b).

![Harmonic progression](assets/ch076-harmonic.svg)

**Example 76.20.** The 4th term of an H.P. is 1/7 and its 9th term is 1/17. Find the 12th term.
The reciprocals form an A.P. with 4th term 7 and 9th term 17, so 5d = 10, d = 2, a = 1. The 12th reciprocal is 1 + 11·2 = 23, so **h₁₂ = 1/23**.

### The AM–GM–HM inequality
For positive a, b: **A ≥ G ≥ H**, with equality only when a = b. Moreover A·H = G².

**Proof of A ≥ G.** (√a − √b)² ≥ 0 → a + b − 2√(ab) ≥ 0 → (a + b)/2 ≥ √(ab). The semicircle picture shows the same fact: the radius (a + b)/2 is at least the height √(ab).

![AM-GM on a semicircle](assets/ch076-am-gm.svg)

**Proof of G ≥ H.** G² = AH and A ≥ G, so H = G²/A ≤ G²/G = G.

For example a = 2, b = 8 gives A = 5, G = 4, H = 3.2 and indeed 5 · 3.2 = 16 = 4².

![HM ≤ GM ≤ AM](assets/ch076-means.svg)

**Generalisation.** For positive x₁, …, xₙ, (x₁ + … + xₙ)/n ≥ (x₁ x₂ … xₙ)^(1/n).

**Example 76.21 (optimisation).** For x > 0 find the minimum of 4x + 9/x.
By AM ≥ GM: (4x + 9/x)/2 ≥ √(36) = 6, so 4x + 9/x ≥ 12, with equality when 4x = 9/x, i.e. x = 3/2. **Minimum 12.**

**Example 76.22.** Two positive numbers have sum 12. Their product is at most G² ≤ A² = 36, attained at 6 and 6.

---

## 76.7 Sums of Special Series
Three sums come up repeatedly:

| Series | Sum |
|---|---|
| Σk = 1 + 2 + … + n | **n(n + 1)/2** |
| Σk² = 1² + 2² + … + n² | **n(n + 1)(2n + 1)/6** |
| Σk³ = 1³ + 2³ + … + n³ | **[n(n + 1)/2]²** |

![Triangular numbers](assets/ch076-triangular.svg)

**Why Σk³ = (Σk)².** Each cube k³ can be drawn as a k × k square arranged k times; the pieces tile a square of side 1 + 2 + … + n.

![Sum of cubes is a square](assets/ch076-cubes.svg)

**Proof of Σk².** Use (k + 1)³ − k³ = 3k² + 3k + 1 and add for k = 1 … n. The left side telescopes to (n + 1)³ − 1. So 3Σk² = (n + 1)³ − 1 − 3·n(n + 1)/2 − n, which simplifies to n(n + 1)(2n + 1)/2, giving the formula.

**Example 76.23.** Find 1² + 2² + … + 10² and 1³ + … + 10³.
Σk² = 10·11·21/6 = **385**. Σk³ = (55)² = **3025**.

**Example 76.24.** Find Σₖ₌₁¹⁰ k(k + 2).
Expand: Σk² + 2Σk = 385 + 2·55 = **495**.

**Example 76.25.** Find 1·2 + 2·3 + … + n(n + 1).
= Σk² + Σk = n(n + 1)(2n + 1)/6 + n(n + 1)/2 = **n(n + 1)(n + 2)/3**. For n = 10 this is 440.

**Example 76.26.** Sum of the squares of the first n odd numbers.
Σ(2k − 1)² = 4Σk² − 4Σk + n = n(2n − 1)(2n + 1)/3. For n = 5: 1 + 9 + 25 + 49 + 81 = 165.

---

## 76.8 Arithmetic-Geometric Series
A series whose terms are (arithmetic term) × (geometric term), such as 1 + 2x + 3x² + …, is arithmetic-geometric: the k-th term is (a + (k − 1)d)·r^(k−1).

**Method.** Multiply S by r, subtract, and the leftover is a geometric series.

**Example 76.27.** Find S = 1 + 2·2 + 3·2² + … + 10·2⁹.
S = Σ k·2^(k−1). Then 2S = Σ k·2ᵏ, and S − 2S = 1 + 2 + 4 + … + 2⁹ − 10·2¹⁰ = (2¹⁰ − 1) − 10·2¹⁰. So −S = 1023 − 10240, **S = 9217.**
Compare the general result Σₖ₌₁ⁿ k·2^(k−1) = (n − 1)2ⁿ + 1.

**Example 76.28 (infinite).** S = 1 + 2/2 + 3/4 + 4/8 + … = Σ k·(1/2)^(k−1).
S − S/2 = 1 + 1/2 + 1/4 + … = 2, so S/2 = 2 and **S = 4**.

**Formula.** If |r| < 1, Σ (a + (k − 1)d) r^(k−1) = a/(1 − r) + dr/(1 − r)².

**Example 76.29.** Sum 1 + 4/5 + 7/25 + 10/125 + …
Here a = 1, d = 3, r = 1/5: 1/(4/5) + 3(1/5)/(16/25) = 5/4 + 15/16 = **35/16**.

---

## Common Mistakes
1. Using aₙ = a₁ + nd (should be (n − 1)d) — check n = 1 returns a₁.
2. Using the infinite-sum formula when |r| ≥ 1.
3. Confusing the *sequence* (terms) with the *series* (sum).
4. Using rⁿ instead of rⁿ⁻¹ in the explicit geometric formula.
5. Miscounting the number of terms: from 7 to 102 in steps of 5 is (102 − 7)/5 + 1 = 20 terms.
6. Using AM ≥ GM for negative numbers — it needs all quantities positive.
7. Applying AM ≥ GM to get a minimum without checking that equality can occur.
8. Treating the terms of an H.P. as an A.P.; take reciprocals first.
9. Using n(n + 1)(2n + 1)/6 for Σk³ or mixing up the three special sums.

---

## Practice Sets

### Level A — Skills
1. List the first five terms of aₙ = 3n² − n.
2. List the first five terms of a₁ = 4, aₙ = 3aₙ₋₁ − 2.
3. Classify as arithmetic, geometric or neither, giving d or r: (a) 4, 9, 14, 19 (b) 2, 6, 18, 54 (c) 1, 4, 9, 16 (d) 80, 40, 20, 10.
4. Write an explicit formula for −3, 1, 5, 9, … and find a₃₀.
5. Write the explicit formula for 2, −6, 18, … and find a₇.
6. Find the sum 5 + 9 + 13 + … + a₂₅.
7. Evaluate Σₖ₌₁¹⁰ (2k − 1).
8. Find the sum of the first 6 terms of 2 + 6 + 18 + ….
9. Find 18 + 6 + 2 + ….
10. Does 5 + 10 + 20 + … have a finite sum? Explain.
11. Write 0.545454… as a fraction.

### Level B — Applications
12. A theater has 12 seats in row 1, and each row has 2 more seats than the previous. How many seats are in row 20, and how many in 20 rows?
13. A job pays $40,000 in year 1 with a 3% raise each year. Find the salary in year 10 and the total earned in 10 years.
14. A ball dropped from 20 ft rebounds to 3/4 of its previous height each time. Find the total distance it travels before coming to rest.
15. You deposit $200 at the end of each month in an account earning 0.4% per month. What is the balance after 36 months?
16. An arithmetic sequence has a₃ = 11 and a₉ = 35. Find a₁, d, and S₁₂.
17. In 3, 6, 12, …, which term first exceeds 1000?
18. A bacteria culture of 500 doubles every 3 hours. How many bacteria after 24 hours?

### Level C — Challenge
19. Prove that the sum of the first n odd numbers is n².
20. Find the arithmetic mean and the (positive) geometric mean of 4 and 36 — that is, the middle term x of 4, x, 36 in each type of sequence.
21. An infinite geometric series has a₁ = 5 and sum 20. Find r.
22. Use a series to show that 0.999… = 1.
23. Show that 1/(1·2) + 1/(2·3) + … + 1/(99·100) = 99/100. (Hint: 1/(k(k+1)) = 1/k − 1/(k+1).)
24. Insert 5 arithmetic means between 2 and 20.
25. Insert 2 geometric means between 3 and 81.
26. Find the harmonic mean of 4 and 36 and verify A·H = G².
27. Find 1² + 2² + … + 20².
28. Find 11³ + 12³ + … + 20³.
29. For x > 0, find the minimum value of x + 16/x and the x at which it occurs.
30. For positive a, b, c prove (a + b + c)(1/a + 1/b + 1/c) ≥ 9.
31. Find Σₖ₌₁¹⁰ k(k + 1)(k + 2) given that it equals n(n + 1)(n + 2)(n + 3)/4 with n = 10, and check by adding the first three terms of the case n = 3.
32. Find the sum of all multiples of 7 between 100 and 1000.
33. Find S = 1/2 + 2/4 + 3/8 + 4/16 + … .
34. The 3rd and 7th terms of an H.P. are 1/5 and 1/9. Find the 11th term and the n-th term.
35. Find a₁ + a₃ + a₅ + … for a G.P. with first term 27 and ratio 2/3 (sum to infinity of the odd-position terms).

---

## Chapter Summary
- A sequence is a function on the positive integers; rules can be explicit or recursive.
- Arithmetic: aₙ = a₁ + (n − 1)d (linear). Geometric: aₙ = a₁rⁿ⁻¹ (exponential).
- Sₙ (arithmetic) = n(a₁ + aₙ)/2. Sₙ (geometric) = a₁(1 − rⁿ)/(1 − r).
- An infinite geometric series converges to a₁/(1 − r) exactly when |r| < 1.
- Series model savings, loans, depreciation, and repeating decimals.
- H.P.: reciprocals form an A.P. AM ≥ GM ≥ HM for positive numbers, with A·H = G².
- Σk = n(n + 1)/2, Σk² = n(n + 1)(2n + 1)/6, Σk³ = [n(n + 1)/2]².
- Arithmetic-geometric series: compute S − rS to reach a geometric series; for |r| < 1 the sum is a/(1 − r) + dr/(1 − r)².

---

## Answer Key
1. 2, 10, 24, 44, 70.
2. 4, 10, 28, 82, 244.
3. (a) arithmetic, d = 5 (b) geometric, r = 3 (c) neither (squares) (d) geometric, r = 1/2.
4. d = 4: aₙ = −3 + 4(n − 1) = 4n − 7; a₃₀ = 113.
5. aₙ = 2(−3)ⁿ⁻¹; a₇ = 2·729 = 1458.
6. a₂₅ = 5 + 24·4 = 101; S = 25(5 + 101)/2 = 1325.
7. 100.
8. S₆ = 2(3⁶ − 1)/2 = 728.
9. r = 1/3: 18/(1 − 1/3) = 27.
10. No: r = 2, |r| ≥ 1, the sums grow without bound.
11. 54/99 = 6/11.
12. a₂₀ = 12 + 19·2 = 50 seats; total 20(12 + 50)/2 = 620 seats.
13. Year 10: 40000(1.03)⁹ ≈ $52,190.93. Total: 40000(1.03¹⁰ − 1)/0.03 ≈ $458,555.17.
14. 20 + 2·15/(1 − 0.75) = 20 + 120 = 140 ft.
15. 200(1.004³⁶ − 1)/0.004 ≈ $7727.62.
16. 6d = 24 → d = 4; a₁ = 11 − 8 = 3; a₁₂ = 47; S₁₂ = 12(3 + 47)/2 = 300.
17. 3·2ⁿ⁻¹ > 1000 → 2ⁿ⁻¹ > 333.3 → n − 1 = 9 → n = 10 (a₁₀ = 1536; a₉ = 768).
18. 8 doublings: 500·2⁸ = 128,000.
19. The odd numbers form an arithmetic sequence with a₁ = 1, aₙ = 2n − 1. Sₙ = n(1 + 2n − 1)/2 = n².
20. Arithmetic: (4 + 36)/2 = 20. Geometric: x² = 4·36 = 144 → x = 12 (−12 is possible if negative ratios are allowed).
21. 5/(1 − r) = 20 → 1 − r = 1/4 → r = 3/4.
22. 0.9 + 0.09 + … has a₁ = 0.9, r = 0.1: S = 0.9/0.9 = 1.
23. Telescoping: (1 − 1/2) + (1/2 − 1/3) + … + (1/99 − 1/100) = 1 − 1/100 = 99/100.
24. d = 18/6 = 3: 5, 8, 11, 14, 17.
25. r³ = 27, r = 3: 9, 27.
26. H = 2·4·36/40 = 7.2. A = 20, G = 12; A·H = 144 = G² ✓.
27. 20·21·41/6 = 2870.
28. (210)² − (55)² = 44100 − 3025 = 41075.
29. x + 16/x ≥ 2√16 = 8, equality at x = 16/x → x = 4. Minimum **8** at x = 4.
30. Expanding gives 3 + (a/b + b/a) + (a/c + c/a) + (b/c + c/b). Each pair is ≥ 2 by AM–GM, so the total is ≥ 9.
31. 10·11·12·13/4 = 4290. Check n = 3: 6 + 24 + 60 = 90 = 3·4·5·6/4 ✓.
32. Multiples are 105, 112, …, 994: 128 terms; S = 128(105 + 994)/2 = **70336**.
33. Σk/2ᵏ = (1/2)·Σk(1/2)^(k−1) = (1/2)(4) = **2**.
34. Reciprocals form an A.P. with 3rd term 5 and 7th term 9, so d = 1, a = 3; n-th reciprocal = n + 2. h₁₁ = 1/13; hₙ = 1/(n + 2).
35. Odd-position terms: 27, 27(4/9) = 12, … with ratio 4/9: sum = 27/(1 − 4/9) = **243/5 = 48.6**.
