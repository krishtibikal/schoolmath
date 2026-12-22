# Chapter 121 — Real Analysis II: Continuity, Differentiation and Integration

*Grade 12+ Advanced · Real Analysis*

Chapter 120 built the real numbers on the Completeness Axiom and proved the great sequence theorems (Monotone Convergence, Bolzano–Weierstrass, Cauchy). In this chapter we turn those tools on **functions**. The results you have used since Chapters 99–103 — "a continuous function takes every intermediate value", "a continuous function on a closed interval has a maximum", "the Mean Value Theorem", "the Fundamental Theorem of Calculus" — are now *proved*, and you will see where each one depends on completeness.

## Learning Goals

- Define continuity with ε–δ and with sequences; prove continuity or discontinuity from the definition.
- Prove the Intermediate Value Theorem and the Extreme Value Theorem.
- Define uniform continuity; prove that continuity on a closed interval is automatically uniform.
- Define the derivative as a limit; prove differentiability ⇒ continuity and the product/chain rules.
- Prove Fermat's theorem, Rolle's theorem, the Mean Value Theorem and its consequences.
- Define the Riemann integral by upper and lower sums; prove that continuous (and monotone) functions are integrable.
- Prove both parts of the Fundamental Theorem of Calculus.
- Define pointwise and uniform convergence of sequences of functions; prove that uniform limits of continuous functions are continuous and that uniform convergence permits term-by-term integration.

## Vocabulary

| Term | Meaning |
|---|---|
| Continuous at a | ∀ε>0 ∃δ>0: \|x−a\|<δ ⇒ \|f(x)−f(a)\|<ε |
| Uniformly continuous on D | ∀ε>0 ∃δ>0 (same δ for all points): \|x−y\|<δ ⇒ \|f(x)−f(y)\|<ε |
| Derivative f′(a) | lim_{h→0} (f(a+h) − f(a))/h, if it exists |
| Critical point | A point where f′ = 0 (or f′ does not exist) |
| Partition P | a = x₀ < x₁ < … < xₙ = b |
| Upper / lower sum U(f,P), L(f,P) | Σ Mᵢ Δxᵢ and Σ mᵢ Δxᵢ with Mᵢ = sup, mᵢ = inf of f on [xᵢ₋₁, xᵢ] |
| Riemann integrable | sup_P L(f,P) = inf_P U(f,P); the common value is ∫ₐᵇ f |
| Mesh ‖P‖ | the length of the longest subinterval of P |
| Pointwise convergence fₙ → f | fₙ(x) → f(x) for each fixed x |
| Uniform convergence fₙ ⇉ f | sup_x \|fₙ(x) − f(x)\| → 0 |
| Antiderivative | F with F′ = f |
| Weierstrass M-test | If \|fₙ\| ≤ Mₙ and ΣMₙ < ∞ then Σfₙ converges uniformly |

---

## 121.1 Continuity: the ε–δ definition

Informally, f is continuous at a if "x near a ⇒ f(x) near f(a)". Chapter 120 taught us how to say "near" precisely.

**Definition.** Let f : D → ℝ and a ∈ D. f is **continuous at a** if

  ∀ ε > 0 ∃ δ > 0 such that ∀ x ∈ D with |x − a| < δ: |f(x) − f(a)| < ε.

f is continuous on D if it is continuous at every point of D. The "game": the opponent picks a target tube of half-height ε around f(a); you must find a window of half-width δ around a whose image lies inside the tube.

![Epsilon-delta window](assets/ch121-eps-delta.svg)

**Theorem 121.1 (Sequential characterization).** f is continuous at a iff for every sequence xₙ → a (xₙ ∈ D), f(xₙ) → f(a).

*Proof.* (⇒) Given ε, take δ from the definition; xₙ → a gives N with |xₙ − a| < δ for n ≥ N, hence |f(xₙ) − f(a)| < ε. (⇐) Contrapositive: if f is not continuous at a, there is ε > 0 such that for each n some xₙ has |xₙ − a| < 1/n but |f(xₙ) − f(a)| ≥ ε; then xₙ → a but f(xₙ) ↛ f(a). ∎

This theorem transfers all the limit laws of Chapter 120 to functions: sums, products, quotients (denominator ≠ 0) and compositions of continuous functions are continuous.

**Example 121.1.** Prove f(x) = 3x − 1 is continuous at 2.

*Solution.* |f(x) − f(2)| = |3x − 6| = 3|x − 2|. Given ε, take δ = ε/3. ∎

**Example 121.2 (δ depends on the point and on ε).** Prove f(x) = x² is continuous at a.

*Scratch.* |x² − a²| = |x − a||x + a|. If |x − a| < 1 then |x| < |a| + 1, so |x + a| < 2|a| + 1.
*Proof.* Given ε, let δ = min{1, ε/(2|a| + 1)}. If |x − a| < δ, then |x² − a²| < δ(2|a| + 1) ≤ ε. ∎
Notice δ depends on a — the larger |a| is, the smaller δ must be. This is the seed of uniform continuity (121.3).

**Example 121.3 (Reciprocal).** f(x) = 1/x is continuous at every a ≠ 0.

*Solution.*

- |1/x − 1/a| = |x − a|/(|x||a|)
- If |x − a| < |a|/2 then |x| > |a|/2, so |1/x − 1/a| < 2|x − a|/a²
- Take δ = min{|a|/2, εa²/2}. ∎

**Example 121.4 (Discontinuity).** The Dirichlet function D(x) = 1 if x ∈ ℚ, 0 if x ∉ ℚ, is discontinuous at every point.

*Solution.*

- Let a be any point and ε = 1/2
- Every interval (a − δ, a + δ) contains both rationals and irrationals (density of ℚ and of the irrationals, Theorem 120.5 and Problem 17 of Chapter 120), so there is x with |D(x) − D(a)| = 1 ≥ ε. ∎

**Example 121.5 (A function continuous at exactly one point).** g(x) = x·D(x) is continuous at 0 only:

- |g(x) − g(0)| = |g(x)| ≤ |x| < ε if |x| < δ = ε
- At a ≠ 0 the values near a jump between ≈ a and 0, so g is not continuous there.

**Types of discontinuity.** *Removable* (limit exists, value differs, e.g. (x² − 1)/(x − 1) at 1), *jump* (one-sided limits differ, e.g. ⌊x⌋), *essential/infinite* (e.g. 1/x at 0), *oscillating* (sin(1/x) at 0).

---

## 121.2 The Intermediate Value and Extreme Value Theorems

### Intermediate Value Theorem

**Theorem 121.2 (IVT).** If f is continuous on [a, b] and N lies strictly between f(a) and f(b), then there is c ∈ (a, b) with f(c) = N.

![Intermediate Value Theorem](assets/ch121-ivt.svg)

*Intuition.* A continuous graph cannot jump over a horizontal line. *Proof.* Assume f(a) < N < f(b) (otherwise replace f by −f and N by −N). Let S = {x ∈ [a, b] : f(x) < N}. S is nonempty (a ∈ S) and bounded above by b, so by Completeness c = sup S exists, with a ≤ c ≤ b.

*Claim f(c) < N is impossible to fail in both directions.*
- Suppose f(c) < N. Then c ≠ b (as f(b) > N). By continuity at c, there is δ such that f(x) < N for |x − c| < δ. So some x > c, x ∈ [a, b], belongs to S — contradicting that c is an upper bound.
- Suppose f(c) > N. Then c ≠ a, and f(x) > N for x ∈ (c − δ, c]. So no point of S lies in (c − δ, c], and c − δ would be an upper bound of S smaller than c — contradiction.
Hence f(c) = N, and c ≠ a, b since f(a) < N < f(b). ∎

Where is completeness used? In ℚ the function f(x) = x² − 2 is continuous with f(0) < 0 < f(2) but never equals 0.

**Example 121.6 (Roots).** Show x³ + x − 1 = 0 has a root in (0, 1) and locate it to two decimals.

*Solution.*

- f(0) = −1 < 0 < 1 = f(1)
- By IVT a root exists
- Bisect: f(0.5) = −0.375 < 0 ⇒ root in (0.5, 1)
- f(0.75) = 0.172 > 0 ⇒ (0.5, 0.75)
- f(0.625) = −0.131 ⇒ (0.625, 0.75)
- f(0.6875) = 0.012 ⇒ (0.625, 0.6875)
- f(0.65625) = −0.0611 ⇒ (0.65625, 0.6875)… converging to r ≈ 0.6823
- It is the *unique* root since f is strictly increasing.

**Example 121.7 (Odd-degree polynomials).** Every polynomial p of odd degree has a real root.

*Solution.*

- Let p have odd degree n and (dividing by the leading coefficient) leading coefficient 1, then p(x) = xⁿ(1 + a/x + …) and the bracket → 1
- As x → +∞, p(x) → +∞, as x → −∞, p(x) → −∞
- Therefore: p takes positive and negative values, by IVT it has a zero between them. ∎

**Example 121.8 (Fixed-point theorem).** If f : [0, 1] → [0, 1] is continuous, then f(c) = c for some c.

*Solution.*

- Let g(x) = f(x) − x
- g(0) = f(0) ≥ 0 and g(1) = f(1) − 1 ≤ 0
- If either is 0 we are done
- Otherwise g(0) > 0 > g(1), and IVT gives c with g(c) = 0. ∎

**Corollary 121.3.** A continuous function maps an interval to an interval. (Image of an interval has no gaps.)

### Extreme Value Theorem

**Theorem 121.4 (EVT).** If f is continuous on [a, b], then f is bounded and attains its maximum and minimum: there exist p, q ∈ [a, b] with f(q) ≤ f(x) ≤ f(p) for all x.

![Extreme Value Theorem](assets/ch121-evt.svg)

*Proof.* *Step 1: f is bounded above.* If not, for each n pick xₙ ∈ [a, b] with f(xₙ) > n. (xₙ) is bounded, so by Bolzano–Weierstrass a subsequence x_{nₖ} → c ∈ [a, b] (a ≤ x_{nₖ} ≤ b ⇒ a ≤ c ≤ b by the order limit law). By continuity f(x_{nₖ}) → f(c), a convergent hence bounded sequence — but f(x_{nₖ}) > nₖ → ∞. Contradiction.
*Step 2: the sup is attained.* Let M = sup f([a, b]) (exists by Step 1 and Completeness). For each n pick yₙ with f(yₙ) > M − 1/n. By B–W, a subsequence y_{nₖ} → p ∈ [a, b]. Then f(y_{nₖ}) → f(p), and M − 1/nₖ < f(y_{nₖ}) ≤ M squeezes it to M. So f(p) = M. The minimum follows by applying this to −f. ∎

**Why both hypotheses matter.** f(x) = x on (0, 1): no max (not closed). f(x) = 1/x on (0, 1]: unbounded (not closed at 0). A discontinuous function such as f(x) = x for x < 1, f(1) = 0 on [0, 1]: sup = 1 is not attained.

**Corollary 121.5.** If f is continuous on [a, b], then its range is the closed interval [min f, max f] (EVT + IVT).

**Example 121.9.** Show f(x) = x³ − 3x + 1 has exactly three real roots.

*Solution.*

- f(−2) = −1, f(−1) = 3, f(1) = −1, f(2) = 3: three sign changes, so IVT gives a root in each of (−2, −1), (−1, 1), (1, 2)
- A cubic has at most three roots, so exactly three.

---

## 121.3 Uniform continuity (introduction)

In the ε–δ definition δ may depend on the point a. When a single δ works for all points of the domain at once, f is **uniformly continuous**.

**Definition.** f : D → ℝ is *uniformly continuous* on D if ∀ε > 0 ∃δ > 0 such that ∀ x, y ∈ D with |x − y| < δ: |f(x) − f(y)| < ε.

(Quantifier order: ∃δ comes *before* "∀ x, y", whereas for plain continuity ∀a ∃δ.)

![Uniform continuity fails for 1/x](assets/ch121-not-uniform.svg)

**Example 121.10 (1/x on (0, 1]).** Not uniformly continuous.

- Take ε = 1
- For any δ > 0 choose n with 1/n < δ, and x = 1/n, y = 1/(2n): |x − y| = 1/(2n) < δ but |f(x) − f(y)| = |n − 2n| = n ≥ 1. ∎

**Example 121.11 (x² on ℝ).** Not uniformly continuous: x = n + 1/n, y = n gives |x − y| = 1/n → 0 yet |x² − y²| = 2 + 1/n² > 2.
On any bounded set such as [−M, M], however, |x² − y²| ≤ 2M|x − y| so δ = ε/(2M) works.

**Example 121.12 (√x on [0, ∞)).** Uniformly continuous: for x, y ≥ 0, |√x − √y| ≤ √|x − y| (for x ≥ y: √x ≤ √y + √(x − y), by squaring), so δ = ε² works. Compare: √x has infinite slope at 0, but the *total* rise is controlled.

**Theorem 121.6 (Heine–Cantor).** A continuous function on a closed bounded interval [a, b] is uniformly continuous.

*Proof.* Suppose not. Then for some ε > 0 and every n there are xₙ, yₙ ∈ [a, b] with |xₙ − yₙ| < 1/n and |f(xₙ) − f(yₙ)| ≥ ε. By B–W choose x_{nₖ} → c ∈ [a, b]. Then y_{nₖ} → c as well (|y_{nₖ} − c| ≤ 1/nₖ + |x_{nₖ} − c|). By continuity at c (and Theorem 121.1) f(x_{nₖ}) → f(c) and f(y_{nₖ}) → f(c), so |f(x_{nₖ}) − f(y_{nₖ})| → 0, contradicting ≥ ε. ∎

So compactness (closed and bounded) upgrades continuity to uniform continuity — the key to integrability of continuous functions in 121.6.

---

## 121.4 The derivative as a limit

**Definition.** f is **differentiable at a** if

  f′(a) = lim_{h→0} [f(a + h) − f(a)]/h = lim_{x→a} [f(x) − f(a)]/(x − a)

exists (finite). Geometrically f′(a) is the slope of the tangent line, the limit of slopes of secant lines.

**Theorem 121.7.** Differentiable at a ⇒ continuous at a.

*Proof.* f(x) − f(a) = [(f(x) − f(a))/(x − a)] · (x − a) → f′(a) · 0 = 0. ∎

The converse fails: |x| is continuous at 0 but (|h| − 0)/h = ±1 has no limit.

**Example 121.13 (From the definition).** (a) f(x) = x²:

- [(x + h)² − x²]/h = 2x + h → 2x
- (b) f(x) = √x at x = 4: (√(4 + h) − 2)/h = 1/(√(4 + h) + 2) → 1/4
- (c) f(x) = 1/x: [1/(x + h) − 1/x]/h = −1/(x(x + h)) → −1/x².

**Theorem 121.8 (Rules).** If f, g are differentiable at a, then (f + g)′ = f′ + g′; (fg)′(a) = f′(a)g(a) + f(a)g′(a); (f/g)′ = (f′g − fg′)/g² if g(a) ≠ 0.

*Proof of the product rule.* f(a + h)g(a + h) − f(a)g(a) = f(a + h)[g(a + h) − g(a)] + g(a)[f(a + h) − f(a)]. Divide by h; as h → 0, f(a + h) → f(a) (Theorem 121.7), so the limit is f(a)g′(a) + g(a)f′(a). ∎

**Theorem 121.9 (Chain rule).** If g is differentiable at a and f is differentiable at g(a), then (f∘g)′(a) = f′(g(a))g′(a).

*Proof.* Define φ(y) = [f(y) − f(b)]/(y − b) for y ≠ b = g(a), and φ(b) = f′(b). Then φ is continuous at b and f(y) − f(b) = φ(y)(y − b) for all y (this handles y = b when g(x) = g(a)). So [f(g(x)) − f(g(a))]/(x − a) = φ(g(x)) · [g(x) − g(a)]/(x − a) → φ(b) g′(a) = f′(g(a))g′(a), since g is continuous at a. ∎

**Example 121.14 (A differentiable function with a discontinuous derivative).** f(x) = x² sin(1/x), f(0) = 0.

- At 0: |f(h)/h| = |h sin(1/h)| ≤ |h| → 0, so f′(0) = 0
- For x ≠ 0, f′(x) = 2x sin(1/x) − cos(1/x), which oscillates near 0 (the term cos(1/x) has no limit), so f′ is not continuous at 0.

**Example 121.15 (Nowhere trivial cases).** f(x) = |x| is not differentiable at 0

- f(x) = x^{1/3} has a vertical tangent at 0 (difference quotient h^{−2/3} → ∞): not differentiable
- A continuous function that is nowhere differentiable (Weierstrass's function Σ aⁿcos(bⁿπx), with 0 < a < 1, b an odd integer, ab > 1 + 3π/2) exists, a surprise to nineteenth-century mathematicians.

---

## 121.5 Fermat, Rolle, and the Mean Value Theorem

**Theorem 121.10 (Fermat's theorem).** If f has a local maximum or minimum at an interior point c and f′(c) exists, then f′(c) = 0.

*Proof.* Suppose a local max. For small h > 0, [f(c + h) − f(c)]/h ≤ 0, so f′(c) ≤ 0 (order limit law); for small h < 0 the quotient is ≥ 0, so f′(c) ≥ 0. Hence f′(c) = 0. ∎

**Theorem 121.11 (Rolle's theorem).** If f is continuous on [a, b], differentiable on (a, b) and f(a) = f(b), then f′(c) = 0 for some c ∈ (a, b).

*Proof.* By EVT, f has a max M and min m on [a, b]. If M = m, f is constant and f′ ≡ 0. Otherwise, since f(a) = f(b), at least one of M, m is attained at an interior point c, where f′(c) = 0 by Fermat. ∎

**Theorem 121.12 (Mean Value Theorem, MVT).** If f is continuous on [a, b] and differentiable on (a, b), there is c ∈ (a, b) with

  f′(c) = [f(b) − f(a)]/(b − a).

![Mean Value Theorem](assets/ch121-mvt.svg)

*Proof.* Let h(x) = f(x) − f(a) − [(f(b) − f(a))/(b − a)](x − a), subtracting the chord. h is continuous on [a, b], differentiable on (a, b), and h(a) = h(b) = 0. By Rolle's theorem, h′(c) = 0, i.e. f′(c) = (f(b) − f(a))/(b − a). ∎

**Why each hypothesis matters.** f(x) = |x| on [−1, 1] is continuous but not differentiable at 0; chord slope 0, yet |x|′ = ±1 everywhere else. And f(x) = x on [0, 1), f(1) = 0 has a jump at 1 (not continuous on [0, 1]): chord slope 0 but f′ ≡ 1.

**Corollaries of the MVT.**
1. **f′ = 0 on an interval ⇒ f constant.** For x < y, f(y) − f(x) = f′(c)(y − x) = 0.
2. **f′ = g′ ⇒ f − g constant.**
3. **f′ > 0 (≥ 0) on an interval ⇒ f strictly increasing (increasing).** f(y) − f(x) = f′(c)(y − x) > 0.
4. **Lipschitz bound.** If |f′| ≤ M on an interval, then |f(x) − f(y)| ≤ M|x − y|; in particular f is uniformly continuous.
5. **Cauchy's MVT.** If f, g are continuous on [a, b], differentiable on (a, b), g′ ≠ 0, then [f(b) − f(a)]/[g(b) − g(a)] = f′(c)/g′(c) for some c. (Apply Rolle to h = f(x)[g(b) − g(a)] − g(x)[f(b) − f(a)].) This is the heart of **L'Hôpital's rule**: if f(a) = g(a) = 0, then f(x)/g(x) = f′(c)/g′(c) with c between a and x, so the limit of f/g equals the limit of f′/g′ when the latter exists.

**Example 121.16 (Rolle verification).** f(x) = x³ − 3x on [−√3, √3]: f(±√3) = 0, f′(x) = 3x² − 3 = 0 at x = ±1 ∈ (−√3, √3). ∎

**Example 121.17 (MVT verification).** f(x) = x² on [1, 3]:

- Slope (9 − 1)/2 = 4 = 2c ⇒ c = 2
- For ln x on [1, e]: slope 1/(e − 1) = 1/c ⇒ c = e − 1 ≈ 1.718 ∈ (1, e).

**Example 121.18 (Inequalities from MVT).** (a) |sin a − sin b| ≤ |a − b|, since |cos c| ≤ 1.

- (b) For x > 0, x/(1 + x) < ln(1 + x) < x: apply MVT to ln on [1, 1 + x]: ln(1 + x) = x/c with 1 < c < 1 + x, so x/(1 + x) < ln(1 + x) < x
- (c) eˣ ≥ 1 + x for all x: for x > 0, eˣ − 1 = eᶜx > x
- For x < 0 similarly (eᶜ < 1 but x < 0, so eᶜx > x)
- (d) Speed trap: a car covers 150 km in 2 hours
- At some instant its speed was exactly 75 km/h.

**Example 121.19.** If f′(x) = 2x and f(0) = 1, then f(x) = x² + 1: f − x² has zero derivative, so is constant (Corollary 1).

**Example 121.20 (Roots of derivatives).** If a differentiable f has n distinct zeros, then f′ has at least n − 1 zeros, f″ at least n − 2 zeros, etc. (Rolle between consecutive zeros.)

---

## 121.6 The Riemann integral via upper and lower sums

Let f be bounded on [a, b]. A **partition** is P = {a = x₀ < x₁ < … < xₙ = b}; Δxᵢ = xᵢ − xᵢ₋₁. On each subinterval put mᵢ = inf f, Mᵢ = sup f. Then

  L(f, P) = Σ mᵢ Δxᵢ ≤ U(f, P) = Σ Mᵢ Δxᵢ.

![Upper and lower sums](assets/ch121-upper-lower.svg)

**Lemma 121.13 (Refinement).** If P′ ⊇ P (finer), then L(f, P) ≤ L(f, P′) ≤ U(f, P′) ≤ U(f, P). *Proof.* Adding one point splits [xᵢ₋₁, xᵢ] into two pieces whose infima are each ≥ mᵢ (and suprema ≤ Mᵢ). ∎
**Corollary.** For *any* two partitions P, Q: L(f, P) ≤ U(f, Q) (compare both with P ∪ Q). So every lower sum is below every upper sum.

**Definition.** The **lower integral** is L(f) = sup_P L(f, P) and the **upper integral** is U(f) = inf_P U(f, P); L(f) ≤ U(f) by the Corollary. f is **Riemann integrable** if L(f) = U(f), and ∫ₐᵇ f is the common value.

**Theorem 121.14 (Riemann criterion).** A bounded f is integrable on [a, b] iff for every ε > 0 there is a partition P with U(f, P) − L(f, P) < ε.

*Proof.* (⇐) L(f, P) ≤ L(f) ≤ U(f) ≤ U(f, P), so 0 ≤ U(f) − L(f) < ε for all ε. (⇒) Pick P₁ with U(f, P₁) < ∫f + ε/2 and P₂ with L(f, P₂) > ∫f − ε/2; P = P₁ ∪ P₂ works by refinement. ∎

**Example 121.21 (∫₀² x² dx from the definition).** Use the uniform partition xₖ = 2k/n. Since x² is increasing, Mₖ = xₖ², mₖ = xₖ₋₁².
U_n = (2/n) Σ_{k=1}^{n} (2k/n)² = (8/n³) · n(n + 1)(2n + 1)/6 = 4(n + 1)(2n + 1)/(3n²) → 8/3.
L_n = (8/n³) Σ_{k=0}^{n−1} k² = 4(n − 1)(2n − 1)/(3n²) → 8/3.
For n = 4: U₄ = 3.75, L₄ = 1.75 (the figure). Since U_n − L_n = 8/n → 0 and both → 8/3, f is integrable with ∫₀² x² dx = 8/3.

**Theorem 121.15 (Continuous ⇒ integrable).** If f is continuous on [a, b], it is integrable.

*Proof.* By Heine–Cantor, f is uniformly continuous. Given ε > 0 choose δ with |x − y| < δ ⇒ |f(x) − f(y)| < ε/(b − a). Take a partition of mesh < δ. On each subinterval, f attains its max and min (EVT) at points within δ of each other, so Mᵢ − mᵢ < ε/(b − a). Then U − L = Σ (Mᵢ − mᵢ)Δxᵢ < ε. Apply Theorem 121.14. ∎

**Theorem 121.16 (Monotone ⇒ integrable).** If f is monotone on [a, b], it is integrable.

*Proof.* Say f increasing; take n equal pieces of width Δ = (b − a)/n. Then U − L = Σ (f(xᵢ) − f(xᵢ₋₁))Δ = (f(b) − f(a))(b − a)/n → 0 (telescoping). ∎

**Example 121.22 (Non-integrable).** On [0, 1], the Dirichlet function has Mᵢ = 1 and mᵢ = 0 on every subinterval (density), so U = 1 and L = 0 for every partition:

- L(f) ≠ U(f)
- Not integrable
- (Lebesgue integration, a more powerful theory, handles it: the integral is 0.)

**Theorem 121.17 (Properties).** For integrable f, g on [a, b]: (a) ∫(f + g) = ∫f + ∫g and ∫cf = c∫f; (b) f ≤ g ⇒ ∫f ≤ ∫g; (c) |∫f| ≤ ∫|f|; (d) for a < c < b, ∫ₐᵇ = ∫ₐᶜ + ∫ᶜᵇ; (e) if m ≤ f ≤ M, then m(b − a) ≤ ∫f ≤ M(b − a). (Each follows by comparing upper and lower sums.)

**Example 121.23 (Mean value theorem for integrals).** If f is continuous on [a, b] there is c ∈ [a, b] with ∫ₐᵇ f = f(c)(b − a).

- *Proof.* By (e) with m = min f, M = max f, the average (1/(b − a))∫f lies in [m, M], by IVT it is f(c) for some c. ∎

---

## 121.7 The Fundamental Theorem of Calculus

The FTC connects the two limits that define calculus — slopes (derivatives) and areas (integrals).

![FTC: accumulated area](assets/ch121-ftc.svg)

**Theorem 121.18 (FTC, Part 1).** Let f be continuous on [a, b] and F(x) = ∫ₐˣ f(t) dt. Then F is differentiable on (a, b) and F′(x) = f(x).

*Proof.* For h ≠ 0 small, F(x + h) − F(x) = ∫ₓ^{x+h} f(t) dt (property (d)). Hence

  [F(x + h) − F(x)]/h − f(x) = (1/h) ∫ₓ^{x+h} [f(t) − f(x)] dt.

Given ε > 0, continuity at x gives δ with |f(t) − f(x)| < ε whenever |t − x| < δ. For 0 < |h| < δ, by property (c) the right side is at most (1/|h|) · ε|h| = ε. Thus the difference quotient → f(x). ∎

**Theorem 121.19 (FTC, Part 2: evaluation).** If f is integrable on [a, b] and F is continuous on [a, b], differentiable on (a, b) with F′ = f, then ∫ₐᵇ f = F(b) − F(a).

*Proof.* Let P be any partition. By the MVT on each [xᵢ₋₁, xᵢ] there is tᵢ with F(xᵢ) − F(xᵢ₋₁) = F′(tᵢ)Δxᵢ = f(tᵢ)Δxᵢ. Summing (telescoping), F(b) − F(a) = Σ f(tᵢ)Δxᵢ, which lies between L(f, P) and U(f, P). So L(f, P) ≤ F(b) − F(a) ≤ U(f, P) for every P, forcing F(b) − F(a) = ∫f. ∎

**Example 121.24.** ∫₀² x² dx = [x³/3]₀² = 8/3, matching Example 121.21 — the definition-based computation is painful; FTC makes it one line.

**Example 121.25 (Derivative of an accumulation function).** (a) d/dx ∫₁ˣ √(1 + t⁴) dt = √(1 + x⁴).

- (b) d/dx ∫₁^{x²} t³ dt = (x²)³ · 2x = 2x⁷ (FTC + chain rule)
- (c) d/dx ∫ₓ^{0} sin t² dt = −sin x².

**Example 121.26.** ∫₀^π sin x dx = [−cos x]₀^π = 2. And ∫₁⁴ (3√x) dx = [2x^{3/2}]₁⁴ = 16 − 2 = 14.

**Remark.** Part 1 says every continuous function has an antiderivative. Not every antiderivative is "elementary": e^{−x²} has the antiderivative ∫₀ˣ e^{−t²} dt, even though no formula in elementary functions exists.

---

## 121.8 Sequences of functions and uniform convergence (introduction)

For each n let fₙ : D → ℝ. We say **fₙ → f pointwise** on D if for every x ∈ D, fₙ(x) → f(x), i.e. ∀x ∀ε ∃N(x, ε) such that n ≥ N ⇒ |fₙ(x) − f(x)| < ε. We say **fₙ → f uniformly** (fₙ ⇉ f) if

  ∀ε ∃N (depending only on ε) ∀n ≥ N ∀x ∈ D: |fₙ(x) − f(x)| < ε,

equivalently sup_{x∈D} |fₙ(x) − f(x)| → 0. Graphically, for large n the whole graph of fₙ lies inside the ε-tube around f.

![Uniform convergence tube](assets/ch121-uniform-tube.svg)

**Example 121.27 (Pointwise but not uniform).** fₙ(x) = xⁿ on [0, 1].

- For x < 1, xⁿ → 0
- At x = 1, 1ⁿ = 1
- Therefore: fₙ → f with f(x) = 0 for x < 1, f(1) = 1 — a *discontinuous* limit of continuous functions
- Not uniform: sup|fₙ − f| ≥ sup_{x<1} xⁿ = 1 for every n
- concretely, take ε = ¼ and x = 2^{−1/n} < 1: then |fₙ(x) − f(x)| = xⁿ = ½ ≥ ε.

![xⁿ on [0,1]](assets/ch121-x-power-n.svg)

**Example 121.28 (Uniform).** fₙ(x) = sin(nx)/n → 0 uniformly on ℝ because |fₙ| ≤ 1/n. fₙ(x) = x/n → 0 pointwise on ℝ, uniformly on [0, 1] (sup = 1/n) but *not* uniformly on ℝ (sup = ∞).

**Example 121.29 (Spike).** fₙ(x) = xⁿ(1 − xⁿ) on [0, 1] → 0 pointwise, but at x = 2^{−1/n}, fₙ = ¼, so sup|fₙ| = ¼ for all n: not uniform.

**Theorem 121.20 (Uniform limit of continuous functions is continuous).** If fₙ are continuous on D and fₙ ⇉ f, then f is continuous on D.

*Proof (the ε/3 argument).* Fix a ∈ D and ε > 0. Choose n with |fₙ(x) − f(x)| < ε/3 for all x. Since fₙ is continuous at a, choose δ with |fₙ(x) − fₙ(a)| < ε/3 for |x − a| < δ. Then |f(x) − f(a)| ≤ |f(x) − fₙ(x)| + |fₙ(x) − fₙ(a)| + |fₙ(a) − f(a)| < ε. ∎

So Example 121.27's limit could not have been uniform — consistent with the theorem (the limit is discontinuous).

**Theorem 121.21 (Integration passes through uniform limits).** If fₙ are continuous on [a, b] and fₙ ⇉ f then ∫ₐᵇ fₙ → ∫ₐᵇ f.

*Proof.* |∫fₙ − ∫f| ≤ ∫|fₙ − f| ≤ sup|fₙ − f| · (b − a) → 0. ∎

**Warning (pointwise convergence is not enough).** fₙ(x) = n x (1 − x²)ⁿ on [0, 1] → 0 pointwise, but ∫₀¹ fₙ = n/(2(n + 1)) → ½ ≠ 0. Also, **derivatives need more**: fₙ(x) = sin(nx)/√n → 0 uniformly but fₙ′(x) = √n cos(nx) does not converge. The correct theorem: if fₙ′ converge uniformly (and fₙ(x₀) converges at one point), then fₙ converges uniformly to a differentiable f with f′ = lim fₙ′.

**Theorem 121.22 (Weierstrass M-test).** If |fₙ(x)| ≤ Mₙ for all x ∈ D and ΣMₙ converges, then Σfₙ converges uniformly (and absolutely) on D.

*Proof.* For m > n, |Σ_{k=n+1}^{m} fₖ(x)| ≤ Σ_{k=n+1}^{m} Mₖ, small independent of x. Cauchy's criterion holds uniformly; letting m → ∞ gives uniform convergence. ∎

**Example 121.30.** Σ sin(nx)/n² converges uniformly on ℝ (Mₙ = 1/n²), so the sum is a continuous function, and can be integrated term by term: ∫₀^π Σ sin(nx)/n² dx = Σ (1 − cos nπ)/n³ = Σ_{n odd} 2/n³ = 2 · (7/8) ζ(3) ≈ 2.1036.
Likewise Σ xⁿ/n! converges uniformly on every [−R, R] (Mₙ = Rⁿ/n!), so the exponential function is continuous and, by the term-by-term differentiation theorem, equals its own derivative.

---

## Common Mistakes

1. **Choosing δ depending on x in a uniform-continuity proof.** Uniform continuity needs one δ for all points.
2. **Forgetting "closed and bounded" in the EVT** or "continuous on the closed interval" in IVT/MVT.
3. **Using the MVT without checking differentiability** on the *open* interval (|x| on [−1, 1]).
4. **Assuming f′(c) = 0 means extremum.** f(x) = x³ has f′(0) = 0 but no extremum. Fermat's theorem is one-directional.
5. **Believing differentiable ⇒ continuous derivative.** Example 121.14.
6. **Swapping limits and integrals/derivatives with only pointwise convergence.**
7. **Writing "ε depends on N"** — it is N that depends on ε.
8. **Integrability = continuity.** Monotone functions with infinitely many jumps are integrable; only the Dirichlet-type functions fail.
9. **Applying FTC Part 2 without an antiderivative that is continuous on the closed interval** (∫₋₁¹ 1/x² dx ≠ [−1/x]₋₁¹ = −2, because 1/x² is unbounded).

---

## Practice Sets

### Level A — Skills

1. Prove from the ε–δ definition that f(x) = 5x + 2 is continuous at x = 1, and give δ for ε = 0.01.
2. Prove f(x) = x² is continuous at 3 using δ = min{1, ε/7}.
3. Prove f(x) = 1/x is continuous at 2 using δ = min{1, 2ε}.
4. Show that x⁵ − 5x + 1 = 0 has at least three real roots by evaluating at −2, 0, 1, 2 (IVT).
5. Show cos x = x has a solution in [0, 1].
6. Find the value of c guaranteed by Rolle's theorem for f(x) = x³ − 3x on [−√3, √3], and by the MVT for f(x) = x³ on [0, 2].
7. Using the limit definition find f′(x) for f(x) = 1/x and f′(4) for f(x) = √x.
8. Show f(x) = |x − 2| is continuous but not differentiable at 2.
9. For f(x) = x on [0, 1] with n = 4 equal pieces compute U(f, P) and L(f, P).
10. For f(x) = x² on [0, 1], compute U_n and L_n and the limit.
11. Evaluate ∫₀² (3x² − 2x) dx, and ∫₁⁴ 3√x dx.
12. Find (a) d/dx ∫₀^{x} cos(t²) dt, (b) d/dx ∫₁^{x²} t³ dt, (c) d/dx ∫_{x}^{π} sin t² dt.
13. Determine whether fₙ(x) = x/n converges pointwise/uniformly to 0 on [0, 1] and on ℝ.
14. Show fₙ(x) = sin(nx)/n → 0 uniformly on ℝ.

### Level B — Applications and proofs

15. Prove f is continuous at a iff for every sequence xₙ → a we have f(xₙ) → f(a). (Both directions.)
16. If f is continuous at a and f(a) > 0, prove f(x) > f(a)/2 in some interval around a.
17. Prove: if f, g are continuous at a then fg is continuous at a (ε–δ).
18. Prove every polynomial of odd degree has a real root.
19. A continuous f : [0, 1] → [0, 1] has a fixed point (prove it). Give a counterexample if "continuous" or "[0, 1]" is dropped.
20. Give an example (with explanation) of a function on [0, 1] that is (a) continuous, unbounded; (b) bounded, no max; (c) both impossible if continuity on closed [0, 1] is assumed. Which statements (a)–(c) can really happen?
21. Prove √x is uniformly continuous on [0, ∞).
22. Prove x² is not uniformly continuous on ℝ, but is on [−5, 5].
23. Prove differentiable ⇒ continuous, and give a function continuous everywhere but not differentiable at one point.
24. From the definition, prove the product rule (fg)′ = f′g + fg′.
25. Show f(x) = x² sin(1/x) (f(0) = 0) is differentiable at 0 and compute f′(0); explain why f′ is not continuous at 0.
26. Use the MVT to prove (a) |sin a − sin b| ≤ |a − b|; (b) x/(1 + x) < ln(1 + x) < x for x > 0; (c) eˣ > 1 + x for x ≠ 0.
27. Prove: if f′(x) = 0 for all x in an interval, f is constant. Prove that if f′ = g′ then f − g is constant. Hence find f if f′(x) = cos x and f(0) = 3.
28. Prove: a differentiable function with f′ > 0 on an interval is strictly increasing; and with |f′| ≤ 3 is Lipschitz with constant 3.
29. Prove that bounded monotone functions on [a, b] are integrable using Theorem 121.14 and the telescoping trick.
30. Show that f = 1 on [0, 1] ∩ ℚ and 0 otherwise is not Riemann integrable.
31. Prove |∫ₐᵇ f| ≤ ∫ₐᵇ |f| and the mean value theorem for integrals.
32. Use the Weierstrass M-test to show Σ xⁿ/n² converges uniformly on [−1, 1], and Σ cos(nx)/2ⁿ on ℝ. Is the second sum continuous?

### Level C — Challenge / HOTS

33. Show fₙ(x) = xⁿ(1 − xⁿ) → 0 pointwise on [0, 1] but not uniformly (find sup|fₙ|).
34. Prove: a uniform limit of continuous functions is continuous (the ε/3 argument).
35. Show fₙ(x) = n x (1 − x²)ⁿ on [0, 1] has pointwise limit 0 but ∫₀¹ fₙ → ½. What does this say about interchange of limit and integral?
36. Show fₙ(x) = sin(nx)/√n → 0 uniformly but fₙ′ does not converge at x = 0. 
37. Prove the Heine–Cantor theorem by contradiction using Bolzano–Weierstrass.
38. (Darboux property.) If f is differentiable on [a, b] with f′(a) < 0 < f′(b), prove there exists c ∈ (a, b) with f′(c) = 0. Conclude f′ has the intermediate value property even though f′ need not be continuous. (Hint: where does f attain its min on [a, b]?)
39. (L'Hôpital via Cauchy MVT.) Prove that if f(a) = g(a) = 0 and lim_{x→a} f′/g′ = L then lim f/g = L, and use it to find lim_{x→0} (1 − cos x)/x².
40. (Thomae's function.) T(x) = 1/q for x = p/q in lowest terms, T(x) = 0 for x irrational. Prove T is continuous at every irrational and discontinuous at every rational, and integrable on [0, 1] with integral 0 (use Theorem 121.14: only finitely many points with T ≥ ε).
41. Prove that if f is continuous on [a, b], and ∫ₐᵇ f² = 0, then f ≡ 0. Where does continuity matter?
42. Prove that a function with |f(x) − f(y)| ≤ (x − y)² for all x, y is constant.
43. Let fₙ(x) = x/(1 + nx²) on ℝ. Show fₙ → 0 uniformly, find sup|fₙ| = 1/(2√n), but that fₙ′(0) = 1 does not converge to the derivative 0 of the limit.

---

## Chapter Summary

- **Continuity** is an ε–δ statement, equivalent to sequential continuity; sums, products, quotients, compositions preserve it.
- **IVT** (continuous functions have no jumps) and **EVT** (closed bounded interval ⇒ max/min attained) both rest on Completeness (via sup and Bolzano–Weierstrass).
- **Uniform continuity** = a single δ for all points; continuous on [a, b] ⇒ uniformly continuous (Heine–Cantor).
- **Derivative** = limit of difference quotients; differentiable ⇒ continuous; product and chain rules come from the definition.
- **Fermat ⇒ Rolle ⇒ MVT ⇒** monotonicity tests, constant-function theorem, Lipschitz bounds, Cauchy MVT, L'Hôpital.
- **Riemann integral** = common value of sup of lower sums and inf of upper sums; integrable iff U − L can be made small; continuous and monotone functions are integrable.
- **FTC:** F(x) = ∫ₐˣ f is an antiderivative of continuous f; ∫ₐᵇ F′ = F(b) − F(a).
- **Uniform convergence** preserves continuity and (on [a, b]) integrals; pointwise convergence does not. Derivatives need uniform convergence of the derivatives. The M-test is the standard way to prove uniform convergence of series.

---

## Answer Key

**1.** |f(x) − f(1)| = 5|x − 1| < ε if δ = ε/5. For ε = 0.01, δ = 0.002.

**2.** For |x − 3| < 1, |x + 3| < 7; so |x² − 9| < 7|x − 3| < ε if |x − 3| < ε/7.

**3.** For |x − 2| < 1, x > 1; |1/x − 1/2| = |x − 2|/(2x) < |x − 2|/2 < ε if |x − 2| < 2ε.

**4.** p(x) = x⁵ − 5x + 1: p(−2) = −21, p(0) = 1, p(1) = −3, p(2) = 23 (check: −32 + 10 + 1 = −21; 32 − 10 + 1 = 23). Sign changes on (−2, 0), (0, 1), (1, 2): three roots.

**5.** g(x) = cos x − x: g(0) = 1 > 0, g(1) = cos 1 − 1 ≈ −0.46 < 0; IVT. (Root ≈ 0.7391.)

**6.** x³ − 3x: c = ±1. For x³ on [0, 2]: slope (8 − 0)/2 = 4 = 3c² ⇒ c = 2/√3 ≈ 1.1547.

**7.** [1/(x + h) − 1/x]/h = −1/(x(x + h)) → −1/x². For √x at 4: 1/(√(4 + h) + 2) → 1/4.

**8.** |x − 2| is continuous (composition). At 2 the difference quotient is |h|/h = +1 for h > 0 and −1 for h < 0: no limit.

**9.** Δx = 1/4. U = ¼(¼ + ½ + ¾ + 1) = 10/16 = 5/8. L = ¼(0 + ¼ + ½ + ¾) = 3/8.

**10.** U_n = (1/n³) Σ k² = (n + 1)(2n + 1)/(6n²); L_n = (n − 1)(2n − 1)/(6n²). For n = 10: U = 0.385, L = 0.285. Both → 1/3.

**11.** [x³ − x²]₀² = 8 − 4 = 4. [2x^{3/2}]₁⁴ = 16 − 2 = 14.

**12.** (a) cos(x²). (b) x⁶ · 2x = 2x⁷. (c) −sin(x²).

**13.** Pointwise: x/n → 0 for each x. On [0, 1], sup = 1/n → 0: uniform. On ℝ, sup|x/n| = ∞: not uniform.

**14.** |sin(nx)/n| ≤ 1/n; sup → 0.

**15.** Theorem 121.1.

**16.** Take ε = f(a)/2: |x − a| < δ ⇒ f(x) > f(a) − f(a)/2 = f(a)/2 > 0.

**17.** fg(x) − fg(a) = f(x)(g(x) − g(a)) + g(a)(f(x) − f(a)); f is bounded near a by |f(a)| + 1; choose δ so each term < ε/2.

**18.** Example 121.7.

**19.** Example 121.8
   - Counterexamples: f(x) = x/2 + ... on (0, 1]: f(x) = x/2 maps (0, 1] to (0, ½] with no fixed point (domain not closed)
   - On [0, 1] with a jump, f(x) = 1 for x ≤ ½, 0 for x > ½ has no fixed point.

**20.** (a) f(x) = 1/x on (0, 1] — continuous, unbounded (domain not closed). (b) f(x) = x on (0, 1) — bounded, no max. (c) Neither can happen for a continuous function on closed [0, 1] (EVT). Also a discontinuous function on [0, 1] can be unbounded: f(0) = 0, f(x) = 1/x otherwise.

**21.** |√x − √y| ≤ √|x − y| (if x ≥ y, √x ≤ √y + √(x − y) since (√y + √(x − y))² = x + 2√(y(x − y)) ≥ x). Take δ = ε².

**22.** x = n + 1/n, y = n: |x − y| = 1/n, |x² − y²| = 2 + 1/n² > 2. On [−5, 5]: |x² − y²| ≤ 10|x − y|, δ = ε/10.

**23.** Theorem 121.7; |x| at 0.

**24.** See Theorem 121.8's proof.

**25.** |f(h)/h| = |h sin(1/h)| ≤ |h| → 0, so f′(0) = 0. For x ≠ 0, f′(x) = 2x sin(1/x) − cos(1/x), which has no limit as x → 0, so f′ is discontinuous at 0.

**26.** (a) |sin a − sin b| = |cos c||a − b| ≤ |a − b|. (b) ln(1 + x) = x/c, 1 < c < 1 + x. (c) For x > 0, eˣ − 1 = eᶜ x with eᶜ > 1; for x < 0, eˣ − 1 = eᶜ x with 0 < eᶜ < 1 and x < 0, so eᶜx > x.

**27.** Corollaries 1, 2. h(x) = f(x) − sin x has h′ = 0, so f(x) = sin x + 3.

**28.** f(y) − f(x) = f′(c)(y − x). With f′ > 0 we get f(y) > f(x); with |f′| ≤ 3, |f(y) − f(x)| ≤ 3|y − x|.

**29.** Theorem 121.16.

**30.** In any subinterval there are rationals and irrationals: M = 1, m = 0, so U = 1 and L = 0 for every partition.

**31.** −|f| ≤ f ≤ |f| ⇒ −∫|f| ≤ ∫f ≤ ∫|f|. Example 121.23.

**32.** |xⁿ/n²| ≤ 1/n² on [−1, 1]
   - |cos(nx)/2ⁿ| ≤ 2⁻ⁿ (geometric)
   - Yes, the second sum is continuous (Theorem 121.20)
   - In fact Σ cos(nx)/2ⁿ = (2 cos x − 1)/(5 − 4 cos x).

**33.** At x = 2^{−1/n}, xⁿ = ½, fₙ = ¼. sup|fₙ − 0| ≥ ¼ for every n; in fact sup = ¼ (maximum of t(1 − t) with t = xⁿ ∈ [0, 1]). Not uniform.

**34.** Theorem 121.20.

**35.** ∫₀¹ n x (1 − x²)ⁿ dx = n/(2(n + 1)) (substituting u = 1 − x²) → ½
   - Pointwise limit is 0 (for x ∈ (0, 1), (1 − x²)ⁿ decays geometrically faster than n grows)
   - Therefore: lim ∫fₙ ≠ ∫lim fₙ: pointwise convergence does not allow interchange.

**36.** |sin(nx)/√n| ≤ 1/√n → 0. fₙ′(0) = √n → ∞.

**37.** Theorem 121.6.

**38.** f continuous on [a, b] attains a min at some c
   - f′(a) < 0 means f decreases right after a, so c ≠ a
   - f′(b) > 0 means f(x) < f(b) for x just left of b, so c ≠ b
   - Therefore: c is interior, and Fermat gives f′(c) = 0
   - For general values y between f′(a), f′(b) apply this to f(x) − yx.

**39.** By the Cauchy MVT, f(x)/g(x) = (f(x) − f(a))/(g(x) − g(a)) = f′(c)/g′(c), c between a and x
   - As x → a, c → a
   - For (1 − cos x)/x²: f′/g′ = sin x/(2x) → ½, so the limit is ½.

**40.** Given ε, the set {x ∈ [0, 1] : T(x) ≥ ε} is finite (denominators ≤ 1/ε)
   - At an irrational a, choose δ so that the δ-neighbourhood avoids all those finitely many points: then |T(x) − 0| < ε
   - At a rational p/q, T(a) = 1/q but irrationals arbitrarily near have T = 0: discontinuous
   - For integrability enclose the finitely many bad points in small subintervals (total length < ε)
   - U < ε·1 + ε·1 and L = 0, so ∫T = 0.

**41.** If f(c) ≠ 0 then f² ≥ f(c)²/2 > 0 near c on an interval of positive length, so ∫f² > 0. Without continuity f = 1 at a single point is integrable with ∫f² = 0 but f ≢ 0.

**42.** |f(x) − f(y)|/|x − y| ≤ |x − y| → 0, so f′ ≡ 0 and f is constant.

**43.** fₙ′(x) = (1 − nx²)/(1 + nx²)², so critical points at x = ±1/√n, where fₙ = ±1/(2√n) → sup → 0: uniform convergence to 0
   - fₙ′(0) = 1 for all n but the limit function 0 has derivative 0: lim fₙ′(0) ≠ (lim fₙ)′(0)
   - Uniform convergence of fₙ alone does not give convergence of the derivatives.
