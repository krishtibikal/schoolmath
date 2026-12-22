# Chapter 37 — Quadrilaterals and Polygons
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Classify polygons as convex or concave, regular or irregular, and name them by their number of sides.
- Find the number of diagonals of a polygon and the sum of its interior angles, and **prove** the angle-sum formula.
- Prove that the exterior angles of a convex polygon add up to 360° and use this for regular polygons.
- Describe the kinds of quadrilaterals (trapezium, parallelogram, rectangle, rhombus, square, kite) and how they are related.
- Prove the main properties of a parallelogram, rectangle, rhombus, square, kite and isosceles trapezium, and use their converses.
- Construct a quadrilateral from five suitable measurements, and explain why five are needed.

## Vocabulary
**polygon**, **vertex**, **side (edge)**, **diagonal**, **convex**, **concave (re-entrant)**, **regular polygon**, **interior angle**, **exterior angle**, **quadrilateral**, **trapezium (US: trapezoid)**, **parallelogram**, **rectangle**, **rhombus**, **square**, **kite**, **isosceles trapezium**, **adjacent sides**, **opposite sides**, **bisect**, **perpendicular**, **congruent**, **midpoint**.

*Language note.* In India a "trapezium" has **at least one pair** of parallel sides (what American books call a trapezoid), and in British/Indian usage the word *trapezoid* may mean a quadrilateral with no parallel sides. In this chapter **trapezium** means "a quadrilateral with at least one pair of parallel sides" and we write **AB ∥ DC** for "AB is parallel to DC".

---

## 37.1 Polygons
A **polygon** is a closed figure made of straight line segments (its **sides**) that meet only at their end points (its **vertices**) and do not cross each other. The word comes from the Greek for "many angles". A polygon with n sides has n vertices and n interior angles.

| Sides | Name | Sides | Name |
|---|---|---|---|
| 3 | triangle | 8 | octagon |
| 4 | quadrilateral | 9 | nonagon |
| 5 | pentagon | 10 | decagon |
| 6 | hexagon | 12 | dodecagon |
| 7 | heptagon | n | n-gon |

### Convex and concave
- A polygon is **convex** if every interior angle is less than 180°. Equivalently, the segment joining any two points inside the polygon stays inside it. All diagonals lie inside.
- A polygon is **concave** (re-entrant) if at least one interior angle is more than 180° (a *reflex* angle). It "caves in" like an arrowhead, and some diagonals lie outside.

A polygon is **regular** if all its sides are equal **and** all its angles are equal (equilateral triangle, square, regular hexagon, …). A polygon can have equal sides without being regular (a rhombus), or equal angles without being regular (a rectangle).

![Convex, concave and regular polygons](assets/ch037-polygon-types.svg)

### Diagonals
A **diagonal** joins two vertices that are not neighbours. From one vertex of an n-gon you can draw a diagonal to every vertex except itself and its two neighbours, so **n − 3** diagonals start at each vertex. Each diagonal has two ends, so it was counted twice:

**number of diagonals = n(n − 3) / 2**

**Example 37.1.** A hexagon has 6·3/2 = **9** diagonals; an octagon has 8·5/2 = **20**; a decagon has 10·7/2 = **35**. A triangle has 3·0/2 = 0 (it has no diagonals) and a quadrilateral has 4·1/2 = 2.

---

## 37.2 The Angle Sum of a Polygon
We already know a triangle's angles add to 180° and a quadrilateral's to 360° (cut it along a diagonal into two triangles). The same idea works for any convex polygon.

**Theorem 37.1.** The sum of the interior angles of a convex polygon with n sides is **(n − 2) × 180°**.

**Proof.** Pick a vertex A of the polygon. Draw all the diagonals from A. They cut the polygon into triangles. The two sides that meet at A are not the base of any triangle, but each of the other n − 2 sides is the base of exactly one triangle with apex A. So there are **n − 2 triangles**. The angles of these triangles together make up exactly the interior angles of the polygon (the angles at A are split among the triangles, and at every other vertex the triangle angles fill the polygon angle). Each triangle contributes 180°, so the sum is (n − 2) × 180°. ∎

![A pentagon cut into three triangles from one vertex](assets/ch037-angle-sum.svg)

**A second proof (from an interior point).** Choose a point O inside the polygon and join it to every vertex. This makes n triangles with total angle sum n × 180°. But the angles around O add up to 360° and do not belong to the polygon. So the polygon's angle sum is n × 180° − 360° = (n − 2) × 180°. ∎

| n | 3 | 4 | 5 | 6 | 7 | 8 | 10 | 12 |
|---|---|---|---|---|---|---|---|---|
| Angle sum | 180° | 360° | 540° | 720° | 900° | 1080° | 1440° | 1800° |

**Example 37.2 (missing angle).** Four angles of a pentagon are 105°, 110°, 95° and 120°. Find the fifth.
Sum of a pentagon = 540°. Four given angles add to 430°, so the fifth angle is 540° − 430° = **110°**.

**Example 37.3 (ratio).** The angles of a quadrilateral are in the ratio 2 : 3 : 4 : 6. Find them.
Let the angles be 2k, 3k, 4k, 6k. Then 15k = 360°, so k = 24°. The angles are **48°, 72°, 96°, 144°**.

**Example 37.4 (regular polygon).** Each interior angle of a regular n-gon equals (n − 2) × 180° / n. For a regular decagon: 8 × 180°/10 = **144°**; for a regular 12-gon: 10 × 180°/12 = **150°**; for a regular pentagon: 3 × 180°/5 = **108°**.

**Example 37.5 (finding the number of sides).** The angle sum of a polygon is 1440°.

- Angle-sum formula: (n − 2) × 180 = 1440, so n − 2 = 8 and **n = 10** (a decagon).
- Note that an angle sum must be a multiple of 180°: **1000° is impossible**, while 1260° gives n = 9.

---

## 37.3 Exterior Angles
At each vertex of a convex polygon extend one side. The angle between the extended side and the next side is an **exterior angle**. At every vertex, **interior angle + exterior angle = 180°** (a straight line).

![Exterior angles of a pentagon](assets/ch037-exterior.svg)

**Theorem 37.2.** The exterior angles of any convex polygon, one taken at each vertex, add up to **360°**.

**Proof.** There are n vertices and at each one (interior) + (exterior) = 180°. So the sum of all interior and all exterior angles is n × 180°. The interior angles alone add to (n − 2) × 180°. Subtracting, the exterior angles add to n × 180° − (n − 2) × 180° = **360°**. ∎

**Walking-around picture.** Imagine walking once round the polygon. At each corner you turn through the exterior angle. After returning to the start and facing the original direction, you have turned through exactly one full turn: 360°. This is why the number of sides does not matter.

For a **regular n-gon** all exterior angles are equal, so each one is **360°/n**, and each interior angle is 180° − 360°/n.

| Regular polygon | Exterior angle | Interior angle |
|---|---|---|
| triangle | 120° | 60° |
| square | 90° | 90° |
| pentagon | 72° | 108° |
| hexagon | 60° | 120° |
| octagon | 45° | 135° |
| decagon | 36° | 144° |
| 12-gon | 30° | 150° |

**Example 37.6.** A regular polygon has exterior angle 24°. Number of sides = 360/24 = **15**.

**Example 37.7.** Each interior angle of a regular polygon is 156°.

- Exterior angle = 180° − 156° = 24°, so n = 360/24 = **15** again.
- (Trying to solve "(n − 2)180/n = 156" also works but is slower.)

**Example 37.8 (an interior angle three times the exterior).** In a regular polygon let the exterior angle be e. Then 180 − e = 3e, so e = 45° and **n = 8** (a regular octagon).

**Example 37.9 (irregular polygon).** Four exterior angles of a pentagon are 40°, 60°, 72° and 90°. The fifth is 360° − 262° = **98°**.

**Why at most three acute interior angles?** An acute interior angle (< 90°) has an exterior angle > 90°. If a convex polygon had four acute angles, four exterior angles would already exceed 360°, which is impossible.

---

## 37.4 Kinds of Quadrilaterals
A **quadrilateral** has four sides, four vertices, two diagonals, and its interior angles add to **360°** (cut along a diagonal into two triangles).

| Name | Defining property |
|---|---|
| **Trapezium** | at least one pair of parallel sides |
| **Isosceles trapezium** | trapezium whose non-parallel sides are equal |
| **Kite** | two pairs of equal *adjacent* sides |
| **Parallelogram** | two pairs of parallel sides |
| **Rectangle** | parallelogram with a right angle (so all four angles are 90°) |
| **Rhombus** | parallelogram with all four sides equal |
| **Square** | both a rectangle and a rhombus |

![How the quadrilaterals are related](assets/ch037-family.svg)

Read the family tree as "is a special kind of". A square **is** a rectangle, a rhombus and a parallelogram; a rectangle **is** a parallelogram but not necessarily a rhombus. Naming the *most specific* name tells you the most properties.

**Why quadrilaterals are not rigid.** A triangle is determined by its three sides (SSS), so a triangular frame cannot change shape. A quadrilateral frame can be pushed from a rectangle to a parallelogram without changing any side length. That is why gates and shelves are braced with a diagonal: the diagonal splits the quadrilateral into two rigid triangles.

---

## 37.5 The Parallelogram
Let ABCD be a parallelogram with AB ∥ DC and AD ∥ BC.

![A parallelogram with its diagonals](assets/ch037-parallelogram.svg)

**Theorem 37.3.** In a parallelogram: (i) opposite sides are equal; (ii) opposite angles are equal; (iii) adjacent angles add to 180°; (iv) the diagonals bisect each other.

**Proof.** Draw diagonal AC.
(i) Since AB ∥ DC, ∠BAC = ∠DCA (alternate angles). Since AD ∥ BC, ∠DAC = ∠BCA (alternate angles). The triangles ABC and CDA share side AC. By **ASA**, △ABC ≅ △CDA. Hence AB = CD and BC = DA.
(ii) From the same congruence, ∠B = ∠D. Also ∠BAD = ∠BAC + ∠CAD = ∠DCA + ∠ACB = ∠BCD. So both pairs of opposite angles are equal.
(iii) AD ∥ BC and AB is a transversal, so ∠A + ∠B = 180° (co-interior angles).
(iv) Let the diagonals meet at O. In triangles OAB and OCD: AB = CD (by (i)), ∠OAB = ∠OCD and ∠OBA = ∠ODC (alternate angles). By ASA, △OAB ≅ △OCD, so OA = OC and OB = OD. ∎

**Converses (tests for a parallelogram).** A quadrilateral is a parallelogram if **any one** of these holds:
1. both pairs of opposite sides are equal;
2. both pairs of opposite angles are equal;
3. the diagonals bisect each other;
4. one pair of opposite sides is both **equal and parallel**.

**Proof of test 3.** If OA = OC and OB = OD, then the vertically opposite angles ∠AOB = ∠COD, so △AOB ≅ △COD (SAS), giving ∠OAB = ∠OCD. These are alternate angles for AB and DC with transversal AC, so AB ∥ DC. In the same way △AOD ≅ △COB gives AD ∥ BC. Both pairs of opposite sides are parallel, so ABCD is a parallelogram. ∎

**Example 37.10 (angles).** In a parallelogram ABCD, ∠A : ∠B = 3 : 2. Since ∠A + ∠B = 180°, the parts are 3k + 2k = 180° so k = 36°. ∠A = ∠C = **108°** and ∠B = ∠D = **72°**.

**Example 37.11 (sides).** In parallelogram ABCD, AB = 2x + 3 and DC = 3x − 2. Opposite sides are equal: 2x + 3 = 3x − 2, so x = 5 and AB = DC = **13**.

**Example 37.12 (diagonals).** The diagonals of a parallelogram meet at O with OA = 3y − 1 and OC = y + 7. They bisect each other, so 3y − 1 = y + 7, y = 4 and OA = OC = 11, so **AC = 22**.

**Example 37.13 (bisectors of adjacent angles).** Show that the bisectors of two adjacent angles of a parallelogram meet at a right angle. Let the bisectors of ∠A and ∠B meet at P. ∠PAB = ½∠A and ∠PBA = ½∠B. In △ABP, ∠APB = 180° − ½(∠A + ∠B) = 180° − ½(180°) = **90°**.

---

## 37.6 Rectangle, Rhombus and Square
![Diagonals of a rectangle and a rhombus](assets/ch037-rect-rhombus.svg)

### Rectangle
A rectangle is a parallelogram with one right angle. Since adjacent angles of a parallelogram add to 180° and opposite angles are equal, **all four angles are 90°**.

**Theorem 37.4.** The diagonals of a rectangle are **equal** (and, being a parallelogram, they bisect each other).

**Proof.** In rectangle ABCD compare △ABC and △DCB. AB = DC (opposite sides), BC is common, and ∠ABC = ∠DCB = 90°. By SAS the triangles are congruent, so AC = DB. ∎

**Converse.** A parallelogram with equal diagonals is a rectangle. (In △ABC and △DCB we now know AB = DC, BC common and AC = DB, so SSS gives ∠B = ∠C; they are co-interior angles for AB ∥ DC, so each is 90°.)

**Example 37.14.** A rectangle has a diagonal 26 cm and one side 24 cm.

- The other side is √(26² − 24²) = √100 = **10 cm**.
- Perimeter 68 cm, area 240 cm².

### Rhombus
A rhombus is a parallelogram with all four sides equal.

**Theorem 37.5.** The diagonals of a rhombus are **perpendicular bisectors of each other**, and each diagonal **bisects** the angles at its end points.

**Proof.** Let the diagonals of rhombus ABCD meet at O. Since it is a parallelogram, OA = OC and OB = OD. In △AOB and △COB: AB = CB (rhombus), OA = OC, OB common. By SSS, △AOB ≅ △COB, so ∠AOB = ∠COB. These two angles lie on a straight line AC, so they add to 180°, hence each is **90°**. Also ∠ABO = ∠CBO, so BD bisects ∠B; the same argument for the other triangles shows each diagonal bisects the angles at its ends. ∎

**Converse.** A parallelogram whose diagonals are perpendicular is a rhombus (the four right triangles at O are congruent by SAS, so all four sides are equal).

**Example 37.15.** The diagonals of a rhombus are 16 cm and 12 cm.

- They bisect each other at right angles, so each side is the hypotenuse of a right triangle with legs 8 and 6: side = √(64 + 36) = **10 cm**.
- Perimeter 40 cm.
- Area = ½ × d₁ × d₂ = ½ × 16 × 12 = **96 cm²**.
- Height on a side = 96/10 = 9.6 cm.

**Example 37.16.** In rhombus ABCD, ∠A = 70°.

- Opposite and adjacent angles: ∠C = 70°, ∠B = ∠D = 110°.
- Diagonal AC bisects ∠A, so ∠BAC = 35°, and in right triangle AOB, ∠ABO = 90° − 35° = **55°** (half of ∠B = 110°, consistent).

**Why area = ½ d₁d₂.** The diagonals cut a rhombus into four congruent right triangles, each with legs d₁/2 and d₂/2. Area = 4 × ½ × (d₁/2)(d₂/2) = ½ d₁d₂. The same formula holds for any quadrilateral whose diagonals are perpendicular (a kite, for example).

### Square
A square has all the properties of both a rectangle and a rhombus: four right angles, four equal sides, equal diagonals that bisect each other at right angles and bisect the vertex angles (45° each).

**Example 37.17.** A square of side 6 has diagonal √(36 + 36) = 6√2 ≈ 8.49. Area = 36 = ½ × (6√2)² = 36 ✓.

---

## 37.7 Kites and Trapeziums
![A kite and an isosceles trapezium](assets/ch037-kite-trap.svg)

### Kite
A kite ABCD has AB = AD and CB = CD.

**Theorem 37.6.** In a kite: (i) the diagonal AC joining the apexes (where the equal sides meet) is the **perpendicular bisector** of the other diagonal BD; (ii) AC bisects ∠A and ∠C; (iii) the angles at B and D are equal.

**Proof.** △ABC ≅ △ADC by SSS (AB = AD, CB = CD, AC common). So ∠BAC = ∠DAC, ∠BCA = ∠DCA and ∠B = ∠D, which gives (ii) and (iii). Now let AC meet BD at O. In △ABO and △ADO: AB = AD, ∠BAO = ∠DAO, AO common, so SAS gives BO = DO and ∠AOB = ∠AOD; the latter two angles add to 180°, so each is 90°. ∎

So a kite has **perpendicular diagonals** and area ½ × d₁ × d₂, but only one diagonal is bisected.

**Example 37.18.** In kite ABCD, ∠A = 80° and ∠C = 60° (the angles between unequal sides are ∠B = ∠D). Then ∠B + ∠D = 360° − 140° = 220°, so ∠B = ∠D = **110°**.

**Example 37.19 (area of a kite).** AB = AD = 10, CB = CD = 17 and BD = 16.

- The diagonal AC cuts BD at its midpoint O, so BO = 8. AO = √(100 − 64) = 6 and CO = √(289 − 64) = 15, so AC = 21.
- Area = ½ × 21 × 16 = **168**.

### Trapezium
In a trapezium with AB ∥ DC, the angles on each non-parallel side (the "legs") add to 180°: ∠A + ∠D = 180° and ∠B + ∠C = 180° (co-interior angles).

**Area of a trapezium.** Area = ½ × (sum of parallel sides) × height. **Why:** two copies of the trapezium, one turned upside-down, fit together to form a parallelogram with base (a + b) and the same height, so one trapezium is half of (a + b)h.

**Isosceles trapezium** (AD = BC): the base angles are equal (∠D = ∠C and ∠A = ∠B), and the diagonals are equal.

**Theorem 37.7.** In an isosceles trapezium ABCD (AB ∥ DC, AD = BC), AC = BD.
**Proof.** Drop perpendiculars from A and B to DC meeting it at P and Q. These have equal length (the distance between the parallel lines), and AD = BC, so the right triangles APD and BQC are congruent (RHS); thus ∠D = ∠C. Now in △ADC and △BCD: AD = BC, ∠D = ∠C, DC common, so SAS gives AC = BD. ∎

**Example 37.20.** An isosceles trapezium has AB = 6, DC = 12 and legs AD = BC = 5. The legs overhang by (12 − 6)/2 = 3 on each side, so the height is √(25 − 9) = 4 and the area is ½ (6 + 12) × 4 = **36**.

**Example 37.21.** In trapezium ABCD with AB ∥ DC, ∠A = 60° and ∠B = 75°. Then ∠D = 180° − 60° = **120°** and ∠C = 180° − 75° = **105°**.

### The mid-segment theorem and the midpoint quadrilateral
**Mid-segment theorem.** The segment joining the midpoints of two sides of a triangle is **parallel to the third side and half as long**. (For example, if D and E are midpoints of AB and AC and BC = 14, then DE ∥ BC and DE = 7.)

**Example 37.22 (Varignon's parallelogram).** Show that joining the midpoints of the sides of **any** quadrilateral ABCD in order gives a parallelogram.
Let P, Q, R, S be the midpoints of AB, BC, CD, DA. In △ABC, PQ ∥ AC and PQ = ½AC. In △ADC, SR ∥ AC and SR = ½AC. So PQ ∥ SR and PQ = SR: one pair of opposite sides is equal and parallel, hence **PQRS is a parallelogram**. ∎
If the diagonals AC and BD are perpendicular, PQRS is a rectangle; if they are equal, it is a rhombus; if both, a square.

---

## 37.8 Practical Geometry: Constructing Quadrilaterals
**Why five measurements?** A triangle needs three (SSS, SAS, ASA). A quadrilateral has four vertices, each needing two coordinates: eight numbers. Moving or turning the whole figure uses up three of them, so exactly **five independent measurements** are needed to fix the shape. With fewer, many different quadrilaterals fit.

The usual sets of five are:

| Given | Method |
|---|---|
| 4 sides and 1 diagonal | two triangles on the diagonal |
| 2 diagonals and 3 sides | triangle from diagonal-halves, then build out |
| 2 adjacent sides and 3 angles | place the sides, then draw rays at the angles |
| 3 sides and 2 included angles | draw the three sides one after another |
| 4 sides and 1 angle | triangle from the angle, then the rest |

**Construction 1: four sides and a diagonal.** Construct ABCD with AB = 4.5 cm, BC = 5.5 cm, CD = 4 cm, DA = 5 cm and AC = 7 cm.

![Constructing a quadrilateral from four sides and a diagonal](assets/ch037-construct.svg)

1. Draw AC = 7 cm.
2. With centre A and radius 4.5 cm draw an arc; with centre C and radius 5.5 cm draw another arc above AC. They cross at B. Join AB, BC.
3. With centre A and radius 5 cm draw an arc below AC; with centre C and radius 4 cm draw an arc crossing it at D. Join AD and CD.
4. ABCD is the required quadrilateral.

*Feasibility check.* Each triangle must satisfy the triangle inequality: 4.5 + 5.5 > 7 ✓ and 5 + 4 > 7 ✓. If a side set fails (say CD = 1.5), the arcs would not meet and no such quadrilateral exists.

**Construction 2: three sides and two included angles.** Construct ABCD with AB = 5 cm, BC = 6 cm, CD = 4.5 cm, ∠B = 75° and ∠C = 110°.
1. Draw BC = 6 cm.
2. At B draw a ray making 75° with BC and mark A on it with BA = 5 cm.
3. At C draw a ray making 110° with CB and mark D on it with CD = 4.5 cm.
4. Join AD. (The remaining angles are ∠A + ∠D = 360° − 185° = 175°; measure them to check.)

**Construction 3: a parallelogram.** Opposite sides are equal and parallel, so you need only the two adjacent sides and the angle between them (three measurements; the other two come free from the properties). To construct a parallelogram with AB = 5 cm, AD = 4 cm and ∠A = 60°: draw AB, make ∠BAD = 60° with AD = 4, then draw arcs of radius 5 from D and radius 4 from B to meet at C.

**Construction 4: a rhombus with diagonals 6 cm and 8 cm.** Draw AC = 8. Draw its perpendicular bisector. Mark B and D on it, 3 cm either side of the midpoint O. Join the points. Each side is √(4² + 3²) = **5 cm**, so all four sides are equal, as a rhombus requires.

**Construction 5: a rectangle with side 6 cm and diagonal 10 cm.** Draw AB = 6. At B draw a perpendicular; with centre A and radius 10 draw an arc cutting it at C (BC = √(100 − 36) = 8). At A draw the perpendicular and, with centre C and radius 6, mark D. Join CD. Because ∠B = 90° and the opposite sides are equal, ABCD is a rectangle with BC = 8 cm.

**Construction 6: a square with diagonal 7 cm.** Draw AC = 7, bisect it perpendicularly at O, and cut OB = OD = 3.5 cm on the bisector. Then ABCD is a square (equal diagonals that bisect each other at right angles).

---

## Common Mistakes
1. Using (n − 2) × 180° for a **concave** polygon without care (it still holds, but exterior angles must be treated with signs); in this chapter we consider convex polygons for the exterior-angle theorem.
2. Believing a polygon is regular because its sides are equal (rhombus) or because its angles are equal (rectangle).
3. Saying "a rectangle is not a parallelogram" or "a square is not a rectangle". Special types **are** members of the general ones.
4. Assuming the diagonals of every parallelogram are equal or perpendicular. In general they only bisect each other.
5. Assuming a kite's diagonals both bisect each other (only AC bisects BD).
6. Using the angle-sum formula with the wrong n (a hexagon has n = 6, so 4 triangles, not 6).
7. Forgetting that the exterior angle at a vertex is 180° minus the interior angle, and that exterior angles add to 360° only if one is taken per vertex.
8. In constructions, not checking the triangle inequality before drawing arcs.

---

## Practice Sets

### Level A — Skills
1. Name polygons with 7, 9, 11 and 12 sides. How many diagonals does a 12-gon have?
2. Find the sum of the interior angles of a polygon with (a) 7 sides (b) 15 sides (c) 20 sides.
3. Find each interior angle of a regular (a) 9-gon (b) 18-gon (c) 20-gon.
4. How many sides does a regular polygon have if each exterior angle is (a) 20° (b) 45° (c) 36°?
5. (a) Three angles of a quadrilateral are 75°, 110° and 85°. Find the fourth. (b) Four angles of a pentagon are 120°, 100°, 130° and 95°. Find the fifth.
6. In parallelogram ABCD, ∠A = 65°. Find ∠B, ∠C and ∠D.
7. Rectangle PQRS has PQ = 8 cm and QR = 6 cm. Find the diagonal and the area.
8. A rhombus has diagonals 10 cm and 24 cm. Find its side, perimeter and area.
9. Which quadrilaterals have (a) diagonals that bisect each other (b) equal diagonals (c) perpendicular diagonals? Choose from: parallelogram, rectangle, rhombus, square, kite, isosceles trapezium.
10. In trapezium ABCD with AB ∥ DC, ∠A = 60° and ∠B = 75°. Find ∠C and ∠D.

### Level B — Applications and reasoning
11. The angles of a quadrilateral are in the ratio 3 : 5 : 7 : 9. Find them.
12. In a regular polygon each interior angle is three times each exterior angle. Find the number of sides.
13. A polygon has 44 diagonals. How many sides does it have?
14. In parallelogram PQRS, PQ = 3x + 1, SR = 5x − 7, QR = 2y + 3 and PS = y + 9. Find PQ and QR.
15. In rhombus ABCD, ∠ABC = 110°. Find ∠BAC and ∠ABD.
16. The diagonals of rectangle ABCD meet at O and ∠AOB = 64°. Find ∠OAB and ∠OAD.
17. An isosceles trapezium ABCD has AB ∥ DC, AB = 6, DC = 12, AD = BC = 5. Find its height and area.
18. Kite ABCD has AB = AD = 10, CB = CD = 17 and BD = 16. Find AC and the area.
19. Four exterior angles of a pentagon are 70°, 80°, 60° and 90°. Find the fifth exterior angle and the five interior angles.
20. Prove that the bisectors of two adjacent angles of a parallelogram are perpendicular.
21. Construct quadrilateral ABCD with AB = 4.5 cm, BC = 5.5 cm, CD = 4 cm, DA = 5 cm and AC = 7 cm. Measure BD.
22. Construct a rhombus with diagonals 6 cm and 8 cm. Measure a side and verify it with Pythagoras.

### Level C — Challenge / HOTS
23. Prove the angle-sum theorem for an n-gon using an interior point.
24. Prove that the diagonals of a rhombus bisect its vertex angles.
25. Prove that a quadrilateral whose diagonals are equal and bisect each other is a rectangle.
26. Prove that the quadrilateral formed by joining the midpoints of consecutive sides of any quadrilateral is a parallelogram. For which quadrilaterals is it a rectangle? A rhombus? A square?
27. Is there a polygon with an angle sum of 1000°? Which polygon has as many diagonals as sides?
28. Why can a convex polygon have at most three acute interior angles?
29. Prove that the diagonals of an isosceles trapezium are equal.
30. ABCDEF is a regular hexagon. Find ∠BAC and ∠ACE, and show that △ACE is equilateral.

---

## Chapter Summary
- A polygon with n sides has n(n − 3)/2 diagonals and an interior angle sum of (n − 2) × 180°.
- The exterior angles of a convex polygon (one per vertex) add to 360°; each exterior angle of a regular n-gon is 360°/n.
- Quadrilateral family: trapezium (one pair ∥) ⊃ parallelogram (two pairs ∥) ⊃ rectangle, rhombus ⊃ square; the kite is separate (two pairs of equal adjacent sides).
- Parallelogram: opposite sides equal, opposite angles equal, adjacent angles supplementary, diagonals bisect each other. Any one of the converse conditions shows a quadrilateral is a parallelogram.
- Rectangle: equal diagonals. Rhombus: perpendicular diagonals that bisect the vertex angles; area ½d₁d₂. Square: both. Kite: perpendicular diagonals, one bisected. Isosceles trapezium: equal base angles and equal diagonals.
- Five independent measurements are needed to construct a quadrilateral; always check the triangle inequality.

---

## Answer Key
1. Heptagon, nonagon, hendecagon (11-gon), dodecagon. 12·9/2 = 54 diagonals.
2. (a) 5 × 180 = 900° (b) 13 × 180 = 2340° (c) 18 × 180 = 3240°.
3. (a) 7 × 180/9 = 140° (b) 16 × 180/18 = 160° (c) 18 × 180/20 = 162°.
4. (a) 360/20 = 18 (b) 8 (c) 10.
5. (a) 360 − 270 = 90° (b) 540 − 445 = 95°.
6. ∠B = 115°, ∠C = 65°, ∠D = 115°.
7. Diagonal = √(64 + 36) = 10 cm; area 48 cm².
8. Half-diagonals 5 and 12: side 13 cm; perimeter 52 cm; area ½ × 10 × 24 = 120 cm².
9. (a) parallelogram, rectangle, rhombus, square (b) rectangle, square, isosceles trapezium (c) rhombus, square, kite.
10. ∠D = 180° − 60° = 120°; ∠C = 180° − 75° = 105°.
11. 3 + 5 + 7 + 9 = 24 parts, 360/24 = 15: 45°, 75°, 105°, 135°.
12. 180 − e = 3e → e = 45° → n = 8.
13. n(n − 3)/2 = 44 → n² − 3n − 88 = 0 → (n − 11)(n + 8) = 0 → n = 11.
14. 3x + 1 = 5x − 7 → x = 4, PQ = 13. 2y + 3 = y + 9 → y = 6, QR = 15.
15. ∠A = 70°, so ∠BAC = 35°; ∠ABD = ½(110°) = 55°.
16. ∠OAB = (180° − 64°)/2 = 58° (OA = OB). ∠AOD = 116°, so ∠OAD = (180° − 116°)/2 = 32°. (Check: 58° + 32° = 90°.)
17. Overhang 3 each side; height √(25 − 9) = 4; area ½(6 + 12) × 4 = 36.
18. BO = 8, AO = 6, CO = 15, so AC = 21; area ½ × 21 × 16 = 168.
19. Fifth exterior angle = 360 − 300 = 60°. Interior angles: 110°, 100°, 120°, 90°, 120° (sum 540° ✓).
20. In a parallelogram ∠A + ∠B = 180°. The bisectors meet at P forming △ABP with ∠PAB + ∠PBA = ½(∠A + ∠B) = 90°, so ∠APB = 90°.
21. Follow Construction 1. BD ≈ 6.5 cm (computed with A at the origin and C = (7, 0): B ≈ (2.79, 3.53), D ≈ (4.14, −2.80)).
22. Draw perpendicular diagonals bisecting each other (AC = 8, BD = 6). The side measures 5 cm; Pythagoras: √(4² + 3²) = 5 ✓.
23. Join an interior point O to all n vertices: n triangles, total n × 180°. Remove the 360° around O: (n − 2) × 180°.
24. Rhombus ABCD, diagonals meet at O. AB = CB and OA = OC and OB is common → △AOB ≅ △COB (SSS) → ∠ABO = ∠CBO. Same for the other vertices, so each diagonal bisects the vertex angles.
25. Diagonals bisect each other → ABCD is a parallelogram.
   - In △ABC and △DCB: AB = DC, BC common, AC = DB → congruent (SSS) → ∠B = ∠C. Co-interior angles ∠B + ∠C = 180° → each is 90°.
   - A parallelogram with a right angle is a rectangle.
26. Proof in Example 37.22: PQ ∥ AC ∥ SR and PQ = SR = ½AC. PQRS is a rectangle if AC ⊥ BD (since PQ ∥ AC, QR ∥ BD); a rhombus if AC = BD (since PQ = ½AC and QR = ½BD); a square if both.
27. No: an angle sum must be a multiple of 180° and 1000 is not. n(n − 3)/2 = n → n − 3 = 2 → n = 5, the pentagon (5 diagonals).
28. An acute interior angle gives an exterior angle greater than 90°. Four of them would give more than 360° of exterior angles, but the total is exactly 360°.
29. Drop perpendiculars from A and B to DC. RHS gives the two triangles congruent, so ∠D = ∠C. Then △ADC ≅ △BCD (SAS: AD = BC, ∠D = ∠C, DC common), so AC = BD.
30. Interior angle 120°. △ABC is isosceles (AB = BC) with ∠B = 120°, so ∠BAC = ∠BCA = 30°.
   - By symmetry ∠DCE = 30°, so ∠ACE = 120° − 30° − 30° = 60°.
   - By symmetry all three angles of △ACE are 60°, so it is equilateral.
   - (Also AC = CE = EA by the rotational symmetry of the hexagon.)
