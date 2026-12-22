# Chapter 27 — Exponents and Scientific Notation
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Write numbers in expanded form with powers of 10 and use the laws of exponents with rational (fraction) bases, including negative exponents.
- Convert between usual form and **standard form** (scientific notation), and compare very large and very small quantities.
- Evaluate expressions with whole-number, zero and negative integer exponents.
- Use the properties of integer exponents to write equivalent expressions.
- Explain *why* a⁰ = 1 and a⁻ⁿ = 1/aⁿ.
- Write very large and very small numbers in scientific notation, and convert back.
- Compare numbers by their orders of magnitude ("how many times as much").
- Add, subtract, multiply and divide numbers in scientific notation and choose sensible units.

## Vocabulary
**base**, **exponent**, **power**, **square**, **cube**, **zero exponent**, **negative exponent**, **reciprocal**, **scientific notation**, **coefficient**, **order of magnitude**, **standard form**, **equivalent expression**.

---

## 27.1 What an Exponent Means
An **exponent** tells how many times the **base** is used as a factor.

**aⁿ = a × a × … × a** (n factors of a)

**Example 27.1.** 2⁵ = 2 × 2 × 2 × 2 × 2 = 32. The base is 2 and the exponent is 5. Notice 2⁵ is **not** 2 × 5 = 10.

![Meaning of an exponent](assets/ch027-meaning.svg)

**Example 27.2 (signs and parentheses).**
- (−3)³ = (−3)(−3)(−3) = −27 (an odd number of negative factors gives a negative).
- (−3)⁴ = 81.
- −3⁴ = −(3⁴) = **−81**. The exponent applies only to the 3 because there are no parentheses around the −3.

**Example 27.3 (order of operations).** 5 + 2 × 3² = 5 + 2 × 9 = 5 + 18 = **23**. Exponents come before multiplication.

---

## 27.2 The Properties of Integer Exponents (8.EE.A.1)

**Why the product rule works.** 3² × 3⁴ = (3·3) × (3·3·3·3) = 3·3·3·3·3·3 = 3⁶. We just count factors: 2 + 4 = 6.

**Why the quotient rule works.** 5⁷ ÷ 5³ = (5·5·5·5·5·5·5)/(5·5·5) → three 5's cancel → 5⁴. We subtract: 7 − 3 = 4.

**Why the power-of-a-power rule works.** (2³)² = 2³ × 2³ = 2⁶. Two groups of three factors: 3 × 2 = 6.

**Why the power-of-a-product rule works.** (2·5)³ = (2·5)(2·5)(2·5) = 2·2·2 · 5·5·5 = 2³·5³.

![Laws of exponents](assets/ch027-laws.svg)

For nonzero a and b and integers m, n:

| Rule | Formula |
|---|---|
| Product | aᵐ · aⁿ = aᵐ⁺ⁿ |
| Quotient | aᵐ / aⁿ = aᵐ⁻ⁿ |
| Power of a power | (aᵐ)ⁿ = aᵐⁿ |
| Power of a product | (ab)ⁿ = aⁿbⁿ |
| Power of a quotient | (a/b)ⁿ = aⁿ/bⁿ |

**Important:** the product and quotient rules need the **same base**. 2³ × 3² cannot be combined into one power.

### Zero and negative exponents
Keep the quotient pattern going. Each time you go down one exponent you **divide by the base**:

2³ = 8, 2² = 4, 2¹ = 2, 2⁰ = **1**, 2⁻¹ = **1/2**, 2⁻² = **1/4**, 2⁻³ = **1/8**.

![Pattern for zero and negative exponents](assets/ch027-zero-negative.svg)

**Why it works (algebraically).** aⁿ/aⁿ = 1 (anything divided by itself), and the quotient rule gives aⁿ⁻ⁿ = a⁰. So **a⁰ = 1** (a ≠ 0). Similarly a⁰/aⁿ = 1/aⁿ, and the quotient rule gives a⁰⁻ⁿ = a⁻ⁿ. So **a⁻ⁿ = 1/aⁿ**. A negative exponent means "reciprocal", **not** a negative number.

**Example 27.4.** Simplify, writing answers with positive exponents.
(a) 7⁵ · 7³ = 7⁸.
(b) 9⁸ ÷ 9⁵ = 9³ = 729.
(c) (2⁴)³ = 2¹².
(d) 3⁻² · 3⁶ = 3⁴ = 81.
(e) 4⁻² = 1/4² = **1/16**.
(f) (1/2)⁻³ = 2³ = **8** (flip the fraction).

**Example 27.5 (with variables).** Simplify (2x³y)² · x⁻⁴.
Step 1: (2x³y)² = 2² · (x³)² · y² = 4x⁶y².
Step 2: multiply by x⁻⁴ → 4x⁶⁻⁴y² = **4x²y²**.

**Example 27.6 (a mixed expression).** (5⁻²·5⁷)/5³ = 5⁵/5³ = 5² = **25**.

**Common Mistake:** (a + b)² is **not** a² + b². The power-of-a-product rule works only for multiplication.

---

## 27.3 Powers of Ten
Our place-value system is built on powers of ten:

10⁶ = 1,000,000; 10³ = 1,000; 10⁰ = 1; 10⁻³ = 0.001; 10⁻⁶ = 0.000001.

Multiplying by 10ⁿ moves the decimal point n places **right**; multiplying by 10⁻ⁿ moves it n places **left**.

![Powers of ten](assets/ch027-powers-ten.svg)

---

## 27.4 Scientific Notation (8.EE.A.3)
Scientists use very large and very small numbers. **Scientific notation** writes a number as

**a × 10ⁿ**, where **1 ≤ a < 10** and n is an integer.

**Example 27.7 (large number).** 45,000,000: move the decimal point left until one nonzero digit is in front. That is 7 places, so **4.5 × 10⁷**.

**Example 27.8 (small number).** 0.0000072: move the decimal point right 6 places to get 7.2, so **7.2 × 10⁻⁶**.

![Decimal point movement](assets/ch027-sci-notation.svg)

**Rule of thumb:** a number ≥ 10 has a positive exponent; a number between 0 and 1 has a negative exponent; the exponent counts the places the decimal moved.

**Example 27.9 (fixing a number not in proper form).** 12.5 × 10⁵ → 12.5 = 1.25 × 10¹, so 12.5 × 10⁵ = 1.25 × 10⁶. Likewise 0.34 × 10⁻² = 3.4 × 10⁻¹ × 10⁻² = **3.4 × 10⁻³**.

**Example 27.10 (to standard form).** 3.07 × 10⁻³ = 0.00307. And 5.6 × 10⁴ = 56,000.

### Orders of magnitude
The exponent of ten tells the **order of magnitude**. A number with 10⁸ is about 10 times a number with 10⁷.

![Orders of magnitude](assets/ch027-orders.svg)

**Example 27.11 (how many times as much?).** The Sun's diameter is about 1.39 × 10⁶ km and Earth's about 1.28 × 10⁴ km.
(1.39 × 10⁶)/(1.28 × 10⁴) = (1.39/1.28) × 10² ≈ 1.09 × 10² ≈ **109 times**.

---

## 27.5 Operations with Scientific Notation (8.EE.A.4)

**Multiplying:** multiply the coefficients and **add** the exponents.
**Example 27.12.** (3 × 10⁴)(2 × 10⁵) = 6 × 10⁹.
**Example 27.13.** (4 × 10⁻³)(5 × 10⁷) = 20 × 10⁴ = **2 × 10⁵** (fix the form: 20 = 2 × 10¹).

**Dividing:** divide the coefficients and **subtract** the exponents.
**Example 27.14.** (9 × 10⁻⁴) ÷ (3 × 10⁻⁹) = 3 × 10⁻⁴⁻⁽⁻⁹⁾ = **3 × 10⁵**.

**Adding or subtracting:** first give both numbers the **same power of ten**.
**Example 27.15.** 3.2 × 10⁵ + 4.5 × 10⁴ = 3.2 × 10⁵ + 0.45 × 10⁵ = 3.65 × 10⁵.

**Example 27.16 (application).** Light travels 3 × 10⁸ m/s. The Sun is 1.5 × 10¹¹ m from Earth. Time = distance ÷ speed = (1.5 × 10¹¹)/(3 × 10⁸) = 0.5 × 10³ = 5 × 10² = **500 seconds** ≈ 8.3 minutes.

**Choosing units:** use a unit that matches the size. The width of a hair, about 10⁻⁴ m, is better described in micrometers (10⁻⁶ m): 100 µm. The distance to the Sun is better in kilometers or astronomical units than in millimeters.

---

## 27.6 Exponents with Fraction Bases and Negative Exponents
### Expanded form with powers of 10
Place value is a list of powers of ten, so any number can be written in **expanded form**:

47,561 = 4 × 10⁴ + 7 × 10³ + 5 × 10² + 6 × 10¹ + 1 × 10⁰.

![Expanded form of 47,561](assets/ch027-expanded.svg)

Decimals continue the pattern to the right with negative exponents: 3,205.04 = 3 × 10³ + 2 × 10² + 0 × 10¹ + 5 × 10⁰ + 0 × 10⁻¹ + 4 × 10⁻².

### The reciprocal rule
Since a⁻ⁿ = 1/aⁿ, **a⁻ⁿ is the multiplicative inverse (reciprocal) of aⁿ**: aⁿ × a⁻ⁿ = aⁿ⁻ⁿ = a⁰ = 1. For a fraction base,

**(a/b)⁻ⁿ = (b/a)ⁿ**  (a, b ≠ 0).

**Why:** (a/b)⁻ⁿ = 1/(a/b)ⁿ = 1/(aⁿ/bⁿ) = bⁿ/aⁿ = (b/a)ⁿ.

**Example 27.17.** Evaluate each.

- (a) (2/3)⁻² = (3/2)² = **9/4**.
- (b) (−2)⁻³ = 1/(−2)³ = **−1/8**.
- (c) (1/3)⁻¹ = **3**.
- (d) 10⁻² = 1/100 = 0.01.

**Example 27.18 (sum of reciprocals).** Evaluate (3⁻¹ + 4⁻¹)⁻¹. First 3⁻¹ + 4⁻¹ = 1/3 + 1/4 = 7/12, then (7/12)⁻¹ = **12/7**. Warning: (3⁻¹ + 4⁻¹)⁻¹ is **not** 3 + 4 (you cannot apply the exponent to each term of a sum).

**Example 27.19 (a ratio of reciprocals).** (5⁻¹ ÷ 6⁻¹)³ = ((1/5)/(1/6))³ = (6/5)³ = **216/125**.

### All the laws together (rational bases)
For nonzero rational a and b and integers m, n:

1. aᵐ × aⁿ = aᵐ⁺ⁿ
2. aᵐ ÷ aⁿ = aᵐ⁻ⁿ
3. (aᵐ)ⁿ = aᵐⁿ
4. aᵐ × bᵐ = (ab)ᵐ
5. aᵐ ÷ bᵐ = (a/b)ᵐ
6. a⁰ = 1 and a⁻ⁿ = 1/aⁿ

**Proof that the product law holds for negative exponents.** Take m positive and n = −k with k positive: aᵐ × a⁻ᵏ = aᵐ/aᵏ = aᵐ⁻ᵏ (cancelling common factors, or using law 2) = aᵐ⁺⁽⁻ᵏ⁾ ✓. The other sign cases follow in the same way, so one rule works for all integers.

**Example 27.20 (finding an unknown exponent).** Find x if (5/3)⁻⁴ × (5/3)⁻⁵ = (5/3)³ˣ.

- Add exponents on the left: (5/3)⁻⁹ = (5/3)³ˣ.
- Equal nonzero bases (not 1) have equal exponents: 3x = −9, so **x = −3**.

**Example 27.21.** Find m if (−3)ᵐ⁺¹ × (−3)⁵ = (−3)⁷. m + 1 + 5 = 7, so **m = 1**.

**Example 27.22 (simplifying a quotient).** Simplify (8⁻¹ × 5³)/2⁻⁴. Write 8⁻¹ = 1/8, so numerator = 125/8. Dividing by 2⁻⁴ = 1/16 is multiplying by 16: (125/8) × 16 = **250**.

**Example 27.23 (with a variable).** Simplify 25t⁻⁴/(5⁻³ × 10 × t⁻⁸).

- Numbers: 25/(5⁻³ × 10) = 25 × 125/10 = 312.5. Powers of t: t⁻⁴/t⁻⁸ = t⁴.
- The answer is **312.5t⁴ = 625t⁴/2**.

**Example 27.24 (a pattern in 2ⁿ).** Show that 2ⁿ + 2ⁿ = 2ⁿ⁺¹. Left side = 2 × 2ⁿ = 2¹ × 2ⁿ = 2ⁿ⁺¹ ✓. Similarly (3ⁿ⁺¹ − 3ⁿ)/(2 · 3ⁿ) = 3ⁿ(3 − 1)/(2 · 3ⁿ) = **1**.

### Standard form and "usual form"
Indian books call scientific notation **standard form** and the ordinary numeral the **usual form**. Large numbers there are often named in lakhs and crores (1 lakh = 10⁵ = 100,000; 1 crore = 10⁷ = 10,000,000): 3.5 crore = 3.5 × 10⁷ = 35,000,000.

**Example 27.25.** Convert each.

- (a) 0.000000564 = 5.64 × 10⁻⁷.
- (b) 6,020,000,000,000,000 = 6.02 × 10¹⁵.
- (c) 0.0000000000085 = 8.5 × 10⁻¹².
- Usual form: 3.02 × 10⁻⁶ = 0.00000302; 1.0001 × 10⁹ = 1,000,100,000.

**Example 27.26 (adding with different exponents).** The mass of Earth is 5.97 × 10²⁴ kg and the Moon's mass is 7.35 × 10²² kg.

- Write 7.35 × 10²² = 0.0735 × 10²⁴.
- Total = (5.97 + 0.0735) × 10²⁴ = **6.0435 × 10²⁴ kg**.
- Ratio Earth : Moon = (5.97/7.35) × 10² ≈ **81.2** (Earth is about 81 times as massive).

**Example 27.27 (repeated doubling).** Fold a paper 0.1 mm thick in half repeatedly.

- After n folds the thickness is 0.1 × 2ⁿ mm.
- After 10 folds: 0.1 × 1024 = 102.4 mm ≈ 10 cm.
- After 20 folds: 0.1 × 1,048,576 mm ≈ 104,858 mm ≈ **105 m**.
- (In practice real paper cannot be folded more than about 7–12 times, but the arithmetic shows how fast powers grow.)

---

## Common Mistakes
1. Reading 2⁵ as 2 × 5.
2. Treating −3⁴ and (−3)⁴ as the same (−81 vs. 81).
3. Adding exponents when the bases differ (2³ · 3² ≠ 6⁵), or multiplying the bases (2³ · 2⁴ ≠ 4⁷).
4. Thinking a negative exponent makes the number negative: 2⁻³ = 1/8, not −8.
5. Writing 12.5 × 10⁵ as a finished scientific-notation answer; the coefficient must be at least 1 and less than 10.
6. Adding numbers in scientific notation by adding exponents.
7. Writing (2/3)⁻² as −4/6 or as (−2/3)². A negative exponent means "flip the fraction", not "make it negative".
8. Applying a negative exponent to each term of a sum: (3⁻¹ + 4⁻¹)⁻¹ ≠ 3 + 4.

---

## Practice Sets

### Level A — Skills
1. Evaluate: (a) 2⁶ (b) (−3)³ (c) −3⁴ (d) 5⁰ (e) 4⁻².
2. Write each as a single power: (a) 7⁵ · 7³ (b) 9⁸ ÷ 9⁵ (c) (2⁴)³ (d) 3⁻² · 3⁶.
3. Simplify, using positive exponents only: (a) (3x²)³ (b) 12a⁵b² / (4a²b) (c) (x⁻²y³)².
4. Write in standard form: (a) 5.6 × 10⁴ (b) 3.07 × 10⁻³.
5. Write in scientific notation: (a) 830,000,000 (b) 0.00000049 (c) 0.0072 (d) 12.5 × 10⁵.
6. Compute and give the answer in scientific notation: (a) (3 × 10⁴)(2 × 10⁵) (b) (6 × 10⁸) ÷ (2 × 10³) (c) (4 × 10⁻³)(5 × 10⁷) (d) (9 × 10⁻⁴) ÷ (3 × 10⁻⁹).
7. Compute 3.2 × 10⁵ + 4.5 × 10⁴.

### Level B — Applications
8. Which is larger, 2 × 10⁻⁵ or 9 × 10⁻⁶? About how many times as large?
9. The Sun's diameter is 1.39 × 10⁶ km and Earth's is 1.28 × 10⁴ km. About how many Earths fit across the Sun's diameter?
10. Light travels 3 × 10⁸ m/s. How long does it take light to travel 1.5 × 10¹¹ m? Give the time in seconds and in minutes (to the nearest tenth).
11. A cell is 1 × 10⁻⁵ m wide. How many cells side by side make 1 cm (10⁻² m)?
12. A bacterium doubles every 20 minutes. Starting from one bacterium, how many are there after 24 doublings? Give the answer in scientific notation (3 significant digits).
13. Simplify and evaluate: (5⁻² · 5⁷) / 5³.
14. A hydrogen atom has mass 1.67 × 10⁻²⁷ kg. What is the mass of 3 × 10²⁰ hydrogen atoms?

### Level C — Challenge
15. Use aⁿ/aⁿ to explain why a⁰ = 1, and explain why 0⁰ is a problem for this argument.
16. Without a calculator, decide which is larger: 3⁴⁰ or 4³⁰. (Hint: write both as a power with exponent 10.)
17. Solve for x: (a) 2ˣ⁺¹ = 64 (b) 4ˣ = 2ˣ⁺³.
18. There are 365 × 24 × 3,600 seconds in a year. Write this in scientific notation, then find how far light travels in one year (a *light-year*) using 3 × 10⁸ m/s.

### More practice
19. (A) Evaluate: (a) (2/3)⁻² (b) (−2)⁻³ (c) (3⁻¹ + 4⁻¹)⁻¹ (d) (5⁻¹ ÷ 6⁻¹)³.
20. (A) Write in expanded form using powers of 10: (a) 47,561 (b) 3,205.04.
21. (A) Find x or m: (a) (5/3)⁻⁴ × (5/3)⁻⁵ = (5/3)³ˣ (b) (−3)ᵐ⁺¹ × (−3)⁵ = (−3)⁷ (c) 3²ˣ⁻¹ = 3⁻⁴.
22. (A) Simplify: (a) (8⁻¹ × 5³)/2⁻⁴ (b) 25t⁻⁴/(5⁻³ × 10 × t⁻⁸).
23. (A) Write in standard form: (a) 0.000000564 (b) 6,020,000,000,000,000 (c) 0.0000000000085 (d) 3.5 crore.
24. (A) Write in usual form: (a) 3.02 × 10⁻⁶ (b) 4.5 × 10⁴ (c) 1.0001 × 10⁹.
25. (B) Earth's mass is 5.97 × 10²⁴ kg and the Moon's is 7.35 × 10²² kg. Find their total mass and how many times as massive Earth is.
26. (B) Earth's diameter is 1.27 × 10⁴ km and Mars's is 6.8 × 10³ km. About how many times as wide is Earth?
27. (B) A red blood cell is 7 × 10⁻⁶ m wide. About how many cells laid side by side span 1 mm?
28. (B) A sheet of paper 0.1 mm thick is folded repeatedly. Find the thickness after 10 folds and after 20 folds.
29. (C) Prove that aᵐ × a⁻ⁿ = aᵐ⁻ⁿ for positive integers m, n, using a⁻ⁿ = 1/aⁿ (treat m > n and m < n separately).
30. (C) Evaluate (4⁻¹ − 5⁻¹)⁻¹ and explain why it is not 4 − 5.
31. (C) Show that 2ⁿ + 2ⁿ = 2ⁿ⁺¹ and simplify (3ⁿ⁺¹ − 3ⁿ)/(2 · 3ⁿ).
32. (C) The population of a town doubles every 20 years. If it is 5 × 10⁴ now, give it in standard form after 100 years.

---

## Chapter Summary
- aⁿ means n factors of a. Exponents apply only to the symbol directly before them.
- aᵐ · aⁿ = aᵐ⁺ⁿ; aᵐ/aⁿ = aᵐ⁻ⁿ; (aᵐ)ⁿ = aᵐⁿ; (ab)ⁿ = aⁿbⁿ.
- a⁰ = 1 and a⁻ⁿ = 1/aⁿ (a ≠ 0).
- Scientific notation is a × 10ⁿ with 1 ≤ a < 10. Positive n for big numbers, negative n for small numbers.
- Multiply: multiply coefficients, add exponents. Divide: divide coefficients, subtract exponents. To add or subtract, match the powers of ten first.
- (a/b)⁻ⁿ = (b/a)ⁿ; a negative exponent gives the reciprocal. All the laws hold for rational bases and all integer exponents.
- Expanded form writes a number as a sum of digit × power of 10. Standard form is another name for scientific notation.

---

## Answer Key
1. (a) 64 (b) −27 (c) −81 (d) 1 (e) 1/16.
2. (a) 7⁸ (b) 9³ (c) 2¹² (d) 3⁴.
3. (a) 27x⁶ (b) 3a³b (c) y⁶/x⁴.
4. (a) 56,000 (b) 0.00307.
5. (a) 8.3 × 10⁸ (b) 4.9 × 10⁻⁷ (c) 7.2 × 10⁻³ (d) 1.25 × 10⁶.
6. (a) 6 × 10⁹ (b) 3 × 10⁵ (c) 20 × 10⁴ = 2 × 10⁵ (d) 3 × 10⁵.
7. 3.2 × 10⁵ + 0.45 × 10⁵ = 3.65 × 10⁵.
8. 2 × 10⁻⁵ = 20 × 10⁻⁶ > 9 × 10⁻⁶. Ratio 20/9 ≈ 2.2, so about 2.2 times as large.
9. (1.39/1.28) × 10² ≈ 109 Earths.
10. 500 s = 5 × 10² s; 500/60 ≈ 8.3 minutes.
11. 10⁻²/10⁻⁵ = 10³ = 1,000 cells.
12. 2²⁴ = 16,777,216 ≈ 1.68 × 10⁷.
13. 5⁵/5³ = 5² = 25.
14. (1.67 × 3) × 10⁻²⁷⁺²⁰ = 5.01 × 10⁻⁷ kg.
15. aⁿ/aⁿ = 1, and by the quotient rule it is aⁿ⁻ⁿ = a⁰, so a⁰ = 1. For a = 0 the quotient 0ⁿ/0ⁿ = 0/0 is undefined, so the argument fails; 0⁰ is left undefined here.
16. 3⁴⁰ = (3⁴)¹⁰ = 81¹⁰ and 4³⁰ = (4³)¹⁰ = 64¹⁰. Since 81 > 64, **3⁴⁰ is larger**.
17. (a) 2ˣ⁺¹ = 2⁶ → x + 1 = 6 → x = 5. (b) 4ˣ = 2²ˣ, so 2²ˣ = 2ˣ⁺³ → 2x = x + 3 → x = 3.
18. 31,536,000 s = 3.1536 × 10⁷ s. Distance = 3 × 10⁸ × 3.1536 × 10⁷ ≈ 9.46 × 10¹⁵ m.
19. (a) (3/2)² = 9/4 (b) 1/(−2)³ = −1/8 (c) (1/3 + 1/4)⁻¹ = (7/12)⁻¹ = 12/7 (d) (6/5)³ = 216/125.
20. (a) 4 × 10⁴ + 7 × 10³ + 5 × 10² + 6 × 10¹ + 1 × 10⁰ (b) 3 × 10³ + 2 × 10² + 0 × 10¹ + 5 × 10⁰ + 0 × 10⁻¹ + 4 × 10⁻².
21. (a) (5/3)⁻⁹ = (5/3)³ˣ → x = −3 (b) m + 1 + 5 = 7 → m = 1 (c) 2x − 1 = −4 → x = −3/2.
22. (a) (125/8) × 16 = 250 (b) 25 × 125/10 = 312.5, so 312.5t⁴ = 625t⁴/2.
23. (a) 5.64 × 10⁻⁷ (b) 6.02 × 10¹⁵ (c) 8.5 × 10⁻¹² (d) 3.5 × 10⁷.
24. (a) 0.00000302 (b) 45,000 (c) 1,000,100,000.
25. Total = (5.97 + 0.0735) × 10²⁴ = 6.0435 × 10²⁴ kg; ratio ≈ 81.2.
26. (1.27 × 10⁴)/(6.8 × 10³) ≈ 1.87, so Earth is about 1.9 times as wide.
27. 10⁻³/(7 × 10⁻⁶) = (1/7) × 10³ ≈ 143 cells.
28. 0.1 × 2¹⁰ = 102.4 mm ≈ 10.2 cm; 0.1 × 2²⁰ = 104,857.6 mm ≈ 105 m.
29. If m > n: aᵐ/aⁿ has n factors cancelling, leaving aᵐ⁻ⁿ. If m < n: aᵐ/aⁿ = 1/aⁿ⁻ᵐ = a⁻⁽ⁿ⁻ᵐ⁾ = aᵐ⁻ⁿ. Either way aᵐ × a⁻ⁿ = aᵐ/aⁿ = aᵐ⁻ⁿ.
30. 1/4 − 1/5 = 1/20, so the answer is 20. The exponent −1 applies to the whole sum 1/4 − 1/5, not to each term separately, and the reciprocal of a difference is not the difference of reciprocals.
31. 2ⁿ + 2ⁿ = 2 · 2ⁿ = 2ⁿ⁺¹. (3ⁿ⁺¹ − 3ⁿ)/(2 · 3ⁿ) = 3ⁿ(3 − 1)/(2 · 3ⁿ) = 1.
32. 100 years = 5 doublings: 5 × 10⁴ × 2⁵ = 5 × 10⁴ × 32 = 160 × 10⁴ = 1.6 × 10⁶.
