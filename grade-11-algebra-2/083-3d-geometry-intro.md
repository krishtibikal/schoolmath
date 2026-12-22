# Chapter 83 — Introduction to Three-Dimensional Geometry

*Grade 11 · Algebra II*

## Learning Goals

- Locate a point in space using the coordinate axes and coordinate planes.
- Identify the octant of a point from its signs.
- Use the distance formula, the midpoint and the section formula (internal and external) in three dimensions.
- Find centroids and verify collinearity or the shape of a triangle in space.

## Vocabulary

- **Coordinate axes** — three mutually perpendicular lines (x-, y- and z-axes) meeting at the origin O.
- **Coordinate planes** — the XY-, YZ- and ZX-planes (z = 0, x = 0, y = 0).
- **Octant** — one of the 8 regions into which the three planes divide space.
- **Ordered triple** — (x, y, z), the coordinates of a point.
- **Section formula** — the formula for the point that divides a segment in a given ratio.

## 83.1 Coordinate Axes and Planes

A point in a plane needs two numbers; a point in space needs three. Draw three mutually perpendicular number lines through O: the **x-axis**, **y-axis** and **z-axis**. A point P is described by (x, y, z), its signed distances from the **YZ-, ZX- and XY-planes** respectively.

![Three coordinate axes and the three coordinate planes](assets/ch083-axes.svg)

- Points on the x-axis have the form (a, 0, 0); on the y-axis (0, b, 0); on the z-axis (0, 0, c).
- Points on the XY-plane have z = 0, on the YZ-plane x = 0, on the ZX-plane y = 0.

**Reading a point.** To plot P(3, 2, 4): go 3 units along x, then 2 units parallel to y, then 4 units parallel to z. P is a corner of a box with edges 3, 2, 4 whose opposite corner is O.

![The box for P(3, 2, 4)](assets/ch083-box.svg)

Distances: from the YZ-plane |x| = 3, from the ZX-plane |y| = 2, from the XY-plane |z| = 4. The distance from the axes: from the x-axis √(y² + z²) = √20, from the y-axis √(x² + z²) = 5, from the z-axis √(x² + y²) = √13.

## 83.2 Octants

The three planes cut space into **eight octants**. The sign pattern decides the octant:

| Octant | I | II | III | IV | V | VI | VII | VIII |
|---|---|---|---|---|---|---|---|---|
| x | + | − | − | + | + | − | − | + |
| y | + | + | − | − | + | + | − | − |
| z | + | + | + | + | − | − | − | − |

![The eight octants](assets/ch083-octants.svg)

**Example 83.1.** (3, −2, 5) has signs (+, −, +): octant **IV**. (−1, −2, 3) is in octant **III**. (2, 3, −4) is in octant **V**.

## 83.3 Distance Formula

The distance between P(x₁, y₁, z₁) and Q(x₂, y₂, z₂) is

**PQ = √[(x₂ − x₁)² + (y₂ − y₁)² + (z₂ − z₁)²].**

*Derivation.* In the box with P and Q as opposite corners and edges Δx, Δy, Δz, the base diagonal has length √(Δx² + Δy²) (Pythagoras in the plane), and the space diagonal PQ satisfies PQ² = (base diagonal)² + Δz².

![Distance PQ as the space diagonal of a box](assets/ch083-distance.svg)

In particular OP = √(x² + y² + z²).

**Example 83.2.** O to (3, 2, 2): √(9 + 4 + 4) = **√17**. The distance between (1, 2, 3) and (4, −2, 5) is √(9 + 16 + 4) = **√29**. OP for P(3, 2, 4) is **√29**.

**Example 83.3 (shape of a triangle).** A(0, 7, 10), B(−1, 6, 6), C(−4, 9, 6): AB = √(1 + 1 + 16) = √18, BC = √(9 + 9 + 0) = √18, AC = √(16 + 4 + 16) = 6. AB = BC and AB² + BC² = 36 = AC², so the triangle is **right-angled and isosceles**.

**Example 83.4.** (1, 2, 3), (2, 3, 1), (3, 1, 2): every side is √6, so they form an **equilateral** triangle.

**Example 83.5 (collinearity).** P(1, 2, 3), Q(3, 5, 7), R(5, 8, 11): PQ = QR = √29 and PR = √116 = 2√29 = PQ + QR, so the points are **collinear**.

**Example 83.6 (a point on an axis).** The point on the z-axis equidistant from (1, 5, 7) and (5, 1, −4): let (0, 0, z). 1 + 25 + (z − 7)² = 25 + 1 + (z + 4)² ⇒ −14z + 49 = 8z + 16 ⇒ z = 3/2. The point is **(0, 0, 3/2)**. On the x-axis, equidistant from (1, 2, 3) and (3, −1, 1): (x − 1)² + 13 = (x − 3)² + 2 ⇒ −2x + 14 = −6x + 11 ⇒ x = **−3/4**.

## 83.4 Section Formula

The point R dividing the segment from P(x₁, y₁, z₁) to Q(x₂, y₂, z₂) in the ratio **m : n** (PR : RQ = m : n):

- **Internal:** R = ((mx₂ + nx₁)/(m + n), (my₂ + ny₁)/(m + n), (mz₂ + nz₁)/(m + n)).
- **External:** R = ((mx₂ − nx₁)/(m − n), (my₂ − ny₁)/(m − n), (mz₂ − nz₁)/(m − n)).

**Midpoint (m = n):** ((x₁ + x₂)/2, (y₁ + y₂)/2, (z₁ + z₂)/2).

![Section formula in space](assets/ch083-section.svg)

**Example 83.7.** P(1, 1, 0), Q(6, 3, 2.5), ratio 2 : 3: R = ((12 + 3)/5, (6 + 3)/5, (5 + 0)/5) = **(3, 9/5, 1)**.

**Example 83.8.** A(1, 2, 3), B(6, −3, 8).

- Internal 2 : 3: **(3, 0, 5)**.
- External 2 : 3: x = (2·6 − 3·1)/(2 − 3) = −9, y = (2(−3) − 3·2)/(−1) = 12, z = (2·8 − 3·3)/(−1) = −7, so **(−9, 12, −7)**.

**Example 83.9 (ratio from a plane).** The plane x = 0 divides the segment from (2, −1, 4) to (−3, 2, 6) in the ratio m : n, where (−3m + 2n)/(m + n) = 0 ⇒ m : n = **2 : 3**. The point is (0, 1/5, 24/5).

**Centroid.** The centroid of a triangle with vertices (xᵢ, yᵢ, zᵢ) is ((x₁ + x₂ + x₃)/3, (y₁ + y₂ + y₃)/3, (z₁ + z₂ + z₃)/3). For (1, 2, 3), (4, 5, 6), (7, 8, 12) it is **(4, 5, 7)**.

**Example 83.10 (parallelogram).** Three vertices of parallelogram ABCD are A(3, −1, 2), B(1, 2, −4), C(−1, 1, 2). The diagonals bisect each other, so A + C = B + D and **D = A + C − B = (1, −2, 8)**.

## Common Mistakes

1. Mixing up the planes and their equations: the XY-plane is z = 0 (not x = 0).
2. Dropping a coordinate or a squared term in the distance formula.
3. Putting the ratio the wrong way round in the section formula (m goes with the *second* point's coordinates).
4. Using the internal formula for an external division (the denominator is m − n).
5. Confusing the distance from a plane with the distance from an axis.
6. Misreading octants; always write the sign pattern (x, y, z) first.

## Practice Sets

### Level A

1. In which octant is (3, −2, 5)?
2. Find the distances of (3, −4, 5) from the XY-, YZ- and ZX-planes.
3. Find the distance of (2, 3, 6) from the origin.
4. Find the distance between (1, 2, 3) and (4, −2, 5).
5. Find the midpoint of (2, −4, 6) and (4, 0, −2).
6. Find the foot of the perpendicular from (3, 4, 5) on the XY-plane and on the x-axis.
7. In which octant is (−1, −2, 3)?
8. Which coordinate plane has equation z = 0?
9. Find the distance of (3, 4, 12) from the origin.
10. Find the centroid of the triangle (1, 2, 3), (4, 5, 6), (7, 8, 12).

### Level B

11. Find the point dividing A(1, 2, 3) and B(6, −3, 8) internally in the ratio 2 : 3.
12. Find the point dividing the same segment externally in the ratio 2 : 3.
13. Show that (1, 2, 3), (3, 5, 7), (5, 8, 11) are collinear.
14. Find the point on the x-axis equidistant from (1, 2, 3) and (3, −1, 1).
15. Show that (0, 7, 10), (−1, 6, 6), (−4, 9, 6) form a right isosceles triangle.
16. In what ratio does the YZ-plane divide the segment joining (2, −1, 4) and (−3, 2, 6)? Find the point of division.
17. Three vertices of a parallelogram ABCD are A(3, −1, 2), B(1, 2, −4), C(−1, 1, 2). Find D.
18. Describe the set of points equidistant from O(0, 0, 0) and (2, 2, 2).
19. Find the length of the space diagonal of a box with edges 3, 4 and 12.
20. Find the lengths of the medians of the triangle A(0, 0, 6), B(0, 4, 0), C(6, 0, 0).

### Level C

21. Prove the 3D distance formula using two applications of Pythagoras.
22. Derive the internal section formula for the x-coordinate using similar triangles (or vectors).
23. Find the centroid of the tetrahedron with vertices (0, 0, 0), (4, 0, 0), (0, 4, 0), (0, 0, 4).
24. Find the point on the z-axis equidistant from (1, 5, 7) and (5, 1, −4).
25. In what ratio does the XY-plane divide the segment joining (2, 3, −4) and (5, −1, 8)? Find the point.
26. Find the equation satisfied by every point at distance 5 from the origin.
27. Show that (1, 2, 3), (2, 3, 1), (3, 1, 2) form an equilateral triangle.
28. Find the centroid of the triangle (3, −5, 7), (−1, 7, −6), (6, 5, 5).
29. Find the distances of (3, 4, 12) from the x-, y- and z-axes.
30. Find the centre and radius of the sphere with diameter endpoints (2, −3, 4) and (4, 1, −2).

## Chapter Summary

- A point in space is (x, y, z); the three coordinate planes make eight octants.
- Axis points: (a, 0, 0), (0, b, 0), (0, 0, c); plane points: z = 0 (XY), x = 0 (YZ), y = 0 (ZX).
- PQ = √(Δx² + Δy² + Δz²); OP = √(x² + y² + z²).
- Section formula internal (m + n) and external (m − n); midpoint and centroid are averages.
- Distances from the axes use two coordinates: from the x-axis √(y² + z²).

## Answer Key

1. Octant IV.
2. XY-plane: 5; YZ-plane: 3; ZX-plane: 4.
3. √(4 + 9 + 36) = 7.
4. √29.
5. (3, −2, 2).
6. (3, 4, 0) and (3, 0, 0).
7. Octant III.
8. The XY-plane.
9. √(9 + 16 + 144) = 13.
10. (4, 5, 7).
11. (3, 0, 5).
12. (−9, 12, −7).
13. PQ = QR = √29, PR = 2√29.
14. (−3/4, 0, 0).
15. AB = BC = √18, AC = 6; AB² + BC² = AC².
16. 2 : 3; the point is (0, 1/5, 24/5).
17. D(1, −2, 8).
18. The plane x + y + z = 3 (the perpendicular bisector plane): x² + y² + z² = (x − 2)² + (y − 2)² + (z − 2)² ⇒ 4x + 4y + 4z = 12.
19. √(9 + 16 + 144) = 13.
20. Midpoint of BC is (3, 2, 0): median from A = √(9 + 4 + 36) = 7. Midpoint of AC is (3, 0, 3): median from B = √(9 + 16 + 9) = √34. Midpoint of AB is (0, 2, 3): median from C = √(36 + 4 + 9) = 7.
21. For P, Q let N be the point (x₂, y₂, z₁) and M = (x₂, y₁, z₁). PM ∥ x-axis, MN ∥ y-axis, NQ ∥ z-axis, so PM ⊥ MN and PN² = Δx² + Δy²; also NQ ⊥ the plane through P, M, N, so PQ² = PN² + NQ² = Δx² + Δy² + Δz².
22. Drop perpendiculars from P, Q, R to the YZ-plane; the three equally spaced parallel feet cut the segments in the same ratio, so (x_R − x₁)/(x₂ − x_R) = m/n ⇒ x_R = (mx₂ + nx₁)/(m + n). Likewise for y and z.
23. (1, 1, 1).
24. (0, 0, 3/2).
25. z-coordinate: (8m − 4n)/(m + n) = 0 ⇒ m : n = 1 : 2; the point is (3, 5/3, 0).
26. x² + y² + z² = 25.
27. Each side is √6 (e.g., (1, 2, 3) to (2, 3, 1): 1 + 1 + 4).
28. (8/3, 7/3, 2).
29. x-axis: √(16 + 144) = 4√10; y-axis: √(9 + 144) = 3√17; z-axis: 5.
30. Centre (3, −1, 1) (midpoint); the diameter is √(4 + 16 + 36) = √56 so the radius is √56/2 = √14.
