# Time series

> **In the exam:** Appears regularly, usually as one long question (8–12 marks): plot a time series graph, calculate moving averages (3- or 4-point), plot them, draw a trend line, describe the trend, calculate seasonal variations and their mean, and use the trend line plus mean seasonal variation to predict a future value. Calculations are routine; marks are lost on plotting positions and on the prediction step.

## What you need to know

- Plot and interpret line graphs and time series graphs.
- Recognise trends and seasonal or cyclic patterns, and interpret them in context.
- Calculate appropriate moving averages (e.g. 3-point for data in thirds of a year, 4-point for quarterly data) and plot them.
- Draw a trend line by eye through the moving averages, describe the trend and interpret its gradient.
- Calculate seasonal variation (actual value − trend value) and mean seasonal variation for each season.
- Use the trend line and mean seasonal variation to make predictions; understand the dangers of extrapolation.
- (The 4-point moving average formula is not on the formulae sheet: learn it.)

## Notes

### Time series graphs

- Time on the horizontal axis; plot points and join them with straight lines (the line in between has no meaning, it only shows the pattern).
- **Trend**: the general direction over time (increasing, decreasing, steady).
- **Seasonal variation**: a pattern that repeats every year (or every cycle), e.g. high sales every summer. A **cyclic** pattern repeats over a longer or less regular period (e.g. an economic cycle of several years).

### Moving averages

A moving average smooths out seasonal variation to show the trend. Use the same number of points as the length of the cycle: 4-point for quarterly data, 3-point for termly data, 12-point for monthly data.

- 1st 3-point moving average = (value 1 + value 2 + value 3) ÷ 3; 2nd = (value 2 + value 3 + value 4) ÷ 3; and so on.
- n values give n − 2 three-point averages and n − 3 four-point averages.
- **Plotting**: plot each moving average at the **middle** of the time period it covers. A 3-point average is plotted at the middle value (e.g. above term 2). A 4-point average is plotted halfway between the 2nd and 3rd values.

### Trend line

- Draw a straight line of best fit by eye through the plotted moving averages (not through the original data).
- Describe the trend in context: "Sales are generally increasing over the three years."
- Gradient of the trend line = average increase per time period. Interpret it in context: "sales increase by about €2.83 per term" (from the moving averages: (137 − 120) ÷ 6).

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

*Worked Example 1: actual termly sales, the 3-point moving averages plotted at the middle term, and the trend line through them.*

### Seasonal variation and prediction

- **Seasonal variation** = actual value − trend value (trend value read from the trend line, or the moving average at that point).
- **Mean seasonal variation** for a season = mean of all the seasonal variations for that season (e.g. all Quarter 1 values).
- **Prediction** = trend line value at the future time + mean seasonal variation for that season.

Steps for prediction:
1. Extend the trend line to the future time and read the trend value (or extend by the average change per period).
2. Add the mean seasonal variation for that season (it may be negative).

Reliability: predictions are less reliable the further into the future they are (extrapolation), and if the pattern changes.

## Key terms and definitions

| Term | Definition |
|---|---|
| Time series | A set of observations of a variable taken at regular intervals of time |
| Trend | The general direction in which the data are moving over time |
| Moving average | The mean of a fixed number of consecutive values, recalculated by moving on one value at a time |
| Seasonal variation | The difference between the actual value and the trend value |
| Mean seasonal variation | The mean of the seasonal variations for one particular season |

## Worked examples

**1.** A school shop records sales (€) each term (3 terms per year).

| Year | Term 1 | Term 2 | Term 3 |
|---|---|---|---|
| 1 | 120 | 90 | 150 |
| 2 | 129 | 96 | 162 |
| 3 | 138 | 102 | 171 |

(a) Calculate the 3-point moving averages. [3]
(b) Describe the trend. [1]
(c) Calculate the seasonal variations using the moving averages, and the mean seasonal variation for each term. [4]
(d) The trend increases by about €2.83 per term. Predict the sales for Year 4, Term 1. [3]

(a) (120 + 90 + 150) ÷ 3 = 120, then **120, 123, 125, 129, 132, 134, 137** M1 A2 (A1 for 4 correct). These are plotted at Y1T2, Y1T3, Y2T1, Y2T2, Y2T3, Y3T1, Y3T2.
(b) Sales are increasing over time B1
(c) Actual − moving average:

| | Term 1 | Term 2 | Term 3 |
|---|---|---|---|
| Year 1 | — | 90 − 120 = −30 | 150 − 123 = 27 |
| Year 2 | 129 − 125 = 4 | 96 − 129 = −33 | 162 − 132 = 30 |
| Year 3 | 138 − 134 = 4 | 102 − 137 = −35 | — |

M1 A1. Means: Term 1 **4**, Term 2 (−30 − 33 − 35) ÷ 3 = **−32.7**, Term 3 (27 + 30) ÷ 2 = **28.5** M1 A1
(d) Last trend value 137 at Y3T2; Y4T1 is two terms later: 137 + 2 × 2.83 ≈ 142.7 M1; prediction = 142.7 + 4 M1 ≈ **€147** A1

**2.** Quarterly values: 42, 58, 65, 35, 46, 62. Calculate the 4-point moving averages and say where to plot the first one. [3]

(42 + 58 + 65 + 35) ÷ 4 = **50** M1; (58 + 65 + 35 + 46) ÷ 4 = **51**; (65 + 35 + 46 + 62) ÷ 4 = **52** A1. The first is plotted halfway between Q2 and Q3 of the first year B1

## Common mistakes

- Using the wrong number of points (must match the length of the cycle).
- Plotting moving averages at the start or end of the period instead of the middle.
- Drawing the trend line through the original data points instead of the moving averages.
- Seasonal variation calculated as trend − actual (sign wrong).
- Forgetting to add the mean seasonal variation in the prediction, or using the wrong season's value.
- Describing the trend without context, or describing the seasonal ups and downs instead of the trend.

## Practice questions

1. Calculate the 4-point moving averages for: 42, 58, 65, 35, 46, 62, 71, 39, 50, 67, 74, 43. [3]
2. Describe the trend shown by your answers to Q1. [1]
3. For data with a 4-quarter cycle, the Quarter 3 values are 65, 71 and 74, and the trend values at those points are 51.5, 56.1 and 58.0. Find the mean seasonal variation for Quarter 3. [2]
4. The trend line value for next year's Quarter 3 is 62.0. Use Q3 to predict the actual value. [1]
5. Why is a 4-point moving average used for quarterly data? [1]
6. Give one reason why a prediction made using a trend line might be unreliable. [1]
7. Three-point moving averages are 40, 43 and 45. The first is (38 + 47 + x) ÷ 3. Find x, and the next value y in the series if the second average is (47 + x + y) ÷ 3. [3]

<details><summary>Answers</summary>

1. **50, 51, 52, 53.5, 54.5, 55.5, 56.75, 57.5, 58.5**
2. Increasing trend: the values are generally rising over time.
3. 65 − 51.5 = 13.5; 71 − 56.1 = 14.9; 74 − 58.0 = 16.0; mean = 44.4 ÷ 3 = **14.8**
4. 62.0 + 14.8 = **76.8**
5. It covers one complete cycle (4 quarters), so the seasonal effect is removed.
6. It is extrapolation: the trend may not continue (e.g. economic changes).
7. 38 + 47 + x = 120 → **x = 35**; 47 + 35 + y = 129 → **y = 47**

</details>

## Plan for this hour

- **20 min** – On graph paper, plot the data in Worked Example 1 and its moving averages; draw a trend line and read off a trend value for Year 4, Term 1. Compare with the diagram in the notes.
- **10 min** – Read the notes; flashcard: "seasonal variation = actual − trend", "prediction = trend + mean SV".
- **25 min** – Practice questions.
- **5 min** – Error log.
