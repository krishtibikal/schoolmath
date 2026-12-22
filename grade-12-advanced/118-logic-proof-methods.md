# Chapter 118 — Logic and Methods of Proof
*Grade 12+ Advanced · Foundations of Mathematics*

## Learning Goals
By the end of this chapter you will be able to:
- Decide whether a sentence is a **proposition**, and build compound propositions with ¬, ∧, ∨, ⇒, ⇔.
- Read and write **quantified** statements (∀, ∃) and negate them correctly.
- Write the **converse**, **inverse**, and **contrapositive** of an implication and know which are equivalent to it.
- Prove statements by **direct proof**, **contrapositive**, **contradiction**, and **cases**.
- Prove existence and uniqueness statements, and disprove with a **counterexample**.
- Prove statements about integers by **induction** and **strong induction** (see also Chapter 077).
- Recognize common **fallacies** and write a clear, complete proof.

## Vocabulary
**proposition**, **truth value**, **negation**, **conjunction**, **disjunction**, **implication (conditional)**, **biconditional**, **converse**, **contrapositive**, **tautology**, **predicate**, **quantifier**, **universal**, **existential**, **counterexample**, **direct proof**, **proof by contradiction (reductio ad absurdum)**, **proof by cases (exhaustion)**, **WLOG**, **induction hypothesis**, **base case**, **strong induction**, **well-ordering principle**, **lemma**, **theorem**, **corollary**, **Q.E.D.**

---

## 118.1 Propositions and Connectives

A **proposition** (also called a "statement") is a sentence that is **either true or false, but not both**.

| Sentence | Proposition? |
|---|---|
| 17 is prime. | Yes (true) |
| 2 + 2 = 5. | Yes (false) |
| Is it raining? | No (a question) |
| x + 3 = 7. | No, until x is given a value (it is a *predicate*) |
| This sentence is false. | No (paradox: cannot be assigned T or F) |

### The connectives

| Symbol | Name | Read | True when |
|---|---|---|---|
| ¬P | negation | "not P" | P is false |
| P ∧ Q | conjunction | "P and Q" | both true |
| P ∨ Q | disjunction | "P or Q" (inclusive) | at least one true |
| P ⇒ Q | implication | "if P then Q" | not (P true and Q false) |
| P ⇔ Q | biconditional | "P iff Q" | P and Q have the same truth value |

### Why P ⇒ Q is false only when P is true and Q is false
Think of a promise: "If you pass, I'll buy you a book." The promise is *broken* only if you pass and get no book. If you fail, the promise says nothing, so it cannot be broken: it is true (**vacuously true**). This matters: **"If 2 = 3 then the moon is cheese" is a true statement.**

![Truth table of implication](assets/ch118-truth-table.svg)

The table shows that P ⇒ Q is equivalent to ¬P ∨ Q, and also to its **contrapositive** ¬Q ⇒ ¬P.

### Converse, inverse, contrapositive
For the implication **P ⇒ Q**:

| Name | Form | Equivalent to P ⇒ Q? |
|---|---|---|
| Converse | Q ⇒ P | **No** |
| Inverse | ¬P ⇒ ¬Q | **No** |
| Contrapositive | ¬Q ⇒ ¬P | **Yes** |

**Example 118.1.** P: "n is divisible by 6", Q: "n is even".
- P ⇒ Q: If n is divisible by 6 then n is even. **True.**
- Converse: If n is even then n is divisible by 6. **False** (n = 4).
- Contrapositive: If n is odd then n is not divisible by 6. **True.**

### Necessary and sufficient
- "P ⇒ Q" is read "P is **sufficient** for Q" and "Q is **necessary** for P".
- "P ⇔ Q" is read "P is necessary and sufficient for Q" (also called "P if and only if Q"). To prove an iff, prove **both** P ⇒ Q and Q ⇒ P.

![Implication as set inclusion](assets/ch118-implication-venn.svg)

When P and Q describe sets of objects, "all P are Q" means P ⊆ Q. Anything outside Q is outside P: that is the contrapositive. Compare with sets in Chapter 069.

### De Morgan's laws for propositions
¬(P ∧ Q) ≡ ¬P ∨ ¬Q  and  ¬(P ∨ Q) ≡ ¬P ∧ ¬Q.

**Example 118.2.** Negate: "n is even **and** n > 10". Answer: "n is odd **or** n ≤ 10" (with n an integer).

### Negating an implication
¬(P ⇒ Q) ≡ P ∧ ¬Q. The only way an implication fails is P true and Q false.

**Example 118.3.** Negate "If x is a rational number then x² is rational." Negation: "x is rational **and** x² is irrational." (This negation is false, which is why the original is a true theorem.)

### Tautologies and contradictions
A **tautology** is always true (e.g. P ∨ ¬P). A **contradiction** (an always-false statement, written **F**) is always false (e.g. P ∧ ¬P). Contradiction proofs aim at deriving F.

---

## 118.2 Predicates and Quantifiers

A **predicate** P(x) becomes a proposition when x is assigned a value or **quantified**.

- **∀x ∈ S, P(x)** — "for all x in S, P(x)". True if P holds for **every** element of S.
- **∃x ∈ S, P(x)** — "there exists x in S with P(x)". True if **at least one** element works.
- **∃! x** — "there exists exactly one x".

**Example 118.4.** Let the universe be ℤ.
- ∀x, x² ≥ 0: true.
- ∃x, x² = 25: true (x = 5 or −5).
- ∀x, x² > x: false (x = 1, x = 0).
- ∃x, 2x = 7: false in ℤ, true in ℚ. **The universe matters.**

### Negating quantifiers
| Statement | Negation |
|---|---|
| ∀x P(x) | ∃x ¬P(x) |
| ∃x P(x) | ∀x ¬P(x) |

To refute "all", find **one** counterexample. To refute "there exists", show that it **fails for every** x.

**Example 118.5.** Negate: "Every prime is odd." Negation: "Some prime is even." This is true (2). So the original is false and 2 is its counterexample.

### Nested quantifiers: order matters
Let L(x, y) be "x < y" on ℝ.
- ∀x ∃y (x < y): "Every real number has a larger one." **True** (take y = x + 1).
- ∃y ∀x (x < y): "There is a real number larger than all reals." **False** (even y itself fails for x = y).

Same symbols, different order, different meaning. To negate nested statements, flip each quantifier in turn and negate the predicate:

¬(∀x ∃y P(x,y)) ≡ ∃x ∀y ¬P(x,y).

**Example 118.6 (the ε–δ flavour).** "f is continuous at a" is: ∀ε > 0 ∃δ > 0 ∀x (|x − a| < δ ⇒ |f(x) − f(a)| < ε).

- Its negation: **∃ε > 0 ∀δ > 0 ∃x** with |x − a| < δ and |f(x) − f(a)| ≥ ε
- This is the logic that powers Chapter 099 (limits) when you want to show a limit *fails*.

### Statements with hidden quantifiers
"If n is even then n² is even" really means **∀n ∈ ℤ (n even ⇒ n² even)**. Most theorems are universal implications. To prove one, we let n be an *arbitrary* element and argue; to disprove one, we find *one* counterexample.

---

## 118.3 The Anatomy of a Proof

A proof is a finite sequence of statements, each an **axiom/definition**, a **previously proved result**, or follows from earlier ones by a **valid rule of inference**. Key valid rules:

- **Modus ponens:** from P and P ⇒ Q conclude Q.
- **Modus tollens:** from ¬Q and P ⇒ Q conclude ¬P.
- **Hypothetical syllogism:** from P ⇒ Q and Q ⇒ R conclude P ⇒ R.
- **Cases:** from P ∨ Q, P ⇒ R, Q ⇒ R conclude R.

![Choosing a proof strategy](assets/ch118-proof-map.svg)

**Definitions you will use constantly.**
- n is **even** if n = 2k for some integer k; **odd** if n = 2k + 1.
- a **divides** b (a | b) if b = ak for some integer k.
- r is **rational** if r = p/q with p, q integers, q ≠ 0 (and we may take p, q with no common factor).
- An integer p > 1 is **prime** if its only positive divisors are 1 and p.

---

## 118.4 Direct Proof

To prove **P ⇒ Q**: assume P; use definitions and known facts; arrive at Q.

**Example 118.7.** *Prove: if n is odd, then n² is odd.*

*Proof.* Let n be odd, so n = 2k + 1 for some integer k. Then
n² = 4k² + 4k + 1 = 2(2k² + 2k) + 1.
Since 2k² + 2k is an integer, n² is odd. ∎

**Example 118.8.** *Prove: the sum of two consecutive integers is odd.*
Let the integers be n and n + 1. Their sum is 2n + 1, which is odd. ∎

**Example 118.9.** *Prove: if a | b and b | c then a | c.*
Write b = ak and c = bm with integers k, m. Then c = (ak)m = a(km), and km is an integer. So a | c. ∎

**Example 118.10 ("show that").** *Show that the product of any three consecutive integers is divisible by 6.*
Let the integers be n(n + 1)(n + 2). Among any two consecutive integers one is even, so the product is divisible by 2. Among any three consecutive integers exactly one is a multiple of 3, so the product is divisible by 3. Since 2 and 3 share no common factor, the product is divisible by 2 · 3 = 6. ∎
(An alternative: n(n+1)(n+2) = 6·C(n+2, 3) for n ≥ 1.)

**Example 118.11 (inequalities).** *Prove: for all real a, b: a² + b² ≥ 2ab.*
a² + b² − 2ab = (a − b)² ≥ 0, since a square is never negative. ∎ Equality holds iff a = b.

---

## 118.5 Proof by Contrapositive

To prove P ⇒ Q you may instead prove **¬Q ⇒ ¬P** (they are equivalent). Use it when ¬Q gives you something concrete to work with.

**Example 118.12.** *Prove: if n² is even then n is even.*
A direct attack is awkward: how do we get n from n²? So we prove the contrapositive: **if n is odd then n² is odd**, which is Example 118.7. ∎

**Example 118.13.** *Prove: if 3n + 2 is odd then n is odd.*
Contrapositive: if n is even then 3n + 2 is even. n = 2k gives 3n + 2 = 6k + 2 = 2(3k + 1), even. ∎

**Example 118.14.** *Prove: if a² is divisible by 3 then a is divisible by 3.*
Contrapositive: if a is **not** divisible by 3 then a² is not divisible by 3. Write a = 3k + 1 or a = 3k + 2.
- (3k + 1)² = 9k² + 6k + 1 = 3(3k² + 2k) + 1: remainder 1.
- (3k + 2)² = 9k² + 12k + 4 = 3(3k² + 4k + 1) + 1: remainder 1.
Either way 3 ∤ a². ∎ (This is the key fact for the irrationality of √3.)

---

## 118.6 Proof by Contradiction

To prove a statement **S**, assume **¬S** and derive a contradiction (something false, such as P ∧ ¬P, or 1 = 0). Since valid reasoning from ¬S led to falsehood, ¬S must be false, so S is true.

To prove **P ⇒ Q** by contradiction: assume P **and** ¬Q, and derive a contradiction.

**Example 118.15 (Euclid).** *Prove that there are infinitely many primes.*
Suppose not: let p₁, p₂, …, pₙ be **all** the primes. Define N = p₁p₂⋯pₙ + 1. Then N > 1 has a prime divisor p (Chapter 119 proves this), so p = pᵢ for some i. But pᵢ divides p₁⋯pₙ, and p divides N, so p divides N − p₁⋯pₙ = 1. A prime cannot divide 1, a contradiction. ∎

**Example 118.16.** *Prove √2 is irrational.*
Suppose √2 = a/b with integers a, b, b ≠ 0, and the fraction in lowest terms (gcd(a, b) = 1). Then a² = 2b², so a² is even, so a is even (Example 118.12). Write a = 2c. Then 4c² = 2b², so b² = 2c², so b is even too. Now 2 divides both a and b, contradicting gcd(a, b) = 1. ∎

**Example 118.17.** *Prove √3 is irrational.*

- Same argument: a² = 3b² ⇒ 3 | a² ⇒ 3 | a (Example 118.14) ⇒ a = 3c ⇒ 9c² = 3b² ⇒ b² = 3c² ⇒ 3 | b
- Contradiction with lowest terms. ∎

**Example 118.18.** *Prove: 2 + √3 is irrational.*

- Suppose 2 + √3 = r is rational
- Next: √3 = r − 2 is rational (rational minus rational), contradicting Example 118.17. ∎

**Example 118.19.** *Prove: there is no largest even integer.* Suppose n is the largest even integer. Then n + 2 is even and n + 2 > n. Contradiction. ∎

**Example 118.20 (pigeonhole-style).** *Prove: among any 13 people, two share a birth month.* Suppose no two share a month. Then the 13 people have 13 distinct months, but there are only 12. Contradiction. ∎

**Choosing contradiction.** Good signals: the statement says something "does not exist" or "is not", or you want to use the *negation* as extra fuel (as with "a/b in lowest terms").

---

## 118.7 Proof by Cases

Split the hypothesis into exhaustive cases (they may overlap, but together they must cover everything) and prove each one.

**Example 118.21.** *Prove: for every integer n, n² + n is even.*
- Case 1: n even, n = 2k. n² + n = 4k² + 2k = 2(2k² + k). Even.
- Case 2: n odd, n = 2k + 1. n² + n = (4k² + 4k + 1) + (2k + 1) = 4k² + 6k + 2 = 2(2k² + 3k + 1). Even. ∎
(Faster: n² + n = n(n + 1) is a product of consecutive integers.)

**Example 118.22.** *Prove: |x| ≥ x for all real x.* If x ≥ 0 then |x| = x. If x < 0 then |x| = −x > 0 > x. ∎

**Example 118.23.** *Prove: n³ − n is divisible by 3 for every integer n.*

- Use the remainder of n on division by 3: n = 3k, 3k + 1, or 3k + 2
- Since n³ − n = (n − 1)n(n + 1) is a product of three consecutive integers, one is a multiple of 3
- (Or check: n = 3k + 1: n − 1 = 3k; n = 3k + 2: n + 1 = 3(k + 1).) ∎

**Example 118.24.** *Prove: there exist irrational x, y with xʸ rational.* (A classic non-constructive proof.)
Consider √2^√2.
- Case 1: √2^√2 is rational. Take x = y = √2. Done.
- Case 2: √2^√2 is irrational. Take x = √2^√2 and y = √2. Then xʸ = (√2^√2)^√2 = √2^(√2·√2) = √2² = 2, rational.
Either way the claim holds. (We never decided which case occurs; the proof is not constructive.) ∎

**WLOG** ("without loss of generality"): when cases are symmetric, you may prove one and say the other is identical. Use it only when the symmetry is genuine. *Example:* "Let a ≤ b WLOG" in a statement symmetric in a and b.

---

## 118.8 Existence, Uniqueness, and Counterexamples

### Existence proofs
- **Constructive:** exhibit the object. *Example:* ∃ n with n² + 1 divisible by 5: take n = 2.
- **Non-constructive:** show it must exist without saying which (Example 118.24; or pigeonhole).

### Uniqueness proofs
To prove ∃! x with property P: (1) show **existence**; (2) assume x and y both satisfy P and show **x = y**.

**Example 118.25.** *Prove: for every real a ≠ 0 and every b, the equation ax + b = 0 has a unique real solution.*
Existence: x = −b/a works. Uniqueness: if ax + b = 0 and ay + b = 0, subtracting gives a(x − y) = 0; since a ≠ 0, x = y. ∎

**Example 118.26.** *Prove: the identity element of a group is unique .* If e and e′ both act as identity then e = e·e′ (e′ is an identity) = e′ (e is an identity). ∎

### Counterexamples
To disprove a universal claim ∀x P(x), exhibit one x with ¬P(x). **Examples can never prove a universal claim; one counterexample disproves it.**

**Example 118.27.** *Disprove: "n² + n + 41 is prime for all natural n."*

- n = 40: 40² + 40 + 41 = 1681 = 41²
- (It is prime for n = 0, …, 39, which is why one might be fooled.)

**Example 118.28.** *Disprove: "If a² = b² then a = b."* a = 3, b = −3.

---

## 118.9 Mathematical Induction

(Chapter 077 introduces induction with sums and divisibility. Here we focus on the *logic* and on harder applications.)

**Principle of Mathematical Induction (PMI).** Let P(n) be a statement about integers n ≥ n₀. If
1. **Base case:** P(n₀) is true, and
2. **Inductive step:** for every k ≥ n₀, P(k) ⇒ P(k + 1),

then P(n) is true for **all** n ≥ n₀.

![Dominoes](assets/ch118-dominoes.svg)

Why it works: P(n₀) is true; so P(n₀ + 1); so P(n₀ + 2); and so on. Formally it is equivalent to the **Well-Ordering Principle**: every non-empty set of positive integers has a least element. (If P failed somewhere, take the least failing n; then P(n − 1) is true, so P(n) is true: contradiction.)

**Structure of an induction proof (write it this way every time).**
1. State P(n) precisely.
2. Base case(s).
3. Assume P(k) (the **induction hypothesis**, IH) for an arbitrary k ≥ n₀.
4. Prove P(k + 1), **using the IH visibly**.
5. Conclude.

**Example 118.29.** *Prove 1 + 3 + 5 + ⋯ + (2n − 1) = n² for n ≥ 1.*
Base: n = 1: 1 = 1². ✔
Step: assume 1 + 3 + ⋯ + (2k − 1) = k². Then
1 + 3 + ⋯ + (2k − 1) + (2k + 1) = k² + 2k + 1 = (k + 1)². ∎

![Odd numbers fill squares](assets/ch118-odd-squares.svg)

**Example 118.30.** *Prove Σ_{i=1}^{n} i² = n(n + 1)(2n + 1)/6.*
Base n = 1: 1 = 1·2·3/6. ✔
Step: assume it for k. Then Σ_{i=1}^{k+1} i² = k(k + 1)(2k + 1)/6 + (k + 1)² = (k + 1)[k(2k + 1) + 6(k + 1)]/6 = (k + 1)(2k² + 7k + 6)/6 = (k + 1)(k + 2)(2k + 3)/6, which is the formula with n = k + 1. ∎

**Example 118.31 (divisibility).** *Prove 7ⁿ − 1 is divisible by 6 for n ≥ 1.*
Base: 7 − 1 = 6. ✔ Step: assume 7ᵏ − 1 = 6m. Then 7ᵏ⁺¹ − 1 = 7·7ᵏ − 1 = 7(6m + 1) − 1 = 42m + 6 = 6(7m + 1). ∎

**Example 118.32 (inequality).** *Prove 2ⁿ > n² for n ≥ 5.*
Base n = 5: 32 > 25. ✔ Step: assume 2ᵏ > k², k ≥ 5. Then 2ᵏ⁺¹ = 2·2ᵏ > 2k². And 2k² ≥ (k + 1)² ⇔ k² − 2k − 1 ≥ 0, true for k ≥ 3 (k = 5: 25 − 10 − 1 = 14 ≥ 0). So 2ᵏ⁺¹ > (k + 1)². ∎
(Notice the base case is n = 5, not 1: 2⁴ = 16 = 4², and 2³ = 8 < 9. The claim is false for n = 3, 4.)

**Example 118.33 (Bernoulli).** *Prove (1 + x)ⁿ ≥ 1 + nx for x ≥ −1 and integer n ≥ 1.*
Base: n = 1: equality. Step: (1 + x)ᵏ⁺¹ = (1 + x)(1 + x)ᵏ ≥ (1 + x)(1 + kx) (valid because 1 + x ≥ 0) = 1 + (k + 1)x + kx² ≥ 1 + (k + 1)x. ∎

**Example 118.34 (geometric tiling).** *Prove: for every n ≥ 1, a 2ⁿ × 2ⁿ board with any one square removed can be tiled by L-shaped trominoes (three squares).*
Base n = 1: a 2 × 2 board minus one square *is* one L-tromino. Step: given the claim for n, take a 2ⁿ⁺¹ × 2ⁿ⁺¹ board minus one square. Cut it into four 2ⁿ × 2ⁿ quadrants. The missing square lies in one quadrant. Place one L-tromino at the board's centre covering one square of each of the *other three* quadrants. Now every quadrant has exactly one square missing or covered, so each is a 2ⁿ × 2ⁿ board with one square removed; tile each by the IH. ∎

![L-tromino tiling](assets/ch118-tiling.svg)

(Check the count: 4ⁿ − 1 is divisible by 3, as it must be: Example 118.31 style.)

### A famous false "proof": all horses have the same colour
"Claim: any n horses have the same colour. Base n = 1 fine. Step: given k + 1 horses, remove one: the other k share a colour; remove a different one: those k share a colour; the two groups overlap, so all k + 1 have the same colour." **The flaw:** the overlap argument needs k ≥ 2; the step from k = 1 to k = 2 fails (two groups of one horse need not overlap). A valid base case does not rescue a broken step. *Both parts of induction are essential.*

---

## 118.10 Strong Induction

**Strong induction.** Let P(n) be a statement for n ≥ n₀. If
1. P(n₀) (and possibly a few more base cases), and
2. for every k ≥ n₀: **[P(n₀) ∧ P(n₀+1) ∧ ⋯ ∧ P(k)] ⇒ P(k + 1)**,

then P(n) holds for all n ≥ n₀.

Use it when P(k + 1) depends on *several earlier* cases, not just P(k). It is logically equivalent to ordinary induction (apply ordinary induction to the statement Q(n) = "P(j) for all n₀ ≤ j ≤ n").

**Example 118.35 (existence of prime factorization).** *Every integer n ≥ 2 is a product of primes.*
Base n = 2: prime. Step: assume every m with 2 ≤ m ≤ k is a product of primes. Consider k + 1. If it is prime, done. Otherwise k + 1 = ab with 2 ≤ a, b ≤ k; by the strong IH each is a product of primes, so k + 1 is too. ∎

**Example 118.36 (postage stamps).** *Every postage of 12¢ or more can be made using only 4¢ and 5¢ stamps.*
Base cases: 12 = 4+4+4, 13 = 4+4+5, 14 = 4+5+5, 15 = 5+5+5. Step: let k ≥ 15 and assume all amounts from 12 to k can be made. Then k + 1 = (k − 3) + 4, and k − 3 ≥ 12 is in range: add a 4¢ stamp. ∎ (We needed **four** base cases because the step reaches back **four** values.)

**Example 118.37 (a recursive sequence).** *Let a₁ = 1, a₂ = 3, aₙ = aₙ₋₁ + aₙ₋₂ for n ≥ 3. Prove aₙ < 2ⁿ.*
Base: a₁ = 1 < 2, a₂ = 3 < 4. Step (k ≥ 2): a_{k+1} = a_k + a_{k−1} < 2ᵏ + 2ᵏ⁻¹ < 2ᵏ + 2ᵏ = 2ᵏ⁺¹. ∎ Two base cases, because the step uses two previous terms.

**Example 118.38 (Fibonacci).** *Let F₁ = F₂ = 1, Fₙ₊₁ = Fₙ + Fₙ₋₁. Prove F₁ + F₂ + ⋯ + Fₙ = Fₙ₊₂ − 1.*
Base n = 1: 1 = F₃ − 1 = 2 − 1. ✔ Step: Σ_{i=1}^{k+1} Fᵢ = (F_{k+2} − 1) + F_{k+1} = F_{k+3} − 1. ∎

---

## 118.11 Common Proof Pitfalls

1. **Proving by example.** "It works for n = 1, 2, 3" proves nothing (n² + n + 41!).
2. **Assuming the conclusion** (circular reasoning). Do not start from what you want to prove and "derive" a true statement unless every step is reversible.
3. **Confusing a statement with its converse.** "If it rains, the ground is wet" does not give "wet ground ⇒ rain".
4. **Dividing by zero** (hidden). *Fake proof that 1 = 2:* let a = b. Then a² = ab, so a² − b² = ab − b², so (a − b)(a + b) = b(a − b); "cancel" (a − b) to get a + b = b, so 2b = b, 2 = 1. The cancelled factor a − b is 0.
5. **Wrong negation.** The negation of "all" is "some … not", not "none". The negation of "x > 0 and y > 0" is "x ≤ 0 or y ≤ 0".
6. **Mixing quantifier order** (see ∀∃ vs ∃∀).
7. **Induction errors:** missing base case; skipping the base case for a false claim (e.g. "5ⁿ + 1 is divisible by 4": the step works, but the base fails, so the claim is false); using the conclusion P(k + 1) in the step; too few base cases in strong induction.
8. **Proof by contradiction with a mistaken negation,** so that the "contradiction" is not one.
9. **Squaring inequalities** a < b ⇒ a² < b² only for 0 ≤ a < b.
10. **WLOG used where cases are not symmetric.**

---

## 118.12 Writing Proofs Well

- **Say what you will prove and by which method** ("We argue by contradiction." "Induct on n.").
- **Introduce every variable** ("Let n be an arbitrary integer.").
- **Give a reason for every step** (definition, algebra, earlier result).
- Use **complete sentences**; symbols connect ideas, they do not replace words.
- **Check edge cases** (zero, negatives, n = 1, empty set).
- **Mark the end** with ∎ or Q.E.D., and re-read: could a skeptic find a gap?
- Keep the proof **as short as clarity allows**; cleverness is optional, correctness is not.

**Answer layout for written proofs.** *Given → To prove → Proof (numbered steps with reasons) → Hence proved.*

---

## Common Mistakes
- Treating vacuous truth as false (empty sets: "every element of ∅ is blue" is true).
- Using ⇒ and ⇔ interchangeably; in an iff proof only proving one direction.
- Using the same letter for two different integers (e.g. writing a = 2k and b = 2k).
- Forgetting that an inductive step must hold for **all** k ≥ n₀, not for a particular k.
- Claiming "proof by contradiction" but never actually contradicting anything.
- Writing "n is even, so n = 2k" without noting k ∈ ℤ.

---

## Practice Set

### Level A — Skills
1. Which are propositions? (a) 7 is composite. (b) x² = 4. (c) Close the door. (d) Every square is a rectangle.
2. Write the converse, inverse, and contrapositive of: "If a quadrilateral is a square, then it has four equal sides." State which are true.
3. Construct truth tables to show (P ⇒ Q) ≡ (¬P ∨ Q).
4. Negate: (a) "All birds can fly." (b) "There is a prime greater than 100 that is even." (c) "For every ε > 0 there is an n with 1/n < ε." (d) "x > 3 or y ≤ 2." (e) "If n is prime then n is odd."
5. Let the universe be ℤ. Decide truth: (a) ∀x ∃y x + y = 0. (b) ∃y ∀x x + y = 0. (c) ∃x ∀y xy = 0. (d) ∀x ∀y (x < y ⇒ ∃z x < z < y).
6. Prove directly: the sum of two even integers is even; the product of an even and any integer is even.
7. Prove directly: if a | b and a | c then a | (b + c) and a | (bx + cy) for integers x, y.
8. Prove by contrapositive: if n² is odd then n is odd. (Do not simply cite Example 118.12.)
9. Prove by contrapositive: if a + b ≥ 100 then a ≥ 50 or b ≥ 50.
10. Prove by cases: for every integer n, n² leaves remainder 0 or 1 when divided by 4.
11. Use induction to prove 1 + 2 + ⋯ + n = n(n + 1)/2.
12. Use induction to prove 2 + 4 + ⋯ + 2n = n(n + 1).

### Level B — Applications
13. Prove: if n² − 1 is not divisible by 8 then n is even.
14. Prove by contradiction that √5 is irrational. Then prove 3 − 2√5 is irrational.
15. Prove: there is no integer solution of x² − 4y = 2 (hint: remainders mod 4).
16. Prove: the sum of a rational and an irrational number is irrational.
17. Prove by induction: n³ + 2n is divisible by 3 for n ≥ 1.
18. Prove by induction: 1·2 + 2·3 + ⋯ + n(n + 1) = n(n + 1)(n + 2)/3.
19. Prove by induction: 3ⁿ ≥ 2ⁿ + 5 for... find the smallest valid n₀ and prove it for all n ≥ n₀.
20. Prove ∃! real x with x³ = 8 (existence and uniqueness; hint: x³ − 8 = (x − 2)(x² + 2x + 4)).
21. Prove by strong induction: every integer n ≥ 8 can be written as 3a + 5b with a, b ≥ 0 integers.
22. Explain precisely why the "all horses have the same colour" induction fails, and at which value of k the inductive step is invalid.
23. Prove: for every real x, x² − 4x + 5 > 0.

### Level C — Challenge / HOTS
24. Prove that log₂ 3 is irrational.
25. Prove by induction that a set with n elements has 2ⁿ subsets.
26. Let H(n) = 1 + 1/2 + ⋯ + 1/n. Prove H(2ⁿ) ≥ 1 + n/2 for n ≥ 0 (the harmonic series diverges).
27. Prove that among any 5 integers some two have a difference divisible by 4 (use contradiction/pigeonhole).
28. Prove that for all n ≥ 1, the n-th Fibonacci number satisfies F_{n+1}F_{n−1} − Fₙ² = (−1)ⁿ for n ≥ 2.
29. Prove ∀ε > 0 ∃N ∈ ℕ ∀n > N : 1/n < ε. Then write (with quantifiers) the statement "the sequence 1/n does *not* converge to 1", and prove it.
30. Prove that any 2ⁿ × 2ⁿ board (n ≥ 1) with one square removed can be tiled with L-trominoes by a **different** argument: show that 4ⁿ − 1 is divisible by 3 and explain why that alone is not a proof.

---

## Chapter Summary
- P ⇒ Q ≡ ¬Q ⇒ ¬P ≡ ¬P ∨ Q; it fails only for (P true, Q false). The converse and inverse are *not* equivalent.
- ¬∀ = ∃¬ and ¬∃ = ∀¬. Quantifier order matters.
- **Direct:** assume P, derive Q. **Contrapositive:** assume ¬Q, derive ¬P. **Contradiction:** assume the negation, derive F. **Cases:** exhaust.
- **Existence** by construction or non-constructively; **uniqueness** by assuming two and showing they are equal; **counterexamples** disprove universal claims.
- **Induction:** base + step; **strong induction:** step uses all earlier cases; number of base cases = how far back the step reaches.
- Avoid proof by example, circular reasoning, converse errors, hidden division by zero, wrong negation.

---

## Answer Key

1. (a) Yes (true). (b) No (predicate). (c) No (command). (d) Yes (true).
2. Converse: If a quadrilateral has four equal sides then it is a square (**false**: rhombus)
   - Inverse: If a quadrilateral is not a square then it does not have four equal sides (**false**: rhombus)
   - Contrapositive: If a quadrilateral does not have four equal sides then it is not a square (**true**)
   - The original is true.
3. Columns (P,Q) = TT, TF, FT, FF: P ⇒ Q = T, F, T, T; ¬P ∨ Q = (F∨T)=T, (F∨F)=F, (T∨T)=T, (T∨F)=T. Identical.
4. (a) Some bird cannot fly. (b) Every prime greater than 100 is odd. (c) There is ε > 0 such that for every n, 1/n ≥ ε. (d) x ≤ 3 and y > 2. (e) n is prime and n is even (e.g. n = 2).
5. (a) True (y = −x). (b) False (the y would depend on x). (c) True (x = 0). (d) False in ℤ (x = 1, y = 2 has no integer between them).
6. 2a + 2b = 2(a + b); (2a)m = 2(am).
7. b = ap, c = aq ⇒ b + c = a(p + q); bx + cy = a(px + qy).
8. Contrapositive: n even ⇒ n² even: n = 2k, n² = 2(2k²).
9. Suppose a < 50 and b < 50 (negation of the conclusion). Then a + b < 100 (integers or reals), i.e. ¬(a + b ≥ 100).
10. n = 2k: n² = 4k² (remainder 0). n = 2k + 1: n² = 4(k² + k) + 1 (remainder 1).
11. Base n = 1: 1 = 1·2/2. Step: k(k + 1)/2 + (k + 1) = (k + 1)(k + 2)/2.
12. Base: 2 = 1·2. Step: k(k + 1) + 2(k + 1) = (k + 1)(k + 2).
13. Contrapositive: n odd ⇒ n² − 1 divisible by 8. n = 2k + 1: n² − 1 = 4k(k + 1), and k(k + 1) is even, so 8 | n² − 1.
14. Suppose √5 = a/b in lowest terms
   - a² = 5b²
   - 5 | a² ⇒ 5 | a (if a = 5k ± 1 or 5k ± 2 then a² ≡ 1 or 4 mod 5), a = 5c, 25c² = 5b², b² = 5c², 5 | b: contradiction
   - If 3 − 2√5 = r is rational then √5 = (3 − r)/2 is rational: contradiction.
15. x² − 4y = 2 ⇒ x² = 4y + 2 ≡ 2 (mod 4). Squares are ≡ 0 or 1 (mod 4) (Problem 10). Contradiction.
16. Let r rational, s irrational, and suppose r + s = t is rational. Then s = t − r is rational: contradiction.
17. Base n = 1: 3. Step: (k + 1)³ + 2(k + 1) = (k³ + 2k) + 3k² + 3k + 3, all multiples of 3.
18. Base: 2 = 1·2·3/3. Step: k(k+1)(k+2)/3 + (k + 1)(k + 2) = (k + 1)(k + 2)(k + 3)/3.
19. n = 1: 3 vs 7 ✘
   - n = 2: 9 vs 9 ✔ (equality), so n₀ = 2
   - Check n = 1 fails, n = 2 holds
   - Step: 3ᵏ⁺¹ = 3·3ᵏ ≥ 3(2ᵏ + 5) = 3·2ᵏ + 15 ≥ 2·2ᵏ + 5 = 2ᵏ⁺¹ + 5 since 2ᵏ + 10 ≥ 0
   - Therefore: n₀ = 2.
20. Existence: x = 2. Uniqueness: x³ = 8 ⇒ (x − 2)(x² + 2x + 4) = 0, and x² + 2x + 4 = (x + 1)² + 3 > 0, so x = 2.
21. Base: 8 = 3 + 5, 9 = 3·3, 10 = 5·2. Step (k ≥ 10): k + 1 = (k − 2) + 3, and k − 2 ≥ 8 is representable; add one more 3.
22. The horse argument: with k = 1 you have a group of 2 horses
   - Removing one leaves two groups {A} and {B}
   - They do not overlap, so "all the same colour" cannot be transferred
   - The step P(1) ⇒ P(2) is false, so the chain of dominoes is broken at the first link
   - (Generic lesson: check the step for the smallest k.)
23. x² − 4x + 5 = (x − 2)² + 1 ≥ 1 > 0.
24. Suppose log₂ 3 = p/q with positive integers p, q. Then 2^{p/q} = 3, so 2ᵖ = 3ᵠ. The left side is even and the right side is odd. Contradiction.
25. Base n = 0: ∅ has one subset = 2⁰
   - Step: a (k+1)-set S = T ∪ {x} with |T| = k
   - Subsets not containing x are the 2ᵏ subsets of T
   - Subsets containing x are those with x added, also 2ᵏ
   - Total 2ᵏ + 2ᵏ = 2ᵏ⁺¹.
26. Base n = 0: H(1) = 1. Step: H(2ᵏ⁺¹) = H(2ᵏ) + (1/(2ᵏ+1) + ⋯ + 1/2ᵏ⁺¹) ≥ H(2ᵏ) + 2ᵏ · 1/2ᵏ⁺¹ = H(2ᵏ) + 1/2 ≥ 1 + (k + 1)/2.
27. Remainders mod 4 are in {0, 1, 2, 3}: 4 boxes, 5 integers, so two share a remainder (pigeonhole)
   - Their difference is divisible by 4
   - (Contradiction version: if all remainders were different, we would need ≥ 5 distinct remainders.)
28. n = 2: F₃F₁ − F₂² = 2 − 1 = 1 = (−1)². Step: F_{k+2}F_k − F_{k+1}² = (F_{k+1} + F_k)F_k − F_{k+1}² = F_{k+1}(F_k − F_{k+1}) + F_k² = −F_{k+1}F_{k−1} + F_k² = −(F_{k+1}F_{k−1} − F_k²) = −(−1)ᵏ = (−1)ᵏ⁺¹.
29. Given ε, choose N ≥ 1/ε (Archimedean property)
   - For n > N, 1/n < 1/N ≤ ε
   - Not converging to 1: ∃ε > 0 ∀N ∃n > N with |1/n − 1| ≥ ε
   - Take ε = 1/2: for n ≥ 2, |1/n − 1| = 1 − 1/n ≥ 1/2.
30. 4ⁿ ≡ 1 (mod 3), so 4ⁿ − 1 is a multiple of 3: that is only a *necessary* condition (the area must be divisible by 3)
   - It does not prove that a tiling exists
   - The induction of Example 118.34 builds one.
