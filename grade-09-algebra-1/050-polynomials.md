# Chapter 50 — Polynomials and Factoring
*Grade 9 · Algebra I*

## Learning Goals
By the end of this chapter you will be able to:
- Identify terms, coefficients, degree and leading coefficient of a polynomial.
- Add, subtract and multiply polynomials, and explain why polynomials are closed under these operations.
- Use area models, FOIL and special products such as (a + b)² and (a + b)(a − b).
- Factor out the greatest common factor and factor by grouping.
- Factor trinomials x² + bx + c and ax² + bx + c, and differences of squares.
- Use zeros of a polynomial to sketch its graph and describe end behavior.
- Check any factoring by multiplying.
- Divide polynomials (long and synthetic division) and state the division algorithm p(x) = g(x)q(x) + r(x).
- Apply the **Remainder Theorem** and **Factor Theorem** (with proofs) to find remainders, unknown coefficients, and to factorise cubic polynomials.
- Prove and use the algebraic identities for (x + y + z)², (x ± y)³, x³ ± y³ and x³ + y³ + z³ − 3xyz.
- Relate the **zeros** of a quadratic or cubic polynomial to its coefficients (sum and product of zeros) and build a polynomial from given zeros.

## Vocabulary
**term**, **coefficient**, **constant term**, **monomial**, **binomial**, **trinomial**, **polynomial**, **degree**, **leading coefficient**, **standard form**, **closure**, **factor**, **GCF**, **factoring by grouping**, **perfect-square trinomial**, **difference of squares**, **zero (root) of a polynomial**, **end behavior**, **division algorithm**, **quotient**, **remainder**, **Remainder Theorem**, **Factor Theorem**, **identity**, **synthetic division**, **sum and product of zeros**.

---

## 50.1 Anatomy of a Polynomial

A **polynomial** is a sum of terms of the form a·xⁿ, where a is a number and n is a whole number. In **standard form** the terms go from highest to lowest power.

**Example 50.1.** 5x³ − 2x² + x − 7
- Terms: 5x³, −2x², x, −7. Coefficients: 5, −2, 1, −7.
- **Degree 3** (cubic), **leading coefficient 5**, constant term −7.

| Name | Terms | Example |
|---|---|---|
| monomial | 1 | 4x² |
| binomial | 2 | x − 9 |
| trinomial | 3 | x² + 3x + 2 |

Expressions such as 1/x or √x are *not* polynomials (the exponents −1 and ½ are not whole numbers).

---

## 50.2 Adding and Subtracting

Combine **like terms** (same variable, same exponent). To subtract, distribute the minus sign to *every* term.

**Example 50.2.** (3x² − 5x + 2) + (x² + 4x − 7) = **4x² − x − 5**.
**Example 50.3.** (3x² − 5x + 2) − (x² + 4x − 7) = 3x² − 5x + 2 − x² − 4x + 7 = **2x² − 9x + 9**.

**Closure.** Adding, subtracting or multiplying two polynomials always gives a polynomial, just as adding or multiplying integers gives an integer. Dividing does not always: 1 ÷ x is not a polynomial.

![Closure](assets/ch050-closure.svg)

---

## 50.3 Multiplying Polynomials

Every product uses the **Distributive Property**: multiply each term of one polynomial by each term of the other.

**Example 50.4 (monomial × polynomial).** 4x²(3x − 5) = **12x³ − 20x²**.

**Area model.** (x + 3)(x + 2) is the area of a rectangle with sides x + 3 and x + 2. The four pieces are x², 3x, 2x and 6.

![Area model](assets/ch050-area-multiply.svg)

So (x + 3)(x + 2) = x² + 5x + 6.

**FOIL** (binomial × binomial) is the same four products: **F**irst, **O**uter, **I**nner, **L**ast.

**Example 50.5.** (x + 4)(x − 3) = x² − 3x + 4x − 12 = **x² + x − 12**.

![FOIL](assets/ch050-foil.svg)

**Example 50.6.** (2x − 3)(x + 5) = 2x² + 10x − 3x − 15 = **2x² + 7x − 15**.

**Example 50.7 (binomial × trinomial).** (x + 2)(x² − 3x + 4) = x³ − 3x² + 4x + 2x² − 6x + 8 = **x³ − x² − 2x + 8**.

### Special products
| Pattern | Result |
|---|---|
| (a + b)² | a² + 2ab + b² |
| (a − b)² | a² − 2ab + b² |
| (a + b)(a − b) | a² − b² |

**Example 50.8.** (x − 6)² = x² − 12x + 36. (3x + 2)(3x − 2) = 9x² − 4.
**Common error:** (x + 6)² ≠ x² + 36. The middle term 2·x·6 = 12x is missing!

**Mental math.** 47 × 53 = (50 − 3)(50 + 3) = 2500 − 9 = **2,491**.

---

## 50.4 Factoring: Greatest Common Factor and Grouping

**Factoring** undoes multiplication. Always look for a GCF first.

**Example 50.9.** 12x³ − 18x² = 6x²(2x − 3).
**Example 50.10.** 15a²b + 20ab² = 5ab(3a + 4b).

**Grouping** (four terms): factor pairs, then factor out the common binomial.
**Example 50.11.** x³ + 3x² + 2x + 6 = x²(x + 3) + 2(x + 3) = **(x + 3)(x² + 2)**.

---

## 50.5 Factoring Trinomials

### Case x² + bx + c
Find two numbers with **product c** and **sum b**. Then x² + bx + c = (x + m)(x + n).

**Why it works:** (x + m)(x + n) = x² + (m + n)x + mn.

**Example 50.12.** x² + 7x + 12: pairs with product 12 are (1,12), (2,6), (3,4); the pair summing to 7 is 3 and 4. So **(x + 3)(x + 4)**.

![Factor table](assets/ch050-factor-table.svg)

**Example 50.13.** x² − 5x − 24: product −24, sum −5 → −8 and 3. **(x − 8)(x + 3)**.

**Sign hints.** c > 0 → both numbers have the same sign as b. c < 0 → one positive, one negative.

### Case ax² + bx + c (a ≠ 1) — the "ac method"
**Example 50.14.** 6x² − 11x − 10.
1. ac = 6·(−10) = −60. Find two numbers with product −60 and sum −11: **−15 and 4**.
2. Split the middle term: 6x² − 15x + 4x − 10.
3. Group: 3x(2x − 5) + 2(2x − 5) = **(3x + 2)(2x − 5)**.
Check: 6x² − 15x + 4x − 10 ✓.

**Example 50.15.** 2x² + 7x + 3: ac = 6, numbers 1 and 6 → 2x² + x + 6x + 3 = x(2x + 1) + 3(2x + 1) = **(2x + 1)(x + 3)**.

### Special factorizations
- **Difference of squares:** a² − b² = (a + b)(a − b). **Example:** x² − 49 = (x − 7)(x + 7).
- **Perfect-square trinomial:** a² ± 2ab + b² = (a ± b)². **Example:** x² + 10x + 25 = (x + 5)².
- A *sum* of squares such as x² + 9 does not factor over the real numbers.

![Difference of squares](assets/ch050-diff-squares.svg)

**Example 50.16 (factor completely).** 4x² − 100 = 4(x² − 25) = **4(x − 5)(x + 5)**. Always pull out the GCF first.
**Example 50.17.** x⁴ − 16 = (x² + 4)(x² − 4) = **(x² + 4)(x − 2)(x + 2)**.

### Factoring strategy
1. GCF. 2. Count terms: 2 → difference of squares; 3 → trinomial methods; 4 → grouping. 3. Factor each factor fully. 4. Multiply to check.

---

## 50.6 Zeros and Graphs of Polynomials

A **zero** of p(x) is an input x with p(x) = 0. If p(x) = (x − r)·q(x), then r is a zero (the graph crosses the x-axis at x = r).

**Example 50.18.** f(x) = x³ − 4x = x(x − 2)(x + 2). Zeros: **0, 2, −2**.

**Example 50.19.** Is x − 2 a factor of x³ − x² − 4x + 4?

- Evaluate at 2: 8 − 4 − 8 + 4 = 0 ✓
- Indeed x³ − x² − 4x + 4 = (x − 2)(x² + x − 2) = **(x − 2)(x + 2)(x − 1)**

**End behavior** is determined by the degree and the sign of the leading coefficient: for large |x| the leading term dominates. Odd degree → ends go opposite ways; even degree → ends go the same way (up if the leading coefficient is positive).

![Polynomial graphs](assets/ch050-poly-graphs.svg)

![Zeros of a cubic](assets/ch050-cubic-zeros.svg)

**Zeros and degree.** A polynomial of degree n has **at most n** zeros. A linear polynomial ax + b (a ≠ 0) has exactly one zero, **−b/a**. A quadratic can cross the x-axis 0, 1 or 2 times; a cubic 1, 2 or 3 times (in the picture, three times). A nonzero constant polynomial (such as 7) has **no** zero; the *zero polynomial* 0 has every number as a zero. A zero need not be an integer or even real: x² + 1 has no real zero.

**Example 50.19b.** Find the zero of p(x) = 3x − 7: 3x − 7 = 0 → x = **7/3**. Check by substitution: 3(7/3) − 7 = 0 ✓.

---

## 50.7 Division and the Remainder Theorem

Just as 17 = 5 × 3 + 2 (dividend = divisor × quotient + remainder), polynomials obey the **division algorithm**: for polynomials p(x) and g(x) ≠ 0 there are unique polynomials q(x) and r(x) with

**p(x) = g(x) · q(x) + r(x),  where r(x) = 0 or degree r < degree g.**

Division by x − a leaves a remainder that is a *constant* r. This leads to a shortcut.

### Remainder Theorem
**If a polynomial p(x) is divided by x − a, the remainder is p(a).**

*Proof.* Write p(x) = (x − a)q(x) + r, where r is a constant (its degree is less than 1). Put x = a: p(a) = (a − a)q(a) + r = r. ∎

For a divisor ax + b (a ≠ 0), the remainder is **p(−b/a)**, since ax + b = 0 when x = −b/a.

**Example 50.20.** Find the remainder when p(x) = x³ + x² − 2x + 5 is divided by x + 3.
x + 3 = x − (−3), so r = p(−3) = −27 + 9 + 6 + 5 = **−7**.
*Check by long division:* x³ + x² − 2x + 5 = (x + 3)(x² − 2x + 4) − 7 ✓.

**Example 50.21.** Remainder of x³ + 3x² + 3x + 1 on division by x + 2: p(−2) = −8 + 12 − 6 + 1 = **−1**.

**Example 50.22 (finding an unknown).** When p(x) = x³ − kx² + 2x − 8 is divided by x − 2 the remainder is 0. Find k.
p(2) = 8 − 4k + 4 − 8 = 4 − 4k = 0 → **k = 1**.

### Factor Theorem
**x − a is a factor of p(x) if and only if p(a) = 0.**

*Proof.* (⇒) If p(x) = (x − a)q(x), then p(a) = 0. (⇐) If p(a) = 0, the Remainder Theorem says the remainder on division by x − a is p(a) = 0, so x − a divides p(x). ∎

Thus *a zero of p gives a factor, and a linear factor gives a zero* — the link between the algebra of factoring and the geometry of x-intercepts.

**Example 50.23.** Show x + 1 is a factor of p(x) = x³ + x² + x + 1: p(−1) = −1 + 1 − 1 + 1 = 0 ✓. In general x + 1 divides xⁿ + 1 for every **odd** n, because (−1)ⁿ + 1 = 0, and x − 1 divides xⁿ − 1 for **every** n, because 1ⁿ − 1 = 0.

### Factorising cubic polynomials
1. **Search for a zero.** If the polynomial has integer coefficients and a rational zero p/q (in lowest terms), then p divides the constant term and q divides the leading coefficient. Try small candidates ±1, ±2, ±3, … first.
2. Use the Factor Theorem to get one factor x − r.
3. Divide to obtain a quadratic and factor that.

**Example 50.24.** Factorise x³ − 6x² + 11x − 6.
Constant term −6 → candidates ±1, ±2, ±3, ±6. p(1) = 1 − 6 + 11 − 6 = 0 ✓, so (x − 1) is a factor.
Divide: x³ − 6x² + 11x − 6 = (x − 1)(x² − 5x + 6) = **(x − 1)(x − 2)(x − 3)** (see the graph above).

**Example 50.25.** Factorise 2x³ + x² − 13x + 6.
Candidates: ±1, ±2, ±3, ±6 and halves ±½, ±3/2. p(2) = 16 + 4 − 26 + 6 = 0 → (x − 2) is a factor.
Divide: 2x³ + x² − 13x + 6 = (x − 2)(2x² + 5x − 3) = (x − 2)(2x − 1)(x + 3). Zeros: **2, ½, −3**.

*Dividing quickly (synthetic division).* Write the coefficients 2, 1, −13, 6 and the zero 2. Bring down 2; multiply by 2 and add to 1: 5; multiply by 2 and add to −13: −3; multiply by 2 and add to 6: 0 (remainder). The bottom row 2, 5, −3 are the coefficients of the quotient 2x² + 5x − 3.

**Example 50.26.** Factorise x³ − 8x² + 19x − 12 → p(1) = 0, (x − 1)(x² − 7x + 12) = **(x − 1)(x − 3)(x − 4)**.

---

## 50.8 Algebraic Identities

An **identity** is true for *all* values of the variables. The ones below are the toolbox for factoring and mental calculation.

| No. | Identity |
|---|---|
| I | (x + y)² = x² + 2xy + y² |
| II | (x − y)² = x² − 2xy + y² |
| III | x² − y² = (x + y)(x − y) |
| IV | (x + a)(x + b) = x² + (a + b)x + ab |
| V | (x + y + z)² = x² + y² + z² + 2xy + 2yz + 2zx |
| VI | (x + y)³ = x³ + 3x²y + 3xy² + y³ = x³ + y³ + 3xy(x + y) |
| VII | (x − y)³ = x³ − 3x²y + 3xy² − y³ = x³ − y³ − 3xy(x − y) |
| VIII | x³ + y³ = (x + y)(x² − xy + y²) |
| IX | x³ − y³ = (x − y)(x² + xy + y²) |
| X | x³ + y³ + z³ − 3xyz = (x + y + z)(x² + y² + z² − xy − yz − zx) |

### Proofs
**V.** Treat (x + y) as one term: (x + y + z)² = (x + y)² + 2(x + y)z + z² = x² + 2xy + y² + 2xz + 2yz + z². ∎ (The nine-rectangle picture shows the same: three squares and six rectangles in equal pairs.)

![(x+y+z)² area model](assets/ch050-xyz-square.svg)

**VI.** (x + y)³ = (x + y)(x² + 2xy + y²) = x³ + 2x²y + xy² + x²y + 2xy² + y³ = x³ + 3x²y + 3xy² + y³. ∎ *Volume picture:* a cube of edge x + y cut into one x-cube, one y-cube, three x·x·y boxes and three x·y·y boxes.

![(x+y)³ as a cube](assets/ch050-cube-binomial.svg)

**VII.** Replace y by −y in VI. ∎

**VIII.** (x + y)(x² − xy + y²) = x³ − x²y + xy² + x²y − xy² + y³ = x³ + y³. ∎  **IX.** Replace y by −y in VIII. ∎

**X.** Expand the right-hand side: (x + y + z)(x² + y² + z² − xy − yz − zx)
= x³ + xy² + xz² − x²y − xyz − x²z + x²y + y³ + yz² − xy² − y²z − xyz + x²z + y²z + z³ − xyz − yz² − xz².
Collect: the x³, y³, z³ terms stay; every mixed term (x²y, xy², xz², x²z, y²z, yz²) cancels, leaving three −xyz terms. So the product is x³ + y³ + z³ − 3xyz. ∎

**Special case.** If x + y + z = 0, identity X gives **x³ + y³ + z³ = 3xyz**.

### Using the identities
**Example 50.27 (expand).** (3x − 2y + z)² = 9x² + 4y² + z² − 12xy − 4yz + 6zx. (Mind the signs on the cross terms: 2·(3x)·(−2y) = −12xy.)

**Example 50.28 (cubes).** (2x + 3)³ = 8x³ + 3·4x²·3 + 3·2x·9 + 27 = **8x³ + 36x² + 54x + 27**. And (3a − 2b)³ = 27a³ − 54a²b + 36ab² − 8b³.

**Example 50.29 (mental arithmetic).** 103³ = (100 + 3)³ = 1,000,000 + 3·10,000·3 + 3·100·9 + 27 = 1,000,000 + 90,000 + 2,700 + 27 = **1,092,727**. 104 × 96 = (100 + 4)(100 − 4) = 10,000 − 16 = **9,984**.

**Example 50.30 (factor).** 27a³ − 64b³ = (3a)³ − (4b)³ = (3a − 4b)(9a² + 12ab + 16b²). And 8x³ + 125 = (2x + 5)(4x² − 10x + 25).

**Example 50.31 (zero-sum trick).** Evaluate 28³ + (−15)³ + (−13)³. Since 28 − 15 − 13 = 0, the sum is 3·28·(−15)·(−13) = **16,380**.

**Example 50.32 (given sum and product).** If a + b = 10 and ab = 21, then a³ + b³ = (a + b)³ − 3ab(a + b) = 1000 − 630 = **370**. If x + 1/x = 5, then x² + 1/x² = 25 − 2 = **23** and x³ + 1/x³ = 125 − 3(5) = **110**.

---

## 50.9 Division of Polynomials

For larger divisors we use **long division**, exactly like numerical long division: divide the leading terms, multiply, subtract, bring down.

**Example 50.33.** Divide p(x) = x³ − 3x² + 5x − 3 by g(x) = x² − 2.

```
              x − 3
        ┌──────────────────
 x² − 2 │ x³ − 3x² + 5x − 3
          x³       − 2x
          ─────────────────
              − 3x² + 7x − 3
              − 3x²      + 6
              ─────────────────
                      7x − 9      (degree 1 < degree 2: stop)
```

Quotient q(x) = x − 3, remainder r(x) = 7x − 9. **Check (division algorithm):** (x² − 2)(x − 3) + 7x − 9 = x³ − 3x² − 2x + 6 + 7x − 9 = x³ − 3x² + 5x − 3 ✓.

**Example 50.34 (testing a factor).** Is x² + 3x + 1 a factor of 3x⁴ + 5x³ − 7x² + 2x + 2?
Long division gives the quotient 3x² − 4x + 2 with remainder 0. Check: (x² + 3x + 1)(3x² − 4x + 2) = 3x⁴ − 4x³ + 2x² + 9x³ − 12x² + 6x + 3x² − 4x + 2 = 3x⁴ + 5x³ − 7x² + 2x + 2 ✓. **Yes.**

**Example 50.35 (finding the divisor).** When x³ − 3x² + x + 2 is divided by g(x), the quotient is x − 2 and the remainder is −2x + 4. Find g(x).
p − r = x³ − 3x² + x + 2 + 2x − 4 = x³ − 3x² + 3x − 2 = g(x)(x − 2) → g(x) = **x² − x + 1**.

**Example 50.36.** Divide 2x³ − 5x² + 4x − 1 by 2x − 1: quotient x² − 2x + 1, remainder 0, so 2x³ − 5x² + 4x − 1 = (2x − 1)(x − 1)².

---

## 50.10 Zeros and Coefficients

For a quadratic p(x) = ax² + bx + c with zeros α and β we have p(x) = a(x − α)(x − β) = a[x² − (α + β)x + αβ]. Comparing coefficients:

**α + β = −b/a  and  αβ = c/a.**

![Sum and product of zeros](assets/ch050-zeros-coefficients.svg)

For a cubic ax³ + bx² + cx + d with zeros α, β, γ:

**α + β + γ = −b/a,  αβ + βγ + γα = c/a,  αβγ = −d/a.**

(Compare a(x − α)(x − β)(x − γ) = a[x³ − (α + β + γ)x² + (αβ + βγ + γα)x − αβγ].)

**Example 50.37.** Zeros of 6x² − 7x − 3: 6x² − 7x − 3 = (3x + 1)(2x − 3) → α = −1/3, β = 3/2.
Check: sum = 7/6 = −(−7)/6 ✓; product = −1/2 = −3/6 ✓.

**Example 50.38 (forming a polynomial).** A quadratic has zeros with sum −3 and product 2. Take p(x) = x² − (sum)x + (product) = x² + 3x + 2 = (x + 1)(x + 2) (zeros −1, −2 ✓).

**Example 50.39 (expressions in α, β).** For 2x² − 7x + 3 with zeros α, β: α + β = 7/2, αβ = 3/2.
- α² + β² = (α + β)² − 2αβ = 49/4 − 3 = **37/4**.
- 1/α + 1/β = (α + β)/(αβ) = (7/2)/(3/2) = **7/3**.

**Example 50.40 (cubic from zeros).** Zeros 2, −1, 3.

- Sum 4, pair-sum (2)(−1) + (−1)(3) + (3)(2) = 1, product −6
- So p(x) = x³ − 4x² + x + 6
- Check: (x − 2)(x + 1)(x − 3) = x³ − 4x² + x + 6 ✓

**Example 50.41.** For what k is the sum of the zeros of kx² + 2x + 3k equal to their product?

- Sum = −2/k, product = 3k/k = 3
- So −2/k = 3 → **k = −2/3**

---

## Common Mistakes
1. Dropping the middle term: (x + 5)² = x² + 10x + 25, not x² + 25.
2. Forgetting to distribute a minus sign when subtracting polynomials.
3. Not factoring out the GCF first, then stopping early.
4. Sign errors when finding two numbers for a trinomial — always verify the sum *and* product.
5. Claiming x² + 9 factors as (x + 3)(x − 3).
6. Adding exponents of unlike terms: x² + x³ ≠ x⁵.
7. Remainder Theorem sign slip: dividing by x + 3 means a = −3, so the remainder is p(−3), not p(3).
8. Treating (x + y + z)² as x² + y² + z² (the six cross terms 2xy, 2yz, 2zx are forgotten).
9. Confusing x³ + y³ = (x + y)(x² − xy + y²) with (x + y)³, or writing x² + xy + y² in the x³ + y³ factorisation.
10. In long division, forgetting a placeholder (0·x²) for missing powers, or stopping before the remainder's degree is lower than the divisor's.
11. Reading the sum of zeros as c/a instead of −b/a.

---

## Practice Sets

### Level A — Skills
1. State the degree, leading coefficient and number of terms of 5x³ − 2x² + x − 7.
2. Add and subtract: (3x² − 5x + 2) and (x² + 4x − 7).
3. Multiply: (a) 4x²(3x − 5) (b) (x + 7)(x − 4) (c) (2x − 3)(x + 5) (d) (x − 6)² (e) (3x + 2)(3x − 2)
4. Multiply (x + 2)(x² − 3x + 4).
5. Factor out the GCF: (a) 12x³ − 18x² (b) 15a²b + 20ab²
6. Factor: (a) x² + 9x + 20 (b) x² − 5x − 24 (c) x² − 49 (d) x² + 10x + 25
7. Factor: (a) 2x² + 7x + 3 (b) 6x² − 11x − 10
8. Factor by grouping: x³ + 3x² + 2x + 6

### Level B — Applications
9. A rectangle has area x² + 9x + 14 and width x + 2. Find its length.
10. A picture frame has outer dimensions (x + 6) by (x + 4) and an inner opening x by x. Write the frame's area as a polynomial.
11. Factor completely: 4x² − 100.
12. Use a difference of squares to compute 47 × 53 mentally.
13. Factor f(x) = x³ − 4x and list its zeros.
14. Evaluate P(x) = 2x³ − 5x + 1 at x = −2.
15. Show x − 2 is a factor of x³ − x² − 4x + 4 and factor it completely.

### Level C — Challenge
16. Factor completely: x⁴ − 16.
17. For what values of k is x² + kx + 36 a perfect-square trinomial?
18. Prove that (a + b)² − (a − b)² = 4ab.
19. Prove that (n + 1)² − n² is always odd for any integer n.
20. Factor completely: 2x³ − 18x.

### Level A — Extension
21. Find the zero of (a) p(x) = 3x − 7 (b) q(x) = 5x + 20.
22. Find the remainder when x³ + 3x² + 3x + 1 is divided by (a) x + 1 (b) x + 2 (c) 2x + 1.
23. Use the Factor Theorem to decide whether (a) x − 2 is a factor of x³ − 6x² + 11x − 6 (b) x + 3 is a factor of x³ + 3x² − x − 3 (c) x − 1 is a factor of 2x³ − 5x + 3.
24. Expand (a) (3x − 2y + z)² (b) (2x + 3)³ (c) (3a − 2b)³.
25. Evaluate using identities: (a) 103³ (b) 98³ (c) 104 × 96 (d) 999³.
26. Factorise: (a) 8x³ + 125 (b) 27a³ − 64b³ (c) x⁶ − 1.
27. Divide 6x³ + 11x² − 3x − 1 by 3x + 1 and write the answer in the form p = g·q + r.
28. Find the zeros of 6x² − 7x − 3 and verify the relationship between zeros and coefficients.

### Level B — Extension
29. Factorise x³ − 6x² + 11x − 6 and 2x³ + x² − 13x + 6.
30. If x − 2 is a factor of x³ − kx² + 2x − 8, find k.
31. Find a and b if x³ + ax² + bx + 6 is divisible by (x − 1) and (x − 2).
32. Divide x³ − 3x² + 5x − 3 by x² − 2 and verify the division algorithm.
33. Check whether x² + 3x + 1 is a factor of 3x⁴ + 5x³ − 7x² + 2x + 2.
34. If x + 1/x = 5, find x² + 1/x² and x³ + 1/x³.
35. If a + b = 10 and ab = 21, find a³ + b³.
36. Form a quadratic polynomial whose zeros have sum −3 and product 2, and a cubic polynomial whose zeros are 2, −1, 3.
37. If α, β are the zeros of 2x² − 7x + 3, find α² + β² and 1/α + 1/β.
38. The area of a rectangle is 3x² − 7x − 6 square units and its length is x − 3. Find the width.

### Level C — HOTS
39. Prove that x³ + y³ + z³ − 3xyz = (x + y + z)(x² + y² + z² − xy − yz − zx), and hence that x³ + y³ + z³ = 3xyz when x + y + z = 0.
40. Evaluate 28³ + (−15)³ + (−13)³ without calculating each cube.
41. For what k is the sum of the zeros of kx² + 2x + 3k equal to their product?
42. When p(x) = x³ − 3x² + x + 2 is divided by g(x) the quotient is x − 2 and the remainder −2x + 4. Find g(x).
43. Prove the Remainder Theorem for a divisor ax + b (a ≠ 0): the remainder is p(−b/a).
44. Show that x − 1 divides xⁿ − 1 for every positive integer n, and x + 1 divides xⁿ + 1 for every odd n.
45. Without dividing, show that a polynomial of degree 3 with integer coefficients and leading coefficient 1 cannot have 1/2 as a zero.
46. Show that if x + y + z = 0 then x² + y² + z² = −2(xy + yz + zx).

---

## Chapter Summary
- A polynomial's degree is its highest exponent; standard form lists terms from highest to lowest degree.
- Polynomials are closed under addition, subtraction and multiplication.
- (a ± b)² = a² ± 2ab + b²; (a + b)(a − b) = a² − b².
- Factor in order: GCF → special forms → trinomial (product c, sum b) → grouping.
- Factoring and multiplying are inverses; always check.
- Zeros come from factors; the degree and leading coefficient give end behavior.
- Division algorithm: p = g·q + r with deg r < deg g. Remainder Theorem: p(x) ÷ (x − a) leaves p(a). Factor Theorem: x − a is a factor ⇔ p(a) = 0.
- Cubic factorisation: find a zero among ± (divisors of the constant term)/(divisors of the leading coefficient), divide, factor the quadratic.
- Identities: (x + y + z)² = x² + y² + z² + 2xy + 2yz + 2zx; (x ± y)³ = x³ ± 3x²y + 3xy² ± y³; x³ ± y³ = (x ± y)(x² ∓ xy + y²); x³ + y³ + z³ − 3xyz = (x + y + z)(x² + y² + z² − xy − yz − zx).
- Quadratic: α + β = −b/a, αβ = c/a. Cubic: Σα = −b/a, Σαβ = c/a, αβγ = −d/a.

---

## Answer Key
1. Degree 3, leading coefficient 5, 4 terms
2. Sum 4x² − x − 5; difference 2x² − 9x + 9
3. (a) 12x³ − 20x² (b) x² + 3x − 28 (c) 2x² + 7x − 15 (d) x² − 12x + 36 (e) 9x² − 4
4. x³ − x² − 2x + 8
5. (a) 6x²(2x − 3) (b) 5ab(3a + 4b)
6. (a) (x + 4)(x + 5) (b) (x − 8)(x + 3) (c) (x − 7)(x + 7) (d) (x + 5)²
7. (a) (2x + 1)(x + 3) (b) (3x + 2)(2x − 5)
8. (x + 3)(x² + 2)
9. x² + 9x + 14 = (x + 2)(x + 7) → length x + 7
10. (x + 6)(x + 4) − x² = x² + 10x + 24 − x² = 10x + 24
11. 4(x − 5)(x + 5)
12. (50 − 3)(50 + 3) = 2,500 − 9 = 2,491
13. x(x − 2)(x + 2); zeros 0, 2, −2
14. 2(−8) + 10 + 1 = −5
15. P(2) = 8 − 4 − 8 + 4 = 0; = (x − 2)(x + 2)(x − 1)
16. (x² + 4)(x − 2)(x + 2)
17. x² ± 12x + 36 → k = 12 or k = −12
18. (a² + 2ab + b²) − (a² − 2ab + b²) = 4ab
19. (n + 1)² − n² = 2n + 1, which is 2·(integer) + 1 → odd
20. 2x(x − 3)(x + 3)
21. (a) x = 7/3 (b) x = −4
22. p(x) = x³ + 3x² + 3x + 1: (a) p(−1) = 0 (b) p(−2) = −1 (c) p(−1/2) = −1/8 + 3/4 − 3/2 + 1 = **1/8**
23. (a) p(2) = 8 − 24 + 22 − 6 = 0 → yes (b) p(−3) = −27 + 27 + 3 − 3 = 0 → yes (c) p(1) = 2 − 5 + 3 = 0 → yes
24. (a) 9x² + 4y² + z² − 12xy − 4yz + 6zx (b) 8x³ + 36x² + 54x + 27 (c) 27a³ − 54a²b + 36ab² − 8b³
25. (a) 1,092,727 (b) (100 − 2)³ = 1,000,000 − 60,000 + 1,200 − 8 = 941,192 (c) 9,984 (d) (1000 − 1)³ = 997,002,999
26. (a) (2x + 5)(4x² − 10x + 25) (b) (3a − 4b)(9a² + 12ab + 16b²) (c) x⁶ − 1 = (x³ − 1)(x³ + 1) = (x − 1)(x² + x + 1)(x + 1)(x² − x + 1)
27. 6x³ + 11x² − 3x − 1 = (3x + 1)(2x² + 3x − 2) + 1; quotient 2x² + 3x − 2, remainder 1 (check: p(−1/3) = −6/27 + 11/9 + 1 − 1 = 1 ✓)
28. Zeros 3/2 and −1/3; sum 7/6 = −b/a, product −1/2 = c/a ✓
29. (x − 1)(x − 2)(x − 3) and (x − 2)(2x − 1)(x + 3)
30. k = 1
31. p(1) = 0: 7 + a + b = 0; p(2) = 0: 14 + 4a + 2b = 0 → 7 + 2a + b = 0. Subtract: a = 0, b = −7. (x³ − 7x + 6 = (x − 1)(x − 2)(x + 3))
32. q = x − 3, r = 7x − 9; (x² − 2)(x − 3) + 7x − 9 = x³ − 3x² + 5x − 3 ✓
33. Yes: quotient 3x² − 4x + 2, remainder 0
34. 23 and 110
35. 370
36. x² + 3x + 2; x³ − 4x² + x + 6
37. 37/4 and 7/3
38. 3x² − 7x − 6 = (3x + 2)(x − 3) → width **3x + 2**
39. See Section 50.8 (expand the right-hand side; mixed terms cancel). If x + y + z = 0, the right side is 0 → x³ + y³ + z³ = 3xyz.
40. 28 − 15 − 13 = 0, so the sum = 3(28)(−15)(−13) = **16,380**
41. k = −2/3
42. g(x) = x² − x + 1 (since g·(x − 2) = p − r = x³ − 3x² + 3x − 2)
43. Divide by ax + b: p(x) = (ax + b)q(x) + r with constant r. Put x = −b/a: p(−b/a) = r.
44. p(x) = xⁿ − 1: p(1) = 0. q(x) = xⁿ + 1, n odd: q(−1) = −1 + 1 = 0. Factor Theorem.
45. If 1/2 were a zero p/q of x³ + ax² + bx + c with integers a, b, c: q must divide the leading coefficient 1, so q = ±1, not 2. Hence no.
46. Square x + y + z = 0: 0 = x² + y² + z² + 2(xy + yz + zx), so x² + y² + z² = −2(xy + yz + zx).
