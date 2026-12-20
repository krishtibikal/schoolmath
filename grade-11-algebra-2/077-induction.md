# Chapter 77 — Principle of Mathematical Induction
*Grade 11 · Algebra 2*

## Learning Goals
By the end of this chapter you will be able to:
- State the Principle of Mathematical Induction and explain why the two steps (base case and inductive step) prove a statement for **every** natural number.
- Prove formulas for sums of sequences by induction.
- Prove divisibility statements by induction.
- Prove inequalities by induction, including ones that start at a number larger than 1.
- Recognize and avoid the standard mistakes in induction proofs.

## Vocabulary
**statement P(n)**, **base case**, **inductive hypothesis**, **inductive step**, **principle of mathematical induction**, **telescoping**, **divisible**, **strong induction**.

---

## 77.1 The Idea: Dominoes
Suppose we want to prove infinitely many statements P(1), P(2), P(3), … at once — for example "1 + 2 + … + n = n(n + 1)/2" for **every** n. We cannot check them one at a time. Induction gives a shortcut, which works exactly like a row of dominoes:

1. The **first** domino falls. (Base case)
2. **Whenever** one domino falls, the next one falls too. (Inductive step)

Then all the dominoes fall.

![Induction as falling dominoes](assets/ch077-dominoes.svg)

**Principle of Mathematical Induction.** Let P(n) be a statement about the natural number n. If
1. **P(1) is true** (base case), and
2. **for every k ≥ 1, if P(k) is true then P(k + 1) is true** (inductive step),

then **P(n) is true for every natural number n**.

In the inductive step we *assume* P(k) (this assumption is called the **inductive hypothesis**) and use it to prove P(k + 1). We are not assuming what we want to prove: we only assume it for one particular k, and the conclusion is for the next number.

![Structure of a proof by induction](assets/ch077-flow.svg)

**Why it works.** Suppose P(n) failed for some n. Then there would be a **smallest** natural number m for which P(m) fails. It is not 1 (base case). So m − 1 is a natural number for which P(m − 1) is true, and the inductive step then forces P(m) to be true. Contradiction. (This uses the fact that every non-empty set of natural numbers has a smallest element — the *well-ordering principle*.)

**Starting somewhere else.** If the claim is for all n ≥ n₀ (say n ≥ 4), take the base case P(n₀) and the same inductive step for k ≥ n₀.

---

## 77.2 A Template for Writing Proofs
1. State P(n) clearly.
2. **Base case:** verify P(1) (or P(n₀)) by direct calculation.
3. **Hypothesis:** assume P(k) for some k ≥ 1.
4. **Step:** starting from the P(k + 1) side, use the hypothesis to reach the required form of P(k + 1).
5. **Conclusion:** "By the principle of mathematical induction, P(n) holds for all n ∈ N."

---

## 77.3 Proving Sum Formulas

**Example 77.1 — Sum of the first n natural numbers.** Prove 1 + 2 + 3 + … + n = n(n + 1)/2.

*Base case.* n = 1: LHS = 1, RHS = 1·2/2 = 1. ✓
*Hypothesis.* Assume 1 + 2 + … + k = k(k + 1)/2.
*Step.* Add (k + 1) to both sides:
1 + 2 + … + k + (k + 1) = k(k + 1)/2 + (k + 1) = (k + 1)(k/2 + 1) = (k + 1)(k + 2)/2.
This is the formula with n = k + 1. ✓
*Conclusion.* True for all n ∈ N. ∎

![Two staircases fill a rectangle](assets/ch077-staircase.svg)

The picture explains *why*: two copies of the staircase make a rectangle n by n + 1.

**Example 77.2 — Sum of the first n odd numbers.** Prove 1 + 3 + 5 + … + (2n − 1) = n².
*Base:* n = 1: 1 = 1². *Hypothesis:* 1 + 3 + … + (2k − 1) = k². *Step:* add the next odd number, 2(k + 1) − 1 = 2k + 1:
k² + (2k + 1) = (k + 1)². ✓ ∎

![Odd numbers as L-shaped layers](assets/ch077-odd-squares.svg)

**Example 77.3 — Sum of squares.** Prove 1² + 2² + … + n² = n(n + 1)(2n + 1)/6.
*Base:* n = 1: 1 = 1·2·3/6 ✓.
*Hypothesis:* the formula holds for k.
*Step:* add (k + 1)²:
k(k + 1)(2k + 1)/6 + (k + 1)² = (k + 1)[k(2k + 1) + 6(k + 1)]/6 = (k + 1)(2k² + 7k + 6)/6 = (k + 1)(k + 2)(2k + 3)/6.
This is exactly (k + 1)((k + 1) + 1)(2(k + 1) + 1)/6. ✓ ∎

**Example 77.4 — Sum of cubes.** Prove 1³ + 2³ + … + n³ = [n(n + 1)/2]².
*Base:* 1 = (1·2/2)² = 1 ✓.
*Step:* assume it for k, add (k + 1)³:
[k(k + 1)/2]² + (k + 1)³ = (k + 1)²[k²/4 + (k + 1)] = (k + 1)²(k² + 4k + 4)/4 = [(k + 1)(k + 2)/2]². ✓ ∎
(So the sum of the first n cubes is the **square** of the sum of the first n numbers.)

**Example 77.5 — Geometric sum.** For r ≠ 1: 1 + r + r² + … + rⁿ⁻¹ = (rⁿ − 1)/(r − 1).
*Base:* n = 1: 1 = (r − 1)/(r − 1) ✓.
*Step:* (rᵏ − 1)/(r − 1) + rᵏ = (rᵏ − 1 + rᵏ(r − 1))/(r − 1) = (rᵏ⁺¹ − 1)/(r − 1). ✓ ∎

**Example 77.6 — A telescoping sum.** Prove 1/(1·2) + 1/(2·3) + … + 1/(n(n + 1)) = n/(n + 1).
*Base:* 1/2 = 1/2 ✓.
*Step:* k/(k + 1) + 1/((k + 1)(k + 2)) = [k(k + 2) + 1]/((k + 1)(k + 2)) = (k + 1)²/((k + 1)(k + 2)) = (k + 1)/(k + 2). ✓ ∎

**Example 77.7 — A sum with a product.** Prove 1·2 + 2·3 + … + n(n + 1) = n(n + 1)(n + 2)/3.
*Base:* 1·2 = 2 = 1·2·3/3 ✓.
*Step:* k(k + 1)(k + 2)/3 + (k + 1)(k + 2) = (k + 1)(k + 2)(k/3 + 1) = (k + 1)(k + 2)(k + 3)/3. ✓ ∎

---

## 77.4 Proving Divisibility
The usual trick: split the (k + 1) expression into **(a multiple of what the hypothesis gives)** + **(something obviously divisible)**.

**Example 77.8 — 7ⁿ − 1 is divisible by 6.**
*Base:* 7 − 1 = 6 ✓.
*Hypothesis:* 7ᵏ − 1 = 6m for some integer m, i.e. 7ᵏ = 6m + 1.
*Step:* 7ᵏ⁺¹ − 1 = 7·7ᵏ − 1 = 7(6m + 1) − 1 = 42m + 6 = 6(7m + 1). ✓ ∎

**Example 77.9 — n(n + 1)(n + 2) is divisible by 6.**
*Base:* 1·2·3 = 6 ✓.
*Hypothesis:* k(k + 1)(k + 2) = 6m.
*Step:* (k + 1)(k + 2)(k + 3) = k(k + 1)(k + 2) + 3(k + 1)(k + 2) = 6m + 3(k + 1)(k + 2). The product (k + 1)(k + 2) of two consecutive integers is even, say 2t, so the second term is 6t. Total 6(m + t). ✓ ∎

**Example 77.10 — 3²ⁿ − 1 is divisible by 8.**
*Base:* 9 − 1 = 8 ✓. *Hypothesis:* 3²ᵏ = 8m + 1.
*Step:* 3²ᵏ⁺² − 1 = 9·3²ᵏ − 1 = 9(8m + 1) − 1 = 72m + 8 = 8(9m + 1). ✓ ∎

**Example 77.11 — 10ⁿ + 3·4ⁿ⁺² + 5 is divisible by 9.**
*Base:* n = 1: 10 + 3·64 + 5 = 207 = 9·23 ✓.
*Hypothesis:* 10ᵏ + 3·4ᵏ⁺² + 5 = 9m.
*Step:* 10ᵏ⁺¹ + 3·4ᵏ⁺³ + 5 = 10·10ᵏ + 12·4ᵏ⁺² + 5.
Subtract 10 × (hypothesis expression): 10(10ᵏ + 3·4ᵏ⁺² + 5) = 10·10ᵏ + 30·4ᵏ⁺² + 50. The difference is
(10·10ᵏ + 12·4ᵏ⁺² + 5) − (10·10ᵏ + 30·4ᵏ⁺² + 50) = −18·4ᵏ⁺² − 45 = −9(2·4ᵏ⁺² + 5).
So the new expression = 10·9m − 9(2·4ᵏ⁺² + 5) = 9[10m − 2·4ᵏ⁺² − 5]. ✓ ∎

---

## 77.5 Proving Inequalities
For inequalities, the step usually goes: (k + 1)-side ≥ (something built from the hypothesis) ≥ target. Choose a base case n₀ where the inequality *starts* to be true.

**Example 77.12 — 2ⁿ > n for all n ∈ N.**
*Base:* 2¹ = 2 > 1 ✓. *Hypothesis:* 2ᵏ > k.
*Step:* 2ᵏ⁺¹ = 2·2ᵏ > 2k = k + k ≥ k + 1 (since k ≥ 1). So 2ᵏ⁺¹ > k + 1. ✓ ∎

**Example 77.13 — n! > 2ⁿ for all n ≥ 4.** Check small cases: 1! = 1 < 2, 2! = 2 < 4, 3! = 6 < 8 — the claim is false for n = 1, 2, 3, so we begin at n = 4.
*Base:* 4! = 24 > 16 = 2⁴ ✓.
*Hypothesis (k ≥ 4):* k! > 2ᵏ.
*Step:* (k + 1)! = (k + 1)·k! > (k + 1)·2ᵏ ≥ 2·2ᵏ = 2ᵏ⁺¹ (since k + 1 ≥ 5 > 2). ✓ ∎

**Example 77.14 — 2ⁿ ≥ n² for all n ≥ 4.**
*Base:* 2⁴ = 16 = 4² ✓.
*Hypothesis:* 2ᵏ ≥ k² for some k ≥ 4.
*Step:* 2ᵏ⁺¹ = 2·2ᵏ ≥ 2k². It is enough to show 2k² ≥ (k + 1)² = k² + 2k + 1, i.e. k² − 2k − 1 ≥ 0, i.e. (k − 1)² ≥ 2, which holds for k ≥ 3. ✓ ∎

**Example 77.15 — Bernoulli's inequality.** If x ≥ −1 then (1 + x)ⁿ ≥ 1 + nx for every n ∈ N.
*Base:* n = 1: 1 + x ≥ 1 + x ✓.
*Hypothesis:* (1 + x)ᵏ ≥ 1 + kx.
*Step:* since 1 + x ≥ 0, multiplying the hypothesis by (1 + x) keeps the inequality:
(1 + x)ᵏ⁺¹ ≥ (1 + kx)(1 + x) = 1 + (k + 1)x + kx² ≥ 1 + (k + 1)x, because kx² ≥ 0. ✓ ∎

**Example 77.16 — A bounded sum.** 1/1² + 1/2² + … + 1/n² ≤ 2 − 1/n.
*Base:* 1 ≤ 2 − 1 ✓. *Step:* assume it for k; then the sum to k + 1 is ≤ 2 − 1/k + 1/(k + 1)². We need 1/(k + 1)² ≤ 1/k − 1/(k + 1) = 1/(k(k + 1)), true since k(k + 1) < (k + 1)². ✓ ∎

---

## 77.6 Induction on Recurrences, Geometry, and Counting

**Example 77.17 — A recursive sequence.** Let a₁ = 1 and aₙ₊₁ = 2aₙ + 1. Prove aₙ = 2ⁿ − 1.
*Base:* a₁ = 1 = 2¹ − 1 ✓. *Step:* if aₖ = 2ᵏ − 1 then aₖ₊₁ = 2(2ᵏ − 1) + 1 = 2ᵏ⁺¹ − 1. ✓ ∎
(This is exactly the number of moves needed to solve the Tower of Hanoi with n discs.)

**Example 77.18 — Diagonals of a polygon.** A convex n-gon (n ≥ 3) has n(n − 3)/2 diagonals.
*Base:* n = 3: 0 diagonals, 3·0/2 = 0 ✓.
*Step:* going from a k-gon to a (k + 1)-gon, add one new vertex; it is joined by diagonals to k − 2 of the old vertices (all except its two neighbours), and the side joining its two neighbours becomes a diagonal: k − 1 new diagonals in all. Then k(k − 3)/2 + (k − 1) = (k² − k − 2)/2 = (k + 1)(k − 2)/2 = (k + 1)((k + 1) − 3)/2 ✓. ∎

**Example 77.19 — A Fibonacci identity.** With F₁ = F₂ = 1 and Fₙ₊₂ = Fₙ₊₁ + Fₙ, prove F₁ + F₂ + … + Fₙ = Fₙ₊₂ − 1.
*Base:* F₁ = 1 = F₃ − 1 = 2 − 1 ✓. *Step:* the sum to k + 1 is (Fₖ₊₂ − 1) + Fₖ₊₁ = Fₖ₊₃ − 1 ✓. ∎

**Strong induction (preview).** Sometimes P(k + 1) needs P(j) for **all** j ≤ k, not just P(k). Assume P(1), …, P(k) and prove P(k + 1). Example: every integer n ≥ 2 is a product of primes. If n is prime we are done; otherwise n = ab with 2 ≤ a, b < n, and by hypothesis each of a, b is a product of primes, so n is too.

---

## Common Mistakes
- **No base case.** "n = n + 1" would be 'proved' by induction if you only did the inductive step (assume n = n + 1; add 1 to both sides…). The base case is what starts the dominoes.
- **No inductive step**, just checking several values. Even 40 correct cases prove nothing: n² + n + 41 is prime for n = 1, 2, …, 39, but for n = 40 it equals 1681 = 41².
- **Circular reasoning:** starting the step by assuming P(k + 1). Start with the (k + 1) side and *reach* the target.
- **Not using the hypothesis** in the step. If you never invoke P(k), you have just proved P(k + 1) directly (which is fine, but then you do not need induction).
- **Wrong base for inequalities:** n! > 2ⁿ fails for n = 1, 2, 3; the base case must be n = 4.
- **A flawed step.** "All horses have the same colour": the usual 'proof' assumes it for k horses, removes one horse at a time, and says the two groups overlap. For k + 1 = 2 the groups {horse 1} and {horse 2} do **not** overlap, so the step fails from k = 1 to 2 — the step must work for *every* k ≥ 1, including the first.
- Writing P(k + 1) incorrectly: replace every n by (k + 1), including inside brackets.

---

## Practice Sets

### Level A — Skills (prove by induction)
1. 1 + 3 + 5 + … + (2n − 1) = n².
2. 2 + 4 + 6 + … + 2n = n(n + 1).
3. 1² + 2² + … + n² = n(n + 1)(2n + 1)/6.
4. 1³ + 2³ + … + n³ = [n(n + 1)/2]².
5. 1/(1·2) + 1/(2·3) + … + 1/(n(n + 1)) = n/(n + 1).
6. 1 + 2 + 2² + … + 2ⁿ⁻¹ = 2ⁿ − 1.
7. 7ⁿ − 1 is divisible by 6.
8. n(n + 1)(n + 2) is divisible by 6.
9. 3²ⁿ − 1 is divisible by 8.
10. 2ⁿ > n for all n ∈ N.
11. n! > 2ⁿ for all n ≥ 4.
12. 2ⁿ ≥ n² for all n ≥ 4.
13. 1·2 + 2·3 + … + n(n + 1) = n(n + 1)(n + 2)/3.

### Level B — Applications
14. Prove 10ⁿ + 3·4ⁿ⁺² + 5 is divisible by 9 for all n ∈ N.
15. a₁ = 1, aₙ₊₁ = 2aₙ + 1. Prove aₙ = 2ⁿ − 1. (How many moves does the Tower of Hanoi with 5 discs need?)
16. Bernoulli: prove (1 + x)ⁿ ≥ 1 + nx for x ≥ −1, n ∈ N.
17. Prove a convex n-gon (n ≥ 3) has n(n − 3)/2 diagonals.
18. Prove that the sum of the interior angles of a convex n-gon (n ≥ 3) is (n − 2)·180°.
19. Prove a set with n elements has 2ⁿ subsets.
20. Fibonacci numbers F₁ = F₂ = 1, Fₙ₊₂ = Fₙ₊₁ + Fₙ. Prove F₁ + F₂ + … + Fₙ = Fₙ₊₂ − 1.
21. Find the flaw: "Claim: all horses are the same colour. Proof by induction on the number of horses…" Explain exactly where a correct-looking step fails.
22. A student checks n = 1, 2, …, 39 and "proves" that n² + n + 41 is prime for every n. Show that the claim is false.

### Level C — Challenge / HOTS
23. Prove 1/1² + 1/2² + … + 1/n² ≤ 2 − 1/n.
24. Prove 4ⁿ + 15n − 1 is divisible by 9.
25. Prove (a − b) divides aⁿ − bⁿ for every n ∈ N (a ≠ b integers).
26. Prove 1·1! + 2·2! + … + n·n! = (n + 1)! − 1.
27. Prove that for n ≥ 2: (1 − 1/2²)(1 − 1/3²)…(1 − 1/n²) = (n + 1)/(2n).
28. Using strong induction, prove every integer n ≥ 2 is a product of primes.
29. Prove |sin nx| ≤ n|sin x| for all n ∈ N and all real x.
30. Prove that 2ⁿ⁺² > 2n + 5 for all n ∈ N.

---

## Chapter Summary
- Induction proves infinitely many statements: **base case** P(1) + **inductive step** P(k) ⇒ P(k + 1).
- In the step, assume P(k) (hypothesis) and use it to reach P(k + 1) — never assume P(k + 1).
- For sums: add the next term to both sides. For divisibility: write the (k + 1) expression as (multiple from the hypothesis) + (obvious multiple). For inequalities: chain inequalities, and start at the correct base n₀.
- A pattern that works for many cases is not a proof (n² + n + 41 fails at 40).

---

## Answer Key
1–13. Each follows the template of 96.2. Full proofs: #1 Example 77.2; #3 Ex. 96.3; #4 Ex. 96.4; #5 Ex. 96.6; #6 Ex. 96.5 with r = 2; #7 Ex. 96.8; #8 Ex. 96.9; #9 Ex. 96.10; #10 Ex. 96.12; #11 Ex. 96.13; #12 Ex. 96.14; #13 Ex. 96.7. For #2: base 2 = 1·2; step n(n + 1) + 2(n + 1) = (n + 1)(n + 2).
14. Example 77.11.
15. Example 77.17. Tower of Hanoi with 5 discs: 2⁵ − 1 = **31** moves.
16. Example 77.15.
17. Example 77.18.
18. Base n = 3: a triangle has 180° = (3 − 2)·180° ✓. Step: a convex (k + 1)-gon can be cut by a diagonal into a triangle and a convex k-gon; angle sum = (k − 2)·180° + 180° = (k − 1)·180° = ((k + 1) − 2)·180° ✓. ∎
19. Base: n = 0 gives 1 = 2⁰ subset (the empty set) (or n = 1: 2 subsets). Step: a (k + 1)-set is a k-set plus a new element x. Subsets not containing x number 2ᵏ (hypothesis); subsets containing x correspond one-to-one with the subsets of the k-set (add x): another 2ᵏ. Total 2ᵏ + 2ᵏ = 2ᵏ⁺¹. ∎
20. Example 77.19.
21. The step "the first k horses have one colour and the last k horses have one colour, and they overlap in k − 1 horses, so all k + 1 are the same" needs k − 1 ≥ 1, i.e. k ≥ 2. For k = 1 (two horses) the two groups do not overlap, so P(1) does not imply P(2). Since P(2) is false, the dominoes never get going beyond the first.
22. For n = 40: 40² + 40 + 41 = 1600 + 81 = **1681 = 41²**, composite. So the statement is false; checking cases is not proof.
23. Example 77.16.
24. Base n = 1: 4 + 15 − 1 = 18 = 9·2 ✓. Step: 4ᵏ⁺¹ + 15(k + 1) − 1 = 4(4ᵏ + 15k − 1) − 45k + 18 = 4·9m − 9(5k − 2) = 9(4m − 5k + 2). ✓ ∎
25. Base: aⁿ − bⁿ at n = 1 is a − b ✓. Step: aᵏ⁺¹ − bᵏ⁺¹ = a(aᵏ − bᵏ) + bᵏ(a − b); both terms are multiples of (a − b). ∎
26. Base: 1·1! = 1 = 2! − 1 ✓. Step: (k + 1)! − 1 + (k + 1)(k + 1)! = (k + 1)!(1 + k + 1) − 1 = (k + 2)! − 1 ✓. ∎
27. Base n = 2: 1 − 1/4 = 3/4 = 3/(2·2) ✓. Step: (k + 1)/(2k) · (1 − 1/(k + 1)²) = (k + 1)/(2k) · k(k + 2)/(k + 1)² = (k + 2)/(2(k + 1)) ✓. ∎
28. See "Strong induction (preview)": base 2 is prime; for n > 2, either n is prime or n = ab with 2 ≤ a, b < n, and each factor is a product of primes by the hypothesis. ∎
29. Base: |sin x| ≤ 1·|sin x| ✓. Step: |sin(k + 1)x| = |sin kx cos x + cos kx sin x| ≤ |sin kx||cos x| + |cos kx||sin x| ≤ |sin kx| + |sin x| ≤ k|sin x| + |sin x| = (k + 1)|sin x|. ∎
30. Base n = 1: 2³ = 8 > 7 ✓. Step: 2ᵏ⁺³ = 2·2ᵏ⁺² > 2(2k + 5) = 4k + 10 > 2k + 7 = 2(k + 1) + 5 ✓. ∎
