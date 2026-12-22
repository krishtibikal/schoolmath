# Chapter 107 — Confidence Intervals and Hypothesis Testing
*Grade 12 (Advanced)*

## Learning Goals
By the end of this chapter you will be able to:
- Explain how a sample statistic varies from sample to sample (sampling distribution).
- Compute the standard error of a sample proportion and of a sample mean.
- Build and interpret confidence intervals for a proportion, a mean, and a difference of proportions.
- Choose a sample size to achieve a desired margin of error.
- State null and alternative hypotheses and carry out z and t tests.
- Interpret a p-value correctly and compare it with a significance level α.
- Describe Type I and Type II errors and the power of a test.
- Decide rigorously between a z procedure and a t procedure, and explain why the t distribution is needed.
- Use t* tables and technology for confidence intervals and tests for one mean, paired data, and two means.
- Check the conditions for each procedure, including what "approximately normal" means for small n.

## Vocabulary
**population**, **parameter**, **sample**, **statistic**, **sampling distribution**, **standard error**, **Central Limit Theorem**, **confidence interval**, **confidence level**, **margin of error**, **critical value**, **null hypothesis**, **alternative hypothesis**, **test statistic**, **p-value**, **significance level**, **Type I error**, **Type II error**, **power**, **degrees of freedom**, **t distribution**, **Bessel's correction**, **paired data**, **robust**, **pooled proportion**.

---

## 107.1 Sampling Distributions
A **parameter** describes a population (p, μ); a **statistic** describes a sample (p̂, x̄). Different random samples give different statistics. The pattern of those values is the **sampling distribution**.

For a random sample of size n (and n small relative to the population):

| Statistic | Mean | Standard deviation (standard error) |
|---|---|---|
| Sample proportion p̂ | p | √(p(1 − p)/n) |
| Sample mean x̄ | μ | σ/√n |

**Why it works:** averaging cancels out random ups and downs, so larger samples vary less — the spread shrinks like 1/√n.

The **Central Limit Theorem** says that for large n, the sampling distribution of x̄ (or p̂) is approximately normal, no matter the shape of the population. For p̂ the rule of thumb is np ≥ 10 and n(1 − p) ≥ 10.

**Example 107.1.** If 60% of voters favor a measure and we poll n = 100:

- p̂ has mean 0.60
- Standard deviation: √(0.6·0.4/100) = √0.0024 ≈ **0.049**
- About 95% of polls land within 2(0.049) ≈ 0.098 of 0.60

![Sampling distribution of the sample proportion](assets/ch107-sampling.svg)

**Population vs. sample.** Some books define the variance of data as σ² = Σ(xᵢ − x̄)²/n. That is the **population** (divide-by-n) formula. In inference we use the **sample** standard deviation s with divisor **n − 1** (Bessel's correction), because the deviations are measured from x̄ rather than from the unknown μ and so come out too small on average. For data 4, 6, 8, 10: σ = 2.236 but s = 2.582.

**Example 107.1b (sampling a mean).** A population has σ = 12.

- Samples of n = 36 have SE = 12/6 = **2**
- Samples of n = 144 have SE = **1**
- Quadrupling n halves SE

---

## 107.2 Confidence Intervals for a Proportion
Since p is unknown, we estimate the standard error with p̂: **SE = √(p̂(1 − p̂)/n)**. A **confidence interval** is

**p̂ ± z* · SE**, where z* is the critical value for the confidence level.

| Confidence level | 90% | 95% | 99% |
|---|---|---|---|
| z* | 1.645 | 1.96 | 2.576 |

![Critical value 1.96 leaves 95% in the middle](assets/ch107-zstar.svg)

**Conditions:** random sample; independent observations (n < 10% of the population); at least 10 successes and 10 failures.

**Example 107.2.** In a random sample of 400 voters, 220 favor a proposal. p̂ = 220/400 = 0.55; SE = √(0.55·0.45/400) ≈ 0.0249; margin of error = 1.96 × 0.0249 ≈ 0.0488.
95% CI: 0.55 ± 0.049 = **(0.501, 0.599)**.

### What "95% confident" means
It describes the **method**: if we repeated the sampling many times and built an interval each time, about 95% of the intervals would capture the true p. A single interval either contains p or it does not; we do **not** say "there is a 95% chance p is in this interval."

![Twenty simulated 95% intervals](assets/ch107-intervals.svg)

### Choosing the sample size
The margin of error is m = z*√(p̂(1 − p̂)/n). Solving for n: **n = (z*/m)² · p̂(1 − p̂)**. If no estimate of p̂ is known, use p̂ = 0.5 (the worst case, giving the largest n) and round **up**.

**Example 107.3.** For m = 0.03 at 95% confidence: n = (1.96/0.03)² · 0.25 ≈ 1067.1 → **1,068** people.
Halving the margin of error requires **4 times** as many people, because n ∝ 1/m².

### Difference of two proportions
**Pooled proportion.** For a *test* of H₀: p₁ = p₂, the null says both groups share one p, so we estimate it by pooling: p̂ = (x₁ + x₂)/(n₁ + n₂), and SE = √(p̂(1 − p̂)(1/n₁ + 1/n₂)). For a *confidence interval* we do not pool.

**Example 107.4.** In a randomized experiment, 45 of 100 patients improved with treatment and 30 of 100 with placebo. Difference p̂₁ − p̂₂ = 0.15.
SE = √(0.45·0.55/100 + 0.30·0.70/100) = √0.004575 ≈ 0.0676.
95% CI: 0.15 ± 1.96(0.0676) = 0.15 ± 0.133 = **(0.017, 0.283)**. Zero is not in the interval, so the data suggest the treatment really helps (randomization lets us attribute the difference to treatment).

---

## 107.3 Confidence Intervals for a Mean — and When to Use z or t
### Why z is not enough
If σ were known, the statistic z = (x̄ − μ)/(σ/√n) would be exactly standard normal when the population is normal. But σ is almost never known, so we substitute s. Now both x̄ *and* s change from sample to sample. The ratio

**t = (x̄ − μ)/(s/√n)**

has an extra source of variability (the denominator), and especially for small n it is sometimes large simply because s happened to be small. The resulting distribution, discovered by W. S. Gosset ("Student") in 1908, is the **t distribution with n − 1 degrees of freedom**. It is symmetric and centered at 0 like the normal curve, but has **heavier tails**, so critical values are larger. As df → ∞, t → z.

**Degrees of freedom.** The n deviations xᵢ − x̄ always sum to 0, so only n − 1 of them are free; s² uses n − 1 degrees of freedom.

![t distributions versus the normal curve](assets/ch107-t-vs-z.svg)

### The decision rule
| Situation | Procedure | Why |
|---|---|---|
| Mean, **σ known**, population normal (any n) *or* n large | **z**: x̄ ± z*σ/√n | σ is a fixed number, no extra variability |
| Mean, **σ unknown**, population roughly normal (any n) | **t**, df = n − 1 | s varies from sample to sample |
| Mean, **σ unknown**, n large (≥ 30), no extreme outliers | **t** (z is a close approximation, but t is still the correct choice) | CLT handles shape; t handles s |
| Mean, σ unknown, n small and population clearly skewed or with outliers | **neither** is reliable | consider a transformation or a non-parametric method |
| **Proportion** p | **z** always | for a Bernoulli population σ = √(p(1 − p)) is determined by p, so there is no separate σ to estimate |

**The common trap.** "n ≥ 30, so use z" is a shortcut; strictly, for a mean with σ unknown use **t at every n**. At n ≥ 30 the two answers are nearly identical (t* = 2.045 versus 1.96 at df = 29), so the shortcut does little harm, but at n = 10 it understates the margin by about 13%.

![Decision flowchart: z or t](assets/ch107-z-or-t.svg)

### Critical values t*
| df | 80% | 90% | 95% | 99% |
|---|---|---|---|---|
| 4 | 1.533 | 2.132 | 2.776 | 4.604 |
| 9 | 1.383 | 1.833 | 2.262 | 3.250 |
| 15 | 1.341 | 1.753 | 2.131 | 2.947 |
| 24 | 1.318 | 1.711 | 2.064 | 2.797 |
| 29 | 1.311 | 1.699 | 2.045 | 2.756 |
| 60 | 1.296 | 1.671 | 2.000 | 2.660 |
| 120 | 1.289 | 1.658 | 1.980 | 2.617 |
| ∞ (z*) | 1.282 | 1.645 | 1.960 | 2.576 |

(Two-sided confidence C leaves (1 − C)/2 in each tail; here "90%" uses the 0.95 quantile.)

![t* for df = 9](assets/ch107-tstar.svg)

### Confidence interval for a mean
**x̄ ± t* · s/√n**, df = n − 1.

**Conditions:** (1) random sample or randomized experiment; (2) independence, n < 10% of the population when sampling without replacement; (3) **normality**: if n < 15 the data must look close to normal (no outliers, no marked skew); if 15 ≤ n < 40 moderate skew is acceptable but not outliers; if n ≥ 40 the CLT usually makes the procedure safe, apart from extreme outliers. Always plot the data.

**Example 107.5.** A sample of n = 16 batteries has mean life x̄ = 52 hours, s = 8. df = 15, and t* = 2.131 for 95%.
SE = 8/√16 = 2; margin = 2.131 × 2 = 4.262.
95% CI: **(47.74, 56.26)** hours.

**Example 107.5b (z and t on the same data).** n = 12 test scores: x̄ = 50.8, s = 4.2. SE = 4.2/√12 = 1.2124.
- **t interval** (df = 11, t* = 2.201): 50.8 ± 2.668 = **(48.13, 53.47)**.
- **z interval** (z* = 1.96, treating s as σ): 50.8 ± 2.376 = (48.42, 53.18) — *too narrow*, it captures the true mean less than 95% of the time.

**Example 107.5c (σ known).** A scale has known σ = 12 g. A sample of n = 36 gives x̄ = 54.

- Because σ is known, use z: SE = 2
- 95% CI = 54 ± 3.92 = **(50.08, 57.92)**
- Sample size for margin 2 g: n = (1.96·12/2)² = 138.3 → **139**

**Example 107.5d (n large, σ unknown).** n = 40, x̄ = 72, s = 10.

- t* (df = 39) = 2.023: (68.80, 75.20)
- With z*: (68.90, 75.10)
- Almost identical, but the t interval is the correct one

**Example 107.5e (small n, 90%).** n = 9, x̄ = 5.2, s = 0.6, t* (df = 8) = 1.860.

- Interval: 5.2 ± 1.860(0.2)
- **= (4.83, 5.57)**


### Paired data and two means
**Paired t.** When each subject gives two measurements (before/after), analyze the differences d as one sample: t = d̄/(s_d/√n), df = n − 1.

**Example 107.5f.** 10 students' score changes have mean d̄ = 2.1, s_d = 3.0.

- SE = 0.9487
- t = **2.21**, df = 9
- Two-sided p ≈ **0.054**
- 95% CI: 2.1 ± 2.262(0.9487) = **(−0.05, 4.25)**

**Two independent means (Welch).** t = (x̄₁ − x̄₂)/√(s₁²/n₁ + s₂²/n₂) with df from technology (approximately min(n₁ − 1, n₂ − 1) by hand).

**Example 107.5g.** Group 1: x̄ = 82, s = 9, n = 15. Group 2: x̄ = 76, s = 11, n = 12.

- SE = √(81/15 + 121/12) = 3.935
- t = 6/3.935 = **1.52**
- Welch p ≈ **0.14**, so no significant difference at 0.05

---

## 107.4 Hypothesis Testing
A **significance test** asks whether sample data are consistent with a claim.

1. **State hypotheses.** H₀ (null): "no effect / equals the claimed value", e.g. H₀: p = 0.5. Hₐ (alternative): what we suspect — one-sided (p > 0.5, or p < 0.5) or two-sided (p ≠ 0.5).
2. **Check conditions** and choose the test.
3. **Compute the test statistic:** test statistic = (statistic − null value) ÷ SE under H₀.
4. **Find the p-value:** the probability, **assuming H₀ is true**, of getting a result at least as extreme as the one observed.
5. **Conclude in context:** if p-value ≤ α (commonly 0.05), reject H₀ (statistically significant); otherwise fail to reject H₀.

**Why it works:** this is proof by "probabilistic contradiction". If H₀ makes our data very unlikely, we doubt H₀. We never "prove" H₀; we just lack enough evidence against it.

![Rejection regions](assets/ch107-rejection.svg)

### One-proportion z-test
z = (p̂ − p₀) / √(p₀(1 − p₀)/n). Note: the standard error uses **p₀** (the null value), not p̂.

**Example 107.6.** Is a coin fair? In 100 flips we see 60 heads. H₀: p = 0.5, Hₐ: p ≠ 0.5.
SE = √(0.25/100) = 0.05; z = (0.60 − 0.50)/0.05 = **2.00**.
Two-sided p-value = 2 × P(Z > 2) = 2(0.0228) ≈ **0.0455**. Since 0.0455 < 0.05, reject H₀: there is statistically significant evidence the coin is not fair (though barely).

![p-value shading](assets/ch107-pvalue.svg)

**Example 107.7 (one-sided).** A school claims 30% of students walk to school. A sample of 200 finds 72 walkers (p̂ = 0.36). Suspect more. H₀: p = 0.3, Hₐ: p > 0.3.
SE = √(0.3·0.7/200) ≈ 0.0324; z = 0.06/0.0324 ≈ **1.85**; p-value = P(Z > 1.85) ≈ **0.032**. At α = 0.05 reject H₀.

### One-sample t-test for a mean
t = (x̄ − μ₀)/(s/√n), with df = n − 1.

**Example 107.8.** H₀: μ = 100, Hₐ: μ ≠ 100. A sample of n = 25 has x̄ = 106, s = 15.

- SE = 15/5 = 3
- t = 6/3 = **2.00**, df = 24
- Two-sided p-value ≈ **0.057** > 0.05, so we **fail to reject** H₀
- (A z-test with the same numbers would give p = 0.0455 — the t distribution's heavier tails make the test more cautious.)

**Example 107.8b (σ known, z-test).** H₀: μ = 100 with *known* σ = 15, n = 36, x̄ = 103.

- z = 3/2.5 = **1.20**
- Two-sided p = **0.230**
- Fail to reject

**Example 107.8c (z versus t, same data).** n = 12, x̄ = 50.8, s = 4.2, H₀: μ = 48.

- Statistic = 2.8/1.2124 = **2.31**
- The correct t test (df = 11) gives p = **0.041**
- The incorrect z test gives p = 0.021
- At α = 0.05 both reject here, but the z p-value is only half the true one, an overstatement of the evidence

**Example 107.8d (one-sided t).** H₀: μ = 5 vs Hₐ: μ > 5, n = 9, x̄ = 5.2, s = 0.6.

- t = 0.2/0.2 = **1.00**, df = 8
- p = **0.173**
- Fail to reject

### Link between intervals and tests
A two-sided test at level α rejects H₀: p = p₀ exactly when p₀ falls outside the (1 − α) confidence interval (this match is exact for means and approximate for proportions).

**Example 107.9.** The 95% CI for the batteries in Example 107.5 is (47.74, 56.26). A test of H₀: μ = 60 would be rejected at α = 0.05, since 60 lies outside the interval.

---

## 107.5 Errors and Power
Our decision can be wrong in two ways.

![Type I and Type II errors](assets/ch107-errors.svg)

- **Type I error:** rejecting a true H₀ (a "false alarm"). Its probability is α.
- **Type II error:** failing to reject a false H₀ (a "miss"). Its probability is β.
- **Power** = 1 − β = probability of correctly rejecting a false H₀.

**Example 107.10 (Type I/II in context).** A drug trial tests H₀: the drug has no effect. Type I error: concluding the drug works when it does not (patients take a useless drug). Type II error: concluding no evidence when it does work (a good drug is abandoned).

**How to increase power:** larger n, larger α, a bigger true effect, smaller variability. Power cannot be improved by only lowering α, which raises β.

**Example 107.11 (power).** Test H₀: p = 0.5 versus Hₐ: p > 0.5 with n = 100, α = 0.05.

- Rejection cutoff: reject if p̂ > 0.5 + 1.645(0.05) = 0.582
- If the true p is 0.6, then SE = √(0.6·0.4/100) ≈ 0.049
- Power = P(p̂ > 0.582) = P(Z > (0.582 − 0.6)/0.049) = P(Z > −0.37) ≈ **0.64**

---

## Common Mistakes
1. Saying "there is a 95% probability that p is in this interval." The 95% describes the procedure.
2. Interpreting the p-value as the probability that H₀ is true. It is P(data this extreme | H₀).
3. "Accepting H₀" instead of "failing to reject H₀".
4. Using p̂ instead of p₀ in the standard error of a one-proportion z-test.
5. Using z instead of t for a mean when σ is unknown (and using t for a proportion, where z is the right choice).
6. Using n instead of n − 1 in s, or using the wrong degrees of freedom.
7. Confusing statistical significance with practical importance: a huge sample can make a trivial difference significant.
8. Running many tests and reporting only the significant ones — with 20 true nulls at α = 0.05, about one false positive is expected.
9. Rounding the required sample size down instead of up.

---

## Practice Sets

### Level A — Skills
1. If p = 0.6 and n = 100, give the mean and standard deviation of p̂.
2. In a random sample of 200 people, 130 support a policy. Find 90%, 95% and 99% confidence intervals for the population proportion.
3. A sample of n = 25 has x̄ = 74 and s = 10. Find a 95% confidence interval for μ (t* = 2.064).
4. What sample size gives a margin of error at most 0.04 at 90% confidence, with no prior estimate of p?
5. Write H₀ and Hₐ for (a) a manufacturer claims batteries last 10 hours on average, and you suspect less; (b) testing whether a coin is fair.
6. A z-test for a mean (σ = 12 known) has n = 36, x̄ = 54, H₀: μ = 50 vs Hₐ: μ ≠ 50. Find z, the p-value, and the conclusion at α = 0.05.
7. H₀: p = 0.2, Hₐ: p > 0.2; a sample of 150 has p̂ = 0.28. Find z and the p-value.
8. A p-value is 0.03. State the conclusion at α = 0.05 and at α = 0.01.

### Level B — Applications
9. In a sample of 900 shoppers, 540 prefer brand X. Find a 95% confidence interval for the proportion who prefer X.
10. A pollster wants a margin of error of 3% at 99% confidence. How many people must be surveyed?
11. Claim: mean fill is 52 oz. A sample of 16 cans has x̄ = 48.5, s = 6. Test H₀: μ = 52 vs Hₐ: μ < 52 at α = 0.05 (the p-value is about 0.017).
12. Group A: 45 successes in 100; group B: 30 in 100. Find a 95% CI for pₐ − p_b and say whether it suggests a real difference.
13. In a randomized experiment, 60 of 100 patients on drug and 45 of 100 on placebo improved. Test H₀: p₁ = p₂ vs Hₐ: p₁ ≠ p₂ using the pooled proportion.
14. A smoke detector tests H₀: no fire. Describe Type I and Type II errors in context and say which is more costly.
15. Using n = 100, α = 0.05, one-sided test of H₀: p = 0.5, find the power when the true p is 0.6.

### Level C — Challenge
16. Explain why cutting the margin of error to one third requires nine times the sample size.
17. A student says, "My 95% CI for p is (0.42, 0.51), so p is in there with 95% probability." Correct the statement.
18. If you run 20 independent tests at α = 0.05 on true null hypotheses, what is the probability of at least one false positive?
19. A 95% CI for p is (0.52, 0.60). What does it say about a two-sided test of H₀: p = 0.5 at α = 0.05? What about H₀: p = 0.55?

20. For each, say z or t and why: (a) CI for mean, n = 10, σ unknown, dotplot symmetric; (b) test for a mean with σ = 8 known, n = 25, population normal; (c) CI for a proportion, 60 of 150 successes; (d) mean, n = 200, σ unknown, mild skew; (e) mean, n = 8, strongly skewed with an outlier.
21. n = 12, x̄ = 50.8, s = 4.2. Find the 95% t interval and the (incorrect) z interval. Which is wider and why?
22. Find t* for 95% confidence with df = 4, 9, 24 and 120 and compare to 1.96.
23. n = 9, x̄ = 5.2, s = 0.6. Test H₀: μ = 5 against Hₐ: μ > 5.
24. A sample of 10 paired differences has mean 2.1 and s = 3.0. Test for a nonzero mean difference and give a 95% CI.
25. Group 1: x̄ = 82, s = 9, n = 15; Group 2: x̄ = 76, s = 11, n = 12. Compute the Welch t and judge significance.
26. Data 4, 6, 8, 10: compute the population σ and the sample s. Why do they differ?
27. A population σ = 12 is known. Sample size so that a 95% CI has margin 2.
28. n = 40, x̄ = 72, s = 10. Compare 95% t and z intervals.
29. A z-test and a t-test are run on n = 12, x̄ = 50.8, s = 4.2, H₀: μ = 48. Compare p-values.
30. Explain why a CI for a proportion uses z* even though σ is estimated from p̂.
31. A random sample of 200 has 62 successes. Test H₀: p = 0.3 vs Hₐ: p ≠ 0.3 and check the conditions.
32. A power calculation: H₀: μ = 100, σ = 15, n = 25, Hₐ: μ = 106, one-sided α = 0.05. Find the power.

---

## Chapter Summary
- SE(p̂) = √(p(1−p)/n); SE(x̄) = σ/√n. Larger n → smaller spread.
- CI = statistic ± critical value × SE. z* = 1.645, 1.96, 2.576 for 90%, 95%, 99%.
- n = (z*/m)² p̂(1 − p̂); use p̂ = 0.5 if unknown; round up.
- Means with unknown σ: use t with df = n − 1 (at every n; z only when σ is truly known). Proportions: always z. Small n requires near-normal data.
- t distributions have heavier tails than z; t* > z*, converging as df → ∞. s uses divisor n − 1.
- Paired data: one-sample t on the differences. Two means: Welch t. Two proportions test: pooled p̂.
- Test steps: hypotheses → conditions → test statistic → p-value → conclusion in context.
- Small p-value (≤ α) → reject H₀. The p-value is P(data | H₀), not P(H₀ | data).
- Type I error probability = α; Type II = β; power = 1 − β.

---

## Answer Key
1. Mean **0.60**; SD √0.0024 ≈ **0.049**.
2. p̂ = 0.65, SE ≈ 0.0337. 90%: **(0.595, 0.705)**; 95%: **(0.584, 0.716)**; 99%: **(0.563, 0.737)**.
3. SE = 10/5 = 2; 74 ± 2.064(2) = **(69.87, 78.13)**.
4. (1.645/0.04)² · 0.25 ≈ 422.8 → **423**.
5. (a) H₀: μ = 10, Hₐ: μ < 10. (b) H₀: p = 0.5, Hₐ: p ≠ 0.5.
6. SE = 12/6 = 2; z = **2.00**; p-value ≈ **0.0455**; reject H₀ (significant at 0.05).
7. SE = √(0.2·0.8/150) ≈ 0.0327; z ≈ **2.45**; p-value ≈ **0.0072**.
8. At α = 0.05: reject H₀. At α = 0.01: fail to reject H₀.
9. p̂ = 0.60, SE ≈ 0.0163; **(0.568, 0.632)**.
10. (2.576/0.03)² · 0.25 ≈ 1843.3 → **1,844**.
11. Test the mean fill:
   - t = (48.5 − 52)/(6/4) ≈ **−2.33**, df = 15
   - p ≈ **0.017** < 0.05 → reject H₀
   - Evidence the mean fill is below 52 oz
12. **(0.017, 0.283)**; 0 is outside, so it suggests pₐ > p_b.
13. Two-proportion z-test:
   - Pooled p̂ = 105/200 = 0.525
   - SE = √(0.525·0.475·(2/100)) ≈ 0.0706
   - z = 0.15/0.0706 ≈ **2.12**
   - p ≈ **0.034** → reject H₀ at 0.05
14. Type I: alarm sounds with no fire (false alarm, annoying). Type II: no alarm during a real fire (dangerous). **Type II** is far more costly.
15. Reject if p̂ > 0.582; z = (0.582 − 0.6)/0.049 ≈ −0.37; power = P(Z > −0.37) ≈ **0.64**.
16. m ∝ 1/√n, so m/3 needs √n × 3, i.e. n × 9.
17. The interval is a fixed pair of numbers; p is fixed and either in it or not. Correct: "We are 95% confident that p is between 0.42 and 0.51, meaning the method captures p in 95% of samples."
18. 1 − 0.95²⁰ ≈ **0.642**.
19. 0.50 is outside the interval → **reject** H₀: p = 0.5. 0.55 is inside → **fail to reject** H₀: p = 0.55.
20. (a) t, σ unknown, symmetric data. (b) z, σ known and population normal. (c) z, proportion. (d) t (n large, mild skew OK). (e) neither: n is small and the data are strongly skewed with an outlier.
21. t: 50.8 ± 2.201(1.2124) = **(48.13, 53.47)**; z: **(48.42, 53.18)**. The t interval is wider because it allows for the extra uncertainty in s.
22. 2.776, 2.262, 2.064, 1.980; each exceeds 1.96 with the gap shrinking as df grows.
23. t = 1.00, df = 8, p ≈ **0.173**; fail to reject.
24. t = 2.1/0.9487 = 2.21, df = 9, p ≈ **0.054**; CI (−0.05, 4.25); not significant at 0.05.
25. SE = 3.935; t = **1.52**; p ≈ **0.14**, not significant.
26. σ = √5 = 2.236 (divide by n); s = √(20/3) = 2.582 (divide by n − 1). Deviations from x̄ are smaller than deviations from μ on average, so n − 1 corrects the bias.
27. (1.96·12/2)² = 138.3 → **139**.
28. t (df = 39, t* = 2.023): (68.80, 75.20); z: (68.90, 75.10). Nearly identical.
29. t: p ≈ 0.041; z: p ≈ 0.021 (overstates the evidence).
30. For a Bernoulli population σ = √(p(1 − p)) depends only on p, so no independent estimate of spread is needed; the large-sample normal approximation is used directly (conditions: ≥ 10 successes and failures).
31. Check conditions, then test:
   - p̂ = 0.31; 60 and 140 expected: conditions met
   - SE = √(0.3·0.7/200) = 0.0324
   - z = **0.31**
   - p ≈ **0.76** → fail to reject
32. Power:
   - Cutoff = 100 + 1.645(3) = 104.94
   - Power = P(Z > (104.94 − 106)/3) = P(Z > −0.35) ≈ **0.64**
