# Package, cryostat, control and calibration

A bare quantum chip does nothing until it has a box, a very cold refrigerator and a rack of electronics. Much of that system will look familiar: matched lines, attenuators, amplifiers and fast converters. Three things are new. The box can shorten the life of a qubit, the circuit that holds one quantum bit. Every loss has a temperature. And the settings go stale, so the machine must keep measuring itself.

This lesson is about superconducting chips, and ends with a look at other kinds. The mark † stands for a preprint: no journal version of the paper was found. What a company reports about its own machine is its own claim.

## The box can ring

A package [keeps noise out, carries lines in and out, and takes heat away](https://arxiv.org/abs/2012.01438). It must also not ring at the wrong frequency. A closed metal box has resonances, called **modes**, and so does the slab of silicon. A qubit can leak its energy into a mode that lies gigahertz away. Authors at MIT advise keeping the lowest modes [above twice the highest qubit frequency](https://arxiv.org/abs/2012.01438).

![Three chips on a line of frequency: only the 5 by 5 mm chip lies above 10 GHz](../visuals/06-lesson-chip-modes.svg)

Source: [MIT’s package paper](https://arxiv.org/abs/2012.01438), for all three chips and the limit.

The metal matters too. In MIT’s simulation, the walls alone would limit a 5 GHz qubit’s lifetime to [6 ms with gold plating and 20 ms with bare copper, but 5.8 s with a thin film of aluminum](https://arxiv.org/abs/2012.01438). Aluminum is a superconductor when cold.

## Down to the chip and back

The refrigerator is a tower of plates, each colder than the one above. A pulse goes down through attenuators, and a very faint reply comes up through amplifiers. Click the numbers in the order of the signal. The temperatures are those of the noise calculation below.

![Diagram](../interactive/06-signal-chain.json)

Sources: rack ([arxiv.org](https://arxiv.org/abs/2106.06173)); attenuators ([how they work, and the usual wiring](https://arxiv.org/abs/2106.06173), [ETH Zurich’s choice and cooling power](https://arxiv.org/abs/1806.07862)); package ([arxiv.org](https://arxiv.org/abs/2012.01438)); circulators and parametric amplifier ([arxiv.org](https://arxiv.org/abs/2106.06173)); why the first stage decides ([arxiv.org](https://arxiv.org/abs/1904.06560)); transistor amplifier ([gain](https://arxiv.org/abs/2005.12667), [noise](https://arxiv.org/abs/1904.06560)). The heat figures assume a peak of [-66 dBm at the qubit](https://arxiv.org/abs/2106.06173) and no loss in the cables.

**How faint is the reply?** For one published readout at ETH Zurich, with [about 2.5 photons in the resonator](https://arxiv.org/abs/1701.06933), a calculation made for these notes gives about -117 dBm at the chip. A second calculation scores an example chain. A perfect amplifier that keeps both phases of the signal, with no loss, would score 1. The chain reaches 0.50, and without its first amplifier only 0.03. Loss before that amplifier cannot be repaired later.

## Noise and heat pull in opposite directions

On a board, an attenuator wastes signal. Here it works as the noise filter. One **photon**, the smallest portion of a 5 GHz signal, matches a temperature of [about 240 mK](https://arxiv.org/abs/2012.01438). Noise is counted in photons here. The picture follows it down a line with 20 dB at each of three plates.

![Noise falls from 1,250 photons to 28.5, to 0.38 and to 0.004](../visuals/06-lesson-noise-steps.svg)

Sources: a calculation made for these notes. For the same three attenuators, at 6 GHz and with its own colder plates, ETH Zurich calculated [0.0024 photon](https://arxiv.org/abs/1806.07862).

A colder attenuator [works better, but its heat lands on a colder plate](https://arxiv.org/abs/2106.06173), where less can be removed. The cables bring heat as well. The table shows what each plate can take, and which plate fills up first.

| Plate | Heat it can remove | Heat brought by one steel drive cable | Cables until that is used up |
| --- | --- | --- | --- |
| 50 K | 30 W at 45 K | 45 mW | about 670 |
| 4 K | 1.5 W at 4.2 K | 1.0 mW | 1,500 |
| Still | 40 mW at 1.2 K | 4 µW | 10,000 |
| Cold plate | 200 µW at 140 mK | 0.4 µW | 500 |
| Mixing chamber, the coldest | 19 µW at 20 mK | 0.013 µW | about 1,500 |

Sources: columns two and three are [ETH Zurich’s figures for its refrigerator, published in 2019](https://arxiv.org/abs/1806.07862). The last column is a division made for these notes. The heat per cable is uncertain, by a fifth at 4 K and by about half or more elsewhere.

The cold plate fills first on these figures, though the 50 K plate is within the uncertainty. The table counts conduction only. With signals and steady currents added, ETH Zurich predicted that 50 qubits need [124 high-frequency lines and about 30% of the power at the two coldest plates](https://arxiv.org/abs/1806.07862).

Moving the electronics into the cold would save cables, but it adds heat. IBM measured [23 mW per qubit](https://arxiv.org/abs/2302.11538) for its own controller chip at 4 K. By a calculation made for these notes, 1.5 W would then serve about 65 qubits, before any cable or amplifier is counted.

## Bringing up a new chip

Board bring-up goes from power rails to clocks to functions. Here, too, each step uses the one before. The difference is that at first nothing is known exactly, not even the qubit’s frequency. Steps 2 to 8 are a simplified reading of [one guide’s graph of calibration steps](https://arxiv.org/abs/2106.06173).

![Timeline](../interactive/06-timeline-bring-up.json)

Three of the steps differ only in their pulses and waits:

![Rabi varies a pulse, the lifetime test varies a wait, and Ramsey varies the wait between two half pulses](../visuals/06-lesson-three-tests.svg)

Source: [the same guide](https://arxiv.org/abs/2106.06173).

## Keeping it in tune

In 2019 Google stored [more than 100 settings per qubit](https://arxiv.org/abs/1910.11333). It reported [about 36 hours of calibration after the first cooling, then 4 hours a day](https://arxiv.org/abs/1910.11333). To avoid redoing everything, the steps form a graph that shows which result each one needs. The chart is a simplified reading of that idea. Follow the loops back: they are the point.

![Flow chart](../interactive/06-keep-calibrated.json)

Sources: the graph, the settings and what to check again ([Google](https://arxiv.org/abs/1910.11333)); time limit and quick check ([arxiv.org](https://arxiv.org/abs/1803.03226)†); drift ([outliers](https://arxiv.org/abs/2308.02321), [lifetimes](https://arxiv.org/abs/1809.01043)), both from Google; warming up ([Fraunhofer](https://arxiv.org/abs/2512.18037)†).

Within one cooldown, a qubit’s frequency can also be steady. The Fraunhofer group watched eight simple qubits for [95 hours](https://arxiv.org/abs/2512.18037)†, and their frequencies stayed [within 100 kHz](https://arxiv.org/abs/2512.18037)†.

## Measuring how good it is

No single test tells the whole truth about a gate, one small operation on a qubit. Read the last column first. **Fidelity** is a score for how close a gate comes to the ideal one.

| Method | What it does | What it misses |
| --- | --- | --- |
| Process tomography | Rebuilds the full action of a gate | [Mixes in errors of preparation and measurement](https://arxiv.org/abs/2106.06173) |
| Gate set tomography | Fits gates, preparation and measurement together | [Slow and demanding](https://arxiv.org/abs/2106.06173), so drift can spoil it |
| Randomized benchmarking | Runs growing numbers of random gates and fits the decay | [Says little about the cause](https://arxiv.org/abs/2106.06173) |
| Interleaved benchmarking | Puts one chosen gate between the random ones | Steady errors can give [a false fidelity](https://arxiv.org/abs/2106.06173) |
| Cross-entropy benchmarking | Compares random circuits with a simulation | [Cannot be used directly on the largest circuits](https://arxiv.org/abs/1910.11333), as an ordinary computer must supply the ideal answer |

Sources: [the practical guide](https://arxiv.org/abs/2106.06173) and [Google’s 2019 paper](https://arxiv.org/abs/1910.11333), as linked in the table.

Both kinds of tomography and randomized benchmarking also assume that [errors have no memory and that a qubit has only two levels](https://arxiv.org/abs/2106.06173). Most real devices break both assumptions.

Parts measured alone look better than they are together. When Google read all qubits at once, its median error for a 0 rose [from 0.97% to 1.8%](https://arxiv.org/abs/1910.11333).

## Other kinds of qubit

Ions, atoms and silicon spins move the problem elsewhere. Ion machines need many slow voltages and lasers. Neutral atoms can sit in a [room-temperature vacuum chamber](https://arxiv.org/abs/2403.12021), but one array of 6,100 atoms used [130 W of laser light](https://arxiv.org/abs/2403.12021). Silicon spins need the same kind of refrigerator, and tuning them well [still takes much work by hand](https://arxiv.org/abs/2410.15590), say Diraq and imec.

## Flash cards

The cards repeat the main words and ideas. Say your answer aloud before you turn a card. A few facts, such as how an ion machine saves wires, appear only here.

![Flash cards](../interactive/06-flash-cards.json)

## Check yourself

Seven questions cover the box, the cold, the bring-up and the tests. Each has one right answer, and a short reason follows. If a reason surprises you, go back to that part of the lesson.

![Quiz](../interactive/06-quiz.json)

## Read more

The [full section](../detailed/06-package-cryostat-control-and-calibration.md) has the calculations step by step, wire bonds, the electronics in the rack, crosstalk and more on other kinds of qubit. The readout circuit on the chip is in [section 2](../detailed/02-designing-the-circuit.md). Error correction is in [section 7](../detailed/07-error-correction-as-a-design-problem.md).

Looked up 26 December 2026.
