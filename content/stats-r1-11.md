# Binomial distribution

> **In the exam:** A regular Higher-tier question (4–8 marks): state the conditions for a binomial model or say why it is not suitable (1–2 marks), calculate a probability such as P(X = 2) or P(X ≥ 1) with n no more than 10 (2–3 marks), find the mean np (1 mark), and compare observed frequencies with the expected frequencies from a binomial model to comment on bias (2–3 marks). The formula for the probabilities is **not** given.

## What you need to know

- The conditions that make a binomial model suitable.
- The notation X ~ B(n, p).
- Calculating binomial probabilities for n ≤ 10, using nCr (calculator or Pascal's triangle).
- Probabilities of "at least", "at most" and "more than", using P(X ≥ 1) = 1 − P(X = 0).
- The mean of a binomial distribution: np.
- The shape of a binomial distribution and how it depends on p.
- Expected frequencies from a binomial model, and comparing them with observed frequencies to identify possible bias (no formal test).

## Notes

### When is a model binomial?

A random variable X = "the number of successes" has a binomial distribution if:
1. there is a **fixed number of trials**, n;
2. each trial has only **two outcomes** (success or failure);
3. the probability of success, **p, is the same** for every trial;
4. the trials are **independent**.

Then we write **X ~ B(n, p)**.

Not binomial, for example: drawing cards **without replacement** (p changes, trials are not independent); counting how many throws until the first six (the number of trials is not fixed).

### Calculating probabilities

**P(X = r) = ⁿCᵣ × pʳ × (1 − p)ⁿ⁻ʳ**

- pʳ: r successes; (1 − p)ⁿ⁻ʳ: the other n − r trials are failures.
- ⁿCᵣ = the number of different orders in which r successes can happen among n trials. Use the **nCr** key on your calculator, or **Pascal's triangle**:

| n | ⁿC₀ ⁿC₁ ⁿC₂ … |
|---|---|
| 2 | 1 2 1 |
| 3 | 1 3 3 1 |
| 4 | 1 4 6 4 1 |
| 5 | 1 5 10 10 5 1 |
| 6 | 1 6 15 20 15 6 1 |

(Each number is the sum of the two above it.)

**Several values:** add the separate probabilities. P(X ≤ 1) = P(X = 0) + P(X = 1).
**"At least one":** P(X ≥ 1) = 1 − P(X = 0) = 1 − (1 − p)ⁿ.
Read carefully: "more than 2" means X ≥ 3; "at most 2" means X ≤ 2.

### Mean and shape

- **Mean = np** (the expected number of successes). B(5, 0.3): mean = 1.5.
- p = 0.5: symmetrical. p < 0.5: positively skewed (most values small). p > 0.5: negatively skewed.

<svg viewBox="0 0 600 345" role="img" aria-label="Vertical line chart of the binomial distribution B(5, 0.3)" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<line x1="80.0" y1="290.0" x2="560.0" y2="290.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="225.0" x2="560.0" y2="225.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="160.0" x2="560.0" y2="160.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="95.0" x2="560.0" y2="95.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="30.0" x2="560.0" y2="30.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="290.0" x2="560.0" y2="290.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="80.0" y1="290.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="75.0" y1="290.0" x2="80.0" y2="290.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="294.0" text-anchor="end" font-size="13" fill="currentColor" >0.0</text>
<line x1="75.0" y1="225.0" x2="80.0" y2="225.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="229.0" text-anchor="end" font-size="13" fill="currentColor" >0.1</text>
<line x1="75.0" y1="160.0" x2="80.0" y2="160.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="164.0" text-anchor="end" font-size="13" fill="currentColor" >0.2</text>
<line x1="75.0" y1="95.0" x2="80.0" y2="95.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="99.0" text-anchor="end" font-size="13" fill="currentColor" >0.3</text>
<line x1="75.0" y1="30.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="34.0" text-anchor="end" font-size="13" fill="currentColor" >0.4</text>
<text x="320.0" y="328.0" text-anchor="middle" font-size="13" fill="currentColor" >Number of successes, r</text>
<text x="0.0" y="0.0" text-anchor="middle" font-size="13" fill="currentColor" transform="translate(35,160) rotate(-90)">P(X = r)</text>
<line x1="120.0" y1="290.0" x2="120.0" y2="295.0" stroke="currentColor" stroke-width="1.5"/>
<text x="120.0" y="309.0" text-anchor="middle" font-size="13" fill="currentColor" >0</text>
<line x1="200.0" y1="290.0" x2="200.0" y2="295.0" stroke="currentColor" stroke-width="1.5"/>
<text x="200.0" y="309.0" text-anchor="middle" font-size="13" fill="currentColor" >1</text>
<line x1="280.0" y1="290.0" x2="280.0" y2="295.0" stroke="currentColor" stroke-width="1.5"/>
<text x="280.0" y="309.0" text-anchor="middle" font-size="13" fill="currentColor" >2</text>
<line x1="360.0" y1="290.0" x2="360.0" y2="295.0" stroke="currentColor" stroke-width="1.5"/>
<text x="360.0" y="309.0" text-anchor="middle" font-size="13" fill="currentColor" >3</text>
<line x1="440.0" y1="290.0" x2="440.0" y2="295.0" stroke="currentColor" stroke-width="1.5"/>
<text x="440.0" y="309.0" text-anchor="middle" font-size="13" fill="currentColor" >4</text>
<line x1="520.0" y1="290.0" x2="520.0" y2="295.0" stroke="currentColor" stroke-width="1.5"/>
<text x="520.0" y="309.0" text-anchor="middle" font-size="13" fill="currentColor" >5</text>
<line x1="120.0" y1="290.0" x2="120.0" y2="180.8" stroke="#2a7ab0" stroke-width="5"/>
<text x="120.0" y="172.8" text-anchor="middle" font-size="12" fill="currentColor" >0.168</text>
<line x1="200.0" y1="290.0" x2="200.0" y2="55.9" stroke="#2a7ab0" stroke-width="5"/>
<text x="200.0" y="47.9" text-anchor="middle" font-size="12" fill="currentColor" >0.360</text>
<line x1="280.0" y1="290.0" x2="280.0" y2="89.3" stroke="#2a7ab0" stroke-width="5"/>
<text x="280.0" y="81.3" text-anchor="middle" font-size="12" fill="currentColor" >0.309</text>
<line x1="360.0" y1="290.0" x2="360.0" y2="204.0" stroke="#2a7ab0" stroke-width="5"/>
<text x="360.0" y="196.0" text-anchor="middle" font-size="12" fill="currentColor" >0.132</text>
<line x1="440.0" y1="290.0" x2="440.0" y2="271.6" stroke="#2a7ab0" stroke-width="5"/>
<text x="440.0" y="263.6" text-anchor="middle" font-size="12" fill="currentColor" >0.028</text>
<line x1="520.0" y1="290.0" x2="520.0" y2="288.4" stroke="#2a7ab0" stroke-width="5"/>
<text x="520.0" y="280.4" text-anchor="middle" font-size="12" fill="currentColor" >0.002</text>
<text x="408.0" y="49.5" text-anchor="start" font-size="14" fill="#2a7ab0" >X ~ B(5, 0.3)</text>
<text x="408.0" y="67.5" text-anchor="start" font-size="13" fill="currentColor" >mean = np = 1.5</text>
</svg>

*The distribution B(5, 0.3), drawn as a vertical line chart. The probabilities add up to 1.*

### Observed vs expected frequencies

If an experiment is repeated N times, the **expected frequency** of r successes = **N × P(X = r)**.

Compare the observed frequencies with the expected ones:
- close → the binomial model (and the value of p) fits;
- very different → the model may not be suitable, or there may be **bias** (e.g. a coin is not fair, or the trials are not independent).

Say *which* values differ and in which direction ("far more 3s and 4s than expected, so the coin seems biased towards heads"). No formal significance test is needed.

## Key terms and definitions

| Term | Definition |
|---|---|
| Binomial distribution | The distribution of the number of successes in n independent trials, each with the same probability p of success |
| B(n, p) | Notation for a binomial distribution with n trials and probability of success p |
| Trial | One repetition of the experiment, with outcome success or failure |
| Mean of B(n, p) | np |
| Expected frequency | Number of repetitions × probability |

## Worked examples

**1.** A fair dice is rolled 4 times. X is the number of sixes.
(a) Write down the distribution of X. [1] (b) Find P(X = 2). [2] (c) Find P(at least one six). [2] (d) Find the mean of X. [1]

(a) X ~ B(4, 1/6) B1
(b) ⁴C₂ × (1/6)² × (5/6)² = 6 × 1/36 × 25/36 M1 = **0.116** A1
(c) 1 − (5/6)⁴ M1 = **0.518** A1
(d) 4 × 1/6 = **0.667** B1

**2.** 10% of seeds of a plant fail to germinate. 8 seeds are planted.
(a) Find the probability that exactly one seed fails. [2] (b) Find the probability that no more than one seed fails. [2]

(a) ⁸C₁ × 0.1 × 0.9⁷ M1 = **0.383** A1
(b) 0.9⁸ + 0.383 = 0.430 + 0.383 M1 = **0.813** A1

**3.** 200 families with three children are surveyed. The number of girls is recorded.

| Girls | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Observed | 30 | 70 | 72 | 28 |

Assuming B(3, 0.5), find the expected frequencies and comment. [3]

Probabilities 1/8, 3/8, 3/8, 1/8 M1 → expected **25, 75, 75, 25** A1. The observed frequencies are close to the expected ones, so the model B(3, 0.5) fits well (no evidence that boys and girls are not equally likely) B1.

## Common mistakes

- Forgetting the ⁿCᵣ factor (it is only 1 when r = 0 or r = n).
- Using p and 1 − p the wrong way round, or the powers r and n − r the wrong way round.
- "At least 1" worked out as P(X = 1) instead of 1 − P(X = 0).
- Calling a situation binomial when the items are taken without replacement.
- Giving the mean as p instead of np.
- Comparing frequencies without saying which values are higher or lower than expected.

## Practice questions

1. State the four conditions for a binomial distribution. [2]
2. X ~ B(6, 0.4). Find P(X = 2). [2]
3. X ~ B(10, 0.35). Write down the mean of X. [1]
4. A quiz has 5 questions, each with 4 options. Sam guesses every answer. Find the probability that he gets (a) none right, (b) at least one right. [3]
5. Five cards are taken from a pack of 52 without replacement and the number of hearts is counted. Explain why this is not binomial. [1]
6. A coin is tossed 4 times and the number of heads recorded; this is repeated 160 times. Observed frequencies for 0, 1, 2, 3, 4 heads: 4, 25, 58, 51, 22. Find the expected frequencies if the coin is fair and comment. [4]
7. X ~ B(5, 0.3). Use Pascal's triangle to find P(X = 3). [2]
8. X ~ B(5, 0.3). Find P(X ≥ 4). [2]
9. 20% of a town's households have a dog. 10 households are chosen at random. Find the probability that exactly 3 have a dog. [2]

<details><summary>Answers</summary>

1. Fixed number of trials; two outcomes per trial; constant probability of success; independent trials.
2. 15 × 0.4² × 0.6⁴ = **0.311**
3. 10 × 0.35 = **3.5**
4. (a) 0.75⁵ = **0.237** (b) 1 − 0.237 = **0.763**
5. Without replacement the probability of a heart changes from card to card (the trials are not independent).
6. P = 1/16, 4/16, 6/16, 4/16, 1/16 → expected **10, 40, 60, 40, 10**. Observed has far fewer 0s and 1s and far more 3s and 4s than expected, so the coin appears **biased towards heads**.
7. ⁵C₃ = 10: 10 × 0.3³ × 0.7² = **0.1323**
8. P(4) + P(5) = 5 × 0.3⁴ × 0.7 + 0.3⁵ = 0.02835 + 0.00243 = **0.0308**
9. ¹⁰C₃ × 0.2³ × 0.8⁷ = 120 × 0.008 × 0.2097 = **0.201**

</details>

## Plan for this hour

- **10 min** – Read the notes; flashcards: the four conditions, the probability formula, mean = np.
- **10 min** – Write Pascal's triangle to n = 6 and check it against the nCr key on your calculator.
- **35 min** – Worked examples (covered), then practice questions.
- **5 min** – Error log.
