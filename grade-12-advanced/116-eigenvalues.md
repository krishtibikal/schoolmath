# Chapter 116 — Eigenvalues and Eigenvectors
*Grade 12+ Advanced · Linear Algebra*

## Learning Goals
By the end of this chapter you will be able to:
- Explain what an eigenvector and an eigenvalue are, geometrically and algebraically.
- Form the characteristic polynomial det(A − λI), find eigenvalues, and compute eigenspaces.
- Use the facts: sum of eigenvalues = trace, product = determinant, triangular matrices show their eigenvalues on the diagonal.
- Prove that eigenvectors belonging to distinct eigenvalues are linearly independent.
- Decide when a matrix is diagonalizable, and write A = PDP⁻¹ with P and D explicit.
- Compute Aⁿ quickly, and recognise the Cayley–Hamilton theorem as a computational tool.
- Model and solve problems with Markov chains (steady states), linear recurrences (Fibonacci and Binet's formula) and systems of linear differential equations x′ = Ax.
- State the spectral theorem for real symmetric matrices, and use it to put a quadratic form or a conic in principal-axis form.

## Vocabulary
**eigenvalue (characteristic value)**, **eigenvector (characteristic vector)**, **eigenspace**, **characteristic polynomial / equation**, **algebraic multiplicity**, **geometric multiplicity**, **similar matrices**, **diagonalizable**, **defective matrix**, **trace**, **Markov (stochastic) matrix**, **steady state (stationary distribution)**, **dominant eigenvalue**, **phase portrait**, **orthogonal diagonalization**, **spectral theorem**, **quadratic form**, **principal axes**

---

## 116.1 The Big Idea: Directions That Survive

A 2×2 matrix A acts on the plane: it moves every vector v to a new vector Av. For *most* vectors, the output points in a different direction from the input. But for a few special directions, the matrix does nothing except stretch or shrink (or flip).

> **Definition.** A nonzero vector v is an **eigenvector** of the square matrix A if
> **Av = λv** for some scalar λ. The scalar λ is the corresponding **eigenvalue**.

("Eigen" is German for "own" or "characteristic": these are the matrix's *own* directions.)

For A = [[3, 1], [0, 2]] we can check by hand:
- A(1, 0) = (3, 0) = 3·(1, 0), so (1, 0) is an eigenvector with eigenvalue 3.
- A(1, −1) = (3 − 1, 0 − 2) = (2, −2) = 2·(1, −1), so (1, −1) is an eigenvector with eigenvalue 2.
- A(0, 1) = (1, 2), which is *not* a multiple of (0, 1): (0, 1) is not an eigenvector.

![Eigenvectors keep their direction](assets/ch116-eigen-idea.svg)

Why care? Because if you can describe a vector as a combination of eigenvectors, then applying A (even 100 times) is trivial: each eigenvector part just gets multiplied by λ (or λ¹⁰⁰). Almost every application in this chapter is that one trick.

**Remarks.**
- The zero vector is never called an eigenvector (A·0 = λ·0 for every λ, so it carries no information), but λ = 0 *is* allowed as an eigenvalue.
- If v is an eigenvector, so is every nonzero multiple cv: A(cv) = cAv = λ(cv).
- Eigenvalues can be negative (the direction flips), zero (the direction is collapsed), or even complex (no real direction survives; see Example 116.3).

---

## 116.2 Finding Eigenvalues: The Characteristic Polynomial

Av = λv is the same as Av − λv = 0, that is
**(A − λI)v = 0.**
We want a *nonzero* solution v. A homogeneous system has a nonzero solution exactly when its coefficient matrix is singular, i.e. when its determinant is zero (Chapter 92). Therefore:

> **λ is an eigenvalue of A ⟺ det(A − λI) = 0.**

The expression p(λ) = det(A − λI) is a polynomial of degree n in λ, called the **characteristic polynomial** of A; the equation p(λ) = 0 is the **characteristic equation**.

**Recipe.**
1. Write A − λI (subtract λ from each diagonal entry).
2. Compute det(A − λI) and set it equal to 0; solve for λ.
3. For each eigenvalue λ, solve (A − λI)v = 0. The solution set (all vectors v, including 0) is the **eigenspace** E_λ.

**2×2 shortcut.** For a 2×2 matrix,
p(λ) = λ² − (trace A)λ + det A, where trace A = a + d.

![Characteristic polynomial of [[2,1],[1,2]]](assets/ch116-char-poly.svg)

### Example 116.1 — A full computation
Find the eigenvalues and eigenvectors of A = [[4, 1], [2, 3]].

**Solution.** trace = 7, det = 12 − 2 = 10, so p(λ) = λ² − 7λ + 10 = (λ − 2)(λ − 5). Eigenvalues: λ = 2 and λ = 5.

*λ = 2:* A − 2I = [[2, 1], [2, 1]]. Both rows say 2x + y = 0, so y = −2x. Eigenvectors: x(1, −2). Check: A(1, −2) = (4 − 2, 2 − 6) = (2, −4) = 2(1, −2). ✓

*λ = 5:* A − 5I = [[−1, 1], [2, −2]]. Both rows say x = y. Eigenvectors: x(1, 1). Check: A(1, 1) = (5, 5). ✓

So E₂ = span{(1, −2)} and E₅ = span{(1, 1)}: two lines through the origin. ∎

### Example 116.2 — Triangular matrices wear their eigenvalues on the diagonal
Find the eigenvalues of A = [[1, 2, 3], [0, 4, 5], [0, 0, 6]] and one eigenvector for each.

**Solution.** A − λI is still upper triangular, so det(A − λI) = (1 − λ)(4 − λ)(6 − λ). Eigenvalues: 1, 4, 6 (the diagonal entries).
- λ = 1: (A − I)v = 0 gives v = (1, 0, 0).
- λ = 4: A − 4I = [[−3, 2, 3], [0, 0, 5], [0, 0, 2]] ⇒ z = 0 and −3x + 2y = 0, so v = (2, 3, 0).
- λ = 6: A − 6I = [[−5, 2, 3], [0, −2, 5], [0, 0, 0]] ⇒ y = 5z/2, then −5x + 5z + 3z = 0 ⇒ x = 8z/5. Taking z = 10: v = (16, 25, 10). ∎

### Example 116.3 — A rotation has no real eigenvector
A = [[0, −1], [1, 0]] rotates the plane 90° counter-clockwise. Then p(λ) = λ² + 1, with roots λ = ±i. No real vector keeps its direction after a 90° turn, so the eigenvalues are not real. Over the complex numbers (Chapter 96): for λ = i, solve (A − iI)v = 0: −ix − y = 0 ⇒ y = −ix, so v = (1, −i). Check: A(1, −i) = (i, 1) = i(1, −i). ✓ The eigenvalues come as a conjugate pair i, −i. ∎

### Three useful facts (with proofs)
**Fact 1 (trace and determinant).** For an n×n matrix with eigenvalues λ₁, …, λₙ (counted with multiplicity, over ℂ):
Σλᵢ = trace A and Πλᵢ = det A.
*Proof for 2×2.* p(λ) = λ² − (a + d)λ + (ad − bc) = (λ − λ₁)(λ − λ₂) = λ² − (λ₁ + λ₂)λ + λ₁λ₂. Compare coefficients. The general case follows by comparing the λⁿ⁻¹ coefficient and p(0) = det A. ∎

*Quick check:* Example 116.1: 2 + 5 = 7 = 4 + 3 ✓ and 2·5 = 10 = det A ✓.
A consequence: **A is invertible ⟺ 0 is not an eigenvalue.**

**Fact 2 (functions of a matrix).** If Av = λv then
- A²v = λ²v, and in general Aᵏv = λᵏv;
- (A + cI)v = (λ + c)v;
- if A is invertible, A⁻¹v = λ⁻¹v (proof: v = A⁻¹(Av) = λA⁻¹v, and λ ≠ 0 by the box above);
- Aᵀ has the same eigenvalues as A (same characteristic polynomial, since det(Aᵀ − λI) = det((A − λI)ᵀ) = det(A − λI)); the *eigenvectors* may differ.

**Fact 3 (Cayley–Hamilton).** Every square matrix satisfies its own characteristic equation: p(A) = O.
For 2×2: A² − (trace A)A + (det A)I = O. *(Proof sketch: for a diagonalizable matrix this is obvious, because p(λᵢ) = 0 for each eigenvalue; the general case follows by a limiting argument or by the adjugate identity (A − λI)·adj(A − λI) = p(λ)I.)*

### Example 116.4 — Cayley–Hamilton to find an inverse and a power
For A = [[4, 1], [2, 3]]: A² − 7A + 10I = O (check: A² = [[18, 7], [14, 11]]; 7A = [[28, 7], [14, 21]]; A² − 7A + 10I = [[0, 0], [0, 0]] ✓).
- Inverse: 10I = 7A − A² = A(7I − A), so A⁻¹ = (7I − A)/10 = (1/10)[[3, −1], [−2, 4]].
- Power: A² = 7A − 10I, so A³ = 7A² − 10A = 7(7A − 10I) − 10A = 39A − 70I. ∎

(This is the same inverse-by-characteristic-equation idea that often appears in matrix problems: "if A² − 5A + 7I = O, find A⁻¹".)

---

## 116.3 Eigenspaces and Multiplicity

For an eigenvalue λ, define
- **algebraic multiplicity** = how many times (λ − λ₀) divides the characteristic polynomial;
- **geometric multiplicity** = dim E_λ = the number of independent eigenvectors for λ (the dimension of the null space of A − λI).

Always: 1 ≤ geometric ≤ algebraic.

### Example 116.5 — A defective matrix
A = [[1, 1], [0, 1]] has p(λ) = (1 − λ)², so λ = 1 has algebraic multiplicity 2. But A − I = [[0, 1], [0, 0]] forces y = 0, so E₁ = span{(1, 0)}: geometric multiplicity 1. This shear has only *one* eigen-direction. Such a matrix is called **defective**.

Contrast: the 3×3 matrix B = [[2, 0, 0], [1, 2, 0], [0, 0, 3]] has eigenvalue 2 with algebraic multiplicity 2 and geometric multiplicity 1 (B − 2I has rank 2, so its null space is 1-dimensional: v = (0, 1, 0)), so it is also defective. The identity matrix I, by contrast, has eigenvalue 1 with algebraic and geometric multiplicity both n.

### Theorem 116.1 — Distinct eigenvalues give independent eigenvectors
*If v₁, …, v_k are eigenvectors of A for **distinct** eigenvalues λ₁, …, λ_k, then v₁, …, v_k are linearly independent.*

*Idea first:* eigenvectors for different eigenvalues point in genuinely different directions; if one were a combination of the others, applying A would stretch the pieces by different amounts and contradict the combination.

*Proof (by induction on k).* For k = 1 it is clear (v₁ ≠ 0). Suppose v₁, …, v_{k−1} are independent and
c₁v₁ + ⋯ + c_kv_k = 0.  (★)
Apply A: c₁λ₁v₁ + ⋯ + c_kλ_kv_k = 0. Subtract λ_k times (★):
c₁(λ₁ − λ_k)v₁ + ⋯ + c_{k−1}(λ_{k−1} − λ_k)v_{k−1} = 0.
By independence of v₁, …, v_{k−1}, every cᵢ(λᵢ − λ_k) = 0, and since λᵢ ≠ λ_k, cᵢ = 0 for i < k. Then (★) gives c_kv_k = 0, so c_k = 0. ∎

**Corollary.** If an n×n matrix has n distinct eigenvalues, it has n independent eigenvectors, and so it is diagonalizable (next section).

---

## 116.4 Diagonalization

Suppose A has n independent eigenvectors v₁, …, vₙ with eigenvalues λ₁, …, λₙ. Put them as the columns of P and the eigenvalues on the diagonal of D:

P = [v₁ v₂ ⋯ vₙ], D = diag(λ₁, …, λₙ).

Then AP = [Av₁ ⋯ Avₙ] = [λ₁v₁ ⋯ λₙvₙ] = PD. Since the columns of P are independent, P is invertible, and

> **A = PDP⁻¹** (equivalently P⁻¹AP = D).

We say A is **diagonalizable**, and A is **similar** to D. Geometrically (figure below), P changes to the "eigen-grid", D stretches the axes of that grid, and P⁻¹ changes back.

![Eigenbasis](assets/ch116-eigenbasis.svg)

> **Criterion.** An n×n matrix is diagonalizable ⟺ it has n linearly independent eigenvectors ⟺ for every eigenvalue, the geometric multiplicity equals the algebraic multiplicity. (Sufficient: n distinct eigenvalues.)

So the shear in Example 116.5 is *not* diagonalizable. A rotation is not diagonalizable over the reals, but is over ℂ.

### Example 116.6 — Diagonalize and take powers
Diagonalize A = [[5, 4], [1, 2]] and find Aⁿ.

**Solution.** trace = 7, det = 6, so p(λ) = λ² − 7λ + 6 = (λ − 1)(λ − 6).
- λ = 1: A − I = [[4, 4], [1, 1]] ⇒ x + y = 0 ⇒ v₁ = (−1, 1).
- λ = 6: A − 6I = [[−1, 4], [1, −4]] ⇒ x = 4y ⇒ v₂ = (4, 1).

P = [[−1, 4], [1, 1]], D = [[1, 0], [0, 6]], P⁻¹ = (1/5)[[−1, 4], [1, 1]] (det P = −5).
Check: PDP⁻¹ = A (multiply out).

**Powers:** Aⁿ = PDⁿP⁻¹ because the inner P⁻¹P pairs cancel:
(PDP⁻¹)(PDP⁻¹)⋯(PDP⁻¹) = PDⁿP⁻¹. And Dⁿ = diag(1ⁿ, 6ⁿ) is trivial. So

Aⁿ = (1/5)[[4·6ⁿ + 1, 4·6ⁿ − 4], [6ⁿ − 1, 6ⁿ + 4]].

Check n = 2: (1/5)[[145, 140], [35, 40]] = [[29, 28], [7, 8]] = A·A ✓. Check n = 0: I ✓. n = 5 gives [[6221, 6220], [1555, 1556]]. ∎

### Example 116.7 — A matrix that is *not* diagonalizable, and why it matters
Try to diagonalize J = [[1, 1], [0, 1]]: there is only one independent eigenvector, so no P exists. Yet Jⁿ = [[1, n], [0, 1]] still has a pattern (the "n" in the corner), which is why defective matrices produce terms like n·λⁿ and t·e^{λt} in recurrences and differential equations (Example 116.12 and Problem 17).

### Building a matrix from its eigen-data
If you want a matrix with eigenvalues 2 and −1 along (1, 1) and (1, −2), set P = [[1, 1], [1, −2]], D = diag(2, −1), and A = PDP⁻¹ = [[1, 1], [2, 0]]. (Check: A(1, 1) = (2, 2) ✓; A(1, −2) = (−1, 2) = −(1, −2) ✓.)

![Powers of a matrix turn vectors toward the dominant eigenvector](assets/ch116-power-iteration.svg)

### Power iteration (why the biggest eigenvalue wins)
Write x = c₁v₁ + c₂v₂ with |λ₁| > |λ₂|. Then Aⁿx = c₁λ₁ⁿv₁ + c₂λ₂ⁿv₂ = λ₁ⁿ[c₁v₁ + c₂(λ₂/λ₁)ⁿv₂]. Since |λ₂/λ₁| < 1, the second term dies and Aⁿx points more and more along v₁ (the figure above uses A = [[2, 1], [1, 2]], eigenvalues 3 and 1, dominant eigenvector (1, 1)). Repeated multiplication and re-scaling to find the dominant eigenvector is called **power iteration**; it is the heart of web-search ranking algorithms.

---

## 116.5 Markov Chains

A **Markov chain** has states and fixed probabilities of moving between them each step. Let xₙ be the probability vector (entries ≥ 0, sum 1) after n steps. Then xₙ₊₁ = Pxₙ, where column j of the **stochastic matrix** P lists the probabilities of going *from* state j. Every column of P sums to 1.

![Weather chain](assets/ch116-markov-graph.svg)

### Example 116.8 — Weather
If today is Sunny, tomorrow is Sunny with probability 0.8 and Rainy with 0.2. If today is Rainy, tomorrow is Sunny with probability 0.4 and Rainy with 0.6. With states ordered (Sunny, Rainy):

P = [[0.8, 0.4], [0.2, 0.6]].

(a) Start rainy: x₀ = (0, 1). Then x₁ = (0.4, 0.6), x₂ = (0.56, 0.44), x₃ = (0.624, 0.376), x₄ = (0.6496, 0.3504).

(b) *Long-run behaviour.* trace = 1.4, det = 0.48 − 0.08 = 0.4, so p(λ) = λ² − 1.4λ + 0.4 = (λ − 1)(λ − 0.4). Eigenvalues 1 and 0.4.
- λ = 1: (P − I)v = 0: −0.2x + 0.4y = 0 ⇒ x = 2y ⇒ v₁ = (2, 1).
- λ = 0.4: 0.4x + 0.4y = 0 ⇒ v₂ = (1, −1).

Write x₀ = (0, 1) = (1/3)(2, 1) − (2/3)(1, −1); check: (2/3 − 2/3, 1/3 + 2/3) = (0, 1) ✓. So

xₙ = (1/3)(2, 1) − (2/3)(0.4)ⁿ(1, −1) → (2/3, 1/3).

The first coordinate is P(Sunny after n days) = (2/3)(1 − 0.4ⁿ), which matches x₁ = 0.4, x₂ = 0.56, … ✓. In the long run it rains 1/3 of the days *whatever the starting weather*.

![Convergence to the steady state](assets/ch116-markov-converge.svg)

(c) *Steady state directly.* A steady state s satisfies Ps = s, i.e. s is an eigenvector for λ = 1 whose entries sum to 1: s = (2, 1)/3. ∎

### Why λ = 1 always exists
**Theorem 116.2.** Every stochastic matrix (columns sum to 1) has eigenvalue 1, and no eigenvalue exceeds 1 in absolute value.
*Proof of existence.* Let **1** = (1, …, 1)ᵀ. Column sums equal 1 means **1**ᵀP = **1**ᵀ, i.e. Pᵀ**1** = **1**. So 1 is an eigenvalue of Pᵀ, hence of P (same characteristic polynomial). ∎
If, in addition, all entries of some power Pᵏ are positive (a "regular" chain), then the eigenvalue 1 is simple, all other eigenvalues have |λ| < 1, and xₙ converges to the unique steady-state vector from every starting distribution. This is the Perron–Frobenius theorem (stated, not proved here).

### Example 116.9 — Three states: market share
Customers switch between brands A, B, C each month (columns = "from"):
P = [[0.8, 0.2, 0.3], [0.1, 0.7, 0.3], [0.1, 0.1, 0.4]].
Solve (P − I)s = 0 with s₁ + s₂ + s₃ = 1. Row operations (or solving the system) give s = (15/28, 9/28, 4/28) ≈ (0.536, 0.321, 0.143). So in the long run brand A holds 53.6% of the market, B 32.1%, C 14.3%. (Check, first row: 0.8·15/28 + 0.2·9/28 + 0.3·4/28 = (12 + 1.8 + 1.2)/28 = 15/28 ✓.) ∎

---

## 116.6 Linear Recurrences and Fibonacci

A second-order recurrence aₙ₊₂ = p·aₙ₊₁ + q·aₙ becomes a first-order matrix equation by tracking pairs: with vₙ = (aₙ₊₁, aₙ)ᵀ,

vₙ₊₁ = [[p, q], [1, 0]] vₙ.

So vₙ = Mⁿv₀, and diagonalizing M gives a closed formula. The characteristic equation of M is λ² − pλ − q = 0, the same "characteristic equation" you may have seen in recurrence-solving.

### Example 116.10 — Fibonacci and Binet's formula
Fₙ₊₂ = Fₙ₊₁ + Fₙ, F₀ = 0, F₁ = 1. Here M = [[1, 1], [1, 0]] with
[[Fₙ₊₁], [Fₙ]] = Mⁿ[[1], [0]], and in fact Mⁿ = [[Fₙ₊₁, Fₙ], [Fₙ, Fₙ₋₁]] (induction: multiply by M once more). For example M¹⁰ = [[89, 55], [55, 34]], so F₁₀ = 55 ✓.

*Eigenvalues:* λ² − λ − 1 = 0 ⇒ λ = φ = (1 + √5)/2 ≈ 1.618 and ψ = (1 − √5)/2 ≈ −0.618 (φψ = −1, φ + ψ = 1).
*Eigenvectors:* for λ, (A − λI)v = 0 gives v = (λ, 1).
Write the start vector (1, 0) = (1/√5)[(φ, 1) − (ψ, 1)] (since φ − ψ = √5). Then

(Fₙ₊₁, Fₙ) = (1/√5)[φⁿ(φ, 1) − ψⁿ(ψ, 1)], and reading the second coordinate:

> **Fₙ = (φⁿ − ψⁿ)/√5** (Binet's formula).

Check n = 10: φ¹⁰ ≈ 122.9919, ψ¹⁰ ≈ 0.00813; difference 122.9837/2.2360 ≈ 55.0 ✓.

Because |ψ| < 1, ψⁿ → 0, so Fₙ ≈ φⁿ/√5 (rounded to the nearest integer for every n ≥ 0), and Fₙ₊₁/Fₙ → φ.

![Fibonacci ratios](assets/ch116-fibonacci-ratio.svg)

### Example 116.11 — Any second-order recurrence
Solve aₙ₊₂ = 5aₙ₊₁ − 6aₙ, a₀ = 1, a₁ = 4.
Characteristic equation λ² − 5λ + 6 = 0 ⇒ λ = 2, 3. So aₙ = A·2ⁿ + B·3ⁿ. From a₀ = A + B = 1 and a₁ = 2A + 3B = 4: B = 2, A = −1. Therefore **aₙ = 2·3ⁿ − 2ⁿ**. Check: a₂ = 5·4 − 6·1 = 14, and 2·9 − 4 = 14 ✓. ∎

### Example 116.12 — Repeated root (defective case)
aₙ₊₂ = 4aₙ₊₁ − 4aₙ, a₀ = 1, a₁ = 3. Characteristic equation (λ − 2)² = 0: repeated root 2, and the companion matrix is defective. The general solution is aₙ = (A + Bn)2ⁿ. From a₀ = A = 1 and a₁ = 2(1 + B) = 3, B = 1/2. So aₙ = (1 + n/2)2ⁿ = (n + 2)2ⁿ⁻¹. Check: a₂ = 4·3 − 4·1 = 8; (4)(2) = 8 ✓. ∎

---

## 116.7 Systems of Linear Differential Equations

In Chapter 104 you solved y′ = ky, whose solution is y = y₀eᵏᵗ. For a system x′ = Ax (x a vector of functions) the same idea works with eigenvectors: if Av = λv, then
**x(t) = e^{λt}v** is a solution, because x′ = λe^{λt}v = A(e^{λt}v).
By linearity, if A has independent eigenvectors v₁, …, vₙ,

> **x(t) = c₁e^{λ₁t}v₁ + ⋯ + cₙe^{λₙt}vₙ,** with c fixed by x(0) = Σcᵢvᵢ.

(Equivalently x(t) = Pe^{Dt}P⁻¹x(0), with e^{Dt} = diag(e^{λ₁t}, …).)

### Example 116.13 — Two coupled tanks
Salt amounts x₁, x₂ (kg) in two connected tanks obey x₁′ = −2x₁ + x₂, x₂′ = x₁ − 2x₂, with x(0) = (10, 0). Here A = [[−2, 1], [1, −2]], trace −4, det 3: p(λ) = λ² + 4λ + 3 = (λ + 1)(λ + 3).
- λ = −1: (A + I) = [[−1, 1], [1, −1]] ⇒ v₁ = (1, 1).
- λ = −3: (A + 3I) = [[1, 1], [1, 1]] ⇒ v₂ = (1, −1).

(10, 0) = 5(1, 1) + 5(1, −1), so c₁ = c₂ = 5 and

x(t) = 5e^{−t}(1, 1) + 5e^{−3t}(1, −1), i.e. x₁ = 5e^{−t} + 5e^{−3t}, x₂ = 5e^{−t} − 5e^{−3t}.

Check: x(0) = (10, 0) ✓; x₁′(0) = −5 − 15 = −20 and −2(10) + 0 = −20 ✓. As t → ∞ both tanks drain to 0, and the slowly decaying mode e^{−t}(1, 1) (equal concentrations) dominates. ∎

### Example 116.14 — A non-symmetric system
x′ = [[4, 1], [2, 3]]x, x(0) = (1, 0). Eigenpairs from Example 116.1: 2 ↔ (1, −2), 5 ↔ (1, 1). Solve (1, 0) = c₁(1, −2) + c₂(1, 1): c₁ + c₂ = 1, −2c₁ + c₂ = 0 ⇒ c₂ = 2c₁ ⇒ c₁ = 1/3, c₂ = 2/3. Hence

x(t) = (1/3)e^{2t}(1, −2) + (2/3)e^{5t}(1, 1). ∎

### Example 116.15 — A second-order equation as a system
y″ − 5y′ + 6y = 0, y(0) = 1, y′(0) = 0. Let x = (y, y′); then x′ = [[0, 1], [−6, 5]]x with characteristic equation λ² − 5λ + 6 = 0 (λ = 2, 3). So y = c₁e^{2t} + c₂e^{3t}: c₁ + c₂ = 1, 2c₁ + 3c₂ = 0 ⇒ c₂ = −2, c₁ = 3. **y = 3e^{2t} − 2e^{3t}.** ∎

### Complex eigenvalues = oscillation
If λ = α ± iβ, then e^{λt} = e^{αt}(cos βt + i sin βt): spirals when α ≠ 0, pure rotation (a centre) when α = 0. For x′ = [[0, 1], [−1, 0]]x, p(λ) = λ² + 1, λ = ±i, and x(0) = (1, 0) gives x(t) = (cos t, −sin t): the harmonic oscillator.

### Phase portraits and stability
The signs of the real parts of the eigenvalues decide the long-term behaviour of x′ = Ax:
- all Re λ < 0: every solution → 0 (a **stable** sink or spiral sink);
- some Re λ > 0: some solutions blow up (**unstable**); with mixed signs the origin is a **saddle**;
- the dashed lines in the picture are the eigen-directions: solutions starting on them stay on them.

![Phase portraits](assets/ch116-ode-phase.svg)

For *discrete* systems xₙ₊₁ = Axₙ the criterion changes from "Re λ < 0" to "|λ| < 1".

---

## 116.8 Symmetric Matrices and the Spectral Theorem

A real matrix is **symmetric** if Aᵀ = A (Chapter 91). Symmetric matrices appear everywhere: covariance matrices, stiffness matrices in engineering, the Hessian of a function, quadratic forms. They are also the best-behaved matrices of all.

> **Spectral Theorem (real symmetric case).** If A is a real symmetric n×n matrix, then
> 1. all eigenvalues of A are real;
> 2. eigenvectors for different eigenvalues are orthogonal;
> 3. A is diagonalizable by an **orthogonal** matrix: there exist an orthogonal Q (QᵀQ = I, columns = orthonormal eigenvectors) and a real diagonal D with **A = QDQᵀ**.

(Orthogonal matrices are studied fully in Chapter 117; here we only need that Q⁻¹ = Qᵀ, so no inverse has to be computed.)

**Proof of (2).** Suppose Av = λv and Aw = μw with λ ≠ μ. Then
λ(v·w) = (Av)·w = (Av)ᵀw = vᵀAᵀw = vᵀAw = v·(Aw) = μ(v·w).
So (λ − μ)(v·w) = 0, and since λ ≠ μ, v·w = 0. ∎

**Proof of (1), for 2×2.** A = [[a, b], [b, d]], p(λ) = λ² − (a + d)λ + ad − b². The discriminant is (a + d)² − 4(ad − b²) = (a − d)² + 4b² ≥ 0, so both roots are real. ∎ (The n×n proof uses complex conjugation: if Av = λv with v ∈ ℂⁿ, then λ‖v‖² = v̄ᵀAv, which equals its own conjugate, so λ is real.) Part (3) for repeated eigenvalues needs more work and is stated without proof.

![Symmetric matrices send the circle to an ellipse whose axes are eigenvectors](assets/ch116-spectral-ellipse.svg)

### Example 116.16 — Orthogonal diagonalization of a 3×3
A = [[2, −1, 0], [−1, 2, −1], [0, −1, 2]].
Characteristic polynomial: det(A − λI) = (2 − λ)[(2 − λ)² − 1] − (2 − λ) = (2 − λ)[(2 − λ)² − 2], so λ = 2, 2 ± √2.
Unit eigenvectors:
- λ = 2: (−1, 0, 1)/√2.
- λ = 2 − √2: (1, √2, 1)/2.
- λ = 2 + √2: (1, −√2, 1)/2.
They are pairwise orthogonal: e.g. (−1, 0, 1)·(1, √2, 1) = 0, (1, √2, 1)·(1, −√2, 1) = 1 − 2 + 1 = 0 ✓. So A = QDQᵀ with Q the matrix of these columns and D = diag(2, 2 − √2, 2 + √2). Check: trace = 6 = 2 + (2 − √2) + (2 + √2) ✓. ∎

### Example 116.17 — Principal axes of a conic
Identify the curve 5x² + 4xy + 2y² = 6.

**Solution.** Write the left side as a quadratic form xᵀAx with the symmetric matrix A = [[5, 2], [2, 2]] (the cross-term 4xy splits as 2xy + 2yx). trace 7, det 6, so λ = 1 and 6.
- λ = 6: (A − 6I) = [[−1, 2], [2, −4]] ⇒ v = (2, 1)/√5.
- λ = 1: (A − I) = [[4, 2], [2, 1]] ⇒ v = (1, −2)/√5.

These are perpendicular. In new coordinates (X, Y) along these unit vectors, the form has no cross term (it is a rotation of axes):
**X² + 6Y² = 6**, i.e. X²/6 + Y² = 1.
That's an ellipse with semi-axes √6 (along (1, −2)) and 1 (along (2, 1)), tilted. [If the form were λ₁X² + λ₂Y² with a negative eigenvalue, the curve would be a hyperbola.] ∎

### Quadratic forms and optimisation (preview)
For a unit vector x, the quadratic form xᵀAx lies between the smallest and largest eigenvalue of a symmetric A, and equals the largest exactly at the top eigenvector. This **Rayleigh quotient** fact is why the top eigenvectors give "directions of greatest variation" in Chapter 117 (PCA), and why a function's second-derivative (Hessian) eigenvalues classify critical points (all positive = minimum).

---

## Common Mistakes
1. **Using an eigenvector of the zero vector.** v = 0 is never an eigenvector; check that your solution is nonzero.
2. **Row-reducing A instead of A − λI.** Row operations change eigenvalues; the eigenvalue condition is det(A − λI) = 0, not det of a reduced A.
3. **Forgetting to subtract λ only on the diagonal.** A − λI changes the diagonal entries only.
4. **Assuming every matrix is diagonalizable.** Repeated eigenvalues can be defective (Example 116.5). Check geometric multiplicity.
5. **Putting P's columns and D's entries in different orders.** The k-th column of P must be the eigenvector for the k-th diagonal entry of D.
6. **Thinking eigenvalues of A + B are sums of eigenvalues of A and B** (or that those of AB are products). These fail unless the matrices share eigenvectors.
7. **Markov matrices with rows instead of columns summing to 1.** Be consistent: with xₙ₊₁ = Pxₙ, *columns* sum to 1.
8. **Not normalising a steady state** (entries must sum to 1).
9. **Forgetting complex eigenvalues** in 2×2 real systems with negative discriminant.

---

## Practice Sets

### Level A — Skills
1. Find the eigenvalues and an eigenvector for each eigenvalue of A = [[6, −1], [2, 3]].
2. Find the eigenvalues and eigenvectors of A = [[0, 1], [1, 0]] and describe the geometric action of A.
3. Write down (without calculation) the eigenvalues of [[3, 0, 0], [5, −1, 0], [2, 7, 4]]. What is its determinant and trace?
4. Find the characteristic polynomial and eigenvalues of A = [[1, 2], [3, 4]].
5. For what value of a is 2 an eigenvalue of [[a, 1], [2, 3]]?
6. If A = [[4, 1], [2, 3]] (eigenvalues 2, 5), state the eigenvalues of A², A⁻¹ and A + 3I.
7. Is [[1, 1], [0, 1]] diagonalizable? Justify using multiplicities.
8. Diagonalize A = [[1, 3], [2, 2]]: give P, D and P⁻¹.
9. For the matrix of Problem 8, compute A⁵ using PD⁵P⁻¹ and verify by direct multiplication of A·A·A·A·A (or by a calculator).
10. A 2×2 matrix has trace 7 and determinant 10. Find its eigenvalues.
11. Find the steady state of the Markov matrix P = [[0.9, 0.5], [0.1, 0.5]].
12. Solve aₙ₊₂ = aₙ₊₁ + 2aₙ, a₀ = 0, a₁ = 1, and give a₆.

### Level B — Applications
13. *(Population)* A species has juveniles J and adults A, with Jₙ₊₁ = 3Aₙ and Aₙ₊₁ = 0.5Jₙ + 0.5Aₙ. (a) Write the matrix. (b) Find its eigenvalues. (c) What is the long-run growth factor per period and the long-run ratio J : A?
14. *(Market share)* Three brands have monthly switching matrix P = [[0.8, 0.2, 0.3], [0.1, 0.7, 0.3], [0.1, 0.1, 0.4]] (columns = from). Verify that the steady state is (15, 9, 4)/28 by showing Ps = s.
15. *(Tanks)* Solve x′ = [[−2, 1], [1, −2]]x with x(0) = (10, 0) and verify that x₁(t) + x₂(t) = 10e^{−t}.
16. Convert y″ − 5y′ + 6y = 0, y(0) = 1, y′(0) = 0 to a system and solve it using eigenvalues.
17. Solve aₙ₊₂ = 4aₙ₊₁ − 4aₙ, a₀ = 1, a₁ = 3 and verify a₃ numerically.
18. **Prove** that A and Aᵀ have the same eigenvalues.
19. **Prove** that if A is invertible and Av = λv, then λ ≠ 0 and A⁻¹v = (1/λ)v.
20. **Show that** if A² = O (nilpotent), every eigenvalue of A is 0.
21. Verify the Cayley–Hamilton theorem for A = [[1, 2], [3, 4]] and use it to find A⁻¹.
22. **Prove** that for a 2×2 matrix the sum of the eigenvalues is the trace and the product is the determinant.

### Level C — Challenge / HOTS
23. Orthogonally diagonalize S = [[2, −1, 0], [−1, 2, −1], [0, −1, 2]]: state Q and D and verify one eigenvector.
24. Identify the conic 5x² + 4xy + 2y² = 6, give its semi-axes and the directions of its axes.
25. **Prove** that eigenvectors of a real symmetric matrix belonging to different eigenvalues are orthogonal.
26. Find the 2×2 matrix A with eigenvalue 2 for (1, 1) and eigenvalue −1 for (1, −2).
27. **Prove** that every stochastic matrix (columns sum to 1) has eigenvalue 1.
28. Using Binet's formula, **prove** that Fₙ₊₁/Fₙ → φ as n → ∞.
29. For which k do all solutions of xₙ₊₁ = [[k, 1], [0, 0.5]]xₙ tend to 0?
30. Let R = [[1, −1], [1, 1]]. Find its eigenvalues, write R = √2·(rotation by 45°), and compute R⁸.

---

## Chapter Summary
- **Av = λv** with v ≠ 0 defines eigenvector/eigenvalue; eigenvalues are the roots of **det(A − λI) = 0**.
- Σλ = trace, Πλ = det; triangular matrices show eigenvalues on the diagonal; A invertible ⟺ no zero eigenvalue.
- Eigenvectors for distinct eigenvalues are independent; n distinct eigenvalues ⇒ diagonalizable.
- **A = PDP⁻¹**, and **Aⁿ = PDⁿP⁻¹**; the largest |λ| governs long-term behaviour.
- Cayley–Hamilton: p(A) = O; it gives inverses and powers.
- Markov chains: steady state = eigenvector for λ = 1 (always exists; columns sum to 1).
- Recurrences: aₙ = Σcᵢλᵢⁿ (with n·λⁿ terms for repeated roots); Fibonacci: Fₙ = (φⁿ − ψⁿ)/√5.
- Differential systems: x = Σcᵢe^{λᵢt}vᵢ; Re λ < 0 for stability (continuous), |λ| < 1 (discrete).
- Spectral theorem: real symmetric ⇒ real eigenvalues, orthogonal eigenvectors, A = QDQᵀ; this gives principal axes of conics and quadratic forms.

---

## Answer Key

**1.** trace 9, det 20: λ² − 9λ + 20 = (λ − 4)(λ − 5)
   - λ = 4: (A − 4I) = [[2, −1], [2, −1]] ⇒ y = 2x ⇒ (1, 2)
   - λ = 5: [[1, −1], [2, −2]] ⇒ x = y ⇒ (1, 1)
   - Check A(1, 2) = (4, 8) ✓, A(1, 1) = (5, 5) ✓.

**2.** λ² − 1 = 0 ⇒ λ = ±1. λ = 1: (1, 1); λ = −1: (1, −1). A swaps coordinates: reflection in the line y = x (fixes (1, 1), flips (1, −1)).

**3.** Lower triangular: eigenvalues 3, −1, 4. Determinant = 3·(−1)·4 = −12; trace = 3 − 1 + 4 = 6 ✓.

**4.** p(λ) = λ² − 5λ − 2. λ = (5 ± √33)/2 ≈ 5.372, −0.372 (trace 5 ✓, det −2 ✓).

**5.** det(A − 2I) = (a − 2)(1) − (1)(2) = a − 4 = 0 ⇒ **a = 4**. (Then A = [[4, 1], [2, 3]] has eigenvalues 2 and 5 ✓.)

**6.** A²: 4, 25. A⁻¹: 1/2, 1/5. A + 3I: 5, 8.

**7.** Not diagonalizable: λ = 1 has algebraic multiplicity 2 but A − I = [[0, 1], [0, 0]] has a 1-dimensional null space (geometric multiplicity 1), so there is only one independent eigenvector.

**8.** trace 3, det −4: λ² − 3λ − 4 = (λ − 4)(λ + 1)
   - λ = 4: [[−3, 3], [2, −2]] ⇒ (1, 1)
   - λ = −1: [[2, 3], [2, 3]] ⇒ (3, −2)
   - P = [[1, 3], [1, −2]], D = diag(4, −1), det P = −5, P⁻¹ = (1/5)[[2, 3], [1, −1]]
   - (Check: PDP⁻¹ = A.)

**9.** A⁵ = P·diag(1024, −1)·P⁻¹ = [[409, 615], [410, 614]]
   - Check: trace = 1023 = 4⁵ + (−1)⁵ ✓
   - det = 409·614 − 615·410 = 251126 − 252150 = −1024 = (det A)⁵ = (−4)⁵ ✓.

**10.** λ² − 7λ + 10 = 0 ⇒ λ = 2, 5.

**11.** Solve (P − I)s = 0: −0.1x + 0.5y = 0 ⇒ x = 5y
   - With x + y = 1: **s = (5/6, 1/6)**
   - Check: P s = (0.9·5/6 + 0.5/6, 0.1·5/6 + 0.5/6) = (5/6, 1/6) ✓.

**12.** λ² = λ + 2 ⇒ λ = 2, −1
   - aₙ = A·2ⁿ + B(−1)ⁿ
   - A + B = 0, 2A − B = 1 ⇒ A = 1/3, B = −1/3
   - **aₙ = (2ⁿ − (−1)ⁿ)/3.** Sequence 0, 1, 1, 3, 5, 11, 21: a₆ = (64 − 1)/3 = **21** ✓.

**13.** (a) (Jₙ₊₁, Aₙ₊₁) = [[0, 3], [0.5, 0.5]](Jₙ, Aₙ). (b) trace 0.5, det −1.5: λ² − 0.5λ − 1.5 = (λ − 1.5)(λ + 1) ⇒ λ = 1.5, −1. (c) Long-run growth factor **1.5 per period** (50% growth). Eigenvector for 1.5: 3y = 1.5x ⇒ x = 2y: **J : A = 2 : 1**. The λ = −1 mode alternates sign and is not dominant (|−1| < 1.5).

**14.** Ps with s = (15, 9, 4)/28: row 1: 0.8·15 + 0.2·9 + 0.3·4 = 12 + 1.8 + 1.2 = 15 ✓
   - row 2: 0.1·15 + 0.7·9 + 0.3·4 = 1.5 + 6.3 + 1.2 = 9 ✓
   - row 3: 0.1·15 + 0.1·9 + 0.4·4 = 1.5 + 0.9 + 1.6 = 4 ✓
   - All /28, so Ps = s
   - Entries sum to 28/28 = 1.

**15.** From Example 116.13: x₁ = 5e^{−t} + 5e^{−3t}, x₂ = 5e^{−t} − 5e^{−3t}. Sum = 10e^{−t} ✓ (also d/dt(x₁ + x₂) = −(x₁ + x₂), consistent with the system, since adding the equations gives s′ = −s).

**16.** x = (y, y′), A = [[0, 1], [−6, 5]], λ = 2, 3 with eigenvectors (1, 2), (1, 3)
   - y = c₁e^{2t} + c₂e^{3t}: c₁ + c₂ = 1, 2c₁ + 3c₂ = 0 ⇒ **y = 3e^{2t} − 2e^{3t}**
   - Check y′(0) = 6 − 6 = 0 ✓.

**17.** aₙ = (n + 2)2ⁿ⁻¹. a₂ = 8; a₃ = 4·8 − 4·3 = 20; formula: 5·4 = 20 ✓.

**18.** det(Aᵀ − λI) = det((A − λI)ᵀ) = det(A − λI) because a matrix and its transpose have the same determinant. So the characteristic polynomials coincide, hence the eigenvalues do. ∎

**19.** If λ = 0, then Av = 0 with v ≠ 0 contradicts invertibility (A⁻¹Av = v ≠ 0 but A⁻¹0 = 0)
   - Therefore: λ ≠ 0
   - Apply A⁻¹ to Av = λv: v = λA⁻¹v ⇒ A⁻¹v = (1/λ)v. ∎

**20.** If Av = λv with v ≠ 0, then 0 = A²v = λ²v, so λ² = 0 and λ = 0. ∎

**21.** p(λ) = λ² − 5λ − 2
   - A² = [[7, 10], [15, 22]]
   - A² − 5A − 2I = [[7 − 5 − 2, 10 − 10], [15 − 15, 22 − 20 − 2]] = O ✓
   - Next: A(A − 5I) = 2I, so A⁻¹ = (A − 5I)/2 = (1/2)[[−4, 2], [3, −1]] = **[[−2, 1], [3/2, −1/2]]** (check: det A = −2, and the usual formula (1/−2)[[4, −2], [−3, 1]] agrees).

**22.** See Fact 1: compare p(λ) = λ² − (a + d)λ + (ad − bc) with (λ − λ₁)(λ − λ₂) = λ² − (λ₁ + λ₂)λ + λ₁λ₂. ∎

**23.** Q = columns (−1, 0, 1)/√2, (1, √2, 1)/2, (1, −√2, 1)/2
   - D = diag(2, 2 − √2, 2 + √2)
   - Verify (−1, 0, 1): S(−1, 0, 1) = (−2 − 0, 1 − 1, 0 + 2) = (−2, 0, 2) = 2(−1, 0, 1) ✓
   - Verify (1, √2, 1): S(1, √2, 1) = (2 − √2, −1 + 2√2 − 1, −√2 + 2) = (2 − √2)(1, √2, 1) ✓ since (2 − √2)√2 = 2√2 − 2 ✓.

**24.** Ellipse X²/6 + Y² = 1, semi-axes √6 ≈ 2.449 along the direction (1, −2)/√5 (λ = 1) and 1 along (2, 1)/√5 (λ = 6)
   - (Main axis makes angle arctan(−2) ≈ −63.4° with the x-axis.)
   - Check a point: (X, Y) = (√6, 0) corresponds to (x, y) = √6(1, −2)/√5
   - 5x² + 4xy + 2y² = (6/5)(5 − 8 + 8) = 6 ✓.

**25.** See the proof of part (2) of the Spectral Theorem: λ(v·w) = (Av)·w = v·(Aw) = μ(v·w) ⇒ v·w = 0. ∎

**26.** P = [[1, 1], [1, −2]]
   - det P = −3
   - P⁻¹ = (1/−3)[[−2, −1], [−1, 1]] = (1/3)[[2, 1], [1, −1]]
   - A = PDP⁻¹ = [[1, 1], [2, 0]]
   - Check: A(1, 1) = (2, 2) ✓, A(1, −2) = (−1, 2) = −1·(1, −2) ✓.

**27.** Let **1** = (1, …, 1)ᵀ. Each column sum is 1 ⇒ Pᵀ**1** = **1**. So 1 is an eigenvalue of Pᵀ, and A, Aᵀ share eigenvalues (Problem 18). ∎

**28.** Fₙ = (φⁿ − ψⁿ)/√5 with |ψ/φ| < 1
   - Fₙ₊₁/Fₙ = (φⁿ⁺¹ − ψⁿ⁺¹)/(φⁿ − ψⁿ)
   - Divide top and bottom by φⁿ to get (φ − ψ(ψ/φ)ⁿ)/(1 − (ψ/φ)ⁿ) → (φ − 0)/(1 − 0) = φ since (ψ/φ)ⁿ → 0. ∎

**29.** The matrix is upper triangular, so eigenvalues are k and 0.5
   - All solutions → 0 iff all |λ| < 1 iff **|k| < 1** (i.e. −1 < k < 1)
   - (Diagonalizable if k ≠ 0.5; if k = 0.5 the system is defective but still decays since |0.5| < 1: terms like n·0.5ⁿ → 0.)

**30.** trace 2, det 2: λ² − 2λ + 2 = 0 ⇒ λ = 1 ± i = √2·e^{±iπ/4}
   - R = √2[[cos 45°, −sin 45°], [sin 45°, cos 45°]] ✓
   - Therefore: R⁸ = (√2)⁸·(rotation by 360°) = 16I = **[[16, 0], [0, 16]]** (matches the eigenvalue check (1 ± i)⁸ = 16).
