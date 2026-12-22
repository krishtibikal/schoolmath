# Chapter 105 — Infinite Series (BC)
*Grade 12 · Calculus BC*

## Learning Goals
By the end of this chapter you will be able to:
- Define convergence of a series through its partial sums, and sum geometric and telescoping series.
- Apply the nth-term, integral, p-series, comparison, limit comparison, alternating series and ratio tests.
- Distinguish absolute from conditional convergence and bound alternating-series error.
- Find the radius and interval of convergence of a power series.
- Build Taylor and Maclaurin polynomials/series and use the Lagrange error bound.
- Use known series to differentiate, integrate and evaluate limits.
- Apply the root test, the p-series boundary, and the rearrangement caution for conditionally convergent series.
- Expand (1 + x)^k as a binomial series for non-integer k, linking it to the binomial theorem.
- Estimate how many terms are needed for a stated accuracy, using the integral, alternating and Lagrange bounds.

## Vocabulary
**sequence**, **series**, **partial sum**, **converges**, **diverges**, **geometric series**, **telescoping series**, **harmonic series**, **p-series**, **absolute convergence**, **conditional convergence**, **power series**, **radius of convergence**, **interval of convergence**, **Taylor polynomial**, **Maclaurin series**, **remainder (error) bound**, **root test**, **binomial series**, **rearrangement**, **Euler's number e**, **tail of a series**.

---

## 105.1 Series and Partial Sums
A **series** Σ aₙ is an infinite sum a₁ + a₂ + a₃ + … . Its **partial sums** are S_N = a₁ + … + a_N. The series **converges** to S if S_N → S; otherwise it **diverges**.

### Geometric Series
Σ_{n=0}^∞ a·rⁿ = a + ar + ar² + … **converges to a/(1 − r) if |r| < 1** and diverges if |r| ≥ 1.

**Why it works:** S_N = a(1 − r^(N+1))/(1 − r) (multiply S_N − rS_N, everything cancels). If |r| < 1, r^(N+1) → 0.

**Example 105.1.** 1/2 + 1/4 + 1/8 + … : a = 1/2, r = 1/2, sum = (1/2)/(1/2) = **1**. S_N = 1 − (1/2)^N.

![Geometric series](assets/ch105-geometric.svg)

**Example 105.2.** Σ_{n=0}^∞ 3(2/5)ⁿ = 3/(1 − 2/5) = **5**.
**Example 105.3 (repeating decimal).** 0.2727… = 27/100 + 27/10000 + … = (27/100)/(1 − 1/100) = 27/99 = **3/11**.

### Telescoping Series
**Example 105.4.** Σ_{n=1}^∞ 1/(n(n + 1)) = Σ (1/n − 1/(n + 1)). S_N = 1 − 1/(N + 1) → **1**.

**Example 105.4b (partial fractions telescoping).** Σ_{n=1}^∞ 1/(n(n + 2)) = ½ Σ (1/n − 1/(n + 2)).

- S_N = ½(1 + ½ − 1/(N + 1) − 1/(N + 2)) → ½ · 3/2 = **3/4**.
- Likewise Σ 1/((2n − 1)(2n + 1)) = **1/2**.

**Link to finite series.** Earlier chapters sum *finite* geometric progressions, S_n = a(rⁿ − 1)/(r − 1), and the "sum to infinity" a/(1 − r) for |r| < 1 appears in the earlier chapters on progressions. What this chapter adds is the *language of limits*: an infinite sum is *defined* as lim S_N. The arithmetic series Σk = n(n + 1)/2 and Σk² = n(n + 1)(2n + 1)/6 give the partial sums of divergent series, whose terms do not → 0.

**Example 105.4c (a doubly-indexed bounce).** A ball dropped from 10 m rebounds to 3/5 of the previous height each time.

- Distance = 10 + 2(10)(3/5)/(1 − 3/5) = 10 + 30 = **40 m** (down once, then up-and-down for every later bounce).

### The nth-Term Test
If Σ aₙ converges, then aₙ → 0. **Contrapositive:** if aₙ does *not* → 0, the series **diverges**. (The converse is false!)
**Example 105.5.** Σ n/(2n + 1): aₙ → 1/2 ≠ 0, so it **diverges**.

---

## 105.2 Integral Test and p-Series
**Integral Test.** If f is positive, continuous and decreasing for x ≥ 1 with f(n) = aₙ, then Σ aₙ and ∫₁^∞ f(x) dx both converge or both diverge.

**Why it works:** Rectangles of height f(n) over [n, n + 1] lie above the curve, so Σ aₙ ≥ ∫ f; shifted rectangles lie below, so Σ aₙ ≤ a₁ + ∫ f.

**p-series:** Σ 1/nᵖ **converges if p > 1, diverges if p ≤ 1.**
- p = 1 is the **harmonic series** 1 + 1/2 + 1/3 + …, which diverges because ∫ dx/x = ln x → ∞. It grows extremely slowly: S₁₀₀₀ ≈ 7.49.
- Σ 1/n² converges (to π²/6 ≈ 1.645). Σ 1/√n diverges.

![Integral test](assets/ch105-integral-test.svg)

### Tail Estimates with the Integral Test
If the integral test applies and S_N is the N-th partial sum, the **tail** R_N = S − S_N satisfies
**∫_(N+1)^∞ f(x) dx ≤ R_N ≤ ∫_N^∞ f(x) dx.**

**Example 105.6a.** For Σ 1/n² with N = 10:

- S₁₀ = 1.5498, and 1/11 ≤ R₁₀ ≤ 1/10 (0.0909 ≤ R ≤ 0.1).
- The true tail is π²/6 − S₁₀ = 0.0952, inside the window.
- Bounds: 1.5498 + 0.0909 = 1.6407 ≤ π²/6 ≤ 1.6498.

![p-series boundary](assets/ch105-pseries.svg)

**Example 105.6.** Σ_{n=2}^∞ 1/(n ln n): ∫₂^∞ dx/(x ln x) = ln(ln x)|₂^∞ = ∞ → **diverges**.
**Example 105.7.** Σ 1/(n² + 1): ∫₁^∞ dx/(x² + 1) = π/2 − π/4 = π/4 finite → **converges**.

---

## 105.3 Comparison Tests (for positive terms)
**Direct Comparison.** If 0 ≤ aₙ ≤ bₙ: Σ bₙ converges ⟹ Σ aₙ converges; Σ aₙ diverges ⟹ Σ bₙ diverges.

**Limit Comparison.** If aₙ, bₙ > 0 and lim aₙ/bₙ = L with 0 < L < ∞, both series behave alike.

**Example 105.8.** Σ 1/(n² + 3) ≤ Σ 1/n² (converges) → **converges**.
**Example 105.9.** Σ_{n=2}^∞ 1/(√n − 1) ≥ Σ 1/√n (p = 1/2, diverges) → **diverges**.
**Example 105.10.** Σ (3n + 1)/(n³ + 2n):

- Compare with 1/n².
- Limit comparison: (3n + 1)/(n³ + 2n) ÷ (1/n²) → 3, so it **converges** (p = 2).

*Strategy:* For rational/radical terms, compare with the p-series made of the highest powers.

**Example 105.10b (a failed comparison).** Σ 1/(n² − 1) for n ≥ 2:

- 1/(n² − 1) > 1/n², and Σ 1/n² converges, so direct comparison says **nothing**.
- Use limit comparison instead: (1/(n² − 1))/(1/n²) → 1, so it **converges**.
- Check: the sum equals 3/4 (telescoping).

**Example 105.10c.** Σ sin²n / n²: 0 ≤ sin²n/n² ≤ 1/n² → **converges**.

---

## 105.4 Alternating Series; Absolute and Conditional Convergence
**Alternating Series Test.** If bₙ > 0, bₙ decreasing and bₙ → 0, then Σ (−1)ⁿ bₙ (or (−1)^(n+1) bₙ) **converges**.

**Error bound:** |S − S_N| ≤ b_(N+1), the first omitted term.

**Example 105.11.** 1 − 1/2 + 1/3 − 1/4 + … converges (to ln 2 ≈ 0.6931). After 10 terms S₁₀ ≈ 0.6456, within 1/11 ≈ 0.091 of the sum.

![Alternating series zigzag](assets/ch105-alternating.svg)

**Example 105.11b (how many terms?).** For Σ (−1)^(n+1)/n² we need b_(N+1) = 1/(N + 1)² < 0.001, so N + 1 ≥ 32 and **N = 31 terms** suffice. For Σ (−1)^(n+1)/n the same accuracy would need 1/(N + 1) < 0.001, i.e. N = 1000 terms — the p = 1 series is far slower.

**Absolute vs. conditional.**
- **Absolutely convergent:** Σ |aₙ| converges (then Σ aₙ converges too).
- **Conditionally convergent:** Σ aₙ converges but Σ |aₙ| diverges.
- Σ (−1)^(n+1)/n is *conditionally* convergent; Σ (−1)ⁿ/n² is *absolutely* convergent.

**Rearrangement caution.** An absolutely convergent series can be re-ordered without changing its sum. A conditionally convergent series cannot: by Riemann's theorem its terms can be re-ordered to converge to *any* number. For example, rearranging 1 − ½ + ⅓ − ¼ + … (sum ln 2) as 1 + ⅓ − ½ + ⅕ + 1/7 − ¼ + … gives (3/2) ln 2.

---

## 105.5 The Ratio Test
Let L = lim |a_(n+1)/aₙ|. If **L < 1**, Σ aₙ converges absolutely; if **L > 1** (or ∞), it diverges; if **L = 1**, the test fails.

**Why it works:** If the ratio settles near L < 1, the terms are eventually smaller than a geometric series with ratio near L.

**Example 105.12.** Σ 2ⁿ/n!: |a_(n+1)/aₙ| = 2/(n + 1) → 0 < 1 → **converges** (to e² − 1 from n = 1; e² from n = 0).
**Example 105.13.** Σ n²/3ⁿ: ratio = (n + 1)²/(3n²) → 1/3 → **converges**.
**Example 105.13b (factorial vs. power).** Σ n!/nⁿ: the ratio (n + 1)!/(n + 1)^(n+1) ÷ n!/nⁿ = (n/(n + 1))ⁿ → 1/e < 1, so it **converges**.

### The Root (Cauchy) Test
Let L = lim ⁿ√|aₙ|. If L < 1 the series converges absolutely, if L > 1 it diverges, if L = 1 it fails — exactly like the ratio test. It is best when aₙ is an n-th power.

**Example 105.13c.** Σ (n/(2n + 1))ⁿ: ⁿ√aₙ = n/(2n + 1) → 1/2 < 1 → **converges**.

**Example 105.14.** Apply the ratio test to Σ 1/n and Σ 1/n².

- Σ 1/n: ratio → 1, inconclusive (it diverges).
- Σ 1/n²: ratio → 1, inconclusive (it converges).

---

## 105.6 Power Series
A **power series** centered at c is Σ aₙ(x − c)ⁿ. There is a **radius of convergence R**: the series converges for |x − c| < R, diverges for |x − c| > R, and endpoints must be tested separately. The **interval of convergence** includes any endpoints that work.

**Example 105.15.** Find the interval of convergence of Σ (x − 2)ⁿ/(n·3ⁿ).
- Ratio: |x − 2|/3 · n/(n + 1) → |x − 2|/3 < 1 ⟹ |x − 2| < 3, so R = 3, center 2: (−1, 5).
- x = −1: Σ (−3)ⁿ/(n·3ⁿ) = Σ (−1)ⁿ/n converges (alternating).
- x = 5: Σ 1/n diverges (harmonic).
- Interval: **[−1, 5)**.

![Interval of convergence](assets/ch105-interval.svg)

**Example 105.15b (radius with a coefficient).** Σ n²xⁿ/4ⁿ:

- Ratio test: the ratio → |x|/4, so R = 4.
- At x = ±4 the terms n²(±1)ⁿ do not → 0, so both endpoints diverge: **(−4, 4)**.

**Example 105.15c (entire function).** Σ xⁿ/n!: ratio |x|/(n + 1) → 0 for every x, so **R = ∞** (this is eˣ).

**Example 105.15d (only the center).** Σ n! xⁿ: ratio (n + 1)|x| → ∞ unless x = 0, so **R = 0**.

![Radius of convergence](assets/ch105-radius.svg)

Inside the interval, power series can be **differentiated and integrated term by term**, keeping the same radius.

---

## 105.7 Taylor and Maclaurin Series
The **Taylor series** of f centered at c is
**Σ f⁽ⁿ⁾(c)/n! · (x − c)ⁿ = f(c) + f′(c)(x − c) + f″(c)/2! (x − c)² + …**
With c = 0 it is the **Maclaurin series**. The n-th degree **Taylor polynomial** Pₙ(x) uses terms through degree n.

**Why it works:** We choose the polynomial whose value and first n derivatives match f at c, so it hugs the graph near c.

**Key Maclaurin series**
| Function | Series | Converges for |
|---|---|---|
| eˣ | 1 + x + x²/2! + x³/3! + … | all x |
| sin x | x − x³/3! + x⁵/5! − x⁷/7! + … | all x |
| cos x | 1 − x²/2! + x⁴/4! − x⁶/6! + … | all x |
| 1/(1 − x) | 1 + x + x² + x³ + … | \|x\| < 1 |
| ln(1 + x) | x − x²/2 + x³/3 − x⁴/4 + … | −1 < x ≤ 1 |
| arctan x | x − x³/3 + x⁵/5 − x⁷/7 + … | −1 ≤ x ≤ 1 |

![Maclaurin polynomials of sin x](assets/ch105-taylor-sin.svg)

![Maclaurin polynomials of e^x](assets/ch105-taylor-exp.svg)

**Example 105.16 (new series from old).** Substitute x → −x²:

- Exponential: e^(−x²) = 1 − x² + x⁴/2 − x⁶/6 + … .
- Geometric: replacing x by −x² in 1/(1 − x) gives 1/(1 + x²) = 1 − x² + x⁴ − … .
- Integrate term by term: this gives arctan x.
- Differentiate 1/(1 − x): this gives 1/(1 − x)² = Σ (n + 1)xⁿ.

![Maclaurin polynomials of ln(1+x)](assets/ch105-taylor-ln.svg)

**Example 105.16b (e as a series).** Setting x = 1 in eˣ gives e = Σ 1/k! = 1 + 1 + ½ + 1/6 + … . Through k = 8 the sum is 2.71827877 (true e = 2.71828183).

**Example 105.16c (more series).** Expand four more functions.

- x·cos(x²) = x − x⁵/2 + x⁹/24 − … .
- eˣ cos x = 1 + x − x³/3 − x⁴/6 − … .
- x²eˣ = x² + x³ + x⁴/2 + x⁵/6 + … .
- ln(1 + x)/x = 1 − x/2 + x²/3 − x³/4 + … .

**Example 105.17 (series about c ≠ 0).** ln x about c = 1: f(1) = 0, f′ = 1/x → 1, f″ = −1/x² → −1, f‴ = 2/x³ → 2.
ln x = (x − 1) − (x − 1)²/2 + (x − 1)³/3 − … . So ln 1.1 ≈ 0.1 − 0.005 + 0.000333 = **0.09533** (true 0.09531).

**Example 105.18 (a limit).** (eˣ − 1 − x)/x² = (x²/2 + x³/6 + …)/x² = 1/2 + x/6 + … → **1/2**.

### The Binomial Series
For any real k and |x| < 1:
**(1 + x)^k = 1 + kx + k(k − 1)/2! x² + k(k − 1)(k − 2)/3! x³ + …**
When k is a non-negative integer the series stops: this is the **binomial theorem**, (1 + x)ⁿ = Σ C(n, r) xʳ. For other k it never stops.

**Example 105.17b.** √(1 + x) = 1 + x/2 − x²/8 + x³/16 − 5x⁴/128 + … . At x = 0.1: 1 + 0.05 − 0.00125 + 0.0000625 = **1.0488125** (true 1.0488088).
**Example 105.17c.** 1/√(1 − x²) = 1 + x²/2 + 3x⁴/8 + 5x⁶/16 + … (replace x with −x², k = −1/2). Integrating gives the series for arcsin x.

**Example 105.18b (more limits).** (x − sin x)/x³ → 1/6; (cos x − 1 + x²/2)/x⁴ → 1/24; (x − arctan x)/x³ → 1/3.

**Example 105.18c (a non-elementary integral).** ∫₀¹ sin x / x dx = ∫ (1 − x²/6 + x⁴/120 − …) = 1 − 1/18 + 1/600 − … = **0.94611** (true 0.94608). The antiderivative of e^(−x²) is also non-elementary: ∫₀¹ e^(−x²) dx = 1 − 1/3 + 1/10 − 1/42 + 1/216 − … ≈ 0.7468.

### Lagrange Error Bound
If |f⁽ⁿ⁺¹⁾(t)| ≤ M between c and x, then
**|f(x) − Pₙ(x)| ≤ M |x − c|ⁿ⁺¹ / (n + 1)!.**

**Example 105.19.** Approximate e^0.5 with P₃(0.5) = 1 + 0.5 + 0.125 + 0.0208333 = 1.64583.

- On [0, 0.5] every derivative of eˣ is ≤ e^0.5 < 2, so error ≤ 2(0.5)⁴/4! = 0.00521.
- Actual error: 0.00289.

**Example 105.19b (choosing n).** How many terms of the Maclaurin series of eˣ are needed to compute e (x = 1) within 10⁻⁵?

- Error ≤ 3/(n + 1)! < 10⁻⁵ needs (n + 1)! > 3·10⁵, so n + 1 = 9 and **n = 8**.
- Check: P₈(1) = 2.718279, error 3.06 × 10⁻⁶.

**Example 105.19c (a root).** For f(x) = √x centered at 4, P₂(x) = 2 + (x − 4)/4 − (x − 4)²/64. At x = 4.2: P₂ = 2.049375 versus √4.2 = 2.049390, error 1.5 × 10⁻⁵, within the bound M|x − 4|³/3! = (3/256)(0.008)/6 = 1.56 × 10⁻⁵ (M = max|f‴| = (3/8)·4^(−5/2) = 3/256).

![Lagrange error for e^x](assets/ch105-lagrange.svg)

![Which test?](assets/ch105-test-guide.svg)

---

## Common Mistakes
1. Using the nth-term test to *prove* convergence (aₙ → 0 does not imply convergence — see 1/n).
2. Applying geometric sum a/(1 − r) when |r| ≥ 1, or using the wrong first term.
3. Concluding anything from a ratio-test limit of 1.
4. Forgetting to test endpoints of the interval of convergence.
5. Using the alternating series test without checking that bₙ decreases to 0.
6. Using the Integral Test on terms that are not decreasing or positive.
7. Dropping factorials: the coefficient of (x − c)ⁿ is f⁽ⁿ⁾(c)/n!, not f⁽ⁿ⁾(c).
8. Using the error bound with the nth derivative instead of the (n + 1)th.

---

## Practice Sets

### Level A — Skills
1. Find the sum 4 + 4/3 + 4/9 + 4/27 + …
2. Find Σ_{n=1}^∞ 5(−1/2)^(n−1).
3. Does Σ 2n/(3n + 1) converge? Why?
4. Classify each: (a) Σ 1/n^(3/2) (b) Σ 1/√n (c) Σ 1/n^1.01.
5. Determine whether Σ 1/(n² + 4) converges.
6. Classify Σ (−1)^(n+1)/√n as absolutely convergent, conditionally convergent, or divergent.
7. Use the ratio test on Σ 3ⁿ/n!.
8. Find the radius and interval of convergence of Σ xⁿ/n².
9. Write the first four nonzero terms of the Maclaurin series for cos x.
10. Write the first four nonzero terms of the Maclaurin series for e^(−x²).

### Level B — Applications
11. A ball is dropped from 10 m and rebounds to 3/5 of its previous height each bounce. Find the total distance traveled.
12. Express 0.272727… as a fraction using a geometric series.
13. Determine whether Σ (3n + 1)/(n³ + 2n) converges.
14. How many terms of Σ (−1)^(n+1)/n² guarantee an error less than 0.001?
15. Approximate sin(0.5) with x − x³/6 and bound the error with the alternating series error bound.
16. Find the interval of convergence of Σ (x − 2)ⁿ/(n·3ⁿ).

### Level C — Challenge
17. Integrate the series of 1/(1 + x²) to obtain arctan x, and use the first four terms at x = 1 to approximate π.
18. Show that Σ_{n=2}^∞ 1/(n ln n) diverges although its terms → 0.
19. Find Σ_{n=1}^∞ n/2ⁿ by differentiating a geometric series.
20. Use Maclaurin series to evaluate lim_{x→0} (eˣ − 1 − x)/x².
21. Find Σ_{n=1}^∞ 1/(n(n + 2)).
22. Test Σ (n/(2n + 1))ⁿ with the root test.
23. Test Σ n!/nⁿ with the ratio test.
24. Find the radius of convergence of Σ n²xⁿ/4ⁿ and test the endpoints.
25. Find the Maclaurin series of x·cos(x²) through x⁹.
26. Write the first four terms of the binomial series for √(1 + x) and use it for √1.1.
27. Evaluate lim_{x→0} (x − sin x)/x³ by series.
28. Estimate ∫₀¹ sin x / x dx using three terms of its series.
29. Bound the error of √4.2 ≈ 2 + (0.2)/4 − (0.2)²/64 by the Lagrange bound (M = 3/256).
30. How many terms of Σ 1/k! guarantee e to within 10⁻⁵ (Lagrange, M = 3)?
31. Explain with an example why a conditionally convergent series cannot be freely rearranged.
32. For Σ 1/n², use the integral-test tail to bracket π²/6 after N = 10 terms.
33. Show that Σ 1/(n² − 1) (n ≥ 2) converges even though direct comparison with 1/n² fails.
34. Sum Σ_{n=1}^∞ n²/2ⁿ using xᵈ/dx twice on a geometric series.
35. Find the interval of convergence of Σ (x + 1)ⁿ/(n·2ⁿ), and the function it represents on that interval.

---

## Chapter Summary
- Geometric: Σ arⁿ = a/(1 − r) for |r| < 1. Telescoping series collapse.
- Tests: nth-term (divergence only), integral/p-series (p > 1), comparison and limit comparison, alternating series (error ≤ first omitted term), ratio (L < 1 converges, L > 1 diverges).
- Power series: radius R from the ratio test; test endpoints separately.
- Taylor: Σ f⁽ⁿ⁾(c)(x − c)ⁿ/n!; memorize eˣ, sin x, cos x, 1/(1 − x), ln(1 + x), arctan x.
- Root test: L = lim ⁿ√|aₙ|, same verdicts as the ratio test. Binomial series (1 + x)^k, |x| < 1.
- Lagrange bound: M|x − c|ⁿ⁺¹/(n + 1)!. Integral-test tails: ∫_(N+1)^∞ ≤ R_N ≤ ∫_N^∞.
- Conditionally convergent series are order-dependent; absolutely convergent ones are not.

---

## Answer Key
1. a = 4, r = 1/3 → 4/(2/3) = 6
2. a = 5, r = −1/2 → 5/(3/2) = 10/3
3. Diverges: aₙ → 2/3 ≠ 0 (nth-term test)
4. (a) converges (p = 3/2 > 1) (b) diverges (p = 1/2) (c) converges (p = 1.01)
5. Converges: 1/(n² + 4) < 1/n² (p-series, p = 2)
6. Conditionally convergent: alternating with 1/√n ↓ 0, but Σ 1/√n diverges
7. Ratio = 3/(n + 1) → 0 < 1: converges (to e³ − 1)
8. Ratio → |x|, so R = 1; at x = ±1 the series is Σ 1/n² or Σ (−1)ⁿ/n², both converge: [−1, 1]
9. 1 − x²/2 + x⁴/24 − x⁶/720
10. 1 − x² + x⁴/2 − x⁶/6
11. 10 + 2·(6/(1 − 3/5)) = 10 + 30 = 40 m
12. (27/100)/(1 − 1/100) = 27/99 = 3/11
13. Converges (limit comparison with 1/n²: limit = 3)
14. Need 1/(N + 1)² < 0.001 → N + 1 ≥ 32 → N = 31 terms
15. 0.5 − 0.020833 = 0.47917; error ≤ 0.5⁵/5! ≈ 0.00026 (actual sin 0.5 ≈ 0.47943)
16. [−1, 5)
17. 1/(1 + x²) = 1 − x² + x⁴ − …, so arctan x = x − x³/3 + x⁵/5 − …; at x = 1: π/4 ≈ 1 − 1/3 + 1/5 − 1/7 = 0.7238, so π ≈ 2.895 (slow convergence: the error in π/4 is at most 1/9, so in π at most 4/9)
18. ∫₂^∞ dx/(x ln x) = lim [ln ln x] = ∞, so by the integral test the series diverges
19. Σ nxⁿ = x/(1 − x)²; at x = 1/2: (1/2)/(1/4) = 2
20. (x²/2 + x³/6 + …)/x² → 1/2
21. ½(1 + ½) = 3/4
22. ⁿ√aₙ = n/(2n + 1) → 1/2 < 1: converges
23. Ratio = (n/(n + 1))ⁿ → 1/e < 1: converges
24. R = 4; at x = ±4 the terms n²(±1)ⁿ do not → 0, so (−4, 4)
25. x − x⁵/2 + x⁹/24
26. 1 + x/2 − x²/8 + x³/16; at x = 0.1: 1.0488125 (true 1.0488088)
27. (x³/6 − x⁵/120 + …)/x³ → 1/6
28. 1 − 1/18 + 1/600 = 0.94611 (true 0.94608)
29. ≤ (3/256)(0.2)³/6 = 1.56 × 10⁻⁵; actual 1.5 × 10⁻⁵
30. 3/(n + 1)! < 10⁻⁵ → n + 1 = 9, so terms through k = 8 (nine terms)
31. 1 − ½ + ⅓ − ¼ + … = ln 2, but 1 + ⅓ − ½ + ⅕ + 1/7 − ¼ + … → (3/2) ln 2; Σ|aₙ| diverges so Riemann's theorem allows any sum
32. S₁₀ = 1.5498; 1/11 ≤ tail ≤ 1/10, so 1.6407 ≤ π²/6 ≤ 1.6498 (true 1.6449)
33. Limit comparison with 1/n²: ratio n²/(n² − 1) → 1, converges (sum 3/4)
34. Σ n(n − 1)xⁿ⁻² = 2/(1 − x)³ so Σ n²xⁿ = x(1 + x)/(1 − x)³; at x = 1/2: (3/4)/(1/8) = 6
35. Ratio → |x + 1|/2, so R = 2, center −1: (−3, 1). At x = −3: Σ (−1)ⁿ/n converges; at x = 1: Σ 1/n diverges. Interval [−3, 1); sum = −ln(1 − (x + 1)/2) = −ln((1 − x)/2)
