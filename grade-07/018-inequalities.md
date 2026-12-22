# Chapter 18 — Inequalities
*Grade 7*

## Learning Goals
By the end of this chapter you will be able to:
- Write inequalities that describe real situations such as "at least," "at most," "more than," and "fewer than."
- Graph the solutions of an inequality on a number line using open and closed circles.
- Solve one-step and two-step inequalities of the form px + q > r and p(x + q) > r.
- Explain *why* the inequality sign reverses when you multiply or divide by a negative number.
- Solve and graph compound inequalities joined by "and" and "or."
- Interpret the solution of an inequality in the context of a problem (for example, "at most 11 rides").
- Solve inequalities by **transposition** (the method of moving a term across the sign), including fractional coefficients.
- Write solution sets in set-builder and interval notation, and list only the natural-number or integer solutions when asked.
- Translate number puzzles ("three times a number decreased by 5 is more than 16") into inequalities.
- Prove simple order properties, such as "if a < b and c < 0 then ac > bc."

## Vocabulary
**inequality**, **solution of an inequality**, **solution set**, **open circle**, **closed circle**, **compound inequality**, **inverse operation**, **equivalent inequalities**, **constraint**, **at least / at most**, **transposition**, **set-builder notation**, **interval notation**, **natural numbers (N)**, **integers (Z)**.

---

## 18.1 What Is an Inequality?
An **equation** says two quantities are *equal*. An **inequality** says one quantity is *less than*, *greater than*, or possibly equal to another.

| Symbol | Meaning | Words that signal it |
|---|---|---|
| < | less than | fewer than, under, below |
| > | greater than | more than, over, above, exceeds |
| ≤ | less than or equal to | at most, no more than, maximum |
| ≥ | greater than or equal to | at least, no less than, minimum |

A **solution** of an inequality is any number that makes it true. Unlike an equation, an inequality usually has *infinitely many* solutions.

**Example 18.1 — Testing solutions.** Is 6 a solution of x + 2 > 7?

- Replace x with 6: 6 + 2 = 8, and 8 > 7 is true, so **yes**
- Is 5 a solution?
- 5 + 2 = 7, and 7 > 7 is false, so **no**
- Yet x = 5.1, 10, and 1,000 all work
- The solution set is *every number greater than 5*

### Graphing on a Number Line
- **Open circle** (○) means the endpoint is **not** included (< or >).
- **Closed circle** (●) means the endpoint **is** included (≤ or ≥).
- The shaded ray points toward the numbers that are solutions.

![Graphing simple inequalities](assets/ch018-graph-simple.svg)

**Example 18.2.** Write and graph "a rider must be **at least** 48 inches tall." Let h = height in inches.

- At least means 48 or more: **h ≥ 48**
- Closed circle at 48, shade to the right

**Example 18.3 — Context matters.** "A bus holds **at most** 40 people" gives p ≤ 40.

- Realistic solutions: p counts people, so p must also be a whole number, giving the realistic solutions are 0, 1, 2, …, 40 even though the algebra allows any number ≤ 40

The same idea applies to 2n + 1 < 9 when n counts whole objects: 2n < 8, so n < 4, and the solutions are n = 0, 1, 2, 3 only.

![Whole number solutions](assets/ch018-whole.svg)

---

## 18.2 Solving One-Step Inequalities
We solve inequalities the same way as equations: use **inverse operations** to get the variable alone, doing the same thing to both sides.

**A picture: the balance.** An equation is a balance in perfect equilibrium; an inequality is a balance that tilts. If the left pan is heavier (3x + 2 > 14), taking the same weight off *both* pans (subtract 2) or splitting *both* pans into three equal groups (divide by 3) cannot make the right pan heavier. That is why the allowed moves are the same as for equations, with one exception that we meet below (negative multipliers).

![A tilted balance](assets/ch018-balance.svg)

### Adding or subtracting
Adding or subtracting the same number on both sides keeps the inequality true and **never changes the direction** of the sign.

**Example 18.4.** Solve x − 9 ≥ 4.
Add 9 to both sides: x ≥ 13. Check: x = 13 gives 4 ≥ 4 ✓; x = 20 gives 11 ≥ 4 ✓; x = 10 gives 1 ≥ 4 ✗.

**Example 18.5.** Solve y + 12 < 5.

- Subtract 12: **y < −7**
- Graph: open circle at −7, shade left

### Multiplying or dividing by a **positive** number
The direction stays the same.

**Example 18.6.** Solve 4n > 28. Divide by 4: **n > 7**.

**Example 18.7.** Solve x/5 ≤ 3. Multiply by 5: **x ≤ 15**.

### Multiplying or dividing by a **negative** number
Here the sign **reverses**.

**Why it works.** We know 2 < 5. Multiply both sides by −1: the numbers 2 and 5 become −2 and −5. On the number line, −2 is to the *right* of −5, so −2 > −5. Multiplying by a negative number reflects the number line across 0, flipping the order.

![Multiplying by a negative](assets/ch018-flip.svg)

**Example 18.8.** Solve −3x < 21. Divide both sides by −3 **and flip the sign**: x > −7.
Check: x = 0 gives 0 < 21 ✓. x = −10 gives 30 < 21 ✗. So x > −7 is right.

**Example 18.9.** Solve −x/4 ≥ 2.

- Multiply by −4 and flip: x ≤ −8
- Check x = −12: −(−12)/4 = 3 ≥ 2 ✓

**Common Mistake:** flipping the sign when the negative number is only in the *constant* (for example, x − 3 > −5 → x > −2, no flip). The sign flips only when you multiply or divide **both sides by** a negative.

---

## 18.3 Solving Two-Step Inequalities
Undo addition/subtraction first, then multiplication/division, just as in two-step equations (Chapter 17).

**Example 18.10.** Solve 3x − 5 ≥ 10.
1. Add 5: 3x ≥ 15.
2. Divide by 3 (positive, keep the sign): **x ≥ 5**.

![Solving 3x − 5 ≥ 10](assets/ch018-solve.svg)

**Example 18.11 (negative coefficient).** Solve 7 − 2x > 15.
1. Subtract 7: −2x > 8.
2. Divide by −2 and **flip**: **x < −4**.
Check: x = −5 → 7 + 10 = 17 > 15 ✓.

**Example 18.12 (parentheses).** Solve −2(x + 3) ≤ 10.
Divide by −2 and flip: x + 3 ≥ −5. Subtract 3: **x ≥ −8**.
Alternatively distribute: −2x − 6 ≤ 10 → −2x ≤ 16 → x ≥ −8 ✓. Both routes agree.

**Example 18.13 (variable on both sides).** Solve 5x − 4 > 2x + 11.
Subtract 2x: 3x − 4 > 11. Add 4: 3x > 15. Divide: **x > 5**.

**Special cases.** Solving x + 1 > x + 3 gives 1 > 3, which is **never true**: *no solution*. Solving 2(x + 1) < 2x + 5 gives 2 < 5, which is **always true**: *all numbers are solutions*.

---

## 18.4 Word Problems with Inequalities
Steps: (1) define a variable, (2) translate the **constraint** into an inequality, (3) solve, (4) interpret the answer in context (whole numbers? units?).

**Example 18.14 — Budget.** Maya has $40. Entry to the fair costs $12 and each ride costs $2.50. How many rides can she take?
Let n = number of rides: 12 + 2.50n ≤ 40.
2.50n ≤ 28 → n ≤ 11.2. Rides are whole numbers, so **at most 11 rides**.

![Budget bar model](assets/ch018-budget.svg)

**Example 18.15 — Minimum score.** Li has test scores 78, 85 and 91. What must she score on test 4 for a mean of **at least 86**?
(78 + 85 + 91 + x)/4 ≥ 86 → 254 + x ≥ 344 → **x ≥ 90**.

**Example 18.16 — Comparing plans.** Plan A costs $20 plus $5 per visit; Plan B costs $10 plus $7.50 per visit. When is A cheaper?
20 + 5v < 10 + 7.5v → 10 < 2.5v → **v > 4**. A is cheaper for 5 or more visits.

---

## 18.5 Compound Inequalities
Two inequalities can be combined.

- **AND** (both true): the solutions are where the graphs **overlap**. Written as a chain: −1 < x ≤ 4.
- **OR** (at least one true): the solutions are **all** the numbers in either graph. Example: x < −2 or x ≥ 3.

![Compound inequalities](assets/ch018-compound.svg)

**Example 18.17.** Solve −7 < 2x + 1 ≤ 9.

- Do the same step to all three parts: subtract 1: −8 < 2x ≤ 8
- Divide by 2: **−4 < x ≤ 4**

**Example 18.18.** Solve x + 3 < 1 **or** 2x > 10.

- First: x < −2
- Second: x > 5
- Answer: **x < −2 or x > 5**

**Example 18.19.** A thermostat holds the temperature T between 68°F and 72°F, inclusive: **68 ≤ T ≤ 72**.

---

## 18.6 Transposition, Notation and Restricted Solution Sets
**Transposition.** In simple equations you learn that moving a term to the other side of the equals sign *changes its sign* (+ becomes −, × becomes ÷). The same rule works for inequalities: it is just a shortcut for "add or subtract the same thing on both sides." The sign < or > changes direction only when you move a **negative multiplier** (or divide by one).

**Example 18.20.** Solve 3x − 7 > 2x + 5 by transposing. Move 2x to the left (it becomes −2x) and −7 to the right (it becomes +7): 3x − 2x > 5 + 7, so **x > 12**.

**Example 18.21 (fractions).** Solve (x + 3)/4 < (2x − 1)/3.

- The smallest common multiple of 4 and 3 is 12; multiplying by 12 (positive, so no flip) clears the fractions: 3(x + 3) < 4(2x − 1)
- Expand: 3x + 9 < 8x − 4
- Transpose: 9 + 4 < 8x − 3x, so 13 < 5x, giving **x > 13/5 = 2.6**
- Check x = 3: 6/4 = 1.5 and 5/3 ≈ 1.67, and 1.5 < 1.67 ✓
- Check x = 2: 5/4 = 1.25 and 3/3 = 1 — 1.25 < 1 is false ✓

### Set-builder and interval notation
The **solution set** can be written three ways.

| Words | Set-builder | Interval | Number line |
|---|---|---|---|
| x greater than 5 | {x : x > 5} | (5, ∞) | open ○ at 5, shade right |
| x at least −2 | {x : x ≥ −2} | [−2, ∞) | closed ● at −2, shade right |
| −3 < x ≤ 4 | {x : −3 < x ≤ 4} | (−3, 4] | ○ at −3, ● at 4 |

(Read {x : x > 5} as "the set of all x such that x is greater than 5"; some books use a vertical bar instead of the colon.)

A round bracket ( ) means the endpoint is excluded; a square bracket [ ] means it is included. ∞ is never included, so it always gets a round bracket.

### Which kind of number?
The same inequality has different solution sets depending on which numbers are allowed. **N** = natural numbers {1, 2, 3, …} (here N starts at 1; whole numbers W start at 0), **Z** = integers, **R** = all real numbers.

**Example 18.22.** Solve 3x − 2 < 10 when (a) x is a natural number, (b) x is an integer, (c) x is a real number.
Solving: 3x < 12, so x < 4.
(a) **x = 1, 2, 3**. (b) **…, −2, −1, 0, 1, 2, 3** (infinitely many to the left). (c) every real number less than 4.

**Example 18.23.** List the integer solutions of −3 < 2x + 1 ≤ 7.

- Subtract 1: −4 < 2x ≤ 6; divide by 2: −2 < x ≤ 3
- The integers are **−1, 0, 1, 2, 3**

**Example 18.24 — Greatest and smallest.** The greatest integer x with 5x − 3 < 22: 5x < 25, so x < 5 (not 5 itself): the greatest is **4**. The smallest integer with 2x + 1 ≥ 9: x ≥ 4, so the smallest is **4**.

---

## 18.7 Number Puzzles and Reasoning
**Example 18.25 — Number puzzle.** "Three times a number decreased by 5 is more than 16." Let the number be n: 3n − 5 > 16, so 3n > 21 and **n > 7**. (The smallest whole number that works is 8: 3 × 8 − 5 = 19 > 16 ✓, while 3 × 7 − 5 = 16 is not more than 16.)

**Example 18.26 — Consecutive odd numbers.** Find all pairs of consecutive odd positive integers, both smaller than 10, whose sum is more than 11.

- Let the smaller be x; the pair is x and x + 2
- Conditions: x + (x + 2) > 11 → 2x > 9 → x > 4.5; and x + 2 < 10 → x < 8
- Combine: 4.5 < x < 8 with x odd: x = 5 or 7
- Pairs: **(5, 7)** (sum 12) and **(7, 9)** (sum 16)

**Example 18.27 — Averages.** Sunita scored 87 and 92 in two tests and 80 in the third. What does she need in the fourth for an average of at least 85? (87 + 92 + 80 + x)/4 ≥ 85 → 259 + x ≥ 340 → **x ≥ 81**.

**Example 18.28 — Geometry.** The length of a rectangle is 3 cm more than its width w, and the perimeter is at least 38 cm.

- Perimeter condition: 2(w + w + 3) ≥ 38 → 4w + 6 ≥ 38 → w ≥ 8, so the width is **at least 8 cm** (and the length at least 11 cm)

### Proving order properties
Statements about inequalities can be *proved*, just as in geometry.

**Example 18.29 — Prove: if a < b, then a < (a + b)/2 < b** (the average lies between).

- Since a < b, b − a > 0
- Subtract: (a + b)/2 − a = (b − a)/2 > 0, so a < (a + b)/2
- Also b − (a + b)/2 = (b − a)/2 > 0, so (a + b)/2 < b. ∎

**Example 18.30 — Squaring is not always order-preserving.** Is "a < b ⟹ a² < b²" always true?

- No: take a = −3 and b = 2
- Check: a < b but a² = 9 > 4 = b²
- It *is* true when 0 ≤ a < b: then b² − a² = (b − a)(b + a) > 0, a product of two positive numbers

---

## Common Mistakes
1. Forgetting to reverse the sign when multiplying or dividing by a negative number.
2. Using a closed circle for < or > (or an open circle for ≤ or ≥).
3. Shading the wrong direction. Always test one number from the shaded region.
4. Reversing the sign for no reason when a *negative number is added or subtracted*.
5. Giving fractions or decimals as answers when the context requires whole numbers (people, rides, items).
6. Writing "at most" as ≥ — "at most 20" means ≤ 20.
7. Multiplying both sides by an expression that might be negative, or squaring both sides of an inequality, without checking signs (Example 18.30).
8. Moving a term across the sign without changing its sign (transposition error), or flipping the inequality when you merely transpose.
9. Listing 5 as a solution of x < 5 (the endpoint is excluded) or leaving out integer solutions at a closed endpoint.

---

## Practice Sets

### Level A — Skills
1. Graph each on a number line: (a) x < −1  (b) x ≥ 2.5  (c) −3 ≤ x < 2.
2. Is 4 a solution of 2x − 3 > 4? Is −1 a solution of 5 − x ≤ 3?
3. Solve each: (a) x + 7 > 12  (b) y − 4 ≤ −9  (c) 3x < −18  (d) −x/4 ≥ 2  (e) −5n > 35.
4. Solve each: (a) 2x + 5 ≥ 17  (b) 4 − 3x < 19  (c) x/3 − 2 ≤ 1  (d) −2(x + 3) > 10  (e) 3(x − 2) + 4x ≤ 15.
5. Write an inequality: (a) n is at least 18  (b) a package weighs at most 40 lb  (c) fewer than 25 students.
6. Solve and graph: −7 < 2x + 1 ≤ 9.
7. Solve: x + 3 < 1 or 2x > 10.
8. Solve: 5x − 4 > 2x + 11.

### Level B — Applications
9. Sam has $50. A shirt costs $14 and jeans cost $18 per pair. Write and solve an inequality for the number of pairs of jeans he can buy with the shirt.
10. A phone plan costs $25 per month plus $0.10 per text. For how many texts is the bill under $40?
11. Scores on three tests: 82, 90 and 76. What must the fourth be for a mean of at least 85?
12. An elevator holds at most 1,000 lb. A 170-lb worker loads boxes of 35 lb each. How many boxes at most?
13. A taxi charges $3.50 plus $2.20 per mile. With $20, what is the longest ride?
14. A rectangle has width 8 cm and perimeter at most 60 cm. What lengths are possible?
15. Jo earns $12 per hour and pays $45 for a uniform. How many whole hours must Jo work to have at least $300 after buying the uniform?

### Level C — Challenge
16. Prove: if a < b and c < 0, then ac > bc. (Hint: use b − a > 0.)
17. Solve 2(3x − 1) > 4x + 6 and graph it.
18. A student solved −2x > 6 and wrote x > −3. Find and fix the error, then check with a number.
19. Solve 5 − 2x ≤ 3x − 10.
20. Decide: does x + 1 > x + 3 have a solution? Does 2(x + 1) < 2x + 5?

### Additional Practice — variety

**Level A — Skills**
21. Solve 3x − 7 > 2x + 5 using transposition.
22. Solve (x + 3)/4 < (2x − 1)/3.
23. Solve 3x − 2 < 10 for (a) natural numbers (b) integers.
24. List the integer solutions of −3 < 2x + 1 ≤ 7. Write the solution set of x ≥ −2 and of −3 < x ≤ 4 in interval notation.

**Level B — Applications**
25. "Three times a number decreased by 5 is more than 16." Find the numbers.
26. Find all pairs of consecutive odd positive integers, both smaller than 10, with sum more than 11.
27. Sunita scored 87, 92 and 80 in three tests. What must she score in the fourth for an average of at least 85?
28. The length of a rectangle is 3 cm more than its width and its perimeter is at least 38 cm. What can the width be?
29. A hall costs ₹2,000 plus ₹150 per guest for catering. The budget is at most ₹9,500. How many guests?
30. Temperature in °F is F = 9C/5 + 32. A room is kept between 20 °C and 30 °C inclusive. Give the range in °F.
31. Raju has ₹200. A notebook costs ₹45 and pens cost ₹12 each. What is the greatest number of pens he can buy with the notebook?

**Level C — Challenge / HOTS**
32. Prove: if a < b, then a < (a + b)/2 < b.
33. Prove: if 0 < a < b, then 1/b < 1/a.
34. Solve x/2 + 3 > x/3 + 4.
35. Solve −3 ≤ 4 − 7x/2 ≤ 18.
36. A student claims "if a < b then a² < b²." Give a counterexample and say for which numbers the claim is true.

---

## Chapter Summary
- An inequality compares quantities with <, >, ≤ or ≥ and usually has infinitely many solutions.
- On a number line: open circle for < and >, closed circle for ≤ and ≥; shade toward the solutions.
- Adding, subtracting, or multiplying/dividing by a **positive** number keeps the sign.
- Multiplying or dividing by a **negative** number **reverses** the sign.
- Two-step inequalities: undo +/− first, then ×/÷.
- AND = overlap (a chain such as a < x < b); OR = union.
- Always interpret the answer in context and check with a test value.
- Transposition: moving a term across the sign changes its sign; only a negative multiplier or divisor flips < or >.
- Solution sets can be written in words, set-builder notation {x : x > 5}, interval notation (5, ∞), or on a number line; check whether x must be in N, Z or R.

---

## Answer Key
1. (a) open circle at −1, shade left. (b) closed circle at 2.5, shade right. (c) closed circle at −3, open circle at 2, shade between.
2. 2(4) − 3 = 5 > 4: yes. 5 − (−1) = 6 ≤ 3 is false: no.
3. (a) x > 5 (b) y ≤ −5 (c) x < −6 (d) x ≤ −8 (e) n < −7.
4. (a) x ≥ 6 (b) x > −5 (c) x ≤ 9 (d) x < −8 (e) 7x − 6 ≤ 15 → x ≤ 3.
5. (a) n ≥ 18 (b) w ≤ 40 (c) s < 25.
6. −4 < x ≤ 4 (open circle at −4, closed at 4).
7. x < −2 or x > 5.
8. x > 5.
9. 14 + 18n ≤ 50 → n ≤ 2: at most **2 pairs**.
10. 25 + 0.10t < 40 → t < 150: **fewer than 150 texts** (149 at most).
11. (248 + x)/4 ≥ 85 → x ≥ 92.
12. 170 + 35b ≤ 1000 → b ≤ 23.7: **23 boxes**.
13. 3.50 + 2.20m ≤ 20 → m ≤ 7.5 miles.
14. 2(8 + L) ≤ 60 → L ≤ 22; so 0 < L ≤ 22 cm.
15. 12h − 45 ≥ 300 → h ≥ 28.75: **29 hours**.
16. a < b → b − a > 0. With c < 0, (b − a)c < 0, so bc − ac < 0, so bc < ac, i.e., ac > bc.
17. 6x − 2 > 4x + 6 → 2x > 8 → x > 4 (open circle at 4, shade right).
18. Dividing by −2 requires flipping: x < −3. Check x = −5: −2(−5) = 10 > 6 ✓; x = 0 fails.
19. 15 ≤ 5x → x ≥ 3.
20. x + 1 > x + 3 → 1 > 3 false: no solution. 2x + 2 < 2x + 5 → 2 < 5 true: all numbers.
21. x > 12.
22. x > 13/5 (= 2.6).
23. x < 4. (a) 1, 2, 3 (b) …, −1, 0, 1, 2, 3.
24. −1, 0, 1, 2, 3. [−2, ∞) and (−3, 4].
25. 3n − 5 > 16 → n > 7.
26. (5, 7) and (7, 9).
27. 259 + x ≥ 340 → x ≥ 81.
28. 2(2w + 3) ≥ 38 → w ≥ 8 cm.
29. 2000 + 150g ≤ 9500 → g ≤ 50: at most 50 guests.
30. 20 ≤ C ≤ 30 → 36 ≤ 9C/5 ≤ 54 → 68 ≤ F ≤ 86.
31. 45 + 12p ≤ 200 → p ≤ 12.9…: at most 12 pens.
32. b − a > 0. (a + b)/2 − a = (b − a)/2 > 0 and b − (a + b)/2 = (b − a)/2 > 0. ∎
33. Both a, b > 0 so ab > 0. From a < b divide by ab (positive, no flip): 1/b < 1/a. ∎
34. Multiply by 6: 3x + 18 > 2x + 24 → x > 6.
35. Subtract 4: −7 ≤ −7x/2 ≤ 14. Multiply by −2/7 (negative, flip both signs): 2 ≥ x ≥ −4, i.e., −4 ≤ x ≤ 2.
36. a = −3, b = 2 gives 9 > 4. True when 0 ≤ a < b because b² − a² = (b − a)(b + a) > 0.
