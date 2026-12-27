# Designing the circuit

A superconducting qubit is a circuit cooled until only its lowest energy levels matter. Two of them serve as 0 and 1. Its designer starts from the levels that are wanted and works back to ordinary values, such as a critical current and a capacitance. Almost every choice pulls two ways, and this lesson follows those choices through one example.

The sources are research papers, linked to their free arXiv copies. What a company reports about its own chip is named as its claim.

## Choosing the kind of qubit

An inductor with a capacitor has [equally spaced levels](https://arxiv.org/abs/1904.06560), so a signal for the first step drives the others too. A **Josephson junction**, a thin barrier between two superconductors, acts as [a nonlinear inductor](https://arxiv.org/abs/2005.12667) and makes the steps unequal. The difference between the second step and the first is the **anharmonicity**.

![Two ladders of energy levels: equal steps for an inductor and capacitor, unequal steps for a transmon](../visuals/02-lesson-unequal-steps.svg)

Source: [arxiv.org](https://arxiv.org/abs/1904.06560).

Four designs use the junction in different ways. In the table, a bit flip swaps 0 and 1, and a phase flip upsets the timing between them.

| Kind | What it is | Gains | Pays |
| --- | --- | --- | --- |
| Transmon | A junction with a large capacitor | [Nearly immune to charge noise](https://arxiv.org/abs/cond-mat/0703002) | [Small anharmonicity, about 200 MHz](https://arxiv.org/abs/2304.06087) |
| Fluxonium | A small junction with a chain of [about 100 larger ones](https://arxiv.org/abs/1904.06560) | [Anharmonicity of several GHz; lifetimes that have passed 1 ms](https://arxiv.org/abs/2304.06087) | [Weaker interaction between qubits](https://arxiv.org/abs/2304.06087); needs [a reset](https://arxiv.org/abs/2203.16302) or a measurement before use |
| Cat | Two opposite oscillations of a resonator | [Bit flips become exponentially rarer with more photons](https://arxiv.org/abs/2409.13025) | [Phase flips increase in proportion](https://arxiv.org/abs/2409.13025) |
| Dual-rail | One excitation shared by [two transmons](https://arxiv.org/abs/2307.08737) | [Most errors are losses that can be detected](https://arxiv.org/abs/2307.08737) | [Three transmons per qubit in Amazon's chip](https://arxiv.org/abs/2307.08737), and time to check |

Sources: transmon ([charge noise](https://arxiv.org/abs/cond-mat/0703002), [anharmonicity](https://arxiv.org/abs/2304.06087)); fluxonium ([the chain](https://arxiv.org/abs/1904.06560), [gains and interaction](https://arxiv.org/abs/2304.06087), [reset](https://arxiv.org/abs/2203.16302)); cat ([Amazon's paper](https://arxiv.org/abs/2409.13025)); dual-rail ([Amazon's paper](https://arxiv.org/abs/2307.08737)).

Guess: the choice is less about having the fewest errors than about having errors that are cheap to correct.

## The order of the work

The timeline shows steps, not dates. The order is this lesson's own arrangement, for a transmon. Steps can lead back: a layout change that cuts a stray coupling [also shifts the intended circuit values](https://arxiv.org/abs/2411.16967).

![Timeline](../interactive/02-timeline-design-steps.json)

More sources: Step 3, nodes and branches ([arxiv.org](https://arxiv.org/abs/2411.16967)); Step 4, the Josephson energy ([arxiv.org](https://arxiv.org/abs/1904.06560)); Step 5, corrections to the formulas ([arxiv.org](https://arxiv.org/abs/2005.12667)); Step 6, pulses that are too long ([arxiv.org](https://arxiv.org/abs/0901.0534)); Step 7, stray capacitance ([arxiv.org](https://arxiv.org/abs/2411.16967)); Step 8, the drained qubit ([arxiv.org](https://arxiv.org/abs/0803.4490)).

## From frequency to two values

Two energies fix a bare transmon. The Josephson energy, E_J, comes from the junction's critical current, the most it carries before a voltage appears. The charging energy, E_C, falls as the total capacitance rises. Both are given here as frequencies.

Follow the chart, and watch the loops that lead back to the junction. They start when charge noise, level spacing or frequency comes out wrong.

![Flow chart](../interactive/02-flow-junction-and-capacitor.json)

Sources: the spacing, and charge noise against the ratio ([arxiv.org](https://arxiv.org/abs/cond-mat/0703002)); the frequency, and ratios of 20 to 80 ([arxiv.org](https://arxiv.org/abs/2005.12667)); a ratio of 50 or more, and flux noise ([arxiv.org](https://arxiv.org/abs/1904.06560)); subtracting the couplings ([arxiv.org](https://arxiv.org/abs/2411.16967)). The example's numbers are this lesson's own calculation.

**The example.** The inputs are a free choice: E_J = 15 GHz and E_C = 0.25 GHz, a ratio of 60. The last column solves the full equation.

| Quantity | By formula | By computer |
| --- | --- | --- |
| Critical current | 30.20 nA | – |
| Total capacitance | 77.48 fF | – |
| Junction inductance | 10.90 nH | – |
| Qubit frequency | 5.227 GHz | 5.214 GHz |
| Anharmonicity | −250 MHz | −283 MHz |
| Drift of the frequency with stray charge, peak to peak | 2.2 kHz | 1.9 kHz |

Sources: own calculation, with formulas from [the 2007 transmon paper](https://arxiv.org/abs/cond-mat/0703002), [a review](https://arxiv.org/abs/2005.12667) and [a guide](https://arxiv.org/abs/1904.06560).

It is still an LC circuit. The ordinary formula 1/(2π√LC) gives 5.477 GHz, and subtracting E_C gives the 5.227 GHz in the table. An E_J that is 5% low moves the qubit down by 139 MHz.

## One transmon and its neighbors

The schematic puts the example's two parts, in yellow, among the lines that control and read them. Start at the junction pair, then follow each connection outward. Nearly every link is a small capacitor, and each one adds to the qubit's total.

![Diagram](../interactive/02-diagram-one-transmon.json)

This is a simplified schematic, not a layout.

Sources: Junction pair ([nonlinear inductor](https://arxiv.org/abs/2005.12667), [tuning and noise](https://arxiv.org/abs/1904.06560)); Capacitor ([charge noise](https://arxiv.org/abs/cond-mat/0703002), [couplings](https://arxiv.org/abs/2411.16967)); Drive line ([small capacitor](https://arxiv.org/abs/1904.06560), [weak coupling](https://arxiv.org/abs/2005.12667)); Flux line ([arxiv.org](https://arxiv.org/abs/1904.06560)); Readout resonator ([the shift](https://arxiv.org/abs/1904.06560), [the phase](https://arxiv.org/abs/2005.12667)); Purcell filter ([how it works](https://arxiv.org/abs/1904.06560), [the hundredfold cut](https://arxiv.org/abs/1504.06030)); Coupler ([two paths](https://arxiv.org/abs/1803.09813), [wiring](https://arxiv.org/abs/1910.11333)).

## Gates: fast, but not too fast

A gate is one small operation. For one qubit it is a microwave pulse. A long pulse gives the qubit time [to decay or lose phase](https://arxiv.org/abs/0901.0534). A short one has a wide spectrum, and the state [leaks to a level outside 0 and 1](https://arxiv.org/abs/2005.12667).

![A long pulse has a narrow spectrum; a short pulse has a wide one that reaches the next step](../visuals/02-lesson-pulse-width.svg)

Source: [arxiv.org](https://arxiv.org/abs/2005.12667).

The common remedy, **DRAG**, adds a second signal shaped like [the slope of the first](https://arxiv.org/abs/0901.0534). Google reports [25 ns one-qubit gates](https://arxiv.org/abs/2408.13687) on its 105-qubit chip.

Two-qubit gates need a coupling that can be turned off again. A tunable coupler does it by cancellation.

![A direct path and a path through the coupler, with opposite signs, cancel](../visuals/02-lesson-two-paths.svg)

Source: [arxiv.org](https://arxiv.org/abs/1803.09813).

A group at MIT reported in 2021 a two-qubit gate with [99.76 ± 0.07% fidelity in 60 ns](https://arxiv.org/abs/2011.01261) with such a coupler. Fidelity says how close a gate comes to the ideal one. When the coupling is turned off, a little is left over. It is mostly **ZZ crosstalk**: a qubit's frequency depends on its neighbor's state.

## Reading without spoiling

A resonator that empties fast gives a quick answer but also drains the qubit. An ETH Zurich chip of 2017 shows what a filter is worth. It read its qubit with [99.2% fidelity in 88 ns](https://arxiv.org/abs/1701.06933), and the qubit lived [7.6 µs](https://arxiv.org/abs/1701.06933). Behind a plain resonator it would last only about 0.24 µs, by this lesson's own estimate from [a standard formula](https://arxiv.org/abs/0803.4490).

## Dividing the error budget

Some errors do more harm than others. Google's budget therefore multiplies each measured error by a sensitivity. In the chart, "two-qubit gates" leaves out crosstalk and leakage, which have bars of their own.

![Bars: two-qubit gates 41%, idling 20%, crosstalk 11%, readout 11%, one-qubit gates 9%, leakage 5%, reset 2%, heating 1%](../visuals/02-lesson-error-budget.svg)

Source: [Google's own figures for its 72-qubit chip](https://arxiv.org/abs/2408.13687), simulated for one step in the size of its error-correcting code. The model was [20% too optimistic](https://arxiv.org/abs/2408.13687) about the measured performance, so some causes are missing.

## What goes to layout

Layout needs each value with a limit. No source was found with one complete list of tolerances. To hold the example within ±50 MHz, with all else perfect, E_J must be right to about ±1.8%, by this lesson's own calculation. If the process cannot do that, the design needs tuning or spare frequency room.

## Flash cards

The cards repeat the ideas and words of this lesson. Say your answer before you turn a card.

![Flash cards](../interactive/02-flash-cards.json)

More sources: Fluxonium, its low frequency ([arxiv.org](https://arxiv.org/abs/2203.16302)).

## Check yourself

Seven questions follow the design from junction to error budget. Each has one right answer, and a short reason appears once you have chosen.

![Quiz](../interactive/02-quiz.json)

More sources: the drained qubit ([arxiv.org](https://arxiv.org/abs/0803.4490)); pulses that are too long ([arxiv.org](https://arxiv.org/abs/0901.0534)).

The full section, with all formulas and steps: [Designing the circuit](../detailed/02-designing-the-circuit.md). Next comes [layout, simulation and tools](../detailed/03-layout-simulation-and-tools.md).

Looked up 26 December 2026.
