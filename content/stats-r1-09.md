# Probability

> **In the exam:** On both papers, usually one long question (8–12 marks) plus short parts elsewhere. Typical tasks: complete a tree diagram (2 marks), find combined probabilities (2–3 marks each), complete a Venn diagram from given probabilities (3 marks), test for independence (2 marks), conditional probability from a tree, Venn diagram or two-way table (2–3 marks), absolute and relative risk (2–3 marks), and "is the dice fair?" (2 marks). Show the calculation — a correct answer with no working may lose marks.

## What you need to know

- The probability scale from 0 to 1 (or 0–100%) and the language of likelihood; equally likely outcomes; P(not A) = 1 − P(A).
- Relative frequency (experimental probability) as an estimate of probability; experimental probability tends towards the theoretical probability as the number of trials increases; expected frequency = probability × number of trials.
- Comparing experimental results with theoretical predictions to spot bias (e.g. is a dice fair?).
- Using probability to assess risk: absolute risk and relative risk, and expressing risk as expected frequencies.
- Sample space diagrams; two-way tables; representing up to three events.
- Mutually exclusive and exhaustive events: P(A or B) = P(A) + P(B).
- The addition law: P(A ∪ B) = P(A) + P(B) − P(A ∩ B).
- Independent events: P(A ∩ B) = P(A) × P(B); testing whether two events are independent.
- Tree diagrams, including dependent events (without replacement).
- Venn diagrams for probabilities.
- Conditional probability: P(A | B) = P(A ∩ B) ÷ P(B).

## Notes

### Basic ideas

- P(event) = number of favourable outcomes ÷ total number of equally likely outcomes.
- Probabilities lie between 0 (impossible) and 1 (certain). Give them as fractions, decimals or percentages.
- **Relative frequency** = number of times the event occurred ÷ number of trials. It becomes a better estimate of probability as the number of trials increases.
- **Expected frequency** = P(event) × number of trials.
- Language of likelihood on the scale: impossible (0), very unlikely, unlikely, evens (0.5), likely, very likely, certain (1).

### Experimental vs theoretical probability

- As the number of trials increases, the relative frequency gets closer to the theoretical probability (if the trials are random). So **more trials give a better estimate**.
- **Is it biased?** Compare observed frequencies with expected ones. Example: a dice is rolled 600 times and lands on 6 a total of 160 times. Expected = 600 × 1/6 = 100. 160 is far more than 100, so the dice appears **biased** towards 6. (With only 12 rolls, getting 4 sixes instead of 2 would not be enough evidence.) No formal test is needed — comment on how big the difference is compared with the number of trials.

### Risk

- **Absolute risk** = the probability of the event in a group, e.g. P(pass with Instructor A) = 45/60 = 0.75.
- **Relative risk** = risk in one group ÷ risk in another, e.g. 0.75 ÷ 0.5 = 1.5: a pupil of A is 1.5 times as likely to pass as a pupil of B.
- Relative risk > 1: more likely in the first group; = 1: same risk; < 1: less likely.
- Express risks as **expected frequencies** to make them easier to understand: "a risk of 0.02 means about 2 in every 100 people".

### Sample space diagrams

List all outcomes systematically, e.g. a table for two dice gives 36 equally likely outcomes; for three coins list HHH, HHT, HTH, THH, HTT, THT, TTH, TTT (8 outcomes). Then P = favourable outcomes ÷ total outcomes.

### Notation

| Notation | Meaning |
|---|---|
| P(A′) | probability A does not happen = 1 − P(A) |
| P(A ∩ B) | probability A and B both happen |
| P(A ∪ B) | probability A or B or both happen |
| P(A \| B) | probability A happens given that B has happened |

**Exhaustive** events cover all possible outcomes, so their probabilities add up to 1 (e.g. "even" and "odd" for a dice are mutually exclusive **and** exhaustive).

### Mutually exclusive and independent

| | Meaning | Rule |
|---|---|---|
| Mutually exclusive | A and B cannot both happen | P(A ∩ B) = 0, so P(A ∪ B) = P(A) + P(B) |
| Independent | one happening does not affect the probability of the other | P(A ∩ B) = P(A) × P(B); also P(A \| B) = P(A) |

**Addition law (always true):** P(A ∪ B) = P(A) + P(B) − P(A ∩ B).

**Testing independence:** calculate P(A) × P(B) and compare with P(A ∩ B). If equal → independent; if not → not independent. Write the conclusion.

### Tree diagrams

- Each set of branches adds up to 1.
- Multiply **along** the branches; add the results of different paths.
- For dependent events (without replacement, or "if it rains…"), the second-stage probabilities change depending on the first branch.
- Up to three events: add a third set of branches (e.g. three days, or three items without replacement).

<svg viewBox="0 0 600 310" role="img" aria-label="Tree diagram: machine X or Y, then faulty or not faulty, with the probability of each path" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<line x1="40.0" y1="160.0" x2="200.0" y2="80.0" stroke="currentColor" stroke-width="1.5"/>
<text x="120.0" y="112.0" text-anchor="middle" font-size="13" fill="currentColor" >0.6</text>
<line x1="40.0" y1="160.0" x2="200.0" y2="240.0" stroke="currentColor" stroke-width="1.5"/>
<text x="120.0" y="218.0" text-anchor="middle" font-size="13" fill="currentColor" >0.4</text>
<text x="215.0" y="85.0" text-anchor="start" font-size="15" fill="currentColor" font-weight="bold">X</text>
<text x="215.0" y="245.0" text-anchor="start" font-size="15" fill="currentColor" font-weight="bold">Y</text>
<line x1="235.0" y1="80.0" x2="380.0" y2="40.0" stroke="currentColor" stroke-width="1.5"/>
<text x="307.5" y="52.0" text-anchor="middle" font-size="13" fill="currentColor" >0.03</text>
<line x1="235.0" y1="80.0" x2="380.0" y2="120.0" stroke="currentColor" stroke-width="1.5"/>
<text x="307.5" y="118.0" text-anchor="middle" font-size="13" fill="currentColor" >0.97</text>
<line x1="235.0" y1="240.0" x2="380.0" y2="200.0" stroke="currentColor" stroke-width="1.5"/>
<text x="307.5" y="212.0" text-anchor="middle" font-size="13" fill="currentColor" >0.05</text>
<line x1="235.0" y1="240.0" x2="380.0" y2="280.0" stroke="currentColor" stroke-width="1.5"/>
<text x="307.5" y="278.0" text-anchor="middle" font-size="13" fill="currentColor" >0.95</text>
<text x="390.0" y="45.0" text-anchor="start" font-size="13" fill="currentColor" >faulty</text>
<text x="590.0" y="45.0" text-anchor="end" font-size="13" fill="#2a7ab0" >0.6 × 0.03 = 0.018</text>
<text x="390.0" y="125.0" text-anchor="start" font-size="13" fill="currentColor" >not faulty</text>
<text x="590.0" y="125.0" text-anchor="end" font-size="13" fill="currentColor" >0.6 × 0.97 = 0.582</text>
<text x="390.0" y="205.0" text-anchor="start" font-size="13" fill="currentColor" >faulty</text>
<text x="590.0" y="205.0" text-anchor="end" font-size="13" fill="#2a7ab0" >0.4 × 0.05 = 0.020</text>
<text x="390.0" y="285.0" text-anchor="start" font-size="13" fill="currentColor" >not faulty</text>
<text x="590.0" y="285.0" text-anchor="end" font-size="13" fill="currentColor" >0.4 × 0.95 = 0.380</text>
<text x="40.0" y="300.0" text-anchor="start" font-size="12" fill="currentColor" >Machine</text>
<text x="235.0" y="300.0" text-anchor="start" font-size="12" fill="currentColor" >Item</text>
</svg>

*Tree diagram for Worked Example 2: multiply along each path; the four path probabilities add up to 1.*

### Venn diagrams

- Fill in P(A ∩ B) first, then A only = P(A) − P(A ∩ B), B only = P(B) − P(A ∩ B), outside = 1 − all the rest.
- The whole diagram adds up to 1 (or to the total number, if using frequencies).
- With three events (A, B, C) there are 8 regions: start from the centre (all three) and work outwards.

<svg viewBox="0 0 600 290" role="img" aria-label="Venn diagram for events A and B with probabilities in each region" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<rect x="40.0" y="20.0" width="520.0" height="230.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="58.0" y="42.0" text-anchor="middle" font-size="15" fill="currentColor" >ξ</text>
<circle cx="240" cy="135" r="90" fill="#2a7ab0" fill-opacity="0.12" stroke="currentColor" stroke-width="1.8"/>
<circle cx="360" cy="135" r="90" fill="#d1495b" fill-opacity="0.12" stroke="currentColor" stroke-width="1.8"/>
<text x="165.0" y="58.0" text-anchor="middle" font-size="16" fill="currentColor" font-weight="bold">A</text>
<text x="435.0" y="58.0" text-anchor="middle" font-size="16" fill="currentColor" font-weight="bold">B</text>
<text x="195.0" y="140.0" text-anchor="middle" font-size="15" fill="currentColor" >0.2</text>
<text x="300.0" y="140.0" text-anchor="middle" font-size="15" fill="currentColor" >0.2</text>
<text x="405.0" y="140.0" text-anchor="middle" font-size="15" fill="currentColor" >0.3</text>
<text x="510.0" y="235.0" text-anchor="middle" font-size="15" fill="currentColor" >0.3</text>
<text x="195.0" y="158.0" text-anchor="middle" font-size="12" fill="currentColor" >A only</text>
<text x="300.0" y="158.0" text-anchor="middle" font-size="12" fill="currentColor" >A ∩ B</text>
<text x="405.0" y="158.0" text-anchor="middle" font-size="12" fill="currentColor" >B only</text>
<text x="470.0" y="235.0" text-anchor="end" font-size="12" fill="currentColor" >neither</text>
<text x="300.0" y="275.0" text-anchor="middle" font-size="13" fill="currentColor" >Total of all four regions = 0.2 + 0.2 + 0.3 + 0.3 = 1</text>
</svg>

*Venn diagram for Worked Example 1: P(A) = 0.4, P(B) = 0.5, P(A ∩ B) = 0.2.*

### Conditional probability

**P(A | B) = P(A ∩ B) ÷ P(B)**, or equally **P(B | A) = P(A ∩ B) ÷ P(A)** (must be learnt — not on the formulae sheet). For independent events P(A | B) = P(A) and P(B | A) = P(B).

- From a two-way table: use only the row/column for B.
- From a tree diagram ("reverse" conditional): find P(B) by adding all paths that give B, find P(A ∩ B) from the one path, then divide.
- From a Venn diagram: the denominator is the whole of circle B.

## Key terms and definitions

| Term | Definition |
|---|---|
| Mutually exclusive events | Events that cannot happen at the same time |
| Independent events | Events where the occurrence of one does not affect the probability of the other |
| Relative frequency | Number of times an event occurs ÷ total number of trials |
| Expected frequency | Probability of the event × number of trials |
| Conditional probability | The probability of an event given that another event has occurred |
| Exhaustive events | A set of events that covers every possible outcome |
| Absolute risk | The probability of an event happening in a group |
| Relative risk | Risk in one group ÷ risk in another group |

## Worked examples

**1.** P(A) = 0.4, P(B) = 0.5 and P(A ∩ B) = 0.2.
(a) Find P(A ∪ B). [2] (b) Show that A and B are independent. [2] (c) Find P(A | B). [2]

(a) 0.4 + 0.5 − 0.2 M1 = **0.7** A1
(b) P(A) × P(B) = 0.4 × 0.5 = 0.2 M1 = P(A ∩ B), so **A and B are independent** A1
(c) 0.2 ÷ 0.5 M1 = **0.4** A1 (equal to P(A), as expected for independent events)

**2.** Machine X makes 60% of a factory's items and Machine Y makes the rest. 3% of X's items and 5% of Y's items are faulty.
(a) Find the probability that a randomly chosen item is faulty. [3]
(b) Given that an item is faulty, find the probability it was made by X. [2]
(c) How many faulty items would you expect in a batch of 5000? [1]

(a) Tree: 0.6 × 0.03 = 0.018 M1; 0.4 × 0.05 = 0.02 M1; total **0.038** A1
(b) 0.018 ÷ 0.038 M1 = **0.474** (9/19) A1
(c) 0.038 × 5000 = **190** B1

**3.** Two counters are taken without replacement from a bag of 3 red and 7 blue. Find the probability they are different colours. [3]

P(RB) = 3/10 × 7/9 = 21/90 M1; P(BR) = 7/10 × 3/9 = 21/90 M1; total 42/90 = **7/15** A1

## Common mistakes

- Using P(A) + P(B) for events that are not mutually exclusive (forgetting − P(A ∩ B)).
- Confusing mutually exclusive with independent.
- Testing independence without stating a conclusion.
- Tree diagrams "without replacement" with unchanged second-stage probabilities.
- Conditional probability: dividing by the total (1 or n) instead of P(B).
- Venn diagrams with P(A) written in the "A only" region.
- Probabilities greater than 1 or written as ratios.
- Relative risk written as a difference (0.75 − 0.5) instead of a division.
- Saying a dice is biased from a very small number of rolls.

## Practice questions

1. A and B are mutually exclusive with P(A) = 0.3 and P(B) = 0.45. Find P(A ∪ B) and P(A ∩ B). [2]
2. A and B are independent, P(A) = 0.2 and P(B) = 0.6. Find P(A ∩ B) and P(A ∪ B). [3]
3. P(A) = 0.5, P(B) = 0.6, P(A ∪ B) = 0.8. Find P(A ∩ B) and decide whether A and B are independent. [3]
4. Of 100 students, 48 are boys and 52 are girls. 12 boys and 18 girls wear glasses. A student is chosen at random. Find (a) P(wears glasses) [1], (b) P(girl | wears glasses) [2], (c) P(wears glasses | boy) [1].
5. Draw a Venn diagram for Q3 and find P(neither A nor B). [2]
6. A coin is biased. In 250 throws it lands on heads 95 times. Estimate the probability of heads and the number of heads expected in 1000 throws. [2]
7. The probability that Leo passes his driving test at the first attempt is 0.6. If he fails, the probability he passes at the second attempt is 0.75. Find the probability that he passes at the first or second attempt. [3]
8. Of 80 pupils taught by Instructor A, 56 passed. Of 120 pupils taught by Instructor B, 66 passed. Find the absolute risk of passing with each instructor and the relative risk of passing with A compared with B. Interpret it. [4]
9. A spinner with five equal sections is spun 500 times and lands on red 160 times. Is there evidence that it is biased? [2]
10. Three fair coins are thrown. Find P(exactly two heads). [2]

<details><summary>Answers</summary>

1. P(A ∪ B) = **0.75**; P(A ∩ B) = **0**
2. P(A ∩ B) = 0.2 × 0.6 = **0.12**; P(A ∪ B) = 0.2 + 0.6 − 0.12 = **0.68**
3. 0.8 = 0.5 + 0.6 − P(A ∩ B) → **P(A ∩ B) = 0.3**; P(A) × P(B) = 0.3 = P(A ∩ B), so **independent**
4. (a) 30/100 = **0.3** (b) 18/30 = **0.6** (c) 12/48 = **0.25**
5. A only 0.2, both 0.3, B only 0.3, outside **0.2**
6. 95 ÷ 250 = **0.38**; 0.38 × 1000 = **380**
7. 0.6 + 0.4 × 0.75 = 0.6 + 0.3 = **0.9**
8. A: 56/80 = **0.7**; B: 66/120 = **0.55**; relative risk = 0.7 ÷ 0.55 = **1.27**: pupils of A are about 1.27 times as likely to pass as pupils of B.
9. Expected = 500 × 1/5 = 100; 160 is much more than 100 in a large number of spins, so **yes, it appears biased** towards red.
10. HHT, HTH, THH: **3/8**

</details>

## Plan for this hour

- **10 min** – Read the notes; flashcard: addition law, independence test, conditional formula, relative risk.
- **15 min** – Draw the tree diagram for Worked Example 2 and the Venn diagram for Worked Example 1 yourself.
- **30 min** – Practice questions.
- **5 min** – Error log.
