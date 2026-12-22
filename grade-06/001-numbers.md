# Chapter 1 — Whole Numbers, Factors, GCF and LCM
*Grade 6*

## Learning Goals
By the end of this chapter you will be able to:
- Read, write, compare and order numbers using place value, in both the **international** and the **Indian** (lakh–crore) systems.
- Round and estimate to check sums, differences and products.
- Read and write **Roman numerals** and explain how they differ from the Hindu–Arabic system.
- Fluently add, subtract, multiply and divide multi-digit whole numbers, and simplify expressions with brackets.
- State and use the properties of whole numbers (closure, commutative, associative, distributive, identities) to calculate cleverly.
- Find factors, multiples, primes, co-primes and prime factorizations, and recognize twin primes and perfect numbers.
- Use divisibility tests *and explain why they work*.
- Find the Greatest Common Factor (GCF, or **HCF** — Highest Common Factor) by listing, prime factors and **Euclid's division method**, and the **LCM**; prove GCF × LCM = a × b.
- Use the Distributive Property to rewrite sums such as 36 + 48 as 12(3 + 4).
- Solve real-world problems using GCF and LCM.

## Vocabulary
**digit**, **place value**, **standard form**, **expanded form**, **lakh**, **crore**, **million**, **billion**, **estimation**, **Roman numeral**, **bracket**, **whole number**, **natural number**, **successor**, **predecessor**, **closure**, **commutative**, **associative**, **distributive**, **identity**, **factor**, **multiple**, **prime number**, **composite number**, **co-prime**, **twin primes**, **perfect number**, **prime factorization**, **exponent**, **GCF (HCF)**, **LCM**, **divisibility**, **division algorithm (Euclid's division lemma)**, **quotient**, **remainder**.

---

## 1.1 Place Value and Large Numbers

Our number system is **base ten**: every place is worth ten times the place to its right. Ten digits (0–9) are enough because *where* a digit sits decides what it is worth. That idea — **place value** — is what the Romans lacked (see 1.3).

| Millions | | | Thousands | | | Ones | | |
|---|---|---|---|---|---|---|---|---|
| Hundred-millions | Ten-millions | Millions | Hundred-thousands | Ten-thousands | Thousands | Hundreds | Tens | Ones |

**Example 1.1 — Reading a number.**
The number **48,305,260** is read: *forty-eight million, three hundred five thousand, two hundred sixty*.

**Standard form:** 48,305,260
**Expanded form:** 40,000,000 + 8,000,000 + 300,000 + 5,000 + 200 + 60
**Using powers of ten:** 4×10⁷ + 8×10⁶ + 3×10⁵ + 5×10³ + 2×10² + 6×10¹

**Why it works:** The digit 8 in 48,305,260 stands for 8 *millions*, not 8. A digit's position gives its value.

![Place value chart](assets/ch001-place-value.svg)

### Two ways to group digits: International and Indian
Large numbers are easier to read if digits are grouped with commas.

- **International system:** commas after every **three** digits from the right (ones, thousands, millions, billions…).
- **Indian system:** the first comma after **three** digits (thousands), then a comma after every **two** digits (lakhs, crores, …).

| Indian system | Number | International system |
|---|---|---|
| 1 thousand | 1,000 | 1 thousand |
| 10 thousand | 10,000 | 10 thousand |
| **1 lakh** | 1,00,000 | 100 thousand |
| 10 lakh | 10,00,000 | **1 million** |
| **1 crore** | 1,00,00,000 | 10 million |
| 10 crore | 10,00,00,000 | 100 million |
| 100 crore (1 arab) | 1,00,00,00,000 | **1 billion** |

Useful facts: **1 lakh = 100 thousand = 10⁵**, **1 crore = 100 lakh = 10⁷**, **1 million = 10 lakh = 10⁶**, **1 billion = 100 crore = 10⁹**. The number itself does not change — only the commas and names do.

![The same number in two systems](assets/ch001-indian-international.svg)

**Example 1.2 — Converting between systems.**
Write 52,347,189 with Indian commas and read it.
Group from the right: 189 | 47 | 23 | 5 → **5,23,47,189** = *five crore, twenty-three lakh, forty-seven thousand, one hundred eighty-nine*.

**Example 1.3.** A cricket stadium holds 1,32,000 spectators (Indian system) = 132,000 (international) = *one hundred thirty-two thousand* = 1.32 lakh.

**Example 1.4 — Numbers from words.** "Three crore seven lakh five thousand eight" → 3 crore + 7 lakh + 5 thousand + 8 = 3,07,05,008 = 30,705,008.

- Write each group with its full digits (zero place-holders!): 3 | 07 | 05 | 008
- The lakh group is 07 because there are only 7 lakhs
- The last group needs three digits, 008

**Digits and size.** The largest 1-digit number is 9; the largest 2-digit is 99; the largest 5-digit is 99,999. In general the largest n-digit number is 10ⁿ − 1, and adding 1 gives the smallest (n + 1)-digit number: 99,999 + 1 = 1,00,000 (one lakh).

---

## 1.2 Comparing, Ordering, Rounding and Estimating

### Comparing and ordering
1. The number with **more digits** is greater (when there are no leading zeros).
2. If the digit counts are equal, compare digit by digit **from the left**; the first difference decides.

- 9,876 < 12,034 (4 digits vs. 5 digits)
- 45,720 > 45,702 (equal until the tens place: 2 > 0)

Use the symbols **<**, **>**, **=**. To arrange numbers, find the greatest/smallest first, repeat.

**Example 1.5 — Greatest and smallest numbers from given digits.**
Using each of 4, 0, 7, 2, 9 exactly once:
- *Greatest:* arrange in decreasing order → **97,420**.
- *Smallest:* arrange in increasing order, but 0 cannot lead (that would be a 4-digit number), so put the smallest nonzero digit first, then 0, then the rest → **20,479**.

**Successor and predecessor.** The *successor* of n is n + 1; the *predecessor* is n − 1. The successor of 99,999 is 1,00,000.

### Rounding
To round to a place: look at the digit right of it. If it is **5 or more**, round up; otherwise keep the digit. Digits to the right become zeros.

**Example 1.6.** Round 7,486 to the nearest hundred. Hundreds digit = 4; next digit = 8 ≥ 5 → raise to 5 → **7,500**.
Round 7,486 to the nearest ten → 7,490.

**Common Mistake:** Rounding 6,499 to the nearest thousand as 7,000. Only look at the *next* digit (4), so the answer is **6,000**.

![Rounding number line](assets/ch001-rounding.svg)

**Example 1.7.** The population of a town is 7,45,328.

- To the nearest ten thousand: the ten-thousands digit is 4 and the next digit is 5, so round up → **7,50,000**
- To the nearest lakh → **7,00,000** (next digit 4)

### Estimation
**Estimating** means finding an answer that is close enough, fast. It tells us whether an exact answer is *reasonable*. The simplest method is **rounding to the leading digit** (the greatest place value of each number) and then computing.

**Example 1.8.**
| Problem | Estimate | Exact |
|---|---|---|
| 7,892 + 5,108 | 8,000 + 5,000 = 13,000 | 13,000 |
| 9,87,654 − 3,12,345 | 10,00,000 − 3,00,000 = 7,00,000 | 6,75,309 |
| 78 × 94 | 80 × 90 = 7,200 | 7,332 |
| 5,73,891 + 4,26,107 | 6 lakh + 4 lakh = 10 lakh | 9,99,998 |

When a product is estimated, one number rounded up and the other rounded down makes errors partly cancel. Use estimation as a **safety net**: if your exact answer for 78 × 94 were 73,320, the estimate 7,200 would immediately warn you of a slip.

---

## 1.3 Roman Numerals

The Romans wrote numbers with seven letters:

| I | V | X | L | C | D | M |
|---|---|---|---|---|---|---|
| 1 | 5 | 10 | 50 | 100 | 500 | 1000 |

**Rules.**
1. **Addition:** a symbol placed *after* a larger or equal one is added: VI = 5 + 1 = 6, XVII = 17, LXX = 70.
2. **Repetition:** I, X, C and M may be repeated **at most three times** in a row (III = 3, XXX = 30). **V, L and D are never repeated.** (So 4 is not IIII, 40 is not XXXX; and 10 is X, not VV.)
3. **Subtraction:** a symbol placed *before* a larger one is subtracted, but only in these pairs: **I before V or X**, **X before L or C**, **C before D or M**.
   IV = 4, IX = 9, XL = 40, XC = 90, CD = 400, CM = 900.
4. **V, L and D are never subtracted.** (So 45 is XLV, not VL; 95 is XCV, not VC.)
5. A **bar** over a numeral multiplies it by 1000 (V̄ = 5000). With the basic rules the numerals reach up to 3,999.

**Example 1.9 — Hindu–Arabic → Roman.** Break the number into place values:
- 49 = 40 + 9 = XL + IX = **XLIX** (not IL).
- 94 = 90 + 4 = XC + IV = **XCIV**.
- 444 = 400 + 40 + 4 = CD + XL + IV = **CDXLIV**.
- 1994 = 1000 + 900 + 90 + 4 = M + CM + XC + IV = **MCMXCIV**.
- 2026 = MM + XX + VI = **MMXXVI**.

**Example 1.10 — Roman → Hindu–Arabic.** Scan left to right; if a symbol is smaller than the next, subtract it.
- MCDLXXVI = 1000 + (500 − 100) + 50 + 20 + 5 + 1 = **1476**.
- XXIX = 10 + 10 + (10 − 1) = **29**.

**Why we use the Hindu–Arabic system today.** Roman numerals have **no zero** and **no place value** (X means 10 wherever it stands). That makes calculating awkward: try adding CCCXLVII + DCCCXXIV by comparison with 347 + 824. Place value and the digit 0 (developed in India) make column arithmetic possible.

---

## 1.4 Fluent Multi-Digit Computation and Brackets

### Addition and Subtraction
Line up place values; regroup (carry/borrow) when needed.

**Example 1.11.** 48,729 + 5,684
```
  48,729
+  5,684
-------
  54,413
```
Ones: 9+4=13 → write 3, carry 1. Tens: 2+8+1=11 → 1, carry 1. Hundreds: 7+6+1=14 → 4, carry 1. Thousands: 8+5+1=14 → 4, carry 1. Ten-thousands: 4+1=5.

**Example 1.12.** 30,002 − 7,845 = **22,157** (borrow across the zeros: 30,002 → 29,992 + 10…; check by adding 22,157 + 7,845 = 30,002 ✓).

**Check habit:** Subtraction is checked with addition; addition by reversing the order.

### Multiplication
**Area model (partial products)** for 36 × 24:

|  | 30 | 6 |
|---|---|---|
| **20** | 600 | 120 |
| **4** | 120 | 24 |

Sum: 600 + 120 + 120 + 24 = **864**.

**Standard algorithm:**
```
    36
  × 24
  ----
   144   (36 × 4)
  720   (36 × 20)
  ----
   864
```
The two methods are the same calculation, organised differently — this is the Distributive Property at work: 36 × 24 = 36 × (20 + 4).

![Area model](assets/ch001-area-model.svg)

**Example 1.13.** 1,208 × 305 = 1,208×300 + 1,208×5 = 362,400 + 6,040 = **368,440**.

### Division
**Division** answers "how many groups?" or "how many in each group?" Terms: dividend ÷ divisor = quotient (+ remainder).

**Example 1.14.** 7,548 ÷ 12 using long division:
- 12 into 75 → 6 (72), remainder 3.
- Bring down 4 → 34; 12 into 34 → 2 (24), remainder 10.
- Bring down 8 → 108; 12 into 108 → 9 (108), remainder 0.
- Quotient **629**. Check: 629 × 12 = 7,548 ✓.

**Example 1.15 (remainders in context).** 250 students ride buses holding 48. 250 ÷ 48 = 5 R 10. You need **6 buses** — a remainder means one more bus is required.

**Division lemma:** **dividend = divisor × quotient + remainder**, with 0 ≤ remainder < divisor. In symbols **a = b·q + r** (0 ≤ r < b). This is **Euclid's division lemma**, and it powers the GCF method in 1.8.

### Order of Operations and Brackets
1. Brackets/Parentheses → 2. Exponents → 3. Multiplication/Division (left to right) → 4. Addition/Subtraction (left to right).

With several kinds of brackets the safe rule is "**innermost first**". The usual nesting in print is ( ) innermost, then [ ], then { }.

**Example 1.16.** 6 + 4 × (9 − 5)² ÷ 8 = 6 + 4 × 16 ÷ 8 = 6 + 64 ÷ 8 = 6 + 8 = **14**.

**Example 1.17 (nested brackets).** 100 − {20 + [30 − (5 + 5)]}
- Innermost ( ): 5 + 5 = 10 → 100 − {20 + [30 − 10]}
- Next [ ]: 30 − 10 = 20 → 100 − {20 + 20}
- Next { }: 20 + 20 = 40 → 100 − 40 = **60**.

**Example 1.18.** 15 − [24 ÷ (8 − 2) + 3 × 2] = 15 − [24 ÷ 6 + 6] = 15 − [4 + 6] = 15 − 10 = **5**.

**Why brackets matter.** 8 − 3 × 2 = 2 but (8 − 3) × 2 = 10. Brackets tell us which operation to do first; without them we must follow the order above.

---

## 1.5 Whole Numbers and Their Properties

The **natural (counting) numbers** are 1, 2, 3, …. Adding 0 gives the **whole numbers**: 0, 1, 2, 3, …. Every whole number has a successor (so there is no largest), and every whole number except 0 has a predecessor that is also a whole number.

### The number line
Whole numbers sit at equally spaced points, increasing to the right. **Addition** is moving right; **subtraction** moving left; **multiplication** is repeated jumps of equal size.

![Operations on a number line](assets/ch001-number-line-ops.svg)

If a < b, then a lies to the left of b. 

### Properties
| Property | Statement (a, b, c whole numbers) | Holds for + | Holds for × | Fails for − and ÷ |
|---|---|---|---|---|
| **Closure** | a + b and a × b are whole numbers | ✓ | ✓ | 3 − 5 and 3 ÷ 5 are *not* whole numbers |
| **Commutative** | a + b = b + a; a × b = b × a | ✓ | ✓ | 5 − 3 ≠ 3 − 5; 6 ÷ 3 ≠ 3 ÷ 6 |
| **Associative** | (a + b) + c = a + (b + c) | ✓ | ✓ | (10 − 4) − 3 = 3 but 10 − (4 − 3) = 9 |
| **Additive identity** | a + 0 = a | 0 | | |
| **Multiplicative identity** | a × 1 = a | | 1 | |
| **Distributive** | a × (b + c) = a×b + a×c | multiplication distributes over addition (and subtraction) | | |

Also: **a × 0 = 0**, and **division by 0 is undefined**. Why? If 6 ÷ 0 = q, then q × 0 should equal 6; but q × 0 = 0 for every q. No number works. (And 0 ÷ 0 could be *anything*, so it is also left undefined.)

**Example 1.19 — Clever calculation.**
- 25 × 37 × 4 = (25 × 4) × 37 = 100 × 37 = **3,700** (commutative + associative).
- 8 × 1,769 × 125 = (8 × 125) × 1,769 = 1,000 × 1,769 = **1,769,000**.
- 837 × 99 = 837 × (100 − 1) = 83,700 − 837 = **82,863** (distributive).
- 1,052 × 17 + 1,052 × 3 = 1,052 × (17 + 3) = 1,052 × 20 = **21,040**.

**Example 1.20 — Proving closure fails.** Show subtraction is not closed on whole numbers.

- Assume 4 − 9 is a whole number
- Check: there is no whole number n with 9 + n = 4
- Conclusion: the whole numbers are not closed under subtraction (this motivates negative integers, Chapter 7).

### Patterns in whole numbers
Pictures often reveal why a pattern holds.

![Triangular and square numbers](assets/ch001-figurate.svg)

- **Square numbers** (1, 4, 9, 16, …) come from an n × n array of dots.
- **Sum of the first n odd numbers = n²**: 1 + 3 = 4, 1 + 3 + 5 = 9, 1 + 3 + 5 + 7 = 16. (Each new odd number is an L-shaped border that grows the square.) So 1 + 3 + 5 + … + 99 = 50² = **2,500**.
- **Triangular numbers** 1, 3, 6, 10, … equal 1 + 2 + … + n = n(n + 1)/2. Gauss's trick: 1 + 2 + … + 100 = 100 × 101 ÷ 2 = **5,050**.
- **Repunit squares:** 11 × 11 = 121, 111 × 111 = 12,321, 1,111 × 1,111 = 1,234,321.

---

## 1.6 Factors, Multiples and Divisibility

A **factor** of n is a whole number that divides n with no remainder. Factors come in pairs.

**Example 1.21.** Factors of 36:
1×36, 2×18, 3×12, 4×9, 6×6 → **1, 2, 3, 4, 6, 9, 12, 18, 36**.
Only test numbers up to √36 = 6.

![Factor rainbow](assets/ch001-factor-rainbow.svg)

A **multiple** of n is the product of n and a whole number: multiples of 7 are 7, 14, 21, 28, …

**Properties of factors and multiples**
1. 1 is a factor of every number; every number is a factor of itself.
2. Every factor of a number is **≤** the number, so a number has **finitely many** factors.
3. Every multiple of a number is **≥** the number, so there are **infinitely many** multiples.
4. Every number is a multiple of each of its factors.
5. If a number divides two numbers, it divides their **sum and difference**. *Proof:* if x = a·m and y = a·n then x + y = a(m + n) and x − y = a(m − n). ∎ 
   Example: 7 divides 56 and 35, so 7 divides 91 and 21.

### Divisibility Rules
| Divisible by | Test | Example |
|---|---|---|
| 2 | last digit 0,2,4,6,8 | 3,716 ✓ |
| 3 | digit sum divisible by 3 | 4,521 → 12 ✓ |
| 4 | last two digits divisible by 4 | 5,324 → 24 ✓ |
| 5 | last digit 0 or 5 | 7,260 ✓ |
| 6 | divisible by 2 and 3 | 1,248 ✓ |
| 7 | (number without last digit) − 2 × (last digit) is divisible by 7 | 343 → 34 − 6 = 28 ✓ |
| 8 | last three digits divisible by 8 | 9,136 → 136 ✓ |
| 9 | digit sum divisible by 9 | 7,254 → 18 ✓ |
| 10 | last digit 0 | 830 ✓ |
| 11 | alternating digit sum divisible by 11 | 2,717 → 7−1+7−2 = 11 ✓ |

### Why the tests work (proofs)
**Tests for 2, 5, 10.** Write N = 10m + d, where d is the last digit. Since 10m is divisible by 2, 5 and 10, N is divisible by 2 (or 5, or 10) exactly when d is. ∎

**Tests for 4 and 8.** 100 = 4 × 25 and 1000 = 8 × 125. So everything except the last two (or three) digits is a multiple of 100 (or 1000), hence divisible by 4 (or 8). Only the last two (three) digits matter. ∎

**Tests for 3 and 9.** Take a 3-digit number with digits a, b, c: N = 100a + 10b + c = (99a + 9b) + (a + b + c). The bracket 99a + 9b = 9(11a + b) is a multiple of 9 (and of 3). So N and its digit sum a + b + c leave the **same remainder** when divided by 9 (or by 3). In general 10, 100, 1000, … are each 1 more than 9, 99, 999, …, which are multiples of 9, so each place contributes its digit plus a multiple of 9. ∎

**Test for 11.** 10 = 11 − 1 and 100 = 99 + 1, so for 3 digits N = 100a + 10b + c = 11(9a + b) + (a − b + c). Hence N is divisible by 11 exactly when a − b + c (the alternating sum) is divisible by 11. (The same alternation continues for more digits because 10ᵏ leaves remainder 1 for even k and −1 for odd k.) ∎

**Test for 7.** Write N = 10m + d. Then N − 21d = 10m − 20d = 10(m − 2d). Because 21d is a multiple of 7, and 10 has no factor of 7, 7 | N ⇔ 7 | (m − 2d). ∎

**Test for 6 and combined tests.** If a number is divisible by two **co-prime** numbers, it is divisible by their product: divisible by 2 and 3 ⇒ divisible by 6. This fails when the numbers share a factor: 12 is divisible by 4 and by 6, but not by 4 × 6 = 24.

**Example 1.22.** Is 3,168 divisible by 11? Alternating sum from the right: 8 − 6 + 1 − 3 = 0 → yes (3,168 = 11 × 288).

**Example 1.23 (finding a missing digit).** For which digit A is 3,4A2 divisible by 9?

- Digit sum: 3 + 4 + A + 2 = 9 + A
- This must be a multiple of 9, so **A = 0 or 9**

**Example 1.24 (a surprising divisor).** Any six-digit number made by repeating a three-digit block (e.g., 247,247) equals block × 1,001 and 1,001 = 7 × 11 × 13.

- Conclusion: **every** such number is divisible by 7, 11 and 13
- Check: 247,247 = 247 × 1,001 = 7 × 35,321.

---

## 1.7 Primes, Composites and Special Numbers

- **Prime:** exactly two factors, 1 and itself (2, 3, 5, 7, 11, 13, …).
- **Composite:** more than two factors (4, 6, 8, 9, …).
- **1 is neither.** (If 1 counted as prime, factorization would not be unique: 6 = 2 × 3 = 1 × 2 × 3 = …) **2 is the only even prime.**

### Sieve of Eratosthenes
To find all primes up to 100: write 1 to 100 in a grid; cross out 1; keep 2 and strike all its other multiples; keep 3 and strike its multiples; keep 5, then 7, striking multiples. Every number left is prime. **Why stop at 7?** If a composite number n ≤ 100 had no prime factor ≤ 7, all its prime factors would be ≥ 11, so n ≥ 11 × 11 = 121 > 100. Hence every composite up to 100 is struck out by 2, 3, 5 or 7. There are **25 primes below 100**.

![Sieve of Eratosthenes to 100](assets/ch001-sieve-100.svg)

Primes up to 50: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47.

![Primes grid](assets/ch001-primes.svg)

**Testing whether n is prime:** try dividing by the primes up to √n. If none divides, n is prime. **Example 1.25:** 391: √391 ≈ 19.8; try 2, 3, 5, 7, 11, 13, 17 → 391 ÷ 17 = 23, so 391 = 17 × 23 is **composite**.

### Twin primes, co-primes and perfect numbers
**Twin primes** are two primes that differ by 2: (3, 5), (5, 7), (11, 13), (17, 19), (29, 31), (41, 43), (59, 61), (71, 73). (The only prime *triplet* of the form p, p+2, p+4 is 3, 5, 7: among any three numbers p, p + 2, p + 4 one is a multiple of 3.)

**Co-primes** (relatively prime) are two numbers whose only common factor is 1. They need not be prime themselves: 4 and 9 are co-prime, 15 and 16 are co-prime. Two consecutive numbers are always co-prime: a common factor of n and n + 1 would divide their difference 1. Two different primes are always co-prime.

**Perfect numbers.** A number is **perfect** if it equals the sum of its factors other than itself.
- 6: 1 + 2 + 3 = 6 ✓.
- 28: 1 + 2 + 4 + 7 + 14 = 28 ✓. Next: 496 and 8,128.
- 12 is *abundant* (1 + 2 + 3 + 4 + 6 = 16 > 12); 15 is *deficient* (1 + 3 + 5 = 9 < 15).
Euclid showed that if 2ᵖ − 1 is prime then 2ᵖ⁻¹(2ᵖ − 1) is perfect: p = 2 → 2 × 3 = 6; p = 3 → 4 × 7 = 28; p = 5 → 16 × 31 = 496; p = 7 → 64 × 127 = 8,128.

**Goldbach's idea (unproved!).** Every even number greater than 2 appears to be a sum of two primes: 28 = 11 + 17, 40 = 17 + 23. Nobody has proved it.

### Prime Factorization
Every composite number can be written as a product of primes in exactly one way (apart from order) — the **Fundamental Theorem of Arithmetic**.

**Example 1.26 (factor tree).** 180 → 18 × 10 → (2×9) × (2×5) → 2 × 3 × 3 × 2 × 5.
**180 = 2² × 3² × 5.**

![Factor tree](assets/ch001-factor-tree.svg)

**Example 1.27 (repeated division).** 252: ÷2 = 126, ÷2 = 63, ÷3 = 21, ÷3 = 7 → **252 = 2² × 3² × 7**.

**Counting factors.** If n = p^a × q^b × r^c, the number of factors is **(a+1)(b+1)(c+1)**, because a factor chooses an exponent for each prime from 0 up to its power. For 360 = 2³ × 3² × 5: (3+1)(2+1)(1+1) = **24** factors.

**Perfect squares.** A number is a perfect square exactly when every prime appears to an even power. 180 = 2² × 3² × 5 has the 5 alone, so multiply by 5: 180 × 5 = 900 = 30².

---

## 1.8 Greatest Common Factor (GCF / HCF)

The **GCF** of two numbers is the largest factor they share. (also called **HCF**, highest common factor.)

**Method 1: List factors.** 24 → 1,2,3,4,6,8,12,24. 36 → 1,2,3,4,6,9,12,18,36. Common: 1,2,3,4,6,12 → **GCF = 12**.

**Method 2: Prime factorization.** Multiply the *common primes, each to the lowest power*.
- 24 = 2³ × 3, 36 = 2² × 3² → GCF = 2² × 3 = **12**.

**Method 3: Euclid's division method (efficient for large numbers).** Use the division lemma a = bq + r repeatedly; the last non-zero divisor is the GCF.

GCF(84, 60): 84 = 1×60 + 24; 60 = 2×24 + 12; 24 = 2×12 + 0 → **GCF = 12**.

![Euclid's method as tiling a rectangle](assets/ch001-euclid-tiling.svg)

**Picture:** an 84 × 60 rectangle. Cut off the largest square (60 × 60); a 24 × 60 strip remains. Cut off squares 24 × 24 (twice); a 24 × 12 strip remains, which is tiled exactly by two 12 × 12 squares. So 12 is the side of the largest square tile that exactly covers the rectangle — the GCF.

**Why Euclid's method works.** Claim: if a = bq + r, then GCF(a, b) = GCF(b, r).
- Any common factor d of a and b divides r = a − bq (by the sum/difference property), so d is a common factor of b and r.
- Any common factor d of b and r divides a = bq + r, so d is a common factor of a and b.
Both pairs have exactly the same common factors, so the same greatest one. Each step makes the remainder smaller, so the process ends when the remainder is 0, at which point GCF(b, 0) = b. ∎

**Example 1.28.** GCF(455, 42): 455 = 10×42 + 35; 42 = 1×35 + 7; 35 = 5×7 + 0 → **7**.

**Example 1.29 (large numbers).** GCF(4,052, 12,576):

- 12,576 = 3×4,052 + 420
- 4,052 = 9×420 + 272
- 420 = 1×272 + 148
- 272 = 1×148 + 124
- 148 = 1×124 + 24
- 124 = 5×24 + 4
- 24 = 6×4 + 0 → **4**

**Three numbers.** GCF(24, 36, 60) = GCF(GCF(24, 36), 60) = GCF(12, 60) = **12**.

**Example 1.30 (application).** A florist has 48 roses and 72 tulips and wants identical bouquets with nothing left over. Largest number of bouquets?

- Find the GCF: GCF(48, 72) = 24 → **24 bouquets**
- Each bouquet has 2 roses and 3 tulips.

### Distributive Property with the GCF (6.NS.B.4)
Factor out the GCF: **36 + 48 = 12(3 + 4)** = 12 × 7 = 84.
General rule: **a·b + a·c = a(b + c)**.

**Example 1.31.** Write 45 + 60 as a multiple of a sum: GCF = 15 → 15(3 + 4).

![Venn diagram of GCF and LCM](assets/ch001-venn-gcf-lcm.svg)

---

## 1.9 Least Common Multiple (LCM)

The **LCM** of two numbers is the smallest positive multiple they share.

**Method 1: List multiples.** 6: 6, 12, 18, 24, 30… 8: 8, 16, 24, … → **LCM = 24**.

**Method 2: Prime factorization.** Multiply *all primes, each to the highest power*.
- 12 = 2² × 3; 18 = 2 × 3² → LCM = 2² × 3² = **36**.

**Method 3: Common division.** Divide all numbers by a common prime that divides at least one of them, carrying down the numbers not divisible; stop when all are 1. For 12, 18, 30:
```
2 | 12  18  30
3 |  6   9  15
  |  2   3   5
```
Divide by 2 (all three divisible), then by 3 (all three divisible). The remaining 2, 3, 5 have no common prime factor, so stop. LCM = 2 × 3 × 2 × 3 × 5 = **180** (the product of the divisors and the last row).

**Useful identity:** GCF(a, b) × LCM(a, b) = a × b. (12 × 18 = 216 = 6 × 36 ✓)

*Proof.* Compare prime exponents. For each prime p, suppose p has exponent x in a and y in b. The GCF takes min(x, y); the LCM takes max(x, y). Since min(x, y) + max(x, y) = x + y, the product GCF × LCM has the same exponent of p as a × b, for every prime. ∎ 
(Caution: this identity is for **two** numbers; for three it does not hold.) If a and b are co-prime, GCF = 1 and so LCM = a × b.

**Example 1.32 (application).** Bus A leaves every 12 minutes, bus B every 20 minutes. Both leave at 8:00. Next time together: LCM(12, 20) = 60 → **9:00**.

![Bus timeline](assets/ch001-timeline-lcm.svg)

**Example 1.33 (three numbers).** LCM(4, 6, 10): 4 = 2², 6 = 2×3, 10 = 2×5 → 2² × 3 × 5 = **60**.

**GCF or LCM? — a decision guide**
| Clue words | Use |
|---|---|
| "split into equal groups," "largest size," "greatest number of," "cut into equal pieces" | **GCF** |
| "again at the same time," "smallest number divisible by," "repeat together" | **LCM** |

---

## 1.10 GCF/LCM Word Problems — Patterns

**Pattern A — greatest number that divides given numbers leaving given remainders.**
**Example 1.34.** Find the greatest number that divides 615 and 963 leaving remainder 6 each time.
Subtract the remainder: 609 and 957 must be exactly divisible. Required number = GCF(609, 957). 957 = 1×609 + 348; 609 = 1×348 + 261; 348 = 1×261 + 87; 261 = 3×87 → **87**. (It exceeds 6, as a divisor must exceed its remainder.)

**Example 1.35 (different remainders).** Greatest number dividing 285 and 1,249 leaving remainders 9 and 7: GCF(285 − 9, 1,249 − 7) = GCF(276, 1,242) = **138**.

**Pattern B — smallest number leaving given remainders.**
**Example 1.36.** Smallest number that leaves remainder 5 when divided by 12, 16 and 18: LCM(12, 16, 18) = 144, so the number is 144 + 5 = **149**.
If the *shortfall* is constant (a number leaves 8 when divided by 12 and 11 when divided by 15; each time 4 short): LCM(12, 15) − 4 = 60 − 4 = **56**.

**Pattern C — tiles (largest square tile).**
**Example 1.37.** A floor 8 m 50 cm by 6 m 75 cm is to be covered with the largest square tiles.

- Convert to cm: 850 and 675
- Find the GCF: GCF(850, 675) = 25 cm
- Count tiles: (850 ÷ 25) × (675 ÷ 25) = 34 × 27 = **918 tiles**

**Pattern D — smallest 4-digit (or largest) multiple.**
**Example 1.38.** Smallest 4-digit number divisible by 15, 24 and 36: LCM = 360; multiples 360, 720, 1,080 → **1,080**.
Largest 4-digit number divisible by 12, 18 and 21: LCM = 252; 9,999 ÷ 252 = 39 remainder 171, so 252 × 39 = **9,828**.

**Pattern E — repeated events.**
**Example 1.39.** Traffic lights change after 48 s, 72 s and 108 s. If they change together at 7:00:00, when next? LCM(48, 72, 108) = 432 s = 7 min 12 s → **7:07:12**.

---

## Common Mistakes
1. Treating 1 as prime.
2. Confusing GCF with LCM — remember GCF ≤ smaller number; LCM ≥ larger number.
3. Forgetting a zero placeholder in the second row of long multiplication.
4. Applying operations left-to-right instead of by the order of operations.
5. Ignoring the context of a remainder (rounding up vs. down).
6. Misplacing commas: writing 52,34,7189 or using Indian commas in international contexts. Always count from the right.
7. Writing IIII, VX, IC or VL in Roman numerals (illegal), or writing 49 as IL.
8. Believing that "divisible by 4 and 6 ⇒ divisible by 24". The combination rule needs **co-prime** divisors.
9. Dividing by zero, or claiming 0 ÷ 0 = 1.
10. In the Euclid method, stopping when the *remainder* is 0 and reporting it; the GCF is the **last non-zero** divisor.

---

## Practice Sets

### Level A — Skills
1. Write 3,070,508 in words (international) and expanded form; rewrite it with Indian commas and read it.
2. Insert commas in both systems: (a) 85342107 (b) 1000000000. How many crores is 1 billion?
3. Convert: (a) 7 lakh = ? thousand (b) 3 crore = ? million (c) 25 lakh = ? million.
4. Using each of the digits 3, 0, 8, 5, 1, 9 once, form the greatest and the smallest 6-digit numbers.
5. Write the successor of 99,999 and the predecessor of 1,00,000. How many whole numbers lie between 3,999 and 4,100?
6. Round 94,651 to the nearest thousand and nearest hundred.
7. Estimate by rounding to leading digits, then find the exact value: (a) 7,892 + 5,108 (b) 9,87,654 − 3,12,345 (c) 78 × 94.
8. Write in Roman numerals: 49, 94, 444, 1994, 2026. Write in Hindu–Arabic: XLVII, CMXCIX, MMDCCXIV.
9. Which of these are *not* valid Roman numerals, and why: IC, VX, XXXX, IIX, LC, VIV?
10. Evaluate: (a) 100 − {20 + [30 − (5 + 5)]} (b) 15 − [24 ÷ (8 − 2) + 3 × 2] (c) 7 × {12 − (3 + 4)} + 2³.
11. Compute: (a) 58,406 + 9,795 (b) 70,003 − 28,964 (c) 427 × 38 (d) 5,292 ÷ 18.
12. Use properties to compute quickly: (a) 25 × 37 × 4 (b) 837 × 99 (c) 8 × 1,769 × 125 (d) 1,052 × 17 + 1,052 × 3.
13. List all factors of 48 and of 100.
14. Test 7,920 for divisibility by 2, 3, 4, 5, 6, 8, 9, 10 and 11. Also state whether 3,168 is divisible by 2, 3, 4, 6, 8, 9, 11.
15. Find the digit A so that (a) 3,4A2 is divisible by 9; (b) 82A6 is divisible by 11.
16. Find the prime factorization of 210, 360, 504 and 1,155.
17. List the primes between 90 and 110. Which are twin primes?
18. Find GCF and LCM: (a) 18, 27 (b) 40, 56 (c) 15, 20, 30.
19. Use Euclid's division method: (a) GCF(455, 42) (b) GCF(867, 255).
20. Which pairs are co-prime? (21, 22), (14, 35), (17, 51), (18, 35), (8, 15).
21. Verify that 28 and 496 are perfect numbers. Classify 12 and 15 as abundant or deficient.

### Level B — Applications
22. A school has 126 boys and 108 girls. Teams must be single-gender and equal in size. Largest possible team size? How many teams?
23. Two lighthouses flash every 15 s and 24 s. They flash together at midnight. When next?
24. A store packs 8 markers per box. How many boxes for 1,000 markers? How many are left over?
25. Find the smallest number that leaves remainder 1 when divided by 4, 5 and 6.
26. Find the greatest number that divides 615 and 963, leaving remainder 6 in each case.
27. Find the greatest number that divides 285 and 1,249, leaving remainders 9 and 7 respectively.
28. A room is 8 m 50 cm long and 6 m 75 cm wide. Find the side of the largest square tile that covers it exactly, and the number of tiles.
29. Three traffic lights change every 48 s, 72 s and 108 s and change together at 8:00:00. When do they next change together?
30. Find the smallest 4-digit number divisible by 15, 24 and 36, and the largest 4-digit number divisible by 12, 18 and 21.
31. A number leaves remainder 8 when divided by 12 and remainder 11 when divided by 15. Find the smallest such number.
32. Write 54 + 72 using the Distributive Property with the GCF.
33. The population of a town is 7,45,328. Round it to the nearest ten thousand and to the nearest lakh. Write it in words.
34. In how many different ways can 36 chairs be arranged in equal rows (rows × chairs per row, counting 4 × 9 and 9 × 4 as different)?
35. Is 391 prime? Show your test.

### Level C — Challenge / HOTS
36. Prove: the product of two consecutive whole numbers is always even.
37. The GCF of two numbers is 9 and their LCM is 180. One number is 36. Find the other.
38. How many factors does 360 have? (Hint: use exponents of its prime factorization.)
39. Find all pairs of numbers whose GCF is 6 and LCM is 72.
40. Prove the divisibility test for 3 for a 4-digit number with digits a, b, c, d.
41. Prove that the sum of any three consecutive whole numbers is divisible by 3, and the product of any three consecutive whole numbers is divisible by 6.
42. Show that any two consecutive numbers are co-prime. Is the converse (co-prime numbers are consecutive) true?
43. Use Euclid's division lemma to show that the square of any whole number leaves remainder 0 or 1 when divided by 3.
44. Prove GCF(a, b) × LCM(a, b) = a × b for a = 2³·3·5 and b = 2²·3²·7 by finding each side.
45. Explain why testing divisibility by the primes 2, 3, 5, 7 is enough to find all primes below 100. Which primes must you test to decide whether 1,009 is prime? Is it?
46. Find the smallest number by which 180 must be multiplied, and the smallest by which 1,008 must be multiplied, so that each product is a perfect square.
47. Show that 1 + 3 + 5 + … + (2n − 1) = n² using a dot picture, and use it to find the sum of the first 50 odd numbers.
48. A six-digit number is formed by writing a three-digit number twice (e.g., 358,358). Prove that it is divisible by 7, 11 and 13.

---

## Chapter Summary
- Place value gives each digit its worth; compare from the left. The Indian system groups 3, then 2, 2, …; the international system groups in threes. 1 million = 10 lakh, 1 crore = 10 million, 1 billion = 100 crore.
- Round to the nearest place using the next digit; estimate to check answers.
- Roman numerals: I V X L C D M; repeat I, X, C, M up to three times; subtract only I, X, C from the next two larger symbols; no zero, no place value.
- Brackets are done innermost first; then exponents, × ÷, + −.
- Whole numbers are closed under + and ×, both commutative and associative, × distributes over +; division by 0 is undefined.
- Factors divide; multiples are produced. Primes have exactly two factors; 1 is neither prime nor composite. Co-prime numbers share only the factor 1.
- Divisibility tests come from 10 = 9 + 1, 100 = 4 × 25, 1000 = 8 × 125, 10 = 11 − 1.
- Prime factorization is unique. GCF = common primes, lowest powers. LCM = all primes, highest powers.
- Euclid: a = bq + r ⇒ GCF(a, b) = GCF(b, r). GCF(a,b) × LCM(a,b) = a × b.
- a·b + a·c = a(b + c).

---

## Answer Key
1. Three million, seventy thousand, five hundred eight; 3,000,000 + 70,000 + 500 + 8. Indian: 30,70,508 = thirty lakh seventy thousand five hundred eight.
2. (a) 85,342,107 and 8,53,42,107 (b) 1,000,000,000 and 100,00,00,000. 1 billion = 100 crore.
3. (a) 700 thousand (b) 30 million (c) 2.5 million.
4. Greatest 985,310; smallest 103,589 (0 cannot lead).
5. Successor of 99,999 is 1,00,000; predecessor of 1,00,000 is 99,999. Between 3,999 and 4,100: 4,100 − 3,999 − 1 = 100 numbers.
6. 95,000; 94,700.
7. (a) ≈ 8,000 + 5,000 = 13,000; exact 13,000. (b) ≈ 10,00,000 − 3,00,000 = 7,00,000; exact 6,75,309. (c) ≈ 80 × 90 = 7,200; exact 7,332.
8. XLIX, XCIV, CDXLIV, MCMXCIV, MMXXVI; 47, 999, 2,714.
9. All six are invalid: IC (I may only precede V or X; 99 is XCIX), VX (V is never subtracted; 5 is V), XXXX (no symbol is repeated four times; 40 is XL), IIX (only one smaller symbol may be subtracted; 8 is VIII), LC (L is never subtracted; 50 before C is not allowed, 150 would be CL), VIV (V is not subtracted; 9 is IX).
10. (a) 60 (b) 5 (c) 7 × {12 − 7} + 8 = 35 + 8 = 43.
11. (a) 68,201 (b) 41,039 (c) 16,226 (d) 294.
12. (a) 3,700 (b) 82,863 (c) 1,769,000 (d) 21,040.
13. 48: 1,2,3,4,6,8,12,16,24,48. 100: 1,2,4,5,10,20,25,50,100.
14. 7,920 is divisible by all of 2, 3, 4, 5, 6, 8, 9, 10, 11 (7,920 = 2⁴ × 3² × 5 × 11; alternating sum 0 − 2 + 9 − 7 = 0).
   - 3,168: by 2 ✓, 3 ✓ (digit sum 18), 4 ✓ (68), 6 ✓, 8 ✓ (168), 9 ✓, 11 ✓ (8−6+1−3=0).
15. (a) digit sum 9 + A → A = 0 or 9 (b) alternating sum from right: 6 − A + 2 − 8 = −A → A = 0 (8,206 = 11 × 746).
16. 210 = 2×3×5×7; 360 = 2³×3²×5; 504 = 2³×3²×7; 1,155 = 3×5×7×11.
17. 97, 101, 103, 107, 109. Twin pairs: (101, 103) and (107, 109).
18. (a) GCF 9, LCM 54 (b) GCF 8, LCM 280 (c) GCF 5, LCM 60.
19. (a) 455 = 10×42 + 35; 42 = 35 + 7; 35 = 5×7 → 7. (b) 867 = 3×255 + 102; 255 = 2×102 + 51; 102 = 2×51 → 51.
20. Co-prime: (21, 22), (18, 35), (8, 15). Not co-prime: (14, 35) share 7; (17, 51) share 17.
21. 28: 1+2+4+7+14 = 28; 496: 1+2+4+8+16+31+62+124+248 = 496. 12 is abundant (sum of proper factors 16 > 12); 15 is deficient (9 < 15).
22. GCF(126,108) = 18 → teams of 18; 7 boys' teams + 6 girls' teams = 13 teams.
23. LCM(15,24) = 120 s = 2 minutes after midnight.
24. 125 boxes exactly (no leftover).
25. LCM(4,5,6) = 60 → 61.
26. GCF(609, 957) = 87.
27. GCF(276, 1,242) = 138.
28. GCF(850, 675) = 25 cm; tiles = 34 × 27 = 918.
29. LCM = 432 s = 7 min 12 s → 8:07:12.
30. 1,080 and 9,828.
31. The number is always 4 short of a multiple of both: LCM(12, 15) − 4 = 56. Check: 56 = 4×12 + 8 = 3×15 + 11.
32. GCF 18 → 18(3 + 4) = 126.
33. 7,50,000 (ten thousand), 7,00,000 (lakh); seven lakh forty-five thousand three hundred twenty-eight.
34. Ordered factor pairs of 36: 1, 2, 3, 4, 6, 9, 12, 18, 36 → 9 ways (5 if 4×9 and 9×4 count as the same).
35. 391 = 17 × 23 → composite.
36. n(n + 1): one of n and n + 1 is even, so the product is even.
37. 9 × 180 = 1,620 = 36 × x → x = 45.
38. 360 = 2³×3²×5 → (3+1)(2+1)(1+1) = 24 factors.
39. Let the numbers be 6x and 6y with x, y co-prime and 6xy = 72, so xy = 12.
   - Co-prime pairs: (1, 12), (3, 4)
   - Pairs: (6, 72) and (18, 24) (and their reverses)
   - The pair (x, y) = (2, 6) is not allowed because 2 and 6 are not co-prime (their product 12 is right, but then the GCF would be 12, not 6).
40. N = 1000a + 100b + 10c + d = (999a + 99b + 9c) + (a + b + c + d); the bracket is 9(111a + 11b + c), a multiple of 3. So 3 | N ⇔ 3 | (a + b + c + d).
41. n + (n + 1) + (n + 2) = 3(n + 1). Product: among three consecutive numbers one is a multiple of 3 and at least one is even; as 2 and 3 are co-prime, the product is divisible by 6.
42. A common factor of n and n + 1 divides (n + 1) − n = 1, so GCF = 1. The converse is false: 4 and 9 are co-prime but not consecutive.
43. Write n = 3q, 3q + 1 or 3q + 2. Squares: 9q² = 3(3q²); 9q² + 6q + 1 = 3(3q² + 2q) + 1; 9q² + 12q + 4 = 3(3q² + 4q + 1) + 1. Remainder 0 or 1.
44. a = 2³·3·5 = 120, b = 2²·3²·7 = 252. GCF = 2²·3 = 12; LCM = 2³·3²·5·7 = 2,520. 12 × 2,520 = 30,240 = 120 × 252 ✓.
45. A composite n ≤ 100 has a prime factor ≤ √n ≤ 10, so primes 2, 3, 5, 7 suffice. For 1,009: √1,009 ≈ 31.8, test primes up to 31; none divides, so 1,009 is prime.
46. 180 = 2²·3²·5 → multiply by 5 (900 = 30²). 1,008 = 2⁴·3²·7 → multiply by 7 (7,056 = 84²).
47. The n-th odd number 2n − 1 is an L-shaped border of 2n − 1 dots added to an (n − 1) × (n − 1) square, making n × n. Sum of the first 50 odd numbers = 50² = 2,500.
48. A number abcabc = abc × 1,001 = abc × 7 × 11 × 13, so it is divisible by 7, 11 and 13 (358,358 = 358 × 1,001).
