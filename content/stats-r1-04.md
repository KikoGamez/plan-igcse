# Cumulative frequency, box plots and skew

> **In the exam:** Both papers, almost every series. A typical question (8–12 marks) gives a grouped frequency table: complete the cumulative frequency column, draw the curve, read off the median, quartiles or a percentile, draw a box plot, identify outliers, describe or calculate the skewness and compare with another box plot. Comparisons must be in context and use figures.

## What you need to know

- Construct cumulative frequency tables and draw cumulative frequency graphs (polygons or curves) for grouped data, and step polygons for discrete data.
- Use cumulative frequency graphs to estimate the median, quartiles, interquartile range, percentiles and interpercentile ranges, and the number of values above or below a given value.
- Draw and interpret box plots (box-and-whisker diagrams).
- Identify outliers by inspection and by calculation: below Q₁ − 1.5 × IQR or above Q₃ + 1.5 × IQR, or outside mean ± 3 standard deviations; decide whether an outlier is an error or a genuine value.
- Recognise and describe the shape of a distribution — symmetrical, positively skewed or negatively skewed — using diagrams and the relative positions of the mean, median and mode or the quartiles.
- Calculate skewness with skew = 3(mean − median) ÷ standard deviation (given on the formulae sheet) and interpret it.
- Compare distributions using box plots and summary statistics.

## Notes

### Cumulative frequency

1. Running total of the frequencies.
2. Plot each cumulative frequency against the **upper class boundary**; start the graph at (lowest boundary, 0).
3. Join with a smooth curve or straight line segments (cumulative frequency polygon).
4. Readings (n = total frequency):

| Quantity | Read at cumulative frequency |
|---|---|
| Lower quartile Q₁ | n/4 |
| Median Q₂ | n/2 |
| Upper quartile Q₃ | 3n/4 |
| p-th percentile | (p/100) × n |

- Number **above** a value x: n − (cumulative frequency at x).
- Without a graph, estimate by linear interpolation inside the class: value ≈ lower boundary + ((position − cf before) ÷ class frequency) × class width.
- **Discrete data** (e.g. number of goals): the cumulative frequency graph is a **step polygon** — horizontal steps that jump up at each value — because there are no values in between.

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

*Cumulative frequency polygon for Worked Example 1 (80 runners), with the readings at 20, 40 and 60.*

### Box plots

Five values on a scale: minimum, Q₁, median, Q₃, maximum. The box goes from Q₁ to Q₃ with a line at the median; whiskers go to the minimum and maximum (or to the last non-outlier, with outliers marked as crosses).

- Draw on graph paper with a labelled scale; use a ruler.
- From a cumulative frequency graph the minimum and maximum are not known exactly — use the values given in the question.

<svg viewBox="0 0 600 260" role="img" aria-label="Two box plots on the same scale comparing Class A and Class B" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<line x1="90.0" y1="200.0" x2="90.0" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="90.0" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >0</text>
<line x1="133.6" y1="200.0" x2="133.6" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="133.6" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >5</text>
<line x1="177.3" y1="200.0" x2="177.3" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="177.3" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >10</text>
<line x1="220.9" y1="200.0" x2="220.9" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="220.9" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >15</text>
<line x1="264.5" y1="200.0" x2="264.5" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="264.5" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >20</text>
<line x1="308.2" y1="200.0" x2="308.2" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="308.2" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >25</text>
<line x1="351.8" y1="200.0" x2="351.8" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="351.8" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >30</text>
<line x1="395.5" y1="200.0" x2="395.5" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="395.5" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >35</text>
<line x1="439.1" y1="200.0" x2="439.1" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="439.1" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >40</text>
<line x1="482.7" y1="200.0" x2="482.7" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="482.7" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >45</text>
<line x1="526.4" y1="200.0" x2="526.4" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="526.4" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >50</text>
<line x1="570.0" y1="200.0" x2="570.0" y2="205.0" stroke="currentColor" stroke-width="1.5"/>
<text x="570.0" y="220.0" text-anchor="middle" font-size="13" fill="currentColor" >55</text>
<line x1="90.0" y1="200.0" x2="570.0" y2="200.0" stroke="currentColor" stroke-width="1.5"/>
<text x="330.0" y="245.0" text-anchor="middle" font-size="13" fill="currentColor" >Time to complete the puzzle (minutes)</text>
<rect x="282.0" y="43.0" width="113.5" height="34.0" fill="#2a7ab0" fill-opacity="0.18" stroke="currentColor" stroke-width="1.8"/>
<line x1="334.4" y1="43.0" x2="334.4" y2="77.0" stroke="currentColor" stroke-width="2.5"/>
<line x1="177.3" y1="60.0" x2="282.0" y2="60.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="395.5" y1="60.0" x2="526.4" y2="60.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="177.3" y1="50.0" x2="177.3" y2="70.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="526.4" y1="50.0" x2="526.4" y2="70.0" stroke="currentColor" stroke-width="1.5"/>
<text x="40.0" y="65.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">Class A</text>
<rect x="264.5" y="123.0" width="61.1" height="34.0" fill="#d1495b" fill-opacity="0.18" stroke="currentColor" stroke-width="1.8"/>
<line x1="299.5" y1="123.0" x2="299.5" y2="157.0" stroke="currentColor" stroke-width="2.5"/>
<line x1="220.9" y1="140.0" x2="264.5" y2="140.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="325.6" y1="140.0" x2="439.1" y2="140.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="220.9" y1="130.0" x2="220.9" y2="150.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="439.1" y1="130.0" x2="439.1" y2="150.0" stroke="currentColor" stroke-width="1.5"/>
<text x="40.0" y="145.0" text-anchor="middle" font-size="14" fill="currentColor" font-weight="bold">Class B</text>
<text x="177.3" y="32.0" text-anchor="middle" font-size="12" fill="currentColor" >min</text>
<text x="282.0" y="32.0" text-anchor="middle" font-size="12" fill="currentColor" >Q₁</text>
<text x="334.4" y="32.0" text-anchor="middle" font-size="12" fill="currentColor" >median</text>
<text x="395.5" y="32.0" text-anchor="middle" font-size="12" fill="currentColor" >Q₃</text>
<text x="526.4" y="32.0" text-anchor="middle" font-size="12" fill="currentColor" >max</text>
</svg>

*Comparative box plots on one scale (Practice Question 5): compare the medians and the IQRs.*

### Outliers

- Lower limit = Q₁ − 1.5 × IQR; upper limit = Q₃ + 1.5 × IQR.
- Any value outside these limits is an outlier. Show the calculation, then state clearly "so 58 is an outlier".
- Alternative rule: a value outside **mean ± 3 × standard deviation** is an outlier. Example: mean 40, sd 5 → outliers below 25 or above 55.
- Comment with reference to the data: outliers may be **errors** (e.g. a height of 17.2 m recorded instead of 1.72 m — correct or remove) or **genuine** unusual values (e.g. a very fast runner — keep them).

### Skewness

| Shape | Box plot / quartiles | Mean, median, mode |
|---|---|---|
| Symmetrical | Q₃ − Q₂ = Q₂ − Q₁ | mean = median = mode |
| Positive skew (tail to the right) | Q₃ − Q₂ > Q₂ − Q₁ | mean > median > mode |
| Negative skew (tail to the left) | Q₃ − Q₂ < Q₂ − Q₁ | mean < median < mode |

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

*The three shapes of a distribution, with the order of the mean, median and mode.*

Example of positive skew: incomes (most people earn moderate amounts, a few earn a lot). With positive skew, the values **above** the median are more spread out than those below it.

**Calculating skewness** (formula given in the exam):

**Skew = 3(mean − median) ÷ standard deviation**

- Positive answer → positive skew; negative → negative skew; close to 0 → roughly symmetrical. The further from 0, the stronger the skew.
- Example: mean 34.5, median 32, sd 6 → skew = 3 × 2.5 ÷ 6 = **1.25** (positive skew).

### Comparing distributions

Give at least two comparisons, each with values and context:
- **Location:** "The median time for boys (34 min) is higher than for girls (31 min), so boys generally took longer."
- **Spread:** "The IQR for girls (5 min) is smaller than for boys (8.75 min), so girls' times were more consistent."
- **Skew** (if asked): "Boys' times show positive skew, girls' times are roughly symmetrical."

## Key terms and definitions

| Term | Definition |
|---|---|
| Cumulative frequency | The running total of the frequencies |
| Percentile | The value below which a given percentage of the data lies |
| Box plot | A diagram showing the minimum, lower quartile, median, upper quartile and maximum |
| Outlier | A value more than 1.5 × IQR below the lower quartile or above the upper quartile |
| Positive skew | Distribution with a longer tail on the right (higher values); Q₃ − Q₂ > Q₂ − Q₁ |
| Negative skew | Distribution with a longer tail on the left (lower values); Q₃ − Q₂ < Q₂ − Q₁ |
| Skew (calculated) | 3(mean − median) ÷ standard deviation |
| Step polygon | Cumulative frequency graph for discrete data, drawn as horizontal steps |

## Worked examples

**1.** The times taken by 80 runners are shown. The fastest time was 21 minutes and the slowest 58 minutes.

| Time (t min) | 20 < t ≤ 25 | 25 < t ≤ 30 | 30 < t ≤ 35 | 35 < t ≤ 40 | 40 < t ≤ 50 | 50 < t ≤ 60 |
|---|---|---|---|---|---|---|
| Frequency | 6 | 14 | 25 | 20 | 10 | 5 |

(a) Complete a cumulative frequency table. [1]
(b) Estimate the median and the quartiles. [3]
(c) Is the slowest time an outlier? Show your working. [3]
(d) Describe the skewness. [1]

(a) Cumulative frequencies at 25, 30, 35, 40, 50, 60: **6, 20, 45, 65, 75, 80** B1
(b) Median: 40th value: 30 + (20 ÷ 25) × 5 = **34 min** B1. Q₁: 20th value = **30 min** B1. Q₃: 60th value: 35 + (15 ÷ 20) × 5 = **38.75 min** B1 (graph readings within ±0.5 accepted)
(c) IQR = 38.75 − 30 = 8.75 M1; upper limit = 38.75 + 1.5 × 8.75 = 51.875 M1; 58 > 51.875 so **yes, it is an outlier** A1
(d) Q₃ − Q₂ = 4.75 > Q₂ − Q₁ = 4, so **slight positive skew** B1

**2.** Using Example 1, estimate (a) the 90th percentile [2], (b) the number of runners who took more than 45 minutes [2].

(a) 0.9 × 80 = 72nd value M1; 40 + (7 ÷ 10) × 10 = **47 min** A1
(b) Half of the 40–50 class is above 45: 5 M1; plus 5 in 50–60 = **10 runners** A1

**3.** A set of exam marks has mean 52, median 56 and standard deviation 8. (a) Calculate the skew and describe it. [2] (b) Is a mark of 25 an outlier using the mean ± 3σ rule? [2]

(a) 3(52 − 56) ÷ 8 M1 = **−1.5**, negative skew A1
(b) 52 − 3 × 8 = 28 M1; 25 < 28 so **25 is an outlier** A1

## Common mistakes

- Plotting cumulative frequencies at midpoints instead of upper class boundaries.
- Not starting the curve at zero cumulative frequency at the lowest boundary.
- Using (n + 1)/4 on a cumulative frequency graph of grouped data — use n/4.
- Reading the value off the wrong axis (e.g. giving "40" — the position — as the median).
- Saying "positively skewed" because the data are positive numbers — skew is about shape.
- Outlier answers with no conclusion, or using 1.5 × range instead of 1.5 × IQR.
- Comparing box plots using only the range, or without context.

## Practice questions

1. For a set of data, Q₁ = 18, Q₃ = 30 and the maximum is 52. Is 52 an outlier? [2]
2. A distribution has mean 42, median 45 and mode 47. Describe its skewness. [1]
3. A cumulative frequency graph for 120 students' test marks gives these readings: 30 students scored 34 or less, 60 scored 48 or less, 90 scored 57 or less. Write down the median and IQR. [2]
4. Using the data in Q3, describe the skewness. Give a reason. [2]
5. Box plot A: min 10, Q₁ 22, median 28, Q₃ 35, max 50. Box plot B: min 15, Q₁ 20, median 24, Q₃ 27, max 40. A and B are times (minutes) to complete a puzzle for two classes. Make two comparisons. [2]
6. Using the table in Example 1, estimate the 20th percentile. [2]
7. For a data set the mean is 18.4, the median 16.9 and the standard deviation 3. Calculate the skew and interpret it. [2]
8. Heights of 50 adults have mean 168 cm and standard deviation 9 cm. One height is recorded as 205 cm. Is it an outlier (mean ± 3σ)? Suggest what should be done with it. [3]

<details><summary>Answers</summary>

1. IQR = 12; 30 + 1.5 × 12 = 48; 52 > 48, so **yes, 52 is an outlier**.
2. Mean < median < mode: **negative skew**.
3. Median **48**; IQR = 57 − 34 = **23**
4. Q₃ − Q₂ = 9 < Q₂ − Q₁ = 14, so **negative skew**.
5. Class A has a higher median (28 vs 24 min), so A generally took longer. A has a larger IQR (13 vs 7 min), so B's times were more consistent.
6. 0.2 × 80 = 16th value: 25 + (10 ÷ 14) × 5 = **28.6 min**
7. 3(18.4 − 16.9) ÷ 3 = **1.5**: positive skew — values above the median are more spread out.
8. 168 + 27 = 195; 205 > 195, so **yes**. Check it: if it is a recording error, correct or remove it; if it is a genuinely tall person, keep it.

</details>

## Plan for this hour

- **20 min** – On graph paper, draw the cumulative frequency curve and box plot for Example 1; mark the readings.
- **10 min** – Read the notes on skew and outliers; flashcard with both outlier rules, the skew table and the skew formula.
- **25 min** – Practice questions.
- **5 min** – Error log.
