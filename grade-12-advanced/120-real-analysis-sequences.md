# Chapter 120 — Real Analysis I: Sequences and Completeness

*Grade 12+ Advanced · Real Analysis*

In calculus courses (Chapters 99–105) you *computed* limits, derivatives, integrals and sums of series. You were told they work. This chapter and the next explain **why they work**. The central idea is a single property of the real numbers, **completeness**: the real line has no gaps. Every limit theorem of calculus rests on it, and we will see exactly where.

## Learning Goals

- State the ordered-field axioms and derive basic inequalities from them.
- Define supremum and infimum; state the Completeness Axiom; prove the Archimedean property and the density of ℚ in ℝ.
- Write and use the ε–N definition of the limit of a sequence; prove limits directly from the definition.
- Prove the limit laws (uniqueness, boundedness, sum, product, quotient, order, squeeze).
- Prove the Monotone Convergence Theorem, the Bolzano–Weierstrass Theorem, and the equivalence of Cauchy and convergent sequences in ℝ.
- Define convergence of a series and prove the divergence test, comparison tests, the integral test, Cauchy condensation, the ratio and root tests, the alternating series test, and the absolute convergence test.

## Vocabulary

| Term | Meaning |
|---|---|
| Field | A set with + and × satisfying the nine algebraic axioms |
| Ordered field | A field with a positivity/order relation compatible with + and × |
| Upper bound (lower bound) | A number M with x ≤ M (x ≥ M) for all x in the set |
| Supremum, sup S (least upper bound, l.u.b.) | The smallest upper bound of S |
| Infimum, inf S (greatest lower bound, g.l.b.) | The largest lower bound of S |
| Completeness Axiom (l.u.b. property) | Every nonempty set bounded above has a supremum in ℝ |
| Archimedean property | For every real x there is a natural number n > x |
| Sequence | A function a : ℕ → ℝ, written (aₙ) |
| Convergent | aₙ → L: for every ε > 0 there is N with \|aₙ − L\| < ε for all n ≥ N |
| Bounded | \|aₙ\| ≤ M for all n |
| Monotone | Increasing (aₙ ≤ aₙ₊₁ for all n) or decreasing |
| Subsequence | (a_{nₖ}) with n₁ < n₂ < … |
| Cauchy sequence | For every ε > 0 there is N with \|aₘ − aₙ\| < ε for all m, n ≥ N |
| Series Σ aₙ | The sequence of partial sums Sₙ = a₁ + … + aₙ |
| Absolutely / conditionally convergent | Σ\|aₙ\| converges / Σaₙ converges but Σ\|aₙ\| diverges |

---

## 120.1 The ordered field axioms

You have used the real numbers since Grade 6, but never asked *what they are*. Analysis starts by listing exactly what we assume; everything else is then a theorem.

**Field axioms.** ℝ has two operations, addition and multiplication, such that for all a, b, c:

1. a + b = b + a and ab = ba (commutativity)
2. (a + b) + c = a + (b + c) and (ab)c = a(bc) (associativity)
3. a(b + c) = ab + ac (distributivity)
4. There are elements 0 and 1 ≠ 0 with a + 0 = a and a · 1 = a (identities)
5. Every a has an additive inverse −a with a + (−a) = 0
6. Every a ≠ 0 has a multiplicative inverse a⁻¹ with a · a⁻¹ = 1

**Order axioms.** There is a subset P ("positive numbers") such that
(O1) for each a exactly one holds: a ∈ P, a = 0, −a ∈ P (trichotomy);
(O2) a, b ∈ P ⇒ a + b ∈ P and ab ∈ P.
Define a < b to mean b − a ∈ P, and a ≤ b to mean a < b or a = b.

ℚ satisfies all of these axioms too. What separates ℝ from ℚ is **one more axiom**, introduced in 120.2.

### Consequences (theorems, not assumptions)

**Theorem 120.1.** In an ordered field, for all a, b, c:
(a) a · 0 = 0.  (b) (−1)a = −a.  (c) a² ≥ 0, with a² > 0 if a ≠ 0.  (d) 1 > 0.  (e) a < b ⇒ a + c < b + c.  (f) a < b and c > 0 ⇒ ac < bc; if c < 0 then ac > bc.

*Proof.* (a) a·0 = a(0 + 0) = a·0 + a·0. Add −(a·0) to both sides: 0 = a·0.
(b) a + (−1)a = (1 + (−1))a = 0·a = 0, so (−1)a is the additive inverse of a. (Inverses are unique: if x and y both work, x = x + (a + y) = (x + a) + y = y.)
(c) If a ∈ P then a² = a·a ∈ P by (O2). If −a ∈ P, then a² = (−a)(−a) ∈ P since (−1)(−1)a² = a². If a = 0 then a² = 0.
(d) 1 = 1² and 1 ≠ 0, so 1 > 0 by (c).
(e) (b + c) − (a + c) = b − a ∈ P.
(f) If c ∈ P, bc − ac = (b − a)c ∈ P. If −c ∈ P then ac − bc = (b − a)(−c) ∈ P. ∎

Notice how short "obvious" facts such as 1 > 0 are once you have the axioms; "obvious" is exactly what analysis refuses to take for granted.

**Absolute value.** |a| = a if a ≥ 0 and |a| = −a if a < 0. The two facts used constantly:

- **Triangle inequality:** |a + b| ≤ |a| + |b|.
- **Reverse triangle inequality:** ||a| − |b|| ≤ |a − b|.
- |x − c| < ε ⇔ c − ε < x < c + ε.

*Proof of the triangle inequality.* −|a| ≤ a ≤ |a| and −|b| ≤ b ≤ |b|. Adding: −(|a| + |b|) ≤ a + b ≤ |a| + |b|, which says |a + b| ≤ |a| + |b|. For the reverse form, |a| = |(a − b) + b| ≤ |a − b| + |b|, so |a| − |b| ≤ |a − b|; swap roles of a and b for the other half. ∎

**Example 120.1 (Inequality from axioms).** Prove that for all real a, b: ab ≤ (a² + b²)/2.

*Solution.*

- (a − b)² ≥ 0 by Theorem 120.1(c)
- Expanding, a² − 2ab + b² ≥ 0, so 2ab ≤ a² + b², and dividing by 2 > 0 gives the claim
- Equality holds iff a = b. ∎

**Example 120.2 (No smallest positive number).** Prove there is no smallest positive real number.

*Solution.*

- Suppose x > 0
- Next: 2 = 1 + 1 > 0, so 2⁻¹ > 0 (if 2⁻¹ were negative, 1 = 2·2⁻¹ would be negative)
- Therefore: x/2 > 0, and x/2 < x because x − x/2 = x/2 > 0
- Therefore: no positive x is smallest. ∎

---

## 120.2 Supremum, infimum and the Completeness Axiom

**Definition.** Let S ⊆ ℝ be nonempty. A number M is an *upper bound* of S if s ≤ M for all s ∈ S. S is *bounded above* if it has an upper bound. The **supremum** of S, written sup S, is the *least* upper bound: (i) sup S is an upper bound of S, and (ii) if M is any upper bound then sup S ≤ M. Infimum (greatest lower bound) is defined symmetrically.

If sup S ∈ S it is called the **maximum**. The supremum may or may not belong to the set.

![Supremum and infimum of (1,4) ∪ {6}](assets/ch120-sup-inf.svg)

**An ε-characterization (used constantly).** A number M is sup S if and only if (i) M is an upper bound of S, and (ii) for every ε > 0 there exists s ∈ S with s > M − ε.

*Proof.* (⇒) If no s exceeds M − ε, then M − ε would be a smaller upper bound, contradicting minimality. (⇐) If M′ < M were an upper bound, take ε = M − M′ > 0; some s ∈ S has s > M − ε = M′, contradiction. ∎

### The Completeness Axiom

> **(C) Every nonempty subset of ℝ that is bounded above has a supremum in ℝ.**

This is what ℚ lacks. Let S = {q ∈ ℚ : q² < 2}. In ℚ, S is bounded above (by 2) but its set of upper bounds {q ∈ ℚ : q > 0, q² > 2} has no smallest element — the "least" would be √2, which is irrational. ℚ has a *hole* at √2; ℝ does not.

**Theorem 120.2 (infima).** Every nonempty set bounded below has an infimum.

*Proof.* Let S be bounded below, and let −S = {−s : s ∈ S}. Then −S is nonempty and bounded above, so m = sup(−S) exists. Then −m is a lower bound of S and any larger lower bound would give a smaller upper bound of −S; thus inf S = −m. ∎

**Theorem 120.3 (Archimedean property).** For every real x there is a natural number n with n > x. Equivalently, ℕ is not bounded above in ℝ.

*Proof.* Suppose ℕ were bounded above. By (C), s = sup ℕ exists. By the ε-characterization with ε = 1 there is n ∈ ℕ with n > s − 1. Then n + 1 > s with n + 1 ∈ ℕ, contradicting that s is an upper bound. ∎

**Corollary 120.4.** (a) For every ε > 0 there is n ∈ ℕ with 1/n < ε. (b) inf{1/n : n ∈ ℕ} = 0.

*Proof.* (a) Apply Theorem 120.3 to x = 1/ε: n > 1/ε ⇒ 1/n < ε. (b) 0 is a lower bound; by (a) no ε > 0 is a lower bound. ∎

**Theorem 120.5 (Density of ℚ).** Between any two reals a < b there is a rational number.

*Proof.* Pick n with n > 1/(b − a), so nb − na > 1. Let m be the least integer greater than na (exists by Archimedean property and well-ordering applied to the integers above na). Then m − 1 ≤ na < m, so na < m ≤ na + 1 < nb. Divide by n: a < m/n < b. ∎

**Example 120.3 (Finding sup and inf).** Find sup and inf of (a) A = {1 − 1/n : n ∈ ℕ}, (b) B = {x ∈ ℝ : x² < 2}.

*Solution.*

- (a) Each element is 0, 1/2, 2/3, 3/4, … 
- Since 1 − 1/n < 1, 1 is an upper bound
- Given ε > 0, choose n > 1/ε, then 1 − 1/n > 1 − ε
- By the ε-characterization sup A = 1, which is not in A
- The minimum is 0 (n = 1), so inf A = min A = 0.

(b) B = (−√2, √2); sup B = √2 ∉ B and inf B = −√2 ∉ B. (To prove sup B = √2 directly from the axiom, show 2 has a square root in ℝ — see Problem 14.)

**Example 120.4 (Sup of a sum).** If A, B are nonempty and bounded above, then sup(A + B) = sup A + sup B, where A + B = {a + b : a ∈ A, b ∈ B}.

*Solution.*

- Let α = sup A, β = sup B
- Every a + b ≤ α + β, so α + β is an upper bound
- Given ε > 0, pick a > α − ε/2 and b > β − ε/2, then a + b > α + β − ε
- By the ε-characterization sup(A + B) = α + β. ∎

![Epsilon-N definition](assets/ch120-epsilon-N.svg)

---

## 120.3 Sequences and the ε–N definition of a limit

A **sequence** is a function a : ℕ → ℝ; we write aₙ for a(n). The first big idea: "aₙ gets closer and closer to L" is vague. Here is a precise version.

**Definition (limit).** aₙ → L (or lim aₙ = L) if

  ∀ ε > 0, ∃ N ∈ ℕ such that ∀ n ≥ N: |aₙ − L| < ε.

Read as a game: an opponent picks a tolerance ε > 0, however tiny. You must respond with a cut-off N so that *from N onward* every term is within ε of L. If you can always win, aₙ → L. A sequence that does not converge **diverges**.

*Negation* (for proving divergence): aₙ ↛ L iff ∃ ε > 0 such that ∀ N there exists n ≥ N with |aₙ − L| ≥ ε. In words: infinitely many terms stay at distance ≥ ε from L.

### How to write an ε–N proof

1. Scratch work: start from |aₙ − L| < ε and solve for n to find how large N must be.
2. Proof: "Let ε > 0. Choose N = … . Then for n ≥ N, |aₙ − L| = … < ε."

**Example 120.5.** Prove lim (3n + 1)/(n + 2) = 3.

*Scratch.* |(3n + 1)/(n + 2) − 3| = |(3n + 1 − 3n − 6)/(n + 2)| = 5/(n + 2) < 5/n. We want 5/n < ε, i.e. n > 5/ε.

*Proof.* Let ε > 0. By Corollary 120.4 choose N ∈ ℕ with N > 5/ε. For n ≥ N: |aₙ − 3| = 5/(n + 2) < 5/n ≤ 5/N < ε. ∎

**Example 120.6.** Prove √(n + 1) − √n → 0.

*Proof.* Multiply by the conjugate: √(n + 1) − √n = 1/(√(n + 1) + √n) < 1/√n. Let ε > 0 and choose N > 1/ε². For n ≥ N: 1/√n ≤ 1/√N < ε. ∎

**Example 120.7 (Geometric sequences).** If |r| < 1 then rⁿ → 0.

*Proof.* If r = 0 trivial. Otherwise |r| = 1/(1 + h) with h > 0. By Bernoulli's inequality (1 + h)ⁿ ≥ 1 + nh > nh, so |rⁿ| < 1/(nh). Choose N > 1/(hε); then n ≥ N ⇒ |rⁿ| < ε. (Bernoulli: (1 + h)ⁿ ≥ 1 + nh for h ≥ −1, by induction: (1 + h)ⁿ⁺¹ ≥ (1 + nh)(1 + h) = 1 + (n + 1)h + nh² ≥ 1 + (n + 1)h.) ∎

**Example 120.8 (Proving divergence).** Show aₙ = (−1)ⁿ diverges.

*Solution.*

- Suppose aₙ → L
- Take ε = 1
- Next: there is N with |(−1)ⁿ − L| < 1 for all n ≥ N
- Take consecutive n, n + 1 ≥ N: 2 = |(−1)ⁿ − (−1)ⁿ⁺¹| ≤ |(−1)ⁿ − L| + |L − (−1)ⁿ⁺¹| < 1 + 1 = 2, a contradiction. ∎

**Example 120.9.** Show n^{1/n} → 1.

*Solution.*

- Write n^{1/n} = 1 + hₙ, hₙ ≥ 0
- By the binomial theorem n = (1 + hₙ)ⁿ ≥ 1 + [n(n − 1)/2] hₙ² (n ≥ 2), so hₙ² ≤ 2/(n − 1) and 0 ≤ hₙ ≤ √(2/(n − 1)) → 0
- By the squeeze theorem (Theorem 120.8 below) n^{1/n} → 1. ∎

---

## 120.4 The limit laws, with proofs

**Theorem 120.6 (Uniqueness).** A convergent sequence has exactly one limit.

*Proof.* If aₙ → L and aₙ → M with L ≠ M, let ε = |L − M|/2 > 0. For large n both |aₙ − L| < ε and |aₙ − M| < ε, so |L − M| ≤ |L − aₙ| + |aₙ − M| < 2ε = |L − M|, impossible. ∎

**Theorem 120.7 (Boundedness).** Every convergent sequence is bounded.

*Proof.* Let aₙ → L. For ε = 1 there is N with |aₙ| ≤ |L| + 1 for n ≥ N. Then |aₙ| ≤ max{|a₁|, …, |a_{N−1}|, |L| + 1} for all n. ∎

(The converse fails: (−1)ⁿ is bounded but divergent. Section 120.6 shows what boundedness *does* guarantee.)

**Theorem 120.8 (Limit laws).** If aₙ → a and bₙ → b then
(a) aₙ + bₙ → a + b; (b) c·aₙ → ca; (c) aₙbₙ → ab; (d) if b ≠ 0 and every bₙ ≠ 0 then aₙ/bₙ → a/b; (e) if aₙ ≤ bₙ for all n then a ≤ b; (f) **Squeeze:** if aₙ ≤ cₙ ≤ bₙ and a = b = L, then cₙ → L.

*Proof.* (a) Let ε > 0. Choose N₁, N₂ with |aₙ − a| < ε/2 for n ≥ N₁ and |bₙ − b| < ε/2 for n ≥ N₂. For n ≥ max(N₁, N₂): |(aₙ + bₙ) − (a + b)| ≤ |aₙ − a| + |bₙ − b| < ε.

(c) The "add and subtract" trick: aₙbₙ − ab = aₙ(bₙ − b) + b(aₙ − a). By Theorem 120.7, |aₙ| ≤ M for all n. So |aₙbₙ − ab| ≤ M|bₙ − b| + |b||aₙ − a|. Given ε > 0 choose N so that for n ≥ N, |bₙ − b| < ε/(2M) and |aₙ − a| < ε/(2(|b| + 1)). Then |aₙbₙ − ab| < ε/2 + ε/2 = ε. (Taking |b| + 1 avoids dividing by 0 when b = 0.)

(d) First show 1/bₙ → 1/b. Since |bₙ| → |b| > 0 (reverse triangle inequality), there is N₀ with |bₙ| > |b|/2 for n ≥ N₀. Then |1/bₙ − 1/b| = |b − bₙ|/(|bₙ||b|) < 2|bₙ − b|/|b|², which can be made < ε. Now apply (c) to aₙ · (1/bₙ).

(e) Suppose a > b. Let ε = (a − b)/2. For large n, aₙ > a − ε = (a + b)/2 > b + ε > bₙ, contradicting aₙ ≤ bₙ.

(f) Given ε > 0, for n ≥ N: L − ε < aₙ ≤ cₙ ≤ bₙ < L + ε, so |cₙ − L| < ε. ∎

Part (e) gives a warning: strict inequalities do *not* survive limits. aₙ = 0 < bₙ = 1/n but lim aₙ = lim bₙ = 0.

**Example 120.10.** Evaluate lim (5n² + 3n)/(2n² − 1).

*Solution.*

- Divide by n²: (5 + 3/n)/(2 − 1/n²)
- Since 1/n → 0 and by the product law 1/n² → 0, the limit laws give (5 + 0)/(2 − 0) = 5/2
- Check: n = 1000 gives 5003000/1999999 ≈ 2.50150.

**Example 120.11 (Squeeze).** Show sin(n)/n → 0.

*Solution.* −1/n ≤ sin(n)/n ≤ 1/n and ±1/n → 0. ∎

**Example 120.12.** If aₙ → a then |aₙ| → |a|.

- (Reverse triangle inequality: ||aₙ| − |a|| ≤ |aₙ − a|.)
- The converse holds only when a = 0.

---

## 120.5 Monotone sequences and the Monotone Convergence Theorem

A sequence is **increasing** if aₙ ≤ aₙ₊₁ for all n, **decreasing** if aₙ ≥ aₙ₊₁.

**Theorem 120.9 (Monotone Convergence Theorem, MCT).** A monotone sequence converges if and only if it is bounded. Specifically, an increasing sequence bounded above converges to sup{aₙ}; a decreasing sequence bounded below converges to inf{aₙ}.

*Proof.* (Only "⇐" needs work; "⇒" is Theorem 120.7.) Let (aₙ) be increasing and bounded above. The set A = {aₙ : n ∈ ℕ} is nonempty and bounded above, so by Completeness L = sup A exists. Let ε > 0. By the ε-characterization there is N with a_N > L − ε. For n ≥ N, since the sequence is increasing, L − ε < a_N ≤ aₙ ≤ L, so |aₙ − L| < ε. Hence aₙ → L. The decreasing case follows by applying this to −aₙ. ∎

This is the first place completeness is *used*. In ℚ the theorem is false: the increasing rational sequence 1, 1.4, 1.41, 1.414, … is bounded but has no rational limit.

![Monotone convergence](assets/ch120-monotone.svg)

**Example 120.13 (Recursive sequence).** Let a₁ = 1 and aₙ₊₁ = √(2 + aₙ). Show (aₙ) converges and find its limit.

*Solution.* *Claim 1: aₙ < 2 for all n.* True for n = 1. If aₙ < 2 then aₙ₊₁ = √(2 + aₙ) < √4 = 2.
*Claim 2: increasing.* aₙ₊₁² − aₙ² = 2 + aₙ − aₙ² = (2 − aₙ)(1 + aₙ) > 0 (using 0 < aₙ < 2), so aₙ₊₁ > aₙ.
By MCT, aₙ → L. Pass to the limit in aₙ₊₁² = 2 + aₙ (limit laws): L² = 2 + L, so (L − 2)(L + 1) = 0. Since L ≥ 1, L = 2. (Numerically a₂₀ = 1.99999999…)

**Example 120.14 (Euler's number).** Let aₙ = (1 + 1/n)ⁿ.

- It is increasing and bounded above by 3, so it converges
- Its limit is *defined* to be e ≈ 2.71828.

*Sketch.* By the binomial theorem, aₙ = Σₖ C(n,k)/nᵏ = Σₖ (1/k!)(1)(1 − 1/n)…(1 − (k − 1)/n). Each term increases with n, and a new positive term is added, so aₙ ≤ aₙ₊₁. Also each term ≤ 1/k! ≤ 1/2^{k−1}, so aₙ < 1 + 1 + 1/2 + 1/4 + … = 3. ∎

**Example 120.15 (Newton's method as a monotone sequence).** For c > 0 the iteration aₙ₊₁ = (aₙ + c/aₙ)/2 decreases to √c from n = 2 on; MCT supplies the limit and the recursion identifies it (Problem 12).

---

## 120.6 Subsequences and the Bolzano–Weierstrass Theorem

A **subsequence** of (aₙ) is (a_{nₖ}) with n₁ < n₂ < n₃ < …. Examples: a₂, a₄, a₆, … or a₁, a₄, a₉, ….

**Theorem 120.10.** If aₙ → L then every subsequence a_{nₖ} → L. Consequently, if two subsequences have different limits (or one diverges), then (aₙ) diverges.

*Proof.* nₖ ≥ k. Given ε > 0, pick N with |aₙ − L| < ε for n ≥ N. For k ≥ N we have nₖ ≥ N, so |a_{nₖ} − L| < ε. ∎

For (−1)ⁿ the even terms → 1 and odd terms → −1, which re-proves divergence in one line.

**Lemma 120.11 (Peak lemma).** Every sequence has a monotone subsequence.

*Proof.* Call index m a *peak* if aₘ ≥ aₙ for all n > m. If there are infinitely many peaks m₁ < m₂ < …, then a_{m₁} ≥ a_{m₂} ≥ … is a decreasing subsequence. If there are finitely many, let n₁ exceed all peaks. n₁ is not a peak, so there is n₂ > n₁ with a_{n₂} > a_{n₁}; n₂ is not a peak either, so there is n₃ > n₂ with a_{n₃} > a_{n₂}; and so on — an increasing subsequence. ∎

**Theorem 120.12 (Bolzano–Weierstrass).** Every bounded sequence of real numbers has a convergent subsequence.

*Proof.* By the Peak lemma pick a monotone subsequence. It is bounded (as a subsequence of a bounded sequence), so it converges by MCT. ∎

*Second proof (bisection) — the geometric intuition.* Suppose all aₙ ∈ I₀ = [a, b]. Bisect I₀; at least one half contains aₙ for infinitely many n; call it I₁. Repeat to get nested intervals I₀ ⊇ I₁ ⊇ I₂ … with length (b − a)/2ᵏ. Choose n₁ < n₂ < … with a_{nₖ} ∈ Iₖ. The left endpoints increase and are bounded, so they converge (MCT) to some x, and so do the right endpoints (their difference → 0). By the squeeze theorem a_{nₖ} → x. ∎

![Bisection argument](assets/ch120-bisection.svg)

**Theorem 120.13 (Nested Interval property).** If [aₖ, bₖ] are nested closed intervals, then ⋂ [aₖ, bₖ] ≠ ∅. (Proof: sup aₖ lies in every interval.)

**Example 120.16.** Find the limit points (subsequential limits) of aₙ = (−1)ⁿ(1 + 1/n).

*Solution.*

- Even n: 1 + 1/n → 1
- Odd n: −(1 + 1/n) → −1
- The set of subsequential limits is {−1, 1}
- The sequence is bounded, and Bolzano–Weierstrass is consistent with this.

**Example 120.17.** A bounded sequence in which *every* convergent subsequence has the same limit L converges to L.

*Proof.* If aₙ ↛ L, there are ε > 0 and a subsequence with |a_{nₖ} − L| ≥ ε. This subsequence is bounded, so by B–W it has a further subsequence converging to some M, and |M − L| ≥ ε, so M ≠ L, contradicting the hypothesis. ∎

---

## 120.7 Cauchy sequences and completeness

Testing convergence with the definition requires knowing L in advance. Cauchy's idea: test convergence using only the terms.

**Definition.** (aₙ) is **Cauchy** if ∀ ε > 0 ∃ N: ∀ m, n ≥ N, |aₘ − aₙ| < ε.

![A Cauchy sequence](assets/ch120-cauchy.svg)

**Theorem 120.14 (Cauchy criterion).** A sequence of real numbers converges if and only if it is Cauchy.

*Proof.* (⇒) If aₙ → L, given ε choose N with |aₙ − L| < ε/2 for n ≥ N. Then for m, n ≥ N, |aₘ − aₙ| ≤ |aₘ − L| + |L − aₙ| < ε.
(⇐) *Step 1: Cauchy ⇒ bounded.* With ε = 1, |aₙ| ≤ |a_N| + 1 for n ≥ N, and finitely many earlier terms are bounded.
*Step 2.* By Bolzano–Weierstrass, a subsequence a_{nₖ} → L for some L.
*Step 3.* Given ε > 0, choose N with |aₘ − aₙ| < ε/2 for m, n ≥ N, and k large with nₖ ≥ N and |a_{nₖ} − L| < ε/2. For n ≥ N: |aₙ − L| ≤ |aₙ − a_{nₖ}| + |a_{nₖ} − L| < ε. ∎

**Remark (completeness three ways).** In ℝ the following are equivalent: the Completeness Axiom, the Monotone Convergence Theorem (with the Archimedean property), the Nested Interval property (with Archimedean), and "Cauchy ⇒ convergent". Any of them can serve as the axiom. In ℚ, all fail. A space in which Cauchy sequences converge is called **complete**; this idea generalizes to metric spaces and Banach spaces.

**Example 120.18.** Show aₙ = 1 + 1/2 + 1/4 + … + 1/2ⁿ is Cauchy and find its limit.

*Solution.*

- For m > n, |aₘ − aₙ| = 1/2ⁿ⁺¹ + … + 1/2ᵐ < 1/2ⁿ
- Given ε, choose N with 1/2ᴺ < ε
- Therefore: (aₙ) is Cauchy, hence convergent
- aₙ = 2 − 1/2ⁿ → 2.

**Example 120.19 (A contractive sequence).** If |aₙ₊₂ − aₙ₊₁| ≤ r|aₙ₊₁ − aₙ| with 0 < r < 1, then (aₙ) is Cauchy.

*Solution.*

- By induction |aₙ₊₁ − aₙ| ≤ rⁿ⁻¹|a₂ − a₁|
- For m > n: |aₘ − aₙ| ≤ Σ_{k=n}^{m−1} rᵏ⁻¹|a₂ − a₁| < rⁿ⁻¹|a₂ − a₁|/(1 − r) → 0
- This is the engine behind the Banach fixed-point theorem and Newton's method.

**Example 120.20 (Harmonic partial sums are not Cauchy).** Hₙ = 1 + 1/2 + … + 1/n.

- Next: H₂ₙ − Hₙ = 1/(n + 1) + … + 1/(2n) ≥ n · 1/(2n) = 1/2
- Therefore: with ε = 1/2, for every N the choice m = 2N, n = N violates the Cauchy condition
- Therefore: Hₙ diverges even though its terms → 0.

---

## 120.8 Infinite series and convergence tests

**Definition.** The series Σₙ₌₁^∞ aₙ **converges** to S if the sequence of partial sums Sₙ = a₁ + … + aₙ converges to S. Otherwise it diverges. All limit laws for sequences transfer: Σ(aₙ + bₙ) = Σaₙ + Σbₙ and Σ caₙ = cΣaₙ for convergent series.

**Theorem 120.15 (Cauchy criterion for series).** Σaₙ converges iff ∀ ε ∃ N: ∀ m > n ≥ N, |aₙ₊₁ + … + aₘ| < ε. (Just Theorem 120.14 applied to Sₙ, since Sₘ − Sₙ = aₙ₊₁ + … + aₘ.)

**Theorem 120.16 (Divergence / n-th term test).** If Σaₙ converges then aₙ → 0. So if aₙ ↛ 0, the series diverges.

*Proof.* aₙ = Sₙ − Sₙ₋₁ → S − S = 0. ∎ (The converse is false: Σ1/n diverges.)

**Theorem 120.17 (Geometric series).** Σ_{n=0}^∞ rⁿ = 1/(1 − r) if |r| < 1, and diverges if |r| ≥ 1.

*Proof.* Sₙ = (1 − rⁿ⁺¹)/(1 − r) (multiply Sₙ by (1 − r) and telescope). If |r| < 1, rⁿ⁺¹ → 0 (Example 120.7). If |r| ≥ 1, the terms don't → 0. ∎

**Example 120.21 (Telescoping).** Σ_{n=1}^∞ 1/(n(n + 1)) = 1.

*Solution.* 1/(n(n + 1)) = 1/n − 1/(n + 1), so Sₙ = 1 − 1/(n + 1) → 1.

**Example 120.22.** Σ (3/4)ⁿ from n = 1 equals (3/4)/(1 − 3/4) = 3. And 0.333… = Σ 3/10ⁿ = (3/10)/(1 − 1/10) = 1/3.

### Series with non-negative terms

**Theorem 120.18 (Bounded partial sums).** If aₙ ≥ 0 then Σaₙ converges iff the partial sums are bounded above. (Sₙ is increasing; use MCT.)

**Theorem 120.19 (Comparison test).** Suppose 0 ≤ aₙ ≤ bₙ for all n ≥ N₀. (a) If Σbₙ converges then Σaₙ converges. (b) If Σaₙ diverges then Σbₙ diverges.

*Proof.* The partial sums of Σaₙ are bounded by those of Σbₙ; apply Theorem 120.18. (b) is the contrapositive. ∎

**Theorem 120.20 (Limit comparison test).** If aₙ, bₙ > 0 and aₙ/bₙ → c with 0 < c < ∞, then Σaₙ and Σbₙ both converge or both diverge.

*Proof.* For n ≥ N, (c/2)bₙ < aₙ < (3c/2)bₙ. Apply Theorem 120.19 twice. ∎

**Theorem 120.21 (Integral test).** Let f be positive, continuous, decreasing on [1, ∞) and aₙ = f(n). Then Σaₙ converges iff ∫₁^∞ f(x) dx converges. Moreover, ∫₁^{n+1} f ≤ Sₙ ≤ a₁ + ∫₁ⁿ f.

*Proof.* Because f is decreasing, on [k, k + 1] we have f(k + 1) ≤ f(x) ≤ f(k). Integrate: aₖ₊₁ ≤ ∫ₖ^{k+1} f ≤ aₖ. Summing over k = 1, …, n − 1 gives S_n − a₁ ≤ ∫₁ⁿ f ≤ S_{n−1}. Hence Sₙ is bounded iff the integral is bounded. ∎

![Integral test, p = 2](assets/ch120-integral-test.svg)

**Theorem 120.22 (p-series).** Σ 1/nᵖ converges iff p > 1.

*Proof.* For p > 0, ∫₁^∞ x⁻ᵖ dx = [x^{1−p}/(1−p)] is finite iff p > 1 (for p = 1 it is ln x → ∞). For p ≤ 0 the terms don't → 0. ∎

![Harmonic series diverges](assets/ch120-harmonic.svg)

**Theorem 120.23 (Cauchy condensation).** For aₙ ≥ 0 decreasing, Σaₙ converges iff Σ 2ᵏa_{2ᵏ} converges.

*Proof.* Group terms: a₂ᵏ⁺¹ + … + a₂ᵏ⁺¹ ≤ 2ᵏa_{2ᵏ} and ≥ 2ᵏ a_{2ᵏ⁺¹} = ½ · 2ᵏ⁺¹ a_{2ᵏ⁺¹}. Comparing partial sums in both directions gives the claim. ∎

*Application.* Σ 1/(n ln n)... use condensation: 2ᵏ · 1/(2ᵏ · k ln 2) = 1/(k ln 2), a harmonic series, so Σ1/(n ln n) diverges (n ≥ 2). Likewise Σ1/(n (ln n)²) converges.

**Example 120.23.** Test (a) Σ 1/(n² + n + 1), (b) Σ 1/√(n² + n), (c) Σ (n + 3)/(n³ − n + 1) (limit comparison).

*Solution.* (a) 1/(n² + n + 1) < 1/n², and Σ1/n² converges (p = 2): converges.
(b) 1/√(n² + n) ≥ 1/√(2n²) = 1/(√2 n) for n ≥ 1, and Σ1/n diverges: diverges.
(c) For n ≥ 2 terms are positive; compare with 1/n²: [(n + 3)/(n³ − n + 1)]/(1/n²) = (n³ + 3n²)/(n³ − n + 1) → 1, so converges.

### Ratio and root tests

**Theorem 120.24 (Ratio test).** Let aₙ ≠ 0 and |aₙ₊₁/aₙ| → ρ. If ρ < 1, Σaₙ converges absolutely; if ρ > 1, it diverges; if ρ = 1 the test is inconclusive.

*Proof.* If ρ < 1 choose r with ρ < r < 1. For n ≥ N, |aₙ₊₁| ≤ r|aₙ|, so |a_{N+k}| ≤ rᵏ|a_N|, and Σ|aₙ| is bounded by a convergent geometric series (comparison). If ρ > 1, then eventually |aₙ₊₁| > |aₙ|, so aₙ ↛ 0, and Theorem 120.16 gives divergence. For ρ = 1: Σ1/n (diverges) and Σ1/n² (converges) both have ρ = 1. ∎

**Theorem 120.25 (Root test).** Let L = lim |aₙ|^{1/n} (or limsup). If L < 1 the series converges absolutely; if L > 1 it diverges; L = 1 inconclusive. (Same proof: |aₙ| ≤ rⁿ eventually, or |aₙ| > 1 infinitely often.)

**Example 120.24.** (a) Σ n/2ⁿ: ratio = (n + 1)/(2n) → 1/2 < 1, converges. In fact Σ n/2ⁿ = 2.
(b) Σ n!/nⁿ: ratio = (n + 1)! nⁿ/((n + 1)ⁿ⁺¹ n!) = (n/(n + 1))ⁿ = 1/(1 + 1/n)ⁿ → 1/e < 1, converges.
(c) Σ (n/(2n + 1))ⁿ: root = n/(2n + 1) → 1/2, converges.
(d) Σ 2ⁿ/n²: ratio = 2n²/(n + 1)² → 2 > 1, diverges.

### Alternating and conditional convergence

**Theorem 120.26 (Alternating series test, Leibniz).** If bₙ ≥ 0, bₙ decreasing, and bₙ → 0, then Σ(−1)ⁿ⁺¹bₙ converges. Moreover |S − Sₙ| ≤ bₙ₊₁.

*Proof.* The even partial sums S₂ₙ = (b₁ − b₂) + … + (b₂ₙ₋₁ − b₂ₙ) are increasing, and S₂ₙ = b₁ − (b₂ − b₃) − … − b₂ₙ ≤ b₁ is bounded, so S₂ₙ → S by MCT. Then S₂ₙ₊₁ = S₂ₙ + b₂ₙ₊₁ → S + 0 = S. Because the even terms converge and the odd terms converge to the same limit, Sₙ → S. The error bound comes from S₂ₙ ≤ S ≤ S₂ₙ₊₁. ∎

![Alternating series partial sums](assets/ch120-alternating.svg)

**Theorem 120.27 (Absolute convergence ⇒ convergence).** If Σ|aₙ| converges then Σaₙ converges.

*Proof.* For m > n, |aₙ₊₁ + … + aₘ| ≤ |aₙ₊₁| + … + |aₘ|, which is small by the Cauchy criterion for Σ|aₙ|. So Σaₙ satisfies Cauchy's criterion. ∎

**Example 120.25.** The alternating harmonic series Σ(−1)ⁿ⁺¹/n converges (bₙ = 1/n ↓ 0) to ln 2 but Σ1/n diverges: **conditionally convergent**. By the Riemann rearrangement theorem, a conditionally convergent series can be rearranged to sum to *any* real number, while absolutely convergent series are rearrangement-proof. Absolute convergence is the "safe" kind.

**Example 120.26 (How many terms for 3-decimal accuracy?).** For Σ(−1)ⁿ⁺¹/n², error ≤ 1/(n + 1)² < 0.0005 needs n + 1 > √2000 ≈ 44.7, so n = 44 terms. (The exact sum is π²/12 ≈ 0.822467.)

**Strategy for testing a series.**

1. Does aₙ → 0? If not, diverges.
2. Factorials or exponentials: ratio test. nth powers: root test.
3. Looks like a p-series or geometric: (limit) comparison.
4. f(n) with an easy antiderivative: integral test.
5. Alternating signs: alternating series test; check |aₙ| separately for absolute vs. conditional convergence.

---

## Common Mistakes

1. **"aₙ → 0 so Σaₙ converges."** False (harmonic series). The n-th term test only proves divergence.
2. **Confusing sup and max.** sup S need not belong to S (sup of (0, 1) is 1). Always check the ε-characterization.
3. **Choosing N that depends on n.** In an ε–N proof N may depend on ε only, never on n.
4. **Believing strict inequalities pass to limits.** aₙ < bₙ only gives lim aₙ ≤ lim bₙ.
5. **Using the ratio test with ρ = 1.** It says nothing.
6. **Applying the alternating series test without checking monotonicity** of bₙ (it is needed: terms like 1/n for even n and 1/n² for odd n give a divergent alternating series).
7. **Assuming a bounded sequence converges.** Boundedness yields a convergent *sub*sequence (B–W), not convergence.
8. **Using the integral test when f is not decreasing or positive.**
9. **Limit comparison with limit 0 or ∞** — only conclusive in one direction.

---

## Practice Sets

### Level A — Skills

1. Prove from the field and order axioms that (−a)(−b) = ab, and that a < b and c < d imply a + c < b + d.
2. Find (with proof by the ε-characterization) sup and inf of (a) {1/n : n ∈ ℕ}, (b) {(−1)ⁿ(1 + 1/n)}, (c) {x : x² − 5x + 6 < 0}.
3. Using the ε–N definition prove lim (2n + 3)/(n + 1) = 2. State the smallest N that works for ε = 0.01.
4. Prove from the definition that lim 1/(n² + 5) = 0 and lim (−1)ⁿ/n = 0.
5. Prove n/(n² + 1) → 0 by squeezing.
6. Evaluate (a) lim (4n³ − n)/(2n³ + 5n²), (b) lim (√(n² + n) − n), (c) lim (1 + 2 + … + n)/n².
7. Show that aₙ = n/(n + 1) is increasing and bounded; state its limit.
8. Find the sum: (a) Σ_{n=0}^∞ (2/5)ⁿ; (b) Σ_{n=1}^∞ 1/((2n − 1)(2n + 1)); (c) 0.272727… as a fraction.
9. Determine convergence: (a) Σ (n² + 1)/(3n² + n); (b) Σ 1/(n² + 4); (c) Σ 1/√n.
10. Use the ratio test on (a) Σ n²/3ⁿ, (b) Σ 5ⁿ/n!, (c) Σ n!/3ⁿ.
11. Use the alternating series test on Σ(−1)ⁿ/√n. Is it conditionally or absolutely convergent?

### Level B — Applications and proofs

12. **Newton's √c.** Let c > 0, a₁ > 0, aₙ₊₁ = (aₙ + c/aₙ)/2. Prove aₙ ≥ √c for n ≥ 2 (AM–GM), that (aₙ) is decreasing from n = 2, and that aₙ → √c. Compute a₄ for c = 2, a₁ = 1.
13. Prove: if aₙ → a, then the averages σₙ = (a₁ + … + aₙ)/n → a (Cesàro).
14. **√2 exists.** Let S = {x > 0 : x² < 2}. Show S is nonempty and bounded above. Let s = sup S. Prove s² = 2 by excluding s² < 2 and s² > 2.
15. Prove: if A ⊆ B are nonempty and bounded above then sup A ≤ sup B.
16. Prove that for sets A, B bounded below, inf(A ∪ B) = min(inf A, inf B).
17. Prove the density of irrationals: between any two reals there is an irrational. (Hint: use density of ℚ and √2.)
18. Prove: if aₙ ≥ 0 and aₙ → a then √aₙ → √a.
19. Prove that if (aₙ) is Cauchy and has a convergent subsequence, then (aₙ) converges.
20. Show that Σ (−1)ⁿ⁺¹/n is conditionally convergent and Σ(−1)ⁿ⁺¹/n² is absolutely convergent.
21. Test Σ 1/(n (ln n)^p) (n ≥ 2) by condensation for which p it converges.
22. Show that if Σaₙ converges absolutely and |bₙ| ≤ M then Σaₙbₙ converges absolutely.
23. Define aₙ = (1 + 1/n)ⁿ. Show (using the binomial expansion) that aₙ ≤ aₙ₊₁ and aₙ < 3. Hence the limit e exists.
24. Show Σ n/2ⁿ = 2 (hint: Sₙ − Sₙ/2 and geometric sums).
25. Use the integral test to find how many terms of Σ1/n² guarantee the tail is below 0.01.

### Level C — Challenge / HOTS

26. (Limsup.) For a bounded sequence define Mₖ = sup{aₙ : n ≥ k}. Prove Mₖ is decreasing and converges (limsup aₙ). Show that limsup (−1)ⁿ(1 + 1/n) = 1, and that aₙ converges iff liminf = limsup.
27. Prove (Stolz–Cesàro, special case): if bₙ is strictly increasing to ∞ and (aₙ₊₁ − aₙ)/(bₙ₊₁ − bₙ) → L then aₙ/bₙ → L. Apply to find lim (1 + 1/2 + … + 1/n)/ln n.
28. Prove the Comparison tests cannot be reversed: give Σaₙ convergent with aₙ ≥ 0 and Σ aₙ² convergent but Σ √aₙ divergent.
29. Prove that if aₙ > 0 and Σaₙ converges, then Σ aₙ² converges, but the converse is false.
30. (Rearrangement.) Let S = 1 − 1/2 + 1/3 − 1/4 + … = ln 2. Rearrange as 1 + 1/3 − 1/2 + 1/5 + 1/7 − 1/4 + … (two positive then one negative). Show the rearranged sum is (3/2) ln 2 by grouping partial sums. (Hint: relate S₄ₙ-type sums to Hₙ.)
31. Prove ℝ has the Archimedean property but a nonarchimedean ordered field exists (give the ordered field ℚ(x) of rational functions, ordered so that x > every rational, and explain why completeness fails).
32. (Cauchy product idea.) If Σaₙ and Σbₙ converge absolutely, show Σcₙ with cₙ = Σ_{k=0}^{n} a_k b_{n−k} converges to (Σaₙ)(Σbₙ). Use it to show (Σ_{n≥0} xⁿ/n!)(Σ yⁿ/n!) = Σ (x + y)ⁿ/n!.
33. **Prove √2 is irrational and that between any two reals there are infinitely many rationals.**
34. Define aₙ recursively by a₁ = 1, aₙ₊₁ = 1 + 1/aₙ. Show |aₙ₊₂ − aₙ₊₁| ≤ (4/9)|aₙ₊₁ − aₙ| for n ≥ 3, then show convergence to (1 + √5)/2.

---

## Chapter Summary

- ℝ is an **ordered field with the Completeness Axiom**. All of ℚ's algebra holds, but only ℝ has no gaps.
- **sup S** is the least upper bound; characterized by "upper bound + for every ε, some s > sup S − ε".
- **Archimedean property** and **density of ℚ** follow from completeness.
- **ε–N**: aₙ → L iff ∀ε ∃N ∀n ≥ N |aₙ − L| < ε. Limit laws, uniqueness, boundedness, squeeze all follow from the triangle inequality.
- **MCT**: bounded monotone ⇒ convergent. **Bolzano–Weierstrass**: bounded ⇒ has a convergent subsequence. **Cauchy**: convergent ⇔ Cauchy. All equivalent to completeness.
- **Series:** convergence = convergence of partial sums. Tests: n-th term, comparison, limit comparison, integral, condensation, ratio, root, alternating, absolute convergence.
- Absolute convergence ⇒ convergence; the converse fails (conditional convergence), and rearrangement works safely only for absolute convergence.

---

## Answer Key

**1.** (−a)(−b) = ((−1)a)((−1)b) = (−1)²ab = ab since (−1)(−1) = 1 (from (−1) + 1 = 0 ⇒ (−1)(−1) + (−1)·1 = 0 ⇒ (−1)(−1) = 1). Second: (b + d) − (a + c) = (b − a) + (d − c) ∈ P by (O2).

**2.** (a) sup = 1 (max, n = 1), inf = 0 (not attained; Corollary 120.4). (b) terms: −2, 3/2, −4/3, 5/4, …; sup = 3/2 (n = 2), inf = −2 (n = 1). (c) (2, 3): sup = 3, inf = 2, neither attained.

**3.** |(2n + 3)/(n + 1) − 2| = 1/(n + 1) < ε ⇔ n > 1/ε − 1. For ε = 0.01: n > 99, so N = 100 (n = 99 gives exactly 0.01, not < 0.01).

**4.** 1/(n² + 5) < 1/n ≤ 1/N < ε for N > 1/ε. |(−1)ⁿ/n| = 1/n < ε for N > 1/ε.

**5.** 0 ≤ n/(n² + 1) < n/n² = 1/n → 0.

**6.** (a) 4/2 = 2. (b) multiply by conjugate: n/(√(n² + n) + n) = 1/(√(1 + 1/n) + 1) → 1/2. (c) n(n + 1)/(2n²) = (1 + 1/n)/2 → 1/2.

**7.** aₙ₊₁ − aₙ = 1/((n + 1)(n + 2)) > 0; aₙ < 1. Limit 1 (sup).

**8.** (a) 1/(1 − 2/5) = 5/3. (b) 1/((2n − 1)(2n + 1)) = ½(1/(2n − 1) − 1/(2n + 1)); sum = ½. (c) 0.2727… = 27/99 = 3/11.

**9.** (a) terms → 1/3 ≠ 0, diverges. (b) < 1/n², converges. (c) p = 1/2 ≤ 1, diverges.

**10.** (a) ratio (n + 1)²/(3n²) → 1/3, converges. (b) ratio 5/(n + 1) → 0, converges. (c) ratio (n + 1)/3 → ∞, diverges.

**11.** bₙ = 1/√n ↓ 0, converges. Σ1/√n diverges (p = ½), so conditionally convergent.

**12.** aₙ₊₁ = (aₙ + c/aₙ)/2 ≥ √(aₙ · c/aₙ) = √c (AM–GM, n ≥ 1 gives a₂ ≥ √c)
   - For n ≥ 2: aₙ₊₁ − aₙ = (c − aₙ²)/(2aₙ) ≤ 0, decreasing and bounded below by √c, converges to L with L = (L + c/L)/2 ⇒ L² = c, L = √c
   - For c = 2, a₁ = 1: a₂ = 1.5, a₃ = 1.416667, a₄ = 1.414216.

**13.** Given ε, N₁ with |aₙ − a| < ε/2 for n ≥ N₁
   - |σₙ − a| ≤ (1/n)Σ_{k<N₁}|aₖ − a| + (n − N₁ + 1)/n · ε/2
   - The first term → 0, so for n large it is < ε/2.

**14.** 1 ∈ S
   - S bounded by 2 (x ≥ 2 ⇒ x² ≥ 4)
   - If s² < 2, then (s + h)² = s² + 2sh + h² < 2 for h = min(1, (2 − s²)/(2s + 1)) > 0, so s + h ∈ S, contradiction
   - If s² > 2, take h = (s² − 2)/(2s) and show (s − h)² > 2 is an upper bound, contradiction
   - Therefore: s² = 2.

**15.** sup B is an upper bound of A, so sup A ≤ sup B (least upper bound).

**16.** m = min(inf A, inf B) is a lower bound for both; any lower bound of A ∪ B is a lower bound of A and of B, so ≤ both infima, so ≤ m.

**17.** Apply density of ℚ to a/√2 < b/√2: get q with a/√2 < q < b/√2 with q ≠ 0 (shrink if necessary); then q√2 is irrational and lies in (a, b).

**18.** If a = 0: √aₙ < ε iff aₙ < ε². If a > 0: |√aₙ − √a| = |aₙ − a|/(√aₙ + √a) ≤ |aₙ − a|/√a.

**19.** Let a_{nₖ} → L. Given ε, pick N from Cauchy with ε/2 and k with nₖ ≥ N and |a_{nₖ} − L| < ε/2; then |aₙ − L| < ε for n ≥ N.

**20.** Σ1/n diverges, alternating test for the first; Σ1/n² converges so second is absolute.

**21.** Condensation: 2ᵏ · 1/(2ᵏ(k ln 2)ᵖ) = 1/((ln 2)ᵖ kᵖ): converges iff p > 1.

**22.** |aₙbₙ| ≤ M|aₙ|; comparison.

**23.** See Example 120.14: more terms and each term is larger as n increases (factors (1 − j/n) increase), so aₙ ≤ aₙ₊₁; aₙ < 1 + Σ 1/2^{k−1} = 3.

**24.** Sₙ − ½Sₙ = Σ_{k=1}^{n} 1/2ᵏ − n/2ⁿ⁺¹ = 1 − 2⁻ⁿ − n/2ⁿ⁺¹, so Sₙ = 2 − 2¹⁻ⁿ − n/2ⁿ → 2 (as n/2ⁿ → 0). Numerically S₃₀ ≈ 1.99999997.

**25.** Tail Σ_{k>n} 1/k² ≤ ∫ₙ^∞ dx/x² = 1/n < 0.01 for n ≥ 100. So 100 terms suffice (actual tail ≈ 0.00995).

**26.** Mₖ ≥ Mₖ₊₁ (sup over smaller set) and bounded below, so MCT
   - For (−1)ⁿ(1 + 1/n): Mₖ = 1 + 1/k′ where k′ is the least even index ≥ k, → 1
   - Liminf = −1
   - If liminf = limsup = L then for large n, aₙ is squeezed between inf and sup of tails, both → L.

**27.** Given ε pick N with |(aₙ₊₁ − aₙ) − L(bₙ₊₁ − bₙ)| < ε(bₙ₊₁ − bₙ) for n ≥ N
   - Summing (telescoping): |aₘ − a_N − L(bₘ − b_N)| < ε(bₘ − b_N)
   - Divide by bₘ → ∞
   - With aₙ = Hₙ and bₙ = ln n: (1/(n + 1))/(ln(n + 1) − ln n) → 1, so the limit is 1.

**28.** aₙ = 1/n²: Σ aₙ and Σ aₙ² converge while Σ √aₙ = Σ1/n diverges. (Convergence of Σaₙ does not control Σ√aₙ.)

**29.** aₙ → 0 so eventually aₙ < 1 and aₙ² < aₙ; compare. Converse: aₙ = 1/n.

**30.** The partial sum after 3n terms is Σ_{k=1}^{2n} 1/(2k − 1) − Σ_{k=1}^{n} 1/(2k) = (H₄ₙ − ½H₂ₙ) − ½Hₙ. With Hₘ = ln m + γ + o(1): ln 4n − ½ ln 2n − ½ ln n + o(1) → 2 ln 2 − ½ ln 2 = (3/2) ln 2 (the γ's cancel: 1 − ½ − ½ = 0).

**31.** In ℚ(x), ordering by sign of leading coefficient makes x > q for every rational q, so ℕ is bounded above by x: the Archimedean property fails, and since ℕ has no sup, completeness fails. (ℝ is Archimedean by Theorem 120.3.)

**32.** Σ|cₙ| ≤ (Σ|aₖ|)(Σ|bₖ|) shows absolute convergence
   - The double sum of terms aⱼbₖ can be reorganized (Fubini for absolutely convergent double series)
   - For the exponential: cₙ = Σ xᵏyⁿ⁻ᵏ/(k!(n − k)!) = (x + y)ⁿ/n! by the binomial theorem.

**33.** If √2 = p/q in lowest terms, p² = 2q² ⇒ p even, p = 2r ⇒ q² = 2r² ⇒ q even, contradicting lowest terms. Infinitely many rationals: between a and b take q₁, then between a and q₁ take q₂, and so on.

**34.** a₁ = 1, a₂ = 2, a₃ = 3/2, a₄ = 5/3, a₅ = 8/5
   - aₙ₊₂ − aₙ₊₁ = 1/aₙ₊₁ − 1/aₙ = (aₙ − aₙ₊₁)/(aₙaₙ₊₁)
   - For n ≥ 3 both aₙ, aₙ₊₁ ∈ [3/2, 2] (x ↦ 1 + 1/x maps [3/2, 2] into [3/2, 5/3]), so aₙaₙ₊₁ ≥ 9/4 and the ratio is ≤ 4/9 < ½
   - The sequence is contractive, hence Cauchy (Example 120.19)
   - L = 1 + 1/L ⇒ L² − L − 1 = 0 ⇒ L = (1 + √5)/2 ≈ 1.618.
