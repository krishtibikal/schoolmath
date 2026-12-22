# Chapter 67 — Geometric Probability and Modeling
*Grade 10 (Geometry)*

## Learning Goals
By the end of this chapter you will be able to:
- Describe events as subsets of a sample space and use unions, intersections and complements.
- Compute probabilities using length, area and angle (geometric probability).
- Use Venn diagrams and the addition rule P(A ∪ B) = P(A) + P(B) − P(A ∩ B).
- Compute conditional probabilities and decide whether events are independent.
- Count outcomes with permutations and combinations.
- Apply geometric models: density, design problems and Monte Carlo estimation.
- State the classical (theoretical) definition of probability and distinguish it from experimental (empirical) probability.
- Use complementary events, and solve problems with coins, dice, cards, spinners and bags of coloured balls.

## Vocabulary
**sample space**, **event**, **complement**, **union**, **intersection**, **geometric probability**, **conditional probability**, **independent events**, **permutation**, **combination**, **density**, **simulation**, **experiment / trial**, **elementary event**, **sure event**, **impossible event**, **equally likely outcomes**, **experimental (empirical) probability**, **theoretical (classical) probability**.

---

## 67.1 Probability Basics (S-CP.A.1)

The **sample space** S is the set of all outcomes. An **event** is a subset of S. When all outcomes are equally likely:

P(E) = (number of outcomes in E) ÷ (number of outcomes in S), so 0 ≤ P(E) ≤ 1.

The **complement** E′ (“not E”) has P(E′) = 1 − P(E). The event “A and B” is the **intersection** A ∩ B; “A or B” is the **union** A ∪ B.

**Example 67.1.** Roll two dice. S has 36 equally likely outcomes.

![Two dice](assets/ch067-dice.svg)

- P(sum = 7) = 6/36 = 1/6.
- P(even sum) = 18/36 = 1/2.
- P(sum ≥ 10) = (3 + 2 + 1)/36 = 1/6.
- P(doubles) = 6/36 = 1/6.

---

## 67.2 Geometric Probability (G-MG.A.1)

When outcomes are **infinitely many** (a point picked at random), we compare **measures**: length, area or angle.

P(event) = (measure of the favorable region) ÷ (measure of the whole region)

### By length
![Length](assets/ch067-length.svg)

**Example 67.2.** A number x is chosen at random in [0, 10].

- P(4 ≤ x ≤ 7) = 3/10 = 0.3.
- Single points have length 0, so P(x = 5) = 0.

### By area
![Dartboard](assets/ch067-dartboard.svg)

**Example 67.3.** A dartboard has concentric circles of radii 2, 4 and 6; a dart lands at random on the board. The total area is 36π.
- Bullseye (r = 2): 4π/36π = **1/9**.
- Middle ring (2 to 4): (16π − 4π)/36π = 12/36 = **1/3**.
- Outer ring (4 to 6): (36π − 16π)/36π = 20/36 = **5/9**.
The probabilities sum to 1 ✓.

### By angle
![Spinner](assets/ch067-spinner.svg)

**Example 67.4.** A spinner has sectors A (120°), B (90°), C (120°), D (30°).

- Probability is the fraction of 360°: P(A) = 1/3, P(B) = 1/4, P(C) = 1/3, P(D) = 1/12.
- Sum: 4/12 + 3/12 + 4/12 + 1/12 = 1 ✓.

### Shapes inside shapes
![Circle in square](assets/ch067-circle-in-square.svg)

**Example 67.5.** A point is picked at random in a square of side 2. It lies inside the inscribed circle (r = 1) with probability π·1²/2² = π/4 ≈ 0.785.

**Example 67.6 (coin on tiles).** A coin of radius 1 is tossed onto a floor of square tiles with side 6.

- The coin lies entirely inside one tile when its center is at least 1 from every edge, i.e. in a 4 × 4 square.
- P = 16/36 = **4/9**.

---

## 67.3 Venn Diagrams and the Addition Rule (S-CP.A.1, S-CP.B.7)

![Venn diagram](assets/ch067-venn.svg)

**Addition rule:** P(A ∪ B) = P(A) + P(B) − P(A ∩ B). We subtract the overlap because it was counted twice. If A and B cannot happen together (mutually exclusive), P(A ∩ B) = 0.

**Example 67.7.** In a class of 30, 18 take Art (A), 12 take Band (B), and 7 take both.
- Art only: 18 − 7 = 11; Band only: 12 − 7 = 5; neither: 30 − (11 + 7 + 5) = 7.
- P(A) = 18/30, P(B) = 12/30, P(A ∩ B) = 7/30.
- P(A ∪ B) = 18/30 + 12/30 − 7/30 = **23/30**, and P(neither) = 7/30 ✓.

---

## 67.4 Conditional Probability and Independence (S-CP.A.2–A.5, S-CP.B.6)

The **conditional probability** of B given A is
P(B | A) = P(A ∩ B) ÷ P(A).
It restricts the sample space to the outcomes in A.

Events A and B are **independent** if P(A ∩ B) = P(A) · P(B), equivalently P(B | A) = P(B). Knowing A happened does not change the chance of B.

![Tree diagram](assets/ch067-tree.svg)

**Example 67.8 (without replacement).** A bag has 3 red and 2 blue marbles; two are drawn without replacement. Multiply along branches:
- RR: 3/5 · 2/4 = 3/10; RB: 3/5 · 2/4 = 3/10; BR: 2/5 · 3/4 = 3/10; BB: 2/5 · 1/4 = 1/10.
- Sum = 1 ✓. These draws are **not** independent: the second draw depends on the first.

**Example 67.9.** Of 100 students, 50 play a sport, 30 play music, and 18 do both.
P(Music | Sport) = 18/50 = 0.36, while P(Music) = 0.30. Since 0.36 ≠ 0.30, the events are **not independent**. (Equivalently 0.5 × 0.3 = 0.15 ≠ 0.18.)

**General multiplication rule:** P(A ∩ B) = P(A) · P(B | A).

---

## 67.5 Counting (S-CP.B.9)

- **Permutations** (order matters): P(n, r) = n!/(n − r)!
- **Combinations** (order does not matter): C(n, r) = n!/(r!(n − r)!)

**Example 67.10.** From 8 students, choose 3 for a committee: C(8, 3) = 8·7·6/(3·2·1) = **56**. Choose a president, secretary and treasurer: P(8, 3) = 8·7·6 = **336** (= 6 · 56, because each committee can be arranged in 3! = 6 orders).

---

## 67.6 Geometric Modeling (G-MG.A.1–A.3)

Modeling with geometry means choosing shapes to represent a real object and computing with them.

- **Density** (G-MG.A.2): mass = density × volume. A copper cylinder with r = 2 cm and h = 10 cm has V = πr²h = 40π cm³; with density 8.96 g/cm³, mass ≈ 40π · 8.96 ≈ 1126 g.
- **Design under constraints** (G-MG.A.3): for a closed cylinder with fixed volume V, surface area is smallest when h = 2r, giving r = (V/2π)^(1/3).
- **Monte Carlo simulation:** to estimate a region's area, throw many random points into a box that contains it. area ≈ (fraction inside) × (box area). For the quarter-circle in the unit square, the fraction inside ≈ π/4, so **π ≈ 4 × fraction**.

**Example 67.11.** Of 1000 random points in a unit square, 785 fall inside the quarter circle x² + y² ≤ 1. Estimate π ≈ 4(0.785) = 3.14.

---

## 67.7 Classical Probability: Coins, Dice and Cards

**Terms.** An **experiment** (trial) is an action with an uncertain outcome. A single possible result is an **outcome**; an **event** is a set of outcomes. An event with one outcome is an **elementary event**. A **sure (certain) event** is the whole sample space (P = 1); an **impossible event** is empty (P = 0).

**Classical (theoretical) definition.** If all n outcomes of an experiment are equally likely and m of them favour the event E,

P(E) = m / n = (number of favourable outcomes) ÷ (number of all possible outcomes).

Consequences: 0 ≤ P(E) ≤ 1; the probabilities of all the elementary events add to 1.

**Complementary events.** The event "not E", written E′ or Ē, has P(E′) = 1 − P(E), so **P(E) + P(not E) = 1**. This is a big shortcut for "at least one" questions: P(at least one) = 1 − P(none).

**Experimental (empirical) probability.** P(E) = (number of trials in which E occurred) ÷ (total trials). If a coin is tossed 500 times and lands heads 285 times, the experimental probability of heads is 285/500 = 0.57. The more trials we perform, the closer the empirical probability gets to the theoretical value (here 0.5). This is the **law of large numbers**.

### Coins

![Tree diagram for three coin tosses](assets/ch067-coin-tree.svg)

**Example 67.12.** Three coins are tossed. The sample space has 2³ = 8 outcomes: HHH, HHT, HTH, HTT, THH, THT, TTH, TTT.
- Exactly two heads: HHT, HTH, THH ⇒ **3/8**.
- At least one head = 1 − P(TTT) = 1 − 1/8 = **7/8**.
- All the same: HHH, TTT ⇒ 2/8 = **1/4**.
- At least two heads: 3 + 1 = 4 ⇒ **1/2**.

### Dice

![Sums of two dice](assets/ch067-dice-sums.svg)

**Example 67.13.** Two dice are thrown (36 equally likely outcomes). Sums 2, 3, …, 12 occur in 1, 2, 3, 4, 5, 6, 5, 4, 3, 2, 1 ways. **The sums are not equally likely**, which is why 7 is the most common.
- P(sum = 2) = **1/36**; P(sum = 12) = **1/36**.
- P(sum is prime) = sums 2, 3, 5, 7, 11 ⇒ (1 + 2 + 4 + 6 + 2)/36 = 15/36 = **5/12**.
- P(product = 6) = (1,6), (2,3), (3,2), (6,1) ⇒ 4/36 = **1/9**.
- P(at least one 6) = 1 − P(no 6) = 1 − 25/36 = **11/36**.
- P(difference = 2) = 8/36 = **2/9**.

### Cards

![A deck of 52 playing cards](assets/ch067-cards.svg)

A standard deck has 52 cards in 4 suits (♠ ♣ black, ♥ ♦ red), 13 ranks per suit (A, 2–10, J, Q, K). The **face cards** are J, Q, K (12 in all); there are 4 aces, 4 kings, 26 red and 26 black cards.

**Example 67.14.** One card is drawn at random.
- P(king) = 4/52 = **1/13**; P(red face card) = 6/52 = **3/26**; P(black queen) = 2/52 = **1/26**.
- P(a heart or a king): 13 hearts + 4 kings − 1 (the king of hearts is in both) = 16 ⇒ 16/52 = **4/13**. So P(neither a heart nor a king) = 1 − 4/13 = **9/13**.
- P(not a face card) = 1 − 12/52 = 40/52 = **10/13**.

### Bags, spinners and number draws

**Example 67.15.** A bag contains 5 red, 8 white and 4 green balls (17 in all).

- P(red) = 5/17.
- P(not red) = 1 − 5/17 = **12/17**.
- P(white or green) = 12/17 as well (they are the same event).
- P(yellow) = **0**.

**Example 67.16 (finding an unknown).** A jar has 12 balls, of which x are red. If 6 more red balls are put in, the probability of drawing red becomes double what it was. Find x.
Before: x/12. After: (x + 6)/18 = 2 · x/12 ⇒ 12(x + 6) = 36x ⇒ x + 6 = 3x ⇒ **x = 3**. (Check: 3/12 = 1/4 and 9/18 = 1/2 = 2 · 1/4.)

**Example 67.17 (spinner).** A spinner is marked 1 to 8.

- P(prime) = {2, 3, 5, 7} ⇒ 4/8 = **1/2**.
- P(multiple of 3) = {3, 6} ⇒ **1/4**.

**Example 67.18 (two-digit numbers).** There are 90 two-digit numbers (10–99).

- Multiples of 7: 14, 21, …, 98 give 13 ⇒ **13/90**.
- Perfect squares: 16, 25, 36, 49, 64, 81 give 6 ⇒ **1/15**.
- Multiples of 5: 18 ⇒ **1/5**.

**Example 67.19 (quality control).** Of 144 ball pens, 20 are defective. A pen is chosen at random.

- Probability of a good pen: P(good) = (144 − 20)/144 = 124/144 = **31/36**.

**Example 67.20 (letters).** A letter is chosen at random from the word MATHEMATICS (11 letters). P(M) = 2/11, P(vowel) = {A, E, A, I} = **4/11**, P(T) = 2/11.

**Example 67.21 (leap year).** What is the probability that a leap year has 53 Sundays?
A leap year has 366 = 52 weeks + 2 extra days. The two extra days are consecutive: (Mon, Tue), (Tue, Wed), (Wed, Thu), (Thu, Fri), (Fri, Sat), (Sat, Sun), (Sun, Mon). Two of these 7 pairs contain a Sunday, so P = **2/7**. (For a non-leap year there is 1 extra day: P = 1/7.)

**Example 67.22 (a common trap).** "Two dice are thrown, and the sum is one of 11 values 2…12, so each has probability 1/11." This is **wrong**: the 11 sums are not equally likely (see Example 67.13). The right sample space is the 36 ordered pairs.

---

## Common Mistakes
- **Assuming outcomes are equally likely when they are not** (sum of two dice, number of heads in 3 tosses).
- **Listing coin or dice outcomes without order**: HT and TH are different outcomes for two coins.
- **Counting a card twice** in "or" problems (the king of hearts).
- **Writing a probability as a number outside [0, 1]** or as a negative number: this signals an error.
- **Confusing experimental with theoretical probability**: 285 heads in 500 tosses does not make P(heads) = 0.57 for a fair coin.
- Forgetting to **subtract P(A ∩ B)** in the addition rule.
- Treating events as independent when drawing **without replacement**.
- Confusing P(A | B) with P(B | A); they have different denominators.
- Using a radius instead of area (or a length instead of an area) in geometric probability.
- Mixing up **permutations and combinations**; ask whether order matters.
- Forgetting the coin's radius: the center must stay *r* away from edges.

---

## Practice Sets

### Level A — Skills
1. A bag has 20 tickets numbered 1–20. Find P(multiple of 4).
2. A fair coin is tossed 3 times. Find P(exactly two heads).
3. A point is chosen at random in a 10 × 10 square. Find P(it lies in the 4 × 4 square in one corner).
4. Two dice are rolled. Find P(sum = 9) and P(sum ≤ 4).
5. P(A) = 0.5, P(B) = 0.4, P(A ∩ B) = 0.2. Find P(A ∪ B).
6. P(A) = 0.5 and P(B) = 0.4, and A and B are independent. Find P(A ∪ B).
7. Evaluate C(10, 2) and P(6, 2).
8. For the data in problem 5, find P(B | A) and decide if A and B are independent.

### Level B — Applications
9. A bus arrives every 12 minutes. If you arrive at a random time, what is the probability you wait less than 3 minutes?
10. A dartboard has a bullseye of radius 2 and total radius 10. Find P(bullseye), and P(landing in the ring from radius 6 to 10).
11. A coin of radius 1.5 is tossed onto square tiles of side 10. Find P(the coin lies entirely inside one tile).
12. Of 200 people, 90 own a dog, 70 own a cat and 30 own both. Find the number owning neither, P(cat | dog) and P(dog | cat).
13. A bag has 4 red and 6 blue marbles; two are drawn without replacement. Find P(both blue) and P(different colors).
14. A club has 4 boys and 6 girls. Three are chosen. How many selections are possible? Find P(all girls) and P(at least one boy).
15. A Monte Carlo experiment puts 1000 random points in a unit square, and 783 land inside the quarter circle. Estimate π.
16. A circle of radius 2 is inscribed in a right triangle with legs 6 and 8 (hypotenuse 10). A point is chosen at random in the triangle. Find P(inside the circle).

### Level C — Challenge
17. Two friends each arrive at a random time in one hour and wait 15 minutes for the other. Find the probability they meet.
18. A point is chosen at random in a circle of radius 1. Find P(closer to the center than ½) and P(within 0.1 of the edge).
19. A cylindrical can must hold 500 cm³. Find the radius and height that minimize surface area, and that surface area. (Use h = 2r.)
20. A cylinder of PLA plastic (density 1.25 g/cm³) has r = 2 cm and h = 5 cm. Find its mass.

### Level A+ — Extension
21. A coin is tossed once. Find P(head). If two coins are tossed, find P(at least one tail).
22. A die is thrown once. Find P(a prime), P(a factor of 6), P(a number greater than 4).
23. A card is drawn from a well-shuffled deck. Find P(ace of spades), P(a jack), P(not a face card).
24. A bag has 3 red, 5 blue and 2 green balls. Find P(red), P(not green) and P(yellow).
25. If P(E) = 0.35, find P(not E).
26. Two coins are tossed. Find P(both show the same face).
27. A two-digit number is chosen at random. Find P(multiple of 5) and P(perfect square).
28. Two dice are thrown. Find P(sum = 8), P(sum ≤ 4) and P(product = 12).
29. A box has 90 discs numbered 1 to 90. One is drawn. Find P(two-digit number), P(perfect square) and P(multiple of 9).
30. A letter is chosen from the word PROBABILITY. Find P(B) and P(vowel).

### Level B+ — Applications
31. A jar has 12 balls, x of them blue. After adding 6 more blue balls the probability of drawing blue is double the earlier value. Find x.
32. Three coins are tossed. Find P(at least two heads) and P(exactly the order H, H, T).
33. Two dice are thrown. Find P(sum is a multiple of 3) and P(difference of the numbers is 2).
34. One card is drawn from a deck. Find P(red face card or an ace).
35. Find the probability that a non-leap year has 53 Sundays, and that a leap year has 53 Sundays.
36. A coin was tossed 500 times, giving 285 heads. Find the experimental probability of heads and of tails. How does it compare with the theoretical value?
37. A die is thrown twice. Find P(the two numbers are different).
38. A point is chosen at random inside a square of side 20 cm. Find P(it is within 5 cm of the centre).
39. A lottery has 100 tickets, of which 5 win. If you hold one ticket, find P(win) and P(not win).
40. 144 ball pens contain 20 defective ones. Find the probability that a randomly chosen pen is good.

### Level C+ — HOTS
41. Explain what is wrong with the claim "two dice give 11 possible sums, so P(sum = 7) = 1/11".
42. A card is drawn from a deck. Find P(neither a king nor a red card).
43. A die is thrown twice. Find P(the product is even).
44. Using the classical definition, prove that P(E) + P(E′) = 1 and that 0 ≤ P(E) ≤ 1.
45. Three people are each born on one of the 7 weekdays (equally likely). Find P(all three born on different weekdays).
46. Which sums of two dice have probability 1/9?
47. Ten cards are numbered 1–10. Two are drawn one after another without replacement. Find P(both even).

---

## Chapter Summary
- Classical probability: P(E) = favourable ÷ total for equally likely outcomes; P(E) + P(not E) = 1; sure event 1, impossible event 0; empirical probability approaches the theoretical value as trials increase.
- P(E) = favorable/total; P(E′) = 1 − P(E).
- Geometric probability = favorable measure ÷ total measure (length, area or angle).
- P(A ∪ B) = P(A) + P(B) − P(A ∩ B).
- P(B | A) = P(A ∩ B)/P(A); A, B independent if P(A ∩ B) = P(A)P(B).
- P(n, r) = n!/(n − r)!; C(n, r) = n!/(r!(n − r)!).
- Models use density (mass = density × volume), optimize under constraints, and can be tested by simulation.

---

## Answer Key
1. 5/20 = 1/4 (4, 8, 12, 16, 20).
2. 3/8 (HHT, HTH, THH among 8).
3. 16/100 = 0.16.
4. P(9) = 4/36 = 1/9; P(≤ 4) = 6/36 = 1/6.
5. 0.5 + 0.4 − 0.2 = 0.7.
6. P(A ∩ B) = 0.2, so 0.7.
7. C(10, 2) = 45; P(6, 2) = 30.
8. P(B | A) = 0.2/0.5 = 0.4 = P(B), so they are independent.
9. 3/12 = 1/4.
10. Bullseye: 4π/100π = 0.04. Ring: (100π − 36π)/100π = 0.64.
11. The center must lie in a square of side 10 − 3 = 7: 49/100.
12. Owners: 90 + 70 − 30 = 130, so neither = 70. P(cat | dog) = 30/90 = 1/3; P(dog | cat) = 30/70 = 3/7.
13. Both blue: 6/10 · 5/9 = 1/3. Different: 2 · (4/10 · 6/9) = 8/15.
14. C(10, 3) = 120. All girls: C(6, 3)/120 = 20/120 = 1/6. At least one boy: 5/6.
15. π ≈ 4(0.783) = 3.132.
16. Triangle area = ½ · 6 · 8 = 24; circle area = 4π. P = 4π/24 = π/6 ≈ 0.524.
17. Meeting means |x − y| ≤ 15 in a 60 × 60 square. Non-meeting area: 2 · ½ · 45² = 2025; P(meet) = 1 − 2025/3600 = 1575/3600 = 7/16.
18. Inner circle: (π/4)/π = 1/4. Edge ring: 1 − 0.9² = 0.19.
19. πr²(2r) = 500, so r³ = 250/π, r ≈ 4.30 cm, h ≈ 8.60 cm. Surface area = 2πr² + 2πr(2r) = 6πr² ≈ 348.7 cm².
20. V = π · 4 · 5 = 20π ≈ 62.83 cm³; mass = 1.25 · 20π = 25π ≈ 78.54 g.
21. P(H) = 1/2; for two coins P(at least one T) = 1 − P(HH) = 3/4.
22. Prime {2, 3, 5} ⇒ 1/2; factors of 6 {1, 2, 3, 6} ⇒ 2/3; greater than 4 {5, 6} ⇒ 1/3.
23. 1/52; 4/52 = 1/13; 40/52 = 10/13.
24. 10 balls: P(red) = 3/10; P(not green) = 8/10 = 4/5; P(yellow) = 0.
25. 1 − 0.35 = 0.65.
26. {HH, TT} out of 4 ⇒ 1/2.
27. 18/90 = 1/5; 6/90 = 1/15.
28. 5/36; 6/36 = 1/6 (sums 2, 3, 4 occur 1 + 2 + 3 ways); product 12: (2,6), (3,4), (4,3), (6,2) ⇒ 4/36 = 1/9.
29. Two-digit numbers 10–90 are 81 ⇒ 9/10; squares 1, 4, …, 81 are 9 ⇒ 1/10; multiples of 9 are 10 ⇒ 1/9.
30. 11 letters: P(B) = 2/11; vowels O, A, I, I ⇒ 4/11.
31. x/12 and (x + 6)/18 = 2x/12 ⇒ x = 3.
32. At least two heads: HHH, HHT, HTH, THH ⇒ 4/8 = 1/2; the single ordered outcome HHT ⇒ 1/8.
33. Sums 3, 6, 9, 12 occur 2 + 5 + 4 + 1 = 12 ways ⇒ 1/3; differences ±2: 8 ordered pairs ⇒ 8/36 = 2/9.
34. 6 red face cards + 4 aces (no overlap) = 10 ⇒ 10/52 = 5/26.
35. 52 weeks + 1 day ⇒ 1/7; leap year ⇒ 2/7 (Example 67.21).
36. P(H) = 285/500 = 0.57; P(T) = 215/500 = 0.43. The theoretical value is 0.5; the difference shrinks as trials increase.
37. 1 − P(same) = 1 − 6/36 = 5/6.
38. Area of the circle of radius 5 = 25π; square 400; P = 25π/400 = π/16 ≈ 0.196.
39. 5/100 = 1/20; 95/100 = 19/20.
40. 124/144 = 31/36.
41. The 11 sums are not equally likely: they occur in 1, 2, 3, 4, 5, 6, 5, 4, 3, 2, 1 of the 36 pairs; P(7) = 6/36 = 1/6.
42. Kings or red cards: 26 + 2 (black kings) = 28; neither = 24/52 = 6/13.
43. P(both odd) = 9/36 = 1/4, so P(product even) = 3/4.
44. Let m of n equally likely outcomes favour E; then n − m favour E′. P(E) + P(E′) = m/n + (n − m)/n = 1. Since 0 ≤ m ≤ n, 0 ≤ m/n ≤ 1.
45. (7 · 6 · 5)/7³ = 210/343 = 30/49.
46. Sums with 4 ways (4/36 = 1/9): 5 and 9.
47. (5/10)(4/9) = 20/90 = 2/9.
