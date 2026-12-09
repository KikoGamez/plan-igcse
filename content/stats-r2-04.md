# Weak topics and formulae

> **Goal:** Fix the calculation topics that most often cost marks on the Higher paper — binomial and normal distributions with control charts, Spearman's rank and PMCC, and moving averages — and make sure every formula **not** on the formulae sheet is memorised before the mock.

## Before you start

- Your **error log** from session 3 (*Mark with the mark scheme*) and the marked Paper 1H.
- The **formula sheet** for this subject, and the topic pages *Binomial distribution*, *Normal distribution and quality assurance*, *Scatter diagrams and correlation* and *Time series*.
- For extra questions: a **Paper 2H** (1ST0/2H) from a series you have not done, and its mark scheme — you will only use selected questions on these topics, not the whole paper. Skip any parts on index numbers or rates of change.
- Calculator, pencil, ruler, graph paper, blank flashcards.

## Exam format reminder

- Two papers, **1 h 30 min each**, **80 marks each**, **50% each**, calculator allowed; every topic can appear on either paper.
- Page 2 of each paper gives only: skew, the two standard deviation formulae, Spearman's rank and rates of change. **Everything else must be learnt.**
- These topics are usually tested as structured questions of roughly 4–10 marks: a calculation followed by interpretation in context. Pace: about 1.1 minutes per mark.

## How to do it

1. **0–10 min – Formula test.** On a blank sheet, write every formula marked "learn" on the formula sheet from memory. Check, and make a flashcard for every one you got wrong or hesitated on.
2. **10–25 min – Binomial and normal drill.** Without notes, then check:
 (a) X ~ B(6, 0.2). Find P(X = 1) and P(X ≥ 1). *Answer: 6 × 0.2 × 0.8⁵ = **0.393**; 1 − 0.8⁶ = **0.738***
 (b) Lengths are N(80, 3²). Find the percentage longer than 86 mm and say whether 91 mm is unusual. *Answer: 86 = μ + 2σ → **2.5%**; μ + 3σ = 89, 91 > 89 → **very unusual***
 (c) Target 1000 g, standard deviation of sample means 4 g. Sample means 1006, 1009, 1013. Actions? *Answer: warning 992/1008, action 988/1012. 1006: **continue**; 1009: **take another sample**; 1013: **stop and adjust**.*
 Then find one binomial or quality assurance question in your Paper 2H and do it under timed conditions.
3. **25–40 min – Spearman's and PMCC drill.**
 Judge A ranks eight dishes 1, 2, 3, 4, 5, 6, 7, 8; Judge B ranks them 2, 1, 4, 3, 5, 8, 6, 7. Calculate rs and interpret it.
 *Answer:* d = −1, 1, −1, 1, 0, −2, 1, 1; Σd² = 10; rs = 1 − 60 ÷ (8 × 63) = 1 − 60/504 = **0.881**: strong agreement between the judges.
 For the same data the PMCC of the judges' scores is 0.62. Why can rs be larger? *Answer: rs measures how well the rankings agree; the PMCC measures how close the scores are to a straight line — a curved but consistent relationship gives a higher rs.*
4. **40–55 min – Moving averages drill.**
 Quarterly data: 30, 44, 52, 26, 34, 48, 56, 30. Calculate the 4-point moving averages and say where to plot them.
 *Answer:* **38, 39, 40, 41, 42**, plotted halfway between the 2nd and 3rd quarter of each group of four (the first between Q2 and Q3 of year 1). Trend: increasing by about 1 per quarter.
 Plot the data and the moving averages on graph paper, draw a trend line, find the seasonal variation for the first Quarter 3 (the moving averages either side of it are 38 and 39, so the trend value there is 38.5: 52 − 38.5 = 13.5).
5. **55–60 min** – Update your error log: tick off anything now fixed, add anything new.

## Exam technique for this paper

- **Binomial:** state the model (X ~ B(n, p)) and check the conditions; include ⁿCᵣ; for "at least one" use 1 − P(X = 0); expected frequency = number of repetitions × probability.
- **Normal:** sketch the curve and label μ ± σ, μ ± 2σ; halve the percentages for one tail; give a conclusion ("very unusual", "outlier").
- **Control charts:** limits = target ± 2 and ± 3 standard deviations; always finish with the action.
- **Spearman's:** table with rank 1, rank 2, d, d². Rank both variables the same way. Write the substitution in full. Interpret: strength + direction + context. PMCC is only interpreted, never calculated.
- **Moving averages:** match the number of points to the cycle; plot at the middle of each period; trend line through the moving averages only; prediction = trend value + mean seasonal variation; comment on reliability (extrapolation).

## Checklist while marking

- Binomial: correct n and p? ⁿCᵣ included? Powers add up to n?
- Normal / control chart: right number of standard deviations? Action stated?
- Spearman's: correct ranks? Σd² correct? Answer between −1 and 1? Interpretation in context?
- Moving averages: right number of points? Right plotting positions? Seasonal variation sign (actual − trend)?
- Record each remaining error in your error log with the correct method written in full, and schedule it for another attempt in a later session.

## Quick-fire revision

- Stratified sample size = (group ÷ population) × sample size. Capture–recapture N = n₁n₂ ÷ m.
- Mean = Σfx ÷ Σf; weighted mean = Σ(value × weight) ÷ Σweights; geometric mean = ⁿ√(product).
- Quartile positions (list): (n + 1)/4, (n + 1)/2, 3(n + 1)/4; from a cumulative frequency graph: n/4, n/2, 3n/4.
- IQR = Q₃ − Q₁; outliers beyond Q₁ − 1.5 × IQR and Q₃ + 1.5 × IQR, or outside μ ± 3σ.
- Frequency density = frequency ÷ class width. Standardised score = (x − μ) ÷ σ.
- Comparative pie chart radius: r₂ = r₁ × √(n₂ ÷ n₁).
- Line of best fit y = a + bx, through (x̄, ȳ).
- P(B | A) = P(A and B) ÷ P(A); relative risk = risk A ÷ risk B.
- Binomial mean np; normal 68 / 95 / 99.7; warning ±2, action ±3.
