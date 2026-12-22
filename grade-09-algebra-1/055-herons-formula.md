# Chapter 55 — Heron's Formula
*Grade 9 · Algebra I*

## Learning Goals
By the end of this chapter you will be able to:
- Find the area of a triangle from its three side lengths using **Heron's formula** A = √(s(s − a)(s − b)(s − c)).
- Derive Heron's formula from the base-times-height formula and the Pythagorean theorem.
- Use the **semi-perimeter** and check the triangle inequality before computing.
- Find the area of **quadrilaterals** (and other polygons) by splitting them into triangles along a diagonal.
- Use the special-case formulas for **equilateral** (√3/4 · a²) and **isosceles** triangles, and for the **rhombus**/**parallelogram** by splitting along a diagonal.
- Find an altitude (height) or the inradius when only the sides are known.
- Solve real-world problems (land area, cost of painting, sign boards).

## Vocabulary
**perimeter**, **semi-perimeter (s)**, **altitude (height)**, **Heron's formula**, **triangle inequality**, **equilateral triangle**, **isosceles triangle**, **rhombus**, **parallelogram**, **diagonal**, **inradius**, **cyclic quadrilateral**.

---

## 55.1 The Problem Heron Solved

You already know that the area of a triangle is **½ × base × height**. But what if you are given only the three **sides** — say a triangular plot of land with sides 13 m, 14 m and 15 m — and cannot measure the height easily? In the 1st century CE the Greek mathematician **Heron of Alexandria** recorded a formula that gives the area directly from the sides. (The result seems to be older: Archimedes knew it, and Indian mathematicians such as Brahmagupta extended it.)

**Heron's formula.** For a triangle with sides a, b, c and **semi-perimeter** s = (a + b + c)/2,

**Area = √( s (s − a)(s − b)(s − c) ).**

**Example 55.1.** a = 13, b = 14, c = 15.
- s = (13 + 14 + 15)/2 = 21.
- s − a = 8, s − b = 7, s − c = 6.
- Area = √(21 · 8 · 7 · 6) = √7056 = **84**.

![13-14-15 triangle](assets/ch055-triangle-13-14-15.svg)

Check using ½ · base · height: with base 14 the height must be 12, and ½ · 14 · 12 = 84 ✓ (12 is the altitude of this triangle; you can verify 5² + 12² = 13² and 9² + 12² = 15²).

**Units.** Sides in cm give area in cm²; sides in m give m².

**A good habit:** keep factors separate and look for perfect squares before multiplying. √(21·8·7·6) = √(3·7 · 2·4 · 7 · 2·3) = √(2²·3²·7²·2²) = 2·3·7·2 = 84.

---

## 55.2 Why It Works (Derivation)

Let triangle ABC have sides BC = a, AC = c and AB = b. Take AB as the base (length b) and draw the altitude CD = h from C to the base. Let x = AD be the distance from A to the foot D.

![Derivation](assets/ch055-derivation.svg)

**Step 1: find x.** The altitude splits the figure into two right triangles. Using the Pythagorean theorem in both:

c² = x² + h² and a² = (b − x)² + h².

Subtract: c² − a² = x² − (b − x)² = 2bx − b², so

**x = (b² + c² − a²) / (2b).**

**Step 2: find h².** From the first right triangle, h² = c² − x² = (c − x)(c + x).

- c − x = (2bc − b² − c² + a²)/(2b) = (a² − (b − c)²)/(2b) = (a − b + c)(a + b − c)/(2b).
- c + x = (2bc + b² + c² − a²)/(2b) = ((b + c)² − a²)/(2b) = (b + c − a)(b + c + a)/(2b).

So h² = (a + b + c)(−a + b + c)(a − b + c)(a + b − c) / (4b²).

**Step 3: area.** A = ½ b h, so A² = b²h²/4:

A² = (a + b + c)(−a + b + c)(a − b + c)(a + b − c) / 16.

Now substitute a + b + c = 2s, −a + b + c = 2(s − a), a − b + c = 2(s − b), a + b − c = 2(s − c). The four factors give 2s · 2(s − a) · 2(s − b) · 2(s − c) = 16 s(s − a)(s − b)(s − c). Dividing by 16:

**A² = s(s − a)(s − b)(s − c).** ∎

*Remark.* This derivation assumed the foot of the altitude lies at distance x along the base; the algebra also works when x is negative or larger than b (obtuse triangles), so Heron's formula holds for **every** triangle.

**Expanded form.** 16A² = 2a²b² + 2b²c² + 2c²a² − a⁴ − b⁴ − c⁴. (Useful to check the identity, and to see that it is symmetric in a, b, c.)

---

## 55.3 Using Heron's Formula Step by Step

1. Check that the three lengths can form a triangle (the sum of any two sides is greater than the third).
2. Compute s = (a + b + c)/2.
3. Compute s − a, s − b, s − c (all must be positive).
4. Multiply four numbers and take the square root.

**Triangle inequality check.** If s − c = 0 the "triangle" is flat: a = 3, b = 4, c = 7 gives s = 7 and area √(7 · 4 · 3 · 0) = 0 — the three points lie on a line. If any of s − a, s − b, s − c is negative there is no triangle at all.

**Example 55.2.** Sides 7, 24, 25: s = 28; A = √(28 · 21 · 4 · 3) = √7056 = **84** (a right triangle: ½ · 7 · 24 = 84 ✓).

**Example 55.3 (a sign board).** A triangular sign has sides 122 cm, 22 cm and 120 cm. Find its area.
s = 264/2 = 132. s − a = 10, s − b = 110, s − c = 12.
A = √(132 · 10 · 110 · 12) = √1,742,400 = **1,320 cm²**.
*Factor method:* 132 · 10 · 110 · 12 = (11·12)(10)(11·10)(12) = 11² · 12² · 10² → 11 · 12 · 10 = 1,320 ✓.

**Example 55.4 (sides given by ratio).** A triangle has perimeter 540 cm and sides in the ratio 12 : 17 : 25. Find its area.
Sum of ratio = 54, so one part = 10 cm: sides 120, 170, 250. s = 270.
A = √(270 · 150 · 100 · 20) = √81,000,000 = **9,000 cm²**.

**Example 55.5 (cost problem).** A triangular field has sides 52 m, 56 m, 60 m. Grass seed costs ₹ 4 per m². Find the cost to seed it.
s = 84; A = √(84 · 32 · 28 · 24) = √1,806,336 = 1,344 m². Cost = 1,344 × 4 = **₹ 5,376**.

**Example 55.6 (altitude from the area).** For the 13-14-15 triangle, the altitude to the side of length 15 satisfies ½ · 15 · h = 84, so h = 168/15 = **11.2**. In general, the altitude to side a is **h_a = 2A/a**.

**Example 55.7 (inradius).** The area also equals r · s, where r is the radius of the inscribed circle (split the triangle into three triangles with height r on each side: A = ½r(a + b + c) = rs). For the 13-14-15 triangle r = 84/21 = **4**.

---

## 55.4 Special Triangles

### Equilateral triangle
If a = b = c, then s = 3a/2 and s − a = a/2:

A = √(3a/2 · (a/2)³) = √(3a⁴/16) = **(√3/4) a²**.

**Example 55.8.** Side 8 cm: A = (√3/4)(64) = 16√3 ≈ **27.71 cm²**.

**Example 55.9.** An equilateral triangle has area 36√3 cm². Find its side: (√3/4)a² = 36√3 → a² = 144 → **a = 12 cm**.

### Isosceles triangle
Two equal sides a and base b: s = (2a + b)/2, s − a = b/2, s − b = (2a − b)/2:

A = √( (2a + b)/2 · (b/2)² · (2a − b)/2 ) = (b/4) √(4a² − b²).

![Special triangles](assets/ch055-special-triangles.svg)

The same follows from the altitude: h = √(a² − b²/4), A = ½ b h.

**Example 55.10.** a = 13, b = 10: A = (10/4)√(676 − 100) = 2.5 × 24 = **60 cm²**.
**Example 55.11.** An isosceles triangle has perimeter 30 cm and base 12 cm.

- Equal sides = (30 − 12)/2 = 9
- A = (12/4)√(324 − 144) = 3√180 = 3 · 6√5 = **18√5 ≈ 40.25 cm²**

---

## 55.5 Area of a Quadrilateral

Any quadrilateral can be cut along a diagonal into two triangles. If you know all four sides **and one diagonal** (or a right angle that gives the diagonal), use Heron's formula for each triangle and add.

![Quadrilateral](assets/ch055-quadrilateral.svg)

**Example 55.12.** In quadrilateral ABCD, AB = 5, BC = 12, CD = 14, DA = 15 and ∠B = 90°. Find the area.
- Diagonal AC = √(25 + 144) = 13 (right triangle ABC): Area ABC = ½ · 5 · 12 = 30.
- Triangle ACD has sides 13, 14, 15: area 84 (Example 55.1).
- Total: **30 + 84 = 114 square units**.

**Example 55.13.** AB = 7, BC = 24, ∠B = 90°, CD = 15, DA = 20.

- AC = 25
- Triangle ABC: ½ · 7 · 24 = 84
- Triangle ACD: sides 25, 15, 20 → s = 30
- A = √(30 · 5 · 15 · 10) = √22,500 = 150
- Total **234**

### Rhombus and parallelogram
A diagonal of a parallelogram splits it into two **congruent** triangles, so the area is **2 × (area of one triangle)**.

![Rhombus](assets/ch055-rhombus.svg)

**Example 55.14 (rhombus).** Side 5 and one diagonal 8.

- The triangle has sides 5, 5, 8 so A = (8/4)√(100 − 64) = 2 · 6 = 12
- Rhombus = **24**
- (Check with ½·d₁·d₂: the other diagonal is 6, ½·8·6 = 24 ✓.)

**Example 55.15 (parallelogram).** Sides 26 and 28, one diagonal 30.

- Triangle (26, 28, 30): s = 42, A = √(42 · 16 · 14 · 12) = √112,896 = 336
- Parallelogram = 2 · 336 = **672**

**Example 55.16 (field with many sides).** Any polygon can be cut into triangles by drawing diagonals from one vertex; add the triangle areas. A surveyor measures the three diagonals and edges and applies Heron's formula to each triangle.

---

## 55.6 Extensions

### Triangles with a fixed perimeter: the equilateral one is largest
Let s be fixed. By the AM-GM inequality, (s − a)(s − b)(s − c) ≤ ((s − a + s − b + s − c)/3)³ = (s/3)³, since the three factors add up to 3s − 2s = s. Therefore

A ≤ √(s · s³/27) = s²/(3√3),

with equality exactly when s − a = s − b = s − c, i.e. a = b = c. *Among all triangles with a given perimeter, the equilateral triangle has the largest area.* Example (perimeter 36): equilateral (12,12,12) → 62.35; (13,13,10) → 60; (10,12,14) → 58.79.

### Brahmagupta's formula (cyclic quadrilaterals)
For a quadrilateral inscribed in a circle with sides a, b, c, d and semi-perimeter s,

A = √((s − a)(s − b)(s − c)(s − d)).

Check: a 3 × 4 rectangle (it is cyclic) has s = 7 and A = √(4 · 3 · 4 · 3) = 12 ✓. Setting d = 0 gives Heron's formula for a triangle.

---

## Common Mistakes
1. Using the perimeter instead of the semi-perimeter: s is **half** the perimeter.
2. Forgetting to square-root at the end.
3. Mixing units (cm with m).
4. Applying Heron's formula to lengths that do not form a triangle (one of s − a, s − b, s − c is zero or negative).
5. Arithmetic slips in the product — always factor first.
6. Splitting a quadrilateral along a diagonal whose length is not known.
7. Writing the isosceles formula with the base and an equal side swapped.

---

## Practice Sets

### Level A — Skills
1. Check that each set of lengths forms a triangle, then find its area: (a) 9, 10, 17 (b) 13, 14, 15 (c) 7, 24, 25 (d) 18, 24, 30.
2. Find the semi-perimeter and area of a triangle with sides 17 cm, 25 cm and 26 cm.
3. An equilateral triangle has side 12 cm. Find its area (leave the answer in terms of √3).
4. An equilateral triangle has area 16√3 cm². Find its perimeter.
5. Find the area of an isosceles triangle with equal sides 13 cm and base 10 cm.
6. A triangle has sides 3 cm, 4 cm, 7 cm. What does Heron's formula give and what does that mean?
7. Find the altitude to the longest side of the triangle with sides 13, 14, 15.
8. Find the inradius of the triangle with sides 18, 24, 30.

### Level B — Applications
9. A triangular park has sides 40 m, 32 m, 24 m. Find its area and the cost of planting grass at ₹ 12 per m².
10. A triangle has perimeter 540 m and sides in the ratio 12 : 17 : 25. Find its area.
11. A signboard is an isosceles triangle with equal sides 9 cm and perimeter 30 cm. Find its area.
12. A triangular field has sides 52 m, 56 m and 60 m. Find the cost of fencing at ₹ 40 per metre and of levelling at ₹ 3 per m².
13. Find the area of quadrilateral ABCD with AB = 5, BC = 12, CD = 14, DA = 15 and ∠B = 90°.
14. Find the area of a rhombus with side 5 cm and one diagonal 8 cm, and the length of the other diagonal.
15. A parallelogram has sides 26 cm and 28 cm and one diagonal 30 cm. Find its area and the distance between the two 28 cm sides.
16. A triangle has perimeter 150 cm and sides in the ratio 5 : 12 : 13. Find its area.

### Level C — Challenge / HOTS
17. Show that Heron's formula gives 0 for any "triangle" whose largest side equals the sum of the other two.
18. A triangle has sides a = 120, b = 170, c = 250 mm. Find the altitude to the longest side.
19. Prove that for an equilateral triangle of side a, Heron's formula reduces to (√3/4)a².
20. Among triangles of perimeter 36 cm, compare the area of the equilateral triangle with the isosceles triangles (13, 13, 10) and (10, 12, 14). Which is largest? Explain using AM–GM.
21. The sides of a right triangle are 9, 40, 41. Verify Heron's formula gives ½ × 9 × 40.
22. Prove that the inradius of a right triangle with legs p, q and hypotenuse h is r = (p + q − h)/2.
23. If s is the semi-perimeter, show that (s − a) + (s − b) + (s − c) = s, and use this to explain why equal values maximize the product.
24. A plot ABCD has AB = 9 m, BC = 40 m, CD = 28 m, DA = 15 m and ∠B = 90°. Find its area.

---

## Chapter Summary
- Heron's formula: A = √(s(s − a)(s − b)(s − c)), s = (a + b + c)/2.
- It follows from A = ½bh and h² = c² − x² with x = (b² + c² − a²)/(2b); it works for all triangles.
- s − a, s − b, s − c must all be positive (triangle inequality); if one is 0 the triangle collapses to a line.
- Equilateral: (√3/4)a². Isosceles (equal sides a, base b): (b/4)√(4a² − b²).
- Altitude to side a: h = 2A/a. Inradius: r = A/s.
- Quadrilaterals: split along a diagonal, find each triangle, add. A parallelogram diagonal gives two congruent triangles.
- For a fixed perimeter the equilateral triangle has the largest area.

---

## Answer Key
1. (a) 9 + 10 = 19 > 17, so a triangle exists: s = 18, A = √(18 · 9 · 8 · 1) = √1296 = **36**.
   - (b) 84
   - (c) 84
   - (d) s = 36, A = √(36 · 18 · 12 · 6) = √46,656 = 216
2. s = 34; A = √(34 · 17 · 9 · 8) = √41,616 = **204 cm²**
3. (√3/4)(144) = **36√3 cm²**
4. a² = 64 → a = 8; perimeter 24 cm
5. 60 cm²
6. s = 7, s − c = 0 → A = 0: the three points are collinear (3 + 4 = 7); there is no triangle.
7. Area 84 → h = 168/15 = **11.2**
8. s = 36, A = 216 → r = 6 (also (18 + 24 − 30)/2 = 6 ✓)
9. s = 48; A = √(48 · 8 · 16 · 24) = √147,456 = 384 m² (a right triangle: ½ · 32 · 24 = 384 ✓). Cost 384 × 12 = **₹ 4,608**
10. 9,000 m²
11. Equal sides 9, base 12: **18√5 ≈ 40.25 cm²**
12. Perimeter 168 → fencing 168 × 40 = ₹ 6,720; area 1,344 → levelling ₹ 4,032
13. 30 + 84 = **114**
14. 24 cm²; other diagonal = 2A/d₁ = 48/8 = **6 cm**
15. 672 cm²; distance (height to 28 cm side) = 672/28 = **24 cm**
16. Ratio sum 30, one part = 5 → sides 25, 60, 65 (a right triangle) → A = ½ · 25 · 60 = **750 cm²** (Heron: s = 75, √(75 · 50 · 15 · 10) = 750 ✓)
17. If c = a + b then s − c = 0, so the product vanishes.
18. A = 9,000; longest side 250 → h = 18,000/250 = **72 mm**
19. s = 3a/2, s − a = a/2: A = √((3a/2)(a/2)³) = √(3a⁴/16) = (√3/4)a².
20. Equilateral 62.35 (12,12,12), (13,13,10) = 60, (10,12,14) = 58.79. Equilateral is largest: AM–GM says (s − a)(s − b)(s − c) ≤ (s/3)³ with equality when all three factors are equal.
21. s = 45, A = √(45 · 36 · 5 · 4) = √32,400 = 180 = ½ · 9 · 40 ✓
22. r = A/s with A = ½pq, s = (p + q + h)/2 → r = pq/(p + q + h). Multiply top and bottom by (p + q − h): (p + q)² − h² = 2pq, so r = pq(p + q − h)/(2pq) = (p + q − h)/2.
23. Adding the three: 3s − (a + b + c) = 3s − 2s = s. The product of three positive numbers with fixed sum is greatest when the numbers are equal (AM–GM), which means a = b = c.
24. AC = √(81 + 1600) = 41. Triangle ABC: ½ · 9 · 40 = 180. Triangle ACD (41, 28, 15): s = 42, A = √(42 · 1 · 14 · 27) = √15,876 = 126. Total **306 m²**.
