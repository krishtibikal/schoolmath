# Chapter 119 — Number Theory Proofs and Cryptography
*Grade 12+ Advanced · Number Theory*

## Learning Goals
By the end of this chapter you will be able to:
- Prove standard facts about **divisibility** and use the **division algorithm** (Euclid's division lemma).
- Compute **gcd** (HCF) with the **Euclidean algorithm** and prove **Bézout's identity**.
- Prove **Euclid's lemma**, the **Fundamental Theorem of Arithmetic**, and that there are infinitely many primes.
- Compute and prove with **congruences** (modular arithmetic), including **modular inverses**.
- Solve **linear congruences** and systems by the **Chinese Remainder Theorem**.
- State and prove **Fermat's Little Theorem** and **Euler's Theorem**.
- Explain and carry out **RSA** encryption and decryption with small numbers.

## Vocabulary
**divisor**, **multiple**, **prime**, **composite**, **division algorithm**, **quotient**, **remainder**, **gcd (HCF)**, **lcm**, **relatively prime (coprime)**, **Euclidean algorithm**, **Bézout coefficients**, **Euclid's lemma**, **Fundamental Theorem of Arithmetic (FTA)**, **congruence**, **modulus**, **residue**, **modular inverse**, **Chinese Remainder Theorem (CRT)**, **Euler's totient φ(n)**, **Fermat's Little Theorem**, **Euler's Theorem**, **public key**, **private key**, **RSA**.

*This chapter relies on the proof methods of Chapter 118 (direct, contradiction, induction, well-ordering) and extends the number-theory section of Chapter 108.*

---

## 119.1 Divisibility

**Definition.** For integers a, b with a ≠ 0, **a divides b** (a | b) if b = ak for some integer k. Then a is a **divisor** (factor) of b and b is a **multiple** of a.

**Theorem 119.1 (basic properties).** For all integers a, b, c, x, y:
1. a | a, and 1 | a.  (Reflexive)
2. If a | b and b | c then a | c.  (Transitive)
3. If a | b and a | c then a | (bx + cy).  (Linear combination)
4. If a | b and b | a then a = ±b.
5. If a | b and b ≠ 0 then |a| ≤ |b|.

*Proof.* (2) b = ak, c = bm ⇒ c = a(km). (3) b = ap, c = aq ⇒ bx + cy = a(px + qy). (4) b = ak, a = bm ⇒ a = akm ⇒ km = 1 ⇒ k = ±1. (5) b = ak with k ≠ 0, so |b| = |a||k| ≥ |a|. ∎

**Example 119.1.** *Show that if 6 | n and 4 | n then 12 | n.*

- From 4 | n, n = 4k
- Since 6 | n = 4k and 6 | 6k, 6 divides 6k − 4k = 2k, so 2k = 6m, k = 3m, and n = 12m. ∎

### The Division Algorithm (Euclid's division lemma)
**Theorem 119.2.** For integers a and b > 0 there are **unique** integers q (quotient) and r (remainder) with
**a = bq + r,  0 ≤ r < b.**

*Proof (existence via well-ordering).* The set S = {a − bk : k ∈ ℤ, a − bk ≥ 0} is non-empty (take k = −|a|) and so has a least element r = a − bq. If r ≥ b then r − b = a − b(q + 1) ∈ S is smaller than r: contradiction. So 0 ≤ r < b.
*Uniqueness.* If a = bq + r = bq′ + r′ with 0 ≤ r, r′ < b then b(q − q′) = r′ − r, so b divides a number of absolute value < b, so it is 0: r = r′, q = q′. ∎

**Example 119.2.** 100 = 7·14 + 2; −100 = 7·(−15) + 5 (the remainder is never negative).

### Divisibility tests, proved
Write n = dₖ10ᵏ + ⋯ + d₁10 + d₀. Since 10 ≡ 1 (mod 9) and 10 ≡ 1 (mod 3), n has the same remainder as the digit sum for 9 and 3 (justified in 119.5). Since 10 ≡ −1 (mod 11), n ≡ d₀ − d₁ + d₂ − ⋯ (mod 11).

---

## 119.2 GCD, the Euclidean Algorithm, and Bézout

**Definition.** For integers a, b not both 0, **gcd(a, b)** (also called **HCF**) is the largest positive integer dividing both. a and b are **coprime** (relatively prime) if gcd(a, b) = 1. The **lcm** is the least positive common multiple.

**Lemma 119.3.** If a = bq + r then **gcd(a, b) = gcd(b, r)**.
*Proof.* Any common divisor of a and b divides r = a − bq; any common divisor of b and r divides a = bq + r. The two sets of common divisors are equal, so their largest elements are equal. ∎

### The Euclidean algorithm
Repeat division until the remainder is 0; the last non-zero remainder is the gcd.

**Example 119.3.** Find gcd(1071, 462).
1071 = 2·462 + 147
462 = 3·147 + 21
147 = 7·21 + 0
So **gcd = 21**.

![Euclid's algorithm with squares](assets/ch119-euclid-squares.svg)

*Geometric meaning:* cut the biggest possible squares from a rectangle; the last square side is the gcd. The algorithm terminates because remainders strictly decrease and are non-negative. It is fast: each two steps at least halve the larger number (Problem 28).

### Bézout's identity
**Theorem 119.4 (Bézout).** For integers a, b not both zero, there exist integers x, y with **ax + by = gcd(a, b)**. Moreover, gcd(a, b) is the **smallest positive** integer of the form ax + by.

*Proof.* Let S = {ax + by > 0 : x, y ∈ ℤ}, non-empty, so it has a least element d = ax₀ + by₀. Divide: a = dq + r, 0 ≤ r < d. Then r = a − dq = a(1 − qx₀) + b(−qy₀) is of the form ax + by, so if r > 0 it would be a smaller element of S: contradiction. So r = 0 and d | a; likewise d | b. So d is a common divisor; any common divisor g divides ax₀ + by₀ = d, so g ≤ d. Hence d = gcd(a, b). ∎

**Back-substitution (extended Euclid).** Example 119.3 backwards:
21 = 462 − 3·147
147 = 1071 − 2·462
⇒ 21 = 462 − 3(1071 − 2·462) = **−3·1071 + 7·462**. Check: −3213 + 3234 = 21. ✔

**Example 119.4.** Find Bézout coefficients for gcd(252, 198).
252 = 1·198 + 54;  198 = 3·54 + 36;  54 = 1·36 + 18;  36 = 2·18 + 0 ⇒ gcd = 18.
18 = 54 − 36 = 54 − (198 − 3·54) = 4·54 − 198 = 4(252 − 198) − 198 = **4·252 − 5·198**. Check: 1008 − 990 = 18. ✔

**Corollary 119.5.** a and b are coprime ⇔ there are integers x, y with ax + by = 1.
**Corollary 119.6.** If c | ab and gcd(c, a) = 1, then c | b. *Proof.* cx + ay = 1 ⇒ b = cbx + aby; c divides both terms. ∎ (Problem 15.)

### gcd and lcm
**Theorem 119.7.** gcd(a, b) · lcm(a, b) = |ab| (a, b > 0). (Proved in 119.3 from prime factorization; also written "HCF × LCM = product of the two numbers".)

**Example 119.5.** gcd(924, 630) = 42 (924 = 630 + 294; 630 = 2·294 + 42; 294 = 7·42), so lcm = 924·630/42 = 13860.

---

## 119.3 Primes and the Fundamental Theorem of Arithmetic

**Definition.** An integer p > 1 is **prime** if its only positive divisors are 1 and p. Otherwise it is **composite**.

**Lemma 119.8.** Every integer n > 1 has a prime divisor.
*Proof (well-ordering).* Let d be the least divisor of n with d > 1. If d were composite, d = ef with 1 < e < d, and e | n would be a smaller divisor > 1. So d is prime. ∎ (Also proved by strong induction in Example 118.35.)

**Lemma 119.9 (trial division).** If n is composite then n has a prime divisor p ≤ √n. *Proof.* n = ab with 1 < a ≤ b; then a² ≤ ab = n, so a ≤ √n; take a prime divisor of a. ∎

**Example 119.6.** *Is 211 prime?* √211 ≈ 14.5; test primes 2, 3, 5, 7, 11, 13: none divide 211. So 211 is prime.

![Sieve of Eratosthenes](assets/ch119-sieve.svg)

**Theorem 119.10 (Euclid's lemma).** If p is prime and p | ab then p | a or p | b.
*Proof.* Suppose p ∤ a. Since p's only positive divisors are 1 and p, gcd(p, a) = 1. By Corollary 119.6, p | b. ∎

By induction: if p | a₁a₂⋯aₙ then p | aᵢ for some i. In particular if p | q₁q₂⋯qₘ with all qⱼ prime then p = qⱼ for some j.

**Theorem 119.11 (Fundamental Theorem of Arithmetic).** Every integer n ≥ 2 can be written as a product of primes, and this is **unique** apart from the order of the factors.

*Proof.* **Existence:** Example 118.35 (strong induction).
**Uniqueness.** Suppose n = p₁p₂⋯pᵣ = q₁q₂⋯qₛ are two prime factorizations. Induct on r. Since p₁ | q₁⋯qₛ, Euclid's lemma gives p₁ = qⱼ for some j; reorder so j = 1 and cancel: p₂⋯pᵣ = q₂⋯qₛ. Apply the induction hypothesis to this smaller number. (If one side becomes 1, the other must too, since a product of primes exceeds 1.) ∎

**Why uniqueness is not automatic.** In the set E = {2, 4, 6, 8, …} of even numbers, "primes" are numbers not a product of two elements of E: 2, 6, 10, … Then 60 = 2·30 = 6·10 and both factorizations use E-primes (30 = 2·15 is not a product of two evens). Uniqueness fails; it truly depends on Euclid's lemma.

### Consequences
- **gcd and lcm via factorization.** If a = ∏pᵢ^{αᵢ}, b = ∏pᵢ^{βᵢ}: gcd = ∏pᵢ^{min(αᵢ, βᵢ)}, lcm = ∏pᵢ^{max(αᵢ, βᵢ)}; and min + max = α + β gives gcd·lcm = ab.
- **Irrationality of √n.** If n is not a perfect square then √n is irrational: if √n = a/b in lowest terms then a² = nb²; every prime in a² appears to an even power, so every prime in n appears to an even power (as b² also has even powers), so n is a perfect square. This generalizes Examples 118.16–118.17.
- **Number of divisors.** If n = ∏pᵢ^{αᵢ}, then n has ∏(αᵢ + 1) positive divisors. For 360 = 2³·3²·5: (4)(3)(2) = 24.

**Example 119.7.** *gcd(360, 2310).* 360 = 2³·3²·5; 2310 = 2·3·5·7·11. min exponents: 2·3·5 = 30; lcm = 2³·3²·5·7·11 = 27720; check 360·2310/30 = 27720. ✔

**Theorem 119.12 (Euclid: infinitely many primes).** Proved by contradiction in Example 118.15; the key step uses Lemma 119.8.

**Remarks.** There are arbitrarily long gaps between primes (n! + 2, …, n! + n are all composite). The **Prime Number Theorem** says the number of primes ≤ x is about x/ln x. Unsolved: are there infinitely many **twin primes** (p, p + 2)?

**Example 119.8.** *If 2ⁿ − 1 is prime then n is prime.*

- If n = ab with a, b > 1, then 2ⁿ − 1 = (2ᵃ)ᵇ − 1 = (2ᵃ − 1)(2^{a(b−1)} + ⋯ + 2ᵃ + 1), a proper factorization
- (The converse fails: 2¹¹ − 1 = 2047 = 23·89.)

---

## 119.4 Congruences (Modular Arithmetic)

**Definition.** For a positive integer m (the **modulus**), **a ≡ b (mod m)** means m | (a − b). Equivalently, a and b leave the same remainder on division by m.

![Mod 7 clock](assets/ch119-clock-mod7.svg)

**Theorem 119.13.** Congruence mod m is an **equivalence relation** (reflexive, symmetric, transitive), and if a ≡ b and c ≡ d (mod m) then
- a + c ≡ b + d,
- a − c ≡ b − d,
- ac ≡ bd,
- aⁿ ≡ bⁿ for every n ≥ 0.

*Proof.* Write a = b + mk, c = d + ml. Then a + c = b + d + m(k + l); ac = bd + m(bl + dk + mkl). Powers follow by induction. ∎

So congruences can be added, subtracted, multiplied and raised to powers. **Division is not allowed freely**: 2·3 ≡ 2·8 (mod 10) but 3 ≢ 8.

The **residue classes** mod m, [0], [1], …, [m − 1], form the set ℤₘ, with +, × defined on classes. (Compare equivalence classes in Chapter 108.)

**Example 119.9.** *Remainder of 2¹⁰⁰ mod 7.* 2³ = 8 ≡ 1 (mod 7), so 2¹⁰⁰ = 2^{3·33 + 1} = (2³)³³·2 ≡ 1·2 = 2.

**Example 119.10 (digit-sum tests).** 10 ≡ 1 (mod 9), so 10ᵏ ≡ 1 and n = Σdₖ10ᵏ ≡ Σdₖ (mod 9).

- Therefore: **9 | n ⇔ 9 | (digit sum)**
- 123456789 has digit sum 45, so it is divisible by 9
- With 10 ≡ −1 (mod 11), 123456789: alternating sum from the right 9 − 8 + 7 − 6 + 5 − 4 + 3 − 2 + 1 = 5, so 123456789 ≡ 5 (mod 11).

**Example 119.11 (last digits).** *Last digit of 7²²².*

- 7¹ = 7, 7² = 49 ≡ 9, 7³ ≡ 3, 7⁴ ≡ 1 (mod 10)
- 222 = 4·55 + 2, so 7²²² ≡ 7² ≡ 9
- Last two digits: 7⁴ = 2401 ≡ 1 (mod 100), so 7²²² ≡ 7² = 49.

**Example 119.12 (proving no solutions).** *x² + y² = 4z + 3 has no integer solutions.*

- Squares are 0 or 1 (mod 4), so x² + y² ≡ 0, 1, 2 (mod 4), never 3. ∎
- Also: no integer of the form 4k + 3 is a sum of two squares.

### Modular inverses
**Theorem 119.14.** a has an inverse mod m (an a′ with aa′ ≡ 1 mod m) ⇔ gcd(a, m) = 1. The inverse is unique mod m.
*Proof.* If gcd(a, m) = 1, Bézout gives ax + my = 1, so ax ≡ 1 (mod m). Conversely, aa′ = 1 + mk implies any common divisor of a and m divides 1. ∎

**Example 119.13.** *Inverse of 12 mod 35.* 35 = 2·12 + 11; 12 = 1·11 + 1. So 1 = 12 − 11 = 12 − (35 − 2·12) = 3·12 − 35. Inverse = **3** (3·12 = 36 ≡ 1). ✔

**Example 119.14.** *Inverse of 5 mod 17:*

- 5·7 = 35 = 2·17 + 1, so **7**
- *Inverse of 13 mod 40:* 13·37 = 481 = 12·40 + 1, so **37**.

In ℤₚ for prime p, every non-zero residue is invertible: ℤₚ is a **field**. (In ℤ₆, 2 has no inverse because gcd(2, 6) = 2.)

**The unit group.** The residues coprime to m: for m = 12: {1, 5, 7, 11}. Their number is φ(12) = 4.

### Euler's totient φ
φ(n) = number of integers in {1, …, n} coprime to n. Rules:
- φ(p) = p − 1; φ(pᵏ) = pᵏ − pᵏ⁻¹ = pᵏ(1 − 1/p).
- φ(mn) = φ(m)φ(n) if gcd(m, n) = 1 (follows from CRT below).
- In general φ(n) = n ∏_{p | n}(1 − 1/p).

**Example 119.15.** φ(20) = 20(1 − 1/2)(1 − 1/5) = 8:

- {1, 3, 7, 9, 11, 13, 17, 19}
- φ(100) = 100·(1/2)(4/5) = 40
- φ(36) = 36·(1/2)(2/3) = 12
- φ(55) = φ(5)φ(11) = 4·10 = 40.

---

## 119.5 Linear Congruences

Solve **ax ≡ b (mod m)**.

**Theorem 119.15.** Let g = gcd(a, m).
- If g ∤ b there is **no** solution.
- If g | b there are exactly **g** solutions mod m. They are found by dividing through: (a/g)x ≡ (b/g) (mod m/g), which has a unique solution mod m/g, then x₀ + k(m/g), k = 0, …, g − 1.

*Proof.* If x is a solution, ax − b = mk, so g | b. If g | b, divide by g; now gcd(a/g, m/g) = 1 so a/g has an inverse mod m/g. ∎

**Example 119.16.** *7x ≡ 15 (mod 50).* gcd(7, 50) = 1. Inverse of 7 mod 50: 7·43 = 301 = 6·50 + 1, so 43. x ≡ 15·43 = 645 ≡ **45** (mod 50). Check 7·45 = 315 = 6·50 + 15. ✔

**Example 119.17.** *14x ≡ 30 (mod 100).*

- g = 2 | 30
- Divide: 7x ≡ 15 (mod 50) ⇒ x ≡ 45 (mod 50)
- Solutions mod 100: **x ≡ 45 or 95**.

**Example 119.18.** *3x ≡ 4 (mod 12).* g = 3 ∤ 4. **No solution** (3x − 12k is always a multiple of 3).

**Example 119.19.** *6x ≡ 9 (mod 15).*

- g = 3 | 9: 2x ≡ 3 (mod 5), inverse of 2 is 3, x ≡ 9 ≡ 4 (mod 5)
- Solutions mod 15: **4, 9, 14**.

---

## 119.6 The Chinese Remainder Theorem

**Theorem 119.16 (CRT).** If m₁, m₂, …, mₖ are **pairwise coprime**, then for any a₁, …, aₖ the system
x ≡ a₁ (mod m₁), …, x ≡ aₖ (mod mₖ)
has a solution, and it is **unique modulo M = m₁m₂⋯mₖ**.

*Proof (construction).* Let Mᵢ = M/mᵢ. Then gcd(Mᵢ, mᵢ) = 1, so Mᵢ has an inverse yᵢ mod mᵢ (Theorem 119.14). Put
**x = Σ aᵢ Mᵢ yᵢ.**
Mod mⱼ every term with i ≠ j contains mⱼ in Mᵢ and vanishes; the j-th term is aⱼMⱼyⱼ ≡ aⱼ. So x is a solution. *Uniqueness:* if x, x′ are solutions, every mᵢ divides x − x′; since the mᵢ are pairwise coprime, their product M divides x − x′. ∎

![CRT grid for moduli 3 and 5](assets/ch119-crt-grid.svg)

**Example 119.20.** *x ≡ 2 (mod 3), x ≡ 3 (mod 5), x ≡ 2 (mod 7).*

- M = 105
- M₁ = 35 ≡ 2 (mod 3), inverse 2
- M₂ = 21 ≡ 1 (mod 5), inverse 1
- M₃ = 15 ≡ 1 (mod 7), inverse 1.

x = 2·35·2 + 3·21·1 + 2·15·1 = 140 + 63 + 30 = 233 ≡ 233 − 210 = **23** (mod 105).
Check: 23 = 3·7 + 2; 23 = 4·5 + 3; 23 = 3·7 + 2. ✔ (This is the classical puzzle of Sun Zi, ~4th century.)

**Example 119.21 (substitution method).** *x ≡ 2 (mod 5), x ≡ 3 (mod 7).* From the first, x = 2 + 5t. Then 2 + 5t ≡ 3 (mod 7) ⇒ 5t ≡ 1 ⇒ t ≡ 3 (5·3 = 15 ≡ 1). x = 2 + 15 = 17 (mod 35). Check 17 mod 5 = 2, 17 mod 7 = 3. ✔

**Example 119.22 (non-coprime moduli).** *x ≡ 1 (mod 4), x ≡ 5 (mod 6).*

- gcd(4, 6) = 2 and 5 ≡ 1 (mod 2), consistent
- x = 1 + 4t: 1 + 4t ≡ 5 (mod 6) ⇒ 4t ≡ 4 (mod 6) ⇒ 2t ≡ 2 (mod 3) ⇒ t ≡ 1 (mod 3), x ≡ 5 (mod 12)
- However: *x ≡ 1 (mod 4), x ≡ 2 (mod 6)* has no solution: the first says x is odd, the second says x is even.

**Example 119.23.** *x ≡ 1 (mod 3), x ≡ 2 (mod 4), x ≡ 3 (mod 5).*

- Smallest positive solution: **58** (mod 60)
- (Notice x + 2 ≡ 0 modulo 3, 4, 5, so x + 2 = 60k: x ≡ −2 ≡ 58.)

**Consequence.** φ(mn) = φ(m)φ(n) for coprime m, n: CRT gives a bijection ℤ_{mn} ↔ ℤₘ × ℤₙ that matches the units.

---

## 119.7 Fermat's Little Theorem and Euler's Theorem

**Theorem 119.17 (Fermat's Little Theorem).** If p is prime and p ∤ a then **a^{p−1} ≡ 1 (mod p)**. Equivalently, aᵖ ≡ a (mod p) for **every** integer a.

*Proof.* Consider the p − 1 numbers a, 2a, 3a, …, (p − 1)a. None is ≡ 0 (mod p). They are **distinct** mod p: if ia ≡ ja with 1 ≤ i < j ≤ p − 1 then p | (j − i)a, so p | (j − i) (Euclid's lemma), impossible as 0 < j − i < p. So they are a rearrangement of 1, 2, …, p − 1 mod p. Multiply: a^{p−1}(p − 1)! ≡ (p − 1)! (mod p). Since (p − 1)! is coprime to p, cancel it. ∎

![Powers of 3 mod 7](assets/ch119-power-cycle.svg)

**Example 119.24.** *3¹⁰⁰ mod 7.*

- 3⁶ ≡ 1, 100 = 6·16 + 4, so 3¹⁰⁰ ≡ 3⁴ = 81 ≡ **4**
- Also 2¹⁰⁰ mod 13: 2¹² ≡ 1, 100 = 12·8 + 4, so 2¹⁰⁰ ≡ 16 ≡ **3**.

**Example 119.25.** *Show that n⁷ − n is divisible by 42 for all integers n.*

- 42 = 2·3·7, pairwise coprime
- Mod 7: Fermat gives n⁷ ≡ n
- Mod 3: n³ ≡ n, so n⁷ = (n³)²·n ≡ n²·n = n³ ≡ n
- Mod 2: n² ≡ n, so n⁷ ≡ n
- Therefore: 2, 3, 7 each divide n⁷ − n, and so does their product 42. ∎

**Example 119.26 (Wilson's theorem, a companion).** (p − 1)! ≡ −1 (mod p) for prime p.

- Pair each residue 2, …, p − 2 with its inverse (distinct from itself since x² ≡ 1 ⇒ x ≡ ±1)
- The product of each pair is 1, leaving 1·(p − 1) ≡ −1
- Check p = 7: 720 = 7·102 + 6 ≡ −1
- ✔ (Not used for computing, but a primality criterion.)

### Euler's Theorem
**Theorem 119.18 (Euler).** If gcd(a, n) = 1 then **a^{φ(n)} ≡ 1 (mod n)**.
*Proof.* Same idea: let r₁, …, r_φ be the residues coprime to n. The numbers ar₁, …, ar_φ are again coprime to n and distinct mod n (cancel a, which is invertible), so they are a permutation of the rᵢ. Multiply: a^φ ∏rᵢ ≡ ∏rᵢ; cancel the invertible product. ∎
(Fermat is the case n = p, φ = p − 1.)

**Example 119.27.** *7²²² mod 10.*

- φ(10) = 4
- 222 = 4·55 + 2
- 7²²² ≡ 7² = 49 ≡ **9**
- *Last two digits of 7²²²:* φ(100) = 40
- 222 = 40·5 + 22
- 7²² mod 100 = ... 7⁴ ≡ 1 (mod 100), 22 = 4·5 + 2 so 7²² ≡ 7² = **49**
- ✔ (Agrees with Example 119.11.)

**Example 119.28 (reducing exponents).** *Solve 4¹⁰⁰⁰ mod 7.*

- φ(7) = 6, or the cycle 4³ = 64 ≡ 1
- 1000 = 3·333 + 1, so 4¹⁰⁰⁰ ≡ **4**.

**Caution.** Reduce the **exponent** mod φ(n) (and only when gcd(a, n) = 1), reduce the **base** mod n. Never reduce the exponent mod n.

**Fast modular exponentiation (square-and-multiply).** To compute aᵉ mod n, write e in binary and repeatedly square. Example: 3¹³ mod 7 = 3⁸·3⁴·3¹: 3² = 2, 3⁴ = 4, 3⁸ = 16 ≡ 2; product 2·4·3 = 24 ≡ 3. Checks with 3⁶ ≡ 1: 3¹³ = 3¹²·3 ≡ 3. ✔ This makes RSA computations feasible by hand or computer even with 600-digit numbers.

---

## 119.8 Public-Key Cryptography: RSA

**Idea.** Multiplying two large primes is easy; recovering them from the product n = pq is believed to be hard. RSA exploits this asymmetry: anyone can *encrypt* with a public key, but only the holder of the private key can *decrypt*.

![RSA flow](assets/ch119-rsa-flow.svg)

**Key generation.**
1. Choose distinct primes p, q. Let **n = pq**, **φ(n) = (p − 1)(q − 1)**.
2. Choose **e** with 1 < e < φ(n), gcd(e, φ(n)) = 1. (**Public key: (n, e).**)
3. Compute **d ≡ e⁻¹ (mod φ(n))**. (**Private key: d.**)

**Encrypt:** c = mᵉ mod n (0 ≤ m < n).  **Decrypt:** m = cᵈ mod n.

**Theorem 119.19 (RSA works).** If ed ≡ 1 (mod φ(n)), n = pq, then (mᵉ)ᵈ ≡ m (mod n) for all m.
*Proof.* ed = 1 + kφ(n) = 1 + k(p − 1)(q − 1). Modulo p: if p ∤ m, Fermat gives m^{p−1} ≡ 1, so m^{ed} = m·(m^{p−1})^{k(q−1)} ≡ m. If p | m both sides ≡ 0. So m^{ed} ≡ m (mod p), and similarly mod q. Since p, q are coprime, CRT gives m^{ed} ≡ m (mod pq). ∎

**Example 119.29 (tiny numbers).** p = 5, q = 11:

- n = 55, φ = 40
- Choose e = 3 (gcd(3, 40) = 1)
- Next: d = 3⁻¹ mod 40 = 27 since 3·27 = 81 = 2·40 + 1.

Encrypt m = 8: 8³ = 512 = 9·55 + 17 ⇒ **c = 17**.
Decrypt: 17²⁷ mod 55 = 8 (via square-and-multiply: 17² = 289 ≡ 14, 17⁴ ≡ 196 ≡ 31, 17⁸ ≡ 961 ≡ 26, 17¹⁶ ≡ 676 ≡ 16; 27 = 16 + 8 + 2 + 1; 16·26·14·17 mod 55: 16·26 = 416 ≡ 31; 31·14 = 434 ≡ 49; 49·17 = 833 = 15·55 + 8 ⇒ **8**). ✔

**Example 119.30 (the classic textbook example).** p = 61, q = 53, n = 3233, φ = 3120, e = 17, d = 2753 (17·2753 = 46801 = 15·3120 + 1). m = 65 encrypts to 65¹⁷ mod 3233 = **2790**, and 2790²⁷⁵³ mod 3233 = **65**.

**Example 119.31.** p = 7, q = 11, n = 77, φ = 60, e = 7 (gcd(7, 60) = 1).

- d = 7⁻¹ mod 60: 7·43 = 301 = 5·60 + 1 ⇒ d = 43
- Encrypt m = 5: 5⁷ = 78125 ≡ **47** (mod 77)
- Decrypt 47⁴³ ≡ **5**.

**Security notes.**
- Real RSA uses primes of ~1000 bits; factoring n is infeasible, so φ(n), and hence d, cannot be found.
- If n can be factored, the secret key follows from e by Euclid's algorithm: this is why tiny examples are not secure.
- Never use m = 0, 1, or small m without padding; real systems pad messages randomly.
- A **digital signature** reverses the roles: sign with d, verify with e.

---

## Common Mistakes
- Believing that ab ≡ ac (mod m) implies b ≡ c: you may cancel a only if gcd(a, m) = 1 (or divide the modulus too).
- Reducing the exponent mod n instead of mod φ(n).
- Using Fermat/Euler when gcd(a, n) ≠ 1.
- Forgetting that 1 is not prime and that 2 is the only even prime.
- Claiming x ≡ a (mod m) and x ≡ b (mod n) always has a solution (needs gcd(m, n) | a − b).
- Negative remainders: −100 mod 7 is 5, not −2 (though −2 ≡ 5 is an equivalent residue).
- Back-substitution slips: write each step as 'remainder = a − bq', then substitute carefully and check ax + by = g at the end.

---

## Practice Set

### Level A — Skills
1. Find gcd and lcm of 84 and 126, and of 924 and 630.
2. Use the Euclidean algorithm to find gcd(1071, 462) and gcd(391, 299). Write each as a linear combination of the two numbers.
3. Write 360 and 2310 as products of primes. Find their gcd and lcm and the number of divisors of 360.
4. Is 211 prime? Is 391 prime? Show the test.
5. Compute 2¹⁰⁰ mod 13 and 3²⁰²⁴ mod 7.
6. Find the remainder of 123456789 on division by 9 and by 11.
7. Solve 7x ≡ 3 (mod 11).
8. Solve 6x ≡ 9 (mod 15), listing all solutions mod 15.
9. Compute φ(100), φ(36), φ(55).
10. Find the inverse of 5 mod 24 and of 12 mod 35.
11. Solve x ≡ 2 (mod 5), x ≡ 3 (mod 7).
12. Prove: if a ≡ b (mod m) and c ≡ d (mod m) then a − c ≡ b − d (mod m).

### Level B — Applications
13. Find the last digit and last two digits of 7²²².
14. Prove gcd(n, n + 1) = 1 and gcd(2n + 1, n) = 1 for all integers n. Compute gcd(n + 5, n + 2) in terms of n.
15. Prove: if gcd(a, b) = 1 and a | bc then a | c.
16. Prove that √p is irrational for every prime p, using Euclid's lemma.
17. Show that n⁵ − n is divisible by 30 for every integer n.
18. Prove: 11 | n ⇔ 11 | (alternating sum of digits).
19. Solve x ≡ 1 (mod 3), x ≡ 2 (mod 4), x ≡ 3 (mod 5).
20. Explain why 3x ≡ 4 (mod 12) has no solution, and decide whether x ≡ 1 (mod 4), x ≡ 2 (mod 6) has a solution.
21. Three buses leave a depot together and then every 12, 18, and 30 minutes. After how many minutes do they next leave together? (Word problem.)
22. RSA with p = 7, q = 11, e = 7: find d; encrypt m = 5; verify by decrypting.
23. Show that 2¹¹ − 1 is composite although 11 is prime. Prove: if 2ⁿ − 1 is prime then n is prime.
24. Show that if a ≡ 1 (mod 4) and b ≡ 1 (mod 4) then ab ≡ 1 (mod 4). What is the product of two integers ≡ 3 (mod 4) modulo 4?

### Level C — Challenge / HOTS
25. Prove there are infinitely many primes of the form 4k + 3. (Hint: consider N = 4p₁⋯pₙ − 1.)
26. Prove Wilson's theorem for p = 11 by pairing inverses, and prove that for composite n > 4, (n − 1)! ≡ 0 (mod n).
27. Prove that aᵖ ≡ a (mod p) for all integers a, including multiples of p, and use it to show 561 | n⁵⁶¹ − n for all n (561 = 3·11·17).
28. Prove that in the Euclidean algorithm, r_{i+2} < r_i/2, and deduce the number of steps for numbers up to 10⁶ is at most 2·log₂(10⁶) ≈ 40.
29. Show gcd(2¹² − 1, 2¹⁸ − 1) = 2⁶ − 1, and prove the general statement gcd(2ᵃ − 1, 2ᵇ − 1) = 2^{gcd(a,b)} − 1.
30. Using only 4-rupee and 9-rupee coins, which amounts can be paid? Show that every amount ≥ 24 can, and 23 cannot. (Frobenius number ab − a − b.)
31. Let p and q be distinct primes and n = pq. Show that if you know n and φ(n), you can find p and q (solve a quadratic). What does this say about RSA?
32. Prove that RSA decryption also works for messages m with gcd(m, n) ≠ 1 (cases p | m, q | m), and that d may be replaced by any d′ ≡ d (mod φ(n)).

---

## Chapter Summary
- a = bq + r, 0 ≤ r < b (unique). gcd(a, b) = gcd(b, r) gives the Euclidean algorithm; **Bézout**: ax + by = gcd(a, b).
- gcd·lcm = product. **Euclid's lemma** (p | ab ⇒ p | a or p | b) ⇒ **FTA** (unique factorization) ⇒ irrationality of √n.
- Congruences add, subtract, multiply, and take powers. a is invertible mod m ⇔ gcd(a, m) = 1.
- ax ≡ b (mod m): solutions exist ⇔ g = gcd(a, m) divides b; then g solutions mod m.
- **CRT:** pairwise coprime moduli ⇒ unique solution mod the product.
- **Fermat:** a^{p−1} ≡ 1 (p ∤ a). **Euler:** a^{φ(n)} ≡ 1 when gcd(a, n) = 1.
- **RSA:** n = pq; e·d ≡ 1 (mod φ(n)); encrypt c = mᵉ, decrypt m = cᵈ (mod n).

---

## Answer Key

1. 84 = 2²·3·7, 126 = 2·3²·7: gcd = 42, lcm = 252. For 924, 630: gcd = 42, lcm = 13860.
2. 1071 = 2·462 + 147
   - 462 = 3·147 + 21
   - 147 = 7·21: gcd = **21** = −3·1071 + 7·462
   - 391 = 1·299 + 92
   - 299 = 3·92 + 23
   - 92 = 4·23: gcd = **23** = 299 − 3·92 = 299 − 3(391 − 299) = **−3·391 + 4·299** (check: −1173 + 1196 = 23).
3. 360 = 2³·3²·5; 2310 = 2·3·5·7·11; gcd = 30; lcm = 27720; divisors of 360: 4·3·2 = **24**.
4. 211: primes ≤ 14 (2, 3, 5, 7, 11, 13) do not divide it, so **prime**. 391 = 17·23, **composite** (√391 ≈ 19.8; 17 divides it).
5. 2¹⁰⁰ ≡ **3** (mod 13); 3²⁰²⁴: 3⁶ ≡ 1 (mod 7), 2024 = 6·337 + 2, so 3² = 9 ≡ **2**.
6. Digit sum 45, so remainder **0** (mod 9); alternating sum 5, so remainder **5** (mod 11).
7. 7⁻¹ mod 11 = 8 (56 = 5·11 + 1). x ≡ 3·8 = 24 ≡ **2**. Check 14 ≡ 3. ✔
8. g = 3 | 9: 2x ≡ 3 (mod 5), x ≡ 4 (mod 5): **x = 4, 9, 14** (mod 15).
9. φ(100) = 40, φ(36) = 12, φ(55) = 40.
10. 5·5 = 25 ≡ 1 so 5⁻¹ = **5** (mod 24); 12⁻¹ = **3** (mod 35).
11. x ≡ **17** (mod 35).
12. a − b = mk, c − d = ml ⇒ (a − c) − (b − d) = m(k − l).
13. Last digit **9**, last two digits **49**.
14. Any common divisor of n and n + 1 divides (n + 1) − n = 1
   - Any common divisor of 2n + 1 and n divides (2n + 1) − 2n = 1
   - gcd(n + 5, n + 2) = gcd(n + 2, 3) = **3 if 3 | n + 2 (n ≡ 1 mod 3), otherwise 1**.
15. Corollary 119.6: ax + by = 1 ⇒ c = acx + bcy; a divides acx and (bc)y.
16. If √p = a/b lowest terms: a² = pb², p | a² ⇒ p | a (Euclid) ⇒ a = pc ⇒ b² = pc² ⇒ p | b. Contradicts gcd(a, b) = 1.
17. n⁵ − n = n(n − 1)(n + 1)(n² + 1)
   - Divisible by 2 and 3 (consecutive integers n−1, n, n+1)
   - Mod 5: Fermat gives n⁵ ≡ n
   - Since 2, 3, 5 are pairwise coprime, 30 | n⁵ − n
   - (Check numerically: n = 2: 30 ✔.)
18. 10 ≡ −1 (mod 11) ⇒ 10ᵏ ≡ (−1)ᵏ ⇒ n ≡ d₀ − d₁ + d₂ − ⋯ (mod 11). So 11 | n ⇔ 11 | that sum.
19. **x ≡ 58 (mod 60).** (x + 2 ≡ 0 mod 3, 4, 5.)
20. gcd(3, 12) = 3 ∤ 4: no solution. x ≡ 1 (mod 4) forces x odd; x ≡ 2 (mod 6) forces x even: no solution.
21. lcm(12, 18, 30): 12 = 2²·3, 18 = 2·3², 30 = 2·3·5 ⇒ 2²·3²·5 = **180 minutes**.
22. φ = 60; d = **43**; c = 5⁷ mod 77 = **47**; 47⁴³ mod 77 = **5**. ✔
23. 2¹¹ − 1 = 2047 = 23·89 (composite). Proof: if n = ab with a, b > 1, then 2ᵃ − 1 divides 2ⁿ − 1 with 1 < 2ᵃ − 1 < 2ⁿ − 1.
24. (4k + 1)(4l + 1) = 4(4kl + k + l) + 1 ≡ 1. For a ≡ b ≡ 3: ab = (4k + 3)(4l + 3) = 4(…) + 9 ≡ 1 (mod 4).
25. Suppose p₁, …, pₙ are all primes ≡ 3 (mod 4) (3 is one). N = 4p₁⋯pₙ − 1 ≡ 3 (mod 4) is odd. If all its prime factors were ≡ 1 (mod 4), N would be ≡ 1 (Problem 24); so some prime factor q ≡ 3 (mod 4). q divides N, and if q = pᵢ then q | 4p₁⋯pₙ − N = 1, impossible. Contradiction.
26. 10! pairing: inverses mod 11: 2↔6, 3↔4, 5↔9, 7↔8
   - Pair the inverses: 2·3·…·9·10 ≡ 1 (product of pairs) · 10 ≡ −1, so 10! ≡ −1 (mod 11)
   - For composite n > 4: n = ab with 1 < a ≤ b < n
   - If a < b, both a and b are factors in (n − 1)!, so n | (n − 1)!
   - If a = b = p, n = p² with p ≥ 3, then p and 2p are both ≤ n − 1 (2p < p² for p ≥ 3), so p·2p = 2p² divides (n − 1)!, hence n | (n − 1)!.
27. If p | a both sides ≡ 0; otherwise Fermat
   - Claim: for 561, n⁵⁶¹ ≡ n mod 3, 11, 17 since 560 is divisible by 2, 10, 16 (p − 1 for p = 3, 11, 17): n⁵⁶¹ = n·(n^{p−1})^{560/(p−1)} ≡ n for p ∤ n (trivially true for p | n)
   - CRT (3, 11, 17 coprime) gives 561 | n⁵⁶¹ − n
   - (561 is the smallest Carmichael number.)
28. If r_{i+1} ≤ r_i/2 then r_{i+2} < r_{i+1} ≤ r_i/2
   - Otherwise r_{i+1} > r_i/2, so r_i = 1·r_{i+1} + r_{i+2} (quotient 1), and r_{i+2} = r_i − r_{i+1} < r_i/2
   - Therefore: every two steps halve the remainder: at most 2·log₂(10⁶) ≈ 2·19.9 ≈ 40 steps.
29. 4095 = 3²·5·7·13
   - 2¹⁸ − 1 = 262143 = 3³·7·19·73
   - gcd = 3²·7 = **63 = 2⁶ − 1**
   - General proof: apply the Euclidean algorithm: with a = bq + r, 2ᵃ − 1 = 2ʳ(2^{bq} − 1) + (2ʳ − 1), and 2ᵇ − 1 | 2^{bq} − 1, so gcd(2ᵃ − 1, 2ᵇ − 1) = gcd(2ᵇ − 1, 2ʳ − 1)
   - The exponents run through the Euclidean algorithm for (a, b).
30. gcd(4, 9) = 1
   - Payable amounts: 0, 4, 8, 9, 12, 13, 16, 17, 18, 20, 21, 22, 24, …
   - 23 is not payable: 23 − 9b for b = 0, 1, 2 gives 23, 14, 5, none a multiple of 4
   - For n ≥ 24: since 9 ≡ 1 (mod 4), 4a + 9b ≡ b (mod 4), so take b ∈ {0, 1, 2, 3} with b ≡ n (mod 4): if n ≡ 0, b = 0
   - n ≡ 1, b = 1 (n ≥ 9)
   - n ≡ 2, b = 2 (n ≥ 18)
   - n ≡ 3, b = 3 needs n ≥ 27, and n ≡ 3 (mod 4) with n ≥ 24 means n ≥ 27
   - ✔ In every case n − 9b ≥ 0 is a multiple of 4.
31. Let p and q be distinct primes and n = pq
   - Show that if you know n and φ(n), you can find p and q (solve a quadratic)
   - What does this say about RSA?
32. Prove that RSA decryption also works for messages m with gcd(m, n) ≠ 1 (cases p | m, q | m), and that d may be replaced by any d′ ≡ d (mod φ(n)).

---

## Chapter Summary
- a = bq + r, 0 ≤ r < b (unique). gcd(a, b) = gcd(b, r) gives the Euclidean algorithm; **Bézout**: ax + by = gcd(a, b).
- gcd·lcm = product. **Euclid's lemma** (p | ab ⇒ p | a or p | b) ⇒ **FTA** (unique factorization) ⇒ irrationality of √n.
- Congruences add, subtract, multiply, and take powers. a is invertible mod m ⇔ gcd(a, m) = 1.
- ax ≡ b (mod m): solutions exist ⇔ g = gcd(a, m) divides b; then g solutions mod m.
- **CRT:** pairwise coprime moduli ⇒ unique solution mod the product.
- **Fermat:** a^{p−1} ≡ 1 (p ∤ a). **Euler:** a^{φ(n)} ≡ 1 when gcd(a, n) = 1.
- **RSA:** n = pq; e·d ≡ 1 (mod φ(n)); encrypt c = mᵉ, decrypt m = cᵈ (mod n).

---

## Answer Key

1. 84 = 2²·3·7, 126 = 2·3²·7: gcd = 42, lcm = 252. For 924, 630: gcd = 42, lcm = 13860.
2. 1071 = 2·462 + 147
   - 462 = 3·147 + 21
   - 147 = 7·21: gcd = **21** = −3·1071 + 7·462
   - 391 = 1·299 + 92
   - 299 = 3·92 + 23
   - 92 = 4·23: gcd = **23** = 299 − 3·92 = 299 − 3(391 − 299) = **−3·391 + 4·299** (check: −1173 + 1196 = 23).
3. 360 = 2³·3²·5; 2310 = 2·3·5·7·11; gcd = 30; lcm = 27720; divisors of 360: 4·3·2 = **24**.
4. 211: primes ≤ 14 (2, 3, 5, 7, 11, 13) do not divide it, so **prime**. 391 = 17·23, **composite** (√391 ≈ 19.8; 17 divides it).
5. 2¹⁰⁰ ≡ **3** (mod 13); 3²⁰²⁴: 3⁶ ≡ 1 (mod 7), 2024 = 6·337 + 2, so 3² = 9 ≡ **2**.
6. Digit sum 45, so remainder **0** (mod 9); alternating sum 5, so remainder **5** (mod 11).
7. 7⁻¹ mod 11 = 8 (56 = 5·11 + 1). x ≡ 3·8 = 24 ≡ **2**. Check 14 ≡ 3. ✔
8. g = 3 | 9: 2x ≡ 3 (mod 5), x ≡ 4 (mod 5): **x = 4, 9, 14** (mod 15).
9. φ(100) = 40, φ(36) = 12, φ(55) = 40.
10. 5·5 = 25 ≡ 1 so 5⁻¹ = **5** (mod 24); 12⁻¹ = **3** (mod 35).
11. x ≡ **17** (mod 35).
12. a − b = mk, c − d = ml ⇒ (a − c) − (b − d) = m(k − l).
13. Last digit **9**, last two digits **49**.
14. Any common divisor of n and n + 1 divides (n + 1) − n = 1
   - Any common divisor of 2n + 1 and n divides (2n + 1) − 2n = 1
   - gcd(n + 5, n + 2) = gcd(n + 2, 3) = **3 if 3 | n + 2 (n ≡ 1 mod 3), otherwise 1**.
15. Corollary 119.6: ax + by = 1 ⇒ c = acx + bcy; a divides acx and (bc)y.
16. If √p = a/b lowest terms: a² = pb², p | a² ⇒ p | a (Euclid) ⇒ a = pc ⇒ b² = pc² ⇒ p | b. Contradicts gcd(a, b) = 1.
17. n⁵ − n = n(n − 1)(n + 1)(n² + 1)
   - Divisible by 2 and 3 (consecutive integers n−1, n, n+1)
   - Mod 5: Fermat gives n⁵ ≡ n
   - Since 2, 3, 5 are pairwise coprime, 30 | n⁵ − n
   - (Check numerically: n = 2: 30 ✔.)
18. 10 ≡ −1 (mod 11) ⇒ 10ᵏ ≡ (−1)ᵏ ⇒ n ≡ d₀ − d₁ + d₂ − ⋯ (mod 11). So 11 | n ⇔ 11 | that sum.
19. **x ≡ 58 (mod 60).** (x + 2 ≡ 0 mod 3, 4, 5.)
20. gcd(3, 12) = 3 ∤ 4: no solution. x ≡ 1 (mod 4) forces x odd; x ≡ 2 (mod 6) forces x even: no solution.
21. lcm(12, 18, 30): 12 = 2²·3, 18 = 2·3², 30 = 2·3·5 ⇒ 2²·3²·5 = **180 minutes**.
22. φ = 60; d = **43**; c = 5⁷ mod 77 = **47**; 47⁴³ mod 77 = **5**. ✔
23. 2¹¹ − 1 = 2047 = 23·89 (composite). Proof: if n = ab with a, b > 1, then 2ᵃ − 1 divides 2ⁿ − 1 with 1 < 2ᵃ − 1 < 2ⁿ − 1.
24. (4k + 1)(4l + 1) = 4(4kl + k + l) + 1 ≡ 1. For a ≡ b ≡ 3: ab = (4k + 3)(4l + 3) = 4(…) + 9 ≡ 1 (mod 4).
25. Suppose p₁, …, pₙ are all primes ≡ 3 (mod 4) (3 is one). N = 4p₁⋯pₙ − 1 ≡ 3 (mod 4) is odd. If all its prime factors were ≡ 1 (mod 4), N would be ≡ 1 (Problem 24); so some prime factor q ≡ 3 (mod 4). q divides N, and if q = pᵢ then q | 4p₁⋯pₙ − N = 1, impossible. Contradiction.
26. 10! pairing: inverses mod 11: 2↔6, 3↔4, 5↔9, 7↔8
   - Pair the inverses: 2·3·…·9·10 ≡ 1 (product of pairs) · 10 ≡ −1, so 10! ≡ −1 (mod 11)
   - For composite n > 4: n = ab with 1 < a ≤ b < n
   - If a < b, both a and b are factors in (n − 1)!, so n | (n − 1)!
   - If a = b = p, n = p² with p ≥ 3, then p and 2p are both ≤ n − 1 (2p < p² for p ≥ 3), so p·2p = 2p² divides (n − 1)!, hence n | (n − 1)!.
27. If p | a both sides ≡ 0; otherwise Fermat
   - Claim: for 561, n⁵⁶¹ ≡ n mod 3, 11, 17 since 560 is divisible by 2, 10, 16 (p − 1 for p = 3, 11, 17): n⁵⁶¹ = n·(n^{p−1})^{560/(p−1)} ≡ n for p ∤ n (trivially true for p | n)
   - CRT (3, 11, 17 coprime) gives 561 | n⁵⁶¹ − n
   - (561 is the smallest Carmichael number.)
28. If r_{i+1} ≤ r_i/2 then r_{i+2} < r_{i+1} ≤ r_i/2
   - Otherwise r_{i+1} > r_i/2, so r_i = 1·r_{i+1} + r_{i+2} (quotient 1), and r_{i+2} = r_i − r_{i+1} < r_i/2
   - Therefore: every two steps halve the remainder: at most 2·log₂(10⁶) ≈ 2·19.9 ≈ 40 steps.
29. 4095 = 3²·5·7·13
   - 2¹⁸ − 1 = 262143 = 3³·7·19·73
   - gcd = 3²·7 = **63 = 2⁶ − 1**
   - General proof: apply the Euclidean algorithm: with a = bq + r, 2ᵃ − 1 = 2ʳ(2^{bq} − 1) + (2ʳ − 1), and 2ᵇ − 1 | 2^{bq} − 1, so gcd(2ᵃ − 1, 2ᵇ − 1) = gcd(2ᵇ − 1, 2ʳ − 1)
   - The exponents run through the Euclidean algorithm for (a, b).
30. gcd(4, 9) = 1
   - Representable: 0, 4, 8, 9, 12, 13, 16, 17, 18, 20, 21, 22, 24, …
   - 23 = 4a + 9b has no solution (b = 0, 1, 2 give 23, 14, 5, none divisible by 4)
   - Every n ≥ 24: n mod 4 = 0: use 4's
   - Otherwise use b = 1, 2, 3 nines (n − 9, n − 18, n − 27 ≥ 0 and ≡ 0 mod 4, since 9 ≡ 1: b ≡ n mod 4)
   - n ≥ 24 ≥ 27 − 3... check n = 27 − ... : for n mod 4 = 3 need b = 3, n ≥ 27
   - n ≡ 3 (mod 4) and n ≥ 24 gives n ≥ 27
   - ✔ For n ≡ 2: b = 2, n ≥ 18 ✔
   - n ≡ 1: b = 1, n ≥ 9 ✔.
31. n − φ(n) + 1 = p + q (since φ = pq − p − q + 1), so p and q are roots of t² − (n − φ + 1)t + n = 0
   - Example n = 55, φ = 40: p + q = 16, pq = 55 ⇒ 5, 11
   - Therefore: **keeping φ(n) secret is equivalent to factoring n**.
32. If p | m (and p ∤ q): m^{ed} ≡ 0 ≡ m (mod p) and m^{ed} ≡ m (mod q) by Fermat (unless q | m too, then m ≡ 0 mod n)
   - Therefore: m^{ed} ≡ m (mod n) by CRT
   - If d′ = d + kφ(n) then c^{d′} = c^d·(c^φ)^k ≡ c^d when gcd(c, n) = 1
   - In any case Theorem 119.19's argument only used ed′ ≡ 1 (mod p − 1) and (mod q − 1).
