# Chapter 84 — Mathematical Reasoning

*Grade 11 · Algebra II*

## Learning Goals

- Decide whether a sentence is a mathematical statement and whether it is true or false.
- Form negations, compound statements (and, or) and implications, and use quantifiers (for all, there exists).
- Write the converse, inverse and contrapositive of an implication and know which are equivalent.
- Validate statements by direct proof, contrapositive, contradiction and counterexample.

## Vocabulary

- **Statement (proposition)** — a sentence that is either true or false, but not both.
- **Negation (~p, "not p")** — the statement that is true exactly when p is false.
- **Compound statement** — statements joined by *and* (∧, conjunction) or *or* (∨, disjunction).
- **Implication (p ⇒ q)** — "if p then q".
- **Converse, inverse, contrapositive** — q ⇒ p; ~p ⇒ ~q; ~q ⇒ ~p.
- **Quantifier** — ∀ ("for all") or ∃ ("there exists").
- **Counterexample** — a single case showing a universal statement is false.

## 84.1 Statements

A **statement** is a sentence that is definitely true or definitely false.

| Sentence | Statement? | Truth value |
|---|---|---|
| 7 + 3 = 10 | Yes | True |
| 9 is a prime number | Yes | False |
| What time is it? | No (question) | — |
| Close the door. | No (command) | — |
| x + 2 = 5 | No (open sentence; depends on x) | — |
| The sum of two even numbers is even | Yes | True |

An open sentence becomes a statement once x is given a value or quantified: "For some real x, x + 2 = 5" is true.

## 84.2 Negation

The negation of p is ~p. If p is true, ~p is false and vice versa.

- p: "√2 is rational." ~p: "√2 is not rational."
- p: "All primes are odd." ~p: "**There exists** a prime that is not odd" (true: 2).

Negating a statement does **not** mean writing an opposite: the negation of "x > 5" is "x ≤ 5", not "x < 5".

## 84.3 Compound Statements: And, Or

| p | q | p ∧ q | p ∨ q | ~p |
|---|---|---|---|---|
| T | T | T | T | F |
| T | F | F | T | F |
| F | T | F | T | T |
| F | F | F | F | T |

**p ∧ q** is true only when both are true; **p ∨ q** is false only when both are false (inclusive *or*). In everyday language "or" is sometimes exclusive ("soup or salad", not both).

![Venn diagrams of p and q, p or q, and not p](assets/ch084-venn.svg)

**De Morgan's laws:** ~(p ∧ q) ≡ ~p ∨ ~q and ~(p ∨ q) ≡ ~p ∧ ~q.

**Example 84.1.** "x is even or x > 10" has negation "x is not even **and** x ≤ 10". "2 is even and 9 is prime" is false because 9 is not prime.

**Example 84.2.** To verify the first De Morgan law: when (p, q) = (T, T): both sides F; (T, F): ~(F) = T and F ∨ T = T; (F, T): T and T; (F, F): T and T. All four rows agree.

## 84.4 Quantifiers

- **∀ (for all):** "For all real x, x² ≥ 0" (true).
- **∃ (there exists):** "There exists an integer n with n² = 2" (false).

**Negation swaps the quantifier and negates the inside:**

![Negating quantifiers](assets/ch084-quantifiers.svg)

- ~(∀x, P(x)) ≡ ∃x, ~P(x).
- ~(∃x, P(x)) ≡ ∀x, ~P(x).

**Example 84.3.** Negate "For every real x, x² > 0": **there exists a real x with x² ≤ 0** (true: x = 0). So the original is false, and x = 0 is a counterexample.

**Example 84.4.** "For every real x there is a real y with y > x" is true. Its negation, "there is an x such that every y satisfies y ≤ x", is false.

## 84.5 Implications

"**If p, then q**" (p ⇒ q) is false only when p is true and q is false.

| p | q | p ⇒ q |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

So p ⇒ q ≡ ~p ∨ q. When p is false the implication is true "vacuously": "If 3 > 5 then 2 > 1" is true.

Different ways to say p ⇒ q: "p implies q", "p only if q", "q if p", "p is sufficient for q", "q is necessary for p". The statement **p ⇔ q** ("p if and only if q", "iff") means both p ⇒ q and q ⇒ p.

**Example 84.5.** "A number is divisible by 6 iff it is divisible by 2 and by 3": both directions are true.

## 84.6 Converse, Inverse and Contrapositive

For p ⇒ q:

![Implication, converse, inverse and contrapositive](assets/ch084-implication.svg)

- **Converse:** q ⇒ p.
- **Inverse:** ~p ⇒ ~q.
- **Contrapositive:** ~q ⇒ ~p.

**The contrapositive is logically equivalent to the original** (always the same truth value). The converse and inverse are equivalent to each other but **not** to the original.

**Example 84.6.** p ⇒ q: "If a number is divisible by 6, then it is divisible by 3" (true).
- Converse: "If divisible by 3 then divisible by 6" — **false** (9).
- Contrapositive: "If not divisible by 3, then not divisible by 6" — **true**.

**Example 84.7.** "If it rains, the match is cancelled." Contrapositive: "If the match is not cancelled, it did not rain."

## 84.7 Validating Statements and Proof Techniques

To show a statement is **true**, prove it; to show it is **false**, find a counterexample.

**Direct proof.** Assume p, reason to q.

*Claim:* the sum of two odd integers is even. Let the integers be 2a + 1 and 2b + 1. Their sum is 2a + 2b + 2 = 2(a + b + 1), which is even. ∎

**Proof by contrapositive.** To prove p ⇒ q, prove ~q ⇒ ~p.

*Claim:* if n² is even then n is even. Suppose n is odd: n = 2k + 1, so n² = 4k² + 4k + 1 = 2(2k² + 2k) + 1 is odd. This is ~q ⇒ ~p. ∎

**Proof by contradiction.** Assume the statement is false and reach an impossibility.

*Claim:* √2 is irrational. Suppose √2 = a/b in lowest terms. Then a² = 2b², so a² is even, so a is even, a = 2c. Then 4c² = 2b², so b² = 2c² and b is even too. Both even contradicts "lowest terms". ∎

**Counterexample.** "n² + n + 41 is prime for every n" is false: for n = 40, 40² + 40 + 41 = 1681 = 41². Another: "every prime is odd" fails for 2.

**Direct proof by cases / algebra.** For every real x, x² − 2x + 2 = (x − 1)² + 1 ≥ 1 > 0. ∎

## Common Mistakes

1. Treating an open sentence ("x > 3") as a statement.
2. Negating "all" as "none" instead of "not all" (some do not).
3. Assuming the converse is true whenever the implication is true.
4. Negating "and" as "and" (it becomes *or*), and vice versa.
5. "Proving" a universal statement with examples; examples only show consistency, only a counterexample disproves.
6. Thinking an implication with a false hypothesis is false (it is vacuously true).

## Practice Sets

### Level A

1. Which are statements? (a) 7 + 3 = 10 (b) What time is it? (c) x > 3 (d) Delhi is in India (e) Close the window.
2. Write the negation of "The sky is blue."
3. Is "2 is even and 9 is prime" true or false?
4. Is "5 is odd or 5 is even" true or false?
5. Negate "All squares are rectangles."
6. Write the contrapositive of "If it rains, the match is cancelled."
7. Write the converse of "If x = 2, then x² = 4" and say whether it is true.
8. Rewrite "p only if q" as an if–then statement.
9. Write in symbols and negate: "There exists a real x with x² = −1."
10. Is "If 3 > 5 then 2 > 1" true?

### Level B

11. Show by a truth table that p ⇒ q is equivalent to ~p ∨ q.
12. Negate "x is even or x > 10."
13. For "If a quadrilateral is a square, then it is a rectangle" write the converse and contrapositive and give their truth values.
14. Split "n is divisible by 6 iff n is divisible by 2 and 3" into two implications and decide whether each is true.
15. Negate "For all real x, x² > 0." Which of the two statements is true?
16. In "Soup or salad comes with the meal" is *or* inclusive or exclusive?
17. Use a truth table to verify ~(p ∧ q) ≡ ~p ∨ ~q.
18. Prove directly that the sum of two odd integers is even.
19. Give a counterexample to "n² + n + 41 is prime for every positive integer n."
20. Prove by contrapositive: if n² is odd then n is odd.

### Level C

21. Prove by contradiction that √2 is irrational.
22. Prove: if n² is divisible by 3, then n is divisible by 3.
23. Outline a proof by contradiction that there are infinitely many primes.
24. Show by a truth table that (p ⇒ q) ∧ (q ⇒ p) has the same truth values as p ⇔ q.
25. Show that the contrapositive of p ⇒ q is equivalent to p ⇒ q but the converse is not.
26. Prove: if x is rational and y is irrational, then x + y is irrational.
27. Negate "For every real x there is a real y with y > x." Which is true?
28. Prove by contrapositive: if ab is even then a is even or b is even.
29. Prove that x² − 2x + 2 > 0 for every real x.
30. Verify by a truth table that ((p ⇒ q) ∧ p) ⇒ q is always true (modus ponens).

## Chapter Summary

- A statement is true or false, never both; open sentences are not statements.
- ~(p ∧ q) ≡ ~p ∨ ~q; ~(p ∨ q) ≡ ~p ∧ ~q; ~(∀x P) ≡ ∃x ~P; ~(∃x P) ≡ ∀x ~P.
- p ⇒ q is false only for (T, F); p ⇒ q ≡ ~p ∨ q ≡ ~q ⇒ ~p; the converse is not equivalent.
- p ⇔ q means both p ⇒ q and q ⇒ p.
- Methods: direct, contrapositive, contradiction; disprove with one counterexample.

## Answer Key

1. (a) and (d) are statements (both true). (b) is a question, (e) a command, (c) an open sentence.
2. "The sky is not blue."
3. False (9 is not prime).
4. True (inclusive or; 5 is odd).
5. "There is a square that is not a rectangle."
6. "If the match is not cancelled, then it did not rain."
7. "If x² = 4 then x = 2": false (x = −2).
8. If p, then q (p ⇒ q).
9. ∃x ∈ ℝ: x² = −1 (false). Negation: ∀x ∈ ℝ, x² ≠ −1 (true).
10. True (the hypothesis is false, so the implication is vacuously true).
11. Rows (T,T,T), (T,F,F), (F,T,T), (F,F,T) for p ⇒ q match ~p ∨ q: F∨T = T, F∨F = F, T∨T = T, T∨F = T.
12. "x is not even and x ≤ 10."
13. Converse: "If a quadrilateral is a rectangle then it is a square" — false. Contrapositive: "If it is not a rectangle, it is not a square" — true.
14. 6 | n ⇒ (2 | n and 3 | n): true; (2 | n and 3 | n) ⇒ 6 | n: true (2 and 3 are coprime).
15. ∃ real x with x² ≤ 0 (x = 0). The negation is true; the original is false.
16. Exclusive (not both).
17. (T,T): F = F∨F; (T,F): T = F∨T; (F,T): T = T∨F; (F,F): T = T∨T.
18. See Section 84.7 (2a + 1) + (2b + 1) = 2(a + b + 1).
19. n = 40 gives 1681 = 41².
20. If n is even, n = 2k, then n² = 4k² is even; so n² odd ⇒ n odd.
21. See Section 84.7.
22. Contrapositive: if n is not divisible by 3, then n = 3k ± 1 and n² = 9k² ± 6k + 1 = 3(3k² ± 2k) + 1, not divisible by 3. ∎
23. Suppose the primes are p₁, …, p_k. Let N = p₁p₂…p_k + 1. N is not divisible by any p_i (remainder 1), so N is either a new prime or has a prime factor not in the list — a contradiction.
24. Rows (T,T): T∧T = T = T⇔T; (T,F): F∧T = F; (F,T): T∧F = F; (F,F): T∧T = T. Matches p ⇔ q (true exactly when p and q have the same value).
25. Contrapositive columns: (T,T)→T, (T,F)→F, (F,T)→T, (F,F)→T, identical to p ⇒ q. Converse q ⇒ p has (F,T) → F, which differs.
26. Suppose x + y were rational, = r. Then y = r − x is a difference of rationals, hence rational — contradiction.
27. "There exists a real x such that for every real y, y ≤ x." The original is true; the negation is false (take y = x + 1).
28. Contrapositive: if a and b are both odd, then ab = (2k + 1)(2m + 1) = 2(2km + k + m) + 1 is odd.
29. x² − 2x + 2 = (x − 1)² + 1 ≥ 1 > 0.
30. If p ⇒ q and p are both true, only row (T,T) remains, where q is T; in every other row the conjunction (p ⇒ q) ∧ p is false, so the whole implication is true. Hence it is always true.
