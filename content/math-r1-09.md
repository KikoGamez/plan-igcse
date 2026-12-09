# Graphs: types and graphical solutions

> **In the exam:** **Paper 4** almost always has a "complete the table, draw the graph, use it" question worth 10–14 marks (a quadratic, cubic, reciprocal or exponential function, or a sum of these such as y = x² − 3/x). **Paper 2** has straight-line questions (gradient, y = mx + c, parallel and perpendicular lines, midpoint, length; 2–4 marks each) and "match the sketch to the equation" questions. Drawing accuracy matters: points are checked to within half a small square.

## What you need to know

- Use and interpret Cartesian coordinates; find the gradient, length and midpoint of a line segment from given coordinates.
- Interpret and obtain the equation of a straight-line graph (y = mx + c); find the equation of a line parallel or (Extended) perpendicular to a given line.
- Construct tables of values and draw, recognise and interpret graphs of functions of the form axⁿ (where n = −2, −1, −½, 0, ½, 1, 2, 3), abˣ + c, and simple sums of not more than three of these.
- (Extended) Solve associated equations graphically, including finding and interpreting roots; find the equation of a line to draw to solve a given equation.
- (Extended) Recognise, sketch and interpret graphs of linear, quadratic, cubic, reciprocal and exponential functions, including asymptotes and turning points.
- Draw and interpret graphs representing exponential growth and decay.

## Notes

### Straight lines

| Fact | Formula / rule |
|---|---|
| Gradient through (x₁, y₁) and (x₂, y₂) | m = (y₂ − y₁)/(x₂ − x₁) |
| Equation | y = mx + c (m = gradient, c = y-intercept) |
| Midpoint | ((x₁ + x₂)/2, (y₁ + y₂)/2) |
| Length | √((x₂ − x₁)² + (y₂ − y₁)²) |
| Parallel lines | same gradient |
| Perpendicular lines | m₁ × m₂ = −1 (negative reciprocal: 2 → −½) |

- **Line through two points:** find m, then substitute one point to find c. Through (1, 5) and (4, −1): m = −6/3 = −2; 5 = −2(1) + c → c = 7 → **y = −2x + 7**.
- **Rearrange to y = mx + c** before reading the gradient: 2x + 3y = 12 → y = −⅔x + 4, gradient −⅔. Intercepts: (6, 0) and (0, 4).
- Horizontal line: y = k (gradient 0). Vertical line: x = k.

### Recognising graph shapes

| Function type | Example | Shape and key features |
|---|---|---|
| Linear | y = 2x − 1 | straight line |
| Quadratic | y = x² − 2x − 3 | parabola, ∪ if a > 0, ∩ if a < 0; one turning point; symmetrical |
| Cubic | y = x³ − 3x | S-shaped; up to two turning points; y = x³ rises left to right, y = −x³ falls |
| Reciprocal | y = 4/x | two separate branches; asymptotes x = 0 and y = 0; y = −4/x is in the 2nd and 4th quadrants |
| Reciprocal squared | y = 1/x² | both branches above the x-axis |
| Exponential | y = 2ˣ | passes through (0, 1); gets very steep; asymptote y = 0 (the x-axis) |
| Exponential decay | y = (½)ˣ or 2⁻ˣ | passes through (0, 1); falls towards y = 0 |
| abˣ + c | y = 3 × 2ˣ − 1 | y-intercept a + c; asymptote y = c |

- A quadratic's line of symmetry is halfway between its roots (or x = −b/(2a)).
- y-intercept: put x = 0. x-intercepts (roots): put y = 0.

<svg viewBox="0 0 600 190" role="img" aria-label="Sketches of the five graph shapes: linear, quadratic, cubic, reciprocal and exponential" style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif"><defs><marker id="ah-g09-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" stroke="none"/></marker></defs><line x1="8.0" y1="75.0" x2="112.0" y2="75.0" stroke="currentColor" stroke-width="1" marker-end="url(#ah-g09-a)"/><line x1="60.0" y1="127.0" x2="60.0" y2="20.0" stroke="currentColor" stroke-width="1" marker-end="url(#ah-g09-a)"/><path d="M25.8,125.4 L26.2,124.7 L26.5,124.0 L26.9,123.2 L27.2,122.5 L27.6,121.8 L28.0,121.1 L28.3,120.4 L28.7,119.6 L29.0,118.9 L29.4,118.2 L29.8,117.5 L30.1,116.8 L30.5,116.0 L30.8,115.3 L31.2,114.6 L31.6,113.9 L31.9,113.2 L32.3,112.4 L32.6,111.7 L33.0,111.0 L33.4,110.3 L33.7,109.6 L34.1,108.8 L34.4,108.1 L34.8,107.4 L35.2,106.7 L35.5,106.0 L35.9,105.2 L36.2,104.5 L36.6,103.8 L37.0,103.1 L37.3,102.4 L37.7,101.6 L38.0,100.9 L38.4,100.2 L38.8,99.5 L39.1,98.8 L39.5,98.0 L39.8,97.3 L40.2,96.6 L40.6,95.9 L40.9,95.2 L41.3,94.4 L41.6,93.7 L42.0,93.0 L42.4,92.3 L42.7,91.6 L43.1,90.8 L43.4,90.1 L43.8,89.4 L44.2,88.7 L44.5,88.0 L44.9,87.2 L45.2,86.5 L45.6,85.8 L46.0,85.1 L46.3,84.4 L46.7,83.6 L47.0,82.9 L47.4,82.2 L47.8,81.5 L48.1,80.8 L48.5,80.0 L48.8,79.3 L49.2,78.6 L49.6,77.9 L49.9,77.2 L50.3,76.4 L50.6,75.7 L51.0,75.0 L51.4,74.3 L51.7,73.6 L52.1,72.8 L52.4,72.1 L52.8,71.4 L53.2,70.7 L53.5,70.0 L53.9,69.2 L54.2,68.5 L54.6,67.8 L55.0,67.1 L55.3,66.4 L55.7,65.6 L56.0,64.9 L56.4,64.2 L56.8,63.5 L57.1,62.8 L57.5,62.0 L57.8,61.3 L58.2,60.6 L58.6,59.9 L58.9,59.2 L59.3,58.4 L59.6,57.7 L60.0,57.0 L60.4,56.3 L60.7,55.6 L61.1,54.8 L61.4,54.1 L61.8,53.4 L62.2,52.7 L62.5,52.0 L62.9,51.2 L63.2,50.5 L63.6,49.8 L64.0,49.1 L64.3,48.4 L64.7,47.6 L65.0,46.9 L65.4,46.2 L65.8,45.5 L66.1,44.8 L66.5,44.0 L66.8,43.3 L67.2,42.6 L67.6,41.9 L67.9,41.2 L68.3,40.4 L68.6,39.7 L69.0,39.0 L69.4,38.3 L69.7,37.6 L70.1,36.8 L70.4,36.1 L70.8,35.4 L71.2,34.7 L71.5,34.0 L71.9,33.2 L72.2,32.5 L72.6,31.8 L73.0,31.1 L73.3,30.4 L73.7,29.6 L74.0,28.9 L74.4,28.2 L74.8,27.5 L75.1,26.8 L75.5,26.0 L75.8,25.3 L76.2,24.6 L76.6,23.9 L76.9,23.2" stroke="#2a7ab0" fill="none" stroke-width="2"/><text x="60.0" y="152.0" text-anchor="middle" font-size="14" fill="currentColor" stroke="none">y = 2x + 1</text><text x="60.0" y="172.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">linear</text><line x1="128.0" y1="75.0" x2="232.0" y2="75.0" stroke="currentColor" stroke-width="1" marker-end="url(#ah-g09-a)"/><line x1="180.0" y1="127.0" x2="180.0" y2="20.0" stroke="currentColor" stroke-width="1" marker-end="url(#ah-g09-a)"/><path d="M140.4,23.9 L140.8,25.6 L141.2,27.3 L141.6,29.0 L142.0,30.7 L142.4,32.4 L142.8,34.0 L143.2,35.6 L143.6,37.3 L144.0,38.9 L144.4,40.4 L144.8,42.0 L145.2,43.5 L145.5,45.1 L145.9,46.6 L146.3,48.1 L146.7,49.5 L147.1,51.0 L147.5,52.4 L147.9,53.8 L148.3,55.2 L148.7,56.6 L149.1,58.0 L149.5,59.3 L149.9,60.7 L150.3,62.0 L150.7,63.3 L151.1,64.6 L151.5,65.8 L151.9,67.1 L152.3,68.3 L152.7,69.5 L153.1,70.7 L153.5,71.9 L153.9,73.1 L154.3,74.2 L154.7,75.3 L155.1,76.4 L155.4,77.5 L155.8,78.6 L156.2,79.6 L156.6,80.7 L157.0,81.7 L157.4,82.7 L157.8,83.7 L158.2,84.6 L158.6,85.6 L159.0,86.5 L159.4,87.4 L159.8,88.3 L160.2,89.2 L160.6,90.1 L161.0,90.9 L161.4,91.8 L161.8,92.6 L162.2,93.4 L162.6,94.1 L163.0,94.9 L163.4,95.6 L163.8,96.4 L164.2,97.1 L164.6,97.7 L165.0,98.4 L165.3,99.1 L165.7,99.7 L166.1,100.3 L166.5,100.9 L166.9,101.5 L167.3,102.1 L167.7,102.6 L168.1,103.2 L168.5,103.7 L168.9,104.2 L169.3,104.6 L169.7,105.1 L170.1,105.6 L170.5,106.0 L170.9,106.4 L171.3,106.8 L171.7,107.2 L172.1,107.5 L172.5,107.9 L172.9,108.2 L173.3,108.5 L173.7,108.8 L174.1,109.0 L174.5,109.3 L174.9,109.5 L175.2,109.7 L175.6,109.9 L176.0,110.1 L176.4,110.3 L176.8,110.4 L177.2,110.6 L177.6,110.7 L178.0,110.8 L178.4,110.9 L178.8,110.9 L179.2,111.0 L179.6,111.0 L180.0,111.0 L180.4,111.0 L180.8,111.0 L181.2,110.9 L181.6,110.9 L182.0,110.8 L182.4,110.7 L182.8,110.6 L183.2,110.4 L183.6,110.3 L184.0,110.1 L184.4,109.9 L184.8,109.7 L185.1,109.5 L185.5,109.3 L185.9,109.0 L186.3,108.8 L186.7,108.5 L187.1,108.2 L187.5,107.9 L187.9,107.5 L188.3,107.2 L188.7,106.8 L189.1,106.4 L189.5,106.0 L189.9,105.6 L190.3,105.1 L190.7,104.6 L191.1,104.2 L191.5,103.7 L191.9,103.2 L192.3,102.6 L192.7,102.1 L193.1,101.5 L193.5,100.9 L193.9,100.3 L194.3,99.7 L194.7,99.1 L195.0,98.4 L195.4,97.7 L195.8,97.1 L196.2,96.4 L196.6,95.6 L197.0,94.9 L197.4,94.1 L197.8,93.4 L198.2,92.6 L198.6,91.8 L199.0,90.9 L199.4,90.1 L199.8,89.2 L200.2,88.3 L200.6,87.4 L201.0,86.5 L201.4,85.6 L201.8,84.6 L202.2,83.7 L202.6,82.7 L203.0,81.7 L203.4,80.7 L203.8,79.6 L204.2,78.6 L204.6,77.5 L204.9,76.4 L205.3,75.3 L205.7,74.2 L206.1,73.1 L206.5,71.9 L206.9,70.7 L207.3,69.5 L207.7,68.3 L208.1,67.1 L208.5,65.8 L208.9,64.6 L209.3,63.3 L209.7,62.0 L210.1,60.7 L210.5,59.3 L210.9,58.0 L211.3,56.6 L211.7,55.2 L212.1,53.8 L212.5,52.4 L212.9,51.0 L213.3,49.5 L213.7,48.1 L214.1,46.6 L214.5,45.1 L214.8,43.5 L215.2,42.0 L215.6,40.4 L216.0,38.9 L216.4,37.3 L216.8,35.6 L217.2,34.0 L217.6,32.4 L218.0,30.7 L218.4,29.0 L218.8,27.3 L219.2,25.6 L219.6,23.9" stroke="#2a7ab0" fill="none" stroke-width="2"/><text x="180.0" y="152.0" text-anchor="middle" font-size="14" fill="currentColor" stroke="none">y = x² − 2</text><text x="180.0" y="172.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">quadratic</text><line x1="248.0" y1="75.0" x2="352.0" y2="75.0" stroke="currentColor" stroke-width="1" marker-end="url(#ah-g09-a)"/><line x1="300.0" y1="127.0" x2="300.0" y2="20.0" stroke="currentColor" stroke-width="1" marker-end="url(#ah-g09-a)"/><path d="M266.5,123.9 L266.9,120.9 L267.2,118.0 L267.6,115.2 L268.0,112.4 L268.3,109.8 L268.7,107.2 L269.0,104.7 L269.4,102.2 L269.8,99.9 L270.1,97.6 L270.5,95.4 L270.8,93.2 L271.2,91.1 L271.6,89.1 L271.9,87.2 L272.3,85.3 L272.6,83.5 L273.0,81.8 L273.4,80.1 L273.7,78.5 L274.1,76.9 L274.4,75.4 L274.8,74.0 L275.2,72.6 L275.5,71.3 L275.9,70.1 L276.2,68.9 L276.6,67.7 L277.0,66.7 L277.3,65.6 L277.7,64.7 L278.0,63.8 L278.4,62.9 L278.8,62.1 L279.1,61.3 L279.5,60.6 L279.8,60.0 L280.2,59.4 L280.6,58.8 L280.9,58.3 L281.3,57.8 L281.6,57.4 L282.0,57.0 L282.4,56.7 L282.7,56.4 L283.1,56.1 L283.4,55.9 L283.8,55.7 L284.2,55.6 L284.5,55.5 L284.9,55.4 L285.2,55.4 L285.6,55.4 L286.0,55.5 L286.3,55.5 L286.7,55.7 L287.0,55.8 L287.4,56.0 L287.8,56.2 L288.1,56.4 L288.5,56.7 L288.8,57.0 L289.2,57.3 L289.6,57.6 L289.9,58.0 L290.3,58.4 L290.6,58.8 L291.0,59.2 L291.4,59.7 L291.7,60.2 L292.1,60.7 L292.4,61.2 L292.8,61.8 L293.2,62.3 L293.5,62.9 L293.9,63.5 L294.2,64.1 L294.6,64.7 L295.0,65.3 L295.3,66.0 L295.7,66.6 L296.0,67.3 L296.4,67.9 L296.8,68.6 L297.1,69.3 L297.5,70.0 L297.8,70.7 L298.2,71.4 L298.6,72.1 L298.9,72.8 L299.3,73.6 L299.6,74.3 L300.0,75.0 L300.4,75.7 L300.7,76.4 L301.1,77.2 L301.4,77.9 L301.8,78.6 L302.2,79.3 L302.5,80.0 L302.9,80.7 L303.2,81.4 L303.6,82.1 L304.0,82.7 L304.3,83.4 L304.7,84.0 L305.0,84.7 L305.4,85.3 L305.8,85.9 L306.1,86.5 L306.5,87.1 L306.8,87.7 L307.2,88.2 L307.6,88.8 L307.9,89.3 L308.3,89.8 L308.6,90.3 L309.0,90.8 L309.4,91.2 L309.7,91.6 L310.1,92.0 L310.4,92.4 L310.8,92.7 L311.2,93.0 L311.5,93.3 L311.9,93.6 L312.2,93.8 L312.6,94.0 L313.0,94.2 L313.3,94.3 L313.7,94.5 L314.0,94.5 L314.4,94.6 L314.8,94.6 L315.1,94.6 L315.5,94.5 L315.8,94.4 L316.2,94.3 L316.6,94.1 L316.9,93.9 L317.3,93.6 L317.6,93.3 L318.0,93.0 L318.4,92.6 L318.7,92.2 L319.1,91.7 L319.4,91.2 L319.8,90.6 L320.2,90.0 L320.5,89.4 L320.9,88.7 L321.2,87.9 L321.6,87.1 L322.0,86.2 L322.3,85.3 L322.7,84.4 L323.0,83.3 L323.4,82.3 L323.8,81.1 L324.1,79.9 L324.5,78.7 L324.8,77.4 L325.2,76.0 L325.6,74.6 L325.9,73.1 L326.3,71.5 L326.6,69.9 L327.0,68.2 L327.4,66.5 L327.7,64.7 L328.1,62.8 L328.4,60.9 L328.8,58.9 L329.2,56.8 L329.5,54.6 L329.9,52.4 L330.2,50.1 L330.6,47.8 L331.0,45.3 L331.3,42.8 L331.7,40.2 L332.0,37.6 L332.4,34.8 L332.8,32.0 L333.1,29.1 L333.5,26.1 L333.8,23.1" stroke="#2a7ab0" fill="none" stroke-width="2"/><text x="300.0" y="152.0" text-anchor="middle" font-size="14" fill="currentColor" stroke="none">y = x³ − 2x</text><text x="300.0" y="172.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">cubic</text><line x1="368.0" y1="75.0" x2="472.0" y2="75.0" stroke="currentColor" stroke-width="1" marker-end="url(#ah-g09-a)"/><line x1="420.0" y1="127.0" x2="420.0" y2="20.0" stroke="currentColor" stroke-width="1" marker-end="url(#ah-g09-a)"/><path d="M369.6,81.4 L369.8,81.5 L370.0,81.5 L370.3,81.5 L370.5,81.5 L370.7,81.6 L370.9,81.6 L371.1,81.6 L371.4,81.7 L371.6,81.7 L371.8,81.7 L372.0,81.8 L372.2,81.8 L372.5,81.8 L372.7,81.8 L372.9,81.9 L373.1,81.9 L373.3,81.9 L373.6,82.0 L373.8,82.0 L374.0,82.0 L374.2,82.1 L374.5,82.1 L374.7,82.1 L374.9,82.2 L375.1,82.2 L375.3,82.3 L375.6,82.3 L375.8,82.3 L376.0,82.4 L376.2,82.4 L376.4,82.4 L376.7,82.5 L376.9,82.5 L377.1,82.6 L377.3,82.6 L377.5,82.6 L377.8,82.7 L378.0,82.7 L378.2,82.8 L378.4,82.8 L378.6,82.8 L378.9,82.9 L379.1,82.9 L379.3,83.0 L379.5,83.0 L379.7,83.0 L380.0,83.1 L380.2,83.1 L380.4,83.2 L380.6,83.2 L380.8,83.3 L381.1,83.3 L381.3,83.4 L381.5,83.4 L381.7,83.5 L381.9,83.5 L382.2,83.6 L382.4,83.6 L382.6,83.7 L382.8,83.7 L383.1,83.8 L383.3,83.8 L383.5,83.9 L383.7,83.9 L383.9,84.0 L384.2,84.0 L384.4,84.1 L384.6,84.2 L384.8,84.2 L385.0,84.3 L385.3,84.3 L385.5,84.4 L385.7,84.4 L385.9,84.5 L386.1,84.6 L386.4,84.6 L386.6,84.7 L386.8,84.8 L387.0,84.8 L387.2,84.9 L387.5,85.0 L387.7,85.0 L387.9,85.1 L388.1,85.2 L388.3,85.2 L388.6,85.3 L388.8,85.4 L389.0,85.5 L389.2,85.5 L389.4,85.6 L389.7,85.7 L389.9,85.8 L390.1,85.8 L390.3,85.9 L390.5,86.0 L390.8,86.1 L391.0,86.2 L391.2,86.3 L391.4,86.3 L391.6,86.4 L391.9,86.5 L392.1,86.6 L392.3,86.7 L392.5,86.8 L392.8,86.9 L393.0,87.0 L393.2,87.1 L393.4,87.2 L393.6,87.3 L393.9,87.4 L394.1,87.5 L394.3,87.6 L394.5,87.7 L394.7,87.8 L395.0,87.9 L395.2,88.1 L395.4,88.2 L395.6,88.3 L395.8,88.4 L396.1,88.5 L396.3,88.7 L396.5,88.8 L396.7,88.9 L396.9,89.1 L397.2,89.2 L397.4,89.3 L397.6,89.5 L397.8,89.6 L398.0,89.8 L398.3,89.9 L398.5,90.1 L398.7,90.2 L398.9,90.4 L399.1,90.5 L399.4,90.7 L399.6,90.9 L399.8,91.0 L400.0,91.2 L400.2,91.4 L400.5,91.6 L400.7,91.8 L400.9,92.0 L401.1,92.2 L401.4,92.4 L401.6,92.6 L401.8,92.8 L402.0,93.0 L402.2,93.2 L402.5,93.5 L402.7,93.7 L402.9,93.9 L403.1,94.2 L403.3,94.4 L403.6,94.7 L403.8,95.0 L404.0,95.2 L404.2,95.5 L404.4,95.8 L404.7,96.1 L404.9,96.4 L405.1,96.7 L405.3,97.1 L405.5,97.4 L405.8,97.8 L406.0,98.1 L406.2,98.5 L406.4,98.9 L406.6,99.3 L406.9,99.7 L407.1,100.1 L407.3,100.5 L407.5,101.0 L407.7,101.4 L408.0,101.9 L408.2,102.4 L408.4,103.0 L408.6,103.5 L408.8,104.1 L409.1,104.6 L409.3,105.3 L409.5,105.9 L409.7,106.6 L410.0,107.2 L410.2,108.0 L410.4,108.7 L410.6,109.5 L410.8,110.3 L411.1,111.2 L411.3,112.1 L411.5,113.1 L411.7,114.1 L411.9,115.2 L412.2,116.3 L412.4,117.5 L412.6,118.8 L412.8,120.1 L413.0,121.5 L413.3,123.1 L413.5,124.7 L413.7,126.4" stroke="#2a7ab0" fill="none" stroke-width="2"/><path d="M426.3,23.6 L426.5,25.3 L426.7,26.9 L427.0,28.5 L427.2,29.9 L427.4,31.2 L427.6,32.5 L427.8,33.7 L428.1,34.8 L428.3,35.9 L428.5,36.9 L428.7,37.9 L428.9,38.8 L429.2,39.7 L429.4,40.5 L429.6,41.3 L429.8,42.0 L430.0,42.8 L430.3,43.4 L430.5,44.1 L430.7,44.7 L430.9,45.4 L431.2,45.9 L431.4,46.5 L431.6,47.0 L431.8,47.6 L432.0,48.1 L432.3,48.6 L432.5,49.0 L432.7,49.5 L432.9,49.9 L433.1,50.3 L433.4,50.7 L433.6,51.1 L433.8,51.5 L434.0,51.9 L434.2,52.2 L434.5,52.6 L434.7,52.9 L434.9,53.3 L435.1,53.6 L435.3,53.9 L435.6,54.2 L435.8,54.5 L436.0,54.8 L436.2,55.0 L436.4,55.3 L436.7,55.6 L436.9,55.8 L437.1,56.1 L437.3,56.3 L437.5,56.5 L437.8,56.8 L438.0,57.0 L438.2,57.2 L438.4,57.4 L438.6,57.6 L438.9,57.8 L439.1,58.0 L439.3,58.2 L439.5,58.4 L439.8,58.6 L440.0,58.8 L440.2,59.0 L440.4,59.1 L440.6,59.3 L440.9,59.5 L441.1,59.6 L441.3,59.8 L441.5,59.9 L441.7,60.1 L442.0,60.2 L442.2,60.4 L442.4,60.5 L442.6,60.7 L442.8,60.8 L443.1,60.9 L443.3,61.1 L443.5,61.2 L443.7,61.3 L443.9,61.5 L444.2,61.6 L444.4,61.7 L444.6,61.8 L444.8,61.9 L445.0,62.1 L445.3,62.2 L445.5,62.3 L445.7,62.4 L445.9,62.5 L446.1,62.6 L446.4,62.7 L446.6,62.8 L446.8,62.9 L447.0,63.0 L447.2,63.1 L447.5,63.2 L447.7,63.3 L447.9,63.4 L448.1,63.5 L448.4,63.6 L448.6,63.7 L448.8,63.7 L449.0,63.8 L449.2,63.9 L449.5,64.0 L449.7,64.1 L449.9,64.2 L450.1,64.2 L450.3,64.3 L450.6,64.4 L450.8,64.5 L451.0,64.5 L451.2,64.6 L451.4,64.7 L451.7,64.8 L451.9,64.8 L452.1,64.9 L452.3,65.0 L452.5,65.0 L452.8,65.1 L453.0,65.2 L453.2,65.2 L453.4,65.3 L453.6,65.4 L453.9,65.4 L454.1,65.5 L454.3,65.6 L454.5,65.6 L454.7,65.7 L455.0,65.7 L455.2,65.8 L455.4,65.8 L455.6,65.9 L455.8,66.0 L456.1,66.0 L456.3,66.1 L456.5,66.1 L456.7,66.2 L456.9,66.2 L457.2,66.3 L457.4,66.3 L457.6,66.4 L457.8,66.4 L458.1,66.5 L458.3,66.5 L458.5,66.6 L458.7,66.6 L458.9,66.7 L459.2,66.7 L459.4,66.8 L459.6,66.8 L459.8,66.9 L460.0,66.9 L460.3,67.0 L460.5,67.0 L460.7,67.0 L460.9,67.1 L461.1,67.1 L461.4,67.2 L461.6,67.2 L461.8,67.2 L462.0,67.3 L462.2,67.3 L462.5,67.4 L462.7,67.4 L462.9,67.4 L463.1,67.5 L463.3,67.5 L463.6,67.6 L463.8,67.6 L464.0,67.6 L464.2,67.7 L464.4,67.7 L464.7,67.7 L464.9,67.8 L465.1,67.8 L465.3,67.9 L465.5,67.9 L465.8,67.9 L466.0,68.0 L466.2,68.0 L466.4,68.0 L466.7,68.1 L466.9,68.1 L467.1,68.1 L467.3,68.2 L467.5,68.2 L467.8,68.2 L468.0,68.2 L468.2,68.3 L468.4,68.3 L468.6,68.3 L468.9,68.4 L469.1,68.4 L469.3,68.4 L469.5,68.5 L469.7,68.5 L470.0,68.5 L470.2,68.5 L470.4,68.6" stroke="#2a7ab0" fill="none" stroke-width="2"/><text x="420.0" y="152.0" text-anchor="middle" font-size="14" fill="currentColor" stroke="none">y = 1/x</text><text x="420.0" y="172.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">reciprocal</text><line x1="488.0" y1="75.0" x2="592.0" y2="75.0" stroke="currentColor" stroke-width="1" marker-end="url(#ah-g09-a)"/><line x1="540.0" y1="127.0" x2="540.0" y2="20.0" stroke="currentColor" stroke-width="1" marker-end="url(#ah-g09-a)"/><path d="M486.0,72.8 L486.4,72.7 L486.8,72.7 L487.2,72.6 L487.7,72.6 L488.1,72.6 L488.5,72.5 L488.9,72.5 L489.3,72.4 L489.7,72.4 L490.1,72.4 L490.6,72.3 L491.0,72.3 L491.4,72.2 L491.8,72.2 L492.2,72.1 L492.6,72.1 L493.0,72.0 L493.5,72.0 L493.9,72.0 L494.3,71.9 L494.7,71.9 L495.1,71.8 L495.5,71.8 L495.9,71.7 L496.4,71.6 L496.8,71.6 L497.2,71.5 L497.6,71.5 L498.0,71.4 L498.4,71.4 L498.8,71.3 L499.2,71.3 L499.7,71.2 L500.1,71.1 L500.5,71.1 L500.9,71.0 L501.3,70.9 L501.7,70.9 L502.1,70.8 L502.6,70.7 L503.0,70.7 L503.4,70.6 L503.8,70.5 L504.2,70.5 L504.6,70.4 L505.0,70.3 L505.5,70.2 L505.9,70.2 L506.3,70.1 L506.7,70.0 L507.1,69.9 L507.5,69.8 L507.9,69.8 L508.4,69.7 L508.8,69.6 L509.2,69.5 L509.6,69.4 L510.0,69.3 L510.4,69.2 L510.8,69.1 L511.3,69.0 L511.7,69.0 L512.1,68.9 L512.5,68.8 L512.9,68.7 L513.3,68.6 L513.7,68.5 L514.2,68.3 L514.6,68.2 L515.0,68.1 L515.4,68.0 L515.8,67.9 L516.2,67.8 L516.6,67.7 L517.0,67.6 L517.5,67.4 L517.9,67.3 L518.3,67.2 L518.7,67.1 L519.1,66.9 L519.5,66.8 L519.9,66.7 L520.4,66.6 L520.8,66.4 L521.2,66.3 L521.6,66.1 L522.0,66.0 L522.4,65.8 L522.8,65.7 L523.3,65.6 L523.7,65.4 L524.1,65.2 L524.5,65.1 L524.9,64.9 L525.3,64.8 L525.7,64.6 L526.2,64.4 L526.6,64.3 L527.0,64.1 L527.4,63.9 L527.8,63.7 L528.2,63.6 L528.6,63.4 L529.1,63.2 L529.5,63.0 L529.9,62.8 L530.3,62.6 L530.7,62.4 L531.1,62.2 L531.5,62.0 L532.0,61.8 L532.4,61.6 L532.8,61.4 L533.2,61.1 L533.6,60.9 L534.0,60.7 L534.4,60.5 L534.9,60.2 L535.3,60.0 L535.7,59.8 L536.1,59.5 L536.5,59.3 L536.9,59.0 L537.3,58.8 L537.8,58.5 L538.2,58.2 L538.6,58.0 L539.0,57.7 L539.4,57.4 L539.8,57.1 L540.2,56.8 L540.6,56.5 L541.1,56.2 L541.5,55.9 L541.9,55.6 L542.3,55.3 L542.7,55.0 L543.1,54.7 L543.5,54.4 L544.0,54.0 L544.4,53.7 L544.8,53.4 L545.2,53.0 L545.6,52.7 L546.0,52.3 L546.4,51.9 L546.9,51.6 L547.3,51.2 L547.7,50.8 L548.1,50.4 L548.5,50.0 L548.9,49.6 L549.3,49.2 L549.8,48.8 L550.2,48.4 L550.6,47.9 L551.0,47.5 L551.4,47.1 L551.8,46.6 L552.2,46.2 L552.7,45.7 L553.1,45.2 L553.5,44.7 L553.9,44.3 L554.3,43.8 L554.7,43.3 L555.1,42.8 L555.6,42.2 L556.0,41.7 L556.4,41.2 L556.8,40.6 L557.2,40.1 L557.6,39.5 L558.0,39.0 L558.5,38.4 L558.9,37.8 L559.3,37.2 L559.7,36.6 L560.1,36.0 L560.5,35.3 L560.9,34.7 L561.3,34.0 L561.8,33.4 L562.2,32.7 L562.6,32.0 L563.0,31.3 L563.4,30.6 L563.8,29.9 L564.2,29.2 L564.7,28.5 L565.1,27.7 L565.5,27.0 L565.9,26.2 L566.3,25.4 L566.7,24.6 L567.1,23.8 L567.6,23.0" stroke="#2a7ab0" fill="none" stroke-width="2"/><text x="540.0" y="152.0" text-anchor="middle" font-size="14" fill="currentColor" stroke="none">y = 2ˣ</text><text x="540.0" y="172.0" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">exponential</text></svg>

*The five basic shapes. Learn the shape, the intercepts and any asymptotes; a sketch needs these, not an accurate plot.*

### Drawing graphs from a table

1. Complete the table carefully — use brackets for negatives on the calculator: (−2)² − 2(−2) − 3 = 5.
2. Use the symmetry of a quadratic table to check your values.
3. Plot every point accurately (a small cross or dot).
4. Join with a **smooth curve** through all the points — not straight segments, not a thick line. A quadratic's minimum is a curve, not a flat bottom or a point.
5. Do not join the two branches of a reciprocal graph across the asymptote.

### Solving equations using graphs

**f(x) = 0** → read the x-coordinates where the curve crosses the **x-axis**.
**f(x) = k** → draw the horizontal line **y = k**; read the x-coordinates where it meets the curve.
**f(x) = g(x)** → draw y = g(x); read the x-coordinates of the **points of intersection**.

**Which line must you draw?** Rearrange the new equation so that one side is the curve you have already drawn. The other side is the line.

Graph drawn: y = x² − 2x − 3. Equation to solve: x² − 4x + 1 = 0.
Add 2x − 4 to both sides: x² − 4x + 1 + 2x − 4 = 2x − 4 → x² − 2x − 3 = 2x − 4.
Draw **y = 2x − 4**.

Tip: subtract the new equation's left side from the curve's equation: (x² − 2x − 3) − (x² − 4x + 1) = 2x − 4.

- Read values to the accuracy of the grid (usually 1 decimal place); answers are accepted within a range.
- Give **all** solutions in the range drawn (a cubic may have three).
- "Number of solutions" = number of intersections.

## Worked examples

**1.** (a) Complete the table of values for y = x² − 2x − 3. [2]

| x | −2 | −1 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|---|
| y | 5 | 0 | −3 | −4 | −3 | 0 | 5 |

(b) Draw the graph for −2 ≤ x ≤ 4. [4]
(c) Use your graph to solve x² − 2x − 3 = 2. [2]

- (a) **B2** for all correct (B1 for 4 or 5 correct)
- (b) **B4** for a correct smooth curve through all 7 points (B3 for 6 or 7 points plotted correctly; B2 for 4 or 5; B1 for 2 or 3)
- (c) Line y = 2 drawn, or intersections used — **M1**; **x ≈ −1.4 and x ≈ 3.4** — **A1** (exact values −1.45 and 3.45; answers in a small range around these accepted)

**2.** The graph of y = x² − 2x − 3 has been drawn. Find the equation of the straight line that must be drawn to solve x² − 4x + 1 = 0. [2]

- (x² − 2x − 3) − (x² − 4x + 1) — **M1**
- **y = 2x − 4** — **A1**

**3.** Find the equation of the line through (1, 5) and (4, −1). [3]

- gradient (−1 − 5)/(4 − 1) — **M1**
- substitute a point into y = −2x + c — **M1**
- **y = −2x + 7** — **A1**

## Common mistakes

- Table errors with negative x: (−2)² entered as −2² = −4.
- Joining points with straight lines (ruled) or drawing a flat-bottomed parabola; joining across a reciprocal asymptote.
- Plotting points wrongly because the scales on the two axes are different — read the scale.
- Giving y-values instead of x-values as the solution of an equation.
- Missing one of the solutions, or reading the wrong curve when two are drawn.
- Perpendicular gradient: using −2 instead of −½ for a line of gradient 2.
- Reading the gradient of 2x + 3y = 12 as 2 without rearranging.

## Practice questions

1. Complete the table for y = x³ − 3x for x = −2, −1, 0, 1, 2. [2]
2. The graph of y = x³ − 3x has been drawn. Find the equation of the straight line that must be drawn to solve x³ − 5x + 1 = 0. [2]
3. Find the equation of the line parallel to y = 3x − 2 that passes through (2, 1). [2]
4. A is (−2, 7) and B is (4, −1). Find (a) the midpoint of AB [2] (b) the length of AB. [3]
5. Find the equation of the line perpendicular to y = −½x + 1 that passes through (3, 4). [3]
6. Match each equation to its description: y = 2ˣ, y = −2/x, y = 4 − x², y = x³.
   A: ∩-shaped parabola with maximum (0, 4). B: S-shaped curve through the origin, rising. C: through (0, 1), approaches the negative x-axis. D: two branches in the 2nd and 4th quadrants. [2]
7. Using the graph of y = 2ˣ, an estimate of the solution of 2ˣ = 5 is needed. Which line would you draw? Calculate a value, correct to 1 decimal place, to check your reading by trying values of x. [3]
8. The graphs of y = 5/x and y = x + 1 are drawn. Show that the x-coordinates of their points of intersection satisfy x² + x − 5 = 0, and find them to 2 decimal places. [4]
9. Find the gradient and the coordinates of the intercepts of 2x + 3y = 12. [3]

<details><summary>Answers</summary>

1. x = −2: −2; −1: 2; 0: 0; 1: −2; 2: 2.
2. (x³ − 3x) − (x³ − 5x + 1) = 2x − 1 → **y = 2x − 1**
3. y = 3x + c, 1 = 6 + c → **y = 3x − 5**
4. (a) **(1, 3)** (b) √(6² + 8²) = √100 = **10**
5. gradient 2; 4 = 6 + c → **y = 2x − 2**
6. y = 2ˣ → **C**; y = −2/x → **D**; y = 4 − x² → **A**; y = x³ → **B**
7. Draw **y = 5**. 2^2.3 = 4.92, 2^2.4 = 5.28, 2^2.35 = 5.10 → **x ≈ 2.3**
8. 5/x = x + 1 → 5 = x² + x → x² + x − 5 = 0; x = (−1 ± √21)/2 → **1.79 and −2.79**
9. y = −⅔x + 4 → gradient **−⅔**; intercepts **(0, 4)** and **(6, 0)**

</details>

## Plan for this hour

- **10 min** – Read the notes; learn the graph-shapes table.
- **15 min** – Summary card: sketch each graph type on one page with key features; write the "which line to draw" method.
- **30 min** – Practice questions; for Q1 also draw the graph on squared/graph paper and solve x³ − 3x = 1 from it.
- **5 min** – Error log.
