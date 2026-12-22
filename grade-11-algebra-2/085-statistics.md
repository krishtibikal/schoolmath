# Chapter 85 — Statistics: Normal Distribution and Inference
*Grade 11 · Algebra II*

## Learning Goals
By the end of this chapter you will be able to:
- Compute and interpret the range, mean deviation, variance, standard deviation and coefficient of variation, for raw, discrete and grouped data.
- Compare the consistency of two data sets using the coefficient of variation.
- Compute the mean and standard deviation of a data set and interpret them.
- Use the normal distribution, the empirical rule and z-scores to estimate probabilities and percentiles.
- Distinguish surveys, observational studies and randomized experiments, and recognize bias.
- Explain how sample statistics vary and compute a standard error.
- Build and interpret a margin of error and confidence interval for a proportion (z*) and for a mean (t* when σ is unknown, with n − 1 degrees of freedom).
- Use simulation (randomization) to compare two treatments.
- Evaluate statistical reports critically.

## Vocabulary
**population**, **sample**, **parameter**, **statistic**, **range**, **mean deviation**, **variance**, **coefficient of variation**, **degrees of freedom**, **t-distribution**, **critical value (z*, t*)**, **random sampling**, **bias**, **mean**, **standard deviation**, **normal distribution**, **z-score**, **empirical rule**, **sampling distribution**, **standard error**, **margin of error**, **confidence interval**, **randomization**, **statistically significant**.

---

## 85.1 Center and Spread
The **mean** x̄ = Σx/n is the balance point. The **standard deviation** measures typical distance from the mean:

- Population: σ = √(Σ(x − μ)²/N).
- Sample: s = √(Σ(x − x̄)²/(n − 1)).

**Example 85.1.** Data: 4, 8, 6, 5, 7. Mean = 30/5 = 6. Deviations: −2, 2, 0, −1, 1; squares: 4, 4, 0, 1, 1, total 10.
Population σ = √(10/5) = √2 ≈ **1.41**; sample s = √(10/4) ≈ **1.58**.

We divide by n − 1 for a sample because a sample tends to underestimate the spread of its population.

---

## 85.1A Measures of Dispersion
Two data sets can have the same mean and look very different, as the picture shows. A **measure of dispersion** says how spread out the data are.

![Same mean, different spread](assets/ch085-spread.svg)

### Range
**Range = largest value − smallest value.** It is quick but uses only two values.

### Mean deviation
The **mean deviation about the mean** is MD = Σ|x − x̄|/n. (Absolute values are needed, because the plain deviations always add to 0.)

### Variance and standard deviation
**Variance** σ² = Σ(x − x̄)²/n is the mean of the squared deviations; the **standard deviation** σ = √variance is in the same units as the data.

![Deviations from the mean](assets/ch085-deviations.svg)

A shortcut that avoids computing every deviation is **σ² = Σx²/n − x̄²**.

**Example 85.1a.** Data: 6, 7, 10, 12, 13, 4, 8, 12.
x̄ = 72/8 = 9. Absolute deviations: 3, 2, 1, 3, 4, 5, 1, 3 add to 22, so MD = 22/8 = **2.75**. Squared deviations: 9, 4, 1, 9, 16, 25, 1, 9 add to 74, so σ² = 9.25 and σ ≈ **3.04**. Range = 13 − 4 = **9**.

### Discrete frequency distributions
With frequencies f and N = Σf: x̄ = Σfx/N, MD = Σf|x − x̄|/N, **σ² = Σfx²/N − x̄²**.

**Example 85.1b.**

| x | 2 | 4 | 6 | 8 | 10 |
|---|---|---|---|---|---|
| f | 3 | 5 | 9 | 5 | 3 |

N = 25, Σfx = 150, so x̄ = 6. Σfx² = 12 + 80 + 324 + 320 + 300 = 1036, so σ² = 1036/25 − 36 = 5.44 and σ ≈ **2.33**. The mean deviation is (3·4 + 5·2 + 0 + 5·2 + 3·4)/25 = 44/25 = **1.76**.

### Continuous (grouped) frequency distributions
Use class midpoints x for each class. To keep numbers small, choose an assumed mean A and class width h, and set u = (x − A)/h. Then **σ² = h²[Σfu²/N − (Σfu/N)²]**.

**Example 85.1c.**

| Class | 0–10 | 10–20 | 20–30 | 30–40 | 40–50 |
|---|---|---|---|---|---|
| f | 6 | 9 | 15 | 12 | 8 |

Midpoints 5, 15, 25, 35, 45; N = 50. Take A = 25 and h = 10, so u = −2, −1, 0, 1, 2.
Σfu = −12 − 9 + 0 + 12 + 16 = 7, Σfu² = 24 + 9 + 0 + 12 + 32 = 77.
x̄ = A + h·Σfu/N = 25 + 10·0.14 = **26.4**.
σ² = 100[77/50 − (7/50)²] = 100(1.54 − 0.0196) = **152.04**, σ ≈ **12.33**.

### Effect of changing the data
Adding the same constant c to every value shifts the mean by c but leaves σ unchanged. Multiplying every value by k multiplies the mean by k and σ by |k|.

### Coefficient of variation
To compare spread between sets with different units or very different means, use the relative measure

**CV = (σ/x̄) × 100%.** The set with the smaller CV is the more consistent.

**Example 85.1d.** Batsman A has mean 50 and σ = 5; batsman B has mean 20 and σ = 3. CV(A) = 10%, CV(B) = 15%. Although B's σ is smaller, A is **more consistent**. For Example 85.1c the CV is 12.33/26.4 ≈ 46.7%.

---

## 85.2 The Normal Distribution
Many measurements (heights, test errors, machine fill-weights) pile up in a symmetric bell shape around a mean μ with spread σ: the **normal distribution** N(μ, σ). The total area under the curve is 1, and **area = probability**.

### The empirical rule
In any normal distribution about **68%** of values lie within 1σ of μ, **95%** within 2σ, and **99.7%** within 3σ.

![Empirical rule](assets/ch085-empirical.svg)

**Example 85.2.** IQ scores are N(100, 15).

- The share between 85 and 115 (±1σ) is ≈ 68%.
- Above 130 (2σ above): half of the remaining 5% = **2.5%**.

### z-scores
The **z-score** z = (x − μ)/σ tells how many standard deviations x is from the mean. Converting to z lets us use one table (or calculator) for every normal distribution.

![z-score probability](assets/ch085-zscore.svg)

**Example 85.3.** Exam scores are N(500, 100).

- A score of 650 has z = (650 − 500)/100 = 1.5.
- P(X < 650) = P(Z < 1.5) ≈ **0.933**, so the score is at about the 93rd percentile.

**Example 85.4.** Heights are N(66, 3) inches. P(height > 72) = P(Z > 2) ≈ **0.0228**.

**Example 85.5 (between two values).** P(400 < X < 600) with N(500, 100): z from −1 to 1, ≈ 0.8413 − 0.1587 = **0.683**.

**Example 85.6 (working backwards).** What score is needed to be in the top 10%? Find z with area 0.90 to its left: z ≈ 1.28. x = 500 + 1.28(100) = **628**.

---

## 85.3 Surveys, Observational Studies and Experiments
A **population** is everyone of interest; a **sample** is the part we actually measure. A number describing a population is a **parameter** (μ, p); one describing a sample is a **statistic** (x̄, p̂).

- **Sample survey:** ask a sample; generalizes to the population only if selected **randomly**.
- **Observational study:** observe existing groups without imposing a treatment; can show association, not cause.
- **Experiment:** researchers impose treatments, using **random assignment** to groups; can support cause-and-effect.

**Bias** is systematic error: voluntary-response polls, convenience samples, leading questions, and undercoverage. A large biased sample is still biased.

![From population to conclusion](assets/ch085-flow.svg)

**Example 85.7.** A school wants to know if students like a new schedule. Asking the first 50 students entering the gym is a *convenience sample* (athletes may be over-represented). Better: number all students and select 50 using a random-number generator.

---

## 85.4 Sampling Variability and Confidence Intervals
Different random samples give different statistics. The pattern of x̄ or p̂ over many samples is the **sampling distribution**. It is centered at the parameter, and its spread, the **standard error**, shrinks as n grows:

- For a mean: SE = σ/√n (use s if σ is unknown).
- For a proportion: SE = √(p̂(1 − p̂)/n).

![Sampling distribution is narrower](assets/ch085-sampling.svg)

A **confidence interval** is estimate ± margin of error, where **margin of error = critical value × SE**. Which critical value depends on the situation:

- **Proportion** (large sample, with at least 10 successes and 10 failures): use the normal critical value **z\*** — 1.645 (90%), **1.96 (95%)**, 2.576 (99%).
- **Mean, σ unknown** (the usual case, since we must estimate σ by s): use the **t-distribution** with **df = n − 1** degrees of freedom and critical value **t\***. Estimating σ adds extra uncertainty, so t has heavier tails than the normal curve and t\* > z\*; the smaller the sample, the larger the gap.

![t-distributions compared with the normal curve](assets/ch085-t-dist.svg)

| df | 4 | 9 | 15 | 24 | 29 | 48 | 100 | ∞ (z\*) |
|---|---|---|---|---|---|---|---|---|
| t\* for 95% | 2.776 | 2.262 | 2.131 | 2.064 | 2.045 | 2.011 | 1.984 | 1.960 |
| t\* for 99% | 4.604 | 3.250 | 2.947 | 2.797 | 2.756 | 2.682 | 2.626 | 2.576 |

(Values from technology, e.g. a calculator's invT.) Using 1.96 for a small sample gives an interval that is too narrow and so is *less than 95% reliable*.

**Example 85.8 (proportion).** In a random sample of 400 voters, 220 favor a measure. p̂ = 0.55.
SE = √(0.55·0.45/400) ≈ 0.0249. ME ≈ 1.96(0.0249) ≈ 0.049.
95% CI: 0.55 ± 0.049 = **(0.501, 0.599)**.

**Example 85.9 (mean, small sample).** n = 16 students, x̄ = 52 minutes of homework, s = 9.
SE = 9/√16 = 2.25. df = 15, so t\* = 2.131. ME = 2.131 × 2.25 ≈ 4.79.
95% CI: 52 ± 4.79 = **(47.2, 56.8)**. Using 1.96 would have given (47.6, 56.4), which is too narrow.

**Example 85.9a (mean, very small sample).** Five measurements of a bar's length (cm): 12, 15, 11, 14, 13. x̄ = 13, s ≈ 1.58, SE = 1.58/√5 ≈ 0.707. df = 4, t\* = 2.776. ME ≈ 1.96. 95% CI: **(11.04, 14.96)**.

**Example 85.9b (large sample).** n = 36, x̄ = 52, s = 9: SE = 1.5, df = 35, t\* ≈ 2.030, ME ≈ 3.05, CI **(48.95, 55.05)**. With n this large t\* is close to 1.96.

**What "95% confident" means.** If we repeated the sampling many times, about 95% of the intervals built this way would contain the true parameter. It does not mean 95% of individual values lie in the interval.

![Confidence intervals](assets/ch085-confidence.svg)

**Sample size.** ME ∝ 1/√n. To cut the margin of error in half you need **four times** the sample size. (For planning a proportion survey we use z\*, since t\* depends on n.)

**Example 85.10.** To estimate a proportion within ±3 points at 95% confidence (worst case p = 0.5): n ≥ (1.96·0.5/0.03)² ≈ 1067.1, so n = **1068**.

---

## 85.5 Comparing Treatments with Simulation
Is a difference between a treatment group and a control group real, or just the luck of random assignment?

**Randomization test.** Pool all results, shuffle them into two groups of the original sizes many times, and record the difference in means each time. If the *observed* difference is rare among the shuffles, chance is an unlikely explanation.

![Randomization distribution](assets/ch085-randomization.svg)

**Example 85.11.** A new study method (n = 20 students) averaged 78; the usual method (n = 20) averaged 72, a difference of 6. In 1000 shuffles, only 12 gave a difference of at least 6.

- Compare the share: 12/1000 = 0.012 is below the common 0.05 cutoff, so the difference is **statistically significant** — unlikely to be chance alone.
- Because students were randomly assigned, we may also conclude the method *caused* the improvement.

**Evaluating reports.** Ask: Was the sample random? Was it an experiment? How large is the sample? What is the margin of error? Are the claims about association or cause?

---

## Common Mistakes
1. Using σ for a sample and dividing by n instead of n − 1 for s.
2. Reading the normal-table area as P(Z > z) when it is P(Z < z).
3. Treating "statistically significant" as "important".
4. Claiming cause and effect from an observational study.
5. Believing a bigger sample removes bias — it only reduces random variation.
6. Interpreting a confidence interval as containing 95% of individual values.
7. Using 1.96 for a mean from a small sample; use t\* with n − 1 degrees of freedom.
8. Forgetting the absolute value in the mean deviation (plain deviations sum to 0).
9. Comparing consistency with σ alone when the means differ; compare the coefficients of variation.

---

## Practice Sets

### Level A — Skills
1. Find the mean and the population standard deviation of 2, 4, 4, 4, 5, 5, 7, 9.
2. X is N(70, 8). Find z for x = 86 and for x = 62.
3. IQ is N(100, 15). Using the empirical rule, estimate the percent between 85 and 115, and above 130.
4. Use technology: (a) P(Z < 1.5) (b) P(Z > −0.5) (c) P(−1 < Z < 2).
5. Scores are N(500, 100). Find P(X > 650) and P(450 < X < 600).
6. A radio call-in poll asks listeners to vote on a city issue. Identify the population, the sample and the bias.
7. Classify as survey, observational study or experiment: (a) assigning 60 patients randomly to a drug or placebo (b) comparing health records of coffee drinkers and non-drinkers (c) asking 500 randomly chosen adults about their income.
8. Find the standard error of p̂ for p̂ = 0.4 and n = 100.
9. In a random sample of 250 people, 150 own a smartphone with 5G. Find a 95% CI for the proportion.
10. A random sample of n = 49 has x̄ = 120 and s = 14. Find a 95% CI for μ (use t\* with df = 48, t\* = 2.011).

### Level B — Applications
11. A machine fills bottles with N(16.0, 0.2) oz. What fraction are below 15.7 oz? Below what fill amount are the lowest 5%?
12. In an experiment, 40 students are randomly split into two groups of 20. Group means differ by 6 points. In 1000 shuffled re-assignments, 38 had a difference ≥ 6. Is this significant at 0.05? At 0.01?
13. What sample size gives a margin of error of at most 3 percentage points at 95% confidence (use p = 0.5)?
14. A poll of 1000 voters has 52% for Candidate A. Find the margin of error and interpret: can we say A leads?
15. Find the cutoff for the top 10% of a N(500, 100) distribution.
16. Why does doubling the sample size not halve the margin of error? What does?

### Level C — Challenge
17. If X has mean μ and standard deviation σ, show that Z = (X − μ)/σ has mean 0 and standard deviation 1.
18. A news article says, "We are 95% confident the mean is between 49 and 55," so "95% of students study between 49 and 55 minutes." Explain the error.
19. Design a simulation using a random digit table to estimate the probability that a family of 3 children has at least one boy, assuming boys and girls are equally likely; then find the exact probability.
20. Group A (n = 50) has p̂ = 0.60; group B (n = 50) has p̂ = 0.40. Find the standard error of the difference p̂_A − p̂_B and say roughly how many standard errors the observed difference is from 0.
21. Find the range, mean deviation about the mean, variance and standard deviation of 3, 5, 7, 9, 11.
22. Find the mean and standard deviation: x = 1, 2, 3, 4, 5 with f = 2, 4, 6, 5, 3.
23. Classes 0–20, 20–40, 40–60, 60–80 have frequencies 5, 10, 20, 15. Find the mean, standard deviation and coefficient of variation.
24. A data set has mean 40 and standard deviation 6. Each value is replaced by 2x + 5. Find the new mean and standard deviation.
25. Series A has mean 60 and σ = 12; series B has mean 45 and σ = 11. Which is more consistent?
26. A random sample of 10 has x̄ = 25.4 and s = 3.2. Find a 95% confidence interval for μ using t\* (df = 9).
27. A random sample of 25 has x̄ = 80 and s = 10. Find 95% and 99% confidence intervals for μ (df = 24).
28. Why is the 95% interval for a mean based on 5 observations wider than one based on 100 observations with the same s, even though the t and z intervals are both "95%"?
29. Prove Σ(x − x̄) = 0 and σ² = Σx²/n − x̄².
30. Show that if every value is multiplied by k, the standard deviation is multiplied by |k|, and that adding a constant does not change it.
31. For two numbers a and b show σ = |a − b|/2.

---

## Chapter Summary
- σ and s measure spread; z = (x − μ)/σ standardizes.
- Normal: 68–95–99.7 rule; probability = area under the curve.
- Random sampling lets us generalize; random assignment lets us infer cause.
- SE shrinks like 1/√n; margin of error = critical value × SE. Use z\* (1.96 for 95%) for proportions and t\* with df = n − 1 for means when σ is unknown; t\* exceeds 1.96 for small samples.
- Range, mean deviation, variance, σ and CV = (σ/x̄)·100% measure spread; the smaller the CV, the more consistent the data.
- σ² = Σfx²/N − x̄² (or the step-deviation form h²[Σfu²/N − (Σfu/N)²] for grouped data).
- A confidence interval is a range of plausible parameter values produced by a method that captures the truth about 95% of the time.
- Randomization tests judge whether a difference is larger than chance variation.

---

## Answer Key
1. Mean = 40/8 = 5. Squared deviations: 9, 1, 1, 1, 0, 0, 4, 16 = 32; σ = √(32/8) = 2.
2. z = (86 − 70)/8 = 2; z = (62 − 70)/8 = −1.
3. 85 to 115 is ±1σ: ≈ 68%. Above 130 (+2σ): ≈ 2.5%.
4. (a) 0.9332 (b) 0.6915 (c) 0.9772 − 0.1587 ≈ 0.8186.
5. P(X > 650) = P(Z > 1.5) ≈ 0.0668. P(450 < X < 600) = P(−0.5 < Z < 1) = 0.8413 − 0.3085 ≈ 0.5328.
6. Population: all city residents; sample: listeners who call in; voluntary-response bias (only people with strong opinions, and only radio listeners, respond).
7. (a) experiment (b) observational study (c) survey.
8. √(0.4·0.6/100) = √0.0024 ≈ 0.049.
9. p̂ = 0.6; SE = √(0.24/250) ≈ 0.031; ME ≈ 0.061; CI ≈ (0.539, 0.661).
10. SE = 14/7 = 2; df = 48, t\* = 2.011; ME = 2.011·2 ≈ 4.02; CI ≈ (115.98, 124.02).
11. z = (15.7 − 16)/0.2 = −1.5 → 0.0668 (≈ 6.7%). Lowest 5%: z ≈ −1.645 → 16 − 1.645(0.2) ≈ 15.67 oz.
12. 38/1000 = 0.038: significant at 0.05 (0.038 < 0.05) but not at 0.01.
13. n ≥ (1.96·0.5/0.03)² ≈ 1067.1 → n = 1068.
14. SE = √(0.52·0.48/1000) ≈ 0.0158; ME ≈ 0.031 (3.1 points). CI (48.9%, 55.1%) includes 50%, so the poll cannot rule out a tie; we cannot say A definitely leads.
15. z ≈ 1.28 → x ≈ 500 + 128 = 628.
16. ME is proportional to 1/√n. Doubling n divides ME by √2 ≈ 1.41 only. To halve ME, multiply n by 4.
17. E[Z] = (E[X] − μ)/σ = 0. Subtracting a constant does not change spread, and dividing by σ divides the SD by σ: SD(Z) = σ/σ = 1.
18. The interval is about the *mean* of all students, not the range of individual students. Individual study times vary much more (spread σ, not σ/√n).
19. Let digits 0–4 = boy, 5–9 = girl; read 3 digits per family, repeat many (e.g. 100) times, and count families with at least one digit 0–4. Exact: 1 − (1/2)³ = 7/8 = 0.875.
20. SE = √(0.6·0.4/50 + 0.4·0.6/50) = √0.0096 ≈ 0.098. The difference 0.20 is about 0.20/0.098 ≈ 2.04 SEs from 0 — fairly unusual, suggesting a real difference.
21. Range 8; x̄ = 7; MD = (4 + 2 + 0 + 2 + 4)/5 = 2.4; variance 40/5 = 8; σ = 2√2 ≈ 2.83.
22. N = 20, Σfx = 63, x̄ = 3.15; Σfx² = 227; σ² = 11.35 − 9.9225 = 1.4275; σ ≈ 1.19.
23. Midpoints 10, 30, 50, 70: x̄ = 2400/50 = 48; Σfx² = 133000; σ² = 2660 − 2304 = 356; σ ≈ 18.87; CV ≈ 39.3%.
24. Mean 2(40) + 5 = 85; σ = 2·6 = 12.
25. CV(A) = 12/60 = 20%; CV(B) = 11/45 ≈ 24.4%. Series A is more consistent.
26. SE = 3.2/√10 ≈ 1.012; t\* = 2.262; ME ≈ 2.29; CI ≈ (23.11, 27.69).
27. SE = 2. 95%: t\* = 2.064, ME = 4.13, (75.87, 84.13). 99%: t\* = 2.797, ME = 5.59, (74.41, 85.59).
28. With n = 5 (df = 4), t\* = 2.776 versus 1.984 for df = 100, and SE = s/√n is also larger, so both factors widen the interval. The t multiplier pays for the extra uncertainty of estimating σ from very few values.
29. Σ(x − x̄) = Σx − n x̄ = 0. Σ(x − x̄)² = Σx² − 2x̄Σx + n x̄² = Σx² − n x̄², so σ² = Σx²/n − x̄².
30. For y = kx + c: ȳ = k x̄ + c, so y − ȳ = k(x − x̄); then σ_y² = k²σ_x², giving σ_y = |k|σ_x. The constant c cancels in y − ȳ.
31. x̄ = (a + b)/2, each deviation is ±(a − b)/2, so σ² = (a − b)²/4 and σ = |a − b|/2.
