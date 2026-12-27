# One number's journey: how a qubit gets its frequency

Take one number: 5.21 GHz, or 5.21 billion cycles a second. It is the frequency of a qubit, the basic part of a quantum
computer. In the kind described here, a qubit is
[a circuit kept so cold that only its lowest energy levels matter](../detailed/02-designing-the-circuit.md), and two of those
levels serve as 0 and 1. The frequency says which microwave signal moves the circuit from one to the other.

On paper the number takes a few lines of arithmetic. On a chip it has a harder life. It is chosen, turned into shapes and
simulated. Then the factory misses it. It may be trimmed with a laser or with voltage pulses, and once the chip is cold it has to be
found again. Even then it does not stay quite still.

This read follows that number from the wish to the working chip. One warning belongs at the start, because two kinds of values
appear below, and they do not describe one device:

- **The example qubit** exists only as a calculation. Its 5.21 GHz, and every other value given for it, was worked out for these
  notes. Nobody has built it.
- **Real chips** come from several laboratories and companies, among them Berkeley, IBM, Rigetti and Google. Each is named where its
  numbers appear. None of them is the example qubit, and a figure for one of them says nothing certain about another.

The example shows what an error would do. The real chips show how large errors are. A table near the end sorts the main numbers by
owner. Much is left out here, and the full sections cover it: [the circuit](../detailed/02-designing-the-circuit.md),
[layout and simulation](../detailed/03-layout-simulation-and-tools.md),
[materials and yield](../detailed/04-materials-process-and-yield.md) and
[control and calibration](../detailed/06-package-cryostat-control-and-calibration.md).

## Why a qubit needs a number of its own

Start with a circuit that every electrical engineer knows, an inductor joined to a capacitor. It rings at one frequency. Treated
as a quantum system, it has energy levels like the rungs of a ladder, and
[the rungs are evenly spaced](https://arxiv.org/abs/1904.06560). That spoils it as a qubit. A signal that lifts it from level 0 to
level 1 [also drives every step above](https://arxiv.org/abs/1904.06560), and the circuit will not stay within two levels.

The way out is to replace the inductor with a Josephson junction, a very thin barrier between two superconductors, which are
metals that carry current without resistance when cold. The junction acts as
[an inductor whose value is not constant](https://arxiv.org/abs/2005.12667), and it does so
[without losing energy](https://arxiv.org/abs/1904.06560). Now the rungs are uneven. The step from 0 to 1 has a frequency that no
other step shares, and a signal at that frequency can address it alone.

A junction with a large capacitor across it is called a transmon. A review published in 2021 calls it
[the most widely used superconducting qubit](https://arxiv.org/abs/2005.12667). The example qubit is a transmon too.

![Two ladders of energy levels. On the left, for an inductor with a capacitor, all steps are equal and one yellow arrow fits each of them. On the right, for a transmon, the steps shrink toward the top, and the yellow arrow fits only the first.](../visuals/02-lesson-unequal-steps.svg)

*Look at the yellow arrow: on the right it fits only one step, and the length of that step is the number this read follows. The difference between the steps is drawn much larger than it is. Sources: [a guide to superconducting qubits](https://arxiv.org/abs/1904.06560) and [a 2021 review](https://arxiv.org/abs/2005.12667).*

A gate, the basic operation on a qubit, is [a shaped burst of microwaves](https://arxiv.org/abs/1904.06560) at the qubit's
frequency. The number is therefore not a label. It is the address to which every one of those signals is sent.

## The wish: two values make one frequency

Who chooses the number? The designer does, by way of two ordinary circuit values.

The first is the junction's critical current, the current above which
[a voltage appears across it](https://arxiv.org/abs/1904.06560). It sets
[the Josephson energy](https://arxiv.org/abs/1904.06560), written E_J. The second is the total capacitance, which sets
[the charging energy](https://arxiv.org/abs/cond-mat/0703002), written E_C. Engineers in this field quote both energies as
frequencies. For a transmon the qubit's frequency is then roughly
[the square root of 8 × E_J × E_C, minus E_C](https://arxiv.org/abs/2005.12667).

For the example qubit, these notes simply picked E_J at 15 GHz and E_C at 0.25 GHz. The rest is a calculation for these notes. The
junction needs a critical current of 30.2 nA, where 1 nA is a billionth of an ampere. The capacitance has to be 77.5 fF in all,
where 1 fF is a millionth of a billionth of a farad. The short formula gives 5.227 GHz. Solving the full equation by computer gives
5.214 GHz, and that is the 5.21 GHz of the opening.

The choice pulls two ways. What matters is the ratio of E_J to E_C, which is 60 here. As the ratio rises, the qubit becomes
exponentially less sensitive to stray charges, while the gap between the first step and the second
[shrinks only slowly](https://arxiv.org/abs/cond-mat/0703002). That gap is called the anharmonicity. If it is small, a pulse has to be
longer, since a short pulse has a wide spectrum and
[can push the qubit out of its two levels](https://arxiv.org/abs/2005.12667). Designers usually settle on a ratio of [about 20 to 80](https://arxiv.org/abs/2005.12667). One guide wants it to be [at least 50](https://arxiv.org/abs/1904.06560).

How sensitive is the wish to a mistake? The square root helps, because it halves small errors. Even so, a junction whose E_J is 5%
too low moves the example qubit down by 139 MHz, by a calculation for these notes. One percent too much capacitance moves it down by
about 25 MHz. (1,000 MHz make 1 GHz.)

Suppose the qubit has to land within 50 MHz of its target. That limit was picked for the example, and it is not an industry rule.
With everything else perfect, E_J must then be right to about ±1.8%, by the same calculation. Keep that figure in mind. The factory will
have to answer it.

## A number among neighbors

Why should 50 MHz matter to anyone, when the qubit sits above 5,000? Because it does not live alone.

Each transmon on a chip has a frequency, and every gate is a tone. When a tone meant for one step
[also lands on a different step nearby](https://arxiv.org/abs/2112.01634), engineers call it a frequency collision. It is a little
like two radio channels in one slot. The comparison has a limit: no filter can pull the two apart afterward.

How close is too close depends on the kind of gate. IBM has published its rules for one of them, the cross-resonance gate, in which
[one qubit is driven at the frequency of the other](https://arxiv.org/abs/2005.12667). In IBM's model, neighbors must not come within
[17 MHz](https://arxiv.org/abs/2009.00781) of each other. The company lists
[seven types of collision](https://arxiv.org/abs/2009.00781) in all, and for neighbors the limits mark where the model puts the gate
error above about 1%, for qubits with an anharmonicity near −330 MHz.

A chip of this kind therefore needs a plan, much like a radio band. IBM's example is a repeating pattern of three values:
[5.00, 5.07 and 5.14 GHz](https://arxiv.org/abs/2009.00781). They are 70 MHz apart.

![A line of frequency with three yellow bars at 5.00, 5.07 and 5.14 gigahertz. A pink zone reaches 17 megahertz to each side of every bar.](../visuals/03-lesson-frequency-plan.svg)

*Look at the pink zones: a neighbor whose frequency falls inside one is too close. The distances are to scale. These are the values of IBM's example, not of the example qubit, and IBM's other limits are not drawn. Source: [IBM, 2020](https://arxiv.org/abs/2009.00781).*

Now set the example qubit beside this plan, only as a yardstick. By a calculation for these notes, an error of 0.6% in its junction
would use up a window of 17 MHz. An error of 5% would carry it across about two of the 70 MHz steps.

The number has changed its meaning. It began as a property of one circuit. On a chip it is a place in a pattern, and what counts
there is the distance to the next qubit. What counts in IBM's model is [how far apart the frequencies are, not where the whole pattern sits](https://arxiv.org/abs/2009.00781). That will matter for a real chip further on.

## From a number to a shape

Nobody can draw a frequency. What can be drawn is metal.

IBM has described a transmon of its own that comes close to the example in one respect. Its capacitor measures
[500 by 320 µm](https://arxiv.org/abs/2009.00781), where 1 µm is a thousandth of a millimeter. Its junction measures
[about 0.1 by 0.1 µm](https://arxiv.org/abs/2009.00781) and was designed for
[about 30 nA](https://arxiv.org/abs/2009.00781). The qubit is about half a millimeter across, and the junction, which helps to set
its frequency, is thousands of times smaller.

The two values behind the number are not equally easy to draw. The capacitance comes from the shapes. For the junction, a layout
fixes [only the area](https://arxiv.org/abs/2411.16967). The factory process decides the rest.

Even the capacitance takes work, because there is
[no simple formula for two shapes that lie side by side](https://arxiv.org/abs/2411.16967). A program called a field solver has to
find it. It cuts the space into small cells and solves the equations of electricity and magnetism on them.

A real case shows the distance between a shape and a wish. In a 2025 preprint, a group at the University of Queensland printed
[the simulated capacitances of one of its transmon layouts](https://arxiv.org/abs/2511.01220). It has two metal pads that couple to each
other, to the ground around them and to a readout circuit. Added up as the junction would feel them, they come to 52.4 fF, by a
calculation for these notes. The example qubit wants 77.5 fF. This layout would need about 48% more capacitance to serve it.

That is no fault in the Queensland layout, which was never meant for the example. It shows what the daily work looks like: draw, simulate, compare,
change the shapes and go around again. According to one design review, [parts of older devices return in nearly every new one](https://arxiv.org/abs/2411.16967), resized and combined in other ways.

## What the simulation cannot know

A solver can be wrong in ordinary ways. If its cells are too coarse, the answer is off. The same review advises starting with
[at least three cells across every strip and every gap](https://arxiv.org/abs/2411.16967), and refining until the result moves by
[less than 0.05%](https://arxiv.org/abs/2411.16967). The substrate, the crystal under the metal, must be entered with
[the electrical value it has when cold](https://arxiv.org/abs/2411.16967).

When all this is done well, how close does the simulated number come to the measured one? Published tests give an answer that looks
good. In 2021 a group at Yale compared [8 devices with 15 qubits](https://arxiv.org/abs/2010.00620) and reported agreement to about
[1% in frequency](https://arxiv.org/abs/2010.00620). The Queensland group, working with open tools on
[8 transmons](https://arxiv.org/abs/2511.01220), was off by [6.0%](https://arxiv.org/abs/2511.01220) for the qubits, as a
root-mean-square error, a kind of average that gives large misses more weight. The two measures differ, so the figures are not a ranking.

But look at what was adjusted. In the Yale test the junction energy was allowed to move
[by up to 10%](https://arxiv.org/abs/2010.00620) to fit. In the Queensland test it came
[from measurement for five of the qubits](https://arxiv.org/abs/2511.01220), and for the other three from values simulated in an
earlier paper. In such tests the frequency of the qubit is
[rarely a true prediction](../detailed/03-layout-simulation-and-tools.md). What they really test is the rest of the circuit.

The reason lies in the junction. No mesh can describe something so small and so quantum, and it goes into the solver as
[an inductor with a small capacitor](https://arxiv.org/abs/2106.06173), with a value that someone types in. The simulation
can check nearly everything around the junction. It takes the junction itself on trust.

For scale, 1% of the example's 5.21 GHz is 52 MHz, by a calculation for these notes. That alone would fill the whole allowance of
50 MHz, before the factory has made anything.

## The factory misses

A junction is a sandwich of metal, oxide and metal. In one 2025 process from Princeton,
[20 nm of aluminum is laid down at one angle, oxygen is let in for 15 minutes, and 70 nm of aluminum follows at another angle](https://arxiv.org/abs/2503.14798).
A nanometer, nm, is a thousandth of a micrometer. Where the two layers of metal overlap, with the oxide between them, there is a
junction.

Two things set its critical current:
[the area of the overlap and the thickness of the barrier](https://arxiv.org/abs/2009.00781). The thickness is the dangerous one. The
barrier is only [one to a few nanometers thick](../detailed/04-materials-process-and-yield.md), and the junction's resistance
[rises exponentially with it](https://arxiv.org/abs/2106.05919). Nor is it even: the oxide is
[thicker above the boundaries between grains of metal](https://arxiv.org/abs/2106.05919).

There is one piece of luck. At room temperature a junction
[behaves like a plain resistor](https://arxiv.org/abs/2106.06173), and
[its resistance foretells the critical current it will have when cold](https://arxiv.org/abs/2009.00781). A chip can be graded with
probes before anyone cools it. A spread of 1% in resistance means about 1% in E_J, and half of that in frequency.

So what do real processes achieve? The example qubit asked for ±1.8%. The figures below are standard deviations, a common measure of
spread, except IBM's, which its paper calls only a "variation".

| Who | What was measured | Spread |
| --- | --- | --- |
| Berkeley, 2020, its best process | Critical current, worked out from room-temperature tests, on test wafers | [1.8% on average within 1 cm × 1 cm](https://arxiv.org/abs/1909.09165) |
| Berkeley, the same recipe on 64 real eight-qubit chips | The same, across one wafer | [6.9%](https://arxiv.org/abs/1909.09165) |
| IBM, 2020 | Resistance, given as typical | [2 to 4%](https://arxiv.org/abs/2012.08475) |
| Rigetti, 2026 preprint | Resistance before trimming, averages over two sets of wafers | [3.3% and 3.7%](https://arxiv.org/abs/2608.27789) |

At first sight Berkeley's best process passes: 1.8% was wanted and 1.8% was reached. But a standard deviation is not a limit. With
that spread, only about 68% of junctions fall inside ±1.8%. If the errors are random and independent, all eight qubits of a small chip
fall inside in about 5% of cases. At a spread of 4% it is about 0.02%. These are calculations for these notes, and they assume that nothing
else goes wrong.

![A bell curve with its peak at the target. The yellow middle part, from 1.8 percent below to 1.8 percent above, is marked 68 percent fit. The pink outer parts are marked too low and too high.](../visuals/04-lesson-spread.svg)

*Look at the pink parts: even the best spread found for these notes leaves about a third of the junctions outside the example's limit. The percentages are calculations for these notes, for random and independent errors. Source for the spread of 1.8%: [Berkeley, 2020](https://arxiv.org/abs/1909.09165).*

And other things do go wrong. In air, Berkeley's test junctions changed their resistance by
[5.5% over about a month](https://arxiv.org/abs/1909.09165). Cleaning a chip added
[4.3% in critical current](https://arxiv.org/abs/1909.09165). When two samples were cooled, their frequencies differed from the
room-temperature forecast by [−2.6% and +0.4%](https://arxiv.org/abs/1909.09165). On the example qubit, a miss of 2.6% would be about
135 MHz, by a calculation for these notes.

How few chips end up in the right place can be counted on Berkeley's wafer. Judged from their resistance,
[3 of the 64 chips](https://arxiv.org/abs/1909.09165) had suitable frequencies. IBM modeled the same kind of trouble for its own
frequency plan. With the spread it had as made, 132 MHz, only
[0.1%](https://arxiv.org/abs/2009.00781) of chips with 23 qubits would avoid every collision. That is a simulation and not a count of chips.

A qubit can work perfectly well and still be in the wrong place. That is an odd kind of failure. Nothing is broken. A number is off.

## Trimming it back

Makers of thin-film resistors know a remedy: make every part a little low, measure it, and trim it up. Junctions can be treated in a similar way,
with one difference. No material is cut away. The barrier itself is changed.

IBM warms junctions one at a time with a laser. The resistance
[can only be raised](https://arxiv.org/abs/2009.00781), and it is made low on purpose. Since the critical current goes down as the resistance goes up,
the frequency can only be moved down.

By IBM's account, [349 of 390 qubits](https://arxiv.org/abs/2012.08475) came within 0.3% of the resistance that was wanted. That was
measured at room temperature. The test that counts is the cold one. There, on 241 trimmed qubits, the frequencies scattered by
[18.5 MHz](https://arxiv.org/abs/2012.08475) around a curve fitted to each chip. The fit matters, because it takes out any
error that a whole chip has in common.

Rigetti does the job without a laser, by applying alternating voltage pulses with ordinary test equipment. On three chips of nine
qubits it reports a scatter of [18.4 MHz](https://arxiv.org/abs/2407.06425), again with each chip's common error removed. Chips that
had not been trimmed showed [93.5 MHz](https://arxiv.org/abs/2407.06425).

What would a scatter of 18.5 MHz do for the example's limit of 50 MHz? By a calculation for these notes, about 99.3% of qubits would
fit, if the chip's average were exactly right. A chip of eight qubits would then succeed about 95% of the time. A chip of 100 qubits
would succeed about half the time. That is a very different world from 5%, but everything hangs on the "if".

A real processor shows why. In its 2026 paper Rigetti describes a machine with 36 qubits on four chips. From the resistances alone, the
company had predicted that the frequencies would miss the design by
[9 MHz on average, with a spread of 12 MHz](https://arxiv.org/abs/2608.27789). Measured cold, they missed it by
[132 MHz on average, with a spread of 30 MHz](https://arxiv.org/abs/2608.27789). (IBM's 132 MHz, given earlier, is a
different thing: a spread before trimming, on another company's devices.)

Rigetti puts the common shift down to
[the capacitance of the chip once it was bonded, and to the calibration of its resistance formula](https://arxiv.org/abs/2608.27789).
The first of these is the other half of the wish. Trimming works on the junction, not on the capacitor.

By the simple view, that processor failed. Every number was meant for one place, and on average they arrived 132 MHz away. But here the
lesson of the frequency plan returns. The gaps between neighboring qubits missed the design by only
[1 MHz on average, with a spread of 32 MHz](https://arxiv.org/abs/2608.27789). A small shift that all qubits share does
[little harm to those gaps](https://arxiv.org/abs/2407.06425), Rigetti says, and the gaps are
[what two-qubit gates depend on](https://arxiv.org/abs/2608.27789).

The practical advice drawn in these notes is to ask the factory for differences between neighbors, and not for each frequency by itself.

## Finding the number in the cold

The chip is now in its refrigerator, where the coldest plate reaches
[about 10 mK](https://arxiv.org/abs/2012.01438), a hundredth of a degree above absolute zero. The number has been chosen, simulated,
missed and trimmed. And the people at the controls still do not know exactly what it is. They have to look for it.

The search goes from rough to fine, and what follows is a simplified reading of
[a practical guide's order of steps](https://arxiv.org/abs/2106.06173). First comes the readout resonator, a small circuit beside the
qubit through which it is read. Engineers
[find its frequency and then change the power of the tone](https://arxiv.org/abs/2106.06173). If the resonance moves with power, a
working qubit is attached. Next they
[hold one tone on the resonator and sweep a second one](https://arxiv.org/abs/2106.06173). Where the reply changes, the second tone has
hit the qubit. This gives the number roughly.

Then come tests with pulses. The first, called Rabi, changes the length or the height of a pulse to find the one that turns 0 into 1. Another waits
after a pulse to see how long the qubit holds its energy. The third, called Ramsey, is the one that matters most to this story. It
sends half a pulse, waits, and sends a second half pulse. During the wait, the qubit and the signal source run side by side like two
clocks. If their frequencies differ, they drift apart, and the second half pulse shows by how much. This gives
[the frequency exactly](../detailed/06-package-cryostat-control-and-calibration.md).

![Three rows of pulses with time running to the right. Rabi: one pulse and a reading, with the length of the pulse varied. T1 lifetime: a full pulse, a wait and a reading. Ramsey: a half pulse, a wait, a second half pulse and a reading.](../visuals/06-lesson-three-tests.svg)

*Look at the third row: the wait between the two half pulses is where an error in frequency shows itself. The lengths are only an illustration. Source: [a practical guide to superconducting qubits](https://arxiv.org/abs/2106.06173).*

Fine tuning follows, in a fixed order:
[the frequency, then the shape of the pulse, then its height](https://arxiv.org/abs/2106.06173). The number comes first.

Notice what has turned around. Until now, the qubit was meant to match the number. From here on, for a qubit whose frequency is
fixed, the control electronics must match the qubit. The wish has become a measurement.

## Choosing all over again

Some qubits allow a second wish. Their single junction gives way to a loop with two. A magnetic field through that loop [changes E_J](https://arxiv.org/abs/1904.06560), and the frequency follows. The price is
[sensitivity to magnetic noise](https://arxiv.org/abs/1904.06560). If the two junctions are made unequal, the range is smaller and so
is [the noise](https://arxiv.org/abs/2005.12667), and that smaller range can still be
[enough to make up for the factory's spread](https://arxiv.org/abs/1904.06560).

With such qubits, part of the frequency plan moves out of the drawing and into software. Google described how it did this in 2019. After a rough check of all the parts, each qubit was measured [alone, with all the others parked near zero frequency](https://arxiv.org/abs/1910.11333). Those data were
used to choose the frequencies for the whole grid, and only then were the gates tuned. By the company's account, the first full
calibration of a new processor took
[about 36 hours after it was cooled, and later ones 4 hours a day](https://arxiv.org/abs/1910.11333).

The choice is not easy, since each frequency limits those around it. In a 2024 paper, Google reports setting
[177 frequencies for 68 qubits](https://arxiv.org/abs/2308.02321). Its program finds a good set in
[about 130 seconds](https://arxiv.org/abs/2308.02321), and the company says that errors come out
[about 3.7 times lower](https://arxiv.org/abs/2308.02321) than with no optimization.

Can the number rest now? Not quite. A group at Fraunhofer in Munich watched eight simple qubits
[for 95 hours without warming them up](https://arxiv.org/abs/2512.18037), and reported the result in a preprint. The frequencies stayed
[within 100 kHz](https://arxiv.org/abs/2512.18037), a tenth of one megahertz. After the misses described above, that seems like nothing. For a gate it is not
nothing. By a calculation for these notes, an error of 100 kHz that nobody corrects turns the qubit's phase, the position of its
clock hand, through a full circle in 10 µs, or ten millionths of a second.

There are also worse disturbances than slow drift. Google reports that outliers, values far from the rest, appear
[after anything from seconds to months, and that defects cause the worst of them](https://arxiv.org/abs/2308.02321). These defects are
tiny flaws in the materials. When one wanders onto the frequency of a qubit,
[it drains the qubit's energy](../detailed/06-package-cryostat-control-and-calibration.md). The number may be exactly right and
still have become a bad place to be.

Warming a chip up changes more. The Fraunhofer group cooled its qubits ten times in more than a year. Two of them moved down by
[about 61 MHz on average, probably because the junctions aged](https://arxiv.org/abs/2512.18037). A guess, which that paper does not make: a chip that has been warm must be calibrated much as if it were new.

## Whose number was it?

Here are the main numbers once more, each with its owner. Only the first row belongs to the example qubit.

| Number | Whose it is | What kind of value |
| --- | --- | --- |
| 5.21 GHz, 30.2 nA, 77.5 fF, ±1.8% | The example qubit in these notes | Calculated. No such chip exists |
| [5.00, 5.07 and 5.14 GHz](https://arxiv.org/abs/2009.00781) | IBM's example of a frequency plan | A plan |
| 52.4 fF | [A Queensland layout](https://arxiv.org/abs/2511.01220) | Simulated parts, added up for these notes |
| [1.8%](https://arxiv.org/abs/1909.09165) | Berkeley's best test wafers | Worked out from room-temperature measurements |
| [18.5 MHz](https://arxiv.org/abs/2012.08475) | 241 trimmed IBM qubits | Measured cold, common error of each chip removed |
| [132 MHz off, neighbors 1 MHz off](https://arxiv.org/abs/2608.27789) | Rigetti's 36-qubit processor | Averages, measured against the design |
| [177 frequencies](https://arxiv.org/abs/2308.02321) | Google's 68 qubits | Chosen after the chip was made |
| [Within 100 kHz in 95 hours](https://arxiv.org/abs/2512.18037) | Eight Fraunhofer qubits | Measured |

The figure of 1.8% stands in two rows, and that is an accident of the example. In the first it is what a calculation asks for. In the fourth
it is what one laboratory's best process achieved, on average, within a square centimeter.

## Where things stand

As of December 2026, none of the processes found for these notes reliably makes a junction that holds the example's ±1.8% without
help. Two kinds of help are in use. Fixed qubits are trimmed, as IBM and Rigetti report. Tunable qubits are moved afterward by a
magnetic field, as Google reports.

Trimming has limits too. In IBM's model, a spread of 14 MHz would leave
[70% of chips with 23 qubits free of collisions, but only 8% of chips with 127](https://arxiv.org/abs/2009.00781). The 18.5 MHz that
the company later reported would do worse. A study from Berkeley and Argonne let a program place the frequencies as
[far as possible from every collision](https://arxiv.org/abs/2112.01634). With the cross-resonance gate and the best published spread, the share of chips free of collisions stayed [below 10% at 1,000 qubits](https://arxiv.org/abs/2112.01634) in every layout tried. Results were better for a gate that lets the drive frequency be adjusted.

So the number at the end of the journey is seldom the number at the start. The design asks for one value, the solver returns another,
the factory delivers a third, and the refrigerator reveals a fourth. A good chip is not one where all four agree. It is one where the
differences between neighbors survive, and where somebody keeps measuring.

Here is a question to end on. If a chip must be measured, corrected and measured again for as long as it runs, is the frequency
something that the designer decides, or something that the designer only proposes?

Looked up 26 December 2026.
