# Normal distribution and quality assurance

> **In the exam:** Higher tier, most series. Normal distribution (3–6 marks): state its features, decide whether a normal model is suitable, use the 68% / 95% / 99.7% facts to find a percentage or an interval, spot an unusual value, link to standardised scores. Quality assurance (4–6 marks): calculate warning and action limits, plot sample means on a control chart, and say what action to take for a given sample. No normal tables are used.

## What you need to know

- The features of a normal distribution N(μ, σ²): continuous, symmetrical, bell-shaped, mean = median = mode.
- The conditions that make a normal model suitable.
- About 68% of values lie within 1 standard deviation of the mean, about 95% within 2 and almost all (99.7%) within 3; values more than 3 standard deviations from the mean are very unusual.
- Using these facts with standardised scores to estimate percentages and frequencies.
- Sample means are less spread out than individual values.
- Control charts for the sample mean, median or range; warning lines at ±2 and action lines at ±3 standard deviations (of the sample means) from the target; the action to take for each.

## Notes

### The normal distribution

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

*A normal curve: symmetrical about μ, with the shaded middle 68% between μ − σ and μ + σ.*

- Notation **N(μ, σ²)**: mean μ, standard deviation σ (σ² is the variance). Example: N(150, 12²) has mean 150 and standard deviation 12.
- **Features:** continuous data; symmetrical, bell-shaped curve; mean = median = mode at the centre; most values close to the mean, fewer further away.
- **When is a normal model suitable?** The data are continuous (e.g. heights, masses, times), roughly symmetrical and bell-shaped, and mean, median and mode are approximately equal. Not suitable for clearly skewed data (e.g. incomes).

| Interval | Percentage of values |
|---|---|
| μ − σ to μ + σ | about 68% (just over two thirds) |
| μ − 2σ to μ + 2σ | about 95% |
| μ − 3σ to μ + 3σ | almost all (99.7%) |

Because the curve is symmetrical, split these in half:
- μ to μ + σ: 34%; μ + σ to μ + 2σ: 13.5%; μ to μ + 2σ: 47.5%.
- Above μ + σ: 16%; above μ + 2σ: 2.5%; above μ + 3σ: almost none (0.15%).

**Unusual values:** a value more than 3σ from the mean (outside μ ± 3σ) is very unusual — treat it as an outlier.

**Link to standardised scores:** standardised score z = (x − μ) ÷ σ. For normal data, about 95% of standardised scores are between −2 and 2, so z = 2 is in the top 2.5%.

**Comparing two normal distributions:** a larger μ moves the curve to the right; a larger σ makes it lower and wider (same total area).

### Quality assurance

- In a factory, items (e.g. bags of sugar) are checked by taking **samples** at regular intervals and calculating the sample **mean** (or median, or range).
- **Sample means are more closely distributed than individual values**: large and small values within a sample cancel out. Example: the mean heights of each class in a school vary less than the heights of all the students.

### Control charts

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

*Control chart for 500 g bags: target 500 g, standard deviation of the sample means 2 g.*

- **Target line** at the expected value (e.g. 500 g).
- **Warning lines** at target ± 2 × (standard deviation of the sample means). About **1 in 20** sample means lie outside them by chance.
- **Action lines** at target ± 3 × (standard deviation of the sample means). Almost all sample means lie inside them.
- The question gives you the standard deviation to use (or the limits themselves).

| Sample mean | Action |
|---|---|
| between the warning lines | process is in control — continue |
| between a warning line and an action line | take **another sample immediately**; if that is also outside the warning lines, stop and adjust; if it is back inside, continue |
| outside an action line | **stop** the process and adjust (reset) the machine |

- **Range (or median) charts** work the same way with the limits given. A sample range above the upper action line means the machine has become too **variable**, even if the mean is on target.
- Also look for **trends**: several means in a row drifting towards one warning line suggest the machine is drifting and should be checked.

## Key terms and definitions

| Term | Definition |
|---|---|
| Normal distribution | A continuous, symmetrical, bell-shaped distribution with mean = median = mode |
| N(μ, σ²) | Notation for a normal distribution with mean μ and standard deviation σ |
| Control chart | A chart on which sample statistics (mean, median or range) are plotted in order to monitor a process |
| Target value | The value the process should produce on average |
| Warning lines | Lines at target ± 2 standard deviations of the sample means |
| Action lines | Lines at target ± 3 standard deviations of the sample means |

## Worked examples

**1.** The masses of apples are normally distributed with mean 150 g and standard deviation 12 g.
(a) Find the interval that contains the middle 95% of masses. [2] (b) Estimate the percentage of apples heavier than 162 g. [1] (c) An apple has a mass of 190 g. Comment. [2]

(a) 150 ± 2 × 12 M1 → **126 g to 174 g** A1
(b) 162 = μ + σ → **16%** B1
(c) μ + 3σ = 186 M1; 190 > 186, so it is **very unusual** (an outlier) — check it was weighed correctly A1

**2.** The heights of 400 students are modelled by N(165, 8²). Estimate how many students are taller than 181 cm. [2]

181 = 165 + 2 × 8, so 2.5% are taller M1; 0.025 × 400 = **10 students** A1

**3.** A machine fills bags with a target mass of 500 g. The standard deviation of the sample means is 2 g.
(a) Calculate the warning and action limits. [2]
(b) The mean of sample 7 is 504.5 g. What should be done? [1]
(c) The mean of sample 11 is 506.6 g. What should be done? [1]

(a) Warning: 500 ± 2 × 2 = **496 g and 504 g** B1; action: 500 ± 3 × 2 = **494 g and 506 g** B1
(b) It is between the upper warning and action lines: **take another sample immediately** B1
(c) It is above the upper action line: **stop the machine and reset it** B1

## Common mistakes

- Using 95% for ±1σ or 68% for ±2σ — learn the table.
- Forgetting to halve: "above μ + 2σ" is 2.5%, not 5%.
- Saying a normal curve can be skewed.
- Warning and action lines calculated with 1 and 2 standard deviations instead of 2 and 3.
- "Stop the machine" for a single sample between the warning and action lines — first take another sample.
- No conclusion: say "continue", "take another sample" or "stop and adjust".

## Practice questions

1. State three features of a normal distribution. [3]
2. X ~ N(60, 5²). Write down the interval that contains about 95% of the values. [1]
3. Times to complete a task are normally distributed with mean 30 minutes and standard deviation 4 minutes. Estimate the percentage of times (a) more than 38 minutes, (b) less than 26 minutes, (c) between 26 and 38 minutes. [3]
4. The mean, median and mode of a data set are 42, 47 and 50. Is a normal model suitable? Explain. [2]
5. Explain why the means of samples of 10 bolts vary less than the lengths of individual bolts. [1]
6. A machine fills bottles with a target of 250 ml. The standard deviation of the sample means is 1.5 ml. (a) Find the warning and action limits. (b) Three consecutive sample means are 252.1, 253.6 and 254.9 ml. Say what action should be taken after each. [5]
7. A process is in control. Out of 200 samples, about how many sample means would you expect outside the warning lines? [1]
8. Exam marks are N(55, 10²). Mia scored 75. Find her standardised score and estimate the percentage of students who scored more than her. [2]

<details><summary>Answers</summary>

1. Any three: symmetrical; bell-shaped; mean = median = mode; continuous data; about 95% within 2 standard deviations of the mean.
2. **50 to 70**
3. (a) 38 = μ + 2σ → **2.5%** (b) 26 = μ − σ → **16%** (c) 34% + 47.5% = **81.5%**
4. **No**: mean < median < mode, so the data are negatively skewed, not symmetrical.
5. In each sample, long and short bolts tend to cancel out when the mean is found, so extreme values are averaged away.
6. (a) Warning **247 and 253 ml**; action **245.5 and 254.5 ml**. (b) 252.1: inside warning lines — **continue**. 253.6: between warning and action — **take another sample immediately**. 254.9: above the action line — **stop and adjust the machine**.
7. 1 in 20 → **10**
8. (75 − 55) ÷ 10 = **2**; about **2.5%** scored more.

</details>

## Plan for this hour

- **10 min** – Draw the normal curve with the 68/95/99.7 table from memory; flashcard with the halved percentages.
- **10 min** – Draw the control chart from Worked Example 3 on graph paper; flashcard with the action table.
- **35 min** – Worked examples (covered), then practice questions.
- **5 min** – Error log.
