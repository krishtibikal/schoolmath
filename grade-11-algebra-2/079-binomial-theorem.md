# Chapter 79 — Binomial Theorem

*Grade 11 · Algebra II*

## Learning Goals

- Expand (a + b)ⁿ for positive integer n using the binomial theorem and Pascal's triangle.
- Find the general term, a specific term, a term independent of x, and the middle term(s).
- Use binomial coefficient identities, including the hockey-stick identity and ΣC(n, r) = 2ⁿ.
- Apply the theorem to approximations and divisibility problems.

## Vocabulary

- **Binomial** — an expression with two terms, such as a + b.
- **Binomial coefficient** — C(n, r) = n!/(r!(n − r)!), the coefficient in the expansion.
- **General term** — T₍ᵣ₊₁₎, the (r + 1)-th term of the expansion.
- **Middle term** — the central term (or the two central terms) of an expansion.
- **Term independent of x** — the constant term.

## 79.1 Expanding by Multiplication and Pascal's Triangle

(a + b)² = a² + 2ab + b²; (a + b)³ = a³ + 3a²b + 3ab² + b³. The coefficients 1, 3, 3, 1 form row 3 of Pascal's triangle, in which each entry is the sum of the two above it.

![Area model of (a + b)² and (a + b)³](assets/ch079-area-model.svg)

Why does Pascal's triangle appear? When we expand (a + b)ⁿ = (a + b)(a + b)…(a + b), each term is made by choosing a or b from every bracket. The term aⁿ⁻ʳbʳ arises when b is chosen from exactly r of the n brackets, which can be done in C(n, r) ways.

## 79.2 The Binomial Theorem

For any positive integer n,

**(a + b)ⁿ = C(n,0)aⁿ + C(n,1)aⁿ⁻¹b + C(n,2)aⁿ⁻²b² + … + C(n,n)bⁿ = Σ C(n, r) aⁿ⁻ʳ bʳ** (r = 0 to n).

Facts: there are n + 1 terms; the powers of a decrease and the powers of b increase, with total degree n in each term; the coefficients are symmetric, C(n, r) = C(n, n − r). Replacing b with −b gives alternating signs: (a − b)ⁿ = Σ (−1)ʳ C(n, r) aⁿ⁻ʳ bʳ.

**Example 79.1.** (x + y)⁵ = x⁵ + 5x⁴y + 10x³y² + 10x²y³ + 5xy⁴ + y⁵.

**Example 79.2.** (2x − 3)⁴ = C(4,0)(2x)⁴ − C(4,1)(2x)³(3) + C(4,2)(2x)²(3)² − C(4,3)(2x)(3)³ + 3⁴ = **16x⁴ − 96x³ + 216x² − 216x + 81**.

**Example 79.3 (sum with conjugates).** (1 + √2)⁵ + (1 − √2)⁵: the odd-power terms cancel, so the sum is 2[1 + C(5,2)·2 + C(5,4)·4] = 2[1 + 20 + 20] = **82**. Similarly (1 + √2)⁵ − (1 − √2)⁵ = **58√2**.

**Example 79.4 (sums of coefficients).** Putting x = 1 in (1 + x)ⁿ gives C(n,0) + C(n,1) + … + C(n,n) = **2ⁿ**. Putting x = −1 gives C(n,0) − C(n,1) + C(n,2) − … = 0, so the sum of the even-indexed coefficients equals the sum of the odd-indexed ones, each 2ⁿ⁻¹. For n = 10 the even ones add to 512.

![Binomial coefficients as bars, symmetric about the middle](assets/ch079-bars.svg)

## 79.3 The General Term

**T₍ᵣ₊₁₎ = C(n, r) aⁿ⁻ʳ bʳ.**

**Example 79.5 (a specific term).** Find the coefficient of x³ in (x² + 1/x)⁶. T₍ᵣ₊₁₎ = C(6, r)(x²)⁶⁻ʳ(x⁻¹)ʳ = C(6, r) x¹²⁻³ʳ. We need 12 − 3r = 3, so r = 3 and the coefficient is C(6, 3) = **20**.

**Example 79.6 (term independent of x).** In (x + 1/x²)⁹, T₍ᵣ₊₁₎ = C(9, r) x⁹⁻³ʳ. Setting 9 − 3r = 0 gives r = 3, so the constant term is C(9, 3) = **84**.

**Example 79.7 (with coefficients).** In (x² + 2/x)⁸, T₍ᵣ₊₁₎ = C(8, r) 2ʳ x¹⁶⁻³ʳ. The coefficient of x⁷: 16 − 3r = 7 → r = 3 → C(8,3)·8 = **448**. The coefficient of x¹⁰: r = 2 → C(8,2)·4 = **112**.

**Example 79.8.** The coefficient of x⁴y² in (3x − y/2)⁶: r = 2, C(6, 2)·3⁴·(−1/2)² = 15 · 81 · ¼ = **1215/4**.

## 79.4 Middle Terms

- If n is **even**, there is one middle term, T₍ₙ/₂₊₁₎.
- If n is **odd**, there are two middle terms, T₍₍ₙ₊₁₎/₂₎ and T₍₍ₙ₊₃₎/₂₎.

**Example 79.9.** In (x + y)⁸ the middle term is T₅ = C(8,4)x⁴y⁴ = **70x⁴y⁴**. In (a + b)⁹ the middle terms are T₅ = C(9,4)a⁵b⁴ = 126a⁵b⁴ and T₆ = 126a⁴b⁵.

**Example 79.10.** The middle term of (x/3 + 9y)¹⁰ is T₆ = C(10,5)(x/3)⁵(9y)⁵ = 252 · (9/3)⁵ x⁵y⁵ = **61 236 x⁵y⁵**.

**Greatest coefficient.** In (1 + x)ⁿ the greatest coefficient is the middle one: C(10,5) = 252 for n = 10; for n = 11 it is C(11,5) = C(11,6) = 462.

**Greatest term.** For (1 + x)¹⁰ at x = ½ the ratio T₍ᵣ₊₁₎/T_r = ((11 − r)/r)·x ≥ 1 for r ≤ 11/3, so the greatest term is T₄ = C(10, 3)/8 = **15**.

## 79.5 Pascal's Triangle Identities

**Pascal's rule:** C(n, r) + C(n, r − 1) = C(n + 1, r).

**Hockey-stick identity:** C(r, r) + C(r + 1, r) + … + C(n, r) = C(n + 1, r + 1).

![Hockey-stick pattern in Pascal's triangle](assets/ch079-hockey.svg)

**Example 79.11.** C(4,4) + C(5,4) + C(6,4) + C(7,4) + C(8,4) + C(9,4) = C(10,5) = **252**.

## 79.6 Applications

**Approximation.** When x is small, (1 + x)ⁿ ≈ 1 + nx + C(n,2)x² + …

**Example 79.12.** (1.01)¹⁰ = (1 + 0.01)¹⁰ ≈ 1 + 10(0.01) + 45(0.0001) + 120(0.000001) = 1 + 0.1 + 0.0045 + 0.00012 = **1.10462** (calculator: 1.104622…). Likewise (0.99)⁵ = (1 − 0.01)⁵ ≈ 1 − 0.05 + 0.001 − 0.00001 = **0.95099**.

**Example 79.13 (exact power).** 99⁵ = (100 − 1)⁵ = 10¹⁰ − 5·10⁸ + 10·10⁶ − 10·10⁴ + 5·10² − 1 = **9 509 900 499**. And 101⁴ = (100 + 1)⁴ = 10⁸ + 4·10⁶ + 6·10⁴ + 4·10² + 1 = **104 060 401**.

**Divisibility.** Write the base as (1 + multiple of d) and expand.

**Example 79.14.** Show that 9ⁿ⁺¹ − 8n − 9 is divisible by 64 for every positive integer n.
9ⁿ⁺¹ = (1 + 8)ⁿ⁺¹ = 1 + 8(n + 1) + C(n+1,2)·8² + C(n+1,3)·8³ + … So 9ⁿ⁺¹ − 8n − 9 = 64[C(n+1,2) + 8C(n+1,3) + …], a multiple of 64. ∎

**Example 79.15 (remainder).** 8¹⁰ = (7 + 1)¹⁰ = 7·(integer) + 1, so the remainder on division by 7 is **1**.

## Common Mistakes

1. Forgetting the coefficient of the inner term: (2x)³ = 8x³, not 2x³.
2. Dropping signs in (a − b)ⁿ: the signs alternate.
3. Counting terms wrongly: (a + b)ⁿ has n + 1 terms, not n.
4. Using T_r instead of T₍ᵣ₊₁₎ = C(n, r) aⁿ⁻ʳ bʳ.
5. Missing the 1/x factors when finding the exponent of x in the general term.
6. Applying the theorem to (a + b)ⁿ with n negative or fractional; this chapter's finite formula holds only for positive integers.

## Practice Sets

### Level A

1. Expand (x + 2)⁴.
2. Expand (a − b)⁵.
3. Expand (1 + 2x)³.
4. How many terms are in (x + y)¹²?
5. Write the 4th term of (x + y)⁷.
6. Find the middle term of (x + y)⁶.
7. Evaluate (1 + 0.1)⁴ exactly using the binomial theorem.
8. Find the sum C(8,0) + C(8,1) + … + C(8,8).
9. Find the coefficient of x² in (1 + x)⁷.
10. Expand (2x − 3)⁴ and check by putting x = 1.

### Level B

11. Find the coefficient of x³ in (2x + 1)⁷.
12. Find the constant term in (x − 2/x)⁶.
13. Find the coefficient of x⁷ in (x² + 2/x)⁸.
14. Find the middle terms of (a + b)⁹.
15. Find the middle term of (x/3 + 9y)¹⁰.
16. Simplify (1 + √2)⁵ + (1 − √2)⁵.
17. Expand (x + 1)⁵ + (x − 1)⁵.
18. Approximate (1.01)¹⁰ to 5 decimal places using the first four terms.
19. Find the value of 99⁵ exactly.
20. If the coefficient of x² in (1 + x)ⁿ is 21, find n.

### Level C

21. Show that 9ⁿ⁺¹ − 8n − 9 is divisible by 64 for all positive integers n.
22. Find the remainder when 8¹⁰ is divided by 7.
23. Find the term independent of x in (x² − 1/x)⁹.
24. Find the greatest term of (1 + x)¹⁰ when x = ½.
25. Prove that C(n,0) − C(n,1) + C(n,2) − … + (−1)ⁿC(n,n) = 0.
26. Prove Pascal's rule C(n, r) + C(n, r − 1) = C(n + 1, r) algebraically.
27. Evaluate C(4,4) + C(5,4) + C(6,4) + C(7,4) + C(8,4) + C(9,4).
28. Find the coefficient of x² in (1 + x)³(1 − x)².
29. Which is larger, 1.01¹⁰⁰⁰ or 1000? Justify with the binomial theorem.
30. Find the greatest coefficient in the expansion of (1 + x)¹¹.

## Chapter Summary

- (a + b)ⁿ = Σ C(n, r) aⁿ⁻ʳbʳ has n + 1 terms with symmetric coefficients; row n of Pascal's triangle lists them.
- General term T₍ᵣ₊₁₎ = C(n, r) aⁿ⁻ʳ bʳ; match the exponent of x to find r.
- One middle term if n is even (T₍ₙ/₂₊₁₎), two if n is odd.
- ΣC(n, r) = 2ⁿ; alternating sum = 0; hockey stick: Σ C(k, r) = C(n + 1, r + 1).
- For small x, (1 + x)ⁿ ≈ 1 + nx + C(n,2)x²; write numbers as (1 + multiple) for divisibility.

## Answer Key

1. x⁴ + 8x³ + 24x² + 32x + 16.
2. a⁵ − 5a⁴b + 10a³b² − 10a²b³ + 5ab⁴ − b⁵.
3. 1 + 6x + 12x² + 8x³.
4. 13.
5. T₄ = C(7,3)x⁴y³ = 35x⁴y³.
6. T₄ = C(6,3)x³y³ = 20x³y³.
7. 1 + 0.4 + 0.06 + 0.004 + 0.0001 = 1.4641.
8. 2⁸ = 256.
9. C(7,2) = 21.
10. 16x⁴ − 96x³ + 216x² − 216x + 81; at x = 1 this is 16 − 96 + 216 − 216 + 81 = 1 = (2 − 3)⁴ ✓.
11. C(7,3)·2³ = 35 · 8 = 280.
12. T₄: C(6,3)(−2)³ = −160.
13. 448.
14. 126a⁵b⁴ and 126a⁴b⁵.
15. 61 236 x⁵y⁵.
16. 82.
17. 2x⁵ + 20x³ + 10x.
18. 1.10462.
19. 9 509 900 499.
20. C(n,2) = 21 ⇒ n(n − 1) = 42 ⇒ n = 7.
21. See Example 79.14.
22. 1.
23. T₍ᵣ₊₁₎ = C(9,r)(x²)⁹⁻ʳ(−1/x)ʳ = (−1)ʳC(9,r)x¹⁸⁻³ʳ; r = 6 gives (+1)·C(9,6) = 84.
24. T₄ = 15 (Section 79.4).
25. Put x = −1 in (1 + x)ⁿ: (1 − 1)ⁿ = 0 (n ≥ 1).
26. n!/(r!(n−r)!) + n!/((r−1)!(n−r+1)!) = n![(n−r+1) + r]/(r!(n−r+1)!) = (n+1)!/(r!(n+1−r)!) = C(n+1, r).
27. C(10, 5) = 252.
28. (1 + x)³(1 − x)² = (1 + x)(1 − x²)² = (1 + x)(1 − 2x² + x⁴); coefficient of x² is −2.
29. 1.01¹⁰⁰⁰ = Σ C(1000, r)(0.01)ʳ, all terms positive. The first six terms are 1, 10, 49.95, 166.17, 414.17, 825.03, which already total ≈ 1466 > 1000. So 1.01¹⁰⁰⁰ is larger (it is ≈ 20 959).
30. C(11,5) = C(11,6) = 462.
