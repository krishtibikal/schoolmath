# Chapter 62 — Coordinate Geometry
*Grade 10 Geometry · MP2, MP7*

## Learning Goals
By the end of this chapter you will be able to:
- Use the distance formula, derived from the Pythagorean Theorem, and the midpoint formula.
- Partition a segment in a given ratio.
- Use slope to decide whether lines are parallel or perpendicular, and write equations of such lines.
- Compute perimeters and areas of polygons from their vertices.
- Write and interpret the equation of a circle, completing the square when necessary.
- Derive the equation of a parabola from its focus and directrix.
- Write coordinate proofs of geometric theorems.
- Use the **section formula** (internal and external division), find the ratio in which an axis divides a segment, and find the centroid of a triangle.
- Use the area-of-a-triangle formula to test collinearity and to find unknown coordinates.

## Vocabulary
**coordinate plane**, **distance formula**, **midpoint**, **partition**, **slope**, **parallel**, **perpendicular**, **negative reciprocal**, **perpendicular bisector**, **circle**, **center**, **radius**, **completing the square**, **parabola**, **focus**, **directrix**, **vertex**, **coordinate proof**, **section formula**, **internal division**, **external division**, **collinear points**, **centroid**.

---

## 62.1 The Distance Formula

Plot A(x₁, y₁) and B(x₂, y₂). Draw a horizontal segment from A and a vertical from B to meet at C(x₂, y₁). The legs of right triangle ACB measure |x₂ − x₁| and |y₂ − y₁|. By the Pythagorean Theorem:

**d = √[(x₂ − x₁)² + (y₂ − y₁)²]**

![Distance formula](assets/ch062-distance.svg)

Squaring removes the absolute values, so the order of the points does not matter.

**Example 62.1.** Distance between (−3, 2) and (5, −4): Δx = 8, Δy = −6, d = √(64 + 36) = √100 = **10**.

**Example 62.2 (classifying a triangle).** A(0, 0), B(6, 0), C(3, 4): AB = 6, AC = √(9 + 16) = 5, BC = √(9 + 16) = 5.

- Two equal sides → **isosceles**.
- Perimeter 6 + 5 + 5 = **16**.

**Example 62.3 (right-triangle test).** A(1, 2), B(4, 6), C(8, 3): AB = 5, BC = √(16 + 9) = 5, AC = √(49 + 1) = √50. Since 5² + 5² = 50 = (√50)², the angle at B is a right angle: **an isosceles right triangle**.

---

## 62.2 Midpoints and Partitioning a Segment

The **midpoint** of A(x₁, y₁) and B(x₂, y₂) is the average of the coordinates:

**M = ((x₁ + x₂)/2, (y₁ + y₂)/2)**

**Example 62.4.** Midpoint of (−6, 3) and (4, −9): (−1, −3).

**Finding an endpoint.** The midpoint is (3, −2) and one endpoint is (7, 1). Let the other be (x, y): (7 + x)/2 = 3 → x = −1; (1 + y)/2 = −2 → y = −5. **(−1, −5).**

### Partitioning in a ratio
To find the point P that is a fraction k of the way from A to B, move that fraction of each coordinate difference:

**P = (x₁ + k(x₂ − x₁), y₁ + k(y₂ − y₁))**

If P divides AB in the ratio **m : n** (from A), then k = m/(m + n).

![Partitioning a segment](assets/ch062-partition.svg)

**Example 62.5.** A(−3, −1), B(7, 4), ratio 2 : 3 → k = 2/5.

- P = (−3 + (2/5)(10), −1 + (2/5)(5)) = **(1, 1)**.
- Check: AP = (4, 2), PB = (6, 3), and 4 : 6 = 2 : 3 ✓.

**Example 62.6.** A(1, −2), B(9, 6), ratio 3 : 1 → k = 3/4. P = (1 + 6, −2 + 6) = **(7, 4)**.

---

## 62.3 Slope, Parallel Lines and Perpendicular Lines

The **slope** of the line through (x₁, y₁) and (x₂, y₂) is m = (y₂ − y₁)/(x₂ − x₁). A vertical line has undefined slope; a horizontal line has slope 0.

**Theorem.** Two non-vertical lines are **parallel** iff they have the **same slope**. They are **perpendicular** iff their slopes are **negative reciprocals** (product = −1).

![Parallel and perpendicular slopes](assets/ch062-slopes.svg)

**Why perpendicular slopes multiply to −1:** Rotate the right triangle that defines slope m = rise/run by 90°: the rise and run swap and one changes sign, so the new slope is −run/rise = −1/m.

**Example 62.7.** The lines 2x + 3y = 6 (slope −2/3) and 3x − 2y = 4 (slope 3/2): (−2/3)(3/2) = −1, so **perpendicular**.

**Writing equations.** Use point-slope form y − y₁ = m(x − x₁).
- Line through (2, 3) **parallel** to y = 2x + 1: y − 3 = 2(x − 2) → **y = 2x − 1**.
- Line through (2, 3) **perpendicular** to y = 2x + 1: slope −½ → y − 3 = −½(x − 2) → **y = −½x + 4**.

**Example 62.8 (perpendicular bisector).** For A(1, 2), B(7, 6): midpoint (4, 4), slope of AB = 4/6 = 2/3, so the bisector has slope −3/2: y − 4 = −3/2(x − 4) → **y = −3/2 x + 10**. Every point on it is equidistant from A and B.

---

## 62.4 Perimeter and Area from Coordinates

**Perimeter:** add the side lengths found with the distance formula.

**Area (rectangles and trapezoids):** use horizontal or vertical sides as bases.

![A trapezoid on the plane](assets/ch062-polygon-area.svg)

**Example 62.10.** The trapezoid (1, 1), (7, 1), (7, 5), (3, 5) has parallel bases on y = 1 (length 6) and y = 5 (length 4), height 4. A = ½(6 + 4)(4) = **20**.

**Shoelace formula.** For vertices (x₁, y₁), …, (xₙ, yₙ) listed in order around the polygon:
A = ½ |Σ (xᵢ yᵢ₊₁ − xᵢ₊₁ yᵢ)|, with the last vertex followed by the first.

**Example 62.11.** (0, 0), (5, 1), (6, 5), (1, 4):
(0·1 − 5·0) + (5·5 − 6·1) + (6·4 − 1·5) + (1·0 − 0·4) = 0 + 19 + 19 + 0 = 38 → A = **19**.
For the triangle (0, 0), (6, 0), (3, 4): ½ |0 + (24 − 0) + 0| = **12** ✓ (½ · 6 · 4).

**Alternative (box method):** enclose the polygon in a rectangle and subtract the corner triangles.

---

## 62.5 Equation of a Circle

A **circle** is the set of all points at distance r from a center (h, k). By the distance formula:

**(x − h)² + (y − k)² = r²**

![A circle on the plane](assets/ch062-circle.svg)

**Example 62.12.** Center (−2, 5), radius 3: (x + 2)² + (y − 5)² = **9**.

**Example 62.13.** Is (6, 3) on (x − 3)² + (y + 1)² = 25? (3)² + (4)² = 25 ✓ — yes.

### Completing the square
To find center and radius of x² + y² + 8x − 6y + 9 = 0:
1. Group: (x² + 8x) + (y² − 6y) = −9.
2. Add (8/2)² = 16 and (−6/2)² = 9 to both sides: (x² + 8x + 16) + (y² − 6y + 9) = −9 + 25.
3. (x + 4)² + (y − 3)² = 16 → center **(−4, 3)**, radius **4**.

**Example 62.14.** Circle with diameter endpoints (−1, 2) and (7, 6).

- Center = midpoint (3, 4)
- r² = (7 − 3)² + (6 − 4)² = 20.
- **(x − 3)² + (y − 4)² = 20.**

**Example 62.15 (tangent line).** The tangent at (6, 3) to the circle above is perpendicular to the radius from (3, −1) to (6, 3). Radius slope = 4/3, tangent slope = −3/4: y − 3 = −¾(x − 6) → **y = −¾x + 7.5**.

---

## 62.6 The Parabola from Focus and Directrix

A **parabola** is the set of all points equidistant from a fixed point (the **focus**) and a fixed line (the **directrix**).

![Parabola](assets/ch062-parabola.svg)

**Derivation (focus (0, 2), directrix y = −2).** For P(x, y): distance to focus = √(x² + (y − 2)²); distance to directrix = |y + 2|. Set equal and square:
x² + (y − 2)² = (y + 2)² → x² + y² − 4y + 4 = y² + 4y + 4 → x² = 8y → **y = x²/8**.

**General:** focus (0, p), directrix y = −p gives **y = x²/(4p)**. The vertex is halfway between focus and directrix; the parabola opens toward the focus.

**Example 62.16.** Focus (2, 1), directrix y = −3: vertex (2, −1), p = 2, so y + 1 = (x − 2)²/8 → **y = (x − 2)²/8 − 1**. Check (6, 1): distance to focus 4; distance to directrix 1 − (−3) = 4 ✓.

---

## 62.7 Coordinate Proofs

A **coordinate proof** places a figure on axes with *general* coordinates and proves a statement algebraically. Choose coordinates that make the algebra easy (a vertex at the origin, a side on an axis, use even numbers such as 2a to avoid fractions).

![Coordinate proof: parallelogram](assets/ch062-coord-proof.svg)

**Example 62.17 (diagonals of a parallelogram bisect each other).** Parallelogram with vertices O(0, 0), A(a, 0), B(a + b, c), C(b, c).
- Midpoint of diagonal OB: ((a + b)/2, c/2).
- Midpoint of diagonal AC: ((a + b)/2, c/2).
Same point, so the diagonals bisect each other. ∎

**Example 62.18 (Midsegment Theorem).** Triangle O(0, 0), A(2a, 0), B(2b, 2c).

- Midpoints of OB and AB: M(b, c) and N(a + b, c).
- Slope of MN = 0 = slope of OA, so MN ∥ OA.
- MN = a = ½(2a) = ½ OA. ∎

**Example 62.19 (rhombus test).** Quadrilateral (0, 0), (4, 1), (5, 5), (1, 4): every side √17, so it is a rhombus. Diagonal slopes: (0,0)–(5,5) is 1; (4,1)–(1,4) is −1; product −1 → diagonals perpendicular ✓.

---

## 62.8 The Toolkit: Section Formula, Area of a Triangle, Collinearity, Centroid

### Section formula
The point P that divides the segment joining A(x₁, y₁) and B(x₂, y₂) **internally in the ratio m : n** (AP : PB = m : n) is

**P = ( (m x₂ + n x₁)/(m + n),  (m y₂ + n y₁)/(m + n) )**

This is the same as the partition formula with k = m/(m + n). The midpoint is the case m = n.

**Example 62.20.** Trisection points of the segment joining (2, −2) and (−7, 4).

- The first has ratio 1 : 2: ((−7 + 4)/3, (4 − 4)/3) = **(−1, 0)**.
- The second has ratio 2 : 1: ((−14 + 2)/3, (8 − 2)/3) = **(−4, 2)**.

**Example 62.21 (finding the ratio).** In what ratio does the x-axis divide the segment joining A(−1, 3) and B(4, −2)?

- Let the ratio be m : n.
- The point on the x-axis has y = 0: (−2m + 3n)/(m + n) = 0 → 2m = 3n → **m : n = 3 : 2**.
- Then x = (4·3 + (−1)·2)/5 = 2, so the point is **P(2, 0)**.

![The x-axis divides AB in the ratio 3 : 2](assets/ch062-ratio-axis.svg)

**Example 62.22 (is the point on the segment?).** In what ratio does (−4, 6) divide the segment from A(−6, 10) to B(3, −8)?

- From the x-coordinates: (3m − 6n)/(m + n) = −4 → 7m = 2n → **m : n = 2 : 7**.
- Check y: (−8·2 + 10·7)/9 = 6 ✓.

### External division
A point P on line AB **outside** the segment with AP : PB = m : n (m ≠ n) is given by

**P = ( (m x₂ − n x₁)/(m − n),  (m y₂ − n y₁)/(m − n) )**

![External division](assets/ch062-external-division.svg)

**Example 62.23.** A(1, 1) and B(4, 3) with ratio 3 : 1 externally: P = ((3·4 − 1)/2, (3·3 − 1)/2) = **(5.5, 4)**. Check: AP = (4.5, 3) = 1.5·AB and PB = (−1.5, −1) has length 0.5·AB, so AP : PB = 3 : 1 ✓.

### Area of a triangle
For vertices A(x₁, y₁), B(x₂, y₂), C(x₃, y₃):

**Area = ½ | x₁(y₂ − y₃) + x₂(y₃ − y₁) + x₃(y₁ − y₂) |**

(This is the shoelace formula for three points.)

**Example 62.24.** Find the area of the triangle with vertices (1, −1), (−4, 6), (−3, −5).
½ |1(6 + 5) + (−4)(−5 + 1) + (−3)(−1 − 6)| = ½ |11 + 16 + 21| = **24** square units.

### Collinearity
Three points are **collinear** if and only if the area of the triangle they form is **0** (or two of the three slopes are equal).

![Collinear points](assets/ch062-collinear.svg)

**Example 62.25.** For (1, 1), (3, 2), (5, 3): ½ |1(2 − 3) + 3(3 − 1) + 5(1 − 2)| = ½ |−1 + 6 − 5| = 0, so **collinear** (all slopes ½).

**Example 62.26.** Find k so that (7, −2), (5, 1), (3, k) are collinear. 7(1 − k) + 5(k + 2) + 3(−2 − 1) = 0 → 7 − 7k + 5k + 10 − 9 = 0 → 8 − 2k = 0 → **k = 4**.

### The centroid
The centroid G of △ABC divides each median in the ratio 2 : 1 from the vertex:

**G = ( (x₁ + x₂ + x₃)/3,  (y₁ + y₂ + y₃)/3 )**

*Why:* the midpoint of BC is D((x₂ + x₃)/2, (y₂ + y₃)/2). Apply the section formula with ratio 2 : 1 on AD: x = (2·(x₂ + x₃)/2 + x₁)/3 = (x₁ + x₂ + x₃)/3, and the same for y. The result is symmetric in A, B, C, so it lies on all three medians. ∎

![Centroid](assets/ch062-centroid.svg)

**Example 62.27.** A(1, 1), B(7, 1), C(4, 5): G = (12/3, 7/3) = **(4, 7/3)**.

### Typical problems
**Example 62.28 (equidistant point).** Find a point on the x-axis equidistant from (2, −5) and (−2, 9). Let P(x, 0): (x − 2)² + 25 = (x + 2)² + 81 → −4x + 29 = 4x + 85 → x = −7. **P(−7, 0).**

**Example 62.29 (fourth vertex).** Three vertices of a parallelogram ABCD are A(1, 2), B(4, 3), C(6, 6). The diagonals AC and BD share a midpoint, so D = A + C − B = (1 + 6 − 4, 2 + 6 − 3) = **(3, 5)**.

**Example 62.30 (lines and segments).** In what ratio does the line 2x + y − 4 = 0 divide the segment joining (2, −2) and (3, 7)?

- Let the point be ((3m + 2n)/(m + n), (7m − 2n)/(m + n)).
- Substitute: 2(3m + 2n) + (7m − 2n) − 4(m + n) = 0 → 9m − 2n = 0 → **m : n = 2 : 9**.

---

## Common Mistakes
1. Writing the distance formula with a plus inside parentheses ((x₂ + x₁)²) or forgetting the square root.
2. Subtracting in inconsistent orders for slope: use (y₂ − y₁)/(x₂ − x₁), with both differences taken in the same order.
3. Taking the opposite instead of the negative **reciprocal** for perpendicular slope (−2 is not perpendicular to 2).
4. Partitioning "in the ratio m : n" and using k = m/n instead of m/(m + n).
5. Circle equation: writing (x + h)² and forgetting that (x + 4)² means center x = −4; and writing r instead of r².
6. Completing the square: adding to only one side.
7. Proving a theorem with a *specific* example instead of general coordinates.
8. In the section formula, pairing m with the wrong endpoint: m multiplies the coordinates of **B** (the far endpoint) when the ratio is AP : PB = m : n.
9. In the area formula, forgetting the absolute value, or declaring points collinear when the area is merely small.

---

## Practice Sets

### Level A — Skills
1. Find the distance between (−3, 2) and (5, −4), and between (1, 1) and (4, 5).
2. Find the midpoint of (−6, 3) and (4, −9). The midpoint of PQ is (3, −2) and P = (7, 1); find Q.
3. Find the point that divides A(1, −2) to B(9, 6) in the ratio 3 : 1 (measured from A).
4. Find the slope of the line through (−2, 5) and (4, −1). Are y = 3x − 2 and 6x − 2y = 5 parallel? Are 2x + 3y = 6 and 3x − 2y = 4 perpendicular?
5. Write the equation of the line through (2, 3) (a) parallel and (b) perpendicular to y = 2x + 1.
6. Find the perimeter and area of the triangle (0, 0), (6, 0), (3, 4).
7. Write the equation of the circle with center (−2, 5) and radius 3.
8. Find the center and radius of x² + y² + 8x − 6y + 9 = 0.
9. Is (5, −1) on the circle (x − 2)² + (y + 5)² = 25?
10. Find the equation of the parabola with focus (0, 3) and directrix y = −3.

### Level B — Applications
11. Classify the triangle A(1, 2), B(4, 6), C(8, 3) by sides and by angles.
12. Find the equation of the perpendicular bisector of the segment from (1, 2) to (7, 6).
13. Write the equation of the circle with diameter endpoints (−1, 2) and (7, 6).
14. On a map (1 unit = 5 km) city A is at (2, 3) and city B at (10, 9). Find the distance between them in km, and the coordinates of a town one-third of the way from A to B.
15. Find the tangent line to the circle (x − 3)² + (y + 1)² = 25 at the point (6, 3).
16. Find the area of the quadrilateral (0, 0), (5, 1), (6, 5), (1, 4) and of the trapezoid (1, 1), (7, 1), (7, 5), (3, 5).
17. Find the equation of the parabola with focus (2, 1) and directrix y = −3.

### Level C — Challenge
18. Prove that the quadrilateral with vertices (0, 0), (4, 1), (5, 5), (1, 4) is a rhombus but not a square.
19. Write a coordinate proof of the Midsegment Theorem for triangle O(0, 0), A(2a, 0), B(2b, 2c).
20. Prove that A(0, 0), B(4, 0), C(2, 2√3) form an equilateral triangle, and find its area and the coordinates of its centroid.

**Additional problems**
21. (Level A) Find the trisection points of the segment joining (2, −2) and (−7, 4).
22. (Level A) Find the area of the triangle with vertices (1, −1), (−4, 6), (−3, −5).
23. (Level A) Find the centroid of the triangle with vertices (−1, 3), (6, −3), (3, 6).
24. (Level A) Show that (1, 1), (3, 2), (5, 3) are collinear.
25. (Level B) In what ratio does the x-axis divide the segment joining (−1, 3) and (4, −2)? Find the point.
26. (Level B) Find the value of k so that (7, −2), (5, 1), (3, k) are collinear.
27. (Level B) Find a point on the x-axis equidistant from (2, −5) and (−2, 9).
28. (Level B) Three vertices of a parallelogram ABCD are A(1, 2), B(4, 3), C(6, 6). Find D.
29. (Level B) Find the point that divides the segment from A(1, 1) to B(4, 3) externally in the ratio 3 : 1.
30. (Level B) Show that (3, 0), (6, 4), (−1, 3) are the vertices of an isosceles right triangle.
31. (Level C) Find the ratio in which the line 2x + y − 4 = 0 divides the segment joining (2, −2) and (3, 7).
32. (Level C) Prove with coordinates that the centroid of a triangle lies two-thirds of the way along a median.
33. (Level C) Are (1, 5), (2, 3), (−2, −11) collinear? If not, find the area of the triangle they form.

---

## Chapter Summary
- Distance: d = √[(x₂ − x₁)² + (y₂ − y₁)²]. Midpoint: the average of the coordinates.
- A point k of the way from A to B: (x₁ + k(x₂ − x₁), y₁ + k(y₂ − y₁)); ratio m : n gives k = m/(m + n).
- Parallel lines have equal slopes; perpendicular lines have slopes whose product is −1.
- Polygon areas can use bases and heights or the shoelace formula.
- Circle: (x − h)² + (y − k)² = r²; complete the square to find center and radius.
- Parabola with focus (0, p) and directrix y = −p: y = x²/(4p).
- A coordinate proof uses general coordinates and algebra.

---

## Answer Key
1. 10; 5.
2. (−1, −3); Q = (−1, −5).
3. (7, 4).
4. Slope = (−1 − 5)/(4 − (−2)) = −1. y = 3x − 2 and y = 3x − 5/2: same slope, different intercepts → **parallel**. Slopes −2/3 and 3/2 → **perpendicular**.
5. (a) y = 2x − 1. (b) y = −½x + 4.
6. Perimeter 6 + 5 + 5 = 16; area ½(6)(4) = 12.
7. (x + 2)² + (y − 5)² = 9.
8. (x + 4)² + (y − 3)² = 16: center (−4, 3), radius 4.
9. (5 − 2)² + (−1 + 5)² = 9 + 16 = 25 → yes.
10. x² = 12y → y = x²/12.
11. AB = 5, BC = 5, AC = √50 ≈ 7.07 → isosceles; 5² + 5² = 50 → right angle at B: isosceles right triangle.
12. y = −3/2 x + 10.
13. (x − 3)² + (y − 4)² = 20.
14. Distance = √(8² + 6²) = 10 units = 50 km. Town at (2 + 8/3, 3 + 2) = (14/3, 5), 50/3 ≈ 16.7 km from A.
15. y = −¾x + 7.5 (radius slope 4/3).
16. Quadrilateral: 19. Trapezoid: 20.
17. y = (x − 2)²/8 − 1.
18. Sides: √17, √17, √17, √17 → rhombus.
   - Slopes of adjacent sides: (0,0)–(4,1) is 1/4 and (4,1)–(5,5) is 4; product 1 ≠ −1, so not perpendicular; not a square.
   - (Diagonal slopes 1 and −1 are perpendicular, as every rhombus requires.)
19. M = midpoint of OB = (b, c); N = midpoint of AB = (a + b, c). Slope MN = (c − c)/a = 0 = slope OA, so MN ∥ OA. MN = a and OA = 2a, so MN = ½ OA. ∎
20. AB = 4; AC = √(4 + 12) = 4; BC = √(4 + 12) = 4 → equilateral. Area = ½(4)(2√3) = 4√3 ≈ 6.93. Centroid = ((0 + 4 + 2)/3, (0 + 0 + 2√3)/3) = (2, 2√3/3).
21. (−1, 0) and (−4, 2).
22. 24 square units.
23. ((−1 + 6 + 3)/3, (3 − 3 + 6)/3) = (8/3, 2).
24. Area = ½|1(2 − 3) + 3(3 − 1) + 5(1 − 2)| = 0, so collinear.
25. 3 : 2; point (2, 0).
26. k = 4.
27. (−7, 0).
28. D = (3, 5).
29. (5.5, 4).
30. Sides: 5 (from (3, 0) to (6, 4)), 5 (from (3, 0) to (−1, 3)) and √50 (the third). Since 5² + 5² = 50, the right angle is at (3, 0): isosceles right triangle.
31. 2 : 9.
32. Take A(x₁, y₁), D the midpoint of BC. The point dividing AD in 2 : 1 is ((x₁ + x₂ + x₃)/3, (y₁ + y₂ + y₃)/3), the same for every median by symmetry (see 42.8).
33. Area = ½|1(3 + 11) + 2(−11 − 5) + (−2)(5 − 3)| = ½|14 − 32 − 4| = 11; not collinear.
