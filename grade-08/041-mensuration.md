# Chapter 41 — Mensuration: Areas of Trapezium and Surface Areas
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Derive and use the **area of a trapezium** (US: trapezoid), A = ½(a + b)h.
- Find the area of a **general quadrilateral** and of a **polygon** by decomposition into triangles and trapezia.
- Find the area of a **rhombus** and a **kite** from the diagonals.
- Find the **total surface area (TSA)** and **lateral/curved surface area (LSA/CSA)** of a cube, cuboid and cylinder.
- Convert between **volume** and **capacity** units and solve word problems.

## Vocabulary
- **Trapezium** — a quadrilateral with one pair of parallel sides (U.S. "trapezoid"). **Height** — the perpendicular distance between them.
- **Diagonal** — a segment joining non-adjacent vertices. **Offset (perpendicular)** — a perpendicular from a vertex to a diagonal.
- **Lateral (curved) surface area** — area of the sides only, without top and bottom.
- **Total surface area** — sum of the areas of all faces.
- **Capacity** — the volume a container holds, in litres (L) or millilitres (mL).
- **Additional terms:** "trapezium" = U.S. "trapezoid"; surface-area word problems use π = 22/7 unless told otherwise.

## 41.1 Area of a trapezium

Two copies of a trapezium with parallel sides a and b and height h fit together into a parallelogram with base a + b and height h. So the trapezium has half that area.

![Two trapezia form a parallelogram](assets/ch041-trapezium.svg)

> **A = ½ (a + b) h**

**Example 41.1.** a = 8 cm, b = 12 cm, h = 5 cm: A = ½(20)(5) = 50 cm².

**Example 41.2.** Parallel sides 15 cm and 25 cm, height 8 cm: A = ½(40)(8) = 160 cm².

**Alternative proof.** A diagonal splits the trapezium into two triangles with the same height h: ½ah + ½bh = ½(a + b)h.

**Example 41.3 (finding h).** Area 360 m², parallel sides 20 m and 25 m: ½(45)h = 360, h = 16 m.

**Example 41.4 (isosceles trapezium).** Parallel sides 10 and 24, legs 25.

- The overhang on each side is (24 − 10)/2 = 7. Height = √(25² − 7²) = √576 = 24.
- Area = ½(34)(24) = 408.

**Example 41.5 (canal).** Cross-section is a trapezium with top width 10 m, bottom width 6 m, depth 2.5 m: area = ½(16)(2.5) = 20 m². A 100 m length holds 2 000 m³ of water.

## 41.2 Area of a general quadrilateral

Draw a diagonal d and the perpendiculars h₁, h₂ to it from the other two vertices. The quadrilateral is two triangles:

> **A = ½ d (h₁ + h₂)**

![Quadrilateral ABCD with diagonal AC and offsets h₁, h₂](assets/ch041-quad.svg)

**Example 41.6.** d = 12, h₁ = 5, h₂ = 7: A = ½ · 12 · 12 = 72 square units.

**Example 41.7.** d = 20 m, offsets 6 m and 9 m: A = ½(20)(15) = 150 m².

## 41.3 Polygons by decomposition

Split any polygon into triangles (and trapezia). Find each area and add. Choose diagonals so that heights are easy to measure.

![A hexagon decomposed into triangles](assets/ch041-polygon.svg)

**Example 41.8.** A field ABCD has diagonal AC = 30 m, and the perpendiculars from B and D to AC measure 12 m and 18 m: A = ½ · 30 · 30 = 450 m².

## 41.4 Rhombus and kite

The diagonals of a rhombus bisect each other at right angles, forming four congruent right triangles with legs d₁/2 and d₂/2:

> **A = ½ d₁ d₂**

The same formula holds for a kite (the axis diagonal and the other one are perpendicular).

![Rhombus and kite with diagonals](assets/ch041-rhombus.svg)

**Example 41.9.** Diagonals 16 cm and 12 cm: A = ½(16)(12) = 96 cm². Side = √(8² + 6²) = 10 cm; perimeter 40 cm.

**Example 41.10.** Area 120 cm², one diagonal 24 cm: other = 2 · 120 / 24 = 10 cm; side = √(12² + 5²) = 13 cm.

**Example 41.11.** A rhombus has side 20 m and one diagonal 32 m. Half the other diagonal = √(400 − 256) = 12, so d₂ = 24 and the area = ½(32)(24) = 384 m².

## 41.5 Surface area of solids

**Cube** (edge s): TSA = 6s², LSA = 4s².

**Cuboid** (l × w × h): TSA = 2(lw + lh + wh); LSA = 2h(l + w).

![Net of a cuboid with six rectangles](assets/ch041-cuboid-net.svg)

**Cylinder** (radius r, height h): the curved surface unrolls into a rectangle of length 2πr and width h.

> **CSA = 2πrh, TSA = 2πr(r + h)**

![A cylinder and its unrolled curved surface](assets/ch041-cylinder.svg)

**Example 41.12.** Cube of side 6 cm: TSA = 216 cm², LSA = 144 cm².

**Example 41.13.** Cuboid 8 × 5 × 4: TSA = 2(40 + 32 + 20) = 184; LSA = 2 · 4 · 13 = 104.

**Example 41.14.** Cylinder r = 7, h = 15 (π = 22/7): CSA = 2 · 22/7 · 7 · 15 = 660; TSA = 660 + 2 · 22/7 · 49 = 660 + 308 = 968.

**Example 41.15 (painting walls).** A room 6 m × 5 m × 3 m. Four walls: 2 · 3 · 11 = 66 m².

- Less a door (2 m²) and a window (3 m²): 61 m².
- At ₹12 per m²: ₹732.

**Example 41.16 (roller).** A roller has diameter 84 cm and length 120 cm.

- In one revolution it covers CSA = 2 · 22/7 · 42 · 120 = 31 680 cm².
- In 500 revolutions: 15 840 000 cm² = 1 584 m².

**Example 41.17 (open tank).** 2 m × 1.5 m × 1 m without a lid: surface = lw + 2h(l + w) = 3 + 2(3.5) = 10 m².

**Example 41.18 (solving for h).** Closed cylinder, r = 7, TSA 1 540: 2 · 22/7 · 7 (7 + h) = 44(7 + h) = 1 540, so 7 + h = 35, h = 28.

**Scaling.** Doubling all edges of a cube multiplies TSA by 4 and volume by 8.

## 41.6 Volume and capacity

Volume of a cuboid = lwh; of a cube = s³; of a cylinder = πr²h.

![Volume and capacity units](assets/ch041-units.svg)

**1 L = 1 000 cm³ = 1 dm³; 1 mL = 1 cm³; 1 m³ = 1 000 L.**

**Example 41.19.** A cuboid 10 × 6 × 5 cm has volume 300 cm³ = 0.3 L. A cube of side 4 m has volume 64 m³ = 64 000 L.

**Example 41.20.** A tank 3 m × 2 m × 1.5 m holds 9 m³ = 9 000 L. Filled to ⅔: 6 000 L.

**Example 41.21.** A cylindrical tank r = 3.5 m, h = 4 m: capacity = 22/7 · 12.25 · 4 = 154 m³ = 154 000 L. Its curved surface is 2 · 22/7 · 3.5 · 4 = 88 m².

## Common Mistakes
1. Using the **slant side** instead of the perpendicular height h in the trapezium formula.
2. Forgetting the **½** in the area of a trapezium, rhombus, quadrilateral.
3. Mixing LSA and TSA; a tank without a lid has one fewer face.
4. Unit mismatch: converting cm³ to litres needs ÷ 1 000, not ÷ 100.
5. Using the diameter as the radius in cylinder formulas.
6. Area units: answers are in square units, volumes in cubic units.

## Practice Sets

### Level A — Skills
1. Trapezium with parallel sides 8 cm and 12 cm and height 5 cm: find the area.
2. Parallel sides 15 cm and 25 cm, height 8 cm: find the area.
3. A quadrilateral has diagonal 20 cm and offsets 6 cm and 9 cm. Find its area.
4. Rhombus with diagonals 16 cm and 12 cm: find the area, side and perimeter.
5. Cube of side 6 cm: find TSA and LSA.
6. Cuboid 8 × 5 × 4 cm: find TSA and LSA.
7. Cylinder r = 7 cm, h = 15 cm (π = 22/7): find CSA and TSA.
8. A cuboid 10 × 6 × 5 cm: find the volume in cm³ and litres.
9. Convert 2.5 L to cm³ and 4 500 cm³ to litres.
10. A cube of edge 4 m: volume in m³ and litres.

### Level B — Applications
11. A trapezium of area 360 m² has parallel sides 20 m and 25 m. Find the height.
12. A canal has a trapezoidal cross-section: top width 10 m, bottom width 6 m, depth 2.5 m. Find the volume of water in a 100 m length.
13. A field ABCD has diagonal AC = 30 m and offsets from B and D of 12 m and 18 m. Find its area.
14. A rhombus has area 120 cm² and one diagonal 24 cm. Find the other diagonal and the side.
15. A room is 6 m × 5 m × 3 m. Paint costs ₹12 per m². Find the cost of painting four walls with a door of 2 m² and window of 3 m² not painted.
16. A roller has diameter 84 cm and length 120 cm. Find the area levelled in 500 revolutions in m².
17. A closed cylinder with r = 7 cm has TSA 1 540 cm². Find h.
18. An open tank 2 m × 1.5 m × 1 m is to be painted outside (bottom included). Find the area, and its capacity in litres.
19. A tank 3 m × 2 m × 1.5 m is filled to ⅔ of its depth. How many litres of water?
20. Convert 1.2 m³ to litres. A cube's edge is doubled: how do TSA and volume change?

### Level C — Extension (HOTS, prove/show, word problems)
21. **Prove** that the area of a trapezium is ½(a + b)h using two triangles.
22. **Show** that the area of a rhombus with diagonals d₁, d₂ is ½d₁d₂ by splitting it into four right triangles. Does the formula hold for a kite?
23. If the radius of a cylinder doubles and its height is unchanged, how do the CSA and volume change?
24. A cube has TSA 150 cm². Find its edge and volume.
25. An isosceles trapezium has parallel sides 10 and 24 and legs 25. Find its height and area.
26. A quadrilateral has perpendicular diagonals of lengths 14 and 9. Find its area.
27. A rhombus-shaped field has side 20 m and one diagonal 32 m. Find its area.
28. A cylindrical tank has r = 3.5 m, h = 4 m. Find the CSA and the capacity in litres.
29. **Show** that a cube of side 1 m holds 1 000 L.
30. A trapezium has parallel sides in ratio 3 : 5 with a difference of 6 cm and height 7 cm. Find its area.

## Chapter Summary
- Trapezium: ½(a + b)h. Quadrilateral: ½d(h₁ + h₂). Rhombus/kite: ½d₁d₂.
- Decompose polygons into triangles and add.
- Cube: 6s²; cuboid: 2(lw + lh + wh); cylinder: CSA 2πrh, TSA 2πr(r + h).
- 1 L = 1 000 cm³; 1 m³ = 1 000 L.

## Answer Key
1. 50 cm².
2. 160 cm².
3. 150 cm².
4. 96 cm²; side 10 cm; perimeter 40 cm.
5. TSA 216 cm²; LSA 144 cm².
6. TSA 184 cm²; LSA 104 cm².
7. CSA 660 cm²; TSA 968 cm².
8. 300 cm³ = 0.3 L.
9. 2 500 cm³; 4.5 L.
10. 64 m³ = 64 000 L.
11. 16 m.
12. 20 m² × 100 m = 2 000 m³.
13. 450 m².
14. 10 cm; side 13 cm.
15. 61 m² × ₹12 = ₹732.
16. 1 584 m².
17. h = 28 cm.
18. Surface = lw + 2h(l + w) = 3 + 7 = 10 m²; capacity 3 m³ = 3 000 L.
19. 6 000 L.
20. 1 200 L. TSA × 4; volume × 8.
21. Diagonal splits it into triangles with bases a and b and the same height h: ½ah + ½bh = ½(a + b)h.
22. Four triangles with legs d₁/2, d₂/2: 4 · ½ · (d₁/2)(d₂/2) = ½d₁d₂. Yes for a kite, since the diagonals are perpendicular (it splits into two triangles with base the axis diagonal).
23. CSA doubles; volume × 4.
24. 6s² = 150 gives s = 5 cm; volume 125 cm³.
25. Height 24; area 408.
26. ½ · 14 · 9 = 63.
27. 384 m².
28. CSA 88 m²; capacity 154 m³ = 154 000 L.
29. 1 m = 10 dm, so 1 m³ = 10³ dm³ = 1 000 dm³ = 1 000 L.
30. Let the sides be 3k and 5k; 5k − 3k = 6 gives k = 3, sides 9 and 15. Area = ½(24)(7) = 84 cm².
