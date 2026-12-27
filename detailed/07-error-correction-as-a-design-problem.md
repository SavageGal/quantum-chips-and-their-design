# Error correction as a design problem

**In short:** An error-correcting code is a specification for the chip. It fixes how many neighbours each qubit has, how good the gates must be, how often every check is read, and how fast an ordinary computer must keep up. The surface code asks for the simplest wiring and pays in qubits. Newer codes ask for far fewer qubits and pay in long couplers and extra layers. Other designs move part of the work into the qubit itself, or replace wires with movement. As of December 2026, storing a logical qubit better by making the code larger has been shown on several kinds of hardware. For gates between logical qubits, we found two papers that show a gain: one on trapped ions, one on neutral atoms. In superconducting chips such gates have been run, but they still fail often.

The [first topic](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md) explains why correction is needed and lists the companies. This section asks what it does to the design. The nearest thing on a board is error-correcting memory. That comparison is ours, and it breaks down in two places: the stored state cannot be copied or looked at, and the checks themselves can be wrong, so they must be repeated.

A † marks a paper for which we found no journal version. Results that a company reports about its own hardware are named as its claim.

## What a code asks of the hardware

A few terms first. **Data qubits** hold the protected state, the **logical qubit**. **Check qubits** repeatedly measure parities of small groups of data qubits (whether the number of 1s is even or odd). One round of all checks is a **cycle**, and its results are the **syndrome**. An ordinary computer, the **decoder**, works out from the syndrome what probably went wrong. The **distance** d is the size of the code: the smallest number of errors that can do harm unseen.

The 2012 paper that set out the surface code for engineers reads like a requirements list:

| Demand | Figure in the 2012 paper | What it means for the designer |
| --- | --- | --- |
| Wiring | [Gates between nearest neighbours only](https://arxiv.org/abs/1208.0928) | A flat grid, four couplers for each inner qubit |
| Error rate | A threshold of [0.57% for each step](https://arxiv.org/abs/1208.0928), with [99.9% fidelity or better](https://arxiv.org/abs/1208.0928) as a sensible target | Just meeting the threshold is useless, because [the qubit count climbs steeply near it](https://arxiv.org/abs/1208.0928) |
| Cycle time | [About 200 ns](https://arxiv.org/abs/1208.0928) as a target | Little time is left for reading and resetting |
| Decoder | [Ordinary logic much faster than the qubits](https://arxiv.org/abs/1208.0928) | A real-time computing problem beside the refrigerator |

The **threshold** is the physical error rate below which a larger code gives a better logical qubit. It depends on the code, the circuit and the assumed mix of errors, so thresholds from different papers should not be ranked against each other.

Errors do not all count equally. In the 2012 paper, two-qubit gates alone could fail [1.25% of the time](https://arxiv.org/abs/1208.0928) before the code broke down, and the other classes of error could be more frequent. [Section 2](02-designing-the-circuit.md) shows a modern budget split the same way.

A qubit that has [leaked](02-designing-the-circuit.md) out of its two levels can cause linked errors later, so the hardware must remove leakage routinely. Google's distance-7 chip spends [four extra qubits](https://arxiv.org/abs/2408.13687) on it.

## The surface code on a chip

On the chequerboard, data qubits sit on corners of squares, with a check qubit in each, joined to two or four neighbours. Half the checks find [bit flips](https://arxiv.org/abs/1208.0928), which swap 0 and 1, the others [phase flips](https://arxiv.org/abs/1208.0928). A distance-d patch needs d² data qubits and d² − 1 check qubits. Nothing crosses: one plane of couplers is enough.

![Nine white data qubits stand in three rows of three. Four square tiles lie between them like a chequerboard, and four half tiles lie at the edges. Each tile holds one check qubit, joined by short lines to the data qubits at its corners. No lines cross.](../visuals/07-lesson-patch.svg)

*A patch of distance 3. Blue tiles watch for phase flips and yellow tiles for bit flips. Not to scale. Source: [the 2012 paper](https://arxiv.org/abs/1208.0928).*

By changing the pattern of checks from one round to the next, Google ran the code on [a hexagonal grid with three couplers for each qubit instead of four](https://arxiv.org/abs/2412.14360), and reports the same benefit from growth: [a factor of 2.15](https://arxiv.org/abs/2412.14360) from distance 3 to 5.

### Worked example: what distance costs

This is our own calculation. The inputs are three figures that Google reports for its own chip: [0.143% logical error per cycle at distance 7, a gain of 2.14 for each step of two in distance](https://arxiv.org/abs/2408.13687), and [a 1.1 µs cycle](https://arxiv.org/abs/2408.13687).

**Step 1: the distance.** The aim is one error in a million cycles. That is 0.00143 / 0.000001 = 1,430 times better. Each step gives 2.14, so ln 1,430 / ln 2.14 = 9.5, rounded up to 10 steps. The distance is 7 + 2 × 10 = 27.

**Step 2: the parts.**

| Quantity | Formula | d = 7 | d = 27 |
| --- | --- | --- | --- |
| Data and check qubits | 2d² − 1 | 97 | 1,457 |
| Couplers | 4d(d − 1) | 168 | 2,808 |
| Check results in each cycle | d² − 1 | 48 | 728 |
| Raw data to the decoder, one bit for each check | (d² − 1) / 1.1 µs | 44 Mbit/s | 662 Mbit/s |
| Signal lines | See below | 379 | 5,965 |

Google's own estimate for that error rate is also [distance 27 and 1,457 qubits](https://arxiv.org/abs/2408.13687).

For the lines we borrow the scheme of Google's 2019 chip: [one microwave line and one flux line for each qubit, one flux line for each coupler](https://arxiv.org/abs/1910.11333), and [one readout line for six qubits](https://arxiv.org/abs/1910.11333). For d = 27 that is 1,457 × 2 + 2,808 + 243 = 5,965, or about four for each qubit.

**Step 3: compare with the refrigerator.** [Section 6](06-package-cryostat-control-and-calibration.md) finds that about 500 steel coaxial cables would use up the heat allowance of the cold plate by conduction alone. One such logical qubit would need roughly twelve times that, if every line were such a cable. That heat figure is itself uncertain by half or more. A hundred of them would need 145,700 qubits and send 66 Gbit/s of raw checks to the decoder.

**Step 4: change the physics instead.** Suppose the same starting error, but a larger gain for each step.

| Gain for each step | Steps | Distance | Qubits |
| --- | --- | --- | --- |
| 2.14 | 10 | 27 | 1,457 |
| 4 | 6 | 19 | 721 |
| 12 | 3 | 13 | 337 |

In this sum, a gain of 12 instead of 2.14 cuts the qubit count to less than a quarter.

The example covers storage only, assumes the gain stays constant up to distance 27, and leaves out spare qubits, leakage qubits and any sharing of lines.

## Fewer qubits, longer couplers

A 2009 proof says that if checks reach only nearby qubits on a plane, then the number of logical qubits k, the distance d and the qubit count n obey [kd² = O(n)](https://arxiv.org/abs/0909.5200): k times d² can grow no faster than n. The surface code [already reaches that scaling](https://arxiv.org/abs/0909.5200). To do much better, some couplers must be long.

One way out is IBM's **gross code**, one of the **bivariate bicycle** codes. These belong to the qLDPC family: quantum versions of the low-density parity-check codes used in communications, in which each check still touches only a few qubits.

| For 12 logical qubits at distance 12 or similar | Surface code | Gross code |
| --- | --- | --- |
| Physical qubits, by [IBM's estimate](https://arxiv.org/abs/2308.07915) | [Nearly 3,000](https://arxiv.org/abs/2308.07915) | [288](https://arxiv.org/abs/2308.07915) |
| Couplers for each inner qubit | 4 | [6](https://arxiv.org/abs/2308.07915), of which two are long |
| Planes of couplers without crossings | 1 | [2 in theory](https://arxiv.org/abs/2308.07915) |
| Check results in each cycle, our own calculation | 12 patches at d = 11: 1,440 | 144 |

![Two pictures of one check qubit. On the left, the surface code: four short couplers lead to near neighbours. On the right, the gross code: four short couplers lead to near neighbours, and two long pink ones lead to data qubits farther away.](../visuals/07-lesson-reach.svg)

*Directions and lengths are only an illustration, not to scale. Sources: [surface code](https://arxiv.org/abs/1208.0928), [gross code](https://arxiv.org/abs/2308.07915).*

The wiring can be split into two planar layers, but that says nothing about length. Researchers at MIT wrote a place-and-route program for such chips and tried it on the gross code. It used [five tiers: the qubit tier and four more for routing](https://arxiv.org/abs/2507.23011). On the routing tiers, an average coupler passed through [about three through-silicon vias, and about five bump bonds in the worst tier](https://arxiv.org/abs/2507.23011). A code whose checks reach less far fitted in [two fewer tiers](https://arxiv.org/abs/2507.23011), but it uses more qubits to hold fewer logical ones, at a smaller distance. In 2025 the authors knew of [no published two-qubit coupler that runs through such a via](https://arxiv.org/abs/2507.23011).

IBM is now altering its code and its chips together. In November 2026 it said that:

- a revised code needs [five connections for each qubit instead of six](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling), with fewer logical errors;
- with that code and new couplers, the junctions on a chip fall [from about 5,000 to 2,000](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling);
- the layers for long couplers have gone [from two to three, with four or more planned](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling), and the couplers now reach [20 mm](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling).

The junction count is a yield argument. If 99.95% of junctions are good, IBM expects [one chip in twelve to be perfect with 5,000 junctions, and one in three with 2,000](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling). Our own calculation agrees: 0.9995⁵⁰⁰⁰ is 8% and 0.9995²⁰⁰⁰ is 37%.

A group at Zhejiang and Tsinghua universities built a chip with 32 qubits and [84 couplers from 1 to 6.5 mm long](https://arxiv.org/abs/2505.09684), which cross on [air bridges, up to 15 in one coupler](https://arxiv.org/abs/2505.09684). It ran a small code of this kind, but physical errors were [still above the threshold](https://arxiv.org/abs/2505.09684), and the logical qubits were worse than the physical ones.

## Moving work into the qubit

A second route makes the qubit's errors lopsided, so that the code has less to do. [Section 2](02-designing-the-circuit.md) introduces both kinds of qubit.

**Cat qubits** flip between 0 and 1 far less often than they lose phase. If only phase errors need correcting, a simple line of qubits, a **repetition code**, can replace the square patch. The qubit count then grows with d and not with d². Amazon built one with [five cat qubits and four transmons as checks](https://arxiv.org/abs/2409.13025). At the best settings, it reports [1.65% logical error per cycle at distance 5, against 1.75% on average at distance 3](https://arxiv.org/abs/2409.13025).

The design risk moves with the work. In such a line, [one bit flip in any cat qubit is a logical error](https://arxiv.org/abs/2409.13025). The bias must therefore survive every gate and every check, on every qubit. Amazon projects an error [below one in 100,000 per cycle from only 11 cat qubits](https://arxiv.org/abs/2409.13025), given better parts, and itself calls such examples [idealised](https://arxiv.org/abs/2409.13025).

**Erasure qubits** fail loudly: the hardware flags where an error happened. A decoder that knows the place needs less evidence. For ytterbium atoms, a 2022 study estimated that [98% of errors could be turned into erasures](https://arxiv.org/abs/2201.03540), and its simulated threshold rose [from 0.937% to 4.15%](https://arxiv.org/abs/2201.03540). A later experiment with such atoms used the flags to [correct errors in a code too small to correct any without them](https://arxiv.org/abs/2506.13724).

The price is hardware that looks for the flag. Amazon's superconducting version uses [three transmons for each qubit](https://arxiv.org/abs/2307.08737). We found no superconducting erasure qubits run as a repeated surface or repetition code, though this was a limited search.

## Movement instead of wires

Trapped ions and neutral atoms can be carried to one another, as [section 5](05-ions-atoms-light-and-majoranas.md) describes. For a code this has two effects.

**Any check pattern can be wired.** Quantinuum runs a **colour code** on its Helios machine. This relative of the surface code allows [a whole class of logical gates to be done qubit by qubit](https://arxiv.org/abs/2610.24077)†, which the company credits partly to the fact that any ion can meet any other. It reports [13, 37 and 73 qubits for distances 3, 5 and 7](https://arxiv.org/abs/2610.24077)†, and a gain of [about 12 for each step](https://arxiv.org/abs/2610.24077)†.

**A logical gate can be one motion.** In a 2023 experiment by Harvard and its partners, two blocks of atoms were picked up, interleaved, and joined by one laser pulse, giving a logical gate [in a single parallel step](https://arxiv.org/abs/2312.03982). Moving a whole block took [two voltage waveforms, one for each axis](https://arxiv.org/abs/2312.03982), and not a pair of lines for each qubit.

The costs are time and added errors. Quantinuum estimated its error budget with a software model of its machine: 43% comes from two-qubit gates and [36% from qubits losing their state, chiefly while being moved](https://arxiv.org/abs/2610.24077)†. Atoms are also lost. Atom Computing reports [up to 90 cycles](https://arxiv.org/abs/2606.04079)† in a code whose atoms were replaced and reloaded while it ran. Two full cycles of its larger code took [about 400 ms](https://arxiv.org/abs/2606.04079)†. So one cycle is some 180,000 times Google's 1.1 µs, by our own calculation. One cycle of Quantinuum's code takes [about a fifth of a second](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md), as analyst Marin Ivezic reads its chart. A slow cycle relaxes the decoder and lengthens the program.

## What a decoder must deliver

The decoder has two separate specifications.

**Throughput.** It must process checks at least as fast as they arrive. If it falls behind, [the backlog can make the computation exponentially slower](https://arxiv.org/abs/2408.13687). For a superconducting chip that means about one microsecond for each cycle, whatever the distance, while the data grows [with the square of the distance](https://arxiv.org/abs/2408.13687).

![Two pairs of rows along a line of time. In the first pair, five check results are each followed by a decoding job a little shorter than a cycle, so the decoder keeps up. In the second pair each job is longer than a cycle, and after five cycles the decoder is still working on the third.](../visuals/07-lesson-backlog.svg)

*Above, a decoder that keeps up; below, one that falls behind. The lengths are only an illustration, not to scale. Source: [Google](https://arxiv.org/abs/2408.13687).*

**Latency.** For storage and many gates, a late answer does no harm: software can [note the error and flip the sign of a later measurement](https://arxiv.org/abs/1208.0928). Some gates need the answer before the next pulse can be chosen. Google compares the inverse of this reaction time to [the clock speed of a quantum computer](https://arxiv.org/abs/2408.13687).

| Decoder | Where it runs | Speed | Tested on qubits? |
| --- | --- | --- | --- |
| Google, distance 5, its claim | [A workstation on fast Ethernet](https://arxiv.org/abs/2408.13687) | Kept up with 1.1 µs cycles; [63 µs average latency](https://arxiv.org/abs/2408.13687) | Yes, but [with no feedback into the circuit](https://arxiv.org/abs/2408.13687) |
| Riverlane and Rigetti, 8 qubits, their claim | [An FPGA in the control system](https://arxiv.org/abs/2410.05202)† | [9.6 µs to respond to nine rounds](https://arxiv.org/abs/2410.05202)† | Yes, with feedback, in a small test and not a full logical qubit |
| Group in Shenzhen, distance 3, May 2026 | [An FPGA in the control system](https://arxiv.org/abs/2605.04892)† | [550 ns for the whole loop, 124 ns of it decoding](https://arxiv.org/abs/2605.04892)† | Yes, with correction inside a 1.25 µs cycle |
| IBM, gross code, October 2025, its claim | [One very large FPGA](https://arxiv.org/abs/2510.21600)† | [Under 1 µs per cycle on average](https://arxiv.org/abs/2510.21600)†, if physical errors stay below 0.3% | No, [synthetic data](https://arxiv.org/abs/2510.21600)† |
| Google, AlphaQubit 2, March 2026, its claim | [Commercial accelerator chips](https://arxiv.org/abs/2512.07737)† | [Under 1 µs per cycle, up to distance 11](https://arxiv.org/abs/2512.07737)† | On [recorded data from Google's chip](https://arxiv.org/abs/2512.07737)†; we found no live loop in the paper |

Of the Shenzhen group's 550 ns, 426 ns went on capturing the signal, moving data and other electronics, by our own subtraction. A 2025 plan for breaking RSA encryption assumes a reaction in [10 µs](https://arxiv.org/abs/2505.15917)†, with decoding only part of it.

Accuracy competes with speed. On the same data, Google's slower neural decoder reached 0.269% error per cycle at distance 5, where its real-time one [reached 0.35%](https://arxiv.org/abs/2408.13687), but it needed [24 µs for each cycle](https://arxiv.org/abs/2408.13687).

Where should it run? Opinions differ. IBM's engineers argue that graphics chips lose too much time [in data transfer and start-up](https://arxiv.org/abs/2510.21600)†, and the company is designing [a custom 2 nm chip](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling). With slower qubits the question eases: Quantinuum suggests that [a few hundred microseconds for each round](https://arxiv.org/abs/2610.24077)† is a route to real time, though all decoding in its paper was [done afterwards](https://arxiv.org/abs/2610.24077)†.

## Logical gates change the floor plan

On a fixed grid, the usual two-qubit logical operation is **lattice surgery**: switch on checks in the gap between two patches so that they merge, then switch them off. Repeating the checks to trust them takes [about d cycles](https://arxiv.org/abs/1808.02892). So the gate costs area and time, and the gap must contain working qubits.

![Three pictures from left to right. Two blue patches stand side by side with a grey gap between them. Then the gap turns pink and the patches are merged. Then the gap is grey again and the patches are separate.](../visuals/07-lesson-surgery.svg)

*Grey: the checks in the gap are off. Pink: they are on. Sizes are only an illustration, not to scale. Source: [a 2019 scheme for layouts](https://arxiv.org/abs/1808.02892).*

An experiment by USTC and Tsinghua, posted in July 2026 and [published in *Science* in December](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md), shows the scale. A CNOT gate flips one qubit if another is 1. Theirs, between two distance-3 logical qubits, needed [a region of up to 7 × 7 data qubits, over six cycles](https://arxiv.org/abs/2607.01473). By our own calculation, a filled 7 × 7 block holds 49 + 48 = 97 qubits. Storing the two logical qubits alone would take 2 × 17 = 34.

The floor plan also trades area against time. In a scheme published in 2019, a compact layout stores n logical qubits in [1.5n + 3 patches](https://arxiv.org/abs/1808.02892), and a faster one needs [2n + √(8n) + 1](https://arxiv.org/abs/1808.02892). For n = 100 that is 153 patches against 230, by our own calculation.

Then there is the gate that these codes lack. A useful program needs at least one kind of gate outside the easy **Clifford** set. The common answer is a **magic state**, prepared separately and used up by the gate. To use one, the compact layout may need [up to nine time steps](https://arxiv.org/abs/1808.02892), each of roughly d cycles, where the fast one needs one. The state has to be made in its own area, the factory. In the RSA plan, 897,864 physical qubits divide as follows. The shares are our own calculation:

| Region | Physical qubits | Share |
| --- | --- | --- |
| [Dense storage for idle qubits](https://arxiv.org/abs/2505.15917)† | 550,400 | 61% |
| [Ordinary storage for active qubits](https://arxiv.org/abs/2505.15917)† | 177,112 | 20% |
| [Computing area, with six factories](https://arxiv.org/abs/2505.15917)† | 170,352 | 19% |

So the plan is mostly memory. It is a calculation, not a machine.

For the gross code, logic needs added hardware. IBM's 2025 design puts [90 qubits of logic and a 22-qubit adapter](https://arxiv.org/abs/2506.03094)† beside each 288-qubit memory. That makes 400 for a module, by our own addition, and [11 of its 12 logical qubits hold data](https://arxiv.org/abs/2506.03094)†. The authors single out operations [between modules](https://arxiv.org/abs/2506.03094)† as a main limit on what the machine could do.

Atoms change the sum again. If the decoder looks at both blocks together, theory from Harvard and QuEra says that the rounds of checks between one-motion gates can fall [from about d to a constant number](https://arxiv.org/abs/2403.03272). Movement thus saves cycles as well as wires, for Clifford circuits at least.

## What has been shown

As of December 2026. "Reviewed" means that a journal published it. "Repeated" means that an independent group showed the same effect, not the same number. "Not found" describes our search only. Journal names came mostly from web searches, not from the journals' own pages.

| Result | By | Reviewed? | Repeated? |
| --- | --- | --- | --- |
| Stored superconducting logical qubit gains [2.14 for each step, up to distance 7](https://arxiv.org/abs/2408.13687) | Google, its claim | Yes, *Nature*, 2025 | Yes, in effect: USTC, *Physical Review Letters*, 2025, [as a later USTC paper lists it](https://arxiv.org/abs/2607.01473), with [a smaller factor](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md). In part, a US laboratory [on an IBM chip](https://arxiv.org/abs/2610.23840)†: it lengthened only one side of the patch, and the gain faded in long runs |
| Atoms: distance 5 is [2.14 times better than distance 3](https://arxiv.org/abs/2506.20661), over four rounds | Harvard and partners | Yes, *Nature*, 2026 | Partly: Atom Computing saw [1.30 at four cycles](https://arxiv.org/abs/2606.04079)† in another code, and [urges care in extrapolating it](https://arxiv.org/abs/2606.04079)† |
| Ions: colour code gains [about 12 for each step](https://arxiv.org/abs/2610.24077)†, though distance 7 rests on 3 failures | Quantinuum, its claim | Not found | Not found |
| Ions: two-qubit logical gates gain [about 9 from distance 3 to 5](https://arxiv.org/abs/2610.24077)† | Quantinuum, its claim | Not found | In effect, earlier: Harvard and partners, next row |
| Atoms: the error of a logical pair joined by one gate [falls from distance 3 to 7](https://arxiv.org/abs/2312.03982), if both blocks are decoded together. Preparation was [not fault-tolerant beyond distance 3](https://arxiv.org/abs/2312.03982), and readout followed directly | Harvard and partners | Yes, *Nature*, 2024 | In effect: Quantinuum, row above |
| Colour code in superconductors gains [1.56 from distance 3 to 5](https://arxiv.org/abs/2412.14256) | Google, its claim | Yes, *Nature*, 2025 | Not found in superconductors |
| Cat qubits in a line of five: at best [1.65% error per cycle, against 1.75% on average for three](https://arxiv.org/abs/2409.13025) | Amazon, its claim | Yes, *Nature*, 2025 | Not found |
| Small bicycle code: [8.91%](https://arxiv.org/abs/2505.09684), later [5.83%](https://arxiv.org/abs/2612.22522)†, error per logical qubit per cycle, with leaked runs discarded | Zhejiang and Tsinghua | First yes, *Nature Physics*, 2026; second not found | Same group twice, on two chips |
| Full set of Clifford gates by lattice surgery, no runs discarded; [CNOT fidelity 0.643](https://arxiv.org/abs/2607.01473) | USTC and Tsinghua | Yes, *Science*, 2026 | Lattice surgery yes: [Zhejiang](https://arxiv.org/abs/2606.06598)†, [ETH Zurich](https://arxiv.org/abs/2611.23165)†, [Sydney with IBM](https://arxiv.org/abs/2610.11658)†. All three discarded runs for at least some results |
| Logical gates on a bicycle code, adding [1.17% error for each transversal gate](https://arxiv.org/abs/2612.22522)† (done qubit by qubit) | Zhejiang and Tsinghua | Not found | Not found |
| Magic state improved [40-fold, keeping 8% of attempts](https://arxiv.org/abs/2512.13908) | Google, its claim | Yes, *Science*, 2026 | Not found |

Storage is ahead of logic, most clearly in superconductors. There the USTC group names [a logical gate that improves as the code grows](https://arxiv.org/abs/2607.01473) as the next milestone, and calculates that its own physical errors would have to fall by about half.

By our own reasoning, if each cycle loses a fixed share of runs, the share kept shrinks as a program grows. Any logical fidelity should be read together with the fraction of runs behind it.

## Open problems and dated plans

These questions looked open to us in December 2026:

- **Rare bursts.** Google saw a floor near one error in ten billion cycles, set by [linked bursts about once an hour](https://arxiv.org/abs/2408.13687). It appeared in a simpler repetition code. More distance alone does not remove it.
- **Broken parts.** A large chip will have bad qubits. On a 156-qubit IBM chip, routing the checks around the worst parts, a better noise model and discarding runs that had probably leaked cut logical errors by [up to 35%](https://arxiv.org/abs/2610.11658)†.
- **Couplers through many layers,** at the error rates the codes need. IBM's test chip Loon had median gate errors [near 0.3%, against an aim in the low 0.01% range](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling).
- **Links between modules.** IBM reports [1% error on average and 0.7% at best, and says it needs over 100 links for each module at 0.1%](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling).
- **Decoding during logic.** Google names faster decoding at larger distances as [a problem still to be solved](https://arxiv.org/abs/2408.13687).

IBM's plan has the most detailed dates we found. They are plans, not evidence:

| Year | IBM's stated step |
| --- | --- |
| 2026 | [Kookaburra: one module with memory and logic](https://www.ibm.com/roadmaps/quantum/2026/), and a prototype decoder |
| 2027 | [Cockatoo: two modules entangled](https://www.ibm.com/roadmaps/quantum/2028/) |
| 2028 | [Several modules, with magic states](https://www.ibm.com/roadmaps/quantum/2028/) |
| 2029 | [Starling: 200 logical qubits, 100 million operations](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling) |

The 2026 page, last updated in March, still marked its goals [as in progress](https://www.ibm.com/roadmaps/quantum/2026/) when we read it. IBM's November update on Starling [does not mention Kookaburra](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling). It says that the modular processors [have been redesigned](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling), and that Starling's main architecture has not changed. We found no published Kookaburra result as of 26 December 2026.

When the plan was announced in June 2025, Mark Horvath of the analyst firm Gartner told IEEE Spectrum that linking modules would probably work in the end, but [much later than people expect](https://spectrum.ieee.org/ibm-quantum-error-correction-starling).

Looked up 26 December 2026.
