# Chapter 38 — Similarity and Angle Relationships
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Define **similar** figures through sequences of rotations, reflections, translations and dilations.
- Use scale factors and proportions to find missing side lengths in similar figures.
- Use the **AA criterion** to decide when two triangles are similar.
- Solve indirect-measurement problems (shadows, mirrors, maps).
- Explain why the angles of a triangle add to **180°** and use the **exterior angle theorem**.
- Identify and use angle pairs formed when a **transversal** crosses parallel lines.
- Use the interior and exterior angle sums of **polygons**, and the number of diagonals.
- State and prove properties of **parallelograms, rectangles, rhombuses, squares, kites and trapezia**.
- Use SSS and SAS similarity and the **basic proportionality theorem**; construct a quadrilateral from five measurements.

## Vocabulary
Additional terms: **polygon**, **convex/concave**, **regular polygon**, **diagonal**, **parallelogram**, **rhombus**, **kite**, **trapezium** (U.S. *trapezoid*), **basic proportionality theorem** (Thales).

**similar** (~), **scale factor**, **corresponding sides / angles**, **proportion**, **AA similarity**, **interior angle**, **exterior angle**, **remote interior angles**, **parallel lines**, **transversal**, **corresponding angles**, **alternate interior angles**, **same-side interior angles**, **vertical angles**, **supplementary**.

---

## 38.1 Similar Figures and Dilations (8.G.A.4)

Two figures are **similar** if one can be mapped onto the other by a **sequence** of rotations, reflections, translations **and dilations**. Similar figures have the same shape, but not necessarily the same size.

A dilation with center O and scale factor k sends each point P to P′ on ray OP with OP′ = k · OP.

![Dilation with center O](assets/ch038-dilation-center.svg)

- Corresponding **angles are equal**.
- Corresponding **sides are proportional**: each image side = k × the pre-image side.
- The rigid motions (translate, reflect, rotate) may then move the enlarged figure anywhere — position and orientation do not matter for similarity.

**Example 38.1.** △ABC has vertices (0, 0), (4, 0), (0, 3).

- Dilating about the origin with k = 2 gives (0, 0), (8, 0), (0, 6).
- Rotating this 90° counterclockwise gives (0, 0), (0, 8), (−6, 0).
- The final triangle is similar to △ABC: a dilation followed by a rotation.

**Congruent vs. similar:** congruent figures are similar with scale factor 1.

---

## 38.2 Scale Factor and Proportions

If △ABC ~ △DEF, corresponding sides have the same ratio, the **scale factor**:

AB/DE = BC/EF = AC/DF.

![Similar triangles](assets/ch038-similar.svg)

The triangle 3-4-5 and the triangle 6-8-10 are similar: 6/3 = 8/4 = 10/5 = 2.

**Example 38.2.** △ABC ~ △DEF with AB = 6, DE = 9, BC = 8. Find EF and the scale factor from ABC to DEF.
- Scale factor = DE/AB = 9/6 = **1.5**.
- EF = 1.5 × 8 = **12**. (Or solve 6/9 = 8/EF → EF = 12.)

**Example 38.3 (perimeter and area).** If the scale factor is k, then **perimeters** are in ratio k and **areas** are in ratio **k²**. A triangle with sides 3, 4, 5 (perimeter 12, area 6) scaled by 2 has perimeter 24 and area 24 = 4 · 6.

**Example 38.4 (a rectangle).** A 4 × 6 photo is enlarged so the short side is 10. The scale factor is 10/4 = 2.5, so the long side is 6 × 2.5 = **15**.

**Example 38.5 (nested triangles).** In △ABC, DE ∥ BC with D on AB and E on AC.

- AD = 4, DB = 2, DE = 6. △ADE ~ △ABC (they share ∠A and have equal corresponding angles).
- AB = 4 + 2 = 6, so AD/AB = DE/BC → 4/6 = 6/BC → BC = **9**.

---

## 38.3 The AA Criterion

**AA (Angle-Angle) similarity:** if two angles of one triangle equal two angles of another, the triangles are similar.

**Why it works:** the angles of any triangle sum to 180° (see 27.5), so the third angles must be equal too. Then all three angle pairs match, so one triangle can be enlarged/shrunk to fit the other.

![AA similarity](assets/ch038-aa.svg)

**Example 38.6.** One triangle has angles 40° and 70°; another has 70° and 70°.

- Third angles: 180 − 40 − 70 = 70, and 180 − 70 − 70 = 40.
- Both are {40°, 70°, 70°} → **similar**.

**Example 38.7.** Angles 30°, 60°, 90° vs. 45°, 45°, 90° → only one pair (90°) matches → **not similar**.

---

## 38.4 Indirect Measurement

Sunlight makes similar triangles: objects and their shadows form right triangles with the same angle at the ground.

![Shadow problem](assets/ch038-shadow.svg)

**Example 38.8.** A 1.6 m tall person casts a 2 m shadow at the same moment a tree casts a 15 m shadow. Height h of the tree: h/1.6 = 15/2 → h = 1.6 × 7.5 = **12 m**.

**Example 38.9.** A 5 ft child casts an 8 ft shadow; a flagpole casts a 40 ft shadow. h/5 = 40/8 = 5 → h = **25 ft**.

---

## 38.5 Angles of a Triangle (8.G.A.5)

**Triangle Angle Sum:** the interior angles of a triangle add up to **180°**.

**Proof.** Through vertex A draw a line parallel to BC. The angle at A on the left equals ∠B (alternate interior angles), and the angle at A on the right equals ∠C. Together with ∠A they form a straight angle: x + y + z = 180°.

![Angle sum proof](assets/ch038-angle-sum.svg)

**Example 38.10.** Two angles of a triangle are 48° and 67°. Third: 180 − 48 − 67 = **65°**.

**Example 38.11.** Angles x, 2x and 3x: 6x = 180 → x = 30; angles are **30°, 60°, 90°**.

**Polygons.** Cut an n-sided polygon into (n − 2) triangles from one vertex: the interior angle sum is **(n − 2) × 180°**. A quadrilateral: 360°.

### Exterior angles
An **exterior angle** is formed by extending one side of a triangle. It equals the **sum of the two remote interior angles**.

![Exterior angle](assets/ch038-exterior.svg)

**Why:** interior ∠C + exterior = 180°, and ∠A + ∠B + ∠C = 180°, so exterior = ∠A + ∠B.

**Example 38.12.** Remote interior angles 60° and 70° → exterior **130°**. If an exterior angle is 115° and one remote interior angle is 40°, the other remote angle is 115 − 40 = **75°**.

---

## 38.6 Parallel Lines Cut by a Transversal

A line (**transversal**) crossing two parallel lines makes eight angles. When ℓ ∥ m:

| Pair | Position | Relationship |
|---|---|---|
| **Corresponding** (∠1 & ∠5, ∠2 & ∠6, ∠3 & ∠7, ∠4 & ∠8) | same side of the transversal, same position | equal |
| **Alternate interior** (∠3 & ∠6, ∠4 & ∠5) | between the lines, opposite sides | equal |
| **Alternate exterior** (∠1 & ∠8, ∠2 & ∠7) | outside the lines, opposite sides | equal |
| **Same-side interior** (∠3 & ∠5, ∠4 & ∠6) | between the lines, same side | supplementary (sum 180°) |
| **Vertical** (∠1 & ∠4, ∠2 & ∠3) | opposite at one crossing | equal |
| **Linear pair** (∠1 & ∠2) | adjacent on a line | sum 180° |

![Parallel lines and a transversal](assets/ch038-transversal.svg)

**Example 38.13.** In the figure, ℓ ∥ m and ∠4 = 65°.
- ∠1 = 65° (vertical with ∠4); ∠5 = 65° (alternate interior with ∠4) and ∠8 = 65°.
- ∠2 = 180 − 65 = **115°**, and so are ∠3, ∠6 and ∠7.

**Example 38.14 (algebra).** Alternate interior angles are (3x + 10)° and (5x − 30)°.

- Set equal: 3x + 10 = 5x − 30 → 40 = 2x → x = 20.
- Each angle is 3(20) + 10 = **70°**.

**Converse:** if corresponding (or alternate interior) angles are equal, the lines are parallel.

---

## 38.7 Polygons: Interior and Exterior Angles

A convex n-sided polygon splits into (n − 2) triangles from one vertex, so the **interior angle sum is (n − 2) × 180°**. Walking around the polygon, extending one side at each vertex, you turn through a full circle: the **exterior angles always add to 360°**, whatever n is.

For a **regular** polygon every exterior angle is 360° ÷ n and every interior angle is 180° − 360°/n. The number of diagonals is n(n − 3)/2.

![Exterior angles of a polygon add to 360 degrees](assets/ch038-polygon-exterior.svg)

**Example 38.15.** A regular polygon has exterior angle 24°. Then n = 360 ÷ 24 = 15, each interior angle is 156°, the interior sum is 13 × 180° = 2340°, and it has 15 × 12 ÷ 2 = 90 diagonals.

**Example 38.16.** Three exterior angles of a quadrilateral are 70°, 80° and 90°. The fourth is 360° − 240° = 120°, so its interior angle is 60°.

## 38.8 Quadrilaterals and Their Properties

Quadrilateral interior angles add to 360°. The family tree is below: each arrow means "is a special case of".

![The family of quadrilaterals](assets/ch038-quad-family.svg)

| Quadrilateral | Key properties |
|---|---|
| Parallelogram | opposite sides parallel and equal; opposite angles equal; diagonals bisect each other |
| Rectangle | parallelogram with 4 right angles; diagonals equal |
| Rhombus | parallelogram with 4 equal sides; diagonals bisect each other at 90° and bisect the angles |
| Square | rectangle and rhombus together |
| Kite | two pairs of adjacent equal sides; diagonals perpendicular |
| Trapezium | exactly one pair of parallel sides |

![A parallelogram and its diagonals](assets/ch038-parallelogram.svg)

**Example 38.17 (proof).** In parallelogram ABCD, prove AB = CD and BC = DA.

- Draw diagonal AC.
- Since AB ∥ DC, ∠BAC = ∠DCA (alternate angles); since BC ∥ AD, ∠BCA = ∠DAC.
- AC is common.
- Conclude: △ABC ≅ △CDA by ASA, and AB = CD, BC = DA by CPCTC. AB = CD, BC = DA by CPCTC.

**Example 38.18 (proof).** Diagonals of a parallelogram bisect each other.

- Let them meet at O. In △AOB and △COD: ∠OAB = ∠OCD, ∠OBA = ∠ODC (alternate angles) and AB = CD (Example 38.17).
- Conclude: △AOB ≅ △COD (ASA), giving AO = CO and BO = DO.

**Example 38.19.** Two adjacent angles of a parallelogram are in the ratio 2 : 3. They add to 180°, so they are 72° and 108°.

## 38.9 More Similarity: SSS, SAS and the Basic Proportionality Theorem

Triangles are similar if **(SSS)** all three side ratios are equal, or **(SAS)** two side ratios are equal and the included angles are equal. This is in addition to AA.

**Example 38.20.** Triangle 1 has sides 3, 4, 5; triangle 2 has 9, 12, 15. Ratios 9/3 = 12/4 = 15/5 = 3, so they are similar with scale factor 3 (and areas in ratio 9 : 1).

**Basic proportionality theorem (Thales).** A line parallel to one side of a triangle, meeting the other two sides, divides them in the same ratio: if DE ∥ BC then AD/DB = AE/EC.

*Proof outline:* △ADE ~ △ABC by AA (corresponding angles), so AD/AB = AE/AC. Write AB = AD + DB and AC = AE + EC and rearrange to get AD/DB = AE/EC.

![Basic proportionality theorem with AD = 4, DB = 6, AE = 2, EC = 3](assets/ch038-bpt.svg)

**Example 38.21.** DE ∥ BC with AD = 3, DB = 5, AE = 4.5. Then 3/5 = 4.5/EC → EC = 7.5.

## 38.10 Constructing Quadrilaterals

A triangle is fixed by 3 measurements but a quadrilateral needs **5**: for example four sides and one diagonal. Draw the diagonal, then build the two triangles on it using compass arcs.

![Construct a quadrilateral with AB = 5, BC = 4.5, CD = 3.5, DA = 3 and AC = 6](assets/ch038-construct.svg)

**Example 38.22.** To build ABCD with AB = 5, BC = 4.5, CD = 3.5, DA = 3, AC = 6, check first that each triangle is possible: △ABC has 5, 4.5, 6 (5 + 4.5 > 6 ✓) and △ACD has 3, 3.5, 6 (3 + 3.5 = 6.5 > 6 ✓). Then follow the steps in the figure.

---

## Common Mistakes
1. Matching sides in the wrong order: write the similarity statement △ABC ~ △DEF so that A↔D, B↔E, C↔F.
2. Using the scale factor for area. Areas scale by k², not k.
3. Setting up a proportion with mixed order, e.g. small/large = large/small.
4. Assuming lines are parallel because they look parallel — it must be given or proven.
5. Treating same-side interior angles as equal; they add to 180°.
6. For an exterior angle, adding the *adjacent* interior angle instead of the two remote ones.

---

## Practice Sets

### Level A — Skills
1. A triangle with sides 4, 6, 8 is dilated by scale factor 2.5. Find the new sides.
2. △ABC ~ △DEF with AB = 4, DE = 10, BC = 6, AC = 8. Find the scale factor, EF and DF.
3. Are these triangles similar? (a) angles 40°, 70°, 70° and 70°, 40°, 70° (b) 30°, 60°, 90° and 45°, 45°, 90°.
4. Two angles of a triangle are 48° and 67°. Find the third.
5. Angles of a triangle are x, x + 10 and x + 20. Find them.
6. (a) Remote interior angles 35° and 80°: find the exterior angle. (b) Exterior angle 142°, one remote angle 57°: find the other.
7. ℓ ∥ m cut by a transversal; ∠4 = 72° (use the figure in 27.6). Find ∠1, ∠2, ∠5 and ∠6.
8. Name each relationship: (a) ∠3 and ∠6 (b) ∠2 and ∠6 (c) ∠4 and ∠6.

### Level B — Applications
9. A 3 m pole casts a 4.5 m shadow; a building casts a 60 m shadow. Find the building's height.
10. A 4 × 6 rectangle is enlarged so its shorter side is 10. Find the area of the larger rectangle.
11. △ADE ~ △ABC with DE ∥ BC, AD = 4, AB = 10 and DE = 6. Find BC.
12. Alternate interior angles are (3x + 10)° and (5x − 30)°. Find x and the angle.
13. Corresponding angles (parallel lines) are (4x − 5)° and (3x + 15)°. Find x and the angles.
14. Same-side interior angles are (2x + 20)° and (x + 10)°. Find x and both angles.
15. The perimeter of a smaller triangle is 24 and its area is 18. A similar triangle has scale factor 5/3. Find its perimeter and area.

### Level C — Challenge
16. The angles of a triangle are in ratio 2 : 3 : 4. Find them.
17. Describe a sequence of transformations taking △ABC (0, 0), (4, 0), (0, 3) onto △GHI (0, 0), (0, 8), (−6, 0). Are they similar or congruent?
18. In a triangle, the exterior angle at C is 120° and ∠A = 2∠B. Find ∠A and ∠B.
19. Show that the interior angles of a quadrilateral add to 360° and find the sum for a pentagon and a hexagon.

### Level D — Extension
20. Find the interior angle sum of a decagon and each interior angle of a regular decagon. How many diagonals does it have?
21. Each exterior angle of a regular polygon is 40°. How many sides does it have?
22. Three exterior angles of a quadrilateral are 80°, 95° and 110°. Find the interior angle at the fourth vertex.
23. Two adjacent angles of a parallelogram are in the ratio 4 : 5. Find all four angles.
24. The diagonals of a rhombus are 24 cm and 10 cm. Find its side and its perimeter.
25. Prove that opposite angles of a parallelogram are equal.
26. Prove that the diagonals of a rhombus are perpendicular.
27. DE ∥ BC in △ABC with AD = 6, DB = 9, AE = 4. Find EC and AC.
28. Are triangles with sides 6, 8, 10 and 9, 12, 15 similar? Which criterion? What is the ratio of their areas?
29. (HOTS) Is it possible to draw a quadrilateral with sides 5, 5, 5, 5 and diagonal AC = 12? Explain.

---

## Chapter Summary
- **Polygons:** interior sum (n − 2) × 180°; exterior sum 360°; regular exterior angle 360°/n; diagonals n(n − 3)/2.
- **Parallelogram** properties follow from ASA/SAS congruence; rectangle: equal diagonals; rhombus: perpendicular diagonals.
- **SSS** and **SAS** similarity extend AA; a line parallel to a side divides the other two sides in equal ratios (basic proportionality).
- A quadrilateral needs 5 measurements to construct.
- **Similar** = same shape, related by dilation and rigid motions; angles equal, sides proportional.
- Scale factor k: lengths × k, perimeter × k, area × k².
- **AA**: two equal angle pairs ⇒ similar triangles.
- Triangle angle sum = **180°**; exterior angle = sum of the two remote interior angles.
- Parallel lines + transversal: corresponding, alternate interior, alternate exterior and vertical angles are equal; same-side interior angles sum to 180°.
- Polygon interior angle sum: (n − 2) × 180°.

---

## Answer Key
1. 10, 15, 20.
2. k = 10/4 = 2.5; EF = 15; DF = 20.
3. (a) Yes (AA; same angle set). (b) No.
4. 65°.
5. 3x + 30 = 180 → x = 50; angles 50°, 60°, 70°.
6. (a) 115° (b) 142 − 57 = 85°.
7. ∠1 = 72°, ∠2 = 108°, ∠5 = 72°, ∠6 = 108°.
8. (a) alternate interior (equal) (b) corresponding (equal) (c) same-side interior (supplementary).
9. h/3 = 60/4.5 → h = 40 m.
10. 10 × 15 = 150 square units (scale factor 2.5; original area 24; 24 × 6.25 = 150).
11. 4/10 = 6/BC → BC = 15.
12. x = 20; angle 70°.
13. 4x − 5 = 3x + 15 → x = 20; both angles 75°.
14. 3x + 30 = 180 → x = 50; angles 120° and 60°.
15. Perimeter 24 × 5/3 = 40; area 18 × 25/9 = 50.
16. 9 parts = 180 → 20 per part: 40°, 60°, 80°.
17. Dilate by k = 2 about the origin: (0, 0), (8, 0), (0, 6); then rotate 90° counterclockwise: (0, 0), (0, 8), (−6, 0). Similar (scale factor 2), not congruent.
18. A + B = 120 and A = 2B → 3B = 120 → B = 40°, A = 80° (and ∠C = 60°).
19. A diagonal splits a quadrilateral into 2 triangles: 2 × 180 = 360°. Pentagon: 3 × 180 = 540°. Hexagon: 4 × 180 = 720°.
20. (10 − 2) × 180° = 1440°; each angle 144°; diagonals 10 × 7 ÷ 2 = 35.
21. 360 ÷ 40 = 9 sides.
22. Fourth exterior angle = 360° − (80 + 95 + 110)° = 75°, so the interior angle is 105°.
23. 4x + 5x = 180° → x = 20°: angles 80°, 100°, 80°, 100°.
24. Half-diagonals 12 and 5: side = √(144 + 25) = 13 cm; perimeter 52 cm.
25. In parallelogram ABCD, ∠A + ∠B = 180° and ∠B + ∠C = 180° (co-interior angles), so ∠A = ∠C. Similarly ∠B = ∠D. (Or: △ABC ≅ △CDA gives ∠B = ∠D.)
26. In rhombus ABCD with diagonals meeting at O: AB = CB, AO = CO (diagonals bisect), BO common ⇒ △ABO ≅ △CBO (SSS) ⇒ ∠AOB = ∠COB. They are a linear pair, so each is 90°.
27. 6/9 = 4/EC → EC = 6; AC = AE + EC = 10.
28. 6/9 = 8/12 = 10/15 = 2/3: similar by SSS. Area ratio = (2/3)² = 4 : 9.
29. No. Triangle ABC would have sides 5, 5, 12 but 5 + 5 = 10 < 12 (triangle inequality fails).
