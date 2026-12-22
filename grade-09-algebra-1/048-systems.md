# Chapter 48 — Systems of Equations and Inequalities
*Algebra 1*

## Learning Goals
By the end of this chapter you will be able to:
- Explain why the graph of an equation is the set of all its solutions, and why an intersection point solves a system.
- Solve systems of two linear equations by graphing, substitution and elimination.
- Recognize systems with one, no, or infinitely many solutions.
- Model real situations with systems and interpret the solution in context.
- Graph linear inequalities in two variables and systems of inequalities.
- Use constraints to find feasible solutions and their corner points.
- Solve a simple system of a linear and a quadratic equation.
- Use the coefficient-ratio test a₁/a₂, b₁/b₂, c₁/c₂ to decide consistency without solving.
- Solve a pair of linear equations by the cross-multiplication method.
- Solve equations that reduce to a pair of linear equations by substituting 1/x and 1/y.
- Model age, digit, fraction, speed/current and geometry problems with pairs of equations.

## Vocabulary
**system of equations**, **solution of a system**, **substitution**, **elimination**, **consistent**, **inconsistent**, **dependent**, **independent**, **half-plane**, **boundary line**, **test point**, **system of inequalities**, **feasible region**, **constraint**, **vertex (corner point)**, **pair of linear equations**, **coincident lines**, **cross-multiplication method**, **reducible equation**.

---

## 48.1 What Is a System?
A **system of equations** is two or more equations with the same variables. A **solution** is an ordered pair (x, y) that makes *every* equation true.

**Why graphs work (HSA-REI.D.10).** Every point on the graph of y = 2x − 1 satisfies the equation, and every solution is a point on the graph. So the graph *is* the solution set. A point on both graphs satisfies both equations, so the intersection solves the system (HSA-REI.D.11).

**Example 48.1.** Solve by graphing: y = 2x − 1 and y = −x + 5. Graph both lines; they cross at (2, 3).

![Solving by graphing](assets/ch048-graph-solve.svg)

Check in both: 3 = 2(2) − 1 ✓ and 3 = −2 + 5 ✓. Graphing is great for seeing the solution but only as accurate as your drawing, so use algebra when the crossing is not at grid points.

### Three possible outcomes
Two lines can cross once, never meet (parallel), or coincide.

![Three cases](assets/ch048-three-cases.svg)

| Case | Slopes / intercepts | Solutions | Name |
|---|---|---|---|
| Lines cross | different slopes | exactly one | consistent, independent |
| Parallel | same slope, different intercepts | none | inconsistent |
| Same line | same slope and intercept | infinitely many | consistent, dependent |

---

## 48.2 Substitution
Use substitution when one variable is already isolated (or easy to isolate): replace it in the other equation, leaving one equation in one variable.

![Substitution steps](assets/ch048-substitution.svg)

**Example 48.2.** y = 2x − 1 and 3x + 2y = 12.
- Substitute: 3x + 2(2x − 1) = 12 → 3x + 4x − 2 = 12 → 7x = 14 → x = 2.
- Back-substitute: y = 2(2) − 1 = 3. Solution **(2, 3)**.

**Example 48.3 (isolate first).** x + y = 10 and 3x − y = 6.

- From the first, y = 10 − x
- Then 3x − (10 − x) = 6 → 4x − 10 = 6 → x = 4, so y = 6
- Solution **(4, 6)**

*Why it works:* if y *equals* 2x − 1, then 2x − 1 can stand in for y anywhere without changing the truth of an equation.

---

## 48.3 Elimination
Use elimination when both equations are in standard form Ax + By = C. Add or subtract the equations so one variable cancels.

**Why it works:** if A = B and C = D, then A + C = B + D. Adding two true equations gives another true equation, and any solution of the system still satisfies it. Replacing an equation by a multiple of itself (nonzero) or by a sum with the other equation never changes the solution set (HSA-REI.C.5).

![Elimination](assets/ch048-elimination.svg)

**Example 48.4.** 2x + 3y = 12 and 4x − 3y = 6. Add: 6x = 18 → x = 3. Then 2(3) + 3y = 12 → y = 2. Solution **(3, 2)**.

**Example 48.5 (multiply first).** 3x + 2y = 7 and 2x − 3y = −4.
- To cancel y, multiply the first by 3 and the second by 2: 9x + 6y = 21 and 4x − 6y = −8.
- Add: 13x = 13 → x = 1. Then 3(1) + 2y = 7 → y = 2. Solution **(1, 2)**.
- Check in the second original: 2(1) − 3(2) = −4 ✓.

### Special cases
**Example 48.6.** x + y = 4 and 2x + 2y = 10. Doubling the first gives 2x + 2y = 8, so 8 = 10, which is false → **no solution** (parallel lines).
**Example 48.7.** x − y = 3 and 2x − 2y = 6. The second is twice the first → **infinitely many solutions** (the same line).

![Choosing a method](assets/ch048-method-chooser.svg)

---

## 48.4 Modeling with Systems (HSA-CED.A.3)
Define two variables, write two equations, solve, then answer the question in words.

**Example 48.8 (tickets).** A school play sold 80 tickets for $520. Adult tickets cost $8 and student tickets $5. Let a = adult tickets, s = student tickets.
- a + s = 80 and 8a + 5s = 520.
- Substitute s = 80 − a: 8a + 5(80 − a) = 520 → 3a + 400 = 520 → a = 40, s = 40.
- Check: 8(40) + 5(40) = 520 ✓. **40 adult and 40 student tickets.**

![Tickets graph](assets/ch048-word-problem.svg)

**Example 48.9 (mixture).** How much $6/lb and $9/lb coffee make 20 lb worth $7.50/lb?

- Set up: x + y = 20, 6x + 9y = 150
- Then 6x + 9(20 − x) = 150 → 180 − 3x = 150 → x = 10, y = 10
- **10 lb of each**

---

## 48.5 Linear Inequalities in Two Variables (HSA-REI.D.12)
The solution set of y > 2x − 1 is a whole region, a **half-plane**, bounded by the line y = 2x − 1.
1. Graph the **boundary line**: *dashed* for < or >, *solid* for ≤ or ≥.
2. Pick a **test point** not on the line (the origin if possible). Substitute.
3. If the test is true, shade the side with the test point; otherwise shade the other side.

![Half-planes](assets/ch048-half-planes.svg)

**Example 48.10.** x + y ≤ 3: solid line through (3, 0) and (0, 3). Test (0, 0): 0 ≤ 3 is true → shade the side containing the origin.

**Example 48.11.** 2x − 3y > 6: dashed line through (3, 0) and (0, −2). Test (0, 0): 0 > 6 is false → shade the side *away* from the origin (below the line).

---

## 48.6 Systems of Inequalities
The solution of a **system of inequalities** is the overlap of all the half-planes — the **feasible region**. Its corners (vertices) are found by solving pairs of boundary equations.

![Feasible region](assets/ch048-system-ineq.svg)

**Example 48.12.** y ≤ −x + 6, y ≥ x − 2, x ≥ 0.
- Vertex where y = −x + 6 meets x = 0: (0, 6).
- Where y = x − 2 meets x = 0: (0, −2).
- Where y = −x + 6 meets y = x − 2: −x + 6 = x − 2 → x = 4, y = 2 → (4, 2).
- The feasible region is the triangle with vertices (0, 6), (0, −2), (4, 2). Test (1, 2): 2 ≤ 5 ✓, 2 ≥ −1 ✓, 1 ≥ 0 ✓.

**Example 48.13 (constraints).** A student tutors x hours at $20/h and works y hours at a café for $12/h. She has at most 15 hours and wants at least $240.
- Constraints: x + y ≤ 15, 20x + 12y ≥ 240, x ≥ 0, y ≥ 0.
- (10, 4): 14 ≤ 15 ✓ and 200 + 48 = 248 ≥ 240 ✓ — **feasible**.
- (8, 5): 13 ≤ 15 ✓ but 160 + 60 = 220 < 240 — **not feasible**.
- The maximum income occurs at a corner point: (15, 0) gives $300.

---

## 48.7 A Linear and a Quadratic Equation (HSA-REI.C.7)
Substitution also solves a line with a parabola.

**Example 48.14.** y = x² and y = x + 2.

- Set equal: x² = x + 2 → x² − x − 2 = 0 → (x − 2)(x + 1) = 0 → x = 2 or −1
- The points are **(2, 4) and (−1, 1)**
- A line and a parabola meet in 0, 1 or 2 points, depending on the discriminant

---

## 48.8 Consistency Without Solving: The Ratio Test
Write the pair in general form

  a₁x + b₁y + c₁ = 0
  a₂x + b₂y + c₂ = 0.

The slope of the first line is −a₁/b₁ and of the second −a₂/b₂ (when b ≠ 0). Equal slopes mean a₁/b₁ = a₂/b₂, i.e. a₁/a₂ = b₁/b₂. This gives a test that compares coefficients:

![Consistency conditions](assets/ch048-consistency.svg)

| Ratio condition | Lines | Solutions | Type |
|---|---|---|---|
| a₁/a₂ ≠ b₁/b₂ | intersect | exactly one | consistent (independent) |
| a₁/a₂ = b₁/b₂ ≠ c₁/c₂ | parallel | none | inconsistent |
| a₁/a₂ = b₁/b₂ = c₁/c₂ | coincident | infinitely many | consistent (dependent) |

*Why the second case gives no solution:* if a₁ = ka₂ and b₁ = kb₂ but c₁ ≠ kc₂, then multiplying the second equation by k gives a₁x + b₁y = −kc₂, which contradicts a₁x + b₁y = −c₁.

**Example 48.15.** Classify without solving.
(a) 3x + 2y − 5 = 0 and 2x − 3y − 7 = 0: 3/2 ≠ 2/(−3) → **unique solution**.
(b) 2x − y − 4 = 0 and 4x − 2y − 9 = 0: 2/4 = (−1)/(−2) = 1/2 but (−4)/(−9) = 4/9 ≠ 1/2 → **no solution**.
(c) 2x + 3y − 9 = 0 and 4x + 6y − 18 = 0: all three ratios equal 1/2 → **infinitely many solutions**.

**Example 48.16 (finding a parameter).** For what values of k does kx + 3y = k − 3, 12x + ky = k have (i) infinitely many solutions, (ii) no solution, (iii) a unique solution?
In general form: kx + 3y − (k − 3) = 0 and 12x + ky − k = 0. Ratios: k/12, 3/k, (k − 3)/k.
- Equal first two: k/12 = 3/k → k² = 36 → k = ±6.
- k = 6: third ratio = 3/6 = 1/2, and k/12 = 1/2 ✓ → **infinitely many**.
- k = −6: third ratio = (−9)/(−6) = 3/2 ≠ −1/2 → **no solution**.
- Any other k (k ≠ ±6, k ≠ 0) → **unique solution**.

**Example 48.17.** Find k so that 2x + 3y = 7 and (k − 1)x + (k + 2)y = 3k have infinitely many solutions.

- Need 2/(k − 1) = 3/(k + 2) = 7/(3k)
- From the first equality 2k + 4 = 3k − 3, so k = 7; check 3/9 = 1/3 and 7/21 = 1/3 and 2/6 = 1/3 ✓

**Example 48.18 (writing a second equation).** Given 2x + 3y − 8 = 0, write a second equation so that the pair has (a) a unique solution, (b) no solution, (c) infinitely many solutions.

- (a) x − y − 1 = 0 (different ratios 2/1 ≠ 3/(−1))
- (b) 4x + 6y − 20 = 0 (parallel: ratios 1/2, 1/2, but −8/−20 = 2/5)
- (c) 4x + 6y − 16 = 0 (the same line)

---

## 48.9 The Graphical Method in Detail
Make a table of at least three points for each equation (the third is a check), plot, and read the intersection. Always verify the reading in both equations.

**Example 48.19.** Solve x − 2y = 0 and 3x + 4y = 20 graphically.
- x − 2y = 0: (0, 0), (2, 1), (4, 2).
- 3x + 4y = 20: (0, 5), (4, 2), (20/3, 0).
- The lines cross at **(4, 2)**. Check: 4 − 4 = 0 ✓ and 12 + 8 = 20 ✓.

![Graphs of x − 2y = 0 and 3x + 4y = 20](assets/ch048-graph-pair.svg)

**Example 48.20 (the triangle formed with an axis).** Draw 2x + y = 6 and 2x − y = 2. Shade the triangle bounded by the two lines and the y-axis, and find its area.
The lines meet where 2x + y = 6 and 2x − y = 2: adding gives 4x = 8, so x = 2, y = 2: vertex (2, 2). On the y-axis (x = 0): 2x + y = 6 gives (0, 6); 2x − y = 2 gives (0, −2). The triangle has base 6 − (−2) = 8 along the y-axis and height 2 (the x-coordinate of the apex). Area = ½ · 8 · 2 = **8** square units.

---

## 48.10 Cross-Multiplication Method
Elimination can be done once and for all on the general system. Multiply the first equation by b₂ and the second by b₁, then subtract:

(a₁b₂ − a₂b₁)x = b₁c₂ − b₂c₁   →   **x = (b₁c₂ − b₂c₁)/(a₁b₂ − a₂b₁)**

Similarly (eliminate x), **y = (c₁a₂ − c₂a₁)/(a₁b₂ − a₂b₁)**, provided a₁b₂ − a₂b₁ ≠ 0 (which is exactly the condition a₁/a₂ ≠ b₁/b₂). Written as a chain:

  x/(b₁c₂ − b₂c₁) = y/(c₁a₂ − c₂a₁) = 1/(a₁b₂ − a₂b₁).

![Cross-multiplication pattern](assets/ch048-cross-mult.svg)

*Memory aid:* write the coefficients in rows b, c, a, b and multiply along the arrows; the solid-arrow product is positive and the dashed-arrow product is subtracted.

**Example 48.21.** Solve 2x + y − 5 = 0 and 3x + 2y − 8 = 0. Here a₁ = 2, b₁ = 1, c₁ = −5; a₂ = 3, b₂ = 2, c₂ = −8.
a₁b₂ − a₂b₁ = 4 − 3 = 1.
x = (b₁c₂ − b₂c₁)/1 = (1)(−8) − (2)(−5) = −8 + 10 = 2.
y = (c₁a₂ − c₂a₁)/1 = (−5)(3) − (−8)(2) = −15 + 16 = 1.
**(2, 1)**. Check: 4 + 1 = 5 ✓ and 6 + 2 = 8 ✓.

**Example 48.22.** Solve 3x + 2y = 11 and 2x + 3y = 9 → 3x + 2y − 11 = 0, 2x + 3y − 9 = 0.

- a₁b₂ − a₂b₁ = 9 − 4 = 5
- x = (2(−9) − 3(−11))/5 = 15/5 = 3
- y = ((−11)(2) − (−9)(3))/5 = 5/5 = 1
- **(3, 1)**

**Choosing a method.** Substitution suits a variable with coefficient ±1; elimination suits equations in standard form; cross-multiplication is a fast formula when the numbers are small; graphing shows the picture. Any correct method gives the same answer.

---

## 48.11 Equations Reducible to a Pair of Linear Equations
Some pairs are not linear in x and y but become linear in 1/x and 1/y (or 1/(x + y) and 1/(x − y)). Substitute new variables, solve, then go back.

**Example 48.23.** Solve 2/x + 3/y = 13 and 5/x − 4/y = −2 (x, y ≠ 0).
Let u = 1/x, v = 1/y: 2u + 3v = 13 and 5u − 4v = −2. Multiply the first by 4 and the second by 3: 8u + 12v = 52 and 15u − 12v = −6. Add: 23u = 46 → u = 2. Then 3v = 13 − 4 = 9 → v = 3. So **x = 1/2, y = 1/3**. Check: 4 + 9 = 13 ✓ and 10 − 12 = −2 ✓.

**Example 48.24.** Solve 10/(x + y) + 2/(x − y) = 4 and 15/(x + y) − 5/(x − y) = −2.
Let p = 1/(x + y), q = 1/(x − y): 10p + 2q = 4 and 15p − 5q = −2. Multiply the first by 5 and the second by 2: 50p + 10q = 20 and 30p − 10q = −4. Add: 80p = 16 → p = 1/5; then 2q = 4 − 2 = 2 → q = 1. So x + y = 5 and x − y = 1, giving **x = 3, y = 2**. Check: 10/5 + 2/1 = 4 ✓ and 15/5 − 5/1 = −2 ✓.

**Example 48.25.** Solve 6x + 3y = 7xy and 3x + 9y = 11xy.

- If x = 0 then y = 0 satisfies both (the trivial solution)
- Otherwise divide by xy: 6/y + 3/x = 7 and 3/y + 9/x = 11
- With u = 1/x, v = 1/y: 3u + 6v = 7 and 9u + 3v = 11
- Multiply the second by 2: 18u + 6v = 22; subtract the first: 15u = 15 → u = 1, then v = (7 − 3)/6 = 2/3
- So **x = 1, y = 3/2** (and the trivial solution (0, 0))
- Check: 6 + 4.5 = 10.5 = 7(1)(1.5) ✓

---

## 48.12 Word Problems
Steps: (1) name two unknowns with units, (2) translate *each* sentence to an equation, (3) solve, (4) check against the words, (5) answer in a sentence.

**Example 48.26 (digits).** The sum of the digits of a two-digit number is 9. Reversing the digits gives a number 27 larger. Find the number.
Let the tens digit be t and the units digit u, so the number is 10t + u. Then t + u = 9 and (10u + t) − (10t + u) = 27 → 9u − 9t = 27 → u − t = 3. Adding: 2u = 12 → u = 6, t = 3. The number is **36** (check: 63 − 36 = 27 ✓).

**Example 48.27 (fraction).** A fraction becomes 1 when 1 is subtracted from its numerator, and 1/2 when 8 is added to its denominator.

- Let the fraction be x/y: (x − 1)/y = 1 → x − y = 1; x/(y + 8) = 1/2 → 2x = y + 8
- Substituting y = x − 1: 2x = x + 7 → x = 7, y = 6
- The fraction is **7/6**
- Check: 6/6 = 1 and 7/14 = 1/2 ✓

**Example 48.28 (ages).** Ten years ago a father was 12 times as old as his son.

- Ten years from now he will be twice as old
- Let father = f, son = s: f − 10 = 12(s − 10) → f = 12s − 110; f + 10 = 2(s + 10) → f = 2s + 10
- Equate: 12s − 110 = 2s + 10 → s = 12, f = 34
- **Son 12, father 34.** Check: ten years ago 24 and 2 (24 = 12 · 2 ✓); in ten years 44 and 22 ✓

**Example 48.29 (speed, distance, time).** A train covers a distance at a uniform speed. If it were 10 km/h faster it would take 2 hours less; if it were 10 km/h slower it would take 3 hours more. Find the distance. Let speed x km/h and time t hours, so distance = xt.
(x + 10)(t − 2) = xt → −2x + 10t = 20 → x = 5t − 10.
(x − 10)(t + 3) = xt → 3x − 10t = 30.
Substitute: 15t − 30 − 10t = 30 → t = 12, x = 50. Distance = 50 × 12 = **600 km**. Check: 60 × 10 = 600 ✓; 40 × 15 = 600 ✓.

**Example 48.30 (boat and stream).** A boat goes 30 km upstream and 44 km downstream in 10 hours, and 40 km upstream and 55 km downstream in 13 hours. Find the speed of the boat in still water and the speed of the stream.
Let boat x km/h, stream y km/h. Upstream speed x − y, downstream x + y. With p = 1/(x − y), q = 1/(x + y): 30p + 44q = 10 and 40p + 55q = 13. Multiply the first by 4 and the second by 3: 120p + 176q = 40 and 120p + 165q = 39. Subtract: 11q = 1 → q = 1/11, so x + y = 11; then 30p = 10 − 4 = 6 → p = 1/5, so x − y = 5. Hence **x = 8 km/h, y = 3 km/h**.

**Example 48.31 (geometry).** Two complementary angles differ by 18°. x + y = 90, x − y = 18 → **54° and 36°**.

**Example 48.32 (cyclic quadrilateral).** In cyclic ABCD, ∠A = (2x + 4)°, ∠B = (y + 3)°, ∠C = (2y + 10)°, ∠D = (4x − 5)°.

- Opposite angles of a cyclic quadrilateral sum to 180°: (2x + 4) + (2y + 10) = 180 → x + y = 83
- (y + 3) + (4x − 5) = 180 → 4x + y = 182
- Subtract: 3x = 99 → x = 33, y = 50
- The angles are **70°, 53°, 110°, 127°** (sum 360° ✓)

---

## Common Mistakes
1. Finding x only and forgetting to find y (a solution is an ordered *pair*).
2. Substituting back into the same equation you solved from, instead of checking in both originals.
3. Multiplying only one side (or one term) of an equation by a constant.
4. Sign errors when subtracting equations — adding the opposite avoids this.
5. Concluding "no solution" from 0 = 0 (that is *infinitely many*) or vice versa.
6. Shading the wrong side, or using a solid line for < and >.
7. Using the ratio test with an equation not in the form ax + by + c = 0 (the c must be on the same side as ax + by; the signs of c₁ and c₂ must be treated consistently).
8. Declaring "no solution" when only a₁/a₂ = b₁/b₂ — you must also check that c₁/c₂ is different.
9. In cross-multiplication, mixing up the order of the products, which flips a sign; check the answer in both equations.
10. After substituting u = 1/x, v = 1/y, forgetting to convert back to x and y.

---

## Practice Sets

### Level A — Skills
1. Graph y = x + 1 and y = −2x + 7 and find the solution.
2. Is (3, −1) a solution of 2x + y = 5 and x − 2y = 5?
3. Solve by substitution: y = 3x − 2 and 2x + y = 8.
4. Solve by substitution: x = 5 − 2y and 3x + 4y = 11.
5. Solve by elimination: x + y = 9 and x − y = 3.
6. Solve by elimination: 3x + 4y = 10 and 5x − 4y = 6.
7. Solve by elimination: 2x + 3y = 1 and 3x + 5y = 2.
8. Classify each system as one solution, none or infinitely many: (a) y = 2x + 3, y = 2x − 5 (b) 3x + y = 6, 6x + 2y = 12 (c) y = x, y = −x + 4.
9. Describe the graphs of (a) y ≤ ½x + 1 (b) 2x − 3y > 6 (line type and shaded side).
10. Is (2, −1) a solution of y < x − 1 and y ≥ −2x + 1?

### Level B — Applications
11. A theater sold 120 tickets for $930. Adult tickets cost $8 and child tickets $5. How many of each?
12. A boat goes 18 mph downstream and 12 mph upstream. Find the boat's speed in still water and the speed of the current.
13. How many pounds each of $6/lb and $9/lb nuts make 20 lb of a mix worth $7.50/lb? (Use Example 48.9 as a model and verify.)
14. Plan A costs $30 plus $0.10 per minute; Plan B costs $20 plus $0.20 per minute. When are they equal, and which is cheaper for 60 minutes?
15. A student tutors x hours ($20/h) and works y hours at a café ($12/h), at most 15 hours, wanting at least $240. Which of these are feasible: (10, 4), (8, 5), (12, 3)?
16. Solve the system y = x² and y = x + 2 algebraically. Where does the line meet the parabola?
17. Write a system of two linear equations whose solution is (−2, 5).

### Level C — Challenge
18. For what value of k does y = 2x + 1, y = 2x + k have no solution? Infinitely many?
19. Solve x/2 + y/3 = 4 and x/4 − y/6 = 1.
20. Graph x ≥ 0, y ≥ 0, x + y ≤ 4, x + 2y ≤ 6. Find the vertices of the feasible region and the maximum value of 3x + 2y on it.

### More Practice — Pair of Linear Equations
21. **[A]** Without solving, say whether each pair has one solution, none or infinitely many: (a) 2x + 3y = 9, 4x + 6y = 18 (b) 3x + 2y = 5, 2x − 3y = 7 (c) 2x − y = 4, 4x − 2y = 9.
22. **[A]** Solve graphically x + y = 6 and x − y = 2. Find the area of the triangle formed by the two lines and the x-axis.
23. **[A]** Solve by cross-multiplication: 3x + 2y = 11 and 2x + 3y = 9.
24. **[A]** Solve 2/x + 5/y = 1 and 60/x + 40/y = 19.
25. **[B]** A two-digit number is 4 times the sum of its digits, and adding 18 reverses the digits. Find it.
26. **[B]** Five years ago Nuri was three times as old as Sonu. Ten years from now Nuri will be twice as old as Sonu. Find their ages now.
27. **[B]** A boat goes 12 km upstream and 40 km downstream in 8 hours, and 16 km upstream and 32 km downstream in 8 hours. Find the speed of the boat in still water and of the stream.
28. **[B]** The sum of the numerator and denominator of a fraction is 12. If the denominator is increased by 3, the fraction becomes 1/2. Find the fraction.
29. **[B]** Find k so that 2x + 3y = 7 and (k − 1)x + (k + 2)y = 3k have infinitely many solutions.
30. **[B]** Solve 99x + 101y = 499 and 101x + 99y = 501 by adding and subtracting.
31. **[C]** Solve 6x + 3y = 7xy and 3x + 9y = 11xy.
32. **[C]** Derive the cross-multiplication formulas for a₁x + b₁y + c₁ = 0 and a₂x + b₂y + c₂ = 0 by elimination, and state when they apply.
33. **[C]** In a cyclic quadrilateral ABCD, ∠A = (2x + 4)°, ∠B = (y + 3)°, ∠C = (2y + 10)°, ∠D = (4x − 5)°. Find all four angles.
34. **[C]** Find the values of k for which the pair kx + 3y = k − 3, 12x + ky = k has (i) infinitely many (ii) no (iii) a unique solution. Is k = 0 allowed? Discuss.

---

## Chapter Summary
- A graph is the set of all solutions of its equation; a system's solution is where graphs intersect.
- Three outcomes: one solution (different slopes), none (parallel), infinitely many (same line).
- Substitution when a variable is isolated; elimination when equations are in standard form; scale equations first if needed.
- Always check in *both* original equations and answer in context.
- Inequality graph: dashed (<, >) or solid (≤, ≥) boundary, test a point, shade.
- A system of inequalities is the overlap of half-planes; its corner points come from solving pairs of boundary equations.
- Ratio test for a₁x + b₁y + c₁ = 0, a₂x + b₂y + c₂ = 0: a₁/a₂ ≠ b₁/b₂ → one solution; a₁/a₂ = b₁/b₂ ≠ c₁/c₂ → none (parallel); all three equal → infinitely many (coincident).
- Cross-multiplication: x/(b₁c₂ − b₂c₁) = y/(c₁a₂ − c₂a₁) = 1/(a₁b₂ − a₂b₁).
- Equations in 1/x and 1/y (or 1/(x + y), 1/(x − y)) become linear after substitution.
- Word problems: define two unknowns, one equation per sentence, check in the words.

---

## Answer Key
1. x + 1 = −2x + 7 → x = 2, y = 3 → (2, 3).
2. 2(3) + (−1) = 5 ✓ and 3 − 2(−1) = 5 ✓ → yes.
3. 2x + 3x − 2 = 8 → x = 2, y = 4 → (2, 4).
4. 3(5 − 2y) + 4y = 11 → 15 − 2y = 11 → y = 2, x = 1 → (1, 2).
5. Add: 2x = 12 → x = 6, y = 3 → (6, 3).
6. Add: 8x = 16 → x = 2, y = 1 → (2, 1).
7. Multiply by 3 and 2: 6x + 9y = 3 and 6x + 10y = 4; subtract: y = 1, x = −1 → (−1, 1).
8. (a) none (parallel) (b) infinitely many (second is twice the first) (c) one solution, (2, 2).
9. (a) solid boundary, shade below the line (b) dashed boundary y = (2/3)x − 2, shade below the line.
10. −1 < 1 ✓ and −1 ≥ −3 ✓ → yes.
11. a + c = 120, 8a + 5c = 930 → 3a = 330 → 110 adult, 10 child.
12. b + c = 18, b − c = 12 → boat 15 mph, current 3 mph.
13. x + y = 20, 6x + 9y = 150 → 10 lb each. Check: 60 + 90 = 150 ✓.
14. 30 + 0.1m = 20 + 0.2m → m = 100 min (both $40). At 60 min: A = $36, B = $32 → B is cheaper.
15. (10, 4) feasible ($248); (8, 5) not ($220 < $240); (12, 3): 15 ≤ 15 ✓ and 240 + 36 = 276 ≥ 240 ✓ → feasible.
16. x² − x − 2 = 0 → x = 2 or −1 → (2, 4) and (−1, 1).
17. For example x + y = 3 and x − y = −7. (Any pair of independent lines through (−2, 5) works.)
18. No solution if k ≠ 1; infinitely many if k = 1.
19. Multiply by 6 and 12: 3x + 2y = 24 and 3x − 2y = 12; add: 6x = 36 → x = 6, y = 3. Check: 3 + 1 = 4 ✓, 1.5 − 0.5 = 1 ✓.
20. Vertices (0, 0), (4, 0), (2, 2), (0, 3). Values of 3x + 2y: 0, 12, 10, 6 → maximum **12** at (4, 0).
21. (a) 2/4 = 3/6 = 9/18: infinitely many. (b) 3/2 ≠ 2/(−3): one solution. (c) 2/4 = (−1)/(−2) = 1/2 but (−4)/(−9) = 4/9 ≠ 1/2: none.
22. x + y = 6 and x − y = 2 meet at (4, 2). Meeting the x-axis at (6, 0) and (2, 0): base 4, height 2 → area 4.
23. a₁b₂ − a₂b₁ = 9 − 4 = 5; x = (2(−9) − 3(−11))/5 = 3; y = ((−11)(2) − (−9)(3))/5 = 1. (3, 1).
24. u = 1/x, v = 1/y: 2u + 5v = 1, 60u + 40v = 19
   - Then u = (1 − 5v)/2 → 30 − 150v + 40v = 19 → v = 1/10, u = 1/4
   - x = 4, y = 10
   - Check: 1/2 + 1/2 = 1 ✓; 15 + 4 = 19 ✓.
25. 10t + u = 4(t + u) → 2t = u; 10u + t = 10t + u + 18 → u − t = 2 → t = 2, u = 4. The number is 24 (4 × 6 = 24 ✓; 42 = 24 + 18 ✓).
26. n − 5 = 3(s − 5) → n = 3s − 10; n + 10 = 2(s + 10) → n = 2s + 10. So s = 20, n = 50. Check: 45 = 3 × 15 ✓; 60 = 2 × 30 ✓.
27. p = 1/(x − y), q = 1/(x + y): 12p + 40q = 8, 16p + 32q = 8
   - ×4 and ×3: 48p + 160q = 32, 48p + 96q = 24 → q = 1/8, x + y = 8
   - 12p = 8 − 5 = 3 → p = 1/4, x − y = 4
   - Boat 6 km/h, stream 2 km/h.
28. x + y = 12, 2x = y + 3 → 3x = 15 → x = 5, y = 7: fraction 5/7 (5/10 = 1/2 ✓).
29. 2/(k − 1) = 3/(k + 2) → k = 7; check 7/(3k) = 7/21 = 1/3 = 2/6 = 3/9 ✓.
30. Add: 200(x + y) = 1000 → x + y = 5. Subtract (second − first): 2x − 2y = 2 → x − y = 1. x = 3, y = 2. Check: 297 + 202 = 499 ✓; 303 + 198 = 501 ✓.
31. u = 1/x, v = 1/y: 3u + 6v = 7, 9u + 3v = 11 → u = 1, v = 2/3: x = 1, y = 3/2 (also the trivial solution x = y = 0).
32. Multiply eq. 1 by b₂ and eq. 2 by b₁ and subtract: (a₁b₂ − a₂b₁)x + (c₁b₂ − c₂b₁) = 0 → x = (b₁c₂ − b₂c₁)/(a₁b₂ − a₂b₁). Multiply eq. 1 by a₂ and eq. 2 by a₁ and subtract: (b₁a₂ − b₂a₁)y + (c₁a₂ − c₂a₁) = 0 → y = (c₁a₂ − c₂a₁)/(a₁b₂ − a₂b₁). Valid when a₁b₂ − a₂b₁ ≠ 0, i.e. a₁/a₂ ≠ b₁/b₂.
33. x + y = 83 and 4x + y = 182 → x = 33, y = 50. ∠A = 70°, ∠B = 53°, ∠C = 110°, ∠D = 127°.
34. Infinitely many: k = 6; none: k = −6; unique: k ≠ ±6. For k = 0 the pair is 3y = −3, 12x = 0 → (0, −1): a unique solution (the ratio test needs nonzero a₂, b₂, c₂ — handle k = 0 directly).
