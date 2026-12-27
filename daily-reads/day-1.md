# Found or drawn: two ways to get a qubit

Take one charged atom and hold it in a vacuum,
[a few hundredths of a millimeter above a chip](https://arxiv.org/abs/quant-ph/0601173). Then take another of the same
isotope, which means the same element with the same weight. The second is
[exactly like the first](https://arxiv.org/abs/1904.04178). Nobody had to make it so.

Now take a small circuit of metal on a crystal, cold enough to follow the rules of quantum physics. It can go wherever a
designer draws it. But the frequency it answers to is
[set by how it was made](https://arxiv.org/abs/1904.04178), and making it twice does not give the same number twice. In one
factory-style process, reported in 2024, circuits drawn to the same size and spread over a single wafer differed in frequency by
[5 to 7%](https://arxiv.org/abs/2403.01312), counted as one standard deviation, the usual measure of scatter.

Both can serve as a qubit, the unit of data in a quantum computer: a system with two usable states that can also hold a
weighted mix of the two. One is found and the other is drawn. This read tells the history of quantum chips as a choice
between them. That is one reading of the history, not the only one. It
leaves out far more than it tells. The rest is in the full sections on
[how the idea became a chip](../detailed/01-from-idea-to-chip.md),
[materials and yield](../detailed/04-materials-process-and-yield.md) and
[ions, atoms, light and Majoranas](../detailed/05-ions-atoms-light-and-majoranas.md).

## A computer that nobody knew how to build

At the start there was nothing to choose between. In May 1981 the physicist Richard Feynman argued that imitating quantum
systems is [a job for a computer that is itself quantum](https://arxiv.org/abs/2106.10522). He called it
["a machine of a different kind"](https://arxiv.org/abs/2106.10522). Others had come near the idea from other sides. In 1980
Paul Benioff had shown that a computation can be
[treated as a quantum process](https://arxiv.org/abs/2106.10522), and in 1985 David Deutsch
[gave the quantum computer a formal definition](https://arxiv.org/abs/2106.10522).

A practical reason arrived in 1994, when Peter Shor
[presented a quantum method for factoring](https://arxiv.org/abs/quant-ph/9508027), which means splitting a number into the
numbers that multiply to give it. The RSA cipher
[relies on that being hard](https://arxiv.org/abs/quant-ph/9508027). But Shor wrote that nobody could yet say
[how the hardware ought to be built](https://arxiv.org/abs/quant-ph/9508027).

He also named the trouble that any hardware would face. Quantum computers, he wrote, are
["fundamentally analog-type devices"](https://arxiv.org/abs/quant-ph/9605011). A gate, the basic operation on a qubit, turns
its state by an angle, and no angle is ever exact. Part of the answer was
[codes that correct errors](https://arxiv.org/abs/2106.10522). By the account of the physicist John Preskill, it was clear on
paper by the end of 1996 that a large machine could work, if errors were
[rare enough and seldom hit many qubits at once](https://arxiv.org/abs/2106.10522).

In April 2000 David DiVincenzo of IBM published
[a list of what the hardware has to provide](https://arxiv.org/abs/quant-ph/0002077). It has five requirements for computing:

1. [Well-understood qubits, in growing numbers](https://arxiv.org/abs/quant-ph/0002077).
2. [A clean state to start from](https://arxiv.org/abs/quant-ph/0002077).
3. [States that last](https://arxiv.org/abs/quant-ph/0002077) much longer than a gate takes.
4. [A set of gates from which any operation can be built](https://arxiv.org/abs/quant-ph/0002077).
5. [A way to measure one chosen qubit](https://arxiv.org/abs/quant-ph/0002077).

Look at the first one. It holds two wishes in a single line. "Well understood" asks that
[the properties of each qubit be pinned down](https://arxiv.org/abs/quant-ph/0002077). "In growing numbers" asks for more and
more of them. One way to read the years that followed is that atoms make the first wish easy, and drawings
seem to make the second one easy. Each side then had to work for the other half.

## Found: the atom from the clock

The found qubit had a head start. From 1980 a trap driven by a radio-frequency field
[could hold a single ion](https://arxiv.org/abs/1904.04178), which is an atom with an electric charge. The idea of computing
with ions [grew out of work on atomic clocks](https://arxiv.org/abs/1904.04178).

In [1995](https://arxiv.org/abs/1009.2267) Ignacio Cirac and Peter Zoller proposed a machine with
[one trapped ion for each qubit](https://arxiv.org/abs/1904.04178). It needed an entangling gate, an operation that links two
qubits so that the state of one depends on the other. In the same year such a gate was
[shown inside one ion](https://arxiv.org/abs/1904.04178), between its inner state and its motion. In 1998 came a gate
[between two ions](https://arxiv.org/abs/1904.04178).

 Researchers at MIT Lincoln Laboratory, looking back in 2019,
judged that trapped ions had
[in essence met every requirement by 2004](https://arxiv.org/abs/1904.04178). Then they gave the other half of the story. In
2019 the largest number of ions that anyone had under full control was
[still 20](https://arxiv.org/abs/1904.04178).

Identical parts alone, it seems, were not enough. Ions that share a trap bring a difficulty of their own. In one long chain,
[the chain's vibrations crowd together](https://arxiv.org/abs/2305.03828) as it grows, and it gets harder to pick out a single
ion. An atom comes with its properties settled. It does not come with a place to stand, a wire or an address. Those have to be
made, and the story will return to them.

## Drawn: a circuit that behaves like an atom

The other path began with a question. Could quantum behavior appear in [a circuit taken as a whole](https://arxiv.org/abs/2005.12667), and not just in one particle? In the mid-1980s physicists looked for two signs of it: a slip through an energy barrier, called tunneling, and separate energy levels like those of an atom.

The part to know here is the Josephson junction:
[two superconductors with about 1 nanometer of insulator between them](https://arxiv.org/abs/cond-mat/0411174), as a review
from 2004, a preprint, describes it. A superconductor is a metal that carries current without resistance when it is cold, and a
nanometer (nm) is a millionth of a millimeter. Experiments on junctions found both signs in 1985, [the tunneling before the levels](https://arxiv.org/abs/2005.12667). The three physicists behind that work, John
Clarke, Michel Devoret and John Martinis,
[received the Nobel Prize in Physics for 2025](https://arxiv.org/abs/2606.02770), as a 2026 preprint recounts.

A circuit with levels is not yet a qubit. A plain resonator, a circuit that rings at one frequency, has levels too, but they are
[evenly spaced](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md). A
pulse that drives one step then [drives the others as well](https://arxiv.org/abs/1904.06560). The junction
[makes the steps uneven](https://arxiv.org/abs/1904.06560), and a pulse can pick out one of them. A junction, in short, lets
an engineer draw something with a ladder of its own.

In 1999 Yasunobu Nakamura and colleagues at NEC in Japan drove such a circuit. Their "Cooper-pair box" was
[a strip of aluminum 700 nm long, 50 nm wide and 15 nm thick](https://arxiv.org/abs/cond-mat/9904003), and its state was the
number of electron pairs on it. A short voltage pulse made the state
[swing back and forth](https://arxiv.org/abs/cond-mat/9904003), and they could follow the swing for
[about 2 nanoseconds](https://arxiv.org/abs/cond-mat/9904003), or billionths of a second.
[Slowly drifting stray charge](https://arxiv.org/abs/cond-mat/9904003) blurred the signal.

Here is the first cost of drawing. The circuit feels charges that nobody drew. A
French group found a partial cure. It ran its circuit at a bias point, a steady setting, where
[small charge noise has no first-order effect](https://arxiv.org/abs/cond-mat/0411174). There a state could last
[microseconds in place of nanoseconds](https://arxiv.org/abs/cond-mat/0703002). But a large jump in charge could
[push the circuit off that point](https://arxiv.org/abs/cond-mat/0703002), and then the bias had to be set again.

The lasting cure was a change to the drawing. In 2007 the transmon added
[a large capacitor across the junction](https://arxiv.org/abs/cond-mat/0703002). A capacitor stores charge, and this one makes
the circuit's sensitivity to stray charge
[fall exponentially](https://arxiv.org/abs/cond-mat/0703002), while the unevenness of the steps
[shrinks much more gently](https://arxiv.org/abs/cond-mat/0703002). The transmon needs
[no separate charge electrode and no tuning to a special point](https://arxiv.org/abs/cond-mat/0703002). It pays in speed, since
a pulse has to be [long enough to drive one step and leave the next alone](https://arxiv.org/abs/cond-mat/0703002).

![Two simplified circuits. On the left, the Cooper-pair box: a junction, drawn as a pink square with a cross, joined to a small capacitor and a charge bias. On the right, the transmon: the same junction with a large yellow capacitor across it and no charge bias.](../visuals/01-lesson-box-to-transmon.svg)

*Look at what was added and what was taken away: one large capacitor came in, and the charge bias went out. The drawing is not to scale. Source: [the transmon paper of 2007](https://arxiv.org/abs/cond-mat/0703002).*

In 2008 came a result that matters for this story. A Yale group reported a model that
[predicted the lifetimes of seven transmons](https://arxiv.org/abs/0803.4490), although those lifetimes were spread over a
hundredfold range. A guess: this counted as much as any gain in lifetime, because what can be predicted can be designed. By 2020,
according to a review published the year after,
[no other superconducting qubit was in wider use](https://arxiv.org/abs/2005.12667).

## Drawn alike, made different

An atom has no tolerance. A junction has one, and it is hard to hold.

The usual junction is [oxidized aluminum](https://arxiv.org/abs/2106.05919). A little oxygen is let onto fresh metal, a skin of
oxide forms, and [more metal goes on top](https://arxiv.org/abs/2403.01312). Two things then set the critical current, the
largest current that the junction carries without resistance:
[its area and the thickness of the oxide](https://arxiv.org/abs/2009.00781). Thickness is the harder one. The junction's
resistance [rises exponentially with it](https://arxiv.org/abs/2106.05919), and the oxide is
[thicker where two grains of the metal meet](https://arxiv.org/abs/2106.05919). The designer draws the area. The oxygen and the
grains have a say in the rest.

How far do the results scatter? The best process that these notes found, from Berkeley in 2020, had a spread in critical
current of [1.8% on average within a square centimeter](https://arxiv.org/abs/1909.09165), counted as one standard deviation and inferred from measurements at room
temperature on test wafers. When the same recipe was used for real chips of eight qubits, the spread across the wafer was
[6.9%](https://arxiv.org/abs/1909.09165). IBM gave [2 to 4%](https://arxiv.org/abs/2012.08475) in resistance as typical in 2020, but its paper calls this only a "variation". The frequency of the qubit moves by
[about half of such a percentage](../detailed/04-materials-process-and-yield.md).

That sounds small. For the example worked out in these notes, a transmon that has to land within 50 megahertz (MHz, millions
of cycles a second) of its target near 5.2 gigahertz, the junction has to be right to about 1.8%. If the spread is also 1.8%,
some 68% of junctions fit. For all eight qubits of a small chip to fit, the chance is about 5%. These are calculations for
these notes, and they assume that errors are random and independent.

![A bell curve with its peak at the target value. The middle part, from 1.8 percent below to 1.8 percent above, is yellow and marked 68 percent fit. The outer parts are pink and marked too low and too high.](../visuals/04-lesson-spread.svg)

*Look at the pink parts: even with the best spread found for these notes, about a third of the junctions miss. The percentages are calculations for these notes and assume random, independent errors. Source for the spread of 1.8%: [Berkeley, 2020](https://arxiv.org/abs/1909.09165).*

Why does a miss matter, if every qubit can be measured and driven at whatever frequency it has? The gaps between
neighbors are [critical for two-qubit gates](https://arxiv.org/abs/2608.27789), as a 2026 preprint from the company Rigetti
puts it. In a layout with fixed frequencies, some combinations of neighbors collide, which means that a signal meant for one step [also drives another step close to it](https://arxiv.org/abs/2112.01634). IBM simulated this for chips of 23 qubits.
With the spread it had before any correction,
[only 0.1% of the chips](https://arxiv.org/abs/2009.00781) would have been free of collisions.

The remedy is old and practical: make the part a little wrong on purpose, measure it, and adjust it. IBM heats junctions one at
a time with a laser. The resistance [can only be raised](https://arxiv.org/abs/2009.00781), and so it is made low to begin with.
By the company's account, the resistance of [349 of 390 qubits](https://arxiv.org/abs/2012.08475) ended within 0.3% of its target, measured at room temperature. Rigetti
[applies alternating voltage pulses](https://arxiv.org/abs/2407.06425) for the same purpose. By its account, the scatter in
frequency was [93.5 MHz](https://arxiv.org/abs/2407.06425) on chips that were not trimmed and
[18.4 MHz](https://arxiv.org/abs/2407.06425) on three trimmed chips of nine qubits, once the offset common to each chip is
taken out.

Even then the drawing does not fully decide the outcome. On a Rigetti processor with 36 qubits, the company reports, the
frequencies missed the design by
[132 MHz on average](https://arxiv.org/abs/2608.27789). The miss was largely shared, and the gaps between neighbors were off by
only [1 MHz on average, with a spread of 32 MHz](https://arxiv.org/abs/2608.27789). For the gaps between drawn qubits, being wrong together
is much better than being wrong apart.

## The found atom needs a drawing after all

Return to the ions, which had the opposite problem. The qubit was perfect and the house was not.

Early on, a trap was [built from normally machined pieces](https://arxiv.org/abs/1904.04178). The step toward a chip was to
[lay all the electrodes flat on one surface](https://arxiv.org/abs/1904.04178), chiefly
[so that traps could spread in two dimensions](https://arxiv.org/abs/1904.04178). The US standards institute NIST claimed a first in January 2006: [atomic ions held steadily by a flat trap](https://arxiv.org/abs/quant-ph/0601173). They floated [about 40 micrometers above its gold surface](https://arxiv.org/abs/quant-ph/0601173). A micrometer is a thousandth of a millimeter.

An ion in such a trap has a layout around it. Fixed voltages alone cannot hold it, since it
[can always escape in some direction](https://arxiv.org/abs/1904.04178). So the chip carries long strips, the rf rails, whose
radio-frequency field pushes the ion, on average, toward a line above the surface. Shorter electrodes with slowly changing voltages place the
ions along that line and move them.

![A gray chip with two long yellow strips, the rf rails. Seven blue circles, the ions, float in a row above a dark slot between them. White rectangles, the control electrodes, stand above and below, with dashed lines for wiring under the surface, and a pink laser beam crosses the row.](../visuals/05-lesson-ion-trap.svg)

*Look at the blue circles: they are the only qubits here, and nobody drew them. Everything else is layout. The picture joins features of several traps and is not to scale. Sources: [the 2019 review from MIT Lincoln Laboratory](https://arxiv.org/abs/1904.04178) and [Sandia's trap manual](https://arxiv.org/abs/2009.02398).*

The manual for two traps from Sandia, a US national laboratory, is a preprint of 2020, and it reads like a data sheet. By the
laboratory's own figures the chip has [six levels of metal](https://arxiv.org/abs/2009.02398) and takes
[94 control voltages](https://arxiv.org/abs/2009.02398), on a package with 100 signal connections. There are fewer pins than
electrodes, and [some electrodes share a voltage](https://arxiv.org/abs/2009.02398). A chip designer would feel at home.

And with the drawing came the troubles of drawn things. The closer an ion sits to the metal, the more stiffly the
same voltage [holds it](https://arxiv.org/abs/1904.04178), but the electrical noise of the metal also [heats it much more](https://arxiv.org/abs/1904.04178). Because of this, designers up to 2019 [did not go below a few tens of micrometers](https://arxiv.org/abs/1904.04178). The ion has no manufacturing tolerance. The metal
under it does.

What a layout offers is a way to hold more ions. Instead of one long chain, a machine can keep
[short groups of ions and move them between zones](https://arxiv.org/abs/2305.03828). The company Quantinuum reports
[32 qubits](https://arxiv.org/abs/2305.03828) at the start for its H2 machine of 2023, and
[98](https://arxiv.org/abs/2511.05465) for Helios in November 2025. By its own figures, Helios has
[1,228 electrodes but only 273 separate signals](https://arxiv.org/abs/2511.05465), which is
[2.8 for each qubit](https://arxiv.org/abs/2511.05465). For its H1 machine the figure is
[9.9](https://arxiv.org/abs/2511.05465).

One detail shows how far the two paths can mix. The company Oxford Ionics runs its gates with
[a current in the trap itself](https://arxiv.org/abs/2407.07694). A single conductor
[carries the drive for the whole chip](https://arxiv.org/abs/2407.07694), and small local voltages
[shift each ion to where the field is weaker or stronger](https://arxiv.org/abs/2407.07694). Here a found qubit is tuned by
moving it. A drawn one stays where it was drawn.

## Atoms with a layout made of light

Atoms without a charge take the found path further still. They, too, are
[identical by nature](https://arxiv.org/abs/2608.05010), as a review of 2026, a preprint, points out. They keep their state
[for a very long time](https://arxiv.org/abs/quant-ph/0004038). There is a drawback: it is
[hard to get two of them to interact](https://arxiv.org/abs/quant-ph/0004038) on command.

In 2000 Dieter Jaksch and colleagues proposed a way. For a moment the atoms are lifted to
[Rydberg states](https://arxiv.org/abs/quant-ph/0004038), highly excited states in which they act on each other as electric
dipoles, with a positive and a negative end. When two atoms are close enough,
[only one of them can be lifted](https://arxiv.org/abs/1009.2267), and a gate can be built on that. Researchers [in Wisconsin and, separately, in France](https://arxiv.org/abs/2608.05010) observed this with a pair of atoms in 2009.

What about a place to stand? With no charge there is nothing for an electrode to hold. The atoms sit instead in optical
tweezers, tightly focused laser beams that each keep one atom at the bright center. The layout is a pattern of light. A panel of
pixels, called a spatial light modulator,
[shapes one laser beam into many spots](https://arxiv.org/abs/2312.03982). It is a drawing that contains no metal at all.

But found things have to be caught. A tweezer picks up an atom only
[about half the time](https://arxiv.org/abs/2608.05010). An array that is half empty, with the gaps in random places, is
not much of a layout. Around 2016 two teams learned to
[sort single atoms into arrays without gaps](https://arxiv.org/abs/2608.05010). Nor do the atoms stay:
[no trap keeps one forever](https://arxiv.org/abs/2608.05010). In 2025 an experiment
[kept more than 3,000 places filled for over two hours](https://arxiv.org/abs/2506.20660) by bringing in fresh atoms all the
time. It [ran no two-qubit gates](https://arxiv.org/abs/2506.20660).

One way to see it is that this turns the usual question about yield around. A drawn qubit that comes out wrong stays wrong,
unless it can be trimmed or tuned. An atom that is lost can be replaced by another, and the new one is the same as the old.

In the processor that a Harvard group reported in 2023 with the company QuEra, movement takes the place of wiring. The machine
is divided into [zones for storage, gates and reading](https://arxiv.org/abs/2312.03982), and atoms are carried between them.
A pair that shares a gate sits [2 micrometers apart or less](https://arxiv.org/abs/2312.03982), and pairs keep
[at least 10 micrometers](https://arxiv.org/abs/2312.03982) from one another. The gate takes
[270 nanoseconds](https://arxiv.org/abs/2312.03982). A move takes
[roughly 200 microseconds](https://arxiv.org/abs/2312.03982), some 740 times as long by a calculation for these notes, and that
leaves out picking up and setting down.

![Three dark boxes side by side. Storage holds a grid of blue dots, the waiting atoms. Gates holds six pairs of blue dots under one pink sheet of light. Reading holds yellow dots, atoms that glow for a camera. Double arrows show atoms being carried between the zones.](../visuals/05-lesson-atom-zones.svg)

*Look at the arrows: they do the work that wires do on a chip, and each trip takes roughly 200 microseconds. The number of atoms and the distances are only an illustration. Source: [the Harvard and QuEra paper of 2023](https://arxiv.org/abs/2312.03982).*

## Silicon, where the two paths cross

Two proposals can be read as attempts to have both. In 1997 Daniel Loss and DiVincenzo suggested
[single electrons in quantum dots](https://arxiv.org/abs/cond-mat/9701055), small pockets shaped by electrodes. The
qubit is the spin of the electron, a property that makes it act like a tiny magnet. The electron is found, and the pocket that
holds it is drawn.

Bruce Kane went a step closer to nature. A patent of his, with a priority date of
[September 17, 1997](https://patents.google.com/patent/US6472681B1/en), places
[single phosphorus atoms in silicon](https://patents.google.com/patent/US6472681B1/en), one in each cell, under
[metal gates on silicon oxide](https://patents.google.com/patent/US6472681B1/en). It would be nature's atom on the engineer's
grid. The chief appeal of his proposal was
[how well it seemed to fit ordinary chipmaking](https://arxiv.org/abs/1009.2267). By about 2010, though, the kind of gate that
silicon proposals like it depended on [had still not been proven](https://arxiv.org/abs/1009.2267).

Dots were studied at first mostly in
[gallium arsenide and similar compounds](https://arxiv.org/abs/1411.5760), where the nuclei of the host crystal are
themselves magnetic, [cannot be avoided](https://arxiv.org/abs/2011.13907), and blur the qubit in
[about 10 nanoseconds](https://arxiv.org/abs/2011.13907) unless something is done about it. Silicon
[can be purified](https://arxiv.org/abs/1411.5760) of such nuclei. Its [first electron-spin qubit](https://arxiv.org/abs/2011.13907) came
[in 2012](https://arxiv.org/abs/1912.09807).

Does a found electron escape the scatter of a drawn chip? Not in the tests that Intel has published. In a 2024 paper the company
reports that the voltage at which its gates turn on
[varied at random by 59 millivolts](https://arxiv.org/abs/2307.04812), one standard deviation, within a device. By its estimate, one
shared voltage would bring a median of [63% of a device's dots](https://arxiv.org/abs/2307.04812) to a single electron. The
others need settings of their own.

Even the crystal takes part. An electron in silicon has a second energy state close to the one it should be in, and the distance
between them has to be large enough. In one design, thin silicon between layers of silicon-germanium, that distance varies
from place to place. A Delft-led study explains the spread by
[the random placing of silicon and germanium atoms](https://arxiv.org/abs/2112.09606). Each of these atoms is nature's own work.
Their arrangement is chance.

It seems, then, that "found" and "drawn" are not two kinds of machine so much as two ends of a scale. What matters is which part of the qubit
is left to nature, and which part to the factory.

## What a drawing buys

After so much about scatter, it is fair to ask why anyone draws qubits. The answer is in what a drawing can do that an atom
cannot.

In 2014 a group in Santa Barbara drew its transmons as crosses, with [an arm of its own for each job: coupling, control and reading](https://arxiv.org/abs/1402.4848). Five of them stood in a row, a layout that the group described as [modular](https://arxiv.org/abs/1402.4848). An atom has no arms to assign. In 2019 Google's Sycamore went further. By the
company's description it has [142 transmons](https://arxiv.org/abs/1910.11333), of which only
[54 serve as qubits](https://arxiv.org/abs/1910.11333). The other 88
[tune the links between them](https://arxiv.org/abs/1910.11333). When qubits can be drawn, some of them can be spent on being
switches.

Drawing also buys speed, at least in the devices compared here. Google reports a two-qubit gate of
[12 nanoseconds](https://arxiv.org/abs/1910.11333) for Sycamore and
[42](https://arxiv.org/abs/2408.13687) for a chip of 105 qubits in 2024. On Helios, by Quantinuum's figures, such a gate takes
[about 70 microseconds](https://arxiv.org/abs/2511.05465). That is about 1,670 times as long as on Google's 2024 chip, by
a calculation for these notes. Found qubits are not all that slow: the gate between neutral atoms described above took
[270 nanoseconds](https://arxiv.org/abs/2312.03982).

The bill comes in two parts. One is wiring. Sycamore has
[54 microwave lines, 54 fast lines for tuning frequency and 88 lines for the couplers](https://arxiv.org/abs/1910.11333).
That makes 196, or about 3.6 for each qubit before any reading is done, by a calculation for these notes. A line for tuning
frequency is a second answer to the scatter: a qubit that can be tuned does not have to be made exactly right.

The other part is reach. A transmon stays put, and Sycamore's qubits link
[only to their nearest neighbors](https://arxiv.org/abs/1910.11333). Helios can bring together
[any two of its ions](https://arxiv.org/abs/2511.05465), and movable qubits in general can meet
[almost any partner](https://arxiv.org/abs/2608.05010). Reach takes time. The company estimates
[about 55 milliseconds](https://arxiv.org/abs/2511.05465) for one layer of gates between random pairs on Helios, and most of
that, by a calculation for these notes from parts timed on the company's simulator, goes on moving the ions. Whether speed or reach is
worth more depends on the error-correcting code, which has
[a section of its own](../detailed/07-error-correction-as-a-design-problem.md).

"Placed at will" therefore needs a footnote. The designer of a drawn qubit chooses its place once. The operator of a found one
can choose it again and again.

## Where things stand

As of December 2026, the notes behind this read show no winner between the two, and the plans on each side look like attempts
to get what the other already has.

On the drawn side the work is to make parts more alike. The research center imec replaced two laboratory steps with
[deposition and etching over a whole 300 mm wafer](https://arxiv.org/abs/2403.01312), closer to the way ordinary chips are wired. In its 2024
paper [393 of 400 qubits on one wafer](https://doi.org/10.1038/s41586-024-07941-9)
worked; the earlier [arXiv version](https://arxiv.org/abs/2403.01312) says 394. But working is not the same as matching: this is the process with the spread of 5 to
7% from the start of this read. Imec traces
[about half of the spread in resistance](https://arxiv.org/abs/2403.01312) to a trend from the center of the wafer to its edge.

On the found side the work is to hold and steer more of them. Caltech has shown an array with
[about 12,000 sites, more than 6,100 of them holding an atom](https://arxiv.org/abs/2403.12021), although that experiment
[did not show two-qubit gates](https://arxiv.org/abs/2403.12021). Oxford Ionics has a plan for
[10,000 ion qubits on a chip of about 3.5 by 3.5 centimeters](https://arxiv.org/abs/2407.07694). The trap in the same paper has
[seven zones](https://arxiv.org/abs/2407.07694). Plans and results are far apart here, and they should be read
separately.

Two further kinds of qubit sit at the edges of this story. One is the photon, a particle of light. It is found rather than drawn,
and the trouble is keeping it: the company PsiQuantum writes of schemes that would still work with
[about one photon in ten lost on the way](https://arxiv.org/abs/2404.17570). The other is the Majorana state, which would be
shared between the two ends of a wire and would
[by its nature resist losing its data](https://arxiv.org/abs/cond-mat/0010440). It would be something new, a drawn object with
some of an atom's indifference to its surroundings. Microsoft is building devices for it. Whether they contain such states is
disputed, and the company's own paper of 2025 said that
[more evidence than its readings was needed](https://arxiv.org/abs/2401.09549). A preprint of June 2026 from the company
nevertheless calls its newer devices topological, the term for hosting such states, although its model of the reading
[fits a state of either kind](https://arxiv.org/abs/2606.03884).

Go back to the two objects at the start. The atom was finished before anyone thought of computing with it, and
the work since then has been to build it a place. The circuit could be put anywhere from the first day, and the work since then
has been to make it come out right. On an ion chip the two meet: found qubits above, drawn metal below.

Here is a question to end on. Suppose a factory could make every junction the same, to the last atom of oxide. Would there
still be a reason to go looking for qubits in nature, or is being able to move them the better half of the bargain?

Looked up 26 December 2026; imec's printed paper on 27 December 2026.
