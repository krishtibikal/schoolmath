# Chapter 99 — Limits and Continuity
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Estimate limits from graphs and tables, and state what a limit means (and does not mean).
- Use the **algebra of limits** (sum, difference, product, quotient, power and composition rules) and evaluate limits by substitution, factoring, rationalizing (conjugates) and simplification.
- Use one-sided (left-hand and right-hand) limits to decide whether a limit exists.
- Describe vertical and horizontal asymptotes with limits (including limits at infinity).
- Apply the Squeeze (Sandwich) Theorem and prove and use the standard limits: (xⁿ − aⁿ)/(x − a), sin x / x, (1 − cos x)/x², tan x / x, (eˣ − 1)/x, (aˣ − 1)/x, ln(1 + x)/x and (1 + 1/x)ˣ.
- Give and use the formal ε–δ definition of a limit.
- Define continuity at a point and on an interval, use the algebra of continuous functions, classify discontinuities, find constants that make piecewise functions continuous, and apply the Intermediate Value Theorem.

## Vocabulary
**limit**, **one-sided limit** (left-hand / right-hand limit), **algebra of limits**, **indeterminate form**, **conjugate** (rationalizing factor), **infinite limit**, **limit at infinity**, **vertical asymptote**, **horizontal asymptote**, **Squeeze (Sandwich) Theorem**, **ε–δ definition**, **continuous**, **removable discontinuity**, **jump discontinuity**, **infinite discontinuity**, **greatest integer function** [x], **Intermediate Value Theorem (IVT)**.

---

## 99.1 What Is a Limit?
Calculus studies *change*, and its basic tool is the **limit**. We write

  lim (x→a) f(x) = L

and say "as x gets closer and closer to a (from both sides, but x ≠ a), the values f(x) get closer and closer to L."

**The limit depends on what f does *near* a, not at a.** The function may be undefined at a, or have a different value there.

**Example 99.1 — A hole.** Let f(x) = (x² − 1)/(x − 1).

- It is undefined at x = 1 (0/0).
- For x ≠ 1, factor: (x − 1)(x + 1)/(x − 1) = x + 1.
- The graph is the line y = x + 1 with a hole at (1, 2).
- Hence lim (x→1) f(x) = **2**.

![Limit with a hole](assets/ch099-hole.svg)

**Example 99.2 — A table.** To estimate lim (x→0) sin x / x (x in radians), compute values on both sides of 0. The table shows values approaching **1** from each side.

![Numerical limit table](assets/ch099-table.svg)

A table suggests a limit but does not prove it; algebra or a theorem (62.4) does.

**Why a limit is the right idea.** The instantaneous speed of a car at t = 2 s cannot be found as "distance ÷ time" (that would be 0/0). Instead we compute the average speed on [2, 2 + h] and see what it approaches as h → 0. For s(t) = 5t²: average speed = (5(2 + h)² − 20)/h = (20h + 5h²)/h = 20 + 5h → **20** as h → 0.

### One-sided limits
- lim (x→a⁻) f(x): approach from the **left** (x < a) — the *left-hand limit*.
- lim (x→a⁺) f(x): approach from the **right** (x > a) — the *right-hand limit*.

> **Theorem.** lim (x→a) f(x) = L **if and only if** both one-sided limits exist and equal L.

**Example 99.3 — Jump.** In the graph below, the left-hand limit at x = 3 is 2 and the right-hand limit is 4.

- Since 2 ≠ 4, **lim (x→3) f(x) does not exist (DNE)**.
- Note that f(3) = 4 (filled dot) is irrelevant to the limit.

![Jump discontinuity](assets/ch099-jump.svg)

**Example 99.4 — Absolute value.** Let f(x) = |x|/x (x ≠ 0).

- For x > 0: f(x) = 1.
- For x < 0: f(x) = −1.
- So lim (x→0⁺) f = 1 and lim (x→0⁻) f = −1, and **lim (x→0) |x|/x does not exist**.

**Example 99.5 — Greatest integer function.** [x] is the greatest integer ≤ x, so [2.7] = 2, [−1.2] = −2, [3] = 3.

- Just left of 3: [x] = 2.
- Just right of 3: [x] = 3.
- Hence lim (x→3⁻) [x] = 2, lim (x→3⁺) [x] = 3, and lim (x→3) [x] DNE.
- But lim (x→2.5) [x] = 2, since [x] is constant (= 2) near 2.5.

### The ε–δ definition (what "gets closer" really means)
> lim (x→a) f(x) = L means: for **every** ε > 0 there is a δ > 0 such that 0 < |x − a| < δ ⟹ |f(x) − L| < ε.

Think of it as a game: an opponent picks a tolerance ε around L on the y-axis; you must answer with a window δ around a on the x-axis so that every x in the window (except a itself) lands inside the tolerance band.

![Epsilon–delta picture](assets/ch099-epsdelta.svg)

**Example 99.6.** Prove lim (x→2)(3x − 1) = 5.

- *Scratch work:* |(3x − 1) − 5| = 3|x − 2|, which is < ε when |x − 2| < ε/3.
- *Proof:* Given ε > 0 choose **δ = ε/3**.
- If 0 < |x − 2| < δ then |(3x − 1) − 5| = 3|x − 2| < 3δ = ε. ∎

**Example 99.7 — A quadratic.** Prove lim (x→3) x² = 9.

- Here |x² − 9| = |x − 3||x + 3|.
- First restrict δ ≤ 1, so 2 < x < 4 and |x + 3| < 7.
- Then |x² − 9| < 7|x − 3|, which is < ε if |x − 3| < ε/7.
- Choose **δ = min(1, ε/7)**. ∎

---

## 99.2 Computing Limits Algebraically

### The algebra of limits
If lim (x→a) f(x) = L and lim (x→a) g(x) = M (both finite, same approach point), then:

| Rule | Statement |
|---|---|
| Sum / difference | lim [f ± g] = L ± M |
| Constant multiple | lim [c·f] = cL |
| Product | lim [f·g] = L·M |
| Quotient | lim [f/g] = L/M, provided M ≠ 0 |
| Power | lim [f(x)]ⁿ = Lⁿ (n a positive integer; for roots L ≥ 0 when n is even) |
| Composition | if g is continuous at L, lim g(f(x)) = g(L) |

**Direct substitution.** For polynomials, rational functions (denominator ≠ 0), roots, trig, exponential and log functions at points of their domains, lim (x→a) f(x) = f(a). **Always try this first.** For a polynomial p(x) = c₀ + c₁x + … + cₙxⁿ it follows from the sum, constant-multiple and power rules that lim (x→a) p(x) = p(a). For a rational function p(x)/q(x) with q(a) ≠ 0, lim = p(a)/q(a).

**Example 99.8.** lim (x→2) (3x² − x + 4) = 3(4) − 2 + 4 = **14**.

**Example 99.9.** lim (x→−1) (x³ + 2x)/(x² + 5) = (−1 − 2)/(1 + 5) = **−1/2**.

### The form 0/0 is *indeterminate*
If substitution gives 0/0, the limit may be anything or not exist. Rewrite the expression so the troublesome factor cancels.

**Example 99.10 — Factor.** lim (x→3) (x² − 9)/(x − 3) = lim (x + 3) = **6**.

**Example 99.11 — Factor a quadratic.** lim (x→2) (x² + 3x − 10)/(x² − 4) = lim (x + 5)(x − 2)/[(x + 2)(x − 2)] = lim (x + 5)/(x + 2) = **7/4**.

**Example 99.12 — Sum and difference of cubes.** lim (x→2) (x³ − 8)/(x² − 4) = lim (x − 2)(x² + 2x + 4)/[(x − 2)(x + 2)] = 12/4 = **3**.

**Example 99.13 — Conjugate (rationalize).** lim (x→0) (√(x + 4) − 2)/x. Multiply top and bottom by the conjugate √(x + 4) + 2:

(x + 4 − 4)/[x(√(x + 4) + 2)] = 1/(√(x + 4) + 2) → 1/(2 + 2) = **1/4**.

**Example 99.14 — Two radicals.** lim (x→0) (√(1 + x) − √(1 − x))/x. Multiply by the conjugate: [(1 + x) − (1 − x)]/[x(√(1 + x) + √(1 − x))] = 2/(√(1 + x) + √(1 − x)) → 2/2 = **1**.

**Example 99.15 — Complex fraction.** lim (h→0) [1/(3 + h) − 1/3]/h.

- Combine: [3 − (3 + h)]/[3h(3 + h)] ÷ h = −1/[3(3 + h)] → **−1/9**.
- Note: this is the derivative of 1/x at 3 (Chapter 100).

**Example 99.16 — Combine fractions.** lim (x→1) [1/(x − 1) − 2/(x² − 1)] = lim [(x + 1) − 2]/[(x − 1)(x + 1)] = lim 1/(x + 1) = **1/2**.

**Example 99.17 — Substitution of a variable.** lim (x→8) (x^(1/3) − 2)/(x − 8). Put t = x^(1/3), so x = t³ and t → 2: (t − 2)/(t³ − 8) = 1/(t² + 2t + 4) → **1/12**.

**Common denominators, factoring, conjugates, and cancelling common factors** are the standard "unlocking" tools.

### The key power limit
> **lim (x→a) (xⁿ − aⁿ)/(x − a) = n·aⁿ⁻¹** (n a positive integer; in fact true for every rational n).

*Proof (integer n).* xⁿ − aⁿ = (x − a)(xⁿ⁻¹ + xⁿ⁻²a + … + aⁿ⁻¹). Cancel (x − a); the second factor has n terms, each → aⁿ⁻¹. ∎ For rational n = p/q the result follows by substituting x = a + h and using the binomial series, or from the chain rule in Chapter 100.

**Example 99.18.** lim (x→2) (x⁵ − 32)/(x − 2) = 5·2⁴ = **80**.

**Example 99.19.** lim (x→1) (x^(3/2) − 1)/(x − 1) = (3/2)·1^(1/2) = **3/2**.

---

## 99.3 Infinite Limits and Limits at Infinity

### Infinite limits and vertical asymptotes
If f(x) grows without bound as x → a, write lim f(x) = ∞ (or −∞). The limit still *does not exist* as a number; the notation describes the behavior. The line x = a is a **vertical asymptote**.

**Example 99.20.** f(x) = 1/(x − 1).

- As x → 1⁺, x − 1 is a tiny positive number, so f → +∞.
- As x → 1⁻, f → −∞.
- Therefore lim (x→1) f(x) DNE, and x = 1 is a vertical asymptote.

### Limits at infinity and horizontal asymptotes
lim (x→∞) f(x) = L means f(x) approaches L as x grows without bound; then y = L is a **horizontal asymptote**.

**Rational functions — compare degrees (numerator degree n, denominator degree d):**
| Case | lim (x→±∞) |
|---|---|
| n < d | 0 |
| n = d | ratio of leading coefficients |
| n > d | ±∞ (no horizontal asymptote) |

**Method:** divide every term by the highest power of x in the denominator, using 1/xᵏ → 0.

**Example 99.21.** lim (x→∞) (2x + 1)/(x − 1) = lim (2 + 1/x)/(1 − 1/x) = **2**. The graph of f(x) = (2x + 1)/(x − 1) has horizontal asymptote y = 2 and vertical asymptote x = 1.

![Asymptotes](assets/ch099-asymptotes.svg)

**Example 99.22 — Radicals.** lim (x→∞) √(4x² + 1)/(x + 3).

- For x > 0, √(4x² + 1) ≈ 2x, so divide by x: √(4 + 1/x²)/(1 + 3/x) → **2**.
- As x → −∞, √(x²) = |x| = −x, so the limit is **−2**.

**Example 99.23 — ∞ − ∞ form.** lim (x→∞) (√(x² + x) − x). Multiply by the conjugate: x/(√(x² + x) + x) = 1/(√(1 + 1/x) + 1) → **1/2**.

---

## 99.4 Special Limits and the Squeeze Theorem

> **Squeeze (Sandwich) Theorem.** If g(x) ≤ f(x) ≤ h(x) near a (except possibly at a) and lim g = lim h = L, then lim f = L.

**Example 99.24.** Find lim (x→0) x² sin(1/x).

- The sine factor oscillates, so we cannot substitute.
- Bound the sine: −1 ≤ sin(1/x) ≤ 1, so −x² ≤ x² sin(1/x) ≤ x².
- Squeeze: both bounds → 0, so the limit is **0**.

![Squeeze theorem](assets/ch099-squeeze.svg)

**Why lim sin(1/x) does not exist.** sin(1/x) keeps oscillating between −1 and 1 faster and faster as x → 0, so it never settles on one value.

![sin(1/x) oscillation](assets/ch099-sin1x.svg)

### Trigonometric limits
**Why sin x / x → 1.** On the unit circle with 0 < x < π/2 (radians), compare three areas:

area △OAP = ½ sin x  <  area of sector OAP = ½ x  <  area △OAT = ½ tan x.

![Unit-circle areas](assets/ch099-unitcircle.svg)

Multiply by 2/sin x: 1 < x/sin x < 1/cos x, i.e. **cos x < sin x / x < 1**. As x → 0⁺, cos x → 1, so by the Squeeze Theorem sin x / x → 1. Because sin x / x is an even function, the left-hand limit is also 1.

> **Key trig limits (x in radians):**
> lim (x→0) sin x / x = 1, lim (x→0) tan x / x = 1, lim (x→0) (1 − cos x)/x = 0, **lim (x→0) (1 − cos x)/x² = 1/2.**

*Proof of the last one.* 1 − cos x = 2 sin²(x/2), so (1 − cos x)/x² = ½ · [sin(x/2)/(x/2)]² → ½ · 1² = ½. Then (1 − cos x)/x = x · (1 − cos x)/x² → 0 · ½ = 0.

**Example 99.25.** lim (x→0) sin(5x)/x = lim 5·[sin(5x)/(5x)] = 5·1 = **5**.

**Example 99.26.** lim (x→0) sin(3x)/sin(7x) = lim [sin 3x/(3x)]·[7x/sin 7x]·(3/7) = **3/7**.

**Example 99.27.** lim (x→0) (tan x − sin x)/x³.

- Write tan x − sin x = tan x (1 − cos x).
- Split: (tan x/x)·[(1 − cos x)/x²] → 1·½ = **1/2**.

**Example 99.28 — Shift the variable.** lim (x→π/2) (1 − sin x)/(π/2 − x)².

- Let y = π/2 − x → 0.
- Then sin x = cos y, so the limit is lim (1 − cos y)/y² = **1/2**.

**Example 99.29.** lim (x→a) (sin x − sin a)/(x − a).

- With h = x − a: [sin(a + h) − sin a]/h = [sin a (cos h − 1) + cos a sin h]/h = −sin a·(1 − cos h)/h + cos a·(sin h)/h → 0 + cos a = **cos a**.
- Note: this is the derivative of sin at a; likewise lim (cos x − cos a)/(x − a) = −sin a.

**Example 99.30.** lim (x→0) (cos x − cos 3x)/x². Use cos x − cos 3x = 2 sin 2x sin x: 2·[sin 2x/x]·[sin x/x] → 2·2·1 = **4**.

### Exponential and logarithmic limits
The number **e ≈ 2.71828** is defined by

> **lim (x→∞) (1 + 1/x)ˣ = e**, equivalently **lim (x→0) (1 + x)^(1/x) = e**.

![(1 + 1/x)^x approaches e](assets/ch099-eLimit.svg)

From this definition (and continuity of ln and exp) we get three more standard limits:

> **lim (x→0) ln(1 + x)/x = 1,  lim (x→0) (eˣ − 1)/x = 1,  lim (x→0) (aˣ − 1)/x = ln a** (a > 0).

*Proofs.* ln(1 + x)/x = ln[(1 + x)^(1/x)] → ln e = 1. For the second, put t = eˣ − 1, so x = ln(1 + t) and t → 0 as x → 0; then (eˣ − 1)/x = t/ln(1 + t) → 1. For the third, aˣ = e^(x ln a), so (aˣ − 1)/x = ln a · [(e^(x ln a) − 1)/(x ln a)] → ln a · 1.

**Example 99.31.** lim (x→0) (e^(3x) − 1)/x = 3·lim (e^(3x) − 1)/(3x) = **3**.

**Example 99.32.** lim (x→0) (2ˣ − 1)/x = **ln 2 ≈ 0.693**.

**Example 99.33.** lim (x→0) ln(1 + 5x)/x = 5·lim ln(1 + 5x)/(5x) = **5**.

**Example 99.34.** lim (x→∞) (1 + 2/x)ˣ.

- Put t = x/2: (1 + 1/t)^(2t) = [(1 + 1/t)ᵗ]² → **e²**.
- Application: in finance this is *continuous compounding*: P(1 + r/n)^(nt) → Peʳᵗ as n → ∞.

---

## 99.5 Continuity

A function f is **continuous at x = a** if all three hold:
1. f(a) is defined,
2. lim (x→a) f(x) exists,
3. lim (x→a) f(x) = f(a).

Equivalently: **left-hand limit = right-hand limit = f(a)**. Informally: you can draw the graph through x = a without lifting your pencil.

**Continuity on an interval.** f is continuous on (a, b) if it is continuous at every point there; on a closed interval [a, b] we additionally need lim (x→a⁺) f = f(a) and lim (x→b⁻) f = f(b) (one-sided continuity at the endpoints).

### The algebra of continuous functions
If f and g are continuous at a, then so are **f ± g, c·f, f·g, f/g (if g(a) ≠ 0)**, and if g is continuous at a and f is continuous at g(a), the composite **f ∘ g** is continuous at a. (All of these follow at once from the algebra of limits.)

Consequently, every **polynomial** is continuous on ℝ; every **rational function** is continuous wherever its denominator ≠ 0; |x|, sin x, cos x, eˣ are continuous on ℝ; tan x, sec x, ln x, √x and xⁿ (n negative) are continuous on their domains. For instance sin(x²) + |x − 1| is continuous everywhere because it is built from continuous pieces.

**Example 99.35 — |x| is continuous.** For x > 0, |x| = x; for x < 0, |x| = −x. At 0: left limit = right limit = 0 = |0|. ∎

### Types of discontinuity
![Three discontinuity types](assets/ch099-discontinuities.svg)

- **Removable:** limit exists but ≠ f(a) or f(a) undefined (a hole). Can be "repaired" by redefining f(a) = the limit.
- **Jump:** one-sided limits exist but differ.
- **Infinite:** at least one one-sided limit is ±∞ (vertical asymptote).
- **Oscillating:** like sin(1/x) at 0; the one-sided limits do not exist at all.

**Example 99.36 — Making a function continuous.** Find k so that f(x) = { kx + 1 if x ≤ 3; x² − k if x > 3 } is continuous at 3.
Left: 3k + 1. Right: 9 − k. Set equal: 4k = 8, so **k = 2**. Check: f(3) = 7 and the right limit is 9 − 2 = 7 ✓.

**Example 99.37 — Classify.** g(x) = (x² − 4)/(x² − 3x + 2) = (x − 2)(x + 2)/[(x − 1)(x − 2)].

- At x = 2 the factor cancels: lim = 4/1 = 4, a **removable** discontinuity.
- At x = 1 the denominator → 0 but the numerator → −3, so there is an **infinite** discontinuity (vertical asymptote x = 1).

**Example 99.38 — Removing a discontinuity.** f(x) = sin 3x / x (x ≠ 0), f(0) = k. Since lim (x→0) sin 3x / x = 3, f is continuous at 0 exactly when **k = 3**.

**Example 99.39 — Three pieces.** Find a so that

f(x) = { (1 − cos 4x)/x², x < 0;  a, x = 0;  √x / (√(16 + √x) − 4), x > 0 }

is continuous at 0. *Left:* (1 − cos 4x)/x² = 2 sin²(2x)/x² = 8·[sin 2x/(2x)]² → 8. *Right:* multiply by the conjugate: √x(√(16 + √x) + 4)/[(16 + √x) − 16] = √(16 + √x) + 4 → 8. So **a = 8**.

**Example 99.40 — Points of discontinuity of [x].** On ℝ the function [x] is continuous at every non-integer (it is locally constant) and has a jump discontinuity at every integer n, because [x] → n − 1 from the left and [x] = n from the right. So on the interval (0, 3) it is discontinuous at exactly **x = 1 and x = 2**.

**Example 99.41 — Composition.** f(x) = 1/(x² − 5x + 6) is continuous except where x² − 5x + 6 = (x − 2)(x − 3) = 0, i.e. x = 2, 3. Then sin f(x) is continuous at the same points, and nowhere else fails.

### The Intermediate Value Theorem (IVT)
> If f is continuous on [a, b] and N is any number between f(a) and f(b), then there is at least one c in (a, b) with f(c) = N.

Continuous functions cannot skip values.

**Example 99.42.** Show x³ − 2x − 1 = 0 has a root in (1, 2).

- Let f(x) = x³ − 2x − 1, continuous everywhere. f(1) = −2 < 0 and f(2) = 3 > 0, so by IVT there is a c in (1, 2) with f(c) = 0.
- Check: x³ − 2x − 1 = (x + 1)(x² − x − 1), with root (1 + √5)/2 ≈ 1.618.

![Intermediate Value Theorem](assets/ch099-ivt.svg)

**Example 99.43 — Bisection.** To locate the root of x³ + x − 1 = 0 more precisely:

- Endpoints: f(0) = −1, f(1) = 1.
- Midpoint 0.5: f = −0.375 < 0, so the root lies in (0.5, 1).
- Midpoint 0.75: f = 0.172 > 0, so the root lies in (0.5, 0.75).
- Midpoint 0.625: f = −0.131, so the root lies in (0.625, 0.75).
- Repeating halves the interval each time: the root is ≈ 0.682.

---

## Common Mistakes
- **Substituting and stopping at 0/0.** 0/0 means "do more algebra," not "the limit is 0" or "DNE."
- **Confusing f(a) with the limit.** The limit ignores the value at a.
- **Thinking "= ∞" means the limit exists.** An infinite limit describes unbounded growth; the limit as a real number does not exist.
- **Forgetting √(x²) = |x|** when x → −∞.
- **Using sin x / x → 1 with x in degrees.** It requires radians. Also sin 5x / x → 5, not 1.
- **Applying the IVT on a function with a discontinuity** (e.g., 1/x on [−1, 1] has no zero).
- **Treating "limit as x → a" as "plug in a" for [x], |x|/x or piecewise functions** without checking both sides.
- **Assuming (1 + 1/x)ˣ → 1** because 1 + 1/x → 1: the exponent grows at the same time. The form is 1^∞ and the limit is e.

---

## Practice Sets

### Level A — Skills
1. lim (x→3) (x² − 9)/(x − 3).
2. lim (x→2) (x² + x − 6)/(x − 2).
3. lim (x→0) (√(x + 9) − 3)/x.
4. lim (x→∞) (3x² − x)/(5x² + 2).
5. lim (x→∞) (4x + 1)/(x² + 3).
6. lim (x→0) sin(5x)/x, and lim (x→0) sin 3x / sin 7x.
7. Find lim (x→1⁺) 1/(x − 1) and lim (x→1⁻) 1/(x − 1). Does lim (x→1) 1/(x − 1) exist?
8. Find k so that f(x) = { kx + 1, x ≤ 3; x² − k, x > 3 } is continuous at x = 3.
9. Classify the discontinuities of g(x) = (x² − 4)/(x² − 3x + 2).
10. For s(t) = 5t², compute the average velocity on [2, 2 + h] and the limit as h → 0.
11. lim (x→2) (x⁵ − 32)/(x − 2).
12. lim (x→0) (1 − cos x)/x².
13. lim (x→0) sin 4x / tan 2x.
14. lim (x→0) (e^(3x) − 1)/x and lim (x→0) (2ˣ − 1)/x.
15. lim (x→0) ln(1 + 5x)/x.
16. Evaluate lim (x→∞) (1 + 2/x)ˣ.
17. Show that lim (x→0) |x|/x does not exist by finding both one-sided limits.
18. lim (x→1) [1/(x − 1) − 2/(x² − 1)].

### Level B — Applications
19. Show that x³ + x − 1 = 0 has a solution in (0, 1).
20. The cost (in thousands of dollars) of removing p percent of a pollutant is C(p) = 80p/(100 − p). Find lim (p→100⁻) C(p) and interpret.
21. Find all horizontal asymptotes of f(x) = √(4x² + 1)/(x + 3).
22. Use the Squeeze Theorem to find lim (x→0) x cos(1/x).
23. Let f(x) = { x + 1, x < 2; 5, x = 2; 7 − x, x > 2 }. Find lim (x→2⁻), lim (x→2⁺), lim (x→2) f(x) and decide if f is continuous at 2.
24. Find the value of a for which f(x) = { (1 − cos 4x)/x², x < 0; a, x = 0; √x/(√(16 + √x) − 4), x > 0 } is continuous at x = 0.
25. Find the value of k that makes f(x) = { sin 3x / x, x ≠ 0; k, x = 0 } continuous at 0.
26. Where is f(x) = 1/(x² − 5x + 6) discontinuous? Classify each discontinuity.
27. Evaluate lim (x→∞) (√(x² + x) − x).
28. Determine where [x] (greatest integer function) is discontinuous in the interval (0, 3), and find lim (x→2.5) [x].
29. $1000 is invested at 6% per year compounded n times a year. Find the limiting balance after 1 year as n → ∞ (continuous compounding).
30. Find lim (x→0) (cos x − cos 3x)/x² and lim (x→π/2) (1 − sin x)/(π/2 − x)².

### Level C — Challenge / HOTS
31. Prove lim (x→0) tan x / x = 1 using sin x / x → 1.
32. Use ε–δ to prove lim (x→2)(3x − 1) = 5.
33. Find constants a and b with lim (x→1) (x² + ax + b)/(x − 1) = 3.
34. Explain why lim (x→0) sin(1/x) does not exist.
35. Let f be continuous on [0, 1] with 0 ≤ f(x) ≤ 1 for all x. Prove there is a c in [0, 1] with f(c) = c.
36. Prove that every polynomial of odd degree has at least one real root.
37. Let f(x) = x sin(1/x) for x ≠ 0 and f(0) = 0. Prove f is continuous at 0.
38. Prove, using ε–δ, that lim (x→3) x² = 9.
39. Prove lim (x→a) (xⁿ − aⁿ)/(x − a) = n aⁿ⁻¹ for a positive integer n, and use it to evaluate lim (x→1) (x¹⁰ − 1)/(x⁵ − 1). (Hint: divide numerator and denominator by x − 1.)
40. Show that f(x) = |x| − [x] is discontinuous at every integer but continuous elsewhere, and that g(x) = x − [x] has a jump discontinuity of size 1 at every integer.

---

## Chapter Summary
- lim f(x) = L describes what f approaches near a, regardless of f(a). Both one-sided limits must agree. Formal definition: ε–δ.
- Algebra of limits: limits of sums, products, quotients (denominator limit ≠ 0) and powers are the sums, products, quotients and powers of the limits.
- Try substitution; if 0/0, factor, rationalize, change variable, or simplify.
- Vertical asymptotes arise from infinite limits; horizontal asymptotes from limits at infinity (compare degrees).
- Squeeze Theorem. Standard limits: (xⁿ − aⁿ)/(x − a) → n aⁿ⁻¹; sin x / x → 1; tan x / x → 1; (1 − cos x)/x² → ½; (eˣ − 1)/x → 1; (aˣ − 1)/x → ln a; ln(1 + x)/x → 1; (1 + 1/x)ˣ → e.
- Continuity: f(a) defined, limit exists, limit = f(a). Algebra of continuous functions; polynomials, rational functions (on their domains), trig, exp, log are continuous on their domains. Discontinuities: removable, jump, infinite.
- IVT: a continuous function on [a, b] takes every value between f(a) and f(b); it justifies the bisection method for roots.

---

## Answer Key
1. 6.
2. (x + 3)(x − 2)/(x − 2) → **5**.
3. Conjugate → 1/(√(x + 9) + 3) → **1/6**.
4. **3/5**.
5. n < d → **0**.
6. **5**; **3/7**.
7. +∞ from the right; −∞ from the left; the two-sided limit **does not exist**.
8. 3k + 1 = 9 − k → **k = 2**.
9. x = 2: removable (limit 4); x = 1: infinite (vertical asymptote).
10. (5(2 + h)² − 20)/h = 20 + 5h → **20** (instantaneous velocity at t = 2).
11. 5·2⁴ = **80**.
12. 2 sin²(x/2)/x² = ½[sin(x/2)/(x/2)]² → **1/2**.
13. sin 4x / tan 2x = [sin 4x/(4x)]·[2x/tan 2x]·2 → **2**.
14. **3**; **ln 2 ≈ 0.693**.
15. **5**.
16. **e² ≈ 7.389**.
17. For x > 0, |x|/x = 1; for x < 0, it is −1. One-sided limits 1 and −1 differ, so the limit **does not exist**.
18. **1/2**.
19. f(x) = x³ + x − 1 is continuous; f(0) = −1 < 0 < 1 = f(1); IVT gives a root in (0, 1).
20. C(p) → +∞: removing nearly 100% of the pollutant costs unboundedly much; complete removal is impossible at finite cost.
21. y = 2 (as x → ∞) and y = −2 (as x → −∞).
22. −|x| ≤ x cos(1/x) ≤ |x|; both bounds → 0, so the limit is **0**.
23. Left limit 3, right limit 5, two-sided limit DNE; f(2) = 5, so f is **not continuous** (jump discontinuity).
24. Left limit 8, right limit 8, so **a = 8** (details in Example 99.39).
25. lim sin 3x / x = 3, so **k = 3**.
26. Denominator (x − 2)(x − 3): both x = 2 and x = 3 are **infinite** discontinuities (vertical asymptotes); numerator 1 never cancels.
27. Conjugate: x/(√(x² + x) + x) → **1/2**.
28. Discontinuous at **x = 1 and x = 2** (jumps); lim (x→2.5) [x] = **2**.
29. 1000(1 + 0.06/n)ⁿ → 1000 e^0.06 ≈ **1061.84** (compare 1060 for annual compounding).
30. cos x − cos 3x = 2 sin 2x sin x → **4**; with y = π/2 − x the second becomes (1 − cos y)/y² → **1/2**.
31. tan x / x = (sin x / x)·(1/cos x) → 1·1/1 = **1**.
32. Given ε > 0 choose δ = ε/3. If 0 < |x − 2| < δ then |(3x − 1) − 5| = 3|x − 2| < 3δ = ε.
33. Numerator must vanish at 1: 1 + a + b = 0. Then x² + ax + b = (x − 1)(x + c) for some c, and the limit is 1 + c = 3, so c = 2 and x² + ax + b = x² + x − 2: **a = 1, b = −2**. Check: (x − 1)(x + 2)/(x − 1) → 3 ✓.
34. As x → 0, 1/x → ±∞ and sin(1/x) oscillates between −1 and 1 infinitely often (e.g., takes the value 1 at x = 1/(π/2 + 2πn) and −1 at x = 1/(3π/2 + 2πn), both sequences → 0), so it does not approach a single value.
35. Let g(x) = f(x) − x, continuous. g(0) = f(0) ≥ 0 and g(1) = f(1) − 1 ≤ 0. If either is 0, take c = 0 or 1. Otherwise g(0) > 0 > g(1) and IVT gives c with g(c) = 0, i.e., f(c) = c.
36. Let p(x) = xⁿ(c + a₁/x + … ) with n odd and leading coefficient c > 0 (else consider −p). As x → +∞, p → +∞ and as x → −∞, p → −∞ (odd power). So p takes a positive value and a negative value; p is continuous, so by the IVT it is 0 somewhere.
37. |x sin(1/x)| ≤ |x| → 0, so by the Squeeze Theorem lim (x→0) x sin(1/x) = 0 = f(0).
38. Given ε > 0 take δ = min(1, ε/7). If 0 < |x − 3| < δ then |x + 3| < 7 (since 2 < x < 4) and |x² − 9| = |x − 3||x + 3| < 7δ ≤ ε.
39. xⁿ − aⁿ = (x − a)(xⁿ⁻¹ + … + aⁿ⁻¹), n terms each → aⁿ⁻¹, giving n aⁿ⁻¹. For the application, (x¹⁰ − 1)/(x⁵ − 1) = [(x¹⁰ − 1)/(x − 1)]/[(x⁵ − 1)/(x − 1)] → 10/5 = **2** (indeed it simplifies to x⁵ + 1 → 2).
40. For |x| − [x]:

- |x| is continuous and [x] has jumps at integers, so the difference jumps at every integer n (left limit |n| − (n − 1), right limit |n| − n; the jump is 1) and is continuous elsewhere.
- For x − [x]: the left limit at n is 1 and f(n) = 0, so there is a jump of size 1 at every integer.
