# Chapter 68 — Statistics: Mean, Median and Mode of Grouped Data
*Grade 10*

## Learning Goals
By the end of this chapter you will be able to:
- Find the **mean** of grouped data by the direct, assumed-mean and step-deviation methods.
- Find the **modal class** and the **mode** of grouped data with the formula.
- Build a **cumulative frequency** table and find the **median** of grouped data.
- Draw and read **less-than** and **more-than ogives**, and find the median from their intersection.
- Draw a histogram and a frequency polygon, and use the empirical relation 3 Median = Mode + 2 Mean.

## Vocabulary
**class interval**, **class limits**, **class width (h)**, **class mark**, **frequency**, **grouped data**, **mean**, **modal class**, **median class**, **cumulative frequency**, **ogive**, **histogram**, **frequency polygon**, **exclusive / inclusive classes**.

---

## 68.1 Grouped Data and the Running Example

When there are many observations we group them into **class intervals** (like 10–20, 20–30, …). We lose the exact values but gain a clear picture. The **class mark** of a class is the midpoint: (lower limit + upper limit) ÷ 2.

**Running example.** Marks of 50 students in an examination:

| Marks | 10–20 | 20–30 | 30–40 | 40–50 | 50–60 | 60–70 | 70–80 |
|---|---|---|---|---|---|---|---|
| Students (f) | 4 | 6 | 10 | 14 | 8 | 5 | 3 |

Here n = Σf = 50 and the class width is h = 10. The class 20–30 contains marks from 20 up to (but not including) 30 (the **exclusive** convention).

**Converting inclusive classes.** If classes are written 1–5, 6–10, 11–15, … (**inclusive**), subtract ½ of the gap (here 0.5) from each lower limit and add it to each upper limit: 0.5–5.5, 5.5–10.5, 10.5–15.5, … so the classes become continuous.

---

## 68.2 Mean of Grouped Data

We assume that each observation in a class is at the class mark xᵢ. Then

**Mean x̄ = Σ fᵢxᵢ ÷ Σ fᵢ.**

**Direct method (running example).**

| Class | f | x | fx |
|---|---|---|---|
| 10–20 | 4 | 15 | 60 |
| 20–30 | 6 | 25 | 150 |
| 30–40 | 10 | 35 | 350 |
| 40–50 | 14 | 45 | 630 |
| 50–60 | 8 | 55 | 440 |
| 60–70 | 5 | 65 | 325 |
| 70–80 | 3 | 75 | 225 |
| Total | 50 | | 2180 |

**Example 68.1.** x̄ = 2180/50 = **43.6 marks**.

**Assumed-mean method.** Pick a convenient class mark a (near the middle, here a = 45) and let dᵢ = xᵢ − a. Then

**x̄ = a + Σ fᵢdᵢ ÷ Σ fᵢ.**

*Why it works.* Σ f(x − a) = Σ fx − aΣf, so Σfd/Σf = x̄ − a.

**Example 68.2.** d = −30, −20, −10, 0, 10, 20, 30; fd = −120, −120, −100, 0, 80, 100, 90; Σfd = −70. x̄ = 45 − 70/50 = 45 − 1.4 = **43.6**. ✓

**Step-deviation method.** When all dᵢ are multiples of the class width h, let uᵢ = (xᵢ − a)/h. Then

**x̄ = a + h · Σ fᵢuᵢ ÷ Σ fᵢ.**

**Example 68.3.** u = −3, −2, −1, 0, 1, 2, 3; fu = −12, −12, −10, 0, 8, 10, 9; Σfu = −7. x̄ = 45 + 10(−7/50) = 45 − 1.4 = **43.6**. ✓ The same answer, with much smaller numbers.

**Example 68.4 (missing frequency).** The mean of the distribution below is 50. Find f₁ and f₂.

| Class | 0–20 | 20–40 | 40–60 | 60–80 | 80–100 | Total |
|---|---|---|---|---|---|---|
| f | 17 | f₁ | 32 | f₂ | 19 | 120 |

Total: 17 + f₁ + 32 + f₂ + 19 = 120 ⇒ f₁ + f₂ = 52. Using x = 10, 30, 50, 70, 90: Σfx = 170 + 30f₁ + 1600 + 70f₂ + 1710 = 3480 + 30f₁ + 70f₂ = 50 × 120 = 6000 ⇒ 30f₁ + 70f₂ = 2520. Substituting f₁ = 52 − f₂: 1560 + 40f₂ = 2520 ⇒ **f₂ = 24, f₁ = 28**.

**Example 68.5 (inclusive classes).** Classes 1–5, 6–10, 11–15, 16–20 have frequencies 3, 7, 9, 5 (n = 24). Class marks are 3, 8, 13, 18 (the same from the inclusive or the exclusive form). Σfx = 9 + 56 + 117 + 90 = 272, so x̄ = 272/24 ≈ **11.33**.

---

## 68.3 Mode of Grouped Data

The **modal class** is the class with the highest frequency. The mode is estimated by

**Mode = l + [ (f₁ − f₀) ÷ (2f₁ − f₀ − f₂) ] × h**

where l = lower limit of the modal class, h = class width, f₁ = frequency of the modal class, f₀ = frequency of the class before it, f₂ = frequency of the class after it.

![Histogram with the modal class](assets/ch068-histogram-mode.svg)

*Idea.* In the histogram, join the top corners of the modal bar to those of its neighbours with two crossing line segments; the x-coordinate of the crossing point is the mode. The formula is the algebraic version of this picture: the mode is pulled toward the neighbour with the larger frequency.

**Example 68.6.** Running example: the modal class is 40–50 (f₁ = 14), f₀ = 10, f₂ = 8, l = 40, h = 10.
Mode = 40 + (14 − 10)/(28 − 10 − 8) × 10 = 40 + 4/10 × 10 = **44 marks**.

**Example 68.7.** For the inclusive data of Example 68.5 (boundaries 0.5–5.5, …), the modal class is 10.5–15.5 (f₁ = 9), f₀ = 7, f₂ = 5. Mode = 10.5 + (9 − 7)/(18 − 7 − 5) × 5 = 10.5 + 2/6 × 5 ≈ **12.17**.

*A frequency polygon* joins the points (class mark, frequency), and extends to zero frequency at classes just before the first and after the last.

![Frequency polygon](assets/ch068-freq-polygon.svg)

---

## 68.4 Cumulative Frequency and the Median

The **cumulative frequency** (cf) of a class is the total of the frequencies of that class and all classes before it ("less than" type) .

| Marks | Frequency | Marks less than | cf |
|---|---|---|---|
| 10–20 | 4 | 20 | 4 |
| 20–30 | 6 | 30 | 10 |
| 30–40 | 10 | 40 | 20 |
| 40–50 | 14 | 50 | 34 |
| 50–60 | 8 | 60 | 42 |
| 60–70 | 5 | 70 | 47 |
| 70–80 | 3 | 80 | 50 |

The **median class** is the class whose cumulative frequency first reaches or exceeds n/2. Then

**Median = l + [ (n/2 − cf) ÷ f ] × h**

where l = lower limit of the median class, cf = cumulative frequency of the class **before** it, f = frequency of the median class, h = class width.

*Derivation.* We assume the f observations in the median class are evenly spread. We need n/2 − cf more observations after reaching l; each width unit holds f/h of them, so the distance is (n/2 − cf)·h/f.

**Example 68.8.** n/2 = 25. The cf first exceeds 25 in the class 40–50 (cf before = 20, f = 14).
Median = 40 + (25 − 20)/14 × 10 = 40 + 50/14 ≈ **43.57 marks**.

**Example 68.9 (inclusive data).** For Example 68.5, n/2 = 12. Boundaries: cf = 3, 10, 19, 24. Median class 10.5–15.5 (cf before 10, f = 9).
Median = 10.5 + (12 − 10)/9 × 5 ≈ **11.61**.

**Empirical relation.** For moderately skewed data, **3 Median = Mode + 2 Mean**. Check: 3(43.57) = 130.7 and 44 + 2(43.6) = 131.2. Very close. Use it to find a missing measure.

**Example 68.10.** If mode = 12.4 and mean = 10.5, then median = (12.4 + 21)/3 = **11.13**.

---

## 68.5 Ogives: Graphing Cumulative Frequency

An **ogive** (cumulative frequency curve) plots cumulative frequency against the **class boundary**.

**Less-than ogive.** Plot (upper limit, cf of less-than type): (10, 0), (20, 4), (30, 10), (40, 20), (50, 34), (60, 42), (70, 47), (80, 50), and join with a smooth rising curve.

![Less-than ogive and median](assets/ch068-ogive-less.svg)

**Finding the median from the ogive.** Mark n/2 = 25 on the vertical axis, go across to the curve, and drop down to the horizontal axis. The reading is the median ≈ 43.6.

**More-than ogive.** Plot (lower limit, number of observations at or above it): (10, 50), (20, 46), (30, 40), (40, 30), (50, 16), (60, 8), (70, 3), (80, 0). The curve **falls**.

![More-than ogive](assets/ch068-ogive-more.svg)

| Marks "more than or equal to" | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 |
|---|---|---|---|---|---|---|---|---|
| cf (more-than) | 50 | 46 | 40 | 30 | 16 | 8 | 3 | 0 |

**Both together.** The two ogives intersect at the point whose x-coordinate is the median. At that point the number of observations below equals the number above, i.e. both equal n/2 = 25.

![Both ogives and their intersection at the median](assets/ch068-ogives-both.svg)

**Example 68.11.** Reading off the graph: about 34 students scored less than 50; about 16 scored 50 or more (50 − 34 ✓). The curves cross at about (43.6, 25), so the median is about 43.6 marks.

---

## 68.6 Choosing the Right Measure

- **Mean:** uses every value; sensitive to extreme values.
- **Median:** the middle value; best for skewed data (e.g. incomes).
- **Mode:** the most common value; best for "most popular" (shoe sizes, typical wage).

In the running example, mean 43.6, median 43.57, mode 44: all about the same, so the distribution is nearly symmetric.

---

## Common Mistakes
- **Using the class limits instead of class marks** in the mean formula.
- **Using n instead of n/2** to find the median class.
- **Using the cf of the median class** (rather than the class before it) in the median formula.
- **Mixing up f₀ and f₂** in the mode formula (before and after the modal class).
- **Forgetting to make inclusive classes continuous** (subtract/add half the gap).
- **Plotting a less-than ogive at lower limits**, or a more-than ogive at upper limits. Less-than uses **upper** limits; more-than uses **lower** limits.
- **Forgetting h** in the step-deviation formula.
- **Applying the modal-class formula with unequal class widths** without adjusting.

---

## Practice Sets

### Level A — Skills
1. Class marks of 20–30, 30–40, 40–50: find them, and the class width.
2. Find the mean by the direct method: classes 0–10, 10–20, 20–30, 30–40, 40–50 with frequencies 5, 8, 20, 15, 7.
3. Find the same mean using the assumed mean a = 25 and the step-deviation method.
4. Find the mode of the data in problem 2.
5. Find the median of the data in problem 2.
6. Convert the inclusive classes 1–5, 6–10, 11–15 to exclusive classes.
7. For the running example, find the cumulative frequency (less than 60).
8. In the running example, how many students scored 50 or more?
9. Which two quantities does the intersection point of the two ogives give?
10. State the empirical relation among mean, median and mode.

### Level B — Applications
11. Find the mean of the running example by the assumed-mean method with a = 55, and check that you get 43.6.
12. Find f₁ and f₂ in Example 68.4 if the mean is 50, total frequency 120, with f = 17, f₁, 32, f₂, 19 (verify the answers).
13. The data: 1–5: 3, 6–10: 7, 11–15: 9, 16–20: 5. Find the median.
14. For the same data, find the mode.
15. If mode = 12.4 and mean = 10.5, find the median.
16. Draw a less-than ogive for problem 2's data and read the median.
17. Classes 0–10, 10–20, 20–30 have frequencies 5, x, 5. Show the mean is 15 whatever x is.
18. A distribution has modal class 20–30 with f₁ = 20, f₀ = 8, f₂ = 15. Find the mode.
19. A median class is 20–30 with n = 55, cf before = 13, f = 20. Find the median.
20. Explain why the mean of grouped data is only an estimate.

### Level C — Challenge
21. Prove: x̄ = a + h · Σfu / Σf, where u = (x − a)/h.
22. If the mean, median, mode of a data set are 27, 27.25, 27.06, check how close the empirical relation is.
23. The mean of a grouped distribution with class marks 10, 20, 30, 40, 50 and frequencies 4, 6, x, 6, 4 is 30. Find x and the mean's dependence on x.
24. Suppose all values of a data set are increased by 5. What happens to the mean, median and mode? What if all are multiplied by 2?
25. Explain geometrically why the two ogives intersect at the median.

---

## Chapter Summary
- **Mean of grouped data:** x̄ = Σfx/Σf; assumed mean: a + Σfd/Σf; step deviation: a + h·Σfu/Σf.
- **Mode:** l + (f₁ − f₀)/(2f₁ − f₀ − f₂) × h.
- **Median:** l + (n/2 − cf)/f × h.
- **Empirical relation:** 3 Median = Mode + 2 Mean.
- **Ogives:** less-than (upper limits, rising) and more-than (lower limits, falling); they cross at (median, n/2).
- Make inclusive classes continuous before using the formulas.

---

## Answer Key
1. 25, 35, 45; width 10.
2. n = 55; Σfx = 25 + 120 + 500 + 525 + 315 = 1485 ⇒ x̄ = **27**.
3. d = −20, −10, 0, 10, 20; u = −2, −1, 0, 1, 2; Σfu = −10 − 8 + 0 + 15 + 14 = 11; x̄ = 25 + 10(11/55) = **27**.
4. Modal class 20–30; mode = 20 + (20 − 8)/(40 − 8 − 15) × 10 = 20 + 120/17 ≈ **27.06**.
5. n/2 = 27.5; cf = 5, 13, 33; median class 20–30; median = 20 + (27.5 − 13)/20 × 10 = **27.25**.
6. 0.5–5.5, 5.5–10.5, 10.5–15.5.
7. **42**.
8. 50 − 34 = **16**.
9. The **median** (x-coordinate) and n/2 (y-coordinate).
10. 3 Median = Mode + 2 Mean.
11. d = x − 55 = −40, −30, −20, −10, 0, 10, 20; fd = −160, −180, −200, −140, 0, 50, 60; Σfd = −570; x̄ = 55 − 570/50 = 55 − 11.4 = **43.6**.
12. f₁ = **28**, f₂ = **24** (see Example 68.4).
13. **≈ 11.61**.
14. **≈ 12.17**.
15. Median = (12.4 + 2 × 10.5)/3 = **11.13**.
16. Plot (0,0), (10,5), (20,13), (30,33), (40,48), (50,55); at height 27.5 the curve reads **≈ 27.25**.
17. Class marks 5, 15, 25: Σfx = 25 + 15x + 125 = 150 + 15x and n = 10 + x, so the mean is exactly 15 for **every x**, by symmetry about 15.
18. Mode = 20 + (20 − 8)/(40 − 8 − 15) × 10 = 20 + 120/17 ≈ **27.06**.
19. n/2 = 27.5; median = 20 + (27.5 − 13)/20 × 10 = **27.25**.
20. Because we assume every observation in a class is at its midpoint; the actual values are lost.
21. Σf(x) = Σf(a + hu) = aΣf + hΣfu, divide by Σf.
22. 3(27.25) = 81.75; 27.06 + 54 = 81.06. Difference ≈ 0.69, so approximately true.
23. By symmetry about 30, the mean is 30 for **every x ≥ 0**; it does not depend on x.
24. Adding 5: mean, median and mode all increase by 5. Multiplying by 2: all are multiplied by 2.
25. A point (x, n/2) on the less-than ogive means n/2 observations are below x; on the more-than ogive it means n/2 are above x. Both hold only at the median.
