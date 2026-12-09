# Scatter diagrams and correlation

> **In the exam:** Every series, often a long question (10–15 marks). Typical parts: plot points on a scatter diagram (2 marks), describe the correlation (1 mark), plot the mean point and draw the line of best fit through it (2 marks), find its equation and interpret the gradient and intercept in context (3–4 marks), make a prediction and comment on its reliability (2 marks), calculate Spearman's rank correlation coefficient and interpret it (4–6 marks), interpret a given PMCC and explain how it differs from Spearman's (1–2 marks).

## What you need to know

- Draw and interpret scatter diagrams for bivariate data, with the explanatory variable on the x-axis and the response variable on the y-axis; identify outliers.
- Describe correlation: positive, negative, zero (no) correlation; strong or weak; association.
- Understand that correlation does not necessarily imply causation; spurious correlation caused by a third variable.
- Draw a line of best fit by eye, passing through the mean point (x̄, ȳ).
- Find the equation of a line of best fit in the form y = a + bx, use a given regression line equation, and interpret a and b in context.
- Use a line of best fit to make predictions; understand the dangers of extrapolation compared with interpolation.
- Calculate and interpret Spearman's rank correlation coefficient: rs = 1 − 6Σd² ÷ (n(n² − 1)) (given on the formulae sheet).
- Interpret a given Pearson's product moment correlation coefficient (PMCC) and know how it differs from Spearman's.

## Notes

### Scatter diagrams and correlation

| Pattern | Description | Interpretation (write in context) |
|---|---|---|
| Points rise left to right | positive correlation | as x increases, y tends to increase |
| Points fall left to right | negative correlation | as x increases, y tends to decrease |
| No pattern | no correlation | no linear relationship |

- Strong correlation: points close to a straight line; weak: widely scattered.
- An **outlier** is a point that clearly doesn't fit the pattern. It may be an error; it can be ignored when drawing the line.
- **Axes**: the **explanatory** (independent) variable goes on the x-axis, the **response** (dependent) variable on the y-axis.
- **Association** is the general word for a relationship between two variables; correlation is a *linear* association.
- **Causation**: correlation does not prove that x causes y. Several factors may interact, or a third variable may drive both — **spurious correlation**. Example: across cities, car ownership and number of births are positively correlated because both depend on the population size of the city. Ice-cream sales and drownings both rise with temperature.

### Line of best fit

1. Calculate the mean point (x̄, ȳ) and plot it (often marked with a different symbol).
2. Draw a straight line **through the mean point**, following the trend, with points roughly balanced either side. It doesn't have to go through the origin.
3. Equation y = a + bx:
 - b = gradient = change in y ÷ change in x (use two points far apart on the line);
 - a = y-intercept (value of y when x = 0).

<svg viewBox="0 0 600 350" role="img" aria-label="Scatter diagram with crosses, the mean point and a line of best fit through it" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<line x1="80.0" y1="300.0" x2="560.0" y2="300.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="261.4" x2="560.0" y2="261.4" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="222.9" x2="560.0" y2="222.9" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="184.3" x2="560.0" y2="184.3" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="145.7" x2="560.0" y2="145.7" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="107.1" x2="560.0" y2="107.1" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="68.6" x2="560.0" y2="68.6" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="30.0" x2="560.0" y2="30.0" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2,3"/>
<line x1="80.0" y1="300.0" x2="560.0" y2="300.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="80.0" y1="300.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="80.0" y1="300.0" x2="80.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="80.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >0</text>
<line x1="123.6" y1="300.0" x2="123.6" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="123.6" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >1</text>
<line x1="167.3" y1="300.0" x2="167.3" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="167.3" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >2</text>
<line x1="210.9" y1="300.0" x2="210.9" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="210.9" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >3</text>
<line x1="254.5" y1="300.0" x2="254.5" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="254.5" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >4</text>
<line x1="298.2" y1="300.0" x2="298.2" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="298.2" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >5</text>
<line x1="341.8" y1="300.0" x2="341.8" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="341.8" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >6</text>
<line x1="385.5" y1="300.0" x2="385.5" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="385.5" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >7</text>
<line x1="429.1" y1="300.0" x2="429.1" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="429.1" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >8</text>
<line x1="472.7" y1="300.0" x2="472.7" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="472.7" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >9</text>
<line x1="516.4" y1="300.0" x2="516.4" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="516.4" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >10</text>
<line x1="560.0" y1="300.0" x2="560.0" y2="305.0" stroke="currentColor" stroke-width="1.5"/>
<text x="560.0" y="319.0" text-anchor="middle" font-size="13" fill="currentColor" >11</text>
<line x1="75.0" y1="300.0" x2="80.0" y2="300.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="304.0" text-anchor="end" font-size="13" fill="currentColor" >0</text>
<line x1="75.0" y1="261.4" x2="80.0" y2="261.4" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="265.4" text-anchor="end" font-size="13" fill="currentColor" >10</text>
<line x1="75.0" y1="222.9" x2="80.0" y2="222.9" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="226.9" text-anchor="end" font-size="13" fill="currentColor" >20</text>
<line x1="75.0" y1="184.3" x2="80.0" y2="184.3" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="188.3" text-anchor="end" font-size="13" fill="currentColor" >30</text>
<line x1="75.0" y1="145.7" x2="80.0" y2="145.7" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="149.7" text-anchor="end" font-size="13" fill="currentColor" >40</text>
<line x1="75.0" y1="107.1" x2="80.0" y2="107.1" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="111.1" text-anchor="end" font-size="13" fill="currentColor" >50</text>
<line x1="75.0" y1="68.6" x2="80.0" y2="68.6" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="72.6" text-anchor="end" font-size="13" fill="currentColor" >60</text>
<line x1="75.0" y1="30.0" x2="80.0" y2="30.0" stroke="currentColor" stroke-width="1.5"/>
<text x="72.0" y="34.0" text-anchor="end" font-size="13" fill="currentColor" >70</text>
<text x="320.0" y="338.0" text-anchor="middle" font-size="13" fill="currentColor" >Hours of revision (x) – explanatory variable</text>
<text x="0.0" y="0.0" text-anchor="middle" font-size="13" fill="currentColor" transform="translate(35,165) rotate(-90)">Test score (y) – response</text>
<line x1="80.0" y1="249.9" x2="560.0" y2="58.9" stroke="#2a7ab0" stroke-width="2"/>
<line x1="119.6" y1="218.9" x2="127.6" y2="226.9" stroke="currentColor" stroke-width="1.8"/><line x1="119.6" y1="226.9" x2="127.6" y2="218.9" stroke="currentColor" stroke-width="1.8"/>
<line x1="206.9" y1="203.4" x2="214.9" y2="211.4" stroke="currentColor" stroke-width="1.8"/><line x1="206.9" y1="211.4" x2="214.9" y2="203.4" stroke="currentColor" stroke-width="1.8"/>
<line x1="250.5" y1="164.9" x2="258.5" y2="172.9" stroke="currentColor" stroke-width="1.8"/><line x1="250.5" y1="172.9" x2="258.5" y2="164.9" stroke="currentColor" stroke-width="1.8"/>
<line x1="337.8" y1="153.3" x2="345.8" y2="161.3" stroke="currentColor" stroke-width="1.8"/><line x1="337.8" y1="161.3" x2="345.8" y2="153.3" stroke="currentColor" stroke-width="1.8"/>
<line x1="381.5" y1="120.5" x2="389.5" y2="128.5" stroke="currentColor" stroke-width="1.8"/><line x1="381.5" y1="128.5" x2="389.5" y2="120.5" stroke="currentColor" stroke-width="1.8"/>
<line x1="425.1" y1="118.6" x2="433.1" y2="126.6" stroke="currentColor" stroke-width="1.8"/><line x1="425.1" y1="126.6" x2="433.1" y2="118.6" stroke="currentColor" stroke-width="1.8"/>
<line x1="468.7" y1="78.1" x2="476.7" y2="86.1" stroke="currentColor" stroke-width="1.8"/><line x1="468.7" y1="86.1" x2="476.7" y2="78.1" stroke="currentColor" stroke-width="1.8"/>
<line x1="512.4" y1="76.1" x2="520.4" y2="84.1" stroke="currentColor" stroke-width="1.8"/><line x1="512.4" y1="84.1" x2="520.4" y2="76.1" stroke="currentColor" stroke-width="1.8"/>
<rect x="335.8" y="139.7" width="12.0" height="12.0" fill="#d1495b" stroke="#d1495b" stroke-width="1.5"/>
<text x="359.3" y="180.4" text-anchor="start" font-size="13" fill="#d1495b" >mean point (6, 40)</text>
<text x="132.4" y="60.9" text-anchor="start" font-size="14" fill="#2a7ab0" >y = 13 + 4.5x</text>
<text x="132.4" y="87.9" text-anchor="start" font-size="12" fill="#2a7ab0" >a = 13 (intercept), b = 4.5 (gradient)</text>
</svg>

*Scatter diagram for Worked Example 2: the line of best fit passes through the mean point (6, 40).*

**Using a given regression line:** the exam may give the equation of the regression line (e.g. y = 13 + 4.5x, found by software). Substitute x to predict y, and interpret a and b exactly as below.

**Interpreting in context**
- Gradient b: "For each extra hour of revision, the score increases by about 6 marks."
- Intercept a: "A student who did no revision would be expected to score about 25 marks." (Only meaningful if x = 0 makes sense.)

### Predictions

- **Interpolation**: predicting within the range of the data — reliable (if correlation is strong).
- **Extrapolation**: predicting outside the range — unreliable, because the pattern may not continue (e.g. a predicted mark above 100).
- Only predict y from x using a line of y on x.

### Spearman's rank correlation coefficient

rs = 1 − 6Σd² ÷ (n(n² − 1))

Method:
1. Rank each variable separately (1 = highest, or 1 = lowest — but the same way for both).
2. d = difference between the two ranks for each item; square it.
3. Add the d² values; substitute with n = number of pairs.

| rs value | Interpretation |
|---|---|
| 1 | perfect positive agreement between rankings |
| close to 1 (e.g. 0.8) | strong positive correlation |
| close to 0 | no correlation |
| close to −1 | strong negative correlation |
| −1 | perfect negative (rankings exactly reversed) |

- rs must lie between −1 and 1 — if not, recheck Σd².
- Interpret in context: "rs = 0.89, so there is strong positive correlation between the maths and science ranks: students who did well in maths tended to do well in science."
- Spearman's measures agreement between **rankings**; it can be used when data are ranks (e.g. judges' orders) or when the relationship is not linear but consistently increasing or decreasing.
- Judges: +1 means perfect agreement, −1 means completely opposite rankings, 0 means no agreement.
- Tied ranks are not tested. You may use your calculator's functions to check, but show Σd² in the working.

### Pearson's product moment correlation coefficient (PMCC)

- The PMCC (written r) measures the strength of **linear** correlation. It is calculated by software/calculator — **you will only be given it, not asked to calculate it**.
- Values lie from −1 to +1: **+1** perfect positive linear correlation, **−1** perfect negative linear correlation, **0** no linear correlation. Values closer to ±1 indicate stronger linear correlation.
- Interpret in context: "PMCC = −0.87, so there is strong negative linear correlation: cars with higher mileage tend to have lower prices."

**Spearman's vs PMCC**

| | Spearman's rs | PMCC r |
|---|---|---|
| Uses | the ranks | the actual values |
| Measures | how consistently y increases (or decreases) as x increases | how close the points are to a straight line |
| Curved but always increasing data | can be +1 | less than +1 |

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

*If the pattern is curved but always increasing, the ranks agree exactly (rs = 1) but the points are not on a straight line, so the PMCC is less than rs.*

## Key terms and definitions

| Term | Definition |
|---|---|
| Bivariate data | Data with two variables recorded for each item |
| Correlation | A measure of the strength of the linear relationship between two variables |
| Line of best fit | A straight line drawn through the mean point that best represents the trend in a scatter diagram |
| Interpolation | Estimating a value within the range of the data |
| Extrapolation | Estimating a value outside the range of the data |
| Spearman's rank correlation coefficient | A measure of agreement between two sets of rankings, from −1 to +1 |
| PMCC | Pearson's product moment correlation coefficient: measures the strength of linear correlation, from −1 to +1 |
| Explanatory variable | The variable on the x-axis that may explain changes in the other |
| Response variable | The variable on the y-axis that is measured |
| Spurious correlation | Correlation between two variables that are not causally linked, often because both depend on a third variable |

## Worked examples

**1.** Calculate Spearman's rank correlation coefficient for these marks and interpret it. [5]

| Student | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| Maths | 56 | 72 | 45 | 88 | 63 | 70 | 51 |
| Science | 60 | 75 | 52 | 80 | 58 | 77 | 49 |

Ranks (1 = highest): Maths 5, 2, 7, 1, 4, 3, 6; Science 4, 3, 6, 1, 5, 2, 7 M1
d = 1, −1, 1, 0, −1, 1, −1; Σd² = 6 M1
rs = 1 − (6 × 6) ÷ (7 × 48) M1 = 1 − 36/336 = **0.893** A1
Strong positive correlation: students who did well in maths tended to do well in science B1

**2.** For data on hours of revision (x) and test score (y), x̄ = 6 and ȳ = 40. The line of best fit passes through the mean point and through (2, 22).
(a) Find the equation of the line in the form y = a + bx. [3]
(b) Interpret the gradient. [1]
(c) Estimate the score for 15 hours of revision and comment on its reliability, given the data range was 1 to 10 hours. [2]

(a) b = (40 − 22) ÷ (6 − 2) = 4.5 M1; 40 = a + 4.5 × 6 → a = 13 M1; **y = 13 + 4.5x** A1
(b) Each extra hour of revision is associated with about 4.5 more marks B1
(c) 13 + 4.5 × 15 = **80.5** B1; unreliable because it is extrapolation (outside 1–10 hours) B1

## Common mistakes

- Ranking one variable from highest and the other from lowest.
- Forgetting to square d, or using n² instead of n(n² − 1).
- Answers for rs outside −1 to 1 not noticed.
- Interpretation without context ("strong positive correlation" alone often gets only part of the mark).
- Line of best fit not through the mean point, or forced through the origin.
- Gradient read from points too close together, or using grid squares rather than the axis scales.
- Saying correlation proves cause.
- Saying a PMCC near 0 means "no relationship" — it means no **linear** relationship; there could be a curved one.
- Putting the response variable on the x-axis.

## Practice questions

1. Two judges rank six contestants. Judge 1: 1, 2, 3, 4, 5, 6. Judge 2: 2, 1, 4, 3, 6, 5. Calculate rs and interpret it. [4]
2. For 8 pairs, Σd² = 50. Calculate rs. [2]
3. Five items are ranked 1, 2, 3, 4, 5 by one person and 5, 4, 3, 2, 1 by another. Without calculating, write down rs. [1]
4. For 10 pairs, rs = 0.6. Find Σd². [2]
5. Temperatures (°C) 18, 22, 25, 15, 30 and ice-cream sales 120, 150, 140, 90, 200 on five days. Calculate rs. [4]
6. A line of best fit for car age x (years) and value y (€000) is y = 24 − 2.5x. Interpret 24 and −2.5 in context. [2]
7. Explain why using the line in Q6 to predict the value of a 12-year-old car might not be sensible. [1]
8. For the data in Q5, the PMCC is 0.95. Interpret this value in context. [1]
9. In a set of data y increases every time x increases, but the points lie on a curve. Which will be larger, rs or the PMCC? Explain. [2]
10. In a group of towns, the number of doctors and the number of deaths per year are strongly positively correlated. Explain why this does not mean doctors cause deaths. [1]

<details><summary>Answers</summary>

1. d = −1, 1, −1, 1, −1, 1; Σd² = 6; rs = 1 − 36 ÷ (6 × 35) = **0.829**: strong agreement between the judges.
2. 1 − 300 ÷ (8 × 63) = 1 − 300/504 = **0.405**
3. **−1**
4. 0.6 = 1 − 6Σd² ÷ 990 → 6Σd² = 396 → **Σd² = 66**
5. Temperature ranks 4, 3, 2, 5, 1; sales ranks 4, 2, 3, 5, 1; d = 0, 1, −1, 0, 0; Σd² = 2; rs = 1 − 12 ÷ (5 × 24) = **0.9**
6. 24: estimated value of a new car (age 0) is €24 000. −2.5: value falls by about €2500 per year of age.
7. It predicts 24 − 30 = −6, a negative value, which is impossible (and it is probably extrapolation).
8. Strong positive linear correlation: on hotter days more ice creams tend to be sold.
9. **rs** (it would be 1): the ranks agree perfectly, but the points are not on a straight line, so the PMCC is less than 1.
10. Both depend on a third variable, the population size of the town (spurious correlation).

</details>

## Plan for this hour

- **10 min** – Read the notes; flashcard: Spearman's formula, the interpolation/extrapolation rule, how to interpret a and b, Spearman's vs PMCC.
- **15 min** – Redo Worked Example 1 in a full table (ranks, d, d²).
- **30 min** – Practice questions.
- **5 min** – Error log.
