# Chapter 64 — Constructions with Compass and Straightedge
*Grade 10 Geometry · MP5, MP6*

## Learning Goals
By the end of this chapter you will be able to:
- Use a compass and straightedge accurately, and describe each construction as a list of steps.
- Construct angle bisectors, perpendicular bisectors, and angles of 60°, 30°, 90°, 45° (and their sums and halves).
- Construct a triangle from SSS, SAS, ASA, RHS data and from "base, base angle and sum (or difference) of the other two sides", or perimeter.
- Divide a line segment in a given ratio m : n.
- Construct a triangle **similar** to a given triangle with scale factor m/n, for both m < n and m > n.
- Construct the tangents to a circle from an external point.
- **Justify** every construction with congruence, similarity or a circle theorem.

## Vocabulary
**construction**, **compass**, **straightedge** (ruler without markings), **arc**, **bisector**, **perpendicular bisector**, **scale factor**, **similar triangles**, **tangent**, **point of contact**, **external point**, **base angle**, **ratio**.

*Rule of the game.* Only an **unmarked straightedge** and a **compass** may be used to *construct*. A measuring ruler and protractor are used only to *draw* given data (for example, "draw a 6 cm segment"). A construction is not finished until it is justified.

---

## 64.1 Bisecting an Angle and a Segment

### Bisector of an angle
![Constructing an angle bisector](assets/ch064-bisect-angle.svg)

**Steps** (angle with vertex A):
1. With centre A and any radius, draw an arc cutting the two arms at P and Q.
2. With centres P and Q and the same radius (more than ½PQ), draw arcs that cross at R inside the angle.
3. Draw ray AR. It bisects the angle.

**Justification.** AP = AQ (radii), PR = QR (equal radii), and AR is common. So △APR ≅ △AQR (SSS), and ∠PAR = ∠QAR (CPCTC). ∎

### Perpendicular bisector of a segment
![Constructing the perpendicular bisector](assets/ch064-perp-bisector.svg)

**Steps** (segment AB):
1. With centre A and a radius more than ½AB, draw arcs above and below AB.
2. With centre B and the same radius, draw arcs cutting the first two at U and V.
3. Join UV; it meets AB at M, the midpoint.

**Justification.** UA = UB and VA = VB (equal radii). Triangles UAV and UBV are congruent (SSS), so ∠AUM = ∠BUM. Then △AUM ≅ △BUM (SAS: UA = UB, ∠AUM = ∠BUM, UM common), so AM = BM and ∠AMU = ∠BMU, which are equal and form a linear pair, so each is 90°. ∎

(An alternative: every point of line UV is equidistant from A and B, the Perpendicular Bisector Theorem of Chapter 57.)

**Example 64.1.** To find the midpoint of a segment of 7.4 cm: construct the perpendicular bisector.

- The two halves measure 3.7 cm.
- To drop a perpendicular from an external point P to line ℓ: draw an arc from P cutting ℓ at X, Y, then construct the perpendicular bisector of XY; it passes through P (P is equidistant from X and Y).

---

## 64.2 Special Angles: 60°, 30°, 90°, 45°

### 60° and 30°
![Constructing 60 and 30 degrees](assets/ch064-60-30.svg)

**Steps for 60°.** Draw a ray OA. With centre O and any radius draw an arc cutting OA at P. With centre P and the **same radius** draw an arc cutting the first arc at Q. Draw ray OQ: ∠POQ = 60°.
**Justification:** OP = OQ = PQ (all equal radii), so △OPQ is equilateral and each angle is 60°. ∎
**30°:** bisect the 60° angle (Section 64.1).

### 90° and 45°
![Constructing 90 and 45 degrees](assets/ch064-90-45.svg)

**Steps for 90° at O on line P′OP.** With centre O draw a semicircle cutting the line at P′ and P. With centres P and P′ and the same radius (greater than OP) draw arcs meeting above O. Join O to that point: the angle is 90°.
**Justification:** this is the perpendicular bisector construction for P′P, which passes through O, the midpoint. ∎
**45°:** bisect the 90° angle.

### Angles built from these
| Angle | How |
|---|---|
| 120° | two adjacent 60° angles |
| 15° | bisect 30° |
| 75° | 60° + 15° (60° plus half of 30°) |
| 105° | 90° + 15° |
| 135° | 90° + 45° |
| 22½° | bisect 45° |

**Example 64.2.** Construct 75°.

- On ray OP construct 60° (ray OQ) and 90° (ray OS).
- The angle QOS is 30°; bisect it with ray OR.
- Then ∠POR = 60° + 15° = **75°**.
- For 105° use the 90° ray and the 120° ray (two adjacent 60° angles), and bisect the 30° between them: 90° + 15°.

---

## 64.3 Constructing Triangles

A triangle can be constructed when its data are enough for a congruence criterion of Chapter 58. Always make a **rough sketch** first, labelled with the given data.

### SSS: sides 6, 5, 4
![Constructing a triangle from three sides](assets/ch064-sss.svg)

**Steps.**
1. Draw BC = 6 cm.
2. With centre B and radius 5 cm draw an arc; with centre C and radius 4 cm draw an arc crossing it at A.
3. Join AB and AC.

**Justification:** by construction the sides are 5, 4, 6, and by SSS any triangle with these sides is congruent to this one, so the triangle is unique.
**Existence:** the arcs meet only if the Triangle Inequality (Chapter 58) holds: the sum of any two sides exceeds the third. With 3, 4, 8 the arcs do not meet.

### SAS, ASA, RHS
- **SAS** (AB = 6, ∠A = 45°, AC = 5): draw AB; build 45° at A; mark AC = 5 on the new ray; join BC.
- **ASA** (BC = 6, ∠B = 60°, ∠C = 45°): draw BC; build 60° at B and 45° at C; the rays meet at A. (Then ∠A = 75°.)
- **RHS** (right angle at B, hypotenuse AC = 6.5, BC = 4): draw BC = 4; build a perpendicular at B; with centre C and radius 6.5 mark A on it. Then AB = √(6.5² − 4²) = **5.12**.

### Base, base angle and sum of the other two sides
![Triangle from base, base angle and AB + AC](assets/ch064-sum-of-sides.svg)

**Problem.** Construct △ABC with BC = 5.5 cm, ∠B = 60° and AB + AC = 7 cm.
**Steps.**
1. Draw BC = 5.5 cm and the ray BX making ∠CBX = 60°.
2. On ray BX mark D with BD = 7 cm (the given sum).
3. Join CD. Construct the perpendicular bisector of CD; it meets BD at A.
4. Join AC. Then △ABC is the required triangle.

**Justification.** A lies on the perpendicular bisector of CD, so AC = AD. Then AB + AC = AB + AD = BD = 7 cm. ∎
**Existence:** requires BD > BC (the sum of two sides exceeds the third). The construction gives AB ≈ 2.21 cm and AC ≈ 4.79 cm (check: AC² = AB² + BC² − 2·AB·BC·cos 60° gives 22.98 = 4.87 + 30.25 − 12.13).

**Variations.**
- **Difference.** BC = 6, ∠B = 45°, AB − AC = 2: mark D on ray BX with BD = 2; the perpendicular bisector of CD meets ray BX at A (beyond D). Then AD = AC and AB − AC = AB − AD = 2. (Here AB ≈ 7.13, AC ≈ 5.13.)
- **Perimeter.** Base angles 60° and 45°, perimeter 11: draw PQ = 11, build ∠P = 30° (half of 60°) and ∠Q = 22.5° (half of 45°) at its ends, meet at R; the perpendicular bisectors of PR and QR meet PQ at B and C; then △ABC with base angles 60°, 45° has BC and perimeter 11. (Here BC = 4.18, AC = 3.75, AB = 3.06.)

**Example 64.3.** Construct an equilateral triangle of side 6 and the circle through all three vertices (the circumcircle). The perpendicular bisectors of two sides meet at the centre, which is equidistant from all vertices; its radius is the distance to a vertex: 6/√3 = 2√3 ≈ 3.46 cm.

---

## 64.4 Dividing a Segment in a Given Ratio

![Dividing a segment in the ratio 3 : 2](assets/ch064-divide-ratio.svg)

**Problem.** Divide a segment AB internally in the ratio 3 : 2.
**Steps.**
1. Draw any ray AX making an acute angle with AB.
2. On AX mark 5 (= 3 + 2) points A₁, A₂, A₃, A₄, A₅ with AA₁ = A₁A₂ = … = A₄A₅ (same compass opening).
3. Join A₅ to B.
4. Through A₃ draw a line parallel to A₅B (copy ∠AA₅B at A₃), meeting AB at P.

Then AP : PB = 3 : 2.

**Justification.** In △AA₅B, A₃P ∥ A₅B. By the Basic Proportionality Theorem (Chapter 60), AP/PB = AA₃/A₃A₅ = 3/2. ∎

**Example 64.4.** To divide a 8 cm segment in the ratio 3 : 5, mark 8 equal steps and join A₈B; draw a parallel through A₃. Then AP = 3 cm and PB = 5 cm.

---

## 64.5 Constructing Similar Triangles

**Problem.** Construct a triangle similar to △ABC with sides **3/4** of the corresponding sides of △ABC.

![A triangle similar with scale factor 3/4](assets/ch064-similar-34.svg)

**Steps** (scale factor m/n with m < n; here m = 3, n = 4).
1. Draw ray BX making an acute angle with BC on the side opposite to A.
2. Mark n = 4 equal steps B₁, B₂, B₃, B₄ on BX.
3. Join B₄ to C.
4. Through B₃ (the m-th point) draw B₃C′ ∥ B₄C meeting BC at C′.
5. Through C′ draw C′A′ ∥ CA meeting BA at A′.

Then △A′BC′ ∼ △ABC and A′B/AB = BC′/BC = A′C′/AC = 3/4.

**Justification.** In △BB₄C, B₃C′ ∥ B₄C, so BC′/BC = BB₃/BB₄ = 3/4 (Basic Proportionality). Then C′A′ ∥ CA gives △A′BC′ ∼ △ABC by AA (the angle at B is common, ∠BC′A′ = ∠BCA corresponding angles). So all sides are in the ratio 3/4. ∎

**Enlarging (scale factor m/n with m > n; here 5/3).** Mark m = 5 equal steps B₁…B₅ on BX, join the n-th point B₃ to C, draw B₅C′ ∥ B₃C meeting the extension of BC at C′, then C′A′ ∥ CA meeting the extension of BA at A′. By the same argument BC′/BC = BB₅/BB₃ = 5/3.

**Example 64.5.** Triangle sides 4, 5, 6 enlarged by 5/3 gives sides 20/3 ≈ **6.67**, 25/3 ≈ **8.33**, **10**.

---

## 64.6 Tangents to a Circle from an External Point

A **tangent** touches a circle at exactly one point and is perpendicular to the radius at that point.

![Tangents from an external point](assets/ch064-tangents.svg)

**Problem.** Construct the tangents to a circle with centre O from an external point P.
**Steps.**
1. Join OP and construct its perpendicular bisector to find the midpoint M.
2. With centre M and radius MO (= MP) draw a circle. It cuts the given circle at T and T′.
3. Join PT and PT′. These are the required tangents.

**Justification.** Join OT. M is the centre of the circle through O, T, P with OP a diameter, so ∠OTP is an angle in a semicircle. Directly: MO = MT = MP, so ∠MTO = ∠MOT and ∠MTP = ∠MPT. In △OTP the angles sum to 180°: 2(∠MTO + ∠MTP) = 180°, so ∠OTP = 90°. Thus PT ⊥ OT at T, a point on the circle, so PT is a tangent. The same holds for T′. ∎

**Facts.** The two tangent lengths are equal: PT = PT′ = √(OP² − r²) (Pythagoras in △OTP).

**Example 64.6.** A circle of radius 3 cm with OP = 5 cm: PT = √(25 − 9) = **4 cm**. The angle between the tangents is 2·arcsin(3/5) ≈ **73.7°**, and ∠TOT′ ≈ 106.3° (they sum to 180°).

**Tangent at a point on the circle.** Join O to the point T and construct the perpendicular to OT at T (use the 90° construction).

---

## Common Mistakes
1. Changing the compass opening between arcs that must have equal radii (for example 60° and angle bisectors).
2. Using a protractor or ruler to *construct* (rather than to measure data); constructions need only compass and an unmarked straightedge.
3. Taking an arc radius less than ½PQ when bisecting; the arcs then never cross.
4. In the ratio construction, marking m + n steps but joining the wrong point or drawing the parallel through the wrong point (the m-th).
5. For m/n > 1 similar triangles, joining the m-th point instead of the n-th and drawing the parallel from the n-th instead of the m-th.
6. Leaving out the justification; a construction is a proof.
7. Trying to construct an impossible triangle (sides 3, 4, 8; or BC = 6 with AB + AC = 5).

---

## Practice Sets

### Level A — Skills
1. Construct an angle of 60° and bisect it. Measure to check you have 30°.
2. Construct an angle of 75°.
3. Construct an angle of 105°.
4. Draw a segment of 7.4 cm and construct its perpendicular bisector. Measure the two halves.
5. Construct a triangle with sides 5 cm, 6 cm and 7 cm.
6. Construct △ABC with AB = 6 cm, ∠A = 45° and AC = 5 cm.
7. Construct △ABC with BC = 6 cm, ∠B = 60° and ∠C = 45°.
8. Construct a right triangle ABC with the right angle at B, hypotenuse AC = 6.5 cm and BC = 4 cm. Find AB by calculation and check by measurement.
9. Divide a segment of 8 cm in the ratio 3 : 5. State the lengths of the two parts.
10. Construct a perpendicular to a given line from a point not on it.

### Level B — Applications
11. Construct △ABC with BC = 6 cm, ∠B = 60° and AB + AC = 9 cm. Compute AB and AC to check.
12. Construct △ABC with BC = 6 cm, ∠B = 45° and AB − AC = 2 cm.
13. Construct a triangle whose base angles are 60° and 45° and whose perimeter is 11 cm.
14. Construct a triangle with sides 4, 5, 6 cm, and then a similar triangle whose sides are 3/4 of these.
15. Construct a triangle with sides 4, 5, 6 cm and a similar triangle whose sides are 5/3 of the corresponding sides. State the new side lengths.
16. Draw a circle of radius 3 cm. From a point 7 cm from the centre construct the tangents and measure their lengths. Verify by calculation.
17. Construct a 30°–60°–90° triangle with hypotenuse 8 cm. Find the other two sides.
18. Construct an equilateral triangle of side 6 cm and its circumcircle. Find the radius.
19. Draw a circle and mark a point P on it. Construct the tangent at P.
20. Construct a rhombus of side 5 cm with one angle 60°. Find the lengths of its diagonals.

### Level C — Challenge
21. Justify the construction of a 90° angle using congruent triangles.
22. Prove, using the Basic Proportionality Theorem, that the construction in 90.4 divides AB in the ratio m : n. Why must AX be at an angle to AB?
23. Prove that the tangent construction is correct: show ∠OTP = 90° without using the angle-in-a-semicircle theorem.
24. Construct a pair of tangents from an external point P to a circle of radius 3 cm so that the angle between them is 60°. What is OP?
25. Construct △ABC with BC = 6 cm, AB = 5 cm and ∠B = 60°, and then a triangle similar to it with scale factor 3/4.
26. Construct a triangle with sides 4, 5, 6 cm and its circumcircle. Find the circumradius.
27. Explain why no triangle exists with BC = 7 cm, ∠B = 60° and AB + AC = 6 cm. What goes wrong in the construction?
28. Construct △ABC with BC = 6 cm, ∠B = 60° and the altitude from A equal to 4 cm. Find AB.
29. Construct 22½°.

---

## Chapter Summary
- Constructions use only a compass and straightedge; every step is justified by congruent or similar triangles.
- Angle bisector and perpendicular bisector use two equal-radius arcs and SSS congruence.
- 60° comes from an equilateral triangle; 30°, 90°, 45°, 75°, 105° … from bisecting or adding.
- A triangle can be constructed from SSS (inequality must hold), SAS, ASA, RHS, or from the base, a base angle and the sum or difference of the other sides (use the perpendicular bisector of CD).
- To divide a segment in ratio m : n: ray, m + n equal steps, join the last point, draw a parallel through the m-th (Basic Proportionality).
- Similar triangle with scale m/n: n (or m) equal steps on a ray, a parallel through the m-th (or from the m-th to the n-th) point; then a second parallel to the third side.
- Tangents from an external point: circle on OP as diameter; tangent length √(OP² − r²).

---

## Answer Key
1. Steps in 90.2: arc, equal arc, ray OQ (60°), then bisect. Measured value 30°.
2. On a ray OP build 60° (ray OQ) and 90° (ray OS); bisect the 30° angle QOS to get ray OR. ∠POR = 60° + 15° = 75°.
3. Build 90° and 120° (two adjacent 60° angles) on ray OP; bisect the 30° between them. The bisector makes 90° + 15° = 105° with OP.
4. Perpendicular bisector (90.1); the halves are 3.7 cm each.
5. SSS construction (90.3): arcs of 6 and 5 (or any pair) meet since 5 + 6 > 7.
6. SAS: draw AB = 6, build 45° at A, mark AC = 5 on it, join BC. (BC = √(36 + 25 − 60 cos 45°) = √(61 − 42.43) ≈ 4.31.)
7. ASA: BC = 6; 60° at B, 45° at C; ∠A = 75°.
8. AB = √(42.25 − 16) = √26.25 ≈ 5.12 cm.
9. AP = 3 cm, PB = 5 cm (eight equal steps, parallel through the 3rd).
10. Draw an arc from the point cutting the line at X, Y; the perpendicular bisector of XY passes through the point and is perpendicular to the line.
11. Steps in 90.3 with BD = 9: AB = 3.75 cm, AC = 5.25 cm (45 = 12·AB). Check: AC² = 3.75² + 36 − 2·3.75·6·½ = 14.06 + 36 − 22.5 = 27.56 = 5.25² ✓.
12. BC = 6, ∠B = 45°, D on ray BX with BD = 2, perpendicular bisector of CD meets BX beyond D at A. AB ≈ 7.13 cm, AC ≈ 5.13 cm.
13. a = 4.18 (opposite 75°), b = 3.75, c = 3.06 (sides proportional to sin 75°, sin 60°, sin 45°); sum 11.
14. Sides 3, 3.75, 4.5 cm.
15. Sides 20/3 ≈ 6.67 cm, 25/3 ≈ 8.33 cm, 10 cm.
16. PT = √(49 − 9) = √40 ≈ 6.32 cm.
17. Short leg 4 cm, long leg 4√3 ≈ 6.93 cm.
18. Radius = 6/√3 = 2√3 ≈ 3.46 cm.
19. Join OP and construct the perpendicular to OP at P.
20. The rhombus is two equilateral triangles: short diagonal 5 cm, long diagonal 5√3 ≈ 8.66 cm.
21. The 90° is the perpendicular bisector of P′P at O. UP′ = UP, OP′ = OP, UO common, so △UOP′ ≅ △UOP (SSS) and ∠UOP′ = ∠UOP; they form a linear pair, so each is 90°.
22. A₃P ∥ A₅B in △AA₅B gives AP/PB = AA₃/A₃A₅ = 3/2 (BPT with equal steps). The ray must not lie along AB so that a triangle AA₅B exists.
23. As in Section 64.6: MO = MT = MP (radii of the circle on diameter OP); isosceles triangles MOT and MTP give ∠MTO = ∠MOT and ∠MTP = ∠MPT. In △OTP: ∠O + ∠P + ∠OTP = 180° → (∠MTO + ∠MTP) + ∠OTP = 180°, i.e. 2∠OTP = 180°, so ∠OTP = 90°.
24. The tangents make 60° at P, so ∠OPT = 30° and OT = r = 3 is opposite 30° in right △OTP: OP = 2r = 6 cm. Construct the circle, mark P with OP = 6, then use the tangent construction.
25. BC = 6, AB = 5 with ∠B = 60°; scale factor 3/4 by 90.5 gives BC′ = 4.5 cm, A′B = 3.75 cm.
26. R = abc/(4K) with K = √(7.5·3.5·2.5·1.5) ≈ 9.92: R = 120/39.69 ≈ 3.02 cm. The circumcentre is the intersection of the perpendicular bisectors.
27. A would have to satisfy AB + AC = 6 < 7 = BC, contradicting the Triangle Inequality (AB + AC > BC). In the construction BD = 6 < BC, and the perpendicular bisector of CD meets line BX at a point that is not on the required side, so no valid triangle appears.
28. Draw a line parallel to BC at 4 cm; it meets the 60° ray at A. AB = 4/sin 60° ≈ 4.62 cm.
29. Construct 90°, bisect to 45°, bisect again: 22½°.
