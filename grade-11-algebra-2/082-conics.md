# Chapter 82 — Conic Sections
*Grade 11 · Algebra II*

## Learning Goals
By the end of this chapter you will be able to:
- Describe how a plane slicing a double cone produces a circle, ellipse, parabola or hyperbola.
- Derive and use the equation of a circle; complete the square to find center and radius.
- Derive the equation of a parabola from its focus and directrix.
- Derive and use the equations of ellipses and hyperbolas from the foci definitions.
- Identify the conic from a general second-degree equation.
- Solve a linear–quadratic system and model real situations with conics.
- Find the focus, directrix, eccentricity and latus rectum of each conic, in all four orientations.
- Use the unified focus–directrix definition PF = e·PM to classify a conic.

## Vocabulary
**latus rectum**, **focal chord**, **focal distance**, **rectangular hyperbola**, **conic section**, **circle**, **parabola**, **ellipse**, **hyperbola**, **focus (foci)**, **directrix**, **vertex**, **major / minor axis**, **transverse axis**, **asymptote**, **eccentricity**.

---

## 82.1 Slicing a Cone
Slice a double cone with a plane. Depending on the tilt of the plane you get four curves, called **conic sections**.

![Conic sections](assets/ch082-cone.svg)

Each curve also has a *distance definition* that leads to a clean equation, which we use throughout the chapter.

---

## 82.2 Circles
A **circle** is the set of all points at a fixed distance r from a center (h, k). By the distance formula, √((x − h)² + (y − k)²) = r, so

**(x − h)² + (y − k)² = r².**

![Circle](assets/ch082-circle.svg)

**Example 82.1.** Find the circle with center (2, −3) through (5, 1).
r² = (5 − 2)² + (1 + 3)² = 9 + 16 = 25, so **(x − 2)² + (y + 3)² = 25**.

**Example 82.2 (completing the square).** x² + y² + 8x − 2y − 8 = 0.
Group: (x² + 8x) + (y² − 2y) = 8. Add 16 and 1: (x + 4)² + (y − 1)² = 25.
Center **(−4, 1)**, radius **5**.

---

## 82.3 Parabolas
A **parabola** is the set of points equidistant from a point (the **focus**) and a line (the **directrix**).

For focus (0, p) and directrix y = −p, a point (x, y) satisfies
√(x² + (y − p)²) = y + p. Squaring: x² + y² − 2py + p² = y² + 2py + p², so

**x² = 4py** (opens up if p > 0, down if p < 0; vertex at the origin).

Similarly **y² = 4px** opens right or left with focus (p, 0) and directrix x = −p. With vertex (h, k): **(x − h)² = 4p(y − k)**.

![Parabola](assets/ch082-parabola.svg)

**Example 82.3.** Focus (0, 3), directrix y = −3: p = 3, so **x² = 12y**.

**Example 82.4.** y² = −8x: 4p = −8, p = −2. The parabola opens left, focus (−2, 0), directrix x = 2.

**Example 82.5.** x² − 4x − 8y − 4 = 0. Rewrite x² − 4x = 8y + 4, so (x − 2)² = 8y + 8 = 8(y + 1).
Vertex (2, −1), 4p = 8 → p = 2, focus (2, 1), directrix y = −3.

**Application (reflector).** Rays parallel to the axis reflect off a parabolic dish through the focus. A dish 8 ft wide and 2 ft deep: put the vertex at the origin, so (4, 2) lies on x² = 4py → 16 = 8p → p = 2. The receiver belongs **2 ft above the vertex**.

### Latus rectum and the four orientations
The **latus rectum** is the chord through the focus perpendicular to the axis. For y² = 4ax (some books write a for the focal distance p), put x = a: y² = 4a², so y = ±2a and the **latus rectum has length 4a**, with endpoints (a, ±2a).

![Latus rectum of a parabola](assets/ch082-parabola-lr.svg)

| Equation | Opens | Focus | Directrix | Axis | Latus rectum |
|---|---|---|---|---|---|
| y² = 4ax | right | (a, 0) | x = −a | y = 0 | 4a |
| y² = −4ax | left | (−a, 0) | x = a | y = 0 | 4a |
| x² = 4ay | up | (0, a) | y = −a | x = 0 | 4a |
| x² = −4ay | down | (0, −a) | y = a | x = 0 | 4a |

(a > 0 throughout.)

![Four orientations](assets/ch082-parabola-orient.svg)

**Example 82.5a.** For y² = −16x: 4a = 16, a = 4. Focus (−4, 0), directrix x = 4, latus rectum 16 with endpoints (−4, ±8).

**Example 82.5b.** Find the parabola with focus (2, 0) and directrix x = −2.
a = 2 and it opens right: **y² = 8x**.

**Example 82.5c.** A parabola has vertex at the origin, is symmetric about the x-axis and passes through (2, −3). Find it.
It must be y² = 4ax with a > 0 (the point has x > 0). 9 = 4a·2 → a = 9/8, so **y² = (9/2)x**.

**Example 82.5d (focal distance).** On y² = 8x find the points whose distance from the focus is 6.
The focal distance of (x, y) is x + a = x + 2 = 6, so x = 4 and y = ±√32 = **±4√2**.

**Example 82.5e (arch).** A parabolic arch has a 10 m span and a 3 m rise. How high is it 2 m from the centre?
Take the vertex at (0, 3): x² = −4a(y − 3) with (5, 0) on it: 25 = 12a, 4a = 25/3. At x = 2: y = 3 − 4·3/25 = **2.52 m**.

---

## 82.4 Ellipses
An **ellipse** is the set of points whose distances to two foci F₁ and F₂ add to a constant 2a. (Pins and a loop of string draw one.)

With center at the origin and foci (±c, 0):

**x²/a² + y²/b² = 1, a > b, c² = a² − b².**

Vertices (±a, 0) and co-vertices (0, ±b). If the larger denominator is under y², the major axis is vertical and the foci are (0, ±c).

![Ellipse](assets/ch082-ellipse.svg)

**Eccentricity** e = c/a (0 ≤ e < 1) measures how stretched the ellipse is; e = 0 is a circle.

**Example 82.6.** 9x² + 25y² = 225 → divide by 225: x²/25 + y²/9 = 1. a = 5, b = 3, c = √(25 − 9) = 4. Foci (±4, 0), e = 4/5.

**Example 82.7.** Foci (±3, 0) and distance sum 10: 2a = 10, a = 5, c = 3, b² = 25 − 9 = 16 → **x²/25 + y²/16 = 1**.

**Example 82.8 (translated).** (x − 2)²/9 + (y + 1)²/4 = 1: center (2, −1), a = 3, b = 2, c = √5, foci (2 ± √5, −1).

### Latus rectum and directrices of an ellipse
Put x = c in x²/a² + y²/b² = 1: y² = b²(1 − c²/a²) = b⁴/a², so y = ±b²/a. The **latus rectum has length 2b²/a**. The ellipse has two **directrices** x = ±a/e.

![Ellipse with latus rectum](assets/ch082-ellipse-lr.svg)

| Form | Major axis | Foci | Vertices | Latus rectum |
|---|---|---|---|---|
| x²/a² + y²/b² = 1 (a > b) | x-axis | (±c, 0) | (±a, 0) | 2b²/a |
| x²/b² + y²/a² = 1 (a > b) | y-axis | (0, ±c) | (0, ±a) | 2b²/a |

**Example 82.8a.** For x²/25 + y²/16 = 1: a = 5, b = 4, c = 3. e = 3/5; latus rectum 2·16/5 = **32/5**; directrices x = ±25/3.

**Example 82.8b.** For 4x² + y² = 16: x²/4 + y²/16 = 1, so a = 4 is under y² (vertical major axis), b = 2, c = √12 = 2√3. Vertices (0, ±4), foci (0, ±2√3), e = √3/2, latus rectum 2·4/4 = **2**.

**Example 82.8c.** Find the ellipse with foci (±2, 0) and eccentricity 1/2.
c = ae → a = 4, b² = 16 − 4 = 12: **x²/16 + y²/12 = 1**.

---

## 82.5 Hyperbolas
A **hyperbola** is the set of points whose distances to two foci have a constant *difference* 2a.

**x²/a² − y²/b² = 1, c² = a² + b².**

Vertices (±a, 0), foci (±c, 0), and **asymptotes y = ±(b/a)x**. If the minus sign comes first (y²/a² − x²/b² = 1) the branches open up and down, with asymptotes y = ±(a/b)x.

![Hyperbola](assets/ch082-hyperbola.svg)

**Why the asymptotes:** for large |x|, the "−1" becomes negligible, so y²/b² ≈ x²/a² and y ≈ ±(b/a)x.

**Example 82.9.** x²/16 − y²/9 = 1: a = 4, b = 3, c = 5. Vertices (±4, 0), foci (±5, 0), asymptotes y = ±(3/4)x.

**Example 82.10.** 4x² − 9y² = 36 → x²/9 − y²/4 = 1 (a = 3, b = 2, c = √13).

### Eccentricity, latus rectum and directrices of a hyperbola
For x²/a² − y²/b² = 1: **e = c/a > 1**, directrices x = ±a/e, and the latus rectum has length **2b²/a** (the same computation as for the ellipse). When a = b the hyperbola x² − y² = a² is **rectangular**, its asymptotes are perpendicular and e = √2.

| Form | Transverse axis | Foci | Vertices | Asymptotes |
|---|---|---|---|---|
| x²/a² − y²/b² = 1 | x-axis | (±c, 0) | (±a, 0) | y = ±(b/a)x |
| y²/a² − x²/b² = 1 | y-axis | (0, ±c) | (0, ±a) | y = ±(a/b)x |

**Example 82.10a.** For 9y² − 4x² = 36: y²/4 − x²/9 = 1, so a = 2, b = 3, c = √13. Vertices (0, ±2), foci (0, ±√13), e = √13/2, latus rectum 2·9/2 = **9**, asymptotes y = ±(2/3)x.

**Example 82.10b.** For x²/16 − y²/9 = 1: c = 5, e = 5/4, directrices x = ±16/5, latus rectum 2·9/4 = **9/2**.

### The unified focus–directrix definition
A conic is the set of points P with **PF = e · PM**, where F is the focus and PM is the distance from P to the directrix. Then e < 1 gives an ellipse, e = 1 a parabola and e > 1 a hyperbola. The circle is the limiting case e = 0.

![The three eccentricity cases](assets/ch082-focus-directrix.svg)

**Example 82.10c.** Find the conic with focus (1, 0), directrix x = 4 and e = 1/2.
√((x − 1)² + y²) = ½|x − 4| → 4(x² − 2x + 1 + y²) = x² − 8x + 16 → 3x² + 4y² = 12 → **x²/4 + y²/3 = 1**, an ellipse (a = 2, c = 1, e = 1/2 ✓).

**Example 82.10d.** A point moves so that its distance from (4, 0) is twice its distance from the line x = 1. Find its path.
(x − 4)² + y² = 4(x − 1)² → 3x² − y² = 12 → **x²/4 − y²/12 = 1**, a hyperbola with e = 2.

---

## 82.6 Identifying Conics and Systems
For Ax² + Cy² + Dx + Ey + F = 0 (no xy term):

| Condition | Conic |
|---|---|
| A = C (same sign) | circle |
| A, C same sign, A ≠ C | ellipse |
| A, C opposite signs | hyperbola |
| A = 0 or C = 0 (not both) | parabola |

![Summary of standard forms](assets/ch082-summary.svg)

**Example 82.11 (line meets circle).** Solve x² + y² = 25 and y = x + 1.
x² + (x + 1)² = 25 → 2x² + 2x − 24 = 0 → x² + x − 12 = 0 → x = 3 or −4.
Points **(3, 4) and (−4, −3)**. Check: 9 + 16 = 25 ✓.

**Example 82.12 (arch).** A tunnel is a half-ellipse 40 ft wide and 15 ft tall: x²/400 + y²/225 = 1. At 10 ft from the center the height is y = 15√(1 − 100/400) = 15·√0.75 ≈ 13.0 ft.

**Example 82.13 (orbits and navigation).** Planets move on ellipses with the Sun at one focus; Earth's orbit has e ≈ 0.017, nearly a circle. Hyperbolas model navigation: a ship that receives signals from two towers and knows the *difference* in arrival times (hence a constant difference of distances) lies on one branch of a hyperbola with the towers as foci. Two such hyperbolas intersect at the ship's position.

**Example 82.14 (whispering gallery).** Sound from one focus of an elliptical room reflects off the wall to the other focus, since every path F₁ → wall → F₂ has the same length 2a. A listener at the second focus hears a whisper from the first.

---

## Common Mistakes
1. Writing (x − h)² + (y − k)² = r instead of r².
2. Reading the center of (x + 4)² + (y − 1)² = 25 as (4, −1); it is **(−4, 1)**.
3. Using c² = a² + b² for an ellipse (that is for hyperbolas); for ellipses c² = a² − b².
4. Assuming a is always the larger denominator for a hyperbola; a² goes with the *positive* term.
5. Forgetting to add the completing-the-square numbers to both sides.
6. Using 4a for the latus rectum of an ellipse or hyperbola; it is 2b²/a there.
7. Mixing up which denominator is a²: for an ellipse it is the larger one; for a hyperbola it goes with the positive term.

---

## Practice Sets

### Level A — Skills
1. Give the center and radius: (x + 3)² + (y − 5)² = 49.
2. Rewrite x² + y² + 8x − 2y − 8 = 0 in standard form.
3. Write the circle with center (2, −3) passing through (5, 1), then find its point with x = 2 and y > 0.
4. Write the parabola with vertex at the origin and focus (0, −2).
5. Find the focus and directrix of y² = 12x.
6. For 4x² + 9y² = 36 find the vertices, foci and eccentricity.
7. For x²/25 − y²/144 = 1 find foci and asymptotes.
8. Identify each conic: (a) x² + y² − 4x = 0 (b) 3x² + 2y² = 6 (c) x² − y² = 1 (d) y = 2x² − 3.
9. Write the ellipse with vertices (±6, 0) and foci (±4, 0).
10. Write the hyperbola with vertices (±3, 0) and foci (±5, 0).

### Level B — Applications
11. A satellite dish is 6 ft wide and 1.5 ft deep. How far above the vertex is the focus?
12. For (x − 1)²/25 + (y + 2)²/9 = 1, give the center, vertices and foci.
13. A semi-elliptical tunnel is 40 ft wide and 15 ft tall at the center. Can a truck 16 ft wide and 12 ft tall pass if centered?
14. Find the intersections of x² + y² = 25 and y = x + 1.
15. Find the eccentricity of x²/25 + y²/9 = 1 and compare with a circle.
16. For 9x² − 16y² = 144 find the asymptotes and foci.

### Level C — Challenge
17. Derive the equation of the parabola with focus (0, p) and directrix y = −p.
18. Find the intersection points of x²/9 + y²/4 = 1 and y = x.
19. Show that x² + y² + Dx + Ey + F = 0 is a circle only if D² + E² − 4F > 0, and give its radius.
20. Put 4x² − y² − 8x + 4y − 4 = 0 in standard form and identify center, a, b, and foci.
21. For y² = −16x find the focus, directrix and length of the latus rectum.
22. For x² = 6y find the focus, directrix and latus rectum.
23. A parabola has vertex at the origin, symmetric about the x-axis, and passes through (2, −3). Find its equation.
24. For x²/25 + y²/16 = 1 find the foci, eccentricity, latus rectum and directrices.
25. For 4x² + y² = 16 find vertices, foci, eccentricity and latus rectum.
26. Find the ellipse with foci (±2, 0) and eccentricity 1/2.
27. For 9y² − 4x² = 36 find vertices, foci, eccentricity, latus rectum and asymptotes.
28. For x²/16 − y²/9 = 1 find the eccentricity, directrices and latus rectum.
29. Show that the rectangular hyperbola x² − y² = a² has eccentricity √2.
30. Find the equation of the conic with focus (1, 0), directrix x = 4 and e = 1/2.
31. A parabolic arch has a 10 m span and 3 m rise. Find its height 2 m from the centre line.
32. Find the points of the parabola y² = 8x whose distance from the focus is 6.
33. Find the parabola with vertex (1, 2) and focus (1, 5).
34. A point moves so that its distance from (4, 0) is twice its distance from the line x = 1. Identify its path.
35. Show that the latus rectum of x²/a² + y²/b² = 1 has length 2b²/a.
36. Find the circle through (0, 0), (4, 0) and (0, 6).

---

## Chapter Summary
- Circle: (x − h)² + (y − k)² = r². Complete the square to read center and radius.
- Parabola: distance to focus = distance to directrix; x² = 4py.
- Ellipse: sum of focal distances = 2a; x²/a² + y²/b² = 1, c² = a² − b².
- Hyperbola: difference of focal distances = 2a; x²/a² − y²/b² = 1, c² = a² + b², asymptotes y = ±(b/a)x.
- A line and a conic meet in 0, 1 or 2 points; solve by substitution.
- Parabola y² = 4ax: focus (a, 0), directrix x = −a, latus rectum 4a. Ellipse and hyperbola: latus rectum 2b²/a, directrices x = ±a/e, e = c/a.
- Unified definition PF = e·PM: e < 1 ellipse, e = 1 parabola, e > 1 hyperbola.

---

## Answer Key
1. Center (−3, 5), radius 7.
2. (x + 4)² + (y − 1)² = 25.
3. r² = 25: (x − 2)² + (y + 3)² = 25. At x = 2: (y + 3)² = 25 → y = 2 (positive). Point (2, 2).
4. 4p = −8: x² = −8y.
5. 4p = 12, p = 3: focus (3, 0), directrix x = −3.
6. x²/9 + y²/4 = 1: vertices (±3, 0), co-vertices (0, ±2), c = √5, foci (±√5, 0), e = √5/3 ≈ 0.745.
7. c = √(25 + 144) = 13: foci (±13, 0); asymptotes y = ±(12/5)x.
8. (a) circle (b) ellipse (c) hyperbola (d) parabola.
9. a = 6, c = 4, b² = 20: x²/36 + y²/20 = 1.
10. a = 3, c = 5, b² = 16: x²/9 − y²/16 = 1.
11. x² = 4py through (3, 1.5): 9 = 6p → p = 1.5 ft.
12. Center (1, −2); a = 5, b = 3, c = 4; vertices (6, −2) and (−4, −2); foci (5, −2) and (−3, −2).
13. At x = ±8: y = 15√(1 − 64/400) = 15√0.84 ≈ 13.75 ft > 12 ft. Yes, it fits.
14. (3, 4) and (−4, −3).
15. e = 4/5 = 0.8; a circle has e = 0, so this ellipse is noticeably stretched.
16. x²/16 − y²/9 = 1: asymptotes y = ±(3/4)x; c = 5, foci (±5, 0).
17. x² + (y − p)² = (y + p)² → x² + y² − 2py + p² = y² + 2py + p² → x² = 4py.
18. x²(1/9 + 1/4) = 1 → 13x²/36 = 1 → x = ±6/√13: points (6/√13, 6/√13) and (−6/√13, −6/√13) (≈ (1.66, 1.66), (−1.66, −1.66)).
19. Complete squares: (x + D/2)² + (y + E/2)² = (D² + E² − 4F)/4. The right side must be positive; radius = √(D² + E² − 4F)/2.
20. 4(x − 1)² − 4 − [(y − 2)² − 4] = 4 → 4(x − 1)² − (y − 2)² = 4 → (x − 1)² − (y − 2)²/4 = 1. Hyperbola, center (1, 2), a = 1, b = 2, c = √5, foci (1 ± √5, 2).
21. 4a = 16, a = 4: focus (−4, 0), directrix x = 4, latus rectum 16.
22. 4a = 6, a = 3/2: focus (0, 3/2), directrix y = −3/2, latus rectum 6.
23. y² = (9/2)x (a = 9/8).
24. a = 5, b = 4, c = 3: foci (±3, 0), e = 3/5, latus rectum 32/5, directrices x = ±25/3.
25. x²/4 + y²/16 = 1: vertices (0, ±4), foci (0, ±2√3), e = √3/2, latus rectum 2.
26. x²/16 + y²/12 = 1.
27. y²/4 − x²/9 = 1: vertices (0, ±2), foci (0, ±√13), e = √13/2, latus rectum 9, asymptotes y = ±(2/3)x.
28. e = 5/4, directrices x = ±16/5, latus rectum 9/2.
29. a = b, c² = 2a², e = c/a = √2.
30. x²/4 + y²/3 = 1.
31. y = 3 − (12/25)x²; at x = 2, y = 2.52 m.
32. x + 2 = 6 → x = 4, y = ±4√2: (4, 4√2) and (4, −4√2).
33. a = 3 and it opens up: (x − 1)² = 12(y − 2).
34. 3x² − y² = 12, i.e. x²/4 − y²/12 = 1: a hyperbola with e = 2.
35. At x = c the equation gives y² = b²(1 − c²/a²) = b²(a² − c²)/a² = b⁴/a², so each end has |y| = b²/a and the chord is 2b²/a.
36. Center is where the perpendicular bisectors meet, (2, 3); r² = 4 + 9 = 13: (x − 2)² + (y − 3)² = 13.
