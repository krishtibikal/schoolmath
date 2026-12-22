# Chapter 94 — Vectors
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Distinguish scalars from vectors and name the standard types of vectors.
- Use position vectors, components, magnitude, unit vectors and the unit vectors i, j, k in three dimensions.
- Find direction cosines and direction ratios and use l² + m² + n² = 1.
- Add and subtract vectors with the triangle and parallelogram laws and multiply a vector by a scalar.
- Apply the section formula (internal and external division, midpoint).
- Compute the dot product, the angle between vectors, projections and work done.
- Compute the cross product, areas of triangles and parallelograms, and a vector perpendicular to two given vectors.
- Compute the scalar triple product, the volume of a parallelepiped, and test for coplanarity.
- Prove standard identities such as |a × b|² + (a · b)² = |a|²|b|².

## Vocabulary
**scalar**, **vector**, **magnitude**, **direction**, **position vector**, **unit vector**, **zero vector**, **equal vectors**, **negative of a vector**, **collinear vectors**, **coplanar vectors**, **direction cosines**, **direction ratios**, **triangle law**, **parallelogram law**, **section formula**, **dot (scalar) product**, **cross (vector) product**, **projection**, **scalar triple product**.

**Notation.** Vectors are in bold: **a**, **b**, **r**. By hand, write a vector with an arrow. |a| is the magnitude. In text a vector with components is written (x, y, z), which means xi + yj + zk. In this chapter, "AB" in a formula means the vector from A to B.

---

## 94.1 Scalars and Vectors
A **scalar** has magnitude only: mass, time, temperature, speed, distance. A **vector** has magnitude **and** direction: displacement, velocity, force, acceleration. A vector is drawn as a directed line segment; the vector from A to B (written AB) has **initial point** A and **terminal point** B; its **magnitude** |AB| is the length of the segment.

### Types of vectors
| Type | Meaning |
|---|---|
| **Zero (null) vector** 0 | magnitude 0, no definite direction |
| **Unit vector** â | magnitude 1; â = a/\|a\| |
| **Equal vectors** | same magnitude and same direction |
| **Negative** −a | same magnitude, opposite direction |
| **Collinear (parallel) vectors** | parallel to the same line; a = λb |
| **Coplanar vectors** | lie in (or are parallel to) one plane |
| **Position vector** | vector OP from the origin O to a point P |

The vector does not depend on where it is drawn: two arrows with the same length and direction are the same (free) vector.

---

## 94.2 Position Vectors, Components and Magnitude
In three dimensions the unit vectors along the axes are **i = (1,0,0), j = (0,1,0), k = (0,0,1)**. The point P(x, y, z) has position vector

**OP = r = xi + yj + zk, |r| = √(x² + y² + z²).**

![Position vectors and PQ](assets/ch094-position.svg)

For two points P and Q with position vectors **p** and **q**,

**PQ = q − p** ("terminal minus initial").

**Example 94.1.** P(2, 3, 1) and Q(4, 1, 4). Find PQ and |PQ|.
*Solution.* PQ = (4−2, 1−3, 4−1) = (2, −2, 3). |PQ| = √(4 + 4 + 9) = **√17**.

**Example 94.2.** Find the unit vector in the direction of a = 2i + 3j + 6k.
*Solution.* |a| = √(4 + 9 + 36) = 7. â = (2i + 3j + 6k)/7 = (2/7, 3/7, 6/7).

**Example 94.3.** Find a vector of magnitude 14 parallel to a = 2i + 3j + 6k.
*Solution.* 14·â = 14(2, 3, 6)/7 = **(4, 6, 12)** (or its negative).

---

## 94.3 Direction Cosines and Direction Ratios
Let r = OP make angles **α, β, γ** with the positive x-, y-, z-axes. The **direction cosines** are

**l = cos α, m = cos β, n = cos γ.**

![Direction angles](assets/ch094-dircos.svg)

For r = (x, y, z): l = x/|r|, m = y/|r|, n = z/|r|, so **r̂ = (l, m, n)** and therefore

**l² + m² + n² = 1.**

Any numbers a, b, c proportional to l, m, n are **direction ratios**, and l = a/√(a² + b² + c²), etc. (up to a common sign). Reversing the direction changes the signs of all three.

**Example 94.4.** Find the direction cosines of the line through (1,2,3) and (3,−1,9).
*Solution.*

- Direction ratios: (2, −3, 6), with magnitude √(4 + 9 + 36) = 7.
- Direction cosines: **(2/7, −3/7, 6/7)**.
- Check: 4/49 + 9/49 + 36/49 = 1 ✓.

**Example 94.5.** A vector makes equal angles with the three axes. Find those angles.
*Solution.* l = m = n and 3l² = 1, so l = ±1/√3 and α = arccos(1/√3) ≈ **54.74°** (or 125.26° for the opposite direction).

**Example 94.6.** Direction cosines of the axes: x-axis (1,0,0), y-axis (0,1,0), z-axis (0,0,1).

---

## 94.4 Addition, Subtraction and Scalar Multiplication
**Triangle law.** If AB = a and BC = b, then AC = a + b. **Parallelogram law.** If a and b are drawn from the same point as adjacent sides of a parallelogram, the diagonal from that point is a + b.

![Triangle and parallelogram laws](assets/ch094-laws.svg)

In components, (a₁, a₂, a₃) + (b₁, b₂, b₃) = (a₁ + b₁, a₂ + b₂, a₃ + b₃), and λ(a₁, a₂, a₃) = (λa₁, λa₂, λa₃). Subtraction: a − b = a + (−b).

**Properties.** a + b = b + a; (a + b) + c = a + (b + c); a + 0 = a; a + (−a) = 0; λ(a + b) = λa + λb; (λ + μ)a = λa + μa; |λa| = |λ||a|; **a ∥ b ⇔ a = λb**.

**Triangle inequality.** |a + b| ≤ |a| + |b|.

**Example 94.7.** If a = 2i − j + 2k and b = i + 2j − 2k, find |a + b| and a unit vector along a + b.
*Solution.* a + b = (3, 1, 0), |a + b| = √10, unit vector (3, 1, 0)/√10.

---

## 94.5 Section Formula
Let P divide AB (position vectors **a**, **b**) in the ratio **m : n**.

![Section formula](assets/ch094-section.svg)

- **Internal division:** **r = (m·b + n·a)/(m + n).**
- **External division:** **r = (m·b − n·a)/(m − n).**
- **Midpoint** (m = n): r = (a + b)/2.

In coordinates, for A(x₁,y₁,z₁), B(x₂,y₂,z₂): internal division gives ((mx₂ + nx₁)/(m+n), (my₂ + ny₁)/(m+n), (mz₂ + nz₁)/(m+n)).

*Derivation (internal).* AP : PB = m : n gives n·AP = m·PB, so n(r − a) = m(b − r), whence (m + n)r = mb + na. For external division the vectors AP and BP point the same way, which changes one sign. ∎

**Example 94.8.** A(1,2,3), B(7,8,9). Find the point dividing AB (a) internally 1 : 2, (b) externally 2 : 1.
*Solution.* (a) r = (1·b + 2·a)/3 = ((7 + 2), (8 + 4), (9 + 6))/3 = **(3, 4, 5)**. (b) r = (2b − 1·a)/(2 − 1) = (14 − 1, 16 − 2, 18 − 3) = **(13, 14, 15)**.

**Example 94.9.** Show that A(1,2,3), B(3,4,5), C(5,6,7) are collinear, and find the ratio in which B divides AC.
*Solution.* AB = (2,2,2) and BC = (2,2,2), so AB = BC: collinear, and B is the midpoint (ratio 1 : 1).

**Example 94.10 (centroid).** The centroid G of the triangle with position vectors a, b, c is (a + b + c)/3, because the median from A meets BC at its midpoint M = (b + c)/2, and G divides AM in 2 : 1.

- Section formula: (1·a + 2·M)/3 = (a + b + c)/3 ✓. = (a + b + c)/3 ✓.

---

## 94.6 The Dot (Scalar) Product
**Definition.** For vectors a and b at angle θ (0° ≤ θ ≤ 180°):

**a · b = |a||b| cos θ.** In components: **a · b = a₁b₁ + a₂b₂ + a₃b₃.**

The result is a **scalar**.

*Properties.* a · b = b · a; a · (b + c) = a · b + a · c; (λa) · b = λ(a · b); a · a = |a|²; i·i = j·j = k·k = 1 and i·j = j·k = k·i = 0.
**a ⊥ b ⇔ a · b = 0** (for non-zero vectors).
*Proof of the component form.* Expand (a₁i + a₂j + a₃k) · (b₁i + b₂j + b₃k) using distributivity; only the three squares i·i, j·j, k·k survive. ∎

**Angle between vectors:** **cos θ = (a · b)/(|a||b|).**

**Cauchy–Schwarz:** |a · b| ≤ |a||b| (since |cos θ| ≤ 1).

### Projection
The **scalar projection** of a on b is **(a · b)/|b|** = |a| cos θ, and the **vector projection** is **((a · b)/|b|²) b**.

![Projection of a on b](assets/ch094-projection.svg)

### Work done
A constant force F moves a body through displacement d: **W = F · d**.

**Example 94.11.** a = (1, 2, 3), b = (3, −1, 2). Find a · b, the angle between them, and the projection of a on b.
*Solution.*

- a · b = 3 − 2 + 6 = 7.
- |a| = |b| = √14.
- cos θ = 7/14 = 1/2, so **θ = 60°**.
- Scalar projection = 7/√14 = **√14/2**.
- Vector projection = (7/14)b = **(3/2, −1/2, 1)**.

**Example 94.12.** Find λ so that a = 2i + λj + k and b = i − 2j + 3k are perpendicular.
*Solution.* 2 − 2λ + 3 = 0, so **λ = 5/2**.

**Example 94.13.** |a| = 3, |b| = 4 and the angle between them is 60°. Find a · b, |a + b| and |a − b|.
*Solution.*

- a · b = 3·4·½ = 6.
- |a + b|² = 9 + 16 + 2·6 = 37, so |a + b| = **√37**.
- |a − b|² = 9 + 16 − 12 = 13, so |a − b| = **√13**.

**Example 94.14 (work).** Force F = 2i + 3j − k moves a body from A to B with displacement d = 3i − 2j + 4k.

- Then W = 6 − 6 − 4 = **−4** units: the force does negative work (it opposes the motion on balance).

**Example 94.15.** Show that if |a| = |b| then a + b and a − b are perpendicular.
*Proof.* (a + b) · (a − b) = |a|² − |b|² = 0. ∎ (Geometrically: the diagonals of a rhombus are perpendicular.)

---

## 94.7 The Cross (Vector) Product
**Definition.** For a, b at angle θ:

**a × b = |a||b| sin θ n̂,**

where n̂ is the unit vector perpendicular to both a and b, directed by the **right-hand rule** (a, b, a × b form a right-handed set).

![Cross product](assets/ch094-cross.svg)

**Component form (determinant):**

**a × b = |i j k; a₁ a₂ a₃; b₁ b₂ b₃| = (a₂b₃ − a₃b₂)i − (a₁b₃ − a₃b₁)j + (a₁b₂ − a₂b₁)k.**

*Properties.*
1. **Not commutative:** b × a = −(a × b).
2. a × b = 0 ⇔ a ∥ b (or one is zero); in particular a × a = 0.
3. a × (b + c) = a × b + a × c; (λa) × b = λ(a × b).
4. i × j = k, j × k = i, k × i = j.
5. **|a × b| = |a||b| sin θ** is the **area of the parallelogram** with adjacent sides a and b. The area of the triangle is **½|a × b|**.
6. **Lagrange's identity:** **|a × b|² + (a · b)² = |a|²|b|².**
*Proof.* |a × b|² = |a|²|b|² sin²θ and (a · b)² = |a|²|b|² cos²θ; add and use sin²θ + cos²θ = 1. ∎

The cross product exists only in three dimensions (in this form).

**Example 94.16.** For a = (1,2,3), b = (3,−1,2) find a × b, the area of the parallelogram and a unit vector perpendicular to both.
*Solution.*

- a × b = (2·2 − 3·(−1), −(1·2 − 3·3), 1·(−1) − 2·3) = **(7, 7, −7)**.
- |a × b| = 7√3, the area.
- Unit vector **±(1, 1, −1)/√3**.
- Check Lagrange: 147 + 49 = 196 = 14·14 ✓.

**Example 94.17 (area of a triangle).** A(1,1,2), B(2,3,5), C(1,5,5).

- Then AB = (1,2,3), AC = (0,4,3); AB × AC = (2·3 − 3·4, −(1·3 − 0), 1·4 − 0) = (−6, −3, 4).
- |AB × AC| = √61.
- Area = **√61/2** square units.

**Example 94.18.** The diagonals of a parallelogram are d₁ = 3i + j − 2k and d₂ = i − 3j + 4k.

- With sides a, b: d₁ = a + b, d₂ = b − a (or similar), so a × b = ½(d₁ × d₂).
- Here d₁ × d₂ = (−2, −14, −10), so the area = ½|d₁ × d₂| = ½·√300 = **5√3**.

**Example 94.19.** Find |a × b| if |a| = 2, |b| = 3 and a · b = 4. Using Lagrange: |a × b|² = 36 − 16 = 20, so |a × b| = **2√5**.

**Moment of a force.** The moment (torque) of a force F about a point O applied at P is τ = OP × F.

---

## 94.8 The Scalar Triple Product
**[a b c] = a · (b × c)** is a scalar. In components it is the 3×3 determinant

**[a b c] = |a₁ a₂ a₃; b₁ b₂ b₃; c₁ c₂ c₃|.**

![Scalar triple product](assets/ch094-triple.svg)

*Geometric meaning.* |a · (b × c)| is the **volume of the parallelepiped** with edges a, b, c (area of the base |b × c| times the height |a||cos φ|). The tetrahedron on the same edges has volume **⅙|[a b c]|**.

*Properties.* [a b c] = [b c a] = [c a b] (cyclic), swapping two vectors changes the sign, and **a, b, c are coplanar ⇔ [a b c] = 0**.

**Example 94.20.** a = (1,2,3), b = (3,−1,2), c = (2,1,−1). Find the volume of the parallelepiped.
*Solution.* b × c = ((−1)(−1) − 2·1, −(3·(−1) − 2·2), 3·1 − (−1)(2)) = (−1, 7, 5). a · (b × c) = −1 + 14 + 15 = **28** cubic units.

**Example 94.21.** Show that (1,2,3), (4,5,6), (7,8,9) are coplanar.
*Solution.* The determinant is 0 (Example 92.4), so they are coplanar.

**Example 94.22.** Find λ so that 2i − j + k, i + 2j − 3k and 3i + λj + 5k are coplanar.
*Solution.* |2 −1 1; 1 2 −3; 3 λ 5| = 2(10 + 3λ) + 1(5 + 9) + 1(λ − 6) = 20 + 6λ + 14 + λ − 6 = 28 + 7λ = 0, so **λ = −4**.

**Example 94.23.** Tetrahedron with vertices O(0,0,0), A(1,0,0), B(0,2,0), C(0,0,3): volume = ⅙|det| = ⅙·6 = **1**.

---

## 94.9 Putting the Products Together
| Quantity | Formula | Result |
|---|---|---|
| Length | \|a\| = √(a · a) | scalar |
| Angle | cos θ = a · b/(\|a\|\|b\|) | scalar |
| Projection of a on b | (a · b)/\|b\| | scalar |
| Perpendicular direction | a × b | vector |
| Area of parallelogram | \|a × b\| | scalar |
| Volume of parallelepiped | \|a · (b × c)\| | scalar |
| Work | F · d | scalar |
| Torque | r × F | vector |

---

## Common Mistakes
1. Adding position vectors when you need a **difference**: PQ = q − p, not p − q.
2. Treating a × b as commutative. b × a = −(a × b).
3. Taking a · b to be a vector, or a × b to be a scalar.
4. Using direction **ratios** where direction **cosines** are required without normalising.
5. Using the internal-division formula for an external ratio (check the minus sign).
6. Forgetting the **absolute value** in the area and volume formulas.
7. Saying a · b = 0 means a = 0 or b = 0; it can also mean a ⊥ b.
8. Using the cross product of 2D vectors without embedding them in three dimensions (write k-component 0).
9. Believing a · b = a · c implies b = c. It implies only a · (b − c) = 0.

---

## Practice Sets

### Level A — Skills
1. P(2,3,1), Q(4,1,4). Find PQ and |PQ|.
2. Find the unit vector along a = 2i + 3j + 6k and a vector of magnitude 14 in the same direction.
3. Find the direction cosines of the line through (1,2,3) and (3,−1,9).
4. A vector makes equal angles with the three axes. Find the angle.
5. If l = ½ and m = 1/√2, find n.
6. A(1,2,3), B(7,8,9). Find the points dividing AB internally 1 : 2 and externally 2 : 1, and the midpoint.
7. Show that (1,2,3), (3,4,5), (5,6,7) are collinear.
8. a = (1,2,3), b = (3,−1,2). Find a · b, the angle and the vector projection of a on b.
9. Find λ so that 2i + λj + k ⊥ i − 2j + 3k.
10. If |a| = 3, |b| = 4 and the angle is 60°, find |a + b| and |a − b|.
11. Find a × b for a = (1,2,3), b = (3,−1,2), the area of the parallelogram, and the unit vector perpendicular to both.
12. Find the area of the triangle with vertices A(1,1,2), B(2,3,5), C(1,5,5).
13. Compute [a b c] for a = (1,2,3), b = (3,−1,2), c = (2,1,−1).
14. Show that (1,2,3), (4,5,6), (7,8,9) are coplanar.

### Level B — Applications and reasoning
15. Find the angle between the vectors i + j and j + k.
16. Find λ such that 2i − j + k, i + 2j − 3k and 3i + λj + 5k are coplanar.
17. A force 2i + 3j − k moves a particle with displacement 3i − 2j + 4k. Find the work done.
18. Diagonals of a parallelogram are 3i + j − 2k and i − 3j + 4k. Find its area.
19. Find |a × b| if |a| = 2, |b| = 3 and a · b = 4.
20. Find the volume of the tetrahedron with vertices O(0,0,0), A(1,0,0), B(0,2,0), C(0,0,3).
21. Find the scalar projection of 2i − 3j + 6k on i + 2j + 2k and the angle between them.
22. Show that the points A(1,−2,−8), B(5,0,−2), C(11,3,7) are collinear and find the ratio in which B divides AC.
23. Find the unit vector perpendicular to both p = (2,1,−1) and q = (1,−1,2), and the area of the parallelogram on p and q. Also find the angle between p and q.
24. Show that the vectors a = (2,−1,2) and b = (1,2,−2) have a × b = (−2, 6, 5) and verify Lagrange's identity.

### Level C — Challenge / HOTS
25. Prove that |a × b|² + (a · b)² = |a|²|b|².
26. Prove that if |a| = |b| then (a + b) ⊥ (a − b), and deduce that the angle in a semicircle is a right angle.
27. Prove that the area of triangle ABC is ½|AB × AC| and deduce the formula ½|a × b + b × c + c × a| in terms of position vectors.
28. Show that a · (b × c) = 0 if two of the three vectors are equal.
29. Prove that the medians of a triangle are concurrent at (a + b + c)/3.
30. If a · b = a · c and a × b = a × c with a ≠ 0, prove b = c.

---

## Chapter Summary
- Vectors have magnitude and direction; PQ = q − p; r = xi + yj + zk, |r| = √(x² + y² + z²).
- Direction cosines (l, m, n) = r/|r|, l² + m² + n² = 1.
- Triangle/parallelogram laws; a ∥ b ⇔ a = λb.
- Section formula: internal (mb + na)/(m + n); external (mb − na)/(m − n).
- a · b = |a||b| cos θ = Σaᵢbᵢ; projection (a · b)/|b|; perpendicular ⇔ a · b = 0; W = F · d.
- a × b = |a||b| sin θ n̂ = determinant; area of parallelogram |a × b|; Lagrange's identity.
- [a b c] = a · (b × c) = 3×3 determinant; volume |[a b c]|; coplanar ⇔ 0.

---

## Answer Key
1. PQ = (2, −2, 3); |PQ| = √17.
2. (2/7, 3/7, 6/7); (4, 6, 12).
3. (2/7, −3/7, 6/7).
4. arccos(1/√3) ≈ 54.74°.
5. l² + m² + n² = 1 gives n² = 1 − ¼ − ½ = ¼, n = ±½.
6. Internal 1 : 2: (3, 4, 5); external 2 : 1: (13, 14, 15); midpoint (4, 5, 6).
7. AB = BC = (2,2,2).
8. a · b = 7; θ = 60°; vector projection (3/2, −1/2, 1).
9. λ = 5/2.
10. |a + b| = √37, |a − b| = √13.
11. (7, 7, −7); area 7√3; unit vector ±(1, 1, −1)/√3.
12. √61/2.
13. 28.
14. The determinant is 0.
15. cos θ = 1/2, θ = 60°.
16. λ = −4.
17. −4.
18. 5√3.
19. 2√5.
20. 1.
21. (2,−3,6) · (1,2,2) = 8, |(1,2,2)| = 3, so the scalar projection is 8/3; cos θ = 8/(7·3) = 8/21, θ ≈ 67.6°.
22. AB = (4,2,6), BC = (6,3,9) = (3/2)AB, collinear. B divides AC in the ratio AB : BC = 4 : 6 = 2 : 3.
23. p × q = (1, −5, −3), |p × q| = √35, unit vector ±(1, −5, −3)/√35, area √35. p · q = −1, |p| = |q| = √6, cos θ = −1/6, θ ≈ 99.6°.
24. a × b = ((−1)(−2) − 2·2, −(2·(−2) − 2·1), 2·2 − (−1)(1)) = (−2, 6, 5); |a × b|² = 4 + 36 + 25 = 65. a · b = 2 − 2 − 4 = −4; |a|² = |b|² = 9; 65 + 16 = 81 = 9·9 ✓.
25. See §106.7 (Lagrange's identity).
26. (a + b) · (a − b) = |a|² − |b|² = 0. In a circle with centre O and diameter AB, take OA = a, OB = −a and OC = c with |c| = |a|; then AC · BC = (c − a) · (c + a) = |c|² − |a|² = 0.
27. Area of the parallelogram on AB, AC is |AB × AC|; AB = b − a, AC = c − a, so AB × AC = (b − a) × (c − a) = b × c − b × a − a × c + a × a = b × c + a × b + c × a. The area is ½|a × b + b × c + c × a|.
28. If b = c, b × c = 0; if a = b, a · (a × c) = 0 because a × c ⊥ a; similarly a = c. So the determinant has two equal rows and is 0.
29. See Example 94.10: (a + b + c)/3 lies on each median, dividing it 2 : 1.
30. a · (b − c) = 0 and a × (b − c) = 0. Let d = b − c. Then a ⊥ d or d = 0, and a ∥ d or d = 0. A non-zero a cannot be both perpendicular and parallel to a non-zero d, so d = 0 and b = c.
