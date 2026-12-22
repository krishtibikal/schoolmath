# Chapter 74 — Exponential and Logarithmic Functions
*Grade 11 · Algebra 2*

## Learning Goals
By the end of this chapter you will be able to:
- Graph exponential functions and describe growth, decay, asymptotes and intercepts.
- Use compound interest, continuous growth (e) and half-life models.
- Define the logarithm as the inverse of an exponential and convert between forms.
- Apply the product, quotient, power and change-of-base properties.
- Solve exponential and logarithmic equations, and check for extraneous solutions.
- Graph logarithmic functions and their transformations.
- Interpret parameters of exponential and logarithmic models in context.
- Prove the laws of logarithms and use them to compute with given log values.
- Describe the number e, and transform and invert exponential and logarithmic graphs.
- Solve exponential and logarithmic inequalities.

## Vocabulary
**exponential function**, **growth factor**, **decay factor**, **asymptote**, **compound interest**, **natural base e**, **half-life**, **logarithm**, **common logarithm**, **natural logarithm (ln)**, **change of base**, **extraneous solution**, **pH**.

---

## 74.1 Exponential Functions
An **exponential function** has the form **f(x) = a·bˣ** with a ≠ 0, b > 0, b ≠ 1. Here a is the initial value (at x = 0) and b is the **growth factor**: each step of 1 in x multiplies the output by b.

- b > 1: **growth**. 0 < b < 1: **decay**.
- Domain: all reals. Range: y > 0 (for a > 0). Horizontal asymptote y = 0. y-intercept (0, a).

![Growth and decay](assets/ch074-growth-decay.svg)

**The exponential family.** For b > 1 the graph rises, and the larger b is, the faster it climbs for x > 0 (and the closer it hugs the x-axis for x < 0). All graphs pass through (0, 1). The graph of y = (1/b)ˣ = b⁻ˣ is the **mirror image over the y-axis** of y = bˣ.

![Family of exponential graphs](assets/ch074-exp-family.svg)

**Transformations.** y = a·b^(x − h) + k moves the horizontal asymptote to y = k, shifts the graph right h; the range is y > k when a > 0 and y < k when a < 0.

![Transformed exponentials](assets/ch074-exp-transform.svg)

**Example 74.1b.** y = 2^(x − 1) + 3: HA y = 3, range y > 3, passes through (1, 4) and (0, 3.5). The function y = −2ˣ has range y < 0.

### The number e
Compounding more and more often, (1 + 1/n)ⁿ approaches a limit: n = 1: 2; n = 10: 2.5937; n = 100: 2.7048; n = 1000: 2.7169; n = 10⁶: 2.71828. This limit is **e ≈ 2.71828…**, an irrational number. The function **y = eˣ** is the natural exponential function (domain R, range y > 0), and its inverse is **ln x**. The basic reasons e is "natural": with A = Pe^(rt), the rate r is the instantaneous growth rate.

**Why it works:** A linear function adds the same amount each step; an exponential multiplies by the same factor. After x steps you have multiplied x times: a·b·b·…·b = a·bˣ.

**Example 74.1 — Finding the function from two points.** Through (0, 3) and (2, 12): a = 3, and 3b² = 12 gives b² = 4, b = 2. **f(x) = 3·2ˣ.**

**Example 74.2 — Percent rate.** A population of 5000 grows 3% per year: P(t) = 5000(1.03)ᵗ. A decay of 12% per year has factor 1 − 0.12 = 0.88.

### Compound interest
For principal P, annual rate r, compounded n times per year for t years: **A = P(1 + r/n)^(nt)**. Continuous compounding: **A = Pe^(rt)**, where e ≈ 2.71828.

**Example 74.3.** $1000 at 6% compounded annually for 12 years: 1000(1.06)¹² ≈ **$2012.20**.

![Compound versus simple interest](assets/ch074-compound.svg)

**Example 74.4.** $2500 at 4.5% compounded quarterly for 8 years: 2500(1.01125)³² ≈ **$3576.13**. With continuous compounding, $1000 at 5% for 10 years: 1000e^0.5 ≈ **$1648.72**.

### Half-life
**Example 74.5.** 80 mg of a substance with a 5-day half-life: A(t) = 80(½)^(t/5). After 5, 10, 15, 20 days: 40, 20, 10, 5 mg.

![Half-life decay](assets/ch074-half-life.svg)

---

## 74.2 Logarithms as Inverses
The exponential bˣ is one-to-one, so it has an inverse: the **logarithm**.

**log_b(y) = x ⟺ bˣ = y** (b > 0, b ≠ 1, y > 0).

A logarithm is an *exponent*: "log₂ 8" asks, "2 to what power gives 8?"

![A logarithm is an exponent](assets/ch074-log-meaning.svg)

Special logs: **log x** means log₁₀ x; **ln x** means logₑ x.

**Example 74.6.** log₂ 32 = 5 (2⁵ = 32); log₃(1/27) = −3; log₁₀ 0.001 = −3; log₄ 2 = ½ (4^(1/2) = 2). Always log_b 1 = 0 and log_b b = 1.

**Graphs.** Reflect y = bˣ over y = x to get y = log_b x: domain x > 0, range all reals, vertical asymptote x = 0, x-intercept (1, 0).

![Exponential and logarithm](assets/ch074-exp-log-inverse.svg)

**The logarithmic family.** For b > 1, y = log_b x is increasing and passes through (1, 0) and (b, 1); larger b gives a flatter graph. For 0 < b < 1 it is decreasing. The y-axis is a vertical asymptote.

![Family of logarithmic graphs](assets/ch074-log-family.svg)

**Inverse relation.** Because f(x) = bˣ and g(x) = log_b x undo each other: log_b(bˣ) = x for all real x, and **b^(log_b x) = x** for x > 0. Hence the inverse of f(x) = 2ˣ + 1 is found by x = 2ʸ + 1 → y = log₂(x − 1): **f⁻¹(x) = log₂(x − 1)**, domain x > 1.

**Example 74.7 — Transformations.** y = log₂(x − 3) + 1: shift right 3, up 1. Domain **x > 3**, VA x = 3, passes through (4, 1) since log₂ 1 = 0.

---

## 74.3 Properties of Logarithms
Because logs are exponents, exponent rules become log rules.

![Properties of logarithms](assets/ch074-log-properties.svg)

**Why they work.** Let M = bᵖ and N = bᵠ (so log M = p, log N = q). Then MN = bᵖ⁺ᵠ, hence log(MN) = p + q = log M + log N. For the quotient, M/N = bᵖ⁻ᵠ, so log(M/N) = p − q = log M − log N. For the power rule, Mᵏ = bᵏᵖ, so log(Mᵏ) = kp. Also b⁰ = 1 gives **log_b 1 = 0**, and b¹ = b gives **log_b b = 1**.

**Change of base.** Let x = log_b M. Then bˣ = M; taking ln of both sides: x ln b = ln M, so **log_b M = ln M / ln b**.

**Example 74.8 — Expanding.** log₂(8x³/y) = log₂ 8 + 3 log₂ x − log₂ y = **3 + 3 log₂ x − log₂ y**.

**Example 74.9 — Condensing.** 2 log x + log y − 3 log z = **log(x²y/z³)**.

**Example 74.10.** log₅ 20 = ln 20/ln 5 ≈ 3.0/1.609 ≈ **1.861**. Two consequences of change of base: log_a b · log_b a = 1, and log_(bᵐ)(Mⁿ) = (n/m) log_b M.

**Example 74.10b — Using given values.** Given log 2 ≈ 0.3010 and log 3 ≈ 0.4771: log 6 = log 2 + log 3 ≈ **0.7781**; log 12 = 2 log 2 + log 3 ≈ **1.0791**; log 5 = log(10/2) = 1 − 0.3010 = **0.6990**. The number 2⁵⁰ has 50 log 2 ≈ 15.05 so its characteristic is 15: **16 digits**.

---

## 74.4 Solving Exponential and Logarithmic Equations
**Exponential equations.** (1) Same base: equate exponents. (2) Otherwise take a log of both sides.

**Example 74.11.** 2ˣ = 32 → **x = 5**. 3^(x−1) = 81 → x − 1 = 4 → **x = 5**. 5^(2x) = 1/25 → 2x = −2 → **x = −1**.

**Example 74.12.** 4ˣ = 7 → x = ln 7/ln 4 ≈ **1.404**.

**Example 74.13.** 3^(x+1) = 2^(x+3): (x + 1)ln 3 = (x + 3)ln 2 → x(ln 3 − ln 2) = 3 ln 2 − ln 3 → x = (3 ln 2 − ln 3)/ln 1.5 ≈ **2.419**.

**Example 74.14 — Quadratic form.** 2^(2x) − 5·2ˣ + 4 = 0. Let u = 2ˣ: u² − 5u + 4 = 0 → u = 1 or 4 → **x = 0 or 2**.

**Logarithmic equations.** Rewrite in exponential form, or combine logs; then **check the domain** (arguments must be positive).

**Example 74.15.** log₃(x + 2) = 4 → x + 2 = 81 → **x = 79**.

**Example 74.16.** log₂ x + log₂(x − 2) = 3 → log₂[x(x − 2)] = 3 → x² − 2x = 8 → (x − 4)(x + 2) = 0.

- x = −2 makes log₂(−2) undefined (extraneous).
- **x = 4.**

### Inequalities
For b > 1, bˣ and log_b x are increasing, so the inequality direction is kept; for 0 < b < 1 the direction **reverses**.

**Example 74.16b.** 2ˣ > 16 → **x > 4**. (½)ˣ > 8 → 2⁻ˣ > 2³ → −x > 3 → **x < −3**. log₂(x − 1) < 3 → 0 < x − 1 < 8 (domain first!) → **1 < x < 9**.

### Applications
**Example 74.17 — Doubling time.** 1.07ᵗ = 2 → t = ln 2/ln 1.07 ≈ **10.2 years**.

**Example 74.18 — Half-life.** 120 g with half-life 8 days: A = 120(½)^(t/8).

- After 20 days: 120(½)^2.5 ≈ **21.2 g**.
- To reach 15 g: (½)^(t/8) = 1/8 → t/8 = 3 → **24 days**.

**Example 74.19 — pH.** pH = −log[H⁺].

- If [H⁺] = 3.2 × 10⁻⁴, pH = −log(3.2 × 10⁻⁴) ≈ **3.49**.
- Conversely pH 8.2 gives [H⁺] = 10⁻⁸·² ≈ 6.31 × 10⁻⁹.

**Example 74.20 — Earthquakes.** Magnitude M = log(I/I₀). Each increase of 1 in M multiplies intensity by 10, so magnitude 7 is 10² = **100 times** magnitude 5.

---

## Common Mistakes
- log(M + N) ≠ log M + log N.
- Forgetting that arguments of logs must be positive; always check log equations.
- Writing log_b M / log_b N as log_b(M/N). They differ.
- Using growth factor 0.05 instead of 1.05 for a 5% increase.
- Treating 2^(x+3) = 2ˣ + 8. Correct: 2^(x+3) = 8·2ˣ.
- Reversing the inequality incorrectly: it flips only when the base is between 0 and 1.
- Writing log(M)·log(N) = log(M + N), or ln(x²) = (ln x)² — the correct rule is ln(x²) = 2 ln x for x > 0 (and 2 ln|x| in general).

---

## Practice Sets

### Level A — Skills
1. Evaluate log₂ 32, log₃(1/27), log₁₀ 0.001, log₄ 2.
2. Write 5³ = 125 in log form and log₇ 49 = 2 in exponential form.
3. Expand log₂(8x³/y).
4. Write 2 log x + log y − 3 log z as one logarithm.
5. Solve 2ˣ = 32; 3^(x−1) = 81; 5^(2x) = 1/25.
6. Solve 4ˣ = 7 (3 decimals).
7. Solve log₃(x + 2) = 4.
8. Solve log₂ x + log₂(x − 2) = 3.
9. Solve 5e^(2x) = 40 (3 decimals).
10. Give the domain, asymptote and a point for y = log₂(x − 3) + 1.
11. Use change of base to evaluate log₅ 20 (3 decimals).

### Level B — Applications
12. $2500 at 4.5% compounded quarterly for 8 years. Find the balance.
13. $1000 at 5% compounded continuously for 10 years. Find the balance.
14. How long for money to double at 7% annual interest?
15. A 120 g sample has half-life 8 days. Find the amount after 20 days and the time to reach 15 g.
16. A population of 5000 grows 3% per year. When will it reach 8000?
17. (a) Find the pH when [H⁺] = 3.2 × 10⁻⁴. (b) Find [H⁺] when pH = 8.2.
18. An exponential function passes through (0, 3) and (2, 12). Find it.

### Level C — Challenge
19. How many times more intense is a magnitude 7 earthquake than a magnitude 5 (M = log(I/I₀))?
20. Solve 2^(2x) − 5·2ˣ + 4 = 0.
21. Prove log_b(Mᵖ) = p log_b M.
22. Solve 3^(x+1) = 2^(x+3) to three decimals.
23. Prove log_b(M/N) = log_b M − log_b N and b^(log_b x) = x (x > 0).
24. Given log 2 = 0.3010 and log 3 = 0.4771, find log 12, log 5 and log 1.5. How many digits does 2⁵⁰ have?
25. Solve (a) 2ˣ > 16; (b) (½)ˣ > 8; (c) log₂(x − 1) < 3.
26. Find the inverse of f(x) = 2ˣ + 1 and give its domain.
27. Solve ln x + ln(x − 1) = ln 6 and find the domain of y = ln(x² − 4).
28. Solve e^(2x) − 3eˣ + 2 = 0.
29. Describe y = 2^(x − 1) + 3: asymptote, range and two points. Compare with y = −2ˣ.
30. Show that log_a b · log_b a = 1 and compute log₈ 32.

---

## Chapter Summary
- f(x) = a·bˣ: b > 1 growth, 0 < b < 1 decay; asymptote y = 0.
- A = P(1 + r/n)^(nt); A = Pe^(rt).
- log_b y = x ⟺ bˣ = y; logs are exponents.
- Product → sum, quotient → difference, power → multiplier; log_b M = ln M/ln b.
- Solve exponentials by matching bases or taking logs; solve log equations by converting or condensing, then check the domain.

---

## Answer Key
1. **5; −3; −3; ½**.
2. **log₅ 125 = 3**; **7² = 49**.
3. **3 + 3 log₂ x − log₂ y**.
4. **log(x²y/z³)**.
5. **x = 5; x = 5; x = −1**.
6. ln 7/ln 4 ≈ **1.404**.
7. **x = 79**.
8. x² − 2x − 8 = 0 → x = 4 (−2 rejected). **x = 4**.
9. e^(2x) = 8 → x = ln 8/2 ≈ **1.040**.
10. Domain **x > 3**; VA **x = 3**; point **(4, 1)**.
11. **≈ 1.861**.
12. 2500(1.01125)³² ≈ **$3576.13**.
13. 1000e^0.5 ≈ **$1648.72**.
14. ln 2/ln 1.07 ≈ **10.2 years**.
15. 120(½)^2.5 ≈ **21.2 g**; **24 days**.
16. 1.03ᵗ = 1.6 → t = ln 1.6/ln 1.03 ≈ **15.9 years**.
17. (a) **≈ 3.49**; (b) **≈ 6.31 × 10⁻⁹**.
18. **f(x) = 3·2ˣ**.
19. **100 times**.
20. **x = 0 or x = 2**.
21. Let x = log_b M, so bˣ = M. Then Mᵖ = (bˣ)ᵖ = b^(px), so log_b(Mᵖ) = px = p log_b M. ∎
22. **x ≈ 2.419**.
23. M = bᵖ, N = bᵠ → M/N = bᵖ⁻ᵠ → log(M/N) = p − q ∎. Let y = log_b x so by = x; then b^(log_b x) = bʸ = x ∎.
24. log 12 ≈ **1.0791**; log 5 = 1 − 0.3010 = **0.6990**; log 1.5 = log 3 − log 2 ≈ **0.1761**; 2⁵⁰: 50 × 0.3010 = 15.05 → **16 digits**.
25. (a) **x > 4**; (b) **x < −3**; (c) **1 < x < 9**.
26. **f⁻¹(x) = log₂(x − 1)**, domain **x > 1**.
27. x(x − 1) = 6 → x = 3 or −2; −2 rejected: **x = 3**. Domain of ln(x² − 4): **x < −2 or x > 2**.
28. u = eˣ: u² − 3u + 2 = 0 → u = 1 or 2 → **x = 0 or x = ln 2 ≈ 0.693**.
29. HA **y = 3**, range **y > 3**, points **(1, 4), (0, 3.5)**; y = −2ˣ has HA y = 0 and range y < 0.
30. (ln b/ln a)(ln a/ln b) = 1 ∎. log₈ 32 = (5 ln 2)/(3 ln 2) = **5/3**.
