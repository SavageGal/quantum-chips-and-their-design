# Designing the circuit

**In short:** The designer of a superconducting quantum chip starts from wanted energy levels and works back to a handful of ordinary circuit values: a junction's critical current, a capacitance, some coupling capacitances and a resonator linewidth. Almost every choice pulls two ways. A larger capacitor hides the qubit from charge noise but makes its levels harder to tell apart. A stronger coupling makes gates faster but is harder to turn off. In the worked example below, 30.2 nA and 77.5 fF give a qubit near 5.2 GHz, and an error of 5% in the junction moves it by about 140 MHz.

A **qubit** here is a circuit cooled until only its lowest energy levels matter, with two of them used as 0 and 1. [What a quantum chip is](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md) is covered in the first topic, and the route from idea to chip in [section 1](01-from-idea-to-chip.md).

The sources are research papers, linked to their free arXiv copies. Results that a company reports about its own chip are named as its claim.

## Choosing the kind of qubit

A resonator made of an inductor and a capacitor has [equally spaced energy levels](https://arxiv.org/abs/1904.06560). A signal that drives the first step also [drives the other steps](https://arxiv.org/abs/1904.06560), so it cannot serve as a two-level device. The cure is a **Josephson junction**, a thin barrier between two superconductors, which acts as [a nonlinear inductor](https://arxiv.org/abs/2005.12667) and has [no dissipation](https://arxiv.org/abs/1904.06560). It makes the steps unequal. The difference between the second step and the first is the **anharmonicity**.

![Two ladders of energy levels. On the left, for an inductor with a capacitor, all steps are equal and one yellow arrow fits each of them. On the right, for a transmon, the steps shrink towards the top, and the yellow arrow fits only the first.](../visuals/02-lesson-unequal-steps.svg)

*Not to scale: the difference between the steps is drawn much larger than it is. Sources: [a guide to superconducting qubits](https://arxiv.org/abs/1904.06560) and [a review published in 2021](https://arxiv.org/abs/2005.12667).*

Four designs use the junction differently.

| Type | What it is | What it gains | What it pays |
| --- | --- | --- | --- |
| Transmon | A junction with a large capacitor across it | Simple, and nearly [immune to charge noise](https://arxiv.org/abs/cond-mat/0703002) | [Weak anharmonicity, about 200 MHz, and more sensitivity to dielectric loss at its roughly 5 GHz](https://arxiv.org/abs/2304.06087) |
| Fluxonium | A small junction with a chain of [about 100 larger ones](https://arxiv.org/abs/1904.06560) as a big inductor | [Anharmonicity of several GHz, and lifetimes that have passed 1 ms](https://arxiv.org/abs/2304.06087) | [Weaker capacitive interaction between qubits](https://arxiv.org/abs/2304.06087), and a frequency so low that heat excites it, so it needs [a reset](https://arxiv.org/abs/2203.16302), or [a measurement before use](https://arxiv.org/abs/2304.06087) |
| Cat | Two opposite oscillation states of a resonator, held in place by a driven, lossy circuit | [Bit flips fall exponentially with the average number of photons stored](https://arxiv.org/abs/2409.13025) | [Phase flips rise in proportion to that number](https://arxiv.org/abs/2409.13025), and an outer code must correct them |
| Dual-rail | One excitation shared by [two transmons in resonance](https://arxiv.org/abs/2307.08737) | [Most errors become erasures, meaning losses that can be detected](https://arxiv.org/abs/2307.08737) | [Three transmons for each qubit in Amazon's chip, one of them for checking](https://arxiv.org/abs/2307.08737), and time to check |

A **bit flip** swaps 0 and 1. A **phase flip** disturbs the timing between them, somewhat like a slip of phase between two clocks.

A review posted in 2020 and published in 2021 calls the transmon [the most widely used superconducting qubit](https://arxiv.org/abs/2005.12667). The rest of this section designs one. Some measured results show what the others offer:

- **Fluxonium.** An MIT group measured energy lifetimes of [560 and 1,090 µs](https://arxiv.org/abs/2304.06087) in one device, for qubits at 0.333 and 0.242 GHz. Their phase lasted less long: [200 and 190 µs](https://arxiv.org/abs/2304.06087), measured with an echo pulse that cancels slow drift.
- **Cat.** Amazon reports, for its own chip, [bit-flip times above 1 ms with phase-flip times of 27 to 33 µs](https://arxiv.org/abs/2409.13025) at the same setting.
- **Dual-rail.** Amazon reports [an erasure probability of 0.219% per one-qubit gate, with the remaining errors about 40 times lower](https://arxiv.org/abs/2307.08737). Its erasure check took [880 ns](https://arxiv.org/abs/2307.08737).

Guess: the choice is less about the fewest errors than about which errors the correction scheme can handle most cheaply. [Section 7](07-error-correction-as-a-design-problem.md) takes that up.

## From a schematic to energy levels

The **Hamiltonian** is the function that gives a circuit's total energy. Solving it gives the allowed levels, and those give the frequencies. One design review lists [deciding the desired Hamiltonian](https://arxiv.org/abs/2411.16967) as the first step of the work.

The route is close to ordinary circuit analysis:

1. Draw the circuit as [nodes joined by branches](https://arxiv.org/abs/2411.16967), as for nodal analysis.
2. Write the energy in each part [in terms of charge or flux](https://arxiv.org/abs/1904.06560). Flux is the time integral of voltage. The capacitor's energy plays the part of kinetic energy, and the inductor's that of potential energy, with [the capacitance acting as the mass](https://arxiv.org/abs/1904.06560).
3. [Turn charge and flux into quantum operators](https://arxiv.org/abs/1904.06560). This is the step that board design never needs. It makes the levels discrete.
4. Find the levels, by formula or by computer. Open programs such as [scqubits, SQcircuit and CircuitQ](https://arxiv.org/abs/2411.16967) do this.

For a junction with a capacitor across it, the result is [short](https://arxiv.org/abs/cond-mat/0703002):

**H = 4 E_C (n − n_g)² − E_J cos φ**

- **n** counts the electron pairs that have crossed the junction, and **φ** is the phase across it.
- **n_g** is the charge offset. A gate voltage can set part of it. The rest comes from [stray charges nearby](https://arxiv.org/abs/2005.12667), which [drift slowly and by large amounts](https://arxiv.org/abs/cond-mat/0703002) and which the designer does not control.
- **E_C = e²/2C_Σ** is the [charging energy](https://arxiv.org/abs/cond-mat/0703002). C_Σ is all the capacitance at the node: junction, shunt and couplings.
- **E_J = I_c Φ₀/2π** is the [Josephson energy](https://arxiv.org/abs/1904.06560). I_c is the critical current. Above it, [a voltage appears across the junction](https://arxiv.org/abs/1904.06560) and it dissipates power. Φ₀ is the flux quantum, h/2e.

Two numbers therefore fix the bare qubit. Energies are usually quoted as frequencies, divided by Planck's constant h.

## Worked example: one transmon

When E_J is much larger than E_C, three formulas are enough for a first design:

- frequency: [f₀₁ ≈ √(8 E_J E_C) − E_C](https://arxiv.org/abs/2005.12667)
- anharmonicity: [α ≈ −E_C](https://arxiv.org/abs/cond-mat/0703002)
- **charge dispersion**, the amount by which level m moves as n_g drifts: [ε_m ≈ (−1)^m E_C (2^(4m+5)/m!) √(2/π) (E_J/2E_C)^(m/2+3/4) e^(−√(8E_J/E_C))](https://arxiv.org/abs/cond-mat/0703002)

The exponential in the last line is the point of the transmon. As E_J/E_C rises, sensitivity to charge [falls exponentially, while anharmonicity shrinks only slowly](https://arxiv.org/abs/cond-mat/0703002). Typical ratios are [about 20 to 80](https://arxiv.org/abs/2005.12667), and one guide asks for [50 or more](https://arxiv.org/abs/1904.06560).

**Input, our own choice:** E_J/h = 15 GHz and E_C/h = 0.25 GHz, a ratio of 60.
**Constants:** h = 6.62607 × 10⁻³⁴ J s, e = 1.602177 × 10⁻¹⁹ C, Φ₀ = 2.067834 × 10⁻¹⁵ Wb.

Everything in this table is our own calculation. The last column solves the full equation by computer, using 61 charge states at n_g = 0 and 0.5.

| Quantity | Steps | By formula | By computer |
| --- | --- | --- | --- |
| Critical current, 2πE_J/Φ₀ | E_J = 9.9391 × 10⁻²⁴ J; 6.2449 × 10⁻²³ / 2.0678 × 10⁻¹⁵ | 30.20 nA | – |
| Total capacitance, e²/2E_C | E_C = 1.65652 × 10⁻²⁵ J; 2.56697 × 10⁻³⁸ / 3.31304 × 10⁻²⁵ | 77.48 fF | – |
| Junction inductance, Φ₀/2πI_c | 2.0678 × 10⁻¹⁵ / 1.8975 × 10⁻⁷ | 10.90 nH | – |
| Plasma frequency, √(8E_J E_C) | √(8 × 15 × 0.25) = √30 | 5.477 GHz | – |
| Qubit frequency | 5.477 − 0.250 | 5.227 GHz | 5.214 GHz |
| Anharmonicity | −E_C | −250 MHz | −283 MHz |
| Movement of f₀₁ with charge, peak to peak | ε₀ = +25 Hz, ε₁ = −2.19 kHz | 2.2 kHz | 1.9 kHz |

For the last row, E_J/2E_C = 30 and √480 = 21.909, so the exponential is 3.0555 × 10⁻¹⁰. The factors before it are 327.3 for level 0 and 28,682 for level 1.

Four points matter to a designer.

**It is still an LC circuit.** The ordinary formula 1/(2π√LC), with 10.90 nH and 77.48 fF, also gives 5.477 GHz. The impedance √(L/C) is about 375 Ω, well above a 50 Ω line.

**Do not specify anharmonicity from the first-order formula.** Here it is about 12% too small. One review notes that [corrections come from a numerical solution or from higher-order terms](https://arxiv.org/abs/2005.12667).

**Two kilohertz of drift is a limit, but a distant one.** The 2007 transmon paper describes a [worst case](https://arxiv.org/abs/cond-mat/0703002) in which the stray charge stays fixed during each run but takes any value, with equal chance, from one run to the next. By our own calculation, averaging the signal over all those values gives J₀(π|ε₁|t), a Bessel function with ε₁ in Hz, which falls to 1/e (37%) when π|ε₁|t = 1.75, so after about 0.25 ms for our 2.19 kHz. That time is the coherence, T₂: how long the qubit keeps its phase. The paper's printed shortcut gives a much shorter time, but it does not follow from the paper's own equation (5.12), so we do not use it. For small charge noise alone, with the noise strength that the paper assumes (A = 10⁻⁴), its [rough formula](https://arxiv.org/abs/cond-mat/0703002) gives us about 0.2 s. So at a ratio of 60 even the worst case leaves about a quarter of a millisecond. Charge drift matters only once every other cause allows a coherence of that order.

**Frequency follows half the junction error.** With E_J 5% low, √28.5 − √30 = −139 MHz. With E_J 5% high, the shift is +135 MHz. One per cent more capacitance lowers the frequency by about 25 MHz.

If the single junction is replaced by two in a loop, a magnetic field tunes E_J and so the frequency. The price is [sensitivity to flux noise](https://arxiv.org/abs/1904.06560), which vanishes to first order at whole numbers of flux quanta. Making the two junctions unequal gives [a smaller tuning range and less of that noise](https://arxiv.org/abs/2005.12667), which can be [enough to correct for fabrication spread](https://arxiv.org/abs/1904.06560).

## One-qubit gates and their speed limit

A gate is a shaped microwave burst at the qubit's frequency, sent through [a small coupling capacitor](https://arxiv.org/abs/1904.06560). Its [amplitude](https://arxiv.org/abs/2005.12667) and length set how far the state turns. Its phase sets [the axis of the turn](https://arxiv.org/abs/2005.12667). The drive line must be [coupled weakly enough not to shorten the qubit's life](https://arxiv.org/abs/2005.12667), and more drive power makes up for that.

A third kind of turn needs no pulse. Adding an offset to [the phase of all later pulses](https://arxiv.org/abs/2005.12667) has the same effect, and it takes [no time](https://arxiv.org/abs/1904.06560).

Two limits squeeze the pulse length:

- **Too long:** the qubit [decays or loses phase](https://arxiv.org/abs/0901.0534) during the gate.
- **Too short:** the pulse's spectrum widens until it reaches the next transition, one anharmonicity away. The state then [leaks to a level outside 0 and 1](https://arxiv.org/abs/2005.12667). A filter designer would call this adjacent-channel leakage. The comparison is ours, and it breaks down because the leaked state [stays in the qubit and can cause linked errors later](https://arxiv.org/abs/2408.13687).

![Two sketches of a pulse's spectrum. On the left, a long pulse has a narrow spectrum around the wanted step. On the right, a short pulse has a wide spectrum that also covers the next step, at a lower frequency.](../visuals/02-lesson-pulse-width.svg)

*Only an illustration, not to scale. Source: [a review published in 2021](https://arxiv.org/abs/2005.12667).*

For our example, the anharmonicity of 283 MHz corresponds to 1/283 MHz = 3.5 ns. A plain pulse is in trouble well above that length. The simulation below has 1% error at 6 ns for 400 MHz, and the same number of periods here is about 8.5 ns, by our own scaling.

The common remedy is **DRAG**. It adds a second signal a quarter-cycle out of phase, proportional to [the slope of the first](https://arxiv.org/abs/0901.0534). In simulation, for an anharmonicity of 400 MHz, a plain Gaussian pulse gave [1% error at 6 ns](https://arxiv.org/abs/0901.0534), and DRAG cut that by [about four orders of magnitude](https://arxiv.org/abs/0901.0534). A 2021 review puts the best one-qubit errors [below 0.1%](https://arxiv.org/abs/2005.12667). Google reports [25 ns gates](https://arxiv.org/abs/2408.13687) on its 105-qubit chip.

## Two-qubit gates and the coupling left over

Two qubits joined by a capacitor exchange energy, like two coupled tank circuits. The strength g depends on [the coupling capacitance and its surroundings](https://arxiv.org/abs/1904.06560), and simulation can estimate it well. Two gates come from it:

- **iSWAP.** Bring both qubits to the same frequency and wait for a full exchange, a time of [π/2g](https://arxiv.org/abs/1904.06560). For g/2π = 20 MHz that is 1/(4 × 20 MHz) = 12.5 ns, by our own calculation.
- **CZ, or controlled phase.** Bring the state with both qubits at 1 near the state with [one qubit at level 2](https://arxiv.org/abs/2005.12667). That shifts its energy and builds up a phase only when both are 1.

The hard part is turning the coupling off. A review calls [large on/off ratios far harder](https://arxiv.org/abs/2005.12667) here than for one-qubit gates. There are three common answers.

| Approach | How it turns on | Example | Price |
| --- | --- | --- | --- |
| Fixed coupling, tunable qubits | Move the qubits' frequencies together | A 2009 two-qubit chip: phase gate in [30 ns](https://arxiv.org/abs/0903.2030), with [1.2 MHz](https://arxiv.org/abs/0903.2030) of unwanted shift left when idle | Flux noise, and [chance resonance with a third qubit](https://arxiv.org/abs/2005.12667) |
| Fixed coupling, fixed qubits (cross-resonance) | [Drive one qubit at the other's frequency](https://arxiv.org/abs/2005.12667) | IBM reported in 2016: [99.1% fidelity in 160 ns](https://arxiv.org/abs/1603.04821) with 3.8 MHz of coupling | Slower; [a fabrication error in frequency shows up as a longer gate](https://arxiv.org/abs/1904.06560) |
| Tunable coupler | Move a third circuit between the qubits | MIT, 2021: [CZ, 99.76 ± 0.07% in 60 ns; iSWAP, 99.87 ± 0.23% in 30 ns](https://arxiv.org/abs/2011.01261) | [More wiring and control signals](https://arxiv.org/abs/1910.11333), and [another path for noise and crosstalk](https://arxiv.org/abs/1803.09813) |

The tunable coupler is a cancelling trick. The qubits couple directly, and also through the coupler with the opposite sign. At [one bias point the two paths cancel](https://arxiv.org/abs/1803.09813). In a 2018 design study, the coupler capacitances were about 4 fF, against [0.1 fF directly between the qubits](https://arxiv.org/abs/1803.09813). Stray capacitance therefore belongs in the design from the start, because [a layout change that cuts a stray coupling also shifts the intended circuit values](https://arxiv.org/abs/2411.16967). Both must be tuned together. Google reports a range from [5 MHz through zero to −40 MHz](https://arxiv.org/abs/1910.11333), with gates run near −20 MHz.

![Two boxes, qubit A and qubit B, joined by a direct yellow path with a plus sign and by a pink path with a minus sign that runs through a coupler above. Below, an upward yellow bar and an equal downward pink bar add up to 0.](../visuals/02-lesson-two-paths.svg)

*The two paths at the bias point where they cancel. Which path is called plus is only a choice, and the bars are an illustration, not to scale. Source: [the 2018 design study](https://arxiv.org/abs/1803.09813).*

What remains is mostly **ZZ crosstalk**: one qubit's frequency depends on whether its neighbour is 0 or 1. It arises because [higher levels push on the both-at-1 state](https://arxiv.org/abs/2011.01261), so a two-level model misses it. The 2009 paper found that such a model gives [the wrong size and sign](https://arxiv.org/abs/0903.2030).

How much is tolerable? The phase error is 360° × shift × time. By our own calculation, 1.2 MHz over 1 µs is 432°, more than a full turn. A shift of 2 kHz over the same time is 0.7°. Fluxonium devices with a coupler have reached [a few kilohertz](https://arxiv.org/abs/2203.16302).

## Reading the qubit without spoiling it

The qubit is not probed directly. It is coupled to a resonator at a different frequency, and its state [shifts that resonator](https://arxiv.org/abs/1904.06560) by a small amount, χ, either way. A weak tone reflected from the resonator, or sent through it, returns with [a phase that depends on the state](https://arxiv.org/abs/2005.12667). It resembles reading a capacitive sensor by the detuning of a tank circuit.

Four values set the performance:

- **Shift.** Its size is [|g²/Δ| / |1 + Δ/α|](https://arxiv.org/abs/1904.06560), where Δ is the qubit frequency minus the resonator frequency, sign included, and α is negative for a transmon. The sign matters: it changes the answer when the qubit sits below its resonator, as is [most common](https://arxiv.org/abs/1904.06560).
- **Linewidth κ**, the rate at which the resonator empties. Signal is best at long times when [χ = κ/2](https://arxiv.org/abs/2005.12667).
- **Probe power.** More photons give more signal, but unwanted jumps are often seen at [as few as 1 to 10 photons](https://arxiv.org/abs/2005.12667), well before the theoretical limit.
- **Time.** The reading must end [long before the qubit decays](https://arxiv.org/abs/1904.06560).

An ETH Zurich chip from 2017 shows the balance. It reached [98.25% fidelity in 48 ns and 99.2% in 88 ns](https://arxiv.org/abs/1701.06933), limited mostly by a lifetime of 7.6 µs. The published values are [g = 208 MHz, qubit 6.316 GHz, resonator 4.754 GHz, α = −340 MHz and κ = 37.5 MHz](https://arxiv.org/abs/1701.06933). The formula gives a shift of 7.7 MHz from them, and [7.9 MHz](https://arxiv.org/abs/1701.06933) was measured. That is about 0.2 κ and not the κ/2 above, because the group [tuned the chip for readings of 50 ns or less](https://arxiv.org/abs/1701.06933).

Now the problem. A resonator that empties fast also drains the qubit. The **Purcell rate** is [κ(g/Δ)²](https://arxiv.org/abs/0803.4490). For that chip it is 2π × 37.5 MHz × (208/1562)² = 4.2 × 10⁶ per second. A qubit behind a plain resonator would live only about 0.24 µs, by our own single-resonator estimate. The measured 7.6 µs was possible because the chip has a **Purcell filter**.

The filter is [an impedance transformation](https://arxiv.org/abs/1904.06560): strongly coupled to the output at the resonator's frequency, nearly isolated at the qubit's. It can be [a bandpass at the resonator or a bandstop at the qubit](https://arxiv.org/abs/2411.16967). Theory for typical values predicts [up to a hundredfold cut in this decay](https://arxiv.org/abs/1504.06030) at the same measurement speed. One bandpass can serve several resonators. Google's 2019 chip puts [six on each filter](https://arxiv.org/abs/1910.11333).

![A simplified circuit. In the middle, in yellow, is the transmon: two junctions in a loop and a capacitor. The drive line reaches it from the left through a small capacitor, and a flux line ends in a coil beside the loop. Above is the readout resonator, which leads through a box, the Purcell filter, to a line marked probe in, reply out. On the right, a coupler and a direct path lead to the next qubit.](../visuals/02-lesson-one-transmon.svg)

*One transmon with the lines that drive, tune, read and couple it. Simplified, not to scale, and not a layout. Sources: [a guide to superconducting qubits](https://arxiv.org/abs/1904.06560), [a review published in 2021](https://arxiv.org/abs/2005.12667) and, for the coupler, [the 2018 design study](https://arxiv.org/abs/1803.09813).*

A single-resonator formula is only a start. A 2008 study found that [far-off resonator harmonics](https://arxiv.org/abs/0803.4490) drain the qubit too. In the circuit model, a qubit above the resonator's frequency can have a lifetime a hundred times shorter than one equally far below it. A model of the full circuit's admittance [predicted the measured lifetimes](https://arxiv.org/abs/0803.4490).

## Dividing the error budget

The budget begins with time. If decay were the only error, [0.1% error would need coherence about 1,000 times the gate time](https://arxiv.org/abs/1910.11333): 25 µs for a 25 ns gate.

Then each gate is split into causes. The MIT 60 ns gate had 0.24% error in all. Decay alone accounted for [about 0.15%](https://arxiv.org/abs/2011.01261). The other 0.09% or so is put down to [imperfect control, leakage included](https://arxiv.org/abs/2011.01261). Leakage was measured at [0.06 ± 0.07%](https://arxiv.org/abs/2011.01261). The uncertainties are as large as the smaller items, so such a split is a guide and not an audit.

For a whole processor, error rates cannot simply be added, because some errors do more harm than others. Google's published budget multiplies each measured error by a sensitivity. The products add up to [1/Λ](https://arxiv.org/abs/2408.13687), the corrected error after the error-correcting code grows one step, divided by the error before it. Smaller is better. These are the [company's figures for its 72-qubit chip](https://arxiv.org/abs/2408.13687), simulated for the step from distance 3 to distance 5 (distance is the size of the code, see [section 7](07-error-correction-as-a-design-problem.md)) with one kind of decoder:

| Cause | Measured error | Sensitivity | Share |
| --- | --- | --- | --- |
| Two-qubit gates, without crosstalk and leakage | 0.28% | 65 | 41% |
| Data qubits idling during readout and reset | 0.9% | 10 | 20% |
| Crosstalk during two-qubit gates | 0.055% | 91 | 11% |
| Readout | 0.8% | 6 | 11% |
| One-qubit gates | 0.062% | 63 | 9% |
| Leakage during two-qubit gates | 0.020% | 108 | 5% |
| Reset | 0.15% | 6 | 2% |
| Leakage from heating | 0.025% | 18 | 1% |

Readout has nearly three times the error of a two-qubit gate and about a quarter of its share. Crosstalk is small, yet it costs as much as readout. The model was [20% too optimistic](https://arxiv.org/abs/2408.13687) about the measured performance, so some causes are missing.

Allow margin for running everything at once. Google reports that, on its 2019 chip, the median two-qubit error doubled from [0.30% alone to 0.60% together](https://arxiv.org/abs/1910.11333). For a similar rise in a related test, the company suggests [unintended interactions](https://arxiv.org/abs/1910.11333) between qubits.

## What goes to layout

Layout needs circuit values with limits. We found no source that gives one complete tolerance list, so the table joins our example to published figures.

| Value handed over | For our example | What is known about its spread |
| --- | --- | --- |
| Junction critical current | 30.2 nA | Set by [junction area, for a given process](https://arxiv.org/abs/2411.16967), though perhaps not in exact proportion below about 200 nm on a side. The 2007 paper gives asymmetries, (E_J2 − E_J1)/(E_J1 + E_J2), of [up to about ±10%](https://arxiv.org/abs/cond-mat/0703002) between the two junctions of one qubit. At that limit one is about 22% larger than the other, by our own calculation |
| Total capacitance | 77.5 fF, including every coupling | [Each coupling must be subtracted from the main capacitor](https://arxiv.org/abs/2411.16967) |
| Qubit frequency | 5.21 GHz | Google's figures for its 2019 chip: highest frequency 6.933 GHz on average, [standard deviation 114 MHz](https://arxiv.org/abs/1910.11333), including any intended differences |
| Anharmonicity | −283 MHz | Same chip: −208 MHz, [standard deviation 4.7 MHz](https://arxiv.org/abs/1910.11333) |
| Coupling to resonator | Chosen with χ and κ | Same chip: 72.1 MHz, [standard deviation 2.8 MHz](https://arxiv.org/abs/1910.11333) |
| Resonator linewidth | Chosen with χ | Same chip: 0.69 MHz, [standard deviation 0.23 MHz](https://arxiv.org/abs/1910.11333), about a third |
| Unwanted coupling | A ceiling, in kHz | One fluxonium design: coupling strengths wrong by up to 20% add [at most 11 kHz](https://arxiv.org/abs/2304.06087) of ZZ, by calculation |

Turn the limits round before handing over. To hold our qubit within ±50 MHz, with everything else perfect, E_J must be right to about ±1.8%, since each per cent moves it 27 MHz. If the process cannot do that, the design needs tuning, or spare frequency room between neighbours. [Section 4](04-materials-process-and-yield.md) covers what processes achieve.

Simulation adds its own error. In one test, a simulated resonator was off by [0.3% in frequency and 8% in linewidth](https://arxiv.org/abs/2411.16967). Adding the known etching bias cut these to under 0.1% and 3%. In that test at least, frequency could be specified more tightly than linewidth.

Some of this will look familiar. Teams typically put [several copies of a design on one substrate](https://arxiv.org/abs/2411.16967). One review also recommends allowing for process spread in the design, for example by [varying the resonator between versions](https://arxiv.org/abs/2411.16967) so that one is likely to land on target. When a result misses, [room-temperature resistance of test junctions](https://arxiv.org/abs/2411.16967) helps to tell a fabrication error from a design error.

The geometry that delivers these values is the subject of [section 3](03-layout-simulation-and-tools.md). Tuning up the finished chip is in [section 6](06-package-cryostat-control-and-calibration.md).

Looked up 26 December 2026.
