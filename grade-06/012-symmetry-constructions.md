# Chapter 12 — Symmetry and Practical Geometry
*Grade 6*

## Learning Goals
By the end of this chapter you will be able to:
- Recognize **line (reflection) symmetry**, find every line of symmetry of a shape, and complete a figure so that it is symmetric.
- Draw the **reflection** (mirror image) of a figure and of points on a coordinate grid, and state its key properties.
- Describe **rotational symmetry**: center, angle and order of rotation.
- Use a compass, straightedge (ruler) and protractor accurately; draw **circles** and name their parts.
- Construct a line segment of a given length and **copy** a given segment.
- Construct a **perpendicular** to a line at a point on it and from a point outside it.
- Construct the **perpendicular bisector** of a segment and explain why it works.
- Draw an angle of a given measure, **copy** an angle, and **bisect** an angle.
- Construct the special angles **60°, 120°, 90°, 30°, 45°** (and combinations such as 15°, 75°, 105°, 135°, 150°) using only a compass and straightedge.

## Vocabulary
**line of symmetry (axis)**, **mirror line**, **reflection**, **image**, **lateral inversion**, **rotational symmetry**, **center of rotation**, **angle of rotation**, **order of rotation**, **compass**, **straightedge**, **arc**, **radius**, **diameter**, **chord**, **perpendicular**, **perpendicular bisector**, **bisect**, **angle bisector**, **construct**, **congruent**.

---

## 12.1 Line Symmetry

A figure has **line symmetry** when you can draw a line through it so that the two halves are exact mirror images. Fold the figure along the line and the halves **coincide** (fit exactly on top of each other). The fold line is the **line of symmetry** (also called *axis of symmetry*, or *mirror line*).

Think of a butterfly: its left wing is the mirror image of its right wing. A person's face is *nearly* symmetric. A kite on a string, a leaf, a tennis racket, the letter A and a heart shape all have a line of symmetry.

**Test for a line of symmetry (paper folding).** Cut out the shape. Fold it along the candidate line. If every edge of one half lands exactly on an edge of the other half, the line is a line of symmetry. A line that merely *cuts the shape into two equal areas* is not automatically a line of symmetry: the diagonal of a non-square rectangle cuts it into two congruent triangles, but folding along it does not make the halves match.

### How many lines of symmetry?
A shape can have no line of symmetry, exactly one, several, or infinitely many.

![Lines of symmetry of some shapes](assets/ch012-symmetry-shapes.svg)

| Figure | Lines of symmetry |
|---|---|
| Scalene triangle | 0 |
| Isosceles triangle (not equilateral) | 1 |
| Equilateral triangle | 3 |
| Parallelogram (not a rectangle or rhombus) | 0 |
| Kite | 1 |
| Isosceles trapezoid | 1 |
| Rectangle (not a square) | 2 |
| Rhombus (not a square) | 2 |
| Square | 4 |
| Regular pentagon | 5 |
| Regular hexagon | 6 |
| Regular n-gon | n |
| Circle | infinitely many (every diameter) |

For a **regular polygon** with n sides, the lines of symmetry join each vertex to the midpoint of the opposite side (or to the opposite vertex when n is even), giving n lines through the center.

**Example 12.1.** How many lines of symmetry does a rectangle 8 cm × 5 cm have?
The vertical line through the midpoints of the two 8 cm sides and the horizontal line through the midpoints of the two 5 cm sides both work: **2 lines**. The diagonals do *not* work: folding along a diagonal leaves the corners sticking out. (For a square the diagonals *do* work, which is why a square has 4.)

**Example 12.2.** A shape is symmetric about a vertical mirror line. Half of it is drawn: the left side of the letter "M". Complete it.
Reflect each point of the left half across the line. Corresponding points are the same distance from the line on opposite sides. Join the images to finish the letter.

### Symmetry in letters
![Letters and mirror lines](assets/ch012-letters.svg)

Among the capital letters (in a plain, sans-serif font):
- **Vertical line only:** A, M, T, U, V, W, Y
- **Horizontal line only:** B, C, D, E, K
- **Both (two lines):** H, I, O, X
- **No line:** F, G, J, L, N, P, Q, R, S, Z

Words can be symmetric too. With a mirror placed *below* the word, BOX, DECK and CODE look unchanged, because every letter has a horizontal line of symmetry. With a mirror held at the *side*, MOM and WOW look unchanged, because every letter has a vertical line of symmetry and the word reads the same backwards. In an ordinary mirror, the left-right reversal of writing is called **lateral inversion**.

**Common Mistake:** Counting every line that divides a shape into two *equal-looking* pieces. Always check by folding (or by testing that each point has a mirror partner).

---

## 12.2 Reflection and the Mirror Image

When you stand in front of a mirror, you see a **reflection**. The reflection of a figure in a mirror line has these properties:

1. Each point and its **image** are the **same distance** from the mirror line.
2. The segment joining a point to its image is **perpendicular** to the mirror line.
3. The image is **congruent** to the original: same lengths, same angles, same area. Only the orientation is reversed (left becomes right), which is why text in a mirror looks backward.

![Reflection of a quadrilateral](assets/ch012-reflection.svg)

If a shape is its own mirror image in some line, that line is its line of symmetry.

### Reflecting on a grid
To reflect a point across a line on a grid: count the squares from the point to the line (measured at right angles to the line), then go the same number of squares past the line.

**Example 12.3.** Reflect the point A(3, 2) across the **y-axis**.
A is 3 units to the right of the y-axis, so the image A′ is 3 units to the left, at the same height: **A′(−3, 2)**.
Rule: reflection in the y-axis sends (x, y) → (−x, y). Reflection in the x-axis sends (x, y) → (x, −y). (This is the coordinate-plane reflection; the transformation viewpoint is developed fully in Grade 8.)

**Example 12.4.** Reflect △ABC with A(1, 1), B(4, 1), C(3, 4) across the y-axis.
A′(−1, 1), B′(−4, 1), C′(−3, 4). Check that the lengths are unchanged: AB = 3 and A′B′ = 3. Both triangles have base 3 and height 3 so each has area ½ × 3 × 3 = 4.5.

**Example 12.5 (reflection across a slanted or horizontal line on paper).** Reflect point P in line l:
1. Draw the perpendicular from P to l (Section 12.6). Call its foot M.
2. Extend it beyond l by a length equal to PM, ending at P′.
Then l is the perpendicular bisector of PP′. To reflect a polygon, reflect each vertex and join the images in the same order.

---

## 12.3 Rotational Symmetry

A figure has **rotational symmetry** if it looks exactly the same after being turned (rotated) about a fixed point by some angle smaller than a full turn (360°).

- The fixed point is the **center of rotation**.
- The smallest angle that brings the figure onto itself is the **angle of rotation**.
- The number of times the figure matches itself during one full turn (360°) is its **order of rotational symmetry**.

**Angle of rotation = 360° ÷ order.**

![Rotational symmetry examples](assets/ch012-rotational.svg)

| Figure | Order | Smallest angle |
|---|---|---|
| Equilateral triangle | 3 | 120° |
| Square | 4 | 90° |
| Rectangle, rhombus, parallelogram | 2 | 180° |
| Regular pentagon | 5 | 72° |
| Regular hexagon | 6 | 60° |
| Regular octagon | 8 | 45° |
| Circle | every angle | any |
| Scalene triangle, kite, isosceles triangle | 1 (none) | 360° only |

Every shape matches itself after a full 360° turn, so "order 1" means no real rotational symmetry.

**Example 12.6.** A pinwheel has 3 identical blades. Order = 3, so each blade moves to the next position after a 360° ÷ 3 = **120°** turn.

**Example 12.7.** A figure has an angle of rotation 45°. Order = 360° ÷ 45° = **8**. It matches itself at 45°, 90°, 135°, 180°, 225°, 270°, 315° and 360°.

**Example 12.8 (a quarter-turn).** After rotating a square about its center by 90° it fills the same outline, so its order is 4. A **half-turn** (180°) works for any figure of even order.

**Letters with rotational symmetry (180°, order 2):** H, I, N, O, S, X, Z. For example, S rotated by 180° looks like S, though S has no line of symmetry.

### Both kinds together
Some shapes have line symmetry only (isosceles triangle), rotational symmetry only (parallelogram, S, the recycling arrows ♲), both (square, rectangle, equilateral triangle) or neither (scalene triangle).

For a regular n-gon (n ≥ 3), the order of rotational symmetry and the number of lines of symmetry are both n.

**Why two perpendicular mirror lines give a half-turn.** Reflect a point in one line, then in the perpendicular line: this moves it to the point opposite through the intersection, a rotation by 180°. That is why every shape with two perpendicular lines of symmetry (rectangle, rhombus) also has order-2 rotational symmetry.

**Common Mistake:** Thinking a parallelogram has line symmetry because it looks balanced. It has **rotational** symmetry (order 2) but no line of symmetry.

---

## 12.4 Practical Geometry: Tools and Rules

**Practical geometry** (or **constructions**) is the art of drawing shapes accurately. The classical rules are:

- A **straightedge** (ruler used without its markings) draws straight lines through two points.
- A **compass** draws circles and arcs, and can transfer a distance from one place to another.
- A **protractor** measures and draws angles in degrees (used when an angle measure is given).

Keep a sharp pencil, press lightly, and **never erase the construction arcs**; they are the proof of your method.

### The compass and the circle
Fix the metal point on the center O, open the compass to the radius, and turn the pencil arm. Every point of the circle is the same distance from O.

![Parts of a circle](assets/ch012-circle-parts.svg)

**Example 12.9 (draw a circle).** Draw a circle of radius 3.4 cm.
1. Mark point O.
2. Open the compass until the pencil tip is 3.4 cm from the point (measure against the ruler).
3. Put the point on O and rotate the compass through a full turn.
The diameter is 2 × 3.4 = **6.8 cm**.

**Example 12.10 (given the diameter).** Draw a circle of diameter 9 cm: the radius is 9 ÷ 2 = **4.5 cm**. Then proceed as above.

**Example 12.11 (concentric circles).** Circles with the same center and different radii are **concentric**, like a dartboard or ripples in a pond. Draw circles of radii 2 cm, 3 cm and 4 cm about the same O. The gap between consecutive circles (the "ring" width) is 1 cm.

**Example 12.12 (a circle through a given point).** Draw a circle with center O that passes through a point P that is 5 cm from O. The radius must be OP = 5 cm.

---

## 12.5 Constructing and Copying Line Segments

**Drawing a segment of a given length.** Draw segment AB of length 7.3 cm: use the ruler to mark A at 0 and B at 7.3 cm, and join them.

**Copying a segment with a compass.**

![Copying a line segment](assets/ch012-copy-segment.svg)

Given segment AB:
1. Draw a line l and mark a point C on it.
2. Place the compass point on A and open the pencil to B so the radius is AB.
3. Without changing the opening, place the point on C and draw an arc crossing l at D.
**Then CD = AB.** (Every point on the arc is AB away from C.)

This is the key advantage of the compass: it transfers a length without a ruler.

**Example 12.13 (sum and difference of segments).** Given AB = 4 cm and PQ = 2.5 cm.
- **Sum.** Draw a line, mark X, copy AB to get XY = 4 cm, then from Y copy PQ in the same direction to get YZ = 2.5 cm. Then XZ = AB + PQ = **6.5 cm**.
- **Difference.** From X copy AB to get XY = 4 cm, then copy PQ from X in the same direction to get XW = 2.5 cm. Then WY = AB − PQ = **1.5 cm**.

**Example 12.14 (comparing without measuring).** To see which of two segments is longer, copy both onto the same line starting at the same point. The one that reaches farther is longer.

---

## 12.6 Constructing Perpendiculars

Two lines are **perpendicular** if they meet at a right angle (90°). Perpendiculars are the foundation of nearly every other construction.

### (a) A perpendicular to a line at a point on it
Given line l and point P on l.

![Perpendicular to a line at a point on it](assets/ch012-perp-at-point.svg)

1. With the compass point at P, draw an arc (any radius) that cuts l at two points X and Y, one on each side of P. Now PX = PY.
2. Open the compass to a larger radius (more than PX). Put the point on X and draw an arc above l. With the same radius put the point on Y and draw an arc crossing the first one at Q.
3. Join P and Q. **Then PQ ⟂ l.**

**Why it works.** QX = QY (same radius) and PX = PY (same radius), and QP is shared. So △QPX ≅ △QPY (SSS). Therefore ∠QPX = ∠QPY. These two angles are equal and add up to 180° (they form a straight line), so each is 90°.

### (b) The perpendicular bisector of a segment
To **bisect** means to cut into two equal parts. The **perpendicular bisector** of AB is the line that passes through the midpoint M of AB at a right angle.

![Perpendicular bisector of AB](assets/ch012-perp-bisector.svg)

1. Draw AB (for example, 6 cm).
2. With the compass point at A and a radius **more than half of AB**, draw an arc on each side of AB.
3. With the same radius and the point at B, draw arcs crossing the first two at P (above) and Q (below).
4. Join P and Q. The line PQ meets AB at M. **Then AM = MB and PQ ⟂ AB.**

**Why it works.** AP = BP and AQ = BQ (all arcs have the same radius), and PQ is shared. So △APQ ≅ △BPQ (SSS), giving ∠APM = ∠BPM. Then △APM ≅ △BPM (SAS), so AM = MB and ∠AMP = ∠BMP. Since those angles add to 180°, each is 90°.

**Key property.** *Every point on the perpendicular bisector is the same distance from A and from B.* Conversely, every point equally far from A and B lies on it. So the perpendicular bisector is the set of points **equidistant** from the two endpoints.

**Why the radius must exceed ½AB.** If the radius is exactly ½AB, the arcs from A and B touch only at the midpoint M (one point of intersection, not two, so you cannot draw the line). If it is smaller, the arcs do not meet at all.

**Example 12.15.** Locate the midpoint of AB = 7 cm without a ruler and find the length of each half. The perpendicular bisector meets AB at M with AM = MB = 7 ÷ 2 = **3.5 cm**.

**Example 12.16 (equidistant meeting point).** Two villages A and B are 10 km apart on a straight road. A well must be exactly 13 km from each village. Where could it be?
It lies on the perpendicular bisector of AB. Let M be the midpoint of AB: AM = 5. The well W satisfies AW = 13, so MW = √(13² − 5²) = √(169 − 25) = √144 = **12 km** from the road, on either side. (This uses the Pythagorean Theorem, which you will meet again in Grade 8.)

### (c) A perpendicular from a point outside a line

![Perpendicular from an outside point](assets/ch012-perp-from-point.svg)

Given line l and point P not on l.
1. With P as center and a radius big enough to cross l, draw an arc cutting l at X and Y.
2. With X as center and a radius more than ½XY, draw an arc on the side of l *away from P*. With the same radius at Y, draw another arc crossing it at Q.
3. Join P and Q. It meets l at M. **Then PM ⟂ l.**

**Why it works.** PX = PY and QX = QY, so P and Q are both on the perpendicular bisector of XY. The line PQ *is* that perpendicular bisector. The length PM is the shortest distance from P to l.

**Using a set square.** The two shorter edges of a set square meet at 90°. Place one edge along l and slide the set square (against the ruler) until the other edge passes through P. This is a quick drawing method, but the compass construction is a proof.

---

## 12.7 Angles: Drawing, Copying and Bisecting

### Drawing an angle of a given measure (with a protractor)
To draw ∠ABC = 70°:
1. Draw a ray BC.
2. Place the protractor center on B and the baseline along BC.
3. Starting from 0° on the scale that begins at ray BC, mark a dot at 70°.
4. Draw a ray from B through the dot; label A.

**Check** by reading the protractor from the other arm; the reading must match. Using the wrong scale (starting from 180° instead of 0°) is the most common error: a 70° angle drawn on the wrong scale shows as 110°.

### Copying an angle with a compass
Given ∠BAC, copy it with vertex D onto ray DE.

![Copying an angle](assets/ch012-copy-angle.svg)

1. With A as center, draw an arc (any radius r) crossing the two arms at P and Q.
2. Draw ray DE. With D as center and the *same radius r*, draw an arc crossing DE at R.
3. Set the compass to the distance PQ. With R as center, draw an arc crossing the first arc at S.
4. Draw ray DS. **Then ∠EDS = ∠BAC.**

**Why it works.** The triangles APQ and DRS have AP = DR = r, AQ = DS = r and PQ = RS. So △APQ ≅ △DRS (SSS) and the angles at A and D are equal (corresponding parts of congruent triangles).

### Bisecting an angle
The **bisector** of an angle is the ray that divides it into two equal angles.

![Bisecting an angle](assets/ch012-angle-bisector.svg)

Given ∠BAC.
1. With A as center, draw an arc (any radius) crossing the arms at P and Q.
2. With P and then Q as centers and the **same radius** (more than ½PQ), draw two arcs that cross inside the angle at R.
3. Draw ray AR. **Then ∠PAR = ∠RAQ = ½∠BAC.**

**Why it works.** AP = AQ (same arc), PR = QR (same radius) and AR is shared. So △APR ≅ △AQR (SSS), hence ∠PAR = ∠QAR.

**Example 12.17.** Draw an angle of 70° and bisect it. Check with the protractor: each half should be 35°.

**Example 12.18 (bisecting repeatedly).** Bisect a 100° angle twice. After the first bisection: 50°; after the second: **25°**. Bisecting n times gives 100° ÷ 2ⁿ.

---

## 12.8 Constructing Special Angles with Compass and Straightedge

You can build several exact angles **without a protractor**. The key idea is that an **equilateral triangle** has three 60° angles, and a compass can make three equal sides by keeping one radius fixed.

### 60° and 120°

![Constructing 60° and 120°](assets/ch012-angle-60-120.svg)

1. Draw a ray AB.
2. With A as center and any radius r, draw an arc crossing AB at B (and continuing above).
3. With B as center and the **same radius r**, draw an arc crossing the first arc at C.
4. Draw ray AC. **∠BAC = 60°**, because AB = AC = BC = r, so △ABC is equilateral.
5. For 120°: with C as center and the same radius, draw an arc crossing the first arc at D. Ray AD makes **∠BAD = 120°** (two 60° angles side by side).

### 90°, 45° and 30°

![Constructing 90°, 45° and 30°](assets/ch012-angle-90-45-30.svg)

- **90°.** Build 60° (∠BAC) and 120° (∠BAD) on the same ray as above. Bisect the angle between rays AC and AD (which measures 120° − 60° = 60°); the bisector makes 60° + 30° = **90°** with AB. (Equivalently: perpendicular at a point, Section 12.6a.)
- **45°.** Bisect a 90° angle: 90° ÷ 2 = **45°**.
- **30°.** Bisect a 60° angle: 60° ÷ 2 = **30°**.

### More angles by combining and bisecting

| Angle | How to build it |
|---|---|
| 15° | Bisect 30° |
| 75° | 60° + 15° (or bisect 150°) |
| 105° | 90° + 15° |
| 135° | 90° + 45° (or 180° − 45°) |
| 150° | 120° + 30° (or 180° − 30°) |
| 22½° | Bisect 45° |
| 67½° | 45° + 22½° |

**Example 12.19.** Construct 75°.
Build 60° (ray AC) and 90° (ray AE) on the same base ray AB. The angle between AC and AE is 90° − 60° = 30°. Bisect it: each half is 15°. The bisector makes 60° + 15° = **75°** with AB.

**Example 12.20.** Which angles can be constructed using only 60° and repeated bisecting/adding/subtracting? Any whole multiple of 15° from 15° to 345°, and also 7½°, 22½°, and so on. An angle such as 20° or 40° cannot be built with compass and straightedge alone (a classical fact proved in advanced algebra).

### Using constructions to build shapes
**Regular hexagon in a circle.** Draw a circle of radius 3 cm. Starting at any point on it, step the compass (opened to 3 cm) around the circle: it lands on six equally spaced points. Joining them gives a regular hexagon with side 3 cm and perimeter 18 cm. (The center and two neighboring points form an equilateral triangle.)

**Square of side 4 cm.**
1. Draw AB = 4 cm.
2. At A construct a perpendicular to AB (Section 12.6a).
3. On the perpendicular, copy 4 cm from A to get D.
4. With B as center and radius 4 cm draw an arc; with D as center and radius 4 cm draw an arc. They cross at C.
5. Join DC and BC. All four sides are 4 cm and all angles 90°: ABCD is a square.

**Triangle with three given sides** (SSS construction). Construct △ABC with AB = 5 cm, BC = 6 cm, CA = 4 cm. Draw AB = 5 cm; arc of radius 4 cm from A; arc of radius 6 cm from B; the arcs meet at C. Check: the sides must satisfy the triangle inequality (4 + 5 > 6 ✓). The angle at A, opposite the longest side, measures about 82.8° — verify with a protractor.

---

## Common Mistakes
1. Counting the diagonals of a rectangle (or rhombus-like shapes) as lines of symmetry when the folded halves do not match.
2. Saying a parallelogram has line symmetry. (It has rotational symmetry of order 2 only.)
3. Changing the compass opening between steps that require "the same radius" (copying a segment/angle, bisecting).
4. Using a radius **too small** for the bisector arcs, so they do not cross.
5. Erasing the arcs. They are your evidence; keep them faint but visible.
6. Reading the wrong protractor scale (inner vs outer), producing 110° instead of 70°.
7. Treating rotation order and angle as the same thing: order is a count; angle is 360° ÷ order.
8. Drawing the "perpendicular" by eye instead of constructing it.

---

## Practice Sets

### Level A — Skills
1. Give the number of lines of symmetry: (a) square (b) rectangle (not a square) (c) rhombus (not a square) (d) regular hexagon (e) isosceles triangle (not equilateral) (f) parallelogram (not a rectangle or rhombus) (g) kite (h) circle.
2. Which of the letters A, B, F, H, S, Z has (a) a vertical line of symmetry (b) a horizontal line of symmetry (c) rotational symmetry?
3. Reflect each point in the **y-axis**, then in the **x-axis**: (3, 2), (−4, 5), (0, −1).
4. Find the order and the smallest angle of rotation: (a) equilateral triangle (b) square (c) regular hexagon (d) regular octagon (e) rectangle (not a square).
5. Which has rotational symmetry but **no** line of symmetry: a parallelogram, a rectangle, an isosceles trapezoid, the letter S?
6. Draw a circle of radius 3.4 cm and state its diameter. Then draw a circle of diameter 9 cm and state its radius.
7. Draw a segment of length 7.3 cm, then copy it with a compass onto another line and check with a ruler.
8. With a protractor draw angles of 35°, 110° and 148°.
9. Using only a compass and straightedge, construct (a) 60° (b) 120° (c) 90°.
10. Draw an 80° angle and bisect it. Verify with a protractor.

### Level B — Applications
11. Draw a segment AB = 8.6 cm and construct its perpendicular bisector. Measure AM, MB and the angle at M.
12. Draw ∠ABC = 100°, bisect it, then bisect one of the halves again. Name the three angle sizes you can read off.
13. Construct 15°, 75°, 105°, 135° and 150° using only the compass and straightedge. Describe the steps for each.
14. Draw a 57° angle with a protractor and copy it using a compass only. Measure the copy.
15. Draw a line l and a point P that is 3 cm from l. Construct the perpendicular from P to l and measure its length.
16. Draw AB = 6 cm. Find the point(s) that are equally far from A and B and also exactly 4 cm from A. How far is each from the midpoint of AB?
17. Reflect △ABC with A(1, 1), B(4, 1), C(3, 4) in the y-axis, and in the x-axis. Give the image coordinates and show the side lengths are preserved.
18. A wheel has 12 identical spokes. State the order and smallest angle of rotational symmetry, and name an angle you can construct that equals this angle.
19. Draw a circle of radius 3 cm and a chord 4 cm long. Construct the perpendicular bisector of the chord. Where does it pass? Find the distance from the center to the chord.
20. Construct a regular hexagon inscribed in a circle of radius 3 cm. Give its perimeter.

### Level C — Challenge and HOTS
21. **Prove** (using congruent triangles) that the perpendicular bisector construction really gives AM = MB and PQ ⟂ AB.
22. **Prove** that the angle bisector construction gives two equal angles.
23. **Show that** the compass construction of 60° gives exactly 60°.
24. Explain why the compass radius must be larger than half of AB in the perpendicular bisector construction. What happens if it is exactly half? If it is smaller?
25. A figure has two perpendicular lines of symmetry. Explain why it must also have rotational symmetry of order at least 2.
26. Construct a square of side 4 cm using only a compass and straightedge. Prove that the quadrilateral you drew is a square.
27. Construct 22½° and 67½°. Explain how.
28. Construct △ABC with AB = 5 cm, BC = 6 cm, CA = 4 cm. Which angle is the largest? Estimate it, then measure.
29. Two towns A and B are 10 km apart on a straight road. A school S is to be built 13 km from each. Find the distance from S to the road, and explain which construction locates S.
30. A kite has diagonals 8 cm and 6 cm that meet at right angles. Its long diagonal is a line of symmetry. How many lines of symmetry does the kite have? What is its order of rotational symmetry? What if it is a rhombus instead?

---

## Chapter Summary
- A figure has **line symmetry** when a fold line makes the two halves match. Regular n-gons have n lines of symmetry; a circle has infinitely many.
- A **reflection** keeps distances to the mirror line equal, joins point and image by a segment perpendicular to the mirror, and preserves size and shape. In coordinates: (x, y) → (−x, y) over the y-axis and (x, y) → (x, −y) over the x-axis.
- **Rotational symmetry**: order is the number of matching positions in one turn; angle = 360° ÷ order.
- Constructions use only a compass and straightedge: copy a segment, draw a perpendicular (at a point, from a point), bisect a segment (perpendicular bisector), copy an angle, bisect an angle, and build 60°, 120°, 90°, 30°, 45° and their sums/halves.
- Each construction is justified by **congruent triangles (SSS)**.

---

## Answer Key
1. (a) 4 (b) 2 (c) 2 (d) 6 (e) 1 (f) 0 (g) 1 (h) infinitely many.
2. (a) A, H (b) B, H (c) H, S, Z (order 2).
3. In the y-axis: (−3, 2), (4, 5), (0, −1). In the x-axis: (3, −2), (−4, −5), (0, 1).
4. (a) order 3, 120° (b) 4, 90° (c) 6, 60° (d) 8, 45° (e) 2, 180°.
5. The parallelogram and the letter S.
6. Radius 3.4 cm → diameter 6.8 cm; diameter 9 cm → radius 4.5 cm.
7. Check CD = AB = 7.3 cm with a ruler (compass copying should agree within about 1 mm).
8. Use the protractor from the 0° line on the correct scale; re-read from the other arm to check.
9. (a) arc from A cutting the ray at B, same radius from B to C: ∠BAC = 60°. (b) one more same-radius arc from C to D: ∠BAD = 120°. (c) bisect ∠CAD (60° to 120°), or construct a perpendicular at A.
10. Two halves of 40° each.
11. AM = MB = 4.3 cm and the angle at M is 90°.
12. 100°, 50° and 25°.
13. 15° = bisect 30°. 75° = 60° + 15°. 105° = 90° + 15°. 135° = 90° + 45°. 150° = 120° + 30°. Each is checked with a protractor.
14. The copied angle measures 57° (±1°).
15. The perpendicular from P is 3 cm long (the shortest distance from P to l).
16. P is on the perpendicular bisector of AB, 4 cm from A. MA = 3, so the distance from M is √(16 − 9) = √7 ≈ 2.65 cm, above or below AB: two points.
17. In the y-axis: A′(−1, 1), B′(−4, 1), C′(−3, 4). In the x-axis: A″(1, −1), B″(4, −1), C″(3, −4). Example check: AB = 3 = A′B′ = A″B″; the height 3 is unchanged, area 4.5 in each case.
18. Order 12; 360° ÷ 12 = 30° (constructed by bisecting 60°).
19. The bisector passes through the center O. The distance from O to the chord is √(3² − 2²) = √5 ≈ 2.24 cm.
20. Six arcs of radius 3 cm give the vertices; each side is 3 cm; perimeter 18 cm.
21. AP = BP and AQ = BQ (equal radii), PQ common → △APQ ≅ △BPQ (SSS). So ∠APM = ∠BPM. With PM common and AP = BP, △APM ≅ △BPM (SAS), so AM = MB and ∠AMP = ∠BMP; the two angles are a linear pair (sum 180°), so each is 90°.
22. AP = AQ (same arc), PR = QR (equal radii), AR common → △APR ≅ △AQR (SSS), so ∠PAR = ∠QAR.
23. AB = AC (radius of the same arc from A) and BC = AB (the second arc has the same radius). Three equal sides → equilateral → each angle 180° ÷ 3 = 60°.
24. The two arcs have centers A and B, a distance AB apart. They intersect only if the sum of their radii ≥ AB, i.e. r ≥ ½AB. If r = ½AB they meet at one point (the midpoint M) so no second point exists; if r < ½AB they do not meet.
25. Reflecting a point in two perpendicular lines in turn sends it to the point diametrically opposite, which is a rotation by 180° about the intersection. So the figure matches itself after a half-turn: order at least 2.
26. Steps in Section 12.8: AB = 4, perpendicular at A, AD = 4, arcs of radius 4 from B and D meet at C. All four sides equal 4 (so a rhombus), and ∠A = 90°. A rhombus with one right angle is a square.
27. Bisect 45° (which is the bisector of 90°) to get 22½°; add 45° + 22½° = 67½° (or bisect the angle between 45° and 90°).
28. Sides 4, 5, 6: the largest angle is opposite BC = 6, i.e. at A, about 82.8° (cos A = (5² + 4² − 6²) ÷ (2·5·4) = 0.125). The other angles are about 41.4° (at B, opposite CA = 4) and 55.8° (at C, opposite AB = 5); the three add to 180°.
29. S lies on the perpendicular bisector of AB; the distance from the road is √(13² − 5²) = 12 km. Use the perpendicular bisector construction, then arc of radius 13 (scaled) from A.
30. A kite has exactly 1 line of symmetry (the long diagonal), and rotational order 1. A rhombus has 2 lines (both diagonals) and rotational order 2.
