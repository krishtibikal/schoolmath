# Chapter 56 — Real Numbers: Euclid's Division Lemma and the Fundamental Theorem of Arithmetic
*Grade 10*

## Learning Goals
By the end of this chapter you will be able to:
- State and use **Euclid's division lemma** a = bq + r (0 ≤ r < b) and prove simple "form of an integer" results with it.
- Use **Euclid's division algorithm** to find the HCF (GCF) of two positive integers, and write it as a combination of the two numbers.
- State the **Fundamental Theorem of Arithmetic** (unique prime factorisation), and sketch why it is true.
- Find the HCF and LCM by prime factorisation and use HCF × LCM = product of two numbers.
- Prove by contradiction that √2, √3, √5 and numbers such as 3 + 2√5 are **irrational**.
- Decide by looking at the denominator whether a rational number has a **terminating** or a **non-terminating repeating** decimal expansion, and convert repeating decimals to fractions.

## Vocabulary
**natural / whole number, integer, rational number, irrational number, real number**, **prime, composite, co-prime**, **Euclid's division lemma / algorithm**, **dividend, divisor, quotient, remainder**, **HCF (highest common factor) = GCF (greatest common factor)**, **LCM**, **fundamental theorem of arithmetic**, **proof by contradiction**, **terminating decimal**, **non-terminating repeating (recurring) decimal**.

---

## 56.1 The Number Systems — A Quick Map

| Set | Symbol | Examples |
|---|---|---|
| Natural numbers | ℕ | 1, 2, 3, … |
| Whole numbers | W | 0, 1, 2, … |
| Integers | ℤ | …, −2, −1, 0, 1, 2, … |
| Rational numbers | ℚ | p/q with p, q integers, q ≠ 0: ½, −7/3, 0.75, 5 |
| Irrational numbers | | √2, √3, π, 0.1010010001… |
| Real numbers | ℝ | all points on the number line |

Every integer is rational (5 = 5/1). A real number is either rational or irrational, never both. In this chapter we make three things precise: how to **divide** integers (Euclid), how to **factor** them (primes), and how to tell rational from irrational numbers (decimals and proofs).

---

## 56.2 Euclid's Division Lemma

Divide 17 by 5. We get 3 groups of 5 and 2 left over: **17 = 5 × 3 + 2**.

![Division lemma on the number line](assets/ch056-division-lemma.svg)

**Euclid's Division Lemma.** For any integers a and b with b > 0, there exist **unique** integers q and r such that

**a = bq + r, 0 ≤ r < b.**

Here a is the **dividend**, b the **divisor**, q the **quotient** and r the **remainder**. (A "lemma" is a helper theorem; the process below is the "algorithm".)

*Why it is true (existence).* Walk along the number line in jumps of size b starting from 0 (and backwards if a is negative). You land on a multiple of b, bq, which is the last one not beyond a: bq ≤ a < b(q + 1). Then r = a − bq satisfies 0 ≤ r < b.
*Why it is unique.* Suppose a = bq + r = bq′ + r′ with both remainders in [0, b). Then b(q − q′) = r′ − r, and |r′ − r| < b, so the multiple b(q − q′) must be 0. Hence q = q′ and r = r′.

**Example 56.1.** Write a = bq + r for (a) 125, 7; (b) 1000, 33; (c) −29, 6; (d) −17, 5.
(a) 125 = 7 × 17 + 6. (b) 1000 = 33 × 30 + 10. (c) −29 = 6 × (−5) + 1, because the remainder must be 0 ≤ r < 6, so q = −5 (not −4). (d) −17 = 5 × (−4) + 3.

**Using the lemma to describe all integers.** Dividing by b gives the possible remainders 0, 1, …, b − 1, so every integer has one of the forms bq, bq + 1, …, bq + (b − 1). For b = 2: every integer is 2q (even) or 2q + 1 (odd). For b = 4: 4q, 4q + 1, 4q + 2, 4q + 3.

**Example 56.2.** Show that the square of any positive integer is of the form 3m or 3m + 1 for some integer m.
Take a = 3q + r with r = 0, 1, 2.
- r = 0: a² = 9q² = 3(3q²) → form 3m.
- r = 1: a² = 9q² + 6q + 1 = 3(3q² + 2q) + 1 → form 3m + 1.
- r = 2: a² = 9q² + 12q + 4 = 3(3q² + 4q + 1) + 1 → form 3m + 1.
So a² is never of the form 3m + 2. ∎ (Consequence: 3n + 2 is never a perfect square, so numbers like 14, 47 or 2012 are not squares.)

**Example 56.3.** Show that the square of any odd integer is of the form 8m + 1.
An odd integer is 4q + 1 or 4q + 3 (the lemma with b = 4 and r odd). (4q + 1)² = 16q² + 8q + 1 = 8(2q² + q) + 1. (4q + 3)² = 16q² + 24q + 9 = 8(2q² + 3q + 1) + 1. ∎

**Example 56.4.** Show that every positive odd integer is of the form 6q + 1, 6q + 3 or 6q + 5.
Write a = 6q + r with r = 0, …, 5. If r = 0, 2, 4 then a = 2(3q), 2(3q + 1) or 2(3q + 2) is even. So the odd ones have r = 1, 3 or 5. ∎

**Example 56.5.** Show that the cube of a positive integer has the form 9m, 9m + 1 or 9m + 8.
Write a = 3q + r with r = 0, 1, 2. (3q)³ = 27q³ = 9(3q³). (3q + 1)³ = 27q³ + 27q² + 9q + 1 = 9(3q³ + 3q² + q) + 1. (3q + 2)³ = 27q³ + 54q² + 36q + 8 = 9(3q³ + 6q² + 4q) + 8. ∎

---

## 56.3 Euclid's Division Algorithm — Finding the HCF

The **HCF (GCF)** of two positive integers a and b is the largest integer that divides both.

**Key fact.** If a = bq + r then **HCF(a, b) = HCF(b, r)**.
*Reason:* Any common divisor of a and b divides a − bq = r, so it is a common divisor of b and r. Conversely any common divisor of b and r divides bq + r = a. The two pairs have the same set of common divisors, hence the same HCF.

This turns a hard problem into a smaller one. Repeat until the remainder is 0; the last non-zero divisor is the HCF.

**The algorithm.** To find HCF(c, d) with c > d:
1. Apply the lemma: c = dq + r.
2. If r = 0, the HCF is d. Otherwise replace (c, d) by (d, r) and repeat.

**Example 56.6.** HCF(225, 135).

![Euclid's algorithm as tiling a rectangle with squares](assets/ch056-euclid-tiling.svg)

225 = 135 × 1 + 90
135 = 90 × 1 + 45
90 = 45 × 2 + 0 → **HCF(225, 135) = 45**.

*Geometric meaning.* Tile a 225 × 135 rectangle with the largest possible squares: a 135 × 135 square (leaving 90 × 135), then a 90 × 90 square (leaving 90 × 45), then two 45 × 45 squares. The side of the last square is the HCF. This is how Euclid himself thought of it.

**Example 56.7.** HCF(455, 42).
455 = 42 × 10 + 35; 42 = 35 × 1 + 7; 35 = 7 × 5 + 0 → **HCF = 7**.

**Example 56.8.** HCF(867, 255).
867 = 255 × 3 + 102; 255 = 102 × 2 + 51; 102 = 51 × 2 + 0 → **HCF = 51**.

**Example 56.9.** HCF(196, 38220).
38220 = 196 × 195 + 0 (since 196 × 195 = 38220), so **HCF = 196** immediately.

**Writing the HCF as a combination.** Working backwards through the steps expresses HCF(a, b) as ax + by with integers x, y.

**Example 56.10.** Express HCF(65, 117) in the form 65m + 117n.
117 = 65 × 1 + 52; 65 = 52 × 1 + 13; 52 = 13 × 4 + 0 → HCF = 13.
Back-substitute: 13 = 65 − 52 × 1 = 65 − (117 − 65) = 2 × 65 − 1 × 117. So **m = 2, n = −1**. (Check: 130 − 117 = 13 ✓.)

**Example 56.11.** HCF(455, 42) = 7 as a combination.
35 = 455 − 42 × 10, and 7 = 42 − 35 = 42 − (455 − 42 × 10) = 11 × 42 − 1 × 455. (Check: 462 − 455 = 7 ✓.)

**Example 56.12 (an application).** A band of 616 members and a squad of 32 cadets march behind each other in the same number of columns. What is the maximum number of columns?
Maximum columns = HCF(616, 32). 616 = 32 × 19 + 8; 32 = 8 × 4 + 0. So **8 columns**.

**Example 56.13 (remainders).** Find the greatest number that divides 1251, 9377 and 15628 leaving remainders 1, 2 and 3.
The number divides 1251 − 1 = 1250, 9377 − 2 = 9375 and 15628 − 3 = 15625. HCF(1250, 9375) = 625 (9375 = 1250 × 7 + 625; 1250 = 625 × 2), and 625 divides 15625 (= 625 × 25). The number is **625**.

**Example 56.14 (consecutive integers are co-prime).** For any n: n + 1 = n × 1 + 1, so HCF(n + 1, n) = HCF(n, 1) = 1.

---

## 56.4 The Fundamental Theorem of Arithmetic

A **prime** has exactly two factors, 1 and itself (2, 3, 5, 7, 11, …); a **composite** number has more. 1 is neither.

**Fundamental Theorem of Arithmetic.** Every composite number can be written as a product of primes, and this factorisation is **unique**, apart from the order of the factors.

![Factor trees for 360 and 84](assets/ch056-factor-trees.svg)

The trees may be drawn in different ways, but the prime leaves are always the same: 360 = 2 × 2 × 2 × 3 × 3 × 5 = 2³ × 3² × 5.

*Sketch of why.* **Existence:** if a number n is not prime, n = ab with 1 < a, b < n. Repeat the process on a and on b. The factors become smaller every time, so the process must stop, and it stops only at primes.
**Uniqueness** rests on **Euclid's lemma for primes:** *if a prime p divides ab, then p divides a or p divides b.* To prove it, suppose p ∤ a. Then HCF(p, a) = 1 (p's only factors are 1 and p), so by the combination trick 1 = px + ay for some integers x, y. Multiply by b: b = pbx + aby. Now p divides pbx and p divides ab, so p divides b. ∎ From this, if p₁p₂⋯pₘ = q₁q₂⋯qₖ for primes, p₁ must divide some qᵢ, so p₁ = qᵢ; cancel and continue. Hence the two lists of primes are the same.

**Example 56.15.** Factorise: 140 = 2² × 5 × 7; 156 = 2² × 3 × 13; 3825 = 3² × 5² × 17; 5005 = 5 × 7 × 11 × 13; 7429 = 17 × 19 × 23.

**Example 56.16.** Can 4ⁿ end in the digit 0 for a natural number n?
4ⁿ = (2²)ⁿ = 2²ⁿ, and its only prime factor is 2. A number ending in 0 is divisible by 10 = 2 × 5, so 5 must appear in its factorisation. By uniqueness it does not, so **4ⁿ never ends in 0**. (The same argument shows 6ⁿ never ends in 0, while 12ⁿ cannot be divisible by 5.)

**Example 56.17.** Explain why 7 × 11 × 13 + 13 and 7 × 6 × 5 × 4 × 3 × 2 × 1 + 5 are composite.
7 × 11 × 13 + 13 = 13(77 + 1) = 13 × 78 = 1014: it has the factor 13 and so is composite. 7 × 6 × 5 × 4 × 3 × 2 × 1 + 5 = 5(1008 + 1) = 5 × 1009 = 5045: composite as well. In both cases the number is a sum of two terms sharing a common factor greater than 1.

---

## 56.5 HCF and LCM by Prime Factorisation

Write each number as a product of primes. Then
- **HCF** = product of each *common* prime taken to the **smallest** power it has in any of the numbers.
- **LCM** = product of *every* prime that appears taken to the **greatest** power.

![HCF and LCM from a Venn diagram of prime factors](assets/ch056-hcf-lcm-venn.svg)

**Example 56.18.** Find the HCF and LCM of 336 and 54.
336 = 2⁴ × 3 × 7 and 54 = 2 × 3³. HCF = 2¹ × 3¹ = **6**. LCM = 2⁴ × 3³ × 7 = 16 × 27 × 7 = **3024**.
Check: HCF × LCM = 6 × 3024 = 18,144 = 336 × 54. ✓

**Theorem.** For any two positive integers a and b: **HCF(a, b) × LCM(a, b) = a × b.**
*Reason:* for each prime, one of the numbers has the smaller exponent (counted in the HCF) and the other has the larger exponent (counted in the LCM); together the exponents add to those of a and b. (**This rule is only for two numbers.** For three numbers, HCF × LCM ≠ product.)

**Example 56.19.** HCF and LCM of 26 and 91; of 510 and 92.
26 = 2 × 13, 91 = 7 × 13: HCF = 13, LCM = 2 × 7 × 13 = **182** (13 × 182 = 2366 = 26 × 91 ✓).
510 = 2 × 3 × 5 × 17 and 92 = 2² × 23: HCF = 2, LCM = 2² × 3 × 5 × 17 × 23 = **23,460** (2 × 23460 = 46,920 = 510 × 92 ✓).

**Example 56.20 (three numbers).** For 12 = 2² × 3, 15 = 3 × 5, 21 = 3 × 7: HCF = **3**, LCM = 2² × 3 × 5 × 7 = **420**.

**Example 56.21.** Two numbers have HCF 9 and LCM 360, and one of them is 45. Find the other.
The product is 9 × 360 = 3240, so the other number is 3240 ÷ 45 = **72**. (Check: 45 = 3² × 5, 72 = 2³ × 3²: HCF 9, LCM 2³ × 3² × 5 = 360 ✓.)

**Example 56.22 (a meeting problem).** Two friends jog around a circular track, one in 18 minutes and the other in 12 minutes. If they start together, when do they next meet at the start?
LCM(18, 12) = 36. They meet again after **36 minutes**.

**Example 56.23 (bells).** Three bells ring every 8, 12 and 15 minutes.

- LCM(8, 12, 15) = 2³ × 3 × 5 = 120.
- So after **120 minutes (2 hours)** they ring together.

**Example 56.24 (square tiles).** A courtyard 18 m 72 cm by 13 m 20 cm is to be paved with identical square tiles, as large as possible. Find the tile size and the number of tiles.
Convert: 1872 cm and 1320 cm. HCF(1872, 1320) = 24 (1872 = 1320 + 552; 1320 = 552 × 2 + 216; 552 = 216 × 2 + 120; 216 = 120 + 96; 120 = 96 + 24; 96 = 24 × 4). Tile side = **24 cm**. Number of tiles = (1872 ÷ 24) × (1320 ÷ 24) = 78 × 55 = **4290**.

---

## 56.6 Irrational Numbers

A number is **irrational** if it cannot be written as p/q with integers p, q (q ≠ 0). We have used √2 for geometry: the diagonal of a unit square.

![Locating √2 on the number line](assets/ch056-sqrt2-line.svg)

The Greek Pythagoreans were shocked to find that there is a length that is not a ratio of whole numbers. To prove it we use the fundamental theorem.

**Theorem A.** If a prime p divides a², then p divides a.
*Proof.* Write a as a product of primes. Then a² is the same product with each prime repeated twice. By uniqueness of factorisation, the primes of a² are exactly the primes of a. So if p occurs in a², it occurs in a. ∎

**Theorem B. √2 is irrational.**
*Proof (by contradiction).* Suppose √2 = p/q where p and q are integers with no common factor (so the fraction is in lowest terms) and q ≠ 0.
Then p = √2 q, so p² = 2q². Thus 2 divides p², and by Theorem A, **2 divides p**. Write p = 2c. Then 4c² = 2q², i.e. q² = 2c². So 2 divides q², and by Theorem A, **2 divides q**.
Now p and q have the common factor 2, contradicting the assumption that they have no common factor. So √2 cannot be rational. ∎

**Theorem C. √3 is irrational.** The same proof works with 3 in place of 2: if √3 = p/q in lowest terms then p² = 3q², so 3 | p² ⇒ 3 | p, p = 3c, 9c² = 3q² ⇒ q² = 3c² ⇒ 3 | q. Contradiction. ∎ In the same way √5, √7 and √p for every prime p are irrational. (But √4 = 2 and √9 = 3, and √12 = 2√3 is irrational.)

**Example 56.25.** Prove that **3 + 2√5 is irrational.**
Suppose 3 + 2√5 = a/b with integers a, b (b ≠ 0). Then 2√5 = a/b − 3 = (a − 3b)/b, so √5 = (a − 3b)/(2b). The right side is a ratio of integers, so √5 would be rational. But √5 is irrational (as in Theorem C). Contradiction, so 3 + 2√5 is irrational. ∎

**General facts** (all proved by the same pattern):
- Rational + irrational is irrational; rational − irrational is irrational.
- (Non-zero rational) × irrational is irrational; (non-zero rational) ÷ irrational is irrational.
- The sum, difference, product or quotient of **two irrationals can be rational**: √2 + (−√2) = 0; (√3)(√3) = 3; (√5 + 2) − √5 = 2.

**Example 56.26.** Prove that 5 − √3 is irrational.

- Suppose 5 − √3 = r is rational: then √3 = 5 − r would be rational, a contradiction. ∎

**Example 56.27.** Prove that 1/√2 is irrational.

- Suppose 1/√2 = r is rational (non-zero): then √2 = 1/r is rational, a contradiction. ∎
- Note: 1/√2 = √2/2.

**Example 56.28.** Prove that √2 + √3 is irrational.
Suppose √2 + √3 = r is rational. Then √3 = r − √2. Squaring: 3 = r² − 2r√2 + 2, so √2 = (r² − 1)/(2r), a rational number. Contradiction (r ≠ 0 since √2 + √3 > 0). ∎

**Example 56.29 (classify).**
- √45 − 3√5 = 3√5 − 3√5 = 0 — **rational**.
- (3 + √3)(3 − √3) = 9 − 3 = 6 — **rational**.
- (√2 + √3)² = 5 + 2√6 — **irrational**.
- 7√5 — **irrational**. 22/7 — **rational** (π is irrational; 22/7 is only an approximation).
- 0.1010010001… (the number of zeros grows) — **irrational**.

---

## 56.7 Decimal Expansions of Rational Numbers

**Theorem.** Let x = p/q be a rational number in **lowest terms** (p, q co-prime), q > 0. Then
- **Terminating:** if the prime factorisation of q is **2ᵐ × 5ⁿ** (no other primes), the decimal expansion of x **terminates**.
- **Non-terminating and repeating:** if q has any other prime factor, the expansion is **non-terminating and repeating**.

![Deciding whether a fraction terminates](assets/ch056-decimal-flow.svg)

*Why.* If q = 2ᵐ5ⁿ, multiply numerator and denominator by enough 2s or 5s to get a power of 10: p/q = a/10ᴷ, with K = max(m, n); this is a terminating decimal with K places. Conversely, a terminating decimal is a/10ᴷ = a/(2ᴷ5ᴷ), whose reduced denominator only has the primes 2 and 5. When q has another prime factor, long division can produce only q different remainders, so some remainder repeats and the digits start to cycle; the denominator can never be a power of 10 so the decimal cannot stop.

**Always reduce the fraction first.**

**Example 56.30.** Classify without dividing.
- 13/3125: 3125 = 5⁵, **terminating**: 13/3125 = 13 × 2⁵/10⁵ = 416/10⁵ = 0.00416 (5 places).
- 17/8: 8 = 2³, terminating: 17/8 = 2.125.
- 23/200: 200 = 2³ × 5², terminating: 23/200 = 0.115 (3 places, the larger exponent).
- 15/1600: reduces to 3/320; 320 = 2⁶ × 5, **terminating**: 0.009375 (6 places).
- 6/15 = 2/5 → terminating (= 0.4). 35/50 = 7/10 → 0.7.
- 64/455: 455 = 5 × 7 × 13, has the factors 7 and 13 ⇒ **non-terminating repeating** (0.14065934065934…).
- 29/343: 343 = 7³ ⇒ non-terminating repeating.
- 129/(2² × 5⁷ × 7⁵): the factor 7⁵ remains ⇒ non-terminating repeating (the fraction is in lowest terms since 129 = 3 × 43).
- 77/210 = 11/30: 30 = 2 × 3 × 5 has a factor 3 ⇒ non-terminating repeating (0.3666…).

**Example 56.31.** The decimal expansion of 1/7 = 0.142857 142857… repeats with block length 6, at most q − 1 = 6 digits (the remainders 1, 3, 2, 6, 4, 5 are all different non-zero remainders).

**Converting a repeating decimal to a fraction.**
- 0.3333… : let x = 0.3̄. Then 10x = 3.333… and 10x − x = 3, so x = 3/9 = **1/3**.
- 0.363636… : let x = 0.36̄. Then 100x − x = 36, so x = 36/99 = **4/11**.
- 0.2181818… = 12/55: let x = 0.21818…; 10x = 2.1818… and 1000x = 218.1818…; subtract: 990x = 216, so x = 216/990 = **12/55**.
- 0.1666… = **1/6** (10x − x = 1.5, so x = 1.5/9 = 1/6).

**Irrational numbers have non-terminating, non-repeating decimals.** Together: *a real number is rational if and only if its decimal expansion terminates or repeats.* So the real numbers, ℚ and ℚ′ (irrationals), fill the number line with no gaps. Between any two real numbers there are infinitely many rational and infinitely many irrational numbers.

**Example 56.32.** Find an irrational number between 1/7 and 2/7.
1/7 = 0.142857… and 2/7 = 0.285714… Any non-repeating, non-terminating decimal between them works, e.g. **0.150150015000150000…** (the number of zeros grows each time). Another: √2/7 ≈ 0.2020 (since 1 < √2 < 2).

---

## Common Mistakes
- **Wrong remainder sign.** The remainder in a = bq + r is never negative: −17 = 5(−4) + 3, not 5(−3) − 2.
- **Stopping Euclid's algorithm one step early or late.** The HCF is the *last non-zero divisor*, not the last remainder (which is 0).
- **Using HCF × LCM = product for three numbers.** It holds only for two.
- **Forgetting to reduce first** before deciding if a decimal terminates: 6/15 terminates because 6/15 = 2/5.
- **Taking the smaller power for the LCM** (or larger power for the HCF). HCF: smallest powers of common primes; LCM: largest powers of all primes.
- **Assuming √(n) irrational for every n:** √4, √9, √16 are rational. Only √ of a non-square is irrational.
- **Believing sums of irrationals are irrational:** (2 + √3) + (2 − √3) = 4.
- **Using 22/7 or 3.14 as π's exact value** — they are rational approximations of an irrational number.
- **In a contradiction proof, not stating the contradiction:** say clearly which assumption (e.g. "p and q co-prime") is violated.

---

## Practice Sets

### Level A — Skills
1. Use Euclid's division algorithm to find the HCF of (a) 135 and 225, (b) 196 and 38220, (c) 867 and 255.
2. Write each as a = bq + r with 0 ≤ r < b: (a) 125 ÷ 7, (b) 1000 ÷ 33, (c) −29 ÷ 6.
3. Find the prime factorisation of 140, 156, 3825, 5005 and 7429.
4. Find the HCF and LCM by prime factorisation: (a) 26 and 91, (b) 510 and 92, (c) 336 and 54. Verify HCF × LCM = product.
5. Find the HCF and LCM of 12, 15 and 21.
6. Explain why 4ⁿ cannot end with the digit 0 for any natural number n.
7. Explain why 7 × 11 × 13 + 13 and 7 × 6 × 5 × 4 × 3 × 2 × 1 + 5 are composite.
8. Without long division, state whether the decimal expansion of each fraction terminates: 13/3125, 17/8, 64/455, 15/1600, 29/343, 23/(2³ × 5²), 129/(2² × 5⁷ × 7⁵), 6/15, 35/50, 77/210.
9. Write the decimals for 13/3125, 17/8 and 23/200.
10. Prove that √5 is irrational.
11. Classify as rational or irrational: (a) √45 − 3√5, (b) 7√5, (c) (√2 + √3)², (d) (3 + √3)(3 − √3), (e) 0.1010010001…, (f) 22/7, (g) π.
12. Convert to p/q: 0.333…, 0.3636…, 0.1666….

### Level B — Applications
13. Show that the square of any positive integer is of the form 3m or 3m + 1.
14. Show that the square of any odd integer is of the form 8m + 1.
15. Show that any positive odd integer is of the form 4q + 1 or 4q + 3.
16. Show that the cube of any positive integer is of the form 9m, 9m + 1 or 9m + 8.
17. A sweet seller has 420 kaju barfis and 130 badam barfis. She stacks them in trays so that each tray has the same number of barfis of one kind only, using as few trays as possible. How many trays are needed?
18. A rectangular courtyard measures 18 m 72 cm × 13 m 20 cm and is to be paved with identical square tiles of the largest possible size. Find the number of tiles.
19. Three bells ring at intervals of 8, 12 and 15 minutes. If they ring together at noon, when do they next ring together?
20. Find the greatest number that divides 1251, 9377 and 15628, leaving remainders 1, 2 and 3 respectively.
21. Two numbers have HCF 9 and LCM 360. One of them is 45; find the other.
22. Express HCF(65, 117) in the form 65m + 117n.
23. Prove that 5 − √3 is irrational and that 1/√2 is irrational.
24. Prove that 3 + 2√5 is irrational.
25. Convert to a fraction: 0.2181818… and 0.363636….

### Level C — Challenge
26. Prove that n² − 1 is divisible by 8 for every odd positive integer n.
27. Prove that the product of three consecutive positive integers is divisible by 6.
28. Prove that √2 + √3 is irrational.
29. Prove that any two consecutive integers are co-prime.
30. Prove: if p is prime and p | a², then p | a. Then show that √7 is irrational.
31. Prove that n³ − n is divisible by 6 for every integer n.
32. Find a rational and an irrational number between 0.1 and 0.12.
33. Two numbers are such that their HCF is 6 and LCM is 84, and their sum is 54. Find them. (Hint: 6x and 6y with x, y co-prime and xy = 14.)
34. Use Euclid's algorithm to show HCF(2n + 1, n) = 1 for every positive integer n.
35. Let a/b be in lowest terms with b = 2ᵐ5ⁿ. Show that the decimal has exactly max(m, n) places.

---

## Chapter Summary
- **Euclid's division lemma:** a = bq + r, 0 ≤ r < b; q and r are unique.
- **Euclid's algorithm:** HCF(a, b) = HCF(b, r); the last non-zero divisor is the HCF, and it can be written as ax + by.
- **Fundamental Theorem of Arithmetic:** every composite number is a product of primes in exactly one way (up to order).
- HCF = smallest powers of common primes; LCM = largest powers of all primes; **HCF × LCM = a × b** (two numbers).
- √2, √3, √5, √p are irrational; rational ± irrational and non-zero rational × irrational are irrational; proof by contradiction uses "p | a² ⇒ p | a".
- A rational p/q in lowest terms has a terminating decimal iff q = 2ᵐ5ⁿ; otherwise it repeats forever; irrational numbers neither terminate nor repeat.

---

## Answer Key
1. (a) 225 = 135 × 1 + 90; 135 = 90 × 1 + 45; 90 = 45 × 2 ⇒ **45**. (b) 38220 = 196 × 195 ⇒ **196**. (c) 867 = 255 × 3 + 102; 255 = 102 × 2 + 51; 102 = 51 × 2 ⇒ **51**.
2. (a) 125 = 7 × 17 + 6. (b) 1000 = 33 × 30 + 10. (c) −29 = 6 × (−5) + 1.
3. 140 = 2² × 5 × 7; 156 = 2² × 3 × 13; 3825 = 3² × 5² × 17; 5005 = 5 × 7 × 11 × 13; 7429 = 17 × 19 × 23.
4. (a) 26 = 2 × 13, 91 = 7 × 13: HCF 13, LCM 182; 13 × 182 = 2366 = 26 × 91. (b) HCF 2, LCM 23,460; 2 × 23460 = 46,920 = 510 × 92. (c) HCF 6, LCM 3024; 6 × 3024 = 18,144 = 336 × 54.
5. HCF 3, LCM 420.
6. 4ⁿ = 2²ⁿ has only the prime factor 2. A number ending in 0 is divisible by 5; by uniqueness of prime factorisation 4ⁿ is not.
7. 7 × 11 × 13 + 13 = 13 × 78 = 1014 and 7! + 5 = 5 × 1009 = 5045: each has a factor other than 1 and itself.
8. Terminating: 13/3125 (5⁵), 17/8 (2³), 15/1600 = 3/320 (2⁶·5), 23/(2³·5²), 6/15 = 2/5, 35/50 = 7/10. Non-terminating repeating: 64/455 (has 7, 13), 29/343 (7³), 129/(2²·5⁷·7⁵), 77/210 = 11/30 (has 3).
9. 13/3125 = 0.00416; 17/8 = 2.125; 23/200 = 0.115.
10. Assume √5 = p/q in lowest terms; p² = 5q² ⇒ 5 | p² ⇒ 5 | p, p = 5c; 25c² = 5q² ⇒ q² = 5c² ⇒ 5 | q. Contradiction with lowest terms.
11. (a) 0, rational. (b) irrational. (c) 5 + 2√6, irrational. (d) 6, rational. (e) irrational. (f) rational. (g) irrational.
12. 1/3; 36/99 = 4/11; 1/6.
13. See Example 56.2.
14. See Example 56.3.
15. a = 4q + r, r = 0, 1, 2, 3; r = 0, 2 give even numbers (4q = 2(2q), 4q + 2 = 2(2q + 1)); so odd ones are 4q + 1 or 4q + 3.
16. See Example 56.5.
17. HCF(420, 130) = 10 (420 = 130 × 3 + 30; 130 = 30 × 4 + 10; 30 = 10 × 3). Trays = 420/10 + 130/10 = 42 + 13 = **55**.
18. Tile side 24 cm; tiles = 78 × 55 = **4290**.
19. LCM(8, 12, 15) = 120 min: **2:00 p.m.**
20. HCF(1250, 9375, 15625) = **625**.
21. 9 × 360 ÷ 45 = **72**.
22. 13 = 2 × 65 − 1 × 117 ⇒ **m = 2, n = −1**.
23. If 5 − √3 = r is rational then √3 = 5 − r would be rational; contradiction. If 1/√2 = r (r ≠ 0, rational) then √2 = 1/r would be rational; contradiction.
24. See Example 56.25.
25. 0.2181818… = **12/55**; 0.363636… = **4/11**.
26. n = 4q + 1 or 4q + 3 ⇒ n² = 8m + 1 (Example 56.3) ⇒ n² − 1 = 8m.
27. Among three consecutive integers n, n + 1, n + 2, one is a multiple of 3 and at least one is even.
   - Using the lemma with n = 3q + r (r = 0, 1, 2): n, n + 2 or n + 1 is divisible by 3 respectively.
   - Since 2 and 3 are co-prime and both divide the product, so does 6.
28. See Example 56.28.
29. n + 1 = n × 1 + 1 ⇒ HCF(n + 1, n) = HCF(n, 1) = 1.
30. Theorem A (see 91.6). Suppose √7 = p/q in lowest terms; p² = 7q² ⇒ 7 | p ⇒ p = 7c ⇒ q² = 7c² ⇒ 7 | q; contradiction.
31. n³ − n = (n − 1)n(n + 1), three consecutive integers; see the proof for problem 27.
32. Rational: 0.11. Irrational: 0.101001000100001… (the zeros increase), which is greater than 0.1 and less than 0.12.
33. HCF × LCM = product ⇒ the numbers are 6x and 6y, x, y co-prime, 36xy = 6 × 84 = 504 ⇒ xy = 14 ⇒ (x, y) = (1, 14) or (2, 7). Sum 6(x + y) = 54 ⇒ x + y = 9 ⇒ (2, 7), so the numbers are **12 and 42** (HCF 6, LCM 84, sum 54 ✓).
34. 2n + 1 = n × 2 + 1 ⇒ HCF(2n + 1, n) = HCF(n, 1) = 1.
35. If m ≥ n: a/(2ᵐ5ⁿ) = a·5ᵐ⁻ⁿ/10ᵐ, so there are at most m places.
   - The last digit is non-zero: if m ≥ 1 and the fraction is in lowest terms, a is not divisible by 2 (when m > 0), so a·5ᵐ⁻ⁿ is odd and not divisible by 10, giving exactly m places.
   - If n > m: a/(2ᵐ5ⁿ) = a·2ⁿ⁻ᵐ/10ⁿ, and a is not divisible by 5, so the last digit is non-zero and there are exactly n places.
