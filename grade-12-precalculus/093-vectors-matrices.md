# Chapter 93 — Vectors and Matrices
*Grade 12 Precalculus*

> **Bridge chapter.** This chapter gives the standard precalculus treatment of vectors and matrices and the basic 3D vector toolkit. The full development is in the dedicated chapters that follow: **Chapter 91 (Matrices), Chapter 92 (Determinants), Chapter 94 (Vectors), Chapter 95–97 (Three-Dimensional Geometry)**. Look there for the complete theory (cross product, scalar triple product, lines and planes in space, adjoint-based inverses, Cramer's rule, consistency of systems) and the full set of exercises.

## Learning Goals
By the end of this chapter you will be able to:
- Represent vectors in 2D and 3D as arrows and as components; find magnitude, direction angle, direction cosines and unit vectors.
- Add, subtract and scale vectors, find the vector between two points, and use the section formula.
- Use vectors to model velocity, force and equilibrium.
- Compute and interpret the dot product, the angle between vectors, and scalar and vector projections.
- Preview the cross product and its meaning as an area.
- Add, scale, multiply and transpose matrices; know when products are defined.
- Compute determinants and inverses of 2×2 matrices (and determinants of 3×3), and relate determinants to area.
- Use matrices to solve linear systems and to transform the plane.

## Vocabulary
**vector**, **scalar**, **magnitude**, **component form**, **unit vector**, **position vector**, **resultant**, **direction cosines**, **dot product (scalar product)**, **projection**, **orthogonal**, **cross product (vector product)**, **matrix**, **dimension (order)**, **transpose**, **identity matrix**, **determinant**, **inverse matrix**, **singular matrix**, **linear transformation**.

---

## 93.1 Vectors: Magnitude and Direction
A **vector** has magnitude and direction; a **scalar** is just a number. Vector v from the origin to (a, b) is written in component form v = ⟨a, b⟩ (some books write v = a î + b ĵ, where î = ⟨1, 0⟩ and ĵ = ⟨0, 1⟩ are the unit vectors along the axes). The vector from P(x₁, y₁) to Q(x₂, y₂) is ⟨x₂ − x₁, y₂ − y₁⟩ ("tip minus tail").

- **Magnitude:** |⟨a, b⟩| = √(a² + b²).
- **Direction:** θ with tan θ = b/a (adjust for quadrant).
- From magnitude and direction: ⟨|v| cos θ, |v| sin θ⟩.
- **Unit vector** in the direction of v: v/|v|.

![Vector components](assets/ch093-components.svg)

**Example 93.1.** v = ⟨4, 3⟩: |v| = 5, θ = arctan(3/4) ≈ 36.87°. Unit vector ⟨4/5, 3/5⟩.
**Example 93.2.** The vector from P(2, −1) to Q(5, 3) is ⟨3, 4⟩ with magnitude 5.
**Example 93.3.** v = ⟨−5, 12⟩: |v| = 13; the vector is in QII so θ = 180° − arctan(12/5) ≈ 112.62°.

---

## 93.2 Vector Operations
For u = ⟨u₁, u₂⟩, v = ⟨v₁, v₂⟩ and scalar k:
- u + v = ⟨u₁ + v₁, u₂ + v₂⟩ (tip-to-tail or parallelogram);
- u − v = ⟨u₁ − v₁, u₂ − v₂⟩;
- k·v = ⟨kv₁, kv₂⟩ (length multiplied by |k|; direction reversed if k < 0).

![Vector addition](assets/ch093-addition.svg)

Vector addition is commutative and associative; the zero vector is the identity; scalar multiplication distributes over addition. Two nonzero vectors are **parallel** exactly when one is a scalar multiple of the other.

**Example 93.4.** u = ⟨4, 1⟩, v = ⟨2, 3⟩. u + v = ⟨6, 4⟩. 2u − 3v = ⟨8, 2⟩ − ⟨6, 9⟩ = **⟨2, −7⟩**.

**Example 93.5 (velocity).** A plane flies due east at 300 mph while the wind blows south at 50 mph.

- Resultant = ⟨300, 0⟩ + ⟨0, −50⟩ = ⟨300, −50⟩.
- Ground speed = √(90000 + 2500) ≈ **304.1 mph**, heading ≈ 9.46° south of east.

**Example 93.6 (boat).** A boat heads straight across a river at 5 m/s; the current is 3 m/s. Ground speed = √(25 + 9) = √34 ≈ 5.83 m/s, drifting arctan(3/5) ≈ 31° downstream.

**Example 93.7 (equilibrium).** Forces F₁ = ⟨3, 4⟩ N and F₂ = ⟨−1, 2⟩ N act at a point.

- Equilibrium needs F₁ + F₂ + F₃ = 0, so F₃ = −⟨2, 6⟩ = **⟨−2, −6⟩ N**.

**Example 93.8 (the triangle inequality).** |u + v| ≤ |u| + |v|, with equality only when u and v point the same way.

- For ⟨3, 0⟩ and ⟨0, 4⟩: |u + v| = 5 < 7.

---

## 93.3 The Dot Product
u · v = u₁v₁ + u₂v₂ = |u||v| cos θ, where θ is the angle between them (0° ≤ θ ≤ 180°). (also called scalar product a·b.)

![Dot product](assets/ch093-dot.svg)

**Consequences:** cos θ = (u · v)/(|u||v|); u ⊥ v exactly when u · v = 0; u · u = |u|². The dot product is commutative and distributes over addition.

**Example 93.9.** ⟨3, −2⟩ · ⟨4, 6⟩ = 12 − 12 = 0, so the vectors are perpendicular.
**Example 93.10.** Angle between ⟨1, 2⟩ and ⟨3, −1⟩: dot = 3 − 2 = 1; |u| = √5, |v| = √10; cos θ = 1/√50 ≈ 0.1414, so θ ≈ **81.87°**.
**Example 93.11 (work).** Work = F · d = |F||d| cos θ. A 50 N force at 30° to the direction of motion over 10 m: W = 50·10·cos 30° ≈ **433 J**.

### Projections
The **scalar projection** of u on v is |u| cos θ = (u · v)/|v|; the **vector projection** is proj_v u = ((u · v)/(v · v)) v. The remainder u − proj_v u is perpendicular to v.

![Projection of u onto v](assets/ch093-projection.svg)

**Example 93.12.** u = ⟨3, 4⟩, v = ⟨5, 12⟩.

- u · v = 63, v · v = 169.
- Scalar projection = 63/13 ≈ **4.846**; vector projection = (63/169)⟨5, 12⟩ ≈ **⟨1.864, 4.473⟩**.

---

## 93.4 Vectors in Three Dimensions
A point in space has three coordinates (x, y, z); the axes are x, y, z (right-handed). A vector is v = ⟨a, b, c⟩ = a î + b ĵ + c k̂.

![A vector in 3-space](assets/ch093-3d.svg)

- **Magnitude** |v| = √(a² + b² + c²). Distance between P(x₁, y₁, z₁) and Q(x₂, y₂, z₂): √((x₂ − x₁)² + (y₂ − y₁)² + (z₂ − z₁)²).
- All of addition, scaling and the dot product (u · v = u₁v₁ + u₂v₂ + u₃v₃ = |u||v| cos θ) work the same way.
- **Direction cosines.** If v makes angles α, β, γ with the positive x-, y-, z-axes then (l, m, n) = (cos α, cos β, cos γ) = (a, b, c)/|v|, and **l² + m² + n² = 1**. Any numbers proportional to (l, m, n) are **direction ratios**.
- **Section formula.** The point dividing PQ internally in the ratio m : n is (nP + mQ)/(m + n); the midpoint is (P + Q)/2.

**Example 93.13.** v = ⟨3, 2, 4⟩: |v| = √29 ≈ 5.385. Direction cosines (3, 2, 4)/√29 ≈ (0.557, 0.371, 0.743); check 9/29 + 4/29 + 16/29 = 1.
**Example 93.14.** v = ⟨2, 3, 6⟩: |v| = 7, unit vector ⟨2/7, 3/7, 6/7⟩, direction cosines 2/7, 3/7, 6/7.
**Example 93.15.** P(1, 2, 3), Q(6, −3, 8). Midpoint = (3.5, −0.5, 5.5). The point dividing PQ in ratio 2 : 3 is (3P + 2Q)/5 = **(3, 0, 5)**. Distance PQ = √(25 + 25 + 25) = 5√3 ≈ 8.66.
**Example 93.16.** The angle between a = ⟨1, 2, 3⟩ and b = ⟨2, −1, 4⟩: a · b = 2 − 2 + 12 = 12; |a| = √14, |b| = √21; cos θ = 12/√294 ≈ 0.6999, θ ≈ **45.58°**.
**Example 93.17 (perpendicular test).** ⟨2, 1, −2⟩ · ⟨1, 2, 2⟩ = 2 + 2 − 4 = 0, so they are perpendicular.
**Example 93.18 (work in 3D).** F = ⟨2, 3, 1⟩ N, displacement d = ⟨4, 1, 2⟩ m: W = 8 + 3 + 2 = **13 J**.

### The cross product (preview)
For a = ⟨a₁, a₂, a₃⟩ and b = ⟨b₁, b₂, b₃⟩, the **cross product** a × b is the vector with components
⟨a₂b₃ − a₃b₂, a₃b₁ − a₁b₃, a₁b₂ − a₂b₁⟩.
It is perpendicular to both a and b (right-hand rule), and **|a × b| = |a||b| sin θ** = the area of the parallelogram spanned by a and b. Unlike the dot product, a × b = −(b × a). It is developed fully in Chapter 94.

**Example 93.19.** a = ⟨1, 2, 3⟩, b = ⟨2, −1, 4⟩: a × b = ⟨8 + 3, 6 − 4, −1 − 4⟩ = **⟨11, 2, −5⟩**. Check: a · (a × b) = 11 + 4 − 15 = 0 ✓. Parallelogram area = √(121 + 4 + 25) = √150 ≈ 12.25.
**Example 93.20.** A triangle with vertices (1, 0, 0), (0, 2, 0), (0, 0, 3) has area ½|⟨−1, 2, 0⟩ × ⟨−1, 0, 3⟩| = ½|⟨6, 3, 2⟩| = **7/2 = 3.5**.
**Example 93.21 (torque).** r = ⟨1, 2, 0⟩ m, F = ⟨0, 0, 5⟩ N: torque = r × F = ⟨10, −5, 0⟩ N·m.

---

## 93.5 Matrices
A **matrix** is a rectangular array; an m × n matrix has m rows and n columns (the **order** m × n). Add or subtract matrices of the same size entry-by-entry; multiply by a scalar entry-by-entry. The **transpose** Aᵀ swaps rows and columns.

**Matrix product.** (m × n)(n × p) is defined and is m × p. Entry (i, j) = (row i of A) · (column j of B).

![Matrix product](assets/ch093-matmul.svg)

**Example 93.22.** A = [[1, 2], [3, 4]], B = [[5, 6], [7, 8]].
A + B = [[6, 8], [10, 12]]; 3A = [[3, 6], [9, 12]].
AB = [[19, 22], [43, 50]], but BA = [[23, 34], [31, 46]]. Matrix multiplication is **not commutative**.

The **identity matrix** I = [[1, 0], [0, 1]] satisfies AI = IA = A.

**Example 93.23 (application).** Two stores sell 3 items: S = [[10, 5, 8], [6, 9, 4]] (rows: stores).

- Prices p = [2, 3, 5] (as a column).
- Revenue S·p = [10·2 + 5·3 + 8·5, 6·2 + 9·3 + 4·5] = **[75, 59]** dollars.

**Example 93.24 (transpose rules).** For A = [[2, 1], [1, 3]] and B = [[0, 1], [−1, 2]]:

- Product: AB = [[−1, 4], [−3, 7]], so (AB)ᵀ = [[−1, −3], [4, 7]].
- Compare: this equals BᵀAᵀ (note the **reversed order**).

---

## 93.6 Determinants and Inverses
For A = [[a, b], [c, d]]: **det A = ad − bc**. If det A ≠ 0,

**A⁻¹ = (1/det A) · [[d, −b], [−c, a]]**,

and AA⁻¹ = A⁻¹A = I. If det A = 0, A is **singular** (no inverse).

**Example 93.25.** For A = [[1, 2], [3, 4]]: det = 4 − 6 = −2; A⁻¹ = (−1/2)[[4, −2], [−3, 1]] = [[−2, 1], [3/2, −1/2]].

**3 × 3 determinant** (expand along the first row): det [[2,0,1],[1,3,2],[0,1,4]] = 2(3·4 − 2·1) − 0 + 1(1·1 − 3·0) = 20 + 1 = **21**.

**Example 93.26.** det [[1,2,3],[0,1,4],[5,6,0]] = 1(0 − 24) − 2(0 − 20) + 3(0 − 5) = −24 + 40 − 15 = **1**.

**Product rule:** det(AB) = det A · det B. In Example 93.22: det A = −2, det B = −2, det(AB) = 19·50 − 22·43 = 4 ✓.

**Inverse of a product:** (AB)⁻¹ = B⁻¹A⁻¹ (again reversed). For the matrices of Example 93.24: (AB)⁻¹ = [[1.4, −0.8], [0.6, −0.2]] = B⁻¹A⁻¹.

### Determinant as area
The parallelogram spanned by ⟨a, c⟩ and ⟨b, d⟩ has area |ad − bc|.

![Parallelogram area equals |det|](assets/ch093-detarea.svg)

**Example 93.27.** The vectors ⟨3, 1⟩ and ⟨1, 2⟩ span a parallelogram of area |3·2 − 1·1| = **5**; the triangle on them has area 5/2.

### Solving systems
Write a system as M x = c. Then x = M⁻¹ c when det M ≠ 0.

![A system of equations](assets/ch093-system.svg)

**Example 93.28.** x + y = 5, x − y = 1: M = [[1, 1], [1, −1]], det = −2, M⁻¹ = [[1/2, 1/2], [1/2, −1/2]].

- x = M⁻¹[5, 1] = [3, 2].
- The solution is **(3, 2)**.

**Example 93.29 (3 × 3).** x + y + z = 6, 2y + 5z = −4, 2x + 5y − z = 27.

- Solving (by elimination or the inverse) gives **(5, 3, −2)**.
- Check: 5 + 3 − 2 = 6 ✓, 6 − 10 = −4 ✓, 10 + 15 + 2 = 27 ✓.

**Example 93.30 (no inverse).** [[2, 4], [1, 2]] has det 0: the rows are proportional, so the system 2x + 4y = a, x + 2y = b is either inconsistent or has infinitely many solutions.

- Determinant 0 ⟺ the columns are parallel ⟺ the plane is flattened onto a line.

*Forward reference:* Chapter 92 develops Cramer's rule and the adjoint method A⁻¹ = adj(A)/|A| for n × n systems and the consistency test for systems with 3 unknowns.

---

## 93.7 Matrices as Transformations
Multiplying a point (x, y) (as a column) by a 2 × 2 matrix transforms the plane. The columns of the matrix are the images of (1, 0) and (0, 1).
- Rotation by θ: [[cos θ, −sin θ], [sin θ, cos θ]]. For 90°: [[0, −1], [1, 0]] maps (3, 1) to (−1, 3).
- Scaling by k: [[k, 0], [0, k]]. Reflection in the x-axis: [[1, 0], [0, −1]].
- **Area** is multiplied by |det|.

![Transforming the unit square](assets/ch093-transform.svg)

**Example 93.31.** M = [[2, 1], [0, 1]] sends (1, 0) → (2, 0) and (0, 1) → (1, 1). The unit square becomes a parallelogram of area |det M| = 2.

**Example 93.32.** Rotating by 90° three times is the same as rotating by 270°: [[0, −1], [1, 0]]³ = [[0, 1], [−1, 0]].

---

## Common Mistakes
1. Adding magnitudes instead of components: |u + v| ≠ |u| + |v| in general.
2. Assuming AB = BA.
3. Using the wrong inverse pattern: swap a and d, negate b and c, divide by det.
4. Multiplying matrices whose dimensions don't match.
5. Treating u · v as a vector (it is a scalar), or a × b as a scalar.
6. Forgetting to adjust the direction angle for the quadrant.
7. Writing (AB)ᵀ = AᵀBᵀ or (AB)⁻¹ = A⁻¹B⁻¹; the order reverses.
8. Forgetting that l² + m² + n² = 1 only for direction cosines, not for general direction ratios.
9. Using the dot product formula for the angle when a vector is zero.

---

## Practice Sets

### Level A — Skills
1. Find the magnitude and direction of ⟨−5, 12⟩.
2. For u = ⟨4, 1⟩ and v = ⟨2, 3⟩ find u + v and 2u − 3v.
3. Find the unit vector in the direction of ⟨3, −4⟩.
4. Find the vector from P(2, −1) to Q(5, 3) and its length.
5. Compute ⟨3, −2⟩ · ⟨4, 6⟩, and the angle between ⟨1, 2⟩ and ⟨3, −1⟩.
6. With A = [[1,2],[3,4]], B = [[5,6],[7,8]], find A + B and 3A.
7. Find AB and BA.
8. Find det A and A⁻¹.
9. Compute det [[2,0,1],[1,3,2],[0,1,4]].
10. Solve 2x + y = 7, x − y = 2 using a matrix inverse or Cramer's rule.
11. Find |v| and the direction cosines of v = ⟨2, 3, 6⟩.
12. Find the distance between P(1, 2, 3) and Q(6, −3, 8) and the point dividing PQ internally in the ratio 2 : 3.
13. Compute a × b for a = ⟨1, 2, 3⟩ and b = ⟨2, −1, 4⟩ and verify it is perpendicular to a.
14. Find Aᵀ and A⁻¹ for A = [[2, 1], [1, 3]].

### Level B — Applications
15. A plane flies east at 300 mph with a 50 mph south wind. Find ground speed and direction.
16. How much work does a 50 N force at 30° do moving an object 10 m?
17. A boat crosses a river heading straight across at 5 m/s; the current is 3 m/s. Find its ground speed and drift angle.
18. Forces F₁ = ⟨3, 4⟩ N and F₂ = ⟨−1, 2⟩ N act on an object. What third force produces equilibrium?
19. Sales S = [[10,5,8],[6,9,4]] (two stores, three items) and prices [2, 3, 5]. Find each store's revenue.
20. Rotate (3, 1) by 90° counterclockwise. By what factor does M = [[2,1],[0,1]] change areas?
21. Find the scalar and vector projection of ⟨3, 4⟩ on ⟨5, 12⟩.
22. Find the angle between ⟨1, 2, 3⟩ and ⟨2, −1, 4⟩, and the work done by F = ⟨2, 3, 1⟩ N through d = ⟨4, 1, 2⟩ m.
23. Find the area of the triangle with vertices (1, 0, 0), (0, 2, 0), (0, 0, 3).
24. Solve x + y + z = 6, 2y + 5z = −4, 2x + 5y − z = 27.
25. Find the area of the parallelogram spanned by ⟨3, 1⟩ and ⟨1, 2⟩, and of the image of the unit square under [[3, 1], [2, 4]].
26. A 100 N crate hangs from two cables attached to a ceiling on opposite sides, making angles of 30° and 60° with the horizontal. Using components, find the tensions T₁ (30° cable) and T₂ (60° cable).

### Level C — Challenge / HOTS
27. Verify det(AB) = det A · det B for A and B above.
28. Find k so that ⟨k, 3⟩ is (a) perpendicular and (b) parallel to ⟨2, −1⟩.
29. Show R(θ)R(φ) = R(θ + φ), where R is the rotation matrix.
30. Find the inverse of [[2, 1], [5, 3]]. Show [[2, 4], [1, 2]] has none.
31. Prove that |u + v|² + |u − v|² = 2|u|² + 2|v|² (the parallelogram law).
32. Show that for A = [[1, 2], [3, 4]], A² − 5A − 2I = 0, and use it to find A⁻¹.
33. Prove (AB)⁻¹ = B⁻¹A⁻¹ and verify with A = [[2, 1], [1, 3]], B = [[0, 1], [−1, 2]].
34. Prove that the vectors ⟨2, 1, −2⟩ and ⟨1, 2, 2⟩ are perpendicular and find the third vector perpendicular to both (use a cross product).
35. The vector ⟨a, b, c⟩ makes equal angles with all three axes. Find its direction cosines.
36. Prove the Cauchy–Schwarz inequality |u · v| ≤ |u||v| from u · v = |u||v| cos θ, and deduce the triangle inequality.

---

## Chapter Summary
- |⟨a, b⟩| = √(a² + b²); components from magnitude/direction: ⟨|v|cos θ, |v|sin θ⟩.
- Add vectors component-wise; scalar multiplication scales length.
- u · v = Σuᵢvᵢ = |u||v|cos θ; zero means perpendicular; projection = (u·v/v·v) v.
- 3D: |v| = √(a² + b² + c²); direction cosines satisfy l² + m² + n² = 1; a × b is perpendicular to a and b with |a × b| = area of the parallelogram.
- Matrix multiplication: rows × columns, not commutative; (AB)ᵀ = BᵀAᵀ and (AB)⁻¹ = B⁻¹A⁻¹.
- det [[a,b],[c,d]] = ad − bc; inverse swaps a, d, negates b, c, divides by det.
- Matrices transform the plane; area scales by |det|.
- Next: Chapters 91 (Matrices), 92 (Determinants), 94 (Vectors), 95 (3D Geometry) and 97 (Linear Programming) for the full theory.

---

## Answer Key
1. |v| = 13; θ ≈ 112.62°.
2. u + v = ⟨6, 4⟩; 2u − 3v = ⟨2, −7⟩.
3. ⟨3/5, −4/5⟩.
4. ⟨3, 4⟩, length 5.
5. 0 (perpendicular); ≈ 81.87°.
6. A + B = [[6, 8], [10, 12]]; 3A = [[3, 6], [9, 12]].
7. AB = [[19, 22], [43, 50]]; BA = [[23, 34], [31, 46]].
8. det A = −2; A⁻¹ = [[−2, 1], [3/2, −1/2]].
9. 21.
10. det = −3; x = 3, y = 1 (check: 6 + 1 = 7, 3 − 1 = 2).
11. |v| = 7; direction cosines 2/7, 3/7, 6/7.
12. PQ = 5√3 ≈ 8.66; point (3P + 2Q)/5 = (3, 0, 5).
13. a × b = ⟨11, 2, −5⟩; a · (a × b) = 11 + 4 − 15 = 0 ✓.
14. Aᵀ = [[2, 1], [1, 3]] (A is symmetric); det A = 5, A⁻¹ = (1/5)[[3, −1], [−1, 2]] = [[0.6, −0.2], [−0.2, 0.4]].
15. ≈ 304.1 mph, about 9.46° south of east.
16. ≈ 433 J.
17. √34 ≈ 5.83 m/s; drift ≈ 31.0° downstream.
18. ⟨−2, −6⟩ N.
19. $75 and $59.
20. (−1, 3); areas are doubled (|det| = 2).
21. Scalar 63/13 ≈ 4.846; vector ≈ ⟨1.864, 4.473⟩.
22. θ ≈ 45.58°; W = 13 J.
23. 7/2 = 3.5.
24. (5, 3, −2).
25. 5; |3·4 − 1·2| = 10.
26. Horizontal: T₁ cos 30° = T₂ cos 60°; vertical: T₁ sin 30° + T₂ sin 60° = 100. From the first, T₂ = √3 T₁; then T₁(1/2) + √3·T₁·(√3/2) = 2T₁ = 100, so T₁ = 50 N, T₂ = 50√3 ≈ 86.6 N.
27. det A = −2, det B = 5·8 − 6·7 = −2, det(AB) = 4 = (−2)(−2). ✓
28. (a) 2k − 3 = 0 → k = 3/2. (b) k/2 = 3/(−1) → k = −6.
29. R(θ)R(φ) = [[cosθcosφ − sinθsinφ, −(cosθsinφ + sinθcosφ)], [sinθcosφ + cosθsinφ, cosθcosφ − sinθsinφ]] = [[cos(θ+φ), −sin(θ+φ)], [sin(θ+φ), cos(θ+φ)]] by the sum formulas (Chapter 88).
30. det = 6 − 5 = 1, inverse [[3, −1], [−5, 2]]. For [[2,4],[1,2]]: det = 4 − 4 = 0, so it is singular.
31. |u + v|² = |u|² + 2u·v + |v|² and |u − v|² = |u|² − 2u·v + |v|². Adding gives the result. ∎
32. A² = [[7, 10], [15, 22]]; 5A = [[5, 10], [15, 20]]; A² − 5A = [[2, 0], [0, 2]] = 2I ✓. Hence A(A − 5I) = 2I, A⁻¹ = (A − 5I)/2 = [[−2, 1], [3/2, −1/2]] ✓.
33. (AB)(B⁻¹A⁻¹) = A(BB⁻¹)A⁻¹ = AA⁻¹ = I. Numerically (AB)⁻¹ = [[1.4, −0.8], [0.6, −0.2]], computed both ways. ∎
34. Dot product 0, so perpendicular. ⟨2, 1, −2⟩ × ⟨1, 2, 2⟩ = ⟨2 + 4, −2 − 4, 4 − 1⟩ = ⟨6, −6, 3⟩ (parallel to ⟨2, −2, 1⟩).
35. l = m = n and l² + m² + n² = 1 give l = ±1/√3; the angle is arccos(1/√3) ≈ 54.74°.
36. |cos θ| ≤ 1 gives |u · v| ≤ |u||v|. Then |u + v|² = |u|² + 2u·v + |v|² ≤ |u|² + 2|u||v| + |v|² = (|u| + |v|)², so |u + v| ≤ |u| + |v|. ∎
