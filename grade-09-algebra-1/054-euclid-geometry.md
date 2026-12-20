# Chapter 54 — Introduction to Euclid's Geometry
*Grade 9*

## Learning Goals
By the end of this chapter you will be able to:
- Describe how geometry grew from measurement in Egypt and Babylon to the deductive system of Euclid's *Elements*.
- Distinguish undefined terms, definitions, axioms (common notions), postulates and theorems.
- State Euclid's seven axioms and five postulates and apply them.
- State equivalent versions of the fifth postulate (Playfair's axiom).
- Prove simple theorems directly from axioms and postulates.
- Explain what a mathematical proof is, and what makes a proof valid.

## Vocabulary
- **Point, line, plane** — basic **undefined terms** in modern geometry.
- **Definition** — a statement that explains the meaning of a term using earlier terms.
- **Axiom (common notion)** — a universal truth assumed without proof, used in all of mathematics.
- **Postulate** — an assumption specific to geometry.
- **Theorem** — a statement proved logically from axioms, postulates and earlier theorems.
- **Proof** — a chain of logical steps establishing a theorem.
- **Collinear / concurrent** — points on one line / lines through one point.
- **Parallel lines** — lines in a plane that never meet.
- **Equivalent versions** — different statements that can each be derived from the other.
- **Consistent system** — one in which no contradiction can be derived.

## 54.1 A Short History

The word *geometry* means "earth measurement." The Egyptians used it to re-mark field boundaries after the yearly flooding of the Nile; the **Egyptian rope-stretchers** used a 3-4-5 rope to get right angles. The Babylonians knew many formulas for areas and volumes. These were **recipes** found by experience.

The Greeks asked *why*. **Thales** (c. 600 BCE) is credited with proving that a circle is bisected by its diameter. **Pythagoras** and his school developed the idea of proof; around 300 BCE **Euclid** of Alexandria gathered and organized the geometry of his time into the thirteen books of the *Elements*. Starting from a small list of definitions, axioms and postulates, he deduced 465 propositions. For over two thousand years it was the model of exact reasoning.

![Timeline of geometry](assets/ch054-timeline.svg)

Other cultures contributed too: the Indian **Sulba-sutras** (c. 800–500 BCE) gave rules for altar construction, including a statement of the Pythagorean relation; **Aryabhata** and **Brahmagupta** developed geometry and trigonometry further. In the nineteenth century Gauss, Bolyai and Lobachevsky discovered that dropping Euclid's fifth postulate gives consistent **non-Euclidean geometries**, such as geometry on a sphere.

## 54.2 Euclid's Definitions

Euclid began with 23 definitions. Examples:
1. A **point** is that which has no part.
2. A **line** is breadthless length.
3. The ends of a line are points.
4. A **straight line** is a line which lies evenly with the points on itself.
5. A **surface** is that which has length and breadth only.
6. The edges of a surface are lines.
7. A **plane surface** is a surface which lies evenly with the straight lines on itself.

Some of these use terms (*part*, *breadth*, *evenly*) that are themselves undefined. Mathematicians today accept that not everything can be defined without circularity, so **point, line and plane are taken as undefined terms**, whose properties are described by the axioms. We think of a point as a dot with position but no size, a line as extending forever in both directions.

**Example 54.1.** Why can't we define everything?
To define a term we use other terms; to define those we need still others. Without some terms left undefined, we would go in circles or forever backwards. So we begin with a few undefined terms and build all else from them.

**Example 54.2.** Using only point, line and "lies on," define a **line segment** and a **ray**.
A segment AB is the part of a line between two points A and B (including them). A ray AB starts at A and extends through B without end.

## 54.3 Euclid's Axioms (Common Notions)

Euclid listed assumptions he believed were obviously true everywhere.

![Euclid's axioms](assets/ch054-axioms.svg)

1. Things which are equal to the same thing are equal to one another.
2. If equals are added to equals, the wholes are equal.
3. If equals are subtracted from equals, the remainders are equal.
4. Things which coincide with one another are equal to one another.
5. The whole is greater than the part.
6. Things which are double of the same things are equal to one another.
7. Things which are halves of the same things are equal to one another.

**Example 54.3.** In the figure, points A, B, C lie on a line with B between A and C. If AB = BC, show that AB = ½ AC.
AC = AB + BC (the segments AB and BC together coincide with AC). Since BC = AB, AC = AB + AB = 2AB. By axiom 7, halves of equal things are equal, so AB = ½AC. ∎

**Example 54.4.** If AB = PQ and PQ = XY, then AB = XY. (Axiom 1.)

**Example 54.5.** If AC = BD on a line with A, B, C, D in order, show AB = CD.
AC = AB + BC and BD = BC + CD. Since AC = BD, AB + BC = BC + CD. Subtract BC from both sides (axiom 3): AB = CD. ∎

**Example 54.6.** Which axiom shows that if x + 5 = 12 then x = 7?
Subtracting 5 from both (equal) sides: axiom 3.

**Example 54.7.** If ∠A = ∠B and ∠B = ∠C, what can you say about ∠A and ∠C? Equal (axiom 1).

## 54.4 Euclid's Five Postulates

Postulates are geometric assumptions. Euclid's five:

![Postulates 1–3](assets/ch054-postulates-123.svg)

**Postulate 1.** A straight line may be drawn from any one point to any other point.
**Postulate 2.** A terminated line can be produced indefinitely.
**Postulate 3.** A circle can be drawn with any centre and any radius.

![Postulates 4 and 5](assets/ch054-postulates-45.svg)

**Postulate 4.** All right angles are equal to one another.
**Postulate 5.** If a straight line falling on two straight lines makes the interior angles on the same side of it together less than two right angles, then the two straight lines, if produced indefinitely, meet on that side on which the sum of the angles is less than two right angles.

Postulate 1 does not say the line is *unique*; the uniqueness is stated and proved as a theorem (86.6).

**Example 54.8.** In the figure, a transversal makes interior angles of 80° and 95° on one side of two lines. Do the lines meet on that side?
80° + 95° = 175° < 180° (two right angles). By Postulate 5, the lines meet on that side.

**Example 54.9.** The interior angles are 100° and 80°. What does postulate 5 say?
They sum to exactly 180°, so postulate 5 does not force a meeting; in fact the lines are parallel (this is proved from Postulate 5 in later work on parallel lines).

**Example 54.10.** Which postulate guarantees that a compass can draw a circle through a point P with centre O? Postulate 3 (centre O, radius OP).

## 54.5 Equivalent Versions of the Fifth Postulate

Postulate 5 is much longer and less obvious than the other four. For two thousand years geometers tried to *prove* it from the first four; they failed, and in the 1800s it was shown that it is independent of them.

**Playfair's axiom (equivalent version).** For every line ℓ and every point P not on ℓ, there is **exactly one** line through P parallel to ℓ.

![Playfair's axiom](assets/ch054-playfair.svg)

**Another equivalent version.** Two distinct intersecting lines cannot both be parallel to the same line.
*Why equivalent?* If two lines m and n through P were both parallel to ℓ, there would be two parallels to ℓ through P, contradicting Playfair. Conversely, the statement forbids this.

**Example 54.11.** Explain why "two lines parallel to a third line are parallel to each other" is consistent with Playfair's axiom.
If m ∥ ℓ and n ∥ ℓ, and m and n met at a point P, there would be two distinct lines through P parallel to ℓ, which Playfair forbids. So m and n do not meet: m ∥ n.

**Example 54.12 (non-Euclidean preview).** On a sphere, "lines" are great circles. Any two great circles meet, so there are *no* parallel lines; Playfair fails and the sphere is not Euclidean.

## 54.6 Theorems and Proof

A **theorem** is a statement proved from axioms, postulates, definitions and earlier theorems. A proof has: *given* (hypothesis), *to prove* (conclusion), and a chain of justified steps.

**Theorem 54.1.** Two distinct lines cannot have more than one point in common.

![Two lines meeting at one point](assets/ch054-two-lines.svg)

*Proof.* Suppose lines ℓ and m were distinct and met at two points P and Q. Then both pass through P and Q — two different lines through the same two points. But the axiom (Euclid's postulate 1, with its implied uniqueness: "through two distinct points there is exactly one line") says there is only one line through two points. Contradiction. So ℓ and m have at most one common point. ∎

**Theorem 54.2 (Euclid's first proposition).** An equilateral triangle can be constructed on any given segment AB.

![Equilateral triangle construction](assets/ch054-equilateral.svg)

*Construction and proof.*
1. With centre A and radius AB draw a circle (Postulate 3).
2. With centre B and radius BA draw another circle (Postulate 3). The circles meet at a point C.
3. Draw AC and BC (Postulate 1).
4. AC = AB (radii of the first circle); BC = AB (radii of the second).
5. So AC = BC (Axiom 1: things equal to the same thing are equal).
Therefore AB = BC = CA. ∎

**Theorem 54.3.** A segment has exactly one midpoint.
*Proof.* Suppose M and N were both midpoints of AB. Then AM = ½AB and AN = ½AB, so AM = AN (axiom 7). Both M and N lie on the segment AB at the same distance from A, so they are the same point. ∎

**Theorem 54.4.** If a point C lies between A and B, then AC + CB = AB (the whole equals the sum of its parts).
Also AC < AB (axiom 5: the whole is greater than the part).

### What makes a good proof?
1. State exactly what is given and what is to be proved.
2. Use only definitions, axioms, postulates and previous theorems.
3. Each step must be justified; no step may *assume* what is being proved.
4. The conclusion must follow necessarily from the steps.

Two common proof styles: **direct proof** (start from the given, deduce the conclusion) and **proof by contradiction** (assume the conclusion false and derive a contradiction, as in Theorem 54.1).

**Example 54.13.** Prove: if A, B, C, D are in order on a line and AB = CD, then AC = BD. Add BC to both sides (axiom 2): AB + BC = CD + BC, that is AC = BD. ∎

**Example 54.14.** Is "Every line segment has exactly one midpoint" an axiom or a theorem? A theorem (it can be proved, as above).

**Example 54.15.** Is "All right angles are equal" an axiom or postulate? Euclid's Postulate 4 (in many modern treatments it is proved from other axioms about angle measure).

## 54.7 Axioms vs Postulates vs Theorems — Summary Table

| Type | Meaning | Example |
|---|---|---|
| Undefined term | Accepted without definition | point, line, plane |
| Definition | Meaning of a term | A segment is part of a line between two points |
| Axiom | Universal truth, assumed | Things equal to the same thing are equal |
| Postulate | Geometric assumption, assumed | A circle can be drawn with any centre and radius |
| Theorem | Proved statement | Two lines meet in at most one point |

## Common Mistakes
1. Treating a postulate as a theorem to be proved, or a theorem as an assumption (circular reasoning).
2. Saying "Euclid proved the fifth postulate." It was assumed, and later shown independent.
3. Thinking a diagram proves a statement. Diagrams suggest; proofs justify.
4. Defining by using the term being defined (a *line* is "a straight line").
5. Using the converse of a statement without proof.
6. Assuming the unique-line property is part of Postulate 1's wording.
7. Thinking Euclid's geometry is the only possible geometry.
8. Applying axiom 3 (subtract equals) when the quantities are not equal.

## Practice Sets

### Level A — Core Skills
1. True or false: (a) Only one line can pass through a given point. (b) Through two distinct points there is exactly one line. (c) A terminated line can be produced indefinitely. (d) All right angles are equal. (e) If a straight line falls on two lines and makes interior angles on one side summing to less than 180°, the lines meet on that side.
2. Name Euclid's five postulates in your own words.
3. Which of Euclid's axioms justifies each? (a) If a = b and b = c then a = c. (b) If a = b then a + 3 = b + 3. (c) If a = b then a − 2 = b − 2. (d) The area of a whole field is more than the area of a part of it.
4. If AB = PQ and CD = PQ, what can be said about AB and CD, and why?
5. Why do we take point, line and plane as undefined?
6. Interior angles on one side of a transversal measure 70° and 100°. Will the lines meet on that side?
7. Give Playfair's axiom and say how it relates to Postulate 5.
8. What is the difference between an axiom and a postulate?
9. Name three ancient civilizations that contributed to geometry and one contribution of each.
10. Define: parallel lines, collinear points, ray.

### Level B — Build Fluency
11. A, B, C are points on a line with C between A and B and C the midpoint of AB. Prove AC = ½AB.
12. Points A, B, C, D lie on a line in that order with AB = CD. Prove AC = BD.
13. If a point C lies between A and B with AC = BC, prove C is the midpoint of AB. Explain why it is unique.
14. Prove that every line segment has one and only one midpoint.
15. If P is a point on segment AB with AP = ¼AB, express PB in terms of AB.
16. In the figure for the equilateral triangle construction, explain which postulate each construction step uses.
17. Suppose ∠1 = ∠2 and ∠3 = ∠4. Show ∠1 + ∠3 = ∠2 + ∠4 and name the axiom.
18. Euclid's postulate 1 says a line can be drawn between two points. Why is Theorem 54.1 needed in addition?
19. Show using Playfair's axiom that if line m is parallel to ℓ and n is parallel to ℓ, then m and n are parallel or the same line.
20. Explain: "Euclid's fifth postulate cannot be disproved but also cannot be proved from the first four."

### Level C — Challenge
21. Prove: if AB = CD (A, B, C, D collinear in order) then AC = BD, and the converse.
22. Show that an equilateral triangle can be constructed on either side of AB, and that both are congruent. Which axiom justifies the congruence reasoning? Discuss.
23. Explain why on a sphere Euclid's fifth postulate fails and which of the first four also need adjusting.
24. Write a proof by contradiction that two distinct lines in a plane that are both parallel to a third line cannot meet.
25. Discuss why a diagram alone cannot prove a theorem, giving an example in which a plausible-looking diagram misleads.
26. Look up the Sulba-sutras and write a short paragraph on their rule for constructing a square altar.

## Chapter Summary
- Geometry began as practical measurement; Euclid organized it as a deductive system in the *Elements* (c. 300 BCE).
- Point, line and plane are undefined terms; other terms are defined from them.
- Axioms (common notions) are general truths; postulates are geometric assumptions; theorems are proved.
- Euclid's five postulates, with the fifth equivalent to Playfair's axiom: through a point not on a line there is exactly one parallel.
- Proofs need given, to-prove and justified steps; common types are direct and contradiction.
- Two distinct lines meet in at most one point; a segment has a unique midpoint; an equilateral triangle can be constructed on any segment.
- Dropping the fifth postulate yields non-Euclidean geometries.

## Answer Key
1. (a) F (infinitely many lines pass through a point). (b) T. (c) T. (d) T. (e) T.
2. (1) Draw a line between any two points; (2) extend a segment indefinitely; (3) draw a circle with any centre and radius; (4) all right angles are equal; (5) if interior angles on one side sum to less than 180°, the lines meet on that side.
3. (a) Axiom 1. (b) Axiom 2. (c) Axiom 3. (d) Axiom 5 (whole > part).
4. AB = CD, by axiom 1 (both equal PQ).
5. Defining each term needs other terms, leading to circularity; a few terms must be accepted.
6. 70° + 100° = 170° < 180°: yes, they meet on that side.
7. Playfair: through a point not on a line there is exactly one line parallel to it. It is logically equivalent to Postulate 5 (given the other postulates).
8. Axioms are general truths used throughout mathematics; postulates are assumptions specific to geometry.
9. Egypt: re-surveying fields / 3-4-5 rope; Babylon: area and volume rules; Greece: deductive proof (Thales, Euclid); India: Sulba-sutras altar constructions.
10. Parallel lines: coplanar lines that never meet. Collinear points: points on one line. Ray: part of a line starting at a point and extending in one direction forever.
11. C is the midpoint, so AC = CB. AC + CB = AB, so AC + AC = AB, 2AC = AB, and AC = ½AB (axiom 7).
12. AB = CD; add BC to both sides (axiom 2): AB + BC = CD + BC, i.e. AC = BD.
13. AC = BC and AC + BC = AB give 2AC = AB, so AC = ½AB: C is a midpoint. Uniqueness: Theorem 54.3.
14. Theorem 54.3 (existence by constructing the equilateral triangles and joining their apexes, or by measuring; uniqueness by axiom 7).
15. PB = AB − AP = AB − ¼AB = ¾AB.
16. Draw circle about A with radius AB: Postulate 3; circle about B: Postulate 3; draw AC and BC: Postulate 1; AC = AB and BC = AB as radii (definition of circle); AC = BC: axiom 1.
17. Equals added to equals are equal: axiom 2.
18. Postulate 1 gives existence of a line through two points, but not that it is the only one; Theorem 54.1 gives that two distinct lines share at most one point.
19. If m and n met at a point P, two distinct lines through P would be parallel to ℓ, contradicting Playfair. So they do not meet, or they are the same line.
20. For centuries people tried to prove it from postulates 1–4 and failed; in the nineteenth century consistent geometries were built in which postulates 1–4 hold but 5 fails, showing it is independent.
21. Forward: add BC to both sides. Converse: AC = BD means AB + BC = BC + CD; subtract BC (axiom 3) to get AB = CD.
22. Circles about A and B meet at two points, one on each side of AB (C and C′). The triangles ABC and ABC′ are congruent because all sides equal AB (equal sides in both: SSS), or by symmetry about AB.
23. On a sphere any two great circles ("lines") meet, so there is no parallel. Postulate 2 (a line can be extended indefinitely) also changes: great circles are finite in length, though unbounded; and two points at opposite ends do not determine a unique line.
24. Suppose m and n are distinct lines, both parallel to ℓ, and they meet at P. Then two lines through P are parallel to ℓ, contradicting Playfair's axiom. So they cannot meet.
25. Diagrams show particular cases and can mislead; for instance, a drawing may make two lines look parallel or an angle look right while the given facts do not say so. A proof uses only stated facts.
26. Open-ended: the Sulba-sutras describe constructing a square using a stretched cord and pegs (and give the rule for the diagonal as the side times √2, approximated as 1 + 1/3 + 1/(3·4) − 1/(3·4·34)).
