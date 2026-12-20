# Chapter 97 — Linear Programming
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Recognise a linear programming problem (LPP) and name its objective function, constraints, decision variables and non-negativity restrictions.
- Translate a word problem (manufacturing, diet, transport, mixing) into an LPP.
- Graph a system of linear inequalities in two variables and identify the feasible region, corner points and whether it is bounded.
- State and use the **corner point theorem** to find a maximum or minimum.
- Handle unbounded regions, infeasible problems and problems with multiple optimal solutions.
- Interpret the answer in context and check it against all the constraints.

## Vocabulary
**linear programming problem (LPP)**, **objective function**, **decision variables**, **constraints**, **non-negativity restrictions**, **feasible region**, **feasible solution**, **infeasible**, **optimal solution**, **corner point (vertex)**, **bounded region**, **unbounded region**, **optimisation**.

**Notation.** The objective function is written Z = ax + by. Constraints are linear inequalities such as 2x + y ≤ 10. Points are written (x, y).

---

## 97.1 What Is Linear Programming?
Businesses, hospitals and farms constantly have to decide *how much* of each of several things to do, when resources are limited: machine hours, money, ingredients, truck capacity. **Linear programming** is the mathematics of choosing the best plan when both the quantity to be optimised and every restriction are **linear** (no squares, no products xy).

An **LPP** has:
1. **Decision variables** x, y, … (the quantities we choose).
2. An **objective function** Z = ax + by to **maximise** (profit, output) or **minimise** (cost, time).
3. **Constraints**: linear inequalities from the limits on resources or requirements.
4. **Non-negativity**: x ≥ 0, y ≥ 0 (you cannot make −3 chairs).

The set of all points satisfying every constraint is the **feasible region**. A point that satisfies all constraints is a **feasible solution**; a feasible solution that gives the best Z is an **optimal solution**.

---

## 97.2 The Graphical Method (Two Variables)
**Steps.**
1. Define the variables and write the objective function and constraints.
2. For each inequality, draw its **boundary line** (solid for ≤ or ≥) and shade the correct side. Test (0,0) when the line does not pass through it.
3. Find the **feasible region**, the intersection of all the half-planes.
4. Find the **corner points** (vertices) by solving pairs of boundary equations, keeping only those that satisfy all constraints.
5. Evaluate Z at each corner point; compare.
6. State the answer in context.

### The corner point theorem
> **Theorem.** Let R be the feasible region of an LPP and Z = ax + by the objective function.
> 1. If R is **bounded**, then Z has both a maximum and a minimum value, and each occurs at a corner point of R.
> 2. If R is **unbounded**, then a maximum or minimum, *if it exists*, occurs at a corner point.
> 3. If two corner points give the same optimal value, then every point on the line segment joining them is also optimal.

*Why it works.* The level lines ax + by = k are parallel. Slide such a line across R: the last (or first) point of R it touches is a corner, or an entire edge if the line is parallel to that edge.

### Example 97.1 (a maximisation)
A workshop makes toy cars (x per day) and toy trucks (y per day). A car gives a profit of ₹3 and a truck ₹2. Machine A allows 2x + y ≤ 10 (hours) and machine B allows x + 2y ≤ 8. Maximise the profit.

**Formulation.** Maximise Z = 3x + 2y subject to 2x + y ≤ 10, x + 2y ≤ 8, x ≥ 0, y ≥ 0.

![Maximise Z = 3x + 2y](assets/ch097-lp-max.svg)

*Corner points.* O(0,0). 2x + y = 10 meets y = 0 at (5, 0). x + 2y = 8 meets x = 0 at (0, 4). The two lines meet where 2x + y = 10 and x + 2y = 8; subtracting twice the second from the first: (2x + y) − 2(x + 2y) = 10 − 16, so −3y = −6, y = 2, x = 4: (4, 2).

| Corner | Z = 3x + 2y |
|---|---|
| (0, 0) | 0 |
| (5, 0) | 15 |
| (4, 2) | **16** |
| (0, 4) | 8 |

**Answer.** Maximum profit **₹16** by making 4 cars and 2 trucks. Check: 2·4 + 2 = 10 ≤ 10 ✓, 4 + 2·2 = 8 ≤ 8 ✓.

---

## 97.3 Unbounded Feasible Regions
When the feasible region extends forever, Z may or may not attain the extreme you want.

**Rule for unbounded regions.** To find the minimum (or maximum) of Z:
1. Find the corner points and the least (greatest) value *m* of Z among them.
2. Draw the open half-plane Z < m (for a minimum) or Z > m (for a maximum).
3. If this half-plane has **no point in common** with the feasible region, then m **is** the minimum (maximum). Otherwise Z has **no** minimum (maximum).

### Example 97.2 (a diet-type minimisation)
Food P costs ₹3 per unit and food Q costs ₹2 per unit. A unit of P has 2 units of vitamin A and 1 of vitamin C; a unit of Q has 1 unit of vitamin A and 2 of vitamin C. The diet must have at least 8 units of each vitamin. Minimise the cost.

**Formulation.** Minimise Z = 3x + 2y subject to 2x + y ≥ 8, x + 2y ≥ 8, x, y ≥ 0.

![Minimise Z = 3x + 2y, unbounded region](assets/ch097-lp-min.svg)

*Corner points.* The region lies above both lines and is unbounded. Corners: (0, 8) (where 2x + y = 8 meets x = 0), (8, 0) (where x + 2y = 8 meets y = 0), and the intersection of 2x + y = 8 and x + 2y = 8: x = y = 8/3.

| Corner | Z = 3x + 2y |
|---|---|
| (0, 8) | 16 |
| (8/3, 8/3) | **40/3 ≈ 13.33** |
| (8, 0) | 24 |

Test the half-plane 3x + 2y < 40/3. Write 3x + 2y = (4/3)(2x + y) + (1/3)(x + 2y). Every feasible point has 2x + y ≥ 8 and x + 2y ≥ 8, so 3x + 2y ≥ (4/3)(8) + (1/3)(8) = 40/3. Hence the half-plane Z < 40/3 contains no feasible point, and **the minimum is ₹40/3 at (8/3, 8/3)**: about 2.67 units of each food, at a cost of ₹13.33.

*Maximum.* Z can be made as large as we like (take x large), so **there is no maximum**.

---

## 97.4 Infeasible Problems and Multiple Optima
### No feasible region
If the constraints contradict each other, the feasible region is empty and the problem is **infeasible**.

**Example 97.3.** Maximise Z = x + y subject to x + y ≤ 4, x ≥ 3, y ≥ 3.
*Solution.* From x ≥ 3 and y ≥ 3, x + y ≥ 6, contradicting x + y ≤ 4.

![Infeasible problem](assets/ch097-lp-infeasible.svg)

There is **no feasible solution**; the LPP has no answer.

### Multiple optimal solutions
**Example 97.4.** Maximise Z = x + 2y subject to x + 2y ≤ 10, x + y ≤ 8, x, y ≥ 0.

![Multiple optimal solutions](assets/ch097-lp-multi.svg)

*Corners.* (0,0), (8,0), (0,5), and the intersection of x + y = 8 and x + 2y = 10: y = 2, x = 6, giving (6, 2).

| Corner | Z = x + 2y |
|---|---|
| (0, 0) | 0 |
| (8, 0) | 8 |
| (6, 2) | 10 |
| (0, 5) | 10 |

Two corners give the maximum 10. The objective line x + 2y = 10 is the same line as the constraint x + 2y = 10, so **every point on the segment from (6, 2) to (0, 5) is optimal**, with Z = 10. For example (3, 3.5) gives 3 + 7 = 10, and (3, 3.5) satisfies x + y = 6.5 ≤ 8 ✓.

---

## 97.5 Formulating Problems
A good routine is:
1. **Read** and underline the quantities to be chosen.
2. **Define** the variables.
3. **Tabulate** the data (rows = resources, columns = products).
4. **Write** the objective and one inequality per resource/requirement.
5. **Add** x ≥ 0, y ≥ 0.

### Manufacturing: product mix
**Example 97.5.** A bakery makes cake A (200 g flour, 25 g fat) and cake B (100 g flour, 50 g fat). It has 5 kg of flour and 1 kg of fat. Maximise the number of cakes.
*Formulation.* x cakes A, y cakes B. Maximise Z = x + y subject to 200x + 100y ≤ 5000 (2x + y ≤ 50), 25x + 50y ≤ 1000 (x + 2y ≤ 40), x, y ≥ 0.
*Corners.* (0,0), (25,0), (0,20), and the intersection of 2x + y = 50, x + 2y = 40: x = 20, y = 10. Z = 0, 25, 20, **30**.
*Answer.* 20 cakes of A and 10 of B: **30 cakes**. Check: flour 4000 + 1000 = 5000 ✓; fat 500 + 500 = 1000 ✓.

### Diet: minimum cost
**Example 97.6.** A diet mixes grain (₹60 per kg: 2 units protein, 3 units vitamins) and pulses (₹80 per kg: 4 units protein, 1 unit vitamins). It needs at least 8 units of protein and 6 of vitamins. Minimise the cost.
*Formulation.* x kg grain, y kg pulses. Minimise Z = 60x + 80y subject to 2x + 4y ≥ 8, 3x + y ≥ 6, x, y ≥ 0.
*Corners.* (0, 6), (4, 0), and the intersection of 2x + 4y = 8, 3x + y = 6: y = 6 − 3x, so 2x + 24 − 12x = 8, x = 8/5, y = 6/5.
Z = 480, 240, **192** at (0,6), (4,0), (8/5, 6/5).
The region is unbounded, so check Z < 192: 60x + 80y = 18(2x + 4y) + 8(3x + y) ≥ 18·8 + 8·6 = 192 for every feasible point, so the half-plane Z < 192 misses the region. **Minimum cost ₹192** with 1.6 kg of grain and 1.2 kg of pulses.

### Transportation
**Example 97.7.** Two warehouses A (stock 100 units) and B (stock 60 units) supply three shops D₁, D₂, D₃ needing 50, 70 and 40 units. The cost per unit (₹):

| | D₁ | D₂ | D₃ |
|---|---|---|---|
| from A | 7 | 4 | 3 |
| from B | 4 | 2 | 5 |

Minimise the total transport cost.

![Transport network](assets/ch097-lp-network.svg)

*Formulation.* Let x = units A → D₁ and y = units A → D₂. Because A has 100 units, A → D₃ = 100 − x − y. B must supply the rest of each shop: B → D₁ = 50 − x, B → D₂ = 70 − y, B → D₃ = 40 − (100 − x − y) = x + y − 60. Every amount must be ≥ 0:

x ≥ 0, y ≥ 0, x ≤ 50, y ≤ 70, x + y ≤ 100, x + y ≥ 60.

Cost = 7x + 4y + 3(100 − x − y) + 4(50 − x) + 2(70 − y) + 5(x + y − 60) = **340 + 5x + 4y**. (Check the constant: 300 + 200 + 140 − 300 = 340; coefficient of x: 7 − 3 − 4 + 5 = 5; of y: 4 − 3 − 2 + 5 = 4.)

![Feasible region for the transport problem](assets/ch097-lp-transport.svg)

| Corner (x, y) | Cost = 340 + 5x + 4y |
|---|---|
| (0, 60) | 580 |
| (0, 70) | 620 |
| (30, 70) | 770 |
| (50, 50) | 790 |
| (50, 10) | 630 |

The region is bounded, so the minimum is **₹580** at (0, 60): A → D₁ = 0, A → D₂ = 60, A → D₃ = 40, B → D₁ = 50, B → D₂ = 10, B → D₃ = 0. Check supply: A sends 100 ✓, B sends 60 ✓; demand: D₁ 50 ✓, D₂ 70 ✓, D₃ 40 ✓.

### Reading the graph
A **steeper** or **flatter** objective line can move the optimum to a different corner. If the profit ratio in Example 97.1 changes to Z = ax + 2y, the optimum is (5, 0) when a is large (a ≥ 4), (4, 2) when 1 ≤ a ≤ 4, and (0, 4) when a ≤ 1.

---

## Common Mistakes
1. **Forgetting x ≥ 0, y ≥ 0.** The feasible region is then wrong.
2. **Shading the wrong side** of a line. Test a point such as (0, 0) whenever it does not lie on the line.
3. **Including corners that violate a constraint.** Every corner must satisfy all the inequalities.
4. **Skipping corners** or evaluating Z at non-corner points.
5. **Assuming an optimum exists** in an unbounded region. Do the Z < m (or Z > m) check.
6. **Reporting Z without the plan.** State the values of x and y.
7. **Mixing units**, for example kg with grams.
8. **Mixing up ≤ and ≥**: resources give ≤ (limits); requirements give ≥ (minimums).
9. **Treating "no corner optimum" as "no solution"**. Multiple optima still gives an answer.

---

## Practice Sets

### Level A — Skills
1. Maximise Z = 4x + y subject to x + y ≤ 50, 3x + y ≤ 90, x, y ≥ 0.
2. Minimise and maximise Z = −3x + 4y subject to x + 2y ≤ 8, 3x + 2y ≤ 12, x, y ≥ 0.
3. Maximise Z = 3x + 2y subject to 2x + y ≤ 10, x + 2y ≤ 8, x, y ≥ 0 (Example 97.1) and list all corners.
4. Maximise Z = x + 2y subject to x + 2y ≤ 10, x + y ≤ 8, x, y ≥ 0. Is the optimum unique?
5. Show that there is no feasible solution of: maximise x + y subject to x + y ≤ 4, x ≥ 3, y ≥ 3.
6. Draw the feasible region x + y ≤ 5, x + 3y ≤ 9, x, y ≥ 0 and find its corners.
7. Maximise Z = 10x + 6y over the region of Problem 6.
8. Maximise Z = x + 2y subject to x + y ≥ 4, x, y ≥ 0. Does a maximum exist?
9. Minimise Z = x + y subject to x + y ≥ 4, x, y ≥ 0.
10. Write the constraints for a factory in which product X needs 3 h of machine time and product Y needs 2 h, with 60 h available.

### Level B — Applications
11. A bakery makes cake A (200 g flour, 25 g fat) and cake B (100 g flour, 50 g fat) from 5 kg flour and 1 kg fat. Maximise the number of cakes.
12. A diet needs at least 8 units of protein and 6 of vitamins. Grain (₹60/kg) gives 2 protein and 3 vitamins per kg; pulses (₹80/kg) give 4 protein and 1 vitamin per kg. Minimise the cost.
13. Minimise Z = 3x + 2y subject to 2x + y ≥ 8, x + 2y ≥ 8, x, y ≥ 0 and say whether a maximum exists.
14. A carpenter makes tables (profit ₹30) and chairs (profit ₹20). A table needs 3 h of carving and 1 h of finishing; a chair needs 2 h of carving and 2 h of finishing. Carving is limited to 60 h and finishing to 40 h. Maximise the profit.
15. Minimise Z = x + 2y subject to 2x + y ≥ 3, x + 2y ≥ 6, x, y ≥ 0. Where is the minimum attained?
16. Maximise Z = 5x + 10y subject to x + 2y ≤ 120, x + y ≥ 60, x − 2y ≥ 0, x, y ≥ 0. Find the maximum and minimum.
17. Warehouses A and B (stock 100 and 60) supply shops needing 50, 70, 40 units with the costs of Example 97.7. Find the cost of sending A → D₁ = 20, A → D₂ = 50, A → D₃ = 30, B → D₁ = 30, B → D₂ = 20, B → D₃ = 10 and compare it with the minimum cost.
18. Maximise Z = 10x + 6y subject to x + y ≤ 5, x + 3y ≤ 9, x, y ≥ 0 (Problems 6–7), and interpret in context if x and y are numbers of items.
19. A manufacturer sells product I (profit ₹7) and product II (profit ₹5). The total number made is at most 10 and product I is at most 8. Maximise the profit.
20. State, with reasons, whether each is a valid LPP: (a) maximise xy; (b) minimise 2x + 3y subject to x² + y ≤ 4; (c) maximise x + y subject to x + y ≤ 10.

### Level C — Challenge / HOTS
21. In Example 97.1 let the profit be Z = ax + 2y. For which values of a is the optimum at (5, 0), at (4, 2), and at (0, 4)?
22. Prove that if a maximum of Z = ax + by over a bounded feasible region occurs at two corners, it occurs on the whole segment joining them.
23. Create an LPP whose feasible region is a single point.
24. Show that for the diet problem Minimise Z = 3x + 2y with 2x + y ≥ 8, x + 2y ≥ 8 the half-plane 3x + 2y < 40/3 misses the feasible region (as in §108.3).
25. In the transport problem, explain why the ten shipping amounts reduce to two free variables.
26. Find the minimum cost in Example 97.7 if the cost from A to D₃ rises from ₹3 to ₹8.
27. A feasible region is the triangle with corners (0,0), (4,0), (0,3). For which objective functions Z = ax + by with a, b > 0 is the optimum at (4,0)?
28. Explain why an LPP with a bounded feasible region always has a solution while one with an unbounded region may not.
29. Show by example that the optimum of an LPP can occur at a non-integer point even when x and y must really be whole numbers, and say how you would handle this.
30. Design and solve a two-variable LPP from a context of your choice and present the table and the graph.

---

## Chapter Summary
- An LPP has linear objective function, linear constraints and x, y ≥ 0.
- The feasible region is the intersection of the half-planes; its corners are found by solving pairs of boundary lines.
- **Corner point theorem:** an optimum, if it exists, is at a corner; if two corners tie, the whole edge between them is optimal.
- Bounded region: both max and min exist. Unbounded: use the Z < m or Z > m half-plane test.
- Empty region: infeasible (no solution).
- Formulate with variables, a data table, an objective and inequalities; always give the plan and check the constraints.

---

## Answer Key
1. Corners (0,0), (30,0), (20,30), (0,50): Z = 0, 120, 110, 50. Maximum **120** at (30, 0).
2. Corners (0,0), (4,0), (2,3), (0,4): Z = 0, −12, 6, 16. Minimum **−12** at (4, 0); maximum **16** at (0, 4).
3. Corners (0,0), (5,0), (4,2), (0,4); Z = 0, 15, 16, 8; maximum 16 at (4, 2).
4. Maximum 10 on the whole segment from (6, 2) to (0, 5). Not unique.
5. x ≥ 3 and y ≥ 3 give x + y ≥ 6, contradicting x + y ≤ 4.
6. Corners (0,0), (5,0), (3,2), (0,3). [(3,2): x + y = 5 and x + 3y = 9 give y = 2, x = 3.]
7. Z = 0, 50, 42, 18. Maximum **50** at (5, 0).
8. No: the region is unbounded and Z grows without bound along it, so there is no maximum.
9. Minimum **4**, attained at every point of the segment x + y = 4 in the first quadrant, with corners (4, 0) and (0, 4).
10. 3x + 2y ≤ 60, x ≥ 0, y ≥ 0.
11. 20 of A and 10 of B; 30 cakes.
12. 1.6 kg grain and 1.2 kg pulses; minimum cost ₹192.
13. Minimum 40/3 at (8/3, 8/3); no maximum.
14. Constraints 3x + 2y ≤ 60, x + 2y ≤ 40. Corners (0,0), (20,0), (10,15), (0,20): profits 0, 600, 600, 400. Maximum **₹600**, at both (20, 0) and (10, 15), and at every point between them.
15. Minimum **6**, attained along the whole segment x + 2y = 6 from (0, 3) to (6, 0).
16. Corners (60,0), (120,0), (60,30), (40,20): Z = 300, 600, 600, 400. Maximum **600** (at (120, 0), (60, 30) and every point between); minimum **300** at (60, 0).
17. Cost = 7·20 + 4·50 + 3·30 + 4·30 + 2·20 + 5·10 = 140 + 200 + 90 + 120 + 40 + 50 = ₹640, which is ₹60 more than the minimum ₹580. (Check against 340 + 5x + 4y with x = 20, y = 50: 340 + 100 + 200 = 640 ✓.)
18. Maximum **50** at (5, 0): make 5 of the first item and none of the second.
19. Corners (0,0), (8,0), (8,2), (0,10): Z = 0, 56, 66, 50. Maximum **₹66** with 8 of I and 2 of II.
20. (a) Not an LPP, since xy is not linear. (b) Not an LPP, since x² is not linear. (c) Valid, with the linear objective x + y and a linear constraint; it has many optimal points along x + y = 10.
21. a ≥ 4: (5, 0); 1 ≤ a ≤ 4: (4, 2); a ≤ 1: (0, 4). (Ties at a = 4 and a = 1.) Derivation: Z = 5a, 4a + 4, 8 at (5,0), (4,2), (0,4); 5a ≥ 4a + 4 when a ≥ 4, and 4a + 4 ≥ 8 when a ≥ 1.
22. If Z(P) = Z(Q) = M is the maximum, then for the point (1 − t)P + tQ with 0 ≤ t ≤ 1, Z = (1 − t)M + tM = M by linearity, and the point is feasible because the region is convex.
23. For example x + y ≤ 2, x + y ≥ 2, x − y ≤ 0, x − y ≥ 0 gives only (1, 1).
24. See §108.3: for any point of the region, 3x + 2y ≥ 40/3, so there is no feasible point with Z < 40/3.
25. There are 6 shipping amounts. The 5 requirements (supply of A, supply of B, three demands) contain one redundancy, because total supply = total demand = 160, so only 4 are independent. That leaves 6 − 4 = 2 free variables, which we chose as x and y.
26. A → D₃ costs 8: cost = 7x + 4y + 8(100 − x − y) + 4(50 − x) + 2(70 − y) + 5(x + y − 60) = (800 + 200 + 140 − 300) + (7 − 8 − 4 + 5)x + (4 − 8 − 2 + 5)y = 840 + 0x − y. Over the corners (0,60), (0,70), (30,70), (50,50), (50,10): 780, 770, 770, 790, 830. Minimum **₹770** (at (0,70) and (30,70) and everywhere between).
27. Z(4,0) = 4a and Z(0,3) = 3b, and (0,0) gives 0. The optimum is at (4, 0) when 4a ≥ 3b, i.e. a/b ≥ 3/4 (a tie, with the whole edge optimal, at a/b = 3/4).
28. A bounded region contains all its boundary and a continuous function on it attains its extremes; an unbounded region can let Z grow or shrink forever.
29. For example, maximise x + y subject to 2x + 2y ≤ 5: the optimum is any point of the line with x + y = 2.5. If whole numbers are needed, check nearby integer points inside the region (integer programming) rather than rounding blindly.
30. Open-ended: a full solution lists the variables, a data table, the objective and constraints, a labelled graph with corners, and a table of Z at the corners.
