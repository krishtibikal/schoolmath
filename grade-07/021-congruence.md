# Chapter 21 — Congruence of Triangles
*Grade 7*

## Learning Goals
By the end of this chapter you will be able to:
- Explain **congruent figures** as figures that match exactly when one is slid, flipped or turned onto the other.
- Write a congruence statement such as △ABC ≅ △PQR with the vertices in **matching order**, and list all corresponding parts.
- Use the four criteria **SSS, SAS, ASA (and AAS), RHS** to decide whether two triangles are congruent.
- Explain why **AAA** and **SSA** are *not* congruence criteria.
- Use **CPCTC** (corresponding parts of congruent triangles are congruent) to prove that segments or angles are equal.
- Write short two-column proofs and apply congruence to real problems (river width, rigid frames, ladders).

## Vocabulary
**congruent (≅)**, **superposition**, **correspondence**, **corresponding parts**, **included angle**, **included side**, **hypotenuse**, **leg**, **SSS**, **SAS**, **ASA**, **AAS**, **RHS**, **CPCTC**, **vertical angles**, **alternate angles**, **proof**, **given**, **to prove**.

---

## 21.1 Congruent Figures
Two figures are **congruent** if they have exactly the same **shape and size**. If you cut one out, you can place it on the other and it fits perfectly. This is called **superposition**. You may slide it (translate), flip it over (reflect) or turn it (rotate); none of these changes lengths or angles. (In Grade 8 these are called *rigid motions*.)

**Examples.**
- Two coins of the same denomination are congruent.
- Two sheets of the same paper size are congruent.
- Two circles are congruent exactly when their radii are equal.
- Two squares are congruent exactly when their sides are equal.
- A rectangle 6 × 4 and a rectangle 8 × 3 have the same area (24), but they are **not congruent**: same area does not mean congruent.
- A photo and its enlargement have the same shape but not the same size, so they are **similar**, not congruent.

**Example 21.1.** Which pairs are always congruent? (a) Two line segments of length 7 cm. (b) Two squares of perimeter 20 cm. (c) Two triangles with perimeter 12 cm. (d) Two circles of diameter 10 cm.
(a) Yes. (b) Yes, each side is 5 cm. (c) **No**: 3-4-5 and 4-4-4 both have perimeter 12. (d) Yes.

---

## 21.2 Congruent Triangles and Corresponding Parts
Two triangles are **congruent** when all three pairs of corresponding sides *and* all three pairs of corresponding angles are equal.

![Congruent triangles with matching marks](assets/ch021-congruent.svg)

We write **△ABC ≅ △PQR**. The order of the letters tells which vertices correspond: A↔P, B↔Q, C↔R. So

- sides: AB = PQ, BC = QR, CA = RP;
- angles: ∠A = ∠P, ∠B = ∠Q, ∠C = ∠R.

Tick marks (| || |||) show equal sides and arcs show equal angles. Equal parts lie opposite one another: the side opposite the single-arc angle matches the side opposite the single-arc angle.

**Example 21.2.** If △DEF ≅ △XYZ, then DE = XY, EF = YZ, FD = ZX, ∠D = ∠X, ∠E = ∠Y, ∠F = ∠Z. Writing △DEF ≅ △YXZ would mean something different (D↔Y, E↔X), so always keep the order.

**Example 21.3 — Finding missing parts.** △ABC ≅ △FED with AB = 6 cm, ∠B = 70°, ∠C = 50°.

- Matching: A↔F, B↔E, C↔D
- Corresponding parts: FE = AB = 6 cm, ∠E = ∠B = 70°, ∠D = ∠C = 50°
- Since the angles of △FED add to 180°, ∠F = 180° − 70° − 50° = **60°**, so ∠A = 60° as well

**Example 21.4 — Perimeter.** If △ABC ≅ △DEF, AB = 8, BC = 10 and the perimeter of △ABC is 30, then CA = 30 − 8 − 10 = 12, so DF = **12**, EF = **10**, DE = **8**. Congruent triangles have equal perimeters and equal areas.

### Why not check all six parts?
Do we really need to compare all six pairs? No! Just as three well-chosen facts fix a triangle when you construct it (Chapter 22), three well-chosen matching parts are enough to prove congruence. The four criteria below are exactly the choices that work.

---

## 21.3 Criterion 1: SSS (Side–Side–Side)
> **SSS.** If three sides of one triangle are equal to the three sides of another triangle, the triangles are congruent.

![SSS](assets/ch021-sss.svg)

Why it works: a triangle with three given side lengths can be built in only one way (up to flipping or turning), as you saw when constructing triangles in Chapter 22.

**Example 21.5.** △ABC has AB = 5, BC = 6, CA = 7.

- △PQR has PQ = 5, QR = 6, RP = 7
- All three sides match, so **△ABC ≅ △PQR (SSS)**, and therefore ∠A = ∠P, ∠B = ∠Q, ∠C = ∠R

**Why triangles are rigid.** A frame with three bars cannot change shape because by SSS its shape is fixed by its side lengths. A four-bar frame (a quadrilateral) can lean over. That is why bridges, roof trusses and bicycle frames use triangles.

---

## 21.4 Criterion 2: SAS (Side–Angle–Side)
> **SAS.** If two sides and the **included angle** (the angle *between* them) of one triangle equal two sides and the included angle of another, the triangles are congruent.

![SAS](assets/ch021-sas.svg)

In the figure, AB = PQ, AC = PR and the angle between them, ∠A = ∠P. The angle must sit **between** the two equal sides.

**Example 21.6.** △ABC: AB = 4, ∠B = 75°, BC = 6.

- △DEF: DE = 4, ∠E = 75°, EF = 6
- The angle B is between AB and BC; the angle E is between DE and EF
- Conclusion: **△ABC ≅ △DEF (SAS)**, and AC = DF ≈ 6.29 (by construction or measurement)

**Example 21.7 — Spot the included angle.** In △ABC and △PQR, AB = PQ, BC = QR and ∠A = ∠P. Is this SAS?

- The equal angle ∠A is **not** between AB and BC (the angle between them is ∠B)
- Conclusion: SAS does not apply; this is the SSA case (§77.7)

---

## 21.5 Criterion 3: ASA and AAS (Angle–Side–Angle)
> **ASA.** If two angles and the **included side** (the side between them) of one triangle equal two angles and the included side of another, the triangles are congruent.

![ASA](assets/ch021-asa.svg)

**Example 21.8.** △ABC: ∠A = 60°, AB = 5, ∠B = 45°.

- △PQR: ∠P = 60°, PQ = 5, ∠Q = 45°
- The side AB lies between ∠A and ∠B, and PQ between ∠P and ∠Q, so **△ABC ≅ △PQR (ASA)**
- Remaining parts: ∠C = ∠R = 75°, and AC = PR ≈ 3.66, BC = QR ≈ 4.48

### AAS: a consequence of ASA
If two angles and a **non-included** side are equal, the triangles are still congruent. Because the angles of a triangle sum to 180°, the third angles must also be equal, and the situation becomes ASA.

**Example 21.9.** △ABC and △DEF have ∠A = ∠D, ∠B = ∠E and AC = DF.

- The side AC is opposite ∠B, and DF is opposite ∠E, so this is **AAS**
- Third angles: ∠C = 180° − ∠A − ∠B = ∠F
- Now the side AC lies between ∠A and ∠C, and DF between ∠D and ∠F, so ASA gives △ABC ≅ △DEF

---

## 21.6 Criterion 4: RHS (Right angle–Hypotenuse–Side)
> **RHS.** If two **right-angled** triangles have equal hypotenuses and one pair of equal legs, they are congruent.

![RHS](assets/ch021-rhs.svg)

The **hypotenuse** is the side opposite the right angle (the longest side). This criterion works only for right triangles. It is SSA, but with the extra information that the angle is 90° (and the equal side is opposite it), which removes the ambiguity.

**Example 21.10.** Two right triangles have hypotenuse 13 cm and one leg 5 cm.

- By RHS they are congruent
- By the Pythagorean theorem both other legs are √(13² − 5²) = √144 = **12 cm**, which confirms that they match

**Example 21.11 — Ladders.** Two ladders of the same length 10 m lean against a vertical wall and reach the same height 8 m.

- The wall is perpendicular to the ground, so each ladder forms a right triangle with hypotenuse 10 and a leg 8
- By RHS the triangles are congruent, so both ladders stand **6 m** from the wall

---

## 21.7 What Does *Not* Work
### AAA is not enough
![AAA fails](assets/ch021-aaa-fails.svg)

Two triangles can have all three angles equal and still be different sizes. A small and a large equilateral triangle both have angles 60°, 60°, 60°. AAA gives **similar** triangles (same shape), not congruent ones (Grade 8).

### SSA is not enough
![SSA fails](assets/ch021-ssa-fails.svg)

Suppose ∠A = 30°, AC = 6 and CB = 4. The side CB = 4 is *not* between the angle and the other known side, so it can swing like a gate and meet the ray from A in two places. By the cosine rule (or by construction) AB can be about **7.84** or about **2.55**. Both triangles satisfy the given data but they are **not congruent**.

| Matching parts | Valid? | Reason |
|---|---|---|
| SSS | ✓ | shape fixed by three sides |
| SAS (angle between) | ✓ | |
| ASA / AAS | ✓ | third angle follows from 180° |
| RHS | ✓ | right-angle special case of SSA |
| AAA | ✗ | same shape, different size |
| SSA (non-right) | ✗ | two triangles possible |

**Example 21.12 — Which criterion?**
(a) AB = PQ, BC = QR, CA = RP → **SSS**.
(b) AB = PQ, ∠B = ∠Q, BC = QR → **SAS** (∠B is between AB and BC).
(c) ∠A = ∠P, AB = PQ, ∠B = ∠Q → **ASA** (AB is between ∠A and ∠B).
(d) ∠A = ∠P, ∠B = ∠Q, BC = QR → **AAS**.
(e) ∠B = ∠Q = 90°, AC = PR, BC = QR → **RHS**.
(f) ∠A = ∠P, ∠B = ∠Q, ∠C = ∠R → **not enough** (AAA).
(g) AB = PQ, BC = QR, ∠A = ∠P (not between) → **not enough** (SSA).

---

## 21.8 CPCTC: Corresponding Parts of Congruent Triangles
Once two triangles are known to be congruent, **every** pair of corresponding parts is equal. This is **CPCTC**. It is the key tool for proofs: prove triangles congruent using three parts, then conclude about a *fourth* part.

![Crossing segments](assets/ch021-cpctc.svg)

**Example 21.13 — Crossing segments.** Segments AB and CD cross at O, with O the midpoint of both: AO = BO and CO = DO. Prove AC = BD.

| Statement | Reason |
|---|---|
| 1. AO = BO | Given |
| 2. CO = DO | Given |
| 3. ∠AOC = ∠BOD | Vertical angles |
| 4. △AOC ≅ △BOD | SAS (1, 3, 2) |
| 5. AC = BD | CPCTC |
| 6. ∠ACO = ∠BDO | CPCTC |

Because ∠ACO = ∠BDO are alternate angles for lines AC and BD cut by CD, **AC ∥ BD** as well.

### A template for proofs
1. Draw and mark the figure with the **given** information.
2. State what you must **prove**.
3. Pick two triangles that contain the parts you need.
4. List three pairs of equal parts, each with a reason (*given*, *common side*, *vertical angles*, *alternate angles*, *definition of midpoint/bisector*, *perpendicular*).
5. Name the criterion (SSS, SAS, ASA, AAS, RHS) and write the congruence with matching order.
6. Conclude with CPCTC.

---

## 21.9 Applications and Proofs
### Isosceles triangle
![Isosceles triangle](assets/ch021-isosceles.svg)

**Example 21.14 — Base angles are equal.** In △ABC, AB = AC. Let D be the midpoint of BC. Prove ∠B = ∠C.
In △ABD and △ACD: AB = AC (given), BD = CD (D is the midpoint), AD = AD (common). So △ABD ≅ △ACD (SSS), and ∠B = ∠C by CPCTC. ∎
Also, ∠ADB = ∠ADC by CPCTC, and they add to 180° along a straight line, so each is **90°**: the median to the base is also the altitude (and, since ∠BAD = ∠CAD, the angle bisector).

**Example 21.15 — The converse.** If ∠B = ∠C in △ABC, then AB = AC.

- Draw AD ⟂ BC
- In △ABD and △ACD: ∠B = ∠C (given), ∠ADB = ∠ADC = 90° and AD is common
- Conclude: △ABD ≅ △ACD (AAS), so AB = AC. ∎
- A triangle with two equal angles is isosceles

**Example 21.16 — Equilateral.** If all three sides are equal, then every pair of sides is equal, so by Example 21.14 all three angles are equal: each is 180° ÷ 3 = **60°**.

### Parallelograms
![Parallelogram and its diagonal](assets/ch021-parallelogram.svg)

**Example 21.17 — A diagonal cuts a parallelogram into two congruent triangles.** Let ABCD be a parallelogram (AB ∥ DC and AD ∥ BC) with diagonal AC.
- ∠BAC = ∠DCA (alternate angles, AB ∥ DC).
- ∠BCA = ∠DAC (alternate angles, AD ∥ BC).
- AC = CA (common side).

So △ABC ≅ △CDA (ASA). By CPCTC, **AB = CD and BC = DA**: the opposite sides of a parallelogram are equal, and its opposite angles are equal too (∠B = ∠D). ∎

**Example 21.18 — The converse.** If a quadrilateral ABCD has AB = DC and BC = AD, then by SSS △ABC ≅ △CDA.

- Therefore ∠BAC = ∠DCA, which are alternate angles, so AB ∥ DC; similarly AD ∥ BC
- The quadrilateral is a **parallelogram**

**Example 21.19 — Diagonals bisect each other.** In parallelogram ABCD the diagonals meet at O.

- In △AOB and △COD: AB = CD (opposite sides), ∠OAB = ∠OCD and ∠OBA = ∠ODC (alternate angles)
- Conclude: △AOB ≅ △COD (ASA), giving **AO = CO and BO = DO**. ∎

### Perpendicular bisector and angle bisector
**Example 21.20.** *Every point on the perpendicular bisector of AB is equally far from A and B.* Let M be the midpoint of AB, and P a point on the perpendicular bisector. In △PMA and △PMB: AM = BM, ∠PMA = ∠PMB = 90°, PM is common. SAS gives △PMA ≅ △PMB, so **PA = PB**. ∎

**Example 21.21.** *Every point on the bisector of ∠AOB is equally far from the two arms.* Let P be on the bisector; PM ⟂ OA and PN ⟂ OB.

- In △POM and △PON: ∠POM = ∠PON (bisector), ∠PMO = ∠PNO = 90°, OP is common
- AAS gives △POM ≅ △PON, so **PM = PN**. ∎
- (This is why the compass-and-straightedge constructions of Chapter 22 work.)

### Altitudes
**Example 21.22.** In △ABC the altitudes BE (to AC) and CF (to AB) are equal. Prove AB = AC. In the right triangles BEC and CFB: ∠BEC = ∠CFB = 90°, hypotenuse BC is common, and BE = CF. By RHS, △BEC ≅ △CFB, so ∠BCE = ∠CBF, i.e., ∠C = ∠B. By Example 21.15, **AB = AC**. ∎

### Real-world measurement
**Example 21.23 — Width of a river.** To find the width AT of a river (T is a tree on the far bank), stand at A directly opposite T, walk along the bank to B, then the same distance on to C so AB = BC. At C turn 90° and walk away from the river until you see the tree in line with B; call that spot D.

In △ABT and △CBD: ∠A = ∠C = 90°, AB = CB, ∠ABT = ∠CBD (vertical angles). ASA gives △ABT ≅ △CBD, so **AT = CD**. Measuring CD on dry land gives the river width. If AB = BC = 20 m and CD = 35 m, the river is **35 m** wide.

**Example 21.24 — Kite.** In kite ABCD, AB = AD and CB = CD.

- Diagonal AC is common to △ABC and △ADC, so △ABC ≅ △ADC (SSS) and ∠B = ∠D
- Also ∠BAC = ∠DAC, so the diagonal AC bisects ∠A (and ∠C)

---

## Common Mistakes
1. Writing the vertices in a different order (△ABC ≅ △QRP is not the same statement as △ABC ≅ △PQR).
2. Using SAS when the equal angle is *not* between the two equal sides (that is SSA).
3. Claiming AAA proves congruence; it only proves same shape.
4. Using RHS for a triangle that is not right-angled, or comparing a leg with a hypotenuse.
5. Using CPCTC *before* proving the triangles congruent.
6. Giving "it looks equal" as a reason. Every equality in a proof needs a reason: given, common side, vertical angles, alternate angles, midpoint, perpendicular, etc.
7. Forgetting that a shared side or vertical angles are usable "free" parts.
8. Thinking equal area or equal perimeter means congruent.

---

## Practice Sets

### Level A — Skills
1. Which are always congruent? (a) two circles of radius 5 cm (b) two squares of perimeter 20 cm (c) two rectangles of area 24 cm² (d) two equilateral triangles of side 4 cm.
2. △ABC ≅ △QRP. List all corresponding sides and angles.
3. △DEF ≅ △XYZ with DE = 5, EF = 7, ∠D = 40°, ∠E = 65°. Find XY, YZ, ∠X, ∠Y and ∠Z.
4. Name the criterion (SSS, SAS, ASA, AAS, RHS, or "not enough"): (a) AB = PQ, BC = QR, CA = RP; (b) AB = PQ, ∠B = ∠Q, BC = QR; (c) ∠A = ∠P, AB = PQ, ∠B = ∠Q; (d) ∠B = ∠Q = 90°, AC = PR, BC = QR; (e) ∠A = ∠P, ∠B = ∠Q, ∠C = ∠R; (f) AB = PQ, AC = PR, ∠B = ∠Q.
5. Triangle 1 has sides 3, 4, 5 and triangle 2 has sides 5, 3, 4. Are they congruent? Write the correspondence.
6. Sides AB = 3 and AC = 5 of △ABC equal sides DE = 3 and DF = 5 of △DEF. Which angles must be equal for SAS?
7. △ABC and △DEF: ∠A = ∠D = 45°, ∠B = ∠E = 60°, AB = DE = 8. Are they congruent? Which criterion? Find ∠C and ∠F.
8. Two right triangles have hypotenuse 13 and a leg 5. Show they are congruent and find the third side.
9. If △ABC ≅ △DEF, AB = 8, BC = 10 and the perimeter of △ABC is 30, find DE, EF, DF.
10. Why can't SSA prove two triangles congruent? Give a short reason or sketch.

### Level B — Applications and Proofs
11. AB and CD intersect at O with AO = BO and CO = DO. Prove AC = BD and AC ∥ BD.
12. In △ABC, AB = AC and D is the midpoint of BC. Prove ∠B = ∠C and AD ⟂ BC.
13. In quadrilateral ABCD, AB ∥ DC and AB = DC. Prove AD = BC (and that ABCD is a parallelogram).
14. Prove that a point P on the perpendicular bisector of segment AB satisfies PA = PB.
15. Prove that a point P on the bisector of ∠AOB is equally far from OA and OB.
16. A river-width problem: AB = BC = 20 m (A is opposite the tree T, with ∠A = 90°) and CD = 35 m. Explain why the river is 35 m wide.
17. Two ladders each 10 m long reach a height of 8 m up a vertical wall. How far is each foot from the wall, and why are the two triangles congruent?
18. If △ABC ≅ △PQR and ∠A = 40°, ∠B = 60°, what are the angles of △PQR?
19. Can you build two different triangles with AB = 6, BC = 4 and ∠A = 30°? Explain.
20. In kite ABCD (AB = AD, CB = CD), show that ∠B = ∠D.
21. Prove that the diagonals of a parallelogram bisect each other.
22. In a parallelogram ABCD, prove ∠B = ∠D.

### Level C — Challenge / HOTS
23. In △ABC, the altitudes BE and CF are equal. Prove AB = AC.
24. In △ABC with AB = AC, points D on AB and E on AC satisfy AD = AE. Prove BE = CD.
25. ABCD is a square. Points E on AB and F on BC have AE = BF. Prove DE = AF.
26. Prove: if two angles of a triangle are equal then the sides opposite them are equal.
27. Explain why a triangular frame is rigid while a four-bar frame is not.
28. △ABC and △PQR have AB = PQ, ∠A = ∠P and ∠C = ∠R. Prove △ABC ≅ △PQR.
29. M is the midpoint of BC. BD and CE are perpendicular to a line through A and M (D and E on the line). Prove BD = CE.
30. In isosceles △ABC (AB = AC), the bisector of ∠A meets BC at D. Prove that D is the midpoint of BC and AD ⟂ BC.

---

## Chapter Summary
- **Congruent** figures have exactly the same shape and size; they fit on each other by sliding, flipping or turning.
- Write △ABC ≅ △PQR with the vertices in corresponding order.
- Criteria: **SSS**, **SAS** (angle between the sides), **ASA / AAS**, **RHS** (right triangles only).
- **AAA** (same shape) and **SSA** (two triangles possible) are *not* criteria.
- **CPCTC**: after proving triangles congruent, every pair of corresponding parts is equal.
- Congruence proves base angles of an isosceles triangle equal, a parallelogram's opposite sides and diagonals' bisecting, points on bisectors equidistant, and solves real measuring problems.
- Triangles are rigid because of SSS.

---

## Answer Key
1. (a), (b), (d). Rectangles of equal area need not match (6 × 4 vs 8 × 3).
2. Q↔A, R↔B, P↔C: AB = QR, BC = RP, CA = PQ; ∠A = ∠Q, ∠B = ∠R, ∠C = ∠P.
3. D↔X, E↔Y, F↔Z. XY = DE = 5, YZ = EF = 7, ∠X = 40°, ∠Y = 65°, ∠Z = 180° − 105° = 75°.
4. (a) SSS (b) SAS (c) ASA (d) RHS (e) not enough (AAA) (f) not enough (SSA, ∠B is not between AB and AC).
5. Yes (SSS). Sides 3↔3, 4↔4, 5↔5: if triangle 1 is △ABC with AB = 3, BC = 4, CA = 5, then triangle 2 = △PQR with PQ = 3, QR = 4, RP = 5.
6. ∠A = ∠D (the angle between the two equal sides).
7. Yes: ASA (AB is between ∠A and ∠B; DE between ∠D and ∠E). ∠C = ∠F = 180° − 45° − 60° = 75°.
8. Right triangles with equal hypotenuse and leg: RHS. Third side = √(169 − 25) = 12.
9. CA = 30 − 18 = 12, so DE = 8, EF = 10, DF = 12.
10. With ∠A = 30°, AC = 6 and CB = 4 the side CB can meet the ray in two places, giving two different triangles (AB ≈ 7.84 or 2.55).
11. AO = BO, CO = DO, ∠AOC = ∠BOD (vertical) ⇒ △AOC ≅ △BOD (SAS) ⇒ AC = BD (CPCTC). ∠ACO = ∠BDO are alternate angles, so AC ∥ BD.
12. △ABD ≅ △ACD by SSS (AB = AC, BD = DC, AD common) ⇒ ∠B = ∠C and ∠ADB = ∠ADC; they sum to 180°, so each is 90°.
13. Join AC. AB = CD (given), ∠BAC = ∠DCA (alternate angles, AB ∥ DC), AC common ⇒ △ABC ≅ △CDA (SAS) ⇒ BC = DA and ∠BCA = ∠DAC, so AD ∥ BC and ABCD is a parallelogram.
14. See Example 21.20: SAS on △PMA and △PMB, so PA = PB.
15. See Example 21.21: AAS on △POM and △PON, so PM = PN.
16. △ABT ≅ △CBD by ASA (∠A = ∠C = 90°, AB = CB, vertical angles at B), so AT = CD = 35 m.
17. Right triangles with equal hypotenuse (10) and equal leg (8): RHS. Foot distance = √(100 − 64) = 6 m.
18. ∠P = 40°, ∠Q = 60°, ∠R = 80°.
19. Yes. Since 6 sin 30° = 3 < 4 < 6, side BC can meet the ray from A in two places (AC ≈ 7.84 or ≈ 2.55); SSA is not a criterion.
20. AB = AD, CB = CD, AC common ⇒ △ABC ≅ △ADC (SSS) ⇒ ∠B = ∠D.
21. Example 21.19: △AOB ≅ △COD (ASA) ⇒ AO = CO, BO = DO.
22. Join AC (Example 21.17): △ABC ≅ △CDA ⇒ ∠B = ∠D.
23. Example 21.22: RHS on △BEC and △CFB ⇒ ∠C = ∠B ⇒ AB = AC.
24. △ABE and △ACD: AB = AC, ∠A common, AE = AD ⇒ SAS ⇒ BE = CD.
25. △DAE and △ABF: DA = AB (sides of the square), ∠DAE = ∠ABF = 90°, AE = BF ⇒ SAS ⇒ DE = AF.
26. Example 21.15 (draw the altitude, use AAS).
27. The shape of a triangle is determined by its three side lengths (SSS), so it cannot change without bending or breaking a bar. A quadrilateral with fixed side lengths can still change its angles.
28. AB = PQ, ∠A = ∠P. Third angles: ∠B = 180° − ∠A − ∠C = 180° − ∠P − ∠R = ∠Q. Then ASA (AB between ∠A and ∠B; PQ between ∠P and ∠Q) ⇒ △ABC ≅ △PQR.
29. △BDM and △CEM: ∠BDM = ∠CEM = 90°, ∠BMD = ∠CME (vertical angles), BM = CM ⇒ AAS ⇒ BD = CE.
30. △ABD and △ACD: AB = AC, ∠BAD = ∠CAD, AD common ⇒ SAS ⇒ BD = CD and ∠ADB = ∠ADC; they add to 180°, so each is 90°.
