# Chapter 33 — Systems of Linear Equations
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Explain why the solution of a system is the intersection of two lines.
- Solve a system of two linear equations by graphing, substitution and elimination.
- Recognize systems with one solution, no solution, or infinitely many solutions.
- Check whether an ordered pair is a solution.
- Model real-world problems with systems and interpret the solution.

## Vocabulary
**system of equations**, **solution of a system**, **ordered pair**, **intersection**, **substitution**, **elimination**, **consistent**, **inconsistent**, **parallel lines**, **coincident lines**, **coefficient**.

---

## 33.1 What a System Is (8.EE.C.8a)
A **system of linear equations** is two (or more) linear equations in the same variables. A **solution** is an ordered pair (x, y) that makes **both** equations true.

Each equation graphs as a line; every point on a line is a solution of *its* equation. A point on **both** lines solves both equations. So the solution of the system is the **intersection point**.

**Example 33.1 (checking a solution).** Is (2, −1) a solution of x + 2y = 0 and 3x − y = 7?
- Equation 1: 2 + 2(−1) = 0 ✓.
- Equation 2: 3(2) − (−1) = 7 ✓.
- Yes, (2, −1) is a solution of the system. (If it fails even one equation, it is not a solution.)

### Solving by graphing
**Example 33.2.** Solve y = x + 1 and y = −x + 5 by graphing.
Graph both lines. They cross at **(2, 3)**. Check: 3 = 2 + 1 ✓ and 3 = −2 + 5 ✓.

![Two lines crossing: one solution](assets/ch033-one-solution.svg)

Graphing is great for seeing the picture but can be inaccurate if the intersection does not fall on grid lines. Algebra gives exact answers.

---

## 33.2 Three Possible Outcomes
Two lines in a plane can meet in exactly one point, never meet, or be the same line.

| Situation | Slopes / intercepts | Solutions | Name |
|---|---|---|---|
| Lines cross | different slopes | **one** | consistent |
| Parallel lines | same slope, different intercepts | **none** | inconsistent |
| Same line | same slope, same intercept | **infinitely many** | coincident |

**Example 33.3 (parallel).** y = 2x + 1 and y = 2x − 2: both have slope 2 but different y-intercepts.

- They never meet → **no solution**.
- Algebraically: 2x + 1 = 2x − 2 gives 1 = −2, false.

![Parallel lines: no solution](assets/ch033-no-solution.svg)

**Example 33.4 (same line).** y = x + 1 and 2y = 2x + 2. Dividing the second by 2 gives y = x + 1, so the equations describe the **same line** → **infinitely many solutions** (every point on the line).

![Same line: infinitely many solutions](assets/ch033-infinite.svg)

**Quick test:** rewrite both in y = mx + b form and compare m and b.

---

## 33.3 Solving Algebraically (8.EE.C.8b)

![Elimination and substitution](assets/ch033-methods.svg)

### Substitution
Use when one variable is already isolated or easy to isolate.
1. Solve one equation for a variable.
2. Substitute that expression into the other equation.
3. Solve for the remaining variable, then back-substitute.
4. Check in both equations.

**Example 33.5.** Solve y = 2x − 3 and 3x + y = 12.
Substitute: 3x + (2x − 3) = 12 → 5x − 3 = 12 → 5x = 15 → x = 3. Then y = 2(3) − 3 = 3. **(3, 3)**. Check: 9 + 3 = 12 ✓.

**Example 33.6.** Solve x = 2y + 1 and 3x − 4y = 7.
3(2y + 1) − 4y = 7 → 6y + 3 − 4y = 7 → 2y = 4 → y = 2, x = 2(2) + 1 = 5. **(5, 2)**. Check: 15 − 8 = 7 ✓.

### Elimination (addition method)
**Why it works:** adding equal quantities to both sides of an equation keeps it true, so you may add (or subtract) two equations. Choose to eliminate a variable whose coefficients are opposites.

**Example 33.7.** Solve 2x + y = 11 and x − y = 1.
Add: 3x = 12 → x = 4. Then 4 − y = 1 → y = 3. **(4, 3)**. Check: 8 + 3 = 11 ✓.

**Example 33.8 (multiply first).** Solve x + 3y = 7 and 2x + 5y = 12.
Multiply the first equation by 2: 2x + 6y = 14. Subtract the second: y = 2. Then x + 6 = 7 → x = 1. **(1, 2)**. Check: 2 + 10 = 12 ✓.

**Example 33.9 (multiply both).** Solve 3x + 2y = 12 and 5x − 3y = 1.
Multiply the first by 3 and the second by 2: 9x + 6y = 36 and 10x − 6y = 2. Add: 19x = 38 → x = 2. Then 6 + 2y = 12 → y = 3. **(2, 3)**. Check: 10 − 9 = 1 ✓.

**What happens with special systems?** If the variables vanish:
- You get a **false** statement (0 = 5) → **no solution**.
- You get a **true** statement (0 = 0) → **infinitely many solutions**.

**Choosing a method:** graphing for a picture; substitution when a variable is isolated; elimination when both equations are in standard form Ax + By = C.

---

## 33.4 Systems in the Real World (8.EE.C.8c)
**Example 33.10 (tickets).** Adult tickets cost $8 and child tickets $5. 120 tickets sold for $780. Let a = adults, c = children.
a + c = 120 and 8a + 5c = 780.
Substitute c = 120 − a: 8a + 5(120 − a) = 780 → 3a + 600 = 780 → a = 60, c = 60.
**60 adult and 60 child tickets.** Check: 480 + 300 = 780 ✓.

**Example 33.11 (two gyms).** Gym A: $15 + $5 per visit.

- Gym B: $9 + $7 per visit.
- Solve 15 + 5v = 9 + 7v → 6 = 2v → v = 3; both cost $30 after 3 visits.
- The graph shows Gym B is cheaper for fewer than 3 visits and Gym A for more.

![Two gyms: break-even point](assets/ch033-gyms.svg)

**Example 33.12 (boat and current).** A boat goes 24 km/h downstream and 16 km/h upstream.

- Let b = boat speed, c = current: b + c = 24, b − c = 16.
- Add: 2b = 40 → b = 20, c = 4. **Boat 20 km/h, current 4 km/h.**

**Example 33.13 (coins).** 25 coins, all dimes and quarters, worth $4.30. d + q = 25; 10d + 25q = 430. Then 10(25 − q) + 25q = 430 → 15q = 180 → q = 12, d = 13.

---

## 33.5 One Equation in Two Variables and the Ratio Test
A linear equation in two variables, ax + by + c = 0 (a, b not both 0), has **infinitely many solutions**: each choice of x fixes a y. For x + 2y = 6: (0, 3), (2, 2), (4, 1), (6, 0), (−2, 4) all work, and plotting them gives a straight line.

**Standard pair.** a₁x + b₁y + c₁ = 0 and a₂x + b₂y + c₂ = 0. Compare coefficient ratios:

![Ratio test for a pair of linear equations](assets/ch033-ratio-test.svg)

| Ratios | Lines | Solutions |
|---|---|---|
| a₁/a₂ ≠ b₁/b₂ | intersect | exactly one (consistent) |
| a₁/a₂ = b₁/b₂ ≠ c₁/c₂ | parallel | none (inconsistent) |
| a₁/a₂ = b₁/b₂ = c₁/c₂ | coincide | infinitely many (consistent) |

**Example 33.8.** For kx + 3y = k − 3 and 12x + ky = k: infinitely many solutions need k/12 = 3/k = (k − 3)/k. From k² = 36, k = ±6. k = 6 gives 1/2 = 1/2 = 3/6 ✓ infinitely many. k = −6 gives −1/2 = −1/2 but (k − 3)/k = 3/2 ≠ −1/2, so **no solution**. Hence k = 6 (infinite) and k = −6 (none).

### Cross-multiplication method
For the pair above with a₁b₂ − a₂b₁ ≠ 0:

x/(b₁c₂ − b₂c₁) = y/(c₁a₂ − c₂a₁) = 1/(a₁b₂ − a₂b₁).

**Example 33.9.** 3x + 2y − 12 = 0 and 5x − 3y − 1 = 0. Here a₁ = 3, b₁ = 2, c₁ = −12, a₂ = 5, b₂ = −3, c₂ = −1. Then b₁c₂ − b₂c₁ = −2 − 36 = −38; c₁a₂ − c₂a₁ = −60 + 3 = −57; a₁b₂ − a₂b₁ = −9 − 10 = −19. So x = −38/−19 = 2 and y = −57/−19 = 3. **(2, 3)**; check 6 + 6 = 12 ✓, 10 − 9 = 1 ✓.

### Equations reducible to a linear pair
If the variables sit in denominators, substitute u = 1/x, v = 1/y.

**Example 33.10.** 2/x + 3/y = 13 and 5/x − 4/y = −2. Then 2u + 3v = 13 and 5u − 4v = −2. Multiply the first by 4 and the second by 3: 8u + 12v = 52, 15u − 12v = −6. Add: 23u = 46, u = 2. Then 3v = 9, v = 3. So **x = 1/2, y = 1/3**.

---

## 33.6 More Word Problems
**Example 33.11 (digits).** The digits of a two-digit number sum to 9, and the number is 9 more than the number with digits reversed. With tens digit x and units digit y: x + y = 9 and (10x + y) − (10y + x) = 9 → x − y = 1. Add: 2x = 10, x = 5, y = 4. The number is **54**.

**Example 33.12 (fractions).** Adding 1 to the numerator of a fraction gives 4/5; adding 1 to the denominator gives 1/2. With fraction n/d: (n + 1)/d = 4/5 → 5n + 5 = 4d, and n/(d + 1) = 1/2 → 2n = d + 1. Substitute d = 2n − 1: 5n + 5 = 8n − 4 → n = 3, d = 5. The fraction is **3/5**.

**Example 33.13 (ages).** A father and son's ages total 70, and the father is 10 more than twice the son's age. f + s = 70, f = 2s + 10 → 3s + 10 = 70, s = 20, f = 50.

**Example 33.14 (fixed plus per-day charges).** A hostel charges a fixed amount plus a per-day amount.

- A student staying 20 days pays ₹1,000 and another staying 26 days pays ₹1,180. f + 20d = 1000 and f + 26d = 1180 → 6d = 180, d = 30, f = 400.
- **Fixed ₹400, ₹30 per day.**

**Example 33.15 (geometry).** A rectangle's length is 8 more than its width and its perimeter is 52. l − w = 8, l + w = 26 → **l = 17, w = 9**.

**Example 33.16 (mixtures).** A chemist wants 30 L of a 30% acid solution from 20% and 40% solutions.

- With a litres of 20% and b litres of 40%: a + b = 30, 0.2a + 0.4b = 9 → 0.2a + 0.4(30 − a) = 9 → 12 − 0.2a = 9 → a = 15.
- **15 L of each.**

---

## Common Mistakes
1. Giving only x (or only y) as the solution. The solution is an **ordered pair**.
2. Sign errors when subtracting equations: subtract every term of the second equation.
3. Multiplying only one side or only some terms when scaling an equation.
4. Substituting the expression back into the *same* equation, which just gives 0 = 0.
5. Believing a system with no solution has "x = 0."
6. Not checking the pair in both equations.
7. In the ratio test, forgetting to compare the constants c₁/c₂ (equal a and b ratios alone do not tell "parallel" from "same line").
8. Solving for u = 1/x and v = 1/y and then reporting u and v instead of x and y.

---

## Practice Sets

### Level A — Skills
1. Solve by graphing: y = x + 2 and y = −x + 4.
2. Is (2, −1) a solution of x + 2y = 0 and 3x − y = 7?
3. Solve by substitution: y = 2x − 3 and 3x + y = 12.
4. Solve by substitution: x = 2y + 1 and 3x − 4y = 7.
5. Solve by elimination: 2x + y = 11 and x − y = 1.
6. Solve by elimination: x + 3y = 7 and 2x + 5y = 12.
7. Solve by elimination: 3x + 2y = 12 and 5x − 3y = 1.
8. State whether each system has one, none or infinitely many solutions: (a) y = 2x + 1, y = 2x − 5 (b) 3x + 6y = 12, x + 2y = 4 (c) y = x, y = −x.

### Level B — Applications
9. Adult tickets cost $8 and child tickets $5. 120 tickets were sold for $780. How many of each?
10. A boat travels 24 km/h downstream and 16 km/h upstream. Find the boat's speed in still water and the speed of the current.
11. Gym A costs $15 plus $5 per visit; Gym B costs $9 plus $7 per visit. When are the costs equal? For which numbers of visits is A cheaper?
12. A jar has 25 coins, all dimes and quarters, worth $4.30. How many of each?
13. Two numbers have sum 40 and difference 12. Find them.
14. A rectangle has perimeter 50 and its length is 1 more than 3 times its width. Find its dimensions.
15. Sam starts 20 m ahead of Tia and runs 4 m/s. Tia runs 5 m/s. When and where does Tia catch Sam?

### Level C — Challenge
16. For which k does y = 3x + 1, y = kx + 4 have no solution? Can it have infinitely many solutions?
17. For x + 2y = 5 and 2x + 4y = k, find k giving infinitely many solutions, and describe the values of k giving none.
18. Write a system of two linear equations whose only solution is (−2, 5), and verify it.

### More practice
19. (A) Give five solutions of x + 2y = 6 and plot them. How many solutions are there?
20. (A) Use the ratio test to classify: (a) 2x + 3y = 7, 4x + 6y = 14 (b) x + y = 5, 2x + 2y = 9 (c) 3x − y = 4, x + y = 2.
21. (B) Solve by cross-multiplication: 3x + 2y − 12 = 0, 5x − 3y − 1 = 0.
22. (B) Solve 2/x + 3/y = 13 and 5/x − 4/y = −2.
23. (B) Digits sum to 9 and the number is 9 more than its reverse. Find it.
24. (B) Adding 1 to the numerator gives 4/5; adding 1 to the denominator gives 1/2. Find the fraction.
25. (B) Father and son's ages total 70; father is 10 more than twice the son. Find both.
26. (B) A hostel charge is fixed plus per-day: 20 days costs ₹1,000, 26 days ₹1,180. Find both amounts.
27. (C) A rectangle's length is 8 more than its width and its perimeter is 52. Find the sides.
28. (C) How many litres of 20% and 40% solution make 30 L of 30% solution?
29. (C) Find k so that kx + 3y = k − 3 and 12x + ky = k have infinitely many solutions, and k for no solution.

---

## Chapter Summary
- The solution of a system is the ordered pair that satisfies both equations: the intersection of the lines.
- Different slopes → one solution; same slope, different intercepts → none; identical lines → infinitely many.
- Substitution: replace a variable by an equivalent expression. Elimination: add or subtract equations (after scaling) to cancel a variable.
- Always find both coordinates and check in both equations.
- Use systems whenever two conditions must hold at once.
- One linear equation in two variables has infinitely many solutions. Ratio test: a₁/a₂ ≠ b₁/b₂ → one; a₁/a₂ = b₁/b₂ ≠ c₁/c₂ → none; all three equal → infinitely many.
- Cross-multiplication and the substitution u = 1/x, v = 1/y extend the methods.

---

## Answer Key
1. Lines cross at (1, 3). Check: 3 = 1 + 2 and 3 = −1 + 4.
2. Yes: 2 + 2(−1) = 0 and 6 + 1 = 7.
3. (3, 3).
4. (5, 2).
5. (4, 3).
6. (1, 2).
7. (2, 3).
8. (a) none (parallel) (b) infinitely many (the first equation is 3 times the second) (c) one, (0, 0).
9. 60 adult, 60 child.
10. Boat 20 km/h; current 4 km/h.
11. After 3 visits (both $30). A is cheaper for more than 3 visits.
12. 13 dimes, 12 quarters.
13. 26 and 14.
14. l = 3w + 1 and 2(l + w) = 50 → l + w = 25 → 4w + 1 = 25 → w = 6, l = 19.
15. 5t = 20 + 4t → t = 20 s, at 100 m from Tia's start.
16. No solution when k = 3 (parallel, different intercepts). Never infinitely many, because the intercepts 1 and 4 differ.
17. The second equation is 2 times the first when k = 10 → infinitely many. For k ≠ 10 the lines are parallel → no solution.
18. Example: x + y = 3 and x − y = −7. Check: −2 + 5 = 3 ✓; −2 − 5 = −7 ✓. Many other answers are possible.
19. (0, 3), (2, 2), (4, 1), (6, 0), (−2, 4); infinitely many, all on one line.
20. (a) 2/4 = 3/6 = 7/14: infinitely many (b) 1/2 = 1/2 ≠ 5/9: none (c) 3/1 ≠ −1/1: exactly one, (1.5, 0.5).
21. (2, 3).
22. x = 1/2, y = 1/3.
23. 54.
24. 3/5.
25. Father 50, son 20.
26. ₹400 fixed, ₹30 per day.
27. Length 17, width 9.
28. 15 L of each.
29. k = 6 (infinitely many); k = −6 (no solution).
