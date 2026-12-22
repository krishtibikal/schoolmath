# Chapter 106 — Probability and Distributions
*Grade 12 (Advanced)*

## Learning Goals
By the end of this chapter you will be able to:
- Describe events as subsets of a sample space and use unions, intersections and complements.
- Use the Addition Rule and the Multiplication Rule for probabilities.
- Compute conditional probabilities from formulas, tree diagrams and two-way tables.
- Decide whether two events are independent.
- Apply Bayes' Theorem to reverse a conditional probability.
- Define a random variable and build its probability distribution.
- Compute and interpret an expected value, variance and standard deviation.
- Recognize and use the binomial distribution, and use the normal curve as a model.
- Use the axiomatic (Kolmogorov) definition of probability and derive the standard rules from it.
- State and apply the multiplication theorem, the total probability theorem, and Bayes' theorem with a partition of the sample space.
- Distinguish pairwise independence from mutual independence of three events.
- Recognize Bernoulli trials and build the binomial distribution from them.

## Vocabulary
**sample space**, **event**, **complement**, **union**, **intersection**, **mutually exclusive**, **conditional probability**, **independent events**, **Bayes' Theorem**, **random variable**, **probability distribution**, **expected value**, **variance**, **standard deviation**, **binomial experiment**, **normal distribution**, **axioms of probability**, **elementary event**, **partition of the sample space**, **prior and posterior probability**, **Bernoulli trial**, **pairwise independent**, **mutually independent**.

---

## 106.1 Events and the Rules of Probability
The **sample space** S is the set of all outcomes. An **event** is a subset of S. If all outcomes are equally likely,
P(A) = (number of outcomes in A) ÷ (number of outcomes in S).

- **Complement:** Aᶜ means "not A", and P(Aᶜ) = 1 − P(A).
- **Union** A ∪ B means "A or B (or both)". **Intersection** A ∩ B means "A and B".
- **Addition Rule:** P(A ∪ B) = P(A) + P(B) − P(A ∩ B).

**Why it works:** adding P(A) and P(B) counts the overlap A ∩ B twice, so subtract it once. If A and B are **mutually exclusive** (cannot both happen), the overlap is empty and P(A ∪ B) = P(A) + P(B).

![Venn diagram](assets/ch106-venn.svg)

**Example 106.1.** A fair die is rolled. Let A = "even" = {2, 4, 6} and B = "greater than 3" = {4, 5, 6}.

- Intersect: A ∩ B = {4, 6}
- Add and subtract: P(A ∪ B) = 3/6 + 3/6 − 2/6 = 4/6 = **2/3**
- Check by listing: A ∪ B = {2, 4, 5, 6}, which has 4 outcomes ✓

**Example 106.2 (complement shortcut).** Roll two dice. Find P(at least one 6).

- Use the complement: P(at least one 6) = 1 − P(no 6)
- Square 5/6: 1 − (5/6)² = 1 − 25/36
- **= 11/36**

### Sample Spaces and Events
A **random experiment** has outcomes that cannot be predicted in advance but whose set of possible outcomes is known. Its sample space lists them: tossing 3 coins gives S = {HHH, HHT, HTH, HTT, THH, THT, TTH, TTT}, with n(S) = 8. Each outcome is an **elementary event**. An event is **sure** if it equals S and **impossible** if it is ∅. Events E and F are **exhaustive** if E ∪ F = S.

![Sample space of two dice](assets/ch106-sample-space.svg)

**Example 106.2b.** Three coins, two dice, and a conditional probability.

- Three coins, "exactly two heads" = {HHT, HTH, THH}, so P = **3/8**
- Two dice: P(sum = 7) = 6/36 = **1/6**
- Two dice: P(doubles) = **1/6**
- Given at least one 6 (11 outcomes), P(sum = 8) = **2/11**, because only (2,6) and (6,2) qualify

### The Axiomatic Approach
Probability is a function P on events satisfying
1. 0 ≤ P(E) ≤ 1,
2. P(S) = 1,
3. if E and F are mutually exclusive then P(E ∪ F) = P(E) + P(F) (and likewise for any countable family of pairwise exclusive events).

Everything else follows. **Complement:** S = E ∪ Eᶜ are exclusive, so 1 = P(E) + P(Eᶜ). **Impossible event:** P(∅) = 1 − P(S) = 0. **Monotonicity:** if E ⊆ F then P(F) = P(E) + P(F − E) ≥ P(E). **Addition rule:** write A ∪ B = A ∪ (B − A) (exclusive), and B = (B − A) ∪ (A ∩ B), so P(A ∪ B) = P(A) + P(B) − P(A ∩ B). For three events,
**P(A ∪ B ∪ C) = ΣP(A) − ΣP(A ∩ B) + P(A ∩ B ∩ C).**

For **equally likely** outcomes the axioms reproduce the classical formula n(E)/n(S). For other situations (a biased coin), probabilities of elementary events are assigned directly, subject to summing to 1.

**Example 106.2c.** Is the assignment P(a) = 0.5, P(b) = 0.3, P(c) = 0.4 valid?

- Add the probabilities: 0.5 + 0.3 + 0.4 = 1.2 ≠ 1
- **No**, it is not valid
- The assignment 0.5, 0.3, 0.2 is valid

**Example 106.2d.** If P(A) = 0.54, P(B) = 0.69, P(A ∩ B) = 0.35:

- Union: P(A ∪ B) = 0.88
- De Morgan: P(Aᶜ ∩ Bᶜ) = 1 − 0.88 = **0.12**
- Difference: P(A ∩ Bᶜ) = 0.54 − 0.35 = **0.19**

---

## 106.2 Conditional Probability and Independence
The **conditional probability** of A given B is the probability of A when we already know B happened:

**P(A | B) = P(A ∩ B) ÷ P(B)**, for P(B) > 0.

**Why it works:** knowing B shrinks the sample space to B. We then ask what fraction of B is also in A.

Rearranging gives the **Multiplication Rule:** P(A ∩ B) = P(B) · P(A | B).

### Independence
Events A and B are **independent** if knowing one does not change the other: P(A | B) = P(A). Equivalently,
**P(A ∩ B) = P(A) · P(B).**

**Example 106.3 (two-way table).** In a school of 200 students, 100 are in grade 9 and 100 in grade 10. In grade 9, 60 are in band; in grade 10, 30 are in band.

| | Band | Not band | Total |
|---|---|---|---|
| Grade 9 | 60 | 40 | 100 |
| Grade 10 | 30 | 70 | 100 |
| Total | 90 | 110 | 200 |

- P(band) = 90/200 = 0.45.
- P(band | grade 10) = 30/100 = **0.30**.
- P(grade 9 | band) = 60/90 = **2/3**.
Since P(band | grade 10) = 0.30 ≠ 0.45 = P(band), band and grade are **not independent**.

**Example 106.4 (without replacement).** Two cards are drawn from a standard deck without replacement. Find P(both hearts).

- Multiply: P(both hearts) = (13/52)·(12/51)
- Simplify: 156/2652 = **1/17 ≈ 0.059**
- The second draw depends on the first, so we use the conditional probability 12/51

**Multiplication theorem.** P(A ∩ B) = P(A)P(B | A) = P(B)P(A | B), and for three events P(A ∩ B ∩ C) = P(A)·P(B | A)·P(C | A ∩ B). Conditional probability behaves like probability: P(Aᶜ | B) = 1 − P(A | B), and P((A ∪ C) | B) = P(A | B) + P(C | B) − P((A ∩ C) | B).

**Example 106.4b (two dice).** Given the first die is even, find P(sum = 8).

- Favorable pairs (2,6), (4,4), (6,2) among 18 with an even first die
- P(sum = 8) = 3/18 = **1/6**

**Example 106.4c (three cards).** Without replacement, find P(all four cards are hearts).

- Multiply: (13/52)(12/51)(11/50)(10/49)
- **= 11/4165**

### Independence of Three Events
A, B, C are **mutually independent** if *all four* conditions hold: P(A ∩ B) = P(A)P(B), P(A ∩ C) = P(A)P(C), P(B ∩ C) = P(B)P(C), and P(A ∩ B ∩ C) = P(A)P(B)P(C). The first three alone give only **pairwise independence**.

**Example 106.4d.** Toss two fair coins. A = first is H, B = second is H, C = both coins match.

- Each has probability 1/2
- Pairs: P(A ∩ B) = P(A ∩ C) = P(B ∩ C) = 1/4 = (1/2)(1/2), so they are pairwise independent
- Triple: P(A ∩ B ∩ C) = 1/4 ≠ 1/8
- So they are **not** mutually independent

**Independence of complements.** If A and B are independent, so are A and Bᶜ, Aᶜ and B, Aᶜ and Bᶜ (since P(A ∩ Bᶜ) = P(A) − P(A)P(B) = P(A)(1 − P(B))).

**Example 106.5 (independence test).** P(A) = 0.3, P(B) = 0.5, and A, B are mutually exclusive.

- Mutually exclusive: P(A ∩ B) = 0
- Product: P(A)·P(B) = 0.15
- So they are **not independent**
- *Mutually exclusive events with positive probabilities are never independent.*

---

## 106.3 Total Probability and Bayes' Theorem
### Partition of the Sample Space
Events E₁, E₂, …, Eₙ form a **partition** of S if they are pairwise disjoint, E₁ ∪ … ∪ Eₙ = S, and each has positive probability.

**Theorem of total probability.** For any event A, **P(A) = Σ P(Eᵢ)·P(A | Eᵢ).**

**Why it works:** A is split into the disjoint pieces A ∩ E₁, …, A ∩ Eₙ, and P(A ∩ Eᵢ) = P(Eᵢ)P(A | Eᵢ) by the multiplication rule.

![Partition and total probability](assets/ch106-total-prob.svg)

**Bayes' theorem (general form).** **P(Eᵢ | A) = P(Eᵢ)P(A | Eᵢ) / Σⱼ P(Eⱼ)P(A | Eⱼ).** The P(Eᵢ) are **prior** probabilities (the "causes"); P(Eᵢ | A) is the **posterior** after observing A.

**Example 106.5b (two bags).** Bag I has 3 red and 4 black balls; bag II has 5 red and 6 black. A bag is chosen at random and a ball drawn: it is red.

- Total probability: P(red) = ½(3/7) + ½(5/11) = **34/77**
- Bayes: P(bag I | red) = (3/14)/(34/77) = **33/68**

**Example 106.5c (three machines).** Machines produce 50%, 30%, 20% of items with 1%, 2%, 3% defect rates.

- Total probability: P(defective) = 0.005 + 0.006 + 0.006 = **0.017**
- Bayes: P(machine 1 | defective) = 0.005/0.017 = **5/17**

**Example 106.5d (trick coin).** One of four coins has two heads; the others are fair. A random coin is tossed and shows heads.

- Total probability: P(H) = ¼(1) + ¾(½) = 5/8
- Bayes: P(two-headed | H) = (1/4)/(5/8) = **2/5**

**Example 106.5e (insurance).** 2000 scooter, 4000 car, 6000 truck drivers have accident probabilities 0.01, 0.03, 0.15.

- Total probability: P(accident) = (20 + 120 + 900)/12000 = 13/150
- Bayes: P(scooter | accident) = 20/1040 = **1/52**

### Bayes' Theorem (two events)
Often we know P(B | A) but need P(A | B). Since P(A ∩ B) can be written two ways, P(A | B)·P(B) = P(B | A)·P(A), so

**P(A | B) = P(B | A) · P(A) ÷ P(B)**

and, using the Law of Total Probability, P(B) = P(B | A)·P(A) + P(B | Aᶜ)·P(Aᶜ).

**Example 106.6 (medical test).** 2% of a population has a disease (D). A test is positive for 95% of people with the disease and falsely positive for 5% of people without it. What is P(D | positive)?

- P(D and +) = 0.02 × 0.95 = 0.019.
- P(not D and +) = 0.98 × 0.05 = 0.049.
- P(+) = 0.019 + 0.049 = 0.068.
- P(D | +) = 0.019 / 0.068 ≈ **0.279**.

Even with a good test, only about 28% of positives are truly sick, because healthy people vastly outnumber sick people.

![Two-way table of 1,000 people](assets/ch106-twoway.svg)

![Probability tree](assets/ch106-tree.svg)

**Natural-frequency check:** of 1,000 people, 20 are sick and 19 of them test positive; of 980 healthy, 49 test positive. So 19 of 68 positives are sick ✓.

**Example 106.7 (factory).** Machine A makes 60% of items with a 2% defect rate; machine B makes 40% with a 5% defect rate.

- Total probability: P(defect) = 0.6(0.02) + 0.4(0.05) = 0.012 + 0.020 = 0.032
- Bayes: P(A | defect) = 0.012/0.032 = **0.375**

---

## 106.4 Random Variables and Expected Value
A **random variable** X assigns a number to each outcome. Its **probability distribution** lists each value x with P(X = x); the probabilities sum to 1.

The **expected value** (mean) is the long-run average:
**E(X) = Σ x · P(x)**.

The **variance** is Var(X) = Σ (x − μ)² · P(x) and the **standard deviation** is σ = √Var(X).

**Example 106.8.** A game: roll a die. If the roll is even you win that many dollars; if odd you lose $3. Find the expected value.

- Weight each outcome: E(X) = (2 + 4 + 6)(1/6) + (−3)(3/6)
- Evaluate: 2 − 1.5 = **$0.50** per play
- Over many plays you average a 50¢ profit

**Example 106.9 (sum of two dice).** The distribution of the sum S is symmetric about 7, with P(S = k) = (6 − |k − 7|)/36.

- By symmetry E(S) = **7**
- This equals E(die) + E(die) = 3.5 + 3.5: expected values **add**

![Sum of two dice](assets/ch106-dice.svg)

**Variance of the sum:** one die has Var = 35/12 ≈ 2.92. For independent dice, variances add, so Var(S) = 35/6 ≈ 5.83 and σ ≈ **2.42**.

**Example 106.10 (fair price).** A raffle has 1,000 tickets: one $500 prize, four $50 prizes, twenty $10 prizes.

- Expected prize: E(prize) = (500 + 4·50 + 20·10)/1000 = 900/1000 = $0.90
- A $2 ticket has expected net gain 0.90 − 2 = **−$1.10**

**Example 106.10b (a pmf from a constant).** P(X = x) = kx for x = 1, 2, 3, 4.

- Total probability: Σ = 10k = 1, so k = 1/10
- Expected value: E(X) = Σ x²/10 = 30/10 = **3**

**Example 106.10c (max of two dice).** Let M = larger of two dice.

- Distribution: P(M = m) = (2m − 1)/36
- Mean: E(M) = 161/36 ≈ **4.47**
- Variance: Var(M) = 2555/1296 ≈ 1.97
- Standard deviation: σ ≈ **1.40**

**Example 106.10d (aces).** Draw two cards without replacement; X = number of aces.

- Distribution: P(0) = 188/221, P(1) = 32/221, P(2) = 1/221
- Mean: E(X) = **2/13**
- Variance: Var(X) = 400/2873

**Properties.** E(aX + b) = aE(X) + b and Var(aX + b) = a²Var(X). A shortcut: Var(X) = E(X²) − [E(X)]².

![Mean as balance point](assets/ch106-pmf-mean.svg)

---

## 106.5 Bernoulli Trials and the Binomial Distribution
A **Bernoulli trial** has exactly two outcomes, success (probability p) and failure (q = 1 − p). Trials are **Bernoulli trials** when there is a fixed number n, each is independent, and p is the same every time. Drawing *with* replacement gives Bernoulli trials; drawing *without* replacement does not.

![Tree of Bernoulli trials](assets/ch106-bernoulli.svg)

The tree for n = 3 shows why P(2 successes) = 3p²q: three branches (SSF, SFS, FSS) each have probability p²q.

---

## 106.6 The Binomial Distribution
A **binomial experiment** has: a fixed number n of trials; each trial is success/failure; the probability of success p is constant; the trials are independent. Let X = number of successes.

**P(X = k) = C(n, k) · pᵏ · (1 − p)ⁿ⁻ᵏ**, where C(n, k) = n! ÷ (k!(n − k)!).

**Why it works:** any one particular sequence with k successes has probability pᵏ(1−p)ⁿ⁻ᵏ, and there are C(n, k) such sequences.

**Mean and standard deviation:** μ = np, σ = √(np(1 − p)).

**Example 106.11.** A basketball player makes 80% of free throws. Find P(at least 4 made) in 5 shots.

- Add the cases: C(5,4)(0.8)⁴(0.2) + (0.8)⁵
- Evaluate: 0.4096 + 0.32768
- **= 0.73728**

**Example 106.12.** A multiple-choice test has 10 questions with 4 choices each. Guessing, X ~ Binomial(10, 0.25). Find P(X ≥ 8).

- Sum the tail: Σ C(10,k)(0.25)ᵏ(0.75)¹⁰⁻ᵏ for k = 8, 9, 10
- **≈ 0.0004**

**Example 106.12b.** A die is thrown 4 times. Find P(at least one 6). Compare with 24 throws of two dice.

- Four throws: P(at least one 6) = 1 − (5/6)⁴ = **0.5177**
- 24 throws of two dice: P(at least one double six) = 1 − (35/36)²⁴ = 0.4914
- This is why the first bet is favorable and the second is not (the chevalier de Méré's puzzle)

**Example 106.12c.** A coin is tossed 10 times.

- P(at least 5 heads) = 0.623
- P(exactly 5) = 0.246

**Example 106.12d (build the distribution).** X ~ Binomial(3, 0.4).

- P(0..3) = 0.216, 0.432, 0.288, 0.064
- Mean 1.2
- σ = 0.849

**Example 106.13.** For n = 10 and p = 0.3:

- P(X = 3) = C(10,3)(0.3)³(0.7)⁷ ≈ 0.267
- μ = 3
- σ = √2.1 ≈ 1.45

![Binomial distribution](assets/ch106-binomial.svg)

---

## 106.7 The Normal Distribution as a Model
Many measurements (heights, test scores, errors) are modeled by a bell-shaped **normal distribution** with mean μ and standard deviation σ. The **Empirical Rule** states that about 68% of values lie within 1σ of μ, 95% within 2σ, and 99.7% within 3σ. The **z-score** z = (x − μ)/σ counts standard deviations from the mean.

![Normal distribution](assets/ch106-normal.svg)

**Example 106.14.** Scores have μ = 500, σ = 100. Find P(X > 650).

- z-score for 650: z = 1.5
- Tail probability: P(X > 650) = P(Z > 1.5) ≈ **0.0668**
- About 68.3% score between 400 and 600

---

## Common Mistakes
1. Using P(A) + P(B) for "or" when A and B overlap (forgetting to subtract P(A ∩ B)).
2. Confusing P(A | B) with P(B | A) — the "prosecutor's fallacy". Bayes' Theorem connects them.
3. Treating dependent events as independent (e.g. cards drawn without replacement).
4. Saying "mutually exclusive" and "independent" mean the same thing. They almost never do.
5. Ignoring the base rate (prior probability) in Bayes problems.
6. Using the binomial formula when trials are not independent or p changes.
7. Believing in the gambler's fallacy: after five tails, a fair coin is still 50% heads.

---

## Practice Sets

### Level A — Skills
1. A fair die is rolled. Find P(even or greater than 4).
2. P(A) = 0.4, P(B) = 0.5, P(A ∩ B) = 0.2. Find P(A ∪ B) and P(A | B). Are A and B independent?
3. Two cards are drawn without replacement from a standard deck. Find P(both are hearts).
4. Using the table in Example 106.3, find P(grade 9 and band) and P(band | grade 9).
5. 1% of people have a condition. A test is positive for 90% of those who have it and for 8% of those who do not. Find P(condition | positive).
6. A game: roll a die. You win $6 for a 6, win $1 for a 1, and pay $2 for any other roll. Find the expected value per roll.
7. A fair coin is tossed 6 times. Find P(exactly 4 heads).
8. For X ~ Binomial(50, 0.2), find the mean and standard deviation.

### Level B — Applications
9. Machine A makes 60% of parts (2% defective); machine B makes 40% (5% defective). A part is defective. Find P(it came from B).
10. A player makes 80% of free throws. In 5 shots find P(at least 4 made).
11. A raffle sells 1,000 tickets at $2. Prizes: one $500, four $50, twenty $10. Find the expected net gain per ticket.
12. Guessing on 10 four-choice questions, find P(8 or more correct).
13. Scores are normal with μ = 500, σ = 100. Find P(X > 650) using a z-score table or calculator.
14. P(A) = 0.3, P(B) = 0.5, A and B mutually exclusive. Find P(A ∪ B) and decide whether they are independent.

### Level C — Challenge
15. In a group of 23 people, find the probability that at least two share a birthday (assume 365 equally likely days).
16. Prove Bayes' Theorem from the definition of conditional probability.
17. Show that the expected number of rolls of a fair die needed to get the first 6 is 6. (Hint: let E be the expected number; E = 1 + (5/6)E.)
18. Find the variance and standard deviation of the sum of two fair dice.
19. Monty Hall: you pick one of 3 doors (one hides a car). The host, who knows where the car is, opens a different door with a goat. Find P(win) if you switch.
20. A bag has 3 red and 4 black balls; a second bag has 5 red and 6 black. Given a red ball from a randomly chosen bag, find P(bag I).
21. Three machines produce 50%, 30%, 20% of items with 1%, 2%, 3% defect rates. A defective item is found; find P(from machine 1).
22. A coin is tossed 3 times; X = number of heads. Find the distribution, mean and variance.
23. Show that tossing two fair coins gives events pairwise but not mutually independent (A = first H, B = second H, C = match).
24. Two dice are thrown; M = larger number. Find E(M).
25. A die is thrown 4 times. Find P(at least one 6) and compare it with 24 throws of two dice for a double six.
26. P(X = x) = kx for x = 1, 2, 3, 4. Find k, E(X) and Var(X).
27. Two cards are drawn without replacement from 52. Let X = number of aces. Find E(X).
28. For P(A) = 0.54, P(B) = 0.69, P(A ∩ B) = 0.35 find P(Aᶜ ∩ Bᶜ) and P(A ∩ Bᶜ).
29. Three-coin sample space: find P(at least 2 heads | first toss H).
30. Use the axioms to prove P(∅) = 0 and, for E ⊆ F, P(E) ≤ P(F).
31. A random variable X ~ Binomial(12, ¼): find E(X) and σ. Find the probability that a 12-question four-option quiz is guessed with exactly 3 right.
32. Two events A and B satisfy P(A | B) = P(A | Bᶜ). Prove A and B are independent.
33. Insurance: 2000 scooter, 4000 car, 6000 truck drivers with accident probabilities 0.01, 0.03, 0.15. An accident occurs; find P(scooter driver).
34. A trick coin: 1 of 4 coins has two heads. A random coin shows heads when tossed; find P(it is the two-headed coin).
35. Show that E(aX + b) = aE(X) + b and Var(aX + b) = a²Var(X).


---

## Chapter Summary
- P(Aᶜ) = 1 − P(A); P(A ∪ B) = P(A) + P(B) − P(A ∩ B).
- P(A | B) = P(A ∩ B)/P(B); A, B independent ⇔ P(A ∩ B) = P(A)P(B).
- Bayes: P(A | B) = P(B | A)P(A) / [P(B | A)P(A) + P(B | Aᶜ)P(Aᶜ)].
- E(X) = Σ x·P(x); expected values always add; variances add for independent variables.
- Binomial: P(X = k) = C(n,k)pᵏ(1−p)ⁿ⁻ᵏ, μ = np, σ = √(np(1−p)).
- Axioms: P(E) ≥ 0, P(S) = 1, additivity for exclusive events. Total probability P(A) = ΣP(Eᵢ)P(A | Eᵢ); Bayes P(Eᵢ | A) = P(Eᵢ)P(A | Eᵢ)/P(A).
- Three events are mutually independent only if the triple product rule also holds.
- Var(X) = E(X²) − [E(X)]²; E(aX + b) = aE(X) + b; Var(aX + b) = a²Var(X).
- Normal: z = (x − μ)/σ; 68–95–99.7 rule.

---

## Answer Key
1. A ∪ B = {2, 4, 5, 6} → **2/3**.
2. P(A ∪ B) = 0.4 + 0.5 − 0.2 = **0.7**; P(A | B) = 0.2/0.5 = **0.4**; P(A)P(B) = 0.2 = P(A ∩ B) → **independent**.
3. (13/52)(12/51) = **1/17 ≈ 0.0588**.
4. 60/200 = **0.30**; 60/100 = **0.60**.
5. 0.009 / (0.009 + 0.99 × 0.08) = 0.009/0.0882 ≈ **0.102**.
6. Expected value per roll:
   - Winning outcomes: roll 6 → +6, roll 1 → +1, rolls 2–5 → −2 each
   - E = (6 + 1 − 8)/6 = **−1/6 ≈ −$0.17**
7. C(6,4)/64 = 15/64 ≈ **0.234**.
8. μ = 10, σ = √8 ≈ **2.83**.
9. 0.02/0.032 = **0.625** (0.4 × 0.05 = 0.02).
10. **0.73728**.
11. 0.90 − 2 = **−$1.10**.
12. **≈ 0.0004** (0.000416).
13. z = 1.5 → **≈ 0.0668**.
14. P(A ∪ B) = **0.8**; P(A ∩ B) = 0 ≠ 0.15 → **not independent**.
15. 1 − (365·364·…·343)/365²³ ≈ **0.507**.
16. P(A ∩ B) = P(A | B)P(B) = P(B | A)P(A); divide by P(B). Expand P(B) with total probability for the denominator form.
17. E = 1 + (5/6)E → E/6 = 1 → **E = 6**.
18. Variance of the sum of two dice:
   - Var(one die) = 91/6 − 49/4 = 35/12
   - Var(S) = 35/6 ≈ **5.83**
   - σ ≈ **2.42**
19. Staying wins 1/3 of the time; switching wins whenever your first pick was wrong: **2/3**.
20. (3/14)/(34/77) = **33/68**.
21. 0.005/0.017 = **5/17**.
22. P(0..3) = 1/8, 3/8, 3/8, 1/8; E = 1.5; Var = 3/4.
23. Each pair has joint probability 1/4 = (1/2)(1/2), but P(A ∩ B ∩ C) = 1/4 ≠ 1/8.
24. P(M = m) = (2m − 1)/36; E(M) = 161/36 ≈ **4.47**.
25. 1 − (5/6)⁴ = **0.5177**; 1 − (35/36)²⁴ = **0.4914**, so the second is below ½.
26. k = 1/10, E(X) = 3, E(X²) = 10, Var(X) = **1**.
27. E(X) = 0·(188/221) + 1·(32/221) + 2·(1/221) = 34/221 = **2/13**.
28. P(A ∪ B) = 0.88, so P(Aᶜ ∩ Bᶜ) = **0.12**; P(A ∩ Bᶜ) = 0.54 − 0.35 = **0.19**.
29. 3 of the 4 outcomes starting with H have at least 2 heads: **3/4**.
30. Proofs:
   - P(∅) = P(∅ ∪ ∅) = 2P(∅) by axiom 3, so 0 (or 1 − P(S))
   - For E ⊆ F: P(F) = P(E) + P(F − E) ≥ P(E)
31. μ = 3, σ = √2.25 = **1.5**; P(X = 3) = C(12,3)(¼)³(¾)⁹ = **0.258**.
32. P(A) = P(A | B)P(B) + P(A | Bᶜ)P(Bᶜ) = P(A | B)[P(B) + P(Bᶜ)] = P(A | B), so P(A ∩ B) = P(A)P(B).
33. P(accident) = (20 + 120 + 900)/12000; scooter share 20/1040 = **1/52**.
34. P(H) = 5/8, so (1/4)/(5/8) = **2/5**.
35. E(aX + b) = Σ(ax + b)P(x) = aE(X) + b; Var = Σ(ax + b − aμ − b)²P(x) = a²Σ(x − μ)²P(x).
