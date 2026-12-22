# Chapter 112 — Multiple Integrals
*Grade 12+ Advanced · Multivariable Calculus*

## Learning Goals
By the end of this chapter you will be able to:
- Define the double integral ∬ f dA as a limit of Riemann sums and interpret it as signed volume.
- Evaluate double integrals over rectangles with Fubini's theorem (iterated integrals) and explain *why* the order may be swapped.
- Describe a plane region as Type I (vertical slices) or Type II (horizontal slices), set up limits, and **reverse the order of integration** when one order is impossible.
- Change to polar coordinates, with the area element dA = r dr dθ, and use it for disks, sectors, cardioids and the Gaussian integral ∫ e^(−x²) dx = √π.
- Use double integrals for area, volume, average value, mass, centre of mass (centroid), moments and moments of inertia.
- Set up and evaluate triple integrals in rectangular, **cylindrical** (dV = r dz dr dθ) and **spherical** (dV = ρ² sin φ dρ dφ dθ) coordinates.
- Derive and apply the **Jacobian** change-of-variables formula for double and triple integrals.

## Vocabulary
**double integral**, **Riemann sum**, **partition**, **sample point**, **iterated integral**, **Fubini's theorem**, **Cavalieri's principle**, **Type I / Type II region** (vertically / horizontally simple), **reversing the order of integration**, **polar rectangle**, **area element dA**, **volume element dV**, **density function** ρ(x, y), **mass**, **moment** (first moment), **centre of mass / centroid**, **moment of inertia** (second moment), **average value**, **triple integral**, **solid region**, **cylindrical coordinates**, **spherical coordinates**, **Jacobian determinant**, **change of variables**.

*Prerequisites:* single-variable integration (Chapters 102–103), polar coordinates (Chapter 096), parametrised curves and surfaces (Chapters 094–095, 109).

---

## 112.1 From Area Under a Curve to Volume Under a Surface

In single-variable calculus (Chapter 102) the definite integral ∫ₐᵇ f(x) dx is the limit of sums f(xᵢ*) Δx — "height × width". It measures the signed **area** under a curve.

Now let z = f(x, y) be a surface above a rectangle R = [a, b] × [c, d] in the xy-plane. We want the **volume** of the solid under the surface and above R. The recipe is the same four steps — slice, approximate, add, take the limit:

1. **Partition** [a, b] into m pieces of width Δx = (b − a)/m and [c, d] into n pieces of width Δy = (d − c)/n. This chops R into mn small rectangles Rᵢⱼ, each of area ΔA = Δx Δy.
2. **Choose a sample point** (xᵢⱼ*, yᵢⱼ*) in each Rᵢⱼ.
3. **Approximate** the solid over Rᵢⱼ by a box of height f(xᵢⱼ*, yᵢⱼ*): its volume is f(xᵢⱼ*, yᵢⱼ*) ΔA.
4. **Add and take the limit:**

  **∬_R f(x, y) dA = lim (m, n → ∞) Σᵢ Σⱼ f(xᵢⱼ*, yᵢⱼ*) ΔA.**

If the limit exists (it does whenever f is continuous on R), f is *integrable* and the limit is the **double integral**. Where f < 0 the contribution is negative, so in general the double integral is a *signed* volume.

![Riemann sum for a double integral: a 4×4 grid of boxes under the surface](assets/ch112-riemann.svg)

**Why it works.** Over a tiny rectangle a continuous function barely changes, so the box nearly fills the solid; the error over all mn rectangles shrinks to 0 as the grid is refined. Exactly the same argument proves the one-variable result — only the "slices" are now small rectangles instead of small intervals.

**Properties** (all inherited from sums): for integrable f, g and constant c,

- ∬ (f + g) dA = ∬ f dA + ∬ g dA, ∬ c f dA = c ∬ f dA;
- if f ≥ g on R then ∬ f dA ≥ ∬ g dA;
- if R = R₁ ∪ R₂ with overlaps only on edges, ∬_R f dA = ∬_{R₁} f dA + ∬_{R₂} f dA;
- ∬_R 1 dA = area of R (so ∬ c dA = c · Area).

**Example 112.1 (a Riemann sum).** Estimate ∬_R (x² + y²) dA, R = [0, 2] × [0, 2], with a 2 × 2 grid and midpoints as sample points. Compare with the exact value 32/3.

*Solution.*

- Each square has side 1, so ΔA = 1
- The midpoints are (0.5, 0.5), (0.5, 1.5), (1.5, 0.5), (1.5, 1.5)
- The function values are 0.5, 2.5, 2.5, 4.5, whose sum is 10
- Therefore: the estimate is 10 × 1 = **10**
- The exact value is ∫₀² ∫₀² (x² + y²) dx dy = 2 · (8/3) + 2 · (8/3) = 32/3 ≈ 10.67
- The 2 × 2 midpoint estimate is about 6 % low (the surface is convex, so midpoint boxes undershoot).

---

## 112.2 Iterated Integrals and Fubini's Theorem

Computing a limit of 2-D sums is hopeless by hand. The key idea is to *slice the solid* and add up the slices, exactly as one adds up the areas of rectangles in single-variable calculus.

Fix x = x₀. The plane x = x₀ cuts the solid in a cross-section whose area is

  A(x₀) = ∫_c^d f(x₀, y) dy   (integrate in y *holding x fixed*).

![Fubini's idea: integrate each slice, then integrate the slice areas](assets/ch112-fubini.svg)

**Cavalieri's principle:** volume equals the integral of cross-sectional area:

  V = ∫ₐᵇ A(x) dx = ∫ₐᵇ [ ∫_c^d f(x, y) dy ] dx.

The right-hand side is an **iterated integral**: do the inner integral first (treat the other variable as a constant), then the outer one. Slicing the other way gives the other iterated integral. That both give the same number is:

> **Fubini's Theorem.** If f is continuous on R = [a, b] × [c, d], then
>   ∬_R f dA = ∫ₐᵇ ∫_c^d f(x, y) dy dx = ∫_c^d ∫ₐᵇ f(x, y) dx dy.

*Notation.* In ∫ₐᵇ ∫_c^d f dy dx the inner integral (dy) is done first; the limits match the variables from the inside out.

**Why the order does not matter (sketch).** Add the mn box-volumes f(xᵢ*, yⱼ*) ΔxΔy either row by row or column by column; a finite sum can be grouped either way. Taking the limit of the row-grouped sum gives the integral of "inner integral" values; the column-grouped sum gives the other iterated integral. A full proof needs only that f is continuous (so all the inner integrals exist and are themselves continuous functions of the outer variable).

**A product special case.** If f(x, y) = g(x) h(y), then

  ∬_R g(x) h(y) dA = ( ∫ₐᵇ g(x) dx ) ( ∫_c^d h(y) dy ),

because h(y) is a constant while integrating in x, and then the x-integral is a constant that factors out.

**Example 112.2.** Evaluate ∬_R x² y dA for R = [0, 3] × [1, 2].

*Solution.*

- The integrand is a product: ∫₀³ x² dx = 9 and ∫₁² y dy = (4 − 1)/2 = 3/2
- Therefore: the integral is 9 · 3/2 = **27/2**.

*Check by iteration:* ∫₁² ∫₀³ x² y dx dy = ∫₁² 9y dy = 9 · 3/2 = 27/2. ✓

**Example 112.3 (choose the easier order).** Evaluate ∬_R y sin(xy) dA, R = [1, 2] × [0, π].

*Solution.* Integrate in x first, since ∫ y sin(xy) dx = −cos(xy) is easy (the factor y is exactly what the chain rule needs):
∫₁² y sin(xy) dx = [−cos(xy)]_{x=1}^{x=2} = cos y − cos 2y.
Then ∫₀^π (cos y − cos 2y) dy = [sin y − ½ sin 2y]₀^π = 0.
(If we had integrated in y first we would need integration by parts — the order matters for *effort*, not for the answer.) **Answer: 0.**

---

## 112.3 Double Integrals over General Regions

Real regions are rarely rectangles. For a bounded region D, enclose it in a rectangle R and extend f by 0 outside D: ∬_D f dA := ∬_R f̃ dA. In practice we describe D by its slices.

**Type I region** (vertically simple): D = {(x, y) : a ≤ x ≤ b, g₁(x) ≤ y ≤ g₂(x)}.
Every vertical line x = const enters at the bottom curve g₁ and leaves at the top curve g₂:

  ∬_D f dA = ∫ₐᵇ ∫_{g₁(x)}^{g₂(x)} f(x, y) dy dx.

![Type I region between y = x² and y = x](assets/ch112-type1.svg)

**Type II region** (horizontally simple): D = {(x, y) : c ≤ y ≤ d, h₁(y) ≤ x ≤ h₂(y)}:

  ∬_D f dA = ∫_c^d ∫_{h₁(y)}^{h₂(y)} f(x, y) dx dy.

![The same region as a Type II region](assets/ch112-type2.svg)

**Rules for setting limits.**
1. **Draw the region.** Always. Mark where the boundary curves intersect.
2. The **outer** limits are constants (the full range of the outer variable); the **inner** limits are functions of the outer variable (or constants).
3. To find the inner limits, draw a sample slice in the direction of the inner variable and read off where it enters and leaves.
4. For D = region between curves, area(D) = ∬_D 1 dA = ∫ₐᵇ (g₂ − g₁) dx — the single-variable formula of Chapter 103 appears as the *inner integral* ∫ dy = g₂ − g₁.

**Example 112.4.** Evaluate ∬_D xy dA where D is bounded by y = x and y = x².

*Solution.*

- The curves meet where x = x², i.e. x = 0 and x = 1, and x² ≤ x on [0, 1]
- As a Type I region: 0 ≤ x ≤ 1, x² ≤ y ≤ x.

∫₀¹ ∫_{x²}^{x} xy dy dx = ∫₀¹ x · [y²/2]_{x²}^{x} dx = ∫₀¹ x (x² − x⁴)/2 dx = ½ ∫₀¹ (x³ − x⁵) dx = ½ (1/4 − 1/6) = **1/24**.

*Check with Type II:* 0 ≤ y ≤ 1, y ≤ x ≤ √y: ∫₀¹ y [x²/2]_{y}^{√y} dy = ∫₀¹ y (y − y²)/2 dy = ½ (1/3 − 1/4) = 1/24 ✓.

### Reversing the order of integration

Some iterated integrals cannot be done in the given order because the inner antiderivative is not elementary (e^(y²), sin(x²), √(1 + x³)…). The cure is to **sketch the region from the given limits, then re-describe it with the other order.**

![Reversing the order for the triangle 0 ≤ x ≤ y ≤ 1](assets/ch112-reverse.svg)

**Example 112.5.** Evaluate ∫₀¹ ∫ₓ¹ e^(y²) dy dx.

*Solution.* The inner integral ∫ e^(y²) dy has no elementary antiderivative. The limits say 0 ≤ x ≤ 1, x ≤ y ≤ 1: the triangle with vertices (0, 0), (0, 1), (1, 1) (left figure above). Horizontal slices: for fixed y ∈ [0, 1], x runs from 0 to y. So

∫₀¹ ∫₀^y e^(y²) dx dy = ∫₀¹ y e^(y²) dy = [½ e^(y²)]₀¹ = **(e − 1)/2**.

**Common sequence:** sketch → re-slice → swap limits → integrate. Never swap limits without a sketch.

---

## 112.4 Double Integrals in Polar Coordinates

Disks, rings and sectors are awkward in x, y (limits like √(a² − x²)) but trivial in polar coordinates x = r cos θ, y = r sin θ.

**The area element.** A *polar rectangle* is the region r₁ ≤ r ≤ r₂, θ₁ ≤ θ ≤ θ₂. Its area is the difference of two sectors:

  ΔA = ½ r₂² Δθ − ½ r₁² Δθ = ½ (r₂ + r₁)(r₂ − r₁) Δθ = r̄ Δr Δθ,

where r̄ is the average radius. Hence the area element is **dA = r dr dθ** (the extra factor r is *not* optional — far from the origin a fixed Δθ sweeps out more area).

![A polar rectangle: ΔA = r̄ Δr Δθ](assets/ch112-polar.svg)

> **Change to polar coordinates.** If f is continuous on the polar region D = {α ≤ θ ≤ β, h₁(θ) ≤ r ≤ h₂(θ)}, then
>   ∬_D f(x, y) dA = ∫_α^β ∫_{h₁(θ)}^{h₂(θ)} f(r cos θ, r sin θ) r dr dθ.

Use polar coordinates when the region is a disk/annulus/sector or the integrand contains x² + y².

**Example 112.6 (volume).** Find the volume under z = 4 − x² − y² above the disk x² + y² ≤ 4.

*Solution.* In polar coordinates, 0 ≤ r ≤ 2, 0 ≤ θ ≤ 2π, z = 4 − r²:
V = ∫₀^{2π} ∫₀² (4 − r²) r dr dθ = 2π [2r² − r⁴/4]₀² = 2π (8 − 4) = **8π**.

**Example 112.7 (area inside a cardioid).** Find the area enclosed by r = 1 + cos θ.

![Cardioid r = 1 + cos θ](assets/ch112-cardioid.svg)

*Solution.* The curve is traced once for 0 ≤ θ ≤ 2π, and for each θ the region runs from r = 0 to r = 1 + cos θ.
A = ∫₀^{2π} ∫₀^{1 + cos θ} r dr dθ = ½ ∫₀^{2π} (1 + cos θ)² dθ = ½ ∫₀^{2π} (1 + 2 cos θ + ½ + ½ cos 2θ) dθ = ½ (2π + 0 + π + 0) = **3π/2**.
(The inner integral reproduces the polar-area formula A = ½ ∫ r² dθ.)

**Example 112.8 (a sphere cut by a cylinder).** Find the volume inside the sphere x² + y² + z² = 4 and above the plane z = 0, lying over the disk x² + y² ≤ 1.

*Solution.* z = √(4 − r²), 0 ≤ r ≤ 1:
V = ∫₀^{2π} ∫₀¹ √(4 − r²) r dr dθ. Let u = 4 − r², du = −2r dr: ∫₀¹ r √(4 − r²) dr = [−⅓ (4 − r²)^{3/2}]₀¹ = ⅓ (8 − 3√3).
V = **2π (8 − 3√3)/3 ≈ 5.87**.

**Example 112.9 (the Gaussian integral).** Show that I = ∫_{−∞}^{∞} e^(−x²) dx = √π.

*Solution.* The antiderivative is not elementary, but I² is a double integral over the whole plane:
I² = ∫ e^(−x²) dx · ∫ e^(−y²) dy = ∬_{ℝ²} e^(−(x² + y²)) dA.
In polar coordinates (r from 0 to ∞, θ from 0 to 2π):
I² = ∫₀^{2π} ∫₀^∞ e^(−r²) r dr dθ = 2π · [−½ e^(−r²)]₀^∞ = 2π · ½ = π.
Since I > 0, **I = √π**. (This integral is the heart of the normal distribution in statistics, Chapter 106–107.)

---

## 112.5 Applications: Area, Volume, Average, Mass, Centroid, Moments

**Area and volume.** Area(D) = ∬_D 1 dA. The volume between two surfaces z = f(x, y) ≥ g(x, y) over D is ∬_D (f − g) dA.

**Average value.** The average of f over D is f_avg = (1/Area(D)) ∬_D f dA.

**Mass.** A thin plate (lamina) occupying D with **area density** ρ(x, y) (mass per unit area) has total mass

  m = ∬_D ρ(x, y) dA.

**Moments and centre of mass.** The **first moments** are
  M_y = ∬_D x ρ dA (moment about the y-axis), M_x = ∬_D y ρ dA (moment about the x-axis).
(Mnemonic: M_y uses x because it measures how far mass is from the y-axis.) The **centre of mass** is

  (x̄, ȳ) = (M_y / m, M_x / m).

For constant density, (x̄, ȳ) is the **centroid** of the region (the point where a cardboard cut-out balances on a pin). Symmetry shortcut: if D and ρ are symmetric about a line, the centroid lies on that line.

**Moments of inertia** (second moments) measure resistance to rotation:
  I_x = ∬ y² ρ dA, I_y = ∬ x² ρ dA, I_z (about the origin / z-axis) = I_x + I_y = ∬ (x² + y²) ρ dA.
A *radius of gyration* R satisfies I = m R².

**Example 112.10 (mass and centre of mass).** A triangular plate occupies x ≥ 0, y ≥ 0, x + y ≤ 2 with density ρ = x (kg/m²). Find its mass and centre of mass.

*Solution.* D: 0 ≤ x ≤ 2, 0 ≤ y ≤ 2 − x.
m = ∫₀² ∫₀^{2−x} x dy dx = ∫₀² x (2 − x) dx = 4 − 8/3 = 4/3.
M_y = ∫₀² ∫₀^{2−x} x · x dy dx = ∫₀² x² (2 − x) dx = 16/3 − 4 = 4/3.
M_x = ∫₀² ∫₀^{2−x} y · x dy dx = ∫₀² x (2 − x)²/2 dx = ½ (8 − 32/3 + 4) = ½ · 4/3 = 2/3.
So x̄ = (4/3)/(4/3) = **1**, ȳ = (2/3)/(4/3) = **1/2**. The plate is heavier on the right (density grows with x), so x̄ = 1 is bigger than the plain-triangle centroid 2/3.

**Example 112.11 (moment of inertia of a disk).** A uniform disk of radius a and mass M. Find I_z about its centre.

*Solution.*

- ρ = M/(πa²)
- I_z = ∬ (x² + y²) ρ dA = ρ ∫₀^{2π} ∫₀^a r² · r dr dθ = ρ · 2π · a⁴/4 = (M/(πa²)) · (πa⁴/2) = **½ M a²**.

**Example 112.12 (average value).** Find the average of f = x² + y² over the unit disk.

*Solution.* ∬ r² · r dr dθ = 2π/4 = π/2; the area is π. Average = (π/2)/π = **1/2**.

---

## 112.6 Triple Integrals

For a solid region E ⊂ ℝ³ and a function f(x, y, z), partition E into small boxes of volume ΔV = Δx Δy Δz and form Σ f(xᵢ*, yⱼ*, zₖ*) ΔV. The limit is the **triple integral**

  ∭_E f(x, y, z) dV.

With f = 1 it is the volume of E; with f = density ρ it is the mass.

**Fubini for boxes.** On B = [a, b] × [c, d] × [p, q], a continuous f gives ∭_B f dV = ∫ₐᵇ ∫_c^d ∫_p^q f dz dy dx — and any of the six orders of the three integrals gives the same value.

**Type 1 solid** (between two surfaces over a plane region D): E = {(x, y, z): (x, y) ∈ D, u₁(x, y) ≤ z ≤ u₂(x, y)},

  ∭_E f dV = ∬_D [ ∫_{u₁(x,y)}^{u₂(x,y)} f dz ] dA.

So a triple integral is a *double integral of an inner single integral*. Always draw E and its **shadow** D on the xy-plane.

**Example 112.13.** Evaluate ∭_B xyz dV, B = [0, 1] × [0, 2] × [0, 3].

*Solution.* Product form: (∫₀¹ x dx)(∫₀² y dy)(∫₀³ z dz) = (1/2)(2)(9/2) = **9/2**.

**Example 112.14 (tetrahedron).** E is bounded by the coordinate planes and x + y + z = 1. Find (a) its volume and (b) ∭_E z dV.

![Tetrahedron and its shadow D](assets/ch112-tetra.svg)

*Solution.* The shadow is D: 0 ≤ x ≤ 1, 0 ≤ y ≤ 1 − x; z runs from 0 (floor) to 1 − x − y (the slanted plane).
(a) V = ∫₀¹ ∫₀^{1−x} ∫₀^{1−x−y} dz dy dx = ∫₀¹ ∫₀^{1−x} (1 − x − y) dy dx = ∫₀¹ (1 − x)²/2 dx = **1/6**. (This agrees with ⅓ · base · height = ⅓ · ½ · 1.)
(b) ∭ z dV = ∫₀¹ ∫₀^{1−x} (1 − x − y)²/2 dy dx = ∫₀¹ (1 − x)³/6 dx = **1/24**.
So the z-coordinate of the centroid is z̄ = (1/24)/(1/6) = **1/4** — one quarter of the height, as for every pyramid/cone.

**Moments and mass in 3-D.** For density ρ(x, y, z): m = ∭ ρ dV, first moments M_{yz} = ∭ xρ dV, M_{xz} = ∭ yρ dV, M_{xy} = ∭ zρ dV, centre of mass (x̄, ȳ, z̄) = (M_{yz}, M_{xz}, M_{xy})/m, and the moment of inertia about the z-axis is I_z = ∭ (x² + y²) ρ dV.

---

## 112.7 Cylindrical Coordinates

**Cylindrical coordinates** (r, θ, z) are polar coordinates in the xy-plane plus the ordinary height z:

  x = r cos θ, y = r sin θ, z = z; r² = x² + y², tan θ = y/x.

![Cylindrical coordinates](assets/ch112-cylindrical.svg)

A small "cylindrical box" has base area r Δr Δθ (a polar rectangle) and height Δz, so

  **dV = r dz dr dθ.**

> ∭_E f dV = ∫_α^β ∫_{h₁(θ)}^{h₂(θ)} ∫_{u₁(r,θ)}^{u₂(r,θ)} f(r cos θ, r sin θ, z) r dz dr dθ.

Use cylindrical coordinates when E has an **axis of symmetry** (cylinders, cones, paraboloids, anything containing x² + y²). Useful translations: the cylinder x² + y² = a² is r = a; the cone z = √(x² + y²) is z = r; the paraboloid z = x² + y² is z = r².

**Example 112.15.** Find the volume of the solid between the paraboloids z = x² + y² and z = 8 − x² − y².

![Solid between z = r² and z = 8 − r²](assets/ch112-paraboloids.svg)

*Solution.* The surfaces meet where r² = 8 − r², i.e. r = 2 (the common circle is at height 4). For 0 ≤ r ≤ 2, z runs from r² to 8 − r²:
V = ∫₀^{2π} ∫₀² ∫_{r²}^{8−r²} r dz dr dθ = 2π ∫₀² (8 − 2r²) r dr = 2π [4r² − r⁴/2]₀² = 2π (16 − 8) = **16π**.

**Example 112.16 (cone).** Find the volume of the cone bounded by z = r and z = 1 (i.e. z = √(x² + y²) and z = 1).

*Solution.* 0 ≤ r ≤ 1, r ≤ z ≤ 1: V = 2π ∫₀¹ (1 − r) r dr = 2π (1/2 − 1/3) = **π/3** = ⅓ π r²h ✓.

---

## 112.8 Spherical Coordinates

**Spherical coordinates** (ρ, φ, θ):
- ρ ≥ 0 = distance from the origin;
- φ ∈ [0, π] = angle from the positive z-axis (the **polar / colatitude** angle);
- θ ∈ [0, 2π) = the same azimuth angle as in cylindrical coordinates.

  x = ρ sin φ cos θ, y = ρ sin φ sin θ, z = ρ cos φ; ρ² = x² + y² + z².

![Spherical coordinates](assets/ch112-spherical.svg)

**Why r = ρ sin φ:** the distance from the z-axis of a point at spherical radius ρ and polar angle φ is ρ sin φ — so x = (ρ sin φ) cos θ, y = (ρ sin φ) sin θ.

**The volume element.** A *spherical wedge* with sides Δρ, Δφ, Δθ is approximately a box with dimensions
- Δρ (radial),
- ρ Δφ (arc along a meridian),
- ρ sin φ Δθ (arc along a circle of latitude, whose radius is ρ sin φ).

Therefore **dV = ρ² sin φ dρ dφ dθ.** (Section 112.9 derives this from the Jacobian.)

Translations: the sphere x² + y² + z² = a² is ρ = a; the plane z = 0 is φ = π/2; the cone z = √(x² + y²) is φ = π/4; the half-cone z = c·√(x²+y²) is tan φ = 1/c.

**Example 112.17 (volume of a ball).** V = ∫₀^{2π} ∫₀^π ∫₀^a ρ² sin φ dρ dφ dθ = 2π · 2 · a³/3 = **4πa³/3**.

**Example 112.18 ("ice-cream cone").** E lies above the cone φ = π/4 and inside the sphere ρ = a. Find its volume.

*Solution.* 0 ≤ ρ ≤ a, 0 ≤ φ ≤ π/4, 0 ≤ θ ≤ 2π:
V = 2π ∫₀^{π/4} sin φ dφ · a³/3 = 2π (1 − √2/2) a³/3 = **(π a³/3)(2 − √2) ≈ 0.613 a³**.

**Example 112.19 (centroid of a hemisphere).** Solid upper hemisphere ρ ≤ a, z ≥ 0 (0 ≤ φ ≤ π/2). Find z̄.

*Solution.*

- ∭ z dV = ∫₀^{2π} ∫₀^{π/2} ∫₀^a (ρ cos φ) ρ² sin φ dρ dφ dθ = 2π · (a⁴/4) · ½ = π a⁴/4
- The volume is 2πa³/3
- Therefore: z̄ = (π a⁴/4) / (2π a³/3) = **3a/8**.

**Which coordinates?** Rectangular for boxes/planes; cylindrical for an axis (x² + y² appears); spherical for spheres/cones centred at the origin (x² + y² + z² appears).

---

## 112.9 Change of Variables and the Jacobian

Polar, cylindrical and spherical coordinates are special cases of a general substitution rule, the multivariable analogue of u-substitution.

Suppose (x, y) = T(u, v) = (x(u, v), y(u, v)) is a one-to-one differentiable map from a region S in the uv-plane onto D in the xy-plane. A tiny rectangle Δu × Δv in S is carried approximately to the *parallelogram* spanned by the vectors

  T_u Δu = (x_u, y_u) Δu and T_v Δv = (x_v, y_v) Δv.

![A small rectangle maps to a parallelogram](assets/ch112-jacobian.svg)

Its area is the magnitude of the 2-D cross product (determinant):

  ΔA ≈ |x_u y_v − x_v y_u| Δu Δv.

The **Jacobian** of T is

  ∂(x, y)/∂(u, v) = det [ x_u x_v ; y_u y_v ] = x_u y_v − x_v y_u,

and the **change-of-variables formula** is

> ∬_D f(x, y) dA = ∬_S f(x(u, v), y(u, v)) · | ∂(x, y)/∂(u, v) | du dv.

The Jacobian is the local **area-scaling factor** of the map. (It is the 2-D version of dx = (dx/du) du.) Remember the **absolute value**.

**Examples of Jacobians.**
- Polar: x = r cos θ, y = r sin θ: ∂(x, y)/∂(r, θ) = (cos θ)(r cos θ) − (−r sin θ)(sin θ) = **r** ✓.
- Linear map x = au, y = bv: Jacobian ab. (Hence an ellipse of semi-axes a, b has area ab · π.)

**Three variables.** For (x, y, z) = T(u, v, w), dV = |∂(x, y, z)/∂(u, v, w)| du dv dw with the 3×3 determinant of partial derivatives. For spherical coordinates, with x = ρ sin φ cos θ, y = ρ sin φ sin θ, z = ρ cos φ, the determinant (rows: ∂/∂ρ, ∂/∂φ, ∂/∂θ) is

```
| sin φ cos θ      sin φ sin θ      cos φ    |
| ρ cos φ cos θ    ρ cos φ sin θ    −ρ sin φ |
| −ρ sin φ sin θ   ρ sin φ cos θ    0        |
```

Expanding along the bottom row gives ρ² sin φ (sin²φ + cos²φ) = **ρ² sin φ** (positive for 0 ≤ φ ≤ π) ✓. For cylindrical coordinates the Jacobian is r.

**Example 112.20 (a skew region).** Evaluate ∬_D (x² − y²) dA where D is the parallelogram bounded by x + y = 1, x + y = 3, x − y = 0, x − y = 2.

*Solution.* Let u = x + y and v = x − y, so D becomes the rectangle S: 1 ≤ u ≤ 3, 0 ≤ v ≤ 2. Solve: x = (u + v)/2, y = (u − v)/2. Then ∂(x, y)/∂(u, v) = (½)(−½) − (½)(½) = −½, so |J| = ½. Also x² − y² = (x + y)(x − y) = uv. Therefore
∬_D (x² − y²) dA = ∫₁³ ∫₀² uv · ½ dv du = ½ · (∫₁³ u du)(∫₀² v dv) = ½ · 4 · 2 = **4**.

**Example 112.21 (ellipse).** Evaluate ∬_D x² dA over D: x²/4 + y²/9 ≤ 1.

*Solution.*

- Let x = 2u, y = 3v, then D ↔ u² + v² ≤ 1 and |J| = 6
- ∬_D x² dA = ∬_{u²+v²≤1} 4u² · 6 du dv = 24 ∫₀^{2π} ∫₀¹ r² cos²θ · r dr dθ = 24 · (1/4) · π = **6π**.

**Example 112.22 (hyperbolic region).** Find the area of the region in the first quadrant bounded by xy = 1, xy = 2, y = x and y = 3x.

*Solution.*

- Let u = xy, v = y/x, so 1 ≤ u ≤ 2, 1 ≤ v ≤ 3
- It is easier to compute the *inverse* Jacobian: ∂(u, v)/∂(x, y) = | y x −y/x² 1/x | = y/x + y/x = 2v
- Reciprocal: ∂(x, y)/∂(u, v) = 1/(∂(u, v)/∂(x, y)) = 1/(2v).

Area = ∫₁² ∫₁³ 1/(2v) dv du = ½ ln 3 ≈ **0.549**.

---

## Common Mistakes
1. **Forgetting the factor r** in polar (or ρ² sin φ in spherical, r in cylindrical). dx dy ≠ dr dθ.
2. **Wrong limits order:** variable limits on the *outer* integral, or limits that do not match the order of dx, dy. The innermost integral's limits may depend on the outer variables; the outermost limits must be constants.
3. **Swapping the order without re-describing the region.** Swapping dy dx → dx dy while keeping the same numbers is wrong unless the region is a rectangle.
4. **Not drawing the region.** Most wrong-limit errors disappear after a sketch.
5. **Mixing up M_x and M_y**, or dividing by the wrong total (use m = ∬ρ dA, not the area, unless ρ is constant).
6. **Taking θ from 0 to π** for a full circle (needs 2π) or using φ ∈ [0, 2π] in spherical coordinates (φ stops at π).
7. **Dropping the absolute value** on the Jacobian (the area scale factor is always ≥ 0).
8. **Using polar coordinates when the region is a rectangle** or the integrand has no x² + y² — more work, not less.

---

## Practice Sets

### Level A — Skills
1. Evaluate ∬_R (3x² + 2y) dA, R = [0, 1] × [0, 2].
2. Evaluate ∬_R x e^(xy) dA, R = [0, 1] × [0, 1]. (Integrate in y first.)
3. Evaluate ∬_R sin x cos y dA, R = [0, π/2] × [0, π/2].
4. Use a 2 × 2 grid with midpoints to estimate ∬_R (x + y²) dA over R = [0, 2] × [0, 2], then find the exact value.
5. Evaluate ∫₀¹ ∫₀^x (x + y) dy dx.
6. Evaluate ∫₀² ∫₀^{x²} xy dy dx.
7. Reverse the order and evaluate ∫₀² ∫_{x/2}^1 cos(y²) dy dx.
8. Evaluate ∬_D x dA where D is bounded by y = x² and y = 2x.
9. Use polar coordinates: ∬_D (x² + y²) dA, D the disk of radius 2 centred at the origin.
10. Find the area enclosed by the circle r = 2 cos θ using a double integral.
11. Evaluate ∭_{[0,1]³} (x + y + z) dV.
12. Convert the point (x, y, z) = (1, √3, 2) to cylindrical and to spherical coordinates.

### Level B — Applications
13. Find the volume of the solid bounded above by the plane z = 4 and below by the paraboloid z = x² + y².
14. Find the volume in the first octant under the plane 2x + 3y + z = 6.
15. Find the volume of the part of the ball x² + y² + z² ≤ 4 that lies outside the cylinder x² + y² = 1.
16. Find the centroid of the upper half-disk 0 ≤ y ≤ √(a² − x²).
17. A circular plate of radius 1 has density equal to the distance from its centre. Find its mass.
18. Find I_x = ∬ y² dA for the rectangle [0, a] × [0, b] with density 1.
19. Find the average value of f(x, y) = xy over [0, 2] × [0, 3].
20. Find ∬ e^(−(x² + y²)) dA over the first quadrant x ≥ 0, y ≥ 0.
21. Use cylindrical coordinates to find the volume of the solid inside the cone z = √(x² + y²) and below z = 1.
22. Use spherical coordinates to evaluate ∭_B (x² + y² + z²) dV, B the ball of radius a.

### Level C — Challenge / HOTS
23. **Prove** that the polar area element is r dr dθ by computing the Jacobian of x = r cos θ, y = r sin θ and also by the polar-rectangle argument.
24. **Show that** ∫₀^∞ e^(−x²) dx = √π / 2, and hence that ∫_{−∞}^{∞} e^(−x²/2) dx = √(2π).
25. Evaluate ∫₀¹ ∫_{√y}^1 √(x³ + 1) dx dy.
26. Evaluate ∬_D e^((y − x)/(y + x)) dA, where D is the triangle with vertices (0, 0), (1, 0), (0, 1). (Use u = y − x, v = y + x.)
27. **Prove** that the volume of the ellipsoid x²/a² + y²/b² + z²/c² ≤ 1 is (4/3) π a b c.
28. Find the volume common to the two cylinders x² + y² ≤ 1 and y² + z² ≤ 1.
29. Find the moment of inertia of a uniform solid ball (mass M, radius a) about a diameter, and show I = (2/5) M a².
30. **Explain** why ∬_D f dA over a Type I region requires the inner limits to depend on x only, and why Fubini's theorem cannot be applied blindly to ∫₀¹ ∫₀¹ (x² − y²)/(x² + y²)² dy dx and ∫₀¹ ∫₀¹ (x² − y²)/(x² + y²)² dx dy (compute both: they give π/4 and −π/4; f is not continuous at the origin and not absolutely integrable).

---

## Chapter Summary
- **Double integral:** ∬ f dA = lim Σ f(xᵢⱼ*, yᵢⱼ*) ΔA; signed volume under z = f(x, y).
- **Fubini:** on a rectangle (continuous f), ∬ f dA = ∫∫ f dy dx = ∫∫ f dx dy; slice, then add (Cavalieri).
- **General regions:** Type I: ∫ₐᵇ ∫_{g₁(x)}^{g₂(x)} f dy dx; Type II: ∫_c^d ∫_{h₁(y)}^{h₂(y)} f dx dy. Sketch first; reverse order to dodge non-elementary antiderivatives.
- **Polar:** dA = r dr dθ; Gaussian integral ∫_{−∞}^{∞} e^(−x²) dx = √π.
- **Applications:** area = ∬ 1 dA; mass m = ∬ ρ dA; (x̄, ȳ) = (M_y/m, M_x/m); I_z = ∬ (x² + y²) ρ dA; average = (1/Area)∬ f dA.
- **Triple integrals:** dV = dz dy dx; cylindrical dV = r dz dr dθ; spherical dV = ρ² sin φ dρ dφ dθ.
- **Jacobian:** ∬ f dA = ∬ f(x(u, v), y(u, v)) |∂(x, y)/∂(u, v)| du dv; polar J = r, spherical J = ρ² sin φ.
- **Standard results:** ball 4πa³/3; cone ⅓πr²h; ellipsoid 4πabc/3; hemisphere centroid 3a/8; disk I = ½Ma²; solid ball I = ⅖Ma².

---

## Answer Key
**Level A**
1. Split the sum: ∬ 3x² dA = (∫₀¹ 3x² dx)(∫₀² dy) = 1 · 2 = 2 and ∬ 2y dA = (∫₀¹ dx)(∫₀² 2y dy) = 4, total **6**.
2. ∫₀¹ x e^(xy) dy = e^x − 1 (integrate in y), then ∫₀¹ (e^x − 1) dx = e − 2. **e − 2 ≈ 0.718**.
3. (∫ sin x)(∫ cos y) = 1 · 1 = **1**.
4. Midpoints (0.5, 0.5): 0.5 + 0.25 = 0.75
   - (0.5, 1.5): 0.5 + 2.25 = 2.75
   - (1.5, 0.5): 1.75
   - (1.5, 1.5): 3.75
   - Sum = 9, ΔA = 1, so estimate **9**
   - Exact: ∫₀² ∫₀² (x + y²) dx dy = ∫₀² (2 + 2y²) dy = 4 + 16/3 = **28/3 ≈ 9.33**.
5. ∫₀¹ [xy + y²/2]₀^x dx = ∫₀¹ (3/2) x² dx = **1/2**.
6. ∫₀² x · (x⁴/2) dx = ∫₀² x⁵/2 dx = 64/12 = **16/3**.
7. Region 0 ≤ y ≤ 1, 0 ≤ x ≤ 2y: ∫₀¹ 2y cos(y²) dy = [sin y²]₀¹ = **sin 1 ≈ 0.841**.
8. Meet at x = 0, 2; 2x ≥ x² there. ∫₀² x (2x − x²) dx = 16/3 − 4 = **4/3**.
9. ∫₀^{2π} ∫₀² r² · r dr dθ = 2π · 4 = **8π**.
10. r = 2 cos θ is a circle of radius 1 for −π/2 ≤ θ ≤ π/2: ∫ ∫₀^{2cos θ} r dr dθ = ∫ 2cos²θ dθ = **π**.
11. By symmetry 3 · ∭ x dV = 3 · ½ = **3/2**.
12. r = √(1 + 3) = 2, θ = arctan(√3) = π/3 (first quadrant), z = 2: **(2, π/3, 2)**. ρ = √(1 + 3 + 4) = 2√2, φ = arccos(2/(2√2)) = arccos(√2/2) = π/4, θ = π/3: **(2√2, π/4, π/3)**.

**Level B**
13. Paraboloid meets plane at r = 2. V = ∫₀^{2π} ∫₀² (4 − r²) r dr dθ = **8π**.
14. Triangle in xy: 2x + 3y ≤ 6. V = ∫₀³ ∫₀^{(6−2x)/3} (6 − 2x − 3y) dy dx = ∫₀³ (6 − 2x)²/6 dx = **6** (pyramid: ⅓ · 3 · 6 = 6 ✓).
15. Outside the cylinder: 1 ≤ r ≤ 2 (sphere meets r = 2 at z = 0), z from −√(4 − r²) to √(4 − r²). V = 2π ∫₁² 2 √(4 − r²) r dr = 4π · ⅓ · 3^{3/2} = **4π√3 ≈ 21.77**.
16. x̄ = 0 by symmetry
   - Area = πa²/2
   - ∬ y dA = ∫₀^π ∫₀^a r sin θ · r dr dθ = (a³/3)(2) = 2a³/3
   - ȳ = (2a³/3)/(πa²/2) = **4a/(3π)**
   - Centroid (0, 4a/(3π)).
17. m = ∫₀^{2π} ∫₀¹ r · r dr dθ = **2π/3**.
18. ∫₀^b ∫₀^a y² dx dy = a b³/3. **I_x = ab³/3**.
19. ∬ xy dA = (∫₀² x dx)(∫₀³ y dy) = 2 · 9/2 = 9; area 6; average = **3/2**.
20. Polar over 0 ≤ θ ≤ π/2: (π/2) · ½ = **π/4** (equals (√π/2)² ✓).
21. V = ∫₀^{2π} ∫₀¹ ∫_r^1 r dz dr dθ = 2π ∫₀¹ (r − r²) dr = 2π/6 = **π/3**.
22. ∫₀^{2π} ∫₀^π ∫₀^a ρ² · ρ² sin φ dρ dφ dθ = 2π · 2 · a⁵/5 = **4πa⁵/5**.

**Level C**
23. J = x_r y_θ − x_θ y_r = (cos θ)(r cos θ) − (−r sin θ)(sin θ) = r(cos² + sin²) = r > 0, so dA = r dr dθ
   - Polar-rectangle: ΔA = ½(r₂² − r₁²)Δθ = r̄ Δr Δθ
   - Take the limit.
24. By symmetry ∫₀^∞ = ½ ∫_{−∞}^∞ = √π/2 (also first-quadrant polar integral gives (π/2)(1/2) = π/4 = I₊²). For ∫ e^(−x²/2) dx put x = √2 t: dx = √2 dt, so the integral is √2 √π = **√(2π)**.
25. Region 0 ≤ y ≤ 1, √y ≤ x ≤ 1 ⇔ 0 ≤ x ≤ 1, 0 ≤ y ≤ x². So ∫₀¹ x² √(x³ + 1) dx (u = x³ + 1) = (2/9)(2√2 − 1) ≈ **0.406**.
26. u = y − x, v = y + x
   - x = (v − u)/2, y = (v + u)/2, |J| = ½
   - D: 0 ≤ v ≤ 1, −v ≤ u ≤ v
   - ∫₀¹ ∫_{−v}^{v} e^(u/v) · ½ du dv = ½ ∫₀¹ v (e − e⁻¹) dv = **(e − e⁻¹)/4 = sinh(1)/2 ≈ 0.588**.
27. Put x = au, y = bv, z = cw: |J| = abc, region becomes the unit ball of volume 4π/3, so V = **(4/3)πabc**.
28. By symmetry take the part with x, y, z ≥ 0 and multiply by 8
   - Over the quarter-disk in xy, 0 ≤ z ≤ √(1 − y²) (the tighter constraint)
   - Volume = 8 ∫₀¹ ∫₀^{√(1−y²)} √(1 − y²) dx dy = 8 ∫₀¹ (1 − y²) dy = 8 · 2/3 = **16/3**.
29. ρ_mass = 3M/(4πa³). I = ρ_mass ∭ (x² + y²) dV = ρ_mass ∭ ρ² sin²φ · ρ² sin φ dρ dφ dθ = ρ_mass · (a⁵/5) · 2π · (4/3) = (3M/(4πa³)) · 8πa⁵/15 = **2Ma²/5**.
30. For a Type I region the *outer* variable ranges over a fixed interval, and the inner limits describe the slice for each fixed x, so they can depend only on x
   - Direct computation: ∫₀¹ (x² − y²)/(x² + y²)² dy = 1/(1 + x²) (since ∂/∂y [y/(x² + y²)] = (x² − y²)/(x² + y²)²), so the first iterated integral is ∫₀¹ dx/(1 + x²) = π/4, by antisymmetry the other is −π/4
   - Different values, because |f| is not integrable near the origin (∬ |f| dA = ∞) — Fubini's hypothesis fails.
