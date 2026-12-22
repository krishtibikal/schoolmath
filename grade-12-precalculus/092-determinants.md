# Chapter 92 — Determinants
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Evaluate determinants of order 2 and 3 by expansion along any row or column and by Sarrus's rule.
- Find minors and cofactors and use the checkerboard sign pattern.
- State and prove the main properties of determinants, and use them to simplify and to prove identities.
- Use a determinant to find the area of a triangle and to test whether three points are collinear.
- Find the adjoint and the inverse of a square matrix; use |A·adj A| facts such as |adj A| = |A|ⁿ⁻¹.
- Solve a system of linear equations by the matrix method X = A⁻¹B and by Cramer's rule.
- Decide whether a system is consistent (unique solution, infinitely many solutions, or no solution).
- Interpret |det A| as an area-scaling (or volume-scaling) factor.

## Vocabulary
**determinant**, **order**, **minor**, **cofactor**, **expansion (along a row or column)**, **Sarrus's rule**, **singular matrix**, **non-singular matrix**, **adjoint (adjugate)**, **inverse**, **Cramer's rule**, **consistent system**, **inconsistent system**, **homogeneous system**.

**Notation.** A determinant is defined only for a **square** matrix. For A = [a b; c d] we write det A = |A| = |a b; c d|. Vertical bars mean "determinant", not absolute value. Rows are separated by semicolons, as in Chapter 91.

---

## 92.1 Determinants of Order 1 and 2
For A = [a], |A| = a. For a 2×2 matrix,

**|a b; c d| = ad − bc.**

The product along the main diagonal minus the product along the other diagonal.

**Example 92.1.** |2 −1; 3 4| = 2·4 − (−1)(3) = 8 + 3 = **11**.

**Example 92.2.** Find x if |x 2; 18 x| = |6 2; 18 6|.
*Solution.* x² − 36 = 36 − 36 = 0, so x² = 36 and **x = ±6**.

**Why this number matters.** A 2×2 system ax + by = e, cx + dy = f has a unique solution exactly when ad − bc ≠ 0 (§105.8). The determinant is the single number that decides it.

---

## 92.2 Determinants of Order 3
Expanding along the first row,

**|a₁ a₂ a₃; b₁ b₂ b₃; c₁ c₂ c₃| = a₁|b₂ b₃; c₂ c₃| − a₂|b₁ b₃; c₁ c₃| + a₃|b₁ b₂; c₁ c₂|.**

Each 2×2 determinant is obtained by deleting the row and column of the entry it multiplies. Signs alternate + − +.

**Sarrus's rule (order 3 only).** Copy the first two columns to the right of the determinant. Add the products along the three down-right diagonals and subtract the products along the three up-right diagonals.

![Sarrus's rule](assets/ch092-sarrus.svg)

Sarrus's rule works **only** for 3×3 determinants. For larger determinants use expansion.

**Example 92.3.** Evaluate D = |2 1 3; 0 4 −1; 5 2 1|.
*Solution (expansion along row 1).* D = 2(4·1 − (−1)(2)) − 1(0·1 − (−1)(5)) + 3(0·2 − 4·5) = 2(6) − 1(5) + 3(−20) = 12 − 5 − 60 = **−53**.
*Check by Sarrus.* Down-right: 2·4·1 + 1·(−1)·5 + 3·0·2 = 8 − 5 + 0 = 3. Up-right: 3·4·5 + 2·(−1)·2 + 1·0·1 = 60 − 4 + 0 = 56. D = 3 − 56 = −53. ✓

**Example 92.4.** Evaluate |1 2 3; 4 5 6; 7 8 9|.
*Solution.* 1(45 − 48) − 2(36 − 42) + 3(32 − 35) = −3 + 12 − 9 = **0**. Row 3 − Row 2 = Row 2 − Row 1 = (3, 3, 3), so the rows are dependent.

---

## 92.3 Minors and Cofactors
The **minor** Mᵢⱼ of the entry aᵢⱼ is the determinant of the matrix left after deleting row i and column j. The **cofactor** is **Cᵢⱼ = (−1)ⁱ⁺ʲ Mᵢⱼ**. The sign (−1)ⁱ⁺ʲ follows a checkerboard:

[+ − +; − + −; + − +]

![Minor and cofactor](assets/ch092-cofactor.svg)

**Expansion theorem.** The determinant equals the sum of (entry × cofactor) along **any** row or **any** column:

|A| = aᵢ₁Cᵢ₁ + aᵢ₂Cᵢ₂ + aᵢ₃Cᵢ₃ (any fixed i) and |A| = a₁ⱼC₁ⱼ + a₂ⱼC₂ⱼ + a₃ⱼC₃ⱼ (any fixed j).

**Foreign-cofactor property.** If entries of one row are multiplied by the cofactors of a *different* row, the sum is **0**: aᵢ₁Cⱼ₁ + aᵢ₂Cⱼ₂ + aᵢ₃Cⱼ₃ = 0 for i ≠ j. (It is the determinant of a matrix with two equal rows; see Property 4.)

**Strategy.** Expand along the row or column with the most zeros.

**Example 92.5.** For A = [2 1 3; 0 4 −1; 5 2 1] list all cofactors.
*Solution.*
C₁₁ = +(4·1 + 2) = 6, C₁₂ = −(0·1 + 5) = −5, C₁₃ = +(0 − 20) = −20.
C₂₁ = −(1·1 − 3·2) = 5, C₂₂ = +(2·1 − 3·5) = −13, C₂₃ = −(2·2 − 1·5) = 1.
C₃₁ = +(1·(−1) − 3·4) = −13, C₃₂ = −(2·(−1) − 0) = 2, C₃₃ = +(8 − 0) = 8.
Check: expanding along row 1, 2(6) + 1(−5) + 3(−20) = −53 ✓. Foreign check: row 1 with cofactors of row 2: 2(5) + 1(−13) + 3(1) = 0 ✓.

**Example 92.6.** Evaluate |3 0 2; 1 0 4; 5 −2 1| by the best expansion.
*Solution.* Column 2 has two zeros. Only the entry −2 (position (3,2)) contributes, with sign (−1)³⁺² = −1: det = (−2)·(−1)·|3 2; 1 4| = 2(12 − 2) = **20**.

---

## 92.4 Properties of Determinants
Let A be a square matrix of order 3 (the proofs are the same in any order).

**P1. |Aᵀ| = |A|.** Rows and columns play the same role, so every statement below holds for columns too.
*Proof.* Expand |A| along row 1 and |Aᵀ| along column 1. Both give a₁₁(a₂₂a₃₃ − a₂₃a₃₂) − a₁₂(a₂₁a₃₃ − a₂₃a₃₁) + a₁₃(a₂₁a₃₂ − a₂₂a₃₁). ∎

**P2. Swapping two rows (or columns) changes the sign of the determinant.**
*Proof (order 2).* |c d; a b| = cb − da = −(ad − bc) = −|a b; c d|. For order 3, expand so that the swapped rows lie in a 2×2 minor and apply the order-2 result to each minor. ∎

**P3. If two rows (or columns) are identical, |A| = 0.**
*Proof.* Swapping the two identical rows leaves A unchanged but, by P2, reverses the sign: |A| = −|A|, so |A| = 0. ∎

**P4. Multiplying every entry of one row (or column) by k multiplies the determinant by k.** Hence a common factor of a row can be taken outside. Consequently |kA| = kⁿ|A| for an n×n matrix, since all n rows each contribute a factor k.
*Proof.* Expand along the scaled row; every term contains exactly one entry of that row. ∎

**P5. Adding a multiple of one row to another leaves the determinant unchanged** (R₁ → R₁ + kR₂).
*Proof.* Expanding along row 1 after the operation gives |A| + k·(determinant with rows 1 and 2 equal) = |A| + 0. ∎
This is the workhorse of simplification: it creates zeros without changing the value.

**P6. If every entry of a row is a sum of two terms, the determinant splits into a sum:**
|a₁+x a₂+y a₃+z; b₁ b₂ b₃; c₁ c₂ c₃| = |a₁ a₂ a₃; b₁ b₂ b₃; c₁ c₂ c₃| + |x y z; b₁ b₂ b₃; c₁ c₂ c₃|.

**P7. |AB| = |A|·|B|** for square matrices of the same order (statement; the proof uses elementary matrices). Consequences: |Aⁿ| = |A|ⁿ, and if A is invertible then |A⁻¹| = 1/|A|, because |A||A⁻¹| = |I| = 1.

**P8. A triangular (or diagonal) matrix has determinant equal to the product of its diagonal entries.**

**P9. A row or column of zeros gives determinant 0.**

**Skew-symmetric matrices of odd order.** If Aᵀ = −A and n is odd, then |A| = 0.
*Proof.* |Aᵀ| = |−A| = (−1)ⁿ|A| = −|A|. But |Aᵀ| = |A| by P1, so |A| = −|A| and |A| = 0. ∎

**Example 92.7 (using P5 and P4).** Show that |1 1 1; a b c; a² b² c²| = (a − b)(b − c)(c − a).
*Solution.* Apply C₁ → C₁ − C₂, then C₂ → C₂ − C₃:
|0 0 1; a−b b−c c; a²−b² b²−c² c²| = (a−b)(b−c)|0 0 1; 1 1 c; a+b b+c c²|.
Expand along row 1: the only entry is 1 in position (1,3), sign +: (a−b)(b−c)·|1 1; a+b b+c| = (a−b)(b−c)((b+c) − (a+b)) = (a−b)(b−c)(c−a). ∎

**Example 92.8.** Prove that |b+c a a; b c+a b; c c a+b| = 4abc.
*Solution.* Apply R₁ → R₁ − R₂ − R₃: the first row becomes (b+c−b−c, a−(c+a)−c, a−b−(a+b)) = (0, −2c, −2b). Then
|0 −2c −2b; b c+a b; c c a+b|. Expanding along row 1:
0 − (−2c)(b(a+b) − bc) + (−2b)(bc − c(c+a))
= 2c·b(a + b − c) − 2b·c(b − c − a)
= 2bc[(a + b − c) − (b − c − a)] = 2bc(2a) = **4abc**. ∎

**Example 92.9.** Show that A = [0 2 −3; −2 0 4; 3 −4 0] has |A| = 0.
*Solution.* Aᵀ = −A and the order is 3 (odd), so |A| = 0. Direct check: 0 − 2(0 − 12) + (−3)(8 − 0) = 24 − 24 = 0 ✓.

---

## 92.5 Area of a Triangle; Collinearity
The triangle with vertices (x₁,y₁), (x₂,y₂), (x₃,y₃) has area

**Δ = ½ · | |x₁ y₁ 1; x₂ y₂ 1; x₃ y₃ 1| |.**

(The outer bars are absolute value: area is never negative. The determinant itself may be negative, depending on the order of the vertices.)

![Area of a triangle by determinant](assets/ch092-triarea.svg)

*Why.* Translate so that (x₁,y₁) is the origin; the triangle is then half the parallelogram spanned by the vectors (x₂−x₁, y₂−y₁) and (x₃−x₁, y₃−y₁), whose area is the absolute value of the 2×2 determinant of those two vectors. Expanding the 3×3 determinant gives exactly that 2×2 determinant (use R₂ → R₂ − R₁, R₃ → R₃ − R₁).

**Collinearity.** Three points are collinear exactly when the triangle has area 0, i.e. when the determinant is 0. For a general point (x, y) on the line through two given points, set the determinant equal to 0: this gives the **equation of the line**.

**Example 92.10.** Find the area of the triangle with vertices (1,1), (5,2), (3,6).
*Solution.* |1 1 1; 5 2 1; 3 6 1| = 1(2−6) − 1(5−3) + 1(30−6) = −4 − 2 + 24 = 18. Area = ½·18 = **9** square units.

**Example 92.11.** Are (1,2), (3,5), (5,8) collinear?
*Solution.* |1 2 1; 3 5 1; 5 8 1| = 1(5−8) − 2(3−5) + 1(24−25) = −3 + 4 − 1 = 0. **Yes.**

**Example 92.12.** Find k so that (1,2), (3,k), (5,8) are collinear.
*Solution.* |1 2 1; 3 k 1; 5 8 1| = 1(k−8) − 2(3−5) + 1(24−5k) = k − 8 + 4 + 24 − 5k = 20 − 4k = 0, so **k = 5**.

**Example 92.13 (equation of a line).** Line through (1,2) and (3,8).
*Solution.* |x y 1; 1 2 1; 3 8 1| = x(2−8) − y(1−3) + 1(8−6) = −6x + 2y + 2 = 0, i.e. **3x − y − 1 = 0**. Check: (1,2): 3 − 2 − 1 = 0 ✓; (3,8): 9 − 8 − 1 = 0 ✓.

---

## 92.6 Adjoint and Inverse
The **adjoint (adjugate)** of a square matrix A, written **adj A**, is the **transpose of the matrix of cofactors**.

**Fundamental identity.** **A·(adj A) = (adj A)·A = |A|·I.**
*Why (order 3).* The (i,j) entry of A·(adj A) is aᵢ₁Cⱼ₁ + aᵢ₂Cⱼ₂ + aᵢ₃Cⱼ₃. This equals |A| when i = j (expansion theorem) and 0 when i ≠ j (foreign-cofactor property). ∎

**Inverse.** If |A| ≠ 0 (A is **non-singular**), then

**A⁻¹ = (1/|A|)·adj A.**

If |A| = 0, A is **singular** and has no inverse. Thus **A is invertible ⇔ |A| ≠ 0.**

*Consequences.* For an n×n matrix A:
1. |adj A| = |A|ⁿ⁻¹. (Take determinants of A·adj A = |A|I: |A|·|adj A| = |A|ⁿ; divide by |A| when |A| ≠ 0.)
2. adj(AB) = (adj B)(adj A) and (AB)⁻¹ = B⁻¹A⁻¹.
3. adj(Aᵀ) = (adj A)ᵀ.
4. For a 2×2 matrix, adj [a b; c d] = [d −b; −c a], so A⁻¹ = (1/(ad−bc))[d −b; −c a].

**Example 92.14.** Find the inverse of A = [2 −1; 3 4].
*Solution.*

- |A| = 11.
- adj A = [4 1; −3 2].
- A⁻¹ = (1/11)[4 1; −3 2].
- Check: row 1 of A, (2, −1), with the columns of adj A, (4, −3) and (1, 2), gives 8 + 3 = 11 and 2 − 2 = 0; row 2, (3, 4), gives 12 − 12 = 0 and 3 + 8 = 11.
- So A·adj A = 11I ✓.

**Example 92.15.** Find the inverse of A = [1 2 3; 0 1 4; 5 6 0].
*Solution.* |A| = 1(0 − 24) − 2(0 − 20) + 3(0 − 5) = −24 + 40 − 15 = 1.
Cofactors: C₁₁ = −24, C₁₂ = 20, C₁₃ = −5; C₂₁ = 18, C₂₂ = −15, C₂₃ = 4; C₃₁ = 5, C₃₂ = −4, C₃₃ = 1.
adj A = (cofactor matrix)ᵀ = [−24 18 5; 20 −15 −4; −5 4 1]. Since |A| = 1,

**A⁻¹ = [−24 18 5; 20 −15 −4; −5 4 1].**

**Example 92.16.** A = [2 1 1; 1 3 2; 1 0 0]. Find A⁻¹.
*Solution.*

- Expand along row 3: |A| = 1·|1 1; 3 2| = 2 − 3 = −1.
- Cofactors give adj A = [0 0 −1; 2 −1 −3; −3 1 5].
- So A⁻¹ = −adj A = [0 0 1; −2 1 3; 3 −1 −5].
- (Check the (1,3) entry: row 1 of A with column 3 of A⁻¹: 2·1 + 1·3 + 1·(−5) = 0, and the (1,1) entry: 0 − 2 + 3 = 1 ✓.)

**Example 92.17 (|adj A|).** If A is 3×3 with |A| = 5, then |adj A| = 5² = **25**, |2A| = 2³·5 = **40**, |A⁻¹| = **1/5**, and |A³| = **125**.

**Example 92.18 (product rule).** A = [1 2; 3 4], B = [0 1; 5 2]. Then AB = [10 5; 20 11], |AB| = 110 − 100 = 10, and |A||B| = (−2)(−5) = 10 ✓.

---

## 92.7 Solving Systems: The Matrix Method
A system of three equations in three unknowns

a₁x + b₁y + c₁z = d₁, a₂x + b₂y + c₂z = d₂, a₃x + b₃y + c₃z = d₃

is written **AX = B**, with A the matrix of coefficients, X = [x; y; z] and B = [d₁; d₂; d₃].

- If **|A| ≠ 0**, multiply by A⁻¹: **X = A⁻¹B**. The solution is **unique**.
- If **|A| = 0**, compute **(adj A)B**.
  - If (adj A)B ≠ O, the system is **inconsistent** (no solution).
  - If (adj A)B = O, the system is either consistent with infinitely many solutions or inconsistent; for the school-level problems in this chapter it is consistent with infinitely many solutions.

**Example 92.19.** Solve 2x + y + 3z = 38, x + 2y + z = 25, 3x + y + 2z = 47 (a shopping-prices problem).
*Solution.* A = [2 1 3; 1 2 1; 3 1 2], |A| = 2(4−1) − 1(2−3) + 3(1−6) = 6 + 1 − 15 = −8 ≠ 0. A unique solution exists.
Using Cramer's determinants (next section): Dₓ = −96, D_y = −40, D_z = −24, so x = 12, y = 5, z = 3.
Check: 24 + 5 + 9 = 38 ✓; 12 + 10 + 3 = 25 ✓; 36 + 5 + 6 = 47 ✓.
*Meaning.* Three items cost ₹12, ₹5 and ₹3 respectively.

**Example 92.20 (matrix method).** Solve x + y + z = 6, 2x − y + z = 3, x + 2y − z = 2.
*Solution.* A = [1 1 1; 2 −1 1; 1 2 −1]. |A| = 1(1 − 2) − 1(−2 − 1) + 1(4 + 1) = −1 + 3 + 5 = 7.
Cofactors: C₁₁ = −1, C₁₂ = 3, C₁₃ = 5; C₂₁ = 3, C₂₂ = −2, C₂₃ = −1; C₃₁ = 2, C₃₂ = −(1 − 2) = 1, C₃₃ = −1 − 2 = −3.
adj A = [−1 3 2; 3 −2 1; 5 −1 −3]. X = (1/7)·adj A·[6; 3; 2] = (1/7)[−6 + 9 + 4; 18 − 6 + 2; 30 − 3 − 6] = (1/7)[7; 14; 21] = [1; 2; 3].
**x = 1, y = 2, z = 3.** Check: 1 + 2 + 3 = 6 ✓; 2 − 2 + 3 = 3 ✓; 1 + 4 − 3 = 2 ✓.

**Example 92.21 (singular coefficient matrix).** Examine x + y + z = 6, x + 2y + 3z = 14, x + 4y + 7z = 30.
*Solution.* |A| = 1(14 − 12) − 1(7 − 3) + 1(4 − 2) = 2 − 4 + 2 = 0. Here adj A = [2 −3 1; −4 6 −2; 2 −3 1], and (adj A)B = [12 − 42 + 30; −24 + 84 − 60; 12 − 42 + 30] = O for B = [6; 14; 30], so the system is **consistent with infinitely many solutions**. Subtracting equations gives y + 2z = 8; so y = 8 − 2z, x = z − 2, and (x, y, z) = (z − 2, 8 − 2z, z) for any z. For z = 2: (0, 4, 2) works in all three equations.
With the third right-hand side changed to 22, (adj A)B = [−8; 16; −8] ≠ O: the system is **inconsistent**.

---

## 92.8 Cramer's Rule and the Geometry of Systems
**Cramer's rule.** If D = |A| ≠ 0, the system AX = B has the unique solution

**x = Dₓ/D, y = D_y/D, z = D_z/D,**

where Dₓ is the determinant obtained from A by replacing the **x-column** by B (and likewise for y, z). The proof is X = A⁻¹B = (1/D)(adj A)B: the first entry of (adj A)B is d₁C₁₁ + d₂C₂₁ + d₃C₃₁, which is the expansion of Dₓ along the replaced column.

**Example 92.22.** Solve 3x + y = 7, x + 2y = 4.
*Solution.* D = 6 − 1 = 5, Dₓ = |7 1; 4 2| = 10, D_y = |3 7; 1 4| = 5. x = 2, y = 1.

**Example 92.23.** Solve Example 92.20 by Cramer's rule:

- D = 7.
- Dₓ = |6 1 1; 3 −1 1; 2 2 −1| = 6(1 − 2) − 1(−3 − 2) + 1(6 + 2) = −6 + 5 + 8 = 7, so x = 1.
- D_y = |1 6 1; 2 3 1; 1 2 −1| = 14 and D_z = |1 1 6; 2 −1 3; 1 2 2| = 21, giving y = 2 and z = 3.

### The three cases for a 2×2 system
![Three cases for two lines](assets/ch092-lines.svg)

| Condition | Geometry | Solutions |
|---|---|---|
| D ≠ 0 | Lines intersect | exactly one |
| D = 0 and Dₓ or D_y ≠ 0 | Parallel lines | none (inconsistent) |
| D = 0 and Dₓ = D_y = 0 | Same line | infinitely many |

For a **homogeneous** system AX = O: it always has the trivial solution X = O. It has non-trivial solutions exactly when |A| = 0.

**Example 92.24.** For what k does kx + 3y = 0, 12x + ky = 0 have a non-zero solution?
*Solution.* |k 3; 12 k| = k² − 36 = 0, so **k = ±6**.

---

## 92.9 Geometric Meaning: The Scaling Factor
Multiplying the plane by a matrix A sends each point P to AP. Every area is multiplied by |det A| (and a negative determinant means the orientation is reversed, as in a reflection).

![The determinant as an area-scaling factor](assets/ch092-scaling.svg)

For A = [3 1; 1 2], the unit square (spanned by e₁ and e₂) goes to the parallelogram spanned by the columns (3, 1) and (1, 2), whose area is |3·2 − 1·1| = **5**. If |det A| = 0 the plane is flattened onto a line or point, so A has no inverse. In three dimensions |det A| scales volume; Chapter 94 shows the volume of a parallelepiped is a 3×3 determinant (the scalar triple product).

---

## Common Mistakes
1. **Using Sarrus's rule on a 4×4.** It works only for 3×3.
2. **Forgetting the sign pattern** (−1)ⁱ⁺ʲ when forming cofactors; the entry a₁₂ always carries a minus.
3. **|kA| = k|A|.** It is kⁿ|A|; every row gets multiplied by k.
4. **|A + B| = |A| + |B|.** False in general; only a single row can be split (P6).
5. **Forgetting the transpose in the adjoint.** adj A is the *transpose* of the cofactor matrix.
6. **Forgetting 1/|A|** in A⁻¹, or computing the inverse of a singular matrix.
7. **Dropping the absolute value** in the area formula, which can give negative area.
8. **Scaling a row while swapping or adding**: R₁ → kR₁ + R₂ changes |A| by a factor k. Only R₁ → R₁ + kR₂ leaves it unchanged.
9. **Concluding "no solution" when |A| = 0** without computing (adj A)B.

---

## Practice Sets

### Level A — Skills
1. Evaluate |2 −1; 3 4| and |−2 5; 4 −10|.
2. Evaluate |1 2 3; 0 1 4; 5 6 0| by expansion along column 1.
3. Evaluate |1 2 3; 4 5 6; 7 8 9|. What does the result tell you about the matrix?
4. For A = [2 1 3; 0 4 −1; 5 2 1], find |A|, all nine cofactors and adj A.
5. Find x if |x 2; 18 x| = |6 2; 18 6|.
6. Show that (1,2), (3,5), (5,8) are collinear, and find k so that (1,2), (3,k), (5,8) are collinear.
7. Find the area of the triangle with vertices (0,0), (4,0), (0,6).
8. Find the inverse of [2 −1; 3 4].
9. Solve 2x + y + 3z = 38, x + 2y + z = 25, 3x + y + 2z = 47 by Cramer's rule.
10. Solve x + y + z = 6, 2x − y + z = 3, x + 2y − z = 2 by the matrix method.
11. Find the inverse of [2 1 1; 1 3 2; 1 0 0].
12. Find all k for which [k 3; 12 k] is singular.
13. Examine the consistency of x + y + z = 6, x + 2y + 3z = 14, x + 4y + 7z = 30, and of the same system with 22 in place of 30.
14. Find the equation of the line through (1,2) and (3,8) using a determinant.

### Level B — Applications and reasoning
15. A is a 3×3 matrix with |A| = 5. Find |2A|, |adj A|, |A⁻¹| and |A³|.
16. Without expanding, show that A = [0 2 −3; −2 0 4; 3 −4 0] is singular.
17. Prove |b+c a a; b c+a b; c c a+b| = 4abc.
18. Prove |a+b b+c c+a; b+c c+a a+b; c+a a+b b+c| = 2(a³ + b³ + c³ − 3abc).
19. Prove |1 a b+c; 1 b c+a; 1 c a+b| = 0.
20. Solve for x: |x+1 3 5; 2 x+2 5; 2 3 x+4| = 0.
21. Verify |AB| = |A||B| for A = [1 2; 3 4], B = [0 1; 5 2].
22. The vertices of a triangle are (1,1), (5,2), (3,6). Find its area, and the area of the image triangle under the matrix [3 1; 1 2].
23. Three items cost x, y, z rupees and satisfy 2x + y + 3z = 38, x + 2y + z = 25, 3x + y + 2z = 47. Interpret the answer in rupees and state which item is cheapest.
24. Show that for a 3×3 matrix with |A| = −53 (see Problem 4), |adj A| = 2809, and find (adj A)(A) to confirm it equals −53I.

### Level C — Challenge / HOTS
25. Prove that for an n×n non-singular matrix, |adj A| = |A|ⁿ⁻¹, and deduce that adj(adj A) = |A|ⁿ⁻²A for n = 3 with the matrix of Problem 4.
26. Prove |1 1 1; a b c; a³ b³ c³| = (a − b)(b − c)(c − a)(a + b + c).
27. If A is non-singular and A² = A, prove A = I. What if A is singular?
28. If A and B are n×n with AB = O and |A| ≠ 0, what is B? Explain using inverses.
29. Show that the area of the triangle with vertices (x₁,y₁), (x₂,y₂), (x₃,y₃) is unchanged if all three points are translated by the same vector.
30. A square is mapped by [1 2; 3 4]. By what factor does its area change, and is its orientation preserved?

---

## Chapter Summary
- |a b; c d| = ad − bc. A 3×3 determinant expands along any row or column with signs (−1)ⁱ⁺ʲ.
- Row/column swap reverses the sign; equal rows give 0; a row factor comes out; R₁ → R₁ + kR₂ preserves the value; |Aᵀ| = |A|; |AB| = |A||B|; |kA| = kⁿ|A|.
- Odd-order skew-symmetric matrices have determinant 0.
- Area of a triangle = ½|det [x y 1 rows]|; zero ⇔ collinear.
- adj A = (cofactor matrix)ᵀ; A·adj A = |A|I; A⁻¹ = adj A/|A|; |adj A| = |A|ⁿ⁻¹; A is invertible ⇔ |A| ≠ 0.
- AX = B: |A| ≠ 0 ⇒ X = A⁻¹B (Cramer: x = Dₓ/D, …). |A| = 0: (adj A)B ≠ O ⇒ inconsistent; (adj A)B = O ⇒ infinitely many solutions.
- |det A| is the area (volume) scaling factor of the transformation X ↦ AX.

---

## Answer Key
1. 11; |−2 5; 4 −10| = 20 − 20 = 0.
2. 1(0 − 24) − 0 + 5(8 − 3) = −24 + 25 = 1.
3. 0. The rows are linearly dependent (R₃ − R₂ = R₂ − R₁), so the matrix is singular.
4. |A| = −53. Cofactors [6 −5 −20; 5 −13 1; −13 2 8]; adj A = [6 5 −13; −5 −13 2; −20 1 8].
5. x = ±6.
6. First determinant = 0, so collinear; k = 5.
7. |0 0 1; 4 0 1; 0 6 1| = 24; area = 12.
8. (1/11)[4 1; −3 2].
9. D = −8, Dₓ = −96, D_y = −40, D_z = −24; x = 12, y = 5, z = 3.
10. x = 1, y = 2, z = 3.
11. [0 0 1; −2 1 3; 3 −1 −5].
12. k² − 36 = 0, so k = ±6.
13. |A| = 0. adj A·[6; 14; 30] = O, so consistent with infinitely many solutions (x, y, z) = (z − 2, 8 − 2z, z). With 22: adj A·B = [−8; 16; −8] ≠ O, inconsistent.
14. 3x − y − 1 = 0.
15. |2A| = 40, |adj A| = 25, |A⁻¹| = 1/5, |A³| = 125.
16. Aᵀ = −A and the order is odd, so |A| = 0.
17. Apply R₁ → R₁ − R₂ − R₃ to get (0, −2c, −2b), then expand (Example 92.8): 4abc.
18. Add all columns into C₁ to get the factor 2(a + b + c); the remaining determinant gives a² + b² + c² − ab − bc − ca; the product is 2(a³ + b³ + c³ − 3abc).
19. C₃ → C₃ + C₂ makes column 3 equal to (a+b+c)·(column of 1s), proportional to column 1, so the determinant is 0.
20. Expanding gives (x − 1)²(x + 9) = 0, so x = 1 (twice) or x = −9.
21. AB = [10 5; 20 11], |AB| = 10; |A| = −2, |B| = −5, product 10 ✓.
22. 9. The determinant of [3 1; 1 2] is 5, so the image has area 45.
23. Items cost ₹12, ₹5, ₹3; the third is cheapest.
24. |adj A| = (−53)² = 2809. A·adj A = −53I by direct multiplication (e.g. row 1 · column 1: 2·6 + 1·(−5) + 3·(−20) = −53; row 1 · column 2: 2·5 + 1·(−13) + 3·1 = 0).
25. From A·adj A = |A|I: |A||adj A| = |A|ⁿ, so |adj A| = |A|ⁿ⁻¹. Also adj(adj A)·adj A = |adj A|I, and adj A·A = |A|I gives adj(adj A) = |A|ⁿ⁻²A. For n = 3 and Problem 4, adj(adj A) = −53A.
26. Same column-reduction as Example 92.7; the extra factor is (a + b + c): the determinant equals (a − b)(b − c)(c − a)(a + b + c).
27. A⁻¹A² = A⁻¹A gives A = I. If A is singular there are non-identity examples, such as A = [1 0; 0 0].
28. A⁻¹(AB) = A⁻¹O gives B = O.
29. Translating changes rows to (xᵢ + h, yᵢ + k, 1); subtracting h and k times the last column from the first two columns leaves the determinant unchanged.
30. |det| = |4 − 6| = 2, so area doubles; det < 0, so orientation is reversed.
