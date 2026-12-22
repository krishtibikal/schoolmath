# Chapter 69 — Sets
*Grade 11 · Algebra 2*

## Learning Goals
By the end of this chapter you will be able to:
- Describe a set by roster (tabular) form and by set-builder form, and move between the two.
- Recognize empty, singleton, finite, infinite, equal and equivalent sets, and universal sets.
- Decide when one set is a subset of another and list the subsets and the power set of a finite set.
- Write intervals of real numbers in interval notation and as inequalities.
- Draw Venn diagrams and find unions, intersections, differences and complements.
- State and **prove** De Morgan's laws and the distributive laws by showing mutual containment.
- Use n(A ∪ B) = n(A) + n(B) − n(A ∩ B) (and its three-set version) to solve counting word problems.

## Vocabulary
**set**, **element (member)**, **roster (tabular) form**, **set-builder form**, **empty (null) set**, **singleton**, **finite / infinite set**, **cardinal number n(A)**, **equal sets**, **equivalent sets**, **subset**, **proper subset**, **superset**, **power set**, **universal set**, **interval**, **Venn diagram**, **union**, **intersection**, **disjoint sets**, **difference**, **complement**, **symmetric difference**, **De Morgan's laws**.

---

## 69.1 What Is a Set?
A **set** is a well-defined collection of objects. "Well-defined" means that for any object we can say, without argument, whether it belongs or not. The objects are the **elements** (or **members**) of the set.

- "The vowels of the English alphabet" is a set. "The five best songs of the decade" is **not** — "best" is a matter of opinion.
- We name sets with capital letters (A, B, S, …) and write elements inside braces { }.
- **x ∈ A** means "x belongs to A"; **x ∉ A** means "x does not belong to A".

Standard sets of numbers have standard names:

| Symbol | Set | Examples |
|---|---|---|
| **N** | natural numbers {1, 2, 3, …} | 7, 100 |
| **W** | whole numbers {0, 1, 2, …} | 0, 12 |
| **Z** | integers {…, −2, −1, 0, 1, 2, …} | −5, 0 |
| **Q** | rational numbers p/q, q ≠ 0 | ½, −3/4, 0.25 |
| **R** | real numbers | √2, π, −7 |
| **Q′** | irrational numbers (= R − Q) | √3, π |

![Chain of number systems](assets/ch069-number-sets.svg)

(Many U.S. textbooks include 0 in the natural numbers; many other books do not. Here **N** starts at 1 and **W** includes 0.)

### Two ways to describe a set
**Roster (tabular) form.** List the elements, separated by commas: A = {2, 4, 6, 8}. The order does not matter and repeating an element changes nothing: {1, 2, 3} = {3, 1, 2, 2}.

**Set-builder form.** Give the property that characterizes the elements:
**A = { x : x is an even natural number less than 10 }** — read "the set of all x such that …". The colon (or a vertical bar |) means "such that".

**Example 69.1.** Convert between the forms.
(a) {x : x ∈ N, x² < 30} = **{1, 2, 3, 4, 5}** (since 5² = 25 < 30 but 6² = 36).
(b) {x : x ∈ Z, −2 < x ≤ 3} = **{−1, 0, 1, 2, 3}**.
(c) {1, 4, 9, 16, 25} = **{ n² : n ∈ N, n ≤ 5 }**.
(d) {1, ½, ⅓, ¼, ⅕} = **{ 1/n : n ∈ N, n ≤ 5 }**.

**Example 69.2.** Roster form of {x : x² − 5x + 6 = 0}. Solve (x − 2)(x − 3) = 0, so the set is **{2, 3}**.

---

## 69.2 Kinds of Sets
- **Empty set (null set)** — no elements. Written **∅** or { }. Example: {x ∈ R : x² + 1 = 0} = ∅, because x² + 1 ≥ 1 for every real x.
- **Singleton** — exactly one element, e.g. {x ∈ N : 3 < x < 5} = {4}.
- **Finite set** — the elements can be counted and the counting ends; **infinite set** — it does not, e.g. N, Z, or the set of points on a line.
- **Cardinal number** n(A) — the number of elements of a finite set A. For A = {a, e, i, o, u}, n(A) = 5; n(∅) = 0.
- **Equal sets** — same elements: A = B means every element of A is in B and vice versa. {x : x² = 4, x ∈ Z} = {−2, 2} = {2, −2}.
- **Equivalent sets** — same number of elements, n(A) = n(B) (they need not be equal). {a, b, c} and {1, 2, 3} are equivalent but not equal.
- **Universal set U** — the set that contains all the objects under discussion in a given problem. If we talk about the digits, U = {0, 1, …, 9}; if we talk about the integers, U = Z. Every other set in the discussion is a subset of U.

**Caution:** ∅ and {∅} and {0} are three different things. ∅ has 0 elements; {∅} has 1 element (the empty set); {0} has 1 element (the number 0).

---

## 69.3 Subsets and the Power Set
**Definition.** A is a **subset** of B, written **A ⊆ B**, if every element of A is also an element of B:
x ∈ A ⇒ x ∈ B.
If in addition A ≠ B, then A is a **proper subset**, A ⊂ B. We also say B is a **superset** of A.

Facts that follow at once from the definition:
1. **∅ ⊆ A** for every set A. (There is no element of ∅ that could fail to belong to A — the condition is vacuously true.)
2. **A ⊆ A** for every set A.
3. If A ⊆ B and B ⊆ C then A ⊆ C (transitivity).
4. **A = B ⇔ (A ⊆ B and B ⊆ A).** This is the standard way to prove two sets are equal.
5. N ⊂ W ⊂ Z ⊂ Q ⊂ R.

**Example 69.3.** The subsets of A = {1, 2, 3}: ∅; {1}, {2}, {3}; {1, 2}, {1, 3}, {2, 3}; {1, 2, 3}. That is 1 + 3 + 3 + 1 = **8** subsets, 7 of which are proper.

### The power set
The **power set** P(A) is the set whose elements are all the subsets of A. For A = {1, 2, 3}, P(A) has the 8 elements listed above.

**Theorem.** If n(A) = n, then **n(P(A)) = 2ⁿ.**

*Proof.* Build a subset by going through the n elements one by one and deciding, for each, "in" or "out". There are 2 choices for each element, made independently, so there are 2 × 2 × … × 2 = 2ⁿ subsets. ∎

*Check against Pascal's triangle:* the number of subsets with k elements is C(n, k); for n = 3 these are 1, 3, 3, 1, which add to 8 = 2³. (The identity C(n, 0) + C(n, 1) + … + C(n, n) = 2ⁿ is proved again by the Binomial Theorem in Chapter 79.)

**Example 69.4.** A set with 5 elements has 2⁵ = **32** subsets, 31 proper subsets, and 30 subsets that are both non-empty and proper. P(∅) = {∅} has 2⁰ = 1 element.

**Example 69.5.** How many subsets of {1, 2, …, 10} contain 1 but not 2? Decide 1 "in", 2 "out", then the other 8 elements are free: 2⁸ = **256**.

---

## 69.4 Intervals
Subsets of R that fill a stretch of the number line are written as **intervals**. Let a < b.

| Interval | Set-builder form | On the number line |
|---|---|---|
| **[a, b]** closed | {x : a ≤ x ≤ b} | both endpoints included (filled dots) |
| **(a, b)** open | {x : a < x < b} | both excluded (open circles) |
| **[a, b)** | {x : a ≤ x < b} | left included, right excluded |
| **(a, b]** | {x : a < x ≤ b} | left excluded, right included |
| **[a, ∞)** | {x : x ≥ a} | unbounded to the right |
| **(−∞, b)** | {x : x < b} | unbounded to the left |

![Intervals on the real line](assets/ch069-intervals.svg)

∞ is not a number; the parenthesis next to ∞ means that the interval never ends. The *length* of a bounded interval is b − a.

**Example 69.6.**
(a) [−3, 2) ∩ (0, 5] = **(0, 2)** — the overlap of the two stretches.
(b) [−3, 2) ∪ (0, 5] = **[−3, 5]** — they overlap, so the union is one stretch.
(c) R − (−2, 3] = **(−∞, −2] ∪ (3, ∞)**.
(d) (1, 2) ∪ (3, 4) cannot be written as a single interval.

---

## 69.5 Venn Diagrams and Operations on Sets
A **Venn diagram** shows sets as regions (usually circles) inside a rectangle that stands for the universal set U.

**Definitions.**
- **Union** A ∪ B = {x : x ∈ A or x ∈ B} ("or" is inclusive).
- **Intersection** A ∩ B = {x : x ∈ A and x ∈ B}. If A ∩ B = ∅ the sets are **disjoint**.
- **Difference** A − B = {x : x ∈ A and x ∉ B} (written A \ B in some books).
- **Complement** A′ = U − A = {x : x ∈ U and x ∉ A} (also written Aᶜ).
- **Symmetric difference** A Δ B = (A − B) ∪ (B − A) — the elements in exactly one of the two sets.

![Operations on sets](assets/ch069-venn-operations.svg)

**Example 69.7.** Let U = {1, 2, …, 10}, A = {1, 2, 3, 4, 5, 6}, B = {2, 4, 6, 8}.
- A ∪ B = {1, 2, 3, 4, 5, 6, 8}
- A ∩ B = {2, 4, 6}
- A − B = {1, 3, 5}, B − A = {8}
- A′ = {7, 8, 9, 10}, B′ = {1, 3, 5, 7, 9, 10}
- A Δ B = {1, 3, 5, 8}
- (A ∪ B)′ = {7, 9, 10}.

**Basic laws.** For all sets in a universal set U:

| Law | Statement |
|---|---|
| Commutative | A ∪ B = B ∪ A,  A ∩ B = B ∩ A |
| Associative | (A ∪ B) ∪ C = A ∪ (B ∪ C),  (A ∩ B) ∩ C = A ∩ (B ∩ C) |
| Distributive | A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C),  A ∪ (B ∩ C) = (A ∪ B) ∩ (A ∪ C) |
| Idempotent | A ∪ A = A,  A ∩ A = A |
| Identity | A ∪ ∅ = A,  A ∩ U = A,  A ∪ U = U,  A ∩ ∅ = ∅ |
| Complement | A ∪ A′ = U,  A ∩ A′ = ∅,  (A′)′ = A,  ∅′ = U,  U′ = ∅ |
| Difference | A − B = A ∩ B′ |

### Proving a set identity
To prove X = Y, prove **X ⊆ Y** and **Y ⊆ X** by following an arbitrary element.

**Example 69.8 — Distributive law: A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C).**
*(⊆)* Let x ∈ A ∩ (B ∪ C). Then x ∈ A and x ∈ B ∪ C, so x ∈ B or x ∈ C.
- If x ∈ B, then x ∈ A and x ∈ B, so x ∈ A ∩ B.
- If x ∈ C, then x ∈ A and x ∈ C, so x ∈ A ∩ C.
Either way x ∈ (A ∩ B) ∪ (A ∩ C).
*(⊇)* Let x ∈ (A ∩ B) ∪ (A ∩ C). Then x ∈ A ∩ B or x ∈ A ∩ C. In both cases x ∈ A, and x is in B or in C, so x ∈ B ∪ C. Hence x ∈ A ∩ (B ∪ C). ∎

---

## 69.6 De Morgan's Laws
For any sets A and B in a universal set U:

**(1) (A ∪ B)′ = A′ ∩ B′**  — "not (A or B)" means "not A and not B".
**(2) (A ∩ B)′ = A′ ∪ B′**  — "not (A and B)" means "not A or not B".

![De Morgan, first law](assets/ch069-demorgan.svg)

*Proof of (1).* We show each side is contained in the other.
- Let x ∈ (A ∪ B)′. Then x ∈ U and x ∉ A ∪ B. If x were in A, it would be in A ∪ B; so x ∉ A. Likewise x ∉ B. Hence x ∈ A′ and x ∈ B′, i.e. x ∈ A′ ∩ B′. Therefore (A ∪ B)′ ⊆ A′ ∩ B′.
- Let x ∈ A′ ∩ B′. Then x ∉ A and x ∉ B, so x is in neither set and x ∉ A ∪ B. Thus x ∈ (A ∪ B)′. Therefore A′ ∩ B′ ⊆ (A ∪ B)′.
Both containments hold, so the sets are equal. ∎

![De Morgan, second law](assets/ch069-demorgan2.svg)

*Proof of (2).* Apply law (1) to the sets A′ and B′: (A′ ∪ B′)′ = (A′)′ ∩ (B′)′ = A ∩ B. Now take the complement of both sides: A′ ∪ B′ = (A ∩ B)′. ∎

**Example 69.9 — Numerical check.** U = {1, …, 8}, A = {1, 2, 3, 4}, B = {3, 4, 5, 6}.
A ∪ B = {1, …, 6}, so (A ∪ B)′ = {7, 8}. Also A′ = {5, 6, 7, 8}, B′ = {1, 2, 7, 8}, and A′ ∩ B′ = {7, 8} ✓.
A ∩ B = {3, 4}, so (A ∩ B)′ = {1, 2, 5, 6, 7, 8}; A′ ∪ B′ = {1, 2, 5, 6, 7, 8} ✓.

**Example 69.10 — Another route (set difference).** Prove A − (B ∪ C) = (A − B) ∩ (A − C).
A − (B ∪ C) = A ∩ (B ∪ C)′ = A ∩ (B′ ∩ C′) = (A ∩ B′) ∩ (A ∩ C′) = (A − B) ∩ (A − C). The middle step uses De Morgan and A ∩ A = A. ∎

---

## 69.7 Counting: The Cardinality of a Union
Adding n(A) and n(B) counts the elements of A ∩ B twice, so subtract once:

**n(A ∪ B) = n(A) + n(B) − n(A ∩ B).**

*Proof.* A ∪ B is the disjoint union of A − B, A ∩ B and B − A, so n(A ∪ B) = n(A − B) + n(A ∩ B) + n(B − A). Also n(A) = n(A − B) + n(A ∩ B) and n(B) = n(B − A) + n(A ∩ B). Adding the last two and comparing gives the formula. ∎

If A and B are disjoint, n(A ∪ B) = n(A) + n(B). For three sets:

**n(A ∪ B ∪ C) = n(A) + n(B) + n(C) − n(A ∩ B) − n(B ∩ C) − n(A ∩ C) + n(A ∩ B ∩ C).**

![Three sets and the eight regions](assets/ch069-venn-three.svg)

Useful by-products: n(A − B) = n(A) − n(A ∩ B) and n(A′) = n(U) − n(A).

**Example 69.11.** Of 100 students, 60 play cricket, 45 play football, 20 play both.
- At least one game: 60 + 45 − 20 = **85**.
- Neither: 100 − 85 = **15**.
- Cricket only: 60 − 20 = **40**; football only: 45 − 20 = **25**.

**Example 69.12.** In a class of 35 everyone likes cricket or football; 24 like cricket and 16 like football.

- Both: 24 + 16 − 35 = **5**.
- Cricket only 19, football only 11 (19 + 5 + 11 = 35 ✓).

**Example 69.13 — Three sets.** In a group of 60 students, 30 study Math (M), 25 Physics (P), 20 Chemistry (C); 10 study M and P, 8 study P and C, 7 study M and C, and 4 study all three.
- Union: 30 + 25 + 20 − 10 − 8 − 7 + 4 = **54**, so **6** study none.
- Only Math: 30 − 10 − 7 + 4 = **17**. Only Physics: 25 − 10 − 8 + 4 = **11**. Only Chemistry: 20 − 8 − 7 + 4 = **9**.
- Exactly two subjects: (10 − 4) + (8 − 4) + (7 − 4) = 6 + 4 + 3 = **13**.
- Check: 17 + 11 + 9 + 13 + 4 = 54 ✓.

**Example 69.14 — Bounds.** In a group of 100 people, 72 speak English and 43 speak Hindi.

- Then n(both) = 72 + 43 − n(union) ≥ 72 + 43 − 100 = **15**, because n(union) ≤ 100; and n(both) ≤ **43** because it cannot exceed the smaller set.
- So the number who speak both lies between 15 and 43.

**Example 69.15 — Symmetric difference.** n(A Δ B) = n(A − B) + n(B − A) = [n(A) − n(A ∩ B)] + [n(B) − n(A ∩ B)] = n(A) + n(B) − 2n(A ∩ B). For A = {1, 2, 3, 4}, B = {3, 4, 5}: 4 + 3 − 2(2) = 3, and A Δ B = {1, 2, 5} ✓.

---

## Common Mistakes
- Treating {∅} or {0} as the empty set. Only ∅ = { } is empty.
- Confusing ∈ with ⊆: 2 ∈ {1, 2, 3} (element) but {2} ⊆ {1, 2, 3} (subset). Also 2 ⊄ {1, 2, 3}.
- Forgetting that ∅ and the set itself are always subsets, so a set of n elements has 2ⁿ (not 2ⁿ − 2) subsets.
- Applying De Morgan without flipping the operation: (A ∪ B)′ is **not** A′ ∪ B′.
- Counting A ∩ B twice in n(A ∪ B).
- Writing an interval backwards ((5, 2)) or using a bracket with ∞ ([2, ∞]).
- Assuming A − B = B − A; in general they differ.

---

## Practice Sets

### Level A — Skills
1. Write in roster form: (a) {x : x is a vowel in the word EDUCATION}; (b) {x ∈ N : x² < 30}; (c) {x ∈ Z : −2 < x ≤ 3}.
2. Write in set-builder form: (a) {2, 4, 6, 8, 10}; (b) {1, ½, ⅓, ¼, ⅕}.
3. Classify each as empty, singleton, finite or infinite: (a) {x ∈ N : x < 1}; (b) {x ∈ Z : x² = 4}; (c) {x ∈ R : x² + 1 = 0}; (d) the multiples of 7; (e) {x ∈ N : 3 < x < 5}.
4. Let A = {1, 2, 3, 4, 5, 6}, B = {2, 4, 6, 8}, C = {3, 6, 9}. Find A ∪ B, A ∩ B, A − B, B − A, A ∩ C and B ∪ C.
5. With U = {1, …, 10}, A = {1, 3, 5, 7, 9}, B = {1, 2, 3, 4, 5} find A′, B′, (A ∪ B)′ and A′ ∩ B′.
6. How many subsets, proper subsets and non-empty proper subsets does a 5-element set have?
7. Write the power set of {a, b}.
8. True or false: (a) ∅ ⊂ {1}; (b) {0} = ∅; (c) 3 ∈ {{3}}; (d) {3} ⊂ {1, 2, 3}; (e) ∅ ∈ {∅}.
9. Write as intervals: (a) {x : −3 ≤ x < 5}; (b) {x : x > 2}; (c) x ≤ 4. Write [−1, 6) as an inequality.
10. Find (a) [−3, 2) ∩ (0, 5]; (b) [−3, 2) ∪ (0, 5]; (c) R − (−2, 3].
11. If n(A) = 20, n(B) = 28 and n(A ∩ B) = 8, find n(A ∪ B).
12. Let A = {x : x² − 5x + 6 = 0} and B = {2, 3, 4, 5}. Is A ⊂ B? Find A ∪ B and A ∩ B.

### Level B — Applications
13. Of 100 students, 60 play cricket, 45 play football and 20 play both. How many play at least one game? Neither? Cricket only?
14. In a class of 35 students every student likes cricket or football; 24 like cricket and 16 like football. How many like both? Only football?
15. In a group of 70 people everyone likes tea or coffee; 45 like tea and 12 like both. How many like coffee only? How many like coffee in all?
16. A survey of 200 people: 100 read paper A, 80 paper B, 60 paper C; 30 read A and B, 25 read B and C, 20 read A and C, 10 read all three. How many read at least one paper? None? Only A?
17. In a group of 60 students, 30 study Math, 25 Physics and 20 Chemistry; 10 study Math and Physics, 8 Physics and Chemistry, 7 Math and Chemistry, 4 all three. How many study exactly one subject?
18. A = {1, 2, 3, 4}. How many subsets have exactly 2 elements? How many contain 1?
19. Verify both De Morgan laws for U = {1, …, 8}, A = {1, 2, 3, 4}, B = {3, 4, 5, 6}.
20. For the sets in problem 19 verify A − B = A ∩ B′.
21. A = {x ∈ N : x is a multiple of 3}, B = {x ∈ N : x is a multiple of 5}. Describe A ∩ B. Is A ∪ B the set of multiples of 15?
22. If A ⊆ B, what are A ∪ B and A ∩ B? Give an example with numbers.

### Level C — Challenge / HOTS
23. Prove the second distributive law A ∪ (B ∩ C) = (A ∪ B) ∩ (A ∪ C).
24. Prove A − (B ∪ C) = (A − B) ∩ (A − C) by element chasing (not by De Morgan).
25. Prove that A ⊆ B if and only if B′ ⊆ A′.
26. How many subsets of {1, 2, …, 10} contain neither 1 nor 2?
27. Show that if A ∪ B = A ∩ B then A = B.
28. Among 100 people, 72 speak English and 43 speak Hindi. Show that the number who speak both is at least 15 and at most 43.
29. Prove n(A Δ B) = n(A) + n(B) − 2n(A ∩ B) and verify for A = {1, 2, 3, 4}, B = {3, 4, 5}.
30. How many elements are in P(P(∅))? List them.
31. In a survey, 70% of people like apples, 80% like bananas. Show that at least 50% like both.

---

## Chapter Summary
- A set is a well-defined collection; describe it by roster or by set-builder form.
- A ⊆ B means every element of A is in B; A = B ⇔ A ⊆ B and B ⊆ A. A set with n elements has 2ⁿ subsets.
- Intervals: [ ] include the endpoint, ( ) exclude it; ∞ always takes a parenthesis.
- A ∪ B (or), A ∩ B (and), A − B (in A not B), A′ (not in A); A − B = A ∩ B′.
- De Morgan: (A ∪ B)′ = A′ ∩ B′ and (A ∩ B)′ = A′ ∪ B′.
- n(A ∪ B) = n(A) + n(B) − n(A ∩ B); for three sets add back n(A ∩ B ∩ C).

---

## Answer Key
1. (a) **{A, E, I, O, U}**; (b) **{1, 2, 3, 4, 5}**; (c) **{−1, 0, 1, 2, 3}**.
2. (a) **{x : x = 2n, n ∈ N, n ≤ 5}** (or even natural numbers ≤ 10); (b) **{1/n : n ∈ N, n ≤ 5}**.
3. (a) empty (no natural number is below 1); (b) {−2, 2}, finite with 2 elements; (c) empty; (d) infinite; (e) {4}, singleton.
4. A ∪ B = **{1, 2, 3, 4, 5, 6, 8}**; A ∩ B = **{2, 4, 6}**; A − B = **{1, 3, 5}**; B − A = **{8}**; A ∩ C = **{3, 6}**; B ∪ C = **{2, 3, 4, 6, 8, 9}**.
5. A′ = **{2, 4, 6, 8, 10}**; B′ = **{6, 7, 8, 9, 10}**; A ∪ B = {1, 2, 3, 4, 5, 7, 9}, so (A ∪ B)′ = **{6, 8, 10}**; A′ ∩ B′ = **{6, 8, 10}** (equal, as De Morgan predicts).
6. **32**, **31**, **30**.
7. **{∅, {a}, {b}, {a, b}}**.
8. (a) True; (b) False ({0} has one element); (c) False (3 is not an element; {3} is); (d) True; (e) True.
9. (a) **[−3, 5)**; (b) **(2, ∞)**; (c) **(−∞, 4]**; [−1, 6) = **{x : −1 ≤ x < 6}**.
10. (a) **(0, 2)**; (b) **[−3, 5]**; (c) **(−∞, −2] ∪ (3, ∞)**.
11. 20 + 28 − 8 = **40**.
12. A = {2, 3}. A ⊂ B (every element of A is in B and A ≠ B): yes. A ∪ B = **{2, 3, 4, 5}** = B; A ∩ B = **{2, 3}** = A.
13. **85**; **15**; **40**.
14. 24 + 16 − 35 = **5** both; football only = 16 − 5 = **11**.
15. Coffee only = 70 − 45 = **25**; coffee total = 25 + 12 = **37**.
16. Union = 100 + 80 + 60 − 30 − 25 − 20 + 10 = **175**; none = 200 − 175 = **25**; only A = 100 − 30 − 20 + 10 = **60**.
17. Only Math 17, only Physics 11, only Chemistry 9: 17 + 11 + 9 = **37**.
18. C(4, 2) = **6**; subsets containing 1: 2³ = **8**.
19. See Example 69.9 — (A ∪ B)′ = {7, 8} = A′ ∩ B′ and (A ∩ B)′ = {1, 2, 5, 6, 7, 8} = A′ ∪ B′.
20. A − B = {1, 2}; B′ = {1, 2, 7, 8}; A ∩ B′ = {1, 2} ✓.
21. A ∩ B = multiples of both 3 and 5, i.e. the multiples of 15 (since 3 and 5 are coprime). A ∪ B is **not** the multiples of 15: it contains 3 and 5, which are not multiples of 15. A ∪ B holds the multiples of 3 *or* of 5; the multiples of 15 form A ∩ B.
22. A ∪ B = **B** and A ∩ B = **A**. Example: A = {1, 2}, B = {1, 2, 3}: union {1, 2, 3}, intersection {1, 2}.
23. (⊆) Let x ∈ A ∪ (B ∩ C). If x ∈ A then x is in A ∪ B and in A ∪ C. If x ∈ B ∩ C then x ∈ B and x ∈ C, so x ∈ A ∪ B and x ∈ A ∪ C. (⊇) Let x ∈ (A ∪ B) ∩ (A ∪ C). If x ∈ A we are done. If x ∉ A then, since x ∈ A ∪ B, x ∈ B; since x ∈ A ∪ C, x ∈ C; so x ∈ B ∩ C ⊆ A ∪ (B ∩ C). ∎
24. x ∈ A − (B ∪ C) ⇔ x ∈ A and x ∉ B and x ∉ C ⇔ (x ∈ A and x ∉ B) and (x ∈ A and x ∉ C) ⇔ x ∈ (A − B) ∩ (A − C). Each step is an "if and only if", so the sets are equal. ∎
25. (⇒) Suppose A ⊆ B and x ∈ B′. If x were in A, it would be in B, contradiction; so x ∈ A′. Hence B′ ⊆ A′. (⇐) Apply (⇒) to B′ ⊆ A′: it gives (A′)′ ⊆ (B′)′, i.e. A ⊆ B. ∎
26. The other 8 elements are free: 2⁸ = **256**.
27. Let x ∈ A. Then x ∈ A ∪ B = A ∩ B, so x ∈ B; thus A ⊆ B. Similarly each x ∈ B lies in A ∪ B = A ∩ B ⊆ A, so B ⊆ A. Hence A = B. ∎
28. n(both) = 72 + 43 − n(union) ≥ 115 − 100 = 15 (the union has at most 100 members), and n(both) ≤ min(72, 43) = 43.
29. See Example 69.15. A Δ B = {1, 2, 5}: 4 + 3 − 2·2 = **3** ✓.
30. P(∅) = {∅}, so P(P(∅)) = **{∅, {∅}}**, with **2** elements.
31. Let each set be a fraction of the population: n(A ∩ B) = 70 + 80 − n(A ∪ B) ≥ 150 − 100 = **50** (percent), since the union is at most 100%.
