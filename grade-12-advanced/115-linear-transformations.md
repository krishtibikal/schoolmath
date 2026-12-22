# Chapter 115 — Linear Transformations
*Grade 12+ Advanced · Linear Algebra · College Linear Algebra I (first-year university)*

## Learning Goals
By the end of this chapter you will be able to:
- Define a linear transformation and decide, with proof, whether a given map is linear.
- Find the standard matrix of a linear map and, conversely, read a matrix as a map T(x) = Ax.
- Write down the matrices of rotations, reflections, projections, shears and scalings of the plane and of the standard rotations, reflections and projections of space.
- Define the kernel and image of a transformation, prove they are subspaces, and relate them to one-one (injective) and onto (surjective) maps.
- State and **prove the rank–nullity theorem** and use it to count dimensions.
- Compose transformations (matrix multiplication) and find inverses; interpret det A as an area or volume scale factor.
- Change basis, compute the matrix of a transformation in a new basis, and diagonalise a simple matrix.

## Vocabulary
**linear transformation (linear map)**, **domain**, **codomain**, **standard matrix**, **kernel (null space)**, **image (range)**, **rank**, **nullity**, **injective (one-one)**, **surjective (onto)**, **bijective**, **isomorphism**, **composition**, **inverse transformation**, **invertible**, **change-of-basis matrix**, **similar matrices**, **eigenvector / eigenvalue**, **rotation**, **reflection**, **orthogonal projection**, **shear**, **scaling (dilation)**, **homogeneous coordinates**.

---

## 115.1 What is a linear transformation?

A **function** takes inputs to outputs. In Chapter 114 we saw that vectors can be added and scaled. A **linear transformation** is a function between vector spaces that *respects* those two operations.

**Definition.** Let V and W be vector spaces. A function T : V → W is a **linear transformation** (or **linear map**, linear operator when V = W) if for all u, v ∈ V and all scalars c:

1. **additivity** T(u + v) = T(u) + T(v);
2. **homogeneity** T(cu) = cT(u).

Equivalent single condition: **T(au + bv) = aT(u) + bT(v)** for all u, v ∈ V and scalars a, b. By induction this extends to **T(c₁v₁ + ⋯ + cₖvₖ) = c₁T(v₁) + ⋯ + cₖT(vₖ)**: *T sends linear combinations to the same linear combinations.* This is the heart of the matter — a linear map is **determined by what it does to a basis**.

**Immediate consequences.**
- T(0) = 0. (Proof: T(0) = T(0·0) = 0·T(0) = 0.) *So any map with T(0) ≠ 0 is not linear.*
- T(−v) = −T(v), and T(u − v) = T(u) − T(v).

### Example 115.1 — Checking linearity (a standard "show that" question)
**(a)** T : ℝ² → ℝ², T(x, y) = (2x − y, x + 3y).
Let u = (x₁, y₁), v = (x₂, y₂). Then T(u + v) = (2(x₁ + x₂) − (y₁ + y₂), (x₁ + x₂) + 3(y₁ + y₂)) = (2x₁ − y₁, x₁ + 3y₁) + (2x₂ − y₂, x₂ + 3y₂) = T(u) + T(v). And T(cu) = (2cx₁ − cy₁, cx₁ + 3cy₁) = cT(u). **Linear.**

**(b)** T(x, y) = (x + 1, y). T(0, 0) = (1, 0) ≠ (0, 0). **Not linear.** (Translations are not linear; see §115.7 for how computer graphics handles them.)

**(c)** T(x, y) = (xy, x). Take u = (1, 1), v = (1, 1): T(u + v) = T(2, 2) = (4, 2), but T(u) + T(v) = (1, 1) + (1, 1) = (2, 2). **Not linear.**

**(d)** T(x, y) = (|x|, y). T(−1, 0) = (1, 0) but −T(1, 0) = (−1, 0). **Not linear.**

*Rule of thumb:* a map between ℝⁿ's is linear exactly when each output coordinate is a sum of constants times input coordinates — no constants added, no products, powers, absolute values or trigonometric functions of the inputs.

### Example 115.2 — Linear maps on function spaces
**(a) Differentiation** D : P₃ → P₂ (or D : C¹ → C⁰), D(p) = p′. D(p + q) = p′ + q′ and D(cp) = cp′ by the sum and constant-multiple rules of Chapter 100: **linear**.
**(b) Definite integration** I : C[0, 1] → ℝ, I(f) = ∫₀¹ f(x) dx is linear (Chapter 102).
**(c) Evaluation** E_a : Pₙ → ℝ, E_a(p) = p(a) is linear: (p + q)(a) = p(a) + q(a).
**(d) Transpose** T(A) = Aᵀ on M₂ₓ₂ is linear; **trace** tr : Mₙₓₙ → ℝ is linear; but **determinant** det : M₂ₓ₂ → ℝ is *not* (det(2I) = 4 ≠ 2 det(I)).
**(e) Multiplication by a fixed matrix** T(x) = Ax is linear: A(u + v) = Au + Av and A(cu) = cAu (Chapter 091). We will see that on ℝⁿ these are the *only* linear maps.
**(f) Shift** S : P₂ → P₂, S(p)(x) = p(x + 1) is linear.

**Linear maps and "linear functions".** The school function f(x) = mx + b is *affine*, not linear, unless b = 0 (f(0) = b). The linear maps ℝ → ℝ are exactly x ↦ mx. In one dimension, "linear" means "proportional".

---

## 115.2 The matrix of a linear transformation

### The standard matrix
Let T : ℝⁿ → ℝᵐ be linear. Every x = (x₁, …, xₙ) is x₁e₁ + ⋯ + xₙeₙ, so by linearity

 T(x) = x₁T(e₁) + x₂T(e₂) + ⋯ + xₙT(eₙ).

The right-hand side is a linear combination of the *columns* T(e₁), …, T(eₙ) ∈ ℝᵐ — which is exactly the matrix–vector product Ax where

 **A = [ T(e₁) | T(e₂) | ⋯ | T(eₙ) ]** (an m × n matrix).

**Theorem 115.1.** Every linear map T : ℝⁿ → ℝᵐ has the form T(x) = Ax for a unique m × n matrix A, whose j-th column is T(eⱼ). Conversely every such map is linear.

So **linear maps ℝⁿ → ℝᵐ ↔ m × n matrices**. *To find the matrix, ask what happens to each standard basis vector, and write the results as columns.*

### Example 115.3 — Reading the matrix from a formula
T(x, y) = (2x − y, x + 3y): T(e₁) = T(1, 0) = (2, 1), T(e₂) = T(0, 1) = (−1, 3). So A = ⎡2 −1 / 1 3⎤. Check: A(x, y)ᵀ = (2x − y, x + 3y) ✓.

### Example 115.4 — Building the matrix from given values
A linear map has T(1, 0) = (2, 1) and T(0, 1) = (−1, 4). Find T(3, −2). T(3, −2) = 3T(e₁) − 2T(e₂) = 3(2, 1) − 2(−1, 4) = (6 + 2, 3 − 8) = **(8, −5)**.

### Example 115.5 — Values given on a non-standard basis
A linear map T : ℝ² → ℝ² satisfies T(1, 1) = (3, 2) and T(1, −1) = (1, 4). Find its matrix.
Since (1, 0) = ½[(1, 1) + (1, −1)] and (0, 1) = ½[(1, 1) − (1, −1)]:
 T(e₁) = ½[(3, 2) + (1, 4)] = (2, 3), T(e₂) = ½[(3, 2) − (1, 4)] = (1, −1).
So A = ⎡2 1 / 3 −1⎤. Check: A(1, 1)ᵀ = (3, 2) ✓, A(1, −1)ᵀ = (1, 4) ✓.
*Alternative:* A·P = Q where P = [(1,1) (1,−1)] and Q = [(3,2) (1,4)], so A = QP⁻¹.

### Geometric reading: where does the unit square go?
The columns of A tell us where the sides e₁, e₂ of the unit square go. Because T respects addition and scaling, the whole grid of integer lines is carried to a grid of *straight, equally spaced, parallel lines* — the unit square becomes a parallelogram spanned by T(e₁) and T(e₂), and the origin stays fixed.

![The image of the grid under a matrix](assets/ch115-grid-image.svg)

*Figure 115.1 — A = ⎡2 1 / 1 2⎤ sends e₁ ↦ (2, 1) (red) and e₂ ↦ (1, 2) (green). The unit square becomes a parallelogram and all grid lines stay straight and parallel.*

### The classical plane transformations
**Rotation by θ (counter-clockwise about the origin).** A rotation takes e₁ = (1, 0) to (cos θ, sin θ) and e₂ = (0, 1) to (−sin θ, cos θ) (e₂ is e₁ turned 90° further). Hence

 **R_θ = ⎡cos θ −sin θ / sin θ cos θ⎤.**

Special cases: θ = 90°: ⎡0 −1 / 1 0⎤ takes (x, y) ↦ (−y, x); θ = 180°: −I; θ = 45°: (1/√2)⎡1 −1 / 1 1⎤. Check with (2, 0) rotated 30° → (√3, 1).

**Reflection in the line through the origin at angle α.** Reflecting e₁ over the line at angle α gives the unit vector at angle 2α; reflecting e₂ gives the vector at angle 2α − 90°. So

 **F_α = ⎡cos 2α sin 2α / sin 2α −cos 2α⎤.**

Special cases: α = 0 (x-axis): ⎡1 0 / 0 −1⎤; α = 90° (y-axis): ⎡−1 0 / 0 1⎤; α = 45° (line y = x): ⎡0 1 / 1 0⎤, which swaps coordinates; α = 60°: ⎡−½ √3/2 / √3/2 ½⎤.

**Orthogonal projection onto the line through the origin with unit direction u = (cos α, sin α).** P(x) = (x·u)u, with matrix uuᵀ:

 **P_α = ⎡cos²α cos α sin α / cos α sin α sin²α⎤.**

For the line y = 2x, u = (1, 2)/√5, so P = (1/5)⎡1 2 / 2 4⎤.

**Scaling** by factors a in the x-direction and b in the y-direction: ⎡a 0 / 0 b⎤ (uniform dilation by k: kI).

**Horizontal shear** by k: (x, y) ↦ (x + ky, y), matrix ⎡1 k / 0 1⎤ — it slides each horizontal line sideways in proportion to its height (vertical shear ⎡1 0 / k 1⎤).

![Gallery of plane transformations](assets/ch115-gallery.svg)

*Figure 115.2 — Rotation by 60°, reflection in the x-axis, a shear, a non-uniform scaling and a projection onto y = 2x. Red = image of e₁, green = image of e₂.*

### Example 115.6 — Applying the standard matrices
(a) Rotate (3, 1) by 90°: ⎡0 −1 / 1 0⎤(3, 1)ᵀ = (−1, 3).
(b) Reflect (2, 5) in the line y = x: (5, 2).
(c) Shear (1, 2) horizontally with k = 3: (1 + 3·2, 2) = (7, 2).
(d) Project (3, 3) onto y = 2x: (1/5)(1·3 + 2·3, 2·3 + 4·3) = (1/5)(9, 18) = (9/5, 18/5).

### Example 115.7 — Matrix of an abstract map with respect to bases
Differentiation D : P₃ → P₃ with basis 1, x, x², x³: D(1) = 0, D(x) = 1, D(x²) = 2x, D(x³) = 3x². In coordinates (columns = images of the basis vectors):

 D = ⎡0 1 0 0 / 0 0 2 0 / 0 0 0 3 / 0 0 0 0⎤.

Multiplying the coordinate vector (a₀, a₁, a₂, a₃)ᵀ of p = a₀ + a₁x + a₂x² + a₃x³ by D gives (a₁, 2a₂, 3a₃, 0)ᵀ, the coordinates of p′. **Every linear map between finite-dimensional spaces becomes a matrix once bases are chosen**: the j-th column of the matrix is the coordinate vector [T(bⱼ)] of the image of the j-th basis vector.

Similarly, the shift S(p)(x) = p(x + 1) on P₂: S(1) = 1, S(x) = 1 + x, S(x²) = 1 + 2x + x², so S = ⎡1 1 1 / 0 1 2 / 0 0 1⎤.

---

## 115.3 Kernel and image

**Definitions.** For a linear map T : V → W:

- the **kernel** (null space) ker T = {v ∈ V : T(v) = 0_W};
- the **image** (range) im T = {T(v) : v ∈ V} ⊆ W.

![Kernel and image](assets/ch115-kernel-image.svg)

*Figure 115.3 — ker T is the part of the domain that collapses to 0; im T is the part of the codomain that is actually reached.*

**Theorem 115.2.** ker T is a subspace of V and im T is a subspace of W.

*Proof.* Kernel: T(0) = 0 so 0 ∈ ker T. If u, v ∈ ker T then T(u + v) = T(u) + T(v) = 0 + 0 = 0 and T(cu) = c·0 = 0. By the subspace test (Chapter 114, Theorem 114.2) ker T is a subspace.
Image: 0 = T(0) ∈ im T. If w₁ = T(v₁) and w₂ = T(v₂) are in im T then w₁ + w₂ = T(v₁ + v₂) and cw₁ = T(cv₁) are in im T. ∎

**Dimensions get names:** **rank T = dim im T** and **nullity T = dim ker T**.

### Injective, surjective and the kernel (the link to functions)
A function is **one-one** (injective) if different inputs give different outputs, and **onto** (surjective) if every element of the codomain is an output. For linear maps these have clean tests.

**Theorem 115.3.** (a) T is one-one ⇔ ker T = {0}. (b) T is onto ⇔ im T = W.

*Proof.* (b) is the definition. (a) If T is one-one and T(v) = 0 = T(0) then v = 0. Conversely if ker T = {0} and T(u) = T(v), then T(u − v) = 0 so u − v = 0, i.e. u = v. ∎

*Why is the test this easy?* Because T(u) = T(v) ⇔ u − v ∈ ker T: two inputs have the same output exactly when they differ by a kernel vector. (Compare Chapter 114, Theorem 114.12: solutions of Ax = b differ by null-space vectors.)

A one-one and onto linear map is a **bijection**; bijective linear maps are called **isomorphisms**, and then T⁻¹ exists and is also linear (Theorem 115.6).

### Computing kernel and image of a matrix map T(x) = Ax
- **ker T = Null(A)**: solve Ax = 0 by row reduction.
- **im T = Col(A)**: the span of the columns; a basis is given by the pivot columns of A.
- Therefore: rank T = rank A and nullity T = nullity A (Chapter 114).

### Example 115.8 — Kernel and image of a map ℝ³ → ℝ²
T(x, y, z) = (x − y, y − z). Matrix A = ⎡1 −1 0 / 0 1 −1⎤ (already echelon).
- Kernel: x − y = 0 and y − z = 0 ⇒ x = y = z = t. ker T = span{(1, 1, 1)}, **nullity 1** (a line).
- Image: columns (1, 0), (−1, 1), (0, −1) span ℝ²; **rank 2**, im T = ℝ². So T is onto but **not** one-one (many vectors, e.g. all (t, t, t), map to 0).
- Check: 1 + 2 = 3 = dim ℝ³.

### Example 115.9 — A 3 × 3 map that is neither one-one nor onto
M = ⎡1 2 1 / 2 4 3 / 1 2 2⎤. Row-reduce: R₂ − 2R₁ = (0, 0, 1), R₃ − R₁ = (0, 0, 1), R₃ − R₂ = 0; R₁ − R₂ = (1, 2, 0). RREF = ⎡1 2 0 / 0 0 1 / 0 0 0⎤: pivots in columns 1 and 3.
- ker: x + 2y = 0, z = 0: ker = span{(−2, 1, 0)}. Check M(−2, 1, 0)ᵀ = (−2 + 2, −4 + 4, −2 + 2) = 0 ✓. Nullity 1.
- im: pivot columns of M: (1, 2, 1), (1, 3, 2): a plane in ℝ³ (rank 2). Its equation: the normal (1, 2, 1) × (1, 3, 2) = (1, −1, 1), so im M = {x − y + z = 0}. Check (1, 2, 1): 1 − 2 + 1 = 0 ✓.
- Therefore: M is not one-one (kernel ≠ 0) and not onto (plane ≠ ℝ³).

### Example 115.10 — Kernel and image of differentiation
D : P₃ → P₃. ker D = {constant polynomials} = span{1}, nullity 1. im D = P₂ (every polynomial of degree ≤ 2 is a derivative: integrate it), rank 3. 1 + 3 = 4 = dim P₃. D is neither one-one (D(x) = D(x + 5)) nor onto P₃ (x³ is not a derivative of a polynomial in P₃).

### Example 115.11 — Kernel and image of a projection
P = (1/5)⎡1 2 / 2 4⎤, projection onto y = 2x. ker P: x + 2y = 0 ⇒ span{(2, −1)} — the line **perpendicular** to the target line. im P = span{(1, 2)} — the target line itself. rank 1 + nullity 1 = 2. Moreover P² = P (projecting twice is the same as once).

![Projection onto a line](assets/ch115-projection.svg)

*Figure 115.3b — Projection onto the line y = 2x (direction d = (1, 2)): the kernel is the perpendicular line, the image is the line itself.*

---

## 115.4 The Rank–Nullity Theorem

We have seen three times that "rank + nullity = dimension of the domain". Here is the theorem and its proof.

**Theorem 115.4 (Rank–Nullity).** Let V be finite-dimensional and T : V → W linear. Then

 **dim V = dim(ker T) + dim(im T)**, i.e. **nullity T + rank T = dim V.**

*Intuition.* T keeps some directions alive (those mapped to the image) and crushes the rest to 0 (the kernel). The directions of V split into "crushed" and "kept"; a crushed direction loses one dimension of information, a kept one survives as one dimension of the image. Nothing is created and nothing is double counted.

![Rank-nullity bar picture](assets/ch115-rank-nullity.svg)

*Figure 115.4 — The domain splits into a part of dimension k that is killed and a part of dimension n − k that maps faithfully onto the image.*

*Proof.* Let n = dim V and let {v₁, …, v_k} be a basis of ker T (k = nullity; k = 0 if ker T = {0}). By Chapter 114, Theorem 114.9(c) we can **extend** it to a basis {v₁, …, v_k, u₁, …, u_r} of V, where k + r = n. We claim that

 {T(u₁), …, T(u_r)} is a basis of im T.

*Spanning.* Let w ∈ im T, so w = T(v) for some v = Σaᵢvᵢ + Σbⱼuⱼ. Then T(v) = Σaᵢ T(vᵢ) + Σbⱼ T(uⱼ) = 0 + Σbⱼ T(uⱼ), because each vᵢ is in the kernel. So w ∈ span{T(u₁), …, T(u_r)}.

*Independence.* Suppose Σcⱼ T(uⱼ) = 0. By linearity T(Σcⱼuⱼ) = 0, so Σcⱼuⱼ ∈ ker T and can be written as Σdᵢvᵢ. Then Σdᵢvᵢ − Σcⱼuⱼ = 0, a linear relation among the basis vectors of V. By independence all dᵢ and all cⱼ are zero.

Therefore rank T = r and nullity T + rank T = k + r = n = dim V. ∎

(For T(x) = Ax with A an m × n matrix this says rank A + nullity A = n, the pivot-counting statement of Chapter 114.)

### Consequences (each a short exercise)
1. **Injective ⇒ rank = dim V.** T one-one ⇔ nullity 0 ⇔ rank T = dim V.
2. If dim V > dim W then T **cannot** be one-one (rank ≤ dim W < dim V forces nullity > 0). — "Too many inputs for the outputs": a linear map ℝ³ → ℝ² must kill some non-zero vector (Example 115.8).
3. If dim V < dim W then T **cannot** be onto (rank ≤ dim V < dim W).
4. **If dim V = dim W (e.g. a square matrix), then one-one ⇔ onto ⇔ bijective.** (one-one ⇔ nullity 0 ⇔ rank = dim V = dim W ⇔ onto.) This is NOT true for non-linear functions or infinite-dimensional spaces: x ↦ eˣ is one-one but not onto; on polynomials, differentiation is onto but not one-one.
5. A square matrix is invertible ⇔ Null(A) = {0} ⇔ rank A = n ⇔ det A ≠ 0 (Chapter 092).

### Example 115.12 — Using rank–nullity
**(a)** T : ℝ⁴ → ℝ³ is given by the matrix C = ⎡1 2 3 4 / 2 4 6 8 / 1 0 1 0⎤. Row 2 = 2·Row 1, so rank is at most 2; rows 1 and 3 are not proportional, so **rank = 2**. Nullity = 4 − 2 = 2. Kernel basis: solve x + 2y + 3z + 4w = 0 and x + z = 0: x = −z, then −z + 2y + 3z + 4w = 0 ⇒ y = −z − 2w. With free z = s, w = t: (−s, −s − 2t, s, t) = s(−1, −1, 1, 0) + t(0, −2, 0, 1). The image has basis (1, 2, 1), (2, 4, 0) (columns 1 and 2 of C).

**(b)** Find nullity of T : P₃ → ℝ² given by T(p) = (p(1), p(−1)). T is onto ℝ² (for any (a, b) the polynomial p = (a + b)/2 + ((a − b)/2)x works), so rank 2 and nullity = 4 − 2 = **2** (the kernel is {(x² − 1)(α + βx)}, matching Chapter 114, Practice 30).

---

## 115.5 Composition and inverse

### Composition = matrix product
If S : U → V and T : V → W are linear, the composite T ∘ S (apply S first, then T) is linear: T(S(au + bv)) = T(aS(u) + bS(v)) = aT(S(u)) + bT(S(v)). If S has matrix B and T has matrix A then (T ∘ S)(x) = T(Bx) = A(Bx) = (AB)x. Hence

 **the matrix of T ∘ S is the product AB** — the matrix of the *later* map is on the *left* (like function notation f(g(x)); like putting on socks before shoes: AB means "B first").

This explains why matrix multiplication is defined the way it is (Chapter 091) and why **AB ≠ BA** in general: doing two transformations in a different order gives a different result.

### Example 115.13 — Order matters
Let R = rotation by 90°, R = ⎡0 −1 / 1 0⎤, and S = stretch x by 2, S = ⎡2 0 / 0 1⎤.
- "S first, then R": RS = ⎡0 −1 / 1 0⎤⎡2 0 / 0 1⎤ = ⎡0 −1 / 2 0⎤. Image of e₁ = (0, 2), image of e₂ = (−1, 0).
- "R first, then S": SR = ⎡2 0 / 0 1⎤⎡0 −1 / 1 0⎤ = ⎡0 −2 / 1 0⎤. Image of e₁ = (0, 1), image of e₂ = (−2, 0).
Different matrices, different pictures.

![Composition of transformations](assets/ch115-composition.svg)

*Figure 115.5 — Stretch then rotate (RS): the square becomes a tall rectangle.*

### Example 115.14 — Composing reflections gives a rotation
Reflect first in the x-axis, then in the line y = x: F₄₅ F₀ = ⎡0 1 / 1 0⎤⎡1 0 / 0 −1⎤ = ⎡0 −1 / 1 0⎤ = R₉₀. In general **F_β F_α = R_{2(β − α)}**: two reflections in lines at angle (β − α) to each other compose to a rotation by *twice* that angle (Practice 30). So any rotation is a product of two reflections.

### Inverse transformations
A linear map T : V → W is **invertible** if there is a map T⁻¹ : W → V with T⁻¹(T(v)) = v for all v and T(T⁻¹(w)) = w for all w. (This is exactly the usual notion of an invertible function: T must be one-one and onto.)

**Theorem 115.5.** T : ℝⁿ → ℝⁿ with matrix A is invertible iff A is an invertible matrix (det A ≠ 0), and then the matrix of T⁻¹ is A⁻¹.

**Theorem 115.6.** If T is a bijective linear map, then T⁻¹ is linear.
*Proof.* Let w₁ = T(v₁), w₂ = T(v₂). Then T(av₁ + bv₂) = aw₁ + bw₂, so applying T⁻¹: T⁻¹(aw₁ + bw₂) = av₁ + bv₂ = aT⁻¹(w₁) + bT⁻¹(w₂). ∎

**Theorem 115.7.** If S and T are invertible, so is T ∘ S, and (T ∘ S)⁻¹ = S⁻¹ ∘ T⁻¹ (matrix form (AB)⁻¹ = B⁻¹A⁻¹, as proved in Chapter 091). *Proof:* (S⁻¹T⁻¹)(TS) = S⁻¹(T⁻¹T)S = S⁻¹S = I and similarly on the other side. ∎ (Undo in reverse order: take off shoes first, then socks.)

**Finding inverses.** For a 2 × 2 matrix A = ⎡a b / c d⎤ with det A = ad − bc ≠ 0: A⁻¹ = (1/det A)⎡d −b / −c a⎤. For larger matrices row-reduce [A | I] to [I | A⁻¹] (Chapter 091).

### Example 115.15 — Inverses of familiar maps
- Rotation R_θ⁻¹ = R_{−θ} = R_θᵀ = ⎡cos θ sin θ / −sin θ cos θ⎤ — undo the rotation.
- A reflection is its own inverse: F_α² = I.
- Shear ⎡1 k / 0 1⎤ has inverse ⎡1 −k / 0 1⎤ (shear back).
- A projection P is **not invertible** (it has a non-trivial kernel): once information is projected away it cannot be recovered.
- T(x, y, z) = (x + y, y + z, z) has matrix ⎡1 1 0 / 0 1 1 / 0 0 1⎤ with inverse ⎡1 −1 1 / 0 1 −1 / 0 0 1⎤, so T⁻¹(x, y, z) = (x − y + z, y − z, z). Check: apply T⁻¹ to T(1, 2, 3) = (3, 5, 3): (3 − 5 + 3, 5 − 3, 3) = (1, 2, 3) ✓.
- The inverse of ⎡3 1 / 5 2⎤ (det = 1) is ⎡2 −1 / −5 3⎤.

### Determinant as a scale factor
A linear map on ℝ² multiplies **areas** by |det A| and on ℝ³ multiplies **volumes** by |det A|; a negative determinant means the map reverses orientation (like a mirror reflection). (Reason in the plane: the unit square, of area 1, goes to the parallelogram spanned by the columns (a, c) and (b, d), whose area is |ad − bc| — Chapter 094's cross product; every region is approximated by tiny squares, each scaled by the same factor.) det(AB) = det A · det B then says that a composition scales area by the product of the scalings. det A = 0 ⇔ the image is flattened onto a lower-dimensional set (a line or a point) ⇔ not invertible.

![Determinant as area scale factor](assets/ch115-det-area.svg)

*Figure 115.6 — A = ⎡2 1 / 0 1.5⎤ maps the unit square to a parallelogram of area det A = 3.*

### Example 115.16 — Area scaling
Triangle with vertices (0, 0), (2, 0), (0, 3) has area 3. Apply A = ⎡2 1 / 1 3⎤. det A = 6 − 1 = 5, so the image triangle has area 3 × 5 = **15**. (Check: images (0,0), (4, 2), (3, 9); area = ½|4·9 − 2·3| = ½ · 30 = 15 ✓.)

---

## 115.6 Change of basis

A vector is a geometric object; its coordinates depend on the basis (Chapter 114, Figure 114.7). A linear map is also geometric, but its *matrix* depends on the basis. A clever choice of basis can make the matrix very simple.

### Converting coordinates
Let B = {b₁, …, bₙ} be a basis of ℝⁿ and let P = [b₁ | ⋯ | bₙ] be the matrix whose columns are the basis vectors (written in standard coordinates). If v = c₁b₁ + ⋯ + cₙbₙ then v = P[v]_B. So:

 **v = P[v]_B and [v]_B = P⁻¹v.**

P (invertible, because the bⱼ are independent) is the **change-of-basis matrix** from B-coordinates to standard coordinates.

![Change of basis](assets/ch115-change-basis.svg)

*Figure 115.7 — B = {(1,1), (−1,1)}. The vector v = (3,1) has B-coordinates (2, −1): v = 2b₁ − b₂.*

### Matrix of T in a new basis
Let T(x) = Ax in standard coordinates. In the basis B the matrix [T]_B must take [v]_B to [T(v)]_B. Starting with [v]_B, convert to standard (multiply by P), apply T (multiply by A), convert back (multiply by P⁻¹):

 **[T]_B = P⁻¹ A P.**

Matrices related by A′ = P⁻¹AP are called **similar**: they describe the *same transformation* in different bases. Similar matrices have the same determinant, trace, rank and eigenvalues.

### Example 115.17 — Reflection in y = x in the basis {(1,1), (1,−1)}
A = ⎡0 1 / 1 0⎤. B = {(1,1), (1,−1)}, P = ⎡1 1 / 1 −1⎤, P⁻¹ = ½⎡1 1 / 1 −1⎤. Then P⁻¹AP = ½⎡1 1 / 1 −1⎤⎡0 1 / 1 0⎤⎡1 1 / 1 −1⎤. Compute AP = ⎡1 −1 / 1 1⎤ (columns: A(1,1) = (1,1), A(1,−1) = (−1,1)), and P⁻¹(AP) = ½⎡2 0 / 0 −2⎤ = **⎡1 0 / 0 −1⎤**. In the basis along and perpendicular to the mirror, the reflection is simply "keep the first coordinate, flip the second" — which is plainly what a reflection does.

### Example 115.18 — Diagonalising a matrix (eigenvectors as a basis)
Let A = ⎡4 1 / 2 3⎤. Look for vectors that A merely stretches: A(1, 1)ᵀ = (5, 5) = 5(1, 1); A(1, −2)ᵀ = (2, −4) = 2(1, −2). Such vectors are **eigenvectors** (eigenvalues 5 and 2). They form a basis B = {(1,1), (1,−2)}, with P = ⎡1 1 / 1 −2⎤, and

 [T]_B = P⁻¹AP = ⎡5 0 / 0 2⎤.

*Why this is powerful:* powers become easy. A³ = P ⎡125 0 / 0 8⎤ P⁻¹. With P⁻¹ = (1/3)⎡2 1 / 1 −1⎤ this equals ⎡86 39 / 78 47⎤. (Check directly: A² = ⎡18 7 / 14 11⎤, A³ = A²A = ⎡86 39 / 78 47⎤ ✓.) Eigenvalues and eigenvectors, a major topic of the next course, are the "natural directions" of a transformation.

### Example 115.19 — Matrix of a map between different bases
D : P₂ → P₁, D(p) = p′, using the basis {1, x, x²} of P₂ and {1, x} of P₁. D(1) = 0, D(x) = 1, D(x²) = 2x, so the matrix has columns (0, 0)ᵀ, (1, 0)ᵀ, (0, 2)ᵀ: ⎡0 1 0 / 0 0 2⎤, a 2 × 3 matrix (dim P₁ = 2 rows, dim P₂ = 3 columns). Rank 2, nullity 1 (the constants) ✓ 2 + 1 = 3.

---

## 115.7 Geometric transformations of the plane and of space

### Plane transformations summarised
| Transformation | Matrix | det | Properties |
|---|---|---|---|
| Rotation by θ | ⎡cos θ −sin θ / sin θ cos θ⎤ | 1 | preserves lengths, angles, orientation |
| Reflection in line at angle α | ⎡cos 2α sin 2α / sin 2α −cos 2α⎤ | −1 | preserves lengths; reverses orientation; F² = I |
| Scaling (a, b) | ⎡a 0 / 0 b⎤ | ab | stretches axes; changes angles unless a = b |
| Shear | ⎡1 k / 0 1⎤ | 1 | preserves area; changes angles |
| Projection onto line at angle α | ⎡cos²α cos α sin α / cos α sin α sin²α⎤ | 0 | P² = P; flattens plane to a line |

**Rotations and reflections are exactly the 2 × 2 *orthogonal* matrices** (QᵀQ = I, columns orthonormal): they preserve dot products, hence lengths and angles — these are the rigid motions (isometries) of the geometry chapters.

### Rotations compose by adding angles
R_α R_β = ⎡cos α −sin α / sin α cos α⎤⎡cos β −sin β / sin β cos β⎤ = ⎡cos α cos β − sin α sin β   −(cos α sin β + sin α cos β) / sin α cos β + cos α sin β   cos α cos β − sin α sin β⎤ = R_{α+β}, using the angle-addition formulas of Chapter 088. So **the angle-sum identities are precisely the statement that composing rotations adds their angles** — a very pretty use of matrix multiplication (Practice 24). It also shows 2D rotations commute with each other. (Rotations of ℝ³ about different axes do not.)

### Homogeneous coordinates: making translations linear
A translation (x, y) ↦ (x + a, y + b) is not linear, but if we represent (x, y) by the 3-vector (x, y, 1)ᵀ then

 ⎡1 0 a / 0 1 b / 0 0 1⎤ (x, y, 1)ᵀ = (x + a, y + b, 1)ᵀ.

Rotations about a point, scalings about a centre, and reflections in lines *not* through the origin all become products of 3 × 3 matrices. This is how computer graphics, robotics and animation work.

### Example 115.20 — Scale then rotate
A point (4, 2) is shrunk by factor ½ and then rotated through 90°. Scaling: (2, 1). Rotation by 90°: (−1, 2). Matrix of the composite: R₉₀·(½I) = ⎡0 −½ / ½ 0⎤; check ⎡0 −½ / ½ 0⎤(4, 2)ᵀ = (−1, 2) ✓.

### Example 115.21 — Reflection in y = √3·x
The line has angle α = 60°, so 2α = 120°; F = ⎡cos 120° sin 120° / sin 120° −cos 120°⎤ = ⎡−½ √3/2 / √3/2 ½⎤. Check: the point (1, √3) is on the mirror and should be fixed: F(1, √3)ᵀ = (−½ + 3/2, √3/2 + √3/2) = (1, √3) ✓.

### Transformations of space (ℝ³)
**Rotations about the coordinate axes** (counter-clockwise when viewed from the positive axis towards the origin):

 R_x(θ) = ⎡1 0 0 / 0 cos θ −sin θ / 0 sin θ cos θ⎤,
 R_y(θ) = ⎡cos θ 0 sin θ / 0 1 0 / −sin θ 0 cos θ⎤,
 R_z(θ) = ⎡cos θ −sin θ 0 / sin θ cos θ 0 / 0 0 1⎤.

The axis of rotation is fixed (it is the eigenspace for eigenvalue 1). In R_z(θ) the third coordinate is untouched and the first two rotate as in the plane.

![Rotation in 3-space about the z-axis](assets/ch115-rotation3d.svg)

*Figure 115.8 — Rotation of v about the z-axis through 50° (oblique projection).*

**Reflection in the plane through the origin with unit normal n:** F = I − 2nnᵀ. For the plane x + y + z = 0, n = (1, 1, 1)/√3 and F = I − (2/3)⎡1 1 1 / 1 1 1 / 1 1 1⎤ = ⅓⎡1 −2 −2 / −2 1 −2 / −2 −2 1⎤.

**Orthogonal projection onto that plane:** P = I − nnᵀ = ⅓⎡2 −1 −1 / −1 2 −1 / −1 −1 2⎤ (rank 2, kernel = the normal line).

**Projection onto the xy-plane:** ⎡1 0 0 / 0 1 0 / 0 0 0⎤ (rank 2, nullity 1). **Scaling:** diag(a, b, c). **Shear:** e.g. ⎡1 0 k / 0 1 0 / 0 0 1⎤.

### Example 115.22 — Rotations in 3-space do not commute
Take R_x(90°) = ⎡1 0 0 / 0 0 −1 / 0 1 0⎤ and R_z(90°) = ⎡0 −1 0 / 1 0 0 / 0 0 1⎤.
R_x R_z = ⎡0 −1 0 / 0 0 −1 / 1 0 0⎤ and R_z R_x = ⎡0 0 1 / 1 0 0 / 0 1 0⎤. For e₁ = (1, 0, 0): R_x R_z e₁ = (0, 0, 1) but R_z R_x e₁ = (0, 1, 0). **Order matters** — a fact every pilot and robot programmer must respect. Also R_x(90°)(1, 2, 3)ᵀ = (1, −3, 2).

### Example 115.23 — A plane transformation that is not invertible
Which of the above maps are bijections of ℝ² (det ≠ 0)? Rotations, reflections, non-zero scalings, shears. Projections and the zero map are not. By rank–nullity, a projection has rank 1 and nullity 1: it flattens ℝ² onto a line, discarding the information along the perpendicular direction.

---

## Common Mistakes
1. **Assuming T(0) may be non-zero** — then T is not linear. x ↦ x + 1 is affine, not linear.
2. **Writing the matrix with rows = images of e₁, e₂** — the images T(eⱼ) are the **columns**.
3. **Reversing the order of composition** — (T ∘ S) has matrix AB with S's matrix B on the right (apply B first).
4. **Mixing up kernel and image:** the kernel lives in the *domain*, the image in the *codomain*. They are not "input" and "output" of the same space.
5. **Using the RREF columns for a basis of the image** — use the pivot columns of the *original* matrix.
6. **Forgetting that rank–nullity counts the domain dimension** (columns of the matrix, not rows).
7. **Writing P instead of P⁻¹ in [T]_B = P⁻¹AP** — remember: convert to standard (P), apply A, convert back (P⁻¹); read right to left.
8. **Believing (AB)⁻¹ = A⁻¹B⁻¹.** The correct law is B⁻¹A⁻¹.
9. **Calling a reflection matrix a rotation matrix (or vice versa):** both are orthogonal; rotations have det +1 and reflections det −1.
10. **Thinking one-one ⇔ onto always** — this holds only when dim V = dim W (finite-dimensional).

---

## Practice Sets

### Level A — Skills
1. Show that T(x, y) = (2x − y, x + 3y) is linear and write its matrix. Compute T(2, −1).
2. Show that T(x, y) = (x + 1, y) is not linear (two different reasons).
3. Write the matrix of the rotation through 90° and find the image of (2, 3).
4. Write the matrix of reflection in the y-axis and find the image of (4, −2).
5. For A = ⎡1 2 / 0 1⎤ and B = ⎡0 1 / 1 0⎤ compute AB and BA and describe each as a composition of geometric maps.
6. Find the inverse of ⎡3 1 / 5 2⎤ and verify.
7. Find ker T and im T for T(x, y, z) = (x − y, y − z). State rank and nullity.
8. Find the rank and nullity of C = ⎡1 2 3 4 / 2 4 6 8 / 1 0 1 0⎤ and verify rank–nullity.
9. Find the image of (1, 2) under the horizontal shear with k = 3.
10. A linear map has T(1, 0) = (2, 1) and T(0, 1) = (−1, 4). Find T(3, −2).

### Level B — Applications
11. A linear map T : ℝ² → ℝ² has T(1, 1) = (3, 2) and T(1, −1) = (1, 4). Find its matrix and T(2, 0).
12. Write the matrix of differentiation D : P₃ → P₃ in the basis 1, x, x², x³. Find its kernel and image and verify rank–nullity.
13. Find the matrix of orthogonal projection onto the line y = 2x. Verify P² = P and find ker P and im P.
14. Find the matrix of reflection in the line y = √3 x and check that it fixes (1, √3) and sends (√3, −1) to its negative.
15. For A = ⎡4 1 / 2 3⎤ and the basis B = {(1, 1), (1, −2)}, compute [T]_B = P⁻¹AP and use it to find A³.
16. Let T : P₂ → P₁ be differentiation. Find its matrix with respect to the bases {1, x, x²} and {1, x}, and its rank and nullity.
17. Show that T(x, y, z) = (x + y, y + z, z) is invertible and find T⁻¹(x, y, z).
18. Find the image of (1, 2, 3) under a 90° rotation about the x-axis. What is the matrix of the rotation by 90° about the y-axis?
19. A triangle with vertices (0, 0), (2, 0), (0, 3) is mapped by A = ⎡2 1 / 1 3⎤. Find the area of the image triangle.
20. *(Computer graphics)* A point (4, 2) is scaled by ½ and then rotated by 90°. Find the final point and the single matrix of the composite.
21. Show that T(x, y) = (x + y, 2x + 2y) is neither one-one nor onto ℝ². Find ker T and im T and describe them geometrically.
22. *(Word problem)* A factory makes two products. Raw-material needs per unit are given by the map T(x, y) = (3x + 2y, x + 4y) (x, y = units of products A and B; outputs = kg of steel and kg of plastic). (a) Write the matrix. (b) Is the map invertible? (c) If a month's budget is 38 kg steel and 26 kg plastic, how many units of each product can be made? (Use the inverse.)

### Level C — Challenge / HOTS
23. Prove: T linear ⇒ ker T is a subspace of V and im T is a subspace of W. Prove that T is one-one ⇔ ker T = {0}.
24. Prove that R_α R_β = R_{α+β} by matrix multiplication, and deduce the formulas for cos(α + β) and sin(α + β).
25. Prove the rank–nullity theorem. (State where each of the two properties of a basis is used.)
26. Prove: if S, T are invertible linear maps then (T ∘ S)⁻¹ = S⁻¹ ∘ T⁻¹, and the inverse of an invertible linear map is linear.
27. If P is a linear map with P² = P (a projection), show that V = ker P + im P and ker P ∩ im P = {0}. Check with the projection of Problem 13.
28. Find all 2 × 2 matrices that commute with N = ⎡1 1 / 0 1⎤.
29. Let T : ℝⁿ → ℝⁿ be linear with T² = 0 (T applied twice gives 0). Show that im T ⊆ ker T and deduce rank T ≤ n/2. Give an example for n = 2.
30. Prove that the composition of reflections F_β F_α is the rotation by 2(β − α), using the matrices of §115.2.
31. Find the matrix of the reflection of ℝ³ in the plane x + y + z = 0 and verify that it is its own inverse and fixes (1, −1, 0).
32. Prove that a linear map T : V → W sends linearly dependent vectors to linearly dependent vectors, and that if T is one-one it sends independent vectors to independent vectors. Why does the second statement fail without "one-one"?
33. Show that if A is a 3 × 3 matrix with rank A = 1, then A²= (tr A)·A. (Hint: write A = uvᵀ.)
34. *(Link to relations and functions)* A function f : ℝ → ℝ, f(x) = 3x is one-one and onto; g : ℝ² → ℝ, g(x, y) = x + y is linear and onto but not one-one. For g, find ker g and the rank–nullity check, and explain why the rule "one-one and onto ⇒ invertible" fails for g.

---

## Chapter Summary
- A map T is **linear** iff T(au + bv) = aT(u) + bT(v). It sends 0 to 0 and linear combinations to the same combinations, and is determined by its values on a basis.
- Every linear map ℝⁿ → ℝᵐ is **x ↦ Ax**, where the columns of A are T(e₁), …, T(eₙ). In other bases, the columns are coordinate vectors of the images of the basis vectors.
- Plane maps: rotation ⎡cos θ −sin θ / sin θ cos θ⎤, reflection ⎡cos 2α sin 2α / sin 2α −cos 2α⎤, projection uuᵀ, scaling, shear. Space maps include rotations about axes, reflections I − 2nnᵀ and projections I − nnᵀ.
- **ker T = {v : Tv = 0}** and **im T = {Tv}** are subspaces; T is one-one ⇔ ker T = {0}; onto ⇔ im T = W.
- **Rank–nullity:** dim V = nullity T + rank T. Proof: extend a kernel basis to a basis of V; the images of the added vectors form a basis of the image.
- Composition ↔ matrix product (order: right factor acts first); (ST)⁻¹ = T⁻¹S⁻¹; det A = area/volume scale factor, sign = orientation.
- **Change of basis:** [v]_B = P⁻¹v and [T]_B = P⁻¹AP; an eigenvector basis diagonalises the matrix.
- Square case: one-one ⇔ onto ⇔ invertible ⇔ det ≠ 0.

---

## Answer Key

**1.** T(u + v) and T(cu) computed in Example 115.1(a): linear
   - Matrix columns T(1,0) = (2,1), T(0,1) = (−1,3): ⎡2 −1 / 1 3⎤
   - T(2, −1) = (4 + 1, 2 − 3) = (5, −1).

**2.** (i) T(0, 0) = (1, 0) ≠ (0, 0), so T cannot be linear. (ii) T(2·(1,0)) = T(2, 0) = (3, 0), but 2T(1, 0) = 2(2, 0) = (4, 0): homogeneity fails.

**3.** R₉₀ = ⎡0 −1 / 1 0⎤; image of (2, 3) = (−3, 2).

**4.** ⎡−1 0 / 0 1⎤; image of (4, −2) = (−4, −2).

**5.** AB = ⎡1 2 / 0 1⎤⎡0 1 / 1 0⎤ = ⎡2 1 / 1 0⎤ (first swap coordinates, then shear)
   - BA = ⎡0 1 / 1 0⎤⎡1 2 / 0 1⎤ = ⎡0 1 / 1 2⎤ (first shear, then swap)
   - AB ≠ BA.

**6.** det = 6 − 5 = 1; inverse = ⎡2 −1 / −5 3⎤. Check: ⎡3 1 / 5 2⎤⎡2 −1 / −5 3⎤ = ⎡6 − 5, −3 + 3 / 10 − 10, −5 + 6⎤ = I ✓.

**7.** ker T = span{(1,1,1)} (nullity 1); im T = ℝ² (rank 2); 1 + 2 = 3 ✓ (Example 115.8).

**8.** rank 2, nullity 2 (Example 115.12(a)); 2 + 2 = 4 ✓. Kernel basis (−1, −1, 1, 0), (0, −2, 0, 1).

**9.** (1 + 3·2, 2) = (7, 2).

**10.** (8, −5).

**11.** T(e₁) = (2, 3), T(e₂) = (1, −1): A = ⎡2 1 / 3 −1⎤. T(2, 0) = 2T(e₁) = (4, 6).

**12.** D = ⎡0 1 0 0 / 0 0 2 0 / 0 0 0 3 / 0 0 0 0⎤. ker D = constants (dim 1); im D = P₂ (dim 3); 1 + 3 = 4 ✓.

**13.** P = (1/5)⎡1 2 / 2 4⎤
   - P² = (1/25)⎡1 + 4, 2 + 8 / 2 + 8, 4 + 16⎤ = (1/25)⎡5 10 / 10 20⎤ = P ✓
   - ker P = span{(2, −1)} (x + 2y = 0), im P = span{(1, 2)}.

**14.** F = ⎡−½ √3/2 / √3/2 ½⎤
   - F(1, √3) = (−½ + 3/2, √3/2 + √3/2) = (1, √3) ✓
   - F(√3, −1) = (−√3/2 − √3/2, 3/2 − ½) = (−√3, 1) = −(√3, −1) ✓ (perpendicular to the mirror).

**15.** P = ⎡1 1 / 1 −2⎤, P⁻¹ = (1/3)⎡2 1 / 1 −1⎤. [T]_B = diag(5, 2). A³ = P diag(125, 8) P⁻¹ = ⎡86 39 / 78 47⎤ (Example 115.18).

**16.** ⎡0 1 0 / 0 0 2⎤. Rank 2, nullity 1 (constants).

**17.** Matrix ⎡1 1 0 / 0 1 1 / 0 0 1⎤ has det 1 ≠ 0 (upper triangular, diagonal product 1). Inverse ⎡1 −1 1 / 0 1 −1 / 0 0 1⎤: T⁻¹(x, y, z) = (x − y + z, y − z, z).

**18.** R_x(90°)(1, 2, 3)ᵀ = (1, 0·2 − 1·3, 1·2 + 0·3) = (1, −3, 2). R_y(90°) = ⎡0 0 1 / 0 1 0 / −1 0 0⎤.

**19.** Original area ½·2·3 = 3; det A = 6 − 1 = 5; image area 15 (vertices (0,0), (4,2), (3,9)).

**20.** (2, 1) after scaling, then (−1, 2). Composite matrix ⎡0 −½ / ½ 0⎤.

**21.** Matrix ⎡1 1 / 2 2⎤ has det 0
   - ker T: x + y = 0 ⇒ the line spanned by (1, −1) (non-zero kernel ⇒ not one-one)
   - im T = span{(1, 2)} — the line y = 2x, not all of ℝ² ⇒ not onto
   - (rank 1 + nullity 1 = 2.)

**22.** (a) A = ⎡3 2 / 1 4⎤. (b) det = 12 − 2 = 10 ≠ 0: invertible. (c) A⁻¹ = (1/10)⎡4 −2 / −1 3⎤; (x, y) = A⁻¹(38, 26)ᵀ = (1/10)(152 − 52, −38 + 78) = (1/10)(100, 40) = (10, 4). Check: 3·10 + 2·4 = 38 ✓; 10 + 4·4 = 26 ✓. So 10 units of A and 4 units of B.

**23.** Proved in Theorems 115.2–115.3 (text).

**24.** Multiply: top-left cos α cos β − sin α sin β
   - bottom-left sin α cos β + cos α sin β
   - Since R_{α+β} has first column (cos(α + β), sin(α + β)), comparison gives cos(α + β) = cos α cos β − sin α sin β and sin(α + β) = sin α cos β + cos α sin β
   - Geometric meaning: rotate by β then α = rotate by α + β.

**25.** See Theorem 115.4
   - Spanning of the images {T(uⱼ)} uses that {vᵢ, uⱼ} *spans* V
   - Independence of them uses that {vᵢ, uⱼ} is *independent*
   - The kernel's own basis part is where T kills the vᵢ.

**26.** Theorems 115.6–115.7.

**27.** For v ∈ V: v = (v − Pv) + Pv with P(v − Pv) = Pv − P²v = 0, so v − Pv ∈ ker P and Pv ∈ im P: V = ker P + im P
   - If w ∈ ker P ∩ im P then w = Pu and Pw = 0, but Pw = P²u = Pu = w, so w = 0
   - For Problem 13: ker P = span{(2, −1)}, im P = span{(1, 2)}
   - These perpendicular lines span ℝ² and meet only at 0 ✓.

**28.** With X = ⎡a b / c d⎤: XN = ⎡a a + b / c c + d⎤ and NX = ⎡a + c b + d / c d⎤
   - Equal ⇒ c = 0 and a = d
   - Therefore: X = ⎡a b / 0 a⎤ = aI + bN (a two-dimensional family; b free).

**29.** If w = T(v) ∈ im T then T(w) = T²(v) = 0, so w ∈ ker T
   - Therefore rank T = dim im T ≤ dim ker T = n − rank T (rank–nullity), so 2·rank T ≤ n
   - Example in ℝ²: T = ⎡0 1 / 0 0⎤ (T² = 0, rank 1 = n/2).

**30.** F_β F_α = ⎡cos 2β sin 2β / sin 2β −cos 2β⎤⎡cos 2α sin 2α / sin 2α −cos 2α⎤
   - Top-left: cos 2β cos 2α + sin 2β sin 2α = cos(2β − 2α)
   - Bottom-left: sin 2β cos 2α − cos 2β sin 2α = sin(2β − 2α)
   - Top-right: cos 2β sin 2α − sin 2β cos 2α = −sin(2β − 2α)
   - Bottom-right: sin 2β sin 2α + cos 2β cos 2α = cos(2β − 2α)
   - This is R_{2(β − α)} ✓.

**31.** F = ⅓⎡1 −2 −2 / −2 1 −2 / −2 −2 1⎤
   - F(1, −1, 0)ᵀ = ⅓(1 + 2, −2 − 1, −2 + 2) = ⅓(3, −3, 0) = (1, −1, 0) ✓ (it lies in the mirror)
   - F² = I: for n a unit vector (I − 2nnᵀ)² = I − 4nnᵀ + 4n(nᵀn)nᵀ = I.

**32.** If Σcᵢvᵢ = 0 with some cᵢ ≠ 0 then ΣcᵢT(vᵢ) = T(0) = 0 with the same non-trivial coefficients: images are dependent
   - If T is one-one and ΣcᵢT(vᵢ) = 0 with independent vᵢ, then T(Σcᵢvᵢ) = 0 ⇒ Σcᵢvᵢ ∈ ker T = {0} ⇒ all cᵢ = 0
   - Without one-one: the zero map sends the independent set {e₁, e₂} to the dependent {0, 0}.

**33.** Rank 1 ⇒ A = uvᵀ (a column times a row). A² = u(vᵀu)vᵀ = (vᵀu)A, and tr A = Σuᵢvᵢ = vᵀu. So A² = (tr A)A.

**34.** ker g = {(x, y) : x + y = 0} = span{(1, −1)}, nullity 1
   - im g = ℝ, rank 1
   - 1 + 1 = 2 ✓
   - g is onto but not one-one, so it has no inverse function ℝ → ℝ²: "one-one *and* onto ⇒ invertible" requires both, and g fails the first
   - (Dimensions differ: a map between spaces of different dimensions can never be a bijection that is linear.)
