# Electromagnetic induction and transformers

> **In the exam:** In Co-ordinated Sciences 0973 this whole topic (P4.5.1, P4.5.2, P4.5.6) is **Supplement**, so it is only tested on the Extended papers. Physics questions appear alongside Biology and Chemistry. Paper 2 (Multiple Choice, 45 min, 40 questions across all three sciences): typically 1–2 items here (factors affecting induced e.m.f., generator e.m.f.–time graphs, turns ratio, why transmission is at high voltage). Paper 4 (Theory, 2 h, 120 marks): a common Physics part of 4–8 marks (Vp ÷ Vs = Np ÷ Ns, IpVp = IsVs, P = I²R power loss, the a.c. generator and its graph). Paper 6: rarely tested directly.

## What you need to know

Syllabus sections P4.5.1, P4.5.2 and P4.5.6 (all *Supplement*).

- A conductor moving across a magnetic field, or a changing magnetic field linking with a conductor, can induce an e.m.f. across the conductor.
- State the factors affecting the magnitude of an induced e.m.f.
- Describe a simple a.c. generator (rotating coil) and the use of slip rings and brushes where needed; sketch and interpret graphs of e.m.f. against time for simple a.c. generators.
- Describe the construction of a basic transformer with a soft-iron core, as used for voltage transformations; use the terms primary, secondary, step-up and step-down.
- Recall and use Vp ÷ Vs = Np ÷ Ns and, for a 100% efficient transformer, IpVp = IsVs.
- Describe the use of transformers in high-voltage transmission of electricity; recall and use P = I²R to explain why power losses in cables are smaller when the voltage is greater.

**Not in 0973** (they are in Physics 0625): the direction of the induced e.m.f. (Lenz's law, right-hand dynamo rule) and a detailed "principle of operation" of the transformer. A short how-it-works summary is included below because it helps you describe construction and use, but the marks are for the objectives above.

## Notes

### Equations

| Equation | Symbols and units |
|---|---|
| Vp ÷ Vs = Np ÷ Ns | Vp, Vs primary and secondary voltages (V); Np, Ns numbers of turns (no unit) |
| IpVp = IsVs (100% efficient transformer) | Ip, Is primary and secondary currents (A) |
| P = I²R | P power lost as heat in the cables (W), I current in the cables (A), R resistance of the cables (Ω) |
| P = IV | power transmitted (W) — used to find the current in the cables |

### Electromagnetic induction

- Moving a wire across a magnetic field (cutting field lines), or moving a magnet into or out of a coil, induces an e.m.f. If the circuit is complete, a current flows (seen on a sensitive centre-zero meter).
- **No relative movement / no change in the field → no e.m.f.** (a magnet held still inside a coil gives zero). A wire moving parallel to the field lines → no e.m.f.
- **Factors — the induced e.m.f. is larger with:** faster movement (faster rate of change of the field), a stronger magnet (field), more turns on the coil.
- The e.m.f. reverses if the motion reverses (pushing a magnet in gives one direction; pulling it out gives the other).

### The a.c. generator

- A coil rotates in a magnetic field. Its sides cut the field lines, inducing an e.m.f. that reverses every half turn → alternating e.m.f. (a.c.).
- **Slip rings and brushes:** each end of the coil is connected to its own complete ring; carbon brushes press on the rings and connect the rotating coil to the external circuit without the wires twisting.
- **Graph of e.m.f. against time** — a smooth wave (sine shape):
  - **Zero e.m.f.:** coil plane **perpendicular** to the field — the sides move parallel to the field lines, not cutting them.
  - **Maximum e.m.f.:** coil plane **parallel** to the field — the sides cut the field lines fastest.
  - One complete cycle (peak and trough) per revolution.
- **Rotating faster:** peaks higher **and** closer together (higher frequency, shorter period). More turns or a stronger magnet: higher peaks, same frequency.

<svg viewBox="0 0 600 302" role="img" aria-label="Simple a.c. generator: a coil rotating between N and S poles, connected through two slip rings and brushes to a lamp" style="max-width:100%;height:auto">
<defs><marker id="p11a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<g fill="none" stroke="currentColor" stroke-width="1.8"><rect x="60" y="50" width="80" height="130"/><rect x="460" y="50" width="80" height="130"/></g>
<line x1="150" y1="30" x2="450" y2="30" stroke="currentColor" stroke-width="1.5" marker-end="url(#p11a)"/>
<g fill="none" stroke="#2a7ab0" stroke-width="2.2"><path d="M190 150 L240 90 H410 L360 150 M190 150 H278 V195 M360 150 H306 V218"/></g>
<g fill="none" stroke="currentColor" stroke-width="2.2"><ellipse cx="300" cy="195" rx="22" ry="7"/><ellipse cx="300" cy="225" rx="22" ry="7"/></g>
<g fill="currentColor"><rect x="322" y="189" width="16" height="12"/><rect x="262" y="219" width="16" height="12"/></g>
<g fill="none" stroke="currentColor" stroke-width="1.8"><path d="M338 195 H380 V265 H312 M262 225 H220 V265 H288"/><circle cx="300" cy="265" r="12"/><path d="M291.5 256.5 L308.5 273.5 M291.5 273.5 L308.5 256.5"/></g>
<line x1="418" y1="214" x2="324" y2="210" stroke="currentColor" stroke-width="0.8"/>
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle"><text x="100" y="121" font-size="18" font-weight="bold">N</text><text x="500" y="121" font-size="18" font-weight="bold">S</text><text x="300" y="22">magnetic field</text><text x="300" y="82">rotating coil</text><text x="422" y="218" text-anchor="start">slip rings</text><text x="214" y="215" text-anchor="end">brush</text><text x="350" y="186" text-anchor="start">brush</text><text x="300" y="296">lamp</text></g>
</svg>

*a.c. generator (Supplement): the coil is turned (e.g. by a turbine); each end of the coil has its own slip ring, so the brushes pass on the alternating e.m.f. without the wires twisting.*

<svg viewBox="0 0 600 298" role="img" aria-label="Graph of e.m.f. against time for an a.c. generator, and for the same generator rotating twice as fast: higher peaks and shorter period" style="max-width:100%;height:auto">
<path d="M70 30 V270 M70 150 H560" fill="none" stroke="currentColor" stroke-width="1.5"/>
<g stroke="currentColor" stroke-dasharray="2 3"><line x1="130" y1="100" x2="130" y2="272"/><line x1="190" y1="150" x2="190" y2="272"/></g>
<polyline points="70,150.0 76,142.2 82,134.5 88,127.3 94,120.6 100,114.6 106,109.5 112,105.4 118,102.4 124,100.6 130,100.0 136,100.6 142,102.4 148,105.4 154,109.5 160,114.6 166,120.6 172,127.3 178,134.5 184,142.2 190,150.0 196,157.8 202,165.5 208,172.7 214,179.4 220,185.4 226,190.5 232,194.6 238,197.6 244,199.4 250,200.0 256,199.4 262,197.6 268,194.6 274,190.5 280,185.4 286,179.4 292,172.7 298,165.5 304,157.8 310,150.0 316,142.2 322,134.5 328,127.3 334,120.6 340,114.6 346,109.5 352,105.4 358,102.4 364,100.6 370,100.0 376,100.6 382,102.4 388,105.4 394,109.5 400,114.6 406,120.6 412,127.3 418,134.5 424,142.2 430,150.0 436,157.8 442,165.5 448,172.7 454,179.4 460,185.4 466,190.5 472,194.6 478,197.6 484,199.4 490,200.0 496,199.4 502,197.6 508,194.6 514,190.5 520,185.4 526,179.4 532,172.7 538,165.5 544,157.8 550,150.0" fill="none" stroke="#2a7ab0" stroke-width="2.5"/>
<polyline points="70,150.0 74,129.2 78,109.3 82,91.2 86,75.7 90,63.4 94,54.9 98,50.5 102,50.5 106,54.9 110,63.4 114,75.7 118,91.2 122,109.3 126,129.2 130,150.0 134,170.8 138,190.7 142,208.8 146,224.3 150,236.6 154,245.1 158,249.5 162,249.5 166,245.1 170,236.6 174,224.3 178,208.8 182,190.7 186,170.8 190,150.0 194,129.2 198,109.3 202,91.2 206,75.7 210,63.4 214,54.9 218,50.5 222,50.5 226,54.9 230,63.4 234,75.7 238,91.2 242,109.3 246,129.2 250,150.0 254,170.8 258,190.7 262,208.8 266,224.3 270,236.6 274,245.1 278,249.5 282,249.5 286,245.1 290,236.6 294,224.3 298,208.8 302,190.7 306,170.8 310,150.0 314,129.2 318,109.3 322,91.2 326,75.7 330,63.4 334,54.9 338,50.5 342,50.5 346,54.9 350,63.4 354,75.7 358,91.2 362,109.3 366,129.2 370,150.0 374,170.8 378,190.7 382,208.8 386,224.3 390,236.6 394,245.1 398,249.5 402,249.5 406,245.1 410,236.6 414,224.3 418,208.8 422,190.7 426,170.8 430,150.0 434,129.2 438,109.3 442,91.2 446,75.7 450,63.4 454,54.9 458,50.5 462,50.5 466,54.9 470,63.4 474,75.7 478,91.2 482,109.3 486,129.2 490,150.0 494,170.8 498,190.7 502,208.8 506,224.3 510,236.6 514,245.1 518,249.5 522,249.5 526,245.1 530,236.6 534,224.3 538,208.8 542,190.7 546,170.8 550,150.0" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4"/>
<line x1="230" y1="16" x2="260" y2="16" stroke="#2a7ab0" stroke-width="2.5"/><line x1="380" y1="16" x2="410" y2="16" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4"/>
<g fill="currentColor" font-family="sans-serif" font-size="13"><text x="266" y="21">normal speed</text><text x="416" y="21">rotating twice as fast</text><text x="560" y="142" text-anchor="end">time / s</text><text transform="translate(32 190) rotate(-90)">e.m.f. / V</text><text x="130" y="288" text-anchor="middle">A</text><text x="190" y="288" text-anchor="middle">B</text></g>
</svg>

*e.m.f.–time graph for an a.c. generator. A: coil plane parallel to the field, sides cut field lines fastest → maximum e.m.f. B: coil plane perpendicular to the field → zero e.m.f. Rotating faster gives higher peaks and a shorter period (higher frequency).*

### The transformer

- **Construction:** two coils of insulated wire, the primary (input) and the secondary (output), wound on the same **soft-iron core**.
- **Step-up:** more turns on the secondary → Vs > Vp. **Step-down:** fewer turns on the secondary → Vs < Vp.
- How it works (background): an alternating current in the primary makes an alternating magnetic field in the soft-iron core; this changing field passes through the secondary and induces an alternating e.m.f. in it. Soft iron is used because it is easily magnetised and demagnetised.
- For a 100% efficient transformer, power in = power out: IpVp = IsVs. If the voltage is stepped up, the current is stepped **down** by the same factor.

<svg viewBox="0 0 600 238" role="img" aria-label="Step-up transformer: primary coil with fewer turns and secondary coil with more turns wound on a soft-iron core" style="max-width:100%;height:auto">
<path d="M150 40 H450 V220 H150 Z M200 90 V170 H400 V90 Z" fill="#2a7ab0" fill-opacity="0.15" fill-rule="evenodd" stroke="currentColor" stroke-width="1.5"/>
<g fill="none" stroke="currentColor" stroke-width="2"><path d="M140 72 L210 64 M140 84 L210 76 M140 96 L210 88 M140 108 L210 100 M140 120 L210 112 M140 132 L210 124 M140 144 L210 136 M140 156 L210 148 M140 168 L210 160 M140 180 L210 172"/><path d="M390 66 L460 60 M390 74 L460 68 M390 82 L460 76 M390 90 L460 84 M390 98 L460 92 M390 106 L460 100 M390 114 L460 108 M390 122 L460 116 M390 130 L460 124 M390 138 L460 132 M390 146 L460 140 M390 154 L460 148 M390 162 L460 156 M390 170 L460 164 M390 178 L460 172 M390 186 L460 180 M390 194 L460 188"/><path d="M140 72 H99 M140 180 H99 M460 60 H501 M460 188 H501"/><circle cx="95" cy="72" r="4"/><circle cx="95" cy="180" r="4"/><circle cx="505" cy="60" r="4"/><circle cx="505" cy="188" r="4"/></g>
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle"><text x="175" y="30">primary coil (Np)</text><text x="425" y="30">secondary coil (Ns)</text><text x="300" y="135">soft-iron core</text><text x="95" y="122">Vp</text><text x="95" y="140">a.c. in</text><text x="505" y="122">Vs</text><text x="505" y="140">a.c. out</text></g>
</svg>

*Transformer (Supplement): two coils on one soft-iron core. Here Ns > Np, so it is a step-up transformer: Vs ÷ Vp = Ns ÷ Np. It only works with a.c.*

### High-voltage transmission

- Power stations generate at about 25 kV; a step-up transformer raises this to a very high voltage (e.g. 132 kV–400 kV) for the transmission cables; step-down transformers reduce it for homes (about 230 V).
- **Why:** for a given power P = IV, a higher voltage means a smaller current. The power lost as heat in the cables is P = I²R, so a smaller current means much less power lost. Halving the current reduces the loss to one quarter.
- So less energy is wasted, and thinner (cheaper, lighter) cables can be used.

<svg viewBox="0 0 600 120" role="img" aria-label="Electricity transmission: power station, step-up transformer, high-voltage cables, step-down transformer, homes" style="max-width:100%;height:auto">
<defs><marker id="p11b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<g fill="none" stroke="currentColor" stroke-width="1.5"><rect x="5" y="30" width="100" height="50" rx="5"/><rect x="135" y="30" width="100" height="50" rx="5"/><rect x="365" y="30" width="100" height="50" rx="5"/><rect x="495" y="30" width="100" height="50" rx="5"/></g>
<g stroke="currentColor" stroke-width="2" marker-end="url(#p11b)"><line x1="105" y1="55" x2="133" y2="55"/><line x1="465" y1="55" x2="493" y2="55"/></g>
<line x1="235" y1="55" x2="363" y2="55" stroke="#2a7ab0" stroke-width="3" marker-end="url(#p11b)"/>
<g fill="currentColor" font-family="sans-serif" font-size="12" text-anchor="middle"><text x="55" y="52">power station</text><text x="55" y="68">≈ 25 kV</text><text x="185" y="52">step-up</text><text x="185" y="68">transformer</text><text x="300" y="45">cables</text><text x="300" y="75">400 kV, small I</text><text x="415" y="52">step-down</text><text x="415" y="68">transformer</text><text x="545" y="52">homes</text><text x="545" y="68">230 V</text><text x="300" y="108" font-size="13">small current in the cables → small power loss P = I²R</text></g>
</svg>

*High-voltage transmission: step up the voltage so the current (and the I²R heating in the cables) is small; step it down again for safe use at home.*

### Paper 6 skills for this topic

- Transformer data tables: check whether Vs ÷ Vp equals Ns ÷ Np within ±10%; real transformers give slightly less output than predicted (energy is wasted heating the coils and core).

## Key terms and definitions

| Term | Definition |
|---|---|
| Electromagnetic induction | Production of an e.m.f. across a conductor when it moves across a magnetic field or when the magnetic field linking it changes |
| Slip rings and brushes | Rings on the coil of an a.c. generator that, with brushes pressing on them, keep a continuous connection to the external circuit as the coil rotates |
| Primary / secondary coil | Input coil / output coil of a transformer |
| Step-up transformer | Transformer with more turns on the secondary coil than the primary, so output voltage > input voltage |
| Step-down transformer | Transformer with fewer turns on the secondary coil than the primary, so output voltage < input voltage |

## Worked examples

**1.** A transformer steps 230 V down to 11.5 V. The primary has 2000 turns. (a) Calculate the number of secondary turns. [2] (b) The secondary current is 2.0 A. Assuming 100% efficiency, calculate the primary current. [2]

- (a) Ns = Np × Vs ÷ Vp = 2000 × 11.5 ÷ 230 (C1) = **100 turns** (A1)
- (b) Ip = IsVs ÷ Vp = 2.0 × 11.5 ÷ 230 (C1) = **0.10 A** (A1)

**2.** 500 kW of power is transmitted through cables of total resistance 4.0 Ω. Calculate the power lost in the cables if the transmission voltage is (a) 25 kV, (b) 5.0 kV. Comment. [5]

- (a) I = P ÷ V = 500 000 ÷ 25 000 = 20 A (C1); loss = I²R = 20² × 4.0 = **1600 W** (A1)
- (b) I = 500 000 ÷ 5000 = 100 A (C1); loss = 100² × 4.0 = **40 000 W** (A1)
- Five times the voltage gives one-fifth of the current, and 25 times less power is lost; so transmit at high voltage. (B1)

**3.** A coil rotates at a steady rate in a uniform magnetic field. Explain why the e.m.f. is zero when the plane of the coil is perpendicular to the field. [2]

- The sides of the coil are moving parallel to the field lines (B1)
- so they are not cutting field lines, and no e.m.f. is induced. (B1)

**4.** The coil of an a.c. generator is made to rotate twice as fast. Describe how the graph of e.m.f. against time changes. [2]

- The peak e.m.f. is larger (about twice as large). (B1)
- The frequency doubles / the period halves — peaks closer together. (B1)

## Common mistakes

- Putting the turns ratio upside down: check that a step-down transformer gives a smaller voltage.
- Saying a transformer "changes a.c. to d.c." or "increases power" — it changes voltage (and current); power out ≤ power in.
- Writing that the core "carries current" to the secondary — it carries the changing **magnetic field**.
- Explaining high-voltage transmission without mentioning **current**: high voltage → low current → less heating (P = I²R).
- Saying an e.m.f. is induced when the magnet is stationary inside the coil.
- Confusing slip rings (a.c. generator) with the split-ring commutator (d.c. motor).
- Saying the e.m.f. is maximum when the coil is perpendicular to the field — it is zero there.

## Practice questions

1. State three ways to increase the e.m.f. induced when a magnet is pushed into a coil. [3]
2. A step-up transformer has 100 turns on the primary and 4000 on the secondary. The input is 12 V a.c. Calculate the output voltage. [2]
3. A 100% efficient transformer has input 230 V, 0.50 A and output 46 V. Calculate the output current. [2]
4. State the purpose of the slip rings and brushes in an a.c. generator. [2]
5. Sketch the e.m.f.–time graph for a simple a.c. generator and mark one point where the coil is parallel to the field. [3]
6. Describe the construction of a step-down transformer. [3]
7. Use P = I²R to explain why electricity is transmitted at high voltage. [3]

<details><summary>Answers</summary>

1. Move the magnet faster; use a stronger magnet; use more turns on the coil.
2. Vs = 12 × 4000 ÷ 100 = **480 V**.
3. Is = (230 × 0.50) ÷ 46 = **2.5 A**.
4. They connect the rotating coil to the external circuit (B1) without the wires twisting / keeping continuous contact (B1).
5. Smooth wave (sine shape) starting at zero, alternating positive and negative; coil parallel to the field at any peak or trough (maximum e.m.f.).
6. Two coils of insulated wire (primary and secondary) wound on a soft-iron core; the secondary has fewer turns than the primary.
7. For the same power, higher voltage means smaller current (P = IV); power loss in cables = I²R, so a smaller current gives much smaller loss (e.g. half the current → one quarter of the loss).

</details>

## Plan for this hour

10 min read Notes · 10 min draw a generator with its e.m.f.–time graph labelled with coil positions, and a labelled transformer · 30 min worked examples + practice · 10 min mark, log errors.
