# Chapter 42 — Scatter Plots and Two-Way Tables
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Construct and interpret **scatter plots** of bivariate (two-variable) data.
- Describe **patterns**: positive, negative or no association; linear or non-linear; clusters and outliers.
- Draw a **line of fit** informally, and judge how well it fits.
- Write the equation of a line of fit and interpret its **slope** and **intercept** in context.
- Use the line to make predictions and know when a prediction is unreliable.
- Build and read **two-way tables**, and use **relative frequencies** to look for association between two categorical variables.
- Compute **residuals** for a line of fit and judge how well it fits.
- Find mean, median, mode and range, and explain how an **outlier** affects them.
- Read double bar graphs and choose an appropriate data display.

## Vocabulary
Additional terms: **residual**, **mean**, **median**, **mode**, **range**, **double bar graph**, **raw data**, **frequency**.

**bivariate data**, **scatter plot**, **association (correlation)**, **positive / negative association**, **linear / non-linear**, **cluster**, **outlier**, **line of fit (trend line)**, **interpolation**, **extrapolation**, **two-way table**, **joint frequency**, **marginal frequency**, **relative frequency**.

---

## 42.1 Scatter Plots (8.SP.A.1)

**Bivariate data** are pairs of measurements on the same individual, such as (hours studied, test score). A **scatter plot** graphs each pair as a point: the explanatory variable (x) on the horizontal axis and the response variable (y) on the vertical axis.

| Hours studied (x) | 0.5 | 1 | 1.5 | 2 | 2.5 | 3 | 3.5 | 4 | 4.5 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Test score (y) | 52 | 56 | 60 | 62 | 70 | 67 | 74 | 77 | 76 | 84 | 88 | 93 |

![Scatter plot of study time and test score](assets/ch042-scatter.svg)

The points rise from left to right: students who studied longer tended to score higher. This is a **positive association**.

**Tips for drawing:** choose scales so the points fill the grid; label each axis with the variable and units; mark each pair once.

---

## 42.2 Describing Association

Look for the overall **direction**, **form** and **strength** of the pattern, plus anything unusual.

| Pattern | Meaning | Example |
|---|---|---|
| **Positive** | as x increases, y tends to increase | height and shoe size |
| **Negative** | as x increases, y tends to decrease | outdoor temperature and heating bill |
| **None** | no pattern | shoe size and math score |
| **Linear** | points follow a straight band | study time and score |
| **Non-linear** | points follow a curve | height of a ball over time (an arch) |

![Types of association](assets/ch042-types.svg)

**Strength:** the closer the points are to a line, the **stronger** the association.

### Clusters and outliers
- A **cluster** is a group of points close together (e.g. two groups of students with different habits).
- An **outlier** is a point far from the overall pattern. Always ask why: a data-entry error, or a real unusual case?

![Outlier, clusters and a curve](assets/ch042-patterns.svg)

**Example 42.1.** Points (1, 3), (2, 5), (3, 7), (4, 9), (5, 2), (6, 13). Five points follow y = 2x + 1, but at x = 5 the pattern predicts 11 and the data show 2. **(5, 2) is an outlier.**

**Causation warning:** association does **not** mean one variable *causes* the other. Ice-cream sales and sunburns both rise in summer because of the weather — a hidden third variable.

---

## 42.3 Lines of Fit (8.SP.A.2)

When the pattern is roughly linear, we draw a **line of fit** (trend line) that passes close to the points, with about as many points above as below.

**Steps to draw one:**
1. Look at the pattern and imagine a straight band through the data.
2. Place a ruler so the points are balanced above and below.
3. Draw the line. (It does not have to pass through any data point.)

**Example 42.2.** For the study data, a good line passes near (1, 58) and (7, 94).

![Line of fit](assets/ch042-best-fit.svg)

---

## 42.4 Equation of a Line of Fit and Interpreting It (8.SP.A.3)

Pick **two points on the line** (not necessarily data points), find the slope, then the intercept.

**Example 42.3.** Line through (1, 58) and (7, 94).
- Slope m = (94 − 58) ÷ (7 − 1) = 36 ÷ 6 = **6**.
- Intercept: 58 = 6(1) + b → b = **52**.
- Equation: **y = 6x + 52**, where x = hours studied, y = predicted score.

Check how well it fits: at x = 3, y = 70 (actual 67); at x = 4.5, y = 79 (actual 76); no data point is more than 3 points away.

**Interpretation in context:**
- **Slope 6:** each additional hour of study is associated with about **6 more points** on the test.
- **Intercept 52:** a student who studies 0 hours is predicted to score about **52**.

### Predicting
- **Interpolation** (predicting *inside* the range of the data) is usually reliable. At x = 5.5: y = 6(5.5) + 52 = **85**.
- **Extrapolation** (predicting *outside* the range) can be misleading. At x = 12 the line gives 124, which is impossible for a test scored out of 100.

![Interpolation and extrapolation](assets/ch042-extrapolate.svg)

**Example 42.4.** The hot-chocolate trend line is y = −0.8x + 74, where x is the temperature in °F and y is cups sold.

- Slope: for each 1° warmer, about **0.8 fewer** cups are sold.
- At 55°F: −0.8(55) + 74 = **30 cups**.

**Example 42.5 (comparing lines).** Points (1, 3), (2, 5), (3, 8), (4, 9).

- Line A: y = 2x + 1 gives 3, 5, 7, 9 — misses by 0, 0, 1, 0 (total 1).
- Line B: y = 3x gives 3, 6, 9, 12 — misses by 0, 1, 1, 3 (total 5).
- Line A fits better.

---

## 42.5 Two-Way Tables (8.SP.A.4)

A **two-way table** shows counts for two **categorical** variables at once. Survey of 50 students: grade level and whether they play video games daily.

![Two-way table](assets/ch042-two-way.svg)

- **Joint frequencies** are the inner cells (21 eighth-graders who play daily).
- **Marginal frequencies** are the totals in the margins (30 eighth-graders; 29 who play daily; 50 total).

### Relative frequencies
To compare groups of different sizes, convert counts to **relative frequencies** (fractions or percents). To ask "does playing depend on grade?", divide each cell by its **row total**:

- 8th grade: 21/30 = **70%** play daily.
- 7th grade: 8/20 = **40%** play daily.

![Relative frequencies](assets/ch042-relative.svg)

**Is there an association?** If the percentages are about the same in every row, the variables are **not associated**. If they differ noticeably (70% vs. 40%), there is an **association**: in this sample, eighth-graders are more likely to play daily.

**Example 42.6.** Of 70 students, 30 have a part-time job and 40 do not. Enough sleep?

- Job: 10 yes, 20 no.
- No job: 28 yes, 12 no.

| | Enough sleep | Not enough | Total |
|---|---|---|---|
| Job | 10 | 20 | 30 |
| No job | 28 | 12 | 40 |
| Total | 38 | 32 | 70 |

Row relative frequencies: Job: 10/30 ≈ **33%** enough sleep. No job: 28/40 = **70%**. The gap suggests an association: students with jobs are less likely to get enough sleep.

**Example 42.7 (no association).** Pets and sports: Pet: 24 play, 16 don't (40).

- No pet: 36 play, 24 don't (60).
- Percent who play: 24/40 = 60%; 36/60 = 60%.
- Equal → **no association**.

---

## 42.6 Residuals: How Well Does the Line Fit?

A **residual** is a data value minus the line's prediction: residual = actual y − predicted y. A point above the line has a positive residual and one below has a negative residual. The line fits well when the residuals are small and have no pattern.

The figure shows a study-time line y = 6x + 52 with the 12 vertical gaps drawn in. The residuals are −3, −2, −1, −2, +3, −3, +1, +1, −3, +2, 0, −1; all lie within 3 points of the line.

![Residuals of the line y = 6x + 52](assets/ch042-residuals.svg)

**Example 42.8.** For the point (2.5, 70) the line predicts 6(2.5) + 52 = 67, so the residual is 70 − 67 = +3 (the student scored 3 points above the prediction).

## 42.7 Mean, Median, Mode, Range and Outliers

- **Mean** = sum ÷ number of values. **Median** = middle value of the ordered data (average of the two middle values if n is even). **Mode** = most frequent value. **Range** = largest − smallest.

**Example 42.9.** Data: 12, 13, 13, 14, 15, 16, 45. Mean = 128 ÷ 7 ≈ 18.3; median = 14; mode = 13; range = 45 − 12 = 33.

The value 45 is an **outlier**. Without it, the mean drops to 83 ÷ 6 ≈ 13.8 and the median to 13.5. The outlier pulls the mean a lot but the median barely moves, so the median describes a "typical" value better when outliers are present.

![An outlier moves the mean much more than the median](assets/ch042-mean-median.svg)

## 42.8 Double Bar Graphs and Choosing a Display

A **double bar graph** has two bars for each category so that two groups can be compared directly.

![Double bar graph of average marks in two sections](assets/ch042-double-bar.svg)

**Example 42.10.** In the figure, Section A scores 78, 70, 64, 72, 60 and Section B 66, 74, 70, 58, 68.

- A leads in Maths by 78 − 66 = 12 marks, B leads in Science, English and Social.
- Means: A = 344 ÷ 5 = 68.8, B = 336 ÷ 5 = 67.2.

Choose the display to fit the question; Chapter 43 adds histograms and pie charts.

![Which data display to use](assets/ch042-displays.svg)

---

## Common Mistakes
1. Putting the explanatory variable on the y-axis, or not labeling axes.
2. Assuming the line of fit must go through the first and last data points or through the origin.
3. Claiming association means cause.
4. Interpreting slope as "y-value" instead of "change in y per 1 unit of x".
5. Extrapolating far beyond the data (e.g. a prediction of 124 points on a 100-point test).
6. Comparing raw counts of groups with different sizes instead of relative frequencies.
7. Computing relative frequencies from the wrong total (row vs. column vs. grand total).

---

## Practice Sets

### Level A — Skills
1. Describe the association (positive, negative or none; linear or non-linear): (a) shoe size and height (b) outdoor temperature and heating cost (c) birth month and height (d) height of a thrown ball over time.
2. Hot-chocolate sales: (30°, 50), (40, 42), (50, 35), (60, 25), (70, 18), (80, 10) (temperature °F, cups). Describe the association.
3. Find the outlier: (1, 3), (2, 5), (3, 7), (4, 9), (5, 2), (6, 13).
4. A line of fit is y = −0.8x + 74. Interpret the slope and the intercept. Predict y when x = 55.
5. Two points on a trend line are (2, 10) and (8, 34). Find its equation and predict y when x = 5.
6. Complete the table.

| | Like pizza | Dislike | Total |
|---|---|---|---|
| Boys | 18 | ? | 30 |
| Girls | ? | 8 | 25 |
| Total | ? | ? | 55 |

7. Using Problem 6: what percent of boys like pizza? What percent of girls? Is there much association?
8. True or false: if two variables have a strong positive association, one must cause the other.

### Level B — Applications
9. Study data: (1, 60), (2, 64), (3, 71), (4, 74), (5, 80), (6, 85). Use the points (1, 60) and (6, 85) to write a line of fit, interpret its slope, and predict the score for 4.5 hours.
10. The value of a car (in dollars) is modeled by V = −1,200a + 18,000, where a = age in years. Interpret the slope and intercept; predict the value at 5 years; when does the model say the value is $0? Is that reliable?
11. Smartphones by grade. 7th grade: 34 yes, 6 no. 6th grade: 22 yes, 18 no. Make a two-way table with totals and compare the percent with a phone in each grade.
12. In Problem 11, what fraction of all students who have phones are in 7th grade? (Round to the nearest tenth of a percent.)
13. In Problem 11, what percent of all 80 students are 7th-graders with a phone?
14. A scatter plot of shoe size (x) against math test score (y) shows points scattered randomly. Describe the association and what a line of fit would look like.
15. Data: (1, 5), (2, 7), (3, 9), (4, 11), (5, 30). Identify the outlier, and give the equation that fits the other four points.

### Level C — Challenge
16. Table: Has a pet — plays a sport 24, does not 16. No pet — plays 36, does not 24. Does having a pet seem associated with playing a sport? Show your calculation.
17. A line of fit is y = 2.5x + 10. For data points (4, 22), (6, 27), (8, 28), find how far each point is above or below the line.
18. Points (1, 3), (2, 5), (3, 8), (4, 9). Which line fits better, y = 2x + 1 or y = 3x? Justify by adding the vertical misses.
19. A scatter plot shows a strong positive association between the number of firefighters sent to a fire and the dollar damage. Does sending more firefighters cause more damage? Explain.

### Level D — Extension
20. A line of fit is y = 6x + 52. Find the residual for (4, 77) and for (6, 88).
21. Find the mean, median, mode and range of 8, 11, 9, 11, 14, 11, 20.
22. Remove the outlier 20 from Question 21 and recompute the mean and median. Which changed more?
23. The marks of 6 students are 45, 52, 52, 60, 63, 98. Which average (mean, median or mode) best describes a typical student? Why?
24. The mean of 5 numbers is 12. Four of them are 8, 10, 14, 15. Find the fifth.
25. Section A marks (Maths, Science, English, Hindi, Social) are 78, 70, 64, 72, 60; Section B marks are 66, 74, 70, 58, 68. In which subjects is B ahead, and by how much?
26. Which display (bar graph, line graph, scatter plot, pie chart) suits: (a) temperature each hour of a day (b) share of a budget spent on food, rent, travel (c) height vs arm span of students?
27. (HOTS) Residuals of a line of fit are +4, −4, +4, −4, +4, −4 in order of x. The residuals are small, but is the line a good fit? Discuss.

---

## Chapter Summary
- **Residual** = actual − predicted; small, patternless residuals mean a good fit.
- **Mean, median, mode, range** summarise data; an **outlier** moves the mean more than the median.
- **Double bar graphs** compare two groups; choose the display to fit the question (Chapter 43 for histograms and pie charts).
- A scatter plot shows the relationship between two numerical variables.
- Describe **direction** (positive, negative, none), **form** (linear, non-linear), **strength**, and note **clusters** and **outliers**.
- A **line of fit** is drawn through the middle of the points; find its equation with two points on the line.
- **Slope** = change in y per 1 unit of x; **intercept** = predicted y when x = 0. Interpret them in context.
- **Interpolate** inside the data range; be careful with **extrapolation**.
- **Two-way tables** summarize two categorical variables; compare **relative frequencies** to look for association.
- Association is not causation.

---

## Answer Key
1. (a) positive, roughly linear (b) negative, linear (c) none (d) non-linear (arch).
2. Negative, linear (strong): as temperature rises, sales fall.
3. (5, 2).
4. Slope −0.8: each 1°F warmer is associated with about 0.8 fewer cups sold.
   - Intercept 74: predicted sales at 0°F (outside the data range, so not very reliable).
   - At 55: −0.8(55) + 74 = 30 cups.
5. m = 24/6 = 4; 10 = 4(2) + b → b = 2; y = 4x + 2; at x = 5: 22.
6. Boys dislike 12; girls like 17; total like 35; total dislike 20 (check: 35 + 20 = 55).
7. Boys: 18/30 = 60%; girls: 17/25 = 68%. The difference is small (8 points), so only a weak (if any) association.
8. False. Association does not prove causation (there may be a third variable).
9. m = (85 − 60)/5 = 5; 60 = 5(1) + b → b = 55; y = 5x + 55. Each extra hour ≈ 5 more points. At 4.5 hours: 5(4.5) + 55 = 77.5.
10. Slope: the car loses about $1,200 of value per year.
   - Intercept: the car was worth $18,000 when new (a = 0).
   - At 5 years: $12,000.
   - V = 0 at a = 15 years; this is extrapolation, and real cars keep some value, so it is not reliable.
11. 

| | Phone | No phone | Total |
|---|---|---|---|
| 7th | 34 | 6 | 40 |
| 6th | 22 | 18 | 40 |
| Total | 56 | 24 | 80 |

7th: 34/40 = 85%; 6th: 22/40 = 55%. A 30-point gap suggests an association.
12. 34/56 ≈ 60.7%.
13. 34/80 = 42.5%.
14. No association; the best line would be almost horizontal with slope near 0.
15. Outlier: (5, 30). The other four points fit y = 2x + 3.
16. Pet: 24/40 = 60% play; no pet: 36/60 = 60% play. Equal percentages → no association.
17. Predictions: 20, 25, 30. (4, 22) is 2 above; (6, 27) is 2 above; (8, 28) is 2 below.
18. Line y = 2x + 1: predictions 3, 5, 7, 9 → misses 0, 0, 1, 0 (total 1). Line y = 3x: predictions 3, 6, 9, 12 → misses 0, 1, 1, 3 (total 5). y = 2x + 1 fits better.
19. No. A larger fire (a hidden third variable) causes both more firefighters and more damage; the association is not causal.
20. (4, 77): predicted 6(4) + 52 = 76, residual +1. (6, 88): predicted 88, residual 0.
21. Sum 84 ÷ 7 = 12 (mean); ordered 8, 9, 11, 11, 11, 14, 20 → median 11; mode 11; range 20 − 8 = 12.
22. Without 20: mean = 64 ÷ 6 ≈ 10.67, median 11. The mean changed by about 1.33, the median not at all.
23. Mean ≈ 61.7, median = (52 + 60)/2 = 56, mode = 52. The median (56) is best: the outlier 98 pulls the mean upward.
24. Total = 5 × 12 = 60; 60 − (8 + 10 + 14 + 15) = 13.
25. B is ahead in Science (74 − 70 = 4), English (70 − 64 = 6) and Social (68 − 60 = 8). A is ahead in Maths (12) and Hindi (14).
26. (a) line graph (b) pie chart (c) scatter plot.
27. The residuals are small (all 4 points), but their strictly alternating signs form a pattern: a straight line misses a zig-zag trend, so a good fit should have residuals with no pattern. Judge by the size relative to the data's spread as well as the pattern.
