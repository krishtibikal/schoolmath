# Chapter 103 — Applications of Integration
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Set up a definite integral as a limit of "slice and add" (Riemann) sums for area, volume and accumulation.
- Find the area under a curve and bounded by ordinates (also called "area bounded by the curve, the x-axis and the lines x = a, x = b").
- Find the area between two curves, integrating with respect to x (vertical strips) or y (horizontal strips).
- Derive and use the areas of a circle, an ellipse and a parabolic region by integration.
- Find the area of a triangle or polygon by integrating the equations of its sides.
- Find volumes of solids of revolution with the disk, washer and shell methods; derive the volumes of a cone and a sphere.
- Find volumes of solids with known cross sections.
- Compute the average value of a function and apply the Mean Value Theorem for Integrals.
- Interpret ∫ rate dt as net change; distinguish displacement from total distance.
- (BC) Compute arc length.

## Vocabulary
**accumulation**, **net change**, **area under a curve** (area bounded by ordinates), **area between curves**, **vertical strip** (elementary strip), **horizontal strip**, **solid of revolution**, **disk method**, **washer method**, **shell method**, **cross section**, **average (mean) value**, **displacement**, **total distance**, **integrand**, **representative slice**, **latus rectum**, **arc length**, **symmetry**.

---

## 103.1 The Big Idea: Slice, Approximate, Add, Take the Limit
Every application in this chapter follows the same four steps.

1. **Slice** the quantity into thin pieces of width dx (or dy, or dt).
2. **Approximate** one piece by a simple shape (rectangle, disk, washer, shell…).
3. **Add** all pieces: a Riemann sum Σ (size of piece).
4. **Take the limit** as the pieces get thinner: the sum becomes ∫ (size of piece) dx.

**Why it works:** The definite integral ∫ₐᵇ f(x) dx is *defined* as the limit of Σ f(xᵢ*)Δx. Anything that can be chopped into pieces whose sizes look like f(x)·dx can therefore be computed by integrating. The Fundamental Theorem of Calculus (Chapter 102) then evaluates the integral with an antiderivative: ∫ₐᵇ f(x) dx = F(b) − F(a).

![Slice and add: 6 rectangles under y = x²](assets/ch103-riemann.svg)

In the picture, six right-endpoint rectangles of width 0.5 add up to 0.5(0.25 + 1 + 2.25 + 4 + 6.25 + 9) = 11.375, too big, because the curve is increasing. Making the slices thinner squeezes the sum down to the exact area 9. (A left-endpoint sum would be 6.875, too small; the exact value is trapped between them.)

**Net change:** If F′(t) = r(t) is a rate, then F(b) − F(a) = ∫ₐᵇ r(t) dt. The integral of a rate is the **net change** of the quantity.

---

## 103.2 Area Under a Curve
For f(x) ≥ 0 on [a, b], the region bounded by the curve y = f(x), the x-axis and the lines x = a and x = b (the **ordinates**) has area

**A = ∫ₐᵇ y dx = ∫ₐᵇ f(x) dx.**

**Why it works:** A vertical strip at x has height y and width dx, so area y·dx. If the curve is partly below the x-axis, those parts give *negative* integrals; the geometric area uses **|f(x)|**, so split at the zeros of f.

Similarly, the area bounded by x = g(y), the y-axis and the lines y = c, y = d is **A = ∫_c^d x dy** (horizontal strips).

**Example 103.1.** Area under y = x² from x = 1 to x = 3: A = ∫₁³ x² dx = [x³/3]₁³ = 9 − 1/3 = **26/3**.

**Example 103.2 — A region split by the axis.** Area bounded by y = x³ − 4x = x(x − 2)(x + 2) and the x-axis. The graph crosses the axis at −2, 0, 2: above the axis on [−2, 0], below on [0, 2].
A = ∫₋₂⁰ (x³ − 4x) dx + ∫₀² (4x − x³) dx = [x⁴/4 − 2x²]₋₂⁰ + [2x² − x⁴/4]₀² = 4 + 4 = **8**.
(A single ∫₋₂² (x³ − 4x) dx = 0 would be wrong: signed areas cancel.)

**Example 103.3 (using the symmetry shortcut).** For odd functions ∫₋ₐᵃ f = 0 but for the *area* we can double the half: the area of Example 103.2 equals 2∫₀² (4x − x³) dx = 2·4 = 8, since the graph is symmetric about the origin.

**Example 103.4 — Modulus functions.** Find the area between y = |x + 1| and the x-axis from x = −3 to x = 3.
|x + 1| = −(x + 1) for x < −1 and x + 1 for x ≥ −1.
A = ∫₋₃⁻¹ −(x + 1) dx + ∫₋₁³ (x + 1) dx = [−x²/2 − x]₋₃⁻¹ + [x²/2 + x]₋₁³ = 2 + 8 = **10**.
(Check geometrically: two right triangles with legs 2, 2 and 4, 4: ½·2·2 + ½·4·4 = 2 + 8 ✓.)

---

## 103.3 Area Between Two Curves

If f(x) ≥ g(x) on [a, b], the area between the curves is

**A = ∫ₐᵇ [f(x) − g(x)] dx = ∫ (top − bottom) dx.**

**Why it works:** A vertical strip at x has height f(x) − g(x) and width dx, so its area is [f(x) − g(x)] dx.

**Procedure **
1. Sketch the curves and find their intersection points (solve the two equations together).
2. Decide which curve is on top (or on the right) over each interval; test one point.
3. Choose vertical or horizontal strips so that the "top" and "bottom" (or "right" and "left") do not change within a single integral.
4. Integrate and evaluate.

**Example 103.5 — Region between a line and a parabola.** Find the area bounded by y = x + 2 and y = x².
- *Intersections:* x² = x + 2 → (x − 2)(x + 1) = 0 → x = −1, 2.
- *Which is on top?* At x = 0: line = 2, parabola = 0, so the line is the top curve.
- *Integrate:* A = ∫₋₁² (x + 2 − x²) dx = [x²/2 + 2x − x³/3]₋₁² = (2 + 4 − 8/3) − (1/2 − 2 + 1/3) = 10/3 + 7/6 = **9/2**.

![Area between two curves](assets/ch103-area-between.svg)

*Shortcut:* For a parabola y = ax² + bx + c and a line meeting it at x = α and β, the area is |a|(β − α)³/6. Here |a| = 1 and (2 − (−1))³/6 = 27/6 = 9/2 ✓.

**Example 103.6 — Curves that cross.** Find the total area between y = sin x and y = cos x on [0, 2π]. They meet where sin x = cos x, i.e. x = π/4 and 5π/4. Test x = π/2: sin = 1 > cos = 0, so on (π/4, 5π/4) the sine curve is on top; outside that interval cosine is on top. So
A = ∫₀^(π/4) (cos x − sin x) dx + ∫_(π/4)^(5π/4) (sin x − cos x) dx + ∫_(5π/4)^(2π) (cos x − sin x) dx
 = (√2 − 1) + 2√2 + (√2 − 1) = **4√2 − 2 ≈ 3.657**.
(Check the middle: [−cos x − sin x] from π/4 to 5π/4 = (√2/2 + √2/2) − (−√2/2 − √2/2) = 2√2.)

![Curves that cross: split the integral](assets/ch103-crossing.svg)

**Integrating with respect to y (horizontal strips).** Sometimes the region is simpler described by horizontal slices: A = ∫ (right − left) dy.

**Example 103.7.** Region between x = y² and x = 6 − y. Intersections: y² = 6 − y → y = −3, 2. Right curve is x = 6 − y, left is x = y².
A = ∫₋₃² (6 − y − y²) dy = [6y − y²/2 − y³/3]₋₃² = **125/6**.
With vertical strips, this region would need *three* integrals (the lower boundary switches branches of the parabola); horizontal strips need just one. **Choose the direction that gives one formula.**

**Example 103.8 — Two parabolas (classic).** Find the area enclosed by y² = 4x and x² = 4y.
Intersections: y = x²/4 → x⁴/16 = 4x → x(x³ − 64) = 0 → x = 0, 4 → points (0, 0), (4, 4). On [0, 4] the upper curve is y = 2√x, the lower y = x²/4.
A = ∫₀⁴ (2√x − x²/4) dx = [4x^(3/2)/3 − x³/12]₀⁴ = 32/3 − 16/3 = **16/3**.

**Example 103.9 — Area of a triangle by integration.** Find the area of the triangle with vertices (1, 0), (2, 2), (3, 1).
Side from (1, 0) to (2, 2): y = 2(x − 1). Side (2, 2) to (3, 1): y = 4 − x. Side (1, 0) to (3, 1): y = (x − 1)/2.
A = ∫₁² [2(x − 1) − (x − 1)/2] dx + ∫₂³ [(4 − x) − (x − 1)/2] dx = 3/4 + 3/4 = **3/2**.
(Check with the shoelace formula: ½|1(2 − 1) + 2(1 − 0) + 3(0 − 2)| = 3/2 ✓.)

**Example 103.10 — Region bounded by a modulus curve.** Find the area of {(x, y) : x² ≤ y ≤ |x|}.

- Intersections: the parabola and the V meet at x = −1, 0, 1.
- Symmetry: A = 2∫₀¹ (x − x²) dx = 2(1/2 − 1/3) = **1/3**.

---

## 103.4 Areas of the Circle, Ellipse and Parabolic Regions

### The circle
The circle x² + y² = r² has upper half y = √(r² − x²). By symmetry the area is four times the first-quadrant area:

**A = 4∫₀ʳ √(r² − x²) dx.**

Use the standard integral ∫ √(r² − x²) dx = (x/2)√(r² − x²) + (r²/2) sin⁻¹(x/r). At x = r the first term is 0 and sin⁻¹(1) = π/2, so ∫₀ʳ √(r² − x²) dx = (r²/2)(π/2) = πr²/4, and **A = πr²** ✓.
(Alternative: substitute x = r sin θ; the integral becomes r²∫₀^(π/2) cos²θ dθ = πr²/4.)

![Circle area by integration](assets/ch103-circle.svg)

**Example 103.11.** The area enclosed by x² + y² = 16 is 4∫₀⁴ √(16 − x²) dx = 4·(16/2)(π/2) = **16π**.

### The ellipse
For x²/a² + y²/b² = 1, solve y = (b/a)√(a² − x²). Then

**A = 4∫₀ᵃ (b/a)√(a² − x²) dx = 4(b/a)(πa²/4) = πab.**

(An ellipse is a circle stretched by the factor b/a in the y-direction, so its area is stretched by the same factor: πa²·(b/a) = πab.)

![Ellipse area](assets/ch103-ellipse.svg)

**Example 103.12.** x²/25 + y²/9 = 1 has a = 5, b = 3: A = π·5·3 = **15π**.

### The parabolic region
The parabola y² = 4ax and its **latus rectum** x = a (the chord through the focus perpendicular to the axis) bound a region of area

A = 2∫₀ᵃ 2√(a x) dx = 4√a · (2/3)a^(3/2) = **8a²/3.**

**Example 103.13.** Find the area cut off from y² = 8x by its latus rectum.

- For y² = 8x we have a = 2.
- The region cut off by the latus rectum x = 2 has area 8·4/3 = **32/3**.
- Note: the figure shows y² = 4x cut by x = 4, which is a different chord: A = 2∫₀⁴ 2√x dx = 64/3.

![Parabolic region](assets/ch103-parabola-area.svg)

**Example 103.14 — Part of a disc cut by a line.** Find the area of the smaller region bounded by x² + y² = 4 and the line x + y = 2.
They meet at (2, 0) and (0, 2). In the first quadrant, circle y = √(4 − x²) is above the line y = 2 − x.
A = ∫₀² [√(4 − x²) − (2 − x)] dx = π − 2 (quarter disc π minus triangle 2) = **π − 2 ≈ 1.1416**.

**Example 103.15 — Sector region.** Area in the first quadrant bounded by x² + y² = 4, the line y = x/√3 and the y-axis. The line meets the circle at (√3, 1).
A = ∫₀^√3 [√(4 − x²) − x/√3] dx = [(x/2)√(4 − x²) + 2 sin⁻¹(x/2)]₀^√3 − [x²/(2√3)]₀^√3
 = (√3/2 + 2π/3) − √3/2 = **2π/3**. (This is the sector of angle π/3 and radius 2: ½r²θ = ½·4·π/3 ✓.)

---

## 103.5 Volumes of Solids of Revolution

When a region is spun around a line, it sweeps out a **solid of revolution**.

### The Disk Method
Spin the region between y = f(x) and the x-axis around the x-axis. A slice perpendicular to the axis is a **disk** of radius f(x):

**V = ∫ₐᵇ π [f(x)]² dx.**

**Why it works:** Volume of a thin cylinder = (area of circle) × thickness = π r² dx.

**Example 103.16.** Rotate y = √x on [0, 4] about the x-axis.
V = π ∫₀⁴ x dx = π·x²/2 |₀⁴ = **8π**.

![Disk method](assets/ch103-disk.svg)

**Example 103.17 — Volume of a cone.** The segment y = (r/h)x, 0 ≤ x ≤ h, rotated about the x-axis gives a cone of base radius r and height h.
V = π ∫₀ʰ (r²/h²)x² dx = π(r²/h²)(h³/3) = **⅓πr²h** ✓.

**Example 103.18 — Volume of a sphere.** Rotate the semicircle y = √(r² − x²) about the x-axis:
V = π ∫₋ᵣʳ (r² − x²) dx = π[r²x − x³/3]₋ᵣʳ = π(2r³ − 2r³/3) = **⁴⁄₃πr³** ✓.

### The Washer Method
If the region does not touch the axis of rotation, each slice is a **washer** (a disk with a hole), with outer radius R and inner radius r:

**V = ∫ₐᵇ π (R² − r²) dx.**

**Example 103.19.** Region between y = x and y = x² on [0, 1], rotated about the x-axis. Outer radius R = x, inner r = x².
V = π ∫₀¹ (x² − x⁴) dx = π(1/3 − 1/5) = **2π/15**.

![Washer method](assets/ch103-washer.svg)

**Rotating about a line other than an axis.** Measure R and r as distances to the axis of rotation. For rotation about y = k, a curve y = f(x) has radius |f(x) − k|.

**Example 103.20.** Region between y = x² and y = 4, rotated about y = 5. Distances to y = 5: R = 5 − x² (farther), r = 5 − 4 = 1.
V = π ∫₋₂² [(5 − x²)² − 1] dx = π ∫₋₂² (24 − 10x² + x⁴) dx = 2π(48 − 80/3 + 32/5) = **832π/15**.

### The Shell Method
Rotating about the **y-axis** with vertical strips can be easier with **cylindrical shells**. A thin strip at distance x from the axis, of height h(x), sweeps out a shell with circumference 2πx, height h(x), thickness dx:

**V = ∫ₐᵇ 2π · (radius) · (height) dx = ∫ₐᵇ 2π x h(x) dx.**

**Why it works:** Unroll a shell into a thin rectangle: length 2πx, width h, thickness dx. Volume = 2πx·h·dx.

**Example 103.21.** Region under y = x² on [0, 2] rotated about the y-axis.
V = 2π ∫₀² x·x² dx = 2π·x⁴/4 |₀² = **8π**.

![Shell method](assets/ch103-shell.svg)

**Example 103.22 — Same solid, two methods.** Rotate the region between y = x and y = x² (0 ≤ x ≤ 1) about the **y-axis**.
*Shells:* V = 2π ∫₀¹ x(x − x²) dx = 2π(1/3 − 1/4) = **π/6**.
*Washers (in y):* for y between 0 and 1 the region lies between x = y (left) and x = √y (right), so R = √y, r = y: V = π∫₀¹ (y − y²) dy = π(1/2 − 1/3) = **π/6** ✓. Two methods, one answer: a great self-check.

**Example 103.23 — A torus (Pappus).** Rotate the disc (x − 3)² + y² ≤ 1 about the y-axis. With shells, height = 2√(1 − (x − 3)²):
V = 2π ∫₂⁴ x · 2√(1 − (x − 3)²) dx. Put u = x − 3: = 4π ∫₋₁¹ (u + 3)√(1 − u²) du = 4π(0 + 3·π/2) = **6π²** ≈ 59.2.
*Pappus's theorem check:* area of disc (π) × distance travelled by its centroid (2π·3) = 6π² ✓.

**Choosing a method:** Use disks/washers when slices are *perpendicular* to the axis of rotation; use shells when strips are *parallel* to it.

---

## 103.6 Solids with Known Cross Sections
Sometimes a solid is built over a base region, and every slice perpendicular to the x-axis has the same shape (square, semicircle, equilateral triangle…) scaled to the base. If A(x) is the cross-section area,

**V = ∫ₐᵇ A(x) dx.**

Useful areas: square of side s: s²; semicircle with diameter s: πs²/8; equilateral triangle of side s: (√3/4)s²; isosceles right triangle with leg s: s²/2.

**Example 103.24.** The base is the region under y = √x on [0, 4].

- Cross sections perpendicular to the x-axis are squares.
- Side s = √x, so A(x) = x. V = ∫₀⁴ x dx = **8**.

![Square cross sections](assets/ch103-cross-sections.svg)

**Example 103.25.** The base is the disk x² + y² ≤ 1, and cross sections perpendicular to the x-axis are semicircles with diameter across the base.

- Diameter s = 2√(1 − x²), so A = (π/8)·4(1 − x²) = (π/2)(1 − x²).
- V = ∫₋₁¹ (π/2)(1 − x²) dx = **2π/3**.

**Example 103.26.** Same base, equilateral-triangle cross sections: side s = 2√(1 − x²), A = (√3/4)·4(1 − x²) = √3(1 − x²), V = √3 · (4/3) = **4√3/3 ≈ 2.309**.

---

## 103.7 Average Value of a Function
The **average value** of f on [a, b] is

**f_avg = (1/(b − a)) ∫ₐᵇ f(x) dx.**

**Why it works:** The average of n numbers is their sum divided by n. Averaging f at n equally spaced points gives (Σ f(xᵢ))/n = (1/(b − a)) Σ f(xᵢ)Δx, which tends to the formula above.

**Example 103.27.** f(x) = x² on [0, 3]:

- ∫₀³ x² dx = 9, so f_avg = 9/3 = **3**.
- The rectangle of height 3 over [0, 3] has the same area as the region under the curve.

![Average value](assets/ch103-average-value.svg)

**Mean Value Theorem for Integrals:** If f is continuous on [a, b], there is a number c in [a, b] with f(c) = f_avg. In Example 103.27, c² = 3 gives c = √3 ≈ 1.73.

**Example 103.28 (temperature).** T(t) = 60 + 20 sin(πt/12) for 0 ≤ t ≤ 12. Average: (1/12)[720 + 20·(12/π)·2] = 60 + 40/π ≈ **72.7 °F**.

---

## 103.8 Accumulation, Displacement and Distance

If v(t) is velocity, then
- **Displacement** (net change in position) = ∫ₐᵇ v(t) dt.
- **Total distance** = ∫ₐᵇ |v(t)| dt.
- Final position = initial position + ∫ v(t) dt.

**Example 103.29.** v(t) = t² − 4t + 3 = (t − 1)(t − 3) on [0, 3].
- ∫₀¹ v dt = 4/3 (moving right); ∫₁³ v dt = −4/3 (moving left).
- **Displacement** = **0** (back at the start); **total distance** = **8/3**.

![Velocity, displacement and distance](assets/ch103-velocity.svg)

**Example 103.30 (rates in and out).** Water enters a tank at r(t) = 12 − 2t gallons per minute (0 ≤ t ≤ 10), and the tank starts with 50 gallons.

- Accumulate: W(t) = 50 + 12t − t².
- At t = 10: **70 gallons**.
- Maximum: the amount is largest when the rate is zero (t = 6): W(6) = **86 gallons**.

---

## 103.9 (BC) Arc Length
Chop a curve into tiny straight pieces. A piece with horizontal run dx and vertical rise dy has length √(dx² + dy²) = √(1 + (dy/dx)²) dx. Adding:

**L = ∫ₐᵇ √(1 + [f′(x)]²) dx**  (for a smooth curve y = f(x)).
For a curve x = g(y): L = ∫ √(1 + [g′(y)]²) dy.

![Arc length from tiny hypotenuses](assets/ch103-arclength.svg)

**Example 103.31.** y = (2/3)x^(3/2) on [0, 3]: f′ = √x, L = ∫₀³ √(1 + x) dx = (2/3)(1 + x)^(3/2) |₀³ = (2/3)(8 − 1) = **14/3**.

**Example 103.32 (a circle's circumference).** The upper semicircle y = √(r² − x²) has y′ = −x/√(r² − x²), so √(1 + y′²) = r/√(r² − x²), and L = ∫₋ᵣʳ r/√(r² − x²) dx = r[sin⁻¹(x/r)]₋ᵣʳ = πr; the full circle is **2πr** ✓.

**Example 103.33.** The catenary y = cosh x on [0, 1]: 1 + sinh²x = cosh²x, so L = ∫₀¹ cosh x dx = sinh 1 ≈ **1.1752**.

---

## Common Mistakes
1. Using signed area when the curves cross (or when the function changes sign) — split at the crossings, or integrate |f − g|.
2. Writing π(R − r)² instead of π(R² − r²) for washers.
3. Forgetting π, or squaring only part of the radius (π(f(x))² — square the *whole* radius).
4. Measuring radius from the x-axis when rotating about another line like y = 5.
5. Using shells with the wrong variable: with shells about the y-axis, integrate in x with radius x; mixing x and y gives nonsense.
6. Confusing displacement with total distance.
7. Dividing by the wrong length for the average value: it is b − a, not b.
8. Not sketching: a region that looks simple in vertical strips may need three integrals, but only one in horizontal strips.
9. Forgetting to double (or quadruple) the integral when using symmetry only for *area*, or using symmetry for an integral of an odd function.
10. Arc length: omitting the "1 +" or the square root, i.e. integrating f′ instead of √(1 + f′²).

---

## Practice Sets

### Level A — Skills
1. Find the area bounded by y = x² and y = 4.
2. Find the area bounded by y = √x and y = x².
3. Find the area between y = cos x and y = sin x from x = 0 to x = π/4.
4. Find the area bounded by y = eˣ, y = 1, and x = ln 3.
5. Find the total area bounded by y = x³ − x and the x-axis.
6. Find the area under y = x² from x = 1 to x = 3.
7. Use integration to find the area enclosed by the circle x² + y² = 16.
8. Find the area enclosed by the ellipse x²/25 + y²/9 = 1.
9. Rotate y = x² on [0, 2] about the x-axis. Find the volume by the disk method.
10. The region between y = x² and y = 4 is rotated about the x-axis. Find the volume (washers).
11. The region under y = √x on [0, 4] is rotated about the y-axis. Find the volume with shells.
12. Find the average value of f(x) = sin x on [0, π].
13. Find the average value of f(x) = 3x² − 2x on [1, 3].
14. Find the area between y = |x + 1| and the x-axis from x = −3 to x = 3.
15. Find the area of the region bounded by the parabola y² = 8x and its latus rectum.
16. Find the length of y = (2/3)x^(3/2) from x = 0 to x = 3 (BC).

### Level B — Applications
17. A solid has base the region between y = x² and y = 4. Cross sections perpendicular to the x-axis are squares. Find its volume.
18. A particle has velocity v(t) = t² − 6t + 8 for 0 ≤ t ≤ 5. Find the displacement and the total distance.
19. Water flows into a tank at r(t) = 12 − 2t gal/min for 0 ≤ t ≤ 10; the tank begins with 50 gal. How much is in the tank at t = 10, and what is the maximum amount?
20. The region under y = x³ on [0, 2] is rotated (a) about the x-axis, (b) about the y-axis. Find both volumes.
21. The region between y = x² and y = 4 is rotated about the line y = −1. Find the volume.
22. Find the average value of f(x) = 1/x on [1, e²].
23. Find the area enclosed by y² = 4x and x² = 4y.
24. Find the area of the triangle with vertices (1, 0), (2, 2), (3, 1) using integration.
25. Find the area of the smaller region bounded by x² + y² = 4 and x + y = 2.
26. Find the area of {(x, y) : x² ≤ y ≤ |x|}.
27. Find the total area between y = sin x and y = cos x on [0, π/2].
28. Rotate the line y = x/2, 0 ≤ x ≤ 6, about the x-axis and compute the volume of the cone, checking with ⅓πr²h.
29. The base of a solid is the disk x² + y² ≤ 1; cross sections perpendicular to the x-axis are equilateral triangles. Find the volume.
30. (BC) Find the length of the curve y = x^(3/2) from x = 0 to x = 1, and the length of y = cosh x on [0, 1].

### Level C — Challenge / HOTS
31. For which k > 0 does the region between y = x² and y = kx have area 36?
32. For f(x) = x³ on [0, 2], find the average value and the value c guaranteed by the Mean Value Theorem for Integrals.
33. The region between y = x and y = x² is rotated about the y-axis. Find the volume using shells and check it with washers.
34. Rotate the semicircle y = √(r² − x²) about the x-axis and derive the volume of a sphere of radius r.
35. A horizontal line y = c divides the region between y = x² and y = 4 into two regions of equal area. Find c.
36. Show that the area of the ellipse x²/a² + y²/b² = 1 is πab, and find the area between the ellipse x²/4 + y²/1 = 1 and the circle x² + y² = 1.
37. Rotate the disc (x − 3)² + y² ≤ 1 about the y-axis. Find the volume of the torus and verify with Pappus's theorem.
38. Prove that the parabola y² = 4ax cuts off, with its latus rectum, a region of area 8a²/3, and that this area is two-thirds of the rectangle that encloses it.
39. Region R lies between y = 0 and y = 1/(1 + x²) for x ≥ 0. Find the volume when R is rotated about the x-axis (improper integral).
40. A function f has average value 5 on [0, 4] and 9 on [4, 6]. Find its average value on [0, 6].

---

## Chapter Summary
- Net change of a quantity = ∫ (its rate). Slice, approximate, add, take the limit.
- Area under a curve: ∫ |y| dx (split where y changes sign); area between curves: ∫ (top − bottom) dx or ∫ (right − left) dy.
- Circle πr², ellipse πab (from 4∫₀ᵃ y dx), parabolic region 8a²/3 (latus rectum), two parabolas y² = 4x, x² = 4y: 16/3.
- Disks: V = ∫ π r² dx; washers: V = ∫ π (R² − r²) dx; shells: V = ∫ 2π (radius)(height) dx. Cone ⅓πr²h, sphere ⁴⁄₃πr³.
- Known cross sections: V = ∫ A(x) dx.
- Average value: (1/(b − a)) ∫ f; MVT for integrals gives f(c) = f_avg.
- Displacement = ∫ v dt; total distance = ∫ |v| dt.
- (BC) Arc length: ∫ √(1 + (f′)²) dx.

---

## Answer Key
1. 32/3
2. 1/3
3. √2 − 1 ≈ 0.414
4. 2 − ln 3 ≈ 0.901
5. 1/2 (area = 2∫₀¹ (x − x³) dx = 2·¼)
6. 26/3
7. 4∫₀⁴ √(16 − x²) dx = 4·(16/2)(π/2) = 16π
8. y = (3/5)√(25 − x²); A = 4·(3/5)(25π/4) = 15π
9. 32π/5
10. 256π/5
11. 128π/5
12. 2/π ≈ 0.637
13. 9
14. 10
15. a = 2, A = 8a²/3 = 32/3
16. 14/3
17. 512/15 (side 4 − x², V = ∫₋₂² (4 − x²)² dx)
18. Displacement 20/3; total distance 28/3 (v changes sign at t = 2 and t = 4: 20/3 + 4/3 + 4/3)
19. 70 gal at t = 10; maximum 86 gal at t = 6
20. (a) 128π/7 (b) 64π/5
21. 1088π/15 (R = 5, r = x² + 1)
22. 2/(e² − 1) ≈ 0.313
23. 16/3
24. 3/2
25. π − 2
26. 1/3
27. 2(√2 − 1) ≈ 0.828
28. V = π∫₀⁶ x²/4 dx = π·(216/12) = 18π; cone r = 3, h = 6: ⅓π·9·6 = 18π ✓
29. 4√3/3 ≈ 2.309
30. (13√13 − 8)/27 ≈ 1.440 (L = ∫₀¹ √(1 + 9x/4) dx); sinh 1 ≈ 1.1752
31. k = 6 (area = k³/6)
32. Average = 2; c = ∛2 ≈ 1.26
33. π/6 by shells, π/6 by washers (R = √y, r = y)
34. V = π ∫₋ᵣʳ (r² − x²) dx = π(2r³ − 2r³/3) = 4πr³/3
35. Area above c = ∫_c^4 2√y dy = (4/3)(8 − c^(3/2)); set equal to 16/3: c^(3/2) = 4, c = 4^(2/3) = 2∛2 ≈ 2.52
36. A = 4∫₀ᵃ (b/a)√(a² − x²) dx = 4(b/a)(πa²/4) = πab. Ellipse (a = 2, b = 1): 2π; circle: π; area between = 2π − π = π
37. V = 6π² ≈ 59.22; Pappus: π·(2π·3) = 6π² ✓
38. A = 2∫₀ᵃ 2√(ax) dx = 8a²/3; the enclosing rectangle is a × 4a... width a, height 4a (from y = −2a to 2a), area 4a²; ratio (8a²/3)/(4a²) = 2/3 ✓
39. V = π∫₀^∞ dx/(1 + x²)² = π·(π/4) = π²/4 (use x = tan θ: ∫ cos²θ dθ from 0 to π/2 = π/4)
40. Total integral = 5·4 + 9·2 = 38; average = 38/6 = 19/3 ≈ 6.33
