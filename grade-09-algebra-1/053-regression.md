# Chapter 53 — Data Analysis and Regression
*Grade 9 · Algebra I*

*Grouped data, class intervals, unequal-width histograms and frequency polygons continue in Chapter 52.*

## Learning Goals
By the end of this chapter you will be able to:
- Display one-variable data with dot plots, histograms and box plots, and describe shape, center and spread.
- Choose appropriate measures of center and spread (mean/SD vs. median/IQR) and identify outliers.
- Summarize categorical data in two-way tables using joint, marginal and conditional relative frequencies.
- Fit functions to scatter plots, and use residuals and residual plots to judge the fit.
- Fit, interpret and use a linear regression line; interpret slope and intercept in context.
- Compute and interpret the correlation coefficient r.
- Distinguish correlation from causation.
- Collect, organise and present data using tally marks, frequency tables and bar graphs.
- Compute mean (direct and by frequency table), median and mode of ungrouped data, and use their properties.

## Vocabulary
**distribution**, **mean**, **median**, **quartile**, **IQR**, **standard deviation**, **outlier**, **skewed**, **histogram**, **box plot**, **two-way table**, **marginal frequency**, **conditional relative frequency**, **scatter plot**, **line of best fit**, **regression**, **residual**, **correlation coefficient (r)**, **extrapolation**, **causation**, **lurking variable**, **raw data**, **primary and secondary data**, **frequency**, **tally mark**, **frequency distribution table**, **bar graph**, **mode**.

---

## 53.1 One-Variable Data: Center and Spread

**Measures of center:** mean (sum ÷ count) and median (middle value).
**Measures of spread:** range, **IQR = Q3 − Q1**, and **standard deviation**.

**Example 53.1.** Data: 4, 6, 7, 8, 10, 11, 12, 15, 20 (n = 9).
- Mean = 93/9 ≈ 10.33. Median = **10**.
- Lower half (4, 6, 7, 8): Q1 = (6 + 7)/2 = 6.5. Upper half (11, 12, 15, 20): Q3 = (12 + 15)/2 = 13.5.
- **IQR = 13.5 − 6.5 = 7.** Range = 20 − 4 = 16.
- **Outlier fences:** Q1 − 1.5·IQR = −4 and Q3 + 1.5·IQR = 24. No value lies outside → no outliers.

![Box plot](assets/ch053-boxplot.svg)

### Standard deviation
SD measures a typical distance from the mean: take each deviation from the mean, square, average, take the square root.

**Example 53.2.** Data 2, 4, 4, 4, 5, 5, 7, 9.

- Mean = 5
- Deviations: −3, −1, −1, −1, 0, 0, 2, 4
- Squares: 9, 1, 1, 1, 0, 0, 4, 16 → sum 32
- Divide by n = 8: 4
- **SD = √4 = 2.** (For a *sample*, divide by n − 1 = 7: s = √(32/7) ≈ 2.14.)

**Which to use?** For symmetric data without outliers, use **mean and SD**. For skewed data or data with outliers, use **median and IQR**.

**Example 53.3 (outlier effect).** 3, 4, 5, 6, 7 has mean 5 and median 5.

- Replace 7 with 70: mean = 88/5 = **17.6**, median still **5**
- The median is *resistant*; the mean is not

### Shape
A **histogram** groups values into intervals; bars touch because the intervals are continuous.

![Histogram](assets/ch053-histogram.svg)

Here most scores are in 70–89 and the shape is roughly **symmetric** with a peak at 70–79. Total students: 2 + 5 + 9 + 7 + 3 = 26.

**z-scores.** z = (x − mean)/SD says how many SDs a value is from the mean.
**Example 53.4.** A score of 88 when the mean is 75 and SD is 8: z = 13/8 = **1.625**.

---

## 53.2 Two-Way Tables (Categorical Data)

A **two-way table** counts people by two categories. Totals on the edges are **marginal frequencies**.

![Two-way table](assets/ch053-two-way.svg)

**Example 53.5.** 
- Joint: 30 of 100 are Grade 8 *and* have a pet → 30%.
- Marginal: 55 of 100 have a pet → 55%.
- **Conditional:** among Grade 8 students, 30/50 = **60%** have a pet; among Grade 9, 25/50 = **50%**.
- Reverse condition: among students with no pet, 25/45 ≈ **55.6%** are in Grade 9.

If conditional percentages differ between groups, there may be an **association** between the variables.

---

## 53.3 Scatter Plots and Fitting Functions

A **scatter plot** shows two quantitative variables. Look for **direction** (positive/negative), **form** (linear, curved), **strength** and unusual points.

**Example 53.6.** Hours studied (x) and test score (y):

| x | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| y | 52 | 58 | 61 | 69 | 74 | 77 | 85 | 88 |

The points rise steadily in a nearly straight pattern. The least-squares line is
**ŷ = 5.24x + 46.93**.

![Scatter plot and line of best fit](assets/ch053-scatter-line.svg)

**Interpret in context.**
- **Slope 5.24:** each extra hour of study is associated with about 5.2 more points.
- **Intercept 46.93:** predicted score with 0 hours (a meaningful baseline here).

**Predict.** x = 6.5 → ŷ = 5.238(6.5) + 46.93 ≈ **81.0** (*interpolation*, within the data range). x = 10 → ≈ 99.3, an **extrapolation** (outside the data) that may be unreliable — scores cannot exceed 100!

### Residuals
**residual = actual y − predicted ŷ.** For (4, 69): predicted 67.88, residual = **+1.12**.

If the line fits well, the residuals are small and show **no pattern** in a residual plot. A curved pattern means a line is the wrong model.

![Residual plot](assets/ch053-residuals.svg)

### Choosing a model
Use **differences** (linear) or **ratios** (exponential) to choose. The data (0, 3), (1, 6), (2, 11), (3, 25), (4, 47) have ratios ≈ 2, so y ≈ 3·2ˣ fits better than a line.

![Model choice](assets/ch053-model-choice.svg)

---

## 53.4 Correlation and Causation

The **correlation coefficient r** (−1 ≤ r ≤ 1) measures the strength and direction of a *linear* relationship.
- r near +1: strong positive; near −1: strong negative; near 0: no linear relationship.
- r has no units and does not change if you swap x and y.
- For Example 53.6, **r ≈ 0.996** — a very strong positive linear association.

![Correlation](assets/ch053-correlation.svg)

**Correlation ≠ causation.** Ice cream sales and drownings are positively correlated, but ice cream does not cause drowning. A **lurking variable** (hot weather) drives both. Only a well-designed experiment can show causation.

**Influential points.** One extreme point can change a regression line dramatically. Adding (9, 20) to the study data changes the slope from 5.24 to about **0.30** and r to about **0.04**!

**Example 53.7 (residuals sum to zero).** For (1, 2), (2, 3), (3, 7) the least-squares line is ŷ = 2.5x − 1.

- Predictions: 1.5, 4, 6.5
- Residuals: 0.5, −1, 0.5 → sum **0**
- This is always true for the least-squares line

---

## 53.5 Collecting and Presenting Data

**Collecting data.** Data collected first-hand by the investigator (a survey, measurement or experiment) is **primary data**; data taken from existing sources (census, reports) is **secondary data**. Unorganised observations are **raw data**.

**Frequency tables.** To organise raw data, list each distinct value and count with **tally marks** (groups of five: ||||̸). The count is the **frequency** *f*.

**Example 53.8.** Marks of 20 students in a 10-mark quiz: 6, 7, 5, 8, 6, 7, 9, 6, 4, 7, 8, 6, 7, 10, 5, 9, 6, 7, 8, 7.

| Marks | 4 | 5 | 6 | 7 | 8 | 9 | 10 | Total |
|---|---|---|---|---|---|---|---|---|
| Frequency | 1 | 2 | 5 | 6 | 3 | 2 | 1 | 20 |

**Bar graphs.** Bars of equal width stand on a common baseline, with gaps between them, and each height is proportional to the frequency.

![Bar graph of quiz marks](assets/ch053-bar-graph.svg)

### Mean, median and mode of ungrouped data

- **Mean** = (sum of observations)/(number of observations). With a frequency table, **mean = Σfx / Σf**.
- **Median:** arrange in order. For n observations: if n is odd, it is the ((n + 1)/2)th value; if n is even, it is the average of the (n/2)th and (n/2 + 1)th values.
- **Mode:** the value with the highest frequency.

**Example 53.9.** For the quiz data in Example 53.8.

- Σfx = 4 + 10 + 30 + 42 + 24 + 18 + 10 = 138, so the **mean = 138/20 = 6.9**
- n = 20: cumulative frequencies are 1, 3, 8, 14, … so the 10th and 11th values are both 7: **median = 7**
- The highest frequency (6) is at 7: **mode = 7**

**Example 53.10.** Values 5, 10, 15, 20, 25 with frequencies 3, 5, 8, 3, 1: Σf = 20, Σfx = 15 + 50 + 120 + 60 + 25 = 270, **mean = 13.5**.

**Example 53.11 (missing value).** The mean of five numbers is 13.

- Four of them are 10, 14, 9 and 15
- The total is 65 and the four sum to 48, so the fifth is **17**

**Example 53.12 (an outlier moves the mean).** For 3, 5, 6, 8, 18: mean = 40/5 = 8 but median = 6.

- Removing 18 gives mean 5.5 and median 5.5
- The mean is pulled by extreme values; the median is not

![The mean as a balance point](assets/ch053-mean-balance.svg)

**Properties of the mean.**
1. The deviations from the mean add to zero: Σ(x − x̄) = 0. For 3, 5, 6, 8, 18 they are −5, −3, −2, 0, 10 ✓. This is why the mean is the balance point.
2. Adding a constant c to every observation adds c to the mean; multiplying every observation by c multiplies the mean by c.

**Choosing the average.** Use the mean for symmetric data, the median for skewed data or outliers, and the mode for the 'most common' category (it is the only one that works for non-numerical data such as shoe sizes or favourite colours).

---

## Common Mistakes
1. Using mean and SD for strongly skewed data or data with outliers.
2. Concluding causation from correlation.
3. Extrapolating far outside the data range.
4. Interpreting slope without units or context ("it goes up 5.24" says nothing).
5. Reading a conditional percentage with the wrong denominator (30/50 vs. 30/55).
6. Thinking r = 0 means *no relationship* (it only means no *linear* relationship).
7. Drawing a bar graph with unequal widths or without a zero baseline; the heights then mislead.
8. Finding the median without sorting first.
9. For even n, taking just one middle value instead of averaging the two middle ones.
10. Computing the mean of a frequency table as Σx/(number of rows) instead of Σfx/Σf.

---

## Practice Sets

### Level A — Skills
1. For 4, 6, 7, 8, 10, 11, 12, 15, 20 find mean, median, IQR and decide whether there are outliers.
2. Find the (population) standard deviation of 2, 4, 4, 4, 5, 5, 7, 9.
3. For ŷ = 5.24x + 46.93 (study hours vs. score), interpret the slope and intercept.
4. Predict the score for 6.5 hours of study.
5. If r = −0.92, describe the relationship. What if r = 0.08?
6. Find the residual for the data point (4, 69).
7. A survey of 200 students: Boys — 50 play sports, 40 do not; Girls — 30 play sports, 80 do not. Find (a) P(sports) (b) P(sports | girl) (c) P(girl | sports).
8. For 3, 4, 5, 6, 7 and then 3, 4, 5, 6, 70, compare the means and medians.

### Level B — Applications
9. Temperature (°F) vs. ice cream sales ($): (60, 100), (70, 150), (80, 205), (90, 250). Find the regression line and predict sales at 75°F.
10. Ice cream sales and drownings are strongly correlated. Explain why this does not show that ice cream causes drowning.
11. Data (0, 3), (1, 6), (2, 11), (3, 25), (4, 47): would a linear or exponential model fit better? Justify with ratios.
12. A car's value is ŷ = −1,800x + 22,000 (x = age in years). Interpret the slope, predict the value at 5 years, and explain why predicting the age at which it is worth $0 may be unreliable.
13. Set A: 70, 72, 75, 78, 80. Set B: 50, 60, 75, 90, 100. Both have mean 75. Compare their standard deviations.
14. Using the box plot of Example 53.1, give the five-number summary and the IQR.
15. Using the pet table (Grade 8: 30 pet / 20 no pet; Grade 9: 25 / 25), find the percentage of Grade 9 students with a pet, and the percentage of no-pet students who are in Grade 9.

### Level C — Challenge
16. Add the point (9, 20) to the study data. Does the slope increase or decrease? Does r get stronger or weaker?
17. Verify that the residuals of the least-squares line sum to 0 for (1, 2), (2, 3), (3, 7).
18. Find the sample standard deviation (divide by n − 1) of 2, 4, 4, 4, 5, 5, 7, 9.
19. A poll asks "Don't you agree the park should be cleaned?" Explain the bias and rewrite the question neutrally.
20. Student A scored 88 (class mean 75, SD 8). Student B scored 70 (class mean 60, SD 5). Who did better relative to their class?

### Level A — Extension
21. Classify as primary or secondary data: (a) a class survey of pets (b) heights copied from a census report.
22. Make a frequency table for: 2, 3, 3, 4, 4, 4, 5, 5, 5, 5, 6, 6, 7, 7, 8. Find the mean, median and mode.
23. Find the mean, median and mode of 5, 7, 7, 9, 12, 14.
24. For x = 5, 10, 15, 20, 25 with f = 3, 5, 8, 3, 1, find the median and mode (the mean is in Example 53.10).
25. Languages spoken in a village: Hindi 40, English 25, Tamil 15, Bengali 20 (people). Draw a bar graph and find the percentage who speak Hindi.
26. Find the median of 8, 3, 10, 5, 7, 2 and also its mean.

### Level B — Extension
27. The mean of five numbers is 27. If one is excluded, the mean of the rest is 25. Find the excluded number.
28. Each value of a data set with mean 8 and median 6 is increased by 5 and then doubled. Find the new mean and median.
29. Find x if the mean of 2, 4, 6, 8, x equals its median.
30. Verify that the deviations of 3, 5, 6, 8, 18 from their mean sum to zero.

### Level C — HOTS
31. Find the mean and median of the first 10 odd numbers; then the mean of the first n natural numbers for n = 100.
32. Explain, with 3, 5, 6, 8, 18, why a single outlier changes the mean more than the median.
33. Prove that Σ(x − x̄) = 0 for any data set.
34. A class of 30 has mean mark 62 and another class of 20 has mean 72. Find the mean of all 50 students.

---

## Chapter Summary
- Use mean/SD for symmetric data; median/IQR when skewed or with outliers. Outlier fences: Q1 − 1.5·IQR, Q3 + 1.5·IQR.
- Two-way tables give joint, marginal and conditional relative frequencies.
- A least-squares line minimizes squared residuals; residual = y − ŷ.
- Slope = change in y per unit x; intercept = predicted y when x = 0 (if meaningful).
- r measures linear strength (−1 to 1); correlation does not imply causation.
- Beware extrapolation and influential points.
- Raw data → tally → frequency table → bar graph. Mean = Σfx/Σf; median = middle (or average of two middle) ordered values; mode = most frequent value.
- Σ(x − x̄) = 0; the mean follows shifts and scalings, and is pulled by outliers. See Chapter 52 for grouped data.

---

## Answer Key
1. Mean ≈ 10.33, median 10, IQR = 13.5 − 6.5 = 7; fences −4 and 24 → no outliers
2. 2
3. Each extra hour of study is associated with about 5.24 more points; with 0 hours the predicted score is about 46.9.
4. ≈ 81.0
5. r = −0.92: strong negative linear relationship. r = 0.08: essentially no linear relationship.
6. 69 − 67.88 = +1.12 (about 1.1 points above the line)
7. (a) 80/200 = 40% (b) 30/110 ≈ 27.3% (c) 30/80 = 37.5%
8. 3–7: mean 5, median 5. With 70: mean 17.6, median 5 → the median is resistant to the outlier.
9. ŷ = 5.05x − 202.5 (r ≈ 0.999). At 75°F: ≈ $176.25.
10. A lurking variable, hot weather, increases both swimming (drownings) and ice cream purchases; the two do not cause each other.
11. Ratios 2, 1.83, 2.27, 1.88 ≈ 2 → exponential (differences 3, 5, 14, 22 are not constant).
12. The value drops about $1,800 per year; at 5 years ŷ = $13,000; at ŷ = 0, x ≈ 12.2 yr is extrapolation — car value does not decline linearly forever.
13. A: ≈ 3.69; B: ≈ 18.44. Set B is far more spread out.
14. Min 4, Q1 6.5, median 10, Q3 13.5, max 20; IQR 7
15. 25/50 = 50%; 25/45 ≈ 55.6%
16. Slope decreases to ≈ 0.30; r drops to ≈ 0.04 → much weaker (an influential point).
17. Line ŷ = 2.5x − 1: residuals 0.5, −1, 0.5 → sum 0.
18. √(32/7) ≈ 2.14
19. The wording ("Don't you agree") leads respondents to say yes. Neutral: "Do you support, oppose, or have no opinion about cleaning the park?"
20. A: z = 13/8 = 1.625. B: z = 10/5 = 2. Student B did better relative to the class.
21. (a) primary (b) secondary
22. Frequencies 2:1, 3:2, 4:3, 5:4, 6:2, 7:2, 8:1 (total 15). Mean = 74/15 ≈ 4.93; median = 8th value = 5; mode = 5.
23. Mean 54/6 = 9; median (7 + 9)/2 = 8; mode 7.
24. n = 20; cumulative 3, 8, 16, 19, 20: the 10th and 11th values are 15 → median 15; mode 15 (f = 8).
25. Total 100; Hindi = 40%. Bars of heights 40, 25, 15, 20 with equal widths.
26. Sorted 2, 3, 5, 7, 8, 10 → median (5 + 7)/2 = 6; mean 35/6 ≈ 5.83.
27. 5 × 27 − 4 × 25 = 135 − 100 = 35
28. New mean 2(8 + 5) = 26; new median 2(6 + 5) = 22
29. Mean (20 + x)/5; for 4 ≤ x ≤ 6 the median is x: 20 + x = 5x → x = 5 ✓
30. Mean 8; deviations −5, −3, −2, 0, 10 sum to 0.
31. 1, 3, …, 19: mean = median = 10. First n naturals: mean (n + 1)/2 → 50.5 for n = 100.
32. Mean 8 → 5.5 when 18 is removed (change 2.5); median 6 → 5.5 (change 0.5). The mean uses the size of every value; the median only the order.
33. Σ(x − x̄) = Σx − n x̄ = Σx − Σx = 0.
34. (30 × 62 + 20 × 72)/50 = 3300/50 = 66
