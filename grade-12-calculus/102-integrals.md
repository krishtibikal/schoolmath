# Chapter 102 — Integrals and the Fundamental Theorem
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Find antiderivatives and evaluate indefinite integrals using the standard table.
- Integrate by substitution, by parts and by partial fractions.
- Use the special integrals ∫dx/(x² ± a²), ∫dx/√(a² − x²), ∫dx/√(x² ± a²), ∫√(a² − x²) dx and ∫√(x² ± a²) dx.
- Approximate areas with left, right, midpoint, trapezoid, lower and upper sums.
- Define the definite integral as a limit of sums and evaluate simple ones from the definition.
- State and apply both parts of the Fundamental Theorem of Calculus (FTC).
- Use properties of definite integrals, including the "King" property and even/odd symmetry.
- Interpret definite integrals as net change and average value.

## Vocabulary
**antiderivative**, **indefinite integral**, **constant of integration**, **Riemann sum**, **partition**, **lower sum**, **upper sum**, **definite integral**, **integrand**, **limits of integration**, **signed area**, **Trapezoid Rule**, **Fundamental Theorem of Calculus**, **substitution**, **integration by parts**, **partial fractions**, **even/odd function**, **net change**, **average value**.

---

## 102.1 Antiderivatives and Indefinite Integrals
F is an **antiderivative** of f if F′(x) = f(x). Two antiderivatives of the same function differ by a constant (a consequence of the MVT), so all of them are written

  ∫ f(x) dx = F(x) + C  (the **indefinite integral**).

Integration is linear: ∫[a f + b g] dx = a∫f dx + b∫g dx. You can always check an answer by differentiating it.

| ∫ f(x) dx | Result | ∫ f(x) dx | Result |
|---|---|---|---|
| ∫ xⁿ dx (n ≠ −1) | xⁿ⁺¹/(n + 1) + C | ∫ 1/x dx | ln\|x\| + C |
| ∫ eˣ dx | eˣ + C | ∫ aˣ dx | aˣ/ln a + C |
| ∫ cos x dx | sin x + C | ∫ sin x dx | −cos x + C |
| ∫ sec² x dx | tan x + C | ∫ csc² x dx | −cot x + C |
| ∫ sec x tan x dx | sec x + C | ∫ csc x cot x dx | −csc x + C |
| ∫ 1/(1 + x²) dx | arctan x + C | ∫ 1/√(1 − x²) dx | arcsin x + C |
| ∫ tan x dx | ln\|sec x\| + C | ∫ cot x dx | ln\|sin x\| + C |
| ∫ sec x dx | ln\|sec x + tan x\| + C | ∫ csc x dx | ln\|csc x − cot x\| + C |

**Example 102.1.** ∫(3x² − 4x + 5) dx = x³ − 2x² + 5x + C.

**Example 102.2.** ∫(√x + 1/x²) dx = (2/3)x^(3/2) − 1/x + C.

**Example 102.3 (reduce first).** ∫ x²/(x − 1) dx. Divide: x²/(x − 1) = x + 1 + 1/(x − 1), so the integral is x²/2 + x + ln\|x − 1\| + C.

**Example 102.4 (trig identities).** Use cos 2x = 1 − 2sin²x = 2cos²x − 1:
∫ sin²x dx = ∫(1 − cos 2x)/2 dx = x/2 − (sin 2x)/4 + C, and ∫ cos²x dx = x/2 + (sin 2x)/4 + C.

**Odd powers.** For ∫ sinᵐx cosⁿx dx with n odd, peel off one cosine and put u = sin x. Example: ∫ sin²x cos³x dx = ∫ u²(1 − u²) du = sin³x/3 − sin⁵x/5 + C.

## 102.2 Integration by Substitution
If u = g(x), then ∫ f(g(x)) g′(x) dx = ∫ f(u) du. Choose u as an "inside" function whose derivative also appears.

![u-substitution steps](assets/ch102-usub.svg)

**Example 102.5.** ∫ x e^(x²) dx: u = x², du = 2x dx ⇒ ½∫eᵘ du = ½ e^(x²) + C.

**Example 102.6.** ∫ 2x/(x² + 1) dx = ln(x² + 1) + C (the form ∫f′/f dx = ln\|f\|).

**Example 102.7.** ∫ sec²x/(1 + tan x) dx = ln\|1 + tan x\| + C, and ∫ dx/(x ln x) = ln\|ln x\| + C.

**Definite substitution.** Change the limits with the variable and you never return to x.

**Example 102.8.** ∫₀¹ x(x² + 1)³ dx:

- Substitute u = x² + 1: x = 0 → u = 1 and x = 1 → u = 2.
- Integrate: ½∫₁² u³ du = ½ · (16 − 1)/4 = **15/8**.

## 102.3 Special Integrals
Memorise these (they come from the inverse-trig and log derivatives):

1. ∫ dx/(x² + a²) = (1/a) arctan(x/a) + C
2. ∫ dx/(x² − a²) = (1/2a) ln\|(x − a)/(x + a)\| + C
3. ∫ dx/(a² − x²) = (1/2a) ln\|(a + x)/(a − x)\| + C
4. ∫ dx/√(a² − x²) = arcsin(x/a) + C
5. ∫ dx/√(x² + a²) = ln\|x + √(x² + a²)\| + C, and ∫ dx/√(x² − a²) = ln\|x + √(x² − a²)\| + C
6. ∫ √(a² − x²) dx = (x/2)√(a² − x²) + (a²/2) arcsin(x/a) + C
7. ∫ √(x² + a²) dx = (x/2)√(x² + a²) + (a²/2) ln(x + √(x² + a²)) + C

![Area of a semicircle gives the arcsin integral](assets/ch102-semicircle.svg)

Formula 6 is geometric: ∫₀^a √(a² − x²) dx is a quarter-disc of area πa²/4. Check with the formula: (a²/2)·arcsin 1 = πa²/4. ✓

**Example 102.9 (completing the square).** ∫ dx/(x² + 2x + 5) = ∫ dx/((x + 1)² + 2²) = ½ arctan((x + 1)/2) + C.

**Example 102.10.** ∫ dx/(x² − 4) = ¼ ln\|(x − 2)/(x + 2)\| + C.

**Example 102.11.** ∫₀³ √(9 − x²) dx = (a²/2)(π/2) with a = 3 = **9π/4** (quarter of a disc of radius 3).

**Example 102.12.** ∫ √(x² + 4) dx = (x/2)√(x² + 4) + 2 ln(x + √(x² + 4)) + C.

## 102.4 Integration by Parts
From (uv)′ = u′v + uv′:

  ∫ u dv = uv − ∫ v du.

Choose u by **LIATE**: Logarithmic, Inverse trig, Algebraic, Trigonometric, Exponential (earlier letter = u).

**Example 102.13.** ∫ x eˣ dx: u = x, dv = eˣ dx ⇒ x eˣ − ∫eˣ dx = (x − 1)eˣ + C.

**Example 102.14.** ∫ ln x dx: u = ln x, dv = dx ⇒ x ln x − ∫ 1 dx = x ln x − x + C.

**Example 102.15.** ∫ arcsin x dx = x arcsin x − ∫ x/√(1 − x²) dx = x arcsin x + √(1 − x²) + C.

**Example 102.16 (repeat).** ∫ x² cos x dx = x² sin x − ∫ 2x sin x dx = x² sin x + 2x cos x − 2 sin x + C.

**Example 102.17 (cyclic).** I = ∫ eˣ sin x dx = −eˣ cos x + ∫ eˣ cos x dx = −eˣ cos x + eˣ sin x − I. So 2I = eˣ(sin x − cos x) and I = eˣ(sin x − cos x)/2 + C.

**Example 102.18 (the eˣ[f + f′] rule).** ∫ eˣ[f(x) + f′(x)] dx = eˣ f(x) + C. For instance ∫ eˣ(1/x − 1/x²) dx = eˣ/x + C, and ∫ eˣ(sin x + cos x) dx = eˣ sin x + C.

**Example 102.19.** ∫ sec³x dx = ½ sec x tan x + ½ ln\|sec x + tan x\| + C (by parts with u = sec x, dv = sec²x dx).

## 102.5 Partial Fractions
For a rational function P/Q with deg P < deg Q (divide first if not), factor Q and split:

| Factor in Q | Terms |
|---|---|
| (x − a) | A/(x − a) |
| (x − a)² | A/(x − a) + B/(x − a)² |
| (x² + bx + c), irreducible | (Ax + B)/(x² + bx + c) |

![Partial fraction decomposition](assets/ch102-partial.svg)

**Example 102.20.** ∫ (3x + 5)/((x − 1)(x + 3)) dx.

- Partial fractions: write (3x + 5)/((x − 1)(x + 3)) = A/(x − 1) + B/(x + 3), so 3x + 5 = A(x + 3) + B(x − 1).
- Set x = 1: A = 2.
- Set x = −3: B = 1.
- Result: 2 ln\|x − 1\| + ln\|x + 3\| + C.

**Example 102.21 (irreducible quadratic).** 1/(x(x² + 1)) = 1/x − x/(x² + 1), so ∫ = ln\|x\| − ½ ln(x² + 1) + C.

**Example 102.22 (definite).** ∫₁² dx/(x(x + 1)) = ∫₁²[1/x − 1/(x + 1)] dx = ln 2 − ln(3/2) = **ln(4/3)**.

## 102.6 Riemann Sums
To approximate the area under f on [a, b], split into n subintervals of width Δx = (b − a)/n and sum f(xᵢ*)·Δx.

- **Left sum:** xᵢ* = left endpoint. **Right sum:** right endpoint. **Midpoint sum:** midpoint.
- **Trapezoid Rule:** Tₙ = (Δx/2)[f(x₀) + 2f(x₁) + … + 2f(xₙ₋₁) + f(xₙ)].

![Left sum](assets/ch102-left.svg)
![Right sum](assets/ch102-right.svg)
![Midpoint sum](assets/ch102-midpoint.svg)

For an increasing function the left sum underestimates and the right sum overestimates. In general, the **lower sum** L(P) uses the minimum of f on each subinterval and the **upper sum** U(P) the maximum; L(P) ≤ area ≤ U(P).

![Lower and upper sums](assets/ch102-lowerupper.svg)

**Example 102.23.** f(x) = x² on [0, 2], n = 4, Δx = 0.5.
Left: 0.5(0 + 0.25 + 1 + 2.25) = **1.75**. Right: 0.5(0.25 + 1 + 2.25 + 4) = **3.75**. The true area is 8/3 ≈ 2.667, between them. Trapezoid: average of left and right = 2.75.

![Trapezoid rule](assets/ch102-trapezoid.svg)

## 102.7 The Definite Integral as a Limit of Sums
  ∫ₐᵇ f(x) dx = lim (n→∞) Σᵢ₌₁ⁿ f(a + iΔx) Δx, with Δx = (b − a)/n,

whenever the limit exists (continuous f always works).

Useful sums: Σi = n(n + 1)/2, Σi² = n(n + 1)(2n + 1)/6, Σi³ = [n(n + 1)/2]².

**Example 102.24.** Evaluate ∫₀² x² dx from the definition. Δx = 2/n, xᵢ = 2i/n:
Σ (4i²/n²)(2/n) = (8/n³) · n(n + 1)(2n + 1)/6 = (4/3)(1 + 1/n)(2 + 1/n) → (4/3)(2) = **8/3**.

**Example 102.25.** lim Σᵢ₌₁ⁿ n/(n² + i²) = lim (1/n) Σ 1/(1 + (i/n)²) = ∫₀¹ dx/(1 + x²) = arctan 1 = **π/4**.

**Signed area.** Area below the x-axis counts negatively. To find total area, split at the zeros of f.

![Signed area](assets/ch102-signed.svg)

## 102.8 The Fundamental Theorem of Calculus
**Part 1.** If f is continuous on [a, b] and A(x) = ∫ₐˣ f(t) dt, then A′(x) = f(x).

![FTC Part 1 — accumulated area](assets/ch102-ftc.svg)

**Part 2.** If F′ = f on [a, b], then ∫ₐᵇ f(x) dx = F(b) − F(a) = [F(x)]ₐᵇ.

**Chain rule form.** d/dx ∫_{g(x)}^{h(x)} f(t) dt = f(h(x))h′(x) − f(g(x))g′(x).

**Example 102.26.** d/dx ∫ₓ^{x²} dt/t (x > 0) = (1/x²)(2x) − 1/x = **1/x**.

**Example 102.27.** d/dx ∫₀^{x²} cos t dt = 2x cos(x²).

**Example 102.28.** Evaluate ∫₀^{π/2} cos x dx, ∫₁² x⁻² dx and ∫₀^{π/4} sec²x dx.

- ∫₀^{π/2} cos x dx = sin(π/2) − sin 0 = 1.
- ∫₁² x⁻² dx = [−1/x]₁² = 1/2.
- ∫₀^{π/4} sec²x dx = tan(π/4) = 1.

**Example 102.29 (by parts, definite).** ∫₀^π x sin x dx = [−x cos x]₀^π + ∫₀^π cos x dx = π + 0 = **π**.

## 102.9 Properties of Definite Integrals
1. ∫ₐᵇ f dx = −∫ᵦᵃ f dx, and ∫ₐᵃ f dx = 0.
2. **Additivity:** ∫ₐᵇ f dx = ∫ₐᶜ f dx + ∫ᶜᵇ f dx, for any c (use it for \|f\| and piecewise f).
3. **Reflection:** ∫ₐᵇ f(x) dx = ∫ₐᵇ f(a + b − x) dx.
4. **King property:** ∫₀ᵃ f(x) dx = ∫₀ᵃ f(a − x) dx.
5. **Doubling:** ∫₀²ᵃ f(x) dx = 2∫₀ᵃ f(x) dx if f(2a − x) = f(x), and 0 if f(2a − x) = −f(x).
6. **Symmetry:** ∫₋ₐᵃ f dx = 2∫₀ᵃ f dx for even f, and 0 for odd f.
7. **Comparison:** if f ≤ g on [a, b] then ∫f ≤ ∫g; and \|∫f\| ≤ ∫\|f\|.

![Even and odd functions](assets/ch102-evenodd.svg)

![King property](assets/ch102-king.svg)

**Example 102.30 (odd).** ∫₋π/2^π/2 sin⁷x dx = **0**, and ∫₋₂² (x⁵ + 3) dx = 0 + 3·4 = **12**.

**Example 102.31 (King).** I = ∫₀^(π/2) sin x/(sin x + cos x) dx.

- Apply property 4: I = ∫₀^(π/2) cos x/(cos x + sin x) dx.
- Add: 2I = ∫₀^(π/2) 1 dx = π/2, so **I = π/4**.

**Example 102.32 (King, with x factor).** J = ∫₀^π x sin x/(1 + cos²x) dx.

- Replace x by π − x: J = ∫₀^π (π − x) sin x/(1 + cos²x) dx.
- Add the two forms: 2J = π∫₀^π sin x/(1 + cos²x) dx = π[−arctan(cos x)]₀^π = π(π/4 + π/4) = π²/2.
- So **J = π²/4**.

**Example 102.33.** I = ∫₀^(π/2) ln sin x dx = ∫₀^(π/2) ln cos x dx, so 2I = ∫₀^(π/2) ln(sin x cos x) dx = ∫₀^(π/2) ln(sin 2x) dx − (π/2) ln 2. Substituting t = 2x, ∫₀^(π/2) ln sin 2x dx = ½∫₀^π ln sin t dt = I. So 2I = I − (π/2) ln 2 and **I = −(π/2) ln 2**.

**Example 102.34 (absolute value).** ∫₀² \|x² − 1\| dx = ∫₀¹(1 − x²) dx + ∫₁²(x² − 1) dx = 2/3 + 4/3 = **2**.

## 102.10 Net Change and Average Value
**Net change:** ∫ₐᵇ F′(x) dx = F(b) − F(a). If v(t) is velocity, ∫v dt is **displacement**, while ∫\|v\| dt is **total distance**.

**Average value:** f_avg = (1/(b − a)) ∫ₐᵇ f(x) dx.

**Example 102.35.** v(t) = t² − 4t + 3 on [0, 4].

- Antiderivative F = t³/3 − 2t² + 3t.
- F(0) = 0, F(1) = 4/3, F(3) = 0, F(4) = 4/3.
- Displacement = F(4) − F(0) = **4/3**.
- Since v changes sign at t = 1 and t = 3, distance = 4/3 + 4/3 + 4/3 = **4**.

**Example 102.36.** Average value of x² on [0, 3] = (1/3)(9) = **3**.

---

## Common Mistakes
- **Forgetting + C** on indefinite integrals (not needed for definite ones).
- **∫ 1/x dx = ln x**: it must be ln\|x\|; and ∫ xⁿ dx = xⁿ⁺¹/(n+1) fails for n = −1.
- **Not changing limits** (or not changing back) in substitution.
- **∫ f g dx = ∫f dx · ∫g dx.** There is no product rule for integrals; use parts or substitution.
- **Using ∫₋ₐᵃ = 2∫₀ᵃ on an odd function** (the answer is 0).
- **Sign errors in parts** (the minus in uv − ∫v du) and wrong LIATE choice.
- **Ignoring sign changes** when asked for total area or distance.
- **Skipping the division** when deg P ≥ deg Q in partial fractions.
- **Misapplying the King property**: it needs the limits 0 to a (or the general a + b − x form).

## Practice Sets

### Level A — Fluency
1. ∫(3x² − 4x + 5) dx
2. ∫(√x + 1/x²) dx
3. ∫ cos 5x dx
4. ∫ x e^(x²) dx
5. ∫ dx/(x² + 9)
6. ∫ sin²x dx
7. ∫ 2x/(x² + 1) dx
8. ∫₀¹ x(x² + 1)³ dx
9. ∫₀^(π/2) cos x dx
10. ∫₁² x⁻² dx
11. ∫₀^(π/4) sec²x dx
12. For f(x) = x² on [0, 2] with n = 4, find the left and right Riemann sums.
13. ∫₋₂² (x⁵ + 3) dx
14. ∫ x eˣ dx
15. Find d/dx ∫ₓ^(x²) dt/t for x > 0.
16. Find the average value of x² on [0, 3].

### Level B — Application
17. ∫ ln x dx
18. ∫₀³ √(9 − x²) dx
19. ∫ dx/(x² − 4)
20. ∫ dx/(x² + 2x + 5)
21. ∫ (3x + 5)/((x − 1)(x + 3)) dx
22. ∫ dx/(x(x² + 1))
23. ∫ x² cos x dx
24. ∫ eˣ(1/x − 1/x²) dx
25. ∫ eˣ sin x dx
26. ∫ sec²x/(1 + tan x) dx
27. ∫₀^π x sin x dx
28. ∫₀^(π/2) sin x/(sin x + cos x) dx
29. ∫₋π/2^π/2 sin⁷x dx
30. ∫₀² \|x² − 1\| dx
31. ∫₁² dx/(x(x + 1))
32. Evaluate ∫₀² x² dx as a limit of sums.

### Level C — Challenge
33. ∫₀^π x sin x/(1 + cos²x) dx
34. ∫₀^(π/2) ln sin x dx
35. ∫ arcsin x dx
36. ∫ √(x² + 4) dx
37. ∫₀^π x/(1 + sin x) dx
38. Evaluate lim (n→∞) Σᵢ₌₁ⁿ n/(n² + i²).
39. ∫₀² √x/(√x + √(2 − x)) dx
40. ∫ sec x dx (show that the result is ln\|sec x + tan x\| + C by differentiating).
41. Find d/dx ∫₀^(x²) cos t dt.
42. A particle has v(t) = t² − 4t + 3 on [0, 4]. Find its displacement and the total distance.
43. ∫ x²/(x − 1) dx
44. ∫ sin²x cos³x dx

## Answer Key
1. x³ − 2x² + 5x + C
2. (2/3)x^(3/2) − 1/x + C
3. (sin 5x)/5 + C
4. ½ e^(x²) + C
5. (1/3) arctan(x/3) + C
6. x/2 − (sin 2x)/4 + C
7. ln(x² + 1) + C
8. 15/8
9. 1
10. 1/2
11. 1
12. Left = 1.75; right = 3.75
13. 12
14. (x − 1)eˣ + C
15. 1/x
16. 3
17. x ln x − x + C
18. 9π/4
19. ¼ ln\|(x − 2)/(x + 2)\| + C
20. ½ arctan((x + 1)/2) + C
21. 2 ln\|x − 1\| + ln\|x + 3\| + C
22. ln\|x\| − ½ ln(x² + 1) + C
23. x² sin x + 2x cos x − 2 sin x + C
24. eˣ/x + C
25. eˣ(sin x − cos x)/2 + C
26. ln\|1 + tan x\| + C
27. π
28. π/4
29. 0
30. 2
31. ln(4/3)
32. Σ (2i/n)²(2/n) = (4/3)(1 + 1/n)(2 + 1/n) → 8/3
33. π²/4
34. −(π/2) ln 2
35. x arcsin x + √(1 − x²) + C
36. (x/2)√(x² + 4) + 2 ln(x + √(x² + 4)) + C
37. π. Use the King property: 2I = ∫₀^π [x + (π − x)]/(1 + sin x) dx = π∫₀^π dx/(1 + sin x) = π · 2 = 2π, since ∫₀^π dx/(1 + sin x) = [tan x − sec x]₀^π = 2.
38. π/4 (Example 102.25)
39. 1. By the King property on [0, 2], 2I = ∫₀² 1 dx = 2.
40. d/dx ln(sec x + tan x) = (sec x tan x + sec²x)/(sec x + tan x) = sec x, so the result holds.
41. 2x cos(x²)
42. Displacement 4/3; total distance 4
43. x²/2 + x + ln\|x − 1\| + C
44. sin³x/3 − sin⁵x/5 + C

## Chapter Summary
- ∫ f dx = F + C; check by differentiating. Know the standard table, including the trig and inverse-trig forms.
- **Substitution** u = g(x) (change limits for definite integrals); **parts** ∫u dv = uv − ∫v du with LIATE; **partial fractions** after dividing improper fractions.
- Special integrals: arctan, arcsin, logarithmic and the square-root forms from completing the square.
- A definite integral is the limit of Riemann sums; lower ≤ area ≤ upper.
- FTC: d/dx ∫ₐˣ f = f(x), and ∫ₐᵇ f = F(b) − F(a).
- Properties: additivity, reflection, King, even/odd symmetry, doubling.
- Net change = ∫ rate; average value = (1/(b − a)) ∫ f. Areas and volumes continue in the next chapter.
