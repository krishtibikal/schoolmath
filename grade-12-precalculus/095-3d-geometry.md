# Chapter 95 — Three-Dimensional Geometry: Lines and Planes
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Use direction cosines and direction ratios of a line in space.
- Write the equation of a line in vector and Cartesian (symmetric) form, through a point with a given direction or through two points.
- Find the angle between two lines and test for parallel and perpendicular lines.
- Find the shortest distance between two skew lines and between two parallel lines, and decide when two lines are coplanar.
- Write the equation of a plane in normal, general, intercept, three-point and "through an intersection" forms.
- Find the angle between two planes, and between a line and a plane.
- Find the distance from a point to a plane, the foot of a perpendicular and the image of a point.
- Find where a line meets a plane.

## Vocabulary
**direction cosines**, **direction ratios**, **vector equation of a line**, **Cartesian (symmetric) equation**, **skew lines**, **coplanar lines**, **shortest distance**, **normal vector**, **plane**, **intercept**, **angle between planes**, **foot of the perpendicular**, **image (reflection)**.

**Notation.** Vectors are in bold; (a, b, c) means ai + bj + ck. For a line, **b** is its direction vector; for a plane, **n** is its normal vector. Everything here builds on dot and cross products from Chapter 94.

---

## 95.1 Direction Cosines and Direction Ratios of a Line
A directed line through the origin making angles α, β, γ with the axes has direction cosines **l = cos α, m = cos β, n = cos γ**, with l² + m² + n² = 1. Any numbers a, b, c proportional to (l, m, n) are **direction ratios**:

**l = a/√(a² + b² + c²), m = b/√(…), n = c/√(…).**

The direction ratios of the line through P(x₁,y₁,z₁) and Q(x₂,y₂,z₂) are **(x₂ − x₁, y₂ − y₁, z₂ − z₁)**. A line has two sets of direction cosines (a direction and its opposite): (l, m, n) and (−l, −m, −n); parallel lines have proportional direction ratios.

**Example 95.1.** The line through P(2,3,1) and Q(4,1,4) has direction ratios (2, −2, 3), magnitude √17, so direction cosines (2/√17, −2/√17, 3/√17).

---

## 95.2 Equation of a Line
### Vector form
A line through the point A (position vector **a**) parallel to the vector **b** is

**r = a + λb, λ real.**

![Vector equation of a line](assets/ch095-line.svg)

Each real λ gives one point R on the line; λ = 0 gives A itself.

### Cartesian (symmetric) form
With A(x₁, y₁, z₁) and direction ratios (a, b, c), eliminating λ from x = x₁ + λa, y = y₁ + λb, z = z₁ + λc gives

**(x − x₁)/a = (y − y₁)/b = (z − z₁)/c.**

(If a denominator is 0, that numerator is 0: for example (x−1)/0 = (y−2)/3 = (z−3)/4 means x = 1.)

### Line through two points
For A(x₁,y₁,z₁), B(x₂,y₂,z₂): **(x − x₁)/(x₂ − x₁) = (y − y₁)/(y₂ − y₁) = (z − z₁)/(z₂ − z₁)**, in vector form r = a + λ(b − a).

**Example 95.2.** Line through (1,2,3) parallel to 2i − j + 2k.
*Solution.* Vector: r = (i + 2j + 3k) + λ(2i − j + 2k). Cartesian: **(x − 1)/2 = (y − 2)/(−1) = (z − 3)/2**.

**Example 95.3.** Line through P(2,3,1) and Q(4,1,4).
*Solution.* Direction (2, −2, 3). **(x − 2)/2 = (y − 3)/(−2) = (z − 1)/3**, i.e. r = (2,3,1) + λ(2,−2,3).

**Example 95.4.** Convert (x + 3)/2 = (y − 4)/5 = (z + 8)/6 to vector form.
*Solution.* Point (−3, 4, −8), direction (2, 5, 6): r = (−3i + 4j − 8k) + λ(2i + 5j + 6k).

**Example 95.5.** Does (3, 4, 5) lie on r = (1,2,3) + λ(1,1,1)?
*Solution.* 1 + λ = 3 gives λ = 2; then 2 + 2 = 4 ✓ and 3 + 2 = 5 ✓. **Yes**, at λ = 2.

**Example 95.6 (the axes).** The x-axis is r = λi, i.e. (x − 0)/1 = (y − 0)/0 = (z − 0)/0.

**Example 95.7 (line as an intersection of planes).** The line (x − 5)/4 = (y − 1)/(−1) = z/(−3) is the intersection of the planes x + y + z = 6 and 2x − y + 3z = 9.

- Check: (5, 1, 0) and (9, 0, −3) both satisfy both equations, and the direction (4, −1, −3) is perpendicular to both normals (1,1,1) and (2,−1,3): 4 − 1 − 3 = 0 ✓ and 8 + 1 − 9 = 0 ✓.
- In general the direction of the line of intersection is **n₁ × n₂** = (4, −1, −3).

---

## 95.3 Angle Between Two Lines
For lines with direction vectors **b₁ = (a₁, b₁, c₁)** and **b₂ = (a₂, b₂, c₂)** the angle θ between them (taken acute, 0° ≤ θ ≤ 90°) satisfies

**cos θ = |b₁ · b₂| / (|b₁||b₂|) = |a₁a₂ + b₁b₂ + c₁c₂| / (√(a₁² + b₁² + c₁²) √(a₂² + b₂² + c₂²)).**

- **Perpendicular:** a₁a₂ + b₁b₂ + c₁c₂ = 0.
- **Parallel:** a₁/a₂ = b₁/b₂ = c₁/c₂ (i.e. b₁ × b₂ = 0).

For skew lines the "angle between them" is defined as the angle between lines through any one point parallel to each.

**Example 95.8.** Find the angle between (x−1)/1 = (y−2)/2 = (z−3)/2 and (x−4)/2 = y/(−1) = (z+1)/2.
*Solution.* b₁ = (1,2,2), b₂ = (2,−1,2); b₁ · b₂ = 2 − 2 + 4 = 4; |b₁| = |b₂| = 3. cos θ = 4/9, **θ ≈ 63.6°**.

**Example 95.9.** Show that the lines with direction ratios (1, 2, 3) and (3, 3, −3) are perpendicular.
*Solution.* 3 + 6 − 9 = 0 ✓.

---

## 95.4 Shortest Distance Between Two Lines
Two lines in space are **coplanar** if they intersect or are parallel; otherwise they are **skew** (not parallel, never meet).

### Skew lines
Let l₁: **r = a₁ + λb₁** and l₂: **r = a₂ + μb₂**. The shortest distance is along the **common perpendicular**, which has direction **b₁ × b₂**.

![Skew lines and shortest distance](assets/ch095-skew.svg)

The distance is the length of the projection of **a₂ − a₁** (the vector joining the two base points) onto that common perpendicular direction:

**d = |(a₂ − a₁) · (b₁ × b₂)| / |b₁ × b₂|.**

In Cartesian form this is the absolute value of the 3×3 determinant |x₂−x₁ y₂−y₁ z₂−z₁; a₁ b₁ c₁; a₂ b₂ c₂| divided by √((b₁c₂ − b₂c₁)² + (c₁a₂ − c₂a₁)² + (a₁b₂ − a₂b₁)²).

**Lines are coplanar ⇔ d = 0 ⇔ [a₂ − a₁, b₁, b₂] = 0.**

### Parallel lines
If both lines have the same direction **b**: r = a₁ + λb and r = a₂ + μb,

**d = |b × (a₂ − a₁)| / |b|.**

(It is the height of the parallelogram with sides b and a₂ − a₁.)

**Example 95.10.** Find the shortest distance between r = (i + j) + λ(2i − j + k) and r = (2i + j − k) + μ(3i − 5j + 2k).
*Solution.*

- b₁ × b₂ = (−1·2 − 1·(−5), −(2·2 − 1·3), 2·(−5) − (−1)(3)) = (3, −1, −7); |b₁ × b₂| = √59.
- a₂ − a₁ = (1, 0, −1).
- (a₂ − a₁) · (b₁ × b₂) = 3 + 0 + 7 = 10.
- **d = 10/√59 ≈ 1.30**.

**Example 95.11.** Lines r = (1,2,3) + λ(1,2,2) and r = (4,0,−1) + μ(2,−1,2).
*Solution.* b₁ × b₂ = (6, 2, −5), |b₁ × b₂| = √65; a₂ − a₁ = (3, −2, −4); dot = 18 − 4 + 20 = 34. **d = 34/√65 ≈ 4.22**.

**Example 95.12.** Distance between the parallel lines r = (i + 2j − 4k) + λ(2i + 3j + 6k) and r = (3i + 3j − 5k) + μ(2i + 3j + 6k).
*Solution.*

- b = (2,3,6), |b| = 7; a₂ − a₁ = (2, 1, −1).
- b × (a₂ − a₁) = (3·(−1) − 6·1, −(2·(−1) − 6·2), 2·1 − 3·2) = (−9, 14, −4); magnitude √(81 + 196 + 16) = √293.
- **d = √293/7 ≈ 2.45**.

**Example 95.13 (coplanar lines).** l₁: r = (−1,−1,−1) + s(3,5,7) and l₂: r = (2,4,6) + t(1,2,3).

- Cross product: b₁ × b₂ = (5·3 − 7·2, −(3·3 − 7·1), 3·2 − 5·1) = (1, −2, 1).
- Difference: a₂ − a₁ = (3, 5, 7).
- Dot product: 3 − 10 + 7 = 0.
- Conclusion: the lines are **coplanar**.
- They are not parallel, so they intersect: s = 1, t = 0 gives the point (2, 4, 6) on both.

---

## 95.5 Equation of a Plane
A plane is determined by a point and a **normal** vector **n**. A point R with position vector **r** lies on the plane through A (position **a**) iff AR ⊥ n:

**(r − a) · n = 0, i.e. r · n = a · n.**

### Normal form
If **n̂** is the **unit** normal and **d ≥ 0** the perpendicular distance from the origin,

**r · n̂ = d.**

![Normal form of a plane](assets/ch095-plane.svg)

In coordinates, with direction cosines (l, m, n) of the normal: **lx + my + nz = d.** To convert Ax + By + Cz = D: divide by √(A² + B² + C²) (choose the sign so the right side is ≥ 0).

### General form
**Ax + By + Cz + D = 0**, where **(A, B, C)** is a normal vector (direction ratios of the normal).

### Plane through a point with a given normal
**A(x − x₁) + B(y − y₁) + C(z − z₁) = 0.**

### Intercept form
A plane with intercepts a, b, c on the axes: **x/a + y/b + z/c = 1.**

### Plane through three non-collinear points
For A, B, C: normal **n = AB × AC**, then (r − a) · n = 0. Equivalent determinant: |x−x₁ y−y₁ z−z₁; x₂−x₁ y₂−y₁ z₂−z₁; x₃−x₁ y₃−y₁ z₃−z₁| = 0.

### Plane through the intersection of two planes
The plane **(A₁x + B₁y + C₁z + D₁) + λ(A₂x + B₂y + C₂z + D₂) = 0** contains the whole line where the two planes meet. Choose λ to satisfy an extra condition.

**Example 95.14.** Plane through (1, 2, 3) with normal 2i − j + 2k.
*Solution.*

- 2(x − 1) − (y − 2) + 2(z − 3) = 0, i.e. **2x − y + 2z = 6**.
- Divide by |n| = 3: (2/3)x − (1/3)y + (2/3)z = 2.
- The plane is at distance **2** from the origin.

**Example 95.15.** Plane with intercepts 1, 2, 3.
*Solution.* x/1 + y/2 + z/3 = 1, i.e. **6x + 3y + 2z = 6**.

**Example 95.16.** Plane through A(1,1,0), B(1,2,1), C(−2,2,−1).
*Solution.*

- AB = (0,1,1), AC = (−3,1,−1).
- n = AB × AC = (1·(−1) − 1·1, −(0·(−1) − 1·(−3)), 0·1 − 1·(−3)) = (−2, −3, 3).
- Plane: −2x − 3y + 3z = −5, i.e. **2x + 3y − 3z = 5**.
- Check C: −4 + 6 + 3 = 5 ✓.

**Example 95.17.** Plane through the intersection of x + y + z − 6 = 0 and 2x + 3y + 4z + 5 = 0 and through (1,1,1).
*Solution.*

- (x + y + z − 6) + λ(2x + 3y + 4z + 5) = 0.
- At (1,1,1): (−3) + λ(14) = 0, so λ = 3/14.
- Multiply by 14: 14(x + y + z − 6) + 3(2x + 3y + 4z + 5) = **20x + 23y + 26z − 69 = 0**.

**Example 95.18 (parallel and perpendicular planes).** Planes with normals n₁ and n₂ are **parallel** iff n₁ ∥ n₂ and **perpendicular** iff n₁ · n₂ = 0.

- The plane parallel to 2x − y + 2z = 6 through (3, 1, 1) is 2x − y + 2z = 7 (the same normal, with the constant from the point: 6 − 1 + 2 = 7).

---

## 95.6 Angle Between Two Planes
The angle between planes is the angle between their normals (acute version):

**cos θ = |n₁ · n₂| / (|n₁||n₂|).**

![Angle between two planes](assets/ch095-planes.svg)

**Example 95.19.** Planes 2x + y − 2z = 5 and 3x − 6y − 2z = 7.
*Solution.* n₁ = (2,1,−2), n₂ = (3,−6,−2). n₁ · n₂ = 6 − 6 + 4 = 4; |n₁| = 3, |n₂| = 7. cos θ = 4/21, **θ ≈ 79.0°**.

**Distance between parallel planes** Ax + By + Cz = D₁ and Ax + By + Cz = D₂ is |D₁ − D₂|/√(A² + B² + C²). For 2x + y − 2z = 5 and 2x + y − 2z = 11 it is 6/3 = **2**.

---

## 95.7 Distance of a Point from a Plane
For the plane Ax + By + Cz + D = 0 and the point P(x₁, y₁, z₁),

**d = |Ax₁ + By₁ + Cz₁ + D| / √(A² + B² + C²).**

![Distance of a point from a plane](assets/ch095-pdist.svg)

*Proof.* Let Q be any point of the plane, so Ax_Q + By_Q + Cz_Q = −D. The distance is the length of the projection of QP on the normal n = (A, B, C): d = |QP · n|/|n| = |A(x₁ − x_Q) + B(y₁ − y_Q) + C(z₁ − z_Q)|/|n| = |Ax₁ + By₁ + Cz₁ + D|/|n|. ∎

**Example 95.20.** Distance from (2,3,5) to 2x − y + 2z = 6.
*Solution.* |4 − 3 + 10 − 6|/3 = **5/3**.

**Example 95.21.** Distance from (1,2,3) to 2x + 3y + 6z − 14 = 0.
*Solution.* |2 + 6 + 18 − 14|/√(4 + 9 + 36) = 12/7.

### Foot of the perpendicular and the image
The perpendicular from P to the plane runs in the direction **n**: the foot is F = P − t·n with t = (Ax₁ + By₁ + Cz₁ + D)/|n|². The **image** (reflection) of P is P′ = P − 2t·n.

**Example 95.22.** Foot and image of P(1,2,3) in x + y + z = 3.
*Solution.*

- t = (6 − 3)/3 = 1.
- Foot: (1,2,3) − (1,1,1) = **(0, 1, 2)**.
- Image: (1,2,3) − 2(1,1,1) = **(−1, 0, 1)**.
- Distance PF = √3.

---

## 95.8 Line and Plane
### Intersection of a line and a plane
Substitute the parametric point of r = a + λb into the plane's equation and solve for λ.

**Example 95.23.** Where does the line (x − 1)/2 = (y − 2)/3 = (z − 3)/6 meet the plane x + 2y + 2z = 31?
*Solution.* Point (1 + 2t, 2 + 3t, 3 + 6t): (1 + 2t) + 2(2 + 3t) + 2(3 + 6t) = 11 + 20t = 31, so t = 1: **(3, 5, 9)**. Check: 3 + 10 + 18 = 31 ✓.

### Relative position
For a line with direction **b** and a plane with normal **n**:
- **b · n ≠ 0:** the line meets the plane in exactly one point.
- **b · n = 0** (b ∥ the plane): the line is parallel to the plane, or lies in it if one point of the line satisfies the plane's equation.

### Angle between a line and a plane
If φ is the angle between the line and the plane, the angle between the line and the normal is ψ = 90° − φ, so

**sin φ = |b · n| / (|b||n|).**

![Angle between a line and a plane](assets/ch095-lineplane.svg)

**Example 95.24.** Angle between the line of Example 95.23 and the plane x + 2y + 2z = 31.
*Solution.* b = (2,3,6), n = (1,2,2). b · n = 20, |b| = 7, |n| = 3. sin φ = 20/21, **φ ≈ 72.2°**.

**Example 95.25.** Is the line (x − 1)/2 = (y − 2)/(−1) = (z − 3)/2 parallel to the plane x + 2y = 5? Does it lie in it?
*Solution.* b = (2,−1,2), n = (1,2,0): b · n = 2 − 2 + 0 = 0, so the line is parallel to the plane. The point (1,2,3) gives 1 + 4 = 5, so it lies on the plane: the line **lies in** the plane.

---

## Common Mistakes
1. Using direction **cosines** where ratios are fine (or vice versa) without normalising.
2. Forgetting the **absolute value** in cos θ for the angle between lines or planes, giving an obtuse angle.
3. Using cos θ instead of **sin φ** for the line–plane angle (the formula uses the normal).
4. Dividing the skew-lines numerator by |b₁||b₂| instead of |b₁ × b₂|. (The order of a₂ − a₁ does not matter because of the absolute value.)
5. Applying the skew-lines formula to parallel lines (then b₁ × b₂ = 0; use the parallel-lines formula).
6. Reading a normal vector (A, B, C) from an equation not yet written as Ax + By + Cz + D = 0 with consistent signs.
7. Forgetting that a plane through three points needs the points to be **non-collinear**.
8. For the distance of a point from a plane: forgetting to divide by √(A² + B² + C²).
9. Writing the Cartesian equation with an "=" chain when a denominator is zero without noting that the numerator is zero.

---

## Practice Sets

### Level A — Skills
1. Find the direction ratios and cosines of the line through (2,3,1) and (4,1,4).
2. Write the vector and Cartesian equations of the line through (1,2,3) parallel to 2i − j + 2k.
3. Write the Cartesian equation of the line through (2,3,1) and (4,1,4).
4. Convert (x + 3)/2 = (y − 4)/5 = (z + 8)/6 into vector form.
5. Does (3,4,5) lie on r = (1,2,3) + λ(1,1,1)?
6. Find the angle between (x−1)/1 = (y−2)/2 = (z−3)/2 and (x−4)/2 = y/(−1) = (z+1)/2.
7. Show that the lines with direction ratios (1,2,3) and (3,3,−3) are perpendicular.
8. Find the shortest distance between r = (i + j) + λ(2i − j + k) and r = (2i + j − k) + μ(3i − 5j + 2k).
9. Find the plane through (1,2,3) with normal 2i − j + 2k and its distance from the origin.
10. Find the plane with intercepts 1, 2, 3.
11. Find the plane through (1,1,0), (1,2,1), (−2,2,−1).
12. Find the distance from (2,3,5) to the plane 2x − y + 2z = 6.
13. Find the angle between the planes 2x + y − 2z = 5 and 3x − 6y − 2z = 7.
14. Find where (x−1)/2 = (y−2)/3 = (z−3)/6 meets x + 2y + 2z = 31.

### Level B — Applications and reasoning
15. Find the distance between the parallel lines r = (i + 2j − 4k) + λ(2i + 3j + 6k) and r = (3i + 3j − 5k) + μ(2i + 3j + 6k).
16. Find the shortest distance between r = (1,2,3) + λ(1,2,2) and r = (4,0,−1) + μ(2,−1,2).
17. Show that r = (−1,−1,−1) + s(3,5,7) and r = (2,4,6) + t(1,2,3) are coplanar and find the point of intersection.
18. Find the plane through the intersection of x + y + z = 6 and 2x + 3y + 4z + 5 = 0 that passes through (1,1,1).
19. Find the foot of the perpendicular from (1,2,3) to x + y + z = 3 and the image of (1,2,3) in that plane.
20. Find the distance between the planes 2x + y − 2z = 5 and 2x + y − 2z = 11.
21. Find the angle between the line (x−1)/2 = (y−2)/3 = (z−3)/6 and the plane x + 2y + 2z = 31.
22. Show that (x−5)/4 = (y−1)/(−1) = z/(−3) lies in the planes x + y + z = 6 and 2x − y + 3z = 9.
23. Find the distance from (1,2,3) to the plane 2x + 3y + 6z − 14 = 0.
24. Find the plane through (3,1,1) parallel to 2x − y + 2z = 6.
25. Find the plane through the origin perpendicular to the line (x−1)/2 = (y−2)/(−1) = (z−3)/2 and its distance from (1,2,3).

### Level C — Challenge / HOTS
26. Prove the distance formula from a point to a plane (use projection onto the normal).
27. Prove that the shortest distance between skew lines is |(a₂ − a₁) · (b₁ × b₂)|/|b₁ × b₂|.
28. Show that the lines r = (1,2,3) + λ(2,3,4) and r = (2,4,5) + μ(3,4,5) are skew and find their distance.
29. Find the equation of the plane that contains the line r = (1,0,0) + t(1,1,1) and the point (0,1,0).
30. Show that the angle between two planes equals the angle between their normals, using a cross-section sketch.

---

## Chapter Summary
- Line: r = a + λb; (x − x₁)/a = (y − y₁)/b = (z − z₁)/c; through two points use the difference of the points as direction.
- Angle between lines: cos θ = |b₁ · b₂|/(|b₁||b₂|); perpendicular ⇔ b₁ · b₂ = 0; parallel ⇔ b₁ × b₂ = 0.
- Skew lines: d = |(a₂ − a₁) · (b₁ × b₂)|/|b₁ × b₂|; parallel lines: d = |b × (a₂ − a₁)|/|b|; coplanar ⇔ the triple product is 0.
- Plane: r · n̂ = d; Ax + By + Cz + D = 0; x/a + y/b + z/c = 1; three points via n = AB × AC; (P₁) + λ(P₂) = 0 through an intersection.
- Planes: cos θ = |n₁ · n₂|/(|n₁||n₂|); point–plane: |Ax₁ + By₁ + Cz₁ + D|/√(A² + B² + C²).
- Line–plane: sin φ = |b · n|/(|b||n|); meet by substituting the parametric point.

---

## Answer Key
1. Direction ratios (2, −2, 3); cosines (2/√17, −2/√17, 3/√17).
2. r = (i + 2j + 3k) + λ(2i − j + 2k); (x−1)/2 = (y−2)/(−1) = (z−3)/2.
3. (x−2)/2 = (y−3)/(−2) = (z−1)/3.
4. r = (−3i + 4j − 8k) + λ(2i + 5j + 6k).
5. Yes, at λ = 2.
6. cos θ = 4/9, θ ≈ 63.6°.
7. 3 + 6 − 9 = 0.
8. 10/√59.
9. 2x − y + 2z = 6; distance 2.
10. 6x + 3y + 2z = 6.
11. 2x + 3y − 3z = 5.
12. 5/3.
13. cos θ = 4/21, θ ≈ 79.0°.
14. (3, 5, 9).
15. √293/7.
16. 34/√65.
17. b₁ × b₂ = (1, −2, 1) and (a₂ − a₁) · (b₁ × b₂) = 0; intersection (2, 4, 6).
18. 20x + 23y + 26z − 69 = 0.
19. Foot (0, 1, 2); image (−1, 0, 1).
20. 2.
21. sin φ = 20/21, φ ≈ 72.2°.
22. The point (5,1,0) lies on both planes and the direction (4,−1,−3) is perpendicular to both normals.
23. 12/7.
24. 2x − y + 2z = 7.
25. Normal (2,−1,2): 2x − y + 2z = 0. Distance from (1,2,3) is |2 − 2 + 6|/3 = 2.
26. See §107.7: d = |QP · n|/|n| with Q any point of the plane.
27. The common perpendicular has direction b₁ × b₂; the distance is the component of a₂ − a₁ along it. (See §107.4.)
28. b₁ × b₂ = (−1, 2, −1), a₂ − a₁ = (1, 2, 2); dot = −1 + 4 − 2 = 1 ≠ 0, so the lines are skew; d = 1/√6 = √6/6.
29. Vectors in the plane: direction (1,1,1) and the vector from (1,0,0) to (0,1,0), namely (−1,1,0). Normal = (1,1,1) × (−1,1,0) = (−1, −1, 2). Plane: −(x − 1) − y + 2z = 0, i.e. x + y − 2z = 1. Check (0,1,0): 1 ✓, and (1+t, t, t): 1 + 2t − 2t = 1 ✓.
30. The two planes meet in a line. In a cross-section perpendicular to that line, the planes appear as lines and their normals as perpendiculars to those lines; the angle between two lines equals the angle between lines rotated by 90° each, so θ is equal.
