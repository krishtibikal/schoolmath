# Chapter 90 — Law of Sines and Cosines; Polar Coordinates
*Grade 12 Precalculus*

## Learning Goals
By the end of this chapter you will be able to:
- Solve any triangle using the Law of Sines and the Law of Cosines, and choose the right law from the given data.
- Recognize and resolve the ambiguous (SSA) case, including the case analysis for all values of a.
- Prove both laws and Heron's formula, and find the circumradius R from a/sin A = 2R.
- Find triangle area with ½ab sin C and Heron's formula.
- Solve applied problems: surveying, navigation, forces, and heights and distances.
- Plot points in polar coordinates and convert between polar and rectangular forms.
- Convert equations between polar and rectangular form, including lines and circles.
- Test polar curves for symmetry and graph circles, limaçons, cardioids, roses and lemniscates.
- Find intersections of polar curves, including pole intersections.

## Vocabulary
**oblique triangle**, **Law of Sines**, **Law of Cosines**, **ambiguous case**, **circumradius**, **Heron's formula**, **semiperimeter**, **polar coordinates**, **pole**, **polar axis**, **radius r**, **cardioid**, **limaçon**, **rose curve**, **lemniscate**, **symmetry test**.

---

## 90.1 The Law of Sines
In any triangle ABC with sides a, b, c opposite angles A, B, C:

**a / sin A = b / sin B = c / sin C = 2R**

where R is the circumradius (the radius of the circle through the three vertices).

![Law of Sines](assets/ch090-sines.svg)

**Why it works:** Drop the altitude h from C. Then h = b sin A and h = a sin B, so b sin A = a sin B, which gives a/sin A = b/sin B. Use another altitude for the third ratio. (The common value equals 2R: in the circumscribed circle, a chord a subtends an inscribed angle A, and a = 2R sin A. For a right triangle with hypotenuse c and A the angle opposite a, sin A = a/c, so the hypotenuse is a diameter, 2R = c.)

Use it for **AAS, ASA** (two angles and a side) and **SSA** (two sides and a non-included angle).

**Example 90.1 (AAS).** A = 40°, B = 60°, a = 12. Then C = 180° − 100° = 80°.
b = 12 sin 60° / sin 40° ≈ **16.17**; c = 12 sin 80° / sin 40° ≈ **18.39**.

**Example 90.2 (ASA).** A = 50°, B = 70°, c = 10.

- C = 60°.
- a = 10 sin 50°/sin 60° ≈ **8.85**, b = 10 sin 70°/sin 60° ≈ **10.85**.

### The ambiguous case (SSA)
Given angle A and sides a (opposite) and b, let h = b sin A. The sine of an angle cannot distinguish θ from 180° − θ, so the data may fit two triangles.

![Ambiguous case](assets/ch090-ambiguous.svg)

For acute A:
- a < h: **no** triangle.
- a = h: **one** (right) triangle.
- h < a < b: **two** triangles.
- a ≥ b: **one** triangle.
If A is obtuse (or right): one triangle if a > b, otherwise none.

**Example 90.3.** A = 30°, a = 7, b = 10. h = 10 sin 30° = 5 < 7 < 10, so two triangles.
sin B = 10 sin 30° / 7 = 0.7143 → B ≈ 45.58° or B = 180° − 45.58° = 134.42°.
- Triangle 1: B = 45.58°, C = 104.42°, c = 7 sin 104.42°/ sin 30° ≈ **13.56**.
- Triangle 2: B = 134.42°, C = 15.58°, c = 7 sin 15.58°/ sin 30° ≈ **3.76**.
(Check triangle 2: A + B = 164.42° < 180°, so it is valid.)

**Example 90.4.** A = 40°, a = 12, b = 15.

- h = 15 sin 40° ≈ 9.64 < 12 < 15: two triangles.
- Angles: B = 53.46° or 126.54°.
- Third angle: C = 86.54° or 13.46°.
- Third side: c = 18.63 or 4.35.

**Example 90.5 (one solution).** A = 40°, a = 12, b = 8: a ≥ b, so exactly one triangle.

- sin B = 8 sin 40°/12 = 0.4285, B ≈ 25.37° (the obtuse option 154.63° would make A + B > 180°).
- C ≈ 114.63°.

**Example 90.6 (application).** Points A and B on a shore are 200 m apart. A tree C across a lake is sighted with ∠A = 65°, ∠B = 48°.

- Third angle: ∠C = 67°.
- Side AC = 200 sin 48°/sin 67° ≈ **161.5 m**.
- Side BC = 200 sin 65°/sin 67° ≈ **196.9 m**.

---

## 90.2 The Law of Cosines
**c² = a² + b² − 2ab cos C** (and cyclic versions for a² and b²).

![Law of Cosines](assets/ch090-cosines.svg)

**Why it works:** Place C at the origin with side CB along the x-axis: B = (a, 0), A = (b cos C, b sin C). Then c² = (b cos C − a)² + (b sin C)² = b² − 2ab cos C + a². If C = 90° the middle term vanishes: the Pythagorean Theorem. If C is acute the third side is shorter than √(a² + b²); if C is obtuse it is longer.

Use it for **SAS** (find the third side) and **SSS** (find an angle: cos C = (a² + b² − c²)/(2ab)).

**Example 90.7 (SAS).** a = 8, b = 11, C = 60°: c² = 64 + 121 − 2(8)(11)(½) = 97 → **c ≈ 9.85**.

**Example 90.8 (SSS).** Sides 7, 9, 12. Find the largest angle (opposite 12):
cos C = (49 + 81 − 144)/(2·7·9) = −14/126 = −0.1111 → **C ≈ 96.38°**.
Then cos A = (81 + 144 − 49)/(2·9·12) = 0.8148 → A ≈ 35.43°, and B = 180° − 35.43° − 96.38° ≈ 48.19°.
(Find the largest angle first: its cosine tells you whether the triangle is obtuse, and the Law of Sines then cannot mislead you about an obtuse/acute choice.)

**Example 90.9 (application).** Two ships leave port. Ship A sails 60 km, ship B sails 45 km, and the angle between their paths is 100°.

- Law of Cosines: d² = 60² + 45² − 2(60)(45)cos 100° = 5625 + 937.7 ≈ 6562.7 → **d ≈ 81.0 km**.
- Note: cos 100° is negative, so the distance exceeds what a right angle would give.

**Example 90.10 (navigation).** A plane flies 300 km on one heading, turns 50° (so the angle between the legs inside the path is 130°), and flies 400 km.

- Distance from start: d² = 300² + 400² − 2(300)(400)cos 130° ≈ 404,267 → **d ≈ 635.8 km**.

**Example 90.11 (median).** Triangle with sides 5, 7, 8.

- The median to the side 8 has length m = ½√(2·5² + 2·7² − 8²) = ½√84 = √21 ≈ **4.58** (apply the Law of Cosines to the two halves, or use Apollonius' theorem).

**Example 90.12 (parallelogram).** A parallelogram with sides 6 and 8 and angle 60°:

- Short diagonal: √(36 + 64 − 48) = √52 ≈ 7.21.
- Long diagonal: √(36 + 64 + 48) = √148 ≈ 12.17. = √148 ≈ 12.17.

---

## 90.3 Area of a Triangle
- **Area = ½ab sin C** (two sides and the included angle).
- **Heron's formula:** with semiperimeter s = (a + b + c)/2, **Area = √(s(s − a)(s − b)(s − c))**.
- Area = abc/(4R) and Area = r·s (r = inradius).

**Example 90.13.** Sides 8 and 11 with included angle 60°: Area = ½(8)(11)sin 60° = 44·(√3/2) = 22√3 ≈ **38.11**.
**Example 90.14.** Sides 7, 9, 12: s = 14; Area = √(14·7·5·2) = √980 ≈ **31.30**. Then R = abc/(4K) = 756/125.2 ≈ 6.04 and r = K/s ≈ 2.24.
**Example 90.15 (13-14-15).** s = 21; Area = √(21·8·7·6) = **84**. The altitude to the side 14 is 2·84/14 = **12**.

### Proof of Heron's formula
![Heron's formula derivation](assets/ch090-heron.svg)

From the Law of Cosines, cos C = (a² + b² − c²)/(2ab). Then
sin²C = 1 − cos²C = (1 − cos C)(1 + cos C) = [(c² − (a − b)²)/(2ab)]·[((a + b)² − c²)/(2ab)] = [(c − a + b)(c + a − b)(a + b − c)(a + b + c)]/(4a²b²).
With s = (a + b + c)/2 each factor is 2(s − a), 2(s − b), 2(s − c), 2s, so sin²C = 16s(s−a)(s−b)(s−c)/(4a²b²) and
Area = ½ab sin C = ¼·√(16 s(s−a)(s−b)(s−c)) = √(s(s−a)(s−b)(s−c)). ∎

**Example 90.16 (application).** A triangular lot has sides 120 ft and 150 ft with a 75° included angle.

- Area: ½(120)(150) sin 75° ≈ **8,693 ft²**.
- Third side: √(120² + 150² − 2(120)(150)cos 75°) ≈ **166.1 ft**.

---

## 90.4 Polar Coordinates
A point P is described by (r, θ): r is its signed distance from the **pole** (origin) and θ the angle from the **polar axis** (positive x-axis). A negative r means going in the direction opposite to θ. Representations are not unique: (r, θ) = (r, θ + 2π) = (−r, θ + π). The pole is (0, θ) for every θ.

![Polar points](assets/ch090-polar-points.svg)

### Conversions
![Conversion triangle](assets/ch090-convert.svg)

Polar → rectangular: x = r cos θ, y = r sin θ.
Rectangular → polar: r = √(x² + y²), tan θ = y/x (choose θ in the correct quadrant).

**Example 90.17.** (4, 120°) → x = 4 cos 120° = −2, y = 4 sin 120° = 2√3 ≈ 3.46. Point **(−2, 2√3)**.
**Example 90.18.** (−3, 3) → r = √18 = 3√2; the point is in QII so θ = 135°. Polar **(3√2, 135°)**.
**Example 90.19.** (5, 210°) → (5 cos 210°, 5 sin 210°) = (−4.33, −2.50).
**Example 90.20.** (−2, 5π/6) → (−2 cos 5π/6, −2 sin 5π/6) = **(√3, −1)**: the negative r sends the point to the opposite side.

- The same point is (2, −π/6).

### Distance between polar points
d² = r₁² + r₂² − 2r₁r₂ cos(θ₁ − θ₂) (the Law of Cosines at the pole).
**Example 90.21.** (3, 20°) and (5, 80°): d² = 9 + 25 − 30 cos 60° = 19 → **d ≈ 4.36**.

### Equations: polar ↔ rectangular
Use r² = x² + y², x = r cos θ, y = r sin θ, tan θ = y/x.

**Example 90.22.** Convert r = 4 cos θ. Multiply by r: r² = 4r cos θ → x² + y² = 4x → (x − 2)² + y² = 4, a circle of radius 2 centered at (2, 0).
**Example 90.23.** x² + y² = 9 becomes r = 3; the line y = x becomes θ = π/4.
**Example 90.24 (lines).** The vertical line x = 3 becomes r cos θ = 3, i.e. r = 3 sec θ. A general line is r cos(θ − α) = p, with p the distance from the pole and α the direction of the perpendicular (this is the "normal form": x cos α + y sin α = p).
**Example 90.25.** Convert r = 2/(1 − cos θ) → r − r cos θ = 2 → √(x² + y²) = x + 2 → x² + y² = x² + 4x + 4 → y² = 4x + 4, a parabola (conic with focus at the pole).

### Polar graphs and symmetry
Make a table of r for key angles, then plot. Symmetry saves work:
- Replace θ by −θ and the equation is unchanged → symmetric about the polar axis (x-axis).
- Replace θ by π − θ unchanged → symmetric about the line θ = π/2 (y-axis).
- Replace r by −r unchanged → symmetric about the pole.
(Passing a test proves symmetry; failing one does not disprove it, because points have many names.)

**Example 90.26 (cardioid).** r = 1 + cos θ: r = 2 at θ = 0, r = 1 at 90°, r = 0 at 180° (a cusp at the pole), r = 1 at 270°.

- cos(−θ) = cos θ, so the curve is symmetric about the polar axis.

![Cardioid](assets/ch090-cardioid.svg)

**Gallery of polar families** (a, b > 0):
- Circles: r = a cos θ, r = a sin θ (diameter a through the pole).
- Limaçons: r = a ± b cos θ or a ± b sin θ. If a = b a cardioid; if a/b < 1 an inner loop; if 1 < a/b < 2 a dimple; if a/b ≥ 2 convex.
- Roses: r = a cos nθ or a sin nθ has **n petals** if n is odd and **2n petals** if n is even; petal length a.
- Lemniscates: r² = a² cos 2θ (a figure-eight).
- Spirals: r = aθ (Archimedes).

![Gallery of polar curves](assets/ch090-gallery.svg)

**Example 90.27 (rose).** r = 3 sin 2θ has 4 petals of length 3; the tips are at θ = π/4, 3π/4, 5π/4, 7π/4 (where |sin 2θ| = 1).

- r = sin 5θ has 5 petals.

**Example 90.28 (limaçon with inner loop).** r = 1 + 2cos θ has r = 0 when cos θ = −1/2 (θ = 2π/3, 4π/3).

- Between these angles r < 0, which draws the small inner loop.

### Intersections of polar curves
Solve the two equations simultaneously, **and** check the pole separately, because the pole lies on a curve at different θ-values.

![Circle meeting a four-petal rose](assets/ch090-circle4.svg)

**Example 90.29.** r = 1 + cos θ and r = 1. cos θ = 0, so θ = 90°, 270°: the points (0, 1) and (0, −1) in rectangular coordinates. The pole is not on r = 1.
**Example 90.30.** r = sin θ and r = cos θ: tan θ = 1, θ = π/4, giving (√2/2, π/4). The pole is on both curves (θ = 0 for r = sin θ, θ = π/2 for r = cos θ), so the pole is a second intersection.
**Example 90.31.** r = 1 + sin θ and r = 1 − sin θ: sin θ = 0, so θ = 0 and π give (1, 0) and (1, π) → (1, 0) and (−1, 0).

- The pole is also on both curves (θ = 3π/2 and θ = π/2).
- Three intersections in total.

---

## Common Mistakes
1. Forgetting the second triangle in the SSA case, or accepting a B that makes the angle sum exceed 180°.
2. Rounding intermediate values too early (carry 4+ digits).
3. Using the Law of Sines when SAS or SSS is given. Use cosines.
4. Calculator in the wrong mode (degrees vs. radians).
5. Using θ = arctan(y/x) blindly: (−3, 3) gives −45°, but the point lies at 135°.
6. Thinking the polar representation of a point is unique, and so missing intersections at the pole.
7. Mixing up Heron's s (semiperimeter) with the perimeter.
8. Counting petals wrongly: r = sin 4θ has 8 petals, not 4.
9. Taking a symmetry test failure as proof there is no symmetry.

---

## Practice Sets

### Level A — Skills
1. Solve the triangle with A = 40°, B = 60°, a = 12.
2. Solve all triangles with A = 30°, a = 7, b = 10.
3. Find c if a = 8, b = 11, C = 60°.
4. Find the three angles of the triangle with sides 7, 9, 12.
5. Find the area of (a) a triangle with sides 8, 11 and included angle 60°; (b) the 7-9-12 triangle.
6. Convert (4, 120°) to rectangular and (−3, 3) to polar with r > 0, 0° ≤ θ < 360°.
7. Convert r = 4 cos θ to rectangular form.
8. Convert x² + y² = 9 and y = x to polar equations.
9. Evaluate r = 1 + cos θ at θ = 0, 90°, 180°.
10. Solve the triangle with A = 50°, B = 70°, c = 10.
11. Find the angles of the triangle with sides 5, 6, 7.
12. Convert (−2, 5π/6) to rectangular coordinates and give another polar name for the same point.
13. Convert x = 3 and y = −2 to polar equations.

### Level B — Applications
14. Two ships sail 60 km and 45 km from the same port with 100° between their paths. How far apart are they?
15. From points 200 m apart on a shore, a tree across a lake makes angles 65° and 48° with the baseline. Find both distances to the tree.
16. A triangular lot has sides of 120 ft and 150 ft with a 75° angle between. Find its area and third side.
17. Convert the polar point (5, 210°) to rectangular coordinates.
18. A radar shows a plane at r = 30 km, θ = 60° (measured from east). Give its rectangular position.
19. Show that r = 2 sin θ is a circle and give its center and radius.
20. How many petals do r = sin 5θ and r = cos 4θ have?
21. Triangle with A = 40°, a = 12, b = 15: how many triangles? Solve each.
22. A plane flies 300 km, turns so that the angle between the two legs is 130°, then flies 400 km. How far is it from its start?
23. A triangle has sides 13, 14, 15. Find its area and the altitude onto the side 14.
24. A parallelogram has sides 6 and 8 with a 60° angle. Find both diagonals.
25. Find the length of the median to the side of length 8 in the triangle with sides 5, 7, 8.
26. Find the circumradius R of the 7-9-12 triangle.
27. Test r = 2 + 2cos θ and r = 3 sin 2θ for symmetry (polar axis, θ = π/2, pole).

### Level C — Challenge / HOTS
28. Prove the Law of Cosines using coordinates (as in 58.2).
29. A = 40° and b = 10. For which values of a are there 0, 1 or 2 triangles?
30. Find the intersection points of r = 1 + cos θ and r = 1.
31. Find the distance between the polar points (3, 20°) and (5, 80°).
32. Find all intersections of r = sin θ and r = cos θ, and of r = 1 + sin θ and r = 1 − sin θ (including the pole).
33. Convert r = 2/(1 − cos θ) to rectangular form and identify the curve.
34. Prove the projection formula a = b cos C + c cos B and use it to derive the Law of Cosines.
35. Prove that in any triangle a/sin A = 2R. (Hint: draw the diameter through B.)
36. Show that the area of a triangle with sides 7, 9, 12 equals r·s, where r is the inradius, and compute r.

---

## Chapter Summary
- Law of Sines: a/sin A = b/sin B = c/sin C = 2R (AAS, ASA, SSA).
- Law of Cosines: c² = a² + b² − 2ab cos C (SAS, SSS).
- SSA can give 0, 1, or 2 triangles; compare a with h = b sin A.
- Area = ½ab sin C, Heron's formula, abc/(4R), r·s.
- Polar ↔ rectangular: x = r cos θ, y = r sin θ; r² = x² + y².
- Polar curves: circles, limaçons, cardioids, roses (n or 2n petals), lemniscates; test symmetry; always check the pole when finding intersections.

---

## Answer Key
1. C = 80°, b ≈ 16.17, c ≈ 18.39.
2. Triangle 1: B ≈ 45.58°, C ≈ 104.42°, c ≈ 13.56. Triangle 2: B ≈ 134.42°, C ≈ 15.58°, c ≈ 3.76.
3. c ≈ 9.85.
4. ≈ 35.43°, 48.19°, 96.38° (opposite 7, 9, 12).
5. (a) 22√3 ≈ 38.11 (b) √980 ≈ 31.30.
6. (−2, 2√3) ≈ (−2, 3.46); (3√2, 135°).
7. (x − 2)² + y² = 4.
8. r = 3; θ = π/4 (45°).
9. 2, 1, 0.
10. C = 60°, a ≈ 8.85, b ≈ 10.85.
11. A ≈ 44.42° (opposite 5), B ≈ 57.12° (opposite 6), C ≈ 78.46° (opposite 7).
12. (√3, −1); also (2, −π/6) or (2, 11π/6).
13. x = 3 → r cos θ = 3 (r = 3 sec θ); y = −2 → r sin θ = −2 (r = −2 csc θ).
14. ≈ 81.0 km.
15. AC ≈ 161.5 m, BC ≈ 196.9 m.
16. Area ≈ 8,693 ft²; third side ≈ 166.1 ft.
17. ≈ (−4.33, −2.50).
18. (15, 15√3) ≈ (15, 25.98) km.
19. r² = 2r sin θ → x² + y² = 2y → x² + (y − 1)² = 1: center (0, 1), radius 1.
20. 5 petals; 8 petals.
21. h ≈ 9.64 < 12 < 15, two triangles: B ≈ 53.46°, C ≈ 86.54°, c ≈ 18.63; or B ≈ 126.54°, C ≈ 13.46°, c ≈ 4.35.
22. ≈ 635.8 km.
23. Area 84; altitude 12.
24. √52 ≈ 7.21 and √148 ≈ 12.17.
25. √21 ≈ 4.58.
26. K = √980 ≈ 31.30, R = abc/(4K) = 756/125.2 ≈ 6.04. Check: 12/sin 96.38° ≈ 12.07 = 2R.
27. r = 2 + 2cos θ: symmetric about the polar axis only. r = 3 sin 2θ: θ → π − θ gives −r (direct test fails), but (−r, −θ) is the same point as (r, π − θ), so the curve is symmetric about the line θ = π/2; likewise about the polar axis, and since θ → θ + π leaves r unchanged, about the pole too.
28. See Section 90.2.
29. h = 10 sin 40° ≈ 6.43. None if a < 6.43; one if a = 6.43 or a ≥ 10; two if 6.43 < a < 10.
30. 1 + cos θ = 1 → cos θ = 0 → θ = 90°, 270°: points (1, 90°) and (1, 270°), i.e., (0, 1) and (0, −1).
31. d² = 9 + 25 − 30 cos 60° = 19 → d ≈ 4.36.
32. r = sin θ and r = cos θ: (√2/2, π/4) and the pole. r = 1 ± sin θ: (1, 0), (1, π) (i.e. (±1, 0)) and the pole.
33. y² = 4x + 4, a parabola with vertex (−1, 0) and focus at the origin.
34. Drop the altitude from A to BC: the foot divides a into c cos B and b cos C, so a = b cos C + c cos B. Multiply by a: a² = ab cos C + ac cos B. Likewise b² = ab cos C + bc cos A, c² = ac cos B + bc cos A. Then a² + b² − c² = 2ab cos C, the Law of Cosines. ∎
35. Let BD be the diameter through B of the circumscribed circle. Angle BCD = 90° and ∠BDC = ∠A (same arc BC). In the right triangle BCD, sin A = a/(2R). ∎
36. s = 14, K = √980 ≈ 31.30, r = K/s ≈ 2.24.
