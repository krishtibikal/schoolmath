# Chapter 57 — Reasoning and Proof
*Grade 10 Geometry · MP3*

## Learning Goals
By the end of this chapter you will be able to:
- Write conditional statements and their converse, inverse and contrapositive, and judge their truth with counterexamples.
- Use undefined terms, definitions, postulates and theorems precisely.
- Apply properties of equality and congruence in algebraic and geometric arguments.
- Prove theorems about vertical angles, linear pairs, parallel lines cut by a transversal, and the angles of a triangle.
- Write a two-column proof and a paragraph proof, and know when each is useful.
- Use theorems (not pictures!) to find unknown angle measures.
- State and use the **Linear Pair Axiom** and its converse, and prove that lines parallel to the same line are parallel to each other.
- Use the exterior-angle theorem and the angle sum of polygons, including "find x" and "prove that" problems.

## Vocabulary
**point**, **line**, **plane**, **segment**, **ray**, **conditional statement**, **hypothesis**, **conclusion**, **converse**, **inverse**, **contrapositive**, **counterexample**, **postulate**, **theorem**, **deductive reasoning**, **inductive reasoning**, **vertical angles**, **linear pair**, **supplementary**, **complementary**, **transversal**, **alternate interior angles**, **corresponding angles**, **exterior angle**, **two-column proof**, **paragraph proof**.

---

## 57.1 Inductive and Deductive Reasoning

**Inductive reasoning** finds a pattern from examples and makes a *conjecture*. **Deductive reasoning** starts from statements already accepted as true and uses logic to show that a conclusion *must* be true.

**Example 57.1.** The sums 1 + 3 = 4, 1 + 3 + 5 = 9, 1 + 3 + 5 + 7 = 16 suggest "the sum of the first n odd numbers is n²." That is inductive: strong evidence, but not a proof. A deductive argument is needed to be sure.

**Why proof matters:** The expression n² + n + 41 gives a prime for n = 0, 1, 2, …, 39, yet at n = 40 it equals 1681 = 41². A pattern that holds 40 times can still fail.

### Conditional statements
A **conditional** has the form **if P, then Q**. P is the *hypothesis* and Q is the *conclusion*. Written P → Q.

| Statement | Form | Example (starting from "If a figure is a square, then it is a rectangle") |
|---|---|---|
| Conditional | P → Q | If a figure is a square, then it is a rectangle. (true) |
| Converse | Q → P | If a figure is a rectangle, then it is a square. (false) |
| Inverse | not P → not Q | If a figure is not a square, then it is not a rectangle. (false) |
| Contrapositive | not Q → not P | If a figure is not a rectangle, then it is not a square. (true) |

![Squares inside rectangles](assets/ch057-conditional-venn.svg)

A conditional and its **contrapositive always have the same truth value**; the converse and inverse also always match each other, but may differ from the original.

![Four related statements](assets/ch057-conditional-forms.svg)

A **counterexample** is a single case where the hypothesis is true and the conclusion is false. One counterexample disproves a statement; no number of examples can prove it.

**Example 57.2.** Is "If x² = 9, then x = 3" true?

- Take x = −3: (−3)² = 9 but x ≠ 3.
- **False**, with counterexample x = −3.

A **biconditional** "P if and only if Q" means both P → Q and Q → P are true. Definitions are biconditionals: "A figure is a triangle if and only if it is a polygon with exactly three sides."

---

## 57.2 Undefined Terms, Definitions, Postulates

Geometry is built like a tower. The base has three **undefined terms** whose meaning we accept from experience: **point**, **line**, **plane**. From them we define everything else:
- A **segment** AB is the part of a line between points A and B. Its length is AB.
- A **ray** AB starts at A and passes through B.
- The **midpoint** M of AB is the point of AB with AM = MB. A **bisector** divides a segment or angle into two congruent parts.
- **Complementary** angles sum to 90°; **supplementary** angles sum to 180°.
- Two angles form a **linear pair** if they share a side and their other sides are opposite rays. **Vertical angles** are non-adjacent angles formed by two intersecting lines.

**Postulates** are statements accepted without proof. We use these:
1. **Segment Addition:** If B is between A and C, then AB + BC = AC.
2. **Angle Addition:** If B is in the interior of ∠AOC, then m∠AOB + m∠BOC = m∠AOC.
3. **Linear Pair Postulate:** The angles of a linear pair are supplementary.
4. **Parallel Postulate:** Through a point not on a line there is exactly one line parallel to the given line.
5. **Corresponding Angles Postulate:** If two parallel lines are cut by a transversal, corresponding angles are congruent (and conversely).

A **theorem** is a statement proved from definitions, postulates and earlier theorems.

**Example 57.3 (Segment Addition).** B is between A and C. AB = 3x + 2, BC = 2x − 1, AC = 36. Find AB.
AB + BC = AC → 5x + 1 = 36 → x = 7. AB = 3(7) + 2 = **23** (and BC = 13; 23 + 13 = 36 ✓).

---

## 57.3 Properties Used in Proofs

| Property | Statement |
|---|---|
| Reflexive | a = a;  AB ≅ AB |
| Symmetric | If a = b, then b = a |
| Transitive | If a = b and b = c, then a = c |
| Addition / Subtraction | If a = b, then a + c = b + c; a − c = b − c |
| Multiplication / Division | If a = b, then ac = bc; a/c = b/c (c ≠ 0) |
| Substitution | If a = b, b may replace a in any expression |
| Distributive | a(b + c) = ab + ac |

Congruence (≅) of segments, angles and triangles also is reflexive, symmetric and transitive.

**Example 57.4 (an algebraic two-column proof).** *Given:* 3(x − 2) + 5 = 20. *Prove:* x = 7.

| Statement | Reason |
|---|---|
| 1. 3(x − 2) + 5 = 20 | Given |
| 2. 3x − 6 + 5 = 20 | Distributive Property |
| 3. 3x − 1 = 20 | Simplify (combine like terms) |
| 4. 3x = 21 | Addition Property of Equality |
| 5. x = 7 | Division Property of Equality |

---

## 57.4 Angle Pairs and the Vertical Angles Theorem

![Angle pairs](assets/ch057-angle-pairs.svg)

**Theorem (Vertical Angles).** Vertical angles are congruent.

Each line of a **two-column proof** is a statement in the left column with a *reason* in the right. A good proof begins with the **Given**, ends with the **Prove**, and every step follows from earlier ones.

![A two-column proof](assets/ch057-two-column.svg)

**Why it works:** ∠1 and ∠3 each make a linear pair with the same angle ∠2, so each equals 180° − m∠2. Things equal to the same quantity are equal.

**Example 57.5.** Two lines intersect. Vertical angles measure (5x − 8)° and (3x + 22)°. Find x and the angles.
Vertical angles are equal: 5x − 8 = 3x + 22 → 2x = 30 → x = 15. Angle = 5(15) − 8 = **67°**. The other pair measures 180° − 67° = **113°**.

**Theorem (Congruent Supplements).** If two angles are supplementary to the same angle (or to congruent angles), they are congruent.
*Proof (paragraph):* Suppose ∠1 and ∠2 are supplementary, and ∠3 and ∠2 are supplementary. Then m∠1 + m∠2 = 180° and m∠3 + m∠2 = 180°. By substitution m∠1 + m∠2 = m∠3 + m∠2, and subtracting m∠2 from both sides gives m∠1 = m∠3. ∎

A **paragraph proof** gives the same logical chain in sentences. It is shorter to read, but every claim still needs a reason.

---

## 57.5 Parallel Lines and a Transversal

![Parallel lines cut by a transversal](assets/ch057-transversal.svg)

A **transversal** crosses two or more lines. With two **parallel** lines, the Corresponding Angles Postulate gives everything else:

| Angle pair | Example from figure | Relationship (lines parallel) |
|---|---|---|
| Corresponding | ∠1 and ∠5 | congruent |
| Alternate interior | ∠3 and ∠6 | congruent |
| Alternate exterior | ∠1 and ∠8 | congruent |
| Same-side interior | ∠3 and ∠5 | supplementary |

**Theorem (Alternate Interior Angles).** If two parallel lines are cut by a transversal, alternate interior angles are congruent.

*Given:* ℓ ∥ m, transversal t. *Prove:* ∠3 ≅ ∠6.

| Statement | Reason |
|---|---|
| 1. ℓ ∥ m | Given |
| 2. ∠2 ≅ ∠6 | Corresponding Angles Postulate |
| 3. ∠2 ≅ ∠3 | Vertical Angles Theorem |
| 4. ∠3 ≅ ∠6 | Transitive Property (2, 3) |

**Converse:** If corresponding angles (or alternate interior angles) are congruent, the lines are parallel. This is how we *prove* lines are parallel.

**Example 57.6.** Parallel lines; corresponding angles measure (4x + 7)° and (6x − 17)°. 4x + 7 = 6x − 17 → x = 12, each angle is **55°**.

**Example 57.7.** Same-side interior angles (2x + 30)° and (3x + 20)° with parallel lines: supplementary, so 5x + 50 = 180 → x = 26; angles **82°** and **98°**.

---

## 57.6 Angles of a Triangle

![Angle sum proof](assets/ch057-triangle-sum.svg)

**Theorem (Triangle Angle Sum).** The measures of the interior angles of a triangle add to 180°.

*Proof (paragraph):* In △ABC draw the line through C parallel to AB (Parallel Postulate). The alternate interior angles formed with transversals CA and CB are congruent to ∠A and ∠B. The three angles at C — one equal to ∠A, the angle ∠C, and one equal to ∠B — together form a straight angle, which measures 180°. Hence m∠A + m∠B + m∠C = 180°. ∎

**Theorem (Exterior Angle).** An exterior angle of a triangle equals the sum of its two remote interior angles.
*Proof:* The exterior angle and the adjacent interior angle ∠C form a linear pair, so ext + m∠C = 180°. Also m∠A + m∠B + m∠C = 180°. Substitution gives ext = m∠A + m∠B. ∎

**Example 57.8.** A triangle has angles x, 2x, and 3x + 12. 6x + 12 = 180 → x = 28; angles **28°, 56°, 96°**.

**Example 57.9.** Remote angles 47° and 68° → exterior angle **115°**.

**Polygon angle sums.** Drawing diagonals from one vertex splits an n-gon into n − 2 triangles, so interior angles sum to **(n − 2)·180°**. Exterior angles (one per vertex) always sum to **360°**.

![Exterior angle theorem](assets/ch057-exterior-angle.svg)

![A polygon split into triangles](assets/ch057-polygon-triangles.svg)

---

## 57.7 A First Look at Perpendicular Bisectors

![Perpendicular bisector theorem](assets/ch057-perp-bisector.svg)

**Theorem.** Every point on the perpendicular bisector of a segment is equally far from the segment's endpoints.

In the figure M is the midpoint of AB and PM ⊥ AB. Triangles PMA and PMB have AM = BM, ∠PMA = ∠PMB = 90°, and share PM, so they are congruent (SAS, proved in Chapter 58) and PA = PB.

**Example 57.10.** P is on the perpendicular bisector of AB, PA = 4x − 3 and PB = 2x + 9. 4x − 3 = 2x + 9 → x = 6, so PA = PB = **21**.

---

## 57.8 The Lines-and-Angles Toolkit

Some books state several of the facts above in a slightly different order. They are the same mathematics, and these forms are worth knowing.

**Axiom (Linear Pair Axiom).** If a ray stands on a line, the two adjacent angles it forms sum to 180°.
**Converse.** If two adjacent angles sum to 180°, their non-common arms form a straight line.

![Bisectors of a linear pair](assets/ch057-linear-pair-bisectors.svg)

**Example 57.11.** Ray OS stands on line POQ, with ∠POS = (3x + 5)° and ∠SOQ = (2x − 5)°. Find x.
3x + 5 + 2x − 5 = 180 → 5x = 180 → x = **36**; the angles are 113° and 67°.

**Theorem (Lines parallel to the same line).** If ℓ ∥ m and m ∥ n, then ℓ ∥ n.
*Proof:* Draw a transversal t cutting all three lines. Since ℓ ∥ m, corresponding angles ∠1 ≅ ∠2. Since m ∥ n, ∠2 ≅ ∠3. So ∠1 ≅ ∠3, and these are corresponding angles for ℓ and n, so ℓ ∥ n. ∎

**Example 57.12 (the "bent line" problem).** AB ∥ CD, ∠ABE = 35° and ∠ECD = 50°, E lies between the lines. Find ∠BEC.
Draw EF ∥ AB through E. Then ∠BEF = 35° (alternate angles) and, as EF ∥ CD, ∠FEC = 50°. So ∠BEC = 35° + 50° = **85°**.

**Example 57.13.** The sides AB and AC of △ABC are extended to D and E. If ∠CBD = 110° and ∠BCE = 130°, find ∠A.

- Each exterior angle forms a linear pair with an interior angle: ∠ABC = 180° − 110° = 70°, ∠ACB = 180° − 130° = 50°, so ∠A = 180° − 70° − 50° = **60°**.

**Example 57.14.** The bisectors of ∠B and ∠C of △ABC meet at O. Prove ∠BOC = 90° + ½∠A.
In △BOC, ∠BOC = 180° − ½∠B − ½∠C = 180° − ½(180° − ∠A) = 90° + ½∠A. ∎

---

**How to write a proof — a checklist**
1. Draw and label a diagram; mark what is given.
2. Restate *Given* and *Prove* in terms of the diagram.
3. Plan backward: what would make the conclusion true?
4. Write each step with a reason: *Given*, a definition, postulate, or theorem.
5. Read it again: does each step use only earlier steps?

---

## Common Mistakes
1. Assuming something from a diagram (equal lengths, right angles, parallel lines) that is not marked or given.
2. Assuming the converse of a true statement is also true.
3. Using a theorem that is proved *later* from the one you are proving (circular reasoning).
4. Writing "Given" as a reason for a step that was not actually given.
5. Calling angles vertical when they are merely adjacent, or supplementary when they are complementary.
6. Proving by examples: checking a few cases is not a proof.
7. Treating alternate or corresponding angles as equal when the lines are not known to be parallel.
8. In "bent line" problems, forgetting the auxiliary parallel line through the vertex.

---

## Practice Sets

### Level A — Skills
1. Write the converse, inverse and contrapositive of "If a number is divisible by 6, then it is divisible by 3." State whether each is true or false.
2. Find a counterexample: "If x² = 25, then x = 5."
3. B is between A and C. AB = 3x + 2, BC = 2x − 1, AC = 36. Find x, AB and BC.
4. Ray OB lies inside ∠AOC, m∠AOC = 120°, m∠AOB = (4x + 10)°, m∠BOC = (3x + 5)°. Find x and both angles.
5. Vertical angles measure (5x − 8)° and (3x + 22)°. Find x.
6. A linear pair has angles (2x + 20)° and (4x + 10)°. Find the angles.
7. Parallel lines are cut by a transversal. Corresponding angles measure (4x + 7)° and (6x − 17)°. Find x and the angle measure.
8. Same-side interior angles of parallel lines measure (2x + 30)° and (3x + 20)°. Find both angles.
9. The angles of a triangle measure x°, 2x°, (3x + 12)°. Find them.
10. Two remote interior angles of a triangle are 47° and 68°. Find the exterior angle.

### Level B — Applications
11. Write a two-column proof. *Given:* ∠1 and ∠2 are supplementary; ∠2 and ∠3 are supplementary. *Prove:* ∠1 ≅ ∠3.
12. Write a paragraph proof using the transversal figure of Section 57.5: *Given:* ℓ ∥ m. *Prove:* ∠4 and ∠6 are supplementary.
13. A transversal crosses two parallel lines and ∠1 = 110°. Find all the other seven angles of the figure in 39.5.
14. Find the sum of the interior angles of a 12-gon, and the measure of each interior angle of a regular 15-gon.
15. "If it rains, the game is cancelled. The game was not cancelled. So it did not rain." Is this argument valid? What about "The game was cancelled, so it rained"?
16. Are two lines parallel if a transversal makes alternate interior angles (4x + 5)° and (7x − 40)° with x = 15? Explain.

### Level C — Challenge
17. Prove: if two angles are both congruent and supplementary, each is a right angle.
18. Prove: the bisectors of the two angles of a linear pair are perpendicular.
19. Prove: the sum of the exterior angles, one at each vertex, of any triangle is 360°.
20. Prove the converse of the Perpendicular Bisector Theorem: if PA = PB, then P lies on the perpendicular bisector of AB. (You may use the SSS criterion from Chapter 58.)

**Additional problems**
21. (Level A) Ray OS stands on line POQ. ∠POS = (3x + 5)°, ∠SOQ = (2x − 5)°. Find x.
22. (Level A) Two lines meet at O and ∠AOC = 70°. Find ∠BOD, ∠AOD and ∠BOC.
23. (Level B) AB ∥ CD, ∠ABE = 35°, ∠ECD = 50°, E between the lines. Find ∠BEC.
24. (Level B) The bisectors of ∠B and ∠C of △ABC meet at O and ∠A = 70°. Find ∠BOC.
25. (Level B) Prove that if ℓ ∥ m and m ∥ n, then ℓ ∥ n.
26. (Level B) The angles of a triangle are in the ratio 2 : 3 : 4. Find them.
27. (Level C) Prove that the bisector of an exterior angle at the apex of an isosceles triangle is parallel to the base.
28. (Level C) In △ABC, side BC is extended to D. The bisectors of ∠ABC and ∠ACD meet at E. Prove ∠BEC = ½∠BAC.
29. (Level C) How many sides does a polygon have if each exterior angle is 24°? What is its interior angle sum?

---

## Chapter Summary
- Inductive reasoning suggests; deductive reasoning proves. One counterexample disproves a statement.
- A conditional and its contrapositive are equivalent; converse and inverse are not guaranteed to be true.
- Proofs start from definitions, postulates and previously proved theorems; every step needs a reason.
- Vertical angles are congruent; linear pairs are supplementary.
- Parallel lines: corresponding and alternate interior angles are congruent; same-side interior angles are supplementary. The converses prove lines parallel.
- Triangle angles sum to 180°; an exterior angle equals the sum of the two remote interior angles; an n-gon's angles sum to (n − 2)·180°.

---

## Answer Key
1. Converse: if divisible by 3, then divisible by 6 — **false** (9).
   - Inverse: if not divisible by 6, then not divisible by 3 — **false** (9).
   - Contrapositive: if not divisible by 3, then not divisible by 6 — **true**.
2. x = −5 (since (−5)² = 25 but x ≠ 5).
3. 5x + 1 = 36, x = 7; AB = 23, BC = 13.
4. 7x + 15 = 120 → x = 15; ∠AOB = 70°, ∠BOC = 50°.
5. x = 15 (each angle 67°).
6. 6x + 30 = 180 → x = 25; 70° and 110°.
7. x = 12; 55°.
8. x = 26; 82° and 98°.
9. 6x + 12 = 180 → x = 28; 28°, 56°, 96°.
10. 47° + 68° = 115°.
11. Statements/Reasons: (1) m∠1 + m∠2 = 180° — Given/definition of supplementary; (2) m∠2 + m∠3 = 180° — same; (3) m∠1 + m∠2 = m∠2 + m∠3 — Substitution/Transitive; (4) m∠1 = m∠3 — Subtraction Property; (5) ∠1 ≅ ∠3 — definition of congruent angles.
12. Since ℓ ∥ m, ∠4 ≅ ∠8 (Corresponding Angles Postulate).
   - ∠6 and ∠8 form a linear pair, so m∠6 + m∠8 = 180° (Linear Pair Postulate).
   - Substituting m∠4 for m∠8 gives m∠4 + m∠6 = 180°, so ∠4 and ∠6 are supplementary. ∎
13. ∠1 = ∠4 = ∠5 = ∠8 = 110°; ∠2 = ∠3 = ∠6 = ∠7 = 70°.
14. (12 − 2)(180) = 1800°; regular 15-gon: 13 × 180 / 15 = 156°.
15. First argument: **valid** (it uses the contrapositive). Second: **invalid** (affirms the converse; the game could be cancelled for another reason).
16. 4(15) + 5 = 65 and 7(15) − 40 = 65, so the alternate interior angles are congruent, so the lines are parallel (converse).
17. Let the angles be A ≅ B with m∠A + m∠B = 180°. Substituting, 2m∠A = 180°, so m∠A = 90° = m∠B.
18. Linear pair angles x and y with x + y = 180°. Their bisectors make angles x/2 and y/2, adjacent, summing to (x + y)/2 = 90° (Angle Addition), so the bisectors are perpendicular.
19. Each exterior angle = 180° − interior angle. Sum = 3(180°) − 180° = 360°.
20. Let M be the midpoint of AB. If PA = PB, then △PAM ≅ △PBM by SSS, so ∠PMA ≅ ∠PMB; being a linear pair, each is 90°, so PM ⊥ AB and P lies on the perpendicular bisector. (SSS is Theorem 58.2.)
21. 5x = 180, x = 36 (angles 113° and 67°).
22. Vertical angles: ∠BOD = 70°; ∠AOD = ∠BOC = 180° − 70° = 110°.
23. Auxiliary line through E parallel to AB: 35° + 50° = 85°.
24. ∠BOC = 90° + ½(70°) = 125°.
25. See Section 57.8: a common transversal gives ∠1 ≅ ∠2 ≅ ∠3, so ℓ ∥ n by the converse of corresponding angles.
26. 2k + 3k + 4k = 180 → k = 20; 40°, 60°, 80°.
27. Let AB = AC, base angles ∠B = ∠C = b.
   - Extend BA to D; the exterior angle ∠DAC = ∠B + ∠C = 2b (exterior angle theorem).
   - Its bisector AE makes ∠DAE = b = ∠ABC, which are corresponding angles for transversal BD, so AE ∥ BC.
28. ∠ACD = ∠A + ∠B (exterior angle). ∠ECD = ½∠ACD, ∠EBC = ½∠B. In △EBC the exterior angle ∠ECD = ∠EBC + ∠BEC, so ∠BEC = ½(∠A + ∠B) − ½∠B = ½∠A.
29. 360 / 24 = 15 sides; sum = 13 × 180° = 2340°.
