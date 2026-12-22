# Chapter 58 — Congruence and Triangle Theorems
*Grade 10 Geometry · MP3, MP5*

## Learning Goals
By the end of this chapter you will be able to:
- Describe translations, reflections and rotations, and define congruence by rigid motions.
- Use SSS, SAS, ASA, AAS and HL to prove triangles congruent, and explain why SSA is not enough.
- Use CPCTC to prove segments and angles congruent.
- Prove and use theorems on isosceles triangles, midsegments, medians, the triangle inequality, and parallelograms.
- Perform basic compass-and-straightedge constructions and justify them with congruent triangles.

## Vocabulary
**rigid motion**, **translation**, **reflection**, **rotation**, **congruent figures**, **corresponding parts**, **CPCTC**, **included angle**, **included side**, **hypotenuse**, **leg**, **isosceles triangle**, **base angles**, **median**, **midsegment**, **centroid**, **parallelogram**, **rectangle**, **rhombus**, **construction**.

---

## 58.1 Rigid Motions and Congruence

A **rigid motion** is a transformation of the plane that preserves distances and angle measures. The three basic ones:
- **Translation:** slide every point the same distance in the same direction (a vector).
- **Reflection:** flip across a line; each point and its image are the same distance from the line, on opposite sides, and the segment joining them is perpendicular to the line.
- **Rotation:** turn about a fixed center by a given angle; each point stays the same distance from the center.

![Three rigid motions](assets/ch058-rigid-motions.svg)

**Definition.** Two figures are **congruent** if one can be mapped onto the other by a sequence of rigid motions. For triangles, △ABC ≅ △DEF means all six pairs of corresponding parts (three sides, three angles) are congruent.

**Example 58.1 (coordinates).** △ABC has A(1, 1), B(4, 1), C(1, 5). Apply:
- Translation (x, y) → (x − 3, y + 2): A′(−2, 3), B′(1, 3), C′(−2, 7).
- Reflection in the y-axis (x, y) → (−x, y): A″(−1, 1), B″(−4, 1), C″(−1, 5).
- Rotation 90° counterclockwise about the origin (x, y) → (−y, x): (−1, 1), (−1, 4), (−5, 1).
In each image AB = 3, AC = 4, BC = 5 — lengths are preserved, so each image is congruent to △ABC.

**Why the triangle criteria work:** If you know enough about a triangle to fix its shape and size, then any two such triangles can be placed on top of each other with rigid motions: slide one vertex onto its partner, rotate until one side lines up, reflect if needed. The criteria below say exactly how little information is "enough".

---

## 58.2 Triangle Congruence Criteria

| Criterion | What you know | Notes |
|---|---|---|
| **SSS** | three pairs of sides | no angles needed |
| **SAS** | two sides and the **included** angle | angle between the two sides |
| **ASA** | two angles and the **included** side | side between the two angles |
| **AAS** | two angles and a **non-included** side | follows from ASA (third angles must match) |
| **HL** (RHS) | hypotenuse and a leg of **right** triangles | right triangles only; some books call it **RHS** (Right angle–Hypotenuse–Side) |

![RHS congruence](assets/ch058-rhs.svg)

**Why RHS works.** Place the two right triangles so the equal legs coincide and the hypotenuses form one triangle △ABC′. Since the hypotenuses are equal, the new triangle is isosceles, so the base angles are equal, and then AAS gives congruence.

![Congruence criteria](assets/ch058-criteria.svg)

**Why AAS follows from ASA:** If two angles match, the third angle matches too (angle sum 180°). Then you have two angles and the included side, which is ASA.

### Criteria that fail
- **AAA** fixes only the shape (similar triangles), not the size.
- **SSA** (two sides and a non-included angle) does not guarantee congruence.

![SSA ambiguity](assets/ch058-ssa.svg)

In the figure ∠A = 30°, AB = 180 and BC = 110 are consistent with *two* different triangles, ABC₁ and ABC₂. (The exception is HL: with a right angle, SSA is safe.)

**Example 58.2.** In △ABC and △DEF: AB = DE = 7, ∠B = ∠E = 50°, BC = EF = 9. Is there a congruence?

- Locate the angles: angle B lies between AB and BC, and angle E between DE and EF
- Conclude: △ABC ≅ △DEF by **SAS**.

**Example 58.3.** △ABC ≅ △DEF with AB = 3x − 4, DE = 11, m∠C = (2y + 6)°, m∠F = 50°.

- Corresponding parts are equal: 3x − 4 = 11 → x = 5
- 2y + 6 = 50 → y = 22.

### CPCTC
**C**orresponding **P**arts of **C**ongruent **T**riangles are **C**ongruent. Prove the triangles congruent *first*, then use CPCTC to conclude about sides or angles.

**Example 58.4 (two-column proof).** *Given:* Segments AB and CD bisect each other at M. *Prove:* AC ≅ BD.

| Statement | Reason |
|---|---|
| 1. AB and CD bisect each other at M | Given |
| 2. AM ≅ BM, CM ≅ DM | Definition of bisector (midpoint) |
| 3. ∠AMC ≅ ∠BMD | Vertical Angles Theorem |
| 4. △AMC ≅ △BMD | SAS (2, 3, 2) |
| 5. AC ≅ BD | CPCTC |

**Example 58.5 (paragraph proof: Perpendicular Bisector Theorem).** Let M be the midpoint of AB, PM ⊥ AB.

- Then AM = BM, ∠PMA = ∠PMB = 90°, and PM = PM (reflexive).
- So △PMA ≅ △PMB by SAS, and PA = PB by CPCTC. ∎
- Conversely, if PA = PB then △PAM ≅ △PBM by SSS (with the same midpoint M), so ∠PMA ≅ ∠PMB; as a linear pair they are each 90°, so P lies on the perpendicular bisector.

---

## 58.3 Isosceles and Equilateral Triangles

![Isosceles triangle theorem](assets/ch058-isosceles.svg)

**Isosceles Triangle Theorem.** If two sides of a triangle are congruent, the angles opposite them are congruent. **Converse:** if two angles are congruent, the sides opposite them are congruent.

*Proof:* In △ABC, AB = AC. Let M be the midpoint of BC and draw AM. Then AB = AC, BM = CM, AM = AM, so △ABM ≅ △ACM by SSS. By CPCTC, ∠B ≅ ∠C. ∎ (CPCTC also shows AM ⊥ BC and AM bisects ∠A.)

**Corollary:** an equilateral triangle is equiangular, each angle 60°.

**Example 58.6.** Vertex angle 40° → base angles (180° − 40°)/2 = **70°**. Base angle 50° → vertex angle 180° − 100° = **80°**.

**Example 58.7.** An isosceles triangle has sides 7 and 15. Which is the leg?

- Try legs 7, 7 and base 15: 7 + 7 = 14 < 15, impossible.
- Use legs 15, 15 and base 7: perimeter **37**.

---

## 58.4 More Triangle Theorems

### Triangle Inequality
**The sum of any two sides of a triangle is greater than the third.** So for sides a and b, the third side c satisfies |a − b| < c < a + b.

**Example 58.8.** Can 5, 7, 13 be a triangle?

- 5 + 7 = 12 < 13, **no**.
- Sides 6 and 11: 5 < c < 17.
- With integer sides 4 and 9: 5 < c < 13, so c ∈ {6, 7, 8, 9, 10, 11, 12}, **7** possibilities.

**Also:** the largest angle is opposite the longest side.

![Triangle inequality](assets/ch058-triangle-inequality.svg)

**Theorem (Larger side ↔ larger angle).** In a triangle, the side opposite the larger angle is longer, and conversely the angle opposite the longer side is larger.

![Larger side opposite larger angle](assets/ch058-larger-side.svg)

*Proof of "angle opposite the longer side is larger":* In △ABC let AC > AB. On AC mark D with AD = AB. △ABD is isosceles so ∠ABD = ∠ADB. ∠ADB is an exterior angle of △BDC, so ∠ADB > ∠C. Hence ∠ABC > ∠ABD = ∠ADB > ∠C. ∎

*Proof of the Triangle Inequality :* Extend BA to D with AD = AC. △ADC is isosceles, so ∠ADC = ∠ACD, and ∠BCD > ∠ACD = ∠BDC. In △BCD the side opposite the larger angle is longer: BD > BC. But BD = BA + AD = BA + AC. So AB + AC > BC. ∎

**Example 58.14.** In △PQR, ∠P = 70°, ∠Q = 50°. Then ∠R = 60°; so the sides in order: QR (opp. 70°) > PQ (opp. 60°) > PR (opp. 50°).

**Example 58.15.** Prove that of all segments from a point P to a line ℓ, the perpendicular is the shortest. If PM ⊥ ℓ and N is another point on ℓ, then in △PMN the angle at M is 90°, the largest angle, so its opposite side PN is the longest: PN > PM. ∎

### Midsegment Theorem
A **midsegment** joins the midpoints of two sides. It is **parallel to the third side and half as long**. (Proved with coordinates in Chapter 62.)

**Example 58.9.** Sides 14, 18, 22 → midsegments 7, 9, 11, so the midpoint triangle has perimeter 27 = half of 54.

### Medians and the centroid
A **median** joins a vertex to the midpoint of the opposite side. The three medians meet at one point, the **centroid** G, which is **two-thirds of the way** from each vertex to the opposite midpoint (and is the balance point of the triangle).

![Medians and the centroid](assets/ch058-centroid.svg)

**Example 58.10.** A median is 27 long. The centroid is 18 from the vertex and 9 from the side.

Other special segments: **altitudes** (perpendicular to a side from the opposite vertex; they meet at the *orthocenter*), **perpendicular bisectors** (meet at the *circumcenter*, equidistant from the vertices), and **angle bisectors** (meet at the *incenter*, equidistant from the sides).

---

## 58.5 Parallelograms and Special Quadrilaterals

A **parallelogram** is a quadrilateral with both pairs of opposite sides parallel.

![Parallelogram properties](assets/ch058-parallelogram.svg)

**Theorem.** In a parallelogram: (1) opposite sides are congruent; (2) opposite angles are congruent; (3) consecutive angles are supplementary; (4) the diagonals bisect each other.

*Proof of (1) and (4):* Draw diagonal AC in parallelogram ABCD. Since AB ∥ DC, ∠BAC ≅ ∠DCA (alternate interior); since AD ∥ BC, ∠DAC ≅ ∠BCA. AC = AC. So △ABC ≅ △CDA by ASA, and AB = CD, BC = DA by CPCTC. For (4): in △ABE and △CDE, ∠BAE ≅ ∠DCE, AB = CD, ∠ABE ≅ ∠CDE (alternate interior), so they are congruent by ASA and AE = CE, BE = DE. ∎

**Ways to prove a quadrilateral is a parallelogram** (any one suffices): both pairs of opposite sides parallel; both pairs of opposite sides congruent; one pair of sides both **parallel and congruent**; diagonals bisect each other; both pairs of opposite angles congruent.

| Shape | Extra property |
|---|---|
| **Rectangle** | four right angles; diagonals congruent |
| **Rhombus** | four congruent sides; diagonals perpendicular and bisect the angles |
| **Square** | both: rectangle and rhombus |

**Example 58.11.** In parallelogram ABCD, AE = 2x + 3 and EC = 5x − 12 (E = intersection of diagonals). Diagonals bisect: 2x + 3 = 5x − 12 → x = 5, AE = 13, AC = **26**.

**Example 58.12.** Opposite angles of a parallelogram are (3x + 10)° and (5x − 30)°. 3x + 10 = 5x − 30 → x = 20; angles **70°**, and the consecutive angles are **110°**.

**Example 58.13.** Rhombus diagonals 16 and 30 meet at right angles, bisecting each other: half-diagonals 8 and 15, so side = √(8² + 15²) = **17**. Perimeter 68; area ½(16)(30) = **240**.

---

## 58.6 Constructions

*(A fuller treatment with justifications is in Chapter 64.)*
A **construction** uses only a compass and straightedge. Each step is justified by congruent triangles.

1. **Copy a segment:** draw a ray, set compass to AB, mark the length on the ray.
2. **Bisect an angle** with vertex A: draw an arc crossing both sides at P and Q; with the same radius draw arcs from P and Q that cross at R; draw ray AR. *Why:* AP = AQ, PR = QR, AR = AR, so △APR ≅ △AQR (SSS) and ∠PAR ≅ ∠QAR.
3. **Perpendicular bisector of AB:** with radius greater than ½AB draw arcs from A and B above and below; connect the two intersection points. Each point is equidistant from A and B, so the line is the perpendicular bisector.
4. **Copy an angle:** transfer an arc of fixed radius and the chord between the arc's endpoints (SSS).
5. **Equilateral triangle:** with compass on A set to AB, draw an arc; with compass on B set to AB draw another; their intersection C satisfies CA = CB = AB.
6. **Perpendicular through a point; parallel through a point:** copy a corresponding angle.
7. **Regular hexagon inscribed in a circle:** the radius equals the side length; step around the circle with the same radius six times.

---

## Common Mistakes
1. Using SSA (or AAA) as a congruence criterion.
2. Writing the congruence statement with vertices in the wrong order: △ABC ≅ △DEF requires A ↔ D, B ↔ E, C ↔ F.
3. Using CPCTC *before* proving the triangles are congruent.
4. Assuming a diagonal bisects angles in a parallelogram (true only for a rhombus).
5. Forgetting that the "included" angle or side must be *between* the two given parts.
6. Testing the triangle inequality with only one pair of sides: check that the two shorter sides sum to more than the longest.
7. Reversing "larger side ↔ larger angle": the angle is opposite the side, not adjacent to it.
8. Using RHS when the given angle is not a right angle.

---

## Practice Sets

### Level A — Skills
1. Which criterion (SSS, SAS, ASA, AAS, HL, or none) proves each pair congruent? (a) Two sides and the angle between them. (b) Two sides and an angle not between them. (c) Two angles and a side not between them. (d) Three angles. (e) The hypotenuse and one leg of two right triangles.
2. △ABC ≅ △DEF, AB = 3x − 4, DE = 11, ∠C = (2y + 6)°, ∠F = 50°. Find x and y.
3. Find the base angles of an isosceles triangle with vertex angle 40°, and the vertex angle if each base angle is 50°.
4. Can a triangle have sides (a) 5, 7, 13? (b) 8, 9, 15? Between what values must the third side lie if two sides are 6 and 11?
5. The sides of a triangle are 14, 18, 22. Find the three midsegment lengths and the perimeter of the midpoint triangle.
6. In a parallelogram, opposite angles are (3x + 10)° and (5x − 30)°. Find all four angles.
7. In parallelogram ABCD with diagonals meeting at E, AE = 2x + 3 and EC = 5x − 12. Find AC.
8. The diagonals of a rectangle are 3x + 1 and 4x − 7. Find x and the diagonal length.
9. A rhombus has diagonals 16 and 30. Find its side, perimeter and area.
10. A median of a triangle is 27 units. How far is the centroid from the vertex? From the opposite side?

### Level B — Applications
11. Write a two-column proof: *Given:* AB ∥ CD and AB ≅ CD. *Prove:* ABCD is a parallelogram (draw diagonal AC; use ASA or SAS).
12. Write a two-column proof. *Given:* M is the midpoint of AB; C, M, D are collinear with M between C and D; ∠CAM ≅ ∠DBM. *Prove:* AC ≅ BD (hint: ASA).
13. Triangle A(1, 1), B(4, 1), C(1, 5): find the image after translation (x, y) → (x + 5, y − 2), after reflection in the x-axis, and after 180° rotation about the origin. Verify BC is preserved.
14. An isosceles triangle has two sides of 7 and 15. Find its perimeter. What if the two given sides were 9 and 4?
15. Three towns form a triangle. Two roads are 12 km and 20 km. Between what values must the third road lie?
16. Prove: the diagonals of a rectangle are congruent.

### Level C — Challenge
17. Prove in paragraph form: the diagonals of a parallelogram bisect each other.
18. Prove: the medians drawn to the two congruent sides of an isosceles triangle are congruent.
19. Prove that the midpoints of the sides of any quadrilateral form a parallelogram (use the Midsegment Theorem on a diagonal).
20. For how many integer values of the third side can a triangle with sides 4 and 9 exist? Which of those make an isosceles triangle?

**Additional problems**
21. (Level A) In △ABC, AB = AC and ∠B = 50°. Find ∠A and name the longest side.
22. (Level A) List the sides of △PQR in increasing order if ∠P = 70°, ∠Q = 50°.
23. (Level A) Is it possible to draw a triangle with sides 3 cm, 4 cm, 8 cm? Explain.
24. (Level B) Prove that two right triangles with equal hypotenuses and one pair of equal legs are congruent (RHS), using the idea of Section 58.2.
25. (Level B) In △ABC, AB = AC, and D, E are points on BC with BD = CE. Prove AD = AE.
26. (Level B) Show that in a right triangle the hypotenuse is the longest side.
27. (Level B) P is any point inside △ABC. Prove that PB + PC < AB + AC.
28. (Level C) Prove that in △ABC, AB + AC > 2AD, where AD is the median to BC (hint: extend AD to E with DE = AD).
29. (Level C) ABC is a triangle with AB = AC; the bisectors of ∠B and ∠C meet at O. Prove OB = OC and that AO bisects ∠A.
30. (Level C) In isosceles △ABC (AB = AC) the altitude AD is drawn to BC. Prove by RHS that D is the midpoint of BC and AD bisects ∠A.

---

## Chapter Summary
- Rigid motions (translation, reflection, rotation) preserve distance and angle; congruent means one figure maps to the other by rigid motions.
- Triangle congruence: SSS, SAS, ASA, AAS, HL. AAA and SSA do not work in general.
- CPCTC turns a congruence into equal sides and angles.
- Isosceles triangle: congruent sides ⇔ congruent opposite angles.
- Triangle inequality: |a − b| < c < a + b. Midsegment ∥ third side and half as long. Centroid divides each median 2 : 1.
- Parallelograms have opposite sides/angles congruent and diagonals that bisect; rectangles have congruent diagonals; rhombi have perpendicular diagonals.
- Constructions are proofs by congruent triangles.

---

## Answer Key
1. (a) SAS (b) none (SSA) (c) AAS (d) none (AAA) (e) HL.
2. x = 5, y = 22.
3. 70°; 80°.
4. (a) No (5 + 7 < 13). (b) Yes (8 + 9 = 17 > 15). Third side: 5 < c < 17.
5. 7, 9, 11; perimeter 27.
6. x = 20; opposite angles 70° and 70°, other two 110° and 110°.
7. x = 5, AE = 13, AC = 26.
8. 3x + 1 = 4x − 7 → x = 8; diagonal 25.
9. Side 17, perimeter 68, area 240.
10. 18 from the vertex; 9 from the side.
11. Draw AC.
   - 1.
   - AB ∥ CD (Given).
   - 2.
   - ∠BAC ≅ ∠DCA (alternate interior angles).
   - 3.
   - AB ≅ CD (Given).
   - 4.
   - AC ≅ AC (Reflexive).
   - 5.
   - △ABC ≅ △CDA (SAS).
   - 6.
   - ∠BCA ≅ ∠DAC (CPCTC).
   - 7.
   - BC ∥ AD (alternate interior angles congruent ⇒ parallel).
   - 8.
   - ABCD has two pairs of parallel sides, so it is a parallelogram.
12. 1.
   - M is the midpoint of AB (Given).
   - 2.
   - AM ≅ BM (definition of midpoint).
   - 3.
   - ∠CAM ≅ ∠DBM (Given).
   - 4.
   - ∠AMC ≅ ∠BMD (Vertical Angles Theorem).
   - 5.
   - △AMC ≅ △BMD (ASA: ∠CAM, AM, ∠AMC ↔ ∠DBM, BM, ∠BMD).
   - 6.
   - AC ≅ BD (CPCTC).
13. Translation: (6, −1), (9, −1), (6, 3).
   - Reflection in x-axis: (1, −1), (4, −1), (1, −5).
   - 180° rotation (x, y) → (−x, −y): (−1, −1), (−4, −1), (−1, −5).
   - BC: original √(3² + 4²) = 5; translated (6,3)–(9,−1): √(9 + 16) = 5 ✓.
14. 7, 15, 15 → 37 (7, 7, 15 is impossible). Sides 9 and 4: 9, 9, 4 → 22 (4, 4, 9 fails: 8 < 9).
15. 8 km < c < 32 km.
16. Rectangle ABCD: AB = DC (opposite sides of a parallelogram), ∠ABC ≅ ∠DCB (both right), BC = BC. △ABC ≅ △DCB by SAS, so diagonals AC ≅ DB by CPCTC.
17. In parallelogram ABCD with diagonals meeting at E, AB ∥ DC gives ∠BAE ≅ ∠DCE and ∠ABE ≅ ∠CDE (alternate interior). AB = CD (opposite sides). So △ABE ≅ △CDE by ASA, giving AE = CE and BE = DE. ∎
18. Isosceles △ABC, AB = AC, medians BD (D midpoint of AC) and CE (E midpoint of AB). AE = ½AB = ½AC = AD; ∠A is shared; AB = AC. So △ABD ≅ △ACE by SAS (AB = AC, ∠A, AD = AE), hence BD = CE by CPCTC.
19. Quadrilateral ABCD with midpoints P, Q, R, S of AB, BC, CD, DA.
   - In △ABC, PQ ∥ AC and PQ = ½AC; in △ADC, SR ∥ AC and SR = ½AC.
   - So PQ ∥ SR and PQ = SR, so PQRS is a parallelogram (one pair of sides parallel and congruent).
20. 5 < c < 13 → c = 6, 7, 8, 9, 10, 11, 12: 7 values. Isosceles when c = 9 (4, 9, 9). (c = 4 is not allowed.) So just one: c = 9.
21. ∠C = 50°, ∠A = 80°; the longest side is BC (opposite 80°).
22. ∠R = 60°; PR (opp. 50°) < PQ (opp. 60°) < QR (opp. 70°).
23. No: 3 + 4 = 7 < 8, so the triangle inequality fails.
24. Right triangles ABC, DEF (right angles at B, E) with AC = DF, AB = DE.
   - Place DE on AB so E falls on B and F on the opposite side of AB from C; then C, B, F are collinear (90° + 90° = 180°) and △ACF has AC = AF, so ∠C = ∠F.
   - Then △ABC ≅ △DEF by AAS.
25. AB = AC gives ∠B = ∠C; BD = CE. So △ABD ≅ △ACE (SAS) and AD = AE.
26. The right angle is the largest angle (the other two sum to 90°), so its opposite side, the hypotenuse, is longest.
27. Extend BP to meet AC at D. In △ABD, AB + AD > BD = BP + PD. In △PDC, PD + DC > PC. Add: AB + AD + PD + DC > BP + PD + PC, so AB + AC > PB + PC. ∎
28. △ABD ≅ △ECD (SAS: BD = CD, ∠ADB = ∠EDC vertical, AD = ED), so CE = AB. In △ACE: AC + CE > AE, i.e. AB + AC > 2AD. ∎
29. ∠B = ∠C so ½∠B = ½∠C, i.e. ∠OBC = ∠OCB, hence OB = OC (converse of isosceles theorem). Then △ABO ≅ △ACO (SSS: AB = AC, BO = CO, AO common), so ∠BAO = ∠CAO.
30. In right triangles ADB and ADC: hypotenuse AB = AC, leg AD common, so △ADB ≅ △ADC (RHS). Hence BD = CD and ∠BAD = ∠CAD (CPCTC).
