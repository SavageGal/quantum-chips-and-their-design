# There and back: one signal's trip to a quantum chip

A rack of electronics stands in an ordinary warm room. Next to it is a refrigerator, and at the bottom of the refrigerator, a few
hundredths of a degree above absolute zero, hangs a chip. The rack sends the chip a pulse of microwaves. A little later something
comes back: about two millionths of a billionth of a watt, by a calculation for these notes. From that whisper the rack has to
decide whether the chip said 0 or 1.

This read follows the signal on the whole trip, down through the cold, across the chip, up again, and into the computer that decides
what to do next. The way down and the way up turn out to be opposites. On the way down, nearly all of the signal is thrown away on
purpose. On the way up, every bit of it counts.

The chip here holds superconducting qubits. A qubit is the basic part of a quantum computer, and in this kind it is
[a circuit kept so cold that only its lowest energy levels matter](../detailed/02-designing-the-circuit.md). Two of those levels serve
as 0 and 1.

Two warnings before the trip starts.

- **It is a composite.** No single machine supplied all the numbers. They come from laboratories and companies that measured
  different equipment in different years, and some are calculations for these notes, which nobody has measured. The text says each
  time whose number it is, and a table near the end sorts them.
- **Two kinds of pulse make the trip.** A drive pulse changes the qubit. A probe pulse asks what state it is in, and only the probe
  brings back the answer. The power figures on the way down are for a drive pulse. The figures on the way up are for a reply to a probe.

Much is left out. The full sections cover [the refrigerator and the electronics](../detailed/06-package-cryostat-control-and-calibration.md),
[the circuit](../detailed/02-designing-the-circuit.md) and [error correction](../detailed/07-error-correction-as-a-design-problem.md).

![A map of the trip in four bands: room temperature, 4 kelvin, 100 millikelvin and 20 millikelvin. On the left a yellow line leads from the rack down through three attenuators to the chip. On the right a blue line leads back up through two circulators, an amplifier in the coldest band and another at 4 kelvin.](../visuals/06-lesson-signal-chain.svg)

*Look at the two sides: the yellow way down has only parts that weaken the signal, and the blue way up has two that strengthen it. Nothing is to scale, and several plates and parts are left out. Sources: [a practical guide to superconducting qubits](https://arxiv.org/abs/2106.06173) and [ETH Zurich's study of its refrigerator](https://arxiv.org/abs/1806.07862).*

## The warm end

The pulse begins as a list of numbers. A converter turns the list into a voltage that changes with time. A practical guide from 2021
says that commercial systems offer
[at least 0.5 to 1 billion samples per second, typically with 16 bits](https://arxiv.org/abs/2106.06173) for each sample. That is a
finer resolution [than good pulses need](https://arxiv.org/abs/2106.06173).

The qubit listens at a much higher frequency, around 5 GHz in the examples below, or five billion cycles a second. The classic answer
is to make the pulse at a low frequency, [typically 50 to 100 MHz](https://arxiv.org/abs/2106.06173), and to shift it up with a
circuit called an IQ mixer. Mixers have faults, though. Some of the steady tone that does the shifting, the carrier, leaks through.
At the far end that leak can
[drive the qubit all the time, shift its frequency or warm it](https://arxiv.org/abs/2106.06173), so it has to be tuned out. Some
newer systems leave the mixer out. The open design QubiC makes its pulses
[directly, up to 10 GHz](https://arxiv.org/abs/2309.17233).

One pulse needs one line, and a processor needs many. Google describes the system around its 2019 chip as
[54 microwave drives, 54 flux lines for qubits, 88 lines for couplers and 9 readout signals](https://arxiv.org/abs/1910.11333). A flux
line carries a current whose magnetic field tunes a circuit, and a coupler is a circuit that links two qubits. The 9 readout
signals are the ones that ask questions. By a calculation for these notes, that is 3.8 control and readout signals for each qubit,
before the return lines are counted.

The signal in this story leaves the rack through a coaxial cable, a wire with a metal shield around it.

## Down the stairs

Inside the refrigerator, metal plates hang one below another, and the temperature drops from plate to plate. The lowest and coldest is called the mixing chamber. In
commercial machines it reaches [about 10 mK](https://arxiv.org/abs/2012.01438), a hundredth of a degree above absolute zero.

Why so cold? A photon is the smallest packet of energy that a microwave signal can carry. At 5 GHz it has the energy that goes with a
temperature of [about 240 mK](https://arxiv.org/abs/2012.01438). At 10 mK, far below that, there is too little heat to lift the qubit out of its lowest state.

The cable spoils this. It connects a chip near absolute zero to a warm room, and a warm room is noisy. At room temperature, any
ordinary 50 ohm resistor gives off thermal noise, and the cable carries that noise down together with the pulse. By a calculation for
these notes, it amounts to an average of 1,250 photons at 5 GHz.

So the noise has to be stopped, and the pulse has to get through. Yet both come down the same wire, at the same frequency. How can they
be told apart?

They cannot, and the wiring does not try. It weakens both. The part that does this is an attenuator, which turns most of a
signal into heat. Engineers count in decibels, or dB: a loss of 20 dB leaves a hundredth of the power. A board designer would see that as signal thrown away. In a refrigerator the same part does the work of a filter. The pulse is simply sent strong enough to survive the cut, and the noise from the
warm room is not.

There is a catch. An attenuator is a resistor too, and
[it adds the noise of its own temperature](../detailed/06-package-cryostat-control-and-calibration.md). A warm one would replace the
noise it had just removed. It therefore has to be cold.

The next numbers are a calculation for these notes, with three attenuators of 20 dB. Each is assumed to be as cold as its plate, and
losses in the cables are left out.

- After the attenuator at 4 K, 28.5 photons of noise are left. More than half of them come from the attenuator itself.
- After the one at 100 mK, 0.38 photon is left.
- After the one at 20 mK, 0.004 photon is left.

![Four boxes go down like stairs. The first, at room temperature, says 1,250 photons. After 20 decibels at 4 kelvin the next says 28.5, after 20 decibels at 100 millikelvin 0.38, and after 20 decibels at 20 millikelvin 0.004.](../visuals/06-lesson-noise-steps.svg)

*Look at the last box: less than a hundredth of a photon is left. This is average noise at 5 GHz, calculated for these notes and not measured, and the height of the stairs is only an illustration. Source for the choice of 20, 20 and 20 dB: [ETH Zurich, 2019](https://arxiv.org/abs/1806.07862).*

ETH Zurich, which studied the wiring of a commercial refrigerator, chose the same three steps. It calculated
[0.0024 photon at 6 GHz](https://arxiv.org/abs/1806.07862) with its own, colder plates, and about 0.001 once some 9 dB of loss in the
cable is counted.

The practical guide describes a different habit as usual:
[20 dB at 4 K and 20 dB at 20 mK, plus whatever the cables lose](https://arxiv.org/abs/2106.06173). It says that this keeps the noise
below a thousandth of a photon. The calculation for these notes does not agree. Without the middle attenuator it gives 0.29 photon,
and the cables and filters below 4 K would have to lose about 25 dB more to reach the guide's figure. The difference is left open here.

Real qubits stay warmer than their plate. A group at MIT quotes
[an effective temperature of 35 mK](https://arxiv.org/abs/2012.01438) as something that has been achieved. At 5 GHz, that means a qubit is found
in its upper state [0.1% of the time](https://arxiv.org/abs/2012.01438).

## What the pulse leaves behind

The guide takes [about 60 dB](https://arxiv.org/abs/2106.06173) as the typical total loss on the way down. One millionth of the
power arrives. The rest turns into heat inside the refrigerator, and that heat must be pumped out again.

Its example is a drive of [-66 dBm at the qubit](https://arxiv.org/abs/2106.06173). The unit dBm measures power against one
milliwatt: 0 dBm is one milliwatt, and every step of 10 down is a tenth of what was there before. With 60 dB on the way, the pulse must start at
[about -6 dBm](https://arxiv.org/abs/2106.06173), a quarter of a milliwatt.

Where does it go? If the attenuators do all the cutting, a calculation for these notes gives these peaks while the pulse is on:

- 0.25 mW at 4 K.
- 2.5 µW at 100 mK, where 1 µW is a thousandth of a milliwatt.
- 25 nW at 20 mK, where 1 nW is a thousandth of a microwatt.

The colder the plate, the smaller the gift, and that is the point of the arrangement. A refrigerator is strong at the top and very
weak at the bottom. ETH's could remove [1.5 W at 4.2 K](https://arxiv.org/abs/1806.07862), but only
[19 µW at 20 mK](https://arxiv.org/abs/1806.07862).

Suppose someone moved the middle attenuator to the coldest plate, 40 dB in one place. The noise would even improve a little, from
0.004 to 0.003 photon. The price is heat: 2.5 µW at the coldest plate for every driven qubit, as long as its pulse lasts. Pulses are not on all the time, and with [ETH's figures for the average](https://arxiv.org/abs/1806.07862) it comes to about 0.16 µW. With fifty qubits, that uses up 8 µW out of 19. All of this is again a calculation for these notes, and it shows why the loss is spread over the plates.

The cable brings heat even when no pulse is on it, since metal conducts. By ETH's measurements, one steel drive cable leaks
[0.4 µW into the plate just above the coldest one](https://arxiv.org/abs/1806.07862), and that plate can remove
[200 µW at 140 mK](https://arxiv.org/abs/1806.07862). By a calculation for these notes, 500 such cables would leave the plate no room. The measured
heat is uncertain by about half or more, so this is a rough size and not a limit to build by. It will return at the end.

## The last few millimeters

The pulse is now at the coldest plate, a million times weaker than when it left. Before it reaches the qubit it has to pass through a
metal box, the package. The box has [three jobs](https://arxiv.org/abs/2012.01438): it keeps outside noise away, carries lines in and
out, and takes heat away. The numbers here come from a package with 24 ports that MIT described in 2021.

The last piece of the way may be a wire bond, a thin wire from the package to the chip. At 1 mm long it has
[about 1 nH of inductance](https://arxiv.org/abs/2012.01438), which is enough to disturb a line matched to 50 ohms. It takes
[about five of them side by side](https://arxiv.org/abs/2012.01438) to come near a match.

Signals can also go astray here. In MIT's simulation, with no bonds to ground between the signal bonds, crosstalk between
neighbors [peaked at -8 dB](https://arxiv.org/abs/2012.01438) near 5.5 GHz. That is about a sixth of the power, heard by the wrong
line. With four ground bonds in between it
[stayed below -40 dB up to 8 GHz](https://arxiv.org/abs/2012.01438), less than a ten-thousandth.

The box has one more trick to play. Like a bell, a closed metal box has frequencies of its own, and the silicon under the circuit has them too. Such a resonance can drain a qubit [from several gigahertz away](../detailed/06-package-cryostat-control-and-calibration.md). A silicon chip of 10 by 10 mm has its
lowest one at [6.20 GHz](https://arxiv.org/abs/2012.01438), too low for a qubit at 5 GHz. The advice of the MIT authors is to take the highest qubit frequency, double it, and [let neither box nor chip ring below that](https://arxiv.org/abs/2012.01438).

## At the qubit: a push, then a question

At last the pulse meets the qubit. The most common superconducting kind, by a review published in 2021, is
[the transmon](https://arxiv.org/abs/2005.12667). It is a large capacitor across a Josephson junction, which is a thin barrier between two
superconductors, metals that carry current without resistance when cold.

A drive pulse comes in through [a small coupling capacitor](https://arxiv.org/abs/1904.06560). It is small on purpose. A line that can push
the qubit easily can also drain it, so the link has to be
[too weak to shorten the qubit's life](https://arxiv.org/abs/2005.12667), and more power makes up for the weak link. The height and
length of the pulse set [how far the qubit's state turns](https://arxiv.org/abs/2005.12667). A turn of the right size takes 0 to 1.
Google reports [25 ns](https://arxiv.org/abs/2408.13687) for operations on one qubit in its 105-qubit chip, where 1 ns is a billionth of a
second.

That was the push. Nothing useful has come back yet. To learn the state, the rack sends the second pulse, the probe.

The probe does not touch the qubit directly. Beside the qubit sits a readout resonator, a small circuit that rings at its own
frequency, away from the qubit's. The two are coupled, and the qubit's state
[shifts the resonator's frequency](https://arxiv.org/abs/1904.06560) slightly, one way for 0 and the other way for 1. The probe is a
weak tone near the resonator. Whether it bounces off the resonator or passes through, it comes back with [the qubit's state written into its phase](https://arxiv.org/abs/2005.12667). Phase is the timing of a wave's peaks, so the answer
can be read from when they arrive.

![A simplified circuit. In the middle, in yellow, is the transmon: two junctions in a loop and a capacitor. The drive line reaches it from the left through a small capacitor. Above it is the readout resonator, which leads through a box, the Purcell filter, to a line marked probe in, reply out.](../visuals/02-lesson-one-transmon.svg)

*Look at the two ways in: the drive line on the left pushes the qubit, and the probe line at the top only meets the resonator above it. The flux line, the coupler and the next qubit are not needed for this story. Not to scale, and not a layout. Sources: [a guide to superconducting qubits](https://arxiv.org/abs/1904.06560) and [a 2021 review](https://arxiv.org/abs/2005.12667).*

Why not ask louder? The reply would be easier to hear. But the question can disturb what it asks about. A 2021 review says that
unwanted jumps of the qubit are often seen with
[as few as 1 to 10 photons](https://arxiv.org/abs/2005.12667) in the resonator. Why not listen for longer, then? Because the qubit decays, and no answer is left after that, a reading has to be [much shorter than the qubit's life](https://arxiv.org/abs/1904.06560).

A chip from ETH Zurich, published in 2017, shows how tight this is. (It is not the refrigerator study used above, although it comes
from the same university.) Its resonator worked at [4.754 GHz](https://arxiv.org/abs/1701.06933) and held
[about 2.5 photons](https://arxiv.org/abs/1701.06933) during a reading. The qubit lived
[7.6 µs](https://arxiv.org/abs/1701.06933), where 1 µs is a millionth of a second. The reading reached a fidelity, a score for how reliable the answer is, of
[98.25% in 48 ns and 99.2% in 88 ns](https://arxiv.org/abs/1701.06933).

To answer that fast, a resonator must empty fast, and that opens a leak. The qubit can lose its own energy through the resonator and
out along the line. By an estimate for these notes, ETH's qubit would have lived only about 0.24 µs behind a plain resonator. The
chip has a Purcell filter, a circuit that is
[open to the line at the resonator's frequency and nearly closed at the qubit's](https://arxiv.org/abs/1904.06560). The answer gets out, and
the qubit's energy mostly stays in.

## The faintest point

The reply now leaves the chip. How much of it is there?

ETH's published values are enough for a calculation. The resonator holds 2.5 photons on average. It empties at a rate given by its linewidth,
[37.5 MHz](https://arxiv.org/abs/1701.06933), and each photon carries a fixed energy. The product is 1.9 × 10⁻¹⁵ W, or about -117
dBm. The sum was made for these notes. It assumes a steady signal that all leaves by the right port, before any loss.

This is the turning point of the trip. From here on everything is about not losing the reply, and an attenuator would now do
harm, since [it would weaken the reply too](../detailed/06-package-cryostat-control-and-calibration.md). But the way up leads to
amplifiers, and amplifiers are noisy. What keeps their noise from running down the same line to the chip?

The answer is a one-way part, the circulator. It lets a signal pass in one direction and
[blocks about 20 dB in the other](https://arxiv.org/abs/2106.06173). The usual path in the practical guide has two of them. They
cost [0.3 dB, after less than 2 dB in filters and cable](https://arxiv.org/abs/2106.06173).

That sounds small, but here it is painful. By a calculation for these notes, a loss of 2.3 dB means that only 59% of the reply gets
through to the first amplifier. No later amplifier
[can repair that](../detailed/06-package-cryostat-control-and-calibration.md).

## The first amplifier decides

After the circulators, still on the coldest plate, the reply reaches a parametric amplifier. It draws its energy from a strong extra
tone, the pump, instead of from a direct supply, and it makes the signal
[about 20 dB stronger](https://arxiv.org/abs/2106.06173), or a hundred times. A second amplifier follows at 4 K. It is a low-noise
transistor amplifier, known as a HEMT, and it adds
[30 to 40 dB](https://arxiv.org/abs/2005.12667). At room temperature there is more gain, and then a mixer or a converter.

Why two kinds? Quantum physics sets a floor. An amplifier that keeps both phases of a signal, the two parts that together describe its height and
timing, [must add half a photon of noise](https://arxiv.org/abs/2106.06173). A good transistor amplifier has a noise temperature, a way to state its own noise, of
[about 2 K](https://arxiv.org/abs/1904.06560), which is 8.3 photons at 5 GHz by a calculation for these notes. With such an amplifier
in the lead, the whole system is generally
[too noisy to tell 0 from 1 in one try](https://arxiv.org/abs/1904.06560).

The order saves the day. A receiver is [about as noisy as its first amplifier, provided that this one amplifies enough to drown out what the next one adds](https://arxiv.org/abs/1904.06560). Once the reply has
been made a hundred times stronger, the transistor's 8.3 photons matter much less. Here is the sum for one chain, calculated for
these notes. The first amplifier is taken as ideal, and 3 dB of loss is assumed between the two:

- Seen from the first amplifier, the noise of the second shrinks to 0.17 photon.
- The whole chain does half as well as a perfect amplifier of this kind with no loss.
- Without the first amplifier it would reach 0.03, or 3%.

Most of what this chain loses goes on the short stretch before the first amplifier. Real chains vary. The guide gives [0.1 to 0.6](https://arxiv.org/abs/2106.06173) as what good ones reach, on a stricter
scale, where the example would score 0.25. It also warns that papers use different scales.

What does the first amplifier buy in practice? The US standards institute NIST read the same eight-qubit chip twice, once with the
transistor amplifier first in line and once with a traveling-wave amplifier in front of it. That is a parametric amplifier with
its gain spread along a long line. One of the eight qubits was read correctly [96.2% of the time without it and 97.8% with it](https://arxiv.org/abs/2501.01185).

The reply can also be too strong, odd as that sounds. An amplifier measured in 2014 began to give way at
[about -107 dBm](https://arxiv.org/abs/1401.0257). Lines are shared, and
[six qubits on one readout line](https://arxiv.org/abs/1910.11333) is what Google's 2019 chip used. Six replies like ETH's would average
about -109.5 dBm together, by a calculation for these notes. That is only 2.5 dB short of the limit, and when their peaks line up they go
over it.

When a new chip is brought up, the order of work listed for these notes starts at this end of the trip, with
[tuning the parametric amplifiers](https://arxiv.org/abs/1910.11333), a step taken from Google's 2019 work. It gives a usable reply,
and the other steps need one.

## From a wave to a verdict

The reply is back in the warm room, strong enough for ordinary electronics. A converter turns it into numbers again, and the rack compares it with a
threshold: this side is 0, that side is 1. The trip is over, and a wave has become one bit.

The bit can be wrong, and it is wrong more often in company. On Google's 2019 chip the median error for reading a 0 rose from
[0.97% to 1.8%](https://arxiv.org/abs/1910.11333) when all the qubits were read together. For a 1 it rose from
[4.5% to 5.1%](https://arxiv.org/abs/1910.11333).

And the others have to wait. While some qubits are being read, their neighbors sit idle and slowly lose what they hold. Google
published an error budget for a later chip with 72 qubits, from its own measurements and a simulation. In it,
[errors in reading made up 11%](https://arxiv.org/abs/2408.13687), and
[qubits idling while others were read and reset made up 20%](https://arxiv.org/abs/2408.13687). In that budget, the waiting cost more
than the wrong answers.

## The part that decides

For a single experiment the story could end with the bit. A useful quantum computer will need it for something. Its qubits make too many
errors, and an error-correcting code spreads one protected qubit, the logical qubit, over many physical ones. Some of those, the check
qubits, are read again and again. Each answer says whether something nearby seems to have gone wrong. One round of all the checks
is a cycle.

Google reports a cycle of [1.1 µs](https://arxiv.org/abs/2408.13687) for its own chip. The distance of a code is its size, and the
code of distance 7 that Google ran has 48 checks. By a calculation for these notes, 48 faint replies must therefore be turned into bits every
1.1 µs, which makes 44 million bits per second for one logical qubit.

An ordinary computer, the decoder, works out from these bits what probably happened. It has to meet two demands, and they are easy to mix up.

The first is pace. The decoder has to deal with checks at least as fast as they arrive. If it does not, the unread results pile up,
and [the computation can become exponentially slower](https://arxiv.org/abs/2408.13687).

![Two pairs of rows along a line of time. In the first pair, five check results are each followed by a decoding job a little shorter than a cycle, so the decoder keeps up. In the second pair each job is longer than a cycle, and after five cycles the decoder is still working on the third.](../visuals/07-lesson-backlog.svg)

*Look at the pink boxes in the lower pair: each is only a little too long, but the delay grows with every cycle. The lengths are an illustration. Source: [Google's paper on its own chips](https://arxiv.org/abs/2408.13687).*

The second is delay, the time from question to verdict. Often a late verdict does no harm. The error is written down, and [a later result is read with its sign reversed](https://arxiv.org/abs/1208.0928). But with some operations, [the choice of the next pulse depends on the verdict](../detailed/07-error-correction-as-a-design-problem.md). For
those, the trip becomes a loop: down, up, decide, and down again.

How fast is the loop? Three reports give an idea. They measured different things, so they are not a ranking.

- **Google,** by its own account, ran its decoder on [a workstation](https://arxiv.org/abs/2408.13687). For a code of distance 5 it kept pace with the 1.1 µs
  cycles, with an average delay of [63 µs](https://arxiv.org/abs/2408.13687). The verdicts were
  [not fed back to the chip](https://arxiv.org/abs/2408.13687).
- **Riverlane and Rigetti** put the decoder on an FPGA, a chip whose logic can be rewired after it is made, inside the control system. In a
  preprint they report [9.6 µs to respond to nine rounds](https://arxiv.org/abs/2410.05202) of checks. The verdict was fed back, in a
  small test on 8 qubits and not on a full logical qubit.
- **A group in Shenzhen** also used an FPGA in the control system. Its preprint of May 2026 gives
  [550 ns for the whole loop](https://arxiv.org/abs/2605.04892), with the correction made inside a cycle of 1.25 µs. The code was a small one, of
  distance 3.

The last of these holds a surprise. Of the 550 ns, [only 124 ns were spent on decoding](https://arxiv.org/abs/2605.04892). By subtraction, 426 ns are left for everything else: taking in the signal, passing data along and the rest of the electronics. In that machine the thinking was the short
part.

Then the rack chooses the next pulse, and the trip begins again.

## Whose numbers were these?

| Stop on the trip | Figure | Whose it is |
| --- | --- | --- |
| Start | About -6 dBm for a drive pulse | [The practical guide, 2021](https://arxiv.org/abs/2106.06173) |
| Noise on the way down | 1,250, then 28.5, 0.38 and 0.004 photons | Calculated for these notes |
| Heat that the coldest plate can remove | 19 µW at 20 mK | [ETH Zurich's refrigerator, 2019](https://arxiv.org/abs/1806.07862) |
| Package | Crosstalk of -8 dB, or below -40 dB | [MIT, simulated, 2021](https://arxiv.org/abs/2012.01438) |
| Reading | About 2.5 photons, 98.25% fidelity in 48 ns | [ETH Zurich's chip, 2017](https://arxiv.org/abs/1701.06933) |
| Reply | About -117 dBm | Calculated for these notes from that chip's values |
| The chain back up | Half as good as a perfect amplifier | Calculated for these notes |
| Cycle | 1.1 µs | [Google, its own chip](https://arxiv.org/abs/2408.13687) |
| Whole loop | 550 ns, at distance 3 | [Group in Shenzhen, 2026](https://arxiv.org/abs/2605.04892) |

## Where things stand

As of December 2026, the reports behind this read show the stages of the trip on different machines, and the Shenzhen group reports a
closed loop for a small code. It seems that the next difficulty is one of number: many such trips have to run side by side.

Take one logical qubit good enough to fail once in a million cycles. By Google's own estimate it would need
[1,457 physical qubits](https://arxiv.org/abs/2408.13687). If it were wired like Google's 2019 chip, that would mean 5,965 lines, by a
calculation for these notes. The plate above the coldest one had room for about 500 steel cables, going by conduction alone and with
all the uncertainty mentioned there. If all 5,965 lines were cables of this kind, a single logical qubit would fill that room about twelve times over.

One way out is to shorten the trip and move part of the rack into the cold. The limit is again heat. A test by IBM with ordinary
transistor chips at 4 K, on real qubits, used [23 mW for each qubit](https://arxiv.org/abs/2302.11538) by its own measurement. A review from 2026 gives
[5 mW](https://arxiv.org/abs/2601.03922) as a hopeful value. With ETH's 1.5 W at that plate, this would serve about 65 qubits or
about 300, by a calculation for these notes that counts no cables and no amplifiers. The same review estimates that pulse
logic made of superconductors would need only
[1.6 µW](https://arxiv.org/abs/2601.03922) for each qubit, but that figure covers the pulses alone.

Here is a question to end on. On the way down the signal is made a million times weaker to keep the chip quiet, and on the way up
nearly every decibel is fought for. If you could move one part of the rack into the cold, which would you choose: the part that asks,
the part that listens, or the part that decides?

Looked up 26 December 2026.
