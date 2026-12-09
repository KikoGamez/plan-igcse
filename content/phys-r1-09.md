# Circuits and safety

> **In the exam:** In Co-ordinated Sciences 0973 (Extended) Physics questions appear alongside Biology and Chemistry. Paper 2 (Multiple Choice, 45 min, 40 questions across all three sciences): typically 1–3 items here (series/parallel rules, combined resistance, fuses, earthing). Paper 4 (Theory, 2 h, 120 marks): a common Physics question of 5–9 marks (combined resistance, branch currents, P = IV and E = IVt, cost in kW h, choosing a fuse, explaining earthing). Paper 6 (Alternative to Practical, 1 h 30 min, 60 marks): "electric circuits, including the connection and reconnection of these circuits, and the measurement of current and potential difference" is a named practical context.

## What you need to know

Syllabus sections P4.2.5, P4.3 and P4.4 (Core, then *Supplement* for Extended).

- Electric circuits transfer energy from a source of electrical energy (cell, mains) to the circuit components and then to the surroundings.
- Recall and use P = IV and E = IVt; define the kilowatt-hour (kW h) and calculate the cost of using electrical appliances.
- Draw and interpret circuit diagrams containing cells, batteries, power supplies, switches, resistors (fixed and variable), heaters, lamps, motors, ammeters, voltmeters and fuses, and know how these components behave. *Supplement:* also generators and light-emitting diodes (LEDs).
- Series: the current at every point is the same; calculate the combined resistance of two or more resistors in series.
- Construct and use series and parallel circuits; know the advantages of connecting lamps in parallel; in a parallel circuit the current from the source is larger than the current in each branch; the combined resistance of two resistors in parallel is less than either resistor by itself.
- *Supplement:* the sum of the currents entering a junction equals the sum of the currents leaving it; the total p.d. across components in series is the sum of the individual p.d.s; the p.d. across each parallel branch is the p.d. across the whole arrangement; calculate the combined resistance of two resistors in parallel.
- Describe the heating effect of current; state the hazards of damaged insulation, overheating cables, damp conditions, and excess current from overloading plugs, extension leads and sockets.
- Explain the use and operation of trip switches and fuses and choose appropriate fuse ratings and trip switch settings (RCDs not required).
- Explain why the outer casing of an electrical appliance must be either non-conducting (double-insulated) or earthed.

**Not in 0973** (they are in Physics 0625): potential dividers, thermistors, LDRs, relays, diodes other than LEDs, and P = I²R in circuit work (P = I²R appears only with transformers and power cables). Skip them.

## Notes

### Equations

| Equation | Symbols and units |
|---|---|
| P = IV | P power (W), I current (A), V p.d. (V) |
| E = IVt | E energy (J), t time (s) |
| energy (kW h) = power (kW) × time (h); cost = energy in kW h × price per kW h | 1 kW h = 3.6 × 10⁶ J |
| R = V ÷ I | (from the previous topic) |
| Series: R = R₁ + R₂ + … | R resistance (Ω) |
| Parallel (two resistors) *(Supplement)*: 1/R = 1/R₁ + 1/R₂, or R = R₁R₂ ÷ (R₁ + R₂) | Ω |
| Series: V = V₁ + V₂ + …; parallel: same p.d. across each branch *(Supplement)* | V |
| Junction: I = I₁ + I₂ *(Supplement)* | A |

### Series circuits

- One path. Same current through every component.
- The supply p.d. is shared between the components: V = V₁ + V₂ (Supplement). Bigger resistance → bigger share of the p.d.
- Total resistance = sum. Adding a resistor increases the total resistance and decreases the current.
- Lamps in series: if one breaks, all go out; they share the p.d. so they are dimmer.

### Parallel circuits

- Each branch is connected directly across the supply: each branch has the full supply p.d.
- Current from the supply = sum of the branch currents (Supplement: charge is conserved at a junction), so it is larger than the current in any one branch.
- Combined resistance is **less than the smallest** resistor. Adding another branch decreases the total resistance and increases the supply current.
- **Advantages of lamps in parallel (house lighting):** each lamp gets the full supply p.d. (full brightness); each can be switched on and off independently; if one fails, the others stay on.

<svg viewBox="0 0 600 260" role="img" aria-label="Left: two lamps in series with a cell. Right: two lamps in parallel with a cell; the supply current splits into I1 and I2" style="max-width:100%;height:auto">
<g fill="none" stroke="currentColor" stroke-width="1.8"><path d="M145 50 H40 V180 H98 M122 180 H178 M202 180 H260 V50 H155"/><path d="M445 50 H340 V180 H438 M462 180 H560 V50 H455 M340 120 H438 M462 120 H560"/><circle cx="110" cy="180" r="12"/><circle cx="190" cy="180" r="12"/><circle cx="450" cy="120" r="12"/><circle cx="450" cy="180" r="12"/><path d="M101.5 171.5 L118.5 188.5 M101.5 188.5 L118.5 171.5 M181.5 171.5 L198.5 188.5 M181.5 188.5 L198.5 171.5 M441.5 111.5 L458.5 128.5 M441.5 128.5 L458.5 111.5 M441.5 171.5 L458.5 188.5 M441.5 188.5 L458.5 171.5"/><path d="M145 36 V64 M445 36 V64"/><path d="M155 43 V57 M455 43 V57" stroke-width="4"/></g>
<circle cx="340" cy="120" r="3.5" fill="currentColor"/><circle cx="560" cy="120" r="3.5" fill="currentColor"/>
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle"><text x="150" y="22" font-size="14">series</text><text x="450" y="22" font-size="14">parallel</text><text x="110" y="208">V₁</text><text x="190" y="208">V₂</text><text x="332" y="90" text-anchor="end">I</text><text x="395" y="112">I₁</text><text x="395" y="172">I₂</text><text x="150" y="232">same current everywhere</text><text x="150" y="250">V = V₁ + V₂ ;  R = R₁ + R₂</text><text x="450" y="232" fill="#2a7ab0">I = I₁ + I₂</text><text x="450" y="250">same p.d. across each branch</text></g>
</svg>

*Series: one path, current the same everywhere, p.d. shared. Parallel: each branch gets the full p.d.; the supply current is the sum of the branch currents.*

### Solving a combined circuit (Supplement method)

1. Combine each parallel pair into one resistance.
2. Add series resistances → total R.
3. I_total = V_supply ÷ R_total.
4. Find the p.d. across each series section with V = IR.
5. Find branch currents with I = V ÷ R (branch p.d. ÷ branch resistance).

### Components

| Component | Behaviour |
|---|---|
| Cell / battery / power supply | source of e.m.f. (d.c.) |
| Generator *(S)* | source of e.m.f. (a.c. or d.c.) |
| Switch | opens or closes the circuit |
| Fixed resistor | constant resistance |
| Variable resistor | resistance can be changed → controls the current (e.g. dimmer) |
| Lamp | lights when current flows |
| Heater | transfers electrical energy to internal (thermal) energy |
| Motor | transfers electrical energy to kinetic energy |
| Ammeter / voltmeter | measures current (in series) / p.d. (in parallel) |
| Fuse | thin wire that melts if the current exceeds its rating |
| LED *(S)* | lets current flow in one direction only and emits light when it does |

<svg viewBox="0 0 600 250" role="img" aria-label="Circuit symbols: cell, battery, d.c. and a.c. power supplies, switch, fixed and variable resistors, heater, lamp, fuse, ammeter, voltmeter, motor, generator and LED" style="max-width:100%;height:auto">
<defs><marker id="p9a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="5" markerHeight="5" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<g fill="none" stroke="currentColor" stroke-width="1.8"><path d="M15 40 H56 M64 40 H105"/><path d="M56 26 V54"/><path d="M64 33 V47" stroke-width="4"/><path d="M135 40 H166 M194 40 H225"/><path d="M166 26 V54 M188 26 V54"/><path d="M172 33 V47 M194 33 V47" stroke-width="4"/><path d="M174 40 H186" stroke-dasharray="2 2"/><path d="M255 40 H284 M316 40 H345"/><circle cx="288" cy="40" r="4"/><circle cx="312" cy="40" r="4"/><path d="M375 40 H404 M436 40 H465"/><circle cx="408" cy="40" r="4"/><circle cx="432" cy="40" r="4"/><path d="M414 40 q3 -6 6 0 t6 0"/><path d="M495 40 H525 M555 40 H585"/><circle cx="525" cy="40" r="2.5" fill="currentColor"/><circle cx="555" cy="40" r="2.5" fill="currentColor"/><path d="M525 40 L553 26"/><path d="M15 122 H40 M80 122 H105"/><rect x="40" y="115" width="40" height="14"/><path d="M135 122 H160 M200 122 H225"/><rect x="160" y="115" width="40" height="14"/><path d="M160 137 L198 109" marker-end="url(#p9a)"/><path d="M255 122 H272 M328 122 H345"/><rect x="272" y="115" width="56" height="14"/><path d="M286 115 V129 M300 115 V129 M314 115 V129"/><path d="M375 122 H408 M432 122 H465"/><circle cx="420" cy="122" r="12"/><path d="M411.5 113.5 L428.5 130.5 M411.5 130.5 L428.5 113.5"/><path d="M495 122 H585"/><rect x="522" y="116" width="36" height="12"/><path d="M15 204 H47 M73 204 H105"/><circle cx="60" cy="204" r="13"/><text x="60" y="209" stroke="none" fill="currentColor" text-anchor="middle" font-size="14" font-weight="bold" font-family="sans-serif">A</text><path d="M135 204 H167 M193 204 H225"/><circle cx="180" cy="204" r="13"/><text x="180" y="209" stroke="none" fill="currentColor" text-anchor="middle" font-size="14" font-weight="bold" font-family="sans-serif">V</text><path d="M255 204 H287 M313 204 H345"/><circle cx="300" cy="204" r="13"/><text x="300" y="209" stroke="none" fill="currentColor" text-anchor="middle" font-size="14" font-weight="bold" font-family="sans-serif">M</text><path d="M375 204 H407 M433 204 H465"/><circle cx="420" cy="204" r="13"/><text x="420" y="209" stroke="none" fill="currentColor" text-anchor="middle" font-size="14" font-weight="bold" font-family="sans-serif">G</text><path d="M495 204 H530 M548 204 H585"/><polygon points="530,194 530,214 548,204"/><path d="M548 194 V214"/><path d="M536 191 L546 180" marker-end="url(#p9a)"/><path d="M544 191 L554 180" marker-end="url(#p9a)"/></g>
<g fill="currentColor" font-family="sans-serif" font-size="12" text-anchor="middle"><text x="60" y="78">cell</text><text x="180" y="78">battery</text><text x="300" y="78">power supply (d.c.)</text><text x="420" y="78">a.c. power supply</text><text x="540" y="78">switch (open)</text><text x="60" y="160">fixed resistor</text><text x="180" y="160">variable resistor</text><text x="300" y="160">heater</text><text x="420" y="160">lamp</text><text x="540" y="160">fuse</text><text x="60" y="242">ammeter</text><text x="180" y="242">voltmeter</text><text x="300" y="242">motor</text><text x="420" y="242">generator (S)</text><text x="540" y="242">LED (S)</text><text x="288" y="30">+</text><text x="312" y="30">−</text></g>
</svg>

*Circuit symbols you must draw and recognise (the long thin plate of a cell is +). Generator and LED are Supplement.*

### Electrical safety

- **Heating effect:** a current in a resistance transfers energy to internal (thermal) energy — useful in heaters, kettles and fuses; dangerous in overloaded cables.
- **Hazards:** damaged insulation (touching a bare wire → electric shock; wires touching → short circuit, fire); overheating cables (too large a current or too thin a cable → fire); damp conditions (water conducts → shock); overloading plugs, extension leads and multiple sockets (total current too large → cables overheat → fire).
- **Fuse:** a thin wire that heats up and melts if the current exceeds its rating, breaking the circuit and stopping the current. Choose the rating **just above** the normal working current (common ratings 3 A, 5 A, 13 A).
- **Trip switch (circuit breaker):** automatically opens a switch when the current exceeds a set value; it can be reset and acts faster than a fuse. Choose its setting just above the normal current.
- **Earthing:** the metal casing is connected by the earth wire to the ground. If a fault makes the casing live, a large current flows through the low-resistance earth wire; this melts the fuse (or trips the switch), disconnecting the supply, so the user does not get a shock.
- **Double insulation:** the outer casing is non-conducting (plastic), so it cannot become live; no earth wire is needed.

### Paper 6 skills for this topic

- Draw complete circuit diagrams with standard symbols and a ruler; meters correctly placed.
- Check meter zero, use suitable ranges, record I and V to the precision of the meter (e.g. 0.02 A, 0.1 V).
- Typical tasks: compare lamps in series and in parallel; check that "the sum of the branch currents equals the supply current within the limits of experimental accuracy"; investigate how combined resistance changes when resistors are added.
- Switch off between readings so components do not heat up.

## Key terms and definitions

| Term | Definition |
|---|---|
| Kilowatt-hour | Energy transferred by a 1 kW appliance in 1 hour (3.6 × 10⁶ J) |
| Fuse | Thin wire that melts and breaks the circuit when the current exceeds its rating |
| Trip switch (circuit breaker) | Automatic switch that opens when the current exceeds a set value; can be reset |
| Earthing | Connecting the metal casing to the ground through the earth wire, giving a low-resistance path for a fault current |
| Double insulated | Appliance with a non-conducting outer casing, so no earth wire is needed |

## Worked examples

**1.** A 6.0 Ω and a 3.0 Ω resistor are in parallel; this combination is in series with a 4.0 Ω resistor and a 12 V battery. Calculate (a) the total resistance, [2] (b) the current from the battery, [1] (c) the current in the 3.0 Ω resistor. [2]

- (a) parallel: 1/R = 1/6.0 + 1/3.0 = 1/2.0 → 2.0 Ω (C1); total = 2.0 + 4.0 = **6.0 Ω** (A1)
- (b) I = 12 ÷ 6.0 = **2.0 A** (B1)
- (c) p.d. across parallel part = 2.0 × 2.0 = 4.0 V (C1); I = 4.0 ÷ 3.0 = **1.3 A** (A1)

**2.** Two lamps of resistance 6.0 Ω and 12 Ω are connected in parallel to a 6.0 V supply. Calculate (a) the current in each lamp, [2] (b) the current from the supply, [1] (c) the combined resistance. [2]

- (a) 6.0 ÷ 6.0 = **1.0 A** (B1); 6.0 ÷ 12 = **0.50 A** (B1)
- (b) 1.0 + 0.50 = **1.5 A** (B1)
- (c) R = 6.0 ÷ 1.5 (or 6.0 × 12 ÷ 18) (C1) = **4.0 Ω** (A1)

**3.** A kettle is rated 2.3 kW, 230 V. Fuses of 3 A, 5 A and 13 A are available. Calculate the working current and choose the fuse. [3]

- I = P ÷ V = 2300 ÷ 230 (C1) = 10 A (A1)
- **13 A** — the smallest rating above the working current (B1)

**4.** A 2.5 kW heater is used for 3.0 hours a day for 30 days. Electricity costs €0.20 per kW h. Calculate the cost. [2]

- energy = 2.5 × 3.0 × 30 = 225 kW h (C1)
- cost = 225 × 0.20 = **€45** (A1)

## Common mistakes

- Adding parallel resistors as if in series, or forgetting to take the reciprocal at the end of 1/R = 1/R₁ + 1/R₂.
- Saying "current is used up" by components — the current is the same all round a series circuit.
- Using the supply p.d. across a component that is in series with others.
- Choosing a fuse below the working current, or far too high (e.g. 13 A for a 1 A lamp).
- Saying the earth wire "stops" the current — it carries a large current that melts the fuse.
- Writing "the fuse protects the person" — it protects the appliance and the cable; earthing + fuse together protect the user.
- kW h: using seconds or watts instead of hours and kilowatts.

## Practice questions

1. Calculate the combined resistance of 10 Ω, 20 Ω and 30 Ω in series. [1]
2. Calculate the combined resistance of 12 Ω and 6.0 Ω in parallel. [2]
3. A 12 V, 24 W lamp works normally. Calculate (a) the current, (b) its resistance, (c) the energy transferred in 10 minutes. [5]
4. Currents of 0.30 A and 0.45 A leave a junction in two branches. What current enters the junction? [1]
5. State two advantages of connecting the lamps in a house in parallel rather than in series. [2]
6. State the hazard of (a) damaged insulation, (b) plugging too many appliances into one extension lead. [2]
7. A toaster has a metal case. Explain how the earth wire and fuse protect the user if the live wire touches the case. [3]

<details><summary>Answers</summary>

1. **60 Ω**
2. 1/R = 1/12 + 1/6.0 = 3/12 → **4.0 Ω**.
3. (a) I = 24 ÷ 12 = **2.0 A** (b) R = 12 ÷ 2.0 = **6.0 Ω** (c) E = IVt = 2.0 × 12 × 600 = **14 400 J**.
4. **0.75 A**
5. Each lamp gets the full supply p.d. / full brightness; lamps can be switched independently; if one lamp fails the others stay lit (any two).
6. (a) Bare wire can be touched → electric shock (or short circuit → fire). (b) Total current too large → cable/plug overheats → fire.
7. A large current flows from the live wire through the case and the low-resistance earth wire to ground; this current melts the fuse; the supply is disconnected, so the case is no longer live.

</details>

## Plan for this hour

10 min read Notes · 10 min write the series/parallel rules and the 5-step method on a card · 30 min worked examples + practice (do every calculation fully) · 10 min mark, log errors.
