# Package, cryostat, control and calibration

**In short:** Around a superconducting quantum chip sits a system a board engineer will partly recognise: a copper box with matched lines, coaxial cables, attenuators, a chain of amplifiers and a rack of fast converters. Three things are new. The box itself can shorten the qubit's life through a resonance several gigahertz away. Every decibel of loss has a temperature, so where an attenuator sits matters as much as its value. And the settings go stale, so the machine must keep measuring itself. In our worked example a reply of about -117 dBm leaves the chip, and even a good chain delivers only half of what a perfect amplifier of its kind would.

[Section 2](02-designing-the-circuit.md) covers the readout circuit on the chip. This section starts at the edge of the chip and goes out to the rack. Decoders are left to [section 7](07-error-correction-as-a-design-problem.md).

The sources are research papers, linked to their free arXiv copies. Results that a company reports about its own machine are named as its claim. Calculations marked as ours use the numbers beside them and were not measured. A † marks a paper for which we found no journal version.

## What the package has to do

A package has [three jobs](https://arxiv.org/abs/2012.01438): keep outside noise away from the qubits, carry the control lines in and out, and take heat away. Most numbers in this part come from a 24-port package by MIT, published in 2021.

**Walls.** The chip hangs [at least 3 mm from the metal above and below](https://arxiv.org/abs/2012.01438), because the qubit's electric field drives small currents in any normal metal nearby. The choice of metal shows in the simulated limit on the lifetime of a 5 GHz qubit: [6 ms with gold plating, 20 ms with bare copper and 5.8 s with a thin film of aluminium](https://arxiv.org/abs/2012.01438), which is a superconductor when cold.

**Bonds.** A wire bond 1 mm long has [about 1 nH and a characteristic impedance near 223 ohms](https://arxiv.org/abs/2012.01438) (not its reactance: 33 ohms at 5.2 GHz, [section 3](03-layout-simulation-and-tools.md)). About five in parallel are needed to come near 50 ohms, and each extra bond helps less, because neighbouring bonds share magnetic field. Bonds to ground matter as much. In simulation, crosstalk between signal bonds [peaked at -8 dB near 5.5 GHz with no ground bonds, and stayed below -40 dB up to 8 GHz with four between signal lines](https://arxiv.org/abs/2012.01438).

**Lines.** The board inside the package uses buried striplines with fences of vias, spaced at [no more than a twentieth of a wavelength](https://arxiv.org/abs/2012.01438). Measured crosstalk stayed [below -40 dB between neighbouring lines up to 10 GHz](https://arxiv.org/abs/2012.01438).

**Modes.** Any closed metal box rings at certain frequencies, and so does the slab of silicon itself. A qubit that couples to such a **mode** leaks its energy into it even when the two are gigahertz apart.

| Structure | Lowest resonance | What it means |
| --- | --- | --- |
| Silicon chip, 5 by 5 mm | [12.41 GHz](https://arxiv.org/abs/2012.01438) | Safe for a 5 GHz qubit |
| Silicon chip, 10 by 10 mm | [6.20 GHz](https://arxiv.org/abs/2012.01438) | Too low |
| Silicon chip, 20 by 5 mm, the same area | [9.04 GHz](https://arxiv.org/abs/2012.01438) | Better, only by shape, but still under 10 GHz |
| Unused line left open in the package | [1.15 to 1.38 GHz](https://arxiv.org/abs/2012.01438) | Ground its pads |

The MIT authors advise keeping the lowest modes of box and chip [above twice the highest qubit frequency](https://arxiv.org/abs/2012.01438). For a 5 GHz qubit that is 10 GHz.

![A line of frequency with a blue mark for the qubit at 5 gigahertz and a dashed line at 10. A chip of 10 by 10 millimetres stands at 6.20 gigahertz and one of 20 by 5 at 9.04, both pink and left of the dashed line. A chip of 5 by 5 stands at 12.41, yellow and right of it.](../visuals/06-lesson-chip-modes.svg)

*The three chips of the table. They share one scale, and the positions along the line are to scale. Source: [MIT's package paper](https://arxiv.org/abs/2012.01438).*

The group also swept a probe tone and used one qubit as the sensor. It found [four modes between 11.65 and 17.18 GHz, which together would limit a qubit to 384 µs](https://arxiv.org/abs/2012.01438). A network analyser can find package modes before a chip is mounted, with the box in liquid nitrogen. But it can miss modes of the chip, and [cannot show accurately how strongly each mode couples to a qubit](https://arxiv.org/abs/2012.01438).

**Shields.** The package also needs magnetic and infrared shielding. Magnetic shields are made of [high-permeability nickel alloy or of superconductor](https://arxiv.org/abs/2106.06173).

## How heat decides the cables and attenuators

The refrigerator is a tower of plates, each colder than the one above. The coldest, the **mixing chamber**, reaches [about 10 mK](https://arxiv.org/abs/2012.01438) in commercial machines. A 5 GHz photon carries the energy of [about 240 mK](https://arxiv.org/abs/2012.01438), so at 10 mK the qubit should sit quietly in its lowest state. The cables are what spoil this. Each brings heat by conduction, and also noise: the thermal noise of a 50 ohm resistor at room temperature.

ETH Zurich measured both sides of this account in a commercial refrigerator, in a paper published in 2019. [The first three columns](https://arxiv.org/abs/1806.07862) and [the fourth](https://arxiv.org/abs/1806.07862) are its figures; the last is our own division.

| Plate | Temperature, empty | Heat it can remove | Heat conducted by one steel drive cable | Cables until that is used up |
| --- | --- | --- | --- | --- |
| 50 K | 35 K | 30 W at 45 K | 45 mW | about 670 |
| 4 K | 2.85 K | 1.5 W at 4.2 K | 1.0 mW | 1,500 |
| Still | 0.88 K | 40 mW at 1.2 K | 4 µW | 10,000 |
| Cold plate | 82 mK | 200 µW at 140 mK | 0.4 µW | 500 |
| Mixing chamber | 6 mK | 19 µW at 20 mK | 0.013 µW | about 1,500 |

The measured heat per cable is uncertain, by a fifth at 4 K and by about half or more elsewhere. On these figures the cold plate fills first, not the coldest one, though the 50 K plate is within the uncertainty. The table counts conduction only. With signals and bias currents added, ETH predicted that [50 qubits need 124 high-frequency lines and use about 30% of the power at the two coldest plates](https://arxiv.org/abs/1806.07862).

**Why attenuators.** On a board, an attenuator wastes signal. Here it is the filter. It cuts the noise from above and adds the noise of its own temperature, so it has to be cold. It [works better on a colder plate, but its heat lands there too](https://arxiv.org/abs/2106.06173). One practical guide gives [20 dB at 4 K and 20 dB at 20 mK, plus the loss of the cables](https://arxiv.org/abs/2106.06173), as the usual wiring, and says this keeps thermal photons below one in a thousand. It also takes [about 60 dB as the typical total](https://arxiv.org/abs/2106.06173).

**A noise budget, by our own calculation.** We count average noise in photons at 5 GHz, for plates at 4 K, 100 mK and 20 mK. Each attenuator is taken to be as cold as its plate. Loss in cables and filters is left out.

| Step | Calculation | Photons |
| --- | --- | --- |
| Room temperature, 300 K | thermal noise at 5 GHz | 1,250 |
| After 20 dB at 4 K | 1,250/100 + 0.99 × 16.2 | 28.5 |
| After 20 dB at 100 mK | 28.5/100 + 0.99 × 0.10 | 0.38 |
| After 20 dB at 20 mK | 0.38/100 + almost nothing | 0.004 |

![Four boxes go down like stairs. The first, at room temperature, says 1,250 photons. After 20 decibels at 4 kelvin the next says 28.5, after 20 decibels at 100 millikelvin 0.38, and after 20 decibels at 20 millikelvin 0.004.](../visuals/06-lesson-noise-steps.svg)

*The same calculation as a picture: ours, not a measurement. The heights of the stairs are only an illustration. Source for the choice of 20, 20 and 20 dB: [ETH Zurich](https://arxiv.org/abs/1806.07862).*

ETH chose the same 20, 20 and 20 dB and calculated [0.0024 photons at 6 GHz with its colder plates, or about 0.001 with some 9 dB of cable loss](https://arxiv.org/abs/1806.07862). Without the middle attenuator, which is the guide's usual wiring, our answer is 0.29 photons. By our own calculation the cables and filters below 4 K would have to lose about 25 dB more to reach the guide's one in a thousand, and ETH counts only [about 9 dB for its whole cable](https://arxiv.org/abs/1806.07862).

**The heat, by our own calculation.** The guide takes a drive of [-66 dBm at the qubit, so about -6 dBm at the top](https://arxiv.org/abs/2106.06173). We put all 60 dB in the attenuators, none in the cables, and show the peak during a pulse, not the average.

| Plate | Power arriving | Heat left there during a pulse |
| --- | --- | --- |
| 4 K | -6 dBm | 0.25 mW |
| 100 mK | -26 dBm | 2.5 µW |
| 20 mK | -46 dBm | 25 nW |

With 9 dB of cable loss on top, the source must supply more, and the plates above the coldest take up to eight times as much.

Put 40 dB on the coldest plate instead of 20, with none in the middle, and the noise improves a little, from 0.004 to 0.003 photons. But each driven qubit would then leave 2.5 µW there during a pulse. The average is lower: ETH reckons with [-78 dBm at the chip against a peak of -66: pulses are rounded, half of them are weaker, and they are on for at most a third of the time](https://arxiv.org/abs/1806.07862). That is about 16 times less, or 0.16 µW. Even so, 50 qubits would take 8 of the 19 µW the machine can remove. That is why the attenuation is spread out. Spread out, a drive line leaves under 0.002 µW at the coldest plate on average. A line with a steady current leaves more: in a bad case ETH expects [0.05 µW there from one flux line](https://arxiv.org/abs/1806.07862), about four times what the drive cable conducts.

Real qubits stay warmer than the plate. The MIT paper quotes [an effective 35 mK, or 0.1% in the excited state at 5 GHz](https://arxiv.org/abs/2012.01438), as achieved.

## How the faint reply reaches the rack

On the way out an attenuator is no help, because it would weaken the reply too. The usual path, from [the same guide](https://arxiv.org/abs/2106.06173), is:

1. Filters and cable, losing less than 2 dB.
2. Two **circulators**, which pass a signal one way and block about 20 dB the other way, for 0.3 dB of loss. They keep amplifier noise off the chip.
3. A **parametric amplifier** at the coldest plate, with about 20 dB of gain. It takes its energy from a strong pump tone instead of a direct supply.
4. One or two isolators.
5. A low-noise transistor amplifier (a **HEMT**) at 4 K, with [30 to 40 dB](https://arxiv.org/abs/2005.12667).
6. More gain and a mixer or converter at room temperature.

![Four bands: room temperature, 4 kelvin, 100 millikelvin and 20 millikelvin. On the left a yellow line leads from the rack down through three attenuators to the chip in its package. On the right a blue line leads back up through two circulators, an amplifier in the coldest band and another at 4 kelvin.](../visuals/06-lesson-signal-chain.svg)

*The way down, with the attenuators of our noise budget, and the way back up. Nothing is to scale. The 50 K plate, the still, the filters and the isolators are left out. Sources: [the practical guide](https://arxiv.org/abs/2106.06173) and [ETH Zurich](https://arxiv.org/abs/1806.07862).*

**How faint.** ETH Zurich read a qubit with [about 2.5 photons in a resonator at 4.754 GHz with a linewidth of 37.5 MHz](https://arxiv.org/abs/1701.06933). By our own calculation the power that leaves is 2.5 × 2π × 37.5 MHz × one photon's energy, or 1.9 × 10⁻¹⁵ W. That is about -117 dBm. This assumes a steady signal, all of it leaving by the output port, before any loss.

**Why the first amplifier decides.** As in any receiver, [the first stage sets the noise, and its gain hides the noise of the second](https://arxiv.org/abs/1904.06560). An amplifier that keeps both phases of a signal [must add half a photon](https://arxiv.org/abs/2106.06173). A good transistor amplifier has a noise temperature of [about 2 K](https://arxiv.org/abs/1904.06560). Used as the first stage it leaves the whole system at [7 to 10 K](https://arxiv.org/abs/1904.06560), generally too noisy to tell 0 from 1 in one try. By our own calculation that is about 29 to 42 photons at 5 GHz, although the paper prints 10 to 20.

**A worked chain, by our own calculation**, with [the usual formula for two amplifiers with losses](https://arxiv.org/abs/2005.12667):

| Item | Value |
| --- | --- |
| Loss before the first amplifier | 2.3 dB, so 59% gets through |
| First amplifier | 20 dB of gain, taken as ideal |
| Loss between amplifiers | 3 dB, our assumption |
| Second amplifier | 2 K, or 8.3 photons at 5 GHz |
| Its noise seen from the first | 8.3/(0.50 × 100) = 0.17 photon |
| Efficiency | 0.59/(1 + 0.17) = 0.50 |
| Without the first amplifier | 0.30/(1 + 8.3) = 0.03 |

Later stages are left out. An efficiency of 1 here means a perfect amplifier that keeps both phases, with no loss. On the guide's stricter scale such an amplifier reaches [at most 0.5](https://arxiv.org/abs/2106.06173), and our chain 0.25. Of the 3 dB lost, 2.3 dB go before the first amplifier, where no later gain can repair them. A chain measured in 2014 lost [2 dB in its infrared filters alone, and more in switches, circulators and connectors](https://arxiv.org/abs/1401.0257). The guide of 2021 gives [0.1 to 0.6](https://arxiv.org/abs/2106.06173) as what good chains reach, and warns that papers use different scales.

**The other limit is power.** That 2014 amplifier compressed at [about -107 dBm](https://arxiv.org/abs/1401.0257). Six replies like the one above would average about -109.5 dBm, by our own calculation, only 2.5 dB below that. When their peaks line up the total briefly reaches about -102 dBm, which is above it, even after 2.3 dB of loss on the way. Bandwidth is limited too: a resonant amplifier typically covers [10 to 50 MHz](https://arxiv.org/abs/1904.06560), though the 2014 amplifier worked over [600 MHz](https://arxiv.org/abs/1401.0257). The **travelling-wave** kind spreads the gain along a long line to relieve both limits. The US institute NIST read the same eight-qubit chip with the transistor amplifier first, then with a travelling-wave one in front, and [for one qubit the share of correct readings rose from 96.2% to 97.8%](https://arxiv.org/abs/2501.01185).

## Which electronics make the pulses

Commercial systems, says the guide, offer [at least 0.5 to 1 gigasample per second and typically 16 bits, a finer resolution than good pulses need](https://arxiv.org/abs/2106.06173). The classic method makes a pulse at a low frequency, [typically 50 to 100 MHz](https://arxiv.org/abs/2106.06173), and shifts it up with an IQ mixer. The faults of the mixer, carrier leakage and a mirror image, must be tuned out. Leaked carrier can [drive the qubit all the time, shift its frequency or warm it](https://arxiv.org/abs/2106.06173).

Google describes its 2019 system as [54 microwave drives, 54 qubit flux lines, 88 coupler lines and 9 readout signals, from 14-bit converters at 1 GS/s in four chassis](https://arxiv.org/abs/1910.11333). By our own calculation that is 3.8 control and readout signals for each qubit, before return and pump lines.

Newer systems use one chip that holds converters and programmable logic together. Two designs are open. **QubiC** makes pulses [directly up to 10 GHz, in the second Nyquist zone](https://arxiv.org/abs/2309.17233), with no mixer. **QICK** had reached [over 40 laboratories](https://arxiv.org/abs/2309.17233) by early 2024.

**What can move into the cold?** The reason to move is the cable count; the limit is heat. A 2026 review sorts the options by [the power each needs per qubit](https://arxiv.org/abs/2601.03922). The figures are from different groups and cover different functions, so compare only their size.

| Option | Where | Power per qubit |
| --- | --- | --- |
| Ordinary transistor chips, IBM's test on real qubits | 4 K | [23 mW](https://arxiv.org/abs/2302.11538), its own measurement |
| Google's 2019 cold controller chip (not its Sycamore processor), drive pulses only | 3 K | [under 2 mW](https://arxiv.org/abs/1902.10864), its own claim |
| Ordinary transistor chips, the review's hopeful value | 4 K | [5 mW](https://arxiv.org/abs/2601.03922) |
| Superconducting pulse logic, pulses only | about 3 K | [1.6 µW](https://arxiv.org/abs/2601.03922), estimate |

By our own calculation, 1.5 W at 4 K would serve about 65 qubits at 23 mW, or 300 at 5 mW, before counting any cable or amplifier. So transistor chips belong at 4 K, and must share their channels among qubits.

## In which order a new chip is brought up

Board bring-up goes from power rails to clocks to functions. This is similar, in that each step uses the one before. But at first nothing is known exactly, not even the qubit's frequency. Steps 2 to 8 are our simplified reading of [the guide's graph of calibration steps](https://arxiv.org/abs/2106.06173).

| Step | What is done | What it gives |
| --- | --- | --- |
| 1 | [Tune the parametric amplifiers](https://arxiv.org/abs/1910.11333) | A usable reply |
| 2 | [Find the readout resonator](https://arxiv.org/abs/2106.06173), then sweep its power | A shift with power shows that a working qubit is attached |
| 3 | [Hold a tone on the resonator and sweep a second one](https://arxiv.org/abs/2106.06173) | The qubit's frequency, roughly |
| 4 | Vary the length or height of a pulse at that frequency (**Rabi**) | The pulse that turns 0 into 1 |
| 5 | Vary the wait after a pulse | The lifetime, T1 |
| 6 | Two half pulses with a wait between (**Ramsey**) | The phase memory, and the frequency exactly |
| 7 | Fine tuning: [frequency, then pulse shape, then height](https://arxiv.org/abs/2106.06173) | A good single-qubit gate |
| 8 | Readout power, length and threshold | A good measurement |
| 9 | Two-qubit gates | A working grid |

![Three rows of pulses with time running to the right. Rabi: one pulse and a reading, with the length of the pulse varied. T1 lifetime: a full pulse, a wait and a reading, with the wait varied. Ramsey: a half pulse, a wait, a second half pulse and a reading, with the wait varied.](../visuals/06-lesson-three-tests.svg)

*Steps 4, 5 and 6 of the table. Not to scale: the lengths are only an illustration. Source: [the practical guide](https://arxiv.org/abs/2106.06173).*

In 2019 Google added one idea. After a coarse look at every part, it measured [each qubit alone, with all others parked near zero frequency](https://arxiv.org/abs/1910.11333), then used those data to choose frequencies for the whole grid, and only then tuned the gates.

## How calibration is automated, and how fast it goes stale

Google stored [more than 100 settings per qubit](https://arxiv.org/abs/1910.11333). Its answer was a dependency graph: [each calibration is a node, and arrows show which results it needs](https://arxiv.org/abs/1910.11333). When one is redone, only the steps that depend on it must be checked again, much as a build tool rebuilds only what changed. Each step also has [a time after which it is no longer trusted, and a quick check that takes little data before a full calibration is run](https://arxiv.org/abs/1803.03226)†. In 2019 Google reported [about 36 hours for a new processor after its first cooling, and 4 hours a day after that](https://arxiv.org/abs/1910.11333).

Choosing frequencies is hard, since every choice limits the neighbours. For 68 qubits there are [177 frequencies to set](https://arxiv.org/abs/2308.02321). In a 2024 paper Google reports that its optimiser finds a good set in [about 130 seconds](https://arxiv.org/abs/2308.02321) and cuts errors by [about 3.7 times compared with no optimisation](https://arxiv.org/abs/2308.02321).

**How fast do settings drift?** Google reports outliers appearing [after anything from seconds to months; defects cause the worst](https://arxiv.org/abs/2308.02321). These defects are tiny two-level systems in the materials ([section 4](04-materials-process-and-yield.md)). One that wanders onto a qubit's frequency drains it. In 2018 Google saw lifetimes change [by up to ten times, sometimes within 15 minutes](https://arxiv.org/abs/1809.01043).

A Fraunhofer group in Munich watched eight simple qubits [for 95 hours in one cooldown](https://arxiv.org/abs/2512.18037)†. Their frequencies stayed [within 100 kHz](https://arxiv.org/abs/2512.18037)†. By our own calculation an uncorrected error of that size turns the qubit's phase once around in 10 µs. Warming up changes more. Over ten cooldowns in more than a year, two of the qubits moved down by [about 61 MHz on average, probably because the junctions aged](https://arxiv.org/abs/2512.18037)†. We conclude, though the paper does not say it, that a chip that has been warm must be calibrated again much as at first.

## How gates, readout and crosstalk are measured

| Method | What it does | What it misses |
| --- | --- | --- |
| Process tomography | Rebuilds the full action of a gate | [Mixes in errors of preparation and measurement](https://arxiv.org/abs/2106.06173) |
| Gate set tomography | Fits gates, preparation and measurement together | Accurate, but [demanding and slow](https://arxiv.org/abs/2106.06173), so drift can spoil it |
| Randomised benchmarking | Runs random gates of growing length and fits the decay | One number, and [little about the cause](https://arxiv.org/abs/2106.06173) |
| Interleaved benchmarking | Puts one chosen gate between the random ones | Steady errors can add up to [a false fidelity](https://arxiv.org/abs/2106.06173) |
| Cross-entropy benchmarking | Compares random circuits with a simulation | [Needs the ideal answer from an ordinary computer, so it cannot be used directly on the largest circuits](https://arxiv.org/abs/1910.11333) |

Both kinds of tomography and randomised benchmarking share a deeper weakness. They assume that [errors have no memory and that a qubit has only two levels, which is untrue of most real devices](https://arxiv.org/abs/2106.06173). A qubit that escapes to its third level breaks the model.

**Test everything at once.** A gate measured alone flatters the chip. Google's median readout error rose from [0.97% to 1.8% for a 0, and from 4.5% to 5.1% for a 1](https://arxiv.org/abs/1910.11333), when all qubits were read together.

**Crosstalk** is measured with the qubits themselves:

- **Of drives.** Drive one line and [compare how fast the target and the neighbour rotate](https://arxiv.org/abs/2606.02440)†.
- **Of coupling.** Measure one qubit's frequency by Ramsey [with its neighbour in 0 and then in 1](https://arxiv.org/abs/2106.06173). The difference is the unwanted coupling.

ETH Zurich showed in June 2026 how much layout matters. Where a drive line crossed a coupler on an air bridge, the neighbour received [between 2 dB more and 9 dB less than the target](https://arxiv.org/abs/2606.02440)† in its test structures. The group also found that part of the crosstalk [travels through the package, and falls off more slowly with distance](https://arxiv.org/abs/2606.02440)† than the direct part.

## What changes for ions, atoms and spins

| | Where it runs | What takes the place of coaxial lines | Main upkeep |
| --- | --- | --- | --- |
| Trapped ions | Vacuum, sometimes cooled | Many slow electrode voltages, and lasers | Fields, beams |
| Neutral atoms | [Room-temperature vacuum chamber](https://arxiv.org/abs/2403.12021) | Light, shaped and steered | Beams, and lost atoms |
| Silicon spins | [10 mK](https://arxiv.org/abs/2410.15590) in the example we read | Direct voltages, pulses and one shared microwave drive | Charge around each dot |

**Ions.** The wiring problem is one of count, and of [noise picked up by long leads](https://arxiv.org/abs/1904.04178), rather than of single microwave photons. Quantinuum reports [1,228 electrodes driven by 273 signals for 98 ions](https://arxiv.org/abs/2511.05465) in its Helios machine, or 2.8 signals per qubit, by sharing voltages between electrodes. Drift exists here too: Helios corrects for a magnetic field that moves by [about 200 microgauss in a day](https://arxiv.org/abs/2511.05465).

**Atoms.** The power budget moves from the refrigerator to the laser table. Caltech's array of 6,100 atoms used [130 W of laser light, of which 35 to 40 W reached the objective](https://arxiv.org/abs/2403.12021). In a Harvard array one atom stays only [about 60 s](https://arxiv.org/abs/2506.20660), so lost atoms must be replaced.

**Spins.** They need the same kind of refrigerator. HRL Laboratories reports [a controller chip at 4 K for up to 18 qubits](https://arxiv.org/abs/2604.16216) of a type driven by voltage pulses alone. It draws [up to 3.5 W in typical use](https://arxiv.org/abs/2604.16216), more than twice what the 4 K plate in our table can remove, though HRL says that [commercial refrigerators typically have room for it](https://arxiv.org/abs/2604.16216). Its superconducting ribbon cable conducts [less than 10 µW to the coldest plate](https://arxiv.org/abs/2604.16216), which could still be half of the 19 µW in our table. Diraq and imec report [feedback that keeps correcting the sensor and two frequencies of each qubit](https://arxiv.org/abs/2410.15590), and say that tuning qubits this well [still takes much work by hand](https://arxiv.org/abs/2410.15590). [Section 5](05-ions-atoms-light-and-majoranas.md) covers these families as chips.

## What a board engineer can take from this

These points are our own reading, not a finding of any one source.

- Spend effort on the few connectors between the chip and the first amplifier. Loss there cannot be bought back.
- Simulate the box with the chip inside it, before the chip is laid out.
- Design for test from the start: spare ports, grounded unused lines, and a way to measure one qubit alone.

Looked up 26 December 2026.
