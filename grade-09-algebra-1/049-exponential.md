# Chapter 49 — Exponents, Radicals and Exponential Functions
*Grade 9 · Algebra I*

## Learning Goals
By the end of this chapter you will be able to:
- Apply the laws of integer exponents to simplify expressions.
- Explain how rational exponents extend integer exponents, and convert between radical and exponent form.
- Simplify, add, multiply and rationalize square-root and cube-root expressions.
- Explain why the sum of a rational and an irrational number is irrational.
- Recognize exponential growth and decay from tables, graphs and equations.
- Write and use f(x) = a·bˣ to model situations such as compound interest, depreciation and half-life.
- Rewrite exponential expressions to reveal rates (e.g. yearly vs. monthly growth).
- Compare linear and exponential growth.
- Place the number sets N ⊂ W ⊂ Z ⊂ Q ⊂ R, and locate irrational numbers such as √2 and √3 on the number line.
- Convert a terminating or repeating decimal to p/q, and prove that √2 is irrational.
- Apply the laws of exponents to real numbers with rational exponents.

## Vocabulary
**base**, **exponent**, **power**, **zero exponent**, **negative exponent**, **radical**, **index**, **radicand**, **rational exponent**, **rational number**, **irrational number**, **rationalizing**, **exponential function**, **growth factor**, **decay factor**, **initial value**, **compound interest**, **half-life**, **asymptote**, **natural, whole, integer, real numbers**, **terminating and non-terminating recurring decimal**, **conjugate**.

---

## 49.1 Laws of Integer Exponents

An exponent counts repeated factors: aⁿ = a·a·…·a (n factors). From this meaning, every law follows.

![Exponent laws](assets/ch049-exponent-laws.svg)

**Why it works (product law).** x³ · x⁴ = (x·x·x)(x·x·x·x) = seven factors of x = x⁷. Counting factors means *adding* exponents.

![Counting factors](assets/ch049-factor-count.svg)

**Why a⁰ = 1.** Keep the quotient law going: a³ ÷ a³ = a³⁻³ = a⁰. But anything divided by itself is 1, so a⁰ = 1 (a ≠ 0).

**Why a⁻ⁿ = 1/aⁿ.** a² ÷ a⁵ = a⁻³ by the quotient law, and also (a·a)/(a·a·a·a·a) = 1/a³. So a⁻³ = 1/a³.

**Example 49.1.** Simplify (2x³y)³ · y⁻².
- Power of a product: 2³ · (x³)³ · y³ = 8x⁹y³.
- Multiply: 8x⁹y³ · y⁻² = 8x⁹y¹ = **8x⁹y**.

**Example 49.2.** Simplify 12a⁵b² / (4a²b⁵) = (12/4) · a⁵⁻² · b²⁻⁵ = 3a³b⁻³ = **3a³/b³**.

**Example 49.3 (scientific notation).** (3 × 10⁵)(4 × 10⁻²) = 12 × 10³ = **1.2 × 10⁴**.

---

## 49.2 Rational Exponents and Radicals

We want the product law to still work for fractional exponents. Suppose a^(1/2) exists. Then a^(1/2) · a^(1/2) = a^(1/2 + 1/2) = a¹ = a. So a^(1/2) is a number whose square is a: **a^(1/2) = √a**. In the same way **a^(1/n) = ⁿ√a**, and

**a^(m/n) = (ⁿ√a)ᵐ = ⁿ√(aᵐ).**

**Example 49.4.** Evaluate 8^(2/3). The cube root of 8 is 2, then square: 2² = **4**.
**Example 49.5.** 27^(−1/3) = 1/27^(1/3) = **1/3**.
**Example 49.6.** Write ⁵√(x³) as an exponent: **x^(3/5)**. Write (y^(1/2))⁴ = y².

**Tip:** Take the root first, then the power — numbers stay small.

---

## 49.3 Simplifying Radicals

**Product and quotient rules** (for nonnegative a, b): √(ab) = √a · √b and √(a/b) = √a / √b.

**Example 49.7.** √72 = √(36·2) = 6√2. (Pull out the largest perfect-square factor.)
**Example 49.8.** ∛54 = ∛(27·2) = 3∛2.
**Example 49.9.** √(48x⁵) with x ≥ 0 = √(16x⁴ · 3x) = **4x²√(3x)**.

### Adding and multiplying radicals
Only **like radicals** combine, just like like terms: 3√5 + 7√5 = 10√5.

**Example 49.10.** √12 + √27 = 2√3 + 3√3 = **5√3**.
**Example 49.11.** (2 + √3)(2 − √3) = 4 − 3 = **1** (difference of squares).
**Example 49.12.** (1 + √5)² = 1 + 2√5 + 5 = **6 + 2√5**.

### Rationalizing denominators
Multiply top and bottom by something that removes the radical below.
- 6/√3 = (6√3)/3 = **2√3**.
- 5/(√7 − 2): multiply by the conjugate (√7 + 2)/(√7 + 2): 5(√7 + 2)/(7 − 4) = **5(√7 + 2)/3**.

![Square roots on the number line](assets/ch049-sqrt-line.svg)

---

## 49.4 Rational and Irrational Numbers (HSN.RN.B.3)

A **rational number** is a fraction of integers (its decimal ends or repeats). An **irrational number** (such as √2, π) has a decimal that never ends or repeats.

**Properties.**
- Rational + rational, and rational × rational, are rational.
- **Rational + irrational is irrational.** *Reason:* Suppose r + s = q with r, q rational and s irrational. Then s = q − r would be rational — a contradiction.
- A **nonzero rational × irrational** is irrational (same argument with division).
- But irrational + irrational can be rational: √2 + (−√2) = 0.

**Example 49.13.** Is 3 + √5 rational? No: 3 is rational and √5 is irrational, so the sum is irrational.
**Example 49.14.** √49 = 7 is rational; √50 is irrational because 50 is not a perfect square.

---

## 49.5 Exponential Functions

A function f(x) = a·bˣ with a ≠ 0, b > 0, b ≠ 1 is **exponential**. Here **a** is the initial value (x = 0) and **b** is the **growth factor** per unit of x.

| Linear | Exponential |
|---|---|
| y = mx + c | y = a·bˣ |
| adds m each step | multiplies by b each step |
| equal differences | equal ratios |

**Example 49.15 (table check).** x: 0, 1, 2, 3 and y: 3, 6, 12, 24. Differences 3, 6, 12 are unequal; ratios 6/3 = 12/6 = 24/12 = 2 are equal → exponential, **y = 3·2ˣ**.

![Linear vs exponential](assets/ch049-linear-vs-exp.svg)

**Growth or decay?**
- b > 1: **growth**; write b = 1 + r, where r is the percent increase per step.
- 0 < b < 1: **decay**; write b = 1 − r.

**Example 49.16.** y = 200(0.9)ˣ: b = 0.9 = 1 − 0.10 → decays 10% per step.

**Key features.** The graph passes through (0, a), has the x-axis (y = 0) as a horizontal asymptote, and its domain is all reals. For a > 0 the range is y > 0.

![Exponential decay](assets/ch049-decay.svg)

**Eventually exponential beats linear** (HSF.LE.A.3): no matter how large the linear slope, an increasing exponential function eventually exceeds it.

---

## 49.6 Modeling with Exponentials

**Compound interest:** A = P(1 + r/n)ⁿᵗ, with principal P, annual rate r, n compoundings per year, t years.

**Example 49.17.** $1,000 at 5% compounded yearly for 20 years: A = 1000(1.05)²⁰ ≈ **$2,653.30**.

![Compound interest](assets/ch049-compound.svg)

**Example 49.18 (monthly).** $5,000 at 6% compounded monthly for 5 years: A = 5000(1 + 0.06/12)⁶⁰ = 5000(1.005)⁶⁰ ≈ **$6,744.25**. (Compare yearly compounding: $6,691.13.)

**Example 49.19 (depreciation).** A $24,000 car loses 15% of its value per year: V = 24000(0.85)ᵗ. After 4 years: 24000(0.85)⁴ ≈ **$12,528.15**.

**Example 49.20 (half-life).** 80 g of a substance with half-life 5 days: A = 80(1/2)^(t/5). At t = 20: 80(1/2)⁴ = **5 g**.

### Rewriting to reveal rates (HSA.SSE.B.3c)
If an amount grows 5% per year, 1.05ᵗ = (1.05^(1/12))^(12t) ≈ (1.00407)^(12t). So it grows about **0.407% per month**. (This is *not* 5%/12.)

### Writing an exponential from two points
**Example 49.21.** Through (0, 4) and (2, 36): a = 4 from (0, 4).

- Then 4b² = 36 → b² = 9 → b = 3
- **y = 4·3ˣ**
- Check (1, 12): 4·3 = 12 ✓

### Solving simple exponential equations
Write both sides with the same base: 2ˣ⁺¹ = 32 = 2⁵ → x + 1 = 5 → **x = 4**.

---

## 49.7 The Real Number System

![Nested number sets](assets/ch049-number-sets.svg)

**Natural** numbers N = {1, 2, 3, …}; **whole** numbers W add 0; **integers** Z add the negatives; **rationals** Q = {p/q : p, q integers, q ≠ 0}; together with the irrationals they make up the **real numbers** R. Between any two rational numbers there are infinitely many rationals (and infinitely many irrationals).

**Decimal expansions.** A rational number has a *terminating* decimal (3/8 = 0.375) or a *non-terminating recurring* one (1/7 = 0.142857 142857…, period 6). An irrational number has a non-terminating, non-recurring expansion (√2 = 1.41421356…, π = 3.14159…).

**Example 49.15 (recurring decimal as p/q).** Write 0.1666… = 0.16̄ as a fraction.

- Let x = 0.1666…
- Then 10x = 1.666… and 100x = 16.666…
- Subtract: 90x = 15, so **x = 1/6**
- For 0.353535…: 100x − x = 35 → **35/99**

**Example 49.16 (three rationals between 3/5 and 4/5).** 3/5 = 0.60 and 4/5 = 0.80, so 0.61, 0.62, 0.63 work (or 0.65, 0.7, 0.75).

**Theorem. √2 is irrational.** *Proof.* Suppose √2 = p/q with p, q integers having no common factor and q ≠ 0. Then 2q² = p², so p² is even, hence p is even: p = 2m. Then 2q² = 4m², i.e. q² = 2m², so q is even too. Then p and q share the factor 2 — a contradiction. So √2 is irrational. ∎ The same argument shows √3, √5, … (square roots of primes) are irrational.

**Locating irrationals: the square-root spiral.** Starting with a right triangle with legs 1 and 1 (hypotenuse √2), build the next triangle with legs √2 and 1 (hypotenuse √3), and so on. Each hypotenuse √(n + 1) = √(n + 1²) is marked on the number line with a compass.

![Square-root spiral](assets/ch049-sqrt-spiral.svg)

**Every real number has exactly one point on the number line, and every point is a real number.**

**Laws of exponents for real numbers.** For a > 0 and rational p, q:
aᵖ·aᵠ = aᵖ⁺ᵠ, (aᵖ)ᵠ = aᵖᵠ, aᵖ/aᵠ = aᵖ⁻ᵠ, aᵖbᵖ = (ab)ᵖ.

**Example 49.17.** (a) 32^(−1/5) = 1/32^(1/5) = **1/2**.

- (b) 64^(−2/3) = 1/(64^(1/3))² = **1/16**
- (c) (81/16)^(3/4) = (3/2)³ = **27/8**
- (d) 2^(2/3)·2^(1/3) = 2¹ = **2**

**Example 49.18 (conjugates).** 1/(2 + √3) = (2 − √3)/(4 − 3) = **2 − √3**.

- Take x = 2 + √3: then 1/x = 2 − √3
- Sum: x + 1/x = **4**
- Square sum: x² + 1/x² = 4² − 2 = **14**

---

## Common Mistakes
1. (x + y)² ≠ x² + y², and (2x)³ = 8x³, not 2x³.
2. Multiplying exponents in x³·x⁴ (it is x⁷, add) or adding in (x³)⁴ (it is x¹², multiply).
3. −3² = −9, but (−3)² = 9.
4. √(a + b) ≠ √a + √b.
5. Treating a percent rate as b: a 7% increase has b = 1.07, not 0.07.
6. Using r/n when converting a yearly growth rate to a monthly one.
7. Saying 'a repeating decimal is irrational' — repeating decimals are rational.
8. Assuming the sum or product of two irrationals is irrational (√2·√2 = 2).
9. Rationalising with (a + √b) instead of the conjugate (a − √b).
10. Proof of irrationality: forgetting to assume p/q is in lowest terms, which is what produces the contradiction.

---

## Practice Sets

### Level A — Skills
1. Simplify: (a) x⁵·x³ (b) (3x²)³ (c) x⁸/x⁵ (d) 2⁻⁴ (e) (a³b)²/(ab)
2. Evaluate: (a) 8^(2/3) (b) 16^(3/4) (c) 27^(−1/3)
3. Simplify: (a) √72 (b) √50 (c) ∛54 (d) √(48x⁵), x ≥ 0
4. Compute: (a) 3√5 + 7√5 (b) √12 + √27 (c) √6 · √10 (d) (2 + √3)(2 − √3)
5. Rationalize: (a) 6/√3 (b) 5/(√7 − 2)
6. Classify as rational or irrational: (a) √49 (b) √20 (c) π + 1 (d) 3/7
7. Complete the table for f(x) = 3·2ˣ at x = 0, 1, 2, 3, 4.
8. Growth or decay, and by what percent? (a) y = 5(1.08)ᵗ (b) y = 200(0.9)ᵗ (c) y = 4(3/2)ˣ (d) y = 10(0.75)ˣ

### Level B — Applications
9. A town of 2,000 grows 3% per year. Write P(t) and find the population after 10 years.
10. A $24,000 car depreciates 15% per year. What is it worth after 4 years?
11. $5,000 is invested at 6% compounded monthly. Find the value after 5 years.
12. A culture of 500 bacteria doubles every 3 hours. Write N(t) and find N after 12 hours.
13. A sample of 80 g has half-life 5 days. How much remains after 20 days?
14. An investment grows 5% per year. What is the equivalent monthly growth rate (to 3 decimals, as a percent)?
15. Find the exponential function through (0, 4) and (2, 36).

### Level C — Challenge
16. Prove: the sum of a rational number and an irrational number is irrational.
17. Solve: (a) 2ˣ⁺¹ = 32 (b) 9ˣ = 27 (c) (1/2)ˣ = 8
18. Find the smallest whole number x for which 2ˣ > 1000 + 50x.
19. Simplify x^(1/2) · x^(1/3) and write the result as a radical.
20. At 6% interest compounded yearly, about how many years does it take money to double?

### Level A — Extension
21. Insert three rational numbers between 3/5 and 4/5.
22. Write as p/q: (a) 0.666… (b) 0.353535… (c) 0.1666…
23. What is the length of the recurring block of 1/7? Write its decimal.
24. Simplify: (a) 32^(−1/5) (b) 64^(−2/3) (c) (81/16)^(3/4) (d) 125^(2/3).
25. Rationalise: (a) 1/(√7 − √6) (b) 1/(2 + √3).

### Level B — Extension
26. Find a rational and an irrational number between √2 and √3.
27. Write (3 + √5)/(3 − √5) in the form a + b√5.
28. If x = 2 + √3, find x + 1/x and x² + 1/x².
29. Simplify 7^(1/5) ÷ 7^(1/3) and 2^(2/3) · 2^(1/3).
30. Explain how to locate √3 on the number line.

### Level C — HOTS
31. Prove that √3 is irrational.
32. Prove that 5 − √3 is irrational.
33. Give an example of two irrational numbers whose (a) sum (b) product is rational.

---

## Chapter Summary
- aᵐaⁿ = aᵐ⁺ⁿ, aᵐ/aⁿ = aᵐ⁻ⁿ, (aᵐ)ⁿ = aᵐⁿ, (ab)ⁿ = aⁿbⁿ, a⁰ = 1, a⁻ⁿ = 1/aⁿ.
- a^(m/n) = (ⁿ√a)ᵐ; simplify radicals by pulling out perfect powers.
- Rational ± irrational is irrational; irrational ± irrational can be either.
- Exponential f(x) = a·bˣ: constant *ratio*, growth when b > 1, decay when 0 < b < 1.
- Compound interest A = P(1 + r/n)ⁿᵗ; half-life uses b = 1/2.
- Linear growth adds; exponential growth multiplies and eventually wins.
- N ⊂ W ⊂ Z ⊂ Q ⊂ R. Rationals have terminating or recurring decimals; irrationals neither. √2 is irrational (proof by contradiction).
- The square-root spiral places every √n on the number line; the laws of exponents hold for real numbers with rational exponents.

---

## Answer Key
1. (a) x⁸ (b) 27x⁶ (c) x³ (d) 1/16 (e) a⁶b²/(ab) = **a⁵b**
2. (a) 4 (b) 8 (c) 1/3
3. (a) 6√2 (b) 5√2 (c) 3∛2 (d) 4x²√(3x)
4. (a) 10√5 (b) 5√3 (c) √60 = 2√15 (d) 1
5. (a) 2√3 (b) 5(√7 + 2)/3
6. (a) rational (7) (b) irrational (c) irrational (d) rational
7. 3, 6, 12, 24, 48
8. (a) growth 8% (b) decay 10% (c) growth 50% (d) decay 25%
9. P(t) = 2000(1.03)ᵗ; P(10) ≈ 2,688
10. ≈ $12,528.15
11. ≈ $6,744.25
12. N(t) = 500·2^(t/3); N(12) = 500·16 = 8,000
13. 5 g
14. 1.05^(1/12) ≈ 1.00407 → ≈ 0.407% per month
15. y = 4·3ˣ
16. Suppose r + s = q with r, q rational, s irrational. Then s = q − r is rational, a contradiction. So r + s is irrational.
17. (a) x = 4 (b) 3²ˣ = 3³ → x = 3/2 (c) 2⁻ˣ = 2³ → x = −3
18. x = 10: 1,024 vs 1,500 (no); x = 11: 2,048 vs 1,550 (yes) → **11**
19. x^(1/2 + 1/3) = x^(5/6) = ⁶√(x⁵)
20. Solve 1.06ᵗ = 2: t = ln 2 / ln 1.06 ≈ 11.9 years (the "rule of 72": 72/6 = 12)
21. 0.61, 0.62, 0.63 (any three strictly between 0.6 and 0.8)
22. (a) 2/3 (b) 35/99 (c) 1/6
23. Period 6: 1/7 = 0.142857 142857…
24. (a) 1/2 (b) 1/16 (c) 27/8 (d) 25
25. (a) √7 + √6 (b) 2 − √3
26. √2 ≈ 1.414, √3 ≈ 1.732: rational 1.5; irrational (√2 + √3)/2 ≈ 1.573
27. (3 + √5)²/(9 − 5) = (14 + 6√5)/4 = 7/2 + (3/2)√5
28. 4 and 14
29. 7^(−2/15) and 2
30. Draw the spiral: legs 1 and 1 give √2; legs √2 and 1 give √3. With a compass, transfer the hypotenuse of length √3 to the number line from 0.
31. Suppose √3 = p/q in lowest terms. 3q² = p² → 3 | p, p = 3m → q² = 3m² → 3 | q. Contradiction with lowest terms.
32. If 5 − √3 = r were rational, √3 = 5 − r would be rational, contradicting Problem 31.
33. (a) (2 + √3) + (2 − √3) = 4 (b) √2 · √8 = 4
