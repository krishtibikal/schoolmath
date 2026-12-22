# Chapter 59 — Quadrilaterals and the Mid-Point Theorem
*Grade 10 Geometry · MP3, MP7*

## Learning Goals
By the end of this chapter you will be able to:
- Prove that the interior angles of a quadrilateral sum to 360°.
- State and prove the properties of a parallelogram: opposite sides equal, opposite angles equal, diagonals bisect each other.
- Prove and use the **tests** (converses) that show a quadrilateral is a parallelogram, rectangle, rhombus or square.
- State and prove the **Mid-Point Theorem** (midsegment theorem) and its converse, and use them in problems.
- Use the Equal Intercepts Theorem and the midsegment of a trapezoid.
- Prove Varignon's theorem: the midpoints of the sides of any quadrilateral form a parallelogram, and decide when it is a rectangle, rhombus or square.

## Vocabulary
**quadrilateral**, **diagonal**, **parallelogram**, **rectangle**, **rhombus**, **square**, **kite**, **trapezoid** (Indian usage: *trapezium*), **bases**, **legs**, **midsegment** (mid-point theorem line), **converse**, **consecutive (adjacent) angles**, **opposite angles**, **intercept**, **Varignon parallelogram**.

*Terminology note.* In the U.S., a **trapezoid** has at least one pair of parallel sides, and the segment joining the midpoints of the legs is the **midsegment**. In the Indian usage the same figure is a **trapezium**, and the line joining the midpoints of two sides of a triangle is called the "mid-point theorem" segment.

---

## 59.1 Angle Sum of a Quadrilateral

A **quadrilateral** has four sides, four vertices and two diagonals.

![Angle sum of a quadrilateral](assets/ch059-quad-angle-sum.svg)

**Theorem.** The sum of the interior angles of a quadrilateral is **360°**.

*Proof:* Draw the diagonal AC of quadrilateral ABCD. It divides the quadrilateral into △ABC and △ACD. The angles of each triangle sum to 180°, and the angles of the two triangles together make up exactly the angles of the quadrilateral (∠A = ∠BAC + ∠CAD, ∠C = ∠BCA + ∠ACD). So the sum is 180° + 180° = 360°. ∎

(This is the case n = 4 of the polygon rule (n − 2)·180° from Chapter 57. The proof needs the diagonal to lie *inside* the quadrilateral; for a non-convex one, choose the diagonal from the reflex vertex.)

**Example 59.1.** The angles of a quadrilateral are in the ratio 3 : 5 : 7 : 9. Since 3k + 5k + 7k + 9k = 24k = 360°, k = 15 and the angles are **45°, 75°, 105°, 135°**.

**Example 59.2.** Three angles of a quadrilateral are 80°, 95° and 110°. The fourth is 360° − 285° = **75°**.

---

## 59.2 Special Quadrilaterals

| Shape | Definition (US) | Key properties |
|---|---|---|
| **Trapezoid** (trapezium) | at least one pair of parallel sides | co-interior angles between the parallel sides add to 180° |
| **Parallelogram** | both pairs of opposite sides parallel | opposite sides and angles equal; diagonals bisect each other |
| **Rectangle** | parallelogram with a right angle | all four angles 90°; diagonals equal |
| **Rhombus** | parallelogram with four equal sides | diagonals perpendicular, bisect each other and the angles |
| **Square** | rectangle and rhombus | all of the above |
| **Kite** | two pairs of adjacent equal sides | one diagonal is the perpendicular bisector of the other; one pair of opposite angles equal |

![A family tree of quadrilaterals](assets/ch059-hierarchy.svg)

Every square is a rectangle, a rhombus and a parallelogram; every parallelogram is a trapezoid (in the inclusive US definition). Many exam questions turn on knowing which properties each shape *inherits*.

---

## 59.3 Properties of a Parallelogram

![Why the diagonal splits a parallelogram into congruent triangles](assets/ch059-parallelogram-proof.svg)

**Theorem 59.1.** A diagonal of a parallelogram divides it into two congruent triangles.
*Proof:* In parallelogram ABCD with diagonal AC: AB ∥ DC gives ∠1 = ∠2 and AD ∥ BC gives ∠3 = ∠4 (alternate interior angles); AC is common. So △ABC ≅ △CDA (ASA). ∎

**Theorem 59.2.** In a parallelogram, opposite sides are equal.
*Proof:* From △ABC ≅ △CDA, AB = CD and BC = DA by CPCTC. ∎

**Theorem 59.3.** In a parallelogram, opposite angles are equal.
*Proof:* From the same congruence, ∠B = ∠D. Using the other diagonal BD in the same way gives ∠A = ∠C. ∎ (Consecutive angles are supplementary because they are co-interior angles between parallel lines.)

**Theorem 59.4.** The diagonals of a parallelogram bisect each other.
*Proof:* Let the diagonals meet at O. In △AOB and △COD: ∠OAB = ∠OCD and ∠OBA = ∠ODC (alternate interior angles, AB ∥ DC), and AB = CD (Theorem 59.2). So △AOB ≅ △COD (ASA) and OA = OC, OB = OD. ∎

**Example 59.3.** In parallelogram ABCD, AB = 3x + 1 and CD = 2x + 6. Opposite sides are equal: x = 5 and AB = **16**.

**Example 59.4.** One angle of a parallelogram is 65°. The opposite angle is 65°, and the two others are 180° − 65° = **115°** each.

**Example 59.5.** Diagonals meet at O with AO = 3x − 1 and OC = x + 7.

- Diagonals bisect: 3x − 1 = x + 7 → x = 4
- AO = 11 and AC = **22**.

---

## 59.4 Tests for a Parallelogram (Converses)

The converses are used whenever we must *prove* that a quadrilateral is a parallelogram.

![Three tests for a parallelogram](assets/ch059-parallelogram-tests.svg)

**Theorem 59.5.** If both pairs of opposite sides of a quadrilateral are equal, it is a parallelogram.
*Proof:* In ABCD, AB = CD and BC = DA. With AC common, △ABC ≅ △CDA (SSS), so ∠BAC = ∠DCA and ∠BCA = ∠DAC. These are alternate interior angles, so AB ∥ DC and BC ∥ AD. ∎

**Theorem 59.6.** If both pairs of opposite angles are equal, it is a parallelogram.
*Proof:* ∠A = ∠C and ∠B = ∠D, and the four angles sum to 360°, so 2∠A + 2∠B = 360° and ∠A + ∠B = 180°. Co-interior angles add to 180°, so AD ∥ BC; similarly AB ∥ DC. ∎

**Theorem 59.7.** If the diagonals of a quadrilateral bisect each other, it is a parallelogram.
*Proof:* With OA = OC, OB = OD and vertical angles ∠AOB = ∠COD, △AOB ≅ △COD (SAS). So ∠OAB = ∠OCD, giving AB ∥ DC (alternate angles). In the same way △AOD ≅ △COB gives AD ∥ BC. ∎

**Theorem 59.8.** If one pair of opposite sides is both **equal and parallel**, the quadrilateral is a parallelogram.
*Proof:* AB ∥ DC and AB = DC. With AC common and ∠BAC = ∠DCA (alternate angles), △ABC ≅ △CDA (SAS). So ∠BCA = ∠DAC, hence BC ∥ AD. ∎

Together: **a quadrilateral is a parallelogram iff** (any one of) opposite sides are parallel / equal; opposite angles are equal; diagonals bisect each other; one pair of sides is parallel *and* equal.

### Rectangles, rhombuses, squares: properties and tests
- **Rectangle.** A parallelogram with one right angle is a rectangle (co-interior angles then force all four to be 90°). *Diagonals are equal:* △ABC ≅ △DCB (SAS: AB = DC, BC common, ∠B = ∠C = 90°). *Converse:* a parallelogram with equal diagonals is a rectangle, because the same triangles are congruent by SSS, so ∠B = ∠C and ∠B + ∠C = 180°, giving 90°.
- **Rhombus.** A parallelogram with two adjacent sides equal is a rhombus. *Diagonals are perpendicular:* △AOB ≅ △AOD (SSS: AB = AD, OB = OD, AO common) so ∠AOB = ∠AOD, and these form a linear pair, so each is 90°. *Converse:* if the diagonals of a parallelogram are perpendicular, then in right triangles AOB and AOD, AB² = OA² + OB² = OA² + OD² = AD², so AB = AD: a rhombus.
- **Square.** A parallelogram with equal, perpendicular diagonals; or a rectangle with two equal adjacent sides.

**Example 59.6.** A rectangle has diagonal 26 and one side 10: the other side is √(26² − 10²) = √576 = 24, and the area is **240**.

**Example 59.7.** A rhombus has side 13 and one diagonal 24. Half-diagonals: 12 and √(13² − 12²) = 5, so the other diagonal is 10 and the area is ½(24)(10) = **120**.

**Example 59.8.** A rhombus has one angle 70°.

- Opposite angle 70°, the others 110°.
- Each diagonal bisects the angles it passes through, so the diagonal from a 70° vertex makes **35°** with each side and the other diagonal makes **55°**.

**Example 59.9 (classification).** A quadrilateral has the diagonals AC = 10 and BD = 10 that bisect each other at 90°.

- Bisecting ⇒ parallelogram; equal ⇒ rectangle; perpendicular ⇒ rhombus.
- Hence a **square**.

---

## 59.5 The Mid-Point Theorem

![The Mid-Point Theorem](assets/ch059-midpoint-theorem.svg)

**Theorem 59.9 (Mid-Point Theorem).** The line segment joining the midpoints of two sides of a triangle is **parallel to the third side** and **half as long**.

*Proof:* In △ABC, D and E are the midpoints of AB and AC. Extend DE to F so that EF = DE and join CF.
- AE = EC, ∠AED = ∠CEF (vertical angles), DE = EF, so △ADE ≅ △CFE (SAS).
- Hence CF = AD = DB (CPCTC and D the midpoint), and ∠ADE = ∠CFE (alternate angles), so CF ∥ AD, that is CF ∥ DB.
- Now CF and DB are equal and parallel, so DBCF is a parallelogram (Theorem 59.8). Hence DF ∥ BC, i.e. DE ∥ BC, and DF = BC.
- Since DE = ½DF, **DE = ½BC**. ∎

**Example 59.10.** D, E, F are the midpoints of the sides of △ABC with AB = 9, BC = 12, CA = 15.

- Each midsegment is half the opposite side: 4.5, 6, 7.5, so △DEF has perimeter **18**, half of 36.
- (It is also similar to △ABC with ratio ½, hence area ¼ of △ABC.)

**Theorem 59.10 (Converse).** The line drawn through the midpoint of one side of a triangle, parallel to another side, bisects the third side.

![Converse of the Mid-Point Theorem](assets/ch059-midpoint-converse.svg)

*Proof:* D is the midpoint of AB and DE ∥ BC, with E on AC. Let E′ be the midpoint of AC. By the Mid-Point Theorem DE′ ∥ BC. Through D there is only one line parallel to BC (Parallel Postulate), so DE and DE′ coincide: E = E′. ∎

**Example 59.11.** D is the midpoint of AB, DE ∥ BC and BC = 20. Then E is the midpoint of AC and DE = **10**.

### Equal Intercepts Theorem
![Equal intercepts](assets/ch059-equal-intercepts.svg)

**Theorem 59.11.** If three or more parallel lines make **equal intercepts** on one transversal, they make equal intercepts on every transversal.
*Idea:* If AB = BC on one transversal and parallel lines through A, B, C meet a second transversal at P, Q, R, draw through A a line parallel to PQR, meeting the lines through B and C at B′ and C′. Then AB′ = PQ and B′C′ = QR (parallelograms). In △ACC′, B is the midpoint of AC and BB′ ∥ CC′, so B′ is the midpoint of AC′ by the converse; hence PQ = AB′ = B′C′ = QR. ∎

### Midsegment of a trapezoid
![Trapezoid midsegment](assets/ch059-trapezoid-midsegment.svg)

**Theorem 59.12.** The segment joining the midpoints of the legs of a trapezoid is parallel to the bases and equals **half their sum**: MN = ½(b₁ + b₂).
*Proof:* Join D to N and extend to meet the line AB extended at E. △DNC ≅ △ENB (ASA, with CN = NB), so DN = NE and BE = DC. In △ADE, M and N are midpoints of AD and DE, so MN ∥ AE and MN = ½AE = ½(AB + BE) = ½(AB + DC). ∎

**Example 59.12.** Bases 6 and 4: midsegment = ½(6 + 4) = **5**. If the midsegment is 11 and one base is 14, the other base is 2(11) − 14 = **8**.

---

## 59.6 Varignon's Theorem

**Theorem 59.13 (Varignon).** The midpoints of the sides of any quadrilateral, taken in order, are the vertices of a **parallelogram**.

![Varignon's parallelogram](assets/ch059-varignon.svg)

*Proof:* Let P, Q, R, S be the midpoints of AB, BC, CD, DA. In △ABC, PQ ∥ AC and PQ = ½AC (Mid-Point Theorem). In △ADC, SR ∥ AC and SR = ½AC. So PQ ∥ SR and PQ = SR: one pair of opposite sides is equal and parallel, so PQRS is a parallelogram (Theorem 59.8). ∎

Using the diagonal BD in the same way: PS = QR = ½BD, and PS ∥ BD ∥ QR.

**Consequences.**
- The perimeter of PQRS equals **AC + BD** (the sum of the two diagonals).
- PQRS is a **rectangle** if the diagonals AC ⊥ BD, a **rhombus** if AC = BD, a **square** if the diagonals are equal *and* perpendicular.

![Perpendicular diagonals give a rectangle](assets/ch059-varignon-perp.svg)

*Why rectangle:* PQ ∥ AC and PS ∥ BD, so ∠QPS is the angle between the diagonals, 90° when AC ⊥ BD.

**Example 59.13.** The diagonals of a quadrilateral are 10 and 14 and are perpendicular. PQRS has sides 5 and 7, a rectangle of perimeter **24** (= 10 + 14) and area **35**.

**Example 59.14 (a rectangle's midpoint quadrilateral).** For a rectangle with sides 8 and 6 the diagonals are equal (10), so PQRS is a **rhombus** of side 5 and perimeter 20.

**Example 59.15 (the midpoints' diagonals bisect each other).** In Varignon's parallelogram PQRS the diagonals PR and QS bisect each other (a property of every parallelogram), so the segments joining midpoints of opposite sides of any quadrilateral bisect each other.

---

## Common Mistakes
1. Using the *converse* of a theorem without proof (a quadrilateral with equal diagonals is not necessarily a rectangle unless it is a parallelogram first).
2. Claiming "one pair of opposite sides equal" proves a parallelogram. The sides must be equal **and parallel**.
3. Saying the diagonals of a parallelogram are equal. That holds only for rectangles; diagonals are perpendicular only for rhombuses.
4. In the Mid-Point Theorem, applying it with a point that is not the midpoint of both sides.
5. Writing the midsegment of a trapezoid as the difference or product of the bases; it is the **average**.
6. Forgetting the Varignon quadrilateral depends only on the *diagonals*: rectangle needs perpendicular diagonals, not a rectangle to start with.
7. Using a diagonal that lies outside a non-convex quadrilateral in the angle-sum proof.

---

## Practice Sets

### Level A — Skills
1. The angles of a quadrilateral are in the ratio 3 : 5 : 7 : 9. Find them.
2. Three angles of a quadrilateral are 80°, 95° and 110°. Find the fourth.
3. One angle of a parallelogram is 65°. Find the other three.
4. In parallelogram ABCD, AB = 3x + 1 and CD = 2x + 6. Find x and AB.
5. In parallelogram ABCD the diagonals meet at O with AO = 3x − 1 and OC = x + 7. Find AC.
6. D, E, F are the midpoints of the sides of △ABC with AB = 9, BC = 12 and CA = 15. Find the perimeter of △DEF.
7. A rectangle has a diagonal of 26 and a side of 10. Find the other side and the area.
8. A rhombus has side 13 and one diagonal 24. Find the other diagonal and the area.
9. A square has diagonal 10. Find its side and area.
10. The parallel sides of a trapezoid are 14 and 8. Find the length of its midsegment.

### Level B — Applications
11. Prove that opposite angles of a parallelogram are equal.
12. Prove that a quadrilateral with both pairs of opposite sides equal is a parallelogram.
13. Prove that the diagonals of a rectangle are equal, and that a parallelogram with equal diagonals is a rectangle.
14. Prove that the diagonals of a rhombus are perpendicular, and that a parallelogram with perpendicular diagonals is a rhombus.
15. In △ABC, D is the midpoint of AB and DE ∥ BC meets AC at E. If BC = 20 find DE; prove E is the midpoint of AC.
16. A rhombus has an angle of 70°. Find the other angles and the angles each diagonal makes with the sides.
17. ABCD is a parallelogram; E and F are the midpoints of AB and CD. Prove that AECF is a parallelogram and that AF and EC trisect the diagonal BD.
18. The midpoints of the sides of a rectangle with sides 8 and 6 are joined in order. Show that the figure is a rhombus and find its perimeter.
19. Prove that a quadrilateral whose diagonals bisect each other at right angles is a rhombus.
20. A farmer has an irregular quadrilateral plot with posts at the corners and walkways along both diagonals of lengths 40 m and 30 m. A fence joins the midpoints of consecutive sides. What kind of quadrilateral does the fence form, and what is its perimeter?

### Level C — Challenge
21. Prove that the line through the midpoint of one leg of a trapezoid, parallel to the bases, bisects the other leg.
22. In a trapezoid with bases 14 and 8, find the distance between the midpoints of the diagonals (it lies on the midsegment). Prove your formula ½|b₁ − b₂|.
23. In parallelogram ABCD, the bisectors of ∠A and ∠B meet at P. Prove ∠APB = 90°.
24. Prove that the bisectors of the angles of a parallelogram form a rectangle.
25. Prove: if the diagonals of a quadrilateral are equal and perpendicular, the midpoint quadrilateral is a square.
26. In △ABC, AD is a median and E is the midpoint of AD. BE extended meets AC at F. Prove AF = ⅓AC.
27. The diagonals of a quadrilateral ABCD are perpendicular, AC = 10, BD = 14. Find the perimeter and area of its Varignon quadrilateral.
28. In a kite ABCD with AB = AD and CB = CD, prove that the diagonals are perpendicular. If the diagonals are 8 and 6, find the area.
29. Prove that the segment joining the midpoints of the diagonals of a trapezoid is parallel to the bases.

---

## Chapter Summary
- Quadrilateral interior angles sum to 360° (split by a diagonal into two triangles).
- Parallelogram: opposite sides and angles equal, diagonals bisect each other; each of these (plus "one pair of sides both equal and parallel") is also a **test**.
- Rectangle: parallelogram with equal diagonals; rhombus: parallelogram with perpendicular diagonals; square: both.
- **Mid-Point Theorem:** the midsegment of a triangle is parallel to the third side and half as long; the converse says a line through a midpoint parallel to a side bisects the other side.
- Trapezoid midsegment = ½(b₁ + b₂).
- **Varignon:** midpoints of the sides of any quadrilateral form a parallelogram, with perimeter AC + BD; rectangle if diagonals ⊥, rhombus if equal, square if both.

---

## Answer Key
1. k = 15: 45°, 75°, 105°, 135°.
2. 360° − 285° = 75°.
3. 65° (opposite), 115°, 115°.
4. 3x + 1 = 2x + 6 → x = 5; AB = 16.
5. 3x − 1 = x + 7 → x = 4; AO = 11; AC = 22.
6. Midsegments 4.5, 6, 7.5; perimeter 18.
7. √(676 − 100) = 24; area 240.
8. Other diagonal 10; area ½(24)(10) = 120.
9. Side = 10/√2 = 5√2 ≈ 7.07; area = 50.
10. ½(14 + 8) = 11.
11. In parallelogram ABCD, △ABC ≅ △CDA (ASA, diagonal AC) so ∠B = ∠D; likewise with BD, ∠A = ∠C.
12. As Theorem 59.5: SSS gives △ABC ≅ △CDA, so alternate angles are equal and opposite sides are parallel.
13. Rectangle ABCD: AB = DC, BC common, ∠B = ∠C = 90°, so △ABC ≅ △DCB (SAS), hence AC = DB. Converse: parallelogram with AC = BD gives △ABC ≅ △DCB (SSS), so ∠B = ∠C; they are co-interior (AB ∥ DC), sum 180°, so each is 90°, and the parallelogram is a rectangle.
14. Rhombus: AB = AD, OB = OD, AO common → △AOB ≅ △AOD (SSS) → ∠AOB = ∠AOD = 90° (linear pair). Converse: AC ⊥ BD, so AB² = AO² + BO² = AO² + DO² = AD² → AB = AD, so the parallelogram is a rhombus.
15. DE = ½(20) = 10. E is the midpoint of AC by the converse (Theorem 59.10).
16. Angles 70°, 110°, 70°, 110°. Diagonal from the 70° vertices makes 35° with the sides; diagonal from the 110° vertices makes 55°.
17. AE = ½AB = ½CD = CF and AE ∥ CF, so AECF is a parallelogram (Theorem 59.8).
   - Let AF and EC meet BD at P and Q.
   - In △ABP, E is the midpoint of AB and EQ ∥ AP, so Q is the midpoint of BP: BQ = QP.
   - In △DCQ, F is the midpoint of DC and FP ∥ CQ, so P is the midpoint of DQ: DP = PQ.
   - So BQ = QP = PD: BD is trisected.
18. Diagonals of the rectangle are equal (10), so Varignon's parallelogram is a rhombus with side 5, perimeter 20 (= 10 + 10).
19. The diagonals bisect each other, so it is a parallelogram (Theorem 59.7); the diagonals are perpendicular, so it is a rhombus (Q14).
20. A parallelogram of perimeter 40 + 30 = 70 m.
21. Trapezoid ABCD with AB ∥ DC; M is the midpoint of AD and ME ∥ AB meets BC at E.
   - Draw the diagonal AC meeting ME at G.
   - In △ADC, M is the midpoint of AD and MG ∥ DC, so G is the midpoint of AC (converse).
   - In △CAB, G is the midpoint of AC and GE ∥ AB, so E is the midpoint of BC.
22. Let the midsegment MN (M on AD, N on BC) meet the diagonals AC at P and BD at Q, with AB = b₁ the longer base and DC = b₂.
   - In △ADC, M is the midpoint of AD and MP ∥ DC, so MP = ½b₂.
   - In △ABD, MQ ∥ AB gives MQ = ½b₁.
   - So PQ = MQ − MP = ½(b₁ − b₂) = ½(14 − 8) = **3**.
23. ∠A + ∠B = 180° (co-interior). Half of each: ½∠A + ½∠B = 90°. In △APB, ∠APB = 180° − 90° = 90°.
24. By Q23 each of the four angles where adjacent bisectors meet is 90°, so the quadrilateral formed has four right angles: a rectangle.
25. The Varignon sides are ½AC and ½BD, equal (AC = BD), so PQRS is a rhombus; PQ ∥ AC and PS ∥ BD with AC ⊥ BD, so ∠QPS = 90°: a square.
26. Draw DG ∥ BF meeting AC at G.
   - In △BCF, D is the midpoint of BC and DG ∥ BF, so G is the midpoint of CF.
   - In △ADG, E is the midpoint of AD and EF ∥ DG, so F is the midpoint of AG.
   - Hence AF = FG = GC, so AF = ⅓AC.
27. Sides 5 and 7: a rectangle with perimeter 24 and area 35.
28. △ABC ≅ △ADC (SSS) so ∠BAC = ∠DAC; in isosceles △BAD the bisector AC is the perpendicular bisector of BD. Area = ½ · 8 · 6 = 24.
29. In trapezoid ABCD (AB ∥ DC), let P and Q be the midpoints of AC and BD, and M the midpoint of AD.
   - In △ADC, MP ∥ DC; in △ADB, MQ ∥ AB.
   - Both lines through M are parallel to the bases (which are parallel to each other), so M, P, Q lie on one line parallel to the bases.
