# Chapter 114 — Vector Spaces
*Grade 12+ Advanced · Linear Algebra · College Linear Algebra I (first-year university)*

## Learning Goals
By the end of this chapter you will be able to:
- Use Gaussian elimination and the reduced row echelon form (RREF) to solve linear systems and read off pivots, free variables and rank.
- State the ten axioms of a vector space and check them (or find the axiom that fails) for sets of vectors, matrices, polynomials and functions.
- Apply the subspace test and recognise which sets are subspaces and which are not.
- Describe the span of a set of vectors and decide whether a vector lies in it.
- Decide whether a set of vectors is linearly independent, and prove the standard facts about independence.
- Define a basis, find the coordinates of a vector relative to a basis, and prove that coordinates are unique.
- Define dimension, prove that every basis of a space has the same number of vectors, and compute dimensions.
- Find bases of the row space, column space and null space of a matrix, and prove the rank–nullity relation rank + nullity = n for matrices.
- Describe the solution set of Ax = b as a translate of the null space.

## Vocabulary
**vector space**, **vector**, **scalar**, **field of scalars**, **axiom**, **subspace**, **trivial subspace**, **linear combination**, **span (linear hull)**, **spanning set**, **linearly independent / dependent**, **basis (plural bases)**, **standard basis**, **coordinates**, **coordinate vector** [v]_B, **dimension**, **finite-dimensional**, **row space**, **column space**, **null space (kernel)**, **rank**, **nullity**, **pivot**, **free variable**, **reduced row echelon form (RREF)**, **particular solution**, **homogeneous system**, **sum of subspaces**.

---

## 114.1 Recap: Gaussian elimination and RREF

Linear algebra grew out of one practical question: *how do we solve many linear equations at once?* In Chapter 091 you met matrices and the three **elementary row operations**:

1. **swap** two rows (Rᵢ ↔ Rⱼ);
2. **scale** a row by a non-zero number (Rᵢ → cRᵢ);
3. **add a multiple** of one row to another (Rᵢ → Rᵢ + cRⱼ).

In Chapter 092 you saw how determinants detect whether a *square* system has a unique solution. Gaussian elimination works for *every* system, square or not, and it is the engine behind everything in this chapter.

A matrix is in **row echelon form** (REF) if (i) all zero rows are at the bottom, (ii) the first non-zero entry (the **pivot**, or *leading entry*) of each row lies strictly to the right of the pivot in the row above. It is in **reduced row echelon form** (RREF) if moreover (iii) every pivot equals 1 and (iv) every pivot is the only non-zero entry in its column.

**Fact (uniqueness of RREF).** Every matrix can be turned into an RREF by row operations, and that RREF is unique (it does not depend on the order of operations you choose). The columns of the RREF that contain pivots are the **pivot columns**; the other columns are **free columns**; the number of pivots is the **rank** of the matrix.

Row operations do not change the solution set of a system, so we solve a system by row-reducing its **augmented matrix** [A | b].

### Example 114.1 — Row-reducing a 3 × 4 matrix
Reduce A = ⎡1 2 0 3⎤ , ⎢2 4 1 10⎥ , ⎣1 2 1 7⎦ (rows separated by commas) to RREF.

Write the rows as R₁ = (1, 2, 0, 3), R₂ = (2, 4, 1, 10), R₃ = (1, 2, 1, 7).

- R₂ → R₂ − 2R₁ gives (0, 0, 1, 4).
- R₃ → R₃ − R₁ gives (0, 0, 1, 4).
- R₃ → R₃ − R₂ gives (0, 0, 0, 0).

The result is already in RREF:

 ⎡1 2 0 3⎤
 ⎢0 0 1 4⎥
 ⎣0 0 0 0⎦

The pivots are in columns 1 and 3, so the **rank is 2**; columns 2 and 4 are free. (Figure 114.1 shows exactly this matrix.)

![Pivot columns and free columns of the RREF](assets/ch114-rref-pivots.svg)

*Figure 114.1 — Pivots (orange) and free columns (grey) of the RREF in Example 114.1.*

### Example 114.2 — Solving Ax = b completely
Solve the system whose augmented matrix is [A | b] with the A above and b = (1, 4, 3).

Row-reduce [A | b]: R₂ − 2R₁ → (0, 0, 1 | 2); R₃ − R₁ → (0, 0, 1 | 2); then R₃ − R₂ → (0, 0, 0 | 0). So the RREF is

 [1 2 0 3 | 1]
 [0 0 1 4 | 2]
 [0 0 0 0 | 0]

The free variables are x₂ = s and x₄ = t (any real numbers). Reading the rows: x₁ = 1 − 2s − 3t and x₃ = 2 − 4t. Therefore

 (x₁, x₂, x₃, x₄) = (1, 0, 2, 0) + s(−2, 1, 0, 0) + t(−3, 0, −4, 1).

Check: the vector (1, 0, 2, 0) satisfies Ax = b (1 + 0 = 1; 2·1 + 2 = 4; 1 + 2 = 3 ✓). Notice the structure *one particular solution + a combination of two fixed vectors*. We will see in §114.8 that this is no accident: the two fixed vectors span the **null space**.

**Why three outcomes only?** After row reduction a system has (a) no solution (a row 0 0 … 0 | c with c ≠ 0), (b) exactly one solution (a pivot in every variable column), or (c) infinitely many solutions (at least one free variable). There is no "exactly two solutions" — a hint that the solution set is geometric (a point, line, plane …), not a random list.

---

## 114.2 Vector spaces and their axioms

In Chapter 094 you worked with vectors in the plane and 3-space: arrows you can add and scale. But the same two operations — *add* and *multiply by a number* — make sense for lists of numbers of any length, for polynomials, for matrices, and for functions. Linear algebra studies **everything that behaves like arrows**, and does it once and for all.

**Definition (vector space).** A **vector space over ℝ** is a set V (whose elements are called **vectors**) together with two operations

- **vector addition**: for u, v ∈ V a vector u + v ∈ V;
- **scalar multiplication**: for c ∈ ℝ and v ∈ V a vector cv ∈ V;

such that for all u, v, w ∈ V and all scalars c, d ∈ ℝ:

| # | Axiom | Statement |
|---|---|---|
| A1 | closure under + | u + v ∈ V |
| A2 | commutativity | u + v = v + u |
| A3 | associativity | (u + v) + w = u + (v + w) |
| A4 | zero vector | there is 0 ∈ V with v + 0 = v for all v |
| A5 | additive inverse | for each v there is −v ∈ V with v + (−v) = 0 |
| M1 | closure under scalar × | cv ∈ V |
| M2 | distributes over vector sum | c(u + v) = cu + cv |
| M3 | distributes over scalar sum | (c + d)v = cv + dv |
| M4 | associativity of scalar × | c(dv) = (cd)v |
| M5 | identity scalar | 1·v = v |

(That is ten axioms; some textbooks merge closure into the definition of the operations.) *Complex vector spaces* allow c, d ∈ ℂ; everything in this chapter works verbatim over ℂ, but we write ℝ.

**The standard examples.**

1. **ℝⁿ**, the set of n-tuples (x₁, …, xₙ), with componentwise operations. ℝ² and ℝ³ are the plane and space of Chapter 094.
2. **Mₘₓₙ**, all m × n real matrices, with matrix addition and scalar multiplication (Chapter 091). Its dimension will turn out to be mn.
3. **Pₙ**, all polynomials of degree at most n (including the zero polynomial), with ordinary addition and scalar multiplication.
4. **F(I)**, all real functions on an interval I, with (f + g)(x) = f(x) + g(x) and (cf)(x) = c·f(x). Subsets such as the continuous functions C(I) or differentiable functions form vector spaces too.
5. **The trivial space** {0}.

### Example 114.3 — Checking the axioms for P₂
Let V = P₂ = {a + bx + cx² : a, b, c ∈ ℝ}.
- *Closure.* (a + bx + cx²) + (a′ + b′x + c′x²) = (a + a′) + (b + b′)x + (c + c′)x² has degree ≤ 2, so it lies in V. Likewise k(a + bx + cx²) = ka + kbx + kcx² ∈ V.
- *Zero vector.* The zero polynomial 0 + 0x + 0x² works. *Inverse.* −(a + bx + cx²) = (−a) + (−b)x + (−c)x² ∈ V.
- *The remaining axioms* (commutativity, associativity, the two distributive laws, 1·p = p) hold because they hold coefficient by coefficient for real numbers.

So P₂ is a vector space. ∎ (The key insight: P₂ "looks like" ℝ³ — the coefficient triple (a, b, c) is all that matters. We will make this precise with coordinates in §114.6.)

### Example 114.4 — A set that is NOT a vector space
Let V = ℝ² with the *usual addition* but the *new* scalar multiplication c ⊙ (x, y) = (cx, 0).

Check M5: 1 ⊙ (x, y) = (x, 0). This equals (x, y) only when y = 0. For (1, 1): 1 ⊙ (1, 1) = (1, 0) ≠ (1, 1). Axiom M5 fails, so (ℝ², +, ⊙) is **not** a vector space even though all the other axioms happen to hold. Moral: a set is never a vector space "by itself"; the *operations* matter.

### Example 114.5 — Another failure: closure
The set Q = {(x, y) : x ≥ 0, y ≥ 0} (first quadrant) with the usual operations is closed under addition, but for v = (1, 1) we get (−1)v = (−1, −1) ∉ Q. Axiom M1 (closure under scalar multiplication by all reals) and A5 (inverses) fail. Q is not a vector space.

### Some consequences of the axioms
The axioms are few, but they force familiar rules. We prove three; these are typical of "prove that" items in an exercise.

**Theorem 114.1.** In any vector space V, for all v ∈ V and c ∈ ℝ:
(a) the zero vector is unique; (b) 0v = 0 and c0 = 0; (c) (−1)v = −v (the additive inverse is unique and equals (−1)v).

*Proof.* (a) If 0 and 0′ are both zero vectors then 0 = 0 + 0′ (because 0′ is a zero) = 0′ + 0 (commutativity) = 0′ (because 0 is a zero).
(b) 0v = (0 + 0)v = 0v + 0v by M3. Add −(0v) to both sides (A5) and use associativity: 0 = 0v. Similarly c0 = c(0 + 0) = c0 + c0 gives c0 = 0.
(c) v + (−1)v = 1v + (−1)v = (1 + (−1))v = 0v = 0 by M5, M3 and (b). So (−1)v is an additive inverse of v. If w were another one, w = w + 0 = w + (v + (−1)v) = (w + v) + (−1)v = 0 + (−1)v = (−1)v. ∎

---

## 114.3 Subspaces

Checking ten axioms every time is tedious. Fortunately, when a set sits *inside* a known vector space we need far fewer checks.

**Definition.** A subset W of a vector space V is a **subspace** of V if W is itself a vector space under the addition and scalar multiplication inherited from V.

**Theorem 114.2 (subspace test).** A subset W ⊆ V is a subspace iff
1. 0 ∈ W (equivalently, W is non-empty),
2. u, v ∈ W ⟹ u + v ∈ W (closed under addition),
3. c ∈ ℝ, v ∈ W ⟹ cv ∈ W (closed under scalar multiplication).

*Proof.* (⟹) A subspace is a vector space, so it satisfies closure; and by Theorem 114.1(b) its zero is 0v = 0 for any v ∈ W, the zero of V. (⟸) The axioms A2, A3, M2–M5 are equalities between vectors of V; they remain true for vectors in W. Closure is assumptions 2 and 3. The zero axiom is assumption 1. For inverses: if v ∈ W then −v = (−1)v ∈ W by assumption 3. ∎

A one-line version: *W is a subspace ⇔ W ≠ ∅ and cu + dv ∈ W for all u, v ∈ W and c, d ∈ ℝ.*

![Subspace or not](assets/ch114-subspace-tests.svg)

*Figure 114.2 — A line through the origin is a subspace; a line missing the origin and the first quadrant are not.*

### Example 114.6 — Lines and planes through the origin
Let W = {(x, y, z) ∈ ℝ³ : x + 2y − z = 0}. 
- 0 = (0,0,0) satisfies 0 + 0 − 0 = 0 ✓.
- If (x, y, z) and (x′, y′, z′) satisfy the equation, so does their sum: (x + x′) + 2(y + y′) − (z + z′) = (x + 2y − z) + (x′ + 2y′ − z′) = 0 ✓.
- c(x, y, z): cx + 2cy − cz = c·0 = 0 ✓.

So W is a subspace (a plane through the origin). By contrast W′ = {x + 2y − z = 1} is **not**: it misses 0 (0 ≠ 1).

**General principle.** The solution set of a *homogeneous* linear system Ax = 0 is always a subspace of ℝⁿ (it is the null space, §114.8). The solution set of Ax = b with b ≠ 0 never is.

### Example 114.7 — Subspaces of matrices and polynomials
(a) S = {A ∈ M₂ₓ₂ : Aᵀ = A} (symmetric matrices). If Aᵀ = A and Bᵀ = B then (cA + dB)ᵀ = cAᵀ + dBᵀ = cA + dB. So S is a subspace.
(b) T = {p ∈ P₂ : p(1) = 0}. If p(1) = 0 and q(1) = 0 then (cp + dq)(1) = 0. Subspace ✓.
(c) U = {A ∈ M₂ₓ₂ : det A = 0}. Take A = ⎡1 0⎤ / ⎣0 0⎦ and B = ⎡0 0⎤ / ⎣0 1⎦ (each has det 0), but A + B = I has det 1. Not closed under addition ✗.
(d) The set of invertible 2 × 2 matrices fails because 0 matrix is singular.

### Example 114.8 — Is this a subspace?
H = {(x, y) ∈ ℝ² : xy = 0} (the two coordinate axes). It contains 0 and is closed under scalar multiplication, but (1, 0) + (0, 1) = (1, 1) has xy = 1 ≠ 0. **Not a subspace.** (A union of two subspaces is usually not a subspace — see Practice B17.)

### Operations that *do* produce subspaces
- **Intersection.** If U and W are subspaces, so is U ∩ W (Practice B16).
- **Sum.** U + W = {u + w : u ∈ U, w ∈ W} is a subspace, the smallest one containing both.
- **Span** of any set of vectors (next section).

---

## 114.4 Linear combinations and span

**Definition.** A **linear combination** of v₁, …, vₖ is a vector c₁v₁ + c₂v₂ + ⋯ + cₖvₖ with c₁, …, cₖ ∈ ℝ. The **span** of {v₁, …, vₖ} is the set of all linear combinations:

 span{v₁, …, vₖ} = {c₁v₁ + ⋯ + cₖvₖ : cᵢ ∈ ℝ}.

(The span of the empty set is {0}.) We say the vectors **span** V if span{v₁, …, vₖ} = V; the set is then a **spanning set** or *generating set* of V.

**Theorem 114.3.** span{v₁, …, vₖ} is a subspace of V, and it is the *smallest* subspace containing v₁, …, vₖ.

*Proof.* 0 = 0v₁ + ⋯ + 0vₖ is in the span. If u = Σaᵢvᵢ and w = Σbᵢvᵢ then u + w = Σ(aᵢ + bᵢ)vᵢ and cu = Σ(caᵢ)vᵢ are in the span. So it is a subspace. If W′ is any subspace containing every vᵢ, then closure under scalar multiplication and addition puts every linear combination into W′; hence span ⊆ W′. ∎

### Geometry of span
- The span of one non-zero vector in ℝ² or ℝ³ is a **line through the origin**.
- The span of two non-parallel vectors is a **plane through the origin** (in ℝ² it is the whole plane).
- The span of three vectors in ℝ³ that do not lie in one plane is all of ℝ³.

![Span of two non-parallel vectors is the plane](assets/ch114-span-plane.svg)

*Figure 114.3 — span{u, v} for u = (2,1), v = (1,2) fills ℝ²; every point is a·u + b·v for exactly one pair (a, b).*

![Span of one vector is a line](assets/ch114-span-line.svg)

*Figure 114.4 — The span of a single non-zero vector is a line through the origin.*

![Plane through origin in R3](assets/ch114-plane-r3.svg)

*Figure 114.5 — Two independent vectors in ℝ³ span a plane through the origin.*

### Example 114.9 — Is a vector in the span?
Is b = (3, 5, 1) in span{(1, 1, 0), (0, 1, 1)}?

We ask: do there exist a, b′ with a(1,1,0) + b′(0,1,1) = (3,5,1)? Componentwise: a = 3, a + b′ = 5, b′ = 1. The first and third give a = 3 and b′ = 1, but then a + b′ = 4 ≠ 5. **No.** The vector is not in the span.

Replace the target by (3, 4, 1): now a = 3, b′ = 1 works, so (3,4,1) = 3(1,1,0) + 1(0,1,1) ∈ the span.

**Method.** "v ∈ span{v₁, …, vₖ}?" is the same as "is the system [v₁ … vₖ | v] consistent?" — row-reduce and look for a contradictory row.

### Example 114.10 — Do these vectors span ℝ³?
Do u₁ = (1, 0, 1), u₂ = (1, 1, 0), u₃ = (0, 1, 1) span ℝ³?

Form the matrix with these as columns and compute the determinant (Chapter 092): det ⎡1 1 0 / 0 1 1 / 1 0 1⎤ = 1(1·1 − 1·0) − 1(0·1 − 1·1) + 0 = 1 + 1 = 2 ≠ 0. A non-zero determinant means the system Mc = b has a solution for every b, so **yes, they span ℝ³**. (Equivalent: the RREF of M is I, which has a pivot in every row.)

### Example 114.11 — Span in a function space
In P₂, does {1 + x, x + x², 1 + x²} span P₂? Write a general a + bx + cx² as α(1+x) + β(x+x²) + γ(1+x²). Matching coefficients: α + γ = a, α + β = b, β + γ = c. Adding: α + β + γ = (a + b + c)/2, so α = (a + b − c)/2, β = (b + c − a)/2, γ = (a + c − b)/2. A solution exists for every (a, b, c): **yes, it spans**, with *unique* coefficients.

**Row-space style shortcut.** Whether vectors span a subspace of ℝⁿ can be decided from the rank of the matrix whose columns they are: they span ℝᵐ iff the rank is m.

---

## 114.5 Linear independence

If v₁ = 2v₂, the pair {v₁, v₂} contains *redundant* information — one of them adds nothing to the span. Independence formalises "no redundancy".

**Definition.** Vectors v₁, …, vₖ are **linearly independent** if the only solution of

 c₁v₁ + c₂v₂ + ⋯ + cₖvₖ = 0

is c₁ = c₂ = ⋯ = cₖ = 0. They are **linearly dependent** if some non-trivial solution (not all cᵢ zero) exists.

**Theorem 114.4.** Vectors v₁, …, vₖ (k ≥ 2) are dependent iff at least one of them is a linear combination of the others. Equivalently, independent iff none is in the span of the rest.

*Proof.* (⟹) If Σcᵢvᵢ = 0 with some cⱼ ≠ 0, solve for vⱼ = −(1/cⱼ)Σ_{i≠j} cᵢvᵢ. (⟸) If vⱼ = Σ_{i≠j} aᵢvᵢ then Σ_{i≠j} aᵢvᵢ + (−1)vⱼ = 0 is a non-trivial relation. ∎

![Independent vs dependent](assets/ch114-independence.svg)

*Figure 114.6 — In ℝ², two vectors are independent exactly when they are not collinear; a dependent pair lies on one line through O.*

### Quick facts (each a one-line proof)
- Any set containing 0 is dependent (1·0 = 0 is non-trivial).
- A single vector v is independent iff v ≠ 0.
- Two vectors are dependent iff one is a scalar multiple of the other.
- A subset of an independent set is independent; a superset of a dependent set is dependent.
- In ℝⁿ, **more than n vectors are always dependent** (proved in Theorem 114.7).

### Example 114.12 — Testing independence in ℝ³
Are (1, 2, 3), (2, 1, 0), (3, 3, 3) independent?

Solve c₁(1,2,3) + c₂(2,1,0) + c₃(3,3,3) = 0. The coefficient matrix with these as columns is M = ⎡1 2 3 / 2 1 3 / 3 0 3⎤. Row-reduce: R₂ − 2R₁ = (0, −3, −3), R₃ − 3R₁ = (0, −6, −6); R₃ − 2R₂ = (0, 0, 0). A zero row ⇒ only two pivots, so c₃ is free. Taking c₃ = 1: from −3c₂ − 3 = 0, c₂ = −1; c₁ + 2(−1) + 3 = 0 → c₁ = −1. So **−(1,2,3) − (2,1,0) + (3,3,3) = 0**, a non-trivial relation: the vectors are **dependent** (indeed the third is the sum of the first two). Equivalently det M = 0.

### Example 114.13 — Independence in P₂
Are 1, x, x² independent? If a + bx + cx² is the zero polynomial then it vanishes for all x; a polynomial of degree ≤ 2 with three or more roots is identically zero, so a = b = c = 0. **Independent.**

### Example 114.14 — Independence in a function space
Show sin x and cos x are independent in F(ℝ). Suppose a sin x + b cos x = 0 for *all* x. Put x = 0: b = 0. Put x = π/2: a = 0. Hence independent. (This is the idea behind the Wronskian for differential equations — see Chapter 104.)

### Example 114.15 — Independence over ℚ (a HOTS question)
Regard ℝ as a vector space over ℚ. Show {1, √2} is independent over ℚ. If a + b√2 = 0 with rational a, b and b ≠ 0, then √2 = −a/b is rational — contradiction (√2 is irrational, a classical result). So b = 0, and then a = 0.

**Computational recipe.** For vectors in ℝⁿ put them as *columns* of a matrix M. They are independent iff Mc = 0 has only c = 0 iff **every column of M is a pivot column** iff rank M = k.

### Example 114.16 — Extending an independent set
**Lemma 114.5.** If {v₁, …, vₖ} is independent and v ∉ span{v₁, …, vₖ}, then {v₁, …, vₖ, v} is independent.

*Proof.* Suppose c₁v₁ + ⋯ + cₖvₖ + cv = 0. If c ≠ 0 then v = −(1/c)Σcᵢvᵢ ∈ span, contradiction. So c = 0, leaving Σcᵢvᵢ = 0 and hence all cᵢ = 0 by independence. ∎

Application: {(1, 1, 0), (0, 1, 1)} is independent; (1, 0, 0) is not in their span (the span consists of (a, a + b, b); to get (1, 0, 0) we need a = 1, b = 0, a + b = 1 ≠ 0). So {(1,1,0), (0,1,1), (1,0,0)} is independent, hence a basis of ℝ³ by §114.7.

---

## 114.6 Basis and coordinates

**Definition.** A **basis** of a vector space V is a set of vectors that is (i) linearly independent and (ii) spans V. Think of a basis as a *minimal spanning set* and as a *maximal independent set* — Theorem 114.8 proves both views.

**Standard bases.**
- ℝⁿ: e₁ = (1,0,…,0), e₂ = (0,1,0,…,0), …, eₙ = (0,…,0,1) (in ℝ³ these are the **i, j, k** of Chapter 094).
- Pₙ: 1, x, x², …, xⁿ.
- M₂ₓ₂: E₁₁, E₁₂, E₂₁, E₂₂ (the matrices with a single 1).

**Theorem 114.6 (unique representation).** If {b₁, …, bₙ} is a basis of V, then each v ∈ V can be written as v = c₁b₁ + ⋯ + cₙbₙ in **exactly one** way.

*Proof.* Existence is the spanning property. If also v = d₁b₁ + ⋯ + dₙbₙ, subtract: (c₁ − d₁)b₁ + ⋯ + (cₙ − dₙ)bₙ = 0. Independence forces cᵢ = dᵢ. ∎

The unique numbers (c₁, …, cₙ) are the **coordinates** of v relative to the (ordered) basis B, written as the coordinate vector

 [v]_B = (c₁, …, cₙ)ᵀ ∈ ℝⁿ.

Coordinates convert abstract vectors into columns of numbers — and the map v ↦ [v]_B respects addition and scalar multiplication, so every n-dimensional real vector space "looks like" ℝⁿ (Chapter 115).

![Coordinates in a non-standard basis](assets/ch114-coordinates.svg)

*Figure 114.7 — The same point x has coordinates (4, 5) in the standard basis and (3, 2) in the basis B = {b₁ = (2,1), b₂ = (−1,1)}: the skew grid is the coordinate grid of B.*

### Example 114.17 — Coordinates in ℝ²
Find [v]_B for v = (5, 3) and B = {(1, 1), (1, −1)}. Solve a(1,1) + b(1,−1) = (5,3): a + b = 5, a − b = 3 ⟹ a = 4, b = 1. So **[v]_B = (4, 1)ᵀ**. Check: 4(1,1) + 1(1,−1) = (5, 3) ✓.

### Example 114.18 — Coordinates in P₂ for a non-standard basis
Let B = {1, 1 + x, 1 + x + x²} (independent and spanning P₂). Find [p]_B for p = 2 + 3x − x².
Write p = a·1 + b(1 + x) + c(1 + x + x²). The x² coefficient: c = −1. The x coefficient: b + c = 3 ⟹ b = 4. The constant term: a + b + c = 2 ⟹ a = −1. So [p]_B = (−1, 4, −1)ᵀ. Check: −1 + 4(1 + x) − (1 + x + x²) = 2 + 3x − x² ✓.

### Example 114.19 — Is it a basis?
Is {(1, 2), (3, 6)} a basis of ℝ²? (3, 6) = 3(1, 2) so they are dependent — **no**. Is {(1, 2), (3, 5)}? det ⎡1 3 / 2 5⎤ = 5 − 6 = −1 ≠ 0, so independent; two independent vectors in ℝ² span it (§114.7). **Yes.**

### Example 114.20 — A basis for a plane
Find a basis of W = {(x, y, z) : x + 2y − z = 0}. Solve for z = x + 2y; so W = {(x, y, x + 2y)} = {x(1, 0, 1) + y(0, 1, 2)}. The vectors (1, 0, 1) and (0, 1, 2) span W and are independent (neither is a multiple of the other), so they form a basis; **dim W = 2**. (The basis (−2, 1, 0), (1, 0, 1) found by choosing y, z as free variables also works — bases are not unique, only their *size* is.)

---

## 114.7 Dimension

The key theorem: although a vector space has many bases, they all have the same number of elements.

**Theorem 114.7 (a homogeneous system with more unknowns than equations has a non-trivial solution).** Let A be m × n with n > m. Then Ax = 0 has a non-zero solution.

*Proof.* The RREF of A has at most m pivots, so at least n − m ≥ 1 free variable. Give a free variable the value 1 (others free: 0) and solve for the pivot variables. ∎

**Corollary (Exchange / Steinitz lemma).** If V = span{w₁, …, wₘ}, then any set of more than m vectors in V is linearly dependent.

*Proof.* Let u₁, …, uₙ ∈ V with n > m. Write each uⱼ = Σᵢ aᵢⱼwᵢ. The relation Σⱼ cⱼuⱼ = Σᵢ(Σⱼ aᵢⱼcⱼ)wᵢ = 0 is guaranteed by the system Σⱼ aᵢⱼcⱼ = 0 (i = 1,…,m): m equations in n > m unknowns, which has a non-zero solution by Theorem 114.7. Hence the uⱼ are dependent. ∎

**Theorem 114.8 (invariance of dimension).** If a vector space has a basis of n vectors, then every basis has exactly n vectors.

*Proof.* Let B (n vectors) and B′ (m vectors) be bases. B′ is independent and B spans, so by the Corollary m ≤ n. Swap roles: n ≤ m. ∎

**Definition.** The number of vectors in any basis of V is the **dimension** of V, dim V. We set dim{0} = 0. If V has no finite basis it is **infinite-dimensional** (e.g. the space P of all polynomials, or C[0,1]).

**Dimensions to remember:** dim ℝⁿ = n; dim Pₙ = n + 1; dim Mₘₓₙ = mn; dim{symmetric n × n} = n(n + 1)/2; dim{y : y″ + y = 0} = 2 (Practice C27).

**Theorem 114.9 (what dimension buys you).** Let dim V = n.
(a) Any independent set has at most n vectors, and any spanning set has at least n.
(b) Any independent set of n vectors is a basis. Any spanning set of n vectors is a basis.
(c) Any independent set can be **extended** to a basis; any spanning set can be **trimmed** to a basis.
(d) If W is a subspace of V then dim W ≤ n, with equality iff W = V.

*Proof sketch.* (a) is the Corollary. (c) For extension: if an independent set S does not span, pick v outside its span; by Lemma 114.5 S ∪ {v} is independent; repeat — by (a) the process stops after at most n steps, at a spanning (hence basis) set. For trimming: if a spanning set is dependent, remove a vector that is a combination of the others (Theorem 114.4) without changing the span; repeat. (b) follows from (c) and Theorem 114.8: an independent n-set can't be properly extended (it would exceed n vectors), so it already spans; a spanning n-set can't be trimmed, so it was independent. (d) A basis of W is an independent set in V, so has ≤ n vectors; if it has exactly n it is a basis of V by (b). ∎

### Example 114.21 — Using the shortcut (b)
Is {(1, 1, 0), (0, 1, 1), (1, 0, 1)} a basis of ℝ³? We need only check independence (3 vectors in a 3-dimensional space): the determinant of the matrix with these as columns M = ⎡1 0 1 / 1 1 0 / 0 1 1⎤: det M = 1(1·1 − 0·1) − 0 + 1(1·1 − 1·0) = 1 + 1 = 2 ≠ 0. **Yes**, a basis.

### Example 114.22 — Dimension of a solution space
Find the dimension of W = {(x₁, x₂, x₃, x₄) : x₁ + x₂ + x₃ + x₄ = 0}. One linear condition on four unknowns leaves three free variables, so dim W = 3, with basis (−1, 1, 0, 0), (−1, 0, 1, 0), (−1, 0, 0, 1).

### Example 114.23 — Sum of subspaces: the dimension formula
**Theorem 114.10.** For subspaces U, W of a finite-dimensional space, dim(U + W) = dim U + dim W − dim(U ∩ W).

*Proof idea.* Take a basis {z₁, …, zₖ} of U ∩ W. Extend to a basis {z₁, …, zₖ, u₁, …, uₚ} of U and {z₁, …, zₖ, w₁, …, w_q} of W. Then {z, u, w} (k + p + q vectors) spans U + W; if a combination Σaᵢzᵢ + Σbⱼuⱼ + Σcₗwₗ = 0, then Σcₗwₗ = −Σaᵢzᵢ − Σbⱼuⱼ ∈ U ∩ W, so is a combination of the z's; independence of the W-basis gives all cₗ = 0; then independence of the U-basis gives aᵢ = bⱼ = 0. Hence dim(U + W) = k + p + q = (k + p) + (k + q) − k. ∎

Example: U = span{(1,0,0,1), (0,1,0,0)}, W = span{(0,1,0,0), (0,0,1,1)} in ℝ⁴. U ∩ W = span{(0,1,0,0)} (dimension 1), so dim(U + W) = 2 + 2 − 1 = 3.

---

## 114.8 The row space, column space and null space

An m × n matrix A has three natural subspaces.

| Space | Definition | Lives in | Dimension |
|---|---|---|---|
| **Column space** Col(A) | span of the columns of A = {Ax : x ∈ ℝⁿ} | ℝᵐ | rank r |
| **Row space** Row(A) | span of the rows of A | ℝⁿ | rank r |
| **Null space** Null(A) (kernel) | {x ∈ ℝⁿ : Ax = 0} | ℝⁿ | n − r (nullity) |

Why is {Ax} the span of the columns? Because Ax = x₁a₁ + ⋯ + xₙaₙ, a linear combination of the columns aⱼ with coefficients xⱼ. So **Ax = b is solvable iff b ∈ Col(A)** — which connects §114.1 to span.

### How to find bases (the three recipes)
1. **Null space.** Row-reduce A to RREF; write the solution of Ax = 0 using the free variables; the coefficient vectors of the free variables form a basis of Null(A).
2. **Column space.** The pivot columns of the *original* A (not of the RREF!) form a basis of Col(A).
3. **Row space.** The non-zero rows of the RREF form a basis of Row(A).

**Why do these work?**
- *Row operations do not change the row space* (each new row is a combination of old rows, and every operation is reversible), so Row(A) = Row(RREF), and the non-zero rows of an RREF are obviously independent (each has a 1 in a pivot column where all others have 0).
- *Row operations do not change the null space*, hence do not change the dependency relations among columns (the relation Σxⱼaⱼ = 0 is exactly Ax = 0). In an RREF, the pivot columns are independent and every free column is a combination of the pivot columns to its left; the same relations hold in A.

### Example 114.24 — All three spaces for the matrix of Example 114.1
For A = ⎡1 2 0 3 / 2 4 1 10 / 1 2 1 7⎤ the RREF is ⎡1 2 0 3 / 0 0 1 4 / 0 0 0 0⎤.
- **Row space basis:** (1, 2, 0, 3), (0, 0, 1, 4). dim = 2.
- **Column space basis:** pivot columns 1 and 3 of A: (1, 2, 1)ᵀ and (0, 1, 1)ᵀ. dim = 2. (It is a plane in ℝ³.)
- **Null space:** free variables x₂ = s, x₄ = t; x₁ = −2s − 3t, x₃ = −4t: so x = s(−2, 1, 0, 0) + t(−3, 0, −4, 1). Basis (−2, 1, 0, 0), (−3, 0, −4, 1), dim = 2.

Check one null vector: A(−2, 1, 0, 0)ᵀ = (−2 + 2, −4 + 4, −2 + 2) = 0 ✓. Note 2 + 2 = 4 = n.

### The rank–nullity relation (matrix form)
The number of pivots is r and the number of free variables is n − r. This gives

 **rank(A) + nullity(A) = n** (number of columns).

In Chapter 115 we prove the far more general rank–nullity *theorem* for linear maps; the matrix version above is its special case and its proof is just the pivot counting you have just done.

**Theorem 114.11 (row rank = column rank).** dim Row(A) = dim Col(A) = r.
*Proof.* Both equal the number of pivots: the non-zero rows of the RREF number r, and the pivot columns of A number r (recipes 2 and 3). ∎

### Example 114.25 — The system as a translate of the null space
In Example 114.2 the solution set was (1, 0, 2, 0) + Null(A). In general:

**Theorem 114.12.** If x_p is **one** solution of Ax = b, then the complete solution set is {x_p + z : z ∈ Null(A)}.

*Proof.* If z ∈ Null(A) then A(x_p + z) = b + 0 = b. Conversely if Ax = b then A(x − x_p) = b − b = 0, so x − x_p ∈ Null(A). ∎

Geometrically (Figure 114.8) the solution set of Ax = b is the null space slid, without turning, to pass through x_p — a line, plane or higher analogue **not through the origin** (unless b = 0). This is the linear-algebra version of "general solution = particular solution + complementary solution" you will see for differential equations in Chapter 104.

![Solutions of Ax = b are a translate of Null(A)](assets/ch114-solution-translate.svg)

*Figure 114.8 — Null(A) (red) and the parallel solution line through x_p (blue).*

### The four fundamental subspaces
Together with Null(Aᵀ), called the **left null space**, the four subspaces fit into a beautiful picture (Figure 114.9): Row(A) and Null(A) are orthogonal complements in ℝⁿ (each row of A is orthogonal to every null vector, because Ax = 0 says rowᵢ·x = 0), and Col(A) and Null(Aᵀ) are orthogonal complements in ℝᵐ. The dimensions are r, n − r, r, m − r.

![The four fundamental subspaces](assets/ch114-four-subspaces.svg)

*Figure 114.9 — A sends Row(A) one-to-one onto Col(A) and kills Null(A).*

### Example 114.26 — A second worked example with a non-square matrix
Let B = ⎡1 −1 2 0 / 2 −2 5 1 / 3 −3 7 1⎤. Row-reducing: R₂ − 2R₁ = (0, 0, 1, 1); R₃ − 3R₁ = (0, 0, 1, 1); R₃ − R₂ = 0; then R₁ − 2R₂ = (1, −1, 0, −2). RREF = ⎡1 −1 0 −2 / 0 0 1 1 / 0 0 0 0⎤, pivots in columns 1 and 3, rank 2.
- Col(B): basis (1,2,3)ᵀ, (2,5,7)ᵀ.
- Row(B): basis (1, −1, 0, −2), (0, 0, 1, 1).
- Null(B): free x₂ = s, x₄ = t; x₁ = s + 2t, x₃ = −t: basis (1, 1, 0, 0), (2, 0, −1, 1). Nullity 2; 2 + 2 = 4 ✓.

### Application to invertibility
For an n × n matrix the following are equivalent (the "big theorem" so far): A is invertible ⇔ RREF(A) = I ⇔ rank A = n ⇔ columns of A are independent ⇔ columns of A span ℝⁿ ⇔ Null(A) = {0} ⇔ det A ≠ 0. Each is a different language for the same fact.

---

## 114.9 Where vector spaces appear (and links to school mathematics)

- **Vectors in space (Chapter 094).** The scalar triple product [a b c] ≠ 0 iff a, b, c are *non-coplanar*, i.e. independent, i.e. a basis of ℝ³ — the determinant test of Example 114.21. "Three vectors are coplanar iff one is a linear combination of the others" is Theorem 114.4.
- **Matrices and determinants (Chapters 091–092).** The consistency conditions "AX = B is consistent iff …" in the usual treatment of systems are the statement b ∈ Col(A).
- **Differential equations (Chapter 104).** The solution set of a homogeneous linear ODE is a subspace of F(ℝ) whose dimension equals the order.
- **Data and computing.** Search engines, image compression and machine learning use rank, basis and null spaces on matrices with millions of entries; the ideas are exactly those of this chapter.

---

## Common Mistakes
1. **Forgetting the zero vector.** A set not containing 0 is never a subspace. (But containing 0 is not enough: the axes {xy = 0} contain 0 and still fail.)
2. **Taking the pivot columns of the RREF** as a basis of Col(A). Use the pivot columns of the *original* matrix A; row operations change the column space.
3. **Testing independence with "no vector is a multiple of another".** That is correct for two vectors only; (1,0), (0,1), (1,1) have no two proportional but are dependent.
4. **Thinking that n + 1 vectors in ℝⁿ can be independent, or that fewer than n vectors can span ℝⁿ.** The dimension theorem forbids both.
5. **Confusing "spans" with "independent".** A spanning set can be redundant; an independent set can fall short of spanning. A basis needs both.
6. **Mixing up rank and nullity** and forgetting rank + nullity = number of *columns* (not rows).
7. **Thinking a basis is unique.** Only its size is; coordinates depend on the chosen (ordered) basis.
8. **Solving Ax = b and calling the null-space vectors "solutions".** They solve Ax = **0**; add a particular solution.

---

## Practice Sets

### Level A — Skills
1. Row-reduce ⎡1 2 1 / 2 5 3 / 1 1 0⎤ to RREF. State the rank and identify the pivot and free columns.
2. Is W = {(x, y) ∈ ℝ² : y = 2x} a subspace of ℝ²? Justify with the subspace test.
3. Is W = {(x, y) ∈ ℝ² : xy = 0} a subspace? Justify.
4. Decide whether (3, 5, 1) ∈ span{(1, 1, 0), (0, 1, 1)}, and whether (2, 3, 1) is.
5. Are (1, 2) and (3, 6) linearly independent? Are (1, 2) and (3, 5)?
6. Are (1, 0, 2), (0, 1, 1), (1, 1, 3) independent? If not, give a dependence relation.
7. Find a basis and the dimension of W = {(x, y, z) : x + 2y − z = 0}.
8. State dim ℝ⁵, dim P₄, dim M₂ₓ₃ and dim of the space of 3 × 3 symmetric matrices.
9. Find the coordinate vector of (5, 3) relative to the basis B = {(1, 1), (1, −1)}.
10. Which of the following sets are vector spaces under the usual operations? (a) {(x, y, z) : z = 0}; (b) {(x, y, z) : z = 1}; (c) the set of polynomials of degree exactly 2; (d) the set of polynomials p of degree ≤ 3 with p(0) = 0.

### Level B — Applications
11. For B = ⎡1 −1 2 0 / 2 −2 5 1 / 3 −3 7 1⎤ find bases of Row(B), Col(B) and Null(B) and verify rank + nullity = 4.
12. Show that the set S of symmetric 2 × 2 matrices is a subspace of M₂ₓ₂; find a basis and dim S.
13. Show T = {p ∈ P₂ : p(1) = 0} is a subspace and find a basis of it.
14. Do 1 + x, x + x², 1 + x² span P₂? Are they independent? State dim P₂ and conclude.
15. For which real k are (1, 1, 1), (1, 2, 4), (1, 3, k) linearly dependent?
16. Prove that the intersection of two subspaces U ∩ W of V is a subspace.
17. Prove that U ∪ W is a subspace iff U ⊆ W or W ⊆ U.
18. Prove that any n + 1 vectors in ℝⁿ are linearly dependent.
19. Show that sin x and cos x are linearly independent functions in F(ℝ), and that sin x and 3 sin x are dependent.
20. Solve ⎡1 2 0 3 / 2 4 1 10 / 1 2 1 7⎤x = (1, 4, 3)ᵀ and describe the solution set in the form x_p + Null(A). Find the number of free parameters.
21. *(Word problem)* In an electric junction the currents satisfy I₁ + I₂ + I₃ = 0 (Kirchhoff's current law, currents into the junction counted positive). Show the set of admissible current vectors (I₁, I₂, I₃) is a subspace of ℝ³ and find its dimension and a basis. If I₁ = 3 A and I₂ = −5 A, what is I₃?

### Level C — Challenge / HOTS
22. Let U = span{(1,0,0,1), (0,1,0,0)} and W = span{(0,1,0,0), (0,0,1,1)} in ℝ⁴. Find U ∩ W, dim(U + W), and verify Theorem 114.10.
23. Prove that elementary row operations do not change the row space of a matrix.
24. Prove: if v₁, …, vₖ are independent and v ∉ span{v₁, …, vₖ} then v₁, …, vₖ, v are independent (Lemma 114.5), and use it to extend {(1, 1, 0), (0, 1, 1)} to a basis of ℝ³.
25. Prove that every vector in a finite-dimensional space is determined by its coordinates, and that [u + v]_B = [u]_B + [v]_B and [cv]_B = c[v]_B.
26. Regard ℝ as a vector space over ℚ (scalars rational). Show {1, √2} is linearly independent over ℚ. Then show the same two numbers are dependent when real scalars are allowed.
27. Show that the solutions of y″ + y = 0 form a vector space of dimension 2 inside F(ℝ), by showing that y = a cos x + b sin x gives all solutions (hint: if y is a solution, consider y² + y′² or the function y − y(0) cos x − y′(0) sin x and use the uniqueness of solutions with zero initial data).
28. Find a basis and the dimension of the space of 2 × 2 matrices of trace 0.
29. Is the set of invertible 2 × 2 matrices a subspace of M₂ₓ₂? What about the set of 2 × 2 matrices with A² = 0?
30. Find a basis of {p ∈ P₃ : p(1) = p(−1) = 0} and its dimension.
31. If A is 5 × 7 with rank 3, give dim Row(A), dim Col(A), dim Null(A), dim Null(Aᵀ).
32. Suppose u, v, w are independent. Show that u + v, v + w, w + u are independent. Does the answer change if we work over a field where 1 + 1 = 0?

---

## Chapter Summary
- Gaussian elimination reduces a system to RREF; pivots count the rank, free variables count the freedom in the solution; the solution set is a *particular solution + null space*.
- A **vector space** is a set with addition and scalar multiplication obeying ten axioms; ℝⁿ, matrices, polynomials and functions are all examples. Consequences: unique 0, 0v = 0, (−1)v = −v.
- **Subspace test:** contains 0, closed under + and scalar ×. Intersections, sums and spans of subspaces are subspaces; unions generally are not.
- **Span** = all linear combinations; the smallest subspace containing the vectors.
- **Independent** = the only relation among them is trivial; equivalently no vector is a combination of the others; equivalently every column is a pivot column.
- **Basis** = independent + spanning; coordinates relative to a basis are unique.
- **Dimension** = size of any basis (well-defined by the exchange lemma). With dim V = n: independent n-sets and spanning n-sets are bases; independent sets extend, spanning sets trim.
- **dim(U + W) = dim U + dim W − dim(U ∩ W).**
- For an m × n matrix A of rank r: dim Col = dim Row = r, dim Null(A) = n − r, dim Null(Aᵀ) = m − r; recipes: pivot columns of A, non-zero rows of RREF, free-variable vectors.
- **Ax = b is solvable ⇔ b ∈ Col(A)**; its solutions are x_p + Null(A).

---

## Answer Key

**1.** R₂ − 2R₁ = (0, 1, 1)
   - Row operations: R₃ − R₁ = (0, −1, −1), R₃ + R₂ = 0, R₁ − 2R₂ = (1, 0, −1)
   - RREF = ⎡1 0 −1 / 0 1 1 / 0 0 0⎤
   - Result: rank 2, pivot columns 1, 2, free column 3.

**2.** Yes. (0, 0) ∈ W (0 = 2·0). If y = 2x and y′ = 2x′ then y + y′ = 2(x + x′); and cy = 2(cx). It is the line y = 2x through O.

**3.** No. (1, 0) and (0, 1) are in W (products 0) but (1, 1) is not (product 1): not closed under addition.

**4.** a(1,1,0) + b(0,1,1) = (a, a + b, b)
   - For (3,5,1): a = 3, b = 1, a + b = 4 ≠ 5 — not in the span
   - For (2,3,1): a = 2, b = 1, a + b = 3 ✓ — it is in the span.

**5.** (3, 6) = 3(1, 2): dependent. det ⎡1 3 / 2 5⎤ = −1 ≠ 0 (also neither is a multiple of the other): independent.

**6.** (1,0,2) + (0,1,1) = (1,1,3), so (1)(1,0,2) + (1)(0,1,1) − (1)(1,1,3) = 0. Dependent.

**7.** z = x + 2y, so W = {x(1,0,1) + y(0,1,2)}: basis (1,0,1), (0,1,2); dim 2. (Another valid basis: (−2,1,0), (1,0,1).)

**8.** 5; 5; 6; 6 (a symmetric 3 × 3 matrix is fixed by its 3 diagonal and 3 above-diagonal entries).

**9.** a + b = 5, a − b = 3 ⟹ a = 4, b = 1: [v]_B = (4, 1)ᵀ.

**10.** (a) yes; (b) no (does not contain 0); (c) no (the sum x² + (−x²) = 0 has degree not 2; also 0 ∉ set); (d) yes (p(0) = 0 preserved by sums and scalar multiples; dimension 3, basis x, x², x³).

**11.** RREF = ⎡1 −1 0 −2 / 0 0 1 1 / 0 0 0 0⎤ (pivots in cols 1, 3)
   - Row(B): (1,−1,0,−2), (0,0,1,1)
   - Col(B): (1,2,3)ᵀ, (2,5,7)ᵀ
   - Null(B): free x₂ = s, x₄ = t, x₁ = s + 2t, x₃ = −t
   - Basis (1,1,0,0), (2,0,−1,1)
   - Rank 2 + nullity 2 = 4 ✓.

**12.** A = ⎡a b / b d⎤ = aE₁₁ + b(E₁₂ + E₂₁) + dE₂₂. Closure by (cA + dB)ᵀ = cAᵀ + dBᵀ. Basis {E₁₁, E₁₂ + E₂₁, E₂₂}, dim 3.

**13.** If p(1) = 0 = q(1) then (cp + dq)(1) = 0, and the zero polynomial is in T
   - A general member is p = a + bx + cx² with a + b + c = 0, i.e. p = b(x − 1) + c(x² − 1)
   - Basis {x − 1, x² − 1}, dim 2.

**14.** Matching coefficients (Example 114.11) shows they span with unique coefficients
   - Determinant 2 ≠ 0 gives independence
   - dim P₂ = 3 and three independent vectors: a basis.

**15.** det ⎡1 1 1 / 1 2 4 / 1 3 k⎤ = 1(2k − 12) − 1(k − 4) + 1(3 − 2) = 2k − 12 − k + 4 + 1 = k − 7. Dependent iff **k = 7** (indeed (1,3,7) = 2(1,2,4) − (1,1,1)).

**16.** 0 ∈ U and 0 ∈ W so 0 ∈ U ∩ W
   - If u, v ∈ U ∩ W then u + v ∈ U (U subspace) and u + v ∈ W
   - Likewise cu ∈ U ∩ W for scalars c
   - By the subspace test U ∩ W is a subspace.

**17.** (⟸) If U ⊆ W then U ∪ W = W, a subspace
   - (⟹) Suppose neither contains the other: pick u ∈ U \ W and w ∈ W \ U
   - If u + w ∈ U then w = (u + w) − u ∈ U, contradiction
   - Similarly, if u + w ∈ W then u = (u + w) − w ∈ W, contradiction
   - Therefore: u + w ∉ U ∪ W and the union is not closed under addition.

**18.** Put the vectors as columns of an n × (n + 1) matrix. A homogeneous system with more unknowns (n + 1) than equations (n) has a non-zero solution (Theorem 114.7), which is a non-trivial dependence.

**19.** a sin x + b cos x = 0 for all x
   - x = 0 gives b = 0, x = π/2 gives a = 0: independent
   - 3·(sin x) − 1·(3 sin x) = 0 is a non-trivial relation: dependent.

**20.** Computed in Example 114.2: x = (1, 0, 2, 0) + s(−2, 1, 0, 0) + t(−3, 0, −4, 1); two free parameters (n − r = 4 − 2).

**21.** The set {I₁ + I₂ + I₃ = 0} contains 0 and is closed under +, scalar × (as in Example 114.6): a subspace of dimension 3 − 1 = 2
   - Basis (1, −1, 0), (1, 0, −1) (or (−1, 1, 0), (−1, 0, 1))
   - With I₁ = 3, I₂ = −5: I₃ = −(3 − 5) = 2 A.

**22.** A vector a(1,0,0,1) + b(0,1,0,0) = c(0,1,0,0) + d(0,0,1,1) forces a = 0 (first coordinate), d = 0 (third), and then b = c: U ∩ W = span{(0,1,0,0)}, dim 1
   - dim U = dim W = 2
   - dim(U + W) = 2 + 2 − 1 = 3 (U + W = span{(1,0,0,1), (0,1,0,0), (0,0,1,1)}, independent) ✓.

**23.** Swapping rows or scaling a row (by c ≠ 0) obviously keeps the span of the rows
   - For Rᵢ → Rᵢ + cRⱼ the new row lies in the old row space, so the new row space ⊆ old
   - The operation Rᵢ → Rᵢ − cRⱼ undoes it, so old ⊆ new
   - Equality holds after every step.

**24.** Lemma 114.5 proved in the text
   - For the extension: (1,0,0) ∉ span (Example 114.16)
   - Adding it gives three independent vectors in ℝ³ which, by Theorem 114.9(b), form a basis.

**25.** Uniqueness is Theorem 114.6
   - If u = Σaᵢbᵢ and v = Σcᵢbᵢ then u + v = Σ(aᵢ + cᵢ)bᵢ so [u + v]_B has entries aᵢ + cᵢ, and kv = Σ(kcᵢ)bᵢ gives [kv]_B = k[v]_B (uniqueness of coordinates identifies them).

**26.** Over ℚ: a + b√2 = 0 with a, b ∈ ℚ forces b = 0 (else √2 rational), then a = 0
   - Over ℝ as scalars: (√2)·1 + (−1)·√2 = 0 is a non-trivial relation, since the scalar √2 is allowed — so {1, √2} is dependent
   - (The dimension of ℝ over itself is 1.)

**27.** If y = a cos x + b sin x then y″ = −y: it solves the equation
   - Conversely if y″ + y = 0, let z = y − y(0) cos x − y′(0) sin x, then z″ + z = 0, z(0) = 0, z′(0) = 0
   - Put E = z² + z′²
   - E′ = 2zz′ + 2z′z″ = 2z′(z + z″) = 0, so E is constant = E(0) = 0, giving z ≡ 0
   - Therefore: every solution is a cos x + b sin x with independent cos, sin (Example 114.14): dim 2.

**28.** ⎡a b / c −a⎤ = aH + bE + cF with H = ⎡1 0 / 0 −1⎤, E = E₁₂, F = E₂₁: dimension 3 (4 entries minus 1 condition). Closure is easy: trace(cA + dB) = c·tr A + d·tr B.

**29.** Not a subspace: the zero matrix is singular, so 0 is not in the set. Matrices with A² = 0: A = E₁₂ and B = E₂₁ both satisfy A² = 0 but (A + B)² = I ≠ 0: not closed under addition.

**30.** p = (x − 1)(x + 1)(a + bx) = (x² − 1)(a + bx). Basis {x² − 1, x³ − x}, dimension 2 (four coefficients, two independent conditions p(1) = 0, p(−1) = 0).

**31.** dim Row = 3; dim Col = 3; dim Null(A) = 7 − 3 = 4; dim Null(Aᵀ) = 5 − 3 = 2.

**32.** Suppose a(u + v) + b(v + w) + c(w + u) = 0
   - Collect: (a + c)u + (a + b)v + (b + c)w = 0 ⟹ a + c = a + b = b + c = 0 ⟹ a = b = c = 0 (subtract a + b = 0 from a + c = 0 to get c = b; with b + c = 0 this gives 2b = 0, so b = c = 0 and then a = 0)
   - Independent
   - Over a field with 1 + 1 = 0 the conclusion fails: (u + v) + (v + w) + (w + u) = 2(u + v + w) = 0 is a non-trivial relation
   - (This shows the division by 2 is essential.)
