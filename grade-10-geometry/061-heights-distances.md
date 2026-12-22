# Chapter 61 — Applications of Trigonometry: Heights and Distances
*Grade 10*

## Learning Goals
By the end of this chapter you will be able to:
- Define the **line of sight**, the **angle of elevation** and the **angle of depression**, and draw a correct figure from a word problem.
- Use sin, cos, tan (and the exact values for 30°, 45°, 60°) in a right triangle to find a height or a distance that cannot be measured directly.
- Solve problems that need **two right triangles** (two observation points, a building and a tower, a flagstaff on a tower).
- Handle shadows, ladders, kites, bridges, rivers, aeroplanes and boats.
- Derive and use the general formula for the height of an object seen from two points on a line to its foot.

## Vocabulary
**line of sight**, **horizontal line**, **angle of elevation**, **angle of depression**, **right triangle**, **opposite / adjacent / hypotenuse**, **tangent ratio**, **alternate angles**, **shadow**, **clinometer**, **complementary angles**.

---

## 61.1 The Tools: Trigonometric Ratios for Right Triangles

In a right triangle with an acute angle θ:
- sin θ = opposite ÷ hypotenuse, cos θ = adjacent ÷ hypotenuse, **tan θ = opposite ÷ adjacent**.

Almost every heights-and-distances problem needs only **tan**, because we usually know (or want) the height (opposite side) and the horizontal distance (adjacent side). Use sin or cos when a ladder, rope or line of sight (the hypotenuse) is involved.

**Exact values to remember.**

![Special right triangles](assets/ch061-special-triangles.svg)

| θ | 30° | 45° | 60° |
|---|---|---|---|
| sin θ | ½ | √2/2 | √3/2 |
| cos θ | √3/2 | √2/2 | ½ |
| tan θ | 1/√3 ≈ 0.577 | 1 | √3 ≈ 1.732 |

These come from the 45-45-90 triangle (sides 1, 1, √2) and the 30-60-90 triangle (sides 1, √3, 2). For other angles use a calculator (degree mode) or a table.

---

## 61.2 Line of Sight, Angle of Elevation and Angle of Depression

The **line of sight** is the straight line from the observer's eye to the object being viewed.

- **Angle of elevation:** the angle between the line of sight and the **horizontal line through the eye**, when the object is **above** the horizontal (we look **up**).
- **Angle of depression:** the same, when the object is **below** the horizontal (we look **down**).

![Angle of elevation and angle of depression](assets/ch061-elevation-depression.svg)

**Key fact: both angles are measured from the horizontal, never from the vertical.** The angle of depression from A (above) to B (below) equals the angle of elevation from B up to A. They are **alternate angles** between the parallel lines (the horizontal through A and the ground line through B).

**Steps for every problem.**
1. **Draw a clear figure.** Show the vertical object, the ground, the observer, the horizontal and the lines of sight. Mark known lengths and angles.
2. **Find the right triangle(s).** Name the angle and decide which sides are opposite, adjacent and hypotenuse.
3. **Choose the ratio** (tan for height and base; sin or cos with the hypotenuse).
4. **Solve** and give units. State approximations (take √3 = 1.732, √2 = 1.414).
5. **Check** that the answer is reasonable (a taller angle ⇒ a taller object for the same distance).

---

## 61.3 One Right Triangle

![Height of a tower from the ground](assets/ch061-one-triangle.svg)

If an observer stands d metres from the foot of a vertical tower and sees its top at an elevation θ (ignore the observer's height unless it is given), then

**tan θ = h ÷ d, so h = d tan θ, d = h ÷ tan θ.**

**Example 61.1.** The elevation of the top of a tower from a point 30 m from its foot is 60°. Find the height.
tan 60° = h/30 ⇒ h = 30√3 ≈ **51.96 m**.

**Example 61.2.** From the top of a 20 m cliff the angle of depression of a boat is 30°. How far is the boat from the foot of the cliff, and how long is the line of sight?
The angle in the right triangle at the boat is 30° (alternate angles). tan 30° = 20/d ⇒ d = 20√3 ≈ **34.64 m**. sin 30° = 20/L ⇒ L = **40 m**.

**Example 61.3 (observer's height).** A student whose eye is 1.5 m above the ground stands 20 m from a flagpole and sees its top at 45°.

- The vertical gain is 20 tan 45° = 20 m.
- The pole's height = 20 + 1.5 = **21.5 m**.

**Example 61.4 (kite).** A kite is flying on a 100 m string held at ground level, making 60° with the ground (assume the string is straight). Height = 100 sin 60° = 50√3 ≈ **86.60 m**.

---

## 61.4 Shadows

The sun's rays are (very nearly) parallel. A vertical pole of height h casts a shadow of length s on level ground. The angle between the ray and the ground is the **angle of elevation of the sun**, θ.

![Shadow of a tower](assets/ch061-shadow.svg)

**tan θ = h ÷ s.** If the shadow equals the height, tan θ = 1 and θ = 45°.

**Example 61.5.** A 6 m pole casts a shadow of 2√3 m. tan θ = 6/(2√3) = √3 ⇒ θ = **60°**.

**Example 61.6.** The sun's elevation is 30°; a tower casts a 40 m shadow. h = 40 tan 30° = 40/√3 ≈ **23.09 m**.

**Example 61.7 (change of shadow).** The shadow of a tower is 40 m longer when the sun's elevation is 30° than when it is 60°. Find the height.
Let h be the height. Shadow at 30° is h/tan 30° = h√3; at 60° it is h/tan 60° = h/√3. Their difference: h√3 − h/√3 = 40 ⇒ h(2/√3) = 40 ⇒ h = 20√3 ≈ **34.64 m**. (Check: shadows 60 m and 20 m, a difference of 40 m.)

---

## 61.5 Ladders and Walls

A ladder of length L leaning on a wall at angle θ with the ground reaches a height h = L sin θ and its foot is at distance d = L cos θ from the wall.

![Ladder against a wall](assets/ch061-ladder.svg)

**Example 61.8.** A 10 m ladder makes 60° with the ground. h = 10 sin 60° = 5√3 ≈ **8.66 m**; d = 10 cos 60° = **5 m**.

**Example 61.9.** A 13 m ladder reaches a window 12 m high. d = √(169 − 144) = 5 m, and sin θ = 12/13 ⇒ θ = **67.38°**, a steep, safe angle (safe ladder angles are about 75°).

---

## 61.6 Two Right Triangles: Two Observation Points

When the observer moves toward or away from the object, we get two right triangles sharing the same height.

![Two angles of elevation](assets/ch061-two-triangles.svg)

**Setup.** A tower CT has height h. A is a point at distance d + x from C, and B is a point closer, at distance x, with AB = d. At A the elevation is 30°, at B it is 60°.
- In △TBC: tan 60° = h/x ⇒ x = h/√3.
- In △TAC: tan 30° = h/(d + x) ⇒ d + x = h√3.
Subtract: d = h√3 − h/√3 = h(2/√3), so **h = (√3/2) d** and x = d/2.

**Example 61.10.** The elevation of the top of a tower changes from 30° to 60° when the observer walks 40 m toward it. Find its height and the observer's final distance from the foot.
h = (√3/2)(40) = 20√3 ≈ **34.64 m**; x = d/2 = **20 m**. Check: tan 60° = 34.64/20 = 1.732 ✓; tan 30° = 34.64/60 = 0.577 ✓.

**General formula.** If the elevations at the two points are α (far) and β (near) and the points are d apart, then h = d ÷ (cot α − cot β), because the far distance is h cot α and the near distance is h cot β. For α = 30°, β = 60°: cot 30° − cot 60° = √3 − 1/√3 = 2/√3, so h = d√3/2, as above.

**Example 61.11 (complementary angles).** The angles of elevation of the top of a tower from two points at distances 4 m and 9 m from its base, in the same straight line on the same side, are complementary. Find the height.
Let the angles be θ and 90° − θ. tan θ = h/4 and tan(90° − θ) = cot θ = h/9. Multiply: tan θ cot θ = 1 = h²/36 ⇒ **h = 6 m**. (In general h = √(ab).)

**Example 61.12 (walking away).** A girl stands 50 m from a tower and sees the top at 60°. She walks directly away until she sees it at 30°. How far did she walk?

- The height is 50√3.
- The new distance is h/tan 30° = 50√3 · √3 = 150 m.
- She walked 150 − 50 = **100 m**.

---

## 61.7 Two Objects: A Building and a Tower; A Flagstaff on a Tower

![Building and tower](assets/ch061-building-tower.svg)

**Example 61.13.** From the top of a 30 m building, the angle of depression of the foot of a tower is 45° and the angle of elevation of its top is 30°. Find the height of the tower.
The horizontal distance to the tower is the same for both triangles (the building's height over tan 45°): d = 30/tan 45° = 30 m. The top of the tower is d tan 30° = 30/√3 = 10√3 ≈ 17.32 m **above the observer's eye level** (top of the building). So the tower is 30 + 10√3 ≈ **47.32 m**.

**Example 61.14 (flagstaff).** A flagstaff 5 m long stands on top of a tower. From a point on the ground the angles of elevation of the bottom and top of the flagstaff are 45° and 60°. Find the tower's height.
Let the tower be h and the distance d. tan 45° = h/d ⇒ d = h. tan 60° = (h + 5)/d = (h + 5)/h = √3 ⇒ h + 5 = √3 h ⇒ h(√3 − 1) = 5 ⇒ h = 5/(√3 − 1) = 5(√3 + 1)/2 ≈ **6.83 m**.

**Example 61.15 (two towers).** Two towers stand 60 m apart.

- From the top of the taller (80 m) the angle of depression of the top of the shorter is 30°.
- The drop = 60 tan 30° = 20√3 ≈ 34.64, so the shorter tower is 80 − 34.64 = **45.36 m**.

**Example 61.16 (two poles, a road between).** Two poles of equal height stand on opposite sides of an 80 m wide road.

- From a point between them the elevations are 60° and 30°.
- Let the height be h.
- Then h/tan 60° + h/tan 30° = 80 ⇒ h(1/√3 + √3) = 80 ⇒ h = 20√3 ≈ **34.64 m**.
- The point is h/√3 = 20 m from one pole and h√3 = 60 m from the other.

---

## 61.8 Bridges, Rivers and Boats

![Width of a river](assets/ch061-river.svg)

**Example 61.17 (river).** A tree T stands on the far bank directly across from a point A on the near bank. A second point B is on the near bank, 40√3 m from A. From B, ∠ABT = 30°. Find the width of the river.
In right triangle TAB (right angle at A): tan 30° = AT/AB ⇒ AT = 40√3 / √3 = **40 m**.

**Example 61.18 (lighthouse and ships).** From the top of a 75 m lighthouse the angles of depression of two ships are 30° and 45°.
- Same side of the lighthouse: the ships are 75/tan 30° = 75√3 ≈ 129.9 m and 75/tan 45° = 75 m from its foot, so they are 75(√3 − 1) ≈ **54.90 m** apart.
- Opposite sides: 75√3 + 75 = 75(√3 + 1) ≈ **204.90 m** apart.

**Example 61.19 (bridge).** From a point on a bridge 20 m above the water, the angles of depression to the two banks (opposite sides) are 30° and 45°. The horizontal distances are 20/tan 30° = 20√3 and 20/tan 45° = 20, so the river is 20(√3 + 1) ≈ **54.64 m** wide.

**Example 61.20 (moving boat).** From the top of a 100 m lighthouse a boat approaching the shore is seen at depression 30°, and 2 minutes later at 60°.

- First distance = 100√3 ≈ 173.21 m, second = 100/√3 ≈ 57.74 m.
- It moved 115.47 m in 2 minutes, i.e. 57.74 m/min.
- The remaining 57.74 m will take **1 more minute**.

**Example 61.21 (aeroplane).** An aeroplane flying horizontally at a height of 3000√3 m is seen at an elevation of 60° and, 15 seconds later, at 30° (moving away).

- Horizontal distances: h/tan 60° = 3000 m and h/tan 30° = 9000 m.
- It flew 6000 m in 15 s, a speed of 400 m/s = **1440 km/h**.

**Example 61.22 (cliff and ship).** From a ship's deck, 10 m above water, the base of a cliff is seen at depression 30° and its top at elevation 60°.

- Horizontal distance = 10/tan 30° = 10√3 ≈ 17.32 m.
- Height above the deck = 10√3 · tan 60° = 30 m, so the cliff is 10 + 30 = **40 m** high.

---

## 61.9 A General Formula for a Flagstaff on a Tower

If a flagstaff of length ℓ stands on a tower and, from a point on the ground, the elevations of the foot and the top of the flagstaff are α and β (β > α), then the tower height is

H = ℓ tan α ÷ (tan β − tan α).

*Derivation.* d = H/tan α and also d = (H + ℓ)/tan β. So H tan β = (H + ℓ) tan α ⇒ H(tan β − tan α) = ℓ tan α. For ℓ = 5, α = 45°, β = 60°: H = 5/(√3 − 1) ≈ 6.83, as in Example 61.14.

---

## Common Mistakes
- **Measuring the angle from the vertical.** Elevation and depression are always measured from the **horizontal**.
- **Mixing up opposite and adjacent**, giving tan θ = d/h instead of h/d.
- **Forgetting the observer's height** (add it when the eye is above ground) or **the height of the building** in "two-object" problems.
- **Using degrees or radians incorrectly.** Set the calculator to degree mode.
- **Taking the angle of depression inside the wrong triangle.** Use alternate angles: it equals the angle at the object, between the ground and the line of sight.
- **Treating two sides as equal when they aren't** (e.g. assuming the walking distance equals the distance to the tower).
- **Rounding early.** Keep exact values (√3, 1/√3) as long as possible.
- **Poor figures.** Most errors come from a wrong sketch. Label every known length and the right-angle markers.

---

## Practice Sets

### Level A — Skills
1. The angle of elevation of the top of a tower from a point 30 m from its foot is 60°. Find its height.
2. A 15 m ladder leans against a wall making 60° with the ground. How high does it reach and how far is its foot from the wall?
3. A 6 m pole casts a shadow of 2√3 m. Find the sun's elevation.
4. A kite is on a 100 m string at 60° with the ground. Find its height (assume the string is straight).
5. The elevation of the top of a 20 m tree is 30°. How far is the observer from the tree?
6. From a point 10 m from the foot of a pole, the elevation of its top is 45°. Find the height.
7. From the top of a 20 m cliff the angle of depression of a boat is 30°. Find the boat's distance from the foot of the cliff and the length of the line of sight.
8. A 13 m ladder reaches a window 12 m high. Find the distance of its foot from the wall and the angle it makes with the ground.
9. What is the sun's elevation when the shadow of a tower equals its height?
10. A kite string 50 m long, tied to the ground, makes 30° with the ground. How high is the kite?

### Level B — Applications
11. From the top of a 75 m lighthouse, the angles of depression of two ships on the same side are 30° and 45°. How far apart are the ships?
12. The same lighthouse, but the ships are on opposite sides. Find the distance.
13. The angles of elevation of the top of a tower from two points at distances 4 m and 9 m from its base, on the same line and the same side, are complementary. Show that the tower is 6 m high.
14. The elevation of the top of a tower changes from 30° to 60° when the observer walks 40 m toward it. Find the height of the tower and the final distance.
15. A 5 m flagstaff stands on a tower. From a point on the ground the angles of elevation of the bottom and top of the flagstaff are 45° and 60°. Find the height of the tower.
16. The shadow of a tower is 40 m longer when the sun's elevation is 30° than when it is 60°. Find the height of the tower.
17. From the top of a 30 m building, the angle of depression of the foot of a tower is 45° and the angle of elevation of its top is 30°. Find the height of the tower.
18. From a point on a bridge 20 m above the water, the angles of depression to the two banks on opposite sides are 30° and 45°. Find the width of the river.
19. A point A is directly across the river from a tree T. A point B is 40√3 m from A along the near bank, and ∠ABT = 30°. Find the width of the river.
20. From a window 15 m above the street, the angle of elevation of the top of the opposite house is 30° and the angle of depression of its foot is 45°. Find the height of the opposite house.
21. From the top of a 100 m lighthouse a boat is seen at depression 30°; two minutes later (moving toward the lighthouse) at 60°. How long will it take to reach the lighthouse from there?
22. The angle of elevation of a tower from a point A is 30°; on moving 20 m toward its foot it becomes 60°. Find the height.

### Level C — Challenge
23. Show that if the elevations of a tower from two collinear points d apart (and on the same side) are α (far) and β (near), then h = d ÷ (cot α − cot β).
24. Two poles of equal height stand on opposite sides of a road 80 m wide. From a point between them the angles of elevation of the tops are 60° and 30°. Find the height of the poles and the distances of the point from the poles.
25. A vertical tower is surmounted by a flagstaff of height ℓ. From a point on the plane, the elevations of the bottom and top of the flagstaff are α and β. Prove that the tower's height is ℓ tan α ÷ (tan β − tan α).
26. From a ship's deck, 10 m above the water, the base of a cliff is seen at depression 30° and its top at elevation 60°. Find the distance of the cliff from the ship and the height of the cliff.
27. The angles of elevation of the top of a tower from two points at distances a and b from its base (same line, same side) are complementary. Prove that the height is √(ab).
28. A statue 1.6 m tall stands on a pedestal. From a point on the ground the elevations of the top of the statue and of the top of the pedestal are 60° and 45°. Find the height of the pedestal.
29. Two towers are 60 m apart. From the top of the taller (80 m) the angle of depression of the top of the shorter is 30°. Find the height of the shorter tower.
30. An aeroplane flying horizontally at a height of 3000√3 m is seen at an elevation of 60° and, 15 seconds later, at 30° (moving away). Find its speed in km/h.

---

## Chapter Summary
- **Angle of elevation/depression** is measured between the line of sight and the **horizontal**; the angle of depression from A to B equals the angle of elevation from B to A.
- **tan θ = height ÷ horizontal distance**; use sin or cos when the hypotenuse (ladder, string) is involved.
- Exact values: tan 30° = 1/√3, tan 45° = 1, tan 60° = √3.
- For two observation points: set up two right triangles with a common height and solve the two equations; h = d ÷ (cot α − cot β).
- Draw a clean figure, label all given data, add the observer's or building's height when needed, and check your answer for reasonableness.

---

## Answer Key
1. h = 30 tan 60° = 30√3 ≈ **51.96 m**.
2. Height = 15 sin 60° = 7.5√3 ≈ **12.99 m**; foot = 15 cos 60° = **7.5 m**.
3. tan θ = 6/(2√3) = √3 ⇒ **60°**.
4. 100 sin 60° = 50√3 ≈ **86.60 m**.
5. d = 20/tan 30° = 20√3 ≈ **34.64 m**.
6. h = 10 tan 45° = **10 m**.
7. d = 20/tan 30° = 20√3 ≈ **34.64 m**; line of sight = 20/sin 30° = **40 m**.
8. d = √(13² − 12²) = **5 m**; sin θ = 12/13 ⇒ θ ≈ **67.38°**.
9. tan θ = 1 ⇒ **45°**.
10. 50 sin 30° = **25 m**.
11. 75√3 − 75 = 75(√3 − 1) ≈ **54.90 m**.
12. 75√3 + 75 = 75(√3 + 1) ≈ **204.90 m**.
13. tan θ = h/4 and tan(90° − θ) = h/9, so (h/4)(h/9) = 1 ⇒ h² = 36 ⇒ **h = 6 m**.
14. h = (√3/2)(40) = 20√3 ≈ **34.64 m**; final distance **20 m**.
15. h = 5/(√3 − 1) = 5(√3 + 1)/2 ≈ **6.83 m**.
16. h√3 − h/√3 = 40 ⇒ h = 20√3 ≈ **34.64 m**.
17. 30 + 30 tan 30° = 30 + 10√3 ≈ **47.32 m**.
18. 20√3 + 20 = 20(√3 + 1) ≈ **54.64 m**.
19. tan 30° = w/(40√3) ⇒ w = 40√3/√3 = **40 m**.
20. Horizontal distance = 15/tan 45° = 15 m; height = 15 + 15 tan 30° = 15 + 5√3 ≈ **23.66 m**.
21. Distances 100√3 and 100/√3 differ by 200/√3 ≈ 115.47 m in 2 min ⇒ 57.74 m/min; remaining 57.74 m ⇒ **1 minute**.
22. d = h cot 30° − h cot 60° = h(√3 − 1/√3) = 20 ⇒ h = 10√3 ≈ **17.32 m**.
23. Far point: horizontal distance h cot α. Near point: h cot β. Their difference is d, so h(cot α − cot β) = d.
24. h/tan 60° + h/tan 30° = 80 ⇒ h = 20√3 ≈ **34.64 m**; distances 20 m and 60 m.
25. See 92.9: H tan β = (H + ℓ) tan α ⇒ H = ℓ tan α/(tan β − tan α).
26. Distance = 10/tan 30° = 10√3 ≈ **17.32 m**; height = 10 + 10√3 · √3 = **40 m**.
27. h/a = tan θ, h/b = tan(90° − θ) = cot θ ⇒ h²/(ab) = 1 ⇒ h = √(ab).
28. Let the pedestal be H, distance d: d = H (tan 45° = 1) and tan 60° = (H + 1.6)/H ⇒ H(√3 − 1) = 1.6 ⇒ H ≈ **2.19 m**.
29. 80 − 60 tan 30° = 80 − 20√3 ≈ **45.36 m**.
30. 6000 m in 15 s = 400 m/s = **1440 km/h**.
