# From idea to chip

**In short:** Quantum computing began around 1980 as a question about physics, not as a machine.
In the 1990s it gained a reason to be built (factoring), a way to survive errors (correction codes)
and physical proposals. In 2000 a short list of requirements told hardware builders what to aim for.
The superconducting kind of device came from tunnelling
experiments of the 1980s and became a practical circuit in 2007, when the transmon traded a little of one
property for a great deal of another. Since 2019, processors have been designed as whole products,
and most claims that they beat ordinary computers have been challenged.

What a qubit is, and which performance claims stand today,
is covered in [the quantum section of the first topic](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md).
How each kind works comes in [section 2](02-designing-the-circuit.md),
[section 4](04-materials-process-and-yield.md) and
[section 5](05-ions-atoms-light-and-majoranas.md).

## The first proposals, 1980 to 1985

Four names stand at the start.

| Who | When | What was claimed |
| --- | --- | --- |
| Yuri Manin | 1980 | For an ordinary computer, the work of simulating many quantum particles [grows exponentially](https://arxiv.org/abs/2106.10522) |
| Paul Benioff | 1980 | A computation can itself be [treated as a quantum process](https://arxiv.org/abs/2106.10522). He asked whether such a computer [need lose any energy](https://arxiv.org/abs/2106.10522), not whether it would be faster |
| Richard Feynman | May 1981 | Imitating quantum systems is [a job for a computer that is itself quantum](https://arxiv.org/abs/2106.10522). It would be ["a machine of a different kind"](https://arxiv.org/abs/2106.10522), not a Turing machine, the standard model of an ordinary computer |
| David Deutsch | 1985 | He [defined the quantum computer formally](https://arxiv.org/abs/2106.10522) and asked whether it could win on [problems from outside quantum physics](https://arxiv.org/abs/2106.10522) |

Who was first depends on the question. Peter Shor, writing in 1996, cautiously named Benioff as
[the earliest to bring the two fields together](https://arxiv.org/abs/quant-ph/9508027), and Feynman as
[the earliest to suspect extra computing power](https://arxiv.org/abs/quant-ph/9508027).

Feynman's argument is one of scaling. If the space or the time to be simulated doubles, he wanted the simulator to need
[no more than double the parts](https://arxiv.org/abs/2106.10522). An
ordinary computer cannot offer that, because a quantum system has
[more variables than it can handle](https://arxiv.org/abs/2106.10522). Our comparison: it is like replacing a
circuit simulation that no longer fits in memory with a breadboard that obeys the same equations. The
comparison breaks down at the read-out, because a quantum breadboard cannot be probed without disturbing it.

## The 1990s: a reason, a repair kit and a machine to try

**A reason.** In 1994 Peter Shor [presented quantum methods](https://arxiv.org/abs/quant-ph/9508027)
for factoring and for a related problem, discrete logarithms. The work follows
[a polynomial in the length of the number](https://arxiv.org/abs/quant-ph/9508027), so longer numbers
cost more steps, but not explosively more. Factoring matters because
[the RSA cipher](https://arxiv.org/abs/quant-ph/9508027) depends on its being hard. By physicist John Preskill's account, interest
then [rose steeply](https://arxiv.org/abs/2106.10522). No one, Shor wrote, could yet say
[how the hardware should be built](https://arxiv.org/abs/quant-ph/9508027), and
[something basic might stop a small machine from growing](https://arxiv.org/abs/quant-ph/9508027).

**A repair kit.** Two obstacles looked worst. One was decoherence, the loss of a quantum state
[to its surroundings](https://arxiv.org/abs/quant-ph/9508027). The other was
[inaccurate gates](https://arxiv.org/abs/quant-ph/9508027). As Shor put it, quantum computers are
["fundamentally analog-type devices"](https://arxiv.org/abs/quant-ph/9605011): a gate turns a state by an angle, and the angle is
never exact. The answer was largely his too:
[codes that correct errors](https://arxiv.org/abs/2106.10522), and ways to run gates
[while the data stays encoded](https://arxiv.org/abs/quant-ph/9605011). By Preskill's account, 1996 ended with the main doubt
answered on paper: a large machine could work if errors were
[rare enough and seldom struck many qubits together](https://arxiv.org/abs/2106.10522).

For an engineer this is the turning point. Our reading: before it, tolerance had to improve with every
extra gate. After it, a gate had to beat one fixed error figure, a threshold, and size could be bought
with more qubits. [Section 7](07-error-correction-as-a-design-problem.md) shows the price.

**A machine to try.** In [1995](https://arxiv.org/abs/1009.2267) Ignacio Cirac and Peter Zoller offered a candidate:
[trapped ions, one for each qubit](https://arxiv.org/abs/1904.04178). It needed an
entangling gate, the operation that links two qubits. A gate of this kind was
[shown the same year inside one ion](https://arxiv.org/abs/1904.04178), whose internal state it linked with its motion.
A gate [between two ions](https://arxiv.org/abs/1904.04178) followed in 1998.

## The five requirements of 2000

In April 2000 David DiVincenzo of IBM set out [a list that had grown out of years of talk with colleagues](https://arxiv.org/abs/quant-ph/0002077).
Five requirements concern computing. [Two more](https://arxiv.org/abs/quant-ph/0002077), about moving
qubits from place to place, concern communication. The comparisons in the last column are ours.

| Requirement | What it asks of hardware | Nearest thing on a board |
| --- | --- | --- |
| [Well-understood qubits, in growing numbers](https://arxiv.org/abs/quant-ph/0002077) | [Each qubit's properties pinned down](https://arxiv.org/abs/quant-ph/0002077), and [little chance of straying into levels above 0 and 1](https://arxiv.org/abs/quant-ph/0002077) | A part with a full data sheet and tolerances |
| [A clean starting state](https://arxiv.org/abs/quant-ph/0002077) | Error correction also needs [newly reset qubits all the time](https://arxiv.org/abs/quant-ph/0002077) | Power-on reset, but needed all through the run |
| [States that last](https://arxiv.org/abs/quant-ph/0002077) | One gate must take only a small fraction of the decoherence time | Hold time of a sample-and-hold against the sampling period |
| [A universal set of gates](https://arxiv.org/abs/quant-ph/0002077) | Random errors of about [one in 10,000 to one in 100,000](https://arxiv.org/abs/quant-ph/0002077) per gate, by the estimates of the time | A small cell library that can build any function |
| [Measuring one chosen qubit](https://arxiv.org/abs/quant-ph/0002077) | [An efficiency of 1%](https://arxiv.org/abs/quant-ph/0002077) would do, given hundreds of repeats or copies, and provided that measuring does not disturb the rest of the machine | One test point per net, without loading its neighbours |

![An imagined quantum machine. Inside a frame marked quiet enclosure, a box marked reset to a clean start has an arrow down to a chip with linked qubits. On the left, a box marked gates drives the chip, and one pink qubit is read by a box marked measurement. A dashed line leads to another machine.](../visuals/01-lesson-requirements-machine.svg)

*An imagined machine with the requirements drawn as parts. The dashed box stands for the two requirements on communication. The number of qubits is only an illustration, and nothing is to scale. Source: [DiVincenzo, 2000](https://arxiv.org/abs/quant-ph/0002077).*

With the codes known in 2000, a qubit had
to hold its state for [10,000 to 100,000 times the length of one gate](https://arxiv.org/abs/quant-ph/0002077). Correction also needs
[many operations at the same moment](https://arxiv.org/abs/quant-ph/0002077), so,
as we read it, a machine that can drive only one gate at a time falls short.

The figures have since relaxed. In 2014 a superconducting group could cite the surface code, a grid of qubits in which some check the others,
with a threshold of [about one error in a hundred steps](https://arxiv.org/abs/1402.4848). [Section 7](07-error-correction-as-a-design-problem.md)
uses [0.57%](https://arxiv.org/abs/1208.0928), from a 2012 paper. A threshold depends on the errors assumed, so the two should not be ranked.

A 2010 review found that
[its wording suits many newer ideas badly](https://arxiv.org/abs/1009.2267), and distrusted the word "scalable", because
[what it takes to control a qubit](https://arxiv.org/abs/1009.2267), from chip area to refrigerators, varies so much. It also saw
[a tension between the basic needs](https://arxiv.org/abs/1009.2267). Our comparison: a qubit has to be isolated from its surroundings like a
precision reference, and driven and probed like a bus.

In 2019 researchers at MIT Lincoln Laboratory judged that trapped ions had
[in essence passed every test by 2004](https://arxiv.org/abs/1904.04178). Fifteen years later,
[20 ions](https://arxiv.org/abs/1904.04178) was still the most that anyone had under full control.

## From tunnelling experiments to the transmon

**The 1980s: can a circuit be quantum?** A Josephson junction is
[two superconductors with an insulator about 1 nm thick between them](https://arxiv.org/abs/cond-mat/0411174)†.
In the middle of the 1980s physicists asked whether [a whole circuit, not only a single particle](https://arxiv.org/abs/2005.12667),
could tunnel through a barrier or have separate energy levels, as an atom does. In 1985 experiments on junctions
showed [first the tunnelling, then the levels](https://arxiv.org/abs/2005.12667). The variable that
tunnelled was not a particle but [the junction's phase](https://arxiv.org/abs/2005.12667), a quantity of the
whole circuit. Others had reported signs of it earlier. A member of a Leiden group believes that its results of 1979
[came before all others, but grants that they left room for doubt](https://arxiv.org/abs/2606.02770)†. The 1985 work, by John Clarke, Michel
Devoret and John Martinis, [won the Nobel prize in physics in 2025](https://arxiv.org/abs/2606.02770)†.

A review of 2004, two of whose authors had taken
part in the 1985 work, knew of no electronic element but the junction that
[is non-linear and yet wastes no energy, however cold it gets](https://arxiv.org/abs/cond-mat/0411174)†. A plain resonator has
[evenly spaced levels](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md).
A pulse that drives one step would then [drive the others too](https://arxiv.org/abs/1904.06560). The junction prevents this by
[spoiling the even spacing](https://arxiv.org/abs/1904.06560).

**1999: a controlled oscillation.** At NEC in Japan, Yasunobu Nakamura and colleagues used
[a strip of aluminium of 700 by 50 by 15 nm](https://arxiv.org/abs/cond-mat/9904003), a "Cooper-pair
box", whose state is the number of electron pairs on it. A short voltage pulse made its state
[swing back and forth](https://arxiv.org/abs/cond-mat/9904003), and the swing was seen
[for about 2 ns](https://arxiv.org/abs/cond-mat/9904003). Slow drift of stray charge
[blurred the signal](https://arxiv.org/abs/cond-mat/9904003), so the authors found it hard to tell how fast the swing died away.

**2002 to 2004: symmetry and a resonator.**

- *Bias at the flat point.* Qubit frequency plotted against charge has a place with no slope, the
  "sweet spot". There, small charge noise has [no first-order effect](https://arxiv.org/abs/cond-mat/0411174)†.
  A French group built such a circuit, [the "quantronium"](https://arxiv.org/abs/cond-mat/0205343), which
  [kept its control input apart from its read-out](https://arxiv.org/abs/cond-mat/0205343).
  At that point coherence could last [microseconds in place of nanoseconds](https://arxiv.org/abs/cond-mat/0703002),
  but the bias had to be set again [whenever a large jump in charge moved it away](https://arxiv.org/abs/cond-mat/0703002).
- *Put the qubit in a resonator.* In 2004 a Yale group proposed coupling it to
  [a transmission-line resonator](https://arxiv.org/abs/cond-mat/0402216) on
  [one chip](https://arxiv.org/abs/cond-mat/0402216). Experiments
  [reached the strong coupling they wanted](https://arxiv.org/abs/2005.12667) that year.

**2007: the transmon.** The box has two energies. EJ, the Josephson energy, says [how readily pairs cross the junction](https://arxiv.org/abs/2005.12667). EC, the
charging energy, is set by capacitance: [more capacitance, less EC](https://arxiv.org/abs/cond-mat/0703002). The transmon adds
[a shunt capacitor](https://arxiv.org/abs/cond-mat/0703002), large for a qubit (tens of femtofarads in [section 2](02-designing-the-circuit.md)), and so
[raises the ratio EJ/EC](https://arxiv.org/abs/cond-mat/0703002) to
[tens or hundreds](https://arxiv.org/abs/cond-mat/0703002).

![Two simplified circuits. On the left, the Cooper-pair box: a junction, drawn as a pink square with a cross, joined to a small capacitor and a charge bias. On the right, the transmon: the same junction with a large yellow capacitor across it and no charge bias.](../visuals/01-lesson-box-to-transmon.svg)

*The box on the left, the transmon on the right. Simplified and not to scale. Source: [the transmon paper of 2007](https://arxiv.org/abs/cond-mat/0703002).*

Raise the ratio, and sensitivity to charge collapses
[exponentially](https://arxiv.org/abs/cond-mat/0703002). The uneven spacing of the levels, called anharmonicity,
[shrinks far more gently](https://arxiv.org/abs/cond-mat/0703002), as a power of the ratio. In figures:

| EJ/EC | Steepest slope of energy against charge, in units of EC per electron pair | Relative anharmonicity |
| --- | --- | --- |
| 20 | [0.073](https://arxiv.org/abs/cond-mat/0703002) | 7.9% |
| 50 | [0.00015](https://arxiv.org/abs/cond-mat/0703002) | 5.0% |
| 100 | [0.000000089](https://arxiv.org/abs/cond-mat/0703002) | 3.5% |

The last column is our own calculation from [the paper's approximation](https://arxiv.org/abs/cond-mat/0703002),
1/√(8 × EJ/EC): 1/√160 = 0.079, 1/√400 = 0.050 and 1/√800 = 0.035.
The formula is meant for large ratios and comes out too low. A full solution, also our own calculation, gives about 10 to 13% at 20,
6.1% at 50 and, for the design in [section 2](02-designing-the-circuit.md) at 60, 5.4% instead of 4.6%. By the table, going from 20 to 50 divides the charge
slope by 0.073/0.00015, about 490, and the anharmonicity by only 0.079/0.050, about 1.6.

The transmon needs [no electrode of its own to set its charge, and no tuning to a sweet spot](https://arxiv.org/abs/cond-mat/0703002).
Our comparison: it is like choosing a topology that rejects supply noise in place of trimming each board.
It breaks down because the anharmonicity that is given up limits speed: a pulse must be
[long enough to excite one step and not the next](https://arxiv.org/abs/cond-mat/0703002).

The 2004 review had already spotted the opening: as the ratio rises,
[non-linearity gives way last, which leaves room for a bargain](https://arxiv.org/abs/cond-mat/0411174)†.
In 2008 the Yale group [repeatedly passed a microsecond](https://arxiv.org/abs/0803.4490) of coherence. In the same paper a model
[foretold the lifetimes of seven transmons](https://arxiv.org/abs/0803.4490), which spread over a hundredfold range. Guess: this mattered as
much as the longer times, because a lifetime that can be predicted can be designed.
By 2020, says a review published in 2021, [no superconducting qubit was in wider use](https://arxiv.org/abs/2005.12667).

## Five other beginnings

**Ions.** From 1980 a radio-frequency trap
[could hold one ion](https://arxiv.org/abs/1904.04178), and the idea of computing with ions
[came from work on atomic clocks](https://arxiv.org/abs/1904.04178). Early traps were
[ordinary machined parts](https://arxiv.org/abs/1904.04178). The step towards a chip was to
[flatten the electrodes onto one surface](https://arxiv.org/abs/1904.04178), chiefly
[to allow two-dimensional arrays](https://arxiv.org/abs/1904.04178). In January 2006 the US standards institute NIST
said that it was the first to [hold atomic ions steadily in such a trap](https://arxiv.org/abs/quant-ph/0601173),
[about 40 µm over the gold](https://arxiv.org/abs/quant-ph/0601173).

**Neutral atoms.** Atoms without charge keep their state [for a very long time](https://arxiv.org/abs/quant-ph/0004038),
but it is [hard to make two of them interact](https://arxiv.org/abs/quant-ph/0004038) on command. In 2000
Dieter Jaksch and colleagues proposed exciting them briefly to
[Rydberg states](https://arxiv.org/abs/quant-ph/0004038), highly excited states
in which atoms act on each other as electric dipoles. In 2009
[two groups, in Wisconsin and in France, saw the effect](https://arxiv.org/abs/2608.05010)† between two atoms.
Around 2016 two teams, one of them the same French group, learned to
[sort single atoms into arrays with no gaps](https://arxiv.org/abs/2608.05010)†.

**Spins in semiconductors.** Two proposals came within months of each other. In 1997 Daniel Loss and DiVincenzo suggested
[single electrons in quantum dots](https://arxiv.org/abs/cond-mat/9701055), small pockets defined by electrodes, with
gates worked by [a voltage on the barrier between two dots](https://arxiv.org/abs/cond-mat/9701055). They admitted that the
dot systems they needed were [not yet built](https://arxiv.org/abs/cond-mat/9701055). A patent by Bruce Kane, with a priority date of
[17 September 1997](https://patents.google.com/patent/US6472681B1/en), put
[phosphorus atoms in silicon](https://patents.google.com/patent/US6472681B1/en), one per cell, under
[metal gates on silicon oxide](https://patents.google.com/patent/US6472681B1/en). The main attraction of Kane's proposal was
[its apparent fit with ordinary chipmaking](https://arxiv.org/abs/1009.2267). By about 2010 the kind of gate that such silicon proposals relied on
[was still unproven](https://arxiv.org/abs/1009.2267). Dots were first studied mostly in
[gallium arsenide and similar compounds](https://arxiv.org/abs/1411.5760). Silicon had to wait
[until 2012](https://arxiv.org/abs/1912.09807) for [its first](https://arxiv.org/abs/2011.13907) electron-spin qubit. In 2014 a Sydney group showed a two-qubit gate in
[purified silicon](https://arxiv.org/abs/1411.5760), using [the coupling that Loss and DiVincenzo had
proposed](https://arxiv.org/abs/1411.5760).

**Photons.** Light travels well, but two photons [hardly affect each other](https://arxiv.org/abs/quant-ph/0006088).
In June 2000 Emanuel Knill, Raymond Laflamme and Gerard Milburn showed a way round it. Given sources and detectors of single photons,
[ordinary passive optics](https://arxiv.org/abs/quant-ph/0006088) can compute, provided that the detectors' results
[are fed back to the optics](https://arxiv.org/abs/quant-ph/0006088). The price was
[so much extra hardware that most people doubted it at first](https://arxiv.org/abs/1009.2267). The first
circuits were [centimetre-sized parts fixed to a table](https://arxiv.org/abs/1009.2267). In 2024 the
company PsiQuantum reported parts made in
[a commercial foundry on 300 mm wafers](https://arxiv.org/abs/2404.17570), which is its own claim.

**Majorana devices.** In October 2000 Alexei Kitaev, at Microsoft Research, described a wire that could store a
qubit in two states at its ends and [by its nature resist decoherence](https://arxiv.org/abs/cond-mat/0010440).
He called his own model ["simple but rather unrealistic"](https://arxiv.org/abs/cond-mat/0010440), and
noted that it would protect [a memory, not automatically the gates](https://arxiv.org/abs/cond-mat/0010440).
In 2012 a Delft group saw [signals that supported the idea](https://arxiv.org/abs/1204.2792) in indium antimonide wires.

Our reading: each kind got some of the five requirements almost free from nature and had to
engineer the rest. [Ions](https://arxiv.org/abs/1904.04178) and [atoms](https://arxiv.org/abs/2608.05010)† come identical, while a superconducting qubit's frequency is
[set by its fabrication](https://arxiv.org/abs/1904.04178).

## When devices became designed processors

No source gives one date. This order is our reading.

1. **2009: a processor by function.** Yale showed a chip with [two transmons](https://arxiv.org/abs/0903.2030)
   that ran two small algorithms. Its authors defined a processor by what it does:
   it [runs whatever list of gates it is given](https://arxiv.org/abs/0903.2030) on qubits that start in a known state.
   There was time for [about ten gates](https://arxiv.org/abs/0903.2030). They noted that ion,
   optical and magnetic-resonance systems [had got there first](https://arxiv.org/abs/0903.2030).
2. **2014: a processor by structure.** A group in Santa Barbara gave its cross-shaped qubits
   [separate arms for coupling, control and read-out](https://arxiv.org/abs/1402.4848), put five in a row, and called the
   layout [modular](https://arxiv.org/abs/1402.4848). Its best two-qubit gate reached
   [99.4%](https://arxiv.org/abs/1402.4848) fidelity (accuracy), which the authors placed
   [at the threshold for the surface code](https://arxiv.org/abs/1402.4848).
3. **2016: a processor as a service.** In May IBM put a superconducting chip of [five qubits](https://arxiv.org/abs/1605.04220)
   [on the internet](https://spectrum.ieee.org/ibm-puts-a-quantum-processor-in-the-cloud).
   Bristol had opened [a two-qubit optical system in 2013](https://spectrum.ieee.org/ibm-puts-a-quantum-processor-in-the-cloud).
4. **2019: a processor from a specification.** Google designed Sycamore
   [for two named uses](https://arxiv.org/abs/1910.11333): a contest with ordinary computers, and small, noisy applications.
   A two-qubit gate error of [0.3% to 0.6%](https://arxiv.org/abs/1910.11333) would do for the contest;
   the aim for error correction was [0.1%](https://arxiv.org/abs/1910.11333).

Sycamore reads like a board project. By Google's description it has [142 transmons](https://arxiv.org/abs/1910.11333), but only
[54 serve as qubits](https://arxiv.org/abs/1910.11333), of which the contest used [53](https://arxiv.org/abs/1910.11333). The rest, 88 of them,
[tune the links between qubits](https://arxiv.org/abs/1910.11333). The price is
[more cabling and more channels to drive](https://arxiv.org/abs/1910.11333).
Two silicon dies are [joined by indium bumps](https://arxiv.org/abs/1910.11333), after
[14 lithography layers](https://arxiv.org/abs/1910.11333) in all, and wire-bonded to
[a three-layer circuit board](https://arxiv.org/abs/1910.11333).

There are [54 microwave lines, 54 fast flux lines and 88 coupler
lines](https://arxiv.org/abs/1910.11333). Flux lines [tune frequency](https://arxiv.org/abs/1910.11333) with a magnetic field. That makes 196 lines, or about 3.6 for each qubit, by our own calculation (196/54), before read-out.
[Section 6](06-package-cryostat-control-and-calibration.md) follows them out of the refrigerator.

![On the left, four yellow qubits at the corners of a square, with a pink coupler between each pair of neighbours. On the right, three bars for the lines to the chip: 54 microwave, 54 fast flux and 88 coupler lines.](../visuals/01-lesson-qubits-and-couplers.svg)

*The bars are to scale with each other and leave out read-out. The four qubits are only an illustration of a small part, not to scale. Source: [Google's description of its own chip](https://arxiv.org/abs/1910.11333).*

A design called the QCCD moves ions
[between several zones on one trap](https://arxiv.org/abs/2305.03828), so that each gate handles only a few.
Quantinuum's H2 of 2023 used [a microfabricated surface trap](https://arxiv.org/abs/2305.03828) and started with
[32 qubits](https://arxiv.org/abs/2305.03828). In November 2025 its Helios had
[98](https://arxiv.org/abs/2511.05465). These are the company's own figures.

## Milestones since 2019, and the challenges

The table is our selection.
[The first topic](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md)
has a longer list, up to December 2026.

| Milestone, as its makers put it | Challenge | Our reading |
| --- | --- | --- |
| **2019, Google, Sycamore.** Sampled random circuits in [about 200 seconds, against an estimated 10,000 years](https://arxiv.org/abs/2111.03011) | In October 2019 IBM estimated [two and a half days](https://arxiv.org/abs/1910.09534)† on the Summit supercomputer and its disks, but [did not run it](https://arxiv.org/abs/1910.09534)†. In 2021 to 2022 a Chinese team did the sampling in [about 15 hours on 512 graphics chips](https://arxiv.org/abs/2111.03011). In 2024 another was [seven times faster than Sycamore](https://arxiv.org/abs/2406.18889) on 1,432 | The chip stands as engineering. The gap in speed has gone |
| **2020, USTC, light.** Detected [up to 76 photons](https://arxiv.org/abs/2012.01625) in a sampling task, and claimed a rate [about 10¹⁴ times faster](https://arxiv.org/abs/2012.01625) than the best simulation | A Chicago-led team wrote in 2023 that photon loss makes such experiments easier to imitate. On the experimenters' own tests, its ordinary method [beat the largest ones of the time](https://arxiv.org/abs/2306.03709) | Contested, and still moving. In 2025 USTC answered with [up to 3,050 detected photons](https://arxiv.org/abs/2508.09092)† and claims to [beat that method](https://arxiv.org/abs/2508.09092)† |
| **2023, IBM, 127 qubits.** Accurate results [with noise reduced afterwards](https://arxiv.org/abs/2306.14887), without correction | An ordinary simulation was [more accurate than the chip](https://arxiv.org/abs/2306.14887) | Shows accuracy at scale, not an advantage |
| **2023, Harvard and partners, atoms.** Up to [48 logical qubits](https://arxiv.org/abs/2312.03982) in one circuit, on a processor with [up to 280 physical ones](https://arxiv.org/abs/2312.03982) | We did not search for one. Part of the gain came [with error detection](https://arxiv.org/abs/2312.03982), not full correction | Counts, with that condition |
| **2023, Microsoft, Majorana.** Several devices [passed its own test](https://arxiv.org/abs/2207.02472), which in its view makes the wanted state [very likely](https://arxiv.org/abs/2207.02472) | Physicist Henry Legg finds that the result [depends on the chosen measurement ranges](https://arxiv.org/abs/2502.19560)†. Microsoft calls such objections ["unfounded"](https://arxiv.org/abs/2504.13240)†. Its own read-out paper, first posted in 2024, had said that the read-out alone [does not settle the matter](https://arxiv.org/abs/2401.09549) | Unproven |
| **2024, Google, Willow.** In a memory test, each step up in code size [divided the logical error by 2.14](https://arxiv.org/abs/2408.13687) | None found. In simpler tests (repetition codes) the authors met rare linked errors, [about one an hour](https://arxiv.org/abs/2408.13687), which [they could not then explain](https://arxiv.org/abs/2408.13687) | Counts: it is the effect promised in 1996 |

First, a speed claim against ordinary computers has two moving sides. Google's 10,000 years assumed
[one way of doing the sum](https://arxiv.org/abs/2111.03011); nobody had proved that there was no quicker one. Secondly, the task was chosen for
the contest. Preskill saw [no other use for it](https://arxiv.org/abs/2106.10522).

## Ideas that were dropped, or set aside

Few ideas were ever formally closed. "Dropped" here is our judgement from what the sources stopped building on.

| Idea | Why it lost ground | What lived on |
| --- | --- | --- |
| **Nuclear spins in a liquid (NMR)** | See below | Control methods. NMR [was still shaping quantum control](https://arxiv.org/abs/1009.2267) in 2010 |
| **The plain Cooper-pair box** | [Charge noise](https://arxiv.org/abs/cond-mat/0703002), and a bias that had to be reset | The transmon is [the same circuit in another regime](https://arxiv.org/abs/cond-mat/0703002) |
| **The phase qubit**, a junction with a direct-current bias, in Santa Barbara | It needed [large capacitors](https://arxiv.org/abs/1410.5793)†, and making them with low loss [looked too difficult](https://arxiv.org/abs/1410.5793)† | The group [moved to the transmon](https://arxiv.org/abs/1410.5793)† |
| **Gallium arsenide dots as the main path** | Nuclear spins in the host [cannot be avoided](https://arxiv.org/abs/2011.13907), and blur the qubit's phase in [about 10 ns](https://arxiv.org/abs/2011.13907) unless countered | A test bed, and the same dots in [silicon](https://arxiv.org/abs/1411.5760), which [can be purified](https://arxiv.org/abs/1411.5760) of such nuclei |
| **One long chain of ions** | [The chain's vibrations crowd together](https://arxiv.org/abs/2305.03828), and picking out one ion gets harder | Short groups, [moved between zones](https://arxiv.org/abs/2305.03828) |
| **Optics fixed to a table** | Useful machines would need [millions of parts](https://arxiv.org/abs/2404.17570), says PsiQuantum | [Waveguides on chips](https://arxiv.org/abs/1009.2267) |
| **A conductance peak as proof of a Majorana** | See below | Stricter tests, still disputed |
| **A broad speed-up from annealers** | A 2014 test on up to 503 qubits saw [no sign of one](https://arxiv.org/abs/1401.2910) on one benchmark, but [left other problems open](https://arxiv.org/abs/1401.2910) | In October 2026 [a maker announced the delivery of an annealer](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md) |

**Liquid NMR** is the clearest case. In 2001 IBM and Stanford factored 15 with
[seven nuclei in one kind of molecule](https://arxiv.org/abs/quant-ph/0112176), at
[room temperature](https://arxiv.org/abs/quant-ph/0112176). The weakness was the starting state. A warm liquid is [almost fully random](https://arxiv.org/abs/quant-ph/9811018), and the trick used to imitate a clean start was
[exponentially inefficient](https://arxiv.org/abs/1009.2267). DiVincenzo wrote in 2000 that
[only new cooling methods could make it scale](https://arxiv.org/abs/quant-ph/0002077). A 1998 paper had already gone further: no NMR experiment up to then had used
[a state with any entanglement in it](https://arxiv.org/abs/quant-ph/9811018).

**The Majorana peak** is a lesson in test design. Theory said that the wanted state gives
a peak in conductance at zero voltage and, in the limit of zero temperature,
[of one fixed height](https://arxiv.org/abs/2101.11456)†. The Delft-led group published
such a height as evidence. After others raised problems it re-examined its data, found discrepancies, and
[withdrew the paper in full](https://arxiv.org/abs/2101.11456)†. The re-analysis warns that such a peak
[has to be there, but does not prove the case](https://arxiv.org/abs/2101.11456)†, since disorder can produce
[the same height](https://arxiv.org/abs/2101.11456)†. It also names a trap that any
engineer knows: a search tuned to find the expected plateau
[may find it where it means nothing](https://arxiv.org/abs/2101.11456)†.

Guess: a pattern runs through the table. Most of these ideas did not fail as physics. They stalled on
starting state, noise from the materials, or the number of parts, which are matters that
DiVincenzo's list had told people to check.

† We saw no journal version of this paper on 26 December 2026.

Looked up 26 December 2026.
