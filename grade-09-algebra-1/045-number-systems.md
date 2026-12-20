# Chapter 45 — Number Systems: Real Numbers and Laws of Exponents
*Grade 9*

## Learning Goals
By the end of this chapter you will be able to:
- Name and relate the sets of natural, whole, integer, rational, irrational and real numbers.
- Find rational numbers between two given numbers.
- Classify decimal expansions as terminating, non-terminating repeating, or non-terminating non-repeating, and convert repeating decimals to p/q.
- Prove that √2 (and similar numbers) is irrational.
- Locate real numbers on the number line by successive magnification and by the square-root spiral.
- Perform operations on real numbers, and rationalize denominators.
- Apply the laws of exponents, including rational exponents.

## Vocabulary
- **Natural numbers (counting numbers)** N = {1, 2, 3, …}; **whole numbers** W = {0, 1, 2, …}; **integers** Z = {…, −2, −1, 0, 1, 2, …}.
- **Rational number** — a number that can be written p/q with p, q integers, q ≠ 0.
- **Irrational number** — a real number that is not rational.
- **Real numbers** R — all rational and irrational numbers; every point of the number line.
- **Terminating / repeating decimal** — expansion that ends / whose block of digits repeats forever.
- **Conjugate** — for a + b√c, the number a − b√c.
- **Rationalizing the denominator** — rewriting a fraction so the denominator has no radical.
- **Radical / index / radicand** — in ⁿ√a, n is the index and a the radicand.
- **Principal root** — the nonnegative root of a nonnegative number.

## 45.1 The Family of Numbers

We count with **natural numbers**. Adding 0 gives the **whole numbers**. Including negatives gives the **integers**. Dividing integers gives **rational numbers** such as 3/4 and −7/2 (and every integer n is rational: n = n/1). Some lengths, like the diagonal of a unit square, are *not* rational; together with the rationals they form the **real numbers**.

![Nested number sets](assets/ch045-number-sets.svg)

N ⊂ W ⊂ Z ⊂ Q ⊂ R, and the irrationals are the part of R outside Q.

**Example 45.1.** Classify −5, 0, 7/3, 0.25, √9, √5, π.
−5: integer, rational, real. 0: whole, integer, rational. 7/3: rational. 0.25 = 1/4: rational. √9 = 3: natural (so rational). √5 and π: irrational.

**Example 45.2 (many names for one rational).** 0.6 = 6/10 = 3/5; −2 = −2/1; 1.5 = 3/2. Each rational has infinitely many fraction forms (3/5 = 6/10 = 9/15 …); we use the lowest terms, where p and q have no common factor.

### Rationals between two numbers
Between any two distinct rationals there are infinitely many more (the rationals are *dense*).

**Example 45.3.** Find five rationals between 3/5 and 4/5.
Write with a bigger denominator: 3/5 = 18/30 and 4/5 = 24/30. Then 19/30, 20/30, 21/30, 22/30, 23/30 work. (Another method: the average (a + b)/2 of two numbers lies between them; repeat.)

**Example 45.4.** Find a rational between 1/3 and 1/2.
Average: (1/3 + 1/2)/2 = (5/6)/2 = 5/12. Check: 0.333… < 0.4167 < 0.5 ✓.

## 45.2 Decimal Expansions

Long division turns p/q into a decimal. Only three things can happen.

![Decimal classes](assets/ch045-decimal-classes.svg)

| p/q | Decimal | Type |
|---|---|---|
| 3/8 | 0.375 | terminating |
| 7/16 | 0.4375 | terminating |
| 1/3 | 0.3333… = 0.3̅ | non-terminating repeating |
| 1/7 | 0.142857142857… = 0.1̅4̅2̅8̅5̅7̅ | non-terminating repeating |
| 5/11 | 0.4545… = 0.4̅5̅ | non-terminating repeating |
| √2 | 1.41421356… | non-terminating non-repeating |

**Why does a fraction's decimal repeat?** When dividing by q, the remainder is one of 0, 1, …, q − 1. Either it becomes 0 (the decimal terminates) or some remainder repeats within q steps, after which the digits repeat. So the period of p/q is at most q − 1 digits (1/7 has period 6).

**Theorem (termination test).** In lowest terms, p/q has a terminating decimal exactly when the prime factors of q are only 2 and/or 5.
For example 7/40 (40 = 2³·5) terminates: 0.175. And 5/12 (12 = 2²·3) does not: 0.41666….

**Theorem.** A real number is rational exactly when its decimal expansion is terminating or non-terminating repeating. Irrational numbers have non-terminating non-repeating expansions.

**Example 45.5.** Without dividing, decide whether 13/80, 17/30 and 9/125 terminate.
80 = 2⁴·5 ✓; 30 = 2·3·5 ✗; 125 = 5³ ✓. So 13/80 and 9/125 terminate; 17/30 repeats (0.5666…).

### Converting repeating decimals to p/q
**Example 45.6.** Write 0.3̅ as p/q.
Let x = 0.333…. Then 10x = 3.333…. Subtract: 9x = 3, so x = 1/3.

**Example 45.7.** Write 0.4̅7̅ = 0.4747… as p/q.
Two digits repeat, so multiply by 100: 100x = 47.4747…. Subtract: 99x = 47, so x = 47/99.

**Example 45.8.** Write 0.2353535… (that is, 0.23̅5̅) as p/q.
Let x = 0.23535…. Then 10x = 2.3535… and 1000x = 235.3535…. Subtract: 990x = 233, so x = 233/990.
Check: 233 ÷ 990 = 0.235353… ✓.

**Example 45.9 (a famous surprise).** Show that 0.9999… = 1.
Let x = 0.999…. Then 10x = 9.999…, so 9x = 9 and x = 1. There is no number between 0.999… and 1 (their average would equal both), so they are the same real number.

**Example 45.10.** Convert 0.142857̅ (the period of 1/7) to a fraction.
Period 6, so 10⁶x − x = 142857, i.e. 999999x = 142857, giving x = 142857/999999 = 1/7 ✓.

## 45.3 Irrational Numbers

A number is irrational if it cannot be written p/q. The Pythagoreans in ancient Greece were shocked to find that the diagonal of a unit square, √2, was such a number. The word comes with a clear way to prove it.

**Fact (prime-square lemma).** If a prime p divides a², then p divides a. (Reason: if p did not divide a, then the prime factorization of a² contains no p.)

![Proof that √2 is irrational](assets/ch045-sqrt2-proof.svg)

**Theorem.** √2 is irrational.
*Proof (by contradiction).* Suppose √2 = a/b with a, b integers, b ≠ 0, and the fraction in lowest terms (no common factor).
Square: 2 = a²/b², so a² = 2b². Then a² is even, so a is even; write a = 2c.
Then 4c² = 2b², so b² = 2c². So b² is even, hence b is even.
Now both a and b are even, contradicting "no common factor." So √2 is not rational. ∎

**Example 45.11.** Prove √3 is irrational.
Suppose √3 = a/b in lowest terms. Then a² = 3b², so 3 | a² and hence 3 | a; write a = 3c. Then 9c² = 3b², so b² = 3c² and 3 | b. Both are divisible by 3, a contradiction. ∎

**Example 45.12.** Show 3 + √2 is irrational.
Suppose 3 + √2 = r is rational. Then √2 = r − 3 is rational (difference of rationals). That contradicts the theorem. ∎

**Example 45.13.** Show 5√2 is irrational.
If 5√2 = r were rational, then √2 = r/5 would be rational. Contradiction. ∎

**Example 45.14.** Is √4 + √9 irrational? Is (√2 + 3)(√2 − 3)?
√4 + √9 = 2 + 3 = 5, rational. (√2 + 3)(√2 − 3) = 2 − 9 = −7, rational. Always simplify first.

**Facts.** The square root of a positive integer that is not a perfect square is irrational. π = 3.14159… is irrational (its approximation 22/7 is not π). The sum or product of a nonzero rational and an irrational is irrational; but the sum or product of two irrationals may be rational (√2 · √2 = 2, (3 + √2) + (3 − √2) = 6).

**Example 45.15.** Find two irrational numbers between 0.1 and 0.2.
Use non-repeating patterns: 0.101001000100001…, 0.1202002000200002…. Another way: √(0.02) = 0.1414… is irrational and in between (since 0.01 < 0.02 < 0.04).

## 45.4 The Real Number Line

Every real number corresponds to exactly one point of the number line and vice versa. We can place any decimal by *successive magnification*.

### Locating √2

![√2 on the number line](assets/ch045-sqrt2-numberline.svg)

Make a right triangle with both legs 1 starting at 0; its hypotenuse is √2 (Pythagoras). Swing an arc with a compass about 0 to land on the number line at √2 ≈ 1.414.

### Successive magnification of 5.37
To see 5.37 we zoom: 5.37 lies between 5 and 6; split [5, 6] into ten parts; 5.37 lies between 5.3 and 5.4; split again, and 5.37 is the 7th mark.

![Successive magnification](assets/ch045-magnify.svg)

For a non-terminating decimal such as 4.26̅ we keep zooming forever, but each zoom narrows the location of the point.

**Example 45.16.** Between which two tenths and hundredths does √2 = 1.41421… lie?
Between 1.4 and 1.5; between 1.41 and 1.42; between 1.414 and 1.415, and so on.

### The square-root spiral
Start with a right triangle with legs 1 and 1 (hypotenuse √2). On that hypotenuse, build a right triangle with the other leg 1, whose hypotenuse is √3; continue to get √4 = 2, √5, √6, ….

![Square root spiral](assets/ch045-sqrt-spiral.svg)

Each step uses (√n)² + 1² = (√(n + 1))². Swinging each hypotenuse onto the line locates every √n.

**Example 45.17.** Construct √5 quickly: a right triangle with legs 2 and 1 has hypotenuse √(4 + 1) = √5.

## 45.5 Operations on Real Numbers

Real numbers can be added, subtracted, multiplied and divided (except by 0), and the result is real. The rational numbers are closed under these operations, but the irrationals are not (√2 · √2 = 2).

**Rules for square roots** (a, b > 0):
- √(ab) = √a · √b
- √(a/b) = √a / √b
- (√a + √b)(√a − √b) = a − b
- (a + √b)(a − √b) = a² − b
- (√a + √b)² = a + b + 2√(ab)

Careful: √(a + b) ≠ √a + √b (√(9 + 16) = 5, but 3 + 4 = 7).

**Example 45.18.** Simplify (a) 2√3 + 5√3; (b) √45 − 3√20 + 4√5; (c) √12 · √27; (d) (3 + √3)(3 − √3); (e) (√5 + √2)².
(a) 7√3. (b) 3√5 − 6√5 + 4√5 = √5. (c) √324 = 18. (d) 9 − 3 = 6. (e) 5 + 2 + 2√10 = 7 + 2√10.

**Example 45.19.** Which is larger, √3 + √2 or √6 + 1?
Squares: (√3 + √2)² = 5 + 2√6 ≈ 9.899, while (√6 + 1)² = 7 + 2√6 ≈ 11.899. The larger is √6 + 1 (≈ 3.449 versus ≈ 3.146).

## 45.6 Rationalizing Denominators

We prefer a denominator without radicals. Multiply top and bottom by something that makes the bottom rational.

![Rationalization](assets/ch045-rationalise.svg)

- 1/√a = √a/a.
- 1/(a + √b): multiply by the **conjugate** (a − √b)/(a − √b), giving (a − √b)/(a² − b).

**Example 45.20.** Rationalize 1/√7 and 6/√3.
1/√7 = √7/7. 6/√3 = 6√3/3 = 2√3.

**Example 45.21.** Rationalize 1/(3 + √2).
= (3 − √2)/((3 + √2)(3 − √2)) = (3 − √2)/(9 − 2) = (3 − √2)/7.

**Example 45.22.** Rationalize 1/(√5 + √2).
= (√5 − √2)/(5 − 2) = (√5 − √2)/3 (≈ 0.2740).

**Example 45.23.** Simplify (5 + 2√3)/(7 + 4√3).
Multiply by (7 − 4√3): numerator (5 + 2√3)(7 − 4√3) = 35 − 20√3 + 14√3 − 24 = 11 − 6√3. Denominator 49 − 48 = 1. So the value is 11 − 6√3 ≈ 0.6077.

**Example 45.24.** If x = 2 + √3, find x + 1/x.
1/x = 2 − √3 (since (2 + √3)(2 − √3) = 1). So x + 1/x = 4.

**Example 45.25.** Find a and b if (3 + √2)/(3 − √2) = a + b√2.
Multiply by (3 + √2): (3 + √2)²/7 = (11 + 6√2)/7. So a = 11/7, b = 6/7.

## 45.7 Laws of Exponents

For a repeated product, aⁿ = a · a ⋯ a (n factors). For a > 0 and integers m, n:

| Law | Statement |
|---|---|
| Product | aᵐ · aⁿ = aᵐ⁺ⁿ |
| Quotient | aᵐ / aⁿ = aᵐ⁻ⁿ |
| Power of a power | (aᵐ)ⁿ = aᵐⁿ |
| Power of a product | (ab)ⁿ = aⁿbⁿ |
| Power of a quotient | (a/b)ⁿ = aⁿ/bⁿ |
| Zero exponent | a⁰ = 1 (a ≠ 0) |
| Negative exponent | a⁻ⁿ = 1/aⁿ |

**Why a⁰ = 1:** keep the quotient law working, a³/a³ = a⁰, but also a³/a³ = 1.
**Why a⁻ⁿ = 1/aⁿ:** a² · a⁻² = a⁰ = 1.

**Example 45.26.** Simplify (2³)² · 2⁻⁴ / 2.
2⁶ · 2⁻⁴ / 2 = 2⁶⁻⁴⁻¹ = 2.

**Example 45.27.** Simplify (3⁻¹ + 4⁻¹)⁻¹.
(1/3 + 1/4)⁻¹ = (7/12)⁻¹ = 12/7. (Do *not* write 3 + 4.)

## 45.8 Rational Exponents (HSN-RN.A.1, A.2)

The nth root of a, ⁿ√a, is the positive number whose nth power is a. We define

  a^(1/n) = ⁿ√a and a^(m/n) = (ⁿ√a)ᵐ = ⁿ√(aᵐ) (a > 0).

This definition is forced if the power-of-a-power law is to continue: (a^(1/n))ⁿ = a^(n/n) = a.

The laws above extend to rational exponents: for a, b > 0 and rationals p, q,
aᵖ · aᵠ = aᵖ⁺ᵠ, (aᵖ)ᵠ = aᵖᵠ, aᵖ/aᵠ = aᵖ⁻ᵠ, aᵖbᵖ = (ab)ᵖ.

**Example 45.28.** Evaluate 8^(2/3), 16^(3/4), 25^(−1/2), 32^(2/5).
8^(2/3) = (∛8)² = 4. 16^(3/4) = (⁴√16)³ = 8. 25^(−1/2) = 1/√25 = 1/5. 32^(2/5) = 2² = 4.

**Example 45.29.** Evaluate (125/8)^(−2/3).
(8/125)^(2/3) = (2/5)² = 4/25.

**Example 45.30.** Simplify 2^(2/3) · 2^(1/5) and 3^(1/2) · 3^(1/4). Add exponents: 2^(2/3 + 1/5) = 2^(13/15). 3^(1/2 + 1/4) = 3^(3/4).

**Example 45.31.** Simplify (9^(3/2) · 27^(−1/3)) / (3^(1/2) · 3^(−3/2)).
Numerator: 3³ · 3⁻¹ = 3². Denominator: 3^(1/2 − 3/2) = 3⁻¹. Quotient: 3³ = 27.

**Example 45.32.** Write √(x³) ∛x as one power of x.
x^(3/2) · x^(1/3) = x^(9/6 + 2/6) = x^(11/6).

**Example 45.33.** Solve 2ˣ = 1/32 and 9ˣ = 27. Since 1/32 = 2⁻⁵, x = −5. Next 3^(2x) = 3³, so x = 3/2.

## Common Mistakes
1. Treating 0.999… as "less than 1" (it equals 1).
2. Saying a non-terminating decimal is irrational — only non-repeating ones are.
3. Believing 22/7 equals π; it is a rational approximation.
4. √(a + b) = √a + √b.
5. Calling the sum of two irrationals irrational (√2 + (−√2) = 0).
6. a^(m/n) mistakes: reading 8^(2/3) as 8^2 / 3, or forgetting a negative exponent flips the fraction, not the sign of the answer.
7. Multiplying by a conjugate on only the denominator.
8. Writing (a + b)ⁿ = aⁿ + bⁿ.
9. Writing 1/(3 + √2) as 1/3 + 1/√2.

## Practice Sets

### Level A — Core Skills
1. True or false: (a) every integer is rational; (b) every real is irrational or rational; (c) every irrational number is a non-terminating decimal; (d) 0 is a natural number; (e) √16 is irrational.
2. Classify 12, −3/4, 0.101001…, √49, √10, 2π, 0.7̅ as N, W, Z, Q or irrational (list all that apply).
3. Find three rationals between 1/4 and 1/3.
4. Without dividing, tell which of 7/20, 11/18, 3/64, 5/21 terminate.
5. Write 0.7̅, 0.1̅2̅ and 0.5̅4̅ as fractions.
6. Express 1/13 as a decimal (it has period 6).
7. Rationalize: 3/√5, 1/(√7 − √3), 2/(4 + √3).
8. Simplify: (a) 3√8 + √18 (b) (2 + √5)(2 − √5) (c) (√7 + √3)².
9. Evaluate: 9^(3/2), 64^(−2/3), 81^(1/4), (1/4)^(−1/2).
10. Simplify 5^(1/3) · 5^(2/3) and (2^(3/5))^5.
11. Between which consecutive integers does √50 lie? Between which hundredths?
12. Describe how to locate 3.26 by successive magnification, and show on the number line how to place √3 on the spiral.

### Level B — Build Fluency
13. Find five rationals between 3/5 and 4/5.
14. Convert 0.23̅ and 1.2̅7̅ to fractions.
15. Find two irrational numbers between 2/7 and 3/7.
16. Prove √5 is irrational.
17. Prove 2 − √3 and 7√2 are irrational.
18. Simplify (√3 − √2)/(√3 + √2).
19. If x = 3 + 2√2, find x + 1/x and x² + 1/x².
20. Find a and b: (√7 − 2)/(√7 + 2) = a + b√7.
21. Simplify 1/(√2+1) + 1/(√3+√2) + 1/(2+√3).
22. Evaluate (16^(3/4) · 8^(−2/3)) / 2^(−1).
23. Write ⁶√(x⁵)/∛(x²) as a power of x.
24. Solve 4^(x+1) = 32 and 27^(x) = 1/9.
25. Is 0.1010010001… rational? Explain. Is the product of a nonzero rational and an irrational ever rational?

### Level C — Challenge
26. Is √2 + √3 irrational? Prove it, using that √6 is irrational.
27. Prove that between two rationals there is an irrational (hint: add (√2/n)).
28. Show that 1/7's decimal period has length 6 by long division, and explain why the period of 1/p is never more than p − 1.
29. Prove: if the denominator in lowest terms has a prime factor other than 2 or 5, then p/q cannot terminate.
30. A student claims √2 = 1.41421356 exactly. Use the proof of irrationality to explain why this is wrong.
31. Show that 1/√3 + 1/√12 = √3/2.
32. Solve 2^(x+1) · 4ˣ = 64.

## Chapter Summary
- N ⊂ W ⊂ Z ⊂ Q ⊂ R; irrationals are R minus Q.
- Rationals have terminating or non-terminating repeating decimals; the denominator in lowest terms has only 2s and 5s when it terminates.
- Repeating decimals convert to p/q by multiplying by 10ᵏ and subtracting.
- √2, √3, π, … are irrational; irrationality of √p is proved by contradiction.
- Every real is a point on the number line; locate by magnification or the square-root spiral.
- Rationalize with conjugates: 1/(a + √b) = (a − √b)/(a² − b).
- Laws of exponents extend to rational exponents: a^(m/n) = (ⁿ√a)ᵐ.

## Answer Key
1. (a) T (b) T (c) T (d) F (e) F (√16 = 4).
2. 12: N, W, Z, Q. −3/4: Q. 0.101001…: irrational. √49 = 7: N, W, Z, Q. √10: irrational. 2π: irrational. 0.7̅ = 7/9: Q.
3. 1/4 = 0.25 and 1/3 = 0.333…, so e.g. 0.26 = 13/50, 0.3 = 3/10, 0.32 = 8/25.
4. 7/20 (20 = 2²·5) ✓; 11/18 ✗; 3/64 ✓; 5/21 ✗.
5. 7/9; 12/99 = 4/33; 54/99 = 6/11.
6. 0.076923̅ (1/13 = 0.076923076923…).
7. 3√5/5; (√7 + √3)/4; 2(4 − √3)/13 = (8 − 2√3)/13.
8. (a) 6√2 + 3√2 = 9√2 (b) 4 − 5 = −1 (c) 10 + 2√21.
9. 27; 1/16; 3; 2.
10. 5; 2³ = 8.
11. 7 and 8 (49 < 50 < 64). 7.07 < √50 < 7.08 (√50 = 7.0710…).
12. 3.26 lies in [3, 4], then [3.2, 3.3], then 6th mark in [3.2, 3.3] splits into hundredths at 3.26. For √3: build the spiral — triangle legs 1 and √2 gives hypotenuse √3.
13. 19/30, 20/30, 21/30, 22/30, 23/30 (or 0.62, 0.64, 0.66, 0.68, 0.70).
14. 0.23̅ means 0.2333… = 21/90 = 7/30. 1.2̅7̅ = 1.2727… = 1 + 27/99 = 1 + 3/11 = 14/11.
15. 2/7 = 0.285714…, 3/7 = 0.428571…. Examples: 0.30300300030000… and 0.3101101110…; or √0.1 = 0.3162… and √0.15 = 0.3873….
16. Suppose √5 = a/b in lowest terms; a² = 5b², so 5 | a; a = 5c; 25c² = 5b², b² = 5c², so 5 | b. Contradiction.
17. If 2 − √3 = r rational, √3 = 2 − r is rational, contradiction. If 7√2 = r, √2 = r/7 rational, contradiction.
18. Multiply by (√3 − √2): (√3 − √2)²/(3 − 2) = 5 − 2√6.
19. 1/x = 3 − 2√2. x + 1/x = 6. x² + 1/x² = 36 − 2 = 34.
20. (√7 − 2)²/(7 − 4) = (11 − 4√7)/3. So a = 11/3, b = −4/3.
21. Each term rationalizes: (√2 − 1) + (√3 − √2) + (2 − √3) = 1.
22. 16^(3/4) = 8; 8^(−2/3) = 1/4; 8 · 1/4 = 2; divided by 2⁻¹ = 2 · 2 = 4.
23. x^(5/6 − 2/3) = x^(5/6 − 4/6) = x^(1/6).
24. 2^(2x+2) = 2⁵ → 2x + 2 = 5 → x = 3/2. 3^(3x) = 3⁻² → x = −2/3.
25. Irrational (no repeating block). A nonzero rational times an irrational is always irrational, never rational.
26. Suppose √2 + √3 = r rational. Square: 5 + 2√6 = r², so √6 = (r² − 5)/2 rational. Contradiction; thus irrational.
27. For rationals a < b, pick n large enough that √2/n < b − a; then a + √2/n is irrational (rational + irrational) and lies between a and b.
28. Remainders when dividing by 7 are 1, 3, 2, 6, 4, 5, then 1 again, so 6 digits repeat. Only p − 1 nonzero remainders exist, so a repeat occurs within p − 1 steps.
29. If p/q = m/10ᵏ then p · 10ᵏ = m q, so q divides p·2ᵏ5ᵏ; q shares no factor with p, so q | 2ᵏ5ᵏ and only 2 and 5 appear in q.
30. Terminating decimals are rational, but √2 is irrational with a non-terminating, non-repeating expansion; 1.41421356 squared is 1.9999999… ≠ 2 exactly.
31. 1/√3 + 1/√12 = √3/3 + √3/6 = 3√3/6 = √3/2 ≈ 0.866 ✓.
32. 2^(x+1) · 2^(2x) = 2^(3x+1) = 2⁶ → 3x + 1 = 6 → x = 5/3.
