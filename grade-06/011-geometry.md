# Chapter 11 — Area, Surface Area and Volume
*Grade 6*

## Learning Goals
By the end of this chapter you will be able to:
- Find the area of parallelograms, triangles, trapezoids and composite polygons by composing and decomposing shapes.
- Draw polygons on the coordinate plane and use coordinates to find side lengths and area.
- Find the volume of right rectangular prisms with fractional edge lengths.
- Represent three-dimensional figures with nets made of rectangles and triangles, and use nets to find surface area.
- Find the perimeter of polygons and regular polygons, and the area of rectangles, squares and triangles by counting unit squares and by formula.
- Convert units of length and area (cm, m, km; cm², m²) and use them in word problems.
- Find the surface area and volume of a cuboid and a cube using SA = 2(lb + bh + hl) and V = lbh.
- Solve real-world and mathematical problems involving area, surface area and volume.

## Vocabulary
**area**, **base**, **height**, **parallelogram**, **trapezoid**, **composite figure**, **polygon**, **vertex**, **volume**, **cubic unit**, **prism**, **pyramid**, **net**, **surface area**, **face**, **edge**, **perimeter**, **regular polygon**, **cuboid**, **cube**, **square unit**, **capacity**.

---

## 11.1 Area of Parallelograms

**Area** measures the amount of flat surface inside a shape, in **square units**. For a rectangle, A = length × width.

A **parallelogram** has two pairs of parallel sides. Its **height** is the perpendicular distance between the bases (not the slanted side). Cut a right triangle from one end and slide it to the other end: you get a rectangle with the same base and height.

![Parallelogram to rectangle](assets/ch011-parallelogram.svg)

**A = b × h**

**Example 11.1.** A parallelogram has base 12 cm and height 7 cm. A = 12 × 7 = **84 cm²**. The slanted side length is not needed.

**Why it works:** Sliding the triangle does not change the area; the rectangle has width b and height h.

---

## 11.2 Area of Triangles

Two identical triangles fit together to form a parallelogram with the same base and height. So a triangle has **half** the area.

![Triangle as half a parallelogram](assets/ch011-triangle.svg)

**A = ½ × b × h**

**Example 11.2.** Base 6, height 4: A = ½ × 6 × 4 = **12 square units**.

**Example 11.3.** A triangle has base 9 m and height 5 m. A = ½ × 9 × 5 = 45 ÷ 2 = **22.5 m²**.

**Example 11.4 (right triangle).** Legs 5 and 12 are perpendicular, so one leg is the base and the other is the height: A = ½ × 5 × 12 = **30**.

**Common Mistake:** Using a slanted side as the height. Height must be *perpendicular* to the base. Also forgetting the ½.

---

## 11.3 Composite Figures and Trapezoids

To find the area of an irregular polygon, **decompose** it into rectangles and triangles (or **compose** it into a larger shape and subtract). Add or subtract the areas.

**Example 11.5.** A trapezoid has bases 6 and 10 and height 4. Split it into a 6 × 4 rectangle and a right triangle with base 4 and height 4.

![Composite figure](assets/ch011-composite.svg)

Area = 24 + ½(4)(4) = 24 + 8 = **32 square units**.

**Shortcut for trapezoids:** two copies of a trapezoid make a parallelogram with base b₁ + b₂ and height h, so

**A = ½ (b₁ + b₂) × h.** For the above: ½(6 + 10)(4) = 32 ✓.

**Example 11.6 (subtracting).** An L-shaped room is a 12 ft × 8 ft rectangle with a 4 ft × 3 ft corner removed.
A = 12 × 8 − 4 × 3 = 96 − 12 = **84 ft²**.

---

## 11.4 Polygons on the Coordinate Plane

Use the coordinate subtraction idea from Chapter 7: when two vertices share an x- or y-coordinate, the distance between them is the length of a side.

**Example 11.7.** Find the area of the pentagon with vertices (1, 1), (7, 1), (7, 4), (4, 6), (1, 4).
- Bottom side: from x = 1 to 7 → 6. Side height: from y = 1 to 4 → 3.
- Rectangle: 6 × 3 = 18.
- Triangle on top: base 6 (from (1, 4) to (7, 4)), height 6 − 4 = 2 → ½ × 6 × 2 = 6.
- Total = 18 + 6 = **24 square units**.

![Pentagon on the coordinate plane](assets/ch011-coordinate-polygon.svg)

**Example 11.8.** The triangle with vertices (−2, −1), (4, −1), (4, 3): base = |−2| + |4| = 6, height = |−1| + |3| = 4. A = ½ × 6 × 4 = **12**.

---

## 11.5 Volume of Rectangular Prisms

**Volume** measures the space inside a solid, in **cubic units**. Fill a prism with unit cubes, layer by layer: a 3 × 2 base holds 6 cubes per layer, and 4 layers hold 24 cubes.

![Layers of cubes](assets/ch011-volume-layers.svg)

**V = l × w × h = B × h**, where B is the area of the base.

**Example 11.9.** A box measures 5 by 3 by 4: V = 5 × 3 × 4 = **60 cubic units**.

### Fractional edge lengths
Packing with cubes of side ½ shows the same formula works.

**Example 11.10.** A prism is 1½ units long, 1 unit wide and 2 units high. Fill it with cubes of side ½ (each has volume ½ × ½ × ½ = 1/8).
Number of cubes: 3 along the length × 2 across × 4 high = 24 cubes. Volume = 24 × 1/8 = **3 cubic units**.
Formula check: 1½ × 1 × 2 = **3** ✓.

**Example 11.11.** V = 3.5 × 2 × 4 = **28** cubic units.

---

## 11.6 Nets and Surface Area

A **net** is a 2-D pattern that folds into a 3-D solid. **Surface area** is the total area of all faces, in square units. To find it, draw the net, find each face's area, and add.

### Rectangular prism
For a 4 × 3 × 2 prism, the net has three pairs of congruent rectangles.

![Net of a rectangular prism](assets/ch011-net-prism.svg)

SA = 2(4·3) + 2(4·2) + 2(3·2) = 24 + 16 + 12 = **52 square units**. In general, SA = 2(lw + lh + wh).

A cube with edge s has six identical square faces: SA = 6s². For s = 6: 6 × 36 = **216**.

### Triangular prism
A prism whose bases are right triangles with legs 3 and 4 (hypotenuse 5) and length 10:
- Two triangles: 2 × (½ × 3 × 4) = 12.
- Three rectangles: 3 × 10 + 4 × 10 + 5 × 10 = 120.
- SA = 12 + 120 = **132 square units**.

### Square pyramid
A pyramid with a 6 × 6 square base and four triangular faces each with base 6 and slant height 4:

![Net of a square pyramid](assets/ch011-net-pyramid.svg)

SA = 36 + 4 × (½ × 6 × 4) = 36 + 48 = **84 square units**.

**Real-world check:** Area and surface area use *square* units; volume uses *cubic* units. Wrapping a gift needs SA; filling a tank needs volume.

### Putting it together
**Example 11.12 (painting a shed).** A shed is a rectangular box 4 m long, 3 m wide and 2 m tall. The floor is not painted. Paint covers 6 m² per liter.
Painted area = top 4 × 3 = 12, plus front and back 2 × (4 × 2) = 16, plus two sides 2 × (3 × 2) = 12. Total = 12 + 16 + 12 = 40 m².
Paint needed = 40 ÷ 6 ≈ 6.67 L → buy **7 liters** (round up, since you cannot buy part of what you need).

**Example 11.13 (volume vs. area).** A garden bed is 3 m by 2 m and is filled with soil 0.25 m deep.

- Volume = 3 × 2 × 0.25 = **1.5 m³** of soil
- The top surface to be covered with mulch has area 3 × 2 = **6 m²**
- Different questions need different measures.

---

## 11.7 Mensuration: Perimeter, Area and Units

**Mensuration** means measuring: lengths, areas and volumes. The **perimeter** of a closed figure is the total length of its boundary (a *length*, measured in cm, m, km). The **area** is the surface it covers (measured in *square units*: cm², m²).

### Perimeter of polygons
Add all the sides. For special shapes, a formula saves work.

![Perimeter of common shapes](assets/ch011-perimeter.svg)

| Shape | Perimeter |
|---|---|
| Any polygon | sum of all sides |
| Rectangle (l, b) | 2(l + b) |
| Square (a) | 4a |
| Equilateral triangle (a) | 3a |
| Regular polygon with n sides of length a | n × a |

**Example 11.14.** A rectangle is 30 m by 20 m. P = 2(30 + 20) = **100 m**. A fence around it costing ₹40 per metre costs 100 × 40 = **₹4,000**.

**Example 11.15.** A square has perimeter 48 cm, so 4a = 48 and **a = 12 cm**; its area is 12 × 12 = **144 cm²**.

**Example 11.16.** A regular octagon with side 7.5 cm has P = 8 × 7.5 = **60 cm**.

**Same perimeter, different area.** Rectangles with perimeter 24 cm (l + b = 12): 6 × 6 has area 36 cm²; 8 × 4 has 32 cm²; 10 × 2 has 20 cm²; 11 × 1 has 11 cm². The square encloses the most. Perimeter and area measure different things and do not determine each other.

### Area by counting squares
Count full squares, and combine partial squares into halves.

![Area of rectangle, square and triangle on a grid](assets/ch011-area-grid.svg)

| Figure | Area formula |
|---|---|
| Rectangle | length × breadth |
| Square | side × side |
| Right triangle with legs p and q | ½ × p × q |
| Triangle | ½ × base × height |

**Example 11.17.** A right triangle with legs 6 cm and 4 cm is half of a 6 × 4 rectangle, so its area is ½ × 24 = **12 cm²**. Counting squares gives the same answer (counting a half for each partly covered square).

**Example 11.18 (path).** A garden is 20 m by 15 m (area 300 m²). A 2 m wide path runs *around the outside*.

- The outer rectangle is (20 + 4) by (15 + 4) = 24 m by 19 m = 456 m²
- Area of path = 456 − 300 = **156 m²**
- (Walk-around paths add the width twice to each dimension.)

### Units and conversions
Length units step by 10, 100, 1000. Area units step by the *square* of those factors.

![Unit conversions](assets/ch011-unit-conversion.svg)

| Length | Area |
|---|---|
| 1 cm = 10 mm | 1 cm² = 100 mm² |
| 1 m = 100 cm | 1 m² = 10,000 cm² |
| 1 km = 1000 m | 1 km² = 1,000,000 m² |

**Example 11.19.** Convert 3.5 m² to cm²: 3.5 × 10,000 = **35,000 cm²**. Convert 450,000 cm² to m²: ÷ 10,000 = **45 m²**.

**Caution.** Before using a formula, express all measurements in the *same* unit. A rectangle 2 m by 50 cm is 200 cm by 50 cm = 10,000 cm² = **1 m²**.

### Surface area and volume of a cuboid
A **cuboid** has 6 rectangular faces (3 pairs of equal faces); a **cube** is a cuboid with equal edges. With length l, breadth b and height h:

![Cuboid with dimensions l, b, h](assets/ch011-cuboid.svg)

- **Volume** V = l × b × h (a cube of side a: V = a³).
- **Total surface area** SA = 2(lb + bh + hl) (a cube: SA = 6a²).
- **Lateral surface area** (four walls, no top or bottom) = 2(l + b) × h.
- **Capacity**: 1 m³ = 1000 litres; 1 cm³ = 1 mL.

**Example 11.20.** A cuboid is 5 cm by 4 cm by 3 cm. V = 5 × 4 × 3 = **60 cm³**. SA = 2(20 + 12 + 15) = 2(47) = **94 cm²**.

**Example 11.21.** A cube has edge 6 cm: V = 216 cm³ and SA = 6 × 36 = 216 cm². The numbers match by coincidence (the units differ: cm³ versus cm²).

**Example 11.22.** A tank is 2 m long, 1.5 m wide and 1 m deep.

- Its capacity is 2 × 1.5 × 1 = 3 m³ = **3000 litres**
- Filled to a depth of 0.8 m it holds 2 × 1.5 × 0.8 = 2.4 m³ = **2400 litres**.

**Example 11.23 (open box).** A box with no lid is 10 cm by 8 cm by 5 cm. Surface area = base + four walls = 80 + 2(10 + 8)(5) = 80 + 180 = **260 cm²**.

---

## Common Mistakes
1. Using the slanted side instead of the perpendicular height.
2. Forgetting the ½ in triangle and trapezoid area.
3. Mixing units: area in cm², volume in cm³.
4. Missing faces when computing surface area (a rectangular prism has 6 faces).
5. Using slant height for volume or vertical height for a pyramid face area. Use the correct one for each purpose.

---

## Practice Sets

### Level A — Skills
1. Find the area: (a) parallelogram with b = 12, h = 7 (b) triangle with b = 9, h = 5 (c) right triangle with legs 5 and 12 (d) trapezoid with bases 5 and 9 and height 3.
2. A rectangle is 7.5 m by 4 m. Find its area and perimeter.
3. An L-shaped region is a 12 × 8 rectangle with a 4 × 3 rectangle cut from a corner. Find its area.
4. Find the area of the triangle with vertices (−2, −1), (4, −1), (4, 3).
5. Find the volume: (a) 5 × 3 × 4 box (b) 3.5 × 2 × 4 box (c) a cube with edge 6.
6. A prism is 1½ by 1 by 2. How many cubes with edge ½ fill it? What is its volume?
7. Find the surface area: (a) a 5 × 3 × 2 box (b) a cube with edge 6.
8. Find the surface area of a triangular prism whose triangular ends are right triangles with legs 3 and 4 (hypotenuse 5) and whose length is 10.

### Level B — Applications
9. A triangular sail has base 8 ft and height 10 ft. Fabric costs $3 per square foot. What does the sail cost?
10. A fish tank is 50 cm long, 30 cm wide and 40 cm tall. What is its volume in cm³ and in liters (1,000 cm³ = 1 L)?
11. A gift box is 8 in by 6 in by 3 in. How much wrapping paper (no overlap) covers it?
12. A pentagon has vertices (0, 0), (6, 0), (6, 4), (3, 6), (0, 4). Find its area.
13. A room is 14 ft by 12 ft. How many 2 ft by 2 ft tiles cover its floor?
14. A square pyramid has a 10 cm square base and triangular faces with slant height 13 cm. Find its surface area.

### Level C — Challenge
15. A prism has volume 120 and a base measuring 8 by 5. Find its height and surface area.
16. A triangle has area 30 and base 12. Find its height. What is the area of a parallelogram with that same base and height?
17. Every edge of a cube is doubled (from 3 to 6). By what factor do the surface area and volume change?
18. A trapezoid has area 48 and bases 7 and 9. Find the height, and explain why two copies form a parallelogram.
19. A rectangle is 30 m by 20 m. Find its perimeter and area. Fencing costs ₹40 per metre: find the cost.
20. A square has perimeter 48 cm. Find its side and area. A regular octagon has side 7.5 cm: find its perimeter.
21. A garden 20 m by 15 m has a 2 m wide path running around the outside. Find the area of the path.
22. Convert (a) 3.5 m² to cm² (b) 450,000 cm² to m² (c) 2.4 km to m (d) 650 cm to m.
23. A cuboid is 5 cm by 4 cm by 3 cm. Find its volume and total surface area. Then find the volume and surface area of a cube of edge 6 cm.
24. A tank is 2 m by 1.5 m by 1 m. How many litres does it hold when full? When filled to a depth of 0.8 m?
25. A cuboid has volume 240 cm³ and base 8 cm by 6 cm. Find its height and total surface area.
26. An open box (no lid) measures 10 cm by 8 cm by 5 cm. Find the area of cardboard needed.
27. (HOTS) List all rectangles with whole-number sides and perimeter 24 cm (l ≥ b). Which has the greatest area, and what is it?
28. (HOTS) A room 6 m by 4 m is to be covered with square tiles of side 50 cm. How many tiles are needed? (Convert to the same unit.)
29. (HOTS) A right triangle drawn on a grid has legs 8 cm and 6 cm. Find its area, hypotenuse (use 6-8-10), perimeter, and the height to the hypotenuse.

---

## Chapter Summary
- Parallelogram: A = bh. Triangle: A = ½bh. Trapezoid: A = ½(b₁ + b₂)h.
- Decompose composite shapes into rectangles and triangles (or subtract).
- On the coordinate plane, use coordinates to find side lengths.
- Volume of a rectangular prism: V = lwh = Bh, even with fractional edges.
- Surface area is the sum of the areas of all faces from the net.
- Perimeter is the boundary length (cm, m); area is square units (cm², m²); 1 m² = 10,000 cm².
- Rectangle: P = 2(l + b), A = lb. Square: P = 4a, A = a². Regular n-gon: P = na.
- Cuboid: V = lbh, SA = 2(lb + bh + hl). Cube: V = a³, SA = 6a². 1 m³ = 1000 L.

---

## Answer Key
1. (a) 84 (b) 22.5 (c) 30 (d) ½(5 + 9)(3) = 21.
2. Area 30 m²; perimeter 2(7.5 + 4) = 23 m.
3. 96 − 12 = 84 square units.
4. Base 6, height 4 → 12 square units.
5. (a) 60 (b) 28 (c) 216 cubic units.
6. 24 cubes; volume 3 cubic units.
7. (a) 2(15 + 10 + 6) = 62 (b) 6 × 36 = 216.
8. 12 + 120 = 132 square units.
9. Area ½(8)(10) = 40 ft²; cost 40 × 3 = $120.
10. 50 × 30 × 40 = 60,000 cm³ = 60 L.
11. 2(48 + 24 + 18) = 180 in².
12. Rectangle 6 × 4 = 24, top triangle ½ × 6 × 2 = 6; total 30 square units.
13. Floor 168 ft²; each tile 4 ft²; 168 ÷ 4 = 42 tiles.
14. 100 + 4 × (½ × 10 × 13) = 100 + 260 = 360 cm².
15. h = 120 ÷ 40 = 3. SA = 2(40 + 24 + 15) = 158 square units.
16. ½(12)h = 30 → h = 5. Parallelogram: 12 × 5 = 60.
17. SA: 54 → 216 (× 4). Volume: 27 → 216 (× 8).
18. ½(7 + 9)h = 8h = 48 → h = 6. Rotating a second copy 180° and joining it makes a parallelogram with base b₁ + b₂ and height h, so one trapezoid is half of it.
19. P = 2(30 + 20) = 100 m; A = 600 m²; cost = 100 × 40 = ₹4,000.
20. Side = 12 cm, area = 144 cm². Octagon P = 8 × 7.5 = 60 cm.
21. Outer 24 × 19 = 456 m²; path = 456 − 300 = 156 m².
22. (a) 35,000 cm² (b) 45 m² (c) 2,400 m (d) 6.5 m.
23. V = 60 cm³, SA = 94 cm². Cube: V = 216 cm³, SA = 216 cm².
24. 3 m³ = 3000 L; at 0.8 m: 2.4 m³ = 2400 L.
25. h = 240 ÷ 48 = 5 cm. SA = 2(48 + 30 + 40) = 236 cm².
26. 80 + 2(10 + 8)(5) = 260 cm².
27. (12, 0 excluded) 11 × 1 = 11, 10 × 2 = 20, 9 × 3 = 27, 8 × 4 = 32, 7 × 5 = 35, 6 × 6 = 36 cm². Greatest: 6 × 6 square, 36 cm².
28. Room 600 cm × 400 cm = 240,000 cm²; tile 50 × 50 = 2,500 cm²; 240,000 ÷ 2,500 = 96 tiles.
29. Area = ½ × 8 × 6 = 24 cm². Hypotenuse 10 cm. Perimeter 8 + 6 + 10 = 24 cm. Height to hypotenuse: ½ × 10 × h = 24 → h = 4.8 cm.
