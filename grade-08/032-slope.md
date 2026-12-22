# Chapter 32 — Slope and Linear Functions
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Interpret the unit rate of a proportional relationship as the slope of its graph.
- Compare two proportional relationships given in different forms (graph, table, equation).
- Compute slope from two points, a graph, or a table.
- Use similar triangles to explain why slope is the same between any two points on a line.
- Write and graph equations of the form y = mx and y = mx + b.
- Construct a linear function from a description or two points, and interpret slope and y-intercept in context.

## Vocabulary
**slope**, **rise**, **run**, **rate of change**, **unit rate**, **proportional relationship**, **y-intercept**, **slope-intercept form**, **linear function**, **initial value**, **similar triangles**, **coordinate plane**.

---

## 32.1 Proportional Relationships and Unit Rates (8.EE.B.5)
In a **proportional relationship**, y = kx. The constant k is the **unit rate** (how much y changes for 1 unit of x). Its graph is a straight line through the origin (0, 0).

**Example 32.1 (comparing forms).** Car A drives 150 miles in 3 hours. Car B's distance is given by y = 55x. Which is faster?
- Car A: 150/3 = **50 mph**.
- Car B: slope 55 → **55 mph**. Car B is faster.

![Two proportional relationships compared](assets/ch032-proportional.svg)

In the graph, line A (y = 4x) is steeper than line B (y = 2.5x): a steeper line means a greater rate.

---

## 32.2 Slope (8.EE.B.6)
**Slope** measures steepness: how much y changes when x increases by 1.

**slope m = rise / run = (y₂ − y₁) / (x₂ − x₁)**

**Example 32.2.** Find the slope through (1, 2) and (5, 10).
m = (10 − 2)/(5 − 1) = 8/4 = **2**. Going right 1, the line goes up 2.

**Example 32.3 (negative).** Through (−3, 4) and (3, −2): m = (−2 − 4)/(3 − (−3)) = −6/6 = **−1**. The line falls as you go right.

![Slope triangle: rise over run](assets/ch032-slope-triangle.svg)

The graph above has points (1, 1.5) and (5, 4.5): rise = 3, run = 4, so m = 3/4.

### Four kinds of slope
- **Positive** slope: line rises left to right.
- **Negative** slope: line falls.
- **Zero** slope: horizontal line, y = constant. Example: (2, 5) and (7, 5): m = 0/5 = 0.
- **Undefined** slope: vertical line, x = constant. Example: (4, 1) and (4, 9): m = 8/0, which is undefined.

![Types of slope](assets/ch032-slope-kinds.svg)

**Common Mistake:** subtracting in a different order for y and x. Be consistent: (y₂ − y₁)/(x₂ − x₁), or both reversed.

### Why slope is the same everywhere on a line
Take any two points on a line and draw a right triangle with horizontal and vertical legs. Triangles drawn on the same line have equal angles, so they are **similar**, and corresponding sides are proportional: rise₁/run₁ = rise₂/run₂.

![Similar slope triangles](assets/ch032-similar.svg)

**Example 32.4.** In the figure the small triangle has legs 3 and 2 and the large one has legs 6 and 4. The ratios 2/3 and 4/6 are equal, so both give slope 2/3.

---

## 32.3 Equations of Lines
### y = mx (through the origin)
If the line passes through (0, 0) with slope m, then y = mx. **Why:** from the origin to any point (x, y), rise = y and run = x, so y/x = m.

### y = mx + b (slope-intercept form)
Shift the line y = mx **up by b**. Now the line crosses the y-axis at (0, b).
- **m** = slope (rate of change).
- **b** = **y-intercept** (value when x = 0).

**Example 32.5 (reading).** y = −3x + 5 has m = −3, b = 5. For 2x + y = 8, solve for y: y = −2x + 8, so m = −2, b = 8. For 3x − 4y = 12: −4y = −3x + 12 → y = (3/4)x − 3, so m = 3/4, b = −3.

**Example 32.6 (graphing).** Graph y = −2x + 3.
1. Plot the y-intercept (0, 3).
2. From there, use slope −2 = −2/1: go right 1, down 2 → (1, 1).
3. Draw the line through the points.

![Graph of y = −2x + 3](assets/ch032-slope-intercept.svg)

**Example 32.7 (writing an equation).**
(a) m = −1/2, y-intercept 4 → y = −(1/2)x + 4.
(b) m = 3, passes through (2, 1): y = 3x + b, 1 = 3(2) + b → b = −5 → **y = 3x − 5**.
(c) Through (1, 3) and (3, 9): m = (9 − 3)/(3 − 1) = 3; 3 = 3(1) + b → b = 0 → **y = 3x**.

---

## 32.4 Linear Functions and Modeling (8.F.A.3, 8.F.B.4)
A **linear function** is y = mx + b: the output changes by the same amount for each 1-unit change in the input. Its rate of change is constant. Equations like y = x² are **not** linear.

**From a table.** If x increases by 1 and y changes by the same amount every time, the relationship is linear.

![Rate of change from a table](assets/ch032-table.svg)

**Example 32.8.** The table has x: 0, 1, 2, 3, 4 and y: 2, 5, 8, 11, 14. Each +1 in x gives +3 in y, so m = 3. At x = 0, y = 2, so b = 2: **y = 3x + 2**.

**Example 32.9 (interpreting).** A plumber charges a $45 fee plus $30 per hour: C = 30h + 45.
- Slope 30: each extra hour costs $30 (rate of change).
- Intercept 45: the fixed fee (initial value).
- 3.5 hours: C = 30(3.5) + 45 = **$150**.

**Example 32.10 (building from two data points).** A game rental costs $50 for 3 days and $80 for 5 days. m = (80 − 50)/(5 − 3) = 15 per day; 50 = 15(3) + b → b = 5. **C = 15d + 5** ($15 per day plus a $5 fee).

**Example 32.11 (decreasing).** A tank holds 80 L and drains 4 L per minute: V = 80 − 4t = −4t + 80. It is empty when −4t + 80 = 0 → t = **20 minutes**.

**Comparing functions.** Function 1: y = 2x + 5. Function 2: a graph through (0, 1) and (4, 13), slope 12/4 = 3. Function 2 has the greater rate of change, but Function 1 has the greater initial value (5 vs. 1).

---

## 32.5 Direct and Inverse Proportion
Two quantities x and y vary **directly** if y/x = k stays constant (y = kx): doubling x doubles y. They vary **inversely** if xy = k stays constant: doubling x halves y. A direct proportion has a straight-line graph through the origin (slope k); an inverse proportion gives a curve.

![Direct and inverse proportion](assets/ch032-inverse.svg)

**Example 32.9 (direct).** 12 notebooks cost ₹180, so one costs ₹15 and 18 notebooks cost 18 × 15 = **₹270**. Equivalently 12/180 = 18/y gives y = 270.

**Example 32.10 (inverse).** 6 workers finish a job in 12 days, so the job is 6 × 12 = 72 worker-days.

- With 9 workers: 72/9 = **8 days**.
- Five pumps empty a tank in 12 hours; 8 pumps take 5 × 12/8 = **7.5 hours**.

**Deciding which.** Ask: if one quantity increases, does the other increase (direct) or decrease (inverse)? More workers → fewer days: inverse. More notebooks → more cost: direct.

---

## 32.6 Intercepts, Point–Slope Form and Special Pairs of Lines
### Intercepts of ax + by = c
Set y = 0 for the x-intercept and x = 0 for the y-intercept. For 3x + 4y = 12: x-intercept 4, y-intercept 3, slope −3/4 (rewrite as y = −(3/4)x + 3). Two intercepts give a quick graph.

![Intercepts of 3x + 4y = 12](assets/ch032-intercepts.svg)

**Intercept form.** A line with x-intercept p and y-intercept q (p, q ≠ 0) is x/p + y/q = 1. With p = 4, q = −6: x/4 − y/6 = 1 → **3x − 2y = 12**.

**Area cut off.** The line 2x + 3y = 12 has intercepts 6 and 4, so with the axes it encloses a right triangle of area ½ × 6 × 4 = **12 square units**.

### Point–slope form
A line through (x₁, y₁) with slope m is **y − y₁ = m(x − x₁)**.

**Example 32.11.** Slope 3 through (−1, 4): y − 4 = 3(x + 1) → **y = 3x + 7**.

### Parallel and perpendicular lines
- **Parallel** lines have equal slopes. Parallel to y = 2x + 1 through (3, 2): y − 2 = 2(x − 3) → **y = 2x − 4**.
- **Perpendicular** lines have slopes whose product is −1 (m₂ = −1/m₁). Perpendicular to y = 2x + 1 through (4, 1): slope −1/2, so y − 1 = −(1/2)(x − 4) → **y = −x/2 + 3**.

### Collinearity
Points are **collinear** if every pair has the same slope. (1, 1), (3, 5), (5, 9): slopes 4/2 = 2 and 4/2 = 2, so they are collinear. For (1, 2), (3, k), (5, 10) to be collinear, the slope from the outer points is (10 − 2)/4 = 2, so k = 2 + 2 × 2 = **6**.

**Example 32.12 (a real linear relation).** Celsius to Fahrenheit: F = 1.8C + 32 has slope 1.8 (°F per °C) and y-intercept 32 (water freezes). At C = 100, F = 212.

---

## Common Mistakes
1. Mixing up rise and run (slope = run/rise).
2. Dropping the negative sign when the line falls.
3. Confusing zero slope (horizontal) with undefined slope (vertical).
4. Reading the y-intercept as the first y-value of a table that does not start at x = 0.
5. Writing y = mx + b with m and b swapped.
6. Treating a graph's units as if the scale on both axes were the same.
7. Calling a relation "direct" just because both quantities are numbers; check that y/x is constant. Treating "more workers, fewer days" as direct.
8. Using the slope m (not −1/m) for a perpendicular line.

---

## Practice Sets

### Level A — Skills
1. Find the slope through (1, 2) and (5, 10).
2. Find the slope through (−3, 4) and (3, −2).
3. Find the slope: (a) through (2, 5) and (7, 5) (b) through (4, 1) and (4, 9).
4. Identify slope and y-intercept: (a) y = −3x + 5 (b) 2x + y = 8 (c) 3x − 4y = 12.
5. Describe how to graph y = (2/3)x − 1 and give three points on it.
6. Write an equation: (a) m = −1/2, y-intercept 4 (b) m = 3 through (2, 1) (c) through (1, 3) and (3, 9).
7. The table shows x = 0, 2, 4, 6 and y = 5, 9, 13, 17. Write the equation.
8. Is (3, 7) on the line y = 2x + 1?

### Level B — Applications
9. A tank holds 80 L and drains 4 L per minute. Write the volume V after t minutes, and find when it is empty.
10. Car A drives 150 miles in 3 hours. Car B's distance is y = 55x. Which goes faster, and by how much?
11. A plumber charges a $45 fee plus $30 per hour. Write the cost function and find the cost of a 3.5-hour job.
12. A plant is 12 cm tall and grows 1.5 cm per week. Write its height h after w weeks. How tall after 8 weeks, and when is it 30 cm?
13. A wheelchair ramp rises 2 feet over a horizontal run of 24 feet. Find its slope and interpret it.
14. A game rental costs $50 for 3 days and $80 for 5 days. Find the cost function and the cost for 7 days.

### Level C — Challenge
15. Show that (1, 2), (3, 8) and (6, 17) lie on the same line.
16. A line passes through (−2, 5) and has x-intercept 4. Find its equation.
17. Explain, using similar triangles, why every pair of points on a line gives the same slope.
18. A line passes through (2, 7) and (5, −2). Write its equation and find its x-intercept.

### More practice
19. (A) Find the intercepts and slope of 3x + 4y = 12.
20. (A) Write the line through (−1, 4) with slope 3 in point–slope form and as y = mx + b.
21. (A) 12 notebooks cost ₹180. Find the cost of 18. Is the relation direct or inverse?
22. (B) 6 workers finish a job in 12 days. How long for 9 workers? 5 pumps empty a tank in 12 h; how long for 8 pumps?
23. (B) Find the line parallel to y = 2x + 1 through (3, 2), and the one perpendicular to it through (4, 1).
24. (B) Show (1, 1), (3, 5), (5, 9) are collinear; find k so that (1, 2), (3, k), (5, 10) are collinear.
25. (B) Use F = 1.8C + 32 to convert 25 °C, and find the temperature where F = C.
26. (C) A line has x-intercept 4 and y-intercept −6. Write its equation in the form ax + by = c.
27. (C) Find the area of the triangle formed by 2x + 3y = 12 and the coordinate axes.

---

## Chapter Summary
- Slope = rise/run = (y₂ − y₁)/(x₂ − x₁). It is the unit rate of a proportional relationship (y = mx).
- Positive slope rises, negative falls, horizontal lines have slope 0, vertical lines have undefined slope.
- Similar triangles show slope is the same between any two points on a line.
- y = mx + b: m is the rate of change, b is the starting value (y-intercept).
- To build a linear function: find m from two points, then solve for b.
- Direct proportion: y/x constant (line through origin). Inverse: xy constant (curve).
- ax + by = c has intercepts c/a and c/b; x/p + y/q = 1 is intercept form; y − y₁ = m(x − x₁) is point–slope; parallel lines have equal slopes, perpendicular slopes multiply to −1.

---

## Answer Key
1. 8/4 = 2.
2. −6/6 = −1.
3. (a) 0 (b) undefined.
4. (a) m = −3, b = 5 (b) y = −2x + 8: m = −2, b = 8 (c) y = (3/4)x − 3: m = 3/4, b = −3.
5. Plot (0, −1); go right 3, up 2 to (3, 1); again to (6, 3). Points: (0, −1), (3, 1), (6, 3).
6. (a) y = −(1/2)x + 4 (b) y = 3x − 5 (c) y = 3x.
7. m = 4/2 = 2, b = 5: y = 2x + 5.
8. 2(3) + 1 = 7, so yes.
9. V = 80 − 4t; empty at t = 20 minutes.
10. A: 50 mph; B: 55 mph; B is faster by 5 mph.
11. C = 30h + 45; C(3.5) = $150.
12. h = 12 + 1.5w; after 8 weeks 24 cm; 12 + 1.5w = 30 → w = 12 weeks.
13. 2/24 = 1/12: the ramp rises 1 foot for every 12 feet of horizontal distance.
14. m = 15, b = 5: C = 15d + 5; 7 days → $110.
15. Slope from (1, 2) to (3, 8) = 6/2 = 3; from (3, 8) to (6, 17) = 9/3 = 3. Equal slopes with a shared point, so they are collinear.
16. Points (−2, 5) and (4, 0): m = (0 − 5)/(4 − (−2)) = −5/6; b: 0 = −(5/6)(4) + b → b = 10/3. y = −(5/6)x + 10/3.
17. Two right triangles drawn with horizontal and vertical legs on the same line share the angle the line makes with the horizontal, and both have a right angle, so they are similar. Similar triangles have proportional corresponding sides, so rise/run is the same for both.
18. m = (−2 − 7)/(5 − 2) = −3; 7 = −3(2) + b → b = 13. y = −3x + 13. x-intercept: 0 = −3x + 13 → x = 13/3.
19. x-intercept 4, y-intercept 3, slope −3/4.
20. y − 4 = 3(x + 1); y = 3x + 7.
21. ₹15 each, so 18 cost ₹270; direct.
22. 72/9 = 8 days; 60/8 = 7.5 hours.
23. y = 2x − 4 (parallel); y = −x/2 + 3 (perpendicular).
24. Both slopes are 2, so collinear; k = 6.
25. F = 1.8(25) + 32 = 77 °F. C = 1.8C + 32 → −0.8C = 32 → C = −40, so −40 °C = −40 °F.
26. x/4 + y/(−6) = 1 → 3x − 2y = 12.
27. Intercepts 6 and 4: area = ½ × 6 × 4 = 12 square units.
