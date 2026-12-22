# Chapter 26 — Probability Models
*Grade 7*

## Learning Goals
By the end of this chapter you will be able to:
- Use chance words (impossible, unlikely, even chance, likely, certain) and match them to numbers.
- Work with a standard 52-card deck, and with draws with and without replacement.
- Describe the likelihood of an event with a number from 0 to 1.
- Find theoretical probabilities of simple events with equally likely outcomes and approximate probabilities from experimental data.
- Build and use probability models, including models whose outcomes are *not* equally likely.
- Find probabilities of compound events using organized lists, tables, and tree diagrams.
- Design and run a simulation to estimate the probability of a compound event.

## Vocabulary
**probability**, **event**, **outcome**, **sample space**, **theoretical probability**, **experimental probability**, **relative frequency**, **complement**, **probability model**, **uniform model**, **compound event**, **tree diagram**, **simulation**, **fair**, **random experiment**, **replacement**, **deck of cards**, **law of large numbers**.

---

## 26.1 The Probability Scale
The **probability** of an event is a number between **0 and 1** that says how likely it is.

![The probability scale](assets/ch026-scale.svg)

- **0** → impossible (rolling a 7 on one die).
- **½** → equally likely to happen or not (a fair coin lands heads).
- **1** → certain (the sun rises tomorrow; a die shows a number from 1 to 6).
- Probabilities can be written as fractions, decimals, or percents: ¼ = 0.25 = 25%.

A **sample space** is the set of all possible outcomes. An **event** is a collection of outcomes from the sample space.

**Example 26.1.** Describe each event's likelihood: (a) roll a number less than 7 on a die: certain (1).

- (b) roll a 6: unlikely (1/6 ≈ 0.17)
- (c) roll an even number: 3 of 6 outcomes, 1/2 (even chance)

---

## 26.2 Theoretical Probability
When all outcomes are **equally likely**,

**P(event) = (number of outcomes in the event) ÷ (total number of outcomes).**

**Example 26.2 — Bag of marbles.** A bag has 5 red, 3 blue and 2 green marbles (10 total).
- P(red) = 5/10 = **1/2**.
- P(blue or green) = 5/10 = **1/2**.
- P(yellow) = 0/10 = **0**.

**Complement rule.** The complement of an event is "the event does *not* happen." Since something must happen, **P(event) + P(complement) = 1**. If P(rain) = 0.35, then P(no rain) = 1 − 0.35 = **0.65**. In the bag: P(not green) = 1 − 2/10 = 4/5.

**Example 26.3.** One die.

- P(prime) = P(2, 3 or 5) = 3/6 = **1/2**
- P(multiple of 3) = P(3 or 6) = **1/3**

---

## 26.3 Experimental Probability
Sometimes we cannot count equally likely outcomes, so we *observe* what happens.

**Experimental probability** (relative frequency) = (number of times the event occurred) ÷ (number of trials).

**Example 26.4.** A coin is flipped 100 times and shows heads 48 times.

- Experimental P(H) = 48/100 = 0.48
- In 500 flips we predict about 0.48 × 500 = **240 heads**

The **Law of Large Numbers**: the more trials we run, the closer the experimental probability usually gets to the theoretical one. Short runs wander.

![120 die rolls](assets/ch026-experimental.svg)

**Example 26.5.** A die was rolled 120 times, with the frequencies above (21, 25, 24, 18, 16, 16 for the faces 1 through 6).

- Relative frequency of a 2: 25/120 ≈ 0.208; of a 5: 16/120 ≈ 0.133
- The theoretical value is 1/6 ≈ 0.167 for each face (expected 20 each)
- The data wobble above and below the expectation, but the sum 21 + 25 + 24 + 18 + 16 + 16 = 120 ✓
- Nothing suggests the die is unfair

**Not "due":** if a fair coin lands heads 5 times in a row, P(next flip is heads) is still **1/2**. The coin has no memory.

---

## 26.4 Probability Models
A **probability model** lists every outcome with its probability. The probabilities must be between 0 and 1 and **add to 1**.

**Uniform model (all equal).** A fair die: each face 1/6.

**Non-uniform model.** A spinner has unequal sectors.

![Spinner](assets/ch026-spinner.svg)

| Color | Blue | Green | Yellow | Red |
|---|---|---|---|---|
| Probability | 1/2 | 1/4 | 1/8 | 1/8 |

Check: 1/2 + 1/4 + 1/8 + 1/8 = 4/8 + 2/8 + 1/8 + 1/8 = 8/8 = 1 ✓.

**Example 26.6.** In 160 spins, expect blue 80 times, green 40, yellow 20, and red 20.

**Example 26.7 — A missing probability.** A model has P(A) = 0.40, P(B) = 0.25, P(C) = x, P(D) = 0.15.

- Since the total is 1: 0.40 + 0.25 + 0.15 + x = 1 → x = **0.20**
- A model with P(A) = 0.3, P(B) = 0.45, P(C) = 0.3 is **not valid** because the total is 1.05

**Example 26.8 — Using experimental data to build a model.** A basketball player makes 36 of 50 free throws.

- Model: P(make) ≈ 36/50 = 0.72, P(miss) ≈ 0.28
- Expect about 0.72 × 25 = **18 makes** in 25 shots

---

## 26.5 Compound Events: Lists, Tables, and Trees
A **compound event** has two or more stages (two coins, a coin and a die, two dice).

### Tree diagrams
Each branch is one stage; multiply along the branches.

![Tree diagram for two flips](assets/ch026-tree.svg)

Outcomes: HH, HT, TH, TT, each 1/2 × 1/2 = 1/4.
- P(HH) = **1/4**.
- P(exactly one head) = P(HT) + P(TH) = **1/2**.
- P(at least one head) = 1 − P(TT) = **3/4**.

### Tables
For two dice, a 6 × 6 table shows all 36 equally likely outcomes.

![Two dice sums](assets/ch026-dice-grid.svg)

- P(sum 7) = 6/36 = **1/6** (the most likely sum).
- P(sum 11 or 12) = 2/36 + 1/36 = 3/36 = **1/12**.
- P(doubles) = 6/36 = **1/6**.
- P(sum < 5) = (1 + 2 + 3)/36 = **1/6** (sums 2, 3, 4).
- P(sum ≥ 8) = (5 + 4 + 3 + 2 + 1)/36 = 15/36 = **5/12**.

### "Or" and overlap
Roll one die. What is P(even **or** greater than 4)? Even = {2, 4, 6}, greater than 4 = {5, 6}. The outcome 6 belongs to both, so count it once: {2, 4, 5, 6}, so **4/6 = 2/3**.

![Even or greater than 4](assets/ch026-compound.svg)

### The counting principle
If there are m outcomes for the first stage and n for the second, there are m × n outcomes altogether. A lunch with 3 sandwiches and 2 drinks has 3 × 2 = **6** combinations. A random choice gives each combination probability 1/6.

**Example 26.9 — Three children.** Assume each child is equally likely to be a boy or girl.

- The 8 outcomes: BBB, BBG, BGB, GBB, BGG, GBG, GGB, GGG
- P(exactly two girls) = **3/8**
- P(at least one girl) = 1 − 1/8 = **7/8**

---

## 26.6 Simulation
When a situation is hard to count or when we want to *test* it, we imitate it with a random device.

**Example 26.10 — Free-throw simulation.** A player makes 70% of free throws. Estimate P(makes both of 2 shots).
1. Use random two-digit numbers 00–99. Numbers 00–69 = make; 70–99 = miss.
2. Each pair of numbers is one trial (two shots).
3. Run, say, 100 trials and count how many give two makes.
4. Estimate = (number of trials with 2 makes) ÷ 100.

The exact answer (shots independent): 0.7 × 0.7 = **0.49**. A simulation should be near 0.49 but need not be exactly equal.

**Example 26.11 — Fair or not?** Two players roll two dice.

- A wins if the *sum* is even; B wins if it is odd
- Of 36 outcomes, 18 have an even sum and 18 odd, so the game is **fair**
- Product game (A wins when the *product* is even): a product is odd only if both numbers are odd, 3 × 3 = 9 outcomes, so P(even product) = 27/36 = **3/4**
- Not fair

---

## 26.7 Chance and Probability: Cards, Chance Words and Without Replacement
In everyday speech we say "likely," "unlikely," "even chance," "certain" or "impossible". Probability replaces these words with numbers: impossible = 0, unlikely close to 0, even chance = ½, likely close to 1, certain = 1.

A **random experiment** has outcomes we cannot predict one at a time (tossing a coin, rolling a die, drawing a card), but whose long-run pattern is regular.

### A standard deck of 52 cards
![A standard deck of 52 cards](assets/ch026-deck.svg)

**Example 26.12.** One card is drawn at random from a standard deck (52 equally likely outcomes).
- P(king of hearts) = **1/52**.
- P(heart) = 13/52 = **1/4**.
- P(king) = 4/52 = **1/13**.
- P(face card: J, Q, K) = 12/52 = **3/13**.
- P(red **or** king): 26 red + 2 black kings (the 2 red kings are already counted) = 28/52 = **7/13**.
- P(not an ace) = 1 − 4/52 = **12/13**.

### Law of large numbers, again
![Relative frequency settles near 0.5](assets/ch026-lln.svg)

In the first few flips the relative frequency of heads swings widely; after hundreds of flips it settles near 0.5. **Example 26.13.** A coin is tossed 1,000 times and shows 520 heads. Experimental P(H) = 520/1000 = **0.52**, close to the theoretical 0.5.

### Drawing without replacement
When an item is not put back, the second probability changes.

![Tree diagram without replacement](assets/ch026-tree-wo.svg)

**Example 26.14.** A bag has 3 red (R) and 2 blue (B) marbles. Two are drawn one after the other *without replacement*.
- P(R then R) = 3/5 × 2/4 = 6/20 = **3/10**.
- P(R then B) = 3/5 × 2/4 = 6/20; P(B then R) = 2/5 × 3/4 = 6/20; P(B then B) = 2/5 × 1/4 = 2/20.
- Check: 6 + 6 + 6 + 2 = 20, so the total is 20/20 = 1 ✓.
- P(different colors) = 12/20 = **3/5**; P(same color) = 8/20 = **2/5**.

*With* replacement the same bag would give P(R, R) = 3/5 × 3/5 = **9/25**, a different answer, because the bag is the same on both draws.

**Example 26.15 — Letters.** A letter is chosen at random from MATHEMATICS (11 letters).

- P(M) = 2/11
- P(T) = 2/11
- P(vowel) = P(A, E, A, I) = 4/11
- P(not a vowel) = 7/11

**Example 26.16 — Lottery.** 100 tickets are sold and 5 win a prize.

- Your single ticket wins with probability 5/100 = **1/20**
- With 4 tickets, 4 × 5/100 = **1/5** (all tickets differ, the events are mutually exclusive)

**Example 26.17 — Why independent trials have no memory.** After five heads, the sample space for the sixth toss is still {H, T}; P(H) = **1/2**. Past tosses change nothing.

---

## Common Mistakes
1. Giving a probability greater than 1 or less than 0.
2. Treating outcomes as equally likely when they are not (the *sum* of two dice is not uniform: 7 is far more likely than 2).
3. Counting an overlapping outcome twice in "or" problems.
4. Believing a streak makes the opposite outcome "due."
5. Forgetting that model probabilities must sum to 1.
6. Adding branch probabilities along one path (multiply along a path, add across paths).
7. Using the original total for the second draw when drawing *without replacement*.
8. Counting the two red kings twice in "red or king."
9. Mixing up experimental probability (what happened) with theoretical probability (what should happen).
10. Writing probability as "1 in 5" in a sum with others without converting to a fraction or decimal.

---

## Practice Sets

### Level A — Skills
1. A bag has 5 red, 3 blue and 2 green marbles. Find P(red), P(not green), P(yellow).
2. A die is rolled. Find P(prime), P(multiple of 3), P(number less than 1).
3. A model has probabilities 0.4, 0.25, x, 0.15. Find x.
4. Is P(A) = 0.3, P(B) = 0.45, P(C) = 0.3 a valid model? Explain.
5. A fair coin is flipped twice. Find P(HH), P(exactly one H), P(at least one H).
6. Two dice are rolled. Find P(sum 7), P(sum 11 or 12), P(doubles), P(sum < 5).
7. A coin lands heads 48 times in 100 flips. Give the experimental P(H) and predict heads in 500 flips.
8. If P(rain) = 0.35, find P(no rain).

### Level B — Applications
9. Use the spinner model (blue 1/2, green 1/4, yellow 1/8, red 1/8). In 160 spins, how many times do you expect each color?
10. Using the 120-roll data (21, 25, 24, 18, 16, 16), find the relative frequency of a 2 and a 5, and compare with 1/6.
11. A class of 30 has 18 girls. A name is picked at random. Find P(girl). Names are drawn 50 times with replacement; how many girls do you expect?
12. A lunch has 3 sandwiches and 2 drinks. How many combos? If chosen randomly, P(a particular combo)?
13. A family has three children. Find P(exactly two girls) using the list of outcomes.
14. A player makes 70% of free throws. Describe a simulation with random digits and give the exact probability of making both shots.
15. A game is won with a two-dice sum of 8 or more. Find the probability of winning.

### Level C — Challenge
16. Two dice are rolled. Find P(at least one 6).
17. A bag has 3 red and 2 blue marbles. Two are drawn **without replacement**. Find P(both red) by listing or by a tree.
18. A fair coin has landed heads 5 times in a row. What is P(next flip is heads)? Explain.
19. A fair coin is flipped 4 times. Find P(at least one head).
20. A and B play with two dice. A wins if the *product* is even, B if odd. Is the game fair? Justify.

### Additional Practice — Chance and Probability

**Level A — Skills**
21. Use the words impossible, unlikely, even chance, likely or certain: (a) the sun sets today (b) a fair coin shows tails (c) a die shows 8 (d) a die shows a number greater than 1.
22. A card is drawn from a standard 52-card deck. Find P(heart), P(king), P(face card).
23. Find P(king of hearts) and P(not an ace) for one card drawn from the deck.
24. A letter is chosen from MATHEMATICS. Find P(M), P(vowel), P(not a vowel).
25. A spinner has 8 equal sectors numbered 1–8. Find P(odd) and P(number greater than 5).
26. A coin is tossed 1,000 times and shows 520 heads. Find the experimental probability of heads.

**Level B — Applications**
27. For one card from the deck, find P(red or king).
28. A bag has 3 red and 2 blue marbles. Two are drawn without replacement. Find P(both red), P(different colors).
29. Repeat 28 *with* replacement for P(both red). Why is it different?
30. 100 lottery tickets are sold and 5 win. Find the probability that one ticket wins, and that one of 4 tickets you hold wins.
31. A card is drawn and not replaced; a second is drawn. Find P(both aces).
32. A coin is tossed three times. Find P(at least one tail) and P(exactly two heads).
33. A bag holds 4 red, 5 green, and 6 blue marbles. Find P(not green) and the number of green you expect in 90 draws with replacement.

**Level C — Challenge**
34. Explain why the probability of an event can never be −0.2 or 1.3.
35. A coin has shown heads 8 times in a row. A friend says tails is "due." Respond.
36. Two cards are drawn from a deck without replacement. Find P(both hearts).
37. A die is rolled twice. Find P(first roll is greater than second).

---

## Chapter Summary
- 0 ≤ P(event) ≤ 1; P(event) + P(not event) = 1.
- Theoretical P = favorable outcomes ÷ total (when equally likely); experimental P = relative frequency.
- A probability model assigns a probability to each outcome; they total 1.
- Compound events: lists, tables, and tree diagrams. Multiply along branches; add across paths.
- A simulation estimates probabilities by repeating a random experiment many times.
- A standard deck has 52 cards; without replacement the denominator shrinks on each draw (3/5 × 2/4).
- Chance words map to numbers: impossible 0, even chance ½, certain 1; independent trials have no memory.

---

## Answer Key
1. 1/2; 4/5; 0.
2. 1/2; 1/3; 0.
3. 0.40 + 0.25 + 0.15 + x = 1 → x = 0.20.
4. No. 0.3 + 0.45 + 0.3 = 1.05 ≠ 1.
5. 1/4; 1/2; 3/4.
6. 1/6; 3/36 = 1/12; 1/6; 6/36 = 1/6.
7. 0.48; about 240 heads.
8. 0.65.
9. Blue 80, green 40, yellow 20, red 20.
10. 25/120 ≈ 0.208; 16/120 ≈ 0.133; theoretical 1/6 ≈ 0.167. Differences are expected chance variation.
11. 18/30 = 3/5; 0.6 × 50 = 30 girls.
12. 3 × 2 = 6; 1/6.
13. 3/8.
14. Digits 00–69 = make, 70–99 = miss; run many pairs; exact probability is 0.7 × 0.7 = 0.49.
15. 15/36 = 5/12.
16. 1 − 25/36 = 11/36 (≈ 0.306).
17. Tree: 3/5 × 2/4 = 6/20 = 3/10. (List: 10 pairs, 3 both red.)
18. 1/2. Flips are independent; the coin has no memory.
19. 1 − (1/2)⁴ = 1 − 1/16 = 15/16.
20. Not fair: P(product odd) = 9/36 = 1/4, so A wins with probability 3/4.
21. (a) certain (b) even chance (c) impossible (d) likely (5/6).
22. 13/52 = 1/4; 4/52 = 1/13; 12/52 = 3/13.
23. 1/52; 1 − 4/52 = 12/13.
24. 2/11; 4/11; 7/11.
25. 4/8 = 1/2; 3/8 (6, 7, 8).
26. 520/1000 = 0.52.
27. (26 + 2)/52 = 28/52 = 7/13.
28. 3/5 × 2/4 = 3/10; 2 × (3/5 × 2/4) = 3/5.
29. 3/5 × 3/5 = 9/25. The marble goes back, so the second draw is again 3 red out of 5.
30. 5/100 = 1/20; 4 × 5/100 = 1/5.
31. 4/52 × 3/51 = 12/2652 = 1/221.
32. 1 − 1/8 = 7/8; exactly two heads: HHT, HTH, THH = 3/8.
33. 10/15 = 2/3; green expected 90 × 5/15 = 30.
34. A probability is a fraction of outcomes in the sample space, so it lies between 0 and 1.
35. Wrong: each toss is independent, so P(tails) = 1/2 again; the coin has no memory.
36. 13/52 × 12/51 = 156/2652 = 1/17.
37. 36 outcomes, 6 doubles; the remaining 30 split evenly, so 15/36 = 5/12.
