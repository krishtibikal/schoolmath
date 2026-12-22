# Chapter 47 — Linear Functions and Arithmetic Sequences
*Algebra 1*

## Learning Goals
By the end of this chapter you will be able to:
- Decide whether a relation is a function and use function notation f(x).
- Find domain and range, and interpret key features of a function in context.
- Compute and interpret slope and average rate of change.
- Graph and write linear functions in slope-intercept, standard and point-slope forms.
- Write equations of parallel and perpendicular lines.
- Write arithmetic sequences recursively and explicitly and recognize them as linear functions on whole numbers.
- Distinguish linear from exponential growth, build new functions from old, and fit and interpret a linear model for data.
- Use the distance, midpoint and section formulas, and test collinearity, with coordinates.
- Classify triangles and quadrilaterals and find areas from vertex coordinates.

## Vocabulary
**relation**, **function**, **domain**, **range**, **function notation**, **slope**, **rate of change**, **y-intercept**, **x-intercept**, **slope-intercept form**, **point-slope form**, **standard form**, **parallel**, **perpendicular**, **sequence**, **arithmetic sequence**, **common difference**, **recursive formula**, **explicit formula**, **scatter plot**, **line of best fit**, **residual**, **correlation**, **extrapolation**, **distance formula**, **midpoint**, **section formula**, **collinear points**, **centroid**.

---

## 47.1 Relations and Functions
A **relation** pairs inputs (x-values) with outputs (y-values). A **function** is a relation in which *each input has exactly one output*. The set of inputs is the **domain**; the set of outputs is the **range**.

![Mapping diagrams](assets/ch047-mapping.svg)

**Example 47.1.** {(1, 4), (2, 6), (3, 6)} is a function: two inputs may share an output. {(1, 4), (1, 6), (2, 8)} is **not** a function: input 1 has two outputs.

**Vertical line test.** A graph represents a function if every vertical line crosses it at most once. *Why:* a vertical line stands for one input; two crossings would mean two outputs.

![Vertical line test](assets/ch047-vertical-line.svg)

**Function notation.** f(x) is read "f of x": the output of f for input x. It does *not* mean f times x.

**Example 47.2.** Let f(x) = 2x − 5.

- Then f(4) = 3, f(−1) = −7 and f(a + 1) = 2(a + 1) − 5 = 2a − 3
- To solve f(x) = 9: 2x − 5 = 9 → x = 7

**Domain.** The domain is all allowed inputs. For f(x) = 2x − 5 it is all real numbers. For g(x) = √(x − 2) we need x − 2 ≥ 0, so the domain is x ≥ 2. For h(x) = 1/(x − 4) we cannot divide by zero, so x ≠ 4. In a story, the context limits the domain: the number of tickets must be a whole number ≥ 0.

---

## 47.2 Slope and Rate of Change
**Slope** measures steepness: m = rise/run = (y₂ − y₁)/(x₂ − x₁). For a function, it is the **rate of change** — how much the output changes per 1-unit increase in input.

**Example 47.3.** Slope through (1, 3) and (4, 12): m = (12 − 3)/(4 − 1) = 9/3 = **3**.

![Slope as rise over run](assets/ch047-slope.svg)

The slope is the same between *any* two points on a line — similar right triangles have equal ratios. That is what makes a line a line.

![Kinds of slope](assets/ch047-slope-kinds.svg)

- Positive slope: rises left to right. Negative: falls. Zero: horizontal line y = k. Undefined: vertical line x = h (not a function).

**Average rate of change** of any function f from x = a to x = b is (f(b) − f(a))/(b − a). **Example 47.4.** For f(x) = x² from 1 to 3: (9 − 1)/(3 − 1) = **4**. For a linear function this value is constant; for other functions it changes with the interval.

---

## 47.3 Forms of Linear Equations
| Form | Equation | Best for |
|---|---|---|
| Slope-intercept | y = mx + b | graphing; reading slope m and y-intercept b |
| Point-slope | y − y₁ = m(x − x₁) | writing from a point and slope |
| Standard | Ax + By = C | finding intercepts |

**Example 47.5 (graph from slope-intercept).** y = −(2/3)x + 4. Plot (0, 4); from there go down 2 and right 3 to reach (3, 2); draw the line. It crosses the x-axis where 0 = −(2/3)x + 4 → x = 6.

**Example 47.6 (intercepts).** Graph 3x + 2y = 6.

- Set y = 0: x = 2
- Set x = 0: y = 3
- Plot (2, 0) and (0, 3) and join them
- The slope is −3/2

![Intercept method](assets/ch047-intercepts.svg)

**Example 47.7 (point-slope).** Slope 4 through (2, 5): y − 5 = 4(x − 2) → y = 4x − 3.

---

## 47.4 Writing Linear Equations
**Example 47.8 (two points).** Through (−1, 5) and (2, −1).

- Slope m = (−1 − 5)/(2 − (−1)) = −6/3 = −2
- Point-slope with (−1, 5): y − 5 = −2(x + 1) → **y = −2x + 3**
- Check (2, −1): −2(2) + 3 = −1 ✓

**Parallel and perpendicular lines.** Parallel lines have equal slopes. Perpendicular lines have slopes that are **negative reciprocals** (product −1).

![Parallel and perpendicular](assets/ch047-parallel-perp.svg)

**Example 47.9.** Line parallel to y = 2x + 1 through (3, 4): slope 2 → y − 4 = 2(x − 3) → **y = 2x − 2**.
**Example 47.10.** Line perpendicular to y = 2x + 1 through (4, 1): slope −1/2 → y − 1 = −(1/2)(x − 4) → **y = −(1/2)x + 3**.

**Example 47.11 (modeling).** A taxi charges $3.50 plus $2.25 per mile: C(m) = 2.25m + 3.5.

- The slope 2.25 is dollars per mile; the intercept 3.5 is the fixed starting fee
- C(8) = 21.50

---

## 47.5 Arithmetic Sequences
A **sequence** is an ordered list of numbers. In an **arithmetic sequence** each term is found by adding the same **common difference** d.

![Arithmetic sequence](assets/ch047-arithmetic.svg)

**Recursive formula:** a₁ = 3, aₙ = aₙ₋₁ + 4 (start here, then add d).
**Explicit formula:** aₙ = a₁ + (n − 1)d = 3 + 4(n − 1) = **4n − 1**.

*Why it works:* to reach term n you add d exactly (n − 1) times to a₁.

An arithmetic sequence is a *linear function whose domain is the whole numbers 1, 2, 3, …*; d is the slope. Its graph is points on a line, not a connected line.

**Example 47.12.** For 3, 7, 11, …: a₁₀ = 4(10) − 1 = 39. Which term is 99? 4n − 1 = 99 → n = 25.

**Example 47.13.** If a₃ = 10 and a₇ = 26: four steps change the term by 16, so d = 4. Then a₁ = 10 − 2·4 = 2 and aₙ = 2 + 4(n − 1) = 4n − 2.

**Linear vs. exponential (HSF-LE.A.1).** Linear functions change by equal *differences* over equal intervals; exponential functions change by equal *ratios*.

| n | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Linear: 5, 8, 11, 14 | +3 | +3 | +3 | |
| Exponential: 2, 6, 18, 54 | ×3 | ×3 | ×3 | |

Eventually any exponential with ratio > 1 outgrows any linear function.

---

## 47.6 Building Functions and Fitting Lines
**Combining functions (HSF-BF.A.1b).** If f(x) = 2x + 1 and g(x) = x − 3 then (f + g)(x) = 3x − 2, and the composition f(g(x)) = 2(x − 3) + 1 = 2x − 5.

**Transformations (HSF-BF.B.3).** f(x) + k shifts the graph up by k. For f(x) = 2x + 1, f(x) + 3 = 2x + 4 has the same slope but a larger intercept. Replacing x with x − 2 shifts the graph 2 units right.

**Scatter plots and lines of fit.** A **scatter plot** shows paired data. When the points roughly follow a line, a *line of best fit* can model them.

![Scatter plot with line of fit](assets/ch047-scatter.svg)

**Example 47.14.** Hours studied (x) vs. test score (y) is modeled by ŷ = 8x + 12.
- **Slope 8:** each extra hour is associated with about 8 more points.
- **Intercept 12:** the model predicts 12 points for 0 hours (check whether that makes sense).
- **Prediction:** x = 6 → ŷ = 60.
- **Residual** = actual − predicted. At x = 7 the actual score is 72, predicted 68, so the residual is 4. A good model has small residuals scattered above and below zero.

**Cautions.** (1) *Extrapolation* beyond the data is risky: x = 20 gives 172, impossible for a score out of 100. (2) **Correlation is not causation:** ice-cream sales and sunburns rise together because both depend on hot weather.

---

## 47.7 Coordinate Geometry Toolkit
Placing shapes on the coordinate plane turns geometry questions into algebra. Four formulas do most of the work.

### Distance formula
For A(x₁, y₁) and B(x₂, y₂), draw the right triangle with legs |x₂ − x₁| (run) and |y₂ − y₁| (rise). The Pythagorean Theorem gives

**AB = √[(x₂ − x₁)² + (y₂ − y₁)²].**

The distance from the origin to (x, y) is √(x² + y²).

![Distance and midpoint](assets/ch047-distance-midpoint.svg)

**Example 47.15.** A(1, 2), B(7, 10): run 6, rise 8, AB = √(36 + 64) = **10**. The distance from the origin to (−5, 12) is √(25 + 144) = **13**.

### Midpoint formula
The midpoint of AB is M = ((x₁ + x₂)/2, (y₁ + y₂)/2). *Why:* the midpoint is halfway in both the x and the y direction. For A(1, 2), B(7, 10): M = (4, 6) — the point marked in the figure.

**Example 47.16.** The midpoint of (−3, 4) and (5, −2) is (1, 1). If M(2, −1) is the midpoint of A(−4, 5) and B, then (−4 + x)/2 = 2 and (5 + y)/2 = −1, so B = **(8, −7)**.

### Section formula (internal division)
The point P dividing AB internally in the ratio m : n (AP : PB = m : n) is

P = ( (m·x₂ + n·x₁)/(m + n) , (m·y₂ + n·y₁)/(m + n) ).

The midpoint is the case m = n = 1.

**Example 47.17.** Find the point dividing A(−1, 7) and B(4, −3) in the ratio 2 : 3.
x = (2·4 + 3·(−1))/5 = 1, y = (2·(−3) + 3·7)/5 = 3, so P = **(1, 3)**.

**Example 47.18 (trisection).** The points that divide A(2, −2) and B(−7, 4) into three equal parts divide AB in the ratios 1 : 2 and 2 : 1: P = (−1, 0) and Q = (−4, 2).

**Example 47.19 (ratio in which an axis divides a segment).** In what ratio does the x-axis divide the segment from (2, −3) to (5, 6)?

- Let the ratio be k : 1
- The y-coordinate of the division point is (6k − 3)/(k + 1) = 0 → k = 1/2, so the ratio is **1 : 2**, at the point (3, 0)

### Centroid and area of a triangle
The **centroid** (intersection of the medians) of a triangle with vertices (x₁, y₁), (x₂, y₂), (x₃, y₃) is ((x₁ + x₂ + x₃)/3, (y₁ + y₂ + y₃)/3). The area is

**Area = ½ |x₁(y₂ − y₃) + x₂(y₃ − y₁) + x₃(y₁ − y₂)|.**

**Example 47.20.** The centroid of (1, 2), (5, 6), (3, −2) is (3, 2).

- Area of the triangle (1, 1), (5, 1), (3, 5): ½|1(1 − 5) + 5(5 − 1) + 3(1 − 1)| = ½ |−4 + 20| = **8**
- Check: this agrees with ½ · base 4 · height 4

### Collinearity
Three points are **collinear** (on one line) if the slopes between pairs are equal, or equivalently if the "triangle" they form has area 0.

**Example 47.21.** (1, −1), (2, 1), (4, 5).

- Slope of the first pair 2/1 = 2, slope of the second pair 4/2 = 2 → collinear
- Area check: ½|1(1 − 5) + 2(5 + 1) + 4(−1 − 1)| = ½|−4 + 12 − 8| = 0 ✓

### Identifying shapes
Compute side lengths (and diagonals) and compare.

**Example 47.22 (isosceles right triangle).** A(1, 1), B(4, 5), C(8, 2).

- AB = 5
- BC = √(16 + 9) = 5
- AC = √(49 + 1) = √50
- Since AB = BC and AB² + BC² = 25 + 25 = 50 = AC², the triangle is an isosceles right triangle with the right angle at B

**Example 47.23 (a square).** Show that (0, −1), (2, 1), (0, 3), (−2, 1) are the vertices of a square.

- Each side is √(4 + 4) = √8 (four equal sides), and each diagonal is 4: from (0, −1) to (0, 3) and from (2, 1) to (−2, 1)
- A quadrilateral with four equal sides and equal diagonals is a square

**Example 47.24 (equidistant point).** Find the point on the x-axis equidistant from (2, −5) and (−2, 9).

- Let P = (x, 0): (x − 2)² + 25 = (x + 2)² + 81 → −4x + 29 = 4x + 85 → x = −7
- Check: both distances² are 81 + 25 = 106 and 25 + 81 = 106 ✓
- P = **(−7, 0)**

**Example 47.25 (a proof with coordinates).** The diagonals of a parallelogram bisect each other.

- Put A(0, 0), B(a, 0), D(b, c); then C = (a + b, c)
- Midpoint of AC = ((a + b)/2, c/2); midpoint of BD = ((a + b)/2, c/2)
- They coincide. ∎

---

## Common Mistakes
1. Reading f(x) as "f times x."
2. Slope computed as run/rise or with subtracted coordinates in mismatched order: use (y₂ − y₁)/(x₂ − x₁) consistently.
3. Using the slope itself (not its negative reciprocal) for a perpendicular line.
4. In aₙ = a₁ + (n − 1)d, using n instead of n − 1.
5. Joining the points of a sequence with a line (the domain is whole numbers).
6. Forgetting that an undefined slope (vertical line) is not a function.
7. In the distance formula, forgetting to square the differences or to take the square root; in the section formula, swapping m and n.
8. Calling three points collinear because two slopes "look" close; compute exactly.

---

## Practice Sets

### Level A — Skills
1. Is each a function? (a) {(1, 2), (2, 3), (3, 2)} (b) {(0, 1), (0, 2), (1, 3)} (c) y = x² (d) x = y².
2. If f(x) = 3x − 4, find f(2), f(−3), and the x with f(x) = 11.
3. State the domain: (a) g(x) = √(x + 3) (b) h(x) = 1/(x − 4).
4. Find the slope through (−2, 5) and (4, −1).
5. Find the slope and y-intercept of 5x − 2y = 10.
6. Graph y = −(2/3)x + 4 and give both intercepts.
7. Find the intercepts of 4x + 3y = 12.
8. Write the equation of the line with slope −3 through (1, 2).
9. Write the equation of the line through (−1, 5) and (2, −1).
10. For the line y = ½x − 4, write the lines through (6, 1) that are (a) parallel (b) perpendicular.
11. For the arithmetic sequence 5, 9, 13, …, write an explicit formula and find a₂₀.
12. In an arithmetic sequence a₄ = 11 and a₉ = 31. Find a₁, d and aₙ.

### Level B — Applications
13. A taxi has cost f(m) = 3.5 + 2.25m. Find f(8) and explain what 2.25 and 3.5 mean.
14. Decide whether each table is linear or exponential and write a formula: (a) x = 0, 1, 2, 3 and y = 5, 8, 11, 14 (b) x = 0, 1, 2, 3 and y = 2, 6, 18, 54.
15. A tank holds 500 gallons and drains at 15 gallons per minute. Write V(t), find V(20), and state the domain.
16. Using ŷ = 8x + 12 for study hours, predict the score for 6 hours, find the residual for (7, 72), and explain why predicting x = 20 is unreliable.
17. Find the average rate of change of f(x) = x² − 2x from x = 1 to x = 4.
18. With f(x) = 2x + 1 and g(x) = x − 3, find (f + g)(x), f(g(x)) and f(g(4)).

### Level C — Challenge
19. Prove that aₙ = 4n − 1 is arithmetic by showing aₙ₊₁ − aₙ is constant.
20. A line has x-intercept 4 and y-intercept −6. Write its equation in the form Ax + By = C.
21. The points (1, 3), (3, 9) and (5, k) lie on one line. Find k.

### More Practice — Coordinate Geometry
22. **[A]** Find the distance between (a) (2, 3) and (−1, 7) (b) the origin and (−8, 15) (c) (a, b) and (−a, −b).
23. **[A]** Find the midpoint of (−6, 3) and (4, 9). If M(2, −1) is the midpoint of A(−4, 5) and B, find B.
24. **[B]** Show that (1, 7), (4, 2), (−1, −1), (−4, 4) are the vertices of a square.
25. **[B]** Find y so that the distance between (2, −3) and (10, y) is 10.
26. **[B]** Show that (−1, −1), (1, 3), (3, 7) are collinear (a) by slopes (b) by area.
27. **[B]** Find the points that divide the segment from A(2, −2) to B(−7, 4) into three equal parts.
28. **[C]** Find the point on the y-axis equidistant from (−5, −2) and (3, 2).
29. **[C]** Find the area of the triangle with vertices (2, 3), (−1, 0), (2, −4).
30. **[C]** Prove using coordinates that the diagonals of a parallelogram bisect each other.
31. **[C]** In what ratio does the x-axis divide the segment joining (2, −3) and (5, 6)? Find the point of division.

---

## Chapter Summary
- A function assigns each input exactly one output; use the vertical line test and function notation.
- Slope = rise/run = rate of change; parallel lines share slope, perpendicular lines have slopes with product −1.
- y = mx + b (graphing), y − y₁ = m(x − x₁) (from a point), Ax + By = C (intercepts).
- Arithmetic sequence: aₙ = a₁ + (n − 1)d — linear with whole-number domain.
- Linear: equal differences. Exponential: equal ratios.
- Lines of fit model data: interpret slope and intercept, use residuals, avoid extrapolation, and remember correlation ≠ causation.
- Distance: √[(x₂ − x₁)² + (y₂ − y₁)²]; midpoint: average the coordinates; section formula weights them by m : n; area of a triangle = ½|x₁(y₂ − y₃) + x₂(y₃ − y₁) + x₃(y₁ − y₂)|.
- Collinear ⇔ equal slopes ⇔ zero area.

---

## Answer Key
1. (a) function (b) not a function (c) function (d) not a function.
2. f(2) = 2, f(−3) = −13; 3x − 4 = 11 → x = 5.
3. (a) x ≥ −3 (b) all reals except x = 4.
4. m = (−1 − 5)/(4 − (−2)) = −1.
5. y = (5/2)x − 5: slope 5/2, y-intercept −5.
6. y-intercept (0, 4); x-intercept (6, 0); passes through (3, 2).
7. (3, 0) and (0, 4).
8. y − 2 = −3(x − 1) → y = −3x + 5.
9. m = −2 → y = −2x + 3.
10. (a) y = ½x − 2 (b) y = −2x + 13.
11. aₙ = 5 + 4(n − 1) = 4n + 1; a₂₀ = 81.
12. d = (31 − 11)/5 = 4; a₁ = 11 − 12 = −1; aₙ = 4n − 5.
13. f(8) = $21.50. 2.25 = dollars per mile (slope); 3.5 = fixed starting fee (intercept).
14. (a) linear, d = 3: y = 3x + 5 (b) exponential, ratio 3: y = 2·3ˣ.
15. V(t) = 500 − 15t; V(20) = 200 gal; domain 0 ≤ t ≤ 33⅓ minutes.
16. ŷ(6) = 60; residual = 72 − 68 = 4; x = 20 gives 172, impossible (and outside the data range).
17. f(1) = −1, f(4) = 8 → (8 − (−1))/3 = 3.
18. (f + g)(x) = 3x − 2; f(g(x)) = 2x − 5; f(g(4)) = 3.
19. aₙ₊₁ − aₙ = [4(n + 1) − 1] − [4n − 1] = 4, a constant, so the sequence is arithmetic with d = 4.
20. Points (4, 0) and (0, −6): slope 3/2, y = (3/2)x − 6 → 3x − 2y = 12.
21. Slope (9 − 3)/(3 − 1) = 3, so (k − 9)/(5 − 3) = 3 → k = 15.
22. (a) √(9 + 16) = 5 (b) √(64 + 225) = 17 (c) √(4a² + 4b²) = 2√(a² + b²).
23. Midpoint (−1, 6). B = (2·2 − (−4), 2·(−1) − 5) = (8, −7).
24. Sides: (1,7)–(4,2) = √34; (4,2)–(−1,−1) = √34; (−1,−1)–(−4,4) = √34; (−4,4)–(1,7) = √34. Diagonals: (1,7)–(−1,−1) = √68 and (4,2)–(−4,4) = √68. Four equal sides and equal diagonals → square.
25. 64 + (y + 3)² = 100 → (y + 3)² = 36 → y = 3 or y = −9.
26. (a) slopes 4/2 = 2 and 4/2 = 2. (b) ½|−1(3 − 7) + 1(7 + 1) + 3(−1 − 3)| = ½|4 + 8 − 12| = 0.
27. (−1, 0) and (−4, 2).
28. P(0, y): 25 + (y + 2)² = 9 + (y − 2)² → 8y = −16 → y = −2; P = (0, −2). Check: both distances² = 25.
29. ½|2(0 + 4) + (−1)(−4 − 3) + 2(3 − 0)| = ½(8 + 7 + 6) = 21/2 = 10.5.
30. As in Example 47.25: both diagonals have midpoint ((a + b)/2, c/2).
31. Ratio k : 1 with (6k − 3)/(k + 1) = 0 → k = 1/2 → ratio 1 : 2; x = (5k + 2)/(k + 1) = 3, point (3, 0).
