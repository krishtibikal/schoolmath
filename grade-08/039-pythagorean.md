# Chapter 39 — Pythagorean Theorem and Applications
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- State the **Pythagorean Theorem** and explain a proof of it.
- Use it to find an unknown **hypotenuse** or **leg** of a right triangle.
- Use the **converse** to decide whether a triangle is right, acute or obtuse.
- Solve real-world problems in two and three dimensions.
- Find the **distance between two points** in the coordinate plane.
- Recognize common **Pythagorean triples**.
- Give a similar-triangles proof and Garfield's trapezium proof of the theorem, and prove its converse.
- Generate **Pythagorean triplets** from (2m, m² − 1, m² + 1) and (m² − n², 2mn, m² + n²).
- Use the 45°–45°–90° and 30°–60°–90° triangles, and apply the theorem to rhombuses, trapezia and the square-root spiral.

## Vocabulary
Additional terms: **Pythagorean triplet**, **altitude**, **similar triangles**, **square-root spiral**, **isosceles trapezium**.

**right triangle**, **legs**, **hypotenuse**, **Pythagorean Theorem**, **converse**, **Pythagorean triple**, **distance**, **square root**, **diagonal**, **slant height**.

---

## 39.1 The Pythagorean Theorem

In a **right triangle** the two sides that form the right angle are the **legs** (a and b). The side opposite the right angle, always the longest, is the **hypotenuse** (c).

> **Pythagorean Theorem:** a² + b² = c²

The area of the square on the hypotenuse equals the sum of the areas of the squares on the two legs.

![Squares on the sides of a 3-4-5 triangle](assets/ch039-squares.svg)

For legs 3 and 4: 3² + 4² = 9 + 16 = 25 = 5². The squares have areas 9, 16 and 25.

---

## 39.2 Why It Works: A Proof (8.G.B.6)

Take four copies of a right triangle with legs a, b and hypotenuse c. Arrange them inside a big square of side **a + b** in two ways.

![Rearrangement proof](assets/ch039-proof.svg)

- **Left arrangement:** the leftover space is two squares, a² and b².
- **Right arrangement:** the leftover space is one tilted square with side c (each of its sides is a hypotenuse), area c².

The big square and the four triangles are identical in both pictures, so the leftover areas are equal:

**a² + b² = c²**.

**Algebra version:** the big square has area (a + b)² = a² + 2ab + b². It is also c² + 4 · (½ab) = c² + 2ab. So a² + 2ab + b² = c² + 2ab, and subtracting 2ab leaves a² + b² = c².

---

## 39.3 Finding Unknown Sides (8.G.B.7)

**Finding the hypotenuse:** add the squares of the legs, then take the square root.

**Example 39.1.** Legs 6 and 8: c² = 36 + 64 = 100, so **c = 10**.

**Example 39.2.** Legs 5 and 7: c² = 25 + 49 = 74, so c = √74 ≈ **8.60** (since 8.6² = 73.96).

**Finding a leg:** subtract the square of the known leg from c².

**Example 39.3.** Hypotenuse 13, one leg 5: a² = 169 − 25 = 144, so **a = 12**.

**Example 39.4.** Hypotenuse 10, one leg 7: a² = 100 − 49 = 51, a = √51 ≈ **7.14**.

**Check:** the hypotenuse must be longer than either leg. If you get a "hypotenuse" shorter than a leg, you added when you should have subtracted (or vice versa).

### Pythagorean triples
Three whole numbers with a² + b² = c² are a **Pythagorean triple**. Multiples of a triple are also triples.

| Basic triple | Check | Multiples |
|---|---|---|
| 3, 4, 5 | 9 + 16 = 25 | 6-8-10, 9-12-15, 30-40-50 |
| 5, 12, 13 | 25 + 144 = 169 | 10-24-26 |
| 8, 15, 17 | 64 + 225 = 289 | 16-30-34 |
| 7, 24, 25 | 49 + 576 = 625 | 14-48-50 |

---

## 39.4 The Converse: Is the Triangle Right? (8.G.B.6)

**Converse:** if the sides of a triangle satisfy a² + b² = c² (c the longest), then the triangle is a **right triangle**.

More generally, comparing c² with a² + b²:
- c² = a² + b² → **right**
- c² < a² + b² → **acute** (all angles less than 90°)
- c² > a² + b² → **obtuse** (one angle greater than 90°)

![Classifying triangles](assets/ch039-converse.svg)

**Example 39.5.** Is a triangle with sides 9, 12, 15 a right triangle? 9² + 12² = 81 + 144 = 225 = 15² → **yes**.

**Example 39.6.** Sides 4, 5, 6: 16 + 25 = 41 vs.

- 6² = 36.
- Since 36 < 41 → **acute**.
- Sides 2, 3, 4: 4 + 9 = 13 < 16 → **obtuse**.

---

## 39.5 Applications

**Example 39.7 (ladder).** A 13 ft ladder leans against a wall with its base 5 ft from the wall. How high does it reach?
5² + h² = 13² → h² = 144 → **h = 12 ft**.

![Ladder](assets/ch039-ladder.svg)

**Example 39.8 (diagonal of a rectangle).** A screen is 16 in wide and 12 in high. Its diagonal is √(16² + 12²) = √400 = **20 in**.

**Example 39.9 (navigation).** A boat sails 9 km east, then 12 km north. Straight-line distance from start: √(81 + 144) = √225 = **15 km**.

**Example 39.10 (diagonal of a square).** A square with side s has diagonal d with d² = s² + s² = 2s², so **d = s√2**. For s = 90 ft (baseball diamond) from home plate to second base: 90√2 ≈ **127.3 ft**.

**Example 39.10b (height of an isosceles triangle).** An isosceles triangle has two sides of 10 and a base of 12.

- The height drops to the midpoint of the base, splitting it into 6 and 6. Height: h² = 10² − 6² = 64 → **h = 8**.
- Area = ½ · 12 · 8 = **48**.

**Example 39.10c (equilateral triangle).** Side 10: the height splits the base into 5 and 5, so h = √(100 − 25) = √75 = 5√3 ≈ **8.66**, and the area is ½ · 10 · 8.66 ≈ **43.3**.

**Strategy for word problems:** (1) draw and label a right triangle; (2) decide whether the unknown is a leg or the hypotenuse; (3) write a² + b² = c² with the numbers in the right places; (4) solve; (5) check that the answer is reasonable (hypotenuse longest) and include units.

---

## 39.6 Distance in the Coordinate Plane (8.G.B.8)

To find the distance between A(x₁, y₁) and B(x₂, y₂), draw a right triangle whose legs are the horizontal and vertical differences. The hypotenuse is the distance:

**d = √[(x₂ − x₁)² + (y₂ − y₁)²]**

![Distance between two points](assets/ch039-distance.svg)

**Example 39.11.** A(1, 2) and B(7, 10): horizontal leg 6, vertical leg 8: d = √(36 + 64) = **10**.

**Example 39.12.** C(−3, 4) and D(2, −8): horizontal leg 2 − (−3) = 5, vertical leg |−8 − 4| = 12: d = √(25 + 144) = **13**.

**Check for a right angle with distances.** A(1, 1), B(4, 5), C(8, 2): AB = 5, BC = 5, AC = √50. Since 5² + 5² = 50 = AC², there is a right angle at B.

---

## 39.7 Three Dimensions (8.G.B.7)

Use the theorem twice.

**Example 39.13 (space diagonal of a box).** A box is 12 long, 4 wide, 3 high.
- Floor diagonal: 12² + 4² = 160.
- Space diagonal: d² = 160 + 3² = 169 → **d = 13**.
In general **d = √(l² + w² + h²)**.

![Box diagonal](assets/ch039-box.svg)

**Example 39.14 (cone slant height).** A cone has radius 5 and height 12. The slant height is the hypotenuse: √(5² + 12²) = **13**.

**Example 39.15.** Can a 30 in rod fit in a box 20 × 16 × 12 in? Space diagonal = √(400 + 256 + 144) = √800 ≈ 28.3 in < 30 → **no**.

---

## 39.8 Two More Proofs

### Proof by similar triangles
In right △ABC (right angle at C, hypotenuse c = AB = x + y), draw the altitude CD to AB. Then △ACD ~ △ABC and △CBD ~ △ABC (AA, they share an angle and each has a right angle). From the ratios of corresponding sides:

b/c = x/b ⇒ b² = c·x, a/c = y/a ⇒ a² = c·y, and also h² = x·y.

Add: a² + b² = c(x + y) = c². ∎

![Altitude to the hypotenuse and the similar-triangle proof](assets/ch039-altitude.svg)

### Garfield's trapezium proof
Place two copies of a right triangle (legs a, b, hypotenuse c) so that their hypotenuses make a third right triangle with legs c and c. The figure is a trapezium with parallel sides a and b and height a + b.

Area of trapezium = ½(a + b)(a + b). Area of three triangles = ½ab + ½ab + ½c². Equate: ½(a² + 2ab + b²) = ab + ½c², so a² + b² = c². ∎

![Garfield's trapezium proof](assets/ch039-garfield.svg)

### Proof of the converse
If a² + b² = c² in △ABC, build a right triangle PQR with legs a and b. By the theorem its hypotenuse is √(a² + b²) = c. So △ABC and △PQR have three equal sides and are congruent (SSS); △ABC therefore has a right angle opposite c. ∎

## 39.9 Generating Pythagorean Triplets

For any natural number m > 1, **(2m, m² − 1, m² + 1)** is a triplet, because (m² + 1)² = (m² − 1)² + (2m)². More generally for m > n, **(m² − n², 2mn, m² + n²)** is a triplet.

**Example 39.16.** m = 6 gives (12, 35, 37): 144 + 1225 = 1369 = 37² ✓. With m = 4, n = 1: (15, 8, 17) ✓.

## 39.10 Two Special Right Triangles

- **45°–45°–90°:** legs x, x, hypotenuse x√2.
- **30°–60°–90°:** sides x, x√3, 2x (half of an equilateral triangle of side 2x cut along its altitude).

![The 45-45-90 and 30-60-90 triangles](assets/ch039-special.svg)

**Example 39.17.** A square has diagonal 10 cm: leg x = 10/√2 = 5√2 ≈ 7.07 cm. An equilateral triangle of side 12 has height 6√3 ≈ 10.39 (since 12 = 2x, x = 6).

## 39.11 More Applications

**Rhombus.** The diagonals bisect each other at right angles, so each side is the hypotenuse of a triangle with legs half the diagonals. Diagonals 16 and 12 give side √(8² + 6²) = 10.

![Rhombus with diagonals 16 and 12](assets/ch039-rhombus.svg)

**Isosceles trapezium.** Drop perpendiculars from the shorter base to the longer one. Parallel sides 10 and 22 and legs 10: each cut-off piece is (22 − 10)/2 = 6, so height = √(10² − 6²) = 8 and area = ½(10 + 22)(8) = 128.

**Square-root spiral.** Start with a right triangle with legs 1 and 1 (hypotenuse √2). Then build a new right triangle on each hypotenuse with a leg of 1: its hypotenuse is √3, then √4 = 2, √5, … Each hypotenuse is √(k + 1) after k steps. This is how √2, √3, √5 are located on a number line.

![Square-root spiral](assets/ch039-spiral.svg)

---

## Common Mistakes
1. Using a² + b² = c² when c is not the hypotenuse. c must be opposite the right angle (the longest side).
2. Forgetting the final square root (answering 100 instead of 10).
3. Writing (a + b)² = a² + b² — the cross term 2ab is missing.
4. Subtracting legs instead of squares when finding the third side: 13 − 5 ≠ 12 in general; use 13² − 5².
5. Applying the theorem to triangles that are not right triangles (use the converse test first).
6. In the distance formula, mixing x- and y-differences or forgetting to square negative differences.

---

## Practice Sets

### Level A — Skills
1. Find the hypotenuse: (a) legs 9 and 12 (b) legs 7 and 24 (c) legs 4 and 6 (round to hundredths).
2. Find the missing leg: (a) c = 17, a = 8 (b) c = 10, a = 7 (round to hundredths) (c) c = 26, a = 10.
3. Which are Pythagorean triples? (a) 9, 12, 15 (b) 6, 8, 11 (c) 20, 21, 29 (d) 10, 24, 26.
4. Classify as acute, right or obtuse: (a) 5, 6, 7 (b) 7, 24, 25 (c) 4, 5, 7 (d) 8, 15, 17.
5. Find the distance between: (a) (0, 0) and (−5, 12) (b) (1, 1) and (4, 5) (c) (−2, 3) and (6, −3).
6. A square has a diagonal of 10 cm. Find its side length (exact and rounded to hundredths).
7. Find the hypotenuse of a right triangle with legs 1.5 and 2.
8. Show that a triangle with sides 0.6, 0.8 and 1.0 is a right triangle.

### Level B — Applications
9. A 25 ft ladder has its base 7 ft from a wall. How high up the wall does it reach?
10. A TV screen is 32 in wide and 24 in high. What is the diagonal?
11. A boat sails 9 km east then 12 km north. How far is it from the start?
12. A ramp is 6.5 m long and rises 1.5 m. How long is the horizontal run (to the nearest hundredth)?
13. A rectangle has a diagonal of 17 and one side of 8. Find its other side and its area.
14. Find the space diagonal of a 6 × 8 × 24 box.
15. A cone has radius 9 and height 12. Find its slant height.

### Level C — Challenge
16. Show that A(1, 1), B(4, 5), C(8, 2) form a right triangle. Where is the right angle?
17. Use (m² − n², 2mn, m² + n²) with m = 5 and n = 2 to produce a Pythagorean triple and verify it.
18. A right triangle has legs √2 and √7. Find the hypotenuse.
19. A 10 ft ladder leans against a wall with its top 8 ft up. The top slides down 1 ft. How far does the base move out? (Round to hundredths.)

### Level D — Extension
20. Use (2m, m² − 1, m² + 1) with m = 7 to write a Pythagorean triplet and check it.
21. Write the triplet from m = 5, n = 3 in (m² − n², 2mn, m² + n²). Is it primitive?
22. A square has diagonal 14 cm. Find its side and area.
23. An equilateral triangle has side 8 cm. Find its height and area.
24. In a right triangle with legs 6 and 8, the altitude to the hypotenuse divides the hypotenuse into x and y. Find x, y and the altitude.
25. A rhombus has diagonals 30 cm and 16 cm. Find its side and perimeter.
26. An isosceles trapezium has parallel sides 14 and 30 and legs 10. Find its height and area.
27. Prove the Pythagorean theorem using Garfield's trapezium.
28. Prove the converse: if a² + b² = c² then the triangle is right-angled.
29. Show how to locate √5 on the number line.
30. (HOTS) A 30°–60°–90° triangle has hypotenuse 18. Find the other two sides.

---

## Chapter Summary
- **Proofs:** similar triangles (b² = cx, a² = cy), Garfield's trapezium, and rearranged squares all give a² + b² = c². The converse follows by SSS congruence.
- **Triplets:** (2m, m² − 1, m² + 1) and (m² − n², 2mn, m² + n²).
- **Special triangles:** 45-45-90 → x, x, x√2; 30-60-90 → x, x√3, 2x.
- Rhombus side = √((d₁/2)² + (d₂/2)²); trapezium height from the half-difference of the bases.
- In a right triangle, **a² + b² = c²** (c = hypotenuse).
- Missing hypotenuse: c = √(a² + b²). Missing leg: a = √(c² − b²).
- **Converse:** if a² + b² = c², the triangle is right; c² < a² + b² acute; c² > a² + b² obtuse.
- Distance in the plane: d = √[(x₂ − x₁)² + (y₂ − y₁)²].
- 3D: box diagonal d = √(l² + w² + h²); apply the theorem twice.
- Common triples: 3-4-5, 5-12-13, 8-15-17, 7-24-25 and their multiples.

---

## Answer Key
1. (a) 15 (b) 25 (c) √52 ≈ 7.21.
2. (a) √(289 − 64) = √225 = 15 (b) √51 ≈ 7.14 (c) √(676 − 100) = √576 = 24.
3. (a) yes (81 + 144 = 225) (b) no (36 + 64 = 100 ≠ 121) (c) yes (400 + 441 = 841) (d) yes (100 + 576 = 676).
4. (a) 25 + 36 = 61 > 49: acute (b) right (c) 16 + 25 = 41 < 49: obtuse (d) right.
5. (a) 13 (b) 5 (c) √(64 + 36) = 10.
6. 2s² = 100 → s = √50 = 5√2 ≈ 7.07 cm.
7. √(2.25 + 4) = √6.25 = 2.5.
8. 0.36 + 0.64 = 1.00 = 1² → right triangle.
9. √(625 − 49) = √576 = 24 ft.
10. √(1024 + 576) = √1600 = 40 in.
11. 15 km.
12. √(42.25 − 2.25) = √40 ≈ 6.32 m.
13. √(289 − 64) = 15; area = 8 × 15 = 120.
14. √(36 + 64 + 576) = √676 = 26.
15. √(81 + 144) = 15.
16. AB = √(9 + 16) = 5, BC = √(16 + 9) = 5, AC = √(49 + 1) = √50. 5² + 5² = 50 = AC², so the right angle is at B.
17. (21, 20, 29): 441 + 400 = 841 = 29² ✓.
18. √(2 + 7) = √9 = 3.
19. Original base: √(100 − 64) = 6. New height 7: base = √(100 − 49) = √51 ≈ 7.14. Moves out 7.14 − 6 ≈ 1.14 ft.
20. (14, 48, 50): 196 + 2304 = 2500 = 50² ✓.
21. (25 − 9, 2·15, 25 + 9) = (16, 30, 34): 256 + 900 = 1156 = 34² ✓. Not primitive (all divisible by 2; it is 2 × (8, 15, 17)).
22. Side = 14/√2 = 7√2 ≈ 9.90 cm; area = 98 cm² (= d²/2).
23. Half base 4, height = √(64 − 16) = 4√3 ≈ 6.93 cm; area = ½ · 8 · 4√3 = 16√3 ≈ 27.71 cm².
24. Hypotenuse 10; x = 6²/10 = 3.6, y = 8²/10 = 6.4; h = √(3.6 × 6.4) = 4.8 (also 6 × 8 ÷ 10 = 4.8).
25. Half-diagonals 15 and 8: side = √(225 + 64) = 17 cm; perimeter 68 cm.
26. Cut-off piece = (30 − 14)/2 = 8; height = √(100 − 64) = 6; area = ½(14 + 30)(6) = 132.
27. See the figure: trapezium (parallel sides a, b; height a + b) has area ½(a + b)² = ½a² + ab + ½b².
   - It is also three triangles: ½ab + ½ab + ½c².
   - Equate: ½a² + ½b² = ½c² ⇒ a² + b² = c².
28. Given a² + b² = c² in △ABC. Draw right triangle PQR with legs a, b; its hypotenuse is √(a² + b²) = c. Then △ABC ≅ △PQR by SSS, so △ABC has a right angle opposite c.
29. √5 = hypotenuse of a right triangle with legs 2 and 1. On the number line mark 2, draw a perpendicular of length 1 at that point, join 0 to its top, and swing an arc of that length onto the line.
30. Short side 9; long side 9√3 ≈ 15.59.
