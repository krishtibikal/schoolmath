# Chapter 36 — Transformations and Congruence
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Describe and perform **translations**, **reflections**, **rotations** and **dilations**.
- Explain which properties each transformation preserves (lengths, angles, parallel lines).
- Use coordinates to find images of points and figures under each transformation.
- Define **congruence** as "one figure can be mapped onto the other by a sequence of rigid motions", and describe such a sequence.
- Describe how a dilation changes lengths, coordinates and area.
- Find lines of symmetry and the **order of rotational symmetry** of a figure.
- Use the congruence criteria SSS, SAS, ASA, AAS and RHS and write short proofs using CPCTC.
- Describe the composition of two reflections as a translation or a rotation, and reflect over y = x.

## Vocabulary
Additional terms: **line (reflection) symmetry**, **rotational symmetry**, **order of rotational symmetry**, **SSS, SAS, ASA, AAS, RHS**, **CPCTC** (corresponding parts of congruent triangles are congruent), **composition**.

**transformation**, **pre-image**, **image**, **translation**, **reflection**, **line of reflection**, **rotation**, **center of rotation**, **dilation**, **scale factor**, **rigid motion**, **congruent**, **corresponding parts**, **prime notation** (A′).

---

## 36.1 Transformations and Rigid Motions

A **transformation** moves or resizes a figure. The original is the **pre-image** (points A, B, C); the result is the **image** (A′, B′, C′, read "A prime").

| Transformation | What it does | Preserves size and shape? |
|---|---|---|
| **Translation** | slides every point the same distance in the same direction | Yes |
| **Reflection** | flips the figure over a line (mirror) | Yes |
| **Rotation** | turns the figure about a fixed point by a given angle | Yes |
| **Dilation** | enlarges or shrinks from a center by a scale factor | No (shape kept, size changes) |

Translations, reflections and rotations are **rigid motions**. They have three key properties (8.G.A.1):
1. **Lengths** of segments are preserved.
2. **Angle measures** are preserved.
3. **Parallel lines** stay parallel (and lines map to lines).

**Why it works:** a rigid motion moves *every* point of the plane in a way that keeps the distance between any two points the same — like picking up a sheet of tracing paper and putting it down again (turned over or not).

---

## 36.2 Translations

A translation moves each point **a** units horizontally and **b** units vertically:

**(x, y) → (x + a, y + b)**

Positive a is right, negative a is left; positive b is up, negative b is down.

![Translation](assets/ch036-translation.svg)

**Example 36.1.** Translate △ABC with A(−5, 4), B(−2, 4), C(−5, 6) by (x, y) → (x + 3, y − 4) (3 right, 4 down).
- A′ = (−5 + 3, 4 − 4) = **(−2, 0)**
- B′ = (−2 + 3, 4 − 4) = **(1, 0)**
- C′ = (−5 + 3, 6 − 4) = **(−2, 2)**

Each dashed segment in the figure has the same length and direction. Check: AB = 3 and A′B′ = 3.

**Example 36.2 (finding the translation).** P(2, 7) → P′(−1, 3). Horizontal change: −1 − 2 = −3. Vertical change: 3 − 7 = −4. Rule: **(x, y) → (x − 3, y − 4)**.

---

## 36.3 Reflections

A reflection flips a figure over a **line of reflection**. Each point and its image are the same distance from the line, on opposite sides, and the segment joining them is perpendicular to the line.

- Over the **x-axis**: **(x, y) → (x, −y)**
- Over the **y-axis**: **(x, y) → (−x, y)**

![Reflections](assets/ch036-reflection.svg)

**Example 36.3.** Reflect P(3, −2) over each axis.
- Over x-axis: **(3, 2)**. Over y-axis: **(−3, −2)**.

**Example 36.4.** Reflect △DEF with D(2, 1), E(5, 1), F(2, 4) over the y-axis: D′(−2, 1), E′(−5, 1), F′(−2, 4). Side DE = 3 and D′E′ = 3 ✓.

**Example 36.5 (another line).** Reflect P(5, 3) over the vertical line x = 2. P is 3 units right of the line, so P′ is 3 units left: **(−1, 3)**. (Rule: (x, y) → (4 − x, y).)

**Note:** A reflection reverses orientation (clockwise order of vertices becomes counterclockwise), but it still preserves lengths and angles.

---

## 36.4 Rotations

A rotation turns a figure about a **center of rotation** by a given angle. Unless told otherwise, positive angles are **counterclockwise**. About the **origin**:

| Rotation | Rule |
|---|---|
| 90° counterclockwise | (x, y) → (−y, x) |
| 180° | (x, y) → (−x, −y) |
| 270° counterclockwise (= 90° clockwise) | (x, y) → (y, −x) |

![Rotations](assets/ch036-rotation.svg)

**Example 36.6.** Rotate T(1, 1), U(4, 1), V(1, 3) by 90° counterclockwise about the origin.
T′ = (−1, 1), U′ = (−1, 4), V′ = (−3, 1). The base TU was horizontal and has length 3; T′U′ is vertical and still has length 3.

**Example 36.7.** Rotate (4, 1) by 180°: **(−4, −1)**. Rotate (2, 5) by 270° counterclockwise: **(5, −2)**.

**Why it works for 90°:** the point (4, 0) is on the positive x-axis; a quarter turn counterclockwise lands on the positive y-axis at (0, 4). The rule (x, y) → (−y, x) sends (4, 0) → (0, 4) ✓ and (0, 4) → (−4, 0) ✓.

---

## 36.5 Congruence and Sequences of Rigid Motions (8.G.A.2)

Two figures are **congruent** (symbol ≅) if one can be obtained from the other by a **sequence of rigid motions** (translations, reflections, rotations). Congruent figures have equal corresponding side lengths and equal corresponding angles.

**Example 36.8.** Show that △ABC with A(1, 1), B(4, 1), C(1, 3) is congruent to △A″B″C″ with A″(−1, −3), B″(−4, −3), C″(−1, −1).
- Step 1: Reflect over the y-axis: (x, y) → (−x, y) gives (−1, 1), (−4, 1), (−1, 3).
- Step 2: Translate 4 down: (x, y) → (x, y − 4) gives (−1, −3), (−4, −3), (−1, −1) ✓.
So the triangles are congruent (a reflection followed by a translation).

![Congruence by reflection then translation](assets/ch036-congruence.svg)

**Example 36.9 (describe the sequence).** Triangle I: (0, 0), (4, 0), (0, 3). Triangle II: (1, 1), (1, 5), (−2, 1).
Rotate I by 90° counterclockwise about the origin: (0, 0), (0, 4), (−3, 0). Then translate 1 right and 1 up: (1, 1), (1, 5), (−2, 1) ✓. **Congruent.**

**Order matters.** For P(2, 5): translate 3 right then reflect over the y-axis → (5, 5) → **(−5, 5)**. Reflect first then translate → (−2, 5) → **(1, 5)**. Different results.

**Remember:** if the corresponding lengths or angles are different, no sequence of rigid motions can work, so the figures are not congruent.

---

## 36.6 Dilations (8.G.A.3)

A dilation with center O and **scale factor k** moves each point P to P′ on ray OP so that **OP′ = k · OP**. About the origin:

**(x, y) → (kx, ky)**

- k > 1: **enlargement**. 0 < k < 1: **reduction**. k = 1: no change.
- Every length is multiplied by k; every angle is unchanged. The image is the same *shape* but not the same *size* — so it is **similar**, not congruent (unless k = 1).

![Dilation by 2](assets/ch036-dilation.svg)

**Example 36.10.** Dilate A(1, 1), B(3, 1), C(1, 2) by k = 2 about the origin: A′(2, 2), B′(6, 2), C′(2, 4). AB = 2, A′B′ = 4 ✓.

**Example 36.11 (reduction).** Dilate (6, 4) and (−4, 8) by k = ½: **(3, 2)** and **(−2, 4)**.

**Area:** Lengths are multiplied by k, so **area is multiplied by k²**. △ABC above has area ½ · 2 · 1 = 1; △A′B′C′ has area ½ · 4 · 2 = 4 = 2² · 1 ✓.

### Summary of coordinate rules
![Rules table](assets/ch036-rules.svg)

---

## 36.7 Symmetry

A figure has **line symmetry** if a mirror line splits it into two halves that match under reflection. It has **rotational symmetry** if a turn of less than 360° about its centre maps it onto itself. The **order** is the number of times it fits in one full turn; the smallest turning angle is 360° ÷ order.

| Figure | Lines of symmetry | Order of rotation | Smallest angle |
|---|---|---|---|
| Equilateral triangle | 3 | 3 | 120° |
| Rectangle (not square) | 2 | 2 | 180° |
| Square | 4 | 4 | 90° |
| Parallelogram (not rhombus) | 0 | 2 | 180° |
| Regular hexagon | 6 | 6 | 60° |
| Letter H | 2 | 2 | 180° |
| Letter S | 0 | 2 | 180° |

A regular n-gon has n lines of symmetry and rotational order n.

![Lines of symmetry and rotational symmetry of common figures](assets/ch036-symmetry.svg)

**Example 36.12.** The rectangle's lines of symmetry join midpoints of opposite sides, not its diagonals. A diagonal does not map a non-square rectangle onto itself.

## 36.8 Congruence of Triangles: Criteria and Proofs

Two triangles are congruent if one maps onto the other by rigid motions. You do not need all six matching parts. Any of these five conditions is enough:

- **SSS** three sides equal; **SAS** two sides and the **included** angle;
- **ASA** two angles and the included side; **AAS** two angles and a non-included side;
- **RHS** (right angle, hypotenuse, side) for right triangles.

**AAA** (same shape, any size) and **SSA** (the angle is not between the sides) do **not** prove congruence.

![The five congruence criteria](assets/ch036-criteria.svg)

Once triangles are congruent, **CPCTC** says all their remaining matching parts are equal.

**Example 36.13 (isosceles base angles).** Given AB = AC, prove ∠B = ∠C. Draw the bisector AD of ∠A, meeting BC at D. In △ABD and △ACD: AB = AC (given), ∠BAD = ∠CAD (construction), AD = AD (common). So △ABD ≅ △ACD by SAS and ∠B = ∠C by CPCTC.

**Example 36.14 (diagonals of a rectangle).** In rectangle ABCD, prove AC = BD.

- In △ABC and △DCB: AB = DC (opposite sides), ∠ABC = ∠DCB = 90°, BC = CB (common).
- SAS gives △ABC ≅ △DCB, so AC = DB.

## 36.9 Composing Reflections

Reflecting twice in a row gives a rigid motion again.

- **Parallel mirrors** a distance d apart: the result is a **translation** of 2d, perpendicular to the mirrors.
- **Mirrors meeting at an angle θ**: the result is a **rotation** about their intersection through 2θ.

![Two reflections make a translation or a rotation](assets/ch036-composition.svg)

**Example 36.15.** Reflect (2, 3) over x = 1, then over x = 4. First: x → 2(1) − 2 = 0, giving (0, 3).

- Second: x → 2(4) − 0 = 8, giving (8, 3).
- The mirrors are 3 apart, so the translation is 2 × 3 = 6 to the right. ✓

**Example 36.16.** Reflecting in the x-axis and then in the y-axis: (x, y) → (x, −y) → (−x, −y), a 180° rotation about O (the axes meet at 90°, and 2 × 90° = 180°).

## 36.10 Reflection over y = x and y = −x

Reflecting over the line **y = x** swaps the coordinates: (a, b) → (b, a). Reflecting over **y = −x** gives (a, b) → (−b, −a).

![Reflection of triangle ABC over y = x](assets/ch036-yx.svg)

**Example 36.17.** A(1, 2), B(4, 2), C(1, 4) reflected over y = x become A′(2, 1), B′(2, 4), C′(4, 1). Check: BC = √(9 + 4) = √13 and B′C′ = √(4 + 9) = √13 (reflection keeps length).

---

## Common Mistakes
1. Moving the figure the wrong way: in (x + a, y + b), **negative** a moves **left**.
2. Reflecting over the x-axis but changing the x-coordinate (it is **y** that changes sign).
3. Confusing 90° counterclockwise (−y, x) with clockwise (y, −x).
4. Believing dilations keep side lengths. They multiply them by k.
5. Doubling the scale factor and expecting area to double — area multiplies by **k²**.
6. Ignoring order in a sequence of transformations.

---

## Practice Sets

### Level A — Skills
1. Translate (−2, 5) by (x, y) → (x + 4, y − 7).
2. Translate A(0, 0), B(3, 1), C(1, 4) two units left and three units up.
3. Reflect (5, −3) over the x-axis and over the y-axis.
4. Rotate (2, 5) about the origin by 90°, 180° and 270° counterclockwise.
5. Dilate (4, −6) about the origin with scale factor ½ and with scale factor 3.
6. Which transformations always preserve side lengths and angles?
7. Reflect △ABC with A(2, 1), B(6, 1), C(2, 4) over the y-axis. Show that AB = A′B′.
8. True or false: a 90° rotation changes the size of a figure.

### Level B — Applications
9. △PQR has P(1, 2), Q(3, 2), R(3, 5). Rotate it 90° counterclockwise about the origin, then translate 1 unit right. Give the final coordinates.
10. △ABC: A(1, 2), B(4, 2), C(4, 6). △DEF: D(−1, −2), E(−4, −2), F(−4, −6). Are they congruent? Describe a rigid motion.
11. A triangle has area 6 square units. After a dilation with k = 3, what is its area?
12. Dilate X(2, 2), Y(6, 2), Z(2, 5) by k = 1.5 about the origin. Find the new length of XY.
13. Reflect △ABC with A(1, 1), B(4, 1), C(1, 3) over the x-axis, then translate 4 units right. Give the final vertices.
14. For P(2, 5), find the result of (a) translate (3, 0) then reflect over the y-axis; (b) reflect over the y-axis then translate (3, 0). Compare.
15. A photo 8 cm by 6 cm is dilated by k = 2.5. Find the new dimensions and the ratio of the areas.

### Level C — Challenge
16. Reflecting over the line y = x swaps coordinates: (x, y) → (y, x). Reflect (2, 5) and (−3, 1). Check that the midpoint of P and P′ lies on y = x for P(2, 5).
17. Show that reflecting over the y-axis and then over the x-axis is the same as a 180° rotation about the origin.
18. A dilation with center (2, 1) and scale factor 2 sends A(4, 5) to A′. Find A′. (Hint: A′ = center + 2·(A − center).)
19. A dilation maps (3, 6) to (1, 2). What is the scale factor (center at the origin)? What is the image of (−9, 12)?

### Level D — Extension
20. Give the lines of symmetry and the order of rotational symmetry of a regular hexagon, and its smallest turning angle.
21. Find the lines of symmetry and rotational order of the letters H, Z and E.
22. Reflect (5, −2) over y = x and over y = −x.
23. Reflect (2, 3) over the line x = 1 and then over x = 4. Which single transformation does this equal?
24. Two mirrors meet at 35°. What single transformation equals reflecting in one and then the other?
25. Prove that if AB = AC in △ABC then ∠B = ∠C.
26. Prove that the diagonals of a rectangle ABCD are equal.
27. Name the criterion (or say "none") for each pair: (a) AB = DE, BC = EF, ∠B = ∠E; (b) ∠A = ∠D, ∠B = ∠E, ∠C = ∠F; (c) right triangles with equal hypotenuses and one equal leg; (d) AB = DE, ∠A = ∠D, BC = EF.
28. (HOTS) A(1, 1), B(5, 1), C(1, 4) is reflected over y = x. Find the image and verify BC = B′C′.

---

## Chapter Summary
- **Symmetry:** a regular n-gon has n mirror lines and rotational order n; angle = 360° ÷ order.
- **Congruence:** SSS, SAS, ASA, AAS, RHS prove it; AAA and SSA do not. CPCTC then gives all other equal parts.
- **Two reflections:** parallel mirrors d apart → translation 2d; mirrors at θ → rotation 2θ. Over y = x: (a, b) → (b, a).
- Translations, reflections and rotations are **rigid motions**: they preserve lengths, angles and parallelism.
- Translation: (x + a, y + b). Reflections: x-axis (x, −y); y-axis (−x, y). Rotations (ccw): 90° (−y, x); 180° (−x, −y); 270° (y, −x).
- **Congruent** figures are related by a sequence of rigid motions.
- Dilation: (kx, ky). Lengths × k, angles unchanged, area × k². The image is similar to the pre-image.

---

## Answer Key
1. (2, −2).
2. A′(−2, 3), B′(1, 4), C′(−1, 7).
3. Over x-axis: (5, 3). Over y-axis: (−5, −3).
4. 90°: (−5, 2); 180°: (−2, −5); 270°: (5, −2).
5. k = ½: (2, −3); k = 3: (12, −18).
6. Translations, reflections and rotations (not dilations unless k = 1).
7. A′(−2, 1), B′(−6, 1), C′(−2, 4). AB = 6 − 2 = 4; A′B′ = |−6 − (−2)| = 4.
8. False — rotations preserve size.
9. Rotation: P′(−2, 1), Q′(−2, 3), R′(−5, 3); translate right 1: (−1, 1), (−1, 3), (−4, 3).
10. D, E, F are the images under a 180° rotation about the origin, (x, y) → (−x, −y); they are congruent.
11. 6 × 3² = 54 square units.
12. X′(3, 3), Y′(9, 3), Z′(3, 7.5); X′Y′ = 6 (= 1.5 × 4).
13. After reflection: (1, −1), (4, −1), (1, −3); after translation: (5, −1), (8, −1), (5, −3).
14. (a) (5, 5) → (−5, 5). (b) (−2, 5) → (1, 5). Different, so order matters.
15. 20 cm by 15 cm; area ratio 2.5² = 6.25 (from 48 cm² to 300 cm²).
16. (2, 5) → (5, 2); (−3, 1) → (1, −3). Midpoint of (2, 5) and (5, 2) is (3.5, 3.5), on y = x ✓.
17. (x, y) → (−x, y) → (−x, −y), which is the 180° rotation rule.
18. A − center = (2, 4); doubled (4, 8); A′ = (2 + 4, 1 + 8) = (6, 9).
19. k = 1/3 (1 = 3k); (−9, 12) → (−3, 4).
20. 6 lines of symmetry; order 6; 60°.
21. H: 2 lines, order 2. Z: 0 lines, order 2. E: 1 line (horizontal), order 1.
22. Over y = x: (−2, 5). Over y = −x: (a, b) → (−b, −a) = (2, −5).
23. (0, 3) then (8, 3). A translation 6 units right (2 × the gap 3).
24. A rotation about the point where the mirrors meet through 2 × 35° = 70°.
25. Draw the bisector AD of ∠A. AB = AC, ∠BAD = ∠CAD, AD = AD ⇒ △ABD ≅ △ACD (SAS) ⇒ ∠B = ∠C (CPCTC).
26. △ABC and △DCB: AB = DC, ∠B = ∠C = 90°, BC common ⇒ SAS ⇒ AC = DB.
27. (a) SAS (b) none (AAA) (c) RHS (d) none (SSA: the angle is not between the sides).
28. A′(1, 1), B′(1, 5), C′(4, 1). BC = √(16 + 9) = 5 and B′C′ = √(9 + 16) = 5 ✓.
