# Error correction as a design problem

An error-correcting code spreads protected qubits, the parts that hold quantum information, over many physical ones and keeps checking them. For the designer, a code is a specification: it fixes the wiring, the quality of the gates, the time for each round of checks and the speed of the computer beside the chip. This lesson shows what several codes ask for, and what has been shown as of December 2026.

The mark † stands for a preprint: no journal version of the paper was found. What a company reports about its own hardware is its own claim.

## One patch, qubit by qubit

You may know error-correcting memory. The idea is similar, but the stored state cannot be copied or looked at, and the checks themselves can be wrong. **Data qubits** hold the protected state, called the **logical qubit**. **Check qubits** measure whether small groups of them have even or odd parity. The **distance**, d, is the smallest number of errors that can do harm unseen. Click the numbers to follow the wiring of the **surface code**, the code with the simplest wiring here.

![Diagram](../interactive/07-patch.json)

Sources: parity checks, their two kinds and nearest neighbors ([arxiv.org](https://arxiv.org/abs/1208.0928)); numbers of qubits, and the four for leakage ([Google](https://arxiv.org/abs/2408.13687)). The number of couplers was calculated for these notes.

## What distance costs

The **threshold** is the physical error rate below which a larger code gives a better logical qubit. Just meeting it is not enough, because [the number of qubits climbs steeply near it](https://arxiv.org/abs/1208.0928). Google reports for its own chip [0.143% logical error per cycle at distance 7, and a gain of 2.14 for each step of two in distance](https://arxiv.org/abs/2408.13687). A **cycle** is one round of all checks.

Suppose the aim is one error in a million cycles. From Google’s figures, the distance must then be 27, with [1,457 qubits](https://arxiv.org/abs/2408.13687) for one logical qubit. The picture keeps the same starting error and changes only the gain.

![Three bars: 1,457 qubits at a gain of 2.14, 721 at 4 and 337 at 12](../visuals/07-lesson-gain.svg)

Sources: a calculation made for these notes, from [Google’s figures](https://arxiv.org/abs/2408.13687). It covers storage only and assumes that the gain stays the same up to the final distance.

The wiring grows as well. With the line scheme of [Google’s 2019 chip](https://arxiv.org/abs/1910.11333), the distance-27 patch would need 5,965 signal lines, by a calculation made for these notes. That is about four for each qubit.

## Four ways to pay

A [2009 proof](https://arxiv.org/abs/0909.5200) limits what a flat chip with short wires can do. To need far fewer qubits, some couplers must be long.

![Left, a check with four short couplers; right, a check with four short and two long ones](../visuals/07-lesson-reach.svg)

Source: [IBM’s paper on the gross code](https://arxiv.org/abs/2308.07915).

The table sets this **gross code** beside three others. A **cat qubit** has far fewer bit flips, which swap 0 and 1, than phase flips, which upset the timing between them. A **color code** is a relative of the surface code. The examples differ in size, so this is not a ranking.

| Code | Qubits | Reach of the couplers | Layers of couplers | Main price |
| --- | --- | --- | --- | --- |
| Surface code | [Nearly 3,000 for 12 logical qubits](https://arxiv.org/abs/2308.07915), IBM’s estimate | [Nearest neighbors](https://arxiv.org/abs/1208.0928), four for each inner qubit | One | Many qubits |
| Gross code | [288 for 12 logical qubits](https://arxiv.org/abs/2308.07915), IBM’s estimate | [Six for each inner qubit](https://arxiv.org/abs/2308.07915), two of them long | [Two in theory](https://arxiv.org/abs/2308.07915). An MIT program used [four routing tiers and the qubit tier](https://arxiv.org/abs/2507.23011) | Long couplers through many layers |
| Line of cat qubits, Amazon | [Five cat qubits and four transmons](https://arxiv.org/abs/2409.13025) for one logical qubit at distance 5 | Along a line | Not given | [One bit flip in any cat qubit is a logical error](https://arxiv.org/abs/2409.13025) |
| Color code on ions, Quantinuum | [13, 37 and 73 for distances 3, 5 and 7](https://arxiv.org/abs/2610.24077)† | Any ion can meet any other | None: the ions move | Time, and errors: [36% of its estimated error budget is lost state, chiefly from moving](https://arxiv.org/abs/2610.24077)† |

Sources: as linked in the table.

In November 2026 IBM said that a revised code needs [five connections for each qubit instead of six](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling). It also said that its couplers now reach [20 mm](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling).

## The decoder’s two deadlines

The **decoder** is an ordinary computer that works out from the checks what probably went wrong. It has two separate specifications: how many checks it can process, and how soon one answer arrives. The chart follows one cycle and is simplified: on a real chip, new checks keep arriving while the decoder works.

![Flow chart](../interactive/07-correction-cycle.json)

Sources: cycle target, and errors noted in software ([arxiv.org](https://arxiv.org/abs/1208.0928)); Google’s cycle, backlog, growth of the data, 63 µs and clock speed ([Google](https://arxiv.org/abs/2408.13687)); 550 ns ([Shenzhen](https://arxiv.org/abs/2605.04892)†); 10 µs ([RSA plan](https://arxiv.org/abs/2505.15917)†).

Slower qubits relax the first deadline. Two cycles of Atom Computing’s larger code took [about 400 ms](https://arxiv.org/abs/2606.04079)†, so one cycle is some 180,000 times as long as Google’s, by a calculation made for these notes. The price is a longer program.

## Gates between logical qubits

Storing is not computing. On a fixed grid, two logical qubits usually meet by **lattice surgery**, which takes area and time.

![Two patches apart, merged through the gap between them, and apart again](../visuals/07-lesson-surgery.svg)

Source: [a 2019 scheme for surface code layouts](https://arxiv.org/abs/1808.02892).

One experiment shows the scale. A gate between two distance-3 logical qubits needed [a region of up to 7 × 7 data qubits, over six cycles](https://arxiv.org/abs/2607.01473). With its checks, a full block of that size has 97 qubits, by a calculation made for these notes. Storing the two alone would take 34.

Atoms can do it differently: a whole block is moved into another, and the gate happens [in a single parallel step](https://arxiv.org/abs/2312.03982).

## What has been shown, and what is planned

The timeline starts with two papers that set the terms, goes on to experiments, and ends with IBM’s plans. Each experiment says who reports it and whether a journal has reviewed it. The three plans at the end are not evidence.

![Timeline](../interactive/07-timeline-shown-and-planned.json)

More sources: USTC’s repeat of storage ([listed in a later USTC paper](https://arxiv.org/abs/2607.01473), [its factor](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md)); Atom Computing’s 1.30 ([arxiv.org](https://arxiv.org/abs/2606.04079)†); publication in *Science* ([first topic, section 9](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md)); Starling ([IBM’s November update](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling)). Journal names came mostly from web searches, not from the journals’ own pages.

The table draws the line between storage and gates. "Gain" means that a larger code made fewer errors.

| Hardware | Storage gains with size? | Gates between logical qubits gain with size? |
| --- | --- | --- |
| Superconductors | [Yes](https://arxiv.org/abs/2408.13687), reviewed and repeated in effect | Not found. Gates run, with [a CNOT fidelity of 0.643](https://arxiv.org/abs/2607.01473) |
| Neutral atoms | [Yes](https://arxiv.org/abs/2506.20661), reviewed and repeated in part | [Yes, with conditions](https://arxiv.org/abs/2312.03982), reviewed |
| Trapped ions | [Yes, Quantinuum claims](https://arxiv.org/abs/2610.24077)†, no repeat found | [Yes, Quantinuum claims](https://arxiv.org/abs/2610.24077)† |

Sources: as linked in the table. "Not found" describes a search, not a proof.

## Flash cards

The cards repeat the main words and ideas. Say your answer aloud before you turn a card. A few facts, such as erasure qubits and rare bursts of errors, appear only here.

![Flash cards](../interactive/07-flash-cards.json)

## Check yourself

Eight questions cover the patch, the codes, the decoder and the state of the field. Each has one right answer, and a short reason follows. If a reason surprises you, go back to that part of the lesson.

![Quiz](../interactive/07-quiz.json)

## Read more

The [full section](../detailed/07-error-correction-as-a-design-problem.md) has the worked example step by step, five decoders compared, every result with its limits, and the open problems. Cat qubits are introduced in [section 2](../detailed/02-designing-the-circuit.md), and moving ions and atoms in [section 5](../detailed/05-ions-atoms-light-and-majoranas.md). The heat that signal lines bring is in [section 6](../detailed/06-package-cryostat-control-and-calibration.md).

Looked up 26 December 2026.
