# Graphs: gradients and kinematics

> **In the exam:** Speed–time and distance–time graphs appear in most series, on **either paper** (acceleration, distance as area, average speed, finding an unknown time from a given distance; 4–7 marks). On **Paper 4**, the "draw the graph" question often ends with "draw a suitable tangent and estimate the gradient at x = …" (3 marks). Differentiation (gradient functions and turning points) appears in most series, usually 4–7 marks on either paper.

## What you need to know

- Use and interpret graphs in practical situations, including travel graphs and conversion graphs; draw graphs from given data.
- (Extended) Apply the idea of rate of change to simple kinematics involving distance–time and speed–time graphs, acceleration and deceleration; calculate distance travelled as the area under a speed–time graph.
- (Extended) Estimate gradients of curves by drawing tangents.
- (Extended) Use the derivatives of functions of the form axⁿ, where a is a rational constant and n is a positive integer or zero, and simple sums of not more than three of these.
- (Extended) Apply differentiation to gradients and stationary points (turning points); discriminate between maxima and minima by any method.

## Notes

### Gradient as a rate of change

Gradient = change in y ÷ change in x. It has **units**: (y-unit) per (x-unit).
- Distance (km) against time (h) → gradient in km/h = speed.
- Speed (m/s) against time (s) → gradient in m/s² = acceleration.
- Cost (£) against number of items → gradient = cost per item.

### Distance–time graphs

| Feature | Meaning |
|---|---|
| Gradient | speed (steeper = faster) |
| Horizontal line | stationary (stopped) |
| Line going back down to the axis | returning to the start |
| Curve | changing speed |

- **Average speed = total distance ÷ total time** (include stops). Not the average of the speeds.
- A cyclist rides 15 km in 45 min, stops for 30 min, then rides 15 km home in 1 h. Speed on the first part: 15 ÷ 0.75 = 20 km/h. Average speed for the whole journey: 30 ÷ 2.25 = 13.3 km/h.
- Time conversions: 45 min = 0.75 h; 20 min = ⅓ h (not 0.2 h).

<svg viewBox="0 0 600 300" role="img" aria-label="Distance-time graph: 15 km in 45 minutes, stop for 30 minutes, return home in 1 hour" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif"><defs><marker id="ah-dt10-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" stroke="none"/></marker></defs><line x1="70.0" y1="250.0" x2="520.0" y2="250.0" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah-dt10-a)"/><line x1="70.0" y1="250.0" x2="70.0" y2="34.0" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah-dt10-a)"/><line x1="70.0" y1="250.0" x2="70.0" y2="255.0" stroke="currentColor" stroke-width="1"/><text x="70.0" y="270.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">0</text><line x1="115.0" y1="250.0" x2="115.0" y2="255.0" stroke="currentColor" stroke-width="1"/><line x1="160.0" y1="250.0" x2="160.0" y2="255.0" stroke="currentColor" stroke-width="1"/><line x1="205.0" y1="250.0" x2="205.0" y2="255.0" stroke="currentColor" stroke-width="1"/><text x="205.0" y="270.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">45</text><line x1="250.0" y1="250.0" x2="250.0" y2="255.0" stroke="currentColor" stroke-width="1"/><line x1="295.0" y1="250.0" x2="295.0" y2="255.0" stroke="currentColor" stroke-width="1"/><text x="295.0" y="270.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">75</text><line x1="340.0" y1="250.0" x2="340.0" y2="255.0" stroke="currentColor" stroke-width="1"/><line x1="385.0" y1="250.0" x2="385.0" y2="255.0" stroke="currentColor" stroke-width="1"/><line x1="430.0" y1="250.0" x2="430.0" y2="255.0" stroke="currentColor" stroke-width="1"/><line x1="475.0" y1="250.0" x2="475.0" y2="255.0" stroke="currentColor" stroke-width="1"/><text x="475.0" y="270.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">135</text><line x1="65.0" y1="190.0" x2="70.0" y2="190.0" stroke="currentColor" stroke-width="1"/><text x="61.0" y="195.0" text-anchor="end" font-size="13" fill="currentColor" stroke="none">5</text><line x1="65.0" y1="130.0" x2="70.0" y2="130.0" stroke="currentColor" stroke-width="1"/><text x="61.0" y="135.0" text-anchor="end" font-size="13" fill="currentColor" stroke="none">10</text><line x1="65.0" y1="70.0" x2="70.0" y2="70.0" stroke="currentColor" stroke-width="1"/><text x="61.0" y="75.0" text-anchor="end" font-size="13" fill="currentColor" stroke="none">15</text><polyline points="70.0,250.0 205.0,70.0 295.0,70.0 475.0,250.0" stroke="#2a7ab0" fill="none" stroke-width="2.5"/><text x="520.0" y="290.0" text-anchor="end" font-size="13" fill="currentColor" stroke="none">time (min)</text><text x="62.0" y="28.0" text-anchor="start" font-size="13" fill="currentColor" stroke="none">distance from home (km)</text><text x="178.0" y="154.0" text-anchor="start" font-size="13" fill="currentColor" stroke="none">rising: 20 km/h</text><text x="250.0" y="60.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">flat: stopped</text><text x="394.0" y="142.0" text-anchor="start" font-size="13" fill="currentColor" stroke="none">back to 0: returning</text><text x="394.0" y="161.2" text-anchor="start" font-size="13" fill="currentColor" stroke="none">15 km/h</text></svg>

*Distance–time graph of the cyclist above: gradient = speed, flat section = stopped.*

### Speed–time graphs

| Feature | Meaning |
|---|---|
| Gradient | acceleration (negative gradient = deceleration) |
| Horizontal line | constant speed (acceleration 0) |
| **Area under graph** | **distance travelled** |

- Split the area into triangles, rectangles and trapeziums. Trapezium area = ½(a + b)h.
- Deceleration is given as a positive number: a gradient of −2 m/s² is a deceleration of 2 m/s².
- Speed–time graph from rest: starts at (0, 0).
- Units: km/h → m/s: × 1000 ÷ 3600, i.e. ÷ 3.6 (72 km/h = 20 m/s). m/s → km/h: × 3.6.
- **Unknown time questions:** write an expression for the total area, set it equal to the given distance, solve.

<svg viewBox="0 0 600 385" role="img" aria-label="Speed-time graph: accelerates from rest to 20 m/s in 10 s, constant speed for 20 s, decelerates to rest in 10 s; areas give distance" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif"><defs><marker id="ah-st10-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" stroke="none"/></marker></defs><polygon points="70.0,250.0 180.0,70.0 180.0,250.0" stroke="currentColor" fill="#2a7ab0" stroke-width="0" fill-opacity="0.12"/><polygon points="180.0,70.0 400.0,70.0 400.0,250.0 180.0,250.0" stroke="currentColor" fill="#2a7ab0" stroke-width="0" fill-opacity="0.22"/><polygon points="400.0,70.0 510.0,250.0 400.0,250.0" stroke="currentColor" fill="#2a7ab0" stroke-width="0" fill-opacity="0.12"/><line x1="70.0" y1="250.0" x2="565.0" y2="250.0" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah-st10-a)"/><line x1="70.0" y1="250.0" x2="70.0" y2="25.0" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah-st10-a)"/><line x1="70.0" y1="250.0" x2="70.0" y2="255.0" stroke="currentColor" stroke-width="1"/><text x="70.0" y="270.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">0</text><line x1="180.0" y1="250.0" x2="180.0" y2="255.0" stroke="currentColor" stroke-width="1"/><text x="180.0" y="270.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">10</text><line x1="290.0" y1="250.0" x2="290.0" y2="255.0" stroke="currentColor" stroke-width="1"/><text x="290.0" y="270.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">20</text><line x1="400.0" y1="250.0" x2="400.0" y2="255.0" stroke="currentColor" stroke-width="1"/><text x="400.0" y="270.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">30</text><line x1="510.0" y1="250.0" x2="510.0" y2="255.0" stroke="currentColor" stroke-width="1"/><text x="510.0" y="270.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">40</text><line x1="65.0" y1="160.0" x2="70.0" y2="160.0" stroke="currentColor" stroke-width="1"/><text x="61.0" y="165.0" text-anchor="end" font-size="13" fill="currentColor" stroke="none">10</text><line x1="65.0" y1="70.0" x2="70.0" y2="70.0" stroke="currentColor" stroke-width="1"/><text x="61.0" y="75.0" text-anchor="end" font-size="13" fill="currentColor" stroke="none">20</text><polyline points="70.0,250.0 180.0,70.0 400.0,70.0 510.0,250.0" stroke="#2a7ab0" fill="none" stroke-width="2.5"/><line x1="180.0" y1="70.0" x2="180.0" y2="250.0" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4"/><line x1="400.0" y1="70.0" x2="400.0" y2="250.0" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4"/><text x="565.0" y="288.0" text-anchor="end" font-size="13" fill="currentColor" stroke="none">time (s)</text><text x="62.0" y="19.0" text-anchor="start" font-size="13" fill="currentColor" stroke="none">speed (m/s)</text><text x="142.6" y="223.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">100 m</text><text x="290.0" y="169.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">20 × 20 = 400 m</text><text x="437.4" y="223.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">100 m</text><text x="290.0" y="56.5" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">constant speed</text><text x="114.0" y="106.0" text-anchor="middle" font-size="14" fill="currentColor" stroke="none" font-weight="bold">A</text><text x="466.0" y="106.0" text-anchor="middle" font-size="14" fill="currentColor" stroke="none" font-weight="bold">C</text><text x="290.0" y="92.5" text-anchor="middle" font-size="14" fill="currentColor" stroke="none" font-weight="bold">B</text><text x="20.0" y="310.0" text-anchor="start" font-size="13" fill="currentColor" stroke="none">A: gradient = 20 ÷ 10 = 2 m/s² (acceleration)</text><text x="20.0" y="330.0" text-anchor="start" font-size="13" fill="currentColor" stroke="none">B: gradient 0 (constant speed)</text><text x="20.0" y="350.0" text-anchor="start" font-size="13" fill="currentColor" stroke="none">C: gradient −2 m/s², i.e. deceleration 2 m/s²</text><text x="20.0" y="372.0" text-anchor="start" font-size="13" fill="#2a7ab0" stroke="none">Total distance = total area = 100 + 400 + 100 = 600 m</text></svg>

*Speed–time graph: gradients give acceleration and deceleration; the area under the graph gives the distance.*

### Gradient of a curve: drawing a tangent

A **tangent** touches the curve at one point and has the same gradient as the curve there.

1. Place your ruler at the point so it touches the curve without cutting it (the curve should be on the same side of the ruler either side of the point, near it).
2. Draw a long line.
3. Choose two points **far apart** on your tangent (not on the curve) with easy coordinates.
4. Gradient = (y₂ − y₁)/(x₂ − x₁). Check the sign: going downhill left to right → negative.

Answers are accepted within a range, but the tangent must look correct.

Example: on y = x², the tangent at (3, 9) passes through (1, −3) and (4, 15); gradient = 18 ÷ 3 = 6.

### Differentiation (exact gradients)

| y | dy/dx |
|---|---|
| axⁿ | naxⁿ⁻¹ |
| 5x³ | 15x² |
| 4x | 4 |
| 7 (constant) | 0 |

- Differentiate term by term: y = 4x³ − 2x² + 7x − 1 → dy/dx = 12x² − 4x + 7.
- **Gradient at a point:** substitute x into dy/dx. At x = 1: 12 − 4 + 7 = 15.
- Expand brackets first: y = x(x − 3) = x² − 3x → dy/dx = 2x − 3.
- **Stationary (turning) points:** solve dy/dx = 0, then find y by substituting into the **original** equation.
- **Maximum or minimum?** Any method is accepted:
  - second derivative d²y/dx²: negative → maximum; positive → minimum; or
  - the sign of dy/dx either side: + then − → maximum; − then + → minimum; or
  - the shape of the graph (a positive x³ cubic has the maximum on the left).

Example: y = x³ − 6x² + 5. dy/dx = 3x² − 12x = 3x(x − 4) = 0 → x = 0 or x = 4.
x = 0: y = 5; x = 4: y = 64 − 96 + 5 = −27.
d²y/dx² = 6x − 12: at x = 0 it is −12 (maximum (0, 5)); at x = 4 it is 12 (minimum (4, −27)).

## Worked examples

**1.** A car starts from rest and accelerates uniformly to 12 m/s in 8 seconds. It travels at 12 m/s for 20 seconds, then decelerates uniformly to rest in 6 seconds.
(a) Calculate the acceleration in the first 8 seconds. [1]
(b) Calculate the total distance travelled. [3]
(c) Calculate the average speed for the whole journey. [2]

- (a) 12 ÷ 8 = **1.5 m/s²** — **B1**
- (b) ½ × 8 × 12 + 20 × 12 + ½ × 6 × 12 (or trapezium ½(20 + 34) × 12) — **M2** (M1 for one correct area); **324 m** — **A1**
- (c) 324 ÷ 34 — **M1**; **9.53 m/s** (9.529…) — **A1**

**2.** An object starts from rest and accelerates uniformly to 16 m/s in T seconds. It then travels at 16 m/s for 30 seconds. The total distance is 600 m. Find T. [3]

- ½ × T × 16 + 30 × 16 — **M1**
- 8T + 480 = 600 — **M1**
- **T = 15** — **A1**

**3.** y = x³ − 6x² + 5. Find the coordinates of the turning points and determine whether each is a maximum or a minimum. [6]

- dy/dx = 3x² − 12x — **B2** (B1 for one term correct)
- 3x² − 12x = 0 — **M1**
- (0, 5) and (4, −27) — **A1 A1**
- (0, 5) maximum, (4, −27) minimum, with a valid reason — **B1**

## Common mistakes

- Using distance ÷ time on a speed–time graph, or gradient instead of area for distance.
- Average speed calculated as the mean of the speeds, or ignoring the time stopped.
- Time in minutes when speed is in km/h (e.g. 15 ÷ 45 instead of 15 ÷ 0.75).
- Tangent drawn as a chord (crossing the curve twice), or gradient read off using the curve's points rather than points on the tangent; using a tiny triangle.
- Reading scales wrongly (one small square may be 0.2 or 5 units).
- Differentiation: differentiating the constant to something other than 0, or 4x → 4x⁰ written as 4x.
- Finding x at the turning point but not y, or substituting into dy/dx instead of y.

## Practice questions

1. Convert 72 km/h into metres per second. [2]
2. A train accelerates uniformly from 5 m/s to 25 m/s in 40 seconds. Find (a) the acceleration [1] (b) the distance travelled in this time. [2]
3. A car travelling at 30 m/s decelerates uniformly at 2.5 m/s² until it stops. Find (a) the time taken to stop [1] (b) the distance travelled while stopping. [2]
4. A cyclist rides 15 km in 45 minutes, stops for 30 minutes, then rides 15 km home in 1 hour. Find the average speed for the whole journey. [2]
5. Differentiate y = 4x³ − 2x² + 7x − 1 and find the gradient of the curve at x = 1. [3]
6. Find the coordinates of the turning point of y = x² − 8x + 3 and state whether it is a maximum or a minimum. [4]
7. Find the gradient of the curve y = x(x − 3) at the point where x = 2. [3]
8. A curve has equation y = 2x³ − 3x² − 12x. Find the x-coordinates of its stationary points. [4]

<details><summary>Answers</summary>

1. 72 × 1000 ÷ 3600 = **20 m/s**
2. (a) 20 ÷ 40 = **0.5 m/s²** (b) ½(5 + 25) × 40 = **600 m**
3. (a) 30 ÷ 2.5 = **12 s** (b) ½ × 12 × 30 = **180 m**
4. 30 km ÷ 2.25 h = **13.3 km/h**
5. dy/dx = **12x² − 4x + 7**; at x = 1, gradient = **15**
6. dy/dx = 2x − 8 = 0 → x = 4, y = 16 − 32 + 3 = −13 → **(4, −13), minimum** (positive x² curve, or d²y/dx² = 2 > 0)
7. y = x² − 3x → dy/dx = 2x − 3 → at x = 2: **1**
8. dy/dx = 6x² − 6x − 12 = 6(x² − x − 2) = 6(x − 2)(x + 1) = 0 → **x = 2, x = −1**

</details>

## Plan for this hour

- **10 min** – Read the notes; learn the two graph tables (distance–time and speed–time).
- **15 min** – Summary card: gradient = rate, area = distance, tangent method, differentiation rule and turning points.
- **30 min** – Practice questions, then mark them. If you have time, draw y = x² for 0 ≤ x ≤ 4 and estimate the gradient at x = 3 by a tangent (should be close to 6).
- **5 min** – Error log.
