# Chapter 22 — Scale Drawings and Geometric Constructions
*Grade 7*

## Learning Goals
By the end of this chapter you will be able to:
- Read and use a **scale** to find actual lengths and areas from a scale drawing, and to make new scale drawings at a different scale.
- Explain how lengths and areas change under a scale factor.
- Draw triangles and other figures with a ruler, protractor, and compass from given conditions.
- Decide when given measures make **no** triangle, **one** triangle, or **many** triangles.
- Describe the two-dimensional figures that result from slicing a three-dimensional figure (cross sections).
- Use the angles made by a transversal with parallel lines (corresponding, alternate interior, co-interior) and construct a line **parallel** to a given line through a point.
- Construct a triangle from **SSS**, **SAS**, **ASA** (and AAS) data, and a right triangle from **RHS** data (hypotenuse and one leg), with a ruler and compass (or protractor), and explain why each construction works.
- Compute the unknown measures of a constructed triangle and recognise the ambiguous SSA case.

## Vocabulary
**scale drawing**, **scale**, **scale factor**, **actual length**, **corresponding sides**, **compass**, **protractor**, **included angle**, **triangle inequality**, **congruent**, **cross section**, **prism**, **pyramid**, **plane**, **transversal**, **corresponding angles**, **alternate interior angles**, **co-interior (same-side interior) angles**, **parallel lines**, **hypotenuse**, **RHS**, **construction**, **arc**.

---

## 22.1 Scale Drawings
A **scale drawing** is a picture of a real object in which every length is multiplied by the **same** number, so the shape is the same but the size differs. The **scale** tells how drawing lengths relate to actual lengths, for example **1 cm = 2 m** or **1 inch : 40 miles**.

**Scale factor** = drawing length ÷ actual length (using the same unit). Because 1 cm = 2 m = 200 cm, the scale factor is 1/200: every drawing length is 1/200 of the real length.

![Scale drawing of a room](assets/ch022-room.svg)

**Example 22.1 — From drawing to actual.** On a map, 1 inch = 40 miles.

- Two towns are 3.5 inches apart on the map
- Actual distance = 3.5 × 40 = **140 miles**

**Example 22.2 — From actual to drawing.** A living room is 12 m by 7 m. Using 1 cm = 2 m: 12 ÷ 2 = **6 cm** and 7 ÷ 2 = **3.5 cm**.

**Example 22.3 — Unit conversion in the scale.** A model uses the ratio 1 : 50.

- A real door is 2.1 m = 210 cm tall
- Model height = 210 ÷ 50 = **4.2 cm**
- A rule of thumb: *convert both lengths to the same unit first*

**Example 22.4 — Finding the scale.** A 15-cm drawing of a bridge represents an actual length of 60 m = 6,000 cm.

- Scale factor = 15 ÷ 6,000 = 1/400
- Scale: **1 : 400** (1 cm = 4 m)

**Example 22.5 — Redrawing at a new scale.** A 12 ft by 20 ft patio is drawn at 1 in = 4 ft: 3 in × 5 in.

- To redraw at 1 in = 6 ft: 12 ÷ 6 = 2 in and 20 ÷ 6 = 3⅓ in
- A *smaller* drawing needs a *larger* number of feet per inch

### Lengths versus areas
Angle measures stay the same in a scale drawing. Lengths are multiplied by the scale factor k, but **areas are multiplied by k²**.

![Area scales by k squared](assets/ch022-area-scale.svg)

**Why it works.** A rectangle with sides a and b has area ab. Scaled by k, the sides are ka and kb, so the area is (ka)(kb) = k²·ab.

**Example 22.6.** In a drawing with scale 1 cm = 3 m, a garden is 24 cm².

- Each cm represents 3 m, so each cm² represents 3 × 3 = 9 m²
- Actual area = 24 × 9 = **216 m²**

**Example 22.7.** A 4 in × 6 in photo is enlarged by a scale factor of 2.5: 10 in × 15 in. Area goes from 24 to 150 in², which is 24 × 2.5² = 24 × 6.25 = 150 ✓.

---

## 22.2 Drawing Geometric Shapes
We can draw with a **ruler** (lengths), **protractor** (angles) and **compass** (circles and arcs of a fixed radius). A compass arc marks all points at one distance from a center, a very useful idea.

**Drawing an angle with a protractor.** Place the center at the vertex, line the baseline up with one ray, then mark the required degree measure on the correct scale (starting at 0 on your baseline).

**Example 22.8 — Right triangle by SAS.** Draw a triangle with sides 6 cm and 8 cm and an included angle of 90°.

- Draw the 6 cm segment, make a 90° angle at one end, mark 8 cm along the new ray, and join
- Measuring the third side gives **10 cm** (the 6-8-10 right triangle)

**Example 22.9 — Triangle by SSS with a compass.** Construct a triangle with sides 5, 4, 3 (units).
1. Draw AB = 5.
2. With the compass set to 4, draw an arc from A.
3. Set the compass to 3 and draw an arc from B.
4. The arcs meet at C. Join AC and BC.

![SSS construction](assets/ch022-sss.svg)

Any other student following the same recipe makes a **congruent** triangle, so three sides determine a unique triangle.

---

## 22.3 When Can a Triangle Be Built?

### The angle condition
The angles of every triangle add to **180°**. Angles 50°, 60°, 70° are possible (sum 180°); 50°, 60°, 80° are not (sum 190°). Given two angles 35° and 80°, the third is 180 − 115 = **65°**.

### The Triangle Inequality
Three lengths form a triangle only if **the sum of any two sides is greater than the third side.** If two short sides cannot "reach" across, there is a gap; if they exactly equal the third, the triangle is flat.

![Triangle inequality](assets/ch022-triangle-ineq.svg)

**Example 22.10.** Test 7, 8, 10: 7 + 8 = 15 > 10, 7 + 10 > 8, 8 + 10 > 7 — **yes**.
Test 4, 5, 10: 4 + 5 = 9 < 10 — **no**. Test 6, 6, 12: 6 + 6 = 12, not greater — **no** (flat).
Only the *two shortest sides* need to be checked against the longest.

**Example 22.11 — Range for the third side.** Two sides are 5 and 9. The third side x must satisfy 5 + 9 > x and x + 5 > 9, so **4 < x < 14**.

---

## 22.4 How Many Triangles? (Uniqueness)
Some sets of conditions fix exactly one triangle shape and size.

![Conditions that fix a triangle](assets/ch022-conditions.svg)

- **SSS, SAS, ASA** give one triangle (up to congruence).
- **AAA** gives triangles of the same *shape* but any *size* — a scale drawing family, not a single triangle.
- **Two sides and an angle that is *not* between them** can give no triangle, one, or two.

**Example 22.12.** Draw triangle ABC with AB = 6 cm, ∠A = 40°, ∠B = 60°.

- The angle sum gives ∠C = 80°
- Two angles and the side between them (ASA): the triangle is **unique**

**Example 22.13.** Is there a triangle with angles 90°, 90°, 30°? The sum is 210° > 180°, so **no**.

---

## 22.5 Cross Sections of Three-Dimensional Figures
A **cross section** is the two-dimensional shape you see when a **plane** slices through a solid.

![Slicing a rectangular prism](assets/ch022-cross-sections.svg)

**Right rectangular prism:**
- Slice **parallel to a face** → a rectangle congruent to that face.
- Slice **perpendicular to the base** (vertical) → a rectangle.
- Slice through opposite edges at a slant → a **parallelogram** (a rectangle in special cases).

**Right rectangular pyramid:**
- Slice **parallel to the base** → a rectangle (smaller than the base).
- Slice vertically through the apex → a **triangle**.

**Example 22.14.** A prism is 6 × 4 × 3 cm.

- A slice parallel to the 6 × 4 base has area 6 × 4 = **24 cm²**
- A slice parallel to the 4 × 3 face has area **12 cm²**

**Example 22.15.** A cube sliced parallel to a face gives a **square**. The same cube sliced along a diagonal plane through two opposite edges gives a **rectangle**.

---

## 22.6 Practical Geometry I: Parallel Lines
Constructions in this chapter use only an *unmarked straightedge* (for drawing lines) and a *compass* (for arcs), plus a ruler and protractor when lengths or angles are given. Always keep your compass setting while you draw a pair of matching arcs, and leave the arcs visible, since they are the "proof" of the construction.

### Angles made by a transversal
A line that crosses two other lines is a **transversal**. When it crosses two lines at eight angles:

![Angles made by a transversal](assets/ch022-transversal.svg)

| Pair (from the figure) | Name | If l ∥ m |
|---|---|---|
| 1 & 5, 2 & 6, 3 & 7, 4 & 8 | **corresponding** | equal |
| 3 & 6, 4 & 5 | **alternate interior** | equal |
| 3 & 5, 4 & 6 | **co-interior** (same-side interior) | add to 180° |

The converse is also true, and it is the key to the construction: **if a transversal makes equal corresponding angles (or equal alternate interior angles) with two lines, the lines are parallel.**

**Example 22.16 — Finding angles.** In the figure, l ∥ m and ∠3 = 115°.

- ∠6 = 115° (alternate interior)
- ∠5 = 180° − 115° = 65° (co-interior, or linear pair with ∠6)
- ∠1 = ∠5 = 65° (corresponding)
- ∠2 = 115° (vertical to ∠3)

**Example 22.17 — Are the lines parallel?** A transversal makes a pair of alternate interior angles of (3x + 10)° and (5x − 30)°.

- For l ∥ m they must be equal: 3x + 10 = 5x − 30 → x = 20, so each angle is 70°
- The lines are parallel only when x = 20

### Constructing a line through a point parallel to a given line
**Task.** Given a line l and a point P not on l, construct the line m through P with m ∥ l.

1. Mark any point Q on l and draw the line PQ (the transversal).
2. With centre Q and any radius r, draw an arc that cuts l at R and the line QP at S.
3. With the **same** radius and centre P, draw an arc above P that cuts line QP (extended beyond P) at T.
4. Set the compass to the distance RS. With centre T and this radius, draw an arc cutting the previous arc at U.
5. Draw the line through P and U. This is m.

![Construction of a parallel line](assets/ch022-parallel.svg)

**Why it works.** The construction copies ∠SQR to a new angle ∠TPU at P. These are *corresponding angles* for the transversal PQ, and they are equal. By the converse above, m ∥ l. (The arcs make triangles QRS and PUT with all three sides equal, so by SSS the two angles are equal; this is the same copying trick used in Chapter 21.)

**Alternate method (ruler and set square).** Place a set square so one edge lies along l, and a ruler along another edge. Hold the ruler still and slide the set square along it until its edge passes through P. Draw along that edge: the sliding keeps the angle with the ruler unchanged, so the new line is parallel. This is how parallel lines are drawn in technical drawing.

**Check by measuring.** Parallel lines stay the same distance apart. Measure the perpendicular distance from m to l at two different places: they should agree.

---

## 22.7 Practical Geometry II: Constructing Triangles
A triangle has six parts (three sides, three angles). We have seen that *three suitably chosen parts* are enough to fix a triangle. There are four standard cases, each of which corresponds to a congruence criterion proved in Chapter 21.

**Before you start: sketch.** Draw a rough sketch, label the given measures, and decide which side to draw first (usually the one that is between two other given parts).

### Case 1 — SSS (three sides)
**Construct △PQR with PQ = 4.5 cm, QR = 5.5 cm, PR = 4 cm.**
First check the triangle inequality: 4.5 + 4 = 8.5 > 5.5 ✓ (the two shorter sides together exceed the longest).
1. Draw QR = 5.5 cm.
2. From Q draw an arc of radius 4.5 cm.
3. From R draw an arc of radius 4 cm, cutting the first arc at P.
4. Join PQ and PR.

(The figure in 16.2 shows the same idea for 5, 4, 3.) *Why it works:* P must be 4.5 from Q **and** 4 from R, and the two circles meet at only two points (mirror images), so the triangle is unique up to reflection.

**If the lengths fail** the triangle inequality, the arcs never meet. For example 4, 3, 8: the arcs of radius 4 and 3 about the ends of an 8-cm segment cannot touch (4 + 3 < 8).

### Case 2 — SAS (two sides and the included angle)
**Construct △ABC with AB = 5 cm, ∠A = 50°, AC = 4 cm.**
1. Draw AB = 5 cm.
2. At A, use the protractor to draw a ray at 50° to AB.
3. With centre A and radius 4 cm, mark C on the ray.
4. Join BC.

![SAS construction](assets/ch022-sas.svg)

*Measure and check:* BC ≈ 3.9 cm. (By calculation: BC² = 5² + 4² − 2·5·4·cos 50° ≈ 41 − 25.7 = 15.3, so BC ≈ 3.91. The "cosine rule" is not needed in Grade 7; it is here only to show that the drawing agrees.) For a right angle, the third side is √(a² + b²) by the Pythagorean theorem: with 6 and 8 and ∠ = 90° it is 10 (Example 22.8).

*Why it works:* the angle fixes the direction of AC and the length fixes the position of C. No other choice is possible, so the triangle is unique.

### Case 3 — ASA (two angles and the included side)
**Construct △ABC with ∠A = 60°, AB = 5 cm, ∠B = 45°.**
1. Draw AB = 5 cm.
2. At A draw a ray making 60° with AB (above AB).
3. At B draw a ray making 45° with BA (on the same side).
4. The rays meet at C. Mark it.

![ASA construction](assets/ch022-asa.svg)

*Check:* ∠C = 180° − 60° − 45° = 75°. Measurements: AC ≈ 3.66 cm, BC ≈ 4.48 cm. (By the sine rule AC = 5 sin 45°/sin 75°.)

**AAS variant.** If the given side is **not** between the two angles, first find the third angle by the angle-sum property (180°), then use ASA. *Example:* ∠B = 30°, ∠C = 70° and AC = 6 cm. Then ∠A = 180° − 100° = 80°, and AC lies between ∠A and ∠C, so draw AC = 6 cm, ∠A = 80° and ∠C = 70° (ASA).

### Case 4 — RHS (right angle, hypotenuse, side)
**Construct a right triangle ABC with the right angle at B, hypotenuse AC = 5 cm and BC = 4 cm.**
1. Draw BC = 4 cm.
2. At B construct a perpendicular (a 90° angle) to BC, extending it upward.
3. With centre C and radius 5 cm (the hypotenuse) draw an arc cutting the perpendicular at A.
4. Join AC.

![RHS construction](assets/ch022-rhs.svg)

*Check:* AB should measure 3 cm (3-4-5 triangle: 3² + 4² = 5²).

*Why the hypotenuse must be the longest:* in a right triangle the hypotenuse is opposite the largest angle (90°), so it exceeds each leg; if you are given a "hypotenuse" shorter than the leg, the arc never reaches the perpendicular and no such triangle exists.

### Special constructions
- **Equilateral triangle with side 4 cm.** SSS with three equal sides: draw 4 cm, then two arcs of radius 4 from the ends; each angle is 60°.
- **Isosceles triangle with base 6 cm and equal sides 5 cm.** SSS: base 6, arcs of radius 5. The height is √(5² − 3²) = 4 cm, so the area is ½(6)(4) = 12 cm².
- **Isosceles right triangle with legs 4 cm.** SAS with a 90° angle between two 4-cm sides; the hypotenuse is 4√2 ≈ 5.66 cm.

### What goes wrong with SSA?
Two sides and an angle **not between them** can give **two** different triangles. **Example 22.18.** Try AB = 5 cm, ∠A = 30° and BC = 3 cm. Draw AB and a ray from A at 30°. The distance from B to the ray is the height 5 sin 30° = 2.5 cm. Since BC = 3 cm is bigger than 2.5 but smaller than 5, the arc of radius 3 about B cuts the ray in **two** points: at distance AC ≈ 2.67 cm or AC ≈ 5.99 cm. Both triangles satisfy the data, so SSA is not a construction criterion (except in the right-angled case, which is why RHS works). If BC were 2.5 there would be exactly one (a right triangle); if BC were 2, none.

---

## 22.8 Why the Constructions Work: A Preview of Congruence
Whenever two triangles have equal corresponding parts in an SSS, SAS, ASA or RHS arrangement, they are **congruent**: one can be slid, turned or flipped to match the other exactly. That is why every student following the same recipe draws the same triangle (up to position). Chapter 21 states these four criteria carefully, proves consequences from them, and shows why SSA and AAA are not criteria.

---

## Common Mistakes
1. Multiplying when you should divide (using drawing length × scale on an *actual* length).
2. Forgetting to convert units (inches to feet, meters to centimeters) before using a ratio scale.
3. Using the scale factor for areas without squaring it.
4. Concluding that any three lengths make a triangle; the triangle inequality must be checked.
5. Reading the wrong protractor scale (inner vs. outer).
6. Believing that three equal angles determine one triangle; they do not, only the shape.
7. Using an SSA description (two sides and a non-included angle) as if it fixed one triangle; it can give two (or none).
8. Drawing the right angle of an RHS triangle at the wrong end: the 90° angle is *between* the two legs, and the hypotenuse is the side opposite it.
9. Changing the compass setting between the arcs that must have the same radius when copying an angle, which ruins the construction.
10. Calling alternate interior angles supplementary: for parallel lines they are **equal**; it is the *co-interior* angles that add to 180°.

---

## Practice Sets

### Level A — Skills
1. A scale is 1 cm = 5 m. A drawing length is 7.4 cm. What is the actual length?
2. A map scale is 1 in : 25 mi. How many inches show 150 miles?
3. A scale is 1 : 50. What drawing length (cm) represents 4.5 m?
4. A 3 cm × 2 cm drawing represents a 12 cm × 8 cm object. Find the scale factor.
5. Which sets form triangles? (a) 4, 5, 10  (b) 7, 8, 10  (c) 6, 6, 12  (d) 3, 4, 5.
6. Two sides of a triangle are 5 and 9. Give the possible lengths of the third side.
7. Find the missing angle: (a) 35°, 80°, ?  (b) Can a triangle have angles 50°, 60°, 80°?
8. Name the cross section: (a) plane parallel to base of a rectangular pyramid (b) vertical plane through apex of a rectangular pyramid (c) plane parallel to a face of a cube.

### Level B — Applications
9. A blueprint uses ¼ in = 1 ft. A room measures 3½ in by 5 in on the blueprint. Find its actual dimensions and area.
10. A drawing with scale 1 cm = 3 m shows a lot of area 24 cm². Find the actual area.
11. A 4 in × 6 in photo is enlarged by factor 2.5. Find new dimensions and by what factor the area increased.
12. Two towns are 3.2 cm apart on a map with scale 1 : 250,000. How many kilometers apart are they?
13. A model car is built at 1 : 24. The real car is 4.8 m long. How long is the model in cm?
14. A 12 ft × 8 ft rectangle is redrawn at 1 in = 6 ft. Give the drawing dimensions.
15. Draw (describe how) a triangle with sides 6 cm and 8 cm and a 90° included angle. How long is the third side?

### Level C — Challenge
16. A scale drawing triangle has perimeter 12 cm and area 15 cm². The actual triangle is 3 times as big. Find its perimeter and area.
17. A field is 50 cm² on a drawing and 5,000 m² in real life. Find the scale (1 cm = ? m).
18. Triangle ABC has AB = 6 cm, ∠A = 40°, ∠B = 60°. Find ∠C and say whether the triangle is unique.
19. Explain why a triangle cannot have two right angles.
20. A 6 × 4 × 3 prism is sliced to produce a 4 × 3 rectangle. Describe the slice and the slice's position.

### Additional Practice — Practical Geometry

**Level A — Skills**
21. In the transversal figure of §16.6, l ∥ m and ∠4 = 70°. Find ∠1, ∠3, ∠5, ∠6 and ∠8, naming the rule you use each time.
22. A transversal cuts two parallel lines; a pair of alternate interior angles are (4x − 20)° and (2x + 30)°. Find x and the angles.
23. Can a triangle be constructed with (a) sides 3, 4, 8 cm (b) sides 5, 6, 7 cm (c) angles 40°, 70°, 80° (d) a right angle, hypotenuse 4 cm and a leg of 5 cm?
24. Describe how to draw a line through a point P that is parallel to a given line l, using compass and straightedge, and say how you can check your drawing by measuring.
25. Construct △PQR with PQ = 4.5 cm, QR = 5.5 cm, PR = 4 cm. Measure ∠R.
26. Construct △XYZ with XY = 4 cm, ∠Y = 75°, YZ = 6 cm. Measure XZ.
27. Construct △XYZ with ∠X = 30°, XY = 6 cm, ∠Y = 70°. Find ∠Z and measure XZ and YZ.
28. Construct a right triangle with hypotenuse 6.5 cm and one leg 2.5 cm. Find the other leg and the area.

**Level B — Applications**
29. Construct an equilateral triangle of side 3.6 cm. What is each angle? What is its perimeter?
30. Construct an isosceles triangle with base 8 cm and equal sides 5 cm. Find its height and area.
31. A triangular plot is drawn to the scale 1 cm = 10 m with sides 4.5 cm, 5.5 cm and 4 cm. Find the actual sides, the actual perimeter, and the actual area (Heron's formula: Area = √(s(s − a)(s − b)(s − c))).
32. A 6.5 m ladder has its foot 2.5 m from a wall. Using the scale 1 cm = 1 m, describe the RHS construction and find how high up the wall the ladder reaches.
33. In a scale drawing (1 cm = 2 m) a triangle has sides 3, 4 and 5 cm. Find the actual perimeter and actual area.

**Level C — Challenge / HOTS**
34. Prove that the parallel-line construction works: show that △QRS ≅ △PUT (all sides are equal radii or copied) so that ∠SQR = ∠TPU, and conclude PU ∥ QR.
35. Given AB = 5 cm, ∠A = 30°, how many triangles ABC exist if (a) BC = 2 cm (b) BC = 2.5 cm (c) BC = 4 cm (d) BC = 6 cm? Explain using the distance from B to the ray from A.
36. Explain, using a straight-line path, why every side of a triangle is shorter than the sum of the other two (the triangle inequality).

---

## Chapter Summary
- A scale drawing multiplies all lengths by one scale factor k; angles are unchanged.
- Convert to the same unit before using a ratio scale. Drawing = actual × k; actual = drawing ÷ k.
- Areas change by k²; volumes by k³.
- Triangles need the sum of any two sides to exceed the third, and angles totaling 180°.
- SSS, SAS and ASA determine a unique triangle; AAA does not.
- Cross sections of prisms and pyramids are rectangles, parallelograms or triangles depending on the slice.
- A transversal makes equal corresponding and alternate interior angles with parallel lines; co-interior angles add to 180°. Equal corresponding angles ⇒ the lines are parallel.
- Parallel line through P: copy the angle made with a transversal (compass, equal arcs).
- Constructible triangles: SSS (arcs from two ends), SAS (angle then length), ASA/AAS (two rays), RHS (perpendicular, then an arc of the hypotenuse length). SSA can give two triangles; AAA gives only a shape.

---

## Answer Key
1. 7.4 × 5 = 37 m.
2. 150 ÷ 25 = 6 in.
3. 4.5 m = 450 cm; 450 ÷ 50 = 9 cm.
4. Actual ÷ drawing = 12 ÷ 3 = 4, so the scale factor is 4 (or drawing : actual = 1 : 4).
5. (a) no (9 < 10) (b) yes (c) no (6 + 6 = 12) (d) yes.
6. 4 < x < 14.
7. (a) 65° (b) No — sum is 190°.
8. (a) rectangle (b) triangle (c) square.
9. 3½ ÷ ¼ = 14 ft; 5 ÷ ¼ = 20 ft; area 280 ft².
10. 24 × 9 = 216 m².
11. 10 in × 15 in; area ×6.25 (from 24 to 150 in²).
12. 3.2 × 250,000 = 800,000 cm = 8 km.
13. 480 ÷ 24 = 20 cm.
14. 2 in × 1⅓ in.
15. Draw 6 cm, make 90° at one end, mark 8 cm, join; third side = 10 cm.
16. Perimeter 36 cm, area 15 × 9 = 135 cm².
17. 5,000 m² = 50,000,000 cm²; ÷ 50 = 1,000,000 → k = 1000, so 1 cm = 1000 cm = 10 m.
18. ∠C = 80°; ASA, so unique.
19. Two right angles already total 180°, leaving 0° for the third angle.
20. A plane parallel to the 4 × 3 face (perpendicular to the 6-cm edges); the rectangle is congruent to that face.
21. ∠1 = 70° (vertical to ∠4); ∠3 = 110° (linear pair with ∠4); ∠5 = 70° (alternate interior to ∠4); ∠6 = 110° (co-interior with ∠4, or linear pair with ∠5); ∠8 = 70° (corresponding to ∠4).
22. Alternate interior angles are equal: 4x − 20 = 2x + 30 → x = 25; angles are 80° each.
23. (a) No: 3 + 4 = 7 < 8. (b) Yes: 5 + 6 > 7. (c) No: 40 + 70 + 80 = 190° ≠ 180°. (d) No: the hypotenuse must be the longest side; 4 < 5.
24. Pick Q on l, draw PQ; draw an arc about Q cutting l at R and QP at S; with the same radius draw an arc about P cutting QP extended at T; with compass width RS and centre T cut the arc at U; draw PU. Check: the perpendicular distances from PU to l measured at two places are equal.
25. Draw QR = 5.5, arcs 4.5 from Q and 4 from R, meeting at P. ∠R ≈ 54° (cos R = (5.5² + 4² − 4.5²)/(2·5.5·4) = 26/44 → 53.8°).
26. XZ ≈ 6.3 cm (XZ² = 4² + 6² − 48 cos 75° ≈ 39.6).
27. ∠Z = 80°. XZ ≈ 5.7 cm (opposite ∠Y); YZ ≈ 3.0 cm (opposite ∠X).
28. Other leg = √(6.5² − 2.5²) = √36 = 6 cm; area = ½ · 2.5 · 6 = 7.5 cm².
29. Each angle 60°; perimeter 10.8 cm.
30. Height = √(5² − 4²) = 3 cm (half the base is 4); area = ½ · 8 · 3 = 12 cm².
31. Sides 45 m, 55 m, 40 m; perimeter 140 m; s = 70; area = √(70·25·15·30) = √787,500 ≈ 887.4 m².
32. Draw 2.5 cm, a perpendicular, and an arc of radius 6.5 cm about the end of the 2.5-cm segment (the foot); height = √(6.5² − 2.5²) = 6 m.
33. Actual sides 6, 8, 10 m: perimeter 24 m; the drawing area is 6 cm² and 1 cm² = 4 m², so area = 24 m².
34. R and S lie on the arc of radius r about Q, so QR = QS = r. T and U lie on the arc of radius r about P, so PT = PU = r. The compass width was copied, so TU = SR. Hence △QSR and △PTU have QS = PT, QR = PU and SR = TU, and by SSS they are congruent, giving ∠SQR = ∠TPU. These are corresponding angles for the transversal PQ, so PU ∥ QR.
35. h = 5 sin 30° = 2.5. (a) 0 triangles (BC < h); (b) 1 (right triangle at C); (c) 2 (h < BC < 5); (d) 1 (BC > AB, the second intersection lies behind A).
36. The straight segment BC is the shortest path from B to C, so the detour B → A → C is longer: BC < BA + AC. (If A lay on BC the "triangle" would be flat and the two would be equal.)
