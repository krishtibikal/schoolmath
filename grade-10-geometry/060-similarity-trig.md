# Chapter 60 — Similarity and Right-Triangle Trigonometry
*Grade 10 Geometry · MP4, MP7*

## Learning Goals
By the end of this chapter you will be able to:
- Perform dilations and explain how they preserve angles and scale lengths.
- Define similarity by similarity transformations and prove triangles similar with AA, SAS~ and SSS~.
- Use similar triangles to prove the Side-Splitter and Pythagorean theorems and to solve for missing lengths.
- Define sine, cosine and tangent as ratios, and use them (and their inverses) to solve right triangles.
- Use special right triangles and the complementary-angle relationship sin θ = cos(90° − θ).
- Find the area of a triangle with ½ab sin C, and apply the Laws of Sines and Cosines to non-right triangles.
- State and prove the Basic Proportionality (Thales) Theorem and its converse, the theorem on areas of similar triangles, and the Pythagorean Theorem and its converse.
- Use the six trigonometric ratios, their exact values at 0°, 30°, 45°, 60°, 90°, and the identities sin²θ + cos²θ = 1, 1 + tan²θ = sec²θ, 1 + cot²θ = cosec²θ to simplify and prove expressions.

## Vocabulary
**dilation**, **center of dilation**, **scale factor**, **similar figures**, **similarity transformation**, **proportion**, **AA similarity**, **geometric mean**, **sine**, **cosine**, **tangent**, **opposite side**, **adjacent side**, **hypotenuse**, **angle of elevation**, **angle of depression**, **inverse trigonometric function**, **Law of Sines**, **cosecant**, **secant**, **cotangent**, **Basic Proportionality Theorem**, **complementary angles**, **trigonometric identity**, **Law of Cosines**.

---

## 60.1 Dilations

A **dilation** with center O and scale factor k > 0 sends each point P to P′ on ray OP with **OP′ = k · OP**. If k > 1 the figure enlarges; if 0 < k < 1 it shrinks.

![Dilation by factor 2](assets/ch060-dilation.svg)

Key properties (HSG.SRT.A.1):
- A dilation maps a line to a **parallel** line (or to itself if the line passes through the center).
- It multiplies every length by k, so A′B′ = k · AB.
- It **preserves angle measure**.

**In coordinates**, a dilation with center at the origin sends (x, y) → (kx, ky). With center (h, k₀) use (x, y) → (h + k(x − h), k₀ + k(y − k₀)).

**Example 60.1.** Dilate A(2, −1), B(4, 5) about the origin with k = 3: A′(6, −3), B′(12, 15).

- AB = √(2² + 6²) = √40
- A′B′ = √(6² + 18²) = √360 = 3√40 ✓.

**Example 60.2.** Dilate P(5, 9) about center (1, 1) with k = ½: x = 1 + ½(4) = 3, y = 1 + ½(8) = 5 → **P′(3, 5)**.

### Similarity
**Definition.** Two figures are **similar** (∼) if one can be mapped to the other by a sequence of rigid motions and dilations. Then corresponding angles are congruent and corresponding sides are proportional (ratio k, the scale factor).

If the scale factor is k, then **perimeters are in ratio k** and **areas in ratio k²**.

---

## 60.2 Proving Triangles Similar

Because similar triangles have equal angles and proportional sides, we don't need to check all six parts.

| Criterion | What you check |
|---|---|
| **AA** | two pairs of congruent angles |
| **SAS∼** | two pairs of proportional sides and the congruent included angle |
| **SSS∼** | all three pairs of sides proportional |

**Why AA works:** Dilate △ABC so that AB becomes the same length as DE. The dilated triangle has the same angles as △DEF, and by ASA it is congruent to △DEF, so △ABC is similar to △DEF.

**Example 60.3.** △ABC ∼ △DEF with AB = 6, DE = 9, BC = 8.

- Scale factor 9/6 = 3/2, so EF = 8 · 3/2 = **12**.
- If △ABC has sides 6, 8, 10 (perimeter 24), △DEF has perimeter 36 and its area is (3/2)² = **9/4** times larger.

**Example 60.4 (shadows).** A 1.7 m person casts a 2.5 m shadow while a tree casts 18 m. The sun's rays make equal angles, so the triangles are similar (AA): h/18 = 1.7/2.5 → h = **12.24 m**.

---

## 60.3 Triangle Theorems from Similarity

![Side-Splitter Theorem](assets/ch060-side-splitter.svg)

**Side-Splitter (Triangle Proportionality) Theorem.** A line parallel to one side of a triangle divides the other two sides proportionally: if DE ∥ BC then AD/DB = AE/EC.
**Converse:** if a line divides two sides proportionally, it is parallel to the third side.

*Proof:* DE ∥ BC, so ∠ADE ≅ ∠ABC and ∠A is shared: △ADE ∼ △ABC (AA). Thus AD/AB = AE/AC. Taking reciprocals, AB/AD = AC/AE; subtracting 1 from each side gives (AB − AD)/AD = (AC − AE)/AE, i.e. DB/AD = EC/AE. ∎

**Example 60.5.** DE ∥ BC with AD = 4, DB = 6, AE = 5.

- Then 4/6 = 5/EC → EC = **7.5**.
- If BC = 15 then DE = (AD/AB)·BC = (4/10)(15) = **6**.

### The Pythagorean Theorem by similar triangles
![Altitude to the hypotenuse](assets/ch060-altitude.svg)

In right △ABC with right angle at C, draw altitude CD to the hypotenuse. Then △ABC ∼ △ACD ∼ △CBD (each pair shares an acute angle and has a right angle). From the proportions:

- **AC² = AD · AB**, **BC² = DB · AB** (a leg is the geometric mean of the hypotenuse and its adjacent segment).
- **h² = AD · DB** (the altitude is the geometric mean of the two segments).

Adding: AC² + BC² = AB(AD + DB) = AB². **That is the Pythagorean Theorem**, proved. ∎

**Example 60.6.** AD = 4 and DB = 9.

- AB = 13.
- h = √(4 · 9) = **6**
- AC = √(4 · 13) = **2√13**
- BC = √(9 · 13) = **3√13**.
- Check: (2√13)² + (3√13)² = 52 + 117 = 169 = 13² ✓.

---

## 60.4 Trigonometric Ratios

In a right triangle all triangles with the same acute angle θ are similar (AA), so the ratios of their sides depend **only on θ**. These ratios have names:

![SOH CAH TOA](assets/ch060-sohcahtoa.svg)

- **sin θ = opposite / hypotenuse**
- **cos θ = adjacent / hypotenuse**
- **tan θ = opposite / adjacent**

(SOH – CAH – TOA.) "Opposite" and "adjacent" are relative to the angle θ you are looking at, never the right angle.

**Example 60.7.** A right triangle has legs 9 and 12, hypotenuse 15 (9² + 12² = 225). For the angle A opposite the leg 9: sin A = 9/15 = **3/5**, cos A = 12/15 = **4/5**, tan A = 9/12 = **3/4**.

**Complementary angles.** In a right triangle the two acute angles add to 90°. The side opposite A is adjacent to B, so
**sin A = cos(90° − A)** and **cos A = sin(90° − A)**. For example sin 25° = cos 65° ≈ 0.4226.

Also tan θ = sin θ / cos θ, and **sin²θ + cos²θ = 1** (from the Pythagorean Theorem divided by the hypotenuse squared).

### Values worth remembering
| θ | 30° | 45° | 60° |
|---|---|---|---|
| sin θ | 1/2 | √2/2 | √3/2 |
| cos θ | √3/2 | √2/2 | 1/2 |
| tan θ | √3/3 | 1 | √3 |

![Special right triangles](assets/ch060-special-right.svg)

- **45°–45°–90°:** legs s, hypotenuse s√2.
- **30°–60°–90°:** short leg x, long leg x√3, hypotenuse 2x.

**Example 60.8.** In a 30°–60°–90° triangle with short leg 5, the long leg is 5√3 ≈ 8.66 and the hypotenuse is 10. In a 45°–45°–90° triangle with hypotenuse 12, each leg is 12/√2 = **6√2** ≈ 8.49.

---

## 60.5 Solving Right Triangles

To **solve** a right triangle means finding all sides and angles. Use a calculator in **degree mode**.

**Finding a side:** pick the ratio that links a known side and the unknown side.

**Example 60.9.** Hypotenuse 20, angle 35°.

- Opposite = 20 sin 35° ≈ 20(0.5736) = **11.47**
- adjacent = 20 cos 35° ≈ 20(0.8192) = **16.38**.
- The other angle is 55°.

**Finding an angle:** use an **inverse** function: if tan θ = 0.7, then θ = tan⁻¹(0.7).

**Example 60.10.** Opposite 7, adjacent 10: tan θ = 7/10, θ = tan⁻¹(0.7) ≈ **35.0°**.

### Angles of elevation and depression
The **angle of elevation** is measured *up* from the horizontal to the line of sight; the **angle of depression** is measured *down* from the horizontal. By alternate interior angles, the angle of depression from A to B equals the angle of elevation from B to A.

![Angle of elevation](assets/ch060-elevation.svg)

**Example 60.11.** From 40 m away the angle of elevation to the top of a tree is 35°. tan 35° = h/40 → h = 40(0.7002) ≈ **28.0 m**.

**Example 60.12.** A 6 m ladder makes a 70° angle with the ground.

- Height reached: 6 sin 70° ≈ **5.64 m**.
- Distance from wall: 6 cos 70° ≈ **2.05 m**.

---

## 60.6 Area and the Laws of Sines and Cosines

For a triangle with sides a and b enclosing angle C, the altitude to side b is a sin C, so
**Area = ½ · a · b · sin C** (HSG.SRT.D.9).

**Example 60.13.** Sides 10 and 14 with included angle 30°: area = ½(10)(14)(½) = **35**.

![Law of Sines and Law of Cosines](assets/ch060-oblique.svg)

For *any* triangle (HSG.SRT.D.10–11):

- **Law of Sines:** a/sin A = b/sin B = c/sin C. Use with AAS, ASA, or SSA.
- **Law of Cosines:** c² = a² + b² − 2ab cos C. Use with SAS or SSS. (When C = 90° the last term vanishes: the Pythagorean Theorem.)

**Why the Law of Sines works:** The altitude h from C satisfies h = b sin A = a sin B; dividing gives a/sin A = b/sin B.

**Example 60.14 (Law of Sines).** A = 50°, B = 60°, a = 10. b = a sin B / sin A = 10(0.8660)/0.7660 ≈ **11.31**.

**Example 60.15 (Law of Cosines, SAS).** a = 8, b = 11, C = 60°. c² = 64 + 121 − 2(8)(11)(½) = 185 − 88 = 97, so c ≈ **9.85**.

**Example 60.16 (Law of Cosines, SSS).** Sides 5, 6, 7. Angle opposite 7: cos C = (25 + 36 − 49)/(2·5·6) = 12/60 = 0.2, so C ≈ **78.5°**.

**Ambiguous case (SSA).** Given A = 40°, a = 8, b = 10: sin B = 10 sin 40°/8 ≈ 0.803, so B ≈ 53.5° **or** B ≈ 126.5°. Both give a valid triangle (40° + 126.5° < 180°). Always check whether the supplementary angle also works.

---

## 60.7 Triangles: Thales, Areas, Pythagoras and Its Converse

**Basic Proportionality Theorem (Thales).** A line parallel to one side of a triangle and meeting the other two sides divides them in the same ratio (this is the Side-Splitter Theorem of 41.3, and its converse).

![Three parallel lines cut two transversals](assets/ch060-three-parallels.svg)

A useful extension: three parallel lines cut every transversal in proportional segments (AB/BC = DE/EF).

![Thales and its converse](assets/ch060-thales.svg)

**Example 60.17.** In △ABC, D and E lie on AB and AC with AD = 1.5 cm, DB = 3 cm, AE = 1 cm, EC = 2 cm. Is DE ∥ BC?

- AD/DB = 1.5/3 = 1/2 and AE/EC = 1/2.
- The ratios are equal, so by the converse, **DE ∥ BC**.

**Example 60.18.** DE ∥ BC with AD = x, DB = x − 2, AE = x + 2, EC = x − 1. Then x/(x − 2) = (x + 2)/(x − 1) → x² − x = x² − 4 → **x = 4**.

**Criteria for similarity (alternative wording).** Two triangles are similar if (i) their corresponding angles are equal (**AAA**, which for triangles is the same as AA), or (ii) their corresponding sides are in the same ratio (**SSS**), or (iii) one angle is equal and the including sides are proportional (**SAS**).

**Theorem (Areas of similar triangles).** The ratio of the areas of two similar triangles equals the square of the ratio of their corresponding sides.

![Areas of similar triangles](assets/ch060-similar-areas.svg)

*Proof:* Let △ABC ∼ △PQR, with altitudes AM and PN. Then area(ABC)/area(PQR) = (½·BC·AM)/(½·QR·PN) = (BC/QR)·(AM/PN). Triangles ABM and PQN are similar (AA), so AM/PN = AB/PQ = BC/QR. Therefore the ratio of areas is (BC/QR)². ∎

**Example 60.19.** Two similar triangles have areas 64 cm² and 121 cm². If a side of the smaller is 8 cm, the corresponding side of the larger is 8 · √(121/64) = 8 · 11/8 = **11 cm**.

**Example 60.20.** The areas of two similar triangles are 81 cm² and 49 cm². The altitude of the larger is 4.5 cm.

- Altitude of the smaller: 4.5 · 7/9 = **3.5 cm**.

**Theorem (Pythagoras).** In a right triangle, the square of the hypotenuse equals the sum of the squares of the other two sides. (Proof by similar triangles in 41.3; a rearrangement proof below.)

![Pythagoras by rearranging four triangles](assets/ch060-pythagoras-squares.svg)

*Rearrangement proof:* Four copies of the right triangle with legs a, b and hypotenuse c fit inside a square of side a + b. Arranged one way they leave a tilted square of area c²; arranged another way they leave two squares of areas a² and b². Both leftovers equal (a + b)² − 4·(½ab), so c² = a² + b². ∎

**Theorem (Converse of Pythagoras).** If in a triangle the square of one side equals the sum of the squares of the other two, the angle opposite the first side is a right angle.
*Proof:* In △ABC suppose AC² = AB² + BC². Draw △PQR with PQ = AB, QR = BC and ∠Q = 90°. Then PR² = PQ² + QR² = AB² + BC² = AC², so PR = AC. △ABC ≅ △PQR (SSS), hence ∠B = ∠Q = 90°. ∎

**Example 60.21.** Is a triangle with sides 7, 24, 25 right?

- 7² + 24² = 49 + 576 = 625 = 25².
- **Yes**, right angle opposite 25.

**Example 60.22.** A ladder 10 m long reaches a window 8 m high; its foot is √(100 − 64) = **6 m** from the wall.

---

## 60.8 Trigonometric Ratios: Full Table and Identities

For an acute angle A in a right triangle, besides sin, cos, tan we use the **reciprocal ratios**:
**cosec A = 1/sin A**, **sec A = 1/cos A**, **cot A = 1/tan A = cos A / sin A**.

![Special-angle derivation](assets/ch060-special-derivation.svg)

The values at 30° and 60° come from the equilateral triangle of side 2 cut in half (sides 1, √3, 2); at 45° from the unit square's diagonal (1, 1, √2). The values at 0° and 90° are defined by letting the angle shrink to, or grow to, the extremes.

| θ | 0° | 30° | 45° | 60° | 90° |
|---|---|---|---|---|---|
| sin θ | 0 | 1/2 | √2/2 | √3/2 | 1 |
| cos θ | 1 | √3/2 | √2/2 | 1/2 | 0 |
| tan θ | 0 | 1/√3 | 1 | √3 | not defined |
| cosec θ | not defined | 2 | √2 | 2/√3 | 1 |
| sec θ | 1 | 2/√3 | √2 | 2 | not defined |
| cot θ | not defined | √3 | 1 | 1/√3 | 0 |

A memory aid for sine: 0, 1/2, √2/2, √3/2, 1 is √0/2, √1/2, √2/2, √3/2, √4/2; cosine runs the same list backwards.

![Complementary angles](assets/ch060-complementary.svg)

**Complementary angles.** sin(90° − A) = cos A, cos(90° − A) = sin A, tan(90° − A) = cot A, sec(90° − A) = cosec A.

**Identities** (true for every acute angle A):
1. **sin²A + cos²A = 1**
2. **1 + tan²A = sec²A** (divide identity 1 by cos²A)
3. **1 + cot²A = cosec²A** (divide identity 1 by sin²A)

**Example 60.23.** Evaluate sin 60° cos 30° + sin 30° cos 60° = (√3/2)(√3/2) + (1/2)(1/2) = 3/4 + 1/4 = **1**.

**Example 60.24.** If tan A = 4/3, then the triangle has legs 4, 3 and hypotenuse 5: sin A = **4/5**, cos A = **3/5**, sec A = 5/3.

**Example 60.25.** Evaluate tan 7° tan 23° tan 60° tan 67° tan 83°. Since tan 83° = cot 7° and tan 67° = cot 23°, the product is (tan 7° cot 7°)(tan 23° cot 23°) tan 60° = 1 · 1 · √3 = **√3**.

**Example 60.26 (prove that).** Prove sec A (1 − sin A)(sec A + tan A) = 1.
LHS = (1/cos A)(1 − sin A)(1 + sin A)/cos A = (1 − sin²A)/cos²A = cos²A/cos²A = **1** = RHS. ∎

**Strategy for identities:** change everything to sin and cos, work on the more complicated side, use a conjugate pair like (1 − sin A)(1 + sin A) = 1 − sin²A = cos²A.

---

## Common Mistakes
1. Mixing up opposite and adjacent when θ changes to the other acute angle.
2. Calculator in radian mode; or using sin⁻¹ when sin is needed (and vice versa).
3. Writing a similarity statement with vertices out of order (△ABC ∼ △DEF requires A ↔ D, B ↔ E, C ↔ F).
4. Using the scale factor k for areas: areas scale by k², not k.
5. Setting up proportions with mismatched sides (small/large = large/small).
6. Applying SOH-CAH-TOA to a triangle that has no right angle (use the Laws of Sines/Cosines).
7. Writing sin 60° = 1/2 (swapping the 30° and 60° values) or treating tan 90° as a number; it is **undefined**.
8. Writing sin²A as sin A². It means (sin A)².
9. Assuming sin(A + B) = sin A + sin B. It is false: sin 30° + sin 60° ≠ sin 90°.
10. In the converse of Pythagoras, testing the wrong side: the square of the **longest** side must equal the sum of the other two squares.
11. Using the Basic Proportionality Theorem without checking that the line is parallel; for the converse, take both ratios from the same vertex.

---

## Practice Sets

### Level A — Skills
1. Dilate A(2, −1) and B(4, 5) about the origin with scale factor 3. Find A′, B′ and the ratio A′B′/AB. Then dilate P(5, 9) about center (1, 1) with k = ½.
2. △ABC ∼ △DEF with AB = 6, DE = 9, BC = 8, AC = 10. Find EF, DF, the ratio of perimeters, and the ratio of areas.
3. In △ABC, DE ∥ BC with D on AB and E on AC. AD = 4, DB = 6, AE = 5. Find EC, and DE if BC = 15.
4. In right △ABC (right angle at C) the altitude to the hypotenuse splits it into AD = 4 and DB = 9. Find CD, AC, BC.
5. A right triangle has legs 9 and 12. Find sin, cos, tan of the angle opposite 9.
6. A right triangle has hypotenuse 20 and an acute angle of 35°. Find both legs (nearest hundredth).
7. Opposite = 7 and adjacent = 10. Find the angle (nearest tenth of a degree).
8. Give exact side lengths: (a) 30°–60°–90° with short leg 5; (b) 45°–45°–90° with hypotenuse 12.
9. Write sin 25° as the cosine of an angle. If sin θ = 5/13 (θ acute), find cos θ and tan θ.
10. Find the area of a triangle with sides 10 and 14 enclosing a 30° angle.

### Level B — Applications
11. From 40 m away, the angle of elevation to the top of a tree is 35°. How tall is the tree?
12. A 6 m ladder makes a 70° angle with the ground. How high does it reach? How far is its base from the wall?
13. A ramp rises 1.2 m over a length of 10 m. What angle does it make with the ground?
14. A 1.7 m person casts a 2.5 m shadow while a tree casts an 18 m shadow. How tall is the tree?
15. In △ABC, A = 40°, B = 65°, a = 12. Find b and c.
16. Two sides of a triangle are 8 and 11 and the included angle is 60°. Find the third side. Then find the largest angle of the triangle with sides 5, 6, 7.

### Level C — Challenge
17. Prove the Pythagorean Theorem using the similar triangles formed by the altitude to the hypotenuse.
18. Prove: if a dilation with center O and scale factor k maps P to P′ and Q to Q′, then P′Q′ ∥ PQ and P′Q′ = k · PQ.
19. Two ladders lean across an alley between walls: one 12 ft high on the left wall, one 20 ft high on the right. Each reaches from the base of one wall to the top of the other. How high above the ground do they cross? (Hint: let the crossing height be h and show 1/h = 1/12 + 1/20.)
20. A triangle has sides 8 and 10 and the angle opposite the side of length 8 is 40°. How many triangles are possible? Find the possible measures of the angle opposite 10.

**Additional problems**
21. (Level A) In △ABC, D and E lie on AB and AC with AD = 2 cm, DB = 3 cm, AE = 3 cm, EC = 4.5 cm. Is DE ∥ BC?
22. (Level A) DE ∥ BC with AD = x, DB = x − 2, AE = x + 2, EC = x − 1. Find x.
23. (Level A) Two similar triangles have areas 64 cm² and 121 cm². A side of the smaller is 8 cm. Find the corresponding side of the larger.
24. (Level A) Is a triangle with sides 7 cm, 24 cm, 25 cm a right triangle? What about 6, 7, 9?
25. (Level A) Evaluate sin 60° cos 30° + sin 30° cos 60°.
26. (Level A) If tan A = 4/3, find sin A, cos A and sec A.
27. (Level A) Evaluate (5cos²60° + 4sec²30° − tan²45°)/(sin²30° + cos²30°).
28. (Level B) Evaluate tan 7° tan 23° tan 60° tan 67° tan 83°.
29. (Level B) Prove: sec A (1 − sin A)(sec A + tan A) = 1.
30. (Level B) Prove: (sin θ + cosec θ)² + (cos θ + sec θ)² = 7 + tan²θ + cot²θ.
31. (Level B) Prove that the ratio of areas of two similar triangles equals the square of the ratio of corresponding sides.
32. (Level B) The areas of two similar triangles are 81 cm² and 49 cm². If an altitude of the larger is 4.5 cm, find the corresponding altitude of the smaller.
33. (Level C) Prove the converse of the Pythagorean Theorem.
34. (Level C) Prove: (1 + cot A − cosec A)(1 + tan A + sec A) = 2.
35. (Level C) In △ABC the altitude from A meets BC at D. If AD² = BD · DC, prove ∠BAC = 90°.
36. (Level C) Prove that in a rhombus, four times the square of a side equals the sum of the squares of the diagonals.

---

## Chapter Summary
- Dilations multiply lengths by k, preserve angles and send lines to parallel lines; similar = rigid motions + dilations.
- AA, SAS∼, SSS∼ prove similarity; areas scale by k² and perimeters by k.
- A line parallel to a side of a triangle cuts the other sides proportionally; the altitude to the hypotenuse gives three similar triangles and a proof of the Pythagorean Theorem.
- sin = opp/hyp, cos = adj/hyp, tan = opp/adj; sin A = cos(90° − A); sin²θ + cos²θ = 1.
- Special triangles: 45°–45°–90° (1 : 1 : √2) and 30°–60°–90° (1 : √3 : 2).
- Area = ½ab sin C; Law of Sines a/sin A = b/sin B = c/sin C; Law of Cosines c² = a² + b² − 2ab cos C.

---

## Answer Key
1. A′(6, −3), B′(12, 15); ratio 3. P′(3, 5).
2. Scale 9/6 = 3/2 so EF = 12, DF = 15; perimeter ratio 3/2 (24 vs 36); area ratio 9/4.
3. 4/6 = 5/EC → EC = 7.5; DE = (4/10)(15) = 6.
4. CD = √36 = 6; AC = √(4·13) = 2√13 ≈ 7.21; BC = √(9·13) = 3√13 ≈ 10.82.
5. Hypotenuse 15: sin = 3/5, cos = 4/5, tan = 3/4.
6. Opposite 11.47, adjacent 16.38.
7. tan⁻¹(0.7) ≈ 35.0°.
8. (a) legs 5 and 5√3, hypotenuse 10. (b) legs 6√2 each.
9. sin 25° = cos 65°. cos θ = 12/13, tan θ = 5/12.
10. ½(10)(14) sin 30° = 35.
11. h = 40 tan 35° ≈ 28.0 m.
12. Height 6 sin 70° ≈ 5.64 m; distance 6 cos 70° ≈ 2.05 m.
13. sin θ = 1.2/10 = 0.12 → θ ≈ 6.9°.
14. h/18 = 1.7/2.5 → h = 12.24 m.
15. C = 75°. b = 12 sin 65°/sin 40° ≈ 16.92; c = 12 sin 75°/sin 40° ≈ 18.03.
16. c² = 64 + 121 − 88 = 97, c ≈ 9.85. For 5, 6, 7 the largest angle is opposite 7: cos C = 0.2, C ≈ 78.5°.
17. Right angle at C, altitude CD.
   - △ACD ∼ △ABC (shared ∠A, right angles) gives AC/AB = AD/AC → AC² = AD·AB.
   - △CBD ∼ △ABC (shared ∠B) gives BC/AB = DB/BC → BC² = DB·AB.
   - Add: AC² + BC² = AB(AD + DB) = AB².
18. Since OP′ = k·OP and OQ′ = k·OQ, OP′/OP = OQ′/OQ = k and ∠O is shared, so △OP′Q′ ∼ △OPQ (SAS∼). Hence P′Q′/PQ = k and ∠OP′Q′ ≅ ∠OPQ, which are corresponding angles for lines P′Q′ and PQ cut by transversal OP, so P′Q′ ∥ PQ.
19. With base distance split x (from left wall) and y: h/12 = y/(x + y) and h/20 = x/(x + y) (similar triangles). Adding gives h/12 + h/20 = 1 → h(5 + 3)/60 = 1 → h = 7.5 ft.
20. sin B = 10 sin 40°/8 ≈ 0.803 → B ≈ 53.5° or 126.5°; both leave a positive third angle (86.5° or 13.5°), so **two** triangles.
21. AD/DB = 2/3 and AE/EC = 3/4.5 = 2/3. Equal, so DE ∥ BC (converse of BPT).
22. x/(x − 2) = (x + 2)/(x − 1) → x² − x = x² − 4 → x = 4.
23. 8 · √(121/64) = 11 cm.
24. 7² + 24² = 625 = 25²: yes, right angle opposite 25. For 6, 7, 9: 36 + 49 = 85 ≠ 81, not right (85 > 81, so acute).
25. 3/4 + 1/4 = 1.
26. Legs 4, 3, hypotenuse 5: sin A = 4/5, cos A = 3/5, sec A = 5/3.
27. (5/4 + 4·4/3 − 1)/1 = 5/4 + 16/3 − 1 = 67/12.
28. tan 83° = cot 7°, tan 67° = cot 23°, so the product = 1 · 1 · √3 = √3.
29. LHS = (1/cos A)(1 − sin A)(1 + sin A)/cos A = (1 − sin²A)/cos²A = 1.
30. Expand: sin²θ + 2 + cosec²θ + cos²θ + 2 + sec²θ = 1 + 4 + (1 + cot²θ) + (1 + tan²θ) = 7 + tan²θ + cot²θ.
31. See the proof in Section 60.7 (altitudes plus AA similarity).
32. Altitude ratio = side ratio = √(49/81) = 7/9; 4.5 × 7/9 = 3.5 cm.
33. See Section 60.7: build a right triangle with the same two shorter sides and apply SSS.
34. LHS = [(sin A + cos A − 1)/sin A]·[(cos A + sin A + 1)/cos A] = [(sin A + cos A)² − 1]/(sin A cos A) = 2 sin A cos A/(sin A cos A) = 2.
35. Right angles at D give BD/AD = AD/DC with ∠ADB = ∠CDA = 90°, so △DBA ∼ △DAC (SAS∼). Then ∠BAD = ∠ACD, and ∠BAC = ∠BAD + ∠DAC = ∠ACD + ∠DAC = 90° (angle sum of △ADC).
36. Diagonals of a rhombus bisect at right angles: with half-diagonals p, q, side² = p² + q². So 4 side² = 4p² + 4q² = (2p)² + (2q)² = d₁² + d₂².
