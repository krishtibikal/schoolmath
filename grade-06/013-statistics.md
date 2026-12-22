# Chapter 13 — Statistics: Center, Spread and Graphs
*Grade 6*

## Learning Goals
By the end of this chapter you will be able to:
- Recognize a statistical question as one that expects variability in the data.
- Describe a distribution by its center, spread and overall shape.
- Compute and interpret the mean, median, mode, range, interquartile range (IQR) and mean absolute deviation (MAD).
- Display numerical data with dot plots, histograms and box plots.
- Collect and organize raw data with tally marks and frequency tables.
- Draw and read pictographs, bar graphs and double bar graphs, choosing a suitable scale.
- Choose the most appropriate measure of center and spread for a data set and justify the choice in context.

## Vocabulary
**statistical question**, **data**, **variability**, **distribution**, **mean**, **median**, **mode**, **range**, **quartile**, **interquartile range (IQR)**, **mean absolute deviation (MAD)**, **outlier**, **dot plot**, **histogram**, **box plot**, **skewed**, **symmetric**, **raw data**, **tally mark**, **frequency**, **pictograph**, **bar graph**, **scale**, **double bar graph**.

---

## 13.1 Statistical Questions

A **statistical question** is one for which you *expect the answers to vary*.

| Question | Statistical? |
|---|---|
| How tall is the Eiffel Tower? | No — one answer. |
| How many pets do students at my school own? | **Yes** — answers vary from student to student. |
| How old is my teacher? | No — one answer. |
| How long do sixth graders spend on homework each night? | **Yes**. |

The answers to a statistical question are **data**. A **distribution** shows all the values and how often each occurs. We describe it by its **center**, **spread** and **shape**.

---

## 13.2 Measures of Center

Suppose ten students report their number of pets: **2, 3, 3, 4, 4, 4, 5, 5, 6, 9**.

![Dot plot of pets](assets/ch013-dotplot.svg)

### Mean
The **mean** is the sum of the values divided by how many there are. It is the *fair share* value: the number each would have if everything were shared evenly.

Mean = (2 + 3 + 3 + 4 + 4 + 4 + 5 + 5 + 6 + 9) ÷ 10 = 45 ÷ 10 = **4.5**.

**Example 13.1 (fair share).** Five stacks of books have 2, 3, 6, 5, 4 books.

- Total = 20
- Moving books from tall stacks to short ones until all are equal gives 20 ÷ 5 = **4** each.

![The mean as fair share](assets/ch013-mean-leveling.svg)

### Median
The **median** is the middle value when the data are ordered. If the number of values is even, take the mean of the two middle values.

For the pet data (10 values), the middle two are the 5th and 6th: 4 and 4, so the median is **4**.

**Example 13.2.** Median of 3, 4, 5, 6, 7, 7, 7, 9 (8 values): middle two are 6 and 7 → (6 + 7) ÷ 2 = **6.5**.

### Mode
The **mode** is the value that occurs most often. For the pets it is **4** (three times). A data set can have more than one mode or none.

---

## 13.3 Measures of Spread

**Spread** tells how far apart the data are.

- **Range** = maximum − minimum. Pets: 9 − 2 = **7**.
- **Quartiles** split the ordered data into four parts. **Q1** is the median of the lower half, **Q3** the median of the upper half.
- **Interquartile range (IQR)** = Q3 − Q1: the spread of the middle half of the data.

**Example 13.3.** Pet data: lower half 2, 3, 3, 4, 4 → Q1 = 3. Upper half 4, 5, 5, 6, 9 → Q3 = 5. IQR = 5 − 3 = **2**.

### Mean Absolute Deviation (MAD)
**MAD** is the average distance of the data values from the mean.

Steps: (1) find the mean, (2) find each value's distance from the mean, (3) average those distances.

**Example 13.4.** Find the MAD of 4, 6, 7, 9, 9.
Mean = 35 ÷ 5 = 7. Distances: 3, 1, 0, 2, 2. Sum = 8. MAD = 8 ÷ 5 = **1.6**.

![MAD table](assets/ch013-mad.svg)

**Why it works:** A MAD of 1.6 means the values are, on average, 1.6 units from the mean. A bigger MAD means more variability.

![Same mean, different spread](assets/ch013-spread.svg)

Both sets above have mean 5, but Set A (4, 5, 5, 5, 6) has MAD 0.4 and Set B (1, 3, 5, 7, 9) has MAD 2.4. Two sets can share a center and still look very different.

---

## 13.4 Graphs of Numerical Data

### Dot plot
Each value is a dot above a number line; repeated values stack. Good for small data sets (see the pet plot above). It shows clusters, gaps and possible **outliers** (values far from the others, such as 9).

### Histogram
A **histogram** groups data into equal-width intervals; bar height shows the count. Bars touch, since the intervals continue with no gaps.

**Example 13.5.** Twenty students' minutes of homework: 3 in 0–9, 7 in 10–19, 5 in 20–29, 3 in 30–39, 2 in 40–49.

![Histogram of homework time](assets/ch013-histogram.svg)

- Total students: 3 + 7 + 5 + 3 + 2 = **20**.
- At least 30 minutes: 3 + 2 = **5** students.
- The median is the average of the 10th and 11th values. Cumulative counts: 3, then 10, so both lie in **10–19**.
- Shape: most data are on the left with a tail to the right → **skewed right**.

A histogram shows shape and center but not exact values.

### Box plot
A **box plot** uses the **five-number summary**: minimum, Q1, median, Q3, maximum.

![Box plot of pet data](assets/ch013-boxplot.svg)

For the pet data: min 2, Q1 3, median 4, Q3 5, max 9. The box covers the middle 50%; the whiskers reach the extremes. Each section contains about a quarter of the data.

---

## 13.5 Choosing Measures and Describing Distributions

**Outliers affect the mean, not the median.**

**Example 13.6.** Remove the 9 from the pet data: 2, 3, 3, 4, 4, 4, 5, 5, 6.
Mean = 36 ÷ 9 = **4** (was 4.5). Median is still **4**. The outlier pulled the mean up but did not change the median.

**Example 13.7.** Annual salaries (thousands): 30, 32, 35, 36, 38, 150.
Mean = 321 ÷ 6 = **53.5**. Median = (35 + 36) ÷ 2 = **35.5**.
The median (35.5) describes a typical salary better; the 150 inflates the mean.

| Data shape | Best center | Best spread |
|---|---|---|
| Roughly symmetric, no outliers | mean | MAD (or range) |
| Skewed or has outliers | median | IQR |

**Describing a distribution in context.** A complete description includes:
1. The number of observations and what was measured (with units).
2. The center (mean or median) and spread (IQR or MAD).
3. Shape, clusters, gaps and outliers.
4. What it means for the situation.

Example: "Ten students own a median of 4 pets (IQR 2). The data cluster between 3 and 5 pets, with one student owning 9, which is unusually many."

---

## 13.6 Data Handling: Tally Marks, Pictographs and Bar Graphs

**Raw data** is information collected but not yet organized. To make sense of it, we count how often each value occurs (its **frequency**) and then display it.

### Tally marks and frequency tables
Make one stroke for each observation, and the **fifth stroke crosses the four before it**, so groups of five are easy to read.

![Tally marks and frequency table](assets/ch013-tally.svg)

**Example 13.12.** Twenty-two students named a favourite fruit: mango 9, apple 5, banana 6, grapes 2. Total: 9 + 5 + 6 + 2 = **22** ✓. The tally for mango is 卌 ||||  (one group of five and four more). The mode (most popular) is **mango**.

**Checking:** always add the frequencies and compare with the number of observations; a mismatch means a miscount.

### Pictographs
A **pictograph** uses a small picture (symbol) to stand for a number of items. The **key** tells how many items one symbol represents.

![Pictograph of books read](assets/ch013-pictograph.svg)

**Example 13.13.** With the key ☺ = 4 books: Asha 12 books (3 symbols), Ben 8 (2), Chen 14 (3½: three whole and a half = 3 × 4 + 2), Divya 6 (1½).

- Total books = 12 + 8 + 14 + 6 = **40**
- Mean per student = 40 ÷ 4 = **10 books**
- A half-symbol stands for half the key value, so choose a key that keeps the pictures easy to draw (a key of 4 works well here).

### Bar graphs
A **bar graph** shows data with bars of equal width whose lengths are proportional to the values. Choose a scale so the largest value fits; keep the spacing between bars equal; label both axes and give the graph a title.

![Bar graph of favourite sports](assets/ch013-bargraph.svg)

**Example 13.14 (reading).** Favourite sports of 42 students: Cricket 14, Football 10, Hockey 6, Tennis 4, Chess 8 (14 + 10 + 6 + 4 + 8 = 42).
- Most popular: **Cricket** (14). Least popular: **Tennis** (4).
- Difference between cricket and tennis: 14 − 4 = **10**.
- Fraction preferring football: 10/42 = 5/21.
- Cricket and football together: 24 students, more than half of 42.

**Scale.** If the longest bar is 14 and the graph is 7 cm tall, a scale of 1 cm = 2 students works. A scale that starts above zero or has unequal steps can make small differences look huge: read the axis, not just the bar lengths.

### Double bar graphs
A **double bar graph** puts two bars side by side for each category to compare two sets of data.

![Double bar graph of two tests](assets/ch013-double-bar.svg)

**Example 13.15.** Marks out of 25 in two tests (Test 1, Test 2): Maths 18, 20; Science 15, 14; English 12, 15; Hindi 16, 18.
- Improvement in Maths: 20 − 18 = **2**. Science went *down* by **1**. English improved most, by **3**.
- Average of Test 1: (18 + 15 + 12 + 16) ÷ 4 = 61 ÷ 4 = **15.25**. Test 2: 67 ÷ 4 = **16.75**.
- The class did better overall in Test 2.

### Choosing a display
| Data | Good display |
|---|---|
| Counting categories (fruits, sports) | frequency table, pictograph, bar graph |
| Comparing two groups | double bar graph |
| Numerical data with spread | dot plot, histogram, box plot (Section 13.4) |

A bar graph compares separate categories (gaps between bars); a histogram shows numerical intervals (no gaps).

---

## Common Mistakes
1. Finding the median without ordering the data first.
2. Forgetting to average the two middle values when n is even.
3. Dividing by the wrong count when finding the mean.
4. Using "range" and "IQR" as if they were the same; IQR ignores the extremes.
5. Leaving gaps between histogram bars or using unequal interval widths.
6. Forgetting to take distances as positive when computing MAD.

---

## Practice Sets

### Level A — Skills
1. Which are statistical questions? (a) How old is my teacher? (b) How many pets do students in my school own? (c) What is the height of the Eiffel Tower? (d) How long do 6th graders spend on homework each night?
2. For 3, 7, 5, 9, 7, 6, 7, 4 find the mean, median, mode and range.
3. Quiz scores (out of 10): 6, 7, 7, 8, 8, 8, 9, 9, 10, 10. Make a dot plot, then give the mean and median and describe the shape.
4. For 2, 4, 5, 7, 8, 10, 12, 15 find the median, Q1, Q3, IQR and range.
5. Find the MAD of 3, 5, 8, 10, 4.
6. Group the data 12, 15, 18, 21, 22, 25, 27, 31, 33, 38, 41, 45 into intervals 10–19, 20–29, 30–39, 40–49 and give the counts.
7. Give the five-number summary of 12, 15, 15, 18, 20, 22, 30 and the IQR.
8. The mean of five numbers is 12. Four of them are 10, 14, 9 and 15. Find the fifth.

### Level B — Applications
9. Travel times to school (minutes): 5, 10, 10, 15, 20, 45. Find the mean and median. Which better describes a typical trip? Why?
10. Test scores so far: 82, 90, 78, 86. What score on the fifth test gives a mean of 85?
11. Salaries (thousands): 30, 32, 35, 36, 38, 150. Find the mean and median and say which is more typical.
12. Bus waits: Route A: 8, 9, 10, 10, 11 min; Route B: 2, 6, 10, 14, 18 min. Both have mean 10. Compute each MAD. Which route is more predictable?
13. Use the histogram in Example 13.5: how many students did at least 30 minutes? In which interval is the median? What is the shape?
14. A box plot of plant heights (cm) has min 4, Q1 6, median 9, Q3 14, max 20. Find the range and IQR. About what percent of plants are taller than 14 cm? Between which two heights does the middle half lie?

### Level C — Challenge
15. The mean of six numbers is 10. A seventh number is added and the mean becomes 11. What is the seventh number?
16. Create a five-number data set with mean 8, median 7 and range 10.
17. Data: 4, 5, 5, 6, 7. Add the value 100. Find the mean and median before and after. Which changed more? Why?
18. Give two data sets with the same mean and the same median but different MADs. Compute the MADs.
19. Make a tally table for the data: red, blue, red, green, blue, red, red, green, blue, red, blue, red. Find the frequencies, the total and the mode.
20. A pictograph uses ☺ = 4 cars. A road shows 3½ symbols on Monday and 5 on Tuesday. How many cars each day, and in all?
21. Draw a pictograph with key ☺ = 4 for: Asha 12, Ben 8, Chen 14, Divya 6. How many symbols does each need? (A half symbol is allowed.)
22. Favourite sports (Cricket 14, Football 10, Hockey 6, Tennis 4, Chess 8). Which sport is chosen by exactly twice as many students as another? What fraction of the class chose hockey?
23. Draw a bar graph for: Walk 12, Bicycle 20, Bus 28, Car 8, using a scale of 1 cm = 4 students. What are the bar heights?
24. Using the double bar data (Test 1: 18, 15, 12, 16; Test 2: 20, 14, 15, 18), find the total marks in each test and the subject with the smallest change.
25. (HOTS) A bar graph's vertical axis starts at 50 instead of 0, so bars of 52 and 56 look very different. Explain why this is misleading and what you would change.
26. (HOTS) Marks of 10 students: 7, 8, 5, 9, 8, 6, 8, 10, 7, 8. Build a frequency table, find the mode, mean and median, and decide which display suits it best.

---

## Chapter Summary
- Tally marks (groups of five) and frequency tables organize raw data; pictographs need a key; bar graphs need equal widths, a scale and labels; double bar graphs compare two data sets.
- Statistical questions anticipate variable answers.
- Mean = fair share; median = middle; mode = most frequent.
- Spread: range, IQR (Q3 − Q1) and MAD (average distance from the mean).
- Display data with dot plots, histograms (equal-width bins) and box plots (five-number summary).
- Use the median and IQR for skewed data or data with outliers; mean and MAD for symmetric data. Always describe in context.

---

## Answer Key
1. (b) and (d).
2. Sum 48, mean 6. Sorted: 3, 4, 5, 6, 7, 7, 7, 9 → median (6 + 7) ÷ 2 = 6.5. Mode 7. Range 9 − 3 = 6.
3. Dots: 6 (1), 7 (2), 8 (3), 9 (2), 10 (2). Mean 82 ÷ 10 = 8.2, median 8. Most scores are high with a tail toward the low end → skewed left.
4. Median (7 + 8) ÷ 2 = 7.5. Q1 = (4 + 5) ÷ 2 = 4.5. Q3 = (10 + 12) ÷ 2 = 11. IQR = 6.5. Range = 13.
5. Mean 6; distances 3, 1, 2, 4, 2; sum 12; MAD 2.4.
6. 10–19: 3; 20–29: 4; 30–39: 3; 40–49: 2.
7. Min 12, Q1 15, median 18, Q3 22, max 30. IQR 7.
8. Total 60; known sum 48; fifth number 12.
9. Mean 105 ÷ 6 = 17.5; median (10 + 15) ÷ 2 = 12.5. The median is more typical because the 45-minute trip is an outlier.
10. Needed total 5 × 85 = 425. Current total 336. Fifth score 89.
11. Mean 53.5, median 35.5. The median is more typical.
12. Route A: distances 2, 1, 0, 0, 1 → MAD 0.8. Route B: 8, 4, 0, 4, 8 → MAD 4.8. Route A is more predictable.
13. 5 students (3 + 2). Median in 10–19. Skewed right.
14. Range 20 − 4 = 16; IQR 14 − 6 = 8; about 25%; the middle half lies between 6 and 14 cm.
15. Total before 60; after 7 × 11 = 77; seventh number 17.
16. One example: 3, 7, 7, 10, 13 (sum 40, mean 8, median 7, range 10).
17.
   - Before: mean 5.4, median 5
   - After (4, 5, 5, 6, 7, 100): mean 127 ÷ 6 ≈ 21.2, median (5 + 6) ÷ 2 = 5.5
   - The mean changed much more because it uses every value, including the outlier.
18. Set A: 4, 5, 5, 5, 6 (mean 5, median 5, MAD 0.4). Set B: 1, 3, 5, 7, 9 (mean 5, median 5, MAD 2.4).
19. Red 6, Blue 4, Green 2; total 12 ✓; mode red.
20. Monday: 3½ × 4 = 14 cars. Tuesday: 5 × 4 = 20 cars. Total 34 cars.
21. Asha 3 symbols, Ben 2, Chen 3½, Divya 1½.
22. Chess (8) is twice Tennis (4). Hockey: 6/42 = 1/7.
23. Heights: Walk 3 cm, Bicycle 5 cm, Bus 7 cm, Car 2 cm.
24. Test 1 total 61, Test 2 total 67. Changes: Maths +2, Science −1, English +3, Hindi +2; smallest change is Science (1 mark).
25. Starting at 50 cuts the bars so that a difference of 4 looks like the bar is more than twice as tall. Start the axis at 0 (or mark a break) so bar lengths are proportional.
26.
   - Marks 5:1, 6:1, 7:2, 8:4, 9:1, 10:1 (total 10)
   - Mode 8
   - Mean 76 ÷ 10 = 7.6
   - Sorted 5, 6, 7, 7, 8, 8, 8, 8, 9, 10 so median 8
   - A bar graph or dot plot suits it.
