# Ions, atoms, light and Majoranas

Four kinds of quantum machine ask very different things of a chip, and one has no qubit chip at all. This lesson shows what a designer decides in each case. A qubit is the unit of quantum data, and a two-qubit gate makes the state of one qubit depend on another.

The mark † stands for a preprint: no journal version of the paper was found. What a company reports about its own devices is its own claim.

## Four kinds, four jobs for the chip

Start with the question of what holds the qubit. An ion is an atom with an electric charge, so voltages can hold it. A neutral atom has no charge, so light must do it. A photon, a single particle of light, travels through the chip.

| Kind | Where the qubit is | What is designed | Main trade or limit |
| --- | --- | --- | --- |
| Trapped ion | [Floating above flat electrodes](https://arxiv.org/abs/1904.04178) | Radio-frequency (rf) rails, control electrodes, wiring | A lower ion is [held more stiffly](https://arxiv.org/abs/1904.04178), but [heated far more](https://arxiv.org/abs/1904.04178) |
| Neutral atom | In a spot of light, in a [glass vacuum cell](https://arxiv.org/abs/2312.03982) | Pattern of spots, zones, moves | Laser power, and [slow moves](https://arxiv.org/abs/2312.03982) |
| Photon | In [one of two paths](https://arxiv.org/abs/quant-ph/0006088) | Sources, filters, switches, detectors | Every part loses some light |
| Majorana | [Shared between the ends of a wire](https://arxiv.org/abs/cond-mat/0010440), if the claim holds | Wire, gates, readout dot | A longer wire protects better, but leaves less of the [charging energy](https://arxiv.org/abs/2502.12252)† the design needs |

Sources: [ion review, 2019](https://arxiv.org/abs/1904.04178); [Harvard and QuEra](https://arxiv.org/abs/2312.03982); [photons](https://arxiv.org/abs/quant-ph/0006088); [Kitaev](https://arxiv.org/abs/cond-mat/0010440); [Microsoft’s roadmap](https://arxiv.org/abs/2502.12252)†.

## How they got here

The timeline puts the ideas, machines and disputes of this lesson in order of year. Events of the same year stand in no special order.

![Timeline](../interactive/05-timeline-four-kinds.json)

## The ion trap: a layout of electrodes

This chip is the closest to familiar work: metal levels, routing, decoupling and too few pins. Many figures come from a [2020 manual for two Sandia traps](https://arxiv.org/abs/2009.02398)†, which reads like a data sheet. Click each number to see what the part does and what limits it.

![Diagram](../interactive/05-ion-trap.json)

Sources: Rf rails ([field and range](https://arxiv.org/abs/1904.04178), [Sandia’s voltage](https://arxiv.org/abs/2009.02398)†); Control electrodes ([arxiv.org](https://arxiv.org/abs/2009.02398)†); Ions ([height](https://arxiv.org/abs/2009.02398)†, [the trade](https://arxiv.org/abs/1904.04178)); Slot ([arxiv.org](https://arxiv.org/abs/2009.02398)†); Laser beam ([arxiv.org](https://arxiv.org/abs/1904.04178)); Connections and capacitor ([arxiv.org](https://arxiv.org/abs/2009.02398)†).

**Fewer wires for each ion.** Quantinuum’s H1 trap needed [9.9 signals for each qubit](https://arxiv.org/abs/2511.05465), and its Helios of 2025 needs [2.8](https://arxiv.org/abs/2511.05465), by the company’s figures. Shared wiring is one reason. In the step between, the H2 trap, part of the fall came from loading more ions.

**Three ways in.** Signals reach the ions by beams over the chip, by light guided inside it, or by a current in the trap. Guided light still had open problems in 2019: [many wavelengths at once](https://arxiv.org/abs/1904.04178), and loss.

![Side views of a beam over the chip, a light guide inside it, and a current with its magnetic field](../visuals/05-lesson-three-ways-in.svg)

Sources: [beams and guides](https://arxiv.org/abs/1904.04178); [current in the trap](https://arxiv.org/abs/2407.07694), from Oxford Ionics.

## The atom machine: optics in place of a chip

Here a panel of pixels sets the sites, moving light does the wiring, and a camera reads. One flash of light serves [a whole zone of pairs](https://arxiv.org/abs/2304.05420). Moving is slow, and atoms get lost, so the machine must also refill itself. The chart follows one round.

![Three zones for storage, gates and reading, with arrows between them](../visuals/05-lesson-atom-zones.svg)

![Flow chart](../interactive/05-one-round-with-atoms.json)

Sources: the picture, zones, moves, gate, reading and spare atoms ([Harvard and QuEra, 2023](https://arxiv.org/abs/2312.03982)); catching and losing atoms ([arxiv.org](https://arxiv.org/abs/2608.05010)†); camera and 12.6 seconds ([Caltech](https://arxiv.org/abs/2403.12021)); refilling ([2025 experiment](https://arxiv.org/abs/2506.20660)); Rydberg state ([arxiv.org](https://arxiv.org/abs/1009.2267)). The order of the whole loop was arranged for this lesson.

## The photonic chip: a budget of light

A radio engineer adds up decibels along a chain, and the same sum works here. The difference is that a lost photon is a lost qubit, and [no amplifier can bring it back](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md). PsiQuantum writes of schemes that still work when [about one photon in ten is lost](https://arxiv.org/abs/2404.17570). That is 458 mdB, by a calculation made for these notes.

![Bars for a budget of 458 mdB, a path of 254 mdB and a path of 503 mdB](../visuals/05-lesson-light-budget.svg)

Sources: [part losses and detector efficiencies](https://arxiv.org/abs/2404.17570), measured by PsiQuantum on best designs or selected parts. The path and the sums were made for these notes and mix parts of different process flows.

Guess: a real photon would pass more parts than this path has. The company itself says that useful computing [needs better parts than its first version](https://arxiv.org/abs/2404.17570). The fidelity of its two-qubit “fusion” measurement, a score for how close it comes to the ideal, is [99.22%](https://arxiv.org/abs/2404.17570), but that [leaves loss out](https://arxiv.org/abs/2404.17570).

## The Majorana device and its dispute

Microsoft lays a strip of aluminum on a thin semiconductor to make a wire. In theory, one electron’s worth of state is [shared between its two ends](https://arxiv.org/abs/cond-mat/0010440), and each half is a Majorana state. The data would be the parity: whether the number of electrons is even or odd. A quantum dot, a small island of electrons, is joined to both ends. Its capacitance changes by [up to 1 fF](https://arxiv.org/abs/2401.09549) with the parity.

![A wire with a pink circle at each end, a dot joined to both ends, and a resonator off the chip](../visuals/05-lesson-majorana-device.svg)

Source: [Microsoft’s 2025 paper in Nature](https://arxiv.org/abs/2401.09549).

**The question** is whether the ends hold Majorana states at all. Andreev states, which are ordinary low-energy states, can [look much the same](https://arxiv.org/abs/2401.09549) in a measurement.

- **Microsoft’s case.** The company says that several devices [passed its test](https://arxiv.org/abs/2207.02472). By its own simulations, a device that passes has [less than an 8% chance of being false](https://arxiv.org/abs/2207.02472), at 95% confidence. The paper calls the test [indirect](https://arxiv.org/abs/2207.02472).
- **The critic’s case.** Henry Legg, a physicist, narrowed the range of magnetic field for one device, and it [no longer passed](https://arxiv.org/abs/2502.19560)†. The narrower range still held the region claimed to be topological, the word for a wire that holds Majorana states. He also reports [two versions of the test’s code](https://arxiv.org/abs/2502.19560)†, one for simulated data and one for measured.
- **Microsoft’s answer.** The change [does not shift the results beyond chance](https://arxiv.org/abs/2504.13240)†, and such a test [naturally reacts somewhat to the range chosen](https://arxiv.org/abs/2504.13240)†.
- **Where it stands.** The Nature paper says that [more evidence is needed](https://arxiv.org/abs/2401.09549). A June 2026 preprint calls the company’s newer devices topological, yet its model of the reading [fits either kind of state](https://arxiv.org/abs/2606.03884)†. Nature printed [Legg’s critique and Microsoft’s reply](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md) that month. It is not settled.

That preprint, on devices with lead in place of aluminum, also reports that one of the qubit’s two parities held for [about 20 seconds](https://arxiv.org/abs/2606.03884)†. The company says this carries over directly to the qubit’s lifetime. A reading made for these notes is narrower: the other parity was left for later. In an aluminum device, a 2025 preprint had put that other one at only [14.5 µs](https://arxiv.org/abs/2507.08795)†.

## All six kinds side by side

Each figure belongs to the device named, not to its whole kind. Look for the word "planned" before you compare. Gate time alone misleads: in Helios, moving the ions sets the pace.

| Device | Two-qubit gate | Links between qubits |
| --- | --- | --- |
| Superconducting: Google, 2019 and 2024 | [12 ns](https://arxiv.org/abs/1910.11333), then [42 ns](https://arxiv.org/abs/2408.13687), measured | [Nearest neighbors](https://arxiv.org/abs/1910.11333) (2019 chip) |
| Silicon spin: Diraq and imec, 2024 | [212 ns](https://arxiv.org/abs/2410.15590), measured | [Neighboring dots](https://arxiv.org/abs/2410.15590) |
| Ion, lasers: Quantinuum Helios, 2025 | [About 70 µs](https://arxiv.org/abs/2511.05465), measured | [Any pair, by moving ions](https://arxiv.org/abs/2511.05465) |
| Ion, current: Oxford Ionics, 2024 | [About 120 µs](https://arxiv.org/abs/2407.07694), measured | [Any pair, planned](https://arxiv.org/abs/2407.07694) |
| Atom: Harvard and QuEra, 2023 | [270 ns](https://arxiv.org/abs/2312.03982), measured | Any pair within reach, [about 200 µs a move](https://arxiv.org/abs/2312.03982) |
| Photon: PsiQuantum, 2024 | No like-for-like figure | Guides, and [fiber, shown over 42 m](https://arxiv.org/abs/2404.17570) |
| Majorana: Microsoft | [About 1 µs](https://arxiv.org/abs/2606.03884)† for operations in general, planned | [Joint measurements, planned](https://arxiv.org/abs/2502.12252)† |

Sources: the papers linked in the table. Figures for a company’s device are the company’s own.

## Flash cards

The cards repeat the main words and ideas. Say your answer aloud before you turn a card. A few facts, such as the overhanging metal and Caltech’s laser power, appear only here.

![Flash cards](../interactive/05-flash-cards.json)

## Check yourself

Seven questions cover the four kinds. Each has one right answer, and a short reason follows. If a reason surprises you, go back to that part.

![Quiz](../interactive/05-quiz.json)

## Read more

The [full section](../detailed/05-ions-atoms-light-and-majoranas.md) adds Sandia’s data table, all part losses, and sizes, temperatures and wiring for all six kinds. Silicon spin is in [section 4](../detailed/04-materials-process-and-yield.md), and error correction in [section 7](../detailed/07-error-correction-as-a-design-problem.md).

Looked up 26 December 2026.
