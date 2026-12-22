# Chapter 117 — Inner Products, Orthogonality and Least Squares
*Grade 12+ Advanced · Linear Algebra*

## Learning Goals
By the end of this chapter you will be able to:
- Compute dot products, lengths and angles in ℝⁿ, and prove the Cauchy–Schwarz and triangle inequalities.
- Explain how an inner product generalises the dot product (for example to functions).
- Test for orthogonality, use orthogonal and orthonormal bases to find coordinates instantly, and prove that orthogonal sets are independent.
- Project a vector onto a line or subspace, and say why the leftover (residual) is perpendicular.
- Apply the Gram–Schmidt process and write a matrix as A = QR.
- Derive and solve the normal equations AᵀAx̂ = Aᵀb, fit lines and polynomials to data, and interpret regression.
- Recognise orthogonal matrices (rotations and reflections) and their properties.
- Describe the singular value decomposition A = UΣVᵀ, compute it for a small matrix, and explain low-rank approximation, image compression and principal component analysis (PCA).

## Vocabulary
**dot (inner) product**, **norm (length)**, **unit vector**, **angle between vectors**, **orthogonal (perpendicular)**, **orthonormal**, **orthogonal projection**, **residual (error vector)**, **Gram–Schmidt process**, **QR factorization**, **least-squares solution**, **normal equations**, **regression line**, **orthogonal matrix**, **singular value**, **singular vectors**, **SVD**, **rank-k approximation**, **principal component**, **covariance matrix**

---

## 117.1 Dot Product, Length and Angle

For u = (u₁, …, uₙ) and v = (v₁, …, vₙ) in ℝⁿ (Chapter 94 did n = 2, 3):

- **dot product:** u·v = u₁v₁ + ⋯ + uₙvₙ = uᵀv;
- **length (norm):** ‖u‖ = √(u·u);
- **angle:** cos θ = u·v / (‖u‖‖v‖), 0 ≤ θ ≤ π.

![Angle and the sign of the dot product](assets/ch117-angle.svg)

The dot product is bilinear and symmetric: (u + w)·v = u·v + w·v, (cu)·v = c(u·v), u·v = v·u, and u·u ≥ 0 with equality only for u = 0.

### Example 117.1 — Angle in ℝ³
For u = (1, 2, 2) and v = (2, −1, 2): u·v = 2 − 2 + 4 = 4, ‖u‖ = 3, ‖v‖ = 3, so cos θ = 4/9 and θ = arccos(4/9) ≈ 63.6°. ∎

### Why the cosine formula works
By the law of cosines in the triangle with sides u, v and u − v: ‖u − v‖² = ‖u‖² + ‖v‖² − 2‖u‖‖v‖cos θ. Expanding the left side as (u − v)·(u − v) = ‖u‖² − 2u·v + ‖v‖² gives u·v = ‖u‖‖v‖cos θ.

### Theorem 117.1 — Cauchy–Schwarz inequality
**|u·v| ≤ ‖u‖‖v‖** for all u, v (equality iff one is a multiple of the other).

*Idea:* cos θ can never exceed 1 in size, but that argument uses the angle formula, which itself assumes this inequality. Here is a proof that does not.
*Proof.* If v = 0 both sides are 0. Otherwise, for every real t consider
0 ≤ ‖u − tv‖² = ‖u‖² − 2t(u·v) + t²‖v‖².
This is a quadratic in t that is never negative, so its discriminant is ≤ 0:
4(u·v)² − 4‖u‖²‖v‖² ≤ 0, i.e. (u·v)² ≤ ‖u‖²‖v‖². ∎
(Equivalently, choose t = (u·v)/‖v‖² for a one-line proof.)

### Corollary — Triangle inequality
‖u + v‖ ≤ ‖u‖ + ‖v‖.
*Proof.* ‖u + v‖² = ‖u‖² + 2u·v + ‖v‖² ≤ ‖u‖² + 2‖u‖‖v‖ + ‖v‖² = (‖u‖ + ‖v‖)², then take square roots. ∎

### General inner products
Whatever has these properties (symmetric, bilinear, positive: ⟨u, u⟩ > 0 for u ≠ 0) is an **inner product**, and all results below hold for it. Example: on continuous functions on [a, b], ⟨f, g⟩ = ∫ₐᵇ f(x)g(x) dx. Then sin x and cos x are orthogonal on [−π, π] because ∫ sin x cos x dx = 0, and Cauchy–Schwarz says (∫fg)² ≤ (∫f²)(∫g²). This is the source of Fourier series, where a function is projected onto the orthogonal functions sin nx and cos nx.

---

## 117.2 Orthogonality

Vectors u, v are **orthogonal** (u ⟂ v) if u·v = 0. A set is **orthogonal** if every two different vectors in it are orthogonal, and **orthonormal** if, in addition, every vector has length 1.

**Pythagoras.** If u ⟂ v then ‖u + v‖² = ‖u‖² + ‖v‖² (the cross term 2u·v vanishes).

### Theorem 117.2 — Orthogonal sets are independent
*A set of nonzero pairwise orthogonal vectors is linearly independent.*
*Proof.* Suppose c₁u₁ + ⋯ + c_ku_k = 0. Take the dot product with uⱼ: all terms vanish except cⱼ(uⱼ·uⱼ) = 0, and uⱼ·uⱼ > 0, so cⱼ = 0. ∎

### Coordinates for free
If {u₁, …, uₖ} is an orthogonal basis of a subspace W and w ∈ W, then
**w = Σ [(w·uᵢ)/(uᵢ·uᵢ)] uᵢ.**
(Dot both sides with uⱼ.) No linear system needed: each coordinate comes from one dot product. For orthonormal bases the denominators are 1.

### Example 117.2
{u₁ = (1, 1, 0), u₂ = (1, −1, 0), u₃ = (0, 0, 2)} is orthogonal (all three pairwise dots are 0). Write w = (3, 1, 4): coefficients (w·u₁)/(u₁·u₁) = 4/2 = 2, (w·u₂)/(u₂·u₂) = 2/2 = 1, (w·u₃)/(u₃·u₃) = 8/4 = 2. So w = 2u₁ + u₂ + 2u₃: (2 + 1, 2 − 1, 4) = (3, 1, 4) ✓. ∎

---

## 117.3 Orthogonal Projection

### Onto a line
Given a ≠ 0, the **projection of b onto the line through a** is the point of the line closest to b:

**proj_a b = (a·b / a·a) a**, and the **residual** b − proj_a b is perpendicular to a.

*Derivation.* Look for p = ta with (b − ta) ⟂ a: (b − ta)·a = 0 ⇒ t = (a·b)/(a·a). Because the residual is perpendicular to a, for any other point sa of the line, ‖b − sa‖² = ‖b − p‖² + ‖p − sa‖² (Pythagoras), which is smallest at s = t. So p really is the closest point. ∎

![Projection onto a line](assets/ch117-projection.svg)

### Example 117.3
b = (3, 4), a = (4, 1): a·b = 16, a·a = 17. So proj = (16/17)(4, 1) = (64/17, 16/17), residual = (3 − 64/17, 4 − 16/17) = (−13/17, 52/17). Check: residual·a = −52/17 + 52/17 = 0 ✓. Distance from b to the line = ‖residual‖ = √(169 + 2704)/17 = 13/√17 ≈ 3.15. ∎

(In vector algebra the scalar (a·b)/‖a‖ is the "projection of b on a"; the *vector* projection is this scalar times the unit vector a/‖a‖.)

### Onto a subspace
If W has an *orthogonal* basis u₁, …, uₖ, then the closest point to b in W is
**proj_W b = Σ [(b·uᵢ)/(uᵢ·uᵢ)] uᵢ,** with b − proj_W b ⟂ W.
So projecting onto a plane is "project onto each orthogonal direction and add".

### Example 117.4 — Projection onto a plane
W = span{u₁ = (1, 1, 0), u₂ = (1, −1, 2)} (u₁·u₂ = 0 ✓). For b = (2, 3, 5): b·u₁ = 5, u₁·u₁ = 2; b·u₂ = 2 − 3 + 10 = 9, u₂·u₂ = 6. proj = 2.5(1, 1, 0) + 1.5(1, −1, 2) = (4, 1, 3). Residual (−2, 2, 2): dot with u₁ = 0, with u₂ = −2 − 2 + 4 = 0 ✓. The distance from b to the plane is √12 = 2√3. ∎

---

## 117.4 Gram–Schmidt and the QR Factorization

Real bases are rarely orthogonal. **Gram–Schmidt** turns any independent list v₁, …, vₖ into an orthogonal list with the same spans: *subtract from each new vector its shadow on all earlier ones.*

u₁ = v₁
u₂ = v₂ − [(v₂·u₁)/(u₁·u₁)] u₁
u₃ = v₃ − [(v₃·u₁)/(u₁·u₁)] u₁ − [(v₃·u₂)/(u₂·u₂)] u₂ …

Then normalise: eᵢ = uᵢ/‖uᵢ‖.

![Gram–Schmidt in the plane](assets/ch117-gram-schmidt.svg)

*Why it works:* u₂ is v₂ minus its projection on u₁, hence ⟂ u₁ (Section 117.3); inductively each uⱼ is v_j minus its projection on the span of the earlier ones. u_j ≠ 0 because the v's are independent.

### Example 117.5 — Gram–Schmidt in ℝ³
v₁ = (1, 1, 0), v₂ = (1, 0, 1), v₃ = (0, 1, 1).
- u₁ = (1, 1, 0).
- u₂ = v₂ − (1/2)u₁ = (1/2, −1/2, 1).
- u₃ = v₃ − (1/2)u₁ − [(v₃·u₂)/(u₂·u₂)]u₂, with v₃·u₂ = 1/2, u₂·u₂ = 3/2, so the coefficient is 1/3: u₃ = (0, 1, 1) − (1/2, 1/2, 0) − (1/6, −1/6, 1/3) = (−2/3, 2/3, 2/3).

Lengths: ‖u₁‖ = √2, ‖u₂‖ = √6/2, ‖u₃‖ = 2/√3. Check orthogonality: u₁·u₃ = −2/3 + 2/3 = 0, u₂·u₃ = −1/3 − 1/3 + 2/3 = 0 ✓. ∎

### QR factorization
Gram–Schmidt records itself as a matrix factorization. If A = [v₁ … vₙ] has independent columns and Q = [e₁ … eₙ] holds the orthonormal vectors, then each vⱼ is a combination of e₁, …, eⱼ only, so

**A = QR,** Q has orthonormal columns, R is upper triangular with R_ij = eᵢ·vⱼ and positive diagonal R_jj = ‖uⱼ‖.

For Example 117.5: R = QᵀA = [[√2, √2/2, √2/2], [0, √6/2, √6/6], [0, 0, 2√3/3]].
QR is how numerical software solves least-squares problems stably, because QᵀQ = I removes the need to form AᵀA.

### Example 117.6 — A 2×2 QR
A = [[1, 1], [1, 2]]: e₁ = (1, 1)/√2; u₂ = (1, 2) − (3/2)(1, 1) = (−1/2, 1/2), e₂ = (−1, 1)/√2. Then Q = (1/√2)[[1, −1], [1, 1]] and R = QᵀA = [[√2, 3/√2], [0, 1/√2]]. Check: QR = [[1, 1], [1, 2]] ✓ (e.g. entry (2,2): (1/√2)(3/√2) + (1/√2)(1/√2) = 3/2 + 1/2 = 2 ✓). ∎

---

## 117.5 Least Squares

A system Ax = b with more equations than unknowns usually has **no** solution, because b does not lie in the column space of A. We settle for the x̂ that makes Ax̂ as *close* to b as possible, i.e. minimises the error ‖b − Ax‖².

![Least squares as projection](assets/ch117-column-space.svg)

**Geometric derivation.** The closest point in Col(A) to b is the projection p = Ax̂, and then the residual r = b − Ax̂ is perpendicular to every column of A: Aᵀ(b − Ax̂) = 0, i.e.

> **AᵀA x̂ = Aᵀb** (the **normal equations**).

If A has independent columns, AᵀA is invertible (Problem 26) and x̂ = (AᵀA)⁻¹Aᵀb. (Calculus derivation: ∇‖b − Ax‖² = −2Aᵀ(b − Ax) = 0 gives the same equations.)

### Example 117.7 — The classic 3×2 problem
Find the least-squares solution of x₁ = 6 at t = 0, x₁ + x₂ = 0 at t = 1, x₁ + 2x₂ = 0 at t = 2, that is A = [[1, 0], [1, 1], [1, 2]], b = (6, 0, 0).
AᵀA = [[3, 3], [3, 5]], Aᵀb = (6, 0). Solve 3x₁ + 3x₂ = 6, 3x₁ + 5x₂ = 0: subtract: 2x₂ = −6, x₂ = −3, x₁ = 5. So **x̂ = (5, −3)**, i.e. the best line is y = 5 − 3t.
Projection p = Ax̂ = (5, 2, −1); residual r = b − p = (1, −2, 1). Check: r·(1, 1, 1) = 0 and r·(0, 1, 2) = −2 + 2 = 0 ✓. ∎

### Regression lines
To fit y = a + bx to data (xᵢ, yᵢ), write the system a + bxᵢ = yᵢ, with A having columns **1** and x. The normal equations reduce to the familiar formulas

**b = Sxy/Sxx, a = ȳ − bx̄,** where Sxy = Σ(xᵢ − x̄)(yᵢ − ȳ), Sxx = Σ(xᵢ − x̄)².

(These are exactly the regression-line coefficients met in statistics courses; the correlation coefficient is r = Sxy/√(Sxx·Syy).)

![Least-squares line](assets/ch117-least-squares.svg)

### Example 117.8 — Fitting data
Data (1, 2.1), (2, 2.9), (3, 4.2), (4, 4.8), (5, 6.1). x̄ = 3, ȳ = 4.02, Sxx = 10, Sxy = 9.9, so b = 0.99, a = 4.02 − 0.99·3 = 1.05. **ŷ = 1.05 + 0.99x.**
Residuals: 0.06, −0.13, 0.18, −0.21, 0.10, with sum 0 (as it must be) and squared sum 0.107. Syy = 9.908, so r = 9.9/√(10·9.908) ≈ 0.9946, R² ≈ 0.989: the line explains about 98.9% of the variation. The model predicts y(6) ≈ 6.99 (interpolation is safer than extrapolation). ∎

### Example 117.9 — Smaller data set, exact numbers
(0, 1), (1, 3), (2, 4), (3, 4): AᵀA = [[4, 6], [6, 14]], Aᵀb = (12, 23); solving gives a = 3/2 and b = 1, so ŷ = 1.5 + x. Residuals −0.5, 0.5, 0.5, −0.5 (sum of squares 1). ∎

### Fitting curves
"Linear" in least squares means linear in the *unknown coefficients*, not in x. To fit y = c₀ + c₁x + c₂x², use the columns 1, x, x².

### Example 117.10 — A parabola
Points (−1, 1), (0, 0), (1, 1), (2, 5): A = [[1, −1, 1], [1, 0, 0], [1, 1, 1], [1, 2, 4]], AᵀA = [[4, 2, 6], [2, 6, 8], [6, 8, 18]], Aᵀb = (7, 10, 22). Solving: (c₀, c₁, c₂) = (−3/20, 1/20, 5/4). So **ŷ = −0.15 + 0.05x + 1.25x².** ∎

### Least squares by QR
With A = QR, the normal equations become RᵀQᵀQRx̂ = RᵀQᵀb ⇒ **Rx̂ = Qᵀb**, solved by back-substitution. This is faster and numerically better than forming AᵀA (whose condition number is squared).

---

## 117.6 Orthogonal Matrices

A square matrix Q with orthonormal columns satisfies QᵀQ = I, so Q⁻¹ = Qᵀ: an **orthogonal matrix**.

**Properties** (proofs are one-liners from QᵀQ = I):
- (Qx)·(Qy) = xᵀQᵀQy = x·y: Q preserves dot products, hence lengths and angles.
- det Q = ±1 (since det(QᵀQ) = (det Q)² = 1).
- Products and inverses of orthogonal matrices are orthogonal.
- Every eigenvalue (real or complex) has absolute value 1.
- In ℝ²: Q is a rotation [[cos θ, −sin θ], [sin θ, cos θ]] (det = +1) or a reflection (det = −1).

![Rotation and reflection](assets/ch117-orthogonal-matrices.svg)

### Example 117.11
Q = (1/3)[[1, 2, 2], [2, 1, −2], [2, −2, 1]]. Each column has length √(1 + 4 + 4)/3 = 1 and the columns are pairwise orthogonal (e.g. (1, 2, 2)·(2, 1, −2) = 2 + 2 − 4 = 0), so QᵀQ = I; det Q = −1 (an improper orthogonal map, a reflection-type matrix). Also Q = Qᵀ here, so Q² = I. ∎

### Example 117.12
Q = (1/5)[[3, 4], [−4, 3]] has det = 1, so it is a rotation through angle θ with cos θ = 3/5, sin θ = −4/5, i.e. θ ≈ −53.13°. For x = (5, 10): Qx = (11, 2), and ‖Qx‖ = √125 = ‖x‖ ✓. ∎

---

## 117.7 The Singular Value Decomposition (SVD)

Section 116.8 diagonalised *symmetric* matrices as QDQᵀ. The SVD does something similar for *every* matrix, even rectangular ones.

> **Theorem (SVD).** Every m×n real matrix can be written **A = UΣVᵀ**, where U (m×m) and V (n×n) are orthogonal, and Σ (m×n) has non-negative numbers σ₁ ≥ σ₂ ≥ ⋯ ≥ 0 on its diagonal and zeros elsewhere. The σᵢ are the **singular values**; the columns of V are the **right singular vectors**, the columns of U the **left singular vectors**.

*Geometric meaning:* **every linear map = rotate/reflect (Vᵀ), stretch along the axes by σᵢ (Σ), rotate/reflect (U).** The unit circle goes to an ellipse whose semi-axes have lengths σ₁, σ₂ (figure).

![SVD of a 2×2 matrix](assets/ch117-svd-geometry.svg)

### How to compute it
AᵀA is symmetric and positive semi-definite, so by the spectral theorem AᵀA = VΛVᵀ with λᵢ ≥ 0. Then σᵢ = √λᵢ, the right singular vectors vᵢ are eigenvectors of AᵀA, and uᵢ = Avᵢ/σᵢ (for σᵢ ≠ 0). *Why this works:* ‖Avᵢ‖² = vᵢᵀAᵀAvᵢ = λᵢ = σᵢ², and (Avᵢ)·(Avⱼ) = vᵢᵀAᵀAvⱼ = λⱼ(vᵢ·vⱼ) = 0 for i ≠ j, so the images Avᵢ are orthogonal with lengths σᵢ.

### Example 117.13 — A full 2×2 SVD
A = [[3, 0], [4, 5]]. Then AᵀA = [[25, 20], [20, 25]] with trace 50 and det 625 − 400 = 225: λ² − 50λ + 225 = 0 ⇒ λ = 45, 5 (spectral: eigenvectors (1, 1), (−1, 1)).
- σ₁ = √45 = 3√5 ≈ 6.708, v₁ = (1, 1)/√2.
- σ₂ = √5 ≈ 2.236, v₂ = (−1, 1)/√2.
- u₁ = Av₁/σ₁ = (3, 9)/(√2·3√5) = (1, 3)/√10, u₂ = Av₂/σ₂ = (−3, 1)/(√2·√5) = (−3, 1)/√10.

So A = UΣVᵀ with U = (1/√10)[[1, −3], [3, 1]], Σ = diag(3√5, √5), V = (1/√2)[[1, −1], [1, 1]]. Check: σ₁σ₂ = 15 = |det A| ✓ and σ₁² + σ₂² = 50 = 3² + 4² + 5² (the squared Frobenius norm, Problem 28) ✓. ∎

### Facts worth knowing
- rank A = number of nonzero singular values.
- ‖A‖_F² = Σσᵢ² (Frobenius norm), and the largest stretch ‖Ax‖/‖x‖ is σ₁ (the "operator norm").
- **Condition number** σ₁/σₙ measures how errors get amplified when solving Ax = b: A = [[1, 1], [1, 1.0001]] has singular values ≈ 2.00005 and 0.00005, condition number ≈ 40 000, so a tiny change in b can change the solution enormously.
- The **pseudo-inverse** A⁺ = VΣ⁺Uᵀ (invert nonzero σ's only) gives the minimum-norm least-squares solution x = A⁺b even when A has dependent columns (Problem 27).
- For symmetric positive semi-definite A, the SVD *is* the spectral decomposition.

### Rank-one pieces and Eckart–Young
Multiplying out, **A = σ₁u₁v₁ᵀ + σ₂u₂v₂ᵀ + ⋯ + σᵣuᵣvᵣᵀ**, a sum of rank-one matrices ordered by importance.

> **Eckart–Young theorem.** The best rank-k approximation of A (in Frobenius or operator norm) is Aₖ = σ₁u₁v₁ᵀ + ⋯ + σₖuₖvₖᵀ. The error is ‖A − Aₖ‖ = σₖ₊₁ in the operator norm and √(σₖ₊₁² + ⋯) in Frobenius norm.

### Example 117.14 — Best rank-1 approximation
For A = [[3, 0], [4, 5]]: A₁ = σ₁u₁v₁ᵀ = 3√5·(1, 3)ᵀ(1, 1)/(√10·√2) = (3/2)[[1, 1], [3, 3]] = [[1.5, 1.5], [4.5, 4.5]]. The error matrix A − A₁ = [[1.5, −1.5], [−0.5, 0.5]] has Frobenius norm √(2.25 + 2.25 + 0.25 + 0.25) = √5 = σ₂ ✓. ∎

---

## 117.8 Applications of the SVD

### Image compression
A greyscale image is an m×n matrix of brightness values. Instead of storing mn numbers, store the first k terms: σᵢ, uᵢ (m numbers) and vᵢ (n numbers), a total of **k(m + n + 1)** numbers. For a 1000×800 image and k = 50 this is 50·1801 = 90 050 numbers instead of 800 000, only 11.3% of the original, with an image that is usually visually close, because singular values typically fall off very quickly.

![Image compression by truncated SVD](assets/ch117-image-compression.svg)

![Singular values of the 24×24 image](assets/ch117-singular-values.svg)

The picture shows a 24×24 image approximated by k = 1, 2, 4 terms; the bar chart shows how few singular values carry almost all of the "energy" (the sum of squares).

### Principal Component Analysis (PCA)
Given n data points in ℝᵈ, subtract the mean to get a centred data matrix X (n×d). The **covariance matrix** is C = XᵀX/(n − 1), symmetric and positive semi-definite. Its orthonormal eigenvectors (the right singular vectors of X) are the **principal axes**; the eigenvalues λᵢ = σᵢ²/(n − 1) are the variances along them. Projecting the data onto the first k principal axes keeps as much variance as any k-dimensional projection can (Eckart–Young again).

![Principal axes of a data cloud](assets/ch117-pca.svg)

### Example 117.15 — PCA by hand
Points (2, 1), (3, 3), (4, 3), (5, 5), (6, 5). Means (4, 3.4). Centred: (−2, −2.4), (−1, −0.4), (0, −0.4), (1, 1.6), (2, 1.6). Covariance (dividing by n − 1 = 4): C = [[2.5, 2.5], [2.5, 2.8]]. Eigenvalues: trace 5.3, det 7 − 6.25 = 0.75: λ² − 5.3λ + 0.75 = 0 ⇒ λ ≈ 5.1545 and 0.1455. First principal axis: (0.686, 0.728), nearly the diagonal direction. The first component carries 5.1545/5.3 ≈ **97.3%** of the total variance, so replacing each 2-D point by one number (its score along PC1: −3.12, −0.98, −0.29, 1.85, 2.54) loses almost nothing. ∎

### Other uses (just to see the reach)
Noise filtering (drop tiny σᵢ), recommender systems (low-rank matrix of user–movie ratings), latent semantic analysis of text, pseudo-inverses, computing the rank numerically, facial recognition ("eigenfaces"), and stable solutions to least-squares problems.

---

## Common Mistakes
1. **Treating u·v = 0 as "u or v is 0".** For vectors, two nonzero vectors can have zero dot product.
2. **Using the projection formula with a·a missing** (the denominator is a·a, not ‖a‖ unless a is a unit vector).
3. **Gram–Schmidt on non-orthogonal partial results**: always subtract the shadows on the *new orthogonal* vectors uᵢ, not on the original vᵢ.
4. **Normalising too early** and then using the wrong denominator. If you normalise at each step, uᵢ·uᵢ = 1 and the formula simplifies, but be consistent.
5. **Fitting the wrong variable.** Least squares minimises *vertical* gaps (errors in y); regression of y on x differs from regression of x on y.
6. **Using the normal equations with dependent columns**: AᵀA is then singular. Use QR or the pseudo-inverse.
7. **Mixing up orthogonal (QᵀQ = I) with orthogonal vectors**: an orthogonal matrix has orthonormal columns.
8. **Reading singular values as eigenvalues of A.** σᵢ = √(eigenvalues of AᵀA); they equal |eigenvalues| of A only for normal (e.g. symmetric) matrices.
9. **Extrapolating regression lines far beyond the data**, or assuming correlation means causation.

---

## Practice Sets

### Level A — Skills
1. For u = (2, −1, 3) and v = (1, 4, 2), find u·v, ‖u‖, ‖v‖ and the angle between them.
2. Find k so that (k, 2, −1) is perpendicular to (3, k, 4).
3. Project b = (2, 5) onto a = (3, 1); find the residual and check that it is perpendicular to a.
4. Find the distance from the point (1, 2, 3) to the line through the origin in the direction (1, 1, 1).
5. Show that {(1, 1, 0), (1, −1, 0), (0, 0, 2)} is orthogonal and write w = (3, 1, 4) in this basis.
6. Apply Gram–Schmidt to (1, 1) and (1, 2).
7. Write A = [[1, 1], [1, 2]] as QR (use Problem 6).
8. Solve the least-squares problem A = [[1, 1], [1, 2], [1, 3]], b = (1, 2, 2) via the normal equations, and give the fitted line and residual vector.
9. Show Q = (1/5)[[3, 4], [−4, 3]] is orthogonal; find det Q and the rotation angle.
10. For this Q verify ‖Qx‖ = ‖x‖ for x = (5, 10).
11. Find the singular values of [[1, 1], [1, 1]] and its rank.
12. Write A = [[1, 1], [1, 1], [0, 0]] in rank-one form σu vᵀ.

### Level B — Applications
13. Fit y = a + bx to the points (0, 1), (1, 3), (2, 4), (3, 4). Report the residuals.
14. Fit y = c₀ + c₁x + c₂x² to (−1, 1), (0, 0), (1, 1), (2, 5).
15. Using the fitted line ŷ = 1.05 + 0.99x from Example 117.8, predict y at x = 6, and compute R² from r ≈ 0.9946.
16. Project b = (2, 3, 5) onto the plane spanned by (1, 1, 0) and (1, −1, 2) and find the distance from b to that plane.
17. Verify that Q = (1/3)[[1, 2, 2], [2, 1, −2], [2, −2, 1]] is orthogonal and find det Q.
18. **Prove** that an orthogonal matrix Q preserves dot products and lengths, and that det Q = ±1.
19. **Prove** that nonzero pairwise-orthogonal vectors are linearly independent.
20. **Prove** the Cauchy–Schwarz inequality |u·v| ≤ ‖u‖‖v‖.
21. **Show that** if x̂ satisfies AᵀAx̂ = Aᵀb, then ‖b − Ax‖ ≥ ‖b − Ax̂‖ for every x. (Hint: Pythagoras.)
22. *(Compression)* A 1000×800 image is stored using its first k = 50 SVD terms. How many numbers are stored, and what fraction of the original is that?

### Level C — Challenge / HOTS
23. Compute the full SVD of A = [[3, 0], [4, 5]] and verify σ₁σ₂ = |det A|.
24. Find the best rank-1 approximation of A in Problem 23 and the size (Frobenius) of the error.
25. For the data (2, 1), (3, 3), (4, 3), (5, 5), (6, 5), find the covariance matrix, its eigenvalues, the first principal axis and the percentage of variance it explains.
26. **Prove** that if A has linearly independent columns then AᵀA is invertible.
27. For A = [[1, 1], [1, 1], [0, 0]] and b = (2, 2, 0), show that the equation Ax = b has infinitely many solutions. Find the one of minimum length, and relate it to the pseudo-inverse A⁺ = (1/4)[[1, 1, 0], [1, 1, 0]].
28. **Prove** ‖A‖_F² = σ₁² + ⋯ + σᵣ², and verify it for A = [[3, 0], [4, 5]].
29. For A = [[1, 0], [1, 1], [1, 2]], find the projection matrix P = A(AᵀA)⁻¹Aᵀ. Show that P² = P, Pᵀ = P and trace P = 2 (the dimension of Col A).
30. Compute the condition number σ₁/σ₂ of A = [[3, 0], [4, 5]] and of [[1, 1], [1, 1.0001]], and explain which system is more sensitive to errors in b.

---

## Chapter Summary
- **u·v = ‖u‖‖v‖cos θ**; u ⟂ v ⟺ u·v = 0. Cauchy–Schwarz |u·v| ≤ ‖u‖‖v‖ gives the triangle inequality. Inner products generalise to functions (∫fg).
- Orthogonal sets are independent; in an orthogonal basis the coordinates are (w·uᵢ)/(uᵢ·uᵢ).
- **proj_a b = (a·b/a·a)a**; the residual is perpendicular; projection onto a subspace = sum of projections onto an orthogonal basis.
- **Gram–Schmidt** produces orthogonal bases; recorded as **A = QR**.
- **Least squares:** minimise ‖b − Ax‖ ⇒ **AᵀAx̂ = Aᵀb**; lines, parabolas and regression are special cases; QR solves Rx̂ = Qᵀb.
- **Orthogonal matrices** (QᵀQ = I) preserve lengths and angles, with det ±1.
- **SVD: A = UΣVᵀ** exists for every matrix; σᵢ = √eig(AᵀA); A = Σσᵢuᵢvᵢᵀ; the truncated sum is the best low-rank approximation (Eckart–Young).
- Applications: image compression (k(m + n + 1) numbers), PCA (eigenvectors of the covariance matrix), conditioning and pseudo-inverses.

---

## Answer Key

**1.** u·v = 2 − 4 + 6 = 4; ‖u‖ = √14 ≈ 3.742; ‖v‖ = √21 ≈ 4.583; cos θ = 4/√294 ≈ 0.2333; θ ≈ 76.5°.

**2.** (k, 2, −1)·(3, k, 4) = 3k + 2k − 4 = 5k − 4 = 0 ⇒ **k = 4/5**.

**3.** a·b = 6 + 5 = 11, a·a = 10: proj = 1.1(3, 1) = (3.3, 1.1). Residual (2 − 3.3, 5 − 1.1) = (−1.3, 3.9); dot with a: −3.9 + 3.9 = 0 ✓.

**4.** proj = [(1 + 2 + 3)/3](1, 1, 1) = (2, 2, 2); residual (−1, 0, 1); distance **√2** ≈ 1.414.

**5.** Dot products: (1, 1, 0)·(1, −1, 0) = 0
   - (1, 1, 0)·(0, 0, 2) = 0
   - (1, −1, 0)·(0, 0, 2) = 0 ✓
   - Coefficients 4/2 = 2, 2/2 = 1, 8/4 = 2 ⇒ **w = 2u₁ + u₂ + 2u₃** (check: (3, 1, 4)).

**6.** e₁ = (1, 1)/√2. u₂ = (1, 2) − [(1 + 2)/2](1, 1) = (−1/2, 1/2); e₂ = (−1, 1)/√2.

**7.** Q = (1/√2)[[1, −1], [1, 1]], R = QᵀA = [[√2, 3/√2], [0, 1/√2]] (that is, [[1.414, 2.121], [0, 0.707]]). Check QR = A.

**8.** AᵀA = [[3, 6], [6, 14]], Aᵀb = (5, 11)
   - det = 42 − 36 = 6, inverse = (1/6)[[14, −6], [−6, 3]]
   - x̂ = (1/6)(70 − 66, −30 + 33) = (2/3, 1/2)
   - Line **ŷ = 2/3 + x/2**
   - Projection Ax̂ = (7/6, 5/3, 13/6)
   - Residual (−1/6, 1/3, −1/6)
   - Check orthogonal to (1, 1, 1): −1/6 + 1/3 − 1/6 = 0 ✓ and to (1, 2, 3): −1/6 + 2/3 − 1/2 = 0 ✓.

**9.** Columns (3, −4)/5 and (4, 3)/5: lengths 1, dot 12 − 12 = 0, so QᵀQ = I. det = (9 + 16)/25 = 1: rotation with cos θ = 3/5, sin θ = −4/5, **θ ≈ −53.13°** (clockwise).

**10.** Qx = (1/5)(15 + 40, −20 + 30) = (11, 2); ‖Qx‖² = 125 = 25 + 100 = ‖x‖² ✓.

**11.** AᵀA = [[2, 2], [2, 2]] has eigenvalues 4 and 0 ⇒ σ = **2, 0**; rank **1**.

**12.** AᵀA = [[2, 2], [2, 2]] ⇒ σ₁ = 2, v₁ = (1, 1)/√2, u₁ = Av₁/2 = (2, 2, 0)/(2√2) = (1, 1, 0)/√2. A = 2·u₁v₁ᵀ = 2·(1/2)[[1, 1], [1, 1], [0, 0]] ✓.

**13.** x̄ = 1.5, ȳ = 3: Sxx = 5, Sxy = (−1.5)(−2) + (−0.5)(0) + (0.5)(1) + (1.5)(1) = 5
   - b = 1, a = 1.5
   - **ŷ = 1.5 + x**, predictions 1.5, 2.5, 3.5, 4.5, residuals (−0.5, 0.5, 0.5, −0.5), squared sum 1.

**14.** See Example 117.10: **ŷ = −0.15 + 0.05x + 1.25x²** (check normal equations: 4(−0.15) + 2(0.05) + 6(1.25) = −0.6 + 0.1 + 7.5 = 7 ✓).

**15.** ŷ(6) = 1.05 + 5.94 = **6.99**; R² = r² ≈ 0.9892 (98.9% of the variation in y is explained by the line).

**16.** See Example 117.4: projection (4, 1, 3); distance **√12 = 2√3 ≈ 3.46**.

**17.** Columns have length 1 and are pairwise orthogonal, so QᵀQ = I. det Q = −1 (e.g. by cofactor expansion: (1/27)·det[[1, 2, 2], [2, 1, −2], [2, −2, 1]] = (1/27)(1·(1 − 4) − 2·(2 + 4) + 2·(−4 − 2)) = (−3 − 12 − 12)/27 = −1).

**18.** (Qx)·(Qy) = (Qx)ᵀ(Qy) = xᵀQᵀQy = xᵀy = x·y
   - With y = x this gives ‖Qx‖ = ‖x‖
   - Also 1 = det I = det(QᵀQ) = det(Qᵀ)det Q = (det Q)², so det Q = ±1. ∎

**19.** See Theorem 117.2 (dot the relation c₁u₁ + ⋯ + c_ku_k = 0 with uⱼ). ∎

**20.** See Theorem 117.1: 0 ≤ ‖u − tv‖² as a quadratic in t has non-positive discriminant. ∎

**21.** For any x, b − Ax = (b − Ax̂) + A(x̂ − x). The first term r is orthogonal to Col(A) (Aᵀr = 0) and the second lies in Col(A), so by Pythagoras ‖b − Ax‖² = ‖r‖² + ‖A(x̂ − x)‖² ≥ ‖r‖². ∎

**22.** k(m + n + 1) = 50·1801 = **90 050** numbers; 90 050/800 000 ≈ **11.3%**.

**23.** See Example 117.13: σ₁ = 3√5, σ₂ = √5; V = (1/√2)[[1, −1], [1, 1]]; U = (1/√10)[[1, −3], [3, 1]]. σ₁σ₂ = 15 = |det A| = |3·5 − 0·4| ✓.

**24.** A₁ = [[1.5, 1.5], [4.5, 4.5]]
   - Error matrix [[1.5, −1.5], [−0.5, 0.5]]
   - Frobenius error √5 ≈ 2.236 = σ₂
   - Relative error √5/√50 = 1/√10 ≈ 31.6% (and the first term captures 90% of the squared energy: 45/50).

**25.** Covariance [[2.5, 2.5], [2.5, 2.8]]
   - Eigenvalues **5.1545** and **0.1455**
   - First axis (0.686, 0.728) (angle ≈ 46.7° above the x-axis)
   - Explains 5.1545/5.3 ≈ **97.3%** of the variance.

**26.** Suppose AᵀAx = 0
   - Next: xᵀAᵀAx = ‖Ax‖² = 0, so Ax = 0
   - Independence of the columns forces x = 0
   - Therefore: AᵀA has trivial null space, hence is invertible. ∎

**27.** Ax = (x₁ + x₂)(1, 1, 0) = (2, 2, 0) whenever x₁ + x₂ = 2: infinitely many solutions (a line)
   - The shortest solution lies on this line closest to the origin, x = (1, 1) (length √2)
   - A⁺b = (1/4)[[1, 1, 0], [1, 1, 0]](2, 2, 0) = (1, 1) ✓.

**28.** ‖A‖_F² = trace(AᵀA) = trace(VΣᵀΣVᵀ) = trace(ΣᵀΣ) = Σσᵢ² (trace is invariant under cyclic permutation and V is orthogonal). For A = [[3, 0], [4, 5]]: 9 + 0 + 16 + 25 = 50 = 45 + 5 ✓. ∎

**29.** AᵀA = [[3, 3], [3, 5]] with inverse (1/6)[[5, −3], [−3, 3]]
   - P = [[5/6, 1/3, −1/6], [1/3, 1/3, 1/3], [−1/6, 1/3, 5/6]]
   - Pᵀ = P is visible
   - P² = P follows from A(AᵀA)⁻¹AᵀA(AᵀA)⁻¹Aᵀ = A(AᵀA)⁻¹Aᵀ
   - Trace = 5/6 + 1/3 + 5/6 = 2 ✓
   - (Check Pb for b = (6, 0, 0): (5, 2, −1) ✓, matching Example 117.7.)

**30.** For [[3, 0], [4, 5]]: κ = 3√5/√5 = **3** (very well-conditioned)
   - For [[1, 1], [1, 1.0001]]: κ ≈ 2.00005/0.00005 ≈ **40 002**
   - The second system is far more sensitive: a relative error of 10⁻⁶ in b can be amplified by up to a factor of about 4·10⁴ in the solution.
