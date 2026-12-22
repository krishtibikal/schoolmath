# Chapter 25 — Random Sampling and Inference
*Grade 7*

## Learning Goals
By the end of this chapter you will be able to:
- Find and interpret the **mean, median, mode and range** of a data set, and choose the best measure.
- Read, draw and compare **bar graphs and double bar graphs**, and spot misleading graphs.
- Distinguish a **population** from a **sample** and explain when a sample supports valid inferences.
- Recognize biased sampling methods and design a random sample.
- Use data from a random sample to estimate a population proportion or mean.
- Use repeated samples (or simulations) to see how much estimates vary and how sample size affects that.
- Compare two data distributions using center (mean or median) and variability (MAD or IQR), and describe the difference as a multiple of the variability.

## Vocabulary
**population**, **sample**, **random sample**, **representative**, **bias**, **inference**, **proportion**, **simulation**, **variability**, **mean absolute deviation (MAD)**, **median**, **interquartile range (IQR)**, **overlap**, **mean**, **mode**, **range**, **outlier**, **bar graph**, **double bar graph**, **scale**.

---

## 25.1 Populations and Samples
A **population** is the entire group you want to learn about (all 900 students at a school). A **sample** is a smaller part of the population that you actually measure (60 students). Counting everyone can be expensive, slow, or impossible (testing every light bulb would destroy them all!), so we use a sample to make an **inference**, an educated conclusion about the whole population.

![Population and sample](assets/ch025-population-sample.svg)

A sample gives reliable information only if it is **representative**, that is, it has the same mix of characteristics as the population. The best way to get this is **random sampling**: every member of the population has an equal chance of being chosen.

**Example 25.1.** To learn the favorite lunch of all students in a school, which is better?
- (a) Ask the first 30 students in the lunch line. *Not random*: it may be the students who like the hot lunch.
- (b) Number every student on the roster and use a random-number generator to choose 30. **Random** and likely representative.

### Bias
A sampling method is **biased** if it systematically favors certain answers.

![Which samples are representative?](assets/ch025-bias.svg)

Common sources of bias:
- **Convenience sampling**: choosing people who are easy to reach.
- **Voluntary response**: only people with strong opinions answer.
- **Leading questions**: wording pushes a particular answer ("Don't you agree the cafeteria food is terrible?" → "How would you rate the cafeteria food?").

**Example 25.2.** A principal wants to know the average time students spend on homework.

- She asks the 20 members of the math club
- These students probably spend *more* time on math than most, so the estimate is likely **too high**

---

## 25.2 Using a Random Sample to Estimate
When a sample is random, its statistics are good estimates of the population's.

**Example 25.3 — Estimating a proportion.** In a random sample of 80 students at a school of 1,500, 56 say they like the new schedule.

- Sample proportion = 56 ÷ 80 = 0.70 = 70%
- Prediction for the school: 0.70 × 1,500 = **about 1,050 students**

**Example 25.4 — Quality control.** An inspector tests 50 randomly chosen phones from 2,000; 3 are defective. 3 ÷ 50 = 6% → about 0.06 × 2,000 = **120 defective phones**.

**Example 25.5 — Averaging several samples.** Five random samples of 20 beans from a jar have 12, 9, 11, 13 and 10 red beans.

- Proportions: 0.60, 0.45, 0.55, 0.65, 0.50, with mean 0.55
- Scale up to a jar of 600 beans: expect **about 330 red beans**
- One sample alone might say 270 (0.45) or 390 (0.65); combining samples reduces the luck of any one draw

**Estimating a mean.** The sample mean estimates the population mean. A random sample of 10 families has these numbers of pets: 3, 5, 2, 6, 4, 5, 3, 7, 4, 1. Mean = 40 ÷ 10 = **4 pets per family**.

---

## 25.3 How Much Do Samples Vary?
Different random samples give *different* results. Suppose 60% of a town supports a new park (we pretend we know this). We simulated 60 different random samples of 25 people each and recorded the sample proportion in each.

![60 simulated samples of size 25](assets/ch025-sim-dotplot.svg)

Results: the proportions ranged from 0.36 to 0.80, but **50 of the 60 samples (about 83%)** fell between 0.48 and 0.72. The center of the pile is near 0.60, the true value. So:
- A single sample can miss the truth by several percentage points.
- Observing 0.52 in one sample would not make us doubt that the true proportion is 0.60.
- Observing 0.36 would be unusual, only 2 of 60 samples were that low.

### Sample size matters
Larger random samples vary **less**: the estimates cluster more tightly around the true value.

![Bigger samples vary less](assets/ch025-sample-size.svg)

A sample of 10 might be off by about 16 percentage points typically; a sample of 160 by only about 4. To cut the typical error in half you need about **four times** as many people.

**Example 25.6 — Is the claim believable?** A candidate says 60% of voters support her.

- A random sample of 25 voters finds 13 support her (52%)
- The simulation shows samples of that size often land between 48% and 72% when the true value is 60%, so the poll **does not contradict** her claim

---

## 25.4 Comparing Two Populations
To compare two groups, describe **center** and **variability**.

- Mean ↔ **MAD** (mean absolute deviation): the average distance of data from the mean.
- Median ↔ **IQR** (Q3 − Q1): the width of the middle half of the data.

**Example 25.7 — Mean and MAD.** Quiz scores (10 students each):
Class A: 62, 65, 68, 70, 72, 74, 75, 78, 80, 86.
Class B: 70, 74, 76, 78, 80, 82, 84, 86, 88, 92.

| | Mean | MAD |
|---|---|---|
| A | 73 | 5.6 |
| B | 81 | 5.4 |

*Computing MAD for A:* distances from 73 are 11, 8, 5, 3, 1, 1, 2, 5, 7, 13; sum = 56; 56 ÷ 10 = 5.6.

The means differ by 81 − 73 = 8, and the variabilities are about 5.5, so the difference is **about 1.5 times the MAD**: a fairly clear difference, though the two distributions still overlap.

**Example 25.8 — Box plots.** Two box plots display the lengths of leaves from two trees.

![Two box plots](assets/ch025-boxplots.svg)

Tree A: median 18, Q1 = 14, Q3 = 23 → IQR 9. Tree B: median 27, Q1 = 22, Q3 = 31 → IQR 9. The medians differ by 9, **one IQR**. The spreads are equal; B's typical leaf is longer by about one IQR. Because the boxes overlap only slightly, we have good evidence that the leaves of B are generally longer.

**Rule of thumb.** The bigger the difference between centers compared with the variability, the more convincing the difference is. A difference of 2 or more MADs is a strong separation; a difference smaller than 1 MAD is easily due to chance.

---

## 25.5 Data Handling: Mean, Median, Mode and Range
Before comparing or sampling, we need good ways to **summarize** a data set.

| Measure | What it is | How to find it |
|---|---|---|
| **Mean** (average) | fair-share value | sum of observations ÷ number of observations |
| **Median** | middle value | order the data; middle one (odd count) or mean of the two middle ones (even count) |
| **Mode** | most frequent value | the value that occurs most often (there may be none, one or several) |
| **Range** | spread, largest to smallest | maximum − minimum |

**Example 25.9.** Data: 2, 3, 3, 5, 6, 6, 6, 9 (eight values).
Mean = 40 ÷ 8 = **5**. Median: the 4th and 5th values are 5 and 6, so (5 + 6) ÷ 2 = **5.5**. Mode = **6** (occurs three times). Range = 9 − 2 = **7**.

![Mean as a balance point](assets/ch025-mean-balance.svg)

The **mean is the balance point**: the distances of the values below it (3 + 2 + 2 = 7) equal the distances above it (1 + 1 + 1 + 4 = 7).

**Example 25.10 — Odd count.** Data 15, 3, 9, 7, 11.

- Ordered: 3, 7, 9, 11, 15; the median is the middle one, **9**
- Mean = 45 ÷ 5 = 9

**Example 25.11 — Finding a missing value.** The mean of 5 numbers is 12.

- Four of them are 10, 14, 9 and 15
- Total = 5 × 12 = 60; the four add to 48, so the fifth is **12**
- Similarly, if test scores 70 and 80 are known and the mean of three tests must be 80, the third score must be 3 × 80 − 150 = **90**

**Example 25.12 — Effect of an outlier.** Weekly pocket money ($): 20, 22, 24, 26, 28 → mean 24, median 24.

- Add one rich friend's $100: the data become 20, 22, 24, 26, 28, 100
- Mean = 220 ÷ 6 ≈ **36.7**, median = (24 + 26) ÷ 2 = **25**
- One extreme value pulls the mean a lot but the median barely moves, so for skewed data the **median** is often a better "typical" value

**Which measure?** Mean uses every value; median resists outliers; mode is the only one that works for categories (the most popular shirt size).

---

## 25.6 Bar Graphs and Double Bar Graphs
A **bar graph** shows data in categories with bars of equal width; the **height** shows the amount. Choose a **scale** (for example 1 unit = 5 students) and label the axes.

![Bar graph of favourite fruits](assets/ch025-bar.svg)

**Example 25.13.** Reading the fruit graph (80 students): Apple 12, Banana 18, Mango 25, Orange 10, Grapes 15.

- Most popular: **Mango** (the mode, 25)
- Mango − Orange = **15** more students
- Banana is 18 ÷ 80 = **22.5%** of the class
- Total = 12 + 18 + 25 + 10 + 15 = 80 ✓

A **double bar graph** puts two bars side by side for each category so two sets of data can be compared directly.

![Double bar graph of marks](assets/ch025-double-bar.svg)

**Example 25.14.** Marks of Rita and Sam in five subjects.

- Rita: English 72, Maths 85, Science 78, Social 66, Art 90
- Sam: 65, 92, 70, 74, 82
- Rita is higher in English, Science and Art; Sam in Maths and Social
- Means: Rita 391 ÷ 5 = **78.2**, Sam 383 ÷ 5 = **76.6**
- Rita's average is 1.6 marks higher; the biggest single gap is in Maths (Sam +7)

### Misleading graphs
A graph that starts its vertical axis above 0 (or has uneven scales) exaggerates differences.

![Misleading axis](assets/ch025-misleading.svg)

**Example 25.15.** Two scores of 92 and 96 differ by only 4 ÷ 92 ≈ 4.3%, yet a graph whose axis starts at 90 makes one bar look several times taller. Always check the **starting value and the scale** of an axis.

---

## Common Mistakes
1. Believing a big sample fixes bias. A huge *biased* sample is still biased.
2. Treating a voluntary-response poll as random.
3. Expecting a sample proportion to equal the population proportion exactly.
4. Concluding a population value from a sample of 5 or 10.
5. Comparing centers without mentioning variability.
6. Computing MAD with distances that can be negative; use absolute distances.
7. Finding the median without ordering the data first.
8. With an even number of values, picking one of the middle two instead of their mean.
9. Saying "there is no mode" when a value does repeat, or taking the largest *frequency* instead of the *value* as the mode.
10. Reading a bar graph by bar *height* alone without checking the scale or whether the axis starts at 0.
11. Computing range as the largest value only, instead of largest − smallest.

---

## Practice Sets

### Level A — Skills
1. Identify the population and the sample: A school has 900 students; 60 are surveyed about sleep.
2. Which are random samples? (a) every 10th name on a shuffled list (b) volunteers online (c) 30 names drawn from a hat of all students (d) students in the front row.
3. In a random sample of 80 of 400 students (school of 1,500), 56 like music. Estimate how many of the 1,500 like it.
4. 25 of 200 randomly selected bulbs are defective. Estimate the defective bulbs in a shipment of 8,000.
5. Rewrite as a fair question: "Don't you agree the cafeteria food is terrible?"
6. Data: 3, 5, 2, 6, 4, 5, 3, 7, 4, 1. Find the mean, median and MAD.
7. Five samples of 20 beans had 12, 9, 11, 13, 10 red beans. Estimate the red beans in a jar of 600.
8. Why is it biased to ask only fans at a basketball game "What's your favorite sport?"

### Level B — Applications
9. Class A: 62, 65, 68, 70, 72, 74, 75, 78, 80, 86. Class B: 70, 74, 76, 78, 80, 82, 84, 86, 88, 92. Find each mean and MAD, and the difference in means as a number of MADs.
10. A random poll of 200 voters finds 120 favor a measure. Estimate the number of supporters in a town of 15,000, and say whether "a majority" seems reasonable.
11. Using the simulation in §18.3 (true p = 0.60, n = 25): if one sample gives 0.52, should we doubt p = 0.60? If one gives 0.36?
12. An inspector tests 50 of 2,000 phones and finds 3 defective. Estimate the defective count.
13. Compare typical errors for samples of 10 and 160 (see the figure). How many times larger is the second sample?
14. Tree A: median 18, IQR 9; Tree B: median 27, IQR 9. Express the difference of medians in IQRs.
15. A random sample of 40 students finds 14 walk to school. Estimate how many of 800 walk.

### Level C — Challenge
16. Describe a plan to select a random sample of 60 from 900 students to estimate the average sleep time.
17. Why can't a random sample of 10 reliably estimate a population proportion? Use the idea of variability.
18. Team X heights: mean 160 cm, MAD 4 cm. Team Y: mean 168 cm, MAD 4 cm. By how many MADs do they differ? What does that suggest?
19. One poll of 100 says 46% support an issue; another of 100 says 52%. Could the true proportion be 50%?
20. A student asks 20 friends about screen time. Identify the bias and its likely direction.

### Additional Practice — Data Handling

**Level A — Skills**
21. Find the mean of 4, 8, 6, 10, 12.
22. Find the median of 15, 3, 9, 7, 11 and of 12, 5, 8, 20, 9, 6.
23. Find the mode of 2, 3, 3, 4, 5, 3, 6, 5.
24. Find the range of 14, 9, 22, 17, 5.
25. Read the fruit bar graph (Apple 12, Banana 18, Mango 25, Orange 10, Grapes 15): which fruit is most popular, and how many more students chose Mango than Orange?
26. What percent of the 80 students chose Banana?

**Level B — Applications**
27. The mean of five numbers is 12; four of them are 10, 14, 9 and 15. Find the fifth.
28. Two test scores are 70 and 80. What score on a third test gives a mean of 80?
29. Weekly pocket money: 20, 22, 24, 26, 28 dollars. Find the mean and median. A friend with $100 joins; find the new mean and median and explain which changed more.
30. Rita's marks: English 72, Maths 85, Science 78, Social 66, Art 90. Sam's: 65, 92, 70, 74, 82. Find each mean and say in which subjects Rita is higher.
31. Data 2, 3, 3, 5, 6, 6, 6, 9: find the mean, median, mode and range. Show that the distances of the data from the mean balance.
32. A graph shows 92 and 96 as bars on an axis that starts at 90. Why is it misleading? What is the true percent difference?
33. Six numbers have mean 20. One of them, 18, is replaced by 30. Find the new mean.

**Level C — Challenge**
34. Give a data set of five numbers with mean 10, median 8, and mode 7.
35. Can the mean of a data set be larger than every value? Can the median be a number that is not in the data? Explain.
36. The mean of 8 numbers is 15 and of 12 other numbers is 20. Find the mean of all 20 numbers.
37. Class A scored 62, 65, 68, 70, 72, 74, 75, 78, 80, 86 and class B 70, 74, 76, 78, 80, 82, 84, 86, 88, 92. Compare the two using mean, median and range.

---

## Chapter Summary
- Use a **random** sample so each member has an equal chance of being included.
- Biased methods (convenience, voluntary response, leading questions) give misleading results.
- Estimate a population proportion with the sample proportion and scale up: proportion × population size.
- Sample estimates vary; larger samples vary less (about 4× the sample size halves the typical error).
- Compare distributions with center and spread; express the difference in MADs or IQRs.
- Mean = sum ÷ count (balance point); median = middle of ordered data; mode = most frequent value; range = max − min. An outlier moves the mean much more than the median.
- Bar graphs use equal-width bars and a clear scale; double bar graphs compare two data sets; always check that the axis starts at 0.

---

## Answer Key
1. Population: all 900 students; sample: the 60 surveyed.
2. (a), (c) are random. (b) and (d) are biased.
3. 56 ÷ 80 = 0.70; 0.70 × 1,500 = 1,050.
4. 25 ÷ 200 = 12.5%; 0.125 × 8,000 = 1,000.
5. E.g., "How would you rate the cafeteria food (excellent, good, fair, poor)?"
6. Mean 4; median 4; MAD 1.4.
7. Proportions .6, .45, .55, .65, .5 → mean .55; 0.55 × 600 = 330.
8. Basketball fans are likely to favor basketball: convenience/non-representative sample.
9. A: mean 73, MAD 5.6; B: mean 81, MAD 5.4; difference 8 ≈ 1.5 MADs (8 ÷ 5.5 ≈ 1.45).
10. 0.60 × 15,000 = 9,000. A majority seems reasonable since 60% is well above 50%, though sampling variation of several points is expected.
11. 0.52: no, such values are common. 0.36: yes, it is unusual (2 of 60).
12. 3 ÷ 50 = 6%; 120 phones.
13. About ±16 vs. ±4 points. The second sample is 16 times larger and its typical error is about 4 times smaller.
14. 9 ÷ 9 = 1 IQR.
15. 14 ÷ 40 = 0.35; 0.35 × 800 = 280.
16. Number students 1–900, use a random-number generator (or draw numbers from a hat) to pick 60 different numbers, survey those students.
17. With so few people, chance alone swings the proportion widely (about ±16 points), so results from different samples differ greatly.
18. 8 ÷ 4 = 2 MADs: a strong separation; Team Y is typically taller.
19. Yes. Each sample is about 2–4 points from 50%, which is within the typical variation for n = 100 (about ±5 points).
20. Convenience sample; friends are similar to the student, probably with similar (likely higher) screen time than the full school.
21. 40 ÷ 5 = 8.
22. Ordered 3, 7, 9, 11, 15 → 9. Ordered 5, 6, 8, 9, 12, 20 → (8 + 9) ÷ 2 = 8.5.
23. 3 (three times).
24. 22 − 5 = 17.
25. Mango (25); 25 − 10 = 15 more.
26. 18 ÷ 80 = 22.5%.
27. 5 × 12 − (10 + 14 + 9 + 15) = 60 − 48 = 12.
28. 3 × 80 − 150 = 90.
29. Mean 24, median 24. New: mean 220 ÷ 6 ≈ 36.7, median 25. The mean changed far more (outlier).
30. Rita 391 ÷ 5 = 78.2; Sam 383 ÷ 5 = 76.6. Rita is higher in English, Science and Art.
31. Mean 5, median 5.5, mode 6, range 7. Below the mean: distances 3 + 2 + 2 = 7; above: 1 + 1 + 1 + 4 = 7; balanced.
32. The axis does not start at 0, so a difference of 4 looks huge. True difference 4 ÷ 92 ≈ 4.3%.
33. Total was 120; new total 132; new mean 22.
34. For example 7, 7, 8, 9, 19 (sum 50, median 8, mode 7).
35. No: the mean always lies between the smallest and largest values. Yes: with an even count the median is the mean of two middle values, e.g. 5.5 in 2, 3, 3, 5, 6, 6, 6, 9.
36. (8 × 15 + 12 × 20) ÷ 20 = 360 ÷ 20 = 18.
37. A: mean 73, median 73, range 24; B: mean 81, median 81, range 22. B scores about 8 marks higher at every center with a similar spread.
