# Chapter 40 — Volume of Cylinders, Cones and Spheres
*Grade 8*

## Learning Goals
By the end of this chapter you will be able to:
- Know and use the volume formulas for **cylinders**, **cones** and **spheres**.
- Explain where the formulas come from, including why a cone holds ⅓ of a cylinder and how a sphere fits inside a cylinder.
- Solve for an unknown radius or height when the volume is given.
- Find the volume of composite solids (cone + hemisphere, cylinder + hemisphere).
- Solve real-world problems, giving exact answers in terms of π and rounded decimals with correct units (cubic units).
- Identify **faces, edges and vertices** of solids, check **Euler's formula**, and draw front, side and top views.
- Recognize **nets** of a cube, cylinder and cone.
- Find the volume of cubes and cuboids and convert between volume and **capacity** (1 L = 1000 cm³).

## Vocabulary
Additional terms: **polyhedron**, **face**, **edge**, **vertex**, **net**, **prism**, **pyramid**, **Euler's formula**, **capacity**, **litre**, **cuboid**, **cube**.

**volume**, **cubic unit**, **cylinder**, **cone**, **sphere**, **hemisphere**, **radius**, **diameter**, **height**, **base area**, **slant height**, **composite solid**, **π (pi)**.

---

## 40.1 Volume Basics

**Volume** measures how much space a solid takes up, in **cubic units** (cm³, m³, in³). For a prism, V = (area of base) × height. Cylinders follow the same idea.

Two facts to keep handy:
- The **radius** r is half the **diameter**: r = d ÷ 2.
- The area of a circle is **πr²**, with π ≈ 3.14159 (use the π key, or 3.14 if told).

---

## 40.2 Cylinders

Imagine a stack of identical thin circular discs, each of area πr². Stack them h high — the volume is the area of one layer times the number of layers (the height).

> **V = πr²h**  (base area × height)

![Cylinder as a stack of discs](assets/ch040-cylinder.svg)

**Example 40.1.** r = 5, h = 12: V = π(5²)(12) = π · 25 · 12 = **300π ≈ 942.5 cubic units**.

**Example 40.2 (diameter given).** A can has diameter 8 cm and height 10 cm. r = 4: V = π(16)(10) = **160π ≈ 502.7 cm³**.

**Example 40.3 (find the height).** V = 540π, r = 6: π(36)h = 540π → 36h = 540 → **h = 15**.

**Example 40.4 (real world).** A cylindrical tank has radius 2 m and height 5 m. V = π(4)(5) = 20π ≈ 62.83 m³. Since 1 m³ = 1000 L, it holds about **62,832 liters**.

---

## 40.3 Cones

A **cone** with the same base and the same height as a cylinder has exactly **one third** of the cylinder's volume.

> **V = ⅓πr²h**

![Cone and cylinder](assets/ch040-cone.svg)

**Why it works:** if you pour a full cone of water (or sand) into a cylinder of the same base and height, it takes **3 cones** to fill the cylinder. (This is a fact we can check by experiment; the idea is that cones taper, so they fill less space.)

**Example 40.5.** r = 6, h = 10: V = ⅓π(36)(10) = **120π ≈ 377.0 cubic units**.

**Example 40.6 (diameter 10, height 9).** r = 5: V = ⅓π(25)(9) = **75π ≈ 235.6**.

**Example 40.7 (find the height).** V = 96π, r = 4: ⅓π(16)h = 96π → 16h = 288 → **h = 18**.

**Careful:** *h* is the perpendicular height, not the slanted side. If you know the slant height ℓ, find h with the Pythagorean Theorem: h = √(ℓ² − r²). For r = 5 and ℓ = 13: h = √(169 − 25) = **12**.

---

## 40.4 Spheres

A **sphere** is the set of all points at a fixed distance r (the radius) from its center.

> **V = (4/3)πr³**

![Sphere](assets/ch040-sphere.svg)

**Why it works (a picture proof).** Put a sphere of radius r inside a cylinder with radius r and height 2r. The sphere touches the top, bottom and sides. The volume of the **space left over** between sphere and cylinder equals the volume of **one cone** with base radius r and height 2r. Check with formulas:
- Cylinder: π r² (2r) = 2πr³
- Cone: ⅓ π r² (2r) = ⅔πr³
- Sphere = cylinder − cone = 2πr³ − ⅔πr³ = **(4/3)πr³** ✓

![Sphere inside a cylinder](assets/ch040-sphere-cylinder.svg)

So, with the same r and h = 2r, the volumes of **cone : sphere : cylinder = 1 : 2 : 3**.

![The 1 : 2 : 3 ratio](assets/ch040-ratio.svg)

**Example 40.8.** r = 9: V = (4/3)π(729) = **972π ≈ 3,053.6**.

**Example 40.9 (diameter 12).** r = 6: V = (4/3)π(216) = **288π ≈ 904.8**.

**Example 40.10 (find r).** V = 36π: (4/3)r³ = 36 → r³ = 27 → **r = 3**.

**Example 40.11 (hemisphere = half a sphere).** r = 3: V = ½ · (4/3)π(27) = **18π ≈ 56.5**.

![Volume formulas](assets/ch040-formulas.svg)

---

## 40.5 Composite Solids

Break the solid into pieces whose volumes you know, then add (or subtract).

**Example 40.12 (cone + hemisphere).** An ice-cream cone has a cone of radius 3 and height 9, topped by a hemisphere of radius 3.
- Cone: ⅓π(9)(9) = 27π
- Hemisphere: ½ · (4/3)π(27) = 18π
- Total: **45π ≈ 141.4 cubic units**

![Cone with hemisphere](assets/ch040-composite.svg)

**Example 40.13 (cylinder + hemisphere).** A silo has a cylinder (r = 4, h = 10) topped with a hemisphere (r = 4).
- Cylinder: π(16)(10) = 160π
- Hemisphere: ½ · (4/3)π(64) = (128/3)π
- Total: 160π + (128/3)π = (608/3)π ≈ **636.7 cubic units**

**Example 40.14 (subtract).** A cylinder (r = 5, h = 10) has a sphere of radius 5 inside. Empty space = 250π − (500/3)π = (250/3)π ≈ **261.8**.

---

## 40.6 How Changing Dimensions Changes Volume

Volume has **three** dimensions, so scaling has bigger effects:
- Double the **height** of a cylinder or cone → volume × 2.
- Double the **radius** of a cylinder or cone → volume × 2² = **4**.
- Double the **radius** of a sphere → volume × 2³ = **8**.
- Triple r and h of a cylinder → × 3² × 3 = **27**.

**Example 40.15.** A cone has volume 20 cm³. If both r and h are doubled, the new volume is 20 × 2² × 2 = **160 cm³**.

---

## 40.7 More Real-World Problems

**Strategy:** (1) identify the solid(s); (2) list r and h (halve diameters!); (3) write the formula; (4) substitute and compute; (5) attach cubic units and check that the size is reasonable.

**Example 40.16 (hollow pipe).** A pipe segment is 10 cm long with outer radius 5 cm and inner radius 4 cm. Volume of material = outer cylinder − inner cylinder = π(25)(10) − π(16)(10) = 250π − 160π = **90π ≈ 282.7 cm³**.

**Example 40.17 (filling rate).** A cylindrical pool has radius 3 ft.

- Water enters at 20 ft³ per minute.
- Base area = π(9) ≈ 28.27 ft².
- The water level rises 20 ÷ 28.27 ≈ **0.71 ft per minute**.
- To reach a depth of 6 ft, the volume needed is 54π ≈ 169.6 ft³, which takes 169.6 ÷ 20 ≈ **8.5 minutes**.

**Example 40.18 (sand pile).** A conical pile of sand has radius 3 m and height 4 m. V = ⅓π(9)(4) = 12π ≈ **37.7 m³**. A truck that carries 5 m³ per load needs 37.7 ÷ 5 ≈ 7.5, so **8 loads**.

---

## 40.8 Visualising Solid Shapes

### Faces, edges, vertices and Euler's formula
A **polyhedron** is a solid whose faces are flat polygons. A **face** is a flat surface, an **edge** is where two faces meet and a **vertex** is a corner. A **prism** has two identical parallel bases joined by rectangles; a **pyramid** has one base and triangular faces meeting at an apex. For every convex polyhedron

> **F + V − E = 2**

![Euler's formula checked on seven polyhedra](assets/ch040-euler.svg)

**Example 40.19.** A hexagonal prism has 6 + 2 = 8 faces and 12 vertices.

- Euler: 8 + 12 − E = 2 → E = 18.
- (Check: 6 edges on top + 6 on bottom + 6 vertical = 18 ✓.)

### Nets
A **net** is a flat pattern that folds into a solid. A cube's net is 6 squares (11 different arrangements exist). A cylinder's net is a rectangle (2πr × h) plus two circles. A cone's net is a sector (radius = slant height ℓ, arc = 2πr) plus a circle.

![Nets of a cube, a cylinder and a cone](assets/ch040-nets.svg)

### Views from different directions
Looking at a solid from the front, side and top shows different 2-D outlines. The solid below is built from 5 unit cubes.

![Front, side and top views of a 5-cube solid](assets/ch040-views.svg)

**Example 40.20.** In the top view, the numbers give the stack heights. The front view shows the tallest stack in each column: heights 2, 1, 1. The side view shows the tallest in each row.

## 40.9 Volume of Cuboids and Cubes, and Capacity

Fill a cuboid layer by layer: one layer has l × w unit cubes and there are h layers, so

> **V = l × w × h** for a cuboid and **V = s³** for a cube.

![A cuboid built from layers of unit cubes](assets/ch040-cuboid.svg)

**Capacity** is the volume a container holds, measured in litres. **1 L = 1000 cm³, 1 mL = 1 cm³, 1 m³ = 1000 L.**

**Example 40.21.** A box 40 cm × 25 cm × 20 cm has volume 20 000 cm³ = 20 L. A cuboid 20 × 15 × 10 holds (20/5)(15/5)(10/5) = 4 × 3 × 2 = 24 cubes of side 5.

**Example 40.22 (water flow).** Water flows through a circular pipe of radius 7 cm at 1.5 m/s. Each second a cylinder of water of length 150 cm passes: V = π(7²)(150) = (22/7)(49)(150) = 23 100 cm³ = 23.1 L per second.

---

## Common Mistakes
1. Using the diameter as the radius — always halve the diameter first.
2. Forgetting the ⅓ for cones or the 4/3 for spheres.
3. Squaring the wrong thing: r² in cylinders and cones, but **r³** in spheres.
4. Using the slant height as the cone's height.
5. Writing the answer without units, or with square units (cm²) instead of **cubic** units (cm³).
6. Rounding π too early (3 instead of 3.14159); keep π exact until the final step if possible.

---

## Practice Sets

### Level A — Skills
1. Find the volume of a cylinder with r = 3 and h = 7 (exact and to the nearest tenth).
2. A cylinder has diameter 10 and height 4. Find its volume.
3. Find the volume of a cone with r = 4 and h = 9.
4. Find the volume of a cone with r = 5 and h = 12.
5. Find the volume of a sphere with r = 6.
6. Find the volume of a sphere with diameter 10 (exact and rounded to the nearest tenth).
7. A cylinder with r = 5 has volume 450π. Find its height.
8. (a) A sphere has volume 36π. Find r. (b) A cone with h = 8 has volume 96π. Find r.

### Level B — Applications
9. A cylindrical tank has radius 2 m and height 5 m. How many liters does it hold? (1 m³ = 1000 L)
10. A paper cup is a cone with r = 4 cm and h = 9 cm. How many full cups can you pour from a 1000 cm³ bottle?
11. A ball has diameter 24 cm. Find its volume to the nearest tenth.
12. A cylinder and a cone both have r = 6 and h = 10. Find both volumes and the number of cones needed to fill the cylinder.
13. A cylinder has volume 200π cm³. A cone has the same base and height. Find the cone's volume.
14. A sphere of radius 5 sits snugly in a cylinder of radius 5 and height 10. Find the volume of empty space.
15. A hemispherical bowl has radius 6 in. How much does it hold (to the nearest tenth)?

### Level C — Challenge
16. A cone's radius is doubled and its height is also doubled. By what factor does its volume change?
17. By what factor does the volume of a sphere change if its radius is tripled?
18. A silo is a cylinder (r = 4, h = 10) topped with a hemisphere (r = 4). Find its total volume.
19. A solid sphere of radius 6 is melted down and recast into cones of radius 6 and height 12. How many cones can be made?

### Level D — Extension
20. Complete the table for a cube, a triangular prism and a square pyramid: faces, vertices, edges. Check F + V − E = 2.
21. A polyhedron has 12 vertices and 18 edges. How many faces does it have?
22. Can a polyhedron have 10 faces, 15 edges and 8 vertices? Explain with Euler's formula.
23. A cuboid is 12 cm × 9 cm × 5 cm. Find its volume in cm³ and in millilitres.
24. A tank is 2 m × 1.5 m × 1 m. How many litres does it hold? How long does it take to fill at 50 L per minute?
25. A cube has volume 343 cm³. Find its edge.
26. How many cubes of edge 4 cm fit exactly in a box 24 cm × 16 cm × 12 cm?
27. A cylindrical tank has radius 70 cm and height 1 m. Find its capacity in litres (use π = 22/7).
28. A pipe of radius 3.5 cm carries water at 2 m/s. How many litres flow in one minute? (π = 22/7)
29. Draw (or describe) the net of a cylinder of radius 3 and height 10: give the rectangle's dimensions.
30. (HOTS) In the 5-cube solid of the figure, the upper cube of the 2-high tower is removed. Which of the front, side and top views (as outlines) change?

---

## Chapter Summary
- **Euler:** F + V − E = 2 for convex polyhedra. Nets: cube = 6 squares; cylinder = rectangle (2πr × h) + 2 circles; cone = sector + circle.
- **Cuboid:** V = lwh; **cube:** V = s³.
- **Capacity:** 1 L = 1000 cm³; 1 m³ = 1000 L.
- **Cylinder:** V = πr²h. **Cone:** V = ⅓πr²h. **Sphere:** V = (4/3)πr³.
- A cone is ⅓ of the cylinder with the same base and height; a sphere is ⅔ of the cylinder that fits around it.
- Always use the **radius** (half the diameter) and the **perpendicular** height.
- Composite solids: add or subtract pieces.
- Scaling: if every length is multiplied by k, volume is multiplied by k³.
- Answers are in **cubic** units.

---

## Answer Key
1. V = π(9)(7) = 63π ≈ 197.9.
2. r = 5: π(25)(4) = 100π ≈ 314.2.
3. ⅓π(16)(9) = 48π ≈ 150.8.
4. ⅓π(25)(12) = 100π ≈ 314.2.
5. (4/3)π(216) = 288π ≈ 904.8.
6. r = 5: (4/3)π(125) = (500/3)π ≈ 523.6.
7. π(25)h = 450π → h = 18.
8. (a) (4/3)r³ = 36 → r³ = 27 → r = 3. (b) ⅓πr²(8) = 96π → r² = 36 → r = 6.
9. 20π ≈ 62.83 m³ ≈ 62,832 liters.
10. Cup: ⅓π(16)(9) = 48π ≈ 150.8 cm³. 1000 ÷ 150.8 ≈ 6.63 → 6 full cups.
11. r = 12: (4/3)π(1728) = 2304π ≈ 7,238.2 cm³.
12. Cylinder 360π ≈ 1,130.97; cone 120π ≈ 376.99; 3 cones.
13. 200π/3 ≈ 209.4 cm³.
14. Cylinder 250π; sphere (500/3)π; empty space (250/3)π ≈ 261.8.
15. ½ · (4/3)π(216) = 144π ≈ 452.4 in³.
16. 2² · 2 = 8 times.
17. 3³ = 27 times.
18. 160π + (128/3)π = (608/3)π ≈ 636.7 cubic units.
19. Sphere: (4/3)π(216) = 288π. Each cone: ⅓π(36)(12) = 144π. 288π ÷ 144π = 2 cones.
20. Cube: 6, 8, 12. Triangular prism: 5, 6, 9. Square pyramid: 5, 5, 8. Each gives F + V − E = 2 (6+8−12, 5+6−9, 5+5−8).
21. F = 2 − V + E = 2 − 12 + 18 = 8.
22. F + V − E = 10 + 8 − 15 = 3 ≠ 2, so no such polyhedron exists.
23. 12 × 9 × 5 = 540 cm³ = 540 mL.
24. 2 × 1.5 × 1 = 3 m³ = 3000 L; 3000 ÷ 50 = 60 minutes.
25. ∛343 = 7 cm.
26. (24/4)(16/4)(12/4) = 6 × 4 × 3 = 72 cubes.
27. V = (22/7)(70²)(100) = 1 540 000 cm³ = 1540 L.
28. Area = (22/7)(3.5²) = 38.5 cm²; per second a column 200 cm long: 7700 cm³ = 7.7 L; per minute 462 L.
29. Rectangle 2π(3) × 10 = 6π ≈ 18.85 by 10, plus two circles of radius 3.
30. The top view outline (4 squares) does not change; the front view (height 2 → 1 in the first column) and the side view change.
