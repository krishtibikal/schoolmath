# Chapter 87 — Relations and Functions (Advanced): Types, Composition and Inverses
*Grade 12 Precalculus*

## Learning Goals
By the end of this chapter you will be able to:
- Define a relation on a set as a subset of A × A and recognise empty, universal, reflexive, symmetric and transitive relations.
- Prove that a relation is an equivalence relation, and find its equivalence classes and the partition they form.
- Prove that a function is one-one (injective), onto (surjective) or bijective, using algebraic arguments and graphs, and count such functions on finite sets.
- Compose functions, prove that composition is associative but not commutative, and relate g∘f to the properties of f and g.
- Prove that a function is invertible exactly when it is bijective, find inverses, and prove (g∘f)⁻¹ = f⁻¹∘g⁻¹.
- Work with binary operations: commutativity, associativity, identity, inverses, and operation tables.

## Vocabulary
**relation**, **empty relation**, **universal relation**, **reflexive**, **symmetric**, **transitive**, **equivalence relation**, **equivalence class**, **partition**, **one-one (injective)**, **onto (surjective)**, **bijective**, **composition**, **identity function**, **invertible function**, **inverse function**, **binary operation**, **commutative**, **associative**, **identity element**, **inverse element**, **operation table**.

---

## 87.1 Relations on a Set
In Chapter 86 a relation from A to B was a subset of A × B. Here we study a **relation on a set A**: a subset R of A × A. We write aRb for (a, b) ∈ R.

Two extreme relations:
- **Empty relation**: R = ∅ (no element is related to any other).
- **Universal relation**: R = A × A (every element is related to every element).

Relations are visualised by **directed graphs** (digraphs): draw a dot for each element and an arrow from a to b whenever aRb. A relation on a set with n elements is any of the 2^(n²) subsets of A × A; for A = {1, 2, 3} there are 2⁹ = 512 relations.

### The three key properties
A relation R on A is
- **reflexive** if aRa for every a ∈ A (every dot has a loop);
- **symmetric** if aRb ⇒ bRa (every arrow comes with a return arrow);
- **transitive** if aRb and bRc ⇒ aRc (whenever you can go a → b → c, you can also go directly a → c).

![The three properties and what they look like](assets/ch087-types.svg)

**Example 87.1.** A = {1, 2, 3}, R = {(1, 1), (2, 2), (3, 3), (1, 2), (2, 1)}.
- Reflexive: all three loops are present ✓.
- Symmetric: (1, 2) and (2, 1) both present ✓.
- Transitive: the only chains are 1→2→1 (need (1,1) ✓), 2→1→2 (need (2,2) ✓), 1→1→2, 1→2→2 and so on; all required pairs are present ✓.
- Conclusion: R is an equivalence relation.

**Example 87.2.** On ℝ, define aRb iff a ≤ b. Reflexive (a ≤ a) ✓; transitive (a ≤ b ≤ c ⇒ a ≤ c) ✓; **not** symmetric (1 ≤ 2 but 2 ≰ 1).

**Example 87.3.** On ℕ, define aRb iff a divides b. Reflexive (a | a) ✓; transitive (a | b and b | c ⇒ a | c) ✓; not symmetric (2 | 6 but 6 ∤ 2).

**Example 87.4.** On ℝ, define aRb iff a < b. Not reflexive (a < a is false); not symmetric; transitive ✓.

**Example 87.5.** On the set of all lines in a plane: L₁ R L₂ iff L₁ ⟂ L₂.

- Not reflexive (a line is not perpendicular to itself).
- Symmetric ✓.
- Not transitive (if L₁ ⟂ L₂ and L₂ ⟂ L₃ then L₁ ∥ L₃, not perpendicular).
- By contrast, L₁ R L₂ iff L₁ ∥ L₂ (with a line parallel to itself) is reflexive, symmetric and transitive.

**Example 87.6.** On A = {1, 2, 3}, R = {(1, 2), (2, 1)} is symmetric but not reflexive (no loops) and not transitive ((1, 2), (2, 1) force (1, 1)).

- Adding the missing loops on 1, 2 and 3 gives Example 87.1.

**Example 87.7 (empty and universal).** On A = {1, 2, 3}: R = ∅ is symmetric and transitive **vacuously** but not reflexive.

- R = A × A is reflexive, symmetric and transitive: the universal relation is an equivalence relation.

**Example 87.8 (counting).** For |A| = n, a reflexive relation must contain the n pairs (a, a) and may or may not contain the other n² − n pairs, so there are 2^(n² − n) reflexive relations; for n = 3 that is 2⁶ = 64.

- A symmetric relation is determined by choosing, for each of the n(n + 1)/2 unordered pairs (including loops), whether to include it, so there are 2^(n(n+1)/2) symmetric relations (64 for n = 3).

---

## 87.2 Equivalence Relations and Equivalence Classes
A relation that is reflexive, symmetric **and** transitive is an **equivalence relation**. It captures the idea of "same in some respect": same parity, same remainder, same shape, same absolute value.

**Strategy to prove R is an equivalence relation:** prove the three properties separately. For reflexivity start with an arbitrary a; for symmetry assume aRb and derive bRa; for transitivity assume aRb and bRc and derive aRc. To show it is **not** one, exhibit a single counterexample to one of the properties.

**Example 87.9 (congruence modulo 3).** On ℤ define aRb iff 3 | (a − b).
- Reflexive: a − a = 0 is divisible by 3.
- Symmetric: if 3 | (a − b) then 3 | (b − a) = −(a − b).
- Transitive: if 3 | (a − b) and 3 | (b − c) then 3 | [(a − b) + (b − c)] = a − c.
- Conclusion: R is an equivalence relation.

**Equivalence class.** For a ∈ A the class of a is [a] = {x ∈ A : xRa}. In Example 87.9:
[0] = {…, −6, −3, 0, 3, 6, …}, [1] = {…, −5, −2, 1, 4, 7, …}, [2] = {…, −4, −1, 2, 5, 8, …}.

![Equivalence classes of congruence mod 3](assets/ch087-classes.svg)

**Theorem (equivalence relations ⇔ partitions).** The equivalence classes of an equivalence relation on A are non-empty, pairwise disjoint and their union is A — i.e. they **partition** A. Conversely, any partition of A defines an equivalence relation (aRb iff a and b lie in the same part).

*Proof sketch.* a ∈ [a] by reflexivity, so classes are non-empty and cover A. Suppose [a] ∩ [b] ≠ ∅, say c is in both: cRa and cRb. By symmetry aRc, and transitivity gives aRb. Then for any x with xRa we get xRb, so [a] ⊆ [b], and by symmetry [b] ⊆ [a]. So two classes are either equal or disjoint. ∎

**Example 87.10 (digraph).** On {1, 2, 3, 4} let aRb iff a and b have the same parity.

- The digraph has loops everywhere, arrows both ways between 1 and 3 and between 2 and 4, and no arrows between odd and even.
- Classes: {1, 3} and {2, 4}.

![Digraph of "same parity"](assets/ch087-digraph.svg)

**Example 87.11.** On ℝ define aRb iff |a| = |b|.

- Equivalence relation; [3] = {3, −3}, [0] = {0}.
- Every class except [0] has two elements.

**Example 87.12 (ordered pairs).** On A = ℕ × ℕ define (a, b) R (c, d) iff ad = bc. 
- Reflexive: ab = ba ✓.
- Symmetric: ad = bc ⇒ cb = da ✓.
- Transitive: suppose (a, b)R(c, d) and (c, d)R(e, f), i.e. ad = bc and cf = de. Multiply: ad · cf = bc · de, so af = be (cancel cd, which is nonzero). Hence (a, b)R(e, f) ✓.

Each class is a "fraction": the class of (1, 2) is {(1, 2), (2, 4), (3, 6), …} — the rational number ½. Equivalence relations are how the rationals are built from the integers.

**Example 87.13 (not an equivalence relation).** On ℤ let aRb iff a − b is a prime: this fails reflexivity (a − a = 0 is not prime).

- On ℝ let aRb iff |a − b| ≤ 1: reflexive and symmetric, but not transitive (0 R 1 and 1 R 2 but |0 − 2| = 2 > 1).

**Example 87.14 (smallest equivalence containing a pair).** On {1, 2, 3} the smallest equivalence relation containing (1, 2) is {(1,1), (2,2), (3,3), (1,2), (2,1)}.

**Example 87.15 (counting).** The number of equivalence relations on a set equals the number of its partitions (the Bell numbers 1, 2, 5, 15, 52, …): 5 on a 3-element set, 15 on a 4-element set.

- For {1, 2, 3} the five partitions are {1}{2}{3}, {1,2}{3}, {1,3}{2}, {2,3}{1} and {1,2,3}.

---

## 87.3 One-One, Onto and Bijective Functions
A function f: A → B assigns exactly one element of B to each element of A. A is the **domain**, B the **codomain**, and {f(a)} the **range** ⊆ B.

- **One-one (injective):** f(x₁) = f(x₂) ⇒ x₁ = x₂ (distinct inputs give distinct outputs). On a graph: every horizontal line meets the graph at most once.
- **Onto (surjective):** every y ∈ B equals f(x) for some x ∈ A (range = codomain). On a graph: every horizontal line through the codomain meets the graph at least once.
- **Bijective:** both. A bijection pairs elements of A and B perfectly.

![One-one and onto tests on graphs](assets/ch087-graphs.svg)

Whether a function is one-one or onto depends on its **domain and codomain**, not just on the formula.

**Proof techniques.**
- One-one: assume f(x₁) = f(x₂) and derive x₁ = x₂. To disprove, give x₁ ≠ x₂ with the same image.
- Onto: take arbitrary y in the codomain, solve y = f(x) for x, and check that x lies in the domain. To disprove, exhibit a y with no preimage.

**Example 87.16.** f: ℝ → ℝ, f(x) = 3x + 5.

- One-one: 3x₁ + 5 = 3x₂ + 5 ⇒ x₁ = x₂.
- Onto: given y, x = (y − 5)/3 ∈ ℝ satisfies f(x) = y. **Bijective.**

**Example 87.17.** f: ℝ → ℝ, f(x) = x².

- Not one-one (f(2) = f(−2) = 4).
- Not onto (−1 has no preimage).
- Restrictions: f: ℝ → [0, ∞) is onto and f: [0, ∞) → ℝ is one-one; f: [0, ∞) → [0, ∞) is bijective.

**Example 87.18.** f: ℕ → ℕ, f(n) = 2n.

- One-one ✓ (2n₁ = 2n₂).
- Not onto (1 has no preimage).
- f: ℤ → ℤ, f(x) = x³ is one-one but not onto (2 is not a cube of an integer).
- f: ℝ → ℝ, f(x) = x³ is bijective.

**Example 87.19.** f: ℝ → ℝ, f(x) = |x|: neither (f(1) = f(−1); −1 is not attained). f: ℝ → [−1, 1], f(x) = sin x: onto, not one-one (sin 0 = sin π).

**Example 87.20 (a Möbius function).** f: ℝ − {3} → ℝ − {2}, f(x) = (2x + 1)/(x − 3).
One-one: (2x₁ + 1)(x₂ − 3) = (2x₂ + 1)(x₁ − 3) ⇒ 2x₁x₂ − 6x₁ + x₂ − 3 = 2x₁x₂ − 6x₂ + x₁ − 3 ⇒ −7x₁ = −7x₂ ⇒ x₁ = x₂.
Onto: y(x − 3) = 2x + 1 ⇒ x(y − 2) = 3y + 1 ⇒ x = (3y + 1)/(y − 2), defined since y ≠ 2, and x ≠ 3 (otherwise 3y − 6 = 3y + 1, impossible). Bijective, with inverse f⁻¹(y) = (3y + 1)/(y − 2).

**Example 87.21 (piecewise).** f: ℝ → ℝ with f(x) = x + 1 for x ≥ 0 and f(x) = x − 1 for x < 0.

- The values are ≥ 1 for x ≥ 0 and < −1 for x < 0, so f is one-one, but not onto: no x has f(x) = 0.

### Counting functions between finite sets
If |A| = m and |B| = n:
- all functions: nᵐ;
- one-one functions: n(n − 1)…(n − m + 1) (zero if m > n);
- bijections (m = n): n!;
- onto functions: Σₖ (−1)ᵏ C(n, k)(n − k)ᵐ (inclusion–exclusion).
A one-one function between finite sets of equal size is automatically onto, and vice versa (this fails for infinite sets: n ↦ 2n on ℕ).

**Example 87.22.** A = {1, 2, 3}, B = {a, b}: 2³ = 8 functions; none is one-one (pigeonhole); onto functions: 8 − 2 = 6.

- From B to A, 3² = 9 functions, 3 × 2 = 6 one-one, none onto.

**Example 87.23.** For A = {1, 2, 3} and B = {1, 2, 3, 4}: functions 4³ = 64, one-one 4·3·2 = 24, onto 0.

---

## 87.4 Composition of Functions
For f: A → B and g: B → C the **composition** g∘f: A → C is (g∘f)(x) = g(f(x)): apply f first.

![Composition g∘f](assets/ch087-compose.svg)

**Example 87.24.** f(x) = 2x + 3, g(x) = x² on ℝ.

- (g∘f)(x) = (2x + 3)², (f∘g)(x) = 2x² + 3.
- At x = 2: g∘f = 49, f∘g = 11.
- Composition is **not commutative**; in fact f∘g may not even be defined.

**Theorem 1 (associativity).** h∘(g∘f) = (h∘g)∘f. *Proof.* Both send x to h(g(f(x))). ∎

**Theorem 2.** (a) If f and g are one-one then g∘f is one-one. (b) If f and g are onto then g∘f is onto. Hence the composition of bijections is a bijection. (c) If g∘f is one-one then f is one-one. (d) If g∘f is onto then g is onto.

*Proof of (a).* g(f(x₁)) = g(f(x₂)) ⇒ f(x₁) = f(x₂) (g one-one) ⇒ x₁ = x₂ (f one-one). *Proof of (c).* If f(x₁) = f(x₂) then g(f(x₁)) = g(f(x₂)), so x₁ = x₂. ∎

The converses of (a) and (b) are false: if g∘f is one-one, g need not be one-one. Take f: {1} → {a, b}, f(1) = a, and g: {a, b} → {x}, g = constant x: g∘f is one-one but g is not.

**Identity function.** I_A(x) = x. Then f∘I_A = I_B∘f = f.

**Example 87.25.** f: ℝ → ℝ, f(x) = |x|, g(x) = [x]: (f∘g)(−1.5) = |[−1.5]| = |−2| = 2 and (g∘f)(−1.5) = [1.5] = 1. Different.

**Example 87.26.** f(x) = x + 1, g(x) = x² and h(x) = 3x on ℝ. (h∘g∘f)(x) = 3(x + 1)². 

---

## 87.5 Invertible Functions
f: A → B is **invertible** if there exists g: B → A with g∘f = I_A and f∘g = I_B. Then g is the **inverse** of f, written f⁻¹.

**Theorem 3.** f is invertible ⟺ f is bijective.
*Proof.* (⇒) Suppose g is an inverse. If f(x₁) = f(x₂), apply g: x₁ = x₂, so f is one-one. For any y ∈ B, y = f(g(y)), so f is onto. (⇐) If f is bijective, every y has exactly one x with f(x) = y; define g(y) = x. Then g(f(x)) = x and f(g(y)) = y. ∎

**Uniqueness.** The inverse is unique: if g₁ and g₂ are both inverses of f then g₁ = g₁∘(f∘g₂) = (g₁∘f)∘g₂ = g₂.

**Finding inverses:** write y = f(x), solve for x in terms of y, swap names. Graphically, the graph of f⁻¹ is the reflection of the graph of f in the line y = x.

**Example 87.27.** f: ℝ → ℝ, f(x) = 3x + 5 has inverse f⁻¹(y) = (y − 5)/3.

**Example 87.28.** f: [0, ∞) → [4, ∞), f(x) = x² + 4. One-one and onto, with f⁻¹(y) = √(y − 4).

**Example 87.29 (a function that is its own inverse).** f(x) = (4x + 3)/(6x − 4), x ≠ 2/3.

- Compute f(f(x)) = [4(4x + 3)/(6x − 4) + 3] / [6(4x + 3)/(6x − 4) − 4] = (16x + 12 + 18x − 12)/(24x + 18 − 24x + 16) = 34x/34 = x. So f∘f = I and f⁻¹ = f.

**Example 87.30 (restricting a domain to get an inverse).** f(x) = x² on ℝ is not invertible; the restriction to [0, ∞) is, with inverse √x. The restriction to (−∞, 0] has inverse −√x.

**Theorem 4.** If f: A → B and g: B → C are bijections then g∘f is a bijection and **(g∘f)⁻¹ = f⁻¹∘g⁻¹** (socks-and-shoes: undo the last step first).
*Proof.* (f⁻¹∘g⁻¹)∘(g∘f) = f⁻¹∘(g⁻¹∘g)∘f = f⁻¹∘f = I_A and similarly on the other side. ∎

**Example 87.31.** f(x) = 2x + 3 and g(x) = x³ on ℝ.

- (g∘f)(x) = (2x + 3)³, so (g∘f)⁻¹(y) = (∛y − 3)/2.
- Compare: f⁻¹(g⁻¹(y)) = (∛y − 3)/2 ✓.

---

## 87.6 Binary Operations
A **binary operation** * on a set A is a function *: A × A → A. The key requirement is **closure**: a * b must lie in A. For example, + and × are binary operations on ℕ, but subtraction is not (2 − 5 ∉ ℕ) and division is not a binary operation on ℤ.

Let * be a binary operation on A. It is
- **commutative** if a * b = b * a for all a, b;
- **associative** if (a * b) * c = a * (b * c) for all a, b, c;
- has an **identity element** e if a * e = e * a = a for all a;
- gives an **inverse** of a, when e exists, if there is b with a * b = b * a = e.

**Theorem.** The identity, if it exists, is unique: if e and e′ are identities, e = e * e′ = e′. In an associative operation the inverse of an element is unique.

**Example 87.32.** On ℤ, a * b = a − b. Not commutative (3 − 5 ≠ 5 − 3), not associative ((8 − 3) − 2 = 3 but 8 − (3 − 2) = 7).

- There is a right identity 0 (a − 0 = a) but 0 − a ≠ a, so no two-sided identity.

**Example 87.33.** On ℝ, a * b = a + b + ab.

- Commutative ✓.
- Associative: (a * b) * c = a + b + ab + c + (a + b + ab)c = a + b + c + ab + ac + bc + abc, and a * (b * c) gives the same ✓.
- Identity: a * e = a + e + ae = a ⇒ e(1 + a) = 0 ⇒ e = 0.
- Inverse of a ≠ −1: a * b = 0 ⇒ b = −a/(1 + a).
- Check with a = 2, b = −2/3: 2 − 2/3 − 4/3 = 0 ✓. Indeed 1 + a * b = (1 + a)(1 + b), which explains everything.

**Example 87.34.** On ℝ⁺ (positive reals), a * b = ab/4.

- Commutative and associative ((ab/4)c/4 = abc/16 = a(bc/4)/4).
- Identity e: ae/4 = a ⇒ e = 4.
- Inverse of a: ab/4 = 4 ⇒ b = 16/a, so the inverse of 2 is 8 (2·8/4 = 4 ✓).

**Example 87.35 (operation tables).** On ℤ₄ = {0, 1, 2, 3} define a ⊕ b as the remainder of a + b upon division by 4.

| ⊕ | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | 0 | 1 | 2 | 3 |
| 1 | 1 | 2 | 3 | 0 |
| 2 | 2 | 3 | 0 | 1 |
| 3 | 3 | 0 | 1 | 2 |

The table is symmetric about the main diagonal (commutative). The identity is 0 (its row and column repeat the headings). Every element has an inverse: 0 ↔ 0, 1 ↔ 3, 2 ↔ 2. In multiplication mod n, a has an inverse exactly when gcd(a, n) = 1: the invertible elements of ℤ₆ are {1, 5} and of ℤ₁₂ are {1, 5, 7, 11}; mod 7 every nonzero element is invertible (3 · 5 = 15 ≡ 1).

**Example 87.36 (counting).** A set with n elements has n^(n²) binary operations (fill each cell of the n × n table with one of n values) and n^(n(n+1)/2) commutative ones (fill only the cells on or above the diagonal).

- For n = 2: 16 operations, 8 commutative.
- For n = 3: 19683 and 729.

**Example 87.37 (min as an operation).** On ℕ, a * b = min(a, b).

- Commutative, associative, no identity in ℕ (there is no largest element), idempotent (a * a = a).

---

## Common Mistakes
1. Checking reflexivity, symmetry and transitivity only for the elements in R rather than for every element of A (for example "R = {(1,2),(2,1)} is transitive because I found no problem" — but (1,2),(2,1) force (1,1)).
2. Believing symmetry and transitivity imply reflexivity ("aRb ⇒ bRa ⇒ aRa"). This argument needs some b with aRb; R = ∅ on a nonempty set is symmetric and transitive but not reflexive, as is R = {(1, 2), (2, 1), (1, 1), (2, 2)} on {1, 2, 3} (3 has no loop).
3. Calling a function "not one-one" without a pair, or "onto" without checking that the preimage lies in the **domain**.
4. Forgetting that one-one and onto depend on the domain and codomain: x² is not one-one on ℝ but is one-one on [0, ∞).
5. Writing (g∘f)⁻¹ = g⁻¹∘f⁻¹ (wrong order).
6. Reading g∘f as "g then f". It means apply f first.
7. Confusing the inverse function f⁻¹ with the reciprocal 1/f.
8. Declaring an operation "closed" without checking the whole domain (division on ℤ, subtraction on ℕ).

---

## Practice Sets

### Level A — Skills
1. Let A = {1, 2, 3}. Determine whether R = {(1,1), (2,2), (3,3), (1,2)} is reflexive, symmetric, transitive.
2. On ℝ, aRb iff a ≤ b. Which of the three properties hold?
3. On ℕ, aRb iff a divides b. Which properties hold?
4. Show that aRb iff 3 | (a − b) is an equivalence relation on ℤ and list the three classes.
5. Show that aRb iff |a| = |b| is an equivalence relation on ℝ. Find [3] and [0].
6. On the set of lines in a plane, "L₁ ⟂ L₂" — which properties hold? What about "L₁ ∥ L₂"?
7. Determine whether f: ℝ → ℝ, f(x) = 3x + 5 is one-one, onto.
8. Is f: ℝ → ℝ, f(x) = x² one-one? onto? What about f: ℝ → [0, ∞) and f: [0, ∞) → [0, ∞)?
9. Is f: ℕ → ℕ, f(n) = 2n one-one? onto?
10. Is f: ℤ → ℤ, f(x) = x³ one-one? onto?
11. Is f: ℝ → ℝ, f(x) = |x| one-one? onto? And f(x) = sin x on ℝ → [−1, 1]?
12. If f(x) = 2x + 3 and g(x) = x², find g∘f and f∘g. Evaluate both at 2.
13. Find f⁻¹ for f: ℝ → ℝ, f(x) = 3x + 5, and for f: [0, ∞) → [4, ∞), f(x) = x² + 4.
14. For the operation a * b = a − b on ℤ, test commutativity and associativity.
15. Write the operation table of addition mod 4 and find the identity and inverses.

### Level B — Applications
16. Prove that (a, b)R(c, d) iff ad = bc is an equivalence relation on ℕ × ℕ and find the class of (1, 2).
17. Let R be the relation on {1, 2, 3, 4} with aRb iff a and b have the same parity. Draw the digraph and list the classes.
18. Show that f: ℝ − {3} → ℝ − {2}, f(x) = (2x + 1)/(x − 3) is bijective and find f⁻¹.
19. For f(x) = (4x + 3)/(6x − 4), x ≠ 2/3, show f∘f = I and hence f⁻¹ = f.
20. Prove that a * b = a + b + ab on ℝ is commutative and associative; find the identity and the inverse of a ≠ −1.
21. On ℝ define a * b = ab/4. Find the identity and the inverse of 2.
22. How many functions, one-one functions and onto functions are there from {1, 2, 3} to {a, b}?
23. How many functions and one-one functions from {1, 2, 3} to {1, 2, 3, 4}?
24. How many binary operations and commutative binary operations are there on a 3-element set?
25. For f(x) = 2x + 3 and g(x) = x³ on ℝ, find (g∘f)⁻¹ and verify it equals f⁻¹∘g⁻¹.
26. List all the equivalence relations on {1, 2, 3}.
27. Find the invertible elements of multiplication mod 6 and mod 12.
28. Show f: ℝ → ℝ defined by f(x) = x + 1 for x ≥ 0 and x − 1 for x < 0 is one-one but not onto.

### Level C — Challenge / HOTS
29. Prove: if g∘f is one-one, then f is one-one; if g∘f is onto, then g is onto. Give examples to show g need not be one-one and f need not be onto.
30. Prove that f is invertible iff it is one-one and onto.
31. Prove (g∘f)⁻¹ = f⁻¹∘g⁻¹ for bijections f and g.
32. Prove that the relation "same remainder when divided by n" is an equivalence relation, and that the equivalence classes partition ℤ into n classes.
33. Show that if R is symmetric and transitive and every element is related to at least one element, then R is reflexive. Why does it fail without that extra hypothesis?
34. Show that aRb iff |a − b| ≤ 1 on ℝ is reflexive and symmetric but not transitive.
35. A function f: A → A satisfies f∘f = f. Prove that if f is one-one or onto, then f is the identity.
36. Let A = {1, 2, 3} and R = {(1, 2), (2, 1)}. Find the smallest equivalence relation containing R.
37. How many onto functions are there from a 4-element set to a 3-element set? To a 2-element set?
38. Prove that in an associative operation with identity e, an element has at most one inverse.

---

## Chapter Summary
- A relation on A is a subset of A × A. Reflexive: aRa. Symmetric: aRb ⇒ bRa. Transitive: aRb, bRc ⇒ aRc. An equivalence relation has all three.
- Equivalence classes partition the set, and partitions give equivalence relations.
- One-one: f(x₁) = f(x₂) ⇒ x₁ = x₂. Onto: range = codomain. Bijective: both. These depend on domain and codomain.
- Counting: nᵐ functions, n!/(n − m)! one-one, n! bijections when m = n; n^(n²) binary operations.
- g∘f applies f first; composition is associative, not commutative; compositions of bijections are bijections.
- f is invertible ⟺ f is bijective; (g∘f)⁻¹ = f⁻¹∘g⁻¹.
- A binary operation needs closure; check commutativity, associativity, identity, inverses; use operation tables for finite sets.

---

## Answer Key
1. Reflexive ✓. Not symmetric ((1, 2) ∈ R but (2, 1) ∉ R). Transitive ✓ (checking all chains: (1,1),(1,2) → (1,2) ✓ etc.).
2. Reflexive and transitive; not symmetric.
3. Reflexive, transitive; not symmetric.
4. See Example 87.9. Classes [0], [1], [2] (numbers with remainder 0, 1, 2 mod 3).
5. Reflexive (|a| = |a|), symmetric, transitive (equalities of numbers). [3] = {3, −3}; [0] = {0}.
6. Perpendicular: symmetric only. Parallel (a line parallel to itself): reflexive, symmetric, transitive, hence an equivalence.
7. One-one and onto (bijective).
8. ℝ → ℝ: neither (f(2) = f(−2); −1 not attained). ℝ → [0, ∞): onto, not one-one. [0, ∞) → [0, ∞): bijective.
9. One-one; not onto (odd numbers are missed).
10. One-one; not onto (2 is not a perfect cube in ℤ).
11. |x|: neither. sin x: ℝ → [−1, 1] onto, not one-one.
12. g∘f = (2x + 3)², f∘g = 2x² + 3. At 2: 49 and 11.
13. f⁻¹(y) = (y − 5)/3; f⁻¹(y) = √(y − 4).
14. Not commutative (3 − 5 ≠ 5 − 3). Not associative ((8 − 3) − 2 = 3, 8 − (3 − 2) = 7).
15. See the table in Example 87.35. Identity 0; inverses 0, 3, 2, 1 for 0, 1, 2, 3.
16. Reflexive: ab = ba. Symmetric: ad = bc ⇒ cb = da. Transitive: ad = bc and cf = de ⇒ adcf = bcde ⇒ af = be. [(1, 2)] = {(k, 2k) : k ∈ ℕ}.
17. Loops on 1, 2, 3, 4; arrows both ways between 1, 3 and between 2, 4. Classes {1, 3} and {2, 4}.
18. See Example 87.20. f⁻¹(y) = (3y + 1)/(y − 2).
19. See Example 87.29 (the computation gives x).
20. Commutative from the symmetry of the formula; associativity: both sides equal a + b + c + ab + bc + ca + abc; identity 0; inverse −a/(1 + a). (Using 1 + a * b = (1 + a)(1 + b).)
21. Identity 4; inverse of 2 is 8 (generally 16/a).
22. 8 functions; 0 one-one; 6 onto.
23. 64 functions; 24 one-one.
24. 3⁹ = 19683 binary operations; 3⁶ = 729 commutative ones.
25. g∘f = (2x + 3)³; (g∘f)⁻¹(y) = (∛y − 3)/2; f⁻¹(y) = (y − 3)/2, g⁻¹(y) = ∛y, f⁻¹(g⁻¹(y)) = (∛y − 3)/2 ✓.
26. Five: {(1,1),(2,2),(3,3)} (identity); the identity plus {(1,2),(2,1)}; the identity plus {(1,3),(3,1)}; the identity plus {(2,3),(3,2)}; and the universal relation A × A.
27. Mod 6: {1, 5}. Mod 12: {1, 5, 7, 11}. These are the residues coprime to the modulus.
28. For x ≥ 0, f(x) = x + 1 ≥ 1; for x < 0, f(x) = x − 1 < −1. Distinct inputs on the same branch give distinct outputs, and the branches have disjoint ranges ([1, ∞) and (−∞, −1)), so f is one-one. The values in (−1, 1) (e.g. 0) are never attained, so f is not onto.
29. If f(x₁) = f(x₂) then g(f(x₁)) = g(f(x₂)), so x₁ = x₂. If g∘f is onto C, every c = g(f(x)) is g of something. Examples: f: {1} → {a, b}, f(1) = a, g constant — g∘f is one-one but g is not; f: {1} → {a, b} and g: {a, b} → {1}, g(a) = g(b) = 1 gives g∘f onto while f is not onto.
30. See Theorem 3.
31. See Theorem 4.
32. Same proof as Example 87.9 with n; the remainders 0, …, n − 1 give n classes.
33. Take a ∈ A; choose b with aRb. Symmetry gives bRa; transitivity on aRb, bRa gives aRa. Without the "related to something" hypothesis, R = ∅ on a nonempty set is symmetric and transitive but not reflexive.
34. Reflexive: |a − a| = 0 ≤ 1; symmetric: |a − b| = |b − a|. Not transitive: 0 R 1 and 1 R 2 but |0 − 2| = 2 > 1.
35. If f is one-one: f(f(x)) = f(x) ⇒ f(x) = x. If f is onto: for any y there is x with f(x) = y; then f(y) = f(f(x)) = f(x) = y. So f = identity either way.
36. Add the missing reflexive pairs (1,1), (2,2) and (3,3): {(1,1), (2,2), (3,3), (1,2), (2,1)}.
37. To a 3-element set: 36; to a 2-element set: 14 (inclusion–exclusion: 2⁴ − 2 = 14; 3⁴ − 3·2⁴ + 3 = 36).
38. If b and c are both inverses of a: b = b * e = b * (a * c) = (b * a) * c = e * c = c. ∎
