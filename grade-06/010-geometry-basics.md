# Chapter 10 — Basic Geometrical Ideas and Understanding Elementary Shapes
*Grade 6*

## Learning Goals
By the end of this chapter you will be able to:
- Describe and draw a point, a line, a line segment and a ray, and name them correctly.
- Distinguish intersecting, parallel, concurrent and perpendicular lines.
- Classify curves (open/closed, simple/not simple) and name polygons by their number of sides; find the number of diagonals of a polygon.
- Name the parts of an angle, classify angles (acute, right, obtuse, straight, reflex, complete), and measure and draw angles with a protractor.
- Use complementary, supplementary, linear-pair and vertically-opposite angle relationships.
- Classify triangles by sides and by angles, and use the angle-sum property (180°).
- Classify quadrilaterals and use their properties (angle sum 360°).
- Name the parts of a circle: centre, radius, diameter, chord, arc, sector, segment, interior and exterior.
- Identify 3-D shapes (cube, cuboid, prism, pyramid, cylinder, cone, sphere), count their faces, edges and vertices, and check Euler's formula.
- Construct a perpendicular bisector and an angle bisector with a compass and explain why the constructions work.

## Vocabulary
**point**, **line**, **line segment**, **ray**, **collinear**, **intersecting lines**, **parallel lines** (∥), **concurrent lines**, **perpendicular lines** (⊥), **curve**, **simple curve**, **closed curve**, **polygon**, **vertex** (plural vertices), **diagonal**, **interior / exterior**, **angle**, **arm**, **degree**, **protractor**, **acute / right / obtuse / straight / reflex angle**, **complementary**, **supplementary**, **linear pair**, **vertically opposite angles**, **equilateral / isosceles / scalene triangle**, **quadrilateral** (parallelogram, rhombus, rectangle, square, trapezium, kite), **circle**, **centre**, **radius**, **diameter**, **chord**, **arc**, **sector**, **segment**, **face**, **edge**, **vertex**, **prism**, **pyramid**, **net**, **bisector**, **perpendicular bisector**.

---

## 10.1 Points, Lines, Line Segments and Rays

Geometry starts from a few ideas that we *describe* rather than define.

- A **point** is an exact position. It has no size. The tip of a sharp pencil or a tiny dot on paper is a picture of a point. We name a point with a capital letter: A.
- A **line segment** is the straight path between two points, its **end points**. It has a fixed length. The edge of a ruler, one side of a table, a stretched string are pictures of segments. We write **segment AB** (or AB).
- A **ray** starts at one point, called the **starting point** (or initial point), and goes on forever in one direction. A torch beam is a picture of a ray. **Ray AB** starts at A and passes through B. Ray AB and ray BA are **different** rays.
- A **line** goes on forever in *both* directions and has no end points. We write **line AB**, or name it with one small letter such as *l*.

![Point, segment, ray and line](assets/ch010-point-line-ray.svg)

**Key facts.**
1. Through two different points there is **exactly one** line. (This is why two points "fix" a line, and why a ruler lets you draw a unique straight line.)
2. Through one point there are **endlessly many** lines.
3. Points that lie on the same line are **collinear**; if they do not, they are **non-collinear**.
4. A segment has a measurable length; a ray and a line do not.

**Example 10.1.** Four points A, B, C, D lie on a line in that order. List every segment, and count the different rays that have one of these points as a starting point and pass through another one.

*Segments:* AB, AC, AD, BC, BD, CD → **6**.
*Rays:* From A we can only go toward B, C, D (ray AB = ray AC = ray AD) → 1 ray. From B: toward A (ray BA) and toward C and D (ray BC = ray BD) → 2 rays. From C: 2 rays. From D: 1 ray. Total **6** rays.

**Example 10.2 (counting lines).** How many different lines can be drawn through 5 points, no three of which are collinear?
Each pair of points gives exactly one line. Number of pairs = 5 × 4 ÷ 2 = **10** lines. (We divide by 2 because line AB and line BA are the same line.) In general, n points with no three collinear give **n(n − 1)/2** lines.

---

## 10.2 Intersecting, Parallel, Concurrent and Perpendicular Lines

![Relationships between lines](assets/ch010-lines-relations.svg)

- Two lines in a plane that meet at a point are **intersecting lines**. The meeting point is the **point of intersection**. Two different lines can meet in **at most one point**. (If they shared two points, they would be the same line, by Key fact 1.)
- Two lines in a plane that never meet, however far they are extended, are **parallel lines**, written *l* ∥ *m*. The distance between them is the same everywhere, like rails of a straight railway track or opposite edges of a ruler.
- Three or more lines that pass through the **same point** are **concurrent**.
- Two lines that intersect so that the angle between them is a **right angle (90°)** are **perpendicular lines**, written *l* ⊥ *m*. Adjacent edges of a book cover, or the vertical and horizontal lines of a window frame, are perpendicular.

**Example 10.3.** In a rectangle ABCD, name pairs of parallel and perpendicular sides.
AB ∥ DC and AD ∥ BC (opposite sides). AB ⊥ BC, BC ⊥ CD, CD ⊥ DA, DA ⊥ AB (adjacent sides).

**Example 10.4 (segments and rays can be parallel or perpendicular too).** Two segments or rays are called parallel (or perpendicular) when the lines that contain them are. In the letter **E** the three horizontal bars are parallel to one another and each is perpendicular to the vertical stem.

---

## 10.3 Curves, Polygons and Regions

### Curves
A **curve** is any path you can draw without lifting your pencil. (A straight line is a special curve.)

- A curve is **open** if its ends are different, and **closed** if it starts and ends at the same point.
- A curve is **simple** if it does not cross itself. A circle is a simple closed curve; a figure 8 is a closed curve that is *not* simple.

![Types of curves](assets/ch010-curves.svg)

A simple closed curve divides the plane into three parts: its **interior** (inside), its **boundary** (the curve itself), and its **exterior** (outside). To go from the inside to the outside you must cross the boundary.

### Polygons
A **polygon** is a *simple closed curve made up only of line segments*. The segments are its **sides**; the points where two sides meet are its **vertices**; the angles inside at the vertices are its **interior angles**. A polygon has the same number of sides, vertices and angles.

| Sides | Name | Sides | Name |
|---|---|---|---|
| 3 | triangle | 7 | heptagon |
| 4 | quadrilateral | 8 | octagon |
| 5 | pentagon | 9 | nonagon |
| 6 | hexagon | 10 | decagon |

![Polygons](assets/ch010-polygons.svg)

A circle is *not* a polygon (it has no straight sides). A polygon whose sides are all equal and whose angles are all equal is **regular** (equilateral triangle, square, regular hexagon, …).

### Diagonals
A **diagonal** is a segment joining two vertices that are **not** next to each other.

![Diagonals from one vertex of a hexagon](assets/ch010-diagonals-clock.svg)

**How many diagonals does an n-sided polygon have?**
From one vertex we can draw a segment to the other n − 1 vertices, but two of them are neighbours (sides, not diagonals). So each vertex gives n − 3 diagonals. For n vertices this counts n(n − 3) segments, but each diagonal has been counted twice (once from each end). Therefore

**Number of diagonals = n(n − 3)/2.**

| n | 3 | 4 | 5 | 6 | 7 | 8 | 10 |
|---|---|---|---|---|---|---|---|
| diagonals | 0 | 2 | 5 | 9 | 14 | 20 | 35 |

The diagonals from **one** vertex cut an n-gon into **n − 2** triangles; this is the key to the angle-sum formula used later.

**Example 10.5.** A polygon has 27 diagonals. How many sides?
n(n − 3)/2 = 27 → n(n − 3) = 54 → n = 9 (since 9 × 6 = 54). It is a **nonagon**.

---

## 10.4 Angles

### What is an angle?
An **angle** is formed when two rays share a starting point. The rays are the **arms**; the common starting point is the **vertex**. The region between the arms is the **interior** of the angle.

![Parts of an angle](assets/ch010-angle-parts.svg)

We write **∠ABC** (or ∠CBA) with the vertex letter in the *middle*, or simply **∠B** when there is no confusion. The size of an angle is the amount of *turning* between the arms. It does **not** depend on how long the arms are drawn.

### Measuring turns
We measure angles in **degrees (°)**. One full turn is **360°**; this comes from dividing a circle into 360 equal parts.

| Turn | Degrees |
|---|---|
| one full turn (complete angle) | 360° |
| half a turn (straight angle) | 180° |
| quarter turn (right angle) | 90° |
| three-quarter turn | 270° |

Turning in the same direction as a clock's hands is **clockwise**; the opposite direction is **anticlockwise** (counterclockwise).

**Example 10.6 (compass turns).** Rahul faces **north** and turns 90° clockwise. Which direction does he face? Then he turns another 180° clockwise?
North → east after a quarter turn clockwise. After a further half turn he faces **west**. Altogether he turned 270° clockwise.

**Example 10.7 (clock).** The hands of a clock make a 90° angle at 3:00. The minute hand moves 360° in 60 minutes (6° per minute). The hour hand moves 360° in 12 hours (30° per hour).
- Angle at 4:00 = 4 × 30° = **120°**.
- At 6:00 the hands point in opposite directions: **180°**.
- In 20 minutes the minute hand turns 20 × 6° = **120°**.

### Types of angles

![Types of angles](assets/ch010-angle-types.svg)

| Type | Size |
|---|---|
| acute | greater than 0° and less than 90° |
| right | exactly 90° |
| obtuse | greater than 90° and less than 180° |
| straight | exactly 180° |
| reflex | greater than 180° and less than 360° |
| complete | exactly 360° |

**Example 10.8.** Classify 35°, 90°, 112°, 180°, 250°, 360°.
Acute, right, obtuse, straight, reflex, complete.

### Measuring an angle with a protractor
A **protractor** is a half-circle with a scale from 0° to 180° marked in both directions. To measure ∠ABC:

1. Place the **centre mark** of the protractor exactly on the **vertex** B.
2. Turn the protractor so that the **zero line** (baseline) lies along one arm, say BA.
3. Find the scale that has **0 at the arm BA** (there are two scales; use the one that starts at 0 on your arm).
4. Read the number where the other arm BC crosses the scale. If the arm is too short, extend it.

![Protractor measuring 55°](assets/ch010-protractor.svg)

**Example 10.9.** In the figure, the base arm sits on 0° on the scale that increases going counterclockwise. The other arm crosses at 55°, so the angle is **55°**. Check by estimation: it is a bit more than half of a right angle (45°), so 55° is reasonable.

### Drawing an angle of a given size
**Example 10.10.** Draw ∠PQR = 130°.
1. Draw a ray QP.
2. Place the protractor with its centre on Q and zero on QP.
3. Mark a dot at **130** on the scale that starts at 0 on QP.
4. Remove the protractor and draw a ray from Q through the dot; call a point on it R.
5. Check: 130° is obtuse, so the angle should look wider than a corner of a book.

**Estimating** is a good habit: always guess first (is it acute or obtuse?), then measure, so that you notice when you read the wrong scale (e.g. reading 125° instead of 55°).

### Pairs of angles

![Complementary and supplementary angles](assets/ch010-angle-pairs.svg)

- Two angles are **complementary** if their sum is **90°**. Each is the *complement* of the other. The complement of 35° is 55°.
- Two angles are **supplementary** if their sum is **180°**. The supplement of 60° is 120°.
- A **linear pair** is two adjacent angles whose non-common arms form a straight line. A linear pair is always supplementary.
- When two lines intersect, four angles are formed. Angles that face each other across the intersection are **vertically opposite angles**. They are **equal**.

**Why vertically opposite angles are equal.** Let two lines cross, forming angles a, b, c, d in order around the point, so a is opposite c and b is opposite d. Then a + b = 180° (linear pair) and b + c = 180° (linear pair). Therefore a + b = b + c, so **a = c**. In the same way b = d.

**Example 10.11.** Two lines intersect and one angle is 65°. Find the others.
The vertically opposite angle is 65°. Each of the other two is the supplement of 65°, i.e. 180° − 65° = **115°**. The four angles are 65°, 115°, 65°, 115° and they add to 360° ✓.

**Example 10.12.** Find x if x and (2x + 30)° are a linear pair.
x + 2x + 30 = 180 → 3x = 150 → x = **50**. The angles are 50° and 130°.

---

## 10.5 Triangles

A **triangle** has three sides, three vertices and three angles. It is the simplest polygon.

### Classification by sides and by angles

![Classifying triangles](assets/ch010-triangles-sides.svg)

| By sides | Meaning |
|---|---|
| **equilateral** | all three sides equal (all angles are 60°) |
| **isosceles** | at least two sides equal (the angles opposite the equal sides are equal) |
| **scalene** | no two sides equal |

| By angles | Meaning |
|---|---|
| **acute-angled** | all three angles are acute |
| **right-angled** | one angle is 90° |
| **obtuse-angled** | one angle is obtuse |

A triangle can have **at most one** right or obtuse angle (see the angle-sum property below). The two types can be combined: "right isosceles triangle", "obtuse scalene triangle".

**Triangle inequality.** The sum of any two sides of a triangle is **greater** than the third side. Sides 3, 4, 8 cannot form a triangle: 3 + 4 = 7 < 8. (Walking directly is always shorter than walking around the other two sides.)

### Angle-sum property
**The three angles of any triangle add up to 180°.**

*Paper-folding / tearing check.* Cut a paper triangle and tear off the three corners. Place the three corners with their vertices at one point, side by side: they form a straight angle (180°).

*Reasoning.* Draw a line through vertex A parallel to the opposite side BC. The two angles it makes with AB and AC are equal to ∠B and ∠C (alternate angles between parallel lines). Together with ∠A they lie along a straight line, so ∠A + ∠B + ∠C = 180°.

**Example 10.13.** Two angles of a triangle are 48° and 67°. Find the third and classify the triangle.
Third angle = 180° − (48° + 67°) = 180° − 115° = **65°**. All three angles are acute, and all three are different, so the triangle is **acute-angled and scalene**.

**Example 10.14.** The angles of a triangle are x, 2x and 3x. Find them.
x + 2x + 3x = 180 → 6x = 180 → x = 30. The angles are **30°, 60°, 90°**, a right-angled triangle.

**Example 10.15.** An isosceles triangle has a vertex angle of 40°. Find its base angles.
The base angles are equal, say b each: 40 + 2b = 180 → b = **70°**.

**Example 10.16 (equilateral).** All three angles are equal: 180° ÷ 3 = **60°** each.

---

## 10.6 Quadrilaterals

A **quadrilateral** is a polygon with four sides, four vertices and four angles. Its diagonals AC and BD are the two segments joining opposite vertices.

![Special quadrilaterals](assets/ch010-quadrilaterals.svg)

| Quadrilateral | Defining properties |
|---|---|
| **parallelogram** | both pairs of opposite sides are parallel (so opposite sides and opposite angles are equal) |
| **rectangle** | a parallelogram with four right angles (so diagonals are equal) |
| **rhombus** | a parallelogram with four equal sides (so diagonals are perpendicular bisectors of each other) |
| **square** | four equal sides and four right angles: both a rectangle and a rhombus |
| **trapezium** (U.S.: trapezoid) | exactly one pair of parallel sides |
| **kite** | two pairs of equal *adjacent* sides |

**Hierarchy.** Every square is a rectangle, a rhombus and a parallelogram. Every rectangle and every rhombus is a parallelogram. Not every rhombus is a square (it needs right angles) and not every rectangle is a square (it needs equal sides).

### Angle-sum property of a quadrilateral
**The four angles of a quadrilateral add to 360°.**
*Why:* A diagonal splits the quadrilateral into **two triangles**; each has an angle sum of 180°, so the total is 2 × 180° = 360°.
In general, an n-sided polygon is split by diagonals from one vertex into n − 2 triangles, so **the interior angle sum is (n − 2) × 180°**. For a hexagon it is 4 × 180° = 720°; a regular hexagon has angles of 720° ÷ 6 = 120°.

**Example 10.17.** Three angles of a quadrilateral are 85°, 95° and 100°. Find the fourth.
85 + 95 + 100 = 280, so the fourth angle is 360° − 280° = **80°**.

**Example 10.18.** A parallelogram has an angle of 70°. Find the others.
Opposite angles are equal, so two angles are 70°. The other two are equal, y each: 70 + 70 + 2y = 360 → y = **110°**. (Neighbouring angles of a parallelogram are supplementary: 70° + 110° = 180°.)

**Example 10.19 (properties of the diagonals).**
Rectangle: diagonals are equal and bisect each other. Rhombus: diagonals are perpendicular and bisect each other. Square: diagonals are equal, perpendicular and bisect each other. Kite: one diagonal bisects the other at a right angle.

---

## 10.7 Circles

A **circle** is the set of all points in a plane that are at the **same distance** from a fixed point, the **centre**.

![Parts of a circle](assets/ch010-circle-parts.svg)

| Part | Meaning |
|---|---|
| **centre** (O) | the fixed point inside |
| **radius** | segment from the centre to a point on the circle (OA) |
| **diameter** | a chord that passes through the centre (PQ); **diameter = 2 × radius** |
| **chord** | a segment joining two points of the circle (CD) |
| **arc** | a part of the circle |
| **circumference** | the length of the whole circle (its perimeter) |
| **semicircle** | half a circle: an arc cut off by a diameter |
| **sector** | the region between two radii and the arc between them (a "pizza slice") |
| **segment** | the region between a chord and its arc |
| **interior / exterior** | the region inside / outside the circle |

All radii of a circle are equal; all diameters are equal.

**The diameter is the longest chord.** Let CD be any chord and O the centre. In the triangle COD, CD ≤ CO + OD = r + r = 2r (the straight path is no longer than the broken path through O). Equality holds only when C, O, D are collinear, i.e. when CD passes through the centre. So no chord is longer than the diameter 2r.

**Example 10.20.** The diameter of a circle is 18.6 cm. Find its radius. A chord of the same circle is 15 cm. Is that possible?
Radius = 18.6 ÷ 2 = **9.3 cm**. A chord can be at most the diameter, 18.6 cm, so 15 cm is possible.

**Example 10.21.** A pizza is cut into 8 equal sectors. What is the angle at the centre of each sector?
360° ÷ 8 = **45°**. Three slices together have 3 × 45° = 135°.

---

## 10.8 Three-Dimensional Shapes

Shapes such as a box or a ball have length, width and *height*; they are **3-D (solid) shapes**.

![Solid shapes](assets/ch010-solids.svg)

- A **face** is a flat surface of the solid (a curved surface is called a curved face).
- An **edge** is where two faces meet.
- A **vertex** is a corner where edges meet.

A **prism** has two identical parallel bases joined by rectangles (named after its base: triangular prism, hexagonal prism). A **cuboid** is a rectangular prism; a **cube** has six equal square faces. A **pyramid** has one base and triangular faces meeting at a single vertex (the apex). A **cylinder**, **cone** and **sphere** have curved surfaces.

| Solid | Faces (F) | Vertices (V) | Edges (E) | F + V − E |
|---|---|---|---|---|
| cube / cuboid | 6 | 8 | 12 | 2 |
| triangular prism | 5 | 6 | 9 | 2 |
| square pyramid | 5 | 5 | 8 | 2 |
| tetrahedron (triangular pyramid) | 4 | 4 | 6 | 2 |
| pentagonal prism | 7 | 10 | 15 | 2 |
| hexagonal pyramid | 7 | 7 | 12 | 2 |
| cylinder | 2 flat + 1 curved | 0 | 2 curved | — |
| cone | 1 flat + 1 curved | 1 | 1 curved | — |
| sphere | 1 curved | 0 | 0 | — |

**Euler's formula.** For every solid with flat faces (polyhedron): **F + V − E = 2**. It is a very useful check on counting.

**Nets.** A **net** is a flat pattern that folds into a solid. A cube's net has 6 squares (there are 11 different nets); a square pyramid's net has 1 square and 4 triangles; a cylinder's net has 2 circles and 1 rectangle.

**Example 10.22.** A solid has 8 vertices and 12 edges. How many faces if Euler's formula holds?
F + 8 − 12 = 2 → F = **6** (a cuboid, for instance).

**Example 10.23.** How many faces, edges and vertices does a prism with a hexagonal base have?
Faces: 6 rectangles + 2 hexagons = 8. Vertices: 6 + 6 = 12. Edges: 6 + 6 + 6 = 18. Check: 8 + 12 − 18 = 2 ✓.

---

## 10.9 Perpendiculars, Perpendicular Bisectors and Angle Bisectors

### Perpendicular bisector
The **perpendicular bisector** of a segment AB is the line that passes through the **midpoint** M of AB and is **perpendicular** to AB.

**Construction** (compass and straightedge):
1. Draw segment AB.
2. With the compass opened to more than half of AB, put the point at A and draw an arc above and below AB.
3. Keeping the same opening, put the point at B and draw arcs that cut the first arcs at P and Q.
4. Draw the line PQ. It meets AB at M, the midpoint, and PQ ⊥ AB.

![Perpendicular bisector](assets/ch010-perp-bisector.svg)

**Why it works.** The same compass opening was used from A and from B, so PA = PB and QA = QB. Triangles APQ and BPQ have three pairs of equal sides (PA = PB, QA = QB, PQ common), so ∠APM = ∠BPM. Now triangles APM and BPM have PA = PB, PM common and equal included angles, so they are congruent: AM = BM (M is the **midpoint**) and ∠PMA = ∠PMB. These two angles form a linear pair, so they add to 180°, and each is **90°**.

**Property.** Every point on the perpendicular bisector of AB is the same distance from A and from B.

The compass opening must be *more than half of AB*. If it is shorter, the arcs never meet.

### Bisecting an angle
The **bisector** of ∠AOB is the ray OF such that ∠AOF = ∠FOB, each equal to half of ∠AOB.

**Construction:**
1. With O as centre and any radius, draw an arc cutting OA at D and OB at E.
2. With D and then E as centres, with the same radius (greater than half of DE), draw two arcs that meet at F.
3. Draw ray OF. It bisects ∠AOB.

![Angle bisector](assets/ch010-angle-bisector.svg)

**Why it works.** OD = OE (same radius), DF = EF (same radius) and OF is common. So triangles ODF and OEF have three pairs of equal sides, and therefore equal angles: ∠DOF = ∠EOF.

**Example 10.24.** The bisector of ∠AOB = 74° makes two angles of 74° ÷ 2 = **37°** each.

**Example 10.25.** Ray OC bisects ∠AOB and ∠AOC = 56°. Find ∠AOB. ∠AOB = 2 × 56° = **112°**.

**Example 10.26.** Point P is on the perpendicular bisector of AB = 10 cm, and PA = 13 cm. Find PB and the distance from P to AB.
PB = PA = **13 cm**. M is the midpoint, so AM = 5 cm, and PM ⊥ AB. In the right triangle PMA, PM² = 13² − 5² = 169 − 25 = 144, so PM = **12 cm**.

**Special angles.** Bisecting a straight angle (180°) gives a 90° angle, because the bisector of a straight angle is perpendicular to the line. Bisecting a 90° angle then gives 45°, and bisecting a 60° angle (the angle of an equilateral triangle) gives 30°.

---

## Common Mistakes
1. Writing ray AB when the ray starts at B (the starting point is written first).
2. Confusing a line segment with a line: a segment has two end points and a length.
3. Reading the wrong scale of the protractor. Always check that your answer matches an acute or obtuse look.
4. Naming an angle with the vertex not in the middle: ∠ABC has vertex B, not A.
5. Thinking that longer arms mean a bigger angle.
6. Saying a polygon can have curved sides, or that a circle is a polygon.
7. Assuming that a rectangle is *not* a parallelogram, or a square is *not* a rectangle.
8. Mixing up faces, edges and vertices when counting; forgetting the hidden ones in a drawing.
9. Using too small a compass opening in constructions (arcs that do not meet).
10. Forgetting that the angles of a triangle add to 180°, but those of a quadrilateral to 360°.

---

## Practice Sets

### Level A — Skills
1. Name the best geometric picture: (a) a laser beam from a torch (b) the edge of a ruler (c) the tip of a pin (d) a perfectly straight railway track extended endlessly.
2. Four points P, Q, R, S lie in order on a line. List all the segments. How many different rays can be named using these points as starting points and through another of the points?
3. How many lines can be drawn through (a) 2 points (b) 6 points with no three collinear?
4. Classify each curve: (a) letter C (b) letter O (c) a figure 8 (d) a triangle.
5. Name polygons with 5, 7, 9 and 10 sides and find the number of diagonals of each.
6. Classify each angle: 25°, 89°, 90°, 135°, 180°, 250°, 360°.
7. Find the complement of 68° and the supplement of 105°.
8. Rahul faces east and turns 90° anticlockwise. Where does he face? Then he turns 180° clockwise.
9. Find the angle between the hands of a clock at (a) 4:00 (b) 9:00 (c) 6:00 (d) 1:00.
10. Classify triangles by sides: (a) 5, 5, 5 cm (b) 5, 5, 8 cm (c) 6, 7, 8 cm; and by angles: (d) 30°, 60°, 90° (e) 50°, 60°, 70° (f) 20°, 30°, 130°.
11. Name the quadrilateral: (a) four equal sides and four right angles (b) opposite sides parallel, no right angles, adjacent sides unequal (c) four equal sides, no right angles (d) exactly one pair of parallel sides (e) two pairs of equal adjacent sides.
12. A circle has radius 7 cm. Find its diameter and the longest chord. Another circle has diameter 18.6 cm; find its radius.
13. Find F, V, E for a cube, a triangular prism and a square pyramid and check F + V − E = 2.
14. Using a protractor, draw angles of 65° and 130°. Describe how you check each drawing.

### Level B — Applications
15. The angles of a triangle are x°, 2x°, 3x°. Find x and classify the triangle.
16. Two angles of a triangle are 48° and 67°. Find the third and classify the triangle by sides and angles.
17. (a) An isosceles triangle has vertex angle 40°. Find the base angles. (b) An isosceles triangle has a base angle 50°. Find the vertex angle.
18. Three angles of a quadrilateral are 85°, 95° and 100°. Find the fourth.
19. A parallelogram has one angle 70°. Find the other three.
20. Find the sum of interior angles of a hexagon and the measure of each angle of a regular hexagon.
21. Two lines intersect and one of the angles is 65°. Find the other three angles. Find x if x° and (2x + 30)° form a linear pair.
22. What angle does the minute hand turn in 20 minutes? What angle between the hands at 3:30? (Hour hand moves 30° per hour.)
23. A pizza is cut into 8 equal sectors. Find the angle at the centre of one slice. How many slices make a right angle?
24. A polygon has 27 diagonals. How many sides does it have?
25. P lies on the perpendicular bisector of AB, with AB = 10 cm and PA = 13 cm. Find PB and the distance from P to AB.
26. A solid has 8 vertices and 12 edges. Find its number of faces. A prism has a pentagonal base; find F, V, E.
27. The bisector of ∠AOB makes ∠AOC = 56°. Find ∠AOB. If ∠AOB = 74°, find each part.
28. List the shapes (and how many) needed for a net of (a) a cube (b) a square pyramid (c) a cylinder.

### Level C — Challenge / HOTS
29. Prove that an n-sided polygon has n(n − 3)/2 diagonals. A polygon has 44 diagonals; find n.
30. Prove that the diameter is the longest chord of a circle.
31. Prove that the sum of the angles of a triangle is 180°, using a parallel line through one vertex. Then deduce that the sum of the angles of a quadrilateral is 360°.
32. Prove that every point on the perpendicular bisector of AB is equidistant from A and B.
33. Prove that the bisectors of the two angles of a linear pair are perpendicular to each other.
34. Decide "always, sometimes or never": (a) a square is a rectangle (b) a rhombus is a square (c) a kite is a rhombus (d) a trapezium (exactly one pair of parallel sides) is a parallelogram.
35. If you try to construct the perpendicular bisector of AB = 6 cm with a compass opening of 2 cm, what happens? Explain.
36. How many triangles are formed when all diagonals from one vertex of a decagon are drawn? Use this to find the interior angle sum of a decagon, and each angle of a regular decagon.
37. Find the angle between the hands of a clock at 2:30. (The hour hand moves 0.5° per minute.)

---

## Chapter Summary
- Point, line segment, ray and line; exactly one line passes through two points; n points (no three collinear) give n(n − 1)/2 lines.
- Intersecting lines meet in one point; parallel lines never meet; concurrent lines share a point; perpendicular lines meet at 90°.
- Curves: open or closed, simple or not simple. A polygon is a simple closed curve made of segments; an n-gon has n(n − 3)/2 diagonals and angle sum (n − 2) × 180°.
- Angles: acute < 90°, right = 90°, obtuse between 90° and 180°, straight = 180°, reflex between 180° and 360°, complete = 360°. Use a protractor carefully.
- Complementary sum 90°; supplementary sum 180°; linear pair is supplementary; vertically opposite angles are equal.
- Triangles: angles add to 180°; equilateral, isosceles, scalene; acute, right, obtuse.
- Quadrilaterals: angle sum 360°; parallelogram, rectangle, rhombus, square, trapezium, kite.
- Circle: radius, diameter = 2r, chord, arc, sector, segment; the diameter is the longest chord.
- Solids: faces, edges, vertices, Euler's formula F + V − E = 2 for polyhedra.
- Constructions: perpendicular bisector (equal arcs from both ends), angle bisector (equal arcs from both arms), both justified by equal radii.

---

## Answer Key
1. (a) ray (b) line segment (c) point (d) line.
2. Segments: PQ, PR, PS, QR, QS, RS (6). Rays: from P one (towards Q, R, S), from Q two, from R two, from S one → 6.
3. (a) 1 (b) 6 × 5 ÷ 2 = 15.
4. (a) open, simple (b) simple closed (c) closed, not simple (d) simple closed (a polygon).
5. Pentagon (5 diagonals), heptagon (14), nonagon (27), decagon (35).
6. 25° acute; 89° acute; 90° right; 135° obtuse; 180° straight; 250° reflex; 360° complete.
7. 90° − 68° = 22°; 180° − 105° = 75°.
8. East turned 90° anticlockwise → north. Then half a turn clockwise → south.
9. (a) 120° (b) 90° (c) 180° (d) 30°.
10. (a) equilateral (b) isosceles (c) scalene; (d) right-angled (e) acute-angled (f) obtuse-angled.
11. (a) square (b) parallelogram (c) rhombus (d) trapezium (e) kite.
12. Diameter 14 cm; longest chord = diameter = 14 cm; radius = 9.3 cm.
13. Cube: F 6, V 8, E 12 → 6 + 8 − 12 = 2. Triangular prism: F 5, V 6, E 9 → 2. Square pyramid: F 5, V 5, E 8 → 2.
14. Draw a base ray, place protractor centre on its end point with zero on the ray, mark 65° (acute) or 130° (obtuse) using the scale starting at 0, join; check that the drawn angle looks acute or obtuse as expected and measure again from the other arm.
15. x + 2x + 3x = 6x = 180, x = 30; angles 30°, 60°, 90° → right-angled (scalene) triangle.
16. 180 − (48 + 67) = 65°; acute-angled and scalene.
17. (a) 70° each (b) 180 − 100 = 80°.
18. 360 − 280 = 80°.
19. 70°, 110°, 110°.
20. Hexagon: (6 − 2) × 180 = 720°; regular: 720 ÷ 6 = 120°.
21. 65°, 115°, 65°, 115° (sum 360°). x + 2x + 30 = 180 → x = 50, angles 50° and 130°.
22. 20 × 6 = 120°. At 3:30 the minute hand is at 180° from 12; the hour hand is at 3.5 × 30 = 105°; angle = 75°.
23. 360 ÷ 8 = 45° per slice; 2 slices make 90°.
24. n(n − 3) = 54 → n = 9.
25. PB = 13 cm. AM = 5; PM² = 169 − 25 = 144, PM = 12 cm.
26. F = 2 + 12 − 8 = 6. Pentagonal prism: F = 7, V = 10, E = 15 (7 + 10 − 15 = 2).
27. ∠AOB = 112°; 74° ÷ 2 = 37° each.
28. (a) 6 squares (b) 1 square and 4 triangles (c) 2 circles and 1 rectangle.
29. From each of the n vertices we can draw n − 3 diagonals (not to itself or two neighbours): n(n − 3), but each diagonal is counted twice, so n(n − 3)/2. For 44: n(n − 3) = 88 → n = 11 (11 × 8 = 88).
30. For a chord CD with centre O, CD ≤ CO + OD = 2r (triangle inequality; the straight route is the shortest), with equality only when O lies on CD, i.e. CD is a diameter.
31. Through A draw a line parallel to BC. The alternate angles with AB and AC equal ∠B and ∠C; with ∠A they make a straight angle: ∠A + ∠B + ∠C = 180°. A diagonal splits a quadrilateral into two triangles: 2 × 180° = 360°.
32. Let P be on the perpendicular bisector with midpoint M. In triangles PMA and PMB: AM = BM, ∠PMA = ∠PMB = 90°, PM common → congruent (SAS), so PA = PB.
33. If the linear pair is 2a and 2b with 2a + 2b = 180°, the bisected halves a and b satisfy a + b = 90°, so the angle between the bisectors is 90°.
34. (a) always (b) sometimes (only if it has a right angle) (c) sometimes (only if all four sides are equal) (d) never (the definition requires exactly one pair).
35. Arcs of radius 2 cm centred at A and B (6 cm apart) cannot meet since 2 + 2 < 6; the opening must exceed half of AB = 3 cm.
36. 10 − 2 = 8 triangles; angle sum 8 × 180° = 1440°; each angle of a regular decagon = 144°.
37. Minute hand: 30 × 6 = 180°; hour hand: 2 × 30 + 30 × 0.5 = 75°; angle = 180 − 75 = 105°.
