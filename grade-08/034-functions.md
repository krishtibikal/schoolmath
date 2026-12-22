# Chapter 34 — Functions: Definition, Comparison, Modeling
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Define a **function** as a rule that assigns exactly one output to each input.
- Decide whether a table, mapping, set of ordered pairs, equation or graph is a function.
- Use function notation f(x) and evaluate functions.
- Compare two functions that are shown in different ways (equation, table, graph, words).
- Recognize y = mx + b as linear and identify non-linear functions.
- Build a linear function from a description or two points, and interpret its **rate of change** and **initial value**.
- Describe qualitatively, from a graph, where a function is increasing, decreasing, constant, linear or non-linear — and sketch a graph from a story.
- Plot and read points in all four **quadrants** of the Cartesian plane, using **abscissa** and **ordinate**.
- Read **distance–time graphs**, interpret slope as speed, and graph direct proportion y = kx and simple interest.
- Turn a number pattern (matchsticks) into a function rule.

## Vocabulary
Additional terms: **Cartesian plane**, **quadrant**, **abscissa** (x-coordinate), **ordinate** (y-coordinate), **origin**, **line graph**, **distance–time graph**, **speed**.

**function**, **input**, **output**, **domain**, **range**, **independent variable**, **dependent variable**, **function notation**, **rate of change**, **initial value**, **linear function**, **non-linear function**, **mapping diagram**, **vertical line test**, **increasing**, **decreasing**, **constant**.

---

## 34.1 What Is a Function?

A **function** is a rule that assigns to each **input** exactly **one output**. The set of all allowed inputs is the **domain**; the set of outputs that actually occur is the **range**. The input is the **independent variable** (often x); the output is the **dependent variable** (often y), because its value depends on the input.

![Function machine](assets/ch034-function-machine.svg)

**Why "exactly one"?** A vending machine is a function if pressing B4 always gives the same snack. If B4 sometimes gave chips and sometimes gave candy, you could not predict the output, and it would not be a function. Note that **different inputs may share an output** (two buttons may give the same snack) — only one input giving two outputs is forbidden.

### Ordered pairs and mapping diagrams
A relation is a set of ordered pairs (input, output).

**Example 34.1.** Decide whether each relation is a function.
- (a) {(1, 3), (2, 5), (3, 5)} — every input (1, 2, 3) appears once. **Function.** (Two inputs share the output 5; that is allowed.)
- (b) {(1, 3), (1, 4), (2, 5)} — the input 1 has two outputs, 3 and 4. **Not a function.**
- (c) {(2, 7), (3, 9), (2, 7)} — the pair (2, 7) is simply repeated; input 2 still has only output 7. **Function.**

![Mapping diagrams](assets/ch034-mapping.svg)

### Function rules and notation
A function can be given by an equation. We write **f(x)** (read "f of x") for the output when the input is x. The equation y = 3x − 2 and f(x) = 3x − 2 mean the same thing.

**Example 34.2.** For f(x) = 3x − 2, find f(4), f(0) and f(−2).
- f(4) = 3(4) − 2 = 12 − 2 = **10**
- f(0) = 3(0) − 2 = **−2**
- f(−2) = 3(−2) − 2 = −6 − 2 = **−8**

**Example 34.3 (from a table).** In the table, is y a function of x?

| x | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| y | 4 | 7 | 10 | 13 |

Each x has one y, so yes. Notice y goes up by 3 each time x goes up by 1, so the rule is y = 3x + 4.

### Graphs and the vertical line test
A graph shows all (x, y) pairs. If a vertical line can touch the graph at **two or more points**, some input has more than one output.

**Vertical line test:** A graph is a function if and only if **no vertical line** crosses it more than once.

![Vertical line test](assets/ch034-vertical-line.svg)

**Example 34.4.** The parabola y = x² passes the test (it is a function).

- The circle x² + y² = 9 fails: the line x = 1 crosses it at two points, so the input 1 has two outputs (about 2.83 and −2.83).
- Not a function.

---

## 34.2 Linear Functions: Rate of Change and Initial Value

A **linear function** has the form **y = mx + b**.
- **m** is the **rate of change**: how much y changes when x increases by 1. Between any two points, **m = (y₂ − y₁) ÷ (x₂ − x₁) = change in y ÷ change in x**.
- **b** is the **initial value**: the output when x = 0 (where the graph crosses the y-axis).

![Graph of y = 2x + 1](assets/ch034-graph-linear.svg)

Every time x goes up by 1, y goes up by 2: (−1, −1), (0, 1), (1, 3), (2, 5). The graph is a **straight line** because the rate of change is constant.

**Example 34.5 (reading a table).** x = 0, 2, 4 gives y = 5, 11, 17.
Rate: (11 − 5) ÷ (2 − 0) = 3, and (17 − 11) ÷ (4 − 2) = 3 — constant, so linear. Initial value: 5. Function: **y = 3x + 5**.

**Example 34.6 (reading an equation).** y = −4x + 9: rate of change −4 (y *decreases* 4 for each 1 increase in x), initial value 9.

---

## 34.3 Comparing Functions Represented in Different Ways (8.F.A.2)

To compare functions given as an equation, table, graph or words, **first write each in the same form** (find the rate of change and initial value of each), then compare.

**Example 34.7.** Function A is shown in the graph below: y = 3x + 1. Function B is given by the equation y = 2x + 4.

![Comparing two lines](assets/ch034-compare.svg)

- Rate of change: A has 3, B has 2 → **A grows faster**.
- Initial value: A has 1, B has 4 → **B starts higher**.
- They are equal when 3x + 1 = 2x + 4, so x = 3 (both give y = 10).
- After x = 3, A is above B.

**Example 34.8 (a "mixed" comparison).** Gym X charges a $25 sign-up fee plus $10 per month: y = 10x + 25. Gym Y charges $18 per month with no fee, so y = 18x. Which is cheaper?
- After 3 months: X costs 10(3) + 25 = $55; Y costs 18(3) = $54 → Y is cheaper.
- After 4 months: X costs $65; Y costs $72 → X is cheaper.
- They would be equal at 10x + 25 = 18x → x = 3.125 months. So Gym Y is cheaper for 3 months or fewer; Gym X is cheaper for 4 months or more.

**Example 34.9.** Function C passes through (0, 4) and (2, 10). Function D has the equation y = 2x + 9. Compare their rates: C: (10 − 4) ÷ 2 = 3; D: 2. C increases faster, but D has the greater initial value (9 vs 4).

---

## 34.4 Linear or Non-Linear? (8.F.A.3)

A function is linear if its graph is a straight line, i.e. the rate of change is **constant**. In a table with equally spaced x-values, check that the **differences in y are equal**.

| Linear | Non-linear |
|---|---|
| y = 5x − 1 | y = x² |
| y = 8 (horizontal line, rate 0) | y = x³ |
| y = −x/2 | y = 4/x |
| Perimeter of a square, P = 4s | Area of a square, A = s² |

**Example 34.10.** Is y = x² + 1 linear?

- Test: x = 0, 1, 2, 3 → y = 1, 2, 5, 10.
- Differences: 1, 3, 5 — not constant.
- **Non-linear.**

**Example 34.11.** A square of side s: perimeter P = 4s (rate 4 per unit of s, linear). Area A = s² goes 1, 4, 9, 16 for s = 1, 2, 3, 4 — differences 3, 5, 7. **Non-linear.**

![Linear vs non-linear](assets/ch034-nonlinear.svg)

**Why it works:** A line has constant slope because it keeps rising by the same amount for every step right. Curved graphs change steepness.

---

## 34.5 Constructing a Function Model (8.F.B.4)

To model a situation with y = mx + b:
1. Find the **rate of change m** (the "per" amount).
2. Find the **initial value b** (the starting amount, when x = 0).
3. Write y = mx + b, then interpret m and b *in context*.

**Example 34.12 (from a description).** A taxi charges $3 to start plus $2 per mile. y = 2x + 3. A 12-mile ride: 2(12) + 3 = **$27**. The 2 is the price per mile; the 3 is the starting fee.

**Example 34.13 (from two points).** A line passes through (2, 11) and (5, 20).
- m = (20 − 11) ÷ (5 − 2) = 9 ÷ 3 = 3.
- Use a point: 11 = 3(2) + b → b = 5.
- **y = 3x + 5.** Check with (5, 20): 3(5) + 5 = 20 ✓.

**Example 34.14 (decreasing).** A candle is 18 cm tall after 2 hours and 9 cm tall after 5 hours. m = (9 − 18) ÷ (5 − 2) = −3 cm per hour. b: 18 = −3(2) + b → b = 24.

- **h = −3t + 24.** Meaning: the candle started at 24 cm and burns 3 cm each hour.
- It burns out when −3t + 24 = 0 → **t = 8 hours**.

**Example 34.15 (from a table).** Savings: week 0: $40; week 3: $85. m = 45 ÷ 3 = $15 per week, b = 40. **S = 15w + 40.**

---

## 34.6 Describing Graphs Qualitatively (8.F.B.5)

Read a graph from left to right:
- **Increasing** — the graph goes up.
- **Decreasing** — the graph goes down.
- **Constant** — the graph is horizontal.
- **Linear** segments are straight; **non-linear** parts are curved. A steeper line means a faster rate of change.

![Trip graph](assets/ch034-qualitative.svg)

**Example 34.16.** The trip graph shows distance from home against time: ① moving away at a steady pace, ② stopped (constant distance), ③ moving back toward home (decreasing), ④ staying at home (distance 0), ⑤ leaving again, faster than in part ① (steeper).

**Example 34.17 (sketching from a story).** "A ball is thrown up, rises, then falls." Height vs. time: increasing, reaches a peak, then decreasing — a non-linear arch.

---

## 34.7 The Cartesian Plane and Graphs in Everyday Life

### Quadrants, abscissa and ordinate
Two perpendicular number lines meet at the **origin** O(0, 0) and split the plane into four **quadrants**. A point is written (x, y): the **abscissa** is the x-coordinate (distance right/left) and the **ordinate** is the y-coordinate (distance up/down).

| Quadrant | I | II | III | IV |
|---|---|---|---|---|
| Signs (x, y) | (+, +) | (−, +) | (−, −) | (+, −) |

A point on an axis, such as (0, −4), lies in **no** quadrant.

![The Cartesian plane with the four quadrants and sample points](assets/ch034-quadrants.svg)

**Example 34.18.** In which quadrant is (−3, −7)?

- Both coordinates are negative, so Quadrant III.
- The point (5, −2) has abscissa 5 and ordinate −2, in Quadrant IV.

### Distance–time graphs
A **line graph** joins points to show change over time. On a **distance–time graph** the **slope is the speed**: slope = distance ÷ time. A steeper line means a faster object, a horizontal line means the object is at rest.

![Distance-time graph for two cyclists](assets/ch034-distance-time.svg)

**Example 34.19.** Asha cycles at 12 km/h from time 0. Bimal starts from the same place 1 hour later at 20 km/h. When does Bimal catch up?
Asha: d = 12t. Bimal: d = 20(t − 1). Set equal: 12t = 20t − 20 → 8t = 20 → t = 2.5 h, and d = 12 × 2.5 = 30 km. The graphs cross at (2.5, 30).

### Direct proportion and simple interest
If y = kx, then y ÷ x = k is constant, and the graph is a **straight line through the origin**. Doubling x doubles y.

![Graph of y = 4x, notebooks at 4 rupees each](assets/ch034-direct.svg)

**Example 34.20.** Simple interest on ₹1000 at 5% a year is I = (1000 × 5 × t)/100 = 50t.

- The graph of I against t is a line through the origin with slope 50 (₹ per year).
- After 3 years I = ₹150.

### From a pattern to a function
Squares made in a row from matchsticks need 4, 7, 10, 13, … sticks. Each extra square adds 3 sticks, so the rate of change is 3 and y = 3n + 1.

![Matchstick pattern and its rule y = 3n + 1](assets/ch034-matchsticks.svg)

**Example 34.21.** How many sticks for 20 squares? y = 3(20) + 1 = 61. How many squares can be made with 100 sticks? 3n + 1 = 100 → n = 33.

**Domain and range of the pattern:** the domain is {1, 2, 3, …} (whole squares only) and the range is {4, 7, 10, …}. Its graph is a set of separate points on a line, not a continuous line.

---

## Common Mistakes
1. Thinking a repeated *output* makes a relation not a function. Only a repeated *input* with different outputs does.
2. Confusing f(x) with "f times x". f(4) means "the output when x = 4".
3. Computing the rate of change as (x₂ − x₁) ÷ (y₂ − y₁) — upside down. It is change in **y** over change in **x**.
4. Mixing the order of subtraction: use y₂ − y₁ and x₂ − x₁ **in the same order**.
5. Calling a table linear without checking that the x-values are equally spaced.
6. Reading b as the "value of y at x = 1" instead of x = 0.
7. Writing a point as (y, x). The abscissa (x) always comes first.
8. Reading a flat part of a distance–time graph as "moving at constant speed". It means the object is **at rest**.

---

## Practice Sets

### Level A — Skills
1. Which of these are functions? (a) {(1, 2), (2, 4), (3, 6)} (b) {(0, 1), (0, 2), (1, 3)} (c) {(1, 5), (2, 5), (3, 5)} (d) {(4, 1), (4, 1), (5, 2)}
2. For y = −2x + 5, find y when x = −3, 0 and 4.
3. For f(x) = x² − 4x, find f(3), f(0) and f(−2).
4. The table gives x = 1, 2, 3, 4 and y = 7, 10, 13, 16. Is it linear? Write the function.
5. Find the rate of change and initial value: (a) y = −4x + 9 (b) the line through (0, 2) and (3, 8) (c) a table with (0, 5) and (2, 11).
6. Linear or non-linear? (a) y = 5x − 1 (b) y = x³ (c) A = πr² (d) y = 8 (e) y = 4/x
7. Use the vertical line test: is x² + y² = 25 a function of x? Is y = |x| a function?
8. A graph of "temperature of a cup of coffee over time" is steadily decreasing and gets flatter. Is the decrease linear? Explain.

### Level B — Applications
9. Function 1 is y = 4x + 3. Function 2 has the table (0, 10), (2, 16), (4, 22). (a) Which has the greater rate of change? (b) Which has the greater initial value? (c) For what x are they equal?
10. A taxi costs $4 to start plus $2.50 per mile. Write the function. Find the cost of 14 miles and how far you can ride for $24.
11. A line passes through (1, 7) and (4, 19). Write its equation.
12. A tank holds 80 gallons and drains at 5 gallons per minute. Write the function, find the volume after 6 minutes, and the time to empty.
13. Plan P costs $30 per month plus $5 per GB. Plan Q costs $10 per GB with no monthly fee. For how many GB are they equal? Which is cheaper at 8 GB?
14. Describe (in words) a graph for: "Maya walks to the park at a steady pace, rests, then runs home."
15. Is the table x = 1, 2, 3, 4 and y = 3, 6, 12, 24 linear? What pattern does it show?

### Level C — Challenge
16. A linear function f has f(2) = 7 and f(6) = −1. Write f(x) and find f(10).
17. Is y² = x a function of x? Explain with a specific input.
18. Function A is y = 5x − 3. Function B passes through (2, 9) and (6, 29). Compare their rates of change and initial values.
19. Is the circumference of a circle a linear function of its radius? Is its area? Explain.

### Level D — Extension
20. Name the quadrant of (−3, −7), (4, 9), (−6, 2) and (8, −1).
21. Plot (−4, 3) and (−4, −2). What is the distance between them? What can you say about the line joining them?
22. A cyclist rides at 15 km/h for 4 hours. Give the points of the distance–time graph at t = 0, 1, 2, 3, 4 and state its slope.
23. A distance–time graph goes from (0, 0) to (2, 40), stays level to (3, 40), then goes to (5, 0). Describe the journey and give each speed.
24. Triangles in a row use 3, 5, 7, … sticks. Write the rule and find the number of sticks for 15 triangles.
25. Simple interest on ₹2000 at 6% a year is I = 120t. Find I for t = 3.5 years and say what the slope means.
26. A line through the origin passes through (3, 15). Write y = kx and find y when x = 8.
27. Show that the table x: 2, 4, 6 and y: 7, 13, 19 is linear and write the rule.
28. (HOTS) Asha rides at 12 km/h. Bimal starts 2 hours later at 20 km/h. When and where does Bimal catch up?

---

## Chapter Summary
- **Cartesian plane:** points are (abscissa, ordinate); the four quadrants have signs (+,+), (−,+), (−,−), (+,−).
- On a **distance–time graph**, slope = speed; a flat segment means rest.
- Direct proportion y = kx gives a line through the origin; patterns such as 3n + 1 are linear functions whose rate of change is the common difference.
- A **function** gives exactly one output for each input. Check with pairs, a mapping, or the vertical line test.
- f(x) is the output for input x.
- **Linear function:** y = mx + b; m = rate of change = Δy ÷ Δx, b = initial value (at x = 0).
- Compare functions by writing each as rate + initial value.
- Non-linear functions have non-constant rates of change (e.g. y = x²).
- Model a situation by finding m and b, then interpret them in context.
- Graphs can be described as increasing, decreasing, constant, linear or non-linear.

---

## Answer Key
1. (a) function (b) not (input 0 has outputs 1 and 2) (c) function (d) function.
2. x = −3: 11; x = 0: 5; x = 4: −3.
3. f(3) = 9 − 12 = −3; f(0) = 0; f(−2) = 4 + 8 = 12.
4. Differences 3, 3, 3 → linear; y = 3x + 4.
5. (a) rate −4, initial 9 (b) rate (8 − 2)/3 = 2, initial 2 (c) rate (11 − 5)/2 = 3, initial 5.
6. (a) linear (b) non-linear (c) non-linear (d) linear (rate 0) (e) non-linear.
7. Circle: not a function (x = 3 gives y = 4 and −4). y = |x|: function.
8. Non-linear: it decreases, but its steepness changes (it levels off), so the rate of change is not constant.
9. Function 2: rate (16 − 10)/2 = 3, initial 10, so y = 3x + 10. (a) Function 1 (4 > 3) (b) Function 2 (10 > 3) (c) 4x + 3 = 3x + 10 → x = 7.
10. y = 2.5x + 4; 14 miles: $39; 24 = 2.5x + 4 → x = 8 miles.
11. m = 12/3 = 4; 7 = 4(1) + b → b = 3; y = 4x + 3.
12. V = 80 − 5t; after 6 min: 50 gallons; empty at t = 16 minutes.
13. 30 + 5x = 10x → x = 6 GB. At 8 GB: P = $70, Q = $80, so Plan P is cheaper.
14. Increasing (walk), constant (rest), decreasing (run home — steeper than the walk since faster), ending at distance 0.
15. Differences 3, 6, 12 are not constant → non-linear; each y doubles (multiplied by 2).
16. m = (−1 − 7)/4 = −2; 7 = −2(2) + b → b = 11; f(x) = −2x + 11; f(10) = −9.
17. No. For x = 4, y can be 2 or −2 (one input, two outputs).
18. B: m = 20/4 = 5; 9 = 5(2) + b → b = −1; B is y = 5x − 1. Same rate of change (5); B's initial value (−1) is 2 greater than A's (−3), so B's line is always 2 units above A's.
19. C = 2πr is linear (rate 2π, initial 0). A = πr² is non-linear (differences increase).
20. III, I, II, IV.
21. Distance = |3 − (−2)| = 5. Both points have x = −4, so the line is vertical (parallel to the y-axis).
22. (0, 0), (1, 15), (2, 30), (3, 45), (4, 60); slope = 15 km/h.
23. 0–2 h: 40 km in 2 h = 20 km/h away from the start. 2–3 h: at rest (40 km away). 3–5 h: back 40 km in 2 h = 20 km/h.
24. Each triangle adds 2 sticks: y = 2n + 1; n = 15 → 31 sticks.
25. I = 120 × 3.5 = ₹420. The slope 120 is the interest earned per year.
26. k = 15 ÷ 3 = 5, so y = 5x; at x = 8, y = 40.
27. Differences: x rises by 2 each time, y by 6, so the rate is 6 ÷ 2 = 3. y = 3x + b: 7 = 6 + b → b = 1; y = 3x + 1 (check x = 6: 19 ✓).
28. 12t = 20(t − 2) → 8t = 40 → t = 5 h, distance = 60 km.
