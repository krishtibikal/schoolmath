# Chapter 24 — Symmetry and Visualising Solid Shapes
*Grade 7*

## Learning Goals
By the end of this chapter you will be able to:
- Find and draw the **lines of symmetry** of a figure, and explain reflection symmetry as a mirror match.
- Find the **centre, angle and order** of rotational symmetry, and relate them (angle = 360° ÷ order).
- Describe figures that have line symmetry only, rotational symmetry only, both, or neither.
- Identify **polyhedra** (prisms, pyramids and others) and count their **faces, edges and vertices**.
- Verify and use **Euler's formula V − E + F = 2**.
- Recognise and draw **nets** of solids, and use them to find surface area.
- Draw the **front, side and top views** of a stack of cubes, and describe **cross-sections** of solids.

## Vocabulary
**line (mirror) symmetry**, **line of symmetry**, **reflection**, **rotational symmetry**, **centre of rotation**, **angle of rotation**, **order of rotational symmetry**, **point symmetry (half-turn)**, **polyhedron**, **face**, **edge**, **vertex**, **prism**, **pyramid**, **regular polyhedron**, **Euler's formula**, **net**, **cross-section**, **view (front, side, top)**, **isometric / oblique sketch**.

---

## 24.1 Line Symmetry
A figure has **line symmetry** if a line can be drawn through it so that the two halves are **mirror images**: fold along the line and the halves match exactly. That line is a **line of symmetry** (or **axis of symmetry**).

![Lines of symmetry](assets/ch024-line-sym.svg)

| Shape | Lines of symmetry |
|---|---|
| Scalene triangle | 0 |
| Isosceles triangle | 1 |
| Equilateral triangle | 3 |
| Rectangle (not a square) | 2 |
| Square | 4 |
| Rhombus (not a square) | 2 (the diagonals) |
| Parallelogram (not a rectangle or rhombus) | 0 |
| Kite | 1 |
| Isosceles trapezium | 1 |
| Regular pentagon | 5 |
| Regular hexagon | 6 |
| Regular *n*-gon | *n* |
| Circle | infinitely many (every diameter) |

**Example 24.1.** *A rectangle has two lines of symmetry: the line through the midpoints of opposite sides.* Its diagonals are **not** lines of symmetry: folding along a diagonal does not make the two triangles land on each other (the corners do not match) unless the rectangle is a square.

**Letters.** In a plain (sans-serif) alphabet:
- vertical line of symmetry: A, H, I, M, O, T, U, V, W, X, Y;
- horizontal line: B, C, D, E, H, I, K, O, X;
- both: H, I, O, X;
- none: F, G, J, L, N, P, Q, R, S, Z.

Some words have mirror symmetry too: **MOM**, **WOW** and **TOOT** have a vertical mirror line (the whole word is its own reflection), while **BOX**, **COOK**, **DECK** and **CODE** have a horizontal mirror line (each letter is symmetric top-to-bottom).

**Reflection and distance.** A point and its mirror image are the same distance from the mirror line, and the segment joining them is **perpendicular** to it. In coordinates, the reflection of (x, y) in the **y-axis** is (−x, y); in the **x-axis** it is (x, −y).

**Example 24.2.** Reflect A(3, 2) in the y-axis: A′(−3, 2); in the x-axis: A″(3, −2). Distance from A to the y-axis is 3 and from A′ to the y-axis is also 3.

**Completing a symmetric figure.** Given half a figure and the mirror line, mark the mirror image of each vertex at the same distance on the other side and join them.

---

## 24.2 Rotational Symmetry
A figure has **rotational symmetry** if it looks exactly the same after being turned by some angle (less than 360°) about a fixed point called the **centre of rotation**.

![A square turned in 90° steps](assets/ch024-rotation.svg)

- The **angle of rotation** is the smallest turn that brings the figure onto itself.
- The **order** is the number of times the figure fits onto itself in one full turn (including the starting position).
- **Angle of rotation = 360° ÷ order.**

A square has order 4 (turns of 90°, 180°, 270° and 360°). A figure with no turn other than 360° has order 1, which means **no** rotational symmetry.

![Order of rotational symmetry](assets/ch024-order.svg)

| Shape | Order | Angle |
|---|---|---|
| Equilateral triangle | 3 | 120° |
| Square | 4 | 90° |
| Rectangle (not a square) | 2 | 180° |
| Parallelogram | 2 | 180° |
| Rhombus | 2 | 180° |
| Regular pentagon | 5 | 72° |
| Regular hexagon | 6 | 60° |
| Regular *n*-gon | *n* | 360°/*n* |
| Isosceles triangle, kite | 1 | none |
| Circle | every angle | — |

**Half-turn symmetry (point symmetry).** Order 2 means the figure is unchanged by a 180° turn. Parallelograms, rectangles, rhombi, and the letters H, I, N, S, Z, X, O all have it. (Test: turn the page upside down and see whether the figure still looks the same.)

### Line symmetry and rotational symmetry are different
![A pinwheel](assets/ch024-pinwheel.svg)

| | Rotational symmetry | No rotational symmetry |
|---|---|---|
| **Line symmetry** | square, rectangle, regular polygon | isosceles triangle, kite |
| **No line symmetry** | parallelogram, pinwheel, letters N, S, Z | scalene triangle |

**Regular polygons** with *n* sides have **both**: *n* lines of symmetry and rotational order *n*.

**Example 24.3.** A regular polygon has rotation angle 45°. Its order is 360 ÷ 45 = **8**, so it is a regular octagon with **8** lines of symmetry.

**Example 24.4 — Rotating coordinates.** A 90° turn counterclockwise about the origin sends (x, y) to (−y, x); a 180° turn sends (x, y) to (−x, −y). So A(4, 1) → (−1, 4) after 90° and (−4, −1) after 180°.

**Example 24.5 — Rangoli and logos.** A design with 6 identical petals around a centre has rotational order 6 (60° turns).

- Symmetric petals: if each petal is itself symmetric, the design also has 6 lines of symmetry
- A recycling symbol has order 3 but no lines of symmetry

---

## 24.3 Solid Shapes: Faces, Edges and Vertices
Plane figures lie flat; **solids** have volume. A **polyhedron** is a solid whose surface is made only of flat polygon **faces**.

- A **face** is a flat polygon on the surface.
- An **edge** is where two faces meet (a line segment).
- A **vertex** (plural *vertices*) is a corner where edges meet.

Solids with curved surfaces (**cylinder, cone, sphere**) are **not polyhedra**.

![Polyhedra with their V, E, F](assets/ch024-polyhedra.svg)

### Prisms
A **prism** has two identical parallel faces called **bases** joined by rectangular (or parallelogram) side faces. It is named by its base: triangular prism, rectangular prism (cuboid), pentagonal prism. A prism with an *n*-sided base has

**V = 2n, E = 3n, F = n + 2.**

### Pyramids
A **pyramid** has one polygon base and triangular faces meeting at a point called the **apex**. A pyramid with an *n*-sided base has

**V = n + 1, E = 2n, F = n + 1.**

| Solid | Base | V | E | F | V − E + F |
|---|---|---|---|---|---|
| Triangular pyramid (tetrahedron) | triangle | 4 | 6 | 4 | 2 |
| Square pyramid | square | 5 | 8 | 5 | 2 |
| Pentagonal pyramid | pentagon | 6 | 10 | 6 | 2 |
| Triangular prism | triangle | 6 | 9 | 5 | 2 |
| Cube / cuboid | square / rectangle | 8 | 12 | 6 | 2 |
| Pentagonal prism | pentagon | 10 | 15 | 7 | 2 |
| Hexagonal prism | hexagon | 12 | 18 | 8 | 2 |

### Regular polyhedra
A **regular polyhedron** has identical regular polygons as faces, with the same number meeting at each vertex. There are exactly five:

| Name | Faces | V | E | F |
|---|---|---|---|---|
| Tetrahedron | 4 triangles | 4 | 6 | 4 |
| Cube | 6 squares | 8 | 12 | 6 |
| Octahedron | 8 triangles | 6 | 12 | 8 |
| Dodecahedron | 12 pentagons | 20 | 30 | 12 |
| Icosahedron | 20 triangles | 12 | 30 | 20 |

---

## 24.4 Euler's Formula
Look at the last column of the first table: it is always 2. This is **Euler's formula** for polyhedra (without holes):

**V − E + F = 2**, or **V + F = E + 2**.

**Example 24.6 — Missing value.** A polyhedron has 6 faces and 12 edges. Then V = 2 + E − F = 2 + 12 − 6 = **8** (a cuboid, for example).

**Example 24.7.** A polyhedron has 12 vertices and 8 faces. E = V + F − 2 = 12 + 8 − 2 = **18** (a hexagonal prism).

**Example 24.8 — Impossible solid.** Can a polyhedron have 7 faces, 10 edges and 6 vertices?

- V − E + F = 6 − 10 + 7 = 3 ≠ 2
- **No.**

**Example 24.9 — Proof for prisms and pyramids.**
- Prism: V − E + F = 2n − 3n + (n + 2) = 2 ✓.
- Pyramid: V − E + F = (n + 1) − 2n + (n + 1) = 2 ✓.

**Counting edges from faces.** Each edge belongs to exactly two faces, so **2E = total number of sides of all faces**.

**Example 24.10 — A solid with only triangular faces and 10 faces.** The faces have 3 × 10 = 30 sides in all, so 2E = 30 and E = 15. Then V = 2 − F + E = 2 − 10 + 15 = **7**.

**Example 24.11 — The soccer ball.** A soccer-ball shape has 12 pentagons and 20 hexagons.

- F = 32
- Sides: 12 × 5 + 20 × 6 = 180, so E = 90
- Apply Euler: V = 2 − 32 + 90 = **60** (each vertex has 3 faces: 180 ÷ 3 = 60 ✓)

Euler's idea also works for **networks** drawn on a plane (count the outside region as a face): a triangle has V = 3, E = 3, F = 2 (inside and outside): 3 − 3 + 2 = 2 ✓. Add a diagonal to a square: V = 4, E = 5, F = 3: 4 − 5 + 3 = 2 ✓.

---

## 24.5 Nets of Solids
A **net** is a flat pattern that folds up into a solid with no gaps or overlaps. Cutting along some edges and flattening a solid gives a net.

![Nets](assets/ch024-nets.svg)

| Solid | Net |
|---|---|
| Cube | 6 congruent squares (there are **11** different nets) |
| Cuboid | 3 pairs of equal rectangles |
| Triangular prism | 3 rectangles + 2 triangles |
| Square pyramid | 1 square + 4 triangles |
| Cylinder | 1 rectangle (length = circumference 2πr) + 2 circles |
| Cone | 1 circle + 1 sector (arc length = base circumference) |

**Testing a cube net.** Six squares in a row of 4 with one above and one below any square of the row *do* fold into a cube. A 2 × 3 block of six squares does **not**: the squares would overlap when folding.

**Net and surface area.** The surface area of a solid is the area of its net.

**Example 24.12.** Cube of side 5 cm: SA = 6 × 25 = **150 cm²**. Cuboid 6 × 4 × 3: SA = 2(6·4 + 6·3 + 4·3) = 2(24 + 18 + 12) = **108**.

**Example 24.13 — Cylinder.** Radius 7 cm, height 10 cm, π = 22/7.

- Curved surface = rectangle 2πr × h = 2 · (22/7) · 7 · 10 = 440 cm²
- Two circles: 2 · (22/7) · 49 = 308 cm²
- Total = **748 cm²** (formula: 2πr(r + h))

**Example 24.14 — Cone.** Radius 3, height 4, so slant height l = √(9 + 16) = 5.

- Curved area = πrl = **15π ≈ 47.1 cm²**
- Base = 9π
- Total = **24π ≈ 75.4 cm²**

---

## 24.6 Viewing Solids from Different Angles
To describe a solid, draw what you see from the **front**, from the **side** (usually the right) and from the **top** (the "plan view").

![Three views of a 5-cube stack](assets/ch024-views.svg)

The stack above has a front row of heights 2, 1, 1 and a back row of heights 1, 0, 0 (5 cubes).

- **Front view:** for each column, the tallest stack: 2, 1, 1.
- **Side view (from the right):** for each row from front to back, the tallest stack: 2, 1.
- **Top view:** the outline, with the height written in each square: 2, 1, 1 in front and 1 behind.

**Example 24.15 — Counting cubes.** Add the numbers in the top view: 2 + 1 + 1 + 1 = **5** cubes. Volume = 5 unit cubes.

**Example 24.16 — Hidden cubes.** From the front a stack looks like columns of 2 and 1.

- Top view: an L of three squares, so the columns could hide extra cubes
- With cells (left-front, right-front, left-back): the left column can be 2 high in *both* front and back cells; the right cell can be at most 1
- The **maximum** is 2 + 2 + 1 = **5** cubes
- The **minimum** is 1 + 1 + 2 = **4** (at least one cell of the left column must reach height 2, and every cell shown in the top view has at least 1 cube)

**Why views matter:** architects draw plan (top), elevation (front and side) views of buildings, and engineers use them for machine parts.

### Drawing solids on paper
- **Oblique sketch:** draw the front face true shape and slant the depth edges at 45°, halving their length (as in this chapter's cube pictures).
- **Isometric sketch:** on dotted triangle paper, vertical edges stay vertical and the other edges go at 30° to the horizontal, all at the same scale.

---

## 24.7 Cross-sections: Slicing Solids
A **cross-section** is the flat shape you get when a solid is cut by a plane (like slicing bread or a cucumber).

![Cross-sections](assets/ch024-sections.svg)

- Cube cut parallel to a face: a **square**. Cut obliquely through two opposite edges: a **rectangle**. With other cuts a cube can also give a triangle, pentagon, or a hexagon.
- Cylinder cut across (horizontal): a **circle**; cut along its axis (vertical): a **rectangle**.
- Cone cut across: a **circle**; cut vertically through the apex: a **triangle**.
- Sphere: every cross-section is a **circle**.

**Example 24.17.** A cylinder of radius 7 cm and height 10 cm is cut vertically through its axis.

- The cross-section is a rectangle 14 cm × 10 cm, with area **140 cm²**
- A horizontal cut gives a circle of area 154 cm² (π = 22/7)

**Example 24.18 — Cutting off a corner of a cube.** Slice a cube through three vertices adjacent to one corner: the cut face is an **equilateral triangle** (all three sides are face diagonals), and the cube is divided into a tetrahedron and a larger solid.

**Example 24.19 — The painted cube.** A 3 × 3 × 3 cube made from 27 unit cubes is painted on the outside.

- Corner cubes (3 faces painted): **8**
- Edge cubes (2 faces): 12 edges × 1 = **12**
- Face centres (1 face): 6 faces × 1 = **6**
- Centre (0 faces): **1**
- Check: 8 + 12 + 6 + 1 = 27 ✓

---

## Common Mistakes
1. Counting the diagonals of a rectangle or parallelogram as lines of symmetry.
2. Confusing line symmetry with rotational symmetry (a parallelogram has rotational symmetry of order 2 but no line symmetry).
3. Forgetting that *every* figure has "order 1" (turn by 360°), but this is not real rotational symmetry.
4. Calling a cylinder, cone or sphere a polyhedron.
5. Miscounting edges: draw every hidden edge too (the cube has 12, not 9).
6. Using Euler's formula as V + E − F or F − E + V with wrong signs; remember **V − E + F = 2**.
7. Believing any six squares make a cube net (a 2 × 3 block does not fold).
8. In views of stacked cubes, forgetting that a view shows only the **tallest** stack in each line of sight, so hidden cubes can exist.
9. Mixing up the circumference (2πr) of a cylinder's base with the height when building the net's rectangle.

---

## Practice Sets

### Level A — Skills
1. How many lines of symmetry does each have? (a) scalene triangle (b) isosceles triangle (c) rhombus (d) parallelogram (e) regular hexagon (f) circle.
2. Which of the letters A, B, F, H, N, S, T, Z have a line of symmetry?
3. Give the order and angle of rotational symmetry of an equilateral triangle, a square, a regular hexagon, a rectangle and a parallelogram.
4. Reflect (3, 2) in the y-axis and in the x-axis.
5. Rotate (4, 1) by 90° counterclockwise about the origin, and by 180°.
6. Count V, E, F for a cube, a cuboid and a triangular prism.
7. Verify Euler's formula for a square pyramid.
8. Which are polyhedra: cube, cylinder, cone, triangular prism, sphere, square pyramid?
9. Name the solid with each net: (a) six squares in a cross (b) one square and four triangles (c) a rectangle with two circles (d) a circle and a sector.
10. State the shape of the cross-section: (a) horizontal cut of a cylinder (b) vertical cut through the apex of a cone (c) cut of a cube parallel to a face.

### Level B — Applications
11. A polyhedron has 6 faces and 12 edges. How many vertices?
12. A polyhedron has 12 vertices and 8 faces. How many edges?
13. Can a polyhedron have 7 faces, 10 edges and 6 vertices? Explain.
14. A pentagonal prism: find V, E, F and verify Euler's formula.
15. An *n*-sided pyramid: write V, E, F in terms of *n* and verify Euler's formula.
16. How many different nets does a cube have? Is a 2 × 3 rectangle of six squares one of them?
17. Find the surface area of a cube of side 5 cm and of a cuboid 6 cm × 4 cm × 3 cm.
18. Find the total surface area of a cylinder with r = 7 cm, h = 10 cm (π = 22/7).
19. For the stack in the figure (front row 2, 1, 1; back row 1, 0, 0): how many cubes are there? What does the front view look like?
20. Give the order of rotational symmetry of the letters H, N, S, Z, and say which have line symmetry.
21. Give an example of a figure with (a) line symmetry only, (b) rotational symmetry only, (c) both, (d) neither.
22. A regular polygon has a rotation angle of 45°. How many sides, and how many lines of symmetry?

### Level C — Challenge / HOTS
23. Prove Euler's formula for an *n*-sided prism.
24. A soccer-ball solid has 12 pentagonal and 20 hexagonal faces. Find F, E, V and verify Euler's formula.
25. A polyhedron has only triangular faces and 10 faces. Find E and V.
26. List the cross-section shapes that a plane can make when it slices a cube.
27. A cylinder is cut vertically through its axis; the rectangular cross-section is 14 cm × 10 cm. Find the radius, height and the cross-section area.
28. A 3 × 3 × 3 cube made of unit cubes is painted on the outside. How many small cubes have 3, 2, 1 and 0 painted faces?
29. The top view of a stack is an L of three squares and the front view shows columns of heights 2 and 1 (the left column 2, the right column 1). What are the greatest and least numbers of cubes?
30. Check Euler's formula V − E + F = 2 for a planar network: a triangle, and a square with one diagonal (count the outside as a face).

---

## Chapter Summary
- A **line of symmetry** splits a figure into mirror halves; a regular *n*-gon has *n*; a circle has infinitely many.
- **Rotational symmetry:** the figure matches itself after a turn about a centre. **Angle = 360° ÷ order.** Regular *n*-gons have order *n*.
- Line symmetry and rotational symmetry can occur separately or together.
- A **polyhedron** has flat faces, edges and vertices. An *n*-prism has V = 2n, E = 3n, F = n + 2; an *n*-pyramid has V = n + 1, E = 2n, F = n + 1.
- **Euler's formula: V − E + F = 2.** Also 2E = sum of the sides of all faces.
- A **net** is a flat pattern that folds into a solid; surface area is the area of the net.
- A stack of cubes is described by its **front, side and top views**.
- A **cross-section** is the flat shape formed when a plane slices a solid.

---

## Answer Key
1. (a) 0 (b) 1 (c) 2 (d) 0 (e) 6 (f) infinitely many.
2. A, B, H, T have a line of symmetry; F, N, S, Z do not.
3. Equilateral triangle: order 3, 120°. Square: 4, 90°. Regular hexagon: 6, 60°. Rectangle: 2, 180°. Parallelogram: 2, 180°.
4. (−3, 2) and (3, −2).
5. (4, 1) → (−1, 4) after 90°; → (−4, −1) after 180°.
6. Cube: 8, 12, 6. Cuboid: 8, 12, 6. Triangular prism: 6, 9, 5.
7. V = 5, E = 8, F = 5: 5 − 8 + 5 = 2 ✓.
8. Cube, triangular prism, square pyramid.
9. (a) cube (b) square pyramid (c) cylinder (d) cone.
10. (a) circle (b) triangle (c) square.
11. V = 2 + 12 − 6 = 8.
12. E = 12 + 8 − 2 = 18.
13. No: V − E + F = 6 − 10 + 7 = 3 ≠ 2.
14. V = 10, E = 15, F = 7; 10 − 15 + 7 = 2 ✓.
15. V = n + 1, E = 2n, F = n + 1; (n + 1) − 2n + (n + 1) = 2 ✓.
16. 11 nets. The 2 × 3 block is not one (squares overlap when folded).
17. Cube: 6 × 25 = 150 cm². Cuboid: 2(24 + 18 + 12) = 108 cm².
18. 2πr(r + h) = 2 · (22/7) · 7 · 17 = 748 cm².
19. 5 cubes; the front view shows 3 columns of heights 2, 1, 1.
20. H, N, S, Z all have order 2. Only H has line symmetry (both a vertical and horizontal line); N, S, Z have none.
21. For example: (a) isosceles triangle (b) parallelogram (c) rectangle or square (d) scalene triangle.
22. 360 ÷ 45 = 8 sides (regular octagon); 8 lines of symmetry.
23. V = 2n (two n-gons), E = 3n (n on each base + n vertical), F = n + 2 (n rectangles + 2 bases). V − E + F = 2n − 3n + n + 2 = 2.
24. F = 32; 2E = 12 × 5 + 20 × 6 = 180 so E = 90; V = 2 − 32 + 90 = 60; 60 − 90 + 32 = 2 ✓.
25. 3F = 2E ⇒ 30 = 2E ⇒ E = 15; V = 2 − 10 + 15 = 7.
26. Triangle, square, rectangle, pentagon, hexagon (not a heptagon or more: a cube has only 6 faces, so a plane meets at most 6 of them).
27. Radius 7 cm (the width 14 is the diameter), height 10 cm, area 140 cm².
28. 3 faces: 8; 2 faces: 12; 1 face: 6; 0 faces: 1 (8 + 12 + 6 + 1 = 27).
29. Greatest: 2 + 2 + 1 = 5; least: 2 + 1 + 1 = 4.
30. Triangle: V = 3, E = 3, F = 2 ⇒ 3 − 3 + 2 = 2. Square with diagonal: V = 4, E = 5, F = 3 (two triangles + outside) ⇒ 4 − 5 + 3 = 2.
