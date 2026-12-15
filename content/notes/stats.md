# Statistics

## 1. Collecting data
<!-- id: stats-r1-01 -->

### Types of data

| Type | Meaning | Example |
|---|---|---|
| **Qualitative** (categorical) | words, not numbers | eye colour |
| **Ordinal** | categories with a natural order | grades A–E, poor/fair/good |
| **Quantitative** | numerical | height, number of siblings |
| **Discrete** | only particular values (counted) | goals, shoe size (7.5 is still discrete) |
| **Continuous** | any value in a range (measured) | time, mass, length |
| **Bivariate / multivariate** | 2 / 3 or more variables per item | height and arm span |
| **Raw** | as collected, not yet processed | list of 30 times |

- **Primary** data: collected by you for the purpose – exactly what you need, but takes time and money. **Secondary** data: already exists (census, websites) – cheap and quick, but may be out of date, not exactly what you need, of unknown accuracy, or rounded. Always **acknowledge the source**.
- **Grouping** into class intervals (e.g. 10 ≤ t < 20; class width = upper − lower boundary) makes large data sets easier to summarise, but the exact values are lost, so calculations (mean from midpoints) are only **estimates**. Classes must not overlap and must cover all values.
- **Explanatory (independent) variable**: the one changed / that may cause the change → x-axis. **Response (dependent) variable**: measured to see the effect → y-axis.

### Populations and samples

- **Population**: everything that could be studied (meaning depends on context). **Census**: data from every member – complete but expensive and slow; impossible when testing destroys items.
- **Sample**: part of the population – cheaper and quicker, but may be **biased** (not representative). Larger samples are more reliable.
- **Sampling frame**: a list of all members from which the sample is chosen (e.g. school register).

### Sampling methods

| Method | How | + | − |
|---|---|---|---|
| **Simple random** | number the sampling frame; choose with a random number generator/table; ignore repeats and out-of-range numbers | every member has an equal chance | needs a full sampling frame |
| **Stratified** | split into strata; sample each in proportion to its size, randomly within each | reflects population structure | need size of each group |
| **Systematic** | k = population ÷ sample size; random start 1 to k, then every kth | quick, spread through the list | biased if the list has a repeating pattern |
| **Quota** | interviewer fills a quota of each type (e.g. 20 men, 20 women) | quick, no sampling frame | not random – interviewer bias |
| **Cluster** | choose natural groups (schools, streets) at random; survey within them | cheap when population is spread out | clusters may not be representative |
| **Opportunity** | whoever is available | very quick and cheap | very likely biased |
| **Judgement** | researcher picks members they think representative | uses expert knowledge | depends on researcher's opinion |

In this course systematic and quota sampling are treated as **non-random**.

**Stratified sample for a stratum = (stratum size ÷ population size) × sample size.** Round, then check the strata add up to the total. You can stratify by two categories (e.g. year **and** gender): work out each cell of the two-way table.

> **Example.** Year 10: 420, Year 11: 380, Year 12: 400; sample 60 by year group. Year 11: 380 ÷ 1200 × 60 = **19** (Y10 21, Y12 20; total 60 ✓).

**Describing a random sample:** "Number the 1200 students 1–1200 using the register. Use a random number generator to pick 60 different numbers, ignoring repeats. Survey those students."

### Capture–recapture (Petersen)

Catch n₁ animals, mark and release them. Later catch n₂ and count the marked ones, m. Proportion marked in the second sample = proportion marked in the population, so

**N = n₁ × n₂ ÷ m** (not given – learn it; N must be bigger than both samples)

Assumptions: population **closed** (no births, deaths, migration between samples); marked animals mix back randomly and are as likely to be caught again; marks are not lost and do not affect behaviour. Same location, enough time to mix, large enough samples.

### Questionnaires and interviews

- Good questions: clear, unambiguous, not **leading** ("Don't you agree…?"), not personal; include a **time frame** ("per week").
- Response boxes: **no overlaps**, **cover every possible answer** (e.g. "6 or more"). Bad: 0–1, 1–2, 2–3.
- **Open** questions: any answer, more detail, hard to analyse. **Closed** questions: easy to analyse, limit responses.
- Postal/online: cheap, wide reach, anonymous, but low response rate and questions can't be explained. Interviews: high response, can explain/follow up, but expensive and risk **interviewer bias**.
- **Pilot study**: a small trial run to check that the questions are clear and the method works, so problems can be fixed before the main survey.

### Exam questions

**[1ST0/1H June 2023 Q7]** Burbot fish in a lake: initial sample 683 (all tagged and released); second sample 587; tagged fish in second sample 148. (a) Estimate the total number of burbot. [2] (b) Sophie plans: "Monday 9 am: capture 5 frogs, tag them with stick-on tags, release. Friday 9 am: capture 5 frogs and record how many have tags." Discuss the appropriateness of her plan. [3]

(a) N = 683 × 587 ÷ 148 M1 = 2708.9… → **2709** (answer must be an integer) A1.
(b) Any three, B1 each: samples are too small; sufficient time is allowed for frogs to mix back in; the population may change (births, deaths, migration, predation) during the week; stick-on tags may fall off; recapture at the same time of day is good (controls a variable); recapture should be at the same location.

**[1ST0/2H June 2023 Q4]** Maya samples today's hammers to check for defects; she has a list of each hammer's ID number and wants to avoid bias. Assess whether (i) quota sampling, (ii) systematic sampling would be appropriate. [2, 2]

(i) **Not appropriate** – it is not random/is biased; there is no information to put hammers into groups; she has a sampling frame (B2; B1 conclusion with weak reason).
(ii) **Appropriate** – easy to take every nth item from a production line, less biased than quota (B2). *Or* not appropriate if a machine fault occurs at regular intervals.

## 2. Representing data
<!-- id: stats-r1-02 -->

### Tables and simple charts

- **Two-way table**: two categorical variables; rows and columns must both add up to the grand total (bottom right).
- **Pictogram**: needs a key (☺ = 4 people); part-symbols for smaller amounts.
- **Bar chart**: equal-width bars with gaps (qualitative/discrete). **Bar line (vertical line) chart**: thin lines, for discrete numerical data.
- **Multiple (dual) bar chart**: bars side by side – compare groups category by category.
- **Composite (stacked) bar chart**: compare totals and parts. **Percentage composite bar chart**: every bar 100% – compare **proportions** when group totals differ.

### Pie charts

- Angle = (frequency ÷ total) × 360°; frequency = (angle ÷ 360) × total. Check angles add to 360°.
- A pie chart shows **proportions**, not amounts: a bigger angle in one chart does not mean a bigger number unless the totals are known.
- **Comparative pie charts**: **areas** proportional to totals, so **r₂ = r₁ × √(n₂ ÷ n₁)**, and n₂ = n₁ × (r₂ ÷ r₁)².

> **Example.** Total 400, radius 5 cm; second total 625: r = 5 × √(625 ÷ 400) = **6.25 cm**.

### Stem-and-leaf diagrams

Ordered leaves, one digit each, with a **key** (3 | 7 = 37 s). **Back-to-back**: two data sets share the stem; left leaves read right-to-left, and the key must show both sides (e.g. 4 | 9 | 0 = 94 for 2017 and 90 for 2018). Keeps the raw data, so median, quartiles and range can be found.

### Population pyramids and choropleth maps

- **Population pyramid**: back-to-back horizontal bars, males one side, females the other, by age group (usually % of population). **Wide base, narrow top** → high birth and death rates, short life expectancy (less developed). **Narrow base, wide top** → low birth rate, ageing population (more developed). Compare % aged 0–14, working age and 65+, quoting figures.
- **Choropleth map**: areas shaded by the value of a variable (usually a rate or density, e.g. people per km²); darker = higher; non-overlapping classes in the key. Describe where high and low values are, naming areas. Limitation: variation **within** an area is hidden, and only the class is known. To complete: calculate the value (e.g. population ÷ area) and shade with the key.

### Choosing diagrams and misleading features

| Data / purpose | Diagram |
|---|---|
| Proportions of a whole | pie chart, composite bar chart |
| Proportions in groups of different sizes | percentage composite bar chart |
| Comparing categories across groups | multiple bar chart |
| Small data set, keep raw values | stem-and-leaf |
| Grouped continuous data | histogram, frequency polygon |
| Bivariate data | scatter diagram |
| Age–sex structure | population pyramid |
| Variation between areas | choropleth map |

Choose for the **audience** (pictogram/bar chart for the public; box plot/histogram for a technical report). Software draws quickly and accurately but can produce unsuitable diagrams.

**Misleading:** vertical axis not starting at 0; uneven scales; **3D effects** (front sections look bigger); pictures where doubling the height quadruples the area (2D) or multiplies the volume by 8 (3D); missing labels/key; histograms with wrong frequency densities.

### Exam questions

**[1ST0/2H June 2023 Q9]** Children's interest in the news. Newspapers group: 'Very' 60, total 152. Radio group: 65 said 'Very'. Comparative pie charts are drawn; Newspapers radius 3 cm, Radio radius 4.7 cm. (a) Compare the areas of the 'Very' sectors. [2] (b) Calculate the angle for 'Very' in the Radio pie chart. [3]

(a) The area for 'Very' for Newspapers is **less** than for Radio B1, since 60 < 65 B1 (areas represent frequencies).
(b) Radio total = 152 × (4.7 ÷ 3)² M1 = 373 M1; angle = 65 ÷ 373 × 360 M1 = **62.7°** A1 (62.7–63.0).

## 3. Measures of location and spread
<!-- id: stats-r1-03 -->

### Averages

| Average | Calculation | + | − |
|---|---|---|---|
| **Mean** x̄ | Σx ÷ n; table Σfx ÷ Σf | uses all data | affected by outliers |
| **Median** | (n + 1)/2 th ordered value | not affected by outliers | doesn't use all values |
| **Mode** | most frequent | works for qualitative data | may not exist / several |

- **Grouped data**: use midpoints → an **estimate** of the mean. **Modal class** = highest frequency (equal widths).
- **Grouped median** ≈ lower boundary + ((n/2 − cf before) ÷ class frequency) × class width.
- **Weighted mean** = Σ(weight × value) ÷ Σweights. **Combined mean** = (n₁x̄₁ + n₂x̄₂) ÷ (n₁ + n₂) – never just average two means of different-sized groups.
- **Geometric mean** = ⁿ√(x₁ × x₂ × … × xₙ). For average **growth rates** use multipliers: growth 5%, 10%, 20% → ∛(1.05 × 1.10 × 1.20) = 1.115 → about **11.5% per year**.
- Choose: **mode** for qualitative data / most common size; **median** for skewed data or outliers (incomes, house prices); **mean** for roughly symmetrical data with no outliers.

### Effect of changes

- Adding a value above the mean raises it; removing it lowers it. Outliers affect the mean far more than median or mode.
- **Add k** to every value: mean, median, mode all + k; spread (range, IQR, s.d.) unchanged. **Multiply by k**: averages and spread all × k.
- Coding: 1003, 1007, 1010, 1012 → subtract 1000 → mean 8 → original mean **1008**.

### Measures of spread

- **Range** = largest − smallest (affected by outliers).
- **Quartiles** of a list of n values: Q₁ = (n + 1)/4 th, Q₂ = (n + 1)/2 th, Q₃ = 3(n + 1)/4 th value. From a cumulative frequency graph use n/4, n/2, 3n/4.
- **IQR** = Q₃ − Q₁: spread of the middle 50%, not affected by extremes.
- **Percentiles**: pth percentile has p% of data below it. **Interdecile range** = 90th − 10th percentile (D₉ − D₁).
- **Standard deviation** (spread about the mean, uses all values):
  - raw data σ = √(Σ(x − x̄)² ÷ n) = √(Σx² ÷ n − (Σx ÷ n)²) (both given);
  - frequency table σ = √(Σfx² ÷ Σf − (Σfx ÷ Σf)²); grouped data → estimate using midpoints. Variance = σ².
- Table method: columns x, f, fx, fx²; find Σf, Σfx, Σfx² and substitute. Check with calculator statistics mode.

> **Example.** Masses of 40 parcels: 0–10 kg: 6, 10–20: 10, 20–30: 14, 30–40: 10.
> Midpoints 5, 15, 25, 35. Σfx = 30 + 150 + 350 + 350 = 880 → mean = 880 ÷ 40 = **22 kg**.
> Σfx² = 150 + 2250 + 8750 + 12 250 = 23 400 → σ = √(23 400 ÷ 40 − 22²) = √101 = **10.0 kg**.
> Median: 20th value, in 20–30 (cf before = 16): 20 + (4 ÷ 14) × 10 = **22.9 kg**.

### Comparing data sets and estimating

- Compare **location** and **spread**, each with values and in context: "Mean time for A (22 min) is higher than for B (18 min), so A generally took longer. A's standard deviation (4.1) is lower than B's (6.3), so A's times are more consistent."
- Pair the measures: **mean with standard deviation**, **median with IQR**.
- A sample statistic estimates the population value: 18 of 60 sampled students cycle → estimate for 900 students: 18 ÷ 60 × 900 = **270**. Larger samples give more reliable estimates. A sample is representative if its statistics are close to the population's.

### Exam questions

**[1ST0/2H June 2023 Q8(b)]** Jamal's tests: A weighting 3, score 43; B 4, 25; C 5, 19; D 8, 24. Calculate the weighted mean score. [3]

3 × 43 + 4 × 25 + 5 × 19 + 8 × 24 = 516 M1; ÷ (3 + 4 + 5 + 8) = 516 ÷ 20 M1 = **25.8** A1.

**[1ST0/1H June 2023 Q2(e)]** Heights of 810 basketball players: 170 < h ≤ 180: 12; 180–190: 146; 190–200: 175; 200–210: 323; 210–220: 146; 220–230: 8. (i) Estimate the mean height. [3] (ii) The 1950–59 estimate was 190.9 cm. Comment on the change. [1]

(i) Σfx = 12 × 175 + 146 × 185 + 175 × 195 + 323 × 205 + 146 × 215 + 8 × 225 = 162 640 M1 M1; ÷ 810 = **200.8 cm** A1.
(ii) The mean height of players has **increased** (by about 9.9 cm) B1.

## 4. Cumulative frequency, box plots and skew
<!-- id: stats-r1-04 -->

### Cumulative frequency

1. Running totals of the frequencies.
2. Plot each against the **upper class boundary**; start at (lowest boundary, 0).
3. Join with a smooth curve or straight lines (cumulative frequency polygon).
4. Read off: Q₁ at n/4, median at n/2, Q₃ at 3n/4, pth percentile at (p/100) × n. Number **above** x = n − cf at x.

- Without a graph, interpolate: value ≈ lower boundary + ((position − cf before) ÷ class frequency) × class width.
- **Discrete data** (e.g. goals): use a **step polygon** – there are no values between the whole numbers.

> **Example.** 80 runners: 20–25 min: 6, 25–30: 14, 30–35: 25, 35–40: 20, 40–50: 10, 50–60: 5 → cf 6, 20, 45, 65, 75, 80. Median (40th): 30 + (20 ÷ 25) × 5 = **34**. Q₁ (20th) = **30**. Q₃ (60th): 35 + (15 ÷ 20) × 5 = **38.75**. 90th percentile (72nd): 40 + (7 ÷ 10) × 10 = **47 min**.

<svg viewBox="0 0 600 380" role="img" aria-label="Cumulative frequency graph with readings for the quartiles at 20, 40 and 60" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<line x1="80.0" y1="330.0" x2="560.0" y2="330.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="292.5" x2="560.0" y2="292.5" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="255.0" x2="560.0" y2="255.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="217.5" x2="560.0" y2="217.5" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="180.0" x2="560.0" y2="180.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="142.5" x2="560.0" y2="142.5" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="105.0" x2="560.0" y2="105.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="67.5" x2="560.0" y2="67.5" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="30.0" x2="560.0" y2="30.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="330.0" x2="560.0" y2="330.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="80.0" y1="330.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="80.0" y1="330.0" x2="80.0" y2="335.0" stroke="currentColor" stroke-width="1.5"/>
<text x="80.0" y="349.0" text-anchor="middle" font-size="13" fill="currentColor" >20</text>
<line x1="140.0" y1="330.0" x2="140.0" y2="335.0" stroke="currentColor" stroke-width="1.5"/>
<text x="140.0" y="349.0" text-anchor="middle" font-size="13" fill="currentColor" >25</text>
<line x1="200.0" y1="330.0" x2="200.0" y2="335.0" stroke="currentColor" stroke-width="1.5"/>
<text x="200.0" y="349.0" text-anchor="middle" font-size="13" fill="currentColor" >30</text>
<line x1="260.0" y1="330.0" x2="260.0" y2="335.0" stroke="currentColor" stroke-width="1.5"/>
<text x="260.0" y="349.0" text-anchor="middle" font-size="13" fill="currentColor" >35</text>
<line x1="320.0" y1="330.0" x2="320.0" y2="335.0" stroke="currentColor" stroke-width="1.5"/>
<text x="320.0" y="349.0" text-anchor="middle" font-size="13" fill="currentColor" >40</text>
<line x1="380.0" y1="330.0" x2="380.0" y2="335.0" stroke="currentColor" stroke-width="1.5"/>
<text x="380.0" y="349.0" text-anchor="middle" font-size="13" fill="currentColor" >45</text>
<line x1="440.0" y1="330.0" x2="440.0" y2="335.0" stroke="currentColor" stroke-width="1.5"/>
<text x="440.0" y="349.0" text-anchor="middle" font-size="13" fill="currentColor" >50</text>
<line x1="500.0" y1="330.0" x2="500.0" y2="335.0" stroke="currentColor" stroke-width="1.5"/>
<text x="500.0" y="349.0" text-anchor="middle" font-size="13" fill="currentColor" >55</text>
<line x1="560.0" y1="330.0" x2="560.0" y2="335.0" stroke="currentColor" stroke-width="1.5"/>
<text x="560.0" y="349.0" text-anchor="middle" font-size="13" fill="currentColor" >60</text>
<line x1="75.0" y1="330.0" x2="80.0" y2="330.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="334.0" text-anchor="end" font-size="13" fill="currentColor" >0</text>
<line x1="75.0" y1="292.5" x2="80.0" y2="292.5" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="296.5" text-anchor="end" font-size="13" fill="currentColor" >10</text>
<line x1="75.0" y1="255.0" x2="80.0" y2="255.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="259.0" text-anchor="end" font-size="13" fill="currentColor" >20</text>
<line x1="75.0" y1="217.5" x2="80.0" y2="217.5" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="221.5" text-anchor="end" font-size="13" fill="currentColor" >30</text>
<line x1="75.0" y1="180.0" x2="80.0" y2="180.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="184.0" text-anchor="end" font-size="13" fill="currentColor" >40</text>
<line x1="75.0" y1="142.5" x2="80.0" y2="142.5" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="146.5" text-anchor="end" font-size="13" fill="currentColor" >50</text>
<line x1="75.0" y1="105.0" x2="80.0" y2="105.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="109.0" text-anchor="end" font-size="13" fill="currentColor" >60</text>
<line x1="75.0" y1="67.5" x2="80.0" y2="67.5" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="71.5" text-anchor="end" font-size="13" fill="currentColor" >70</text>
<line x1="75.0" y1="30.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="34.0" text-anchor="end" font-size="13" fill="currentColor" >80</text>
<text x="320.0" y="368.0" text-anchor="middle" font-size="13" fill="currentColor" >Time (t minutes)</text>
<text x="0.0" y="0.0" text-anchor="middle" font-size="13" fill="currentColor" transform="translate(35,180) rotate(-90)">Cumulative frequency</text>
<polyline points="80.0,330.0 140.0,307.5 200.0,255.0 260.0,161.2 320.0,86.2 440.0,48.8 560.0,30.0" fill="none" stroke="#2a7ab0" stroke-width="2.2"/>
<circle cx="80.0" cy="330.0" r="3.5" fill="#2a7ab0" stroke="none" stroke-width="1.5"/>
<circle cx="140.0" cy="307.5" r="3.5" fill="#2a7ab0" stroke="none" stroke-width="1.5"/>
<circle cx="200.0" cy="255.0" r="3.5" fill="#2a7ab0" stroke="none" stroke-width="1.5"/>
<circle cx="260.0" cy="161.2" r="3.5" fill="#2a7ab0" stroke="none" stroke-width="1.5"/>
<circle cx="320.0" cy="86.2" r="3.5" fill="#2a7ab0" stroke="none" stroke-width="1.5"/>
<circle cx="440.0" cy="48.8" r="3.5" fill="#2a7ab0" stroke="none" stroke-width="1.5"/>
<circle cx="560.0" cy="30.0" r="3.5" fill="#2a7ab0" stroke="none" stroke-width="1.5"/>
<line x1="80.0" y1="255.0" x2="200.0" y2="255.0" stroke="#d1495b" stroke-width="1.3" stroke-dasharray="5,4"/>
<line x1="200.0" y1="255.0" x2="200.0" y2="330.0" stroke="#d1495b" stroke-width="1.3" stroke-dasharray="5,4"/>
<line x1="80.0" y1="180.0" x2="248.0" y2="180.0" stroke="#d1495b" stroke-width="1.3" stroke-dasharray="5,4"/>
<line x1="248.0" y1="180.0" x2="248.0" y2="330.0" stroke="#d1495b" stroke-width="1.3" stroke-dasharray="5,4"/>
<line x1="80.0" y1="105.0" x2="305.0" y2="105.0" stroke="#d1495b" stroke-width="1.3" stroke-dasharray="5,4"/>
<line x1="305.0" y1="105.0" x2="305.0" y2="330.0" stroke="#d1495b" stroke-width="1.3" stroke-dasharray="5,4"/>
<text x="196.0" y="247.0" text-anchor="end" font-size="13" fill="#d1495b" >Q₁ = 30</text>
<text x="244.0" y="172.0" text-anchor="end" font-size="13" fill="#d1495b" >median = 34</text>
<text x="301.0" y="97.0" text-anchor="end" font-size="13" fill="#d1495b" >Q₃ = 38.75</text>
<text x="368.0" y="226.9" text-anchor="start" font-size="12" fill="currentColor" >points plotted at upper</text>
<text x="368.0" y="241.9" text-anchor="start" font-size="12" fill="currentColor" >class boundaries</text>
</svg>

*Cumulative frequency polygon for the 80 runners, with the quartile readings at 20, 40 and 60.*

### Box plots and outliers

- Five values on a labelled scale: minimum, Q₁, median, Q₃, maximum. Box from Q₁ to Q₃ with the median line; whiskers to the extremes (or to the last non-outlier, with outliers marked ×).
- **Outliers**: below **Q₁ − 1.5 × IQR** or above **Q₃ + 1.5 × IQR**; or outside **mean ± 3 × s.d.** Show the limit, then conclude ("58 > 51.9, so 58 is an outlier").
- Runners: IQR = 8.75; upper limit = 38.75 + 1.5 × 8.75 = 51.875; slowest time 58 → **outlier**.
- An outlier may be an **error** (correct or remove it) or a **genuine** value (keep it).

### Skewness

<svg viewBox="0 0 600 230" role="img" aria-label="Three distribution shapes: negative skew, symmetrical and positive skew" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<line x1="15.0" y1="150.0" x2="185.0" y2="150.0" stroke="currentColor" stroke-width="1.5"/>
<polyline points="15.0,150.0 16.7,150.0 18.4,150.0 20.1,150.0 21.8,150.0 23.5,150.0 25.2,150.0 26.9,150.0 28.6,149.9 30.3,149.9 32.0,149.9 33.7,149.8 35.4,149.7 37.1,149.6 38.8,149.5 40.5,149.3 42.2,149.2 43.9,148.9 45.6,148.7 47.3,148.4 49.0,148.1 50.7,147.7 52.4,147.3 54.1,146.8 55.8,146.2 57.5,145.6 59.2,145.0 60.9,144.3 62.6,143.5 64.3,142.6 66.0,141.7 67.7,140.7 69.4,139.6 71.1,138.4 72.8,137.2 74.5,135.9 76.2,134.5 77.9,133.0 79.6,131.5 81.3,129.8 83.0,128.1 84.7,126.3 86.4,124.5 88.1,122.5 89.8,120.5 91.5,118.5 93.2,116.3 94.9,114.1 96.6,111.8 98.3,109.5 100.0,107.1 101.7,104.7 103.4,102.2 105.1,99.7 106.8,97.2 108.5,94.7 110.2,92.1 111.9,89.6 113.6,87.0 115.3,84.5 117.0,82.0 118.7,79.5 120.4,77.1 122.1,74.7 123.8,72.4 125.5,70.2 127.2,68.0 128.9,66.0 130.6,64.1 132.3,62.4 134.0,60.7 135.7,59.3 137.4,58.0 139.1,57.0 140.8,56.1 142.5,55.5 144.2,55.1 145.9,55.0 147.6,55.2 149.3,55.6 151.0,56.4 152.7,57.5 154.4,59.0 156.1,60.8 157.8,63.0 159.5,65.5 161.2,68.5 162.9,71.9 164.6,75.8 166.3,80.0 168.0,84.7 169.7,89.9 171.4,95.5 173.1,101.5 174.8,107.9 176.5,114.7 178.2,121.9 179.9,129.2 181.6,136.7 183.3,144.0 185.0,150.0" fill="none" stroke="#2a7ab0" stroke-width="2.2"/>
<text x="100.0" y="178.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">Negative skew</text>
<text x="100.0" y="196.0" text-anchor="middle" font-size="12" fill="currentColor" >tail to the left</text>
<line x1="215.0" y1="150.0" x2="385.0" y2="150.0" stroke="currentColor" stroke-width="1.5"/>
<polyline points="215.0,150.0 216.7,150.0 218.4,150.0 220.1,149.9 221.8,149.7 223.5,149.3 225.2,148.9 226.9,148.3 228.6,147.6 230.3,146.7 232.0,145.6 233.7,144.3 235.4,142.8 237.1,141.2 238.8,139.4 240.5,137.4 242.2,135.2 243.9,132.9 245.6,130.4 247.3,127.8 249.0,125.1 250.7,122.2 252.4,119.3 254.1,116.2 255.8,113.1 257.5,109.9 259.2,106.7 260.9,103.4 262.6,100.2 264.3,96.9 266.0,93.7 267.7,90.5 269.4,87.4 271.1,84.3 272.8,81.3 274.5,78.4 276.2,75.6 277.9,73.0 279.6,70.5 281.3,68.1 283.0,66.0 284.7,63.9 286.4,62.1 288.1,60.5 289.8,59.0 291.5,57.8 293.2,56.8 294.9,56.0 296.6,55.5 298.3,55.1 300.0,55.0 301.7,55.1 303.4,55.5 305.1,56.0 306.8,56.8 308.5,57.8 310.2,59.0 311.9,60.5 313.6,62.1 315.3,63.9 317.0,66.0 318.7,68.1 320.4,70.5 322.1,73.0 323.8,75.6 325.5,78.4 327.2,81.3 328.9,84.3 330.6,87.4 332.3,90.5 334.0,93.7 335.7,96.9 337.4,100.2 339.1,103.4 340.8,106.7 342.5,109.9 344.2,113.1 345.9,116.2 347.6,119.3 349.3,122.2 351.0,125.1 352.7,127.8 354.4,130.4 356.1,132.9 357.8,135.2 359.5,137.4 361.2,139.4 362.9,141.2 364.6,142.8 366.3,144.3 368.0,145.6 369.7,146.7 371.4,147.6 373.1,148.3 374.8,148.9 376.5,149.3 378.2,149.7 379.9,149.9 381.6,150.0 383.3,150.0 385.0,150.0" fill="none" stroke="#2a7ab0" stroke-width="2.2"/>
<text x="300.0" y="178.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">Symmetrical</text>
<text x="300.0" y="196.0" text-anchor="middle" font-size="12" fill="currentColor" >mean = median = mode</text>
<line x1="415.0" y1="150.0" x2="585.0" y2="150.0" stroke="currentColor" stroke-width="1.5"/>
<polyline points="415.0,150.0 416.7,144.0 418.4,136.7 420.1,129.2 421.8,121.9 423.5,114.7 425.2,107.9 426.9,101.5 428.6,95.5 430.3,89.9 432.0,84.7 433.7,80.0 435.4,75.8 437.1,71.9 438.8,68.5 440.5,65.5 442.2,63.0 443.9,60.8 445.6,59.0 447.3,57.5 449.0,56.4 450.7,55.6 452.4,55.2 454.1,55.0 455.8,55.1 457.5,55.5 459.2,56.1 460.9,57.0 462.6,58.0 464.3,59.3 466.0,60.7 467.7,62.4 469.4,64.1 471.1,66.0 472.8,68.0 474.5,70.2 476.2,72.4 477.9,74.7 479.6,77.1 481.3,79.5 483.0,82.0 484.7,84.5 486.4,87.0 488.1,89.6 489.8,92.1 491.5,94.7 493.2,97.2 494.9,99.7 496.6,102.2 498.3,104.7 500.0,107.1 501.7,109.5 503.4,111.8 505.1,114.1 506.8,116.3 508.5,118.5 510.2,120.5 511.9,122.5 513.6,124.5 515.3,126.3 517.0,128.1 518.7,129.8 520.4,131.5 522.1,133.0 523.8,134.5 525.5,135.9 527.2,137.2 528.9,138.4 530.6,139.6 532.3,140.7 534.0,141.7 535.7,142.6 537.4,143.5 539.1,144.3 540.8,145.0 542.5,145.6 544.2,146.2 545.9,146.8 547.6,147.3 549.3,147.7 551.0,148.1 552.7,148.4 554.4,148.7 556.1,148.9 557.8,149.2 559.5,149.3 561.2,149.5 562.9,149.6 564.6,149.7 566.3,149.8 568.0,149.9 569.7,149.9 571.4,149.9 573.1,150.0 574.8,150.0 576.5,150.0 578.2,150.0 579.9,150.0 581.6,150.0 583.3,150.0 585.0,150.0" fill="none" stroke="#2a7ab0" stroke-width="2.2"/>
<text x="500.0" y="178.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">Positive skew</text>
<text x="500.0" y="196.0" text-anchor="middle" font-size="12" fill="currentColor" >tail to the right</text>
<text x="100.0" y="216.0" text-anchor="middle" font-size="12" fill="currentColor" >mean &lt; median &lt; mode</text>
<text x="500.0" y="216.0" text-anchor="middle" font-size="12" fill="currentColor" >mode &lt; median &lt; mean</text>
</svg>

*The three shapes of a distribution and the order of mean, median and mode.*

| Shape | Quartiles | Averages |
|---|---|---|
| Symmetrical | Q₃ − Q₂ = Q₂ − Q₁ | mean = median = mode |
| **Positive** (tail right) | Q₃ − Q₂ > Q₂ − Q₁ | mean > median > mode |
| **Negative** (tail left) | Q₃ − Q₂ < Q₂ − Q₁ | mean < median < mode |

- **Skew = 3(mean − median) ÷ standard deviation** (given). Positive → positive skew; near 0 → roughly symmetrical; further from 0 → stronger skew.
- Interpreting positive skew: values above the median are more spread out; mean > median, so more than half the values are below the mean (e.g. incomes). Negative skew: the reverse.
- Compare distributions on **location** (median), **spread** (IQR/range) and **skew**, with values and context.

### Exam questions

**[1ST0/1H June 2023 Q9(a)]** Female handspans: mean 19.6 cm, median 20.0 cm, standard deviation 1.33 cm. Calculate the skew. [2]

3 × (19.6 − 20.0) ÷ 1.33 M1 = **−0.90** A1 (negative skew; male handspans had skew +0.630, so males are positively skewed and females negatively skewed).

**[1ST0/2H June 2023 Q2]** Male giraffe heights (box plot): min 4.6, Q₁ 5.2, median 5.6, Q₃ 6.0, max 6.2 m. Female heights: mean 4.8, median 4.9, min 3.9, max 5.9, Q₁ 4.2, Q₃ 5.4 m. Logan concludes: 1. males are generally taller; 2. female heights are more consistent. Assess both conclusions. [5]

IQR males 0.8, females 1.2 (or ranges 1.6 and 2) M1 A1. Median for males (5.6) is greater than for females (4.9) B1. IQR (or range) for males is smaller B1. So conclusion 1 is **correct** and conclusion 2 is **incorrect** – the males' heights are more consistent B1.

**[1ST0/2H June 2023 Q3(a)]** Why is a cumulative frequency **step polygon** used for the number of goals scored rather than a curve? [1]

The number of goals scored is **discrete** B1.

## 5. Histograms, frequency polygons and standardised scores
<!-- id: stats-r1-05 -->

### Histograms

**Frequency density = frequency ÷ class width**; **frequency = frequency density × class width = area of bar.**

- Vertical axis "frequency density"; continuous horizontal scale; no gaps; bars from boundary to boundary. Use true widths (10 < a ≤ 15 has width 5).
- Unequal widths are why density is used: a wide class must not look artificially tall. With equal widths, frequency can be plotted.
- **Unknown scale**: use a bar with known frequency (width 10, frequency 15 → fd 1.5 is 3 cm → 1 cm = 0.5).
- **Part of a class**: assume values are spread evenly.
- **Modal class** = tallest bar (highest frequency density).

> **Example.** Ages of 185 people: 0–10: 20, 10–15: 30, 15–20: 45, 20–30: 50, 30–50: 40 → fd 2, 6, 9, 5, 2.
> Number aged 12 to 25 ≈ 3 × 6 + 45 + 5 × 5 = 18 + 45 + 25 = **88**.

<svg viewBox="0 0 600 350" role="img" aria-label="Histogram with unequal class widths; the area of each bar is its frequency" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<line x1="80.0" y1="300.0" x2="560.0" y2="300.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="246.0" x2="560.0" y2="246.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="192.0" x2="560.0" y2="192.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="138.0" x2="560.0" y2="138.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="84.0" x2="560.0" y2="84.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="30.0" x2="560.0" y2="30.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="300.0" x2="560.0" y2="300.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="80.0" y1="300.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="80.0" y1="300.0" x2="80.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="80.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >0</text>
<line x1="128.0" y1="300.0" x2="128.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="128.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >5</text>
<line x1="176.0" y1="300.0" x2="176.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="176.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >10</text>
<line x1="224.0" y1="300.0" x2="224.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="224.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >15</text>
<line x1="272.0" y1="300.0" x2="272.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="272.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >20</text>
<line x1="320.0" y1="300.0" x2="320.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="320.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >25</text>
<line x1="368.0" y1="300.0" x2="368.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="368.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >30</text>
<line x1="416.0" y1="300.0" x2="416.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="416.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >35</text>
<line x1="464.0" y1="300.0" x2="464.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="464.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >40</text>
<line x1="512.0" y1="300.0" x2="512.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="512.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >45</text>
<line x1="560.0" y1="300.0" x2="560.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="560.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >50</text>
<line x1="75.0" y1="300.0" x2="80.0" y2="300.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="304.0" text-anchor="end" font-size="13" fill="currentColor" >0</text>
<line x1="75.0" y1="246.0" x2="80.0" y2="246.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="250.0" text-anchor="end" font-size="13" fill="currentColor" >2</text>
<line x1="75.0" y1="192.0" x2="80.0" y2="192.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="196.0" text-anchor="end" font-size="13" fill="currentColor" >4</text>
<line x1="75.0" y1="138.0" x2="80.0" y2="138.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="142.0" text-anchor="end" font-size="13" fill="currentColor" >6</text>
<line x1="75.0" y1="84.0" x2="80.0" y2="84.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="88.0" text-anchor="end" font-size="13" fill="currentColor" >8</text>
<line x1="75.0" y1="30.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="34.0" text-anchor="end" font-size="13" fill="currentColor" >10</text>
<text x="320.0" y="338.0" text-anchor="middle" font-size="13" fill="currentColor" >Age (a years)</text>
<text x="0.0" y="0.0" text-anchor="middle" font-size="13" fill="currentColor" transform="translate(35,165) rotate(-90)">Frequency density</text>
<rect x="195.2" y="138.0" width="28.8" height="162.0" fill="#2a7ab0" fill-opacity="0.35" stroke="none" stroke-width="0"/>
<rect x="224.0" y="57.0" width="48.0" height="243.0" fill="#2a7ab0" fill-opacity="0.35" stroke="none" stroke-width="0"/>
<rect x="272.0" y="165.0" width="48.0" height="135.0" fill="#2a7ab0" fill-opacity="0.35" stroke="none" stroke-width="0"/>
<rect x="80.0" y="246.0" width="96.0" height="54.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="128.0" y="240.0" text-anchor="middle" font-size="12" fill="currentColor" >f = 20</text>
<rect x="176.0" y="138.0" width="48.0" height="162.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="200.0" y="132.0" text-anchor="middle" font-size="12" fill="currentColor" >f = 30</text>
<rect x="224.0" y="57.0" width="48.0" height="243.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="248.0" y="51.0" text-anchor="middle" font-size="12" fill="currentColor" >f = 45</text>
<rect x="272.0" y="165.0" width="96.0" height="135.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="320.0" y="159.0" text-anchor="middle" font-size="12" fill="currentColor" >f = 50</text>
<rect x="368.0" y="246.0" width="192.0" height="54.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="464.0" y="240.0" text-anchor="middle" font-size="12" fill="currentColor" >f = 40</text>
<text x="464.0" y="97.5" text-anchor="middle" font-size="12" fill="#2a7ab0" >shaded: ages 12 to 25</text>
<text x="464.0" y="113.5" text-anchor="middle" font-size="12" fill="#2a7ab0" >18 + 45 + 25 = 88</text>
</svg>

*Bar area = frequency; the shaded area estimates the number aged 12 to 25.*

### Frequency polygons

- Plot frequencies at class **midpoints**; join with straight lines (open, or closed down to zero at the midpoints of the empty classes either side).
- Two polygons on one set of axes compare shape, location and spread clearly.

### Standardised scores

**Standardised score = (value − mean) ÷ standard deviation** (not given)

- Number of standard deviations above (+) or below (−) the mean; 0 = exactly the mean.
- Compare performance in different tests: higher score = better **relative** performance (for race times, lower/more negative is better).
- Rearranged: **value = mean + score × standard deviation.**

> **Example.** Maths 74 (mean 62, s.d. 8): (74 − 62) ÷ 8 = 1.5. English 63 (mean 55, s.d. 5): (63 − 55) ÷ 5 = 1.6 → **English** is the better relative performance.

### Exam questions

**[1ST0/2H June 2023 Q11(a)(b)]** Heights of seven-year-old boys: mean 121.7 cm, s.d. 5.3 cm. (a) Daniel's standardised score is 0. Write down his height. [1] (b) Syed's score is 1.4, Timur's is −1.6. How much taller is Syed? [3]

(a) **121.7 cm** B1. (b) 5.3 × (1.4 − (−1.6)) M2 = 5.3 × 3 = **15.9 cm** A1 (or 121.7 + 5.3 × 1.4 = 129.12 and 121.7 − 5.3 × 1.6 = 113.22).

**[1ST0/2H June 2023 Q6(d)–(f)]** 52 race times: 16 < t ≤ 20: 7; 20–24: 25; 24–28: 12; 28–32: 6; 32–36: 2. (d) Explain how the shape of the distribution can be used to compare mean and median. [2] (e) 1st decile 19 min, 9th decile 30 min: find the interdecile range. [1] (f) Find the class containing the 65th percentile. [1]

(d) **Positive skew** B1, so **mean > median** B1. (e) 30 − 19 = **11 minutes** B1. (f) 0.65 × 52 = 33.8th value; cf 7, 32, 44 → **24 < t ≤ 28** B1.

## 6. Planning an investigation and data problems
<!-- id: stats-r1-10 -->

### The statistical enquiry cycle

<svg viewBox="0 0 600 320" role="img" aria-label="The statistical enquiry cycle: plan, collect, process and represent, interpret and discuss" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<defs><marker id="ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
<rect x="205.0" y="16.0" width="190.0" height="68.0" fill="#2a7ab0" fill-opacity="0.12" stroke="currentColor" stroke-width="1.5"/>
<text x="300.0" y="38.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">1. Plan</text>
<text x="300.0" y="56.0" text-anchor="middle" font-size="12" fill="currentColor" >hypothesis, population,</text>
<text x="300.0" y="72.0" text-anchor="middle" font-size="12" fill="currentColor" >constraints, method</text>
<rect x="385.0" y="126.0" width="190.0" height="68.0" fill="#2a7ab0" fill-opacity="0.12" stroke="currentColor" stroke-width="1.5"/>
<text x="480.0" y="148.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">2. Collect data</text>
<text x="480.0" y="166.0" text-anchor="middle" font-size="12" fill="currentColor" >sample, questionnaire,</text>
<text x="480.0" y="182.0" text-anchor="middle" font-size="12" fill="currentColor" >experiment, clean data</text>
<rect x="205.0" y="236.0" width="190.0" height="68.0" fill="#2a7ab0" fill-opacity="0.12" stroke="currentColor" stroke-width="1.5"/>
<text x="300.0" y="258.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">3. Process &amp; represent</text>
<text x="300.0" y="276.0" text-anchor="middle" font-size="12" fill="currentColor" >tables, diagrams,</text>
<text x="300.0" y="292.0" text-anchor="middle" font-size="12" fill="currentColor" >averages, spread</text>
<rect x="25.0" y="126.0" width="190.0" height="68.0" fill="#2a7ab0" fill-opacity="0.12" stroke="currentColor" stroke-width="1.5"/>
<text x="120.0" y="148.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">4. Interpret &amp; discuss</text>
<text x="120.0" y="166.0" text-anchor="middle" font-size="12" fill="currentColor" >conclusion about the</text>
<text x="120.0" y="182.0" text-anchor="middle" font-size="12" fill="currentColor" >hypothesis, limitations</text>
<line x1="395" y1="60" x2="470" y2="124" stroke="currentColor" stroke-width="1.8" marker-end="url(#ah)"/>
<line x1="480" y1="196" x2="395" y2="262" stroke="currentColor" stroke-width="1.8" marker-end="url(#ah)"/>
<line x1="205" y1="262" x2="120" y2="196" stroke="currentColor" stroke-width="1.8" marker-end="url(#ah)"/>
<line x1="120" y1="124" x2="205" y2="60" stroke="currentColor" stroke-width="1.8" marker-end="url(#ah)"/>
<text x="300.0" y="165.0" text-anchor="middle" font-size="12" fill="currentColor" >refine the hypothesis</text>
<text x="300.0" y="181.0" text-anchor="middle" font-size="12" fill="currentColor" >and repeat if needed</text>
</svg>

*Plan → collect → process and represent → interpret; then refine the hypothesis and repeat.*

### Hypotheses

- A **statement** (not a question) that data can support or not, e.g. "The number of motorcycles first registered in the UK is decreasing over time."
- It identifies the variables to collect; say what data, from whom, and how they will be analysed (scatter diagram, compare medians).
- Conclusions say whether the data **support** the hypothesis – never "prove".

### Constraints and problems

| Constraint | Strategy |
|---|---|
| Time / cost | sample not census; online questionnaire; secondary data; cluster sampling |
| Ethical issues | consent, avoid harm, allow opt-out |
| Confidentiality | anonymous responses; store data securely |
| Access / no sampling frame | other frame, quota or opportunity sample |
| Non-response | reminders, incentives, interviews, larger initial sample |
| Unexpected outcomes | check data and method; refine hypothesis, repeat |

### Sources of data

- **Laboratory experiment**: controlled conditions; researcher changes the explanatory variable.
- **Field experiment**: real-world setting; some control but not all variables.
- **Natural experiment**: explanatory variable changes naturally (e.g. before/after a smoking ban); no control.
- **Simulation**: random numbers model a situation that is hard, slow or dangerous to observe (P(rain) = 0.4 → digits 0–3 = rain).
- **Observation**, **questionnaire/interview**, **secondary/reference** sources (acknowledge them).
- **Data collection sheet**: clear headings, tally and frequency columns, non-overlapping classes with units. **Pre-test**: trial run of an experiment.

### Reliability, validity and control

- **Reliability**: repeating gives similar results (larger samples, repeat measurements). **Validity**: the data measure what was intended.
- **Extraneous variable**: any variable other than the explanatory one that could affect the response (age, diet, time of day) – keep it constant or make groups similar.
- **Control group**: does not receive the treatment (may get a **placebo**), for comparison.
- **Matched pairs**: each person is paired with someone of similar characteristics (age, gender, fitness); one of each pair in each group, so differences are due to the treatment, not other variables.
- Allocate people to groups **at random**; same conditions for every group.

### Sensitive questions: random response

Each person privately uses a random device. Example: toss a coin – **heads: answer "Yes"; tails: answer truthfully**. Nobody knows which answers are true, so people are more honest.

> **Example.** 200 people, 116 "Yes". About 100 get heads and say Yes. Remaining 16 "Yes" come from about 100 truthful answers → estimate **16%**.

### Cleaning data

Before processing, deal with: missing data / non-response; incomplete responses; **incorrect formats** ("12 cm" in a number column, mixed date formats, £ or % symbols); **impossible values** (age 250 – check, correct or remove); **outliers** (error → correct/remove; genuine → keep).

### Exam questions

**[1ST0/1H June 2023 Q11(a)(b)]** A manager wants to know whether employees have dealt with personal errands at work in the last 6 months. (a) Why is the random response technique appropriate? [1] (b) His question: "Think of a number between 1 and 8. If you thought of an even number, tick box A. If odd, answer: Have you dealt with personal errands during your work day? Yes – tick A, No – tick B." Comment on its appropriateness. [2]

(a) It is a **sensitive** question – people may lie or not answer otherwise; random response makes them more likely to be truthful B1.
(b) **Not appropriate** B2, giving two of: the numbers are **not randomly generated** (people choose them); **no time frame** in the question; "personal errands" is **not defined**, so people may interpret it differently.

**[1ST0/2H June 2023 Q8(a)]** Explain what is meant by matched pairs in an experiment. [2]

Each person is paired with another person with **similar characteristics** (age, weight, memory…) B1, so that **other variables are controlled** B1.

## 7. Scatter diagrams and correlation
<!-- id: stats-r1-06 -->

### Correlation

- **Positive**: as x increases, y tends to increase. **Negative**: as x increases, y tends to decrease. **None**: no linear relationship. Strong = points close to a line.
- Explanatory variable on the **x-axis**, response on the **y-axis**.
- **Correlation does not imply causation**: a third variable may drive both (**spurious correlation**, e.g. ice-cream sales and drownings both rise with temperature).
- **Outliers** don't fit the pattern; they may be errors and can be ignored when drawing the line.

### Line of best fit and regression line y = a + bx

1. Plot the **double mean point** (x̄, ȳ).
2. Draw a straight line **through it**, following the trend, points balanced either side.
3. **b** = gradient = change in y ÷ change in x (two points far apart); **a** = y-intercept.

- Interpret **b**: "for each extra 1 unit of x, y increases by b on average". Interpret **a** (value of y when x = 0) only if x = 0 makes sense.
- **Interpolation** (within the data range) is reliable if correlation is strong; **extrapolation** (outside the range) is unreliable.

> **Example.** Mean point (6, 40); line also passes through (2, 22). b = (40 − 22) ÷ (6 − 2) = 4.5; 40 = a + 4.5 × 6 → a = 13: **y = 13 + 4.5x**. For x = 15 (data 1–10 hours): 80.5 – unreliable, extrapolation.

### Spearman's rank correlation coefficient

**rₛ = 1 − 6Σd² ÷ (n(n² − 1))** (given)

1. Rank each variable separately, the same way round for both.
2. d = difference in ranks; square; add.
3. Substitute; n = number of pairs. −1 ≤ rₛ ≤ 1 (otherwise recheck).

- +1: rankings agree exactly; −1: exactly reversed; 0: no agreement. Interpret in context ("the judges largely agreed").
- Use it for ranks (judges), or when the relationship is not linear but consistently increasing/decreasing.

### PMCC (Pearson's product moment correlation coefficient)

- r, from −1 to +1, measures **linear** correlation. Given by software – **interpret, never calculate**. Near 0 means no **linear** correlation (there may be a curve).
- Interpret in context: "r = −0.87: cars with higher mileage tend to have lower prices." Strength: compare distances from ±1 (−0.80 is stronger than 0.72).

<svg viewBox="0 0 600 295" role="img" aria-label="Two scatter diagrams comparing Spearman's coefficient and PMCC for linear and curved patterns" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<line x1="30.0" y1="220.0" x2="260.0" y2="220.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="30.0" y1="220.0" x2="30.0" y2="40.0" stroke="currentColor" stroke-width="1.5"/>
<text x="145.0" y="238.0" text-anchor="middle" font-size="12" fill="currentColor" >x</text>
<text x="20.0" y="130.0" text-anchor="middle" font-size="12" fill="currentColor" >y</text>
<line x1="49.0" y1="183.6" x2="57.0" y2="191.6" stroke="currentColor" stroke-width="1.8"/><line x1="49.0" y1="191.6" x2="57.0" y2="183.6" stroke="currentColor" stroke-width="1.8"/>
<line x1="72.0" y1="176.4" x2="80.0" y2="184.4" stroke="currentColor" stroke-width="1.8"/><line x1="72.0" y1="184.4" x2="80.0" y2="176.4" stroke="currentColor" stroke-width="1.8"/>
<line x1="95.0" y1="151.2" x2="103.0" y2="159.2" stroke="currentColor" stroke-width="1.8"/><line x1="95.0" y1="159.2" x2="103.0" y2="151.2" stroke="currentColor" stroke-width="1.8"/>
<line x1="118.0" y1="145.8" x2="126.0" y2="153.8" stroke="currentColor" stroke-width="1.8"/><line x1="118.0" y1="153.8" x2="126.0" y2="145.8" stroke="currentColor" stroke-width="1.8"/>
<line x1="141.0" y1="115.2" x2="149.0" y2="123.2" stroke="currentColor" stroke-width="1.8"/><line x1="141.0" y1="123.2" x2="149.0" y2="115.2" stroke="currentColor" stroke-width="1.8"/>
<line x1="164.0" y1="113.4" x2="172.0" y2="121.4" stroke="currentColor" stroke-width="1.8"/><line x1="164.0" y1="121.4" x2="172.0" y2="113.4" stroke="currentColor" stroke-width="1.8"/>
<line x1="187.0" y1="82.8" x2="195.0" y2="90.8" stroke="currentColor" stroke-width="1.8"/><line x1="187.0" y1="90.8" x2="195.0" y2="82.8" stroke="currentColor" stroke-width="1.8"/>
<line x1="210.0" y1="79.2" x2="218.0" y2="87.2" stroke="currentColor" stroke-width="1.8"/><line x1="210.0" y1="87.2" x2="218.0" y2="79.2" stroke="currentColor" stroke-width="1.8"/>
<line x1="233.0" y1="52.2" x2="241.0" y2="60.2" stroke="currentColor" stroke-width="1.8"/><line x1="233.0" y1="60.2" x2="241.0" y2="52.2" stroke="currentColor" stroke-width="1.8"/>
<text x="145.0" y="22.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">Linear, close to a line</text>
<text x="145.0" y="262.0" text-anchor="middle" font-size="13" fill="currentColor" >PMCC close to +1</text>
<text x="145.0" y="280.0" text-anchor="middle" font-size="13" fill="currentColor" >rₛ close to +1</text>
<line x1="330.0" y1="220.0" x2="560.0" y2="220.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="330.0" y1="220.0" x2="330.0" y2="40.0" stroke="currentColor" stroke-width="1.5"/>
<text x="445.0" y="238.0" text-anchor="middle" font-size="12" fill="currentColor" >x</text>
<text x="320.0" y="130.0" text-anchor="middle" font-size="12" fill="currentColor" >y</text>
<polyline points="341.5,205.2 343.8,205.0 346.1,204.7 348.4,204.4 350.7,204.1 353.0,203.8 355.3,203.4 357.6,203.0 359.9,202.6 362.2,202.1 364.5,201.6 366.8,201.0 369.1,200.4 371.4,199.8 373.7,199.1 376.0,198.4 378.3,197.7 380.6,196.9 382.9,196.1 385.2,195.2 387.5,194.3 389.8,193.4 392.1,192.5 394.4,191.5 396.7,190.5 399.0,189.4 401.3,188.3 403.6,187.2 405.9,186.0 408.2,184.8 410.5,183.5 412.8,182.3 415.1,181.0 417.4,179.6 419.7,178.2 422.0,176.8 424.3,175.3 426.6,173.8 428.9,172.3 431.2,170.8 433.5,169.1 435.8,167.5 438.1,165.8 440.4,164.1 442.7,162.4 445.0,160.6 447.3,158.8 449.6,156.9 451.9,155.0 454.2,153.1 456.5,151.2 458.8,149.2 461.1,147.1 463.4,145.0 465.7,142.9 468.0,140.8 470.3,138.6 472.6,136.4 474.9,134.2 477.2,131.9 479.5,129.5 481.8,127.2 484.1,124.8 486.4,122.4 488.7,119.9 491.0,117.4 493.3,114.9 495.6,112.3 497.9,109.7 500.2,107.0 502.5,104.4 504.8,101.6 507.1,98.9 509.4,96.1 511.7,93.3 514.0,90.4 516.3,87.5 518.6,84.6 520.9,81.6 523.2,78.6 525.5,75.6 527.8,72.5 530.1,69.4 532.4,66.2 534.7,63.0 537.0,59.8 539.3,56.5 541.6,53.2 543.9,49.9 546.2,46.6 548.5,43.1" fill="none" stroke="#2a7ab0" stroke-width="1.4" stroke-dasharray="4,3"/>
<line x1="349.0" y1="199.8" x2="357.0" y2="207.8" stroke="currentColor" stroke-width="1.8"/><line x1="349.0" y1="207.8" x2="357.0" y2="199.8" stroke="currentColor" stroke-width="1.8"/>
<line x1="372.0" y1="194.4" x2="380.0" y2="202.4" stroke="currentColor" stroke-width="1.8"/><line x1="372.0" y1="202.4" x2="380.0" y2="194.4" stroke="currentColor" stroke-width="1.8"/>
<line x1="395.0" y1="185.4" x2="403.0" y2="193.4" stroke="currentColor" stroke-width="1.8"/><line x1="395.0" y1="193.4" x2="403.0" y2="185.4" stroke="currentColor" stroke-width="1.8"/>
<line x1="418.0" y1="172.8" x2="426.0" y2="180.8" stroke="currentColor" stroke-width="1.8"/><line x1="418.0" y1="180.8" x2="426.0" y2="172.8" stroke="currentColor" stroke-width="1.8"/>
<line x1="441.0" y1="156.6" x2="449.0" y2="164.6" stroke="currentColor" stroke-width="1.8"/><line x1="441.0" y1="164.6" x2="449.0" y2="156.6" stroke="currentColor" stroke-width="1.8"/>
<line x1="464.0" y1="136.8" x2="472.0" y2="144.8" stroke="currentColor" stroke-width="1.8"/><line x1="464.0" y1="144.8" x2="472.0" y2="136.8" stroke="currentColor" stroke-width="1.8"/>
<line x1="487.0" y1="113.4" x2="495.0" y2="121.4" stroke="currentColor" stroke-width="1.8"/><line x1="487.0" y1="121.4" x2="495.0" y2="113.4" stroke="currentColor" stroke-width="1.8"/>
<line x1="510.0" y1="86.4" x2="518.0" y2="94.4" stroke="currentColor" stroke-width="1.8"/><line x1="510.0" y1="94.4" x2="518.0" y2="86.4" stroke="currentColor" stroke-width="1.8"/>
<line x1="533.0" y1="55.8" x2="541.0" y2="63.8" stroke="currentColor" stroke-width="1.8"/><line x1="533.0" y1="63.8" x2="541.0" y2="55.8" stroke="currentColor" stroke-width="1.8"/>
<text x="445.0" y="22.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">Curved, always increasing</text>
<text x="445.0" y="262.0" text-anchor="middle" font-size="13" fill="currentColor" >rₛ = +1 (ranks agree exactly)</text>
<text x="445.0" y="280.0" text-anchor="middle" font-size="13" fill="currentColor" >PMCC less than rₛ</text>
</svg>

*Curved but always increasing: ranks agree (rₛ = 1) but the points are not on a line, so PMCC < rₛ.*

### Exam questions

**[1ST0/1H June 2023 Q5(b)]** Ranks of 8 photography entries by two judges (Mrs John, Mr Nowak): A 3, 1; B 6, 6; C 2, 5; D 4, 3; E 7, 8; F 1, 4; G 8, 7; H 5, 2. Using suitable calculations, investigate the level of agreement between the judges. [5]

d = 2, 0, −3, 1, −1, −3, 1, 3 M1; Σd² = 34. rₛ = 1 − 6 × 34 ÷ (8 × (8² − 1)) M1 = **0.595** A1. Positive correlation B1, so the judges show (some) **agreement** B1.

**[1ST0/1H June 2023 Q10(a)]** Female timber rattlesnakes: y = −1236.54 + 19.61x (x = snout–vent length in cm, y = weight in g). Interpret 19.61 in context. [1]

For each **1 cm increase** in snout–vent length, the weight increases by **19.61 g** B1.

**[1ST0/2H June 2023 Q13(b)(d)]** (b) PMCC between income per person and life expectancy is 0.72. Interpret in context. [1] (d) PMCC between fertility rate and life expectancy is −0.80. Compare the strengths. [2]

(b) As income per person increases, life expectancy increases B1 ("positive correlation" alone is not enough). (d) The correlation between fertility rate and life expectancy is **stronger**, since −0.80 is closer to −1 than 0.72 is to 1 (0.80 > 0.72) B2.

## 8. Time series
<!-- id: stats-r1-07 -->

### Features

- Time on the horizontal axis; points joined by straight lines.
- **Trend**: general direction over time. **Seasonal variation**: a pattern repeating every year/cycle (e.g. highest in quarter 2). **Cyclic**: repeats over a longer, less regular period.

### Moving averages

- Smooth out seasonal variation to show the trend. Number of points = length of the cycle: **4-point** for quarters, 3-point for terms, 12-point for months.
- 1st 3-point MA = (v₁ + v₂ + v₃) ÷ 3, 2nd = (v₂ + v₃ + v₄) ÷ 3, …
- Plot each at the **middle** of its period: a 3-point MA above the middle value; a 4-point MA halfway between the 2nd and 3rd values.
- **Trend line**: straight line of best fit through the **moving averages** (not the data). Its gradient = average change per period.

### Seasonal variation and prediction

- **Seasonal variation = actual value − trend value** (moving average or trend line reading).
- **Mean seasonal variation** for a season = mean of all its seasonal variations.
- **Prediction = trend value (from the extended trend line) + mean seasonal variation.** Less reliable further ahead (extrapolation).

> **Example.** Termly sales (€): Y1 120, 90, 150; Y2 129, 96, 162; Y3 138, 102, 171.
> 3-point MAs: **120, 123, 125, 129, 132, 134, 137** (first plotted at Y1 T2).
> Seasonal variations (actual − MA): T1: 4, 4 → mean **4**; T2: −30, −33, −35 → mean **−32.7**; T3: 27, 30 → mean **28.5**.
> Trend rises (137 − 120) ÷ 6 ≈ €2.83 per term. Y4 T1 is 2 terms after Y3 T2: 137 + 2 × 2.83 ≈ 142.7; + 4 → **≈ €147**.

<svg viewBox="0 0 600 350" role="img" aria-label="Time series of termly sales with 3-point moving averages and a trend line" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<line x1="80.0" y1="300.0" x2="560.0" y2="300.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="246.0" x2="560.0" y2="246.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="192.0" x2="560.0" y2="192.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="138.0" x2="560.0" y2="138.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="84.0" x2="560.0" y2="84.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="30.0" x2="560.0" y2="30.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="300.0" x2="560.0" y2="300.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="80.0" y1="300.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="75.0" y1="300.0" x2="80.0" y2="300.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="304.0" text-anchor="end" font-size="13" fill="currentColor" >80</text>
<line x1="75.0" y1="246.0" x2="80.0" y2="246.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="250.0" text-anchor="end" font-size="13" fill="currentColor" >100</text>
<line x1="75.0" y1="192.0" x2="80.0" y2="192.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="196.0" text-anchor="end" font-size="13" fill="currentColor" >120</text>
<line x1="75.0" y1="138.0" x2="80.0" y2="138.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="142.0" text-anchor="end" font-size="13" fill="currentColor" >140</text>
<line x1="75.0" y1="84.0" x2="80.0" y2="84.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="88.0" text-anchor="end" font-size="13" fill="currentColor" >160</text>
<line x1="75.0" y1="30.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="34.0" text-anchor="end" font-size="13" fill="currentColor" >180</text>
<text x="320.0" y="338.0" text-anchor="middle" font-size="13" fill="currentColor" ></text>
<text x="0.0" y="0.0" text-anchor="middle" font-size="13" fill="currentColor" transform="translate(35,165) rotate(-90)">Sales (€)</text>
<line x1="104.0" y1="300.0" x2="104.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="104.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >T1</text>
<line x1="152.0" y1="300.0" x2="152.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="152.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >T2</text>
<line x1="200.0" y1="300.0" x2="200.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="200.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >T3</text>
<line x1="248.0" y1="300.0" x2="248.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="248.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >T1</text>
<line x1="296.0" y1="300.0" x2="296.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="296.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >T2</text>
<line x1="344.0" y1="300.0" x2="344.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="344.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >T3</text>
<line x1="392.0" y1="300.0" x2="392.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="392.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >T1</text>
<line x1="440.0" y1="300.0" x2="440.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="440.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >T2</text>
<line x1="488.0" y1="300.0" x2="488.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="488.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >T3</text>
<line x1="536.0" y1="300.0" x2="536.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="536.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >T1</text>
<text x="152.0" y="338.0" text-anchor="middle" font-size="12" fill="currentColor" >Year 1</text>
<text x="296.0" y="338.0" text-anchor="middle" font-size="12" fill="currentColor" >Year 2</text>
<text x="440.0" y="338.0" text-anchor="middle" font-size="12" fill="currentColor" >Year 3</text>
<text x="536.0" y="338.0" text-anchor="middle" font-size="12" fill="currentColor" >Year 4</text>
<polyline points="104.0,192.0 152.0,273.0 200.0,111.0 248.0,167.7 296.0,256.8 344.0,78.6 392.0,143.4 440.0,240.6 488.0,54.3" fill="none" stroke="currentColor" stroke-width="1.6"/>
<circle cx="104.0" cy="192.0" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="152.0" cy="273.0" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="200.0" cy="111.0" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="248.0" cy="167.7" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="296.0" cy="256.8" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="344.0" cy="78.6" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="392.0" cy="143.4" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="440.0" cy="240.6" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="488.0" cy="54.3" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<line x1="147.5" y1="187.5" x2="156.5" y2="196.5" stroke="#d1495b" stroke-width="1.8"/><line x1="147.5" y1="196.5" x2="156.5" y2="187.5" stroke="#d1495b" stroke-width="1.8"/>
<line x1="195.5" y1="179.4" x2="204.5" y2="188.4" stroke="#d1495b" stroke-width="1.8"/><line x1="195.5" y1="188.4" x2="204.5" y2="179.4" stroke="#d1495b" stroke-width="1.8"/>
<line x1="243.5" y1="174.0" x2="252.5" y2="183.0" stroke="#d1495b" stroke-width="1.8"/><line x1="243.5" y1="183.0" x2="252.5" y2="174.0" stroke="#d1495b" stroke-width="1.8"/>
<line x1="291.5" y1="163.2" x2="300.5" y2="172.2" stroke="#d1495b" stroke-width="1.8"/><line x1="291.5" y1="172.2" x2="300.5" y2="163.2" stroke="#d1495b" stroke-width="1.8"/>
<line x1="339.5" y1="155.1" x2="348.5" y2="164.1" stroke="#d1495b" stroke-width="1.8"/><line x1="339.5" y1="164.1" x2="348.5" y2="155.1" stroke="#d1495b" stroke-width="1.8"/>
<line x1="387.5" y1="149.7" x2="396.5" y2="158.7" stroke="#d1495b" stroke-width="1.8"/><line x1="387.5" y1="158.7" x2="396.5" y2="149.7" stroke="#d1495b" stroke-width="1.8"/>
<line x1="435.5" y1="141.6" x2="444.5" y2="150.6" stroke="#d1495b" stroke-width="1.8"/><line x1="435.5" y1="150.6" x2="444.5" y2="141.6" stroke="#d1495b" stroke-width="1.8"/>
<line x1="104.0" y1="199.7" x2="536.0" y2="130.3" stroke="#2a7ab0" stroke-width="2" stroke-dasharray="7,4"/>
<circle cx="104.0" cy="42.2" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<text x="113.6" y="46.2" text-anchor="start" font-size="12" fill="currentColor" >actual sales</text>
<line x1="195.5" y1="37.7" x2="204.5" y2="46.7" stroke="#d1495b" stroke-width="1.8"/><line x1="195.5" y1="46.7" x2="204.5" y2="37.7" stroke="#d1495b" stroke-width="1.8"/>
<text x="209.6" y="46.2" text-anchor="start" font-size="12" fill="#d1495b" >3-point moving averages</text>
<line x1="96.8" y1="63.8" x2="111.2" y2="63.8" stroke="#2a7ab0" stroke-width="2" stroke-dasharray="5,3"/>
<text x="113.6" y="67.8" text-anchor="start" font-size="12" fill="#2a7ab0" >trend line</text>
</svg>

*Actual termly sales, 3-point moving averages at the middle term, and the trend line through them.*

### Exam questions

**[1ST0/1H June 2023 Q3(c)]** Claire uses 4-point moving averages for quarterly motorcycle registrations. Explain why this is appropriate. [1]

The pattern repeats every **four quarters**, so 4-point moving averages remove the seasonal variation and show the trend B1.

**[Practice]** Quarterly values: 42, 58, 65, 35, 46, 62. Calculate the 4-point moving averages and say where to plot the first. [3]

(42 + 58 + 65 + 35) ÷ 4 = **50** M1; then **51** and **52** A1. Plot the first halfway between Q2 and Q3 of the first year B1.

## 9. Probability
<!-- id: stats-r1-09 -->

### Basics

- P(event) = favourable outcomes ÷ total equally likely outcomes; 0 ≤ P ≤ 1 (fraction, decimal or %). P(A′) = 1 − P(A).
- **Relative frequency** = times event occurs ÷ number of trials; a better estimate with **more trials**.
- **Expected frequency** = P × number of trials.
- **Bias**: compare observed with expected frequencies, taking the number of trials into account (600 rolls, 160 sixes vs expected 100 → biased).
- **Sample space**: list all outcomes systematically (two dice: 36; three coins: 8).

### Risk

- **Absolute risk** = probability in one group. **Relative risk** = risk in group A ÷ risk in group B (> 1: more likely in A). Express as expected frequencies ("2 in every 100 people").

### Rules

| | Meaning | Rule |
|---|---|---|
| **Mutually exclusive** | cannot both happen | P(A ∪ B) = P(A) + P(B) |
| **Independent** | one doesn't affect the other | P(A ∩ B) = P(A) × P(B); P(A \| B) = P(A) |
| **Exhaustive** | cover all outcomes | probabilities add to 1 |

- **Addition law** (always): P(A ∪ B) = P(A) + P(B) − P(A ∩ B).
- **Conditional**: **P(A | B) = P(A ∩ B) ÷ P(B)** (not given).
- **Test independence**: compare P(A) × P(B) with P(A ∩ B), then conclude.

> **Example.** P(A) = 0.4, P(B) = 0.5, P(A ∩ B) = 0.2. P(A ∪ B) = 0.7; 0.4 × 0.5 = 0.2 = P(A ∩ B) → independent; P(A | B) = 0.2 ÷ 0.5 = 0.4.

### Venn and tree diagrams

- **Venn**: fill the intersection first, then "A only" = P(A) − P(A ∩ B), then outside; the total is 1 (or n). Three sets: 8 regions, start from the centre. For P(A | B) the denominator is all of circle B.
- **Tree**: each set of branches adds to 1; **multiply along**, **add between** paths. Without replacement, second-stage probabilities change. Reverse conditional: P(first | second) = one path ÷ sum of all paths giving the second outcome.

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

*X makes 60% of items, 3% faulty; Y 40%, 5% faulty. P(faulty) = 0.018 + 0.020 = 0.038; P(X | faulty) = 0.018 ÷ 0.038 = 0.474.*

### Exam questions

**[1ST0/1H June 2023 Q8]** 18% of drivers had advanced training; 16% of these exceeded the speed limit last month. 26% of drivers without advanced training exceeded it. (a) Complete the tree diagram. [1] (b) Find P(Advanced driver | Not exceeded speed limit). [2] (c)(i) Calculate the relative risk of exceeding the speed limit for not-advanced compared with advanced drivers, and (ii) interpret it. [2, 1]

(a) Not advanced 0.82; then exceeded 0.26, not exceeded 0.74 B1.
(b) 0.18 × 0.84 ÷ (0.18 × 0.84 + 0.82 × 0.74) = 0.1512 ÷ 0.758 M1 = **0.20** A1.
(c)(i) 0.26 ÷ 0.16 M1 = **1.625** A1. (ii) The risk of exceeding the speed limit for a driver without advanced training is **1.625 times** the risk for an advanced driver B1.

**[1ST0/2H June 2023 Q1(a)]** Of 60 people: 17 visited both France and Spain, 23 visited Spain only, 33 visited France. Draw a Venn diagram. [5]

Two intersecting circles M1; 17 in the intersection, 23 Spain only A1; France only 33 − 17 = **16** M1; neither 60 − (16 + 17 + 23) = **4** M1; fully labelled A1.

## 10. Binomial distribution
<!-- id: stats-r1-11 -->

### Conditions: X ~ B(n, p)

X = number of successes is binomial if there is: a **fixed number of trials** n; **two outcomes** per trial; a **constant probability** p of success; **independent** trials.

Not binomial: drawing without replacement (p changes); counting trials until the first success (n not fixed).

### Probabilities

**P(X = r) = ⁿCᵣ × pʳ × (1 − p)ⁿ⁻ʳ** (not given)

- ⁿCᵣ = number of orders: calculator nCr key or Pascal's triangle (n = 4: 1 4 6 4 1; n = 5: 1 5 10 10 5 1).
- Several values: add, e.g. P(X ≤ 1) = P(0) + P(1). **At least one**: P(X ≥ 1) = 1 − (1 − p)ⁿ. "More than 2" = X ≥ 3; "at most 2" = X ≤ 2.
- **Mean = np**. Shape: p = 0.5 symmetrical; p < 0.5 positive skew; p > 0.5 negative skew.

> **Example.** Fair dice rolled 4 times, X = number of sixes ~ B(4, 1/6). P(X = 2) = 6 × (1/6)² × (5/6)² = **0.116**. P(X ≥ 1) = 1 − (5/6)⁴ = **0.518**. Mean = 4 × 1/6 = **0.667**.

### Observed vs expected

Expected frequency of r successes in N repetitions = **N × P(X = r)**. Close to observed → model fits; very different → model unsuitable or bias. Say which values are higher/lower than expected.

> **Example.** 200 families with 3 children, B(3, 0.5): probabilities 1/8, 3/8, 3/8, 1/8 → expected 25, 75, 75, 25 girls. Observed 30, 70, 72, 28 – close, so the model fits.

### Exam questions

**[1ST0/2H June 2023 Q12]** A bag has red, blue and white counters in proportions p, 3p and ½. Salome selects a counter, records its colour and replaces it, 5 times in all. She says P(exactly 1 red) > P(exactly 2 blue). (a) Use binomial distributions to determine if she is correct. [6] (b) Assess the appropriateness of a binomial model for the number of reds. [3] (c) Malena selects with replacement until she gets a red, recording the number of selections. Assess using a binomial model. [1]

(a) p + 3p = ½ M1 → p = 1/8, 3p = 3/8 A1. Red ~ B(5, 1/8): P(X = 1) = 5 × (1/8) × (7/8)⁴ M1 = 0.366. Blue ~ B(5, 3/8): P(Y = 2) = 10 × (3/8)² × (5/8)³ M1 = 0.343 A1. 0.366 > 0.343, so **Salome is correct** A1.
(b) Fixed number of trials (5); constant probability (replaced); two outcomes (red / not red); independent trials B1 B1 – **so appropriate** B1. (Not appropriate if the counter is replaced at the top/bag not mixed.)
(c) **Not suitable** – there is **not a fixed number of trials** B1.

## 11. Normal distribution and quality assurance
<!-- id: stats-r1-12 -->

### The normal distribution N(μ, σ²)

<svg viewBox="0 0 600 345" role="img" aria-label="Normal distribution curve with the 68%, 95% and 99.7% ranges marked" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<defs><marker id="ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
<line x1="30.0" y1="220.0" x2="570.0" y2="220.0" stroke="currentColor" stroke-width="1.5"/>
<polygon points="225.0,220.0 225.0,116.9 228.8,111.7 232.5,106.6 236.2,101.5 240.0,96.6 243.8,91.7 247.5,86.9 251.2,82.4 255.0,78.0 258.8,73.9 262.5,70.0 266.2,66.4 270.0,63.1 273.8,60.1 277.5,57.5 281.2,55.2 285.0,53.4 288.8,51.9 292.5,50.8 296.2,50.2 300.0,50.0 303.8,50.2 307.5,50.8 311.2,51.9 315.0,53.4 318.8,55.2 322.5,57.5 326.2,60.1 330.0,63.1 333.8,66.4 337.5,70.0 341.2,73.9 345.0,78.0 348.8,82.4 352.5,86.9 356.2,91.7 360.0,96.6 363.8,101.5 367.5,106.6 371.2,111.7 375.0,116.9 375.0,220.0" fill="#2a7ab0" fill-opacity="0.25" stroke="none"/>
<polyline points="15.0,219.9 18.8,219.8 22.5,219.8 26.2,219.8 30.0,219.7 33.8,219.7 37.5,219.6 41.2,219.6 45.0,219.5 48.8,219.4 52.5,219.3 56.2,219.1 60.0,219.0 63.8,218.8 67.5,218.6 71.2,218.4 75.0,218.1 78.8,217.8 82.5,217.5 86.2,217.1 90.0,216.6 93.8,216.1 97.5,215.6 101.2,214.9 105.0,214.2 108.8,213.4 112.5,212.5 116.2,211.5 120.0,210.5 123.8,209.3 127.5,207.9 131.2,206.5 135.0,204.9 138.8,203.1 142.5,201.3 146.2,199.2 150.0,197.0 153.8,194.6 157.5,192.0 161.2,189.3 165.0,186.4 168.8,183.2 172.5,179.9 176.2,176.4 180.0,172.7 183.8,168.9 187.5,164.8 191.2,160.6 195.0,156.2 198.8,151.7 202.5,147.0 206.2,142.2 210.0,137.3 213.8,132.2 217.5,127.2 221.2,122.0 225.0,116.9 228.8,111.7 232.5,106.6 236.2,101.5 240.0,96.6 243.8,91.7 247.5,86.9 251.2,82.4 255.0,78.0 258.8,73.9 262.5,70.0 266.2,66.4 270.0,63.1 273.8,60.1 277.5,57.5 281.2,55.2 285.0,53.4 288.8,51.9 292.5,50.8 296.2,50.2 300.0,50.0 303.8,50.2 307.5,50.8 311.2,51.9 315.0,53.4 318.8,55.2 322.5,57.5 326.2,60.1 330.0,63.1 333.8,66.4 337.5,70.0 341.2,73.9 345.0,78.0 348.8,82.4 352.5,86.9 356.2,91.7 360.0,96.6 363.8,101.5 367.5,106.6 371.2,111.7 375.0,116.9 378.8,122.0 382.5,127.2 386.2,132.2 390.0,137.3 393.8,142.2 397.5,147.0 401.2,151.7 405.0,156.2 408.8,160.6 412.5,164.8 416.2,168.9 420.0,172.7 423.8,176.4 427.5,179.9 431.2,183.2 435.0,186.4 438.8,189.3 442.5,192.0 446.2,194.6 450.0,197.0 453.8,199.2 457.5,201.3 461.2,203.1 465.0,204.9 468.8,206.5 472.5,207.9 476.2,209.3 480.0,210.5 483.8,211.5 487.5,212.5 491.2,213.4 495.0,214.2 498.8,214.9 502.5,215.6 506.2,216.1 510.0,216.6 513.8,217.1 517.5,217.5 521.2,217.8 525.0,218.1 528.8,218.4 532.5,218.6 536.2,218.8 540.0,219.0 543.8,219.1 547.5,219.3 551.2,219.4 555.0,219.5 558.8,219.6 562.5,219.6 566.2,219.7 570.0,219.7 573.8,219.8 577.5,219.8 581.2,219.8 585.0,219.9" fill="none" stroke="currentColor" stroke-width="2.2"/>
<line x1="75.0" y1="220.0" x2="75.0" y2="218.1" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3"/>
<text x="75.0" y="238.0" text-anchor="middle" font-size="12" fill="currentColor" >μ − 3σ</text>
<line x1="150.0" y1="220.0" x2="150.0" y2="197.0" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3"/>
<text x="150.0" y="238.0" text-anchor="middle" font-size="12" fill="currentColor" >μ − 2σ</text>
<line x1="225.0" y1="220.0" x2="225.0" y2="116.9" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3"/>
<text x="225.0" y="238.0" text-anchor="middle" font-size="12" fill="currentColor" >μ − σ</text>
<line x1="300.0" y1="220.0" x2="300.0" y2="50.0" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3"/>
<text x="300.0" y="238.0" text-anchor="middle" font-size="12" fill="currentColor" >μ</text>
<line x1="375.0" y1="220.0" x2="375.0" y2="116.9" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3"/>
<text x="375.0" y="238.0" text-anchor="middle" font-size="12" fill="currentColor" >μ + σ</text>
<line x1="450.0" y1="220.0" x2="450.0" y2="197.0" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3"/>
<text x="450.0" y="238.0" text-anchor="middle" font-size="12" fill="currentColor" >μ + 2σ</text>
<line x1="525.0" y1="220.0" x2="525.0" y2="218.1" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3"/>
<text x="525.0" y="238.0" text-anchor="middle" font-size="12" fill="currentColor" >μ + 3σ</text>
<line x1="225" y1="262" x2="375" y2="262" stroke="currentColor" stroke-width="1.3" marker-start="url(#ah)" marker-end="url(#ah)"/>
<text x="300.0" y="256.0" text-anchor="middle" font-size="13" fill="currentColor" >about 68% within 1σ</text>
<line x1="150" y1="296" x2="450" y2="296" stroke="currentColor" stroke-width="1.3" marker-start="url(#ah)" marker-end="url(#ah)"/>
<text x="300.0" y="290.0" text-anchor="middle" font-size="13" fill="currentColor" >about 95% within 2σ</text>
<line x1="75" y1="330" x2="525" y2="330" stroke="currentColor" stroke-width="1.3" marker-start="url(#ah)" marker-end="url(#ah)"/>
<text x="300.0" y="324.0" text-anchor="middle" font-size="13" fill="currentColor" >almost all (99.7%) within 3σ</text>
<text x="306.0" y="40.0" text-anchor="start" font-size="12" fill="currentColor" >mean = median = mode</text>
</svg>

*Normal curve: symmetrical about μ; about 68% within 1σ, 95% within 2σ, 99.7% within 3σ.*

- Continuous data; symmetrical, **bell-shaped**; mean = median = mode. N(150, 12²): mean 150, s.d. 12.
- **Suitable model** if data are continuous, histogram roughly symmetrical and bell-shaped, mean ≈ median ≈ mode, and about 68%/95%/99.7% of values lie within 1/2/3 s.d. of the mean (skew ≈ 0). Not for skewed data such as incomes.

| Interval | % of values |
|---|---|
| μ ± σ | about 68% |
| μ ± 2σ | about 95% |
| μ ± 3σ | almost all (99.7%) |

- Halving: μ to μ + σ 34%; above μ + σ **16%**; above μ + 2σ **2.5%**; above μ + 3σ ≈ 0.15%.
- Outside μ ± 3σ → very unusual (outlier). Standardised score z = (x − μ) ÷ σ; about 95% of z lie between −2 and 2.
- Larger μ shifts the curve right; larger σ makes it lower and wider.

> **Example.** Apples N(150, 12²): middle 95% is 150 ± 24 = **126 to 174 g**; heavier than 162 g (μ + σ): **16%**; 190 g > μ + 3σ = 186 → very unusual. Heights N(165, 8²), 400 students: 181 = μ + 2σ → 2.5% × 400 = **10** taller.

### Quality assurance and control charts

- Samples are taken at regular intervals and the sample **mean** (or median/range) plotted.
- **Sample means vary less than individual values** (highs and lows cancel), so the s.d. of sample means is smaller than the population s.d.
- **Target line** at the expected value. **Warning lines** at target ± 2 × (s.d. of sample means) – about 1 in 20 means fall outside by chance. **Action lines** at target ± 3 × (s.d.).

| Sample mean | Action |
|---|---|
| between warning lines | in control – continue |
| between warning and action lines | **take another sample immediately**; if also outside the warning lines, stop and adjust |
| outside an action line | **stop and adjust/reset** the machine |

- Range charts work the same way: a range above the upper action line means the process is too **variable**. Several means drifting towards a warning line suggest the machine is drifting.

<svg viewBox="0 0 600 340" role="img" aria-label="Control chart for sample means with target line, warning lines and action lines" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<line x1="80.0" y1="280.0" x2="450.0" y2="280.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="80.0" y1="280.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="75.0" y1="280.0" x2="80.0" y2="280.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="284.0" text-anchor="end" font-size="13" fill="currentColor" >492</text>
<line x1="75.0" y1="248.8" x2="80.0" y2="248.8" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="252.8" text-anchor="end" font-size="13" fill="currentColor" >494</text>
<line x1="75.0" y1="217.5" x2="80.0" y2="217.5" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="221.5" text-anchor="end" font-size="13" fill="currentColor" >496</text>
<line x1="75.0" y1="186.2" x2="80.0" y2="186.2" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="190.2" text-anchor="end" font-size="13" fill="currentColor" >498</text>
<line x1="75.0" y1="155.0" x2="80.0" y2="155.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="159.0" text-anchor="end" font-size="13" fill="currentColor" >500</text>
<line x1="75.0" y1="123.8" x2="80.0" y2="123.8" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="127.8" text-anchor="end" font-size="13" fill="currentColor" >502</text>
<line x1="75.0" y1="92.5" x2="80.0" y2="92.5" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="96.5" text-anchor="end" font-size="13" fill="currentColor" >504</text>
<line x1="75.0" y1="61.2" x2="80.0" y2="61.2" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="65.2" text-anchor="end" font-size="13" fill="currentColor" >506</text>
<line x1="75.0" y1="30.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="34.0" text-anchor="end" font-size="13" fill="currentColor" >508</text>
<text x="265.0" y="318.0" text-anchor="middle" font-size="13" fill="currentColor" >Sample number</text>
<text x="0.0" y="0.0" text-anchor="middle" font-size="13" fill="currentColor" transform="translate(35,155) rotate(-90)">Sample mean (g)</text>
<line x1="110.8" y1="280.0" x2="110.8" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="110.8" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >1</text>
<line x1="141.7" y1="280.0" x2="141.7" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="141.7" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >2</text>
<line x1="172.5" y1="280.0" x2="172.5" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="172.5" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >3</text>
<line x1="203.3" y1="280.0" x2="203.3" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="203.3" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >4</text>
<line x1="234.2" y1="280.0" x2="234.2" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="234.2" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >5</text>
<line x1="265.0" y1="280.0" x2="265.0" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="265.0" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >6</text>
<line x1="295.8" y1="280.0" x2="295.8" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="295.8" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >7</text>
<line x1="326.7" y1="280.0" x2="326.7" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="326.7" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >8</text>
<line x1="357.5" y1="280.0" x2="357.5" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="357.5" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >9</text>
<line x1="388.3" y1="280.0" x2="388.3" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="388.3" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >10</text>
<line x1="419.2" y1="280.0" x2="419.2" y2="285.0" stroke="currentColor" stroke-width="1.5"/>
<text x="419.2" y="299.0" text-anchor="middle" font-size="12" fill="currentColor" >11</text>
<line x1="80.0" y1="61.2" x2="450.0" y2="61.2" stroke="#d1495b" stroke-width="1.6"/>
<text x="456.0" y="65.2" text-anchor="start" font-size="12" fill="#d1495b" >upper action 506</text>
<line x1="80.0" y1="92.5" x2="450.0" y2="92.5" stroke="#2a7ab0" stroke-width="1.6" stroke-dasharray="6,4"/>
<text x="456.0" y="96.5" text-anchor="start" font-size="12" fill="#2a7ab0" >upper warning 504</text>
<line x1="80.0" y1="155.0" x2="450.0" y2="155.0" stroke="currentColor" stroke-width="1.6"/>
<text x="456.0" y="159.0" text-anchor="start" font-size="12" fill="currentColor" >target 500</text>
<line x1="80.0" y1="217.5" x2="450.0" y2="217.5" stroke="#2a7ab0" stroke-width="1.6" stroke-dasharray="6,4"/>
<text x="456.0" y="221.5" text-anchor="start" font-size="12" fill="#2a7ab0" >lower warning 496</text>
<line x1="80.0" y1="248.8" x2="450.0" y2="248.8" stroke="#d1495b" stroke-width="1.6"/>
<text x="456.0" y="252.8" text-anchor="start" font-size="12" fill="#d1495b" >lower action 494</text>
<polyline points="110.8,145.6 141.7,172.2 172.5,128.4 203.3,167.5 234.2,119.1 265.0,148.8 295.8,84.7 326.7,130.0 357.5,109.7 388.3,83.1 419.2,51.9" fill="none" stroke="currentColor" stroke-width="1.4"/>
<circle cx="110.8" cy="145.6" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="141.7" cy="172.2" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="172.5" cy="128.4" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="203.3" cy="167.5" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="234.2" cy="119.1" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="265.0" cy="148.8" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="295.8" cy="84.7" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="326.7" cy="130.0" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="357.5" cy="109.7" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="388.3" cy="83.1" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<circle cx="419.2" cy="51.9" r="3.5" fill="currentColor" stroke="none" stroke-width="1.5"/>
<text x="295.8" y="74.7" text-anchor="middle" font-size="12" fill="currentColor" font-weight="bold">7</text>
<text x="419.2" y="42.9" text-anchor="middle" font-size="12" fill="currentColor" font-weight="bold">11</text>
</svg>

*Control chart for 500 g bags: s.d. of sample means 2 g, so warning lines 496/504 g and action lines 494/506 g.*

### Exam questions

**[1ST0/2H June 2023 Q10]** Bolts have target diameter 16.4 mm; samples of 4 are taken. Control chart lines: upper action 16.7, upper warning 16.6, lower warning 16.2, lower action 16.1. Sample 3 bolts: 16.6, 16.6, 16.7, 16.8 (mean 16.675). Sample 4 bolts: 16.8, 16.3, 16.8, 16.7. Complete the report: target sample standard deviation, sample 4 mean, and the action for samples 3 and 4. [5]

Standard deviation = **0.1** (warning lines are 2 × 0.1 from the target) B1. Sample 4 mean = 66.6 ÷ 4 = **16.65** B1, plotted at (4, 16.65) B1. Sample 3 is between the warning and action lines: **take another sample** B1. Sample 4 is again between the upper warning and action lines: **stop/reset/adjust the machine** B1.

**[1ST0/2H June 2023 Q11(c)]** Boys' heights have mean 121.7 cm and s.d. 5.3 cm. Tarik wants the standardised score for the **mean of a sample of 4 boys**. Discuss whether it is appropriate to use (i) 121.7 as the mean, (ii) 5.3 as the standard deviation. [2, 2]

(i) **Appropriate** – the sample mean will be approximately the same as the population mean B2. (ii) **Not appropriate** – the spread of sample means is **smaller** than that of individual values B2.

**[1ST0/1H June 2023 Q10(c)]** How could a histogram, and averages and the standard deviation, be used to check whether a normal model is suitable for snake weights? [1, 2]

Histogram: check for a symmetrical **bell shape** B1. Check that mean, median and mode are (approximately) equal B1; check that about 68% / 95% / almost all of the data lie within 1 / 2 / 3 standard deviations of the mean (or that the skewness ≈ 0) B1.
