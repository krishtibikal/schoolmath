# Chapter 91 — Matrices
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Read and write a matrix, state its order (dimension) and locate an entry aᵢⱼ.
- Recognise the standard types: row, column, square, diagonal, scalar, identity, zero, triangular.
- Add, subtract, scale and multiply matrices, and know exactly when each operation is defined.
- Prove and use the properties of matrix algebra, including the facts that AB ≠ BA in general and that AB = O does not force A = O or B = O.
- Find the transpose, recognise symmetric and skew-symmetric matrices, and write any square matrix as a symmetric part plus a skew-symmetric part.
- Use elementary row operations to simplify a matrix and to find an inverse.
- Define an invertible (non-singular) matrix, prove that an inverse is unique and that (AB)⁻¹ = B⁻¹A⁻¹.
- Model transformations of the plane, networks, production and cost problems, and population change with matrices.

## Vocabulary
**matrix (plural matrices)**, **entry (element)**, **order (dimension)**, **row matrix**, **column matrix**, **square matrix**, **diagonal matrix**, **scalar matrix**, **identity matrix**, **zero (null) matrix**, **equal matrices**, **transpose**, **symmetric**, **skew-symmetric**, **elementary row operation**, **invertible (non-singular) matrix**, **singular matrix**, **adjacency matrix**.

**Notation.** In running text a matrix is written with rows separated by semicolons: [1 2 3; 4 0 −1] is the matrix with rows (1 2 3) and (4 0 −1). Larger or more important matrices are displayed in blocks.

---

## 91.1 What Is a Matrix?
A **matrix** is a rectangular array of numbers arranged in **rows** (horizontal) and **columns** (vertical), enclosed in brackets. The numbers are the **entries** (elements). A matrix with m rows and n columns has **order** (dimension) **m × n**, read "m by n"; rows are always named first.

We write A = [aᵢⱼ] with i = 1, …, m (row number) and j = 1, …, n (column number). The entry aᵢⱼ sits in row i, column j.

![Anatomy of a matrix](assets/ch091-anatomy.svg)

A matrix with m rows and n columns has mn entries. A matrix with 12 entries can therefore have the orders 1×12, 2×6, 3×4, 4×3, 6×2 or 12×1.

**Why matrices?** A single table of numbers keeps related data together: sales of three products in two shops, the travel times between four towns, the coordinates of every corner of a polygon. Matrix arithmetic then processes the whole table at once, which is why matrices power computer graphics, networks, statistics and engineering.

**Example 91.1.** Construct the 2×3 matrix A = [aᵢⱼ] with aᵢⱼ = 2i − j.
*Solution.* a₁₁ = 2−1 = 1, a₁₂ = 2−2 = 0, a₁₃ = 2−3 = −1; a₂₁ = 4−1 = 3, a₂₂ = 4−2 = 2, a₂₃ = 4−3 = 1. So A = [1 0 −1; 3 2 1].

**Example 91.2.** Write the 3×3 matrix with aᵢⱼ = i² − j.
*Solution.*

- Row 1: 1−1, 1−2, 1−3 = 0, −1, −2.
- Row 2: 4−1, 4−2, 4−3 = 3, 2, 1.
- Row 3: 9−1, 9−2, 9−3 = 8, 7, 6.
- So A = [0 −1 −2; 3 2 1; 8 7 6].

---

## 91.2 Types of Matrices
| Type | Description | Example |
|---|---|---|
| **Row matrix** | one row (1 × n) | [3 −1 5] |
| **Column matrix** | one column (m × 1) | [2; 0; 7] |
| **Square matrix** | m = n; entries a₁₁, a₂₂, … form the **main diagonal** | [1 2; 3 4] |
| **Zero (null) matrix O** | every entry 0 | [0 0; 0 0] |
| **Diagonal matrix** | square; aᵢⱼ = 0 whenever i ≠ j | [2 0 0; 0 −3 0; 0 0 5] |
| **Scalar matrix** | diagonal with all diagonal entries equal | [4 0; 0 4] |
| **Identity matrix I** (Iₙ) | scalar matrix with 1's on the diagonal | [1 0; 0 1] |
| **Upper triangular** | square; aᵢⱼ = 0 for i > j | [1 2 3; 0 4 5; 0 0 6] |
| **Lower triangular** | square; aᵢⱼ = 0 for i < j | [1 0 0; 2 3 0; 4 5 6] |

**Equality.** Two matrices A = [aᵢⱼ] and B = [bᵢⱼ] are **equal** if they have the **same order** and aᵢⱼ = bᵢⱼ for every i, j.

**Example 91.3.** If [x + y 2; 5 x − y] = [6 2; 5 2], find x and y.
*Solution.* Equal entries give x + y = 6 and x − y = 2. Adding: 2x = 8, so x = 4, y = 2.

**Example 91.4.** If [2a + b  a − 2b; 5c − d  4c + 3d] = [4 −3; 11 24], find a, b, c, d.
*Solution.*

- First pair: 2a + b = 4 and a − 2b = −3, so b = 4 − 2a from the first equation.
- Substitute: a − 8 + 4a = −3 → a = 1, b = 2.
- Second pair: 5c − d = 11, 4c + 3d = 24: multiply the first by 3 and add: 15c − 3d + 4c + 3d = 33 + 24 → 19c = 57 → c = 3, d = 4.

---

## 91.3 Addition, Subtraction and Scalar Multiplication
Matrices of the **same order** are added (or subtracted) entry by entry. If A = [aᵢⱼ], B = [bᵢⱼ] are m × n, then A ± B = [aᵢⱼ ± bᵢⱼ]. A **scalar multiple** kA = [k·aᵢⱼ] multiplies every entry by the real number k.

**Properties** (for matrices A, B, C of the same order and scalars k, l). Each follows because it holds entry by entry for real numbers:
1. A + B = B + A (commutative).
2. (A + B) + C = A + (B + C) (associative).
3. A + O = A; A + (−A) = O, where −A = (−1)A.
4. k(A + B) = kA + kB; (k + l)A = kA + lA; (kl)A = k(lA).

**Proof of property 1.** The (i, j) entry of A + B is aᵢⱼ + bᵢⱼ = bᵢⱼ + aᵢⱼ, the (i, j) entry of B + A. Same order, same entries, so A + B = B + A. ∎

**Example 91.5.** Let A = [2 −1; 1 3] and B = [0 4; −2 1]. Find A + B and 3A − 2B.
*Solution.* A + B = [2+0  −1+4; 1−2  3+1] = [2 3; −1 4]. 3A = [6 −3; 3 9], 2B = [0 8; −4 2], so 3A − 2B = [6 −11; 7 7].

**Example 91.6.** Solve for X: 2X + [1 3; −2 0] = [5 −1; 4 6].
*Solution.* 2X = [5−1  −1−3; 4+2  6−0] = [4 −4; 6 6], so X = [2 −2; 3 3].

---

## 91.4 Matrix Multiplication
**Definition.** If A is m × n and B is n × p, then AB is the m × p matrix whose (i, j) entry is

cᵢⱼ = aᵢ₁b₁ⱼ + aᵢ₂b₂ⱼ + … + aᵢₙbₙⱼ,

that is, the dot product of **row i of A** with **column j of B**.

**Defined only if** the number of columns of A equals the number of rows of B. The "inner" orders must agree and the "outer" orders give the shape of the product: (m × **n**)(**n** × p) = m × p.

![Row by column multiplication](assets/ch091-matmul.svg)

**Why this odd rule?** Matrix multiplication is designed so that doing one linear process after another corresponds to multiplying their matrices. If B rewrites a pair (x, y) into (x′, y′) and A rewrites (x′, y′) into (x″, y″), the single matrix AB does both in one step. The row-by-column pattern is exactly the arithmetic of substituting one set of linear formulas into another.

**Example 91.7.** With A = [1 2 3; 4 0 −1] (2×3) and B = [2 1; 0 3; 5 −2] (3×2):
AB (2×2): c₁₁ = 1·2 + 2·0 + 3·5 = 17; c₁₂ = 1·1 + 2·3 + 3·(−2) = 1; c₂₁ = 4·2 + 0·0 + (−1)·5 = 3; c₂₂ = 4·1 + 0·3 + (−1)(−2) = 6. So AB = [17 1; 3 6].
BA (3×3) = [6 4 5; 12 0 −3; −3 10 17]. Even the orders differ: AB ≠ BA.

**Properties** (whenever the sums and products are defined):
1. (AB)C = A(BC) (associative).
2. A(B + C) = AB + AC and (A + B)C = AC + BC (distributive).
3. AI = IA = A for the identity matrix of the right order; k(AB) = (kA)B = A(kB).
4. **In general AB ≠ BA** (multiplication is not commutative).
5. AB = O does **not** imply A = O or B = O.
6. AB = AC does **not** imply B = C (no cancellation law).

**Proof of associativity** (sketch). Let A be m×n, B n×p, C p×q. The (i, l) entry of (AB)C is Σₖ (Σⱼ aᵢⱼbⱼₖ) cₖₗ = Σⱼ Σₖ aᵢⱼbⱼₖcₖₗ, and the (i, l) entry of A(BC) is Σⱼ aᵢⱼ (Σₖ bⱼₖcₖₗ), the same double sum with the order of summation exchanged. ∎

**Example 91.8 (AB ≠ BA).** Let A = [1 2; 0 1] and B = [1 0; 3 1].

- Then AB = [1+6  2; 3  1] = [7 2; 3 1] but BA = [1 2; 3 7].
- Not equal.

**Example 91.9 (AB = O with A ≠ O, B ≠ O).** A = [1 2; 2 4], B = [2 −4; −1 2].

- AB = [2−2  −4+4; 4−4  −8+8] = [0 0; 0 0].
- In ordinary numbers ab = 0 forces a = 0 or b = 0; for matrices it does not.

**Powers.** For a square matrix, A² = AA, A³ = A²A, and so on; A⁰ = I.

**Example 91.10.** If A = [3 1; −1 2], show that A² − 5A + 7I = O.
*Solution.* A² = [9−1  3+2; −3−2  −1+4] = [8 5; −5 3]. 5A = [15 5; −5 10], 7I = [7 0; 0 7]. So A² − 5A + 7I = [8−15+7  5−5+0; −5+5+0  3−10+7] = [0 0; 0 0]. ∎
**Consequence.** From A² − 5A = −7I we get A(5I − A) = 7I, so A⁻¹ = (1/7)(5I − A) = (1/7)[2 −1; 1 3]. (Check: A·[2 −1; 1 3] = [7 0; 0 7].)

**Example 91.11.** If A = [0 1; 0 0], show that (I + A)ⁿ = I + nA for every positive integer n.
*Solution.* A² = O. Since I and A commute, the binomial theorem gives (I + A)ⁿ = Iⁿ + nIⁿ⁻¹A + (n choose 2)Iⁿ⁻²A² + … and every term with A² or higher vanishes. So (I + A)ⁿ = I + nA = [1 n; 0 1]. ∎

**Example 91.12.** Find all 2×2 matrices X = [a b; c d] that commute with J = [1 1; 0 1].
*Solution.*

- XJ = [a  a+b; c  c+d] and JX = [a+c  b+d; c  d].
- Equal entries: a = a + c → c = 0; a + b = b + d → d = a; the other entries then agree.
- So X = [a b; 0 a] for any a, b.

---

## 91.5 The Transpose; Symmetric and Skew-Symmetric Matrices
The **transpose** Aᵀ (also A′) of an m × n matrix A is the n × m matrix obtained by turning rows into columns: (Aᵀ)ᵢⱼ = aⱼᵢ.

**Properties.** (i) (Aᵀ)ᵀ = A; (ii) (A + B)ᵀ = Aᵀ + Bᵀ; (iii) (kA)ᵀ = kAᵀ; (iv) **(AB)ᵀ = BᵀAᵀ** (note the reversed order).

**Proof of (iv).** Let A be m × n, B be n × p. The (i, j) entry of (AB)ᵀ is the (j, i) entry of AB, namely Σₖ aⱼₖbₖᵢ. The (i, j) entry of BᵀAᵀ is Σₖ (Bᵀ)ᵢₖ(Aᵀ)ₖⱼ = Σₖ bₖᵢaⱼₖ. These are the same sum. ∎

**Example 91.13.** For A = [2 −1; 1 3] and B = [1 2; 0 −1]: AB = [2 5; 1 −1], so (AB)ᵀ = [2 1; 5 −1].

- Also BᵀAᵀ = [1 0; 2 −1][2 1; −1 3] = [2 1; 5 −1]. ✓

**Definitions.** A square matrix A is
- **symmetric** if Aᵀ = A, i.e. aᵢⱼ = aⱼᵢ for all i, j (a mirror image across the main diagonal);
- **skew-symmetric** if Aᵀ = −A, i.e. aᵢⱼ = −aⱼᵢ for all i, j.

![Symmetric and skew-symmetric patterns](assets/ch091-sym.svg)

**Fact.** In a skew-symmetric matrix aᵢᵢ = −aᵢᵢ, so every **diagonal entry is 0**.

**Theorems (with proofs).**
1. For any square matrix A, **A + Aᵀ is symmetric** and **A − Aᵀ is skew-symmetric**.
 *Proof.* (A + Aᵀ)ᵀ = Aᵀ + (Aᵀ)ᵀ = Aᵀ + A = A + Aᵀ. (A − Aᵀ)ᵀ = Aᵀ − A = −(A − Aᵀ). ∎
2. **Every square matrix is uniquely the sum of a symmetric and a skew-symmetric matrix:** A = ½(A + Aᵀ) + ½(A − Aᵀ).
 *Proof of uniqueness.* Suppose A = P + Q = P′ + Q′ with P, P′ symmetric and Q, Q′ skew. Then P − P′ = Q′ − Q is both symmetric and skew-symmetric. Taking transposes, M = Mᵀ = −M, so M = O. ∎
3. For any matrix A (not nec. square), AAᵀ and AᵀA are symmetric, since (AAᵀ)ᵀ = (Aᵀ)ᵀAᵀ = AAᵀ.
4. If A, B are symmetric of the same order, then AB is symmetric **iff** AB = BA. *Proof.* (AB)ᵀ = BᵀAᵀ = BA; so (AB)ᵀ = AB exactly when BA = AB. ∎

**Example 91.14 (decomposition).** Let A = [1 2 −1; 3 0 4; 5 −2 2].
Aᵀ = [1 3 5; 2 0 −2; −1 4 2]. Then
P = ½(A + Aᵀ) = ½[2 5 4; 5 0 2; 4 2 4] = [1 5/2 2; 5/2 0 1; 2 1 2] (symmetric),
Q = ½(A − Aᵀ) = ½[0 −1 −6; 1 0 6; 6 −6 0] = [0 −1/2 −3; 1/2 0 3; 3 −3 0] (skew-symmetric).
One checks P + Q = A.

---

## 91.6 Elementary Row Operations
There are three **elementary row operations** on a matrix:
1. **Swap** two rows: Rᵢ ↔ Rⱼ.
2. **Scale** a row by a nonzero constant: Rᵢ → kRᵢ (k ≠ 0).
3. **Add** a multiple of one row to another: Rᵢ → Rᵢ + kRⱼ.

(Elementary **column** operations are defined the same way; both kinds are used, but one kind is enough: never mix rows and columns in one procedure.) Each operation is reversible, so it does not change the information in the matrix; it is the engine of Gaussian elimination for solving systems.

---

## 91.7 Invertible Matrices
**Definition.** A square matrix A of order n is **invertible (non-singular)** if there is a matrix B of order n with AB = BA = Iₙ. B is called the **inverse** of A, written A⁻¹. A matrix with no inverse is **singular**. (Only square matrices can have inverses.)

**Theorem 1 (uniqueness).** If an inverse exists it is unique.
*Proof.* Suppose B and C are both inverses of A. Then B = BI = B(AC) = (BA)C = IC = C. ∎

**Theorem 2.** If A and B are invertible of the same order, then AB is invertible and **(AB)⁻¹ = B⁻¹A⁻¹**.
*Proof.* (AB)(B⁻¹A⁻¹) = A(BB⁻¹)A⁻¹ = AIA⁻¹ = AA⁻¹ = I, and similarly (B⁻¹A⁻¹)(AB) = I. ∎ (Socks and shoes: you take off the shoes first.)

**Theorem 3.** (Aᵀ)⁻¹ = (A⁻¹)ᵀ. *Proof.* Aᵀ(A⁻¹)ᵀ = (A⁻¹A)ᵀ = Iᵀ = I. ∎

**The 2×2 formula.** For A = [a b; c d] with ad − bc ≠ 0,

A⁻¹ = (1/(ad − bc)) [d −b; −c a].

(Swap the diagonal, negate the off-diagonal, divide by the determinant.) Verification: [a b; c d][d −b; −c a] = [ad−bc 0; 0 ad−bc]. If ad − bc = 0, A is singular. Chapter 92 explains why this number decides invertibility for every order.

**Example 91.15.** A = [1 2; 3 7]: ad − bc = 7 − 6 = 1, so A⁻¹ = [7 −2; −3 1].

![Elementary operations turn [A | I] into [I | A⁻¹]](assets/ch091-rowops.svg)

**Finding A⁻¹ by elementary row operations.** Write the **augmented matrix** [A | I]. Apply row operations until the left half becomes I; the right half is then A⁻¹. Why it works: each row operation is multiplication on the left by an invertible "elementary matrix" E, so E_k···E₂E₁A = I means A⁻¹ = E_k···E₁ = E_k···E₁·I, which is exactly what is produced on the right. If the left half acquires a **row of zeros**, A is singular.

**Example 91.16 (2×2).** Find the inverse of A = [2 3; 1 2].
[2 3 | 1 0; 1 2 | 0 1] → R₁ ↔ R₂: [1 2 | 0 1; 2 3 | 1 0] → R₂ → R₂ − 2R₁: [1 2 | 0 1; 0 −1 | 1 −2] → R₂ → −R₂: [1 2 | 0 1; 0 1 | −1 2] → R₁ → R₁ − 2R₂: [1 0 | 2 −3; 0 1 | −1 2].
So A⁻¹ = [2 −3; −1 2]. (Formula check: det = 1, swap/negate gives the same.)

**Example 91.17 (3×3).** Find the inverse of A = [1 2 3; 0 1 4; 5 6 0].
Start: [1 2 3 | 1 0 0; 0 1 4 | 0 1 0; 5 6 0 | 0 0 1].
R₃ → R₃ − 5R₁: row 3 becomes [0 −4 −15 | −5 0 1].
R₃ → R₃ + 4R₂: row 3 becomes [0 0 1 | −5 4 1].
R₁ → R₁ − 3R₃: row 1 becomes [1 2 0 | 16 −12 −3]. R₂ → R₂ − 4R₃: row 2 becomes [0 1 0 | 20 −15 −4].
R₁ → R₁ − 2R₂: row 1 becomes [1 0 0 | −24 18 5].
Therefore A⁻¹ = [−24 18 5; 20 −15 −4; −5 4 1]. (Check the first row of A times first column of A⁻¹: −24 + 40 − 15 = 1. ✓)

**Example 91.18 (a singular matrix).** Try A = [1 2; 2 4]: R₂ → R₂ − 2R₁ gives [1 2 | 1 0; 0 0 | −2 1].

- A zero row appears in the left half, so A has no inverse (also ad − bc = 4 − 4 = 0).

**Example 91.19.** For A = [1 2; 2 1], find A², A³, A⁴ and a pattern for Aⁿ.
A² = [5 4; 4 5].
A³ = A²·A = [5+8  10+4; 4+10  8+5] = [13 14; 14 13]; A⁴ = [41 40; 40 41]. The pattern Aⁿ = ½[3ⁿ + (−1)ⁿ  3ⁿ − (−1)ⁿ; 3ⁿ − (−1)ⁿ  3ⁿ + (−1)ⁿ] fits n = 1, 2, 3, 4 and is proved by induction (Problem 28).

---

## 91.8 Matrices in Action
### Transformations of the plane
A point (x, y) written as the column [x; y] is sent by the matrix M = [a b; c d] to M[x; y] = [ax + by; cx + dy]. Because every point is moved by the same formulas, M moves any figure by moving its vertices.

![Matrices transform the unit square](assets/ch091-transform.svg)

- **Shear** [1 1; 0 1]: (x, y) ↦ (x + y, y); the unit square becomes a slanted parallelogram of the same area.
- **Reflection in the x-axis** [1 0; 0 −1]: (x, y) ↦ (x, −y).
- **Rotation through θ about the origin** R(θ) = [cos θ −sin θ; sin θ cos θ]. For θ = 90°: (x, y) ↦ (−y, x).
- **Dilation** [k 0; 0 k]: scales by k.
- **Composition**: "first M₁, then M₂" is the single matrix M₂M₁ (note the order).

**Example 91.20.** Show that rotating twice through θ equals rotating through 2θ.
R(θ)R(θ) = [cos²θ − sin²θ   −2 sin θ cos θ; 2 sin θ cos θ   cos²θ − sin²θ] = [cos 2θ −sin 2θ; sin 2θ cos 2θ] = R(2θ). ∎ (This proves the double-angle formulas.)

**Example 91.21.** Apply the shear [1 1; 0 1] to the triangle with vertices (1, 1), (3, 1), (2, 4).
Put the vertices in the columns of [1 3 2; 1 1 4] and multiply: [1 1; 0 1][1 3 2; 1 1 4] = [2 4 6; 1 1 4]. New vertices: (2, 1), (4, 1), (6, 4). The base on the x-axis-parallel line stays 2 and the height stays 3, so the area (3) is unchanged, as expected for a matrix of determinant 1.

### Networks
A **network** of nodes joined by one-way links is recorded in an **adjacency matrix** M: mᵢⱼ = 1 if there is a link from i to j, else 0.

![A network and its adjacency matrix](assets/ch091-network.svg)

**Key fact.** The (i, j) entry of **M²** counts the two-step routes from i to j; the entry of Mᵏ counts k-step routes. (Reason: (M²)ᵢⱼ = Σₖ mᵢₖmₖⱼ counts the intermediate nodes k that i links to and that link on to j.)

**Example 91.22.** For the network of the figure (A→B, A→D, B→C, C→D, D→B), M = [0 1 0 1; 0 0 1 0; 0 0 0 1; 0 1 0 0] and M² = [0 1 1 0; 0 0 0 1; 0 1 0 0; 0 0 1 0].

- The first row says: from A there is one two-step route to B (A→D→B) and one to C (A→B→C).

### Production and cost
**Example 91.23.** Two plants make products P₁, P₂, P₃ in the daily quantities Q = [30 20 10; 25 40 15] (rows are plants).

- Unit cost (₹) of the products is c = [12; 8; 20] and the unit selling price is p = [20; 15; 30].
- Then Qc = [720; 920] is the daily cost at each plant, Qp = [1200; 1550] the daily revenue, and Q(p − c) = [480; 630] the daily profit.

### Population movement (Markov-type model)
**Example 91.24.** Each year 10% of city residents move to the suburbs and 20% of suburb residents move to the city.

- With population vector x = [city; suburb] = [600; 400] (thousands), one year later x₁ = T x where T = [0.9 0.2; 0.1 0.8]: x₁ = [0.9·600 + 0.2·400; 0.1·600 + 0.8·400] = [620; 380].
- After two years x₂ = T x₁ = [634; 366].
- The columns of T sum to 1, so the total population is preserved.

---

## Common Mistakes
- **Assuming AB = BA.** Always keep the order. (A + B)² = A² + AB + BA + B², not A² + 2AB + B², unless AB = BA.
- **Multiplying entry by entry** (that is not matrix multiplication).
- **Adding matrices of different orders**, or multiplying when columns of A ≠ rows of B.
- **(AB)ᵀ = AᵀBᵀ** — wrong; it is BᵀAᵀ. Likewise (AB)⁻¹ = B⁻¹A⁻¹.
- **Cancelling** a matrix factor: AB = AC does not give B = C unless A is invertible.
- **Using the inverse formula without checking ad − bc ≠ 0.**
- **Mixing row and column operations** in one inversion procedure.
- **Forgetting that a skew-symmetric matrix has zero diagonal.**

---

## Practice Sets

### Level A — Skills
1. Construct a 2×3 matrix whose entries are aᵢⱼ = 2i − j. Then construct a 3×3 matrix with aᵢⱼ = 1 if i = j and 0 otherwise.
2. List every possible order of a matrix having 12 entries. How many are there with 7 entries?
3. If A = [2 −1; 1 3] and B = [0 4; −2 1], find A + B, 3A − 2B, AB and BA. Is AB = BA?
4. Find x and y if [x + y 2; 5 x − y] = [6 2; 5 2].
5. Find the transpose of [1 2 −1; 3 0 4; 5 −2 2]. Is it symmetric?
6. Classify each as symmetric, skew-symmetric or neither: (a) [1 5; 5 2], (b) [0 2 −3; −2 0 4; 3 −4 0], (c) [1 2; 3 1].
7. For A = [1 2 3; 4 0 −1] and B = [2 1; 0 3; 5 −2], find AB and BA and state their orders.
8. Show that A = [3 1; −1 2] satisfies A² − 5A + 7I = O, and use it to find A⁻¹.
9. Find the inverse of [1 2; 3 7] by the formula.
10. Use elementary row operations to find the inverse of [2 3; 1 2].
11. Use elementary row operations to find the inverse of [1 2 3; 0 1 4; 5 6 0].
12. Show that A = [1 2; 2 4] has no inverse, and find a nonzero 2×2 matrix B with AB = O.

### Level B — Applications and reasoning
13. A factory has two plants making three products in daily amounts Q = [30 20 10; 25 40 15]. Costs per unit are ₹12, ₹8, ₹20 and prices ₹20, ₹15, ₹30. Find the daily cost, revenue and profit of each plant using matrix multiplication.
14. For the network with adjacency matrix M = [0 1 0 1; 0 0 1 0; 0 0 0 1; 0 1 0 0], find M² and M³ and say how many three-step routes lead from A to D.
15. Show that R(θ)R(θ) = R(2θ) for the rotation matrix R(θ) = [cos θ −sin θ; sin θ cos θ], and deduce cos 2θ and sin 2θ.
16. Apply the shear [1 1; 0 1] to the triangle with vertices (1, 1), (3, 1), (2, 4). Find the new vertices and compare areas.
17. A city has 600 000 and its suburbs 400 000 residents. Each year 10% of city residents move to the suburbs and 20% of suburban residents move to the city. Use T = [0.9 0.2; 0.1 0.8] to find both populations after 1 and 2 years.
18. Express A = [1 2 −1; 3 0 4; 5 −2 2] as the sum of a symmetric and a skew-symmetric matrix.
19. For A = [2 −1; 1 3] and B = [1 2; 0 −1], verify that (AB)ᵀ = BᵀAᵀ, then prove it for arbitrary conformable matrices.
20. If A and B are symmetric of the same order, prove that AB is symmetric if and only if AB = BA. Illustrate with A = [1 2; 2 3], B = [0 1; 1 4].

### Level C — Challenge / HOTS
21. Find all 2×2 matrices that commute with [1 1; 0 1].
22. If A = [0 1; 0 0], prove that (I + A)ⁿ = I + nA and compute (I + A)⁵.
23. Prove that the inverse of a matrix is unique, and that (AB)⁻¹ = B⁻¹A⁻¹.
24. If A² = A and A is invertible, show A = I. Give a 2×2 example of A² = A with A ≠ I (necessarily singular).
25. Find x if [1 x 1][1 2 0; 2 0 1; 1 0 2][1; −1; x] = [0].
26. If A is symmetric (or skew-symmetric) of the same order as B, prove that BᵀAB is symmetric (or skew-symmetric).
27. Prove that A = [cos α sin α; −sin α cos α] satisfies AAᵀ = I. What does this say about A⁻¹?
28. For A = [1 2; 2 1], prove by induction that Aⁿ = ½[3ⁿ + (−1)ⁿ  3ⁿ − (−1)ⁿ; 3ⁿ − (−1)ⁿ  3ⁿ + (−1)ⁿ].
29. Prove that every square matrix A can be written uniquely as P + Q with P symmetric and Q skew-symmetric.
30. A matrix A satisfies A² − 4A + 3I = O. Show A is invertible and find A⁻¹ in terms of A. If also A ≠ I and A ≠ 3I, can A be a scalar matrix?

---

## Chapter Summary
- A matrix is an m × n array; aᵢⱼ is the entry in row i, column j. Matrices are equal when they have the same order and the same entries.
- Add or subtract entry by entry (same order); scalar multiplication scales every entry.
- AB exists when (columns of A) = (rows of B); cᵢⱼ = (row i of A)·(column j of B). Multiplication is associative and distributive but **not commutative**, and AB = O does not force A = O or B = O.
- (AB)ᵀ = BᵀAᵀ; symmetric: Aᵀ = A; skew-symmetric: Aᵀ = −A (zero diagonal); every square matrix = symmetric + skew-symmetric, uniquely.
- Elementary row operations: swap, scale, add a multiple. Reducing [A | I] to [I | A⁻¹] finds the inverse; a zero row means singular.
- Inverse is unique; (AB)⁻¹ = B⁻¹A⁻¹; for 2×2, A⁻¹ = (1/(ad − bc))[d −b; −c a].
- Matrices model transformations (shear, reflection, rotation), networks (Mᵏ counts k-step routes), production/cost and population change.

---

## Answer Key
**1.** [1 0 −1; 3 2 1] and I₃ = [1 0 0; 0 1 0; 0 0 1].
**2.** 1×12, 2×6, 3×4, 4×3, 6×2, 12×1 (6 orders). For 7 entries (prime): 1×7 and 7×1, 2 orders.
**3.** A + B = [2 3; −1 4]; 3A − 2B = [6 −11; 7 7]; AB = [2 7; −6 7]; BA = [4 12; −3 5]. AB ≠ BA.
**4.** x = 4, y = 2.
**5.** Aᵀ = [1 3 5; 2 0 −2; −1 4 2]. A ≠ Aᵀ (a₁₂ = 2 but a₂₁ = 3), so not symmetric.
**6.** (a) symmetric; (b) skew-symmetric (zero diagonal, aᵢⱼ = −aⱼᵢ); (c) neither.
**7.** AB = [17 1; 3 6] (2×2); BA = [6 4 5; 12 0 −3; −3 10 17] (3×3).
**8.** A² = [8 5; −5 3]; A² − 5A + 7I = O. Then A(5I − A) = 7I so A⁻¹ = (1/7)[2 −1; 1 3].
**9.** det = 1; inverse [7 −2; −3 1].
**10.** [2 −3; −1 2] (steps in Example 91.16).
**11.** [−24 18 5; 20 −15 −4; −5 4 1] (steps in Example 91.17).
**12.** det = 1·4 − 2·2 = 0, so singular; reduction gives a zero row. B = [2 −4; −1 2] works: AB = O.
**13.** Cost [720; 920], revenue [1200; 1550], profit [480; 630] (₹ per day for plants 1 and 2).
**14.** M² = [0 1 1 0; 0 0 0 1; 0 1 0 0; 0 0 1 0]; M³ = [0 0 1 1; 0 1 0 0; 0 0 1 0; 0 0 0 1]. The (A, D) entry of M³ is 1: one three-step route (A→B→C→D).
**15.** Multiply: top-left cos²θ − sin²θ, off-diagonal ∓2 sin θ cos θ; equality R(θ)² = R(2θ) gives cos 2θ = cos²θ − sin²θ and sin 2θ = 2 sin θ cos θ.
**16.** New vertices (2, 1), (4, 1), (6, 4); area 3 before and after (det = 1).
**17.** After 1 year 620 000 and 380 000; after 2 years 634 000 and 366 000.
**18.** A = [1 5/2 2; 5/2 0 1; 2 1 2] + [0 −1/2 −3; 1/2 0 3; 3 −3 0].
**19.** AB = [2 5; 1 −1]; (AB)ᵀ = [2 1; 5 −1] = BᵀAᵀ. General proof: property (iv) in §104.5.
**20.** (AB)ᵀ = BᵀAᵀ = BA, so AB symmetric ⇔ AB = BA. Here AB = [2 9; 3 14], BA = [2 3; 9 14]; unequal, so AB is not symmetric.
**21.** [a b; 0 a] for any real a, b (Example 91.12).
**22.** A² = O, so by the binomial theorem all terms with A² vanish; (I + A)⁵ = [1 5; 0 1].
**23.** Uniqueness: B = BI = B(AC) = (BA)C = C. For (AB)⁻¹: (AB)(B⁻¹A⁻¹) = I and (B⁻¹A⁻¹)(AB) = I.
**24.** Multiply A² = A by A⁻¹: A = I. Example: A = [1 0; 0 0] (A² = A ≠ I, det 0).
**25.** Row·matrix = [2x + 2, 2, x + 2]; times the column: (2x + 2)(1) + 2(−1) + (x + 2)x = x² + 4x = 0, so x = 0 or x = −4.
**26.** (BᵀAB)ᵀ = BᵀAᵀ(Bᵀ)ᵀ = BᵀAᵀB. If Aᵀ = A it equals BᵀAB (symmetric); if Aᵀ = −A it equals −BᵀAB (skew).
**27.** AAᵀ = [cos²α + sin²α  0; 0  sin²α + cos²α] = I, so A⁻¹ = Aᵀ (A is orthogonal: a rotation by −α).
**28.** Base n = 1: ½[3−1 3+1; 3+1 3−1] = [1 2; 2 1] ✓. Inductive step: multiply the formula for Aⁿ by A and simplify using 3ⁿ·3 and (−1)ⁿ·(−1) to get the n+1 formula (e.g. top-left: ½[(3ⁿ + (−1)ⁿ) + 2(3ⁿ − (−1)ⁿ)] = ½[3·3ⁿ − (−1)ⁿ] = ½[3ⁿ⁺¹ + (−1)ⁿ⁺¹]).
**29.** See Theorem 2: P = ½(A + Aᵀ), Q = ½(A − Aᵀ); uniqueness because the only matrix that is both symmetric and skew is O.
**30.** A² − 4A = −3I ⇒ A(4I − A) = 3I ⇒ A⁻¹ = (4I − A)/3. If A = kI then k² − 4k + 3 = 0 ⇒ k = 1 or 3, i.e. A = I or 3I; so for A ≠ I, 3I the matrix cannot be scalar (e.g. A = [1 0; 0 3] works).
