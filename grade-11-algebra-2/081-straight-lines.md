# Chapter 81 — Straight Lines

*Grade 11 · Algebra II*

## Learning Goals

- Compute slopes, angles of inclination and the angle between two lines.
- Use the conditions for parallel and perpendicular lines.
- Write the equation of a line in point-slope, two-point, slope-intercept, intercept and normal forms, and convert to general form Ax + By + C = 0.
- Find the distance from a point to a line and between parallel lines.
- Use families of lines through the intersection of two lines.

## Vocabulary

- **Slope (gradient)** — m = (y₂ − y₁)/(x₂ − x₁) = tan θ.
- **Angle of inclination** — the angle θ (0° ≤ θ < 180°) the line makes with the positive x-axis.
- **Intercept** — where the line meets an axis.
- **Normal form** — x cos ω + y sin ω = p, where p > 0 is the perpendicular distance from the origin.
- **General form** — Ax + By + C = 0.
- **Concurrent lines** — lines through one common point.

## 81.1 Slope and Angle of Inclination

![Slope as rise over run and the angle of inclination](assets/ch081-slope.svg)

For a non-vertical line through (x₁, y₁) and (x₂, y₂), **m = (y₂ − y₁)/(x₂ − x₁) = tan θ**, where θ is the angle of inclination. A horizontal line has m = 0; a vertical line has no slope (θ = 90°).

**Example 81.1.** The line through (2, 3) and (5, 9) has m = 6/3 = **2**. The line through (1, 1) and (2, 1 + √3) has m = √3, so θ = **60°**.

## 81.2 Parallel and Perpendicular Lines

- **Parallel:** m₁ = m₂ (same slope; also same direction for vertical lines).
- **Perpendicular:** m₁ · m₂ = −1 (or one line horizontal and the other vertical).

*Why:* rotating a line by 90° turns the direction (1, m) into (−m, 1), whose slope is −1/m.

**Example 81.2.** 3x + 4y = 10 and 6x + 8y = 7 both have slope −3/4: parallel. The line perpendicular to 3x − 2y = 5 (slope 3/2) through the origin has slope −2/3: **2x + 3y = 0**.

## 81.3 Angle Between Two Lines

If two lines have slopes m₁ and m₂, the acute angle θ between them satisfies

**tan θ = |(m₂ − m₁)/(1 + m₁m₂)|.**

(If 1 + m₁m₂ = 0 the lines are perpendicular.)

![Angle between two lines](assets/ch081-angle.svg)

**Example 81.3.** Lines 2x − y + 3 = 0 (m₁ = 2) and x + 3y − 1 = 0 (m₂ = −1/3): tan θ = |(−1/3 − 2)/(1 − 2/3)| = |(−7/3)/(1/3)| = 7, so θ ≈ **81.87°**.

**Example 81.4.** Lines making 45° with y = 2x: |(m − 2)/(1 + 2m)| = 1.

- Either m − 2 = 1 + 2m, so m = −3; or m − 2 = −1 − 2m, so m = 1/3.
- The lines through the origin are **y = −3x** and **y = x/3**.

## 81.4 Forms of the Equation of a Line

| Form | Equation | Needs |
|---|---|---|
| Horizontal / vertical | y = b ; x = a | |
| Point–slope | y − y₁ = m(x − x₁) | point, slope |
| Two-point | y − y₁ = [(y₂ − y₁)/(x₂ − x₁)](x − x₁) | two points |
| Slope–intercept | y = mx + c | slope, y-intercept |
| Intercept | x/a + y/b = 1 | x-intercept a, y-intercept b |
| Normal | x cos ω + y sin ω = p | p > 0, ω = angle of the normal |

**Example 81.5.** Through (1, 2) and (4, −4): slope −6/3 = −2, so y − 2 = −2(x − 1), i.e. **2x + y − 4 = 0**. Its intercepts are 2 and 4.

**Example 81.6 (intercept form).** The line 3x + 4y = 12 divides to x/4 + y/3 = 1: intercepts 4 and 3.

![Intercept form: x/4 + y/3 = 1](assets/ch081-intercept.svg)

**Example 81.7 (normal form).** For 3x + 4y = 12 divide by √(3² + 4²) = 5: (3/5)x + (4/5)y = 12/5. So cos ω = 3/5, sin ω = 4/5 and p = **12/5**. For √3x + y = 4 divide by 2: cos 30° · x + sin 30° · y = 2, so ω = 30°, p = 2.

**General form.** Every straight line is Ax + By + C = 0 (A, B not both 0), with slope −A/B, x-intercept −C/A and y-intercept −C/B.

**Example 81.8 (equal intercepts).** A line through (2, 3) with equal intercepts: x/a + y/a = 1 ⇒ x + y = a; 2 + 3 = a = 5, so **x + y = 5**.

## 81.5 Distance of a Point from a Line

The distance from P(x₁, y₁) to Ax + By + C = 0 is

**d = |Ax₁ + By₁ + C| / √(A² + B²).**

![Distance from P(6, 5) to 3x + 4y − 12 = 0](assets/ch081-distance.svg)

**Example 81.9.** P(6, 5) and 3x + 4y − 12 = 0: d = |18 + 20 − 12|/5 = **26/5**. The foot of the perpendicular is (6 − 3t, 5 − 4t) with t = 26/25, i.e. **(72/25, 21/25)**, which satisfies 3(72/25) + 4(21/25) = 12 ✓. The reflection of P in the line is (6 − 2·78/25, 5 − 2·104/25) = **(−6/25, −83/25)**.

**Distance between parallel lines** Ax + By + C₁ = 0 and Ax + By + C₂ = 0: **d = |C₁ − C₂|/√(A² + B²)** (make the A, B equal first).

![Two parallel lines 3x + 4y = 10 and 3x + 4y = 25](assets/ch081-parallel.svg)

**Example 81.10.** 3x + 4y − 10 = 0 and 3x + 4y − 25 = 0: d = 15/5 = **3**. And 3x + 4y − 10 = 0 with 6x + 8y + 5 = 0: rewrite as 3x + 4y + 2.5 = 0, so d = 12.5/5 = **2.5**.

**Example 81.11.** Points at distance 2 from 3x + 4y − 5 = 0 lie on 3x + 4y − 5 = ±10: **3x + 4y − 15 = 0** and **3x + 4y + 5 = 0**.

## 81.6 Family of Lines

The lines through the intersection of L₁ = 0 and L₂ = 0 are **L₁ + λL₂ = 0**. Choose λ using one more condition.

![A family of lines through a common point](assets/ch081-family.svg)

**Example 81.12.** Find the line through the intersection of x + 2y − 3 = 0 and 2x − y − 1 = 0 and the point (3, −2).

- Substituting: (3 − 4 − 3) + λ(6 + 2 − 1) = 0 ⇒ −4 + 7λ = 0 ⇒ λ = 4/7.
- So 7(x + 2y − 3) + 4(2x − y − 1) = 0 ⇒ **3x + 2y − 5 = 0**.

**Example 81.13 (fixed point).** (x + y − 4) + λ(2x − y + 1) = 0 always passes through the solution of x + y = 4, 2x − y = −1: the point **(1, 3)**.

## 81.7 Collinearity and Area

Three points are collinear if the slopes of any two segments are equal. The area of a triangle with vertices (x₁, y₁), (x₂, y₂), (x₃, y₃) is ½|x₁(y₂ − y₃) + x₂(y₃ − y₁) + x₃(y₁ − y₂)|.

**Example 81.14.** (−1, −1), (1, 3), (3, 7): both slopes are 2, so collinear. The triangle (0,0), (4,1), (2,5) has area ½|0 + 4(5) + 2(−1)| = **9**.

**Example 81.15 (triangle).** A(1,1), B(5,1), C(3,5). Area = ½·4·4 = 8. BC has slope (5 − 1)/(3 − 5) = −2, so the altitude from A has slope ½: y − 1 = ½(x − 1) ⇒ **x − 2y + 1 = 0**. The midpoint of BC is (4, 3), so the median from A is **2x − 3y + 1 = 0**.

## Common Mistakes

1. Using the slope formula with the coordinates in mixed order (y₂ − y₁ over x₁ − x₂).
2. Forgetting the absolute value in the distance formula and in tan θ.
3. Using the distance formula without first writing the equation as Ax + By + C = 0.
4. Applying the parallel-lines distance formula when A and B differ between the two equations.
5. Treating vertical lines as having slope 0 (they have no slope).
6. Writing the intercept form for a line that passes through the origin (intercepts of 0 are not allowed).

## Practice Sets

### Level A

1. Find the slope of the line through (−1, 2) and (3, 10).
2. For 2x − 3y + 6 = 0 find the slope and both intercepts.
3. Write the line with slope −3 through (1, 4) in general form.
4. Find the equation of the line through (1, 2) and (4, −4).
5. Write the line with x-intercept 5 and y-intercept −2.
6. Are 2x + 3y = 6 and 4x + 6y = 7 parallel, perpendicular or neither?
7. Find the line through the origin perpendicular to 3x − 2y = 5.
8. Find the distance from (3, 4) to 5x + 12y − 10 = 0.
9. Find the distance from the origin to 3x + 4y = 12.
10. Find the angle of inclination of y = √3x + 2.

### Level B

11. Find the acute angle between 2x − y + 3 = 0 and x + 3y − 1 = 0.
12. Find k so that kx + 2y − 3 = 0 is perpendicular to 3x − y + 4 = 0.
13. Find the distance between 3x + 4y − 10 = 0 and 6x + 8y + 5 = 0.
14. Find the line through the intersection of x + 2y − 3 = 0 and 2x − y − 1 = 0 and the point (3, −2).
15. Find the line through (2, 3) with equal intercepts on the axes.
16. Find the foot of the perpendicular from (6, 5) to 3x + 4y − 12 = 0.
17. Put √3x + y = 4 into normal form.
18. Show that (−1, −1), (1, 3), (3, 7) are collinear.
19. Find the area of the triangle bounded by 3x + 4y = 12 and the axes.
20. Find the lines parallel to 3x + 4y − 5 = 0 at distance 2 from it.

### Level C

21. Find the reflection of (6, 5) in the line 3x + 4y − 12 = 0.
22. For triangle A(1,1), B(5,1), C(3,5) find the area, the altitude from A and the median from A.
23. Derive the distance formula d = |Ax₁ + By₁ + C|/√(A² + B²).
24. Show that (x + y − 4) + λ(2x − y + 1) = 0 passes through a fixed point for every λ and find it.
25. A line through (4, 3) has intercepts that sum to 14. Find its equation(s).
26. Show that x + y = 2, 2x − y = 1 and 4x + 3y = 7 are concurrent.
27. Find the equations of the angle bisectors of 3x + 4y − 12 = 0 and 4x + 3y − 12 = 0.
28. Find the lines through the origin making 45° with y = 2x.
29. Find the area of the triangle with vertices (0, 0), (4, 1), (2, 5).
30. Prove that two non-vertical lines are perpendicular if and only if m₁m₂ = −1.

## Chapter Summary

- m = (y₂ − y₁)/(x₂ − x₁) = tan θ; parallel: m₁ = m₂; perpendicular: m₁m₂ = −1.
- tan θ = |(m₂ − m₁)/(1 + m₁m₂)|.
- Forms: point–slope, two-point, slope–intercept, x/a + y/b = 1, normal form, and general form Ax + By + C = 0.
- d = |Ax₁ + By₁ + C|/√(A² + B²); between parallels d = |C₁ − C₂|/√(A² + B²).
- Lines through the intersection of L₁ and L₂: L₁ + λL₂ = 0.

## Answer Key

1. 8/4 = 2.
2. m = 2/3; y-intercept 2; x-intercept −3.
3. y − 4 = −3(x − 1) ⇒ 3x + y − 7 = 0.
4. 2x + y − 4 = 0.
5. x/5 + y/(−2) = 1 ⇒ 2x − 5y = 10.
6. Both slopes are −2/3, and the lines are distinct: parallel.
7. 2x + 3y = 0.
8. |15 + 48 − 10|/13 = 53/13 ≈ 4.08.
9. 12/5.
10. tan θ = √3 ⇒ θ = 60°.
11. tan θ = 7 ⇒ θ ≈ 81.87°.
12. Slopes −k/2 and 3: (−k/2)(3) = −1 ⇒ k = 2/3.
13. 2.5.
14. 3x + 2y − 5 = 0.
15. x + y = 5. (The line through the origin 3x − 2y = 0 also has equal intercepts, both 0, if intercepts of zero are allowed.)
16. (72/25, 21/25).
17. x cos 30° + y sin 30° = 2 (ω = 30°, p = 2).
18. Slopes 4/2 = 2 and 4/2 = 2.
19. ½ · 4 · 3 = 6.
20. 3x + 4y − 15 = 0 and 3x + 4y + 5 = 0.
21. (−6/25, −83/25).
22. Area 8; altitude from A: x − 2y + 1 = 0; median from A: 2x − 3y + 1 = 0.
23. Drop the perpendicular from P to the line; its foot is Q = P − tN with N = (A, B). Substituting Q in the line gives t = (Ax₁ + By₁ + C)/(A² + B²), so PQ = |t|√(A² + B²) = |Ax₁ + By₁ + C|/√(A² + B²).
24. x + y = 4 and 2x − y = −1 hold simultaneously at (1, 3), which makes both brackets zero for any λ.
25. x/a + y/b = 1 with a + b = 14 and 4/a + 3/b = 1 gives a² − 15a + 56 = 0, a = 7 or 8: **x + y = 7** and **3x + 4y = 24**.
26. x + y = 2 and 2x − y = 1 meet at (1, 1); 4 + 3 = 7 ✓.
27. (3x + 4y − 12)/5 = ±(4x + 3y − 12)/5: **x − y = 0** and **7x + 7y − 24 = 0**.
28. y = −3x and y = x/3 (Example 81.4).
29. ½|0 + 4(5) + 2(−1)| = 9.
30. Directions are (1, m₁) and (1, m₂); they are perpendicular iff the dot product 1 + m₁m₂ = 0.
