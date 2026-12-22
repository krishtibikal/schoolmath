# Chapter 52 — Statistics: Grouped Data, Histograms and Frequency Polygons
*Grade 9 · Algebra I*

## Learning Goals
By the end of this chapter you will be able to:
- Organize a large raw data set into a **grouped frequency distribution** with sensible class intervals (class width, class limits, class boundaries, class mark).
- Convert **inclusive** classes (10–19, 20–29, …) into **exclusive** (true) classes (9.5–19.5, 19.5–29.5, …).
- Build **cumulative frequency** tables (less-than and more-than) and draw a cumulative frequency curve (**ogive**).
- Draw a **histogram** for equal and for **unequal class widths** (using an adjusted frequency, or "frequency density").
- Draw a **frequency polygon** with and without a histogram, and use polygons to compare data sets.
- Calculate the **mean of grouped data** by the **direct method**, the **assumed-mean method** and the **step-deviation method**, and explain why they agree.
- (Extension) Estimate the median and mode of grouped data.

## Vocabulary
**raw data**, **range**, **class interval**, **class width (size)**, **lower and upper class limits**, **class boundaries**, **class mark (midpoint)**, **frequency**, **frequency distribution table**, **cumulative frequency**, **inclusive / exclusive classes**, **histogram**, **frequency polygon**, **ogive**, **frequency density**, **direct method**, **assumed mean**, **step deviation**, **modal class**, **median class**.

---

## 52.1 Why Group Data?

Chapter 53 showed how to summarize a *small* list of numbers. Suppose instead that a school records the weights of 400 students or the marks of 1,000 exam candidates. Listing every value is hopeless. The remedy is to sort the data into **classes** (intervals) and record only *how many* values fall in each class. We lose a little detail but gain a clear picture.

> **Idea.** A grouped frequency table says "12 students scored from 20 up to 30", not exactly what each of the 12 scored.

The steps in making a grouped distribution:
1. Find the **range** = largest − smallest value.
2. Decide on the **number of classes** (usually 5 to 10) and make all classes the **same width** (unless there is a good reason not to):

   class width ≈ range ÷ number of classes, rounded up to a convenient number.
3. Write the classes so that every value belongs to **exactly one** class.
4. Tally and count the **frequency** of each class. The frequencies must add up to the number of observations.

**Example 52.1 (building a table).** The weights (kg) of 24 students are

38, 42, 45, 51, 47, 39, 44, 52, 48, 41, 46, 50, 43, 40, 49, 53, 45, 47, 42, 44, 51, 46, 48, 40.

Smallest 38, largest 53, so range = 15. For classes of width 5 starting at 35:

| Weight class (kg) | Observations in the class | Frequency |
|---|---|---|
| 35 – 40 | 38, 39 | 2 |
| 40 – 45 | 40, 40, 41, 42, 42, 43, 44, 44 | 8 |
| 45 – 50 | 45, 45, 46, 46, 47, 47, 48, 48, 49 | 9 |
| 50 – 55 | 50, 51, 51, 52, 53 | 5 |
| **Total** | | **24** |

**Which class does 40 belong to?** In an **exclusive** table, a class "40 – 45" includes its lower limit 40 but *not* its upper limit 45. So the two 40's go in 40–45 (the values 38 and 39 are the 2 observations in 35–40). A value equal to an upper limit is always moved to the *next* class. This convention is stated in the table title ("lower limit included, upper limit excluded").

**Vocabulary for one class, 40 – 45:**
- Limits: lower limit 40, upper limit 45
- **Class width** (size) = 45 − 40 = **5**
- **Class mark** (midpoint) = (40 + 45) ÷ 2 = **42.5**.

---

## 52.2 Inclusive and Exclusive Classes

Data recorded as whole numbers (ages, marks, number of items) are often written as **inclusive** classes: 10–19, 20–29, 30–39, … Here both end values belong to the class. There is a **gap of 1** between 19 and 20, yet the real quantity (say, age or time) is continuous: someone aged "19 years 11 months" has to fit somewhere. To draw a histogram or find a class mark properly we close the gaps by turning the classes into **true class boundaries**:

adjustment = (lower limit of next class − upper limit of this class) ÷ 2.

Subtract the adjustment from each lower limit and add it to each upper limit.

![Class boundaries](assets/ch052-class-boundaries.svg)

**Example 52.2.** Inclusive classes 100–149, 150–199, 200–249 (daily wages in ₹).

- Gap = 150 − 149 = 1, adjustment = 0.5
- True classes: **99.5–149.5, 149.5–199.5, 199.5–249.5**
- Class width = 50; class marks 124.5, 174.5, 224.5
- (If you use the inclusive limits, (100 + 149)/2 = 124.5 — the same class mark, so for *means* you can use either, but for *histograms* you need the true boundaries.)

---

## 52.3 Cumulative Frequency

The **cumulative frequency** of a class is the total frequency of that class and all classes before it. The **less-than** type uses upper boundaries.

**Example 52.3.** Marks of 40 students in an exam out of 60:

| Marks | Frequency f | Cumulative (less than upper limit) |
|---|---|---|
| 0 – 10 | 3 | 3 (less than 10) |
| 10 – 20 | 7 | 10 (less than 20) |
| 20 – 30 | 12 | 22 (less than 30) |
| 30 – 40 | 9 | 31 (less than 40) |
| 40 – 50 | 6 | 37 (less than 50) |
| 50 – 60 | 3 | 40 (less than 60) |

The last cumulative frequency, 40, equals the total number of students — a good check.

**Reading the table.** "22 students scored less than 30." "31 − 10 = 21 students scored between 20 and 40." "40 − 31 = 9 students scored 40 or more."

The **more-than** type counts values from a lower limit *upward*: more than 0 → 40; more than 10 → 37; more than 20 → 30; more than 30 → 18; more than 40 → 9; more than 50 → 3.

### The ogive (cumulative frequency curve)
Plot the points (upper boundary, cumulative frequency), starting from (lower boundary of first class, 0), and join them. Because values are assumed spread evenly inside each class, we join the points with straight segments.

![Ogive](assets/ch052-ogive.svg)

To find the median from the graph, go up the vertical axis to **n/2 = 20**, across to the curve, then down to the horizontal axis: ≈ **28.3**. (We compute this exactly in Section 52.8.)

---

## 52.4 Histograms

A **histogram** is a graph of a grouped frequency distribution made of adjacent rectangles:
- The horizontal axis is the variable, marked with the *class boundaries* (so the bars touch).
- The **area** of each bar is proportional to the frequency of its class.

If all classes have the same width, area is proportional to height, so we simply make the **height equal to the frequency**.

**Bar graph vs. histogram.**

| Bar graph (ch. 38) | Histogram |
|---|---|
| Categories or distinct values | Continuous classes |
| Bars separated by gaps; widths are arbitrary | Bars touch; **width means something** |
| Height = frequency | Area = frequency |

**Example 52.4.** For the 40 marks of Example 52.3, draw bars of width 10 with heights 3, 7, 12, 9, 6, 3 on the class boundaries 0, 10, …, 60 (see the figure in Section 52.5). Observation: the tallest bar is 20–30, so most students scored there; the shape is slightly skewed to the right (a longer tail towards high marks).

### Histograms with unequal class widths
Sometimes classes are not equal (e.g. ages grouped 10–20, 20–25, 25–30, 30–50, 50–80). If we draw heights equal to frequencies, a wide class with a large frequency gets an **enormous area** and gives a misleading picture: it seems to hold far more than its share.

The fix: make **area ∝ frequency**. Choose the smallest class width as the standard (say 5) and compute

**adjusted frequency (height) = (frequency ÷ class width) × (smallest class width).**

**Example 52.5.** Pocket money received (₹ per week) by 68 students:

| Class | Frequency | Width | Adjusted height = f ÷ width × 5 |
|---|---|---|---|
| 10 – 20 | 8 | 10 | 8 ÷ 10 × 5 = **4** |
| 20 – 25 | 10 | 5 | 10 ÷ 5 × 5 = **10** |
| 25 – 30 | 12 | 5 | **12** |
| 30 – 50 | 20 | 20 | 20 ÷ 20 × 5 = **5** |
| 50 – 80 | 18 | 30 | 18 ÷ 30 × 5 = **3** |

![Unequal widths](assets/ch052-unequal-widths.svg)

In the right-hand histogram the 30–50 and 50–80 classes no longer dominate: the busiest region is ₹20–30, with the highest *density* of students.

> **Why divide by the width?** Frequency ÷ width = students per ₹1 (the **frequency density**). Histograms are really graphs of density; the "×5" only chooses a convenient vertical scale. Both the wrong and the right graphs use the same data — only the correct one keeps area proportional to the count.

**Check on areas:** the 30–50 bar is 4 standard widths (of 5) wide and 5 tall, so its area is 4 × 5 = 20 = its frequency ✓.

---

## 52.5 Frequency Polygons

A **frequency polygon** is a line graph of a grouped distribution. Plot the **class marks** against the frequencies and join the points with line segments.

**Method (with a histogram).**
1. Draw the histogram.
2. Mark the **midpoint of the top edge** of every bar.
3. Join consecutive midpoints with straight lines.
4. **Close the polygon on the horizontal axis** by adding an **imaginary class** with frequency 0 at each end (here −10–0 and 60–70, with class marks −5 and 65) and joining those end points to the first and last midpoints.

![Histogram and frequency polygon](assets/ch052-histogram-polygon.svg)

**Method (without a histogram).** Compute the class marks 5, 15, 25, 35, 45, 55 and plot (5, 3), (15, 7), (25, 12), (35, 9), (45, 6), (55, 3), then add (−5, 0) and (65, 0).

**Area fact.** The polygon and the histogram have the **same area** (equal-width classes). Each sloping edge of the polygon cuts a small triangle *off* one bar and adds a congruent triangle on its neighbour, so what is lost on one side is gained on the other.

**Why use a polygon?** It is the best way to **compare two data sets on the same axes**, because outlines overlay cleanly, whereas two histograms would hide each other.

![Two polygons](assets/ch052-compare-polygons.svg)

In the figure, Class B's polygon peaks to the right of Class A's, so Class B tends to score higher. (The total frequencies, 40 and 38, differ slightly, so compare shapes, or use relative frequencies.)

---

## 52.6 Mean of Grouped Data

For a list of values, mean = Σx ÷ n. For grouped data we do not know the exact values, so we assume that **every value in a class equals its class mark xᵢ**. Then

**mean = Σ fᵢxᵢ ÷ Σ fᵢ**  (Σfᵢ = n, the total frequency).

### Method 1: Direct method
**Example 52.6.** Using the marks table.

| Class | Class mark xᵢ | fᵢ | fᵢxᵢ |
|---|---|---|---|
| 0 – 10 | 5 | 3 | 15 |
| 10 – 20 | 15 | 7 | 105 |
| 20 – 30 | 25 | 12 | 300 |
| 30 – 40 | 35 | 9 | 315 |
| 40 – 50 | 45 | 6 | 270 |
| 50 – 60 | 55 | 3 | 165 |
| | | **Σf = 40** | **Σfx = 1170** |

mean = 1170 ÷ 40 = **29.25**.

The direct method works well, but when class marks and frequencies are large the products get big. Two shortcuts reduce the arithmetic.

### Method 2: Assumed-mean method
Choose a convenient class mark as the **assumed mean** *a* (usually a central class mark with large frequency). Let **dᵢ = xᵢ − a** (the *deviation* from *a*). Then

**mean = a + Σ fᵢdᵢ ÷ Σ fᵢ.**

*Why it works.* xᵢ = a + dᵢ, so Σfᵢxᵢ = aΣfᵢ + Σfᵢdᵢ. Divide by Σfᵢ = n: mean = a + Σfᵢdᵢ/n. ∎

**Example 52.7.** Take a = 35.

| Class | xᵢ | fᵢ | dᵢ = xᵢ − 35 | fᵢdᵢ |
|---|---|---|---|---|
| 0 – 10 | 5 | 3 | −30 | −90 |
| 10 – 20 | 15 | 7 | −20 | −140 |
| 20 – 30 | 25 | 12 | −10 | −120 |
| 30 – 40 | 35 | 9 | 0 | 0 |
| 40 – 50 | 45 | 6 | 10 | 60 |
| 50 – 60 | 55 | 3 | 20 | 60 |
| | | 40 | | **−230** |

mean = 35 + (−230)/40 = 35 − 5.75 = **29.25** ✓ (same as before).

### Method 3: Step-deviation method
When all the deviations share a common factor (the class width *h*), divide by it: **uᵢ = (xᵢ − a)/h**. Then

**mean = a + h · (Σ fᵢuᵢ ÷ Σ fᵢ).**

*Why it works.* dᵢ = h·uᵢ, so Σfᵢdᵢ = hΣfᵢuᵢ; substitute into Method 2. ∎

**Example 52.8.** a = 35, h = 10.

| Class | fᵢ | uᵢ = (xᵢ − 35)/10 | fᵢuᵢ |
|---|---|---|---|
| 0 – 10 | 3 | −3 | −9 |
| 10 – 20 | 7 | −2 | −14 |
| 20 – 30 | 12 | −1 | −12 |
| 30 – 40 | 9 | 0 | 0 |
| 40 – 50 | 6 | 1 | 6 |
| 50 – 60 | 3 | 2 | 6 |
| | 40 | | **−23** |

mean = 35 + 10 × (−23/40) = 35 − 5.75 = **29.25** ✓.

All three methods give the same value; the choice of *a* changes the arithmetic but never the answer.

**Example 52.9 (inclusive classes).** Daily wages (₹) of 50 workers: 100–149: 6, 150–199: 10, 200–249: 16, 250–299: 12, 300–349: 6.

- Class marks 124.5, 174.5, 224.5, 274.5, 324.5 (class width h = 50)
- Take a = 224.5: u = −2, −1, 0, 1, 2. Σfu = −12 − 10 + 0 + 12 + 12 = 2
- Mean = 224.5 + 50 × 2/50 = **226.5**

**Example 52.10 (finding a missing frequency).** Classes 10–20, 20–30, 30–40, 40–50, 50–60 have frequencies 5, 8, x, 12, 5 and the mean is 36. Find x.
Class marks 15, 25, 35, 45, 55. Σfx = 75 + 200 + 35x + 540 + 275 = 1090 + 35x. Σf = 30 + x.
(1090 + 35x)/(30 + x) = 36 → 1090 + 35x = 1080 + 36x → **x = 10**.

**Grouping error.** The grouped mean is an *estimate*. For the 24 weights of Example 52.1 the true mean is 1091/24 ≈ 45.46 kg, while the grouped estimate (class marks 37.5, 42.5, 47.5, 52.5 with frequencies 2, 8, 9, 5) gives 1105/24 ≈ 46.04 kg. Narrower classes give better estimates.

**Combined mean.** If group 1 has n₁ values with mean m₁ and group 2 has n₂ with mean m₂, the combined mean is (n₁m₁ + n₂m₂)/(n₁ + n₂). Example: 30 students averaging 62 and 20 averaging 72 give (1860 + 1440)/50 = **66**.

---

## 52.7 Choosing a Good Display

| Question | Best display |
|---|---|
| How many fall in each class? | histogram |
| Compare two or more groups | frequency polygons on the same axes |
| How many are below a given value? Median? Percentiles? | ogive |
| Typical value of grouped data | mean (class marks) |

---

## 52.8 Extension: Median and Mode of Grouped Data



**Median.** Find the **median class** (where cumulative frequency first reaches n/2):

median = l + ((n/2 − cf) ÷ f) × h

where l = lower boundary of median class, cf = cumulative frequency of the class *before* it, f = its frequency, h = width.

For the marks data: n/2 = 20; cumulative frequencies 3, 10, 22 → median class **20–30**, l = 20, cf = 10, f = 12, h = 10:

median = 20 + (20 − 10)/12 × 10 = 20 + 8.33 = **28.33** (matches the ogive).

**Mode.** Modal class = class with highest frequency (20–30, f₁ = 12; the previous class has f₀ = 7, the next f₂ = 9):

mode = l + ((f₁ − f₀) ÷ (2f₁ − f₀ − f₂)) × h = 20 + (12 − 7)/(24 − 7 − 9) × 10 = 20 + 6.25 = **26.25**.

**Check.** The empirical relation **Mode ≈ 3 Median − 2 Mean** gives 3(28.33) − 2(29.25) = 26.5 ≈ 26.25 ✓.

---

## Common Mistakes
1. Drawing histogram bars with gaps, or using inclusive limits (19 and 20) so the bars do not touch.
2. For unequal class widths, plotting raw frequencies as heights.
3. Forgetting the two imaginary end classes, so the polygon does not close on the axis.
4. Using the class *limit* instead of the class *mark* as xᵢ.
5. In step deviation, forgetting to multiply by *h* at the end.
6. Putting an observation equal to an upper limit into the lower class in an exclusive table.
7. Plotting an ogive against lower boundaries (less-than ogives use **upper** boundaries).
8. Dividing Σfx by the number of classes rather than by Σf.

---

## Practice Sets

### Level A — Skills
1. The smallest observation is 12 and the largest 86. Find the range, choose a class width for 5 classes, and write the 5 classes (lower limit included).
2. Find the class mark and class width of 25 – 35.
3. Convert these inclusive classes to true class boundaries: 5–9, 10–14, 15–19, 20–24.
4. Make a frequency table with classes 35–40, 40–45, 45–50, 50–55 (lower limit included) for the weights 38, 42, 45, 51, 47, 39, 44, 52, 48, 41, 46, 50, 43, 40, 49, 53, 45, 47, 42, 44, 51, 46, 48, 40.
5. Write the less-than cumulative frequencies for the table of Problem 4.
6. A table has classes 0–20, 20–40, 40–60, 60–80, 80–100 with frequencies 5, 9, 14, 8, 4. (a) Find n. (b) Give the heights of the histogram bars. (c) List the points of the frequency polygon, including the end points on the axis.
7. For the table of Problem 6 find the mean by the direct method.
8. For the table of Problem 6 find the mean by the assumed-mean method with a = 50 and by step deviation with a = 50, h = 20.

### Level B — Applications
9. Classes 0–5, 5–10, 10–20, 20–40 have frequencies 10, 15, 40, 60. Find the heights of the bars of a histogram (use the smallest width, 5, as the standard).
10. Daily pocket money (₹), inclusive classes: 1–10: 4, 11–20: 9, 21–30: 15, 31–40: 7, 41–50: 5. Find the true class boundaries and the mean.
11. Classes 10–20, 20–30, 30–40, 40–50, 50–60 have frequencies 8, 10, x, 6, 2 and mean 31. Find x.
12. For the table of Problem 6, build the less-than cumulative table, draw the ogive and estimate the median from the graph. Then compute it by formula.
13. Section A (30 students) has a mean mark of 62 and Section B (20 students) has 72. Find the combined mean. Which is larger, the combined mean or Section A's?
14. Two frequency polygons are plotted on the same axes for the daily sales of shops P and Q. P's polygon is higher and further to the left. Describe what this says about the shops.
15. The lengths of 40 leaves (mm): 118–126: 3, 127–135: 5, 136–144: 9, 145–153: 12, 154–162: 5, 163–171: 4, 172–180: 2. Write the true boundaries, class marks and mean (use a = 149, h = 9).
16. Find the modal class and the mode of Problem 6's table.

### Level C — Challenge / HOTS
17. Prove that mean = a + Σfᵢdᵢ/Σfᵢ where dᵢ = xᵢ − a, and that the result does not depend on the choice of a.
18. If every value in a data set is multiplied by 3 and then increased by 4, what happens to the mean? Verify with 2, 4, 6.
19. A student draws a histogram of Example 52.5 using heights 8, 10, 12, 20, 18. Explain exactly why the picture is misleading and what the area of the bar 50–80 appears to represent.
20. Show that the area of a frequency polygon (including the two end triangles) equals the area of the histogram when all classes have equal width h.
21. For the marks table of Example 52.6 recompute the mean using a = 25 (a class mark that is *not* central). Do you get 29.25 again? What does this show about the choice of a?
22. Explain why the median class is found using n/2 and why the formula subtracts cf.
23. Frequencies of five consecutive classes of equal width 10 starting at 0 are in the ratio 1 : 2 : 4 : 2 : 1 with total 80. Find the mean and median without drawing anything. Explain the answer by symmetry.
24. Can two different data sets have the same frequency table? Can a frequency table recover the original data? Discuss with an example.

---

## Chapter Summary
- Group large data into classes of equal width (usually 5–10 classes); every observation belongs to exactly one class.
- Class mark = (lower + upper)/2; class width = upper − lower; inclusive classes are converted to true boundaries by ±(gap ÷ 2).
- Cumulative frequency is a running total; an ogive plots (upper boundary, cumulative frequency) and gives the median at n/2.
- A histogram has area ∝ frequency; for unequal widths use height = (f ÷ width) × smallest width.
- A frequency polygon joins class marks (with two imaginary end classes); it has the same area as the histogram and is ideal for comparisons.
- Mean of grouped data = Σfx/Σf (direct) = a + Σfd/Σf (assumed mean) = a + h·Σfu/Σf (step deviation).
- Median = l + ((n/2 − cf)/f)·h; mode = l + ((f₁ − f₀)/(2f₁ − f₀ − f₂))·h.

---

## Answer Key
1. Range = 86 − 12 = 74; 74 ÷ 5 = 14.8, round up to **15**. Classes 12–27, 27–42, 42–57, 57–72, 72–87 (86 falls in the last class).
2. Class mark 30, width 10.
3. Gap 1, adjustment 0.5: 4.5–9.5, 9.5–14.5, 14.5–19.5, 19.5–24.5.
4. Frequencies 2, 8, 9, 5 (total 24).
5. 2, 10, 19, 24.
6. (a) n = 40 (b) heights 5, 9, 14, 8, 4 (c) (−10, 0), (10, 5), (30, 9), (50, 14), (70, 8), (90, 4), (110, 0).
7. Marks 10, 30, 50, 70, 90: Σfx = 50 + 270 + 700 + 560 + 360 = 1940; mean = 1940/40 = **48.5**.
8. d = −40, −20, 0, 20, 40; fd = −200, −180, 0, 160, 160 → Σfd = −60; mean = 50 − 60/40 = 48.5
   - u = −2, −1, 0, 1, 2; fu = −10, −9, 0, 8, 8 → −3; mean = 50 + 20(−3/40) = 48.5.
9. Heights: 10 ÷ 5 × 5 = 10; 15; 40 ÷ 10 × 5 = 20; 60 ÷ 20 × 5 = 15.
10. Boundaries 0.5–10.5, 10.5–20.5, …, 40.5–50.5; class marks 5.5, 15.5, 25.5, 35.5, 45.5
   - Σfx = 22 + 139.5 + 382.5 + 248.5 + 227.5 = 1020; n = 40; mean **25.5**.
11. Σfx = 120 + 250 + 35x + 270 + 110 = 750 + 35x; Σf = 26 + x. 750 + 35x = 31(26 + x) = 806 + 31x → 4x = 56 → **x = 14** (n = 40).
12. Cumulative: 5, 14, 28, 36, 40 (upper limits 20, 40, 60, 80, 100). n/2 = 20, median class 40–60: median = 40 + (20 − 14)/14 × 20 = 40 + 8.57 = **48.57**.
13. (30·62 + 20·72)/50 = 3300/50 = **66**; larger than Section A's 62 (weighted toward the higher group).
14. P's sales are generally lower and more days have lower sales; its distribution is shifted left, so Q usually sells more. The higher peak for P means more days are concentrated at the low-sales classes.
15. Boundaries 117.5–126.5, 126.5–135.5, …, 171.5–180.5; class marks 122, 131, 140, 149, 158, 167, 176
   - u = −3, −2, −1, 0, 1, 2, 3; fu = −9, −10, −9, 0, 5, 8, 6 → Σfu = −9
   - mean = 149 + 9(−9/40) = 149 − 2.025 = **146.975 ≈ 147.0 mm**.
16. Modal class 40–60 (f₁ = 14, f₀ = 9, f₂ = 8): mode = 40 + (14 − 9)/(28 − 9 − 8) × 20 = 40 + 100/11 ≈ **49.09**.
17. Σfx = Σf(a + d) = aΣf + Σfd; divide by Σf. A different a′ changes every d by a constant (a − a′) so Σfd′ = Σfd + (a − a′)Σf, and a′ + Σfd′/Σf = a + Σfd/Σf.
18. New mean = 3 × old mean + 4. For 2, 4, 6: mean 4 → 16; the new values 10, 16, 22 have mean 16 ✓.
19. Equal heights ignore widths. The bar 50–80 (width 30) would have area 18 × 30 = 540 units but the bar 20–25 (width 5) only 10 × 5 = 50, so the 50–80 class looks 10.8 times as important although it holds only 1.8 times the frequency. Proper heights: 4, 10, 12, 5, 3.
20. Each end triangle has area ½·h·f for the first and last class; every pair of neighbouring bars exchanges congruent triangles (cut from one bar, added to the next). Net effect: total area = Σ(f·h).
21. d = −20, −10, 0, 10, 20, 30; fd = −60, −70, 0, 90, 120, 90 → Σfd = 170; mean = 25 + 170/40 = 29.25 again. Any a gives the same mean; a central a just keeps the numbers small.
22. The median is the value with half the data below it; n/2 is that position. The cumulative frequency of the earlier classes (cf) already lie below the median class, so n/2 − cf observations are still needed inside the median class, out of f, spread across width h.
23. Frequencies 80 × (1, 2, 4, 2, 1)/10 = 8, 16, 32, 16, 8. Class marks 5…45; the data are symmetric about the middle class mark 25, so mean = median = **25** (mode also 25).
24. Yes, many different data sets with the same counts per class give one table; no, the exact values cannot be recovered from the table, only an estimate (e.g. the classes 10–20 with f = 2 could be {10, 19} or {14, 15}).
