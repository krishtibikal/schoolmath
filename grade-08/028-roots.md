# Chapter 28 — Square Roots, Cube Roots and Irrational Numbers
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Find square roots and cube roots by prime factorisation and (for squares) by long division; use patterns in squares, Pythagorean triplets and the Hardy–Ramanujan number 1729.
- State and use the properties of rational numbers (closure, commutativity, associativity, identities, inverses, density) and place them on a number line.
- Evaluate square roots of perfect squares and cube roots of perfect cubes.
- Solve equations of the form x² = p and x³ = p.
- Explain the difference between rational and irrational numbers.
- Convert a repeating decimal to a fraction and a fraction to a decimal.
- Estimate irrational numbers, place them on a number line, and compare their sizes.
- Use rational approximations such as √2 ≈ 1.414 to solve problems.

## Vocabulary
**square root**, **cube root**, **radical sign**, **perfect square**, **perfect cube**, **rational number**, **irrational number**, **real numbers**, **terminating decimal**, **repeating decimal**, **approximation**, **radicand**.

---

## 28.1 Square Roots and Cube Roots (8.EE.A.2)
Squaring a number finds the area of a square with that side. **Taking a square root undoes squaring**: it asks "what side length gives this area?"

![Squares and their side lengths](assets/ch028-squares.svg)

- **√p** (the principal square root) is the **positive** number whose square is p. √49 = 7 because 7² = 49.
- **∛p** is the number whose **cube** is p. ∛125 = 5 because 5³ = 125. ∛(−27) = −3 because (−3)³ = −27.

| n | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| n² | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 81 | 100 |
| n³ | 1 | 8 | 27 | 64 | 125 | 216 | 343 | 512 | 729 | 1000 |

![Perfect squares and cubes](assets/ch028-squares-cubes.svg)

**Example 28.1.** (a) √81 = 9. (b) √0.49 = 0.7. (c) √(25/36) = 5/6. (d) ∛64 = 4. (e) ∛(1/8) = 1/2.

### Solving x² = p and x³ = p
**Example 28.2.** Solve x² = 49. Both 7 and −7 square to 49, so **x = 7 or x = −7** (written x = ±7).
**Example 28.3.** Solve x³ = 125. Only one real number has cube 125: **x = 5**. For cubes, a negative p gives a negative root: x³ = −8 → **x = −2**.
**Example 28.4.** Solve x² = 16/25 → x = ±4/5.
**Example 28.5.** Solve x² = −9. No real number squared is negative, so there is **no real solution**.

**Common Mistake:** Writing √49 = ±7. The radical symbol means the *positive* root only; ±7 comes from solving x² = 49.

**Example 28.6 (application).** A square garden has area 150 m².

- Side = √150.
- Since 12² = 144 and 13² = 169, the side is between 12 and 13; √150 ≈ 12.2 m. Fencing: 4 × 12.25 ≈ 49 m.

---

## 28.2 Rational Numbers and Their Decimals (8.NS.A.1)
A **rational number** can be written as a fraction a/b of integers (b ≠ 0). Integers (5 = 5/1), terminating decimals (0.75 = 3/4) and repeating decimals (0.3̅ = 1/3) are all rational.

### Fraction → decimal (long division)
Divide numerator by denominator. The remainders must eventually repeat or hit 0, so the decimal either **terminates** or **repeats**.
- 3/8 = 0.375 (terminates)
- 1/3 = 0.3̅ (repeats)
- 5/11 = 0.4545… = 0.4̅5̅ (repeats "45")
- 1/7 = 0.142857142857… (repeats six digits)

![Decimal expansions of rational numbers](assets/ch028-decimals.svg)

### Repeating decimal → fraction
**Example 28.7.** Write 0.2727… as a fraction. Let x = 0.2727…
Two digits repeat, so multiply by 100: 100x = 27.2727…
Subtract: 100x − x = 27 → 99x = 27 → x = 27/99 = **3/11**.

**Example 28.8.** Write 0.1666… (0.16̅) as a fraction. x = 0.1666…; 10x = 1.666…; 100x = 16.666…
Subtract: 100x − 10x = 15 → 90x = 15 → x = **1/6**.

**Why it works:** multiplying by a power of 10 shifts the repeating block so subtracting cancels the infinite tail.

---

## 28.3 Irrational Numbers (8.NS.A.1, 8.NS.A.2)
A number that is **not** rational is **irrational**: its decimal never ends and never repeats. Examples: √2, √3, √5, ∛2, π.

**Fact:** √n is irrational whenever n is a positive integer that is **not** a perfect square. (√2, √3, √5, √6, √7, √8, √10…)

![A square with area 2 has side √2](assets/ch028-sqrt2.svg)

**Why √2 is irrational (proof by contradiction).** Suppose √2 = a/b in lowest terms. Then a² = 2b², so a² is even, so a is even; write a = 2k. Then 4k² = 2b², so b² = 2k² is even, so b is even too. But then a and b share the factor 2, contradicting "lowest terms." So √2 cannot be a fraction.

**The real numbers** consist of all rational and all irrational numbers.

![The real number system](assets/ch028-real-numbers.svg)

**Example 28.9.** Classify each number:
- √49 = 7 → rational (integer).
- √20 → irrational (20 is not a perfect square).
- 0.121212… → rational (repeating).
- 3.14 → rational (terminates; it only approximates π).
- π → irrational.
- √(9/16) = 3/4 → rational.
- ∛9 → irrational (9 is not a perfect cube).

---

## 28.4 Estimating and Comparing Irrational Numbers (8.NS.A.2)

**Step 1 — Bracket with perfect squares.** √40 lies between √36 = 6 and √49 = 7.
**Step 2 — Refine by squaring.** 6.3² = 39.69 and 6.4² = 40.96, so 6.3 < √40 < 6.4; √40 ≈ 6.3. (Squaring 6.32 gives 39.94, so √40 ≈ 6.32.)

![Zooming in on √2](assets/ch028-zoom.svg)

**Example 28.10.** Estimate √10 to the nearest tenth.

- 3² = 9, 4² = 16 → between 3 and 4. 3.1² = 9.61, 3.2² = 10.24 → √10 is between 3.1 and 3.2, closer to 3.2 (10.24 is only 0.24 above, 9.61 is 0.39 below).
- **√10 ≈ 3.2** (actually 3.1623…).

**Example 28.11 (cube root).** ∛20: 2³ = 8, 3³ = 27 → between 2 and 3. 2.7³ = 19.683, 2.8³ = 21.952 → **∛20 ≈ 2.7**.

**Example 28.12 (comparing).** Which is larger, √60 or 7.7? 7.7² = 59.29 < 60, so √60 > 7.7.

**Example 28.13 (ordering).** Order √7, 2.5, 7/3 and 2.6̅ from least to greatest.

- Decimals: √7 ≈ 2.646, 2.5, 7/3 ≈ 2.333, 2.6̅ ≈ 2.667.
- Order: **7/3 < 2.5 < √7 < 2.6̅**.

**Operations:** the sum of a rational and an irrational number is irrational (2 + √3), as is a nonzero rational times an irrational (3√2). But the sum or product of two irrationals can be rational: √2 · √2 = 2.

---

## 28.5 Patterns in Squares and Pythagorean Triplets
**Odd numbers build squares.** The sum of the first n odd numbers is n²: 1 + 3 + 5 + 7 + 9 = 25 = 5². Each new odd number is an L-shaped border added to the square.

![Sum of odd numbers makes a square](assets/ch028-odd-sum.svg)

**Consecutive squares.** (n + 1)² − n² = 2n + 1, so the gap grows by 2 each time. Hence there are **2n non-square numbers** between n² and (n + 1)²: between 6² = 36 and 7² = 49 lie 12 non-squares.

**Last digit.** A square ends only in 0, 1, 4, 5, 6 or 9. So 1,232, 2,567 and 8,003 cannot be squares. The square of a number ending in 5 is easy: (10a + 5)² = 100a(a + 1) + 25, so 35² = 100 × 3 × 4 + 25 = 1,225 and 85² = 7,225.

**Number patterns.** 11² = 121, 111² = 12,321, 1,111² = 1,234,321.

**Pythagorean triplets.** Three positive integers a, b, c with a² + b² = c² are a **Pythagorean triplet**. For every integer m > 1, **(2m, m² − 1, m² + 1)** is one. Check: (m² − 1)² + (2m)² = m⁴ − 2m² + 1 + 4m² = m⁴ + 2m² + 1 = (m² + 1)² ✓.

**Example 28.10.** m = 4 gives 8, 15, 17; m = 5 gives 10, 24, 26; m = 9 gives 18, 80, 82.

**Example 28.11.** Is (6, 8, 10) a triplet? 36 + 64 = 100 = 10² ✓. Is (5, 11, 13)? 25 + 121 = 146 ≠ 169, no.

---

## 28.6 Finding Square Roots
### By prime factorisation
Factor the number and pair equal primes; one prime from each pair goes into the root.

**Example 28.12.** 7,056 = 2⁴ × 3² × 7². So √7056 = 2² × 3 × 7 = **84**.

**Smallest multiplier or divisor.** If a prime in the factorisation is unpaired, multiply by it (or divide by it) to make a perfect square.
- 1,008 = 2⁴ × 3² × 7: the 7 is alone, so multiply by **7**: 7,056 = 84².
- 2,925 = 3² × 5² × 13: divide by **13** to get 225 = 15².
- 252 = 2² × 3² × 7: multiply by 7 to get 1,764 = 42².
- 1,800 = 2³ × 3² × 5²: divide by 2 to get 900 = 30².

### By long division
1. Pair the digits from the decimal point (to the left for the integer part, to the right for decimals).
2. Find the largest square ≤ the first group; subtract; bring down the next pair.
3. Double the root so far, then find a digit d so that (20 × root + d) × d fits; repeat.

**Example 28.13.** √4,489: pairs 44|89.

- Largest square ≤ 44 is 6² = 36, remainder 8; bring down 89 → 889.
- Double 6 → 12; find d with (120 + d) × d = 889: d = 7 (127 × 7 = 889).
- Root = **67**.

Likewise √15,129 = **123**, and √0.0169 = **0.13** (pair as 0.01|69). A number with n digits has a square root with ⌈n/2⌉ digits, so 4-digit squares have 2-digit roots.

**Example 28.14.** Least 4-digit perfect square: 32² = 1,024.

- Greatest: 99² = 9,801.
- Least square divisible by 3, 4 and 5: LCM = 60, so 60² = **3,600**.

---

## 28.7 Cubes and Cube Roots
**Hardy–Ramanujan number.** When G. H. Hardy visited the mathematician Srinivasa Ramanujan, he remarked that his taxi number 1729 seemed dull. Ramanujan replied that it is the smallest number expressible as a sum of two positive cubes in two different ways:

1729 = 10³ + 9³ = 12³ + 1³. Another such number is 4,104 = 16³ + 2³ = 15³ + 9³.

**Cubes and odd numbers.** Consecutive odd numbers give cubes: 1³ = 1, 2³ = 3 + 5, 3³ = 7 + 9 + 11, 4³ = 13 + 15 + 17 + 19 = 64.

**Cube root by prime factorisation.** Group primes in triples. 

**Example 28.15.** 9,261 = 3³ × 7³, so ∛9261 = 3 × 7 = **21**.

- Smallest multiplier to make a cube: 243 = 3⁵ needs one more 3 → 243 × 3 = 729 = 9³.
- 1,323 = 3³ × 7²: multiply by 7 → 9,261 = 21³.

**Cube root from the units digit (for a perfect cube up to 6 digits).**
1. Group digits in threes from the right.
2. The last group's units digit fixes the units digit of the root (1→1, 8→2, 7→3, 4→4, 5→5, 6→6, 3→7, 2→8, 9→9, 0→0).
3. The first group tells you the tens digit: the largest n with n³ ≤ first group.

**Example 28.16.** 17,576: groups 17|576.

- Units digit 6 → root ends in 6. 17 lies between 2³ = 8 and 3³ = 27, so tens digit 2. ∛17,576 = **26** (check 26³ = 17,576).
- Similarly 9,261: groups 9|261; units 1 → 1; 9 is between 8 and 27 → 2; root **21**.

---

## 28.8 Rational Numbers and Their Properties
A **rational number** is p/q with integers p, q and q ≠ 0. Equal rationals have equivalent fractions: 3/4 = 6/8 = −3/−4. The standard form has a positive denominator and p, q sharing no common factor.

![Rational numbers on the number line](assets/ch028-rational-line.svg)

| Property | Addition | Multiplication |
|---|---|---|
| Closure | a + b is rational | a × b is rational |
| Commutative | a + b = b + a | a × b = b × a |
| Associative | (a + b) + c = a + (b + c) | (a × b) × c = a × (b × c) |
| Identity | 0 (a + 0 = a) | 1 (a × 1 = a) |
| Inverse | −a (a + (−a) = 0) | 1/a for a ≠ 0 |

Subtraction and division are **not** commutative or associative: 1/2 − 1/3 ≠ 1/3 − 1/2. Rationals are closed under subtraction but not under division (division by 0 is undefined). **Distributive property:** a(b + c) = ab + ac.

**Example 28.17 (suitable rearrangement).** Compute 2/5 × (−3/7) − 1/6 − 3/2 × 2/5 + 1/14 × 2/5. Group the terms containing 2/5: (2/5)(−3/7 − 3/2 + 1/14) − 1/6 = (2/5)(−6/14 − 21/14 + 1/14) − 1/6 = (2/5)(−26/14) − 1/6 = −26/35 − 1/6. Using the common denominator 210: −156/210 − 35/210 = **−191/210**.

**Example 28.18 (density).** Between any two rationals there are infinitely many more: take the mean.

- Between 1/4 and 1/2: (1/4 + 1/2)/2 = **3/8**.
- Between 3/5 and 2/3: (9/15 + 10/15)/2 = **19/30**.

**Example 28.19 (inverses).** The additive inverse of −7/9 is 7/9; the multiplicative inverse of −7/9 is −9/7. The only rational with no multiplicative inverse is 0; the only numbers equal to their own multiplicative inverse are 1 and −1.

---

## Common Mistakes
1. Saying √49 = ±7.
2. Thinking √(a + b) = √a + √b (√9 + √16 = 7, but √25 = 5).
3. Treating 3.14 or 22/7 as exactly π.
4. Thinking a long decimal is automatically irrational; 0.142857142857… is rational because it repeats.
5. Forgetting the negative solution when solving x² = p, or looking for a negative root for x² = −9.
6. Estimating √10 as 5 (half of 10).
7. Saying every number ending in 4 (or 9, 6, 1) is a perfect square; the last digit only rules numbers out.
8. Grouping primes in pairs when finding a cube root (cubes need triples).
9. Treating subtraction or division of rationals as commutative.

---

## Practice Sets

### Level A — Skills
1. Evaluate: (a) √81 (b) √0.49 (c) ∛64 (d) ∛(−27) (e) √(25/36).
2. Solve: (a) x² = 49 (b) x³ = 125 (c) x² = 16/25 (d) x³ = −8.
3. Between which two consecutive integers is each? (a) √40 (b) √90 (c) ∛30 (d) √5.
4. Estimate to the nearest tenth: (a) √10 (b) √23 (c) √50 (d) ∛20.
5. Classify as rational or irrational: (a) √49 (b) √20 (c) 0.121212… (d) π (e) 3.14 (f) √(9/16) (g) ∛9.
6. Write as a fraction in lowest terms: (a) 0.888… (b) 0.2727… (c) 0.45 (d) 0.1666…
7. Write as a decimal: (a) 7/8 (b) 4/11 (c) 5/6.
8. Order from least to greatest: √7, 2.5, 7/3, 2.6̅.

### Level B — Applications
9. A square garden has area 150 m². Find the side length to the nearest tenth of a meter and the amount of fence needed (to the nearest meter).
10. A cube-shaped box has volume 216 in³. Find its edge length and total surface area.
11. An object dropped from height h meters takes t = √(h/4.9) seconds to land. Find t for (a) h = 19.6 m (b) h = 100 m (nearest tenth).
12. Estimate −√5 to the nearest tenth and tell between which integers it lies.
13. Is 2√2 rational or irrational? Is √2 · √2 rational or irrational?
14. Which is larger, √60 or 7.7? Show your reasoning.

### Level C — Challenge
15. Explain why the proof that √2 is irrational also shows a² even ⇒ a even.
16. Prove: if r is rational and s is irrational, then r + s is irrational.
17. Name an irrational number between 3 and 3.1, and justify it.
18. A cube has volume 2 cubic units. Find its edge length to the nearest hundredth and verify by cubing.

### More practice
19. (A) Without adding, find 1 + 3 + 5 + 7 + 9 + 11 + 13 and the number of non-squares between 15² and 16².
20. (A) Which cannot be perfect squares? 1,232; 2,025; 8,003; 5,329. Give a reason.
21. (A) Write a Pythagorean triplet with smallest member 8, and one using m = 9. Is (5, 11, 13) a triplet?
22. (A) Find by prime factorisation: (a) √7056 (b) ∛9261 (c) ∛13824.
23. (A) Find by long division: (a) √4489 (b) √15129 (c) √0.0169.
24. (A) Smallest number to multiply 1,008 by, and to divide 2,925 by, to get a perfect square; smallest multiplier making 243 and 1,323 perfect cubes.
25. (A) Find ∛17,576 using the units-digit method. Express 1729 as a sum of two cubes in two ways.
26. (A) State the property used: (a) −2/3 + 5/7 = 5/7 + (−2/3) (b) 3/4 × 1 = 3/4 (c) (1/2 × 2/3) × 4/5 = 1/2 × (2/3 × 4/5) (d) 5/8 + (−5/8) = 0.
27. (B) Find a rational number between 1/4 and 1/2, and between 3/5 and 2/3. Then find three between 1/3 and 1/2.
28. (B) Simplify using suitable rearrangement: 2/5 × (−3/7) − 1/6 − 3/2 × 2/5 + 1/14 × 2/5.
29. (B) A floor needs 441 square tiles in a square arrangement. How many tiles are on each side? If 2,000 students must stand in a square formation, how many more students are needed?
30. (B) Find the smallest number by which 1,800 must be divided to give a perfect square, and the square root of the result.
31. (C) Show that n(n+1)(n+2)(n+3) + 1 is a perfect square for n = 1, 2, 3, then prove it equals (n² + 3n + 1)².
32. (C) Find the least 4-digit and greatest 4-digit perfect squares, and the least square divisible by 3, 4 and 5.
33. (C) Prove that the multiplicative inverse of a rational is unique, and that √3 is irrational (mimic the √2 proof).

---

## Chapter Summary
- √p is the positive number whose square is p; ∛p is the number whose cube is p.
- x² = p has two solutions ±√p (p > 0); x³ = p has exactly one.
- Rational numbers have terminating or repeating decimals; irrational numbers have decimals that never end or repeat.
- √n is irrational unless n is a perfect square. Real numbers = rational ∪ irrational.
- Estimate by bracketing between perfect squares (or cubes) and refining by squaring (or cubing).
- Sum of first n odd numbers = n²; there are 2n non-squares between n² and (n+1)²; (2m, m²−1, m²+1) is a Pythagorean triplet.
- Find roots by prime factorisation (pairs for squares, triples for cubes) or long division; 1729 = 10³ + 9³ = 12³ + 1³.
- Rationals are closed, commutative and associative under + and ×, have additive and multiplicative (nonzero) inverses, and are dense.

---

## Answer Key
1. (a) 9 (b) 0.7 (c) 4 (d) −3 (e) 5/6.
2. (a) x = ±7 (b) x = 5 (c) x = ±4/5 (d) x = −2.
3. (a) 6 and 7 (b) 9 and 10 (c) 3 and 4 (∛27 = 3, ∛64 = 4) (d) 2 and 3.
4. (a) 3.2 (3.162) (b) 4.8 (4.796) (c) 7.1 (7.071) (d) 2.7 (2.714).
5. (a) rational (7) (b) irrational (c) rational (d) irrational (e) rational (f) rational (3/4) (g) irrational.
6. (a) 8/9 (b) 3/11 (c) 9/20 (d) 1/6.
7. (a) 0.875 (b) 0.3̅6̅ = 0.3636… (c) 0.83̅ = 0.8333….
8. 7/3 < 2.5 < √7 < 2.6̅ (2.333, 2.5, 2.646, 2.667).
9. √150 ≈ 12.247 → 12.2 m; perimeter ≈ 4 × 12.247 ≈ 49 m.
10. Edge = ∛216 = 6 in; surface area = 6 × 6² = 216 in².
11. (a) √4 = 2 s (b) √(100/4.9) ≈ √20.41 ≈ 4.5 s.
12. √5 ≈ 2.2 so −√5 ≈ −2.2, between −3 and −2.
13. 2√2 is irrational; √2 · √2 = 2 is rational.
14. 7.7² = 59.29 < 60, so √60 > 7.7 (√60 ≈ 7.746).
15. If a² is even then a cannot be odd, since (odd)² is odd (odd × odd = odd). Hence a is even.
16. Suppose r + s = q is rational. Then s = q − r, a difference of rationals, so s is rational — contradiction. So r + s is irrational.
17. √9.5 ≈ 3.082: since 9 < 9.5 < 9.61 = 3.1², we get 3 < √9.5 < 3.1, and 9.5 is not a perfect square, so it is irrational. (Other answers are possible.)
18. Edge = ∛2 ≈ 1.26. Check: 1.26³ = 2.000376 ≈ 2.
19. Sum = 7² = 49. Between 15² = 225 and 16² = 256 there are 2 × 15 = 30 non-squares.
20. 1,232 and 8,003 (they end in 2 and 3, which no square ends in). 2,025 = 45² and 5,329 = 73² are squares.
21. 8, 15, 17 (m = 4); 18, 80, 82 (m = 9). (5, 11, 13): 25 + 121 = 146 ≠ 169, so no.
22. (a) 2⁴ × 3² × 7² → 2² × 3 × 7 = 84 (b) 3³ × 7³ → 21 (c) 13,824 = 2⁹ × 3³ → 2³ × 3 = 24.
23. (a) 67 (b) 123 (c) 0.13.
24. Multiply 1,008 by 7 (→ 7,056 = 84²); divide 2,925 by 13 (→ 225 = 15²); multiply 243 by 3 (→ 729 = 9³); multiply 1,323 by 7 (→ 9,261 = 21³).
25. Groups 17|576: units 6 → 6; 8 < 17 < 27 → tens 2; root 26. 1729 = 10³ + 9³ = 12³ + 1³.
26. (a) commutativity of addition (b) multiplicative identity (c) associativity of multiplication (d) additive inverse.
27. 3/8; 19/30. Three between 1/3 and 1/2 (= 4/12 and 6/12 → 8/24 and 12/24): 9/24 = 3/8, 10/24 = 5/12, 11/24.
28. −191/210 (see Example 28.17).
29. √441 = 21 tiles per side. 45² = 2,025, so 2,025 − 2,000 = 25 more students.
30. 1,800 = 2³ × 3² × 5²; divide by 2 → 900, root 30.
31. n = 1: 24 + 1 = 25 = 5²; n = 2: 120 + 1 = 121 = 11²; n = 3: 360 + 1 = 361 = 19². Proof: n(n+3) = n² + 3n = t and (n+1)(n+2) = n² + 3n + 2 = t + 2, so the product + 1 = t(t + 2) + 1 = (t + 1)² = (n² + 3n + 1)².
32. 32² = 1,024; 99² = 9,801; 60² = 3,600.
33. If b and c are both inverses of a, then b = b(ac) = (ba)c = c. For √3: suppose √3 = p/q in lowest terms; 3q² = p², so 3 | p² and so 3 | p (3 prime); write p = 3k, giving q² = 3k², so 3 | q: both divisible by 3, contradicting lowest terms.
