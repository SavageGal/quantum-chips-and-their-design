# The code draws the chip

In November 2026 IBM reported a change to a piece of mathematics, and the parts list of a chip changed
with it. The mathematics is an error-correcting code, a scheme that spreads one piece of quantum data
over many parts so that faults can be found and repaired. In IBM's revised version each qubit needs
[five connections instead of six](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling). With
that code and a new kind of coupler, the company says, the number of junctions on a chip falls
[from about 5,000 to 2,000](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling). Junctions
are the tiny parts that act as inductors in these circuits.

A code sounds like software, something to add once the hardware works. This read follows the
opposite idea: the code comes first, and it is a specification. It says how many neighbors a qubit
has, how good each operation must be, and how quickly an ordinary computer has to keep up. From there
it reaches the wires, the layers and the shape of the whole machine.

Everything below is as known in December 2026. Some of it was measured, some calculated and some only
planned, and the text says which. What a company reports about its own hardware is its own word. A
"preprint" here is a paper for which no journal version was found. The full sections on
[error correction](../detailed/07-error-correction-as-a-design-problem.md),
[layout](../detailed/03-layout-simulation-and-tools.md) and
[ions, atoms, light and Majoranas](../detailed/05-ions-atoms-light-and-majoranas.md) have the rest.

## A list of demands from 2012

A qubit is the unit of quantum data: a system with two usable states, called 0 and 1, that can also
hold a weighted mix of both. A comparison made for these notes: on a circuit board, the closest relative of a quantum code is memory that corrects its own errors. It fails in two ways. Nobody can copy a quantum state, or look at it while it is stored. And a check can give a false answer, so one round of checks is not enough.

Six terms are enough for the rest. Data qubits together hold the protected state, which is called the
logical qubit. Check qubits sit among them and measure parities, meaning whether the number of 1s in
a small group is even or odd. One round of all the checks is a cycle. The decoder is an ordinary
computer that works out from the checks what probably went wrong. And the distance is the size of the
code: the smallest number of errors that can do harm without being seen.

In 2012 a paper set out one code, the surface code, for engineers. It can be read as a customer's
list of demands:

- **Wiring.** Operations are needed
  [between nearest neighbors only](https://arxiv.org/abs/1208.0928).
- **Quality.** Each step may fail at most [0.57% of the time](https://arxiv.org/abs/1208.0928), and a
  sensible target is [99.9% fidelity or better](https://arxiv.org/abs/1208.0928), where fidelity is the
  measure of how closely an operation does what it should.
- **Speed.** One cycle should take [about 200 nanoseconds](https://arxiv.org/abs/1208.0928), or 200
  billionths of a second.
- **Company.** The ordinary logic beside the chip must be
  [much faster than the qubits](https://arxiv.org/abs/1208.0928).

The 0.57% is a threshold, the error rate below which a larger code gives a better logical qubit. A chip
that only just meets it gains little, since
[the number of qubits needed climbs steeply near that point](https://arxiv.org/abs/1208.0928). The
figure also belongs to one code and one set of assumptions, so it should not be ranked against
thresholds from other papers.

Nothing on this list mentions metal. Yet the first line already decides what the chip looks like.

## A checkerboard with no crossings

Take a small piece of the surface code, called a patch, at distance 3.

![Nine white data qubits stand in three rows of three. Four square tiles lie between them like a checkerboard, and four half tiles lie at the edges. Each tile holds one check qubit, joined by short lines to the data qubits at its corners. No lines cross.](../visuals/07-lesson-patch.svg)

*Try to find two lines that cross. There are none, which is why one plane of wiring is enough. Blue
tiles watch for one kind of error and yellow tiles for the other. Not to scale. Source:
[the 2012 paper](https://arxiv.org/abs/1208.0928).*

Half of the checks look for [bit flips](https://arxiv.org/abs/1208.0928), which swap 0 and 1. The
others look for [phase flips](https://arxiv.org/abs/1208.0928), which disturb the relation between
the two states in a mix. Each check qubit touches two or four neighbors. The lines between them are
couplers, circuits that let two qubits act on each other. A patch of distance d takes d² data
qubits and d² − 1 check qubits, so this one has 17.

On a superconducting chip, where qubits are metal circuits kept very cold, flatness is worth a
lot. One way to take a line across another is an air bridge, a small metal arch that adds process
steps and [some loss](https://arxiv.org/abs/1310.2325). The couplers of the surface code never have to
cross each other.

The pattern can even be bent to suit the hardware. Google let the checks alternate between rounds, and in this way it could run the code on [a grid of hexagons, where a qubit has three couplers and not four](https://arxiv.org/abs/2412.14360).
It reports that the error still fell, by
[a factor of 2.15](https://arxiv.org/abs/2412.14360) from distance 3 to distance 5.

Why would anyone want fewer couplers? One answer lies in the factory. A common superconducting qubit
is the transmon, a junction with a large capacitor across it. A transmon answers to a frequency of its own, and a gate, meaning an operation, is done by sending it a microwave tone. The tone is meant for one step between two energy levels, but it can [drive a different step whose frequency is close](https://arxiv.org/abs/2112.01634). That is a frequency collision. To avoid
it, the designer repeats a pattern of a few frequencies across the chip. In a plan published by IBM, a
square grid needs [five values](https://arxiv.org/abs/2009.00781). The "heavy" lattices, which have
fewer links for each qubit, need [three](https://arxiv.org/abs/2009.00781).

The difference can be large. IBM modeled how many chips would come out with no collision at all if
frequencies scattered around their targets by 10 megahertz (one standard deviation), a precision that
the paper itself had not reached. For distance 5, a heavy lattice built from hexagons gave
[92%](https://arxiv.org/abs/2009.00781). The square grid gave
[0.8%](https://arxiv.org/abs/2009.00781).

Those are model results, for qubits of fixed frequency and one type of gate. With tunable qubits, the frequencies are settled later, by software. For a finished chip with 68 of them, Google reports that it had [177 frequencies to choose](https://arxiv.org/abs/2308.02321). But where
frequencies are fixed, the grid that suits a code and the grid that a factory can deliver may not be
the same one.

## What distance costs

The surface code has simple wiring and pays in quantity. How much?

Google's own chip gives a starting point. The company reports a logical error of
[0.143% for each cycle at distance 7](https://arxiv.org/abs/2408.13687), and an improvement of
[2.14 times](https://arxiv.org/abs/2408.13687) whenever the distance grows by two. Suppose the aim is
one error in a million cycles. A calculation for these notes takes those two figures and arrives at
distance 27, with 1,457 qubits. Google's own estimate is
[the same](https://arxiv.org/abs/2408.13687). That is for one logical qubit, doing nothing but
remembering.

Now count what has to be drawn. By the same calculation the patch has 2,808 couplers. Then there are the lines that lead off the chip. Suppose they follow Google's processor of 2019. There [every qubit had a microwave line and a flux line, and every coupler a flux line](https://arxiv.org/abs/1910.11333), while [six qubits shared a line for readout](https://arxiv.org/abs/1910.11333). A flux line tunes its
target with a small magnetic field. The total comes to 5,965 lines.

Those lines go into a refrigerator, and cables carry heat. The second-coldest stage, called the cold plate, can remove only so much heat. By the count in the section on [packages and cryostats](../detailed/06-package-cryostat-control-and-calibration.md), about 500 steel coaxial cables would bring in that much just by conducting it. The figure is uncertain by about half or more. With such a cable for every line, a single logical qubit would take roughly twelve times as many cables as that.

There is another way to spend effort. Leave the code as it is and improve the parts, so that each step
in distance brings more.

![Three bars show how many physical qubits one logical qubit needs for one error in a million cycles. With a gain of 2.14 for each step the bar stands for 1,457 qubits, with a gain of 4 for 721, and with a gain of 12 for 337.](../visuals/07-lesson-gain.svg)

*Compare the first bar with the last: the same goal, with less than a quarter of the qubits. This is a
calculation for these notes and not a measurement. The starting error and the gain of 2.14 are
[Google's figures](https://arxiv.org/abs/2408.13687). The other two gains are assumed.*

The sum has limits. It covers storage only and assumes that the gain stays the same all the way up. It
leaves out spare qubits, any further sharing of lines, and the extra qubits that remove leakage, which is when
a qubit slips out of its two working states. For that job, Google added [four extra qubits](https://arxiv.org/abs/2408.13687) to its chip of distance 7.

Better parts are one way out. A different code is another, and it changes the drawing much more.

## Fewer qubits, longer wires

A proof from 2009 sets the terms of the bargain. If the checks on a flat surface reach only nearby
qubits, then the number of logical qubits times the square of the distance
[can grow no faster than the number of physical qubits](https://arxiv.org/abs/0909.5200). The surface
code [already grows at that rate](https://arxiv.org/abs/0909.5200). A code that beats this rate by much needs wires that reach far.

IBM's "gross code" accepts that. For 12 logical qubits at distance 12 it needs
[288 physical qubits](https://arxiv.org/abs/2308.07915), by the company's estimate, where the surface
code at a similar distance would need [nearly 3,000](https://arxiv.org/abs/2308.07915). In exchange each qubit has
[six couplers](https://arxiv.org/abs/2308.07915), and two of the six are long.

![Two pictures of one check qubit. On the left, the surface code: four short couplers lead to near neighbors. On the right, the gross code: four short couplers lead to near neighbors and two long ones lead to data qubits farther away.](../visuals/07-lesson-reach.svg)

*Look at the two long pink lines on the right. They are the price of using far fewer qubits.
Directions and lengths are only an illustration. Sources:
[surface code](https://arxiv.org/abs/1208.0928), [gross code](https://arxiv.org/abs/2308.07915).*

Two extra lines for each qubit do not sound like much. On paper, all the couplers fit into
[two planes](https://arxiv.org/abs/2308.07915) without a crossing. But that count says nothing
about how long they are. Researchers at MIT wrote a program that places and routes such chips, and gave it the
gross code. The result used
[five tiers: one for the qubits and four more for routing](https://arxiv.org/abs/2507.23011). On average, a coupler on the routing tiers went through [about three through-silicon vias](https://arxiv.org/abs/2507.23011), which are metal connections that run right through a chip. As of 2025, the authors had [not found a two-qubit coupler through such a via in print](https://arxiv.org/abs/2507.23011).

So the flat checkerboard has become a building with floors. IBM's own is going up. By its account of November 2026, long couplers now have [three layers where they had two, and the plan is for at least four](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling). The couplers themselves can span [20 millimeters](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling).

This is where the revised code from the start of this read comes in. Every junction is a chance to
spoil a chip. Suppose that 99.95% of them come out right. IBM then expects [a flawless chip once in twelve tries at 5,000 junctions, and once in three at 2,000](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling).
A calculation for these notes agrees, at 8% and 37%. A change in the code, together with a new coupler,
becomes a change in the expected yield, the share of chips that come out right.

Couplers that pass through many layers must also be good, not only present. IBM tested this on a chip named Loon. Half of its gates had errors [above about 0.3%, while the goal lies in the low 0.01% range](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling).

Another team took the crossings head on. On a 32-qubit chip from Zhejiang and Tsinghua universities, [84 couplers run for 1 to 6.5 millimeters each](https://arxiv.org/abs/2505.09684). Where two of them cross, one goes over the other on an air bridge, and [one coupler can have as many as 15](https://arxiv.org/abs/2505.09684). Bridges
have a second job on superconducting chips, tying together the ground metal on both sides of a line. For that
job a review of chip design reports a compromise: use them
[wherever possible, but keep them scarce near qubits](https://arxiv.org/abs/2411.16967). The code on this chip was a small relative of IBM's. It did not pay off yet: the parts [erred more often than the threshold allows](https://arxiv.org/abs/2505.09684), and a logical qubit did worse than a physical one.

## Asking more of the qubit

A third route leaves the wiring simple and asks for a stranger qubit. A cat qubit uses two opposite
states of oscillation in a resonator, a circuit that rings at one frequency. Its errors are lopsided: a bit flip is far rarer than a phase flip. A code that has to deal with phase flips alone does not need a square. A single row of qubits will do, which is called a repetition code. The number of qubits then follows the distance, where a square follows the distance times itself. A whole dimension drops out of the drawing.

Amazon's version has [five cat qubits in a row, checked by four transmons](https://arxiv.org/abs/2409.13025). With all five in use, at distance 5, the company reports a logical error of [1.65% for each cycle](https://arxiv.org/abs/2409.13025) at the best settings. Distance 3 gave [1.75% on average](https://arxiv.org/abs/2409.13025). That is a small gain, and the design
carries a new risk. The row has no defense against bit flips, so [a single one, anywhere in it, spoils the logical qubit](https://arxiv.org/abs/2409.13025). No gate and no check may disturb the lopsidedness. Amazon also looks ahead: with better parts, it projects, [11 cat qubits could bring the error below one in 100,000 for each cycle](https://arxiv.org/abs/2409.13025). That is a projection, and the company's own word for such examples is [idealized](https://arxiv.org/abs/2409.13025).

An erasure qubit does something else: it fails loudly. The hardware raises a flag at the place where
the error happened, and a decoder that knows the place needs less evidence. How much that can help was estimated in 2022 for qubits made of ytterbium atoms. By that study, a flag could be raised for [98% of the errors](https://arxiv.org/abs/2201.03540), and the simulated threshold went up [from 0.937% to 4.15%](https://arxiv.org/abs/2201.03540).

The flag has to come from somewhere, and that is hardware again. In a superconducting chip from Amazon, one such qubit takes [three transmons](https://arxiv.org/abs/2307.08737). No run of superconducting erasure
qubits in a repeated surface or repetition code was found, though the search was a limited one. In both cases the work has
not vanished. It has moved from the code into the part.

## When the wire is a journey

So far, every connection has been a piece of metal that stays where it was drawn. In two other kinds of
machine the qubits themselves travel.

A trapped ion is an atom with an electric charge, held above a chip by voltages on electrodes.
Quantinuum's Helios machine holds [98 barium ions](https://arxiv.org/abs/2511.05465) and carries them
to [eight gate zones](https://arxiv.org/abs/2511.05465). By the company's figures the chip has
[1,228 electrodes but only 273 separate signals](https://arxiv.org/abs/2511.05465), or
[2.8 for each qubit](https://arxiv.org/abs/2511.05465). One way to save signals is to let [the same three signals serve one group of electrodes after another](https://arxiv.org/abs/2511.05465) along the track. Nobody has to draw
a coupler from one ion to another, because [any pair can be brought together](https://arxiv.org/abs/2511.05465).

That opens the choice of code. In a preprint, Quantinuum describes running a color code on Helios. This code is related to the surface code, but [a whole family of its logical gates is built from separate operations on the single qubits](https://arxiv.org/abs/2610.24077). That works partly because any ion can meet any other, the company says. Distances 3, 5 and 7 took [13, 37 and 73 qubits](https://arxiv.org/abs/2610.24077). By its report, each step in distance made the logical error [about 12 times smaller](https://arxiv.org/abs/2610.24077). The result at distance 7 rests
on only [three failures](https://arxiv.org/abs/2610.24077).

Neutral atoms have no charge, and focused laser beams hold them instead. An experiment of 2023 by Harvard and its partners slid two blocks of atoms into each other and then fired one laser pulse. With that the logical gate was done, [for all the pairs at once](https://arxiv.org/abs/2312.03982). To move a block, however many atoms it has, they needed only [two control signals, one for left and right and one for up and down](https://arxiv.org/abs/2312.03982). There is still a layout
rule, only of a new kind: while they move,
[rows must keep their order, and so must columns](https://arxiv.org/abs/2312.03982).

The bill comes in time. In the Harvard machine a move takes
[roughly 200 microseconds](https://arxiv.org/abs/2312.03982), not counting pick-up and set-down, while
the gate between two atoms takes [270 nanoseconds](https://arxiv.org/abs/2312.03982). Atom Computing, in a preprint of its own, needed
[about 400 milliseconds](https://arxiv.org/abs/2606.04079) for two full cycles of its larger code. One
cycle is then some 180,000 times as long as Google's
[1.1 microseconds](https://arxiv.org/abs/2408.13687), by a calculation for these notes. Movement adds
errors as well. In Quantinuum's own model of its machine,
[36% of the error](https://arxiv.org/abs/2610.24077) comes from qubits that lose their state, chiefly
while they are being moved.

A fixed chip spends metal and gains speed. A machine with moving qubits spends time and gains reach.
Which bargain is better depends on the code.

## A gate needs a floor plan

Storing data is only half of a computer. When two logical qubits have to work together, the code asks
for more room.

On a fixed grid the usual method is lattice surgery. Two patches lie side by side with a gap between
them. Checks in the gap are switched on, the patches merge, and then the checks are switched off
again. The checks are repeated until they can be trusted, which takes
[about as many cycles as the distance](https://arxiv.org/abs/1808.02892).

![Three pictures from left to right. Two blue patches stand side by side with a gray gap between them. Then the gap turns pink and the patches are merged. Then the gap is gray again and the patches are separate.](../visuals/07-lesson-surgery.svg)

*Watch the gap. It holds no logical qubit, and yet it has to be filled with working qubits. Sizes are only
an illustration. Source: [the method and its timing](https://arxiv.org/abs/1808.02892).*

An experiment by two Chinese universities, USTC and Tsinghua, shows how much room that takes. It was
[published in *Science* in December 2026](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md).
Its CNOT, a gate that flips one qubit if another is 1, joined two logical qubits of distance 3. For six cycles it occupied [an area of up to 7 × 7 data qubits](https://arxiv.org/abs/2607.01473). By a calculation for these notes, a filled block of that size holds 97 qubits, data and checks together. The same two logical qubits, only stored, would fit into 34.

With many logical qubits the gaps become streets, and somebody has to plan the town. In a scheme of
2019, a compact layout for 100 logical qubits comes to 153 patches and a faster one to 230. Those
numbers are worked out for these notes from
[the paper's formulas](https://arxiv.org/abs/1808.02892). The compact plan saves area and can pay for it in waiting. An operation that the fast plan finishes in one time step can take the compact one [as many as nine](https://arxiv.org/abs/1808.02892), and a time step lasts roughly as many cycles as the distance. Those slow operations use a magic state. It is a special state, made in advance, and each gate consumes one. It is the common answer to a gap in these codes: a useful program needs at least one kind of gate
that they cannot do easily. The state is made in an area of its own, called a factory.

What does a whole town look like? A preprint of 2025 plans a machine to break RSA, a method of
encrypting data, with [897,864 physical qubits](https://arxiv.org/abs/2505.15917). It sets aside
[550,400 for dense storage](https://arxiv.org/abs/2505.15917),
[177,112 for ordinary storage](https://arxiv.org/abs/2505.15917) and
[170,352 for a computing area with six factories](https://arxiv.org/abs/2505.15917). By a calculation
for these notes that is 61%, 20% and 19%. The plan is mostly memory. It is also only a plan: no such
machine exists.

Codes with long couplers need extra rooms too. IBM's design of 2025, another preprint, starts from a memory of 288 qubits and [adds 90 for logic and 22 for an adapter](https://arxiv.org/abs/2506.03094). Together that makes 400.

Atoms may escape part of this. A one-motion gate would normally be followed by about as many rounds of checks as the distance. According to theory from Harvard and QuEra, [a fixed number is enough, however large the code](https://arxiv.org/abs/2403.03272), provided that the decoder treats both blocks as one problem. That holds for
Clifford circuits at least, the easy class of gates that needs no magic states.

## The computer next door

One demand on the list of 2012 has not come up yet: the ordinary logic. It sits beside the quantum chip
and has to keep pace with it.

On average, batches of checks must not arrive faster than the decoder finishes them. Otherwise unread batches pile up, and [the computation can become exponentially slower](https://arxiv.org/abs/2408.13687). For Google's
chip a new batch comes every 1.1 microseconds. In the calculation above, the patch of distance 27 sends
728 results in each cycle. At one bit for each result, that is about 662 megabits a second. A hundred
such patches send 66 gigabits a second.

Keeping up is one demand. Answering soon enough is another, since some gates must wait for the
decoder's answer before the next pulse can be chosen. Google reports that its decoder, on
[a workstation](https://arxiv.org/abs/2408.13687), kept up at distance 5 and answered after
[63 microseconds on average](https://arxiv.org/abs/2408.13687). There was
[no feedback into the circuit](https://arxiv.org/abs/2408.13687). A group in Shenzhen moved the job
closer. In a preprint of May 2026 it put the decoder on
[an FPGA inside the control system](https://arxiv.org/abs/2605.04892). An FPGA is a chip whose logic can
be rewired after it is made. The whole loop took
[550 nanoseconds](https://arxiv.org/abs/2605.04892), at distance 3, and only
[124 of them were decoding](https://arxiv.org/abs/2605.04892).

IBM is designing
[a custom 2-nanometer chip](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling) for the
task, where "2-nanometer" names a generation of chipmaking. So a code can end up drawing two chips, one cold and one ordinary.

## Where it stands in December 2026

How much of this has been shown to work? Storing data is further along than computing with it, above all in superconducting chips.

A logical qubit that gets better as its code grows has been seen on several kinds of hardware. Google's
result, [up to distance 7](https://arxiv.org/abs/2408.13687), was reviewed and published in *Nature* in
2025. A group at USTC
[saw the same effect](https://arxiv.org/abs/2607.01473), with
[a smaller factor](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md).
With atoms, Harvard and its partners found distance 5 to be
[2.14 times better than distance 3](https://arxiv.org/abs/2506.20661), over four rounds. For
Quantinuum's gain of 12 no journal version and no independent repeat was found.

For gates between logical qubits, two papers were found that show a gain from a larger code. One is
[Quantinuum's preprint](https://arxiv.org/abs/2610.24077), on ions. The other is
[the Harvard experiment of 2023](https://arxiv.org/abs/2312.03982), on atoms, where the gain appears
if both blocks are decoded together. That one has two limits. Beyond distance 3, the starting states were [not prepared in a fully protected way](https://arxiv.org/abs/2312.03982), and the qubits were read out directly after the gate. Superconducting chips have run gates of this kind too, with many failures so far. The CNOT from USTC and Tsinghua had a fidelity of
[0.643](https://arxiv.org/abs/2607.01473), with no runs discarded. What should come next, in the view of the USTC group, is [a logical gate that gets better with a larger code](https://arxiv.org/abs/2607.01473).

The codes with long couplers are at an earlier point. The Zhejiang and Tsinghua group first reported
[8.91% error](https://arxiv.org/abs/2505.09684) for each logical qubit in each cycle. On a second chip,
in a later preprint, it reached [5.83%](https://arxiv.org/abs/2612.22522). In both cases runs with
leaked qubits were thrown away. A figure like that should be read together with the share of runs that were kept.

Then there are the plans. IBM's have the most detailed dates that were found, and they are intentions,
not evidence:

- **2026:** [Kookaburra](https://www.ibm.com/roadmaps/quantum/2026/), one module with memory and logic.
- **2027:** [Cockatoo](https://www.ibm.com/roadmaps/quantum/2028/), two modules entangled, which means
  joined in a shared quantum state.
- **2028:** [several modules, with magic states](https://www.ibm.com/roadmaps/quantum/2028/).
- **2029:** [Starling](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling), with 200 logical
  qubits and 100 million operations.

As of December 26, 2026, no published result from Kookaburra was found. On IBM's page for 2026, which dates from March, the goals were still [listed as in progress](https://www.ibm.com/roadmaps/quantum/2026/). In the company's update of November, [the name Kookaburra does not appear](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling). The update does report [a new design for the modular processors](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling), while Starling keeps its main architecture.

The links between modules show how far there is to go. IBM reports an error of
[1% on average and 0.7% at best](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling), and
says that each module needs
[more than 100 links at 0.1%](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling). IBM announced the plan in June 2025. At the time, Mark Horvath of the analyst firm Gartner spoke to IEEE Spectrum about linking modules. He thought that it would probably succeed one day, but [much later than people expect](https://spectrum.ieee.org/ibm-quantum-error-correction-starling).

So the code asks, and each machine answers with what it has. The surface code gets a flat board and a
great many qubits. The gross code gets fewer qubits and more floors. Cat qubits put the burden on the
part, and ions and atoms put it on the clock. No answer found so far is free.

And the asking goes both ways, as IBM's five connections show: the company is changing its code and its
chips together. Here is something to think about. When a code and a chip do not fit each other, which
of the two should give way?

Looked up 26 December 2026.
