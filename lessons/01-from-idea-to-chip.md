# From idea to chip

Quantum computing began around 1980 as a question about physics. In the 1990s it gained a reason to be built, a way to fight errors, and proposals for hardware. This lesson follows the idea until it became chips that are designed to a specification. A qubit, the quantum counterpart of a bit, is explained in [the quantum section of the first topic](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md).

The mark † means that no journal version of a paper was seen on December 26, 2026.

## Forty-five years in twelve steps

The early names asked different questions: about energy, about imitating nature, and later about factoring. The line mixes these ideas with the experiments and machines, so you can see how they overlap in time. It is a selection, not a full record.

![Timeline](../interactive/01-timeline-ideas-to-processors.json)

More sources: 1985 ([the Leiden view and the Nobel prize, a preprint](https://arxiv.org/abs/2606.02770)); 1995 ([the date of the ion proposal](https://arxiv.org/abs/1009.2267)); 2019 ([the lead in speed](https://arxiv.org/abs/2406.18889)); 2025 ([H2 in 2023](https://arxiv.org/abs/2305.03828)).

## What the hardware must do

In April 2000 David DiVincenzo of IBM listed [five requirements for computing](https://arxiv.org/abs/quant-ph/0002077) and two for communication. The drawing turns them into the parts of one imagined machine. A 2010 review saw [a tension between the basic needs](https://arxiv.org/abs/1009.2267). In board terms, a qubit has to be isolated like a precision reference, and yet driven and probed like a bus.

![Diagram](../interactive/01-five-requirements.json)

Sources: all parts ([DiVincenzo](https://arxiv.org/abs/quant-ph/0002077)); decoherence ([Shor](https://arxiv.org/abs/quant-ph/9508027)); relaxed figures ([a paper of 2014](https://arxiv.org/abs/1402.4848)). The comparisons with circuit boards are this lesson’s own.

The error figures have relaxed since. In 2014 a group could cite a code that tolerates [about one error in a hundred steps](https://arxiv.org/abs/1402.4848). The list has critics too: a 2010 review found that its wording [suits many newer ideas badly](https://arxiv.org/abs/1009.2267).

## From tunneling to the transmon

Put an insulator about 1 nm thick between two superconductors, the metals used in this kind of chip, and you have [a Josephson junction](https://arxiv.org/abs/cond-mat/0411174)†. It makes a circuit’s energy levels uneven, so that a pulse can [drive one step and leave the others alone](https://arxiv.org/abs/1904.06560).

![Two ladders of energy levels: even gaps for a plain resonator, shrinking gaps with a junction](../visuals/01-lesson-levels.svg)

The chart follows such circuits from a physics experiment to a designed product. Its turning point is a choice about charge noise, the disturbance from stray charge.

![Flow chart](../interactive/01-tunneling-to-processor.json)

Sources: 1980s and 2004 ([review](https://arxiv.org/abs/2005.12667), [resonator proposal](https://arxiv.org/abs/cond-mat/0402216)); 1999 ([NEC](https://arxiv.org/abs/cond-mat/9904003)); 2002 ([quantronium](https://arxiv.org/abs/cond-mat/0205343), [flat point](https://arxiv.org/abs/cond-mat/0411174)†); flat point in use, and 2007 ([transmon](https://arxiv.org/abs/cond-mat/0703002)); 2008 ([lifetimes](https://arxiv.org/abs/0803.4490)); 2009 ([Yale](https://arxiv.org/abs/0903.2030)); 2014 ([Santa Barbara](https://arxiv.org/abs/1402.4848)); 2019 ([Google](https://arxiv.org/abs/1910.11333)).

**The bargain in numbers.** EJ says how readily electron pairs cross the junction. EC is the charging energy, and more capacitance makes it smaller. Anharmonicity is the unevenness of the levels.

| EJ/EC | Steepest slope of energy against charge, in units of EC per electron pair | Relative anharmonicity, approximate |
| --- | --- | --- |
| 20 | [0.073](https://arxiv.org/abs/cond-mat/0703002) | 7.9% |
| 50 | [0.00015](https://arxiv.org/abs/cond-mat/0703002) | 5.0% |
| 100 | [0.000000089](https://arxiv.org/abs/cond-mat/0703002) | 3.5% |

Sources: slopes, and the formula 1/√(8 × EJ/EC) behind the last column ([transmon paper](https://arxiv.org/abs/cond-mat/0703002)). The percentages are calculated for these notes, not quoted.

From 20 to 50, the slope falls about 490 times and the anharmonicity only about 1.6 times. The formula comes out too low: a full solution, also calculated for these notes, gives about 10 to 13% at 20 and 6.1% at 50.

## Five other beginnings

Other kinds of qubit started from other strengths. One reading of the history: each kind got some of the five requirements almost free from nature and had to engineer the rest.

| Kind | How it began | Where it stood early on |
| --- | --- | --- |
| Ions, or charged atoms | The idea [came from work on atomic clocks](https://arxiv.org/abs/1904.04178) | Traps were machined parts, until electrodes were [laid flat on one surface](https://arxiv.org/abs/1904.04178) |
| Neutral atoms | A proposal of 2000 to [excite atoms briefly](https://arxiv.org/abs/quant-ph/0004038) so that they interact | Two atoms [hardly interact](https://arxiv.org/abs/quant-ph/0004038) otherwise |
| Spins in semiconductors | Proposals of 1997: [electrons in quantum dots](https://arxiv.org/abs/cond-mat/9701055), which are tiny pockets, and [phosphorus atoms in silicon](https://patents.google.com/patent/US6472681B1/en) | The dot systems needed were [not yet built](https://arxiv.org/abs/cond-mat/9701055) |
| Photons, or particles of light | A scheme of 2000 with [ordinary passive optics](https://arxiv.org/abs/quant-ph/0006088) and feedback from detectors | [So much extra hardware](https://arxiv.org/abs/1009.2267) that most people doubted it at first |
| Majorana devices | Alexei Kitaev’s wire of 2000, which would store a qubit [in two states at its ends](https://arxiv.org/abs/cond-mat/0010440) | He called his own model ["simple but rather unrealistic"](https://arxiv.org/abs/cond-mat/0010440) |

Sources: ions ([review](https://arxiv.org/abs/1904.04178)); atoms ([proposal](https://arxiv.org/abs/quant-ph/0004038)); spins ([dots](https://arxiv.org/abs/cond-mat/9701055), [patent](https://patents.google.com/patent/US6472681B1/en)); photons ([scheme](https://arxiv.org/abs/quant-ph/0006088), [2010 review](https://arxiv.org/abs/1009.2267)); Majorana ([Kitaev](https://arxiv.org/abs/cond-mat/0010440)).

## A chip that reads like a board project

Google’s Sycamore of 2019 shows what design now means. By Google’s description, two silicon dies are [joined by indium bumps](https://arxiv.org/abs/1910.11333) and wire-bonded to [a three-layer circuit board](https://arxiv.org/abs/1910.11333). Its lines add up to 196, or about 3.6 for each qubit before readout.

![Four qubits with couplers between them, and bars for 54 microwave, 54 fast flux and 88 coupler lines](../visuals/01-lesson-qubits-and-couplers.svg)

Source: [Google’s paper](https://arxiv.org/abs/1910.11333). The sum of the lines and the ratio are calculated for these notes. Flux lines tune a qubit’s frequency with a magnetic field.

## Milestones since 2019, and what challenged them

A claim of speed against ordinary computers has two moving sides, because ordinary methods improve too. Read the middle column before the last one. The last column is a judgment, not a quotation.

| Milestone, as its makers put it | Challenge | Reading |
| --- | --- | --- |
| **2019, Google, Sycamore:** a sampling task in [about 200 seconds, against an estimated 10,000 years](https://arxiv.org/abs/2111.03011) | In 2024 a team was [seven times faster](https://arxiv.org/abs/2406.18889) on 1,432 graphics chips | Stands as engineering. The gap in speed has gone |
| **2020, USTC in China, light:** a sampling rate [about 10¹⁴ times faster](https://arxiv.org/abs/2012.01625) than the best simulation | In 2023 an ordinary method [beat the largest such experiments of the time](https://arxiv.org/abs/2306.03709), on the experimenters’ own tests. In 2025 USTC claimed to [beat that method](https://arxiv.org/abs/2508.09092)† | Contested |
| **2023, IBM, 127 qubits:** accurate results with [noise reduced afterwards](https://arxiv.org/abs/2306.14887) | An ordinary simulation was [more accurate](https://arxiv.org/abs/2306.14887) | Accuracy at scale, not an advantage |
| **2023, Harvard and partners, atoms:** up to [48 logical qubits](https://arxiv.org/abs/2312.03982), each protected by a group of physical ones | None was searched for. Part of the gain came [with error detection](https://arxiv.org/abs/2312.03982), not full correction | Counts, with that condition |
| **2023, Microsoft, Majorana:** devices [passed its own test](https://arxiv.org/abs/2207.02472) | A physicist finds that the result [depends on the chosen measurement ranges](https://arxiv.org/abs/2502.19560)†. Microsoft calls such objections ["unfounded"](https://arxiv.org/abs/2504.13240)† | Unproven |
| **2024, Google, Willow:** in a memory test, each step up in code size [divided the logical error by 2.14](https://arxiv.org/abs/2408.13687) | None found. Rare linked errors in simpler tests [were not explained at the time](https://arxiv.org/abs/2408.13687) | Counts |

Sources: Sycamore ([Google’s figures, as a later paper gives them](https://arxiv.org/abs/2111.03011), [2024](https://arxiv.org/abs/2406.18889)); light ([claim](https://arxiv.org/abs/2012.01625), [challenge](https://arxiv.org/abs/2306.03709), [answer](https://arxiv.org/abs/2508.09092)†); IBM ([challenge](https://arxiv.org/abs/2306.14887)); atoms ([paper](https://arxiv.org/abs/2312.03982)); Majorana ([test](https://arxiv.org/abs/2207.02472), [criticism](https://arxiv.org/abs/2502.19560)†, [reply](https://arxiv.org/abs/2504.13240)†); Willow ([paper](https://arxiv.org/abs/2408.13687)).

## Flash cards

The cards cover the history, the ideas and the words. Two ideas that lost ground, liquid magnetic resonance and the Majorana peak, appear mainly here. Say your answer before you turn a card.

![Flash cards](../interactive/01-flash-cards.json)

More sources: liquid magnetic resonance ([the random start](https://arxiv.org/abs/quant-ph/9811018)).

## Check yourself

Seven questions, each with one right answer. A short reason appears after you choose.

![Quiz](../interactive/01-quiz.json)

More sources: 2001 ([the random start](https://arxiv.org/abs/quant-ph/9811018)).

The full section, with more detail and every source: [From idea to chip](../detailed/01-from-idea-to-chip.md).

Looked up 26 December 2026.
