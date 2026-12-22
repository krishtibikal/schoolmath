# Chapter 63 — Circles: Arcs, Chords, Tangents, Angles
*Grade 10 (Geometry)*

## Learning Goals
By the end of this chapter you will be able to:
- Explain why all circles are similar and use that fact to relate radius, circumference and arc length.
- Identify and use radii, chords, diameters, secants, tangents, arcs and sectors.
- Use the relationships among central angles, inscribed angles and intercepted arcs.
- Use chord, tangent and secant theorems to find unknown lengths and angles.
- Find the angle formed by two chords, two secants, or a tangent and a secant.
- Construct and use the inscribed and circumscribed circles of a triangle; use properties of inscribed quadrilaterals.
- Compute arc length and sector area, and meet radian measure.
- Prove the basic circle theorems (equal chords subtend equal angles at the centre; the perpendicular from the centre bisects a chord; the angle at the centre is twice the angle at the circumference; angles in the same segment are equal) and the cyclic-quadrilateral theorem with its converse.
- Prove and apply the tangent theorems (tangent ⟂ radius; the two tangents from an external point are equal) and the property AB + CD = BC + DA of a quadrilateral circumscribed about a circle.

## Vocabulary
**circle**, **center**, **radius**, **diameter**, **chord**, **secant**, **tangent**, **point of tangency**, **arc** (minor, major, semicircle), **central angle**, **inscribed angle**, **intercepted arc**, **sector**, **inscribed / circumscribed**, **incenter**, **circumcenter**, **radian**, **cyclic quadrilateral**, **segment** (of a circle), **subtend**, **concyclic points**, **common tangent** (direct / transverse), **chord of contact**.

---

## 63.1 Parts of a Circle and Why All Circles Are Similar

A **circle** is the set of all points in a plane at a fixed distance (the **radius** r) from a point called the **center**.

![Parts of a circle](assets/ch063-parts.svg)

- A **chord** joins two points on the circle. A **diameter** is a chord through the center; d = 2r.
- A **secant** is a line through two points of the circle. A **tangent** touches it at exactly one point.
- An **arc** is a part of the circle. A **minor arc** is less than 180°, a **major arc** more than 180°, a **semicircle** exactly 180°.

**Why all circles are similar (G-C.A.1).** Move circle 1 so its center lies on circle 2's center (a translation). Then multiply every distance from that center by k = r₂ ÷ r₁ (a dilation). Circle 1 lands exactly on circle 2. So any two circles are similar, and every length in a circle scales by the same factor k.

**Consequence.** Circumference ÷ diameter is the same number for every circle. We call it **π**:
C = πd = 2πr, and the area is A = πr².

**Example 63.1.** A circle has radius 7 cm.

- Circumference = 2π(7) = 14π ≈ 43.98 cm.
- Area = π(7²) = 49π ≈ 153.94 cm².

---

## 63.2 Central Angles, Arcs, Arc Length and Sectors

A **central angle** has its vertex at the center. **The measure of an arc equals the measure of its central angle.**

An arc is a *fraction* of the circle: the fraction is θ/360, where θ is the central angle in degrees.

> **Arc length** s = (θ/360) · 2πr  **Sector area** A = (θ/360) · πr²

![Arc length and sector](assets/ch063-sector.svg)

**Example 63.2.** Radius 9, central angle 40°.
- Fraction = 40/360 = 1/9.
- Arc length = (1/9)(2π·9) = 2π ≈ 6.28.
- Sector area = (1/9)(π·81) = 9π ≈ 28.27.

**Why it works:** The arc length is proportional to the angle (a 90° angle cuts a quarter of the circumference). Because all circles are similar, the ratio (arc length) ÷ (radius) depends **only on the angle**. That ratio is the definition of **radian measure**: θ(radians) = s ÷ r.

**Radians (G-C.B.5).** A full turn is 2π radians = 360°, so **180° = π radians**.
- To convert degrees → radians multiply by π/180. 120° = 120·π/180 = 2π/3.
- To convert radians → degrees multiply by 180/π. 5π/6 = 150°.

With θ in radians, the formulas are simpler: **s = rθ** and **A = ½r²θ**.

**Example 63.3.** r = 6, θ = 2π/3.

- s = 6 · 2π/3 = 4π ≈ 12.57.
- A = ½(36)(2π/3) = 12π ≈ 37.70.

---

## 63.3 Inscribed Angles (G-C.A.2)

An **inscribed angle** has its vertex *on* the circle and its sides are chords. The arc inside it is its **intercepted arc**.

**Inscribed Angle Theorem.** An inscribed angle is half its intercepted arc (and half the central angle on the same arc).

![Central and inscribed angle](assets/ch063-inscribed.svg)

**Why it works (one case).** Let one side of the inscribed angle ∠ACB pass through the center O, so CB is a diameter. Triangle OAC is isosceles (OA = OC = r), so ∠OAC = ∠OCA = x. The central angle ∠AOB is an exterior angle of triangle OAC, so ∠AOB = x + x = 2x. Hence the inscribed angle x is half the central angle. (If the center is inside or outside the angle, draw the diameter through C and add or subtract two such cases.)

**Three consequences**
1. Inscribed angles on the same arc are equal.
2. **Thales:** an angle inscribed in a semicircle is 90°, because its arc is 180°.
3. **Cyclic quadrilaterals:** opposite angles of a quadrilateral inscribed in a circle are supplementary. (They intercept arcs that together make 360°, so the angles add to ½(360°) = 180°.)

![Thales and cyclic quadrilateral](assets/ch063-thales-cyclic.svg)

**Example 63.4.** Arc AB = 100°.

- The inscribed angle on it is 50°.
- If an inscribed angle is 35°, its arc is 70°.

**Example 63.5.** In a cyclic quadrilateral ABCD, ∠A = 85° and ∠B = 110°. Then ∠C = 180° − 85° = 95° and ∠D = 180° − 110° = 70°.

---

## 63.4 Chords

- **A radius (or diameter) perpendicular to a chord bisects the chord** (and its arc). Conversely, the perpendicular bisector of a chord passes through the center.
- **Congruent chords** have congruent arcs and lie the **same distance** from the center.

**Example 63.6.** A chord of length 24 in a circle of radius 13.

- The perpendicular from the center bisects the chord into 12 and 12.
- The distance d from the center satisfies d² + 12² = 13², so d² = 25 and **d = 5**.

**Intersecting Chords Theorem.** If chords AB and CD cross at P inside the circle, then **PA · PB = PC · PD**.

![Intersecting chords](assets/ch063-chords.svg)

**Why it works:** Draw AC and BD. Inscribed angles ∠CAB and ∠CDB intercept the same arc, so they are equal; ∠APC = ∠DPB (vertical). The triangles APC and DPB are similar (AA), so PA/PD = PC/PB, which gives PA·PB = PC·PD.

**Example 63.7.** PA = 4, PB = 6, PC = 3. Then 4·6 = 3·PD, so **PD = 8**.

---

## 63.5 Tangents

**Tangent ⟂ Radius.** A tangent line is perpendicular to the radius drawn to the point of tangency.

**Two Tangents Theorem.** Tangent segments drawn to a circle from the same outside point are equal.

![Tangent properties](assets/ch063-tangents.svg)

**Why it works:** Right triangles OAP and OBP share hypotenuse OP and have OA = OB = r. By the Pythagorean Theorem PA² = OP² − r² = PB².

**Example 63.8.** OP = 17, r = 8, PT is tangent at T. Triangle OTP is right at T: PT = √(17² − 8²) = √225 = **15**.

**Example 63.9.** Two tangents from P meet at ∠P = 50°. In quadrilateral PAOB the two angles at A and B are 90° each, so the central angle ∠AOB = 360° − 90° − 90° − 50° = **130°**.

**Tangent–Secant Theorem.** If tangent PT and secant PAB (A is the nearer point) are drawn from P, then **PT² = PA · PB**. Similarly two secants from P satisfy PA·PB = PC·PD (external part × whole secant).

**Example 63.10.** PT = 6, external part PA = 4. 36 = 4 · PB, so the whole secant PB = 9 and the chord AB = 5.

---

## 63.6 Angles Formed by Chords, Secants and Tangents

![Angle types](assets/ch063-angle-types.svg)

| Where the vertex is | Rule | Example |
|---|---|---|
| **Inside** (two chords) | ½ (sum of the two intercepted arcs) | arcs 70° and 50° → 60° |
| **Outside** (two secants, or secant + tangent, or two tangents) | ½ (far arc − near arc) | far 110°, near 40° → 35° |
| **On the circle** (tangent + chord) | ½ the intercepted arc | arc 140° → 70° |

**Example 63.11.** Two tangents from P meet the circle, cutting off a minor arc of 130° (near arc) and so a major arc of 230° (far arc).

- ∠P = ½(230 − 130) = **50°**.
- This agrees with Example 63.9.

---

## 63.7 Inscribed and Circumscribed Circles (G-C.A.3)

Every triangle has
- A **circumscribed circle** through all three vertices. Its center, the **circumcenter**, is where the **perpendicular bisectors** of the sides meet (it is equally distant from the three vertices).
- An **inscribed circle** tangent to all three sides. Its center, the **incenter**, is where the **angle bisectors** meet (equally distant from the three sides).

![Circumscribed and inscribed circle](assets/ch063-incircle.svg)

**Formulas.** Inradius r = Area ÷ s, where s is the semiperimeter (half the perimeter). For a right triangle, the circumcenter is the midpoint of the hypotenuse, so the circumradius is half the hypotenuse.

**Example 63.12.** A 6-8-10 right triangle: Area = 24, s = 12, so inradius = 24/12 = **2**; circumradius = 10/2 = **5**.

**Quadrilaterals.** An inscribed quadrilateral has supplementary opposite angles (43.3). A quadrilateral that has an inscribed circle satisfies **a + c = b + d** for its opposite sides, because tangent segments from each vertex are equal.

---

## 63.8 Chords and the Centre: Theorems with Proofs

Throughout, O is the centre. A chord *subtends* an angle at a point when the lines from that point to the chord's ends form the angle.

![Equal chords subtend equal angles](assets/ch063-equal-chords.svg)

**Theorem 1. Equal chords of a circle subtend equal angles at the centre.**
*Proof.* Let AB = CD. In △OAB and △OCD: OA = OC and OB = OD (radii) and AB = CD (given). So △OAB ≅ △OCD (SSS), and the corresponding angles ∠AOB = ∠COD. ∎

**Theorem 1′ (converse).** If two chords subtend equal angles at the centre, they are equal. *Proof.* OA = OC, OB = OD, and ∠AOB = ∠COD, so △OAB ≅ △OCD (SAS); hence AB = CD. ∎

![Perpendicular from the centre bisects a chord](assets/ch063-perp-bisects.svg)

**Theorem 2. The perpendicular from the centre to a chord bisects the chord.**
*Proof.* Let OM ⟂ AB with M on AB. In the right triangles OMA and OMB: ∠OMA = ∠OMB = 90°, hypotenuses OA = OB (radii), and OM is common. So △OMA ≅ △OMB (RHS) and AM = MB. ∎

**Theorem 2′ (converse).** The line from the centre to the midpoint of a chord is perpendicular to the chord. *Proof.* In △OAM and △OBM, OA = OB, AM = MB and OM is common, so they are congruent (SSS). Then ∠OMA = ∠OMB, and these two angles form a straight line, so each is 90°. ∎

**Theorem 3. Equal chords are equidistant from the centre, and chords equidistant from the centre are equal.**
*Proof.* If AB = CD, the perpendiculars OM and ON bisect them (Theorem 2), so AM = CN. In the right triangles OMA and ONC, OA = OC and AM = CN, so by RHS they are congruent and OM = ON. Conversely, if OM = ON then the same RHS argument gives AM = CN, and doubling gives AB = CD. ∎

**Example 63.13.** Chord AB = CD and ∠AOB = 70°. Find ∠COD and ∠OAB.

- By Theorem 1, ∠COD = **70°**.
- Triangle OAB is isosceles, so ∠OAB = (180° − 70°)/2 = **55°**.

**Example 63.14 (two parallel chords).** In a circle of radius 5 cm, two parallel chords have lengths 6 cm and 8 cm. Find the distance between them.
The distances from the centre are d₁ = √(5² − 3²) = 4 (for the 6 cm chord) and d₂ = √(5² − 4²) = 3 (for the 8 cm chord). If the chords lie on opposite sides of the centre the distance between them is 4 + 3 = **7 cm**; if on the same side it is 4 − 3 = **1 cm**. Both cases are possible, so give both.

**Example 63.15 (common chord).** Two circles of radii 13 cm and 15 cm intersect, and their common chord is 24 cm long. Find the distance between the centres.
The line of centres is the perpendicular bisector of the common chord, so each centre sees a half-chord of 12 cm. The distances from the centres to the chord are √(13² − 12²) = 5 and √(15² − 12²) = 9. If the centres are on opposite sides of the chord, the distance is 5 + 9 = **14 cm**; if on the same side it is 9 − 5 = **4 cm**.

**Example 63.16 (circle through three points).** Through three points A, B, C not on one line there is exactly one circle.

- *Reason:* the centre must lie on the perpendicular bisector of AB and of BC (Theorem 2′), and two non-parallel lines meet in exactly one point.
- Three *collinear* points lie on no circle, since the perpendicular bisectors would be parallel.

---

## 63.9 The Angle at the Centre and Angles in the Same Segment

**Theorem 4. The angle subtended by an arc at the centre is twice the angle it subtends at any point on the remaining part of the circle.**

![Angle at the centre and angles in the same segment](assets/ch063-same-segment.svg)

*Proof.* Let arc AB subtend ∠AOB at the centre and ∠APB at a point P of the circle on the major arc. Join PO and extend it to a point Q on the other side. We show ∠AOB = 2∠APB.
In △OAP, OA = OP, so ∠OAP = ∠OPA = x. The exterior angle ∠AOQ equals the sum of the opposite interior angles: ∠AOQ = x + x = 2x = 2∠OPA. In the same way, in △OBP with ∠OBP = ∠OPB = y, ∠BOQ = 2y = 2∠OPB.
Add: ∠AOB = ∠AOQ + ∠BOQ = 2(x + y) = 2∠APB. When P lies on the minor arc, the angle at the centre is the *reflex* angle AOB and the same argument works with the reflex angle; when PO lies outside ∠APB, subtract ∠AOQ and ∠BOQ instead of adding, and again get 2∠APB. ∎

**Theorem 5. Angles in the same segment of a circle are equal.**
*Proof.* If P and Q are on the same side of chord AB, each of ∠APB and ∠AQB is half of ∠AOB by Theorem 4, so ∠APB = ∠AQB. ∎

**Theorem 6 (angle in a semicircle).** If AB is a diameter then ∠AOB = 180° and the angle at P is **90°**. (Compare Practice problem 17.)

**Theorem 7 (converse of Theorem 5).** If a line segment AB subtends equal angles at two points P and Q on the same side of it, then A, B, P, Q lie on a circle (are *concyclic*). *Proof (indirect).* Draw the circle through A, B, P. If Q were not on it, the line AQ or BQ would cut the circle at another point Q′ on the same side, and by Theorem 5, ∠AQ′B = ∠APB = ∠AQB. But in △QQ′B one of ∠AQB, ∠AQ′B is an exterior angle and the other is an interior opposite angle, and an exterior angle is strictly larger. So they cannot be equal, and Q lies on the circle. ∎

**Example 63.17.** In the figure with chord AB, ∠AOB = 100°. Find ∠APB for P on the major arc, and ∠AQB for Q on the minor arc.
∠APB = ½(100°) = **50°**. For Q on the minor arc the arc AQB subtends the reflex angle 360° − 100° = 260°, so ∠AQB = ½(260°) = **130°**. Notice 50° + 130° = 180°: this is the cyclic quadrilateral property of the next section.

**Example 63.18.** A chord equals the radius. Find the angle it subtends at the centre and at a point of the major arc.
Chord, radius and radius form an equilateral triangle, so the angle at the centre is **60°** and the angle at the major arc is **30°**. On the minor arc it is 150°.

**Example 63.19.** In a circle with centre O, ∠OAB = 35° for chord AB. Find ∠ACB for C on the major arc.
△OAB is isosceles, so ∠OBA = 35° and ∠AOB = 180° − 70° = 110°. Then ∠ACB = ½(110°) = **55°**.

---

## 63.10 Cyclic Quadrilaterals and Their Converse

A quadrilateral whose four vertices lie on one circle is **cyclic**.

![Cyclic quadrilateral and its converse](assets/ch063-cyclic-converse.svg)

**Theorem 8. The opposite angles of a cyclic quadrilateral add to 180°.**
*Proof.* Let ABCD be cyclic with centre O. The arc BCD subtends a central angle (call it x) and the arc BAD subtends the rest of the full turn, 360° − x. By Theorem 4, ∠BAD = ½x and ∠BCD = ½(360° − x). So ∠BAD + ∠BCD = ½(360°) = 180°. The same argument gives ∠ABC + ∠ADC = 180°. ∎

**Corollary.** An exterior angle of a cyclic quadrilateral equals the interior opposite angle: ∠DCE = ∠DAB where BC is extended to E (because ∠DCE = 180° − ∠BCD = ∠DAB).

**Theorem 9 (converse). If the opposite angles of a quadrilateral are supplementary, it is cyclic.**
*Proof.* Let ∠A + ∠C = 180° in ABCD. Draw the circle through A, B, D and take any point X on its arc BD that is opposite to A. By Theorem 8, ∠BXD = 180° − ∠A = ∠C. So C and X lie on the same side of BD and see BD at equal angles; by Theorem 7, C lies on the circle through B, D, X, which is the circle already drawn. So ABCD is cyclic. ∎

**Example 63.20.** ABCD is cyclic, ∠BAC = 50° and ∠DBC = 70°. Find ∠BCD.
∠BDC = ∠BAC = 50° (same segment, both subtend BC). In △BCD: ∠BCD = 180° − 70° − 50° = **60°**.

**Example 63.21.** A cyclic quadrilateral has angles in the ratio 2 : 3 : 7 for A : B : C. Find all four angles.
∠A + ∠C = 180° ⇒ 2k + 7k = 180° ⇒ k = 20°. So A = 40°, B = 60°, C = 140°, and D = 180° − 60° = **120°**.

**Example 63.22.** Prove that a cyclic parallelogram is a rectangle.
In parallelogram ABCD, ∠A = ∠C (opposite angles equal). For a cyclic quadrilateral ∠A + ∠C = 180°. So 2∠A = 180°, ∠A = 90°, and a parallelogram with one right angle is a rectangle. ∎

**Example 63.23.** Prove that the bisectors of the angles of a parallelogram form a rectangle.
Let the bisectors of ∠A and ∠B of the parallelogram meet at P. ∠A + ∠B = 180° (co-interior angles), so ∠PAB + ∠PBA = 90°, and ∠APB = **90°**. Repeating at the other corners gives four right angles, so the figure is a rectangle. ∎

**Example 63.24 (isosceles trapezium).** Prove that a trapezium with equal non-parallel sides (AB ∥ DC, AD = BC) is cyclic.
In an isosceles trapezium ∠A = ∠B and ∠A + ∠D = 180° (co-interior angles, AB ∥ DC). Then ∠B + ∠D = ∠A + ∠D = 180°. By Theorem 9 the trapezium is cyclic. ∎

---

## 63.11 Tangents: Proofs

![Tangent is perpendicular to the radius](assets/ch063-tangent-min.svg)

**Theorem 10. A tangent at a point of a circle is perpendicular to the radius through that point.**
*Proof.* Let the tangent ℓ touch the circle at T, with centre O. Take any other point Q on ℓ. Because ℓ meets the circle only at T, Q lies **outside** the circle, so OQ > OT = r. Thus OT is the shortest distance from O to the line ℓ, and the shortest distance is the perpendicular. Therefore OT ⟂ ℓ. ∎

**Corollaries.** (i) At each point of a circle there is **one and only one** tangent. (ii) The perpendicular to a tangent at its point of contact passes through the centre. (iii) The tangents at the ends of a diameter are **parallel** (both are perpendicular to the diameter).

**Theorem 11. The lengths of the two tangents from an external point to a circle are equal.**
*Proof.* Let PA and PB touch the circle at A and B. OA ⟂ PA and OB ⟂ PB (Theorem 10). In the right triangles OAP and OBP, OA = OB (radii), OP is common. So △OAP ≅ △OBP (RHS), giving PA = PB. ∎

Further consequences: ∠APO = ∠BPO (OP bisects the angle between the tangents) and ∠AOP = ∠BOP; OP is the perpendicular bisector of the chord AB (the *chord of contact*).

**Example 63.25.** Two tangents PA and PB from P make ∠APB = 80°. Find ∠PAB and ∠OAB.
PA = PB, so △PAB is isosceles: ∠PAB = (180° − 80°)/2 = **50°**. Since ∠OAP = 90°, ∠OAB = 90° − 50° = **40°**. In general ∠OAB = ½∠APB. So ∠APB = 2∠OAB — a standard statement: *the angle between two tangents is twice the angle between the chord of contact and the radius.*

**Example 63.26.** From a point Q at distance 25 cm from the centre O, the tangent QT to a circle has length 24 cm. Find the radius.
△OTQ is right-angled at T: r² = 25² − 24² = 49, so **r = 7 cm**.

**Example 63.27.** A circle with centre O has radius 5 cm. A point P is 13 cm from O. Find the length of the chord of contact AB.
PA = √(13² − 5²) = 12. Area of △OAP = ½(5)(12) = 30. Also area of kite OAPB = 60 = ½·OP·AB, so AB = 120/13 ≈ **9.23 cm**.

**Example 63.28 (tangents to an incircle).** △ABC has AB = 12, BC = 8, CA = 10. Its incircle touches BC, CA, AB at D, E, F. Find AF, BD, CE.
Equal tangents: AF = AE = x, BF = BD = y, CD = CE = z. Then x + y = 12, y + z = 8, z + x = 10. Adding: x + y + z = 15 (= s). So x = 15 − 8 = **7**, y = 15 − 10 = **5**, z = 15 − 12 = **3**. (In general, the tangent length from a vertex equals s minus the opposite side.)

**Example 63.29.** Prove that a parallelogram circumscribed about a circle is a rhombus.
Let ABCD circumscribe a circle. By the next section AB + CD = BC + DA. In a parallelogram AB = CD and BC = DA, so 2AB = 2BC, AB = BC and all four sides are equal. ∎

**Example 63.30 (common tangents).** Two circles with centres 10 cm apart have radii 5 and 3. Find the length of (a) a direct common tangent, (b) a transverse (cross) common tangent.
Drop the radii to the contact points; the tangent segment is a side of a right triangle whose hypotenuse is the line of centres.
(a) Direct: legs are the tangent and (5 − 3) = 2. Tangent = √(10² − 2²) = √96 = 4√6 ≈ **9.80 cm**.
(b) Transverse: legs are the tangent and (5 + 3) = 8. Tangent = √(10² − 8²) = **6 cm**.

---

## 63.12 Quadrilaterals Circumscribed about a Circle

![Circumscribed quadrilateral](assets/ch063-circumscribed-quad.svg)

**Theorem 12. If a quadrilateral ABCD is circumscribed about a circle, then AB + CD = BC + DA.**
*Proof.* Let the circle touch AB, BC, CD, DA at P, Q, R, S. By Theorem 11 (equal tangents from a vertex): AP = AS = a, BP = BQ = b, CQ = CR = c, DR = DS = d. Then AB + CD = (a + b) + (c + d) and BC + DA = (b + c) + (d + a). Both equal a + b + c + d. ∎

**Example 63.31.** ABCD is circumscribed about a circle; AB = 9, BC = 8, CD = 6. Find DA.
9 + 6 = 8 + DA, so **DA = 7**.

**Example 63.32.** A circle is inscribed in a right triangle with legs 5 and 12 and hypotenuse 13. Find the radius by tangent lengths.
The radius and the two tangent segments from the right-angle vertex form a square of side r. The tangent lengths from the acute vertices are 5 − r and 12 − r, and they add to the hypotenuse: (5 − r) + (12 − r) = 13 ⇒ **r = 2**. It agrees with r = Area/s = 30/15 = 2.

**Example 63.33.** A quadrilateral ABCD is drawn about a circle. Prove that the angles subtended at the centre by opposite sides are supplementary: ∠AOB + ∠COD = 180°.
OA, OB, OC, OD bisect the angles at the vertices (Theorem 11 consequence). Write the half-angles ∠OAB = ∠OAD = α, ∠OBA = ∠OBC = β, ∠OCB = ∠OCD = γ, ∠ODC = ∠ODA = δ, where 2(α + β + γ + δ) = 360°, so α + β + γ + δ = 180°. Then ∠AOB = 180° − α − β and ∠COD = 180° − γ − δ, so ∠AOB + ∠COD = 360° − 180° = **180°**. ∎

---

## Common Mistakes
- **Using the whole circle's formula for an arc.** Always multiply by the fraction θ/360.
- **Forgetting the ½.** An inscribed angle is *half* its arc; the central angle equals its arc.
- **Mixing "near" and "far" arcs** for an outside angle: subtract near from far, then halve.
- **Applying PA·PB = PC·PD to a tangent** without squaring: a tangent segment is used as PT², not PT.
- **Thinking a tangent is a chord** or that the tangent passes through the center. It is perpendicular to the radius.
- **Assuming only one position for parallel chords:** two parallel chords can be on the same side or opposite sides of the centre; give both distances.
- **Using Theorem 4 for a point on the wrong arc:** a point on the minor arc sees a *reflex* central angle, so the angle at the circumference is greater than 90° in that case.
- **Assuming any quadrilateral is cyclic:** check ∠A + ∠C = 180° first.
- **Calculator in the wrong mode:** use radians only when θ is in radians.

---

## Practice Sets

### Level A — Skills
1. A circle has radius 7. Find the circumference and area (exact and to 2 decimals).
2. A central angle measures 150°. Find the measure of its arc and of an inscribed angle on that arc.
3. An inscribed angle measures 42°. What is its intercepted arc?
4. A circle has radius 12. For a 60° central angle find the arc length and sector area.
5. Convert 135° to radians and 5π/6 to degrees.
6. A chord of length 16 is in a circle of radius 10. How far is the chord from the center?
7. A tangent is drawn from a point 13 units from the center of a circle of radius 5. Find the tangent length.
8. Two chords intersect inside a circle. One is split into 6 and 4, the other into 3 and x. Find x.
9. A cyclic quadrilateral has ∠A = 78° and ∠B = 104°. Find ∠C and ∠D.
10. Two chords intersect so that the intercepted arcs of the angle are 80° and 120°. Find the angle.

### Level B — Applications
11. A pizza of diameter 16 in is cut into 8 equal slices. Find the crust length and the area of one slice.
12. A wheel of radius 0.35 m makes 5 complete turns. How far does it roll?
13. A minute hand 6 in long moves for 20 minutes. What area does it sweep?
14. Tangents PA and PB meet at P with ∠APB = 64°. Find ∠OAB (O is the center).
15. From P a tangent PT and a secant are drawn. The secant's external part is 5 and its internal chord is 7. Find PT.
16. Two secants from P cut off a far arc of 130° and a near arc of 40°. Find ∠P.

### Level C — Challenge
17. Prove that an angle inscribed in a semicircle is a right angle (use isosceles triangles).
18. A right triangle has legs 5 and 12. Find its inradius and circumradius.
19. Two concentric circles have radii 10 and 6. A chord of the large circle is tangent to the small one. Find its length.
20. A sector has arc length 5π and area 20π. Find the radius and the central angle (in radians and degrees).

### Level A+ — Extension
21. Chords AB and CD of a circle are equal and ∠AOB = 84°. Find ∠COD and prove your answer.
22. A chord of length 30 cm is 8 cm from the centre of a circle. Find the radius.
23. In a circle of radius 17 cm, a chord is 16 cm long. Find its distance from the centre.
24. The angle subtended by an arc at the centre is 130°. Find the angle it subtends at a point on the major arc.
25. ABCD is a cyclic quadrilateral with ∠ABC = 69° and ∠ACB = 31°. Find ∠BDC.
26. In a cyclic quadrilateral ABCD, ∠A = 3x and ∠C = 5x + 20°. Find x and ∠A.
27. PA and PB are tangents from P to a circle with centre O. If ∠AOB = 110°, find ∠APB.
28. A tangent PQ at Q meets the line OP at P where OP = 12 cm and the radius is 5 cm. Find PQ.
29. Two concentric circles have radii 13 cm and 5 cm. Find the length of the chord of the larger circle that touches the smaller.
30. A circle touches the sides AB, BC, CA of △ABC at P, Q, R. If AB = 10, BC = 12, CA = 8, find AP, BQ and CR.

### Level B+ — Proofs and Applications
31. Prove that equal chords of a circle are equidistant from the centre.
32. Prove that if two circles intersect at two points, the line through their centres is the perpendicular bisector of the common chord.
33. Two parallel chords of lengths 16 cm and 30 cm are in a circle of radius 17 cm. Find the distance between them (both cases).
34. Prove that the angle in a semicircle is a right angle using Theorem 4.
35. Prove that the quadrilateral ABCD is cyclic if ∠ABD = ∠ACD (both on the same side of AD).
36. Prove that the tangents drawn at the ends of a diameter of a circle are parallel.
37. A quadrilateral ABCD is circumscribed about a circle with AB = 6 cm, BC = 7 cm, CD = 4 cm. Find AD.
38. Prove that the perpendicular at the point of contact of a tangent passes through the centre.
39. ABCD is a rhombus and a circle touches all its sides; show that the circle's centre is the intersection of the diagonals.
40. From an external point P tangents PA and PB are drawn. Prove that ∠APB + ∠AOB = 180°.

### Level C+ — HOTS
41. Prove that a cyclic trapezium is isosceles.
42. In the figure with two intersecting chords AB and CD meeting at E inside the circle, prove that △AED ~ △CEB and hence AE·EB = CE·ED.
43. Two circles of radii 8 and 3 have centres 13 apart. Find the lengths of a direct and a transverse common tangent.
44. Prove that of all the chords through a given point inside a circle, the shortest is the one perpendicular to the diameter through that point.
45. Prove that the bisector of the angle between two tangents from P passes through the centre O.

---

## Chapter Summary
- All circles are similar; π = C/d is the same for all circles.
- Arc length = (θ/360)·2πr; sector area = (θ/360)·πr²; with radians, s = rθ and A = ½r²θ; 180° = π rad.
- Central angle = arc; inscribed angle = ½ arc; angle in a semicircle = 90°; cyclic quadrilateral opposite angles add to 180°.
- Radius ⟂ chord bisects it; chords: PA·PB = PC·PD; tangent ⟂ radius; equal tangents; PT² = PA·PB.
- Angle inside = ½(sum of arcs); angle outside = ½(far − near); tangent–chord angle = ½ arc.
- Circumcenter = perpendicular bisectors; incenter = angle bisectors; inradius = Area/s.
- Chord theorems: equal chords ↔ equal central angles ↔ equal distances from the centre; the perpendicular from the centre bisects a chord; angle at the centre = 2 × angle at the circumference; angles in the same segment are equal; opposite angles of a cyclic quadrilateral add to 180° and the converse holds.
- Tangent theorems: tangent ⟂ radius; tangents from an external point are equal and subtend equal angles at the centre; AB + CD = BC + DA for a circumscribed quadrilateral; tangent length from a vertex of a triangle = s − (opposite side).

---

## Answer Key
1. C = 14π ≈ 43.98; A = 49π ≈ 153.94.
2. Arc 150°; inscribed angle 75°.
3. 84°.
4. Arc = (1/6)(24π) = 4π ≈ 12.57; sector = (1/6)(144π) = 24π ≈ 75.40.
5. 135° = 3π/4; 5π/6 = 150°.
6. Half chord 8; d = √(100 − 64) = 6.
7. √(169 − 25) = 12.
8. 6·4 = 3x → x = 8.
9. ∠C = 102°, ∠D = 76°.
10. ½(80 + 120) = 100°.
11. Crust = 2π(8)/8 = 2π ≈ 6.28 in; slice area = 64π/8 = 8π ≈ 25.13 in².
12. 5 · 2π(0.35) = 3.5π ≈ 10.99 m.
13. 20 min = 120° = 1/3 turn; area = (1/3)(36π) = 12π ≈ 37.70 in².
14. Triangle PAB is isosceles: ∠PAB = (180 − 64)/2 = 58°; ∠OAP = 90°, so ∠OAB = 90 − 58 = 32°.
15. PT² = 5 · 12 = 60, PT = √60 = 2√15 ≈ 7.75.
16. ½(130 − 40) = 45°.
17. Let AB be a diameter and C on the circle, O the center.
   - OA = OB = OC, so triangles OAC and OBC are isosceles with base angles α (at A and C) and β (at B and C).
   - The angles of triangle ABC sum to α + β + (α + β) = 180°, so α + β = 90°, and ∠C = α + β = 90°.
18. Hypotenuse 13, area 30, s = 15, inradius = 30/15 = 2; circumradius = 13/2 = 6.5.
19. Half-chord = √(10² − 6²) = 8, so chord = 16.
20. A = ½rs → 20π = ½r(5π) → r = 8. θ = s/r = 5π/8 rad = 112.5°.
21. Equal chords subtend equal angles: ∠COD = 84°. Proof: OA = OC, OB = OD, AB = CD ⇒ △OAB ≅ △OCD (SSS) ⇒ ∠AOB = ∠COD.
22. Half-chord 15, d = 8: r = √(225 + 64) = 17 cm.
23. Half-chord 8: d = √(289 − 64) = 15 cm.
24. 65°.
25. ∠BAC = 180° − 69° − 31° = 80°; ∠BDC = ∠BAC = 80° (same segment).
26. 3x + 5x + 20° = 180° ⇒ x = 20°; ∠A = 60° (and ∠C = 120°).
27. ∠APB = 180° − 110° = 70°.
28. PQ = √(12² − 5²) = √119 ≈ 10.91 cm.
29. Half-chord √(13² − 5²) = 12, so the chord = 24 cm.
30. s = 15: AP = s − BC = 3, BQ = s − CA = 7, CR = s − AB = 5.
31. See Theorem 3: perpendiculars bisect equal chords, so the right triangles OMA, ONC are congruent (RHS) and OM = ON.
32. The two centres are both equidistant from the chord's ends (OA = OB, O′A = O′B), so both lie on the perpendicular bisector of the chord; thus the line OO′ is that bisector.
33. Distances √(289 − 64) = 15 and √(289 − 225) = 8. Opposite sides: 23 cm; same side: 7 cm.
34. AB a diameter ⇒ central angle ∠AOB = 180° (a straight angle); by Theorem 4 the angle at C is half: 90°.
35. ∠ABD = ∠ACD with B, C on the same side of AD; by Theorem 7 (converse of same segment), A, B, C, D are concyclic.
36. Each tangent is perpendicular to the diameter (Theorem 10), so the tangents are parallel (co-interior angles 90° + 90° = 180°, or equal corresponding angles).
37. 6 + 4 = 7 + AD ⇒ AD = 3 cm.
38. Let the tangent touch at T.
   - If the perpendicular at T did not pass through O, then OT would not be perpendicular to the tangent, contradicting Theorem 10.
   - (Equivalently, the line through T perpendicular to the tangent is the line TO, since the radius OT is also perpendicular there and perpendiculars at a point are unique.)
39. A circle touching all four sides of a rhombus has its centre equidistant from all sides, so it lies on the bisectors of all angles; the diagonals of a rhombus bisect its angles and meet at the centre point O′, so the centre is the intersection of the diagonals.
40. In kite PAOB, ∠PAO = ∠PBO = 90°, so ∠APB + ∠AOB = 360° − 180° = 180°.
41. Let ABCD be a cyclic trapezium, AB ∥ DC.
   - Then ∠A + ∠D = 180° (co-interior) and ∠A + ∠C = 180° (cyclic).
   - So ∠D = ∠C; the base angles are equal, hence AD = BC (equal angles ⇒ equal chords), i.e. isosceles.
42. ∠DAB = ∠DCB (same segment, both on chord DB), and ∠AED = ∠CEB (vertical). So △AED ~ △CEB (AA), giving AE/CE = ED/EB ⇒ AE·EB = CE·ED.
43. Direct: √(13² − (8 − 3)²) = √(169 − 25) = 12. Transverse: √(13² − (8 + 3)²) = √(169 − 121) = √48 = 4√3 ≈ 6.93.
44. Chord through P at distance d from O: half-chord = √(r² − d²), where d is the distance from O to the chord. d ≤ OP, with d = OP exactly when the chord ⟂ OP. The shortest chord corresponds to the largest d, i.e. the chord perpendicular to OP.
45. In the right triangles OAP, OBP (RHS) ∠APO = ∠BPO, so PO is the bisector of ∠APB.
