# Chapter 78 — Permutations and Combinations

*Grade 11 · Algebra II*

## Learning Goals

- Use the fundamental counting principle (multiplication and addition rules).
- Use factorials, permutations nPr and combinations nCr, and know when order matters.
- Count circular arrangements, arrangements with repetition, restricted arrangements and arrangements of identical objects.
- Connect nCr to Pascal's triangle and to lattice-path counting.

## Vocabulary

- **Fundamental counting principle (multiplication rule)** — if one task can be done in m ways and a second in n ways, both can be done in m × n ways.
- **Addition rule** — if tasks are mutually exclusive, the number of ways is the sum.
- **Factorial** — n! = n(n − 1)…2·1, with 0! = 1.
- **Permutation** — an ordered arrangement.
- **Combination** — an unordered selection.
- **Circular permutation** — arrangement around a circle, where rotations are the same.

## 78.1 The Fundamental Counting Principle

**Multiplication rule:** if a process has stages with n₁, n₂, …, n_k choices, the total number of outcomes is n₁ · n₂ · … · n_k. **Addition rule:** if A and B cannot both happen, then A *or* B can happen in |A| + |B| ways.

![Tree diagram of 2 shirts and 3 pants](assets/ch078-tree.svg)

**Example 78.1.** An outfit uses 1 of 4 shirts, 1 of 3 pants and 1 of 2 pairs of shoes: 4 × 3 × 2 = **24** outfits.

**Example 78.2.** How many 3-digit numbers are there?

- Hundreds digit: 9 choices (1–9); tens: 10; units: 10.
- Total 9·10·10 = **900**.
- With no repeated digit: 9 · 9 · 8 = **648**.

**Example 78.3 (addition rule).** A menu offers 3 soups *or* 4 salads (not both). Choices: 3 + 4 = **7**.

## 78.2 Factorials

n! = n(n − 1)(n − 2)…1, 0! = 1, and n! = n·(n − 1)!.

**Example 78.4.** 8!/6! = 8·7 = **56**. And 7!/(4!·3!) = 5040/(24·6) = **35**.

## 78.3 Permutations (Order Matters)

The number of ordered arrangements of r objects chosen from n distinct objects is

**nPr = n!/(n − r)! = n(n − 1)…(n − r + 1).**

In particular nPn = n!. (Think: r slots, with n choices for the first, n − 1 for the second, and so on.)

**Example 78.5.** 10P3 = 10·9·8 = **720**. Arranging all letters of MATH: 4! = **24**.

**Example 78.6 (rank in a dictionary).** Arrange the letters of MATH alphabetically: A, H, M, T. Words beginning with A: 3! = 6; with H: 6. Total 12 before M. Words starting MA: MAHT, MATH. So MATH is the **14th**.

**Example 78.7 (digits with a condition).** Even 4-digit numbers using digits 1–9 with no repeats: units digit has 4 choices (2, 4, 6, 8); the remaining three places are filled by 8·7·6 = 336. Total 4 · 336 = **1344**.

If digits 0–9 are allowed (no leading zero, no repeats): units even (0,2,4,6,8). Case units = 0: 9·8·7 = 504. Case units ∈ {2,4,6,8}: 4 choices × leading digit 8 (not 0, not the units digit) × 8 × 7 = 1792. Total **2296**.

## 78.4 Restrictions: Together and Apart

**Together:** glue the items into one block, arrange the block with the others, then arrange inside the block.

**Not together:** total − together.

**Example 78.8.** Five people sit in a row. A and B together: 4! · 2! = **48**. A and B not together: 120 − 48 = **72**.

**Example 78.9.** Eight people in a row with A and B not adjacent: 8! − 2·7! = 40320 − 10080 = **30240**.

**Example 78.10.** The letters of EQUATION (5 vowels, 3 consonants) with all vowels together: treat the vowels as one block: 4! arrangements × 5! inside = **2880**.

## 78.5 Arrangements with Repetition

If each of r positions can be filled in n ways independently, there are **nʳ** arrangements. A 4-digit PIN: 10⁴ = 10 000. A licence plate of 2 letters then 3 digits: 26² · 10³ = **676 000**.

## 78.6 Identical Objects

If a word of n letters has p of one kind, q of another and r of a third, the number of distinct arrangements is

**n!/(p! q! r!).**

**Example 78.11.** BANANA (6 letters: 3 A, 2 N, 1 B): 6!/(3!·2!) = **60**. SUCCESS (7 letters: 3 S, 2 C): 7!/(3!·2!) = **420**. LETTER: 6!/(2!·2!) = **180**.

**Example 78.12.** BANANA with no two A's adjacent: arrange B, N, N first (3 ways), then put the three A's into 3 of the 4 gaps: C(4,3) = 4. Total **12**.

## 78.7 Combinations (Order Does Not Matter)

Choosing r objects from n, ignoring order, we divide the nPr arrangements by the r! orderings:

**nCr = n!/(r!(n − r)!) = nPr/r!**, written also C(n, r) or (n r).

Properties: C(n, r) = C(n, n − r); C(n, 0) = C(n, n) = 1; C(n, r) + C(n, r − 1) = C(n + 1, r).

**Example 78.13.** C(10, 3) = 720/6 = **120**. C(9, 4) = **126**.

**Example 78.14 (committees).** From 5 men and 4 women choose 3 men and 2 women: C(5,3)·C(4,2) = 10·6 = **60**. Choose 5 people with at least 2 women: total C(9,5) = 126, minus 0 women (1), minus exactly 1 woman C(4,1)C(5,4) = 20: **105**.

**Example 78.15.** 6 men and 4 women; a committee of 4 with at least one woman: C(10,4) − C(6,4) = 210 − 15 = **195**.

**Example 78.16 (geometry).** Handshakes among 12 people: C(12, 2) = **66**. Diagonals of an octagon: C(8,2) − 8 = **20**. Triangles from 10 points of which 4 are collinear: C(10,3) − C(4,3) = **116**.

**Example 78.17 (cards).** 5-card hands: C(52, 5) = **2 598 960**. All hearts: C(13, 5) = 1287.

## 78.8 Circular Permutations

Fix one object to remove the rotations: n distinct objects in a circle can be arranged in **(n − 1)!** ways. If clockwise and anticlockwise are the same (a necklace or garland), divide by 2: **(n − 1)!/2**.

![Circular arrangements](assets/ch078-circular.svg)

**Example 78.18.** Six people at a round table: 5! = **120**. If two particular people must sit together: 2 · 4! = **48**. Six distinct beads on a necklace: 5!/2 = **60**.

## 78.9 Pascal's Triangle and Lattice Paths

The entry in row n, position r (counting from 0) is C(n, r), and each entry is the sum of the two above it: C(n, r) = C(n − 1, r − 1) + C(n − 1, r).

![Pascal's triangle with C(n, r) entries](assets/ch078-pascal.svg)

**Why it works.** Choose r objects from n. Either a specific object X is chosen (C(n − 1, r − 1) ways) or not (C(n − 1, r) ways).

**Lattice paths.** A path from (0,0) to (4,3) using only moves Right and Up consists of 4 R's and 3 U's in some order, so there are C(7, 3) = **35** paths.

![Lattice path with C(7,3) = 35 routes](assets/ch078-lattice.svg)

**Example 78.19 (stars and bars).** The number of non-negative integer solutions of x + y + z = 10 is C(12, 2) = **66** (10 stars and 2 bars in 12 slots).

## Common Mistakes

1. Using permutations when order does not matter (or combinations when it does). Ask: does swapping two chosen items give a different outcome?
2. Forgetting to divide by p! for identical objects.
3. Treating "at least one" directly; use total − none instead.
4. Counting a circular arrangement as n! instead of (n − 1)!.
5. Allowing a leading zero in numbers.
6. Adding when you should multiply (stages) or multiplying when you should add (alternatives).

## Practice Sets

### Level A

1. A menu has 5 starters, 4 mains and 3 desserts. How many 3-course meals?
2. Evaluate 7!/(4! 3!).
3. Evaluate 12P2.
4. Evaluate 9C4.
5. In how many ways can the letters of WORD be arranged?
6. A plate has 2 letters followed by 3 digits, repetition allowed. How many plates?
7. How many 3-digit numbers can be formed from the digits 1–5 with no repetition?
8. If C(n, 2) = 45, find n.
9. In how many ways can 5 people sit around a circular table?
10. Fifteen people each shake hands once with everyone else. How many handshakes?

### Level B

11. How many even 4-digit numbers can be made from the digits 1–9 without repetition?
12. How many distinct arrangements are there of the letters of LETTER?
13. Find the rank of MATH when its letters are arranged in dictionary order.
14. From 5 boys and 4 girls choose a committee of 5 with exactly 3 boys.
15. From 5 boys and 4 girls choose a committee of 5 with at least 2 girls.
16. Eight people sit in a row. In how many ways are A and B not adjacent?
17. How many triangles can be drawn using 10 points, 4 of which are collinear?
18. How many diagonals does an octagon have?
19. How many arrangements are there of the letters of SUCCESS?
20. Find the sum of all the 3-digit numbers formed using 1, 2, 3 once each.

### Level C

21. In how many ways can the letters of EQUATION be arranged so that all vowels are together?
22. Prove that C(n, r) = C(n − 1, r) + C(n − 1, r − 1).
23. Find the number of non-negative integer solutions of x + y + z = 10.
24. How many 4-digit numbers greater than 5000 can be formed from the digits 0–9 without repetition?
25. In how many ways can 8 different beads be strung on a necklace?
26. Prove r · C(n, r) = n · C(n − 1, r − 1).
27. If nP4 = 20 · nP2, find n.
28. How many 5-card hands from a standard deck contain exactly 2 kings?
29. How many arrangements of BANANA have no two A's adjacent?
30. How many paths are there from (0,0) to (5,4) moving only right or up? How many of them pass through (2,2)?

## Chapter Summary

- Multiply across stages; add across exclusive alternatives.
- nPr = n!/(n − r)!; nCr = n!/(r!(n − r)!) = nPr/r!.
- Circular: (n − 1)!, or (n − 1)!/2 if reflections are the same.
- Identical objects: n!/(p!q!r!). With repetition: nʳ.
- Pascal: C(n, r) = C(n − 1, r − 1) + C(n − 1, r); lattice paths from (0,0) to (a,b): C(a + b, a).
- "At least" → complement.

## Answer Key

1. 5·4·3 = 60.
2. 5040/144 = 35.
3. 12·11 = 132.
4. 126.
5. 4! = 24.
6. 26² · 10³ = 676 000.
7. 5·4·3 = 60.
8. n(n − 1)/2 = 45 ⇒ n² − n − 90 = 0 ⇒ n = 10.
9. 4! = 24.
10. C(15, 2) = 105.
11. 4 · (8·7·6) = 1344.
12. 6!/(2!2!) = 180.
13. 14 (see Example 78.6).
14. C(5,3)·C(4,2) = 60.
15. 126 − 1 − 20 = 105.
16. 8! − 2·7! = 30 240.
17. C(10,3) − C(4,3) = 120 − 4 = 116.
18. C(8,2) − 8 = 20.
19. 7!/(3!2!) = 420.
20. Each digit appears in each place twice: 2(1+2+3)(111) = 1332.
21. 4! · 5! = 2880.
22. Fix one object X among n. Subsets of size r containing X: C(n − 1, r − 1); not containing X: C(n − 1, r). Add.
23. C(12, 2) = 66.
24. Leading digit 5–9 (5 choices) × 9·8·7 = 504 → 2520.
25. 7!/2 = 2520.
26. r·n!/(r!(n − r)!) = n!/((r − 1)!(n − r)!) = n·(n − 1)!/((r − 1)!((n − 1) − (r − 1))!) = n·C(n − 1, r − 1). (Or: choose a committee with a chair.)
27. n(n−1)(n−2)(n−3) = 20n(n−1) ⇒ (n−2)(n−3) = 20 ⇒ n² − 5n − 14 = 0 ⇒ n = 7.
28. C(4,2) · C(48,3) = 6 · 17 296 = 103 776.
29. 12 (Example 78.12).
30. C(9, 4) = 126. Through (2,2): C(4,2) · C(5,2) = 6 · 10 = 60.
