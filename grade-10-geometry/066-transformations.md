# Chapter 66 — Transformations and Symmetry
*Grade 10 (Geometry)*

## Learning Goals
By the end of this chapter you will be able to:
- Describe transformations as functions that take points in the plane to points in the plane.
- Perform and describe translations, reflections and rotations, with and without coordinates.
- Distinguish rigid motions (which preserve distance and angle) from dilations.
- Compose transformations and describe the result; recognize that order matters.
- Describe the rotation and reflection symmetries of a figure, including regular polygons.
- Use rigid motions to define congruence and to show two figures are congruent.
- Perform dilations and relate them to similarity.

## Vocabulary
**transformation**, **image**, **pre-image**, **rigid motion (isometry)**, **translation**, **reflection**, **line of reflection**, **rotation**, **center of rotation**, **dilation**, **scale factor**, **composition**, **glide reflection**, **line symmetry**, **rotational symmetry**, **congruent**.

---

## 66.1 Transformations and Rigid Motions (G-CO.A.2)

A **transformation** assigns to each point P of the plane exactly one **image** point P′. A transformation is a function whose inputs and outputs are points. We write P → P′.

A **rigid motion** (or **isometry**) preserves **distance** and **angle measure**. Translations, reflections and rotations are rigid motions. They move a figure without changing its size or shape. A **dilation** is not rigid (it changes lengths).

Rigid motions also take lines to lines, segments to segments of equal length, and parallel lines to parallel lines.

![Coordinate rules](assets/ch066-rules-table.svg)

---

## 66.2 Translations

A **translation** slides every point the same distance in the same direction. It is described by a **vector** ⟨a, b⟩: (x, y) → (x + a, y + b).

![Translation](assets/ch066-translation.svg)

**Example 66.1.** Translate A(2, −1) and B(5, 3) by ⟨−4, 2⟩.
A′ = (2 − 4, −1 + 2) = (−2, 1); B′ = (5 − 4, 3 + 2) = (1, 5).
Check: AB = √(3² + 4²) = 5 and A′B′ = √(3² + 4²) = 5 ✓. The segments are also parallel.

**Why it is rigid:** every difference of coordinates stays the same, so distances (which depend only on coordinate differences) stay the same.

---

## 66.3 Reflections

A **reflection** in line m sends P to P′ so that **m is the perpendicular bisector of PP′** (points on m stay fixed). It reverses orientation (clockwise becomes counterclockwise).

![Reflection](assets/ch066-reflection.svg)

**Coordinate rules**
- In the x-axis: (x, y) → (x, −y)
- In the y-axis: (x, y) → (−x, y)
- In the line y = x: (x, y) → (y, x)
- In the vertical line x = c: (x, y) → (2c − x, y); in y = c: (x, y) → (x, 2c − y)

**Example 66.2.** P(3, −2).
- x-axis: (3, 2). y-axis: (−3, −2). y = x: (−2, 3).
- Line x = 5: (2·5 − 3, −2) = (7, −2).
- Line y = −1: (3, 2(−1) − (−2)) = (3, 0).

---

## 66.4 Rotations

A **rotation** about a center C through angle θ moves each point along a circle centered at C. Every point stays the same distance from C, and ∠PCP′ = θ. Counterclockwise is the positive direction.

![Rotation](assets/ch066-rotation.svg)

**Rotations about the origin**
- 90° ccw: (x, y) → (−y, x)
- 180°: (x, y) → (−x, −y)
- 270° ccw (= 90° cw): (x, y) → (y, −x)

**Example 66.3.** Rotate P(4, 1) about the origin: 90° ccw → (−1, 4); 180° → (−4, −1); 270° ccw → (1, −4).

**Rotation about another center.** Shift the center to the origin, rotate, then shift back.
**Example 66.4.** Rotate P(4, 1) by 90° ccw about C(1, 1). Subtract C: (3, 0). Rotate: (0, 3). Add C: **(1, 4)**. Check: CP = 3 and CP′ = 3 ✓.

---

## 66.5 Compositions of Transformations

A **composition** applies one transformation after another. **Order matters.**

**Example 66.5.** Point (2, 3). Translate by ⟨3, 0⟩ then reflect in the y-axis: (2, 3) → (5, 3) → (−5, 3).
Reflect in the y-axis first, then translate: (2, 3) → (−2, 3) → (1, 3). Different results!

**Useful facts**
- Reflection in the y-axis followed by reflection in the x-axis: (x, y) → (−x, y) → (−x, −y), a **rotation by 180°** about the origin.
- **Two reflections in parallel lines** = a **translation** by twice the distance between the lines, perpendicular to them.
- **Two reflections in intersecting lines** = a **rotation** about the intersection point by **twice the angle** between the lines.
- A **glide reflection** (reflection followed by a translation parallel to the line) is a rigid motion that is not a pure translation, reflection or rotation.

![Two reflections](assets/ch066-composition.svg)

**Example 66.6.** Lines m: x = 3 and n: x = 6 are 3 apart.

- Reflecting F in m then in n translates it by 2 × 3 = 6 to the right: in the figure the letter F occupies x = 0 to 2.
- Reflecting in m (x → 6 − x) gives F′ at x = 4 to 6, the mirror image.
- Reflecting F′ in n (x → 12 − x) gives F″ at x = 6 to 8.
- Net effect x → x + 6: F″ is F translated 6 units right, twice the distance 3 between the mirrors.

---

## 66.6 Symmetry

A figure has **line (reflection) symmetry** if a reflection maps it onto itself, and **rotational symmetry** if a rotation of less than 360° maps it onto itself.

![Symmetry of regular polygons](assets/ch066-symmetry.svg)

A regular n-gon has **n lines of symmetry** and rotational symmetry for every multiple of 360°/n, so 2n symmetries in all (n rotations, counting 0°, plus n reflections).

| Figure | Lines of symmetry | Smallest rotation |
|---|---|---|
| Equilateral triangle | 3 | 120° |
| Square | 4 | 90° |
| Non-square rectangle | 2 | 180° |
| Rhombus (not square) | 2 | 180° |
| Parallelogram (not rectangle or rhombus) | 0 | 180° |
| Isosceles trapezoid | 1 | none (360°) |
| Circle | infinitely many | any angle |

**Why a rectangle's diagonals are not symmetry lines:** reflecting in a diagonal would move a long side onto a short side.

---

## 66.7 Congruence and Rigid Motions (G-CO.B.6)

Two figures are **congruent** if and only if a sequence of rigid motions maps one onto the other. This is the *definition* from which the triangle congruence criteria (SSS, SAS, ASA) are proved.

**Example 66.7.** Show that △PQR with P(0, 0), Q(3, 0), R(0, 4) is congruent to △P′Q′R′ with P′(2, 2), Q′(2, 5), R′(−2, 2).
1. Rotate 90° ccw about the origin: (0, 0), (3, 0) → (0, 3), (0, 4) → (−4, 0).
2. Translate by ⟨2, 2⟩: (2, 2), (2, 5), (−2, 2). These are P′, Q′, R′.
A rotation followed by a translation is a rigid motion, so the triangles are congruent. (Check: both have sides 3, 4, 5.)

---

## 66.8 Dilations (G-SRT.A.1)

A **dilation** with center C and scale factor k > 0 sends P to P′ on ray CP with CP′ = k · CP. For center the origin, (x, y) → (kx, ky). If k > 1 it enlarges; if 0 < k < 1 it shrinks.

![Dilation](assets/ch066-dilation.svg)

**Properties.** A dilation sends a line not through C to a **parallel** line, preserves angle measures, multiplies lengths by k, and multiplies areas by k².

**Example 66.8.** Dilate (2, −1) by 3 about the origin → (6, −3). Dilate P(3, 2) by 2 about C(1, 1): CP = (2, 1), so P′ = C + 2(2, 1) = (5, 3).

**Similarity.** Two figures are similar if a sequence of rigid motions and dilations maps one onto the other.

---

## Common Mistakes
- **Wrong order of composition.** Do the first transformation first.
- **Confusing reflection rules:** in the x-axis the *y*-coordinate changes sign; in the y-axis the *x*-coordinate does.
- **Rotating clockwise instead of counterclockwise:** 90° ccw is (−y, x); 90° cw is (y, −x).
- **Calling a dilation a rigid motion.** Dilations (k ≠ 1) change lengths.
- **Counting diagonals of a non-square rectangle** as lines of symmetry.
- **Rotating about a point other than the origin without shifting** the center first.

---

## Practice Sets

### Level A — Skills
1. Translate (−3, 4) by ⟨5, −2⟩.
2. Reflect (6, −5) in the x-axis and then, separately, in the y-axis.
3. Reflect (2, 7) in the line y = x.
4. Rotate (−2, 5) by 90° counterclockwise about the origin.
5. Rotate (3, −4) by 180° about the origin.
6. Rotate (3, −4) by 90° clockwise about the origin.
7. Dilate (−4, 6) by a factor of ½ about the origin.
8. How many lines of symmetry does a regular octagon have, and what is its smallest rotation angle?
9. How many lines of symmetry and what rotational symmetry does a non-square rectangle have?
10. Find the translation vector that maps (1, 5) to (−2, 9).

### Level B — Applications
11. △ABC has A(1, 2), B(4, 2), C(1, 6). Reflect it in the y-axis and then translate by ⟨2, 3⟩. Give the final vertices.
12. Show that order matters: apply "translate by ⟨4, 0⟩" and "rotate 90° ccw about the origin" to the point (1, 1) in both orders.
13. Reflect (0, 2) in x = 1 and then in x = 4. Which single transformation does this equal?
14. Two lines meet at a point at a 25° angle. Reflecting in one and then the other equals what single transformation?
15. Which of these are rigid motions: translation, rotation, reflection, dilation with k = 2?
16. A triangle with perimeter 12 and area 20 is dilated by a factor 3. Find the new perimeter and area.
17. △ABC has A(1, 1), B(1, 5), C(4, 1). △DEF has D(6, 2), E(2, 2), F(6, 5). Describe a sequence of rigid motions mapping △ABC onto △DEF.

### Level C — Challenge
18. A dilation maps (2, 1) to (5, 2) and (4, 1) to (11, 2). Find its scale factor and center.
19. A glide reflection reflects in the x-axis and then translates by ⟨4, 0⟩. Find the image of (0, 0) and (1, 2).
20. How many symmetries (rotations including the identity, and reflections) does a regular hexagon have? Explain a general rule for a regular n-gon.

---

## Chapter Summary
- A transformation is a function on points; rigid motions preserve distance and angle.
- Translation: (x, y) → (x + a, y + b). Reflection: the mirror line is the perpendicular bisector of PP′. Rotation: about a center by an angle, counterclockwise positive.
- Composition: order matters; two reflections give a translation (parallel lines) or a rotation (intersecting lines).
- A regular n-gon has n lines of symmetry and rotational symmetry of 360°/n.
- Figures are congruent exactly when rigid motions map one to the other.
- A dilation with factor k multiplies lengths by k and areas by k², keeping angles; figures related by dilation are similar.

---

## Answer Key
1. (2, 2).
2. (6, 5); (−6, −5).
3. (7, 2).
4. (−y, x) = (−5, −2).
5. (−3, 4).
6. 90° cw is (x, y) → (y, −x) = (−4, −3).
7. (−2, 3).
8. 8 lines; 45°.
9. 2 lines (the perpendicular bisectors of the sides); rotational symmetry of 180°.
10. ⟨−3, 4⟩.
11. After reflection: A′(−1, 2), B′(−4, 2), C′(−1, 6). After translation: A″(1, 5), B″(−2, 5), C″(1, 9).
12. Translate then rotate: (1, 1) → (5, 1) → (−1, 5). Rotate then translate: (1, 1) → (−1, 1) → (3, 1). Different results.
13. (0, 2) → (2, 2) → (6, 2). A translation of 6 to the right (twice the distance 3 between the lines).
14. A rotation about the intersection point by 50°.
15. Translation, rotation and reflection are rigid; the dilation is not.
16. Perimeter 36; area 20 · 9 = 180.
17. Rotate 90° ccw about the origin: A(1, 1) → (−1, 1), B(1, 5) → (−5, 1), C(4, 1) → (−1, 4). Then translate by ⟨7, 1⟩: (6, 2), (2, 2), (6, 5) = D, E, F.
18. Distance between the preimages is 2 and between the images is 6, so k = 3.
   - Center (x₀, y₀): 5 = 3·2 − 2x₀ → x₀ = 0.5; 2 = 3·1 − 2y₀ → y₀ = 0.5.
   - Check: 11 = 3·4 − 2(0.5) ✓.
   - Center (0.5, 0.5), k = 3.
19. (0, 0) → (0, 0) → (4, 0). (1, 2) → (1, −2) → (5, −2).
20. 12 symmetries: 6 rotations (0°, 60°, …, 300°) and 6 reflections. For a regular n-gon the count is 2n.
