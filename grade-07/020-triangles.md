# Chapter 20 — The Triangle and Its Properties
*Grade 7*

## Learning Goals
By the end of this chapter you will be able to:
- Draw and use **medians** and **altitudes**, and say where they fall in acute, right and obtuse triangles.
- State and prove the **angle sum property** and the **exterior angle property**.
- Apply the **triangle inequality** (sum of two sides > third side) to decide if a triangle exists and to bound a third side.
- Use the **Pythagorean theorem** and its **converse** in right-angled triangles, and recognise Pythagorean triples.
- Solve problems with algebra on angles and with ladders, diagonals and distances.

## Vocabulary
**triangle**, **vertex**, **median**, **centroid**, **altitude**, **orthocentre**, **interior / exterior angle**, **interior opposite angles**, **angle sum property**, **exterior angle property**, **triangle inequality**, **right-angled triangle**, **hypotenuse**, **legs**, **Pythagorean theorem**, **Pythagorean triple**, **converse**.

---

## 20.1 Medians and Altitudes

A triangle has 3 vertices, 3 sides and 3 angles. By sides it is **equilateral**, **isosceles** or **scalene**; by angles it is **acute**, **right** or **obtuse**.

### Median
A **median** joins a vertex to the **midpoint** of the opposite side. Every triangle has **three** medians, and they meet at one point inside the triangle, the **centroid** G.

![Medians](assets/ch020-medians.svg)

In the figure D, E, F are midpoints of BC, CA, AB and AD, BE, CF meet at G. The centroid divides each median in the ratio **2 : 1** from the vertex: AG : GD = 2 : 1. A median also splits the triangle into two parts of **equal area**. The centroid is the balance point of a triangular plate.

**Example 20.1.** If AG = 12, then GD = 6 and the median AD = 18.

### Altitude
An **altitude** is the perpendicular segment from a vertex to the line containing the opposite side. A triangle has **three** altitudes, which also meet in one point (the **orthocentre**).

![Altitudes](assets/ch020-altitudes.svg)

- In an **acute** triangle all altitudes lie **inside**.
- In a **right** triangle two altitudes are the **legs**; the third is inside.
- In an **obtuse** triangle two altitudes fall **outside** and the orthocentre lies outside.

**Example 20.2.** In an equilateral triangle the median, altitude and angle bisector from a vertex coincide.

---

## 20.2 The Angle Sum Property

**Theorem 20.1 (angle sum).** The three interior angles of a triangle add up to **180°**.

An experiment suggests it: cut off the three corners of any paper triangle and place them side by side; they fit on a straight line.

![Angle tear](assets/ch020-angle-tear.svg)

**Proof.** In △ABC, draw a line PQ through A parallel to BC.

![Angle sum proof](assets/ch020-angle-sum.svg)

- ∠PAB = ∠B (alternate angles, PQ ∥ BC, transversal AB).
- ∠QAC = ∠C (alternate angles, transversal AC).
- ∠PAB + ∠BAC + ∠QAC = 180° (angles on a straight line PQ).
- Conclude: **∠A + ∠B + ∠C = 180°**. ∎

**Example 20.3.** Two angles are 50° and 60°; the third is 180 − 110 = **70°**.

**Example 20.4.** Angles are in the ratio 2 : 3 : 4. 9 parts = 180°, each part 20°: **40°, 60°, 80°**.

**Example 20.5.** Angles (x + 10)°, (2x + 10)°, (3x + 10)°: 6x + 30 = 180, x = 25; angles **35°, 60°, 85°**.

**Consequences.**
- A triangle can have at most one right or obtuse angle.
- The two acute angles of a right triangle are complementary: 35° → 55°.
- Each angle of an equilateral triangle is 60°; in an isosceles triangle with apex 40°, each base angle is (180 − 40)/2 = 70°.

---

## 20.3 The Exterior Angle Property

Extend side BC to D. The angle ∠ACD is an **exterior angle** of the triangle; ∠A and ∠B are the **interior opposite angles**.

![Exterior angle](assets/ch020-exterior.svg)

**Theorem 20.2 (exterior angle).** An exterior angle of a triangle equals the **sum of its two interior opposite angles**: ∠ACD = ∠A + ∠B.

**Proof.** ∠ACB + ∠ACD = 180° (linear pair). ∠A + ∠B + ∠ACB = 180° (angle sum). Subtract: ∠ACD = ∠A + ∠B. ∎

An exterior angle is therefore **greater than either** interior opposite angle.

**Example 20.6.** ∠A = 50°, ∠B = 60°: the exterior angle at C is **110°**. (Check: ∠C = 70°, and 180 − 70 = 110.)

**Example 20.7.** An exterior angle is 120° and one interior opposite angle is 45°: the other is **75°**.

**Example 20.8 (algebra).** Interior opposite angles (x + 30)° and 2x°; exterior angle 4x°.

- 4x = 3x + 30 → x = 30
- The exterior angle is **120°**

**Example 20.9.** One exterior angle at *each* vertex sum to 360°. ext at A = ∠B + ∠C, at B = ∠A + ∠C, at C = ∠A + ∠B; adding gives 2(∠A + ∠B + ∠C) = 360°.

---

## 20.4 Sum of Two Sides: the Triangle Inequality

**Theorem 20.3.** The sum of the lengths of any two sides of a triangle is **greater than** the third side.

![Triangle inequality](assets/ch020-inequality.svg)

The straight route A → B is shorter than the detour via C. Equivalently, the difference of two sides is less than the third: |a − b| < c < a + b.

**Test for a triangle.** Add the **two shorter** sides; if the sum is bigger than the longest side, a triangle exists.

![Impossible triangle](assets/ch020-impossible.svg)

**Example 20.10.** 3, 4, 5: 3 + 4 = 7 > 5 → **yes**.

- 2, 3, 6: 2 + 3 = 5 < 6 → **no**
- 5, 7, 12: 5 + 7 = 12, not greater → **no** (it collapses to a straight segment)
- 6, 6, 11: 12 > 11 → **yes**

**Example 20.11 (range).** Two sides are 7 and 10. The third side x satisfies 10 − 7 < x < 10 + 7: **3 < x < 17**.

**Example 20.12.** An isosceles triangle has sides 4 and 9. The equal sides cannot be 4, 4 (4 + 4 < 9), so the sides are 9, 9, 4 and the perimeter is **22**.

**Proof sketch.** Extend BA to D so that AD = AC. Then △ACD is isosceles, ∠ACD = ∠ADC. Since ∠BCD > ∠ACD = ∠BDC, the side opposite the bigger angle is longer: BD > BC. But BD = BA + AC. So AB + AC > BC. ∎

---

## 20.5 Right-Angled Triangles and the Pythagorean Property

In a right-angled triangle the side opposite the right angle is the **hypotenuse** (the longest side); the other two are **legs**.

**Theorem 20.4 (Pythagoras).** In a right triangle with legs a, b and hypotenuse c: **a² + b² = c²**.

![Pythagoras squares](assets/ch020-pythagoras-squares.svg)

**Proof (rearranging squares).** Take four copies of the right triangle and put them in a square of side a + b in two ways. In the first, the leftover is two squares of areas a² and b². In the second, the leftover is one square of area c². The big square and the four triangles are the same in both, so c² = a² + b². ∎

![Pythagoras proof](assets/ch020-pythagoras-proof.svg)

Algebraic form: (a + b)² = 4(½ab) + c² → a² + 2ab + b² = 2ab + c² → a² + b² = c².

**Example 20.13.** Legs 6 and 8: c² = 36 + 64 = 100, **c = 10**.

**Example 20.14.** Hypotenuse 13, leg 5: other leg² = 169 − 25 = 144 → **12**.

**Example 20.15 (ladder).** A 13 ft ladder reaches 12 ft up a wall, so its foot is √(13² − 12²) = **5 ft** from the wall.

![Ladder](assets/ch020-ladder.svg)

**Example 20.16.** Diagonal of a 12 by 5 rectangle: √(144 + 25) = **13**. Diagonal of a square of side 6: 6√2 ≈ **8.49**.

**Example 20.17 (distance).** Walking 8 km east then 15 km north puts you √(64 + 225) = **17 km** from the start.

**Example 20.18 (equilateral).** Side 10: the altitude splits the base into 5 + 5, so h = √(100 − 25) = 5√3 ≈ 8.66; area = ½ · 10 · 8.66 ≈ **43.3**.

### Pythagorean triples
Whole numbers with a² + b² = c² are **Pythagorean triples**: (3, 4, 5), (5, 12, 13), (8, 15, 17), (7, 24, 25), (9, 40, 41). Multiples such as (6, 8, 10) are also triples. For m > 1, **(2m, m² − 1, m² + 1)** is a triple: m = 3 gives (6, 8, 10), m = 4 gives (8, 15, 17), m = 5 gives (10, 24, 26).

### The converse
**Theorem 20.5.** If a² + b² = c² for the sides of a triangle, then it is right-angled, with the right angle opposite c.

**Example 20.19.** 7, 24, 25: 49 + 576 = 625 = 25² → **right**. 6, 8, 11: 100 ≠ 121 → not right.

If a² + b² > c² (c longest) the triangle is **acute**; if a² + b² < c² it is **obtuse**: (7, 8, 9): 113 > 81 acute; (4, 5, 7): 41 < 49 obtuse.

---

## Common Mistakes
1. Using the Pythagorean theorem when the triangle is not known to be right-angled.
2. Putting a leg in place of the hypotenuse: c is the *longest* side, opposite the right angle.
3. Concluding that 5, 7, 12 forms a triangle because 5 + 7 ≥ 12. The sum must be strictly greater.
4. Checking only one pair of sides in the triangle inequality. Check the two smaller sides against the largest.
5. Computing c = a + b instead of √(a² + b²).
6. Mixing up median (to a *midpoint*) and altitude (*perpendicular*).
7. Forgetting that the exterior angle equals the sum of the **two opposite** interior angles, not all three.

---

## Practice Sets

### Level A — Skills
1. Two angles of a triangle are 50° and 60°. Find the third.
2. The angles of a triangle are in the ratio 2 : 3 : 4. Find them.
3. Find the exterior angle at C if ∠A = 50° and ∠B = 60°.
4. An exterior angle is 120° and one interior opposite angle is 45°. Find the other.
5. Can the sides form a triangle? (a) 3, 4, 5 (b) 2, 3, 6 (c) 5, 7, 12 (d) 6, 6, 11.
6. Two sides are 7 and 10. Between what values does the third side lie?
7. Find the hypotenuse if the legs are 6 and 8.
8. Find the missing leg: (a) hypotenuse 13, leg 5 (b) hypotenuse 25, leg 7.
9. Is the triangle right-angled? (a) 7, 24, 25 (b) 6, 8, 11 (c) 9, 40, 41.
10. G is the centroid and AG = 12. Find GD and AD.
11. Where does the altitude from the obtuse vertex fall? Where do the altitudes of a right triangle lie?
12. In a right triangle one acute angle is 35°. Find the other.
13. An isosceles triangle has apex angle 40°. Find the base angles.
14. Find each angle of an equilateral triangle and its exterior angle.
15. A triangle has angles 30°, 60°, 90°. Classify it by sides and by angles.

### Level B — Applications
16. Angles are (x + 10)°, (2x + 10)° and (3x + 10)°. Find them.
17. Interior opposite angles are (x + 30)° and 2x°, and the exterior angle is 4x°. Find x and the exterior angle.
18. A 17 ft ladder has its foot 8 ft from a wall. How high does it reach?
19. Find the diagonal of a 12 by 5 rectangle.
20. Find the diagonal of a square of side 6.
21. A hiker walks 8 km east and then 15 km north. How far from the start?
22. Find the altitude and the area of an equilateral triangle of side 10.
23. A triangle has sides 5, 12, 13. Find its area and the altitude to the hypotenuse.
24. Use (2m, m² − 1, m² + 1) with m = 4 to build a triple and verify it.
25. An isosceles triangle has equal sides 13 and base 10. Find its altitude and area.
26. Classify as right, acute or obtuse: (a) 5, 12, 14 (b) 7, 8, 9 (c) 9, 12, 15.
27. One angle of a triangle equals the sum of the other two. What kind of triangle is it?
28. Two sides of an isosceles triangle are 4 and 9. Find its perimeter.
29. A triangle has area 48 square units. A median splits it into two triangles: find their areas.

### Level C — Challenge / HOTS
30. Prove the angle sum property of a triangle.
31. Prove the exterior angle property.
32. Prove that the sum of two sides of a triangle is greater than the third (outline).
33. Prove the Pythagorean theorem using four copies of a right triangle in a square of side a + b.
34. In a triangle with angles 30°, 60°, 90° the shortest side is 5. Find the other two sides.
35. Find the median to the hypotenuse of the right triangle with legs 6 and 8. Compare it to the hypotenuse.
36. Prove the converse of the Pythagorean theorem (outline).
37. A 13 ft ladder stands with its foot 5 ft from a wall. The top slides down 4 ft. How far does the foot move?
38. Prove that one exterior angle at each vertex of a triangle sum to 360°.

---

## Chapter Summary
- A median joins a vertex to the midpoint of the opposite side; the three medians meet at the centroid (2 : 1). An altitude is perpendicular to the opposite side (or its extension).
- Angle sum: ∠A + ∠B + ∠C = 180°. Exterior angle = sum of the two interior opposite angles.
- Triangle inequality: the sum of any two sides is greater than the third; |a − b| < c < a + b.
- Right triangle: a² + b² = c². Its converse identifies right triangles; a² + b² > c² is acute and < c² is obtuse.
- Pythagorean triples: (3, 4, 5), (5, 12, 13), (8, 15, 17), (7, 24, 25).

---

## Answer Key
1. 70°.
2. 40°, 60°, 80°.
3. 50° + 60° = 110°.
4. 120° − 45° = 75°.
5. (a) yes (b) no (c) no (5 + 7 = 12) (d) yes.
6. 3 < x < 17.
7. 10.
8. (a) 12 (b) 24.
9. (a) yes (b) no (c) 81 + 1,600 = 1,681 = 41², yes.
10. GD = 6, AD = 18.
11. Outside the triangle (on the extension of the opposite side). In a right triangle two altitudes are the legs and the third lies inside.
12. 55°.
13. 70° each.
14. 60° each; exterior angle 120°.
15. Scalene and right-angled.
16. 6x + 30 = 180, x = 25: 35°, 60°, 85°.
17. 4x = 3x + 30 → x = 30; exterior angle 120°.
18. √(289 − 64) = 15 ft.
19. 13.
20. 6√2 ≈ 8.49.
21. 17 km.
22. h = 5√3 ≈ 8.66; area ≈ 43.3.
23. Right triangle: area = ½ · 5 · 12 = 30; ½ · 13 · h = 30 → h = 60/13 ≈ 4.62.
24. m = 4: (8, 15, 17): 64 + 225 = 289 ✓.
25. Altitude to the base: √(169 − 25) = 12; area = ½ · 10 · 12 = 60.
26. (a) 25 + 144 = 169 < 196: obtuse (b) 49 + 64 = 113 > 81: acute (c) 81 + 144 = 225: right.
27. A = B + C and A + B + C = 180 give 2A = 180, A = 90°: right-angled.
28. The sides are 9, 9, 4: perimeter 22 (4, 4, 9 violates the inequality).
29. 24 square units each (equal bases, same height).
30. See §76.2: draw PQ ∥ BC through A; alternate angles give ∠B and ∠C at A; the three angles on line PQ sum to 180°.
31. ∠ACB + ∠ACD = 180° and ∠A + ∠B + ∠ACB = 180°; subtract.
32. Extend BA to D with AD = AC; ∠BCD > ∠ACD = ∠ADC; so BD > BC; BD = BA + AC.
33. (a + b)² = 4(½ab) + c² → a² + b² = c² (see §76.5).
34. 30–60–90: the hypotenuse is twice the shortest side = 10; the other leg = √(100 − 25) = 5√3 ≈ 8.66.
35. Hypotenuse = 10; the median to the hypotenuse is 5, half of the hypotenuse.
36. Draw a right triangle with legs a and b; its hypotenuse c′ satisfies c′² = a² + b² = c², so c′ = c; the two triangles are congruent by SSS, so the original has a right angle opposite c.
37. Top height 12 → 8. Foot distance = √(169 − 64) = √105 ≈ 10.25 ft; it moves ≈ 10.25 − 5 = 5.25 ft.
38. Exterior angles: (∠B + ∠C) + (∠A + ∠C) + (∠A + ∠B) = 2 × 180° = 360°.
