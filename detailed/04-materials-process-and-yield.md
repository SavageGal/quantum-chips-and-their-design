# Materials, process and yield

**In short:** A superconducting quantum chip needs only a few layers, but it asks two hard things of them. Surfaces must lose almost no energy, and a barrier only one to a few nanometres thick must come out the same every time. New metals and cleaner silicon have lifted qubit lifetimes to about a millisecond in the best case, at 2.4 GHz. Junctions are the weaker point: the best process we found spreads by about 1.8% within a chip-sized area, and others by 2 to 5% or more. That does not reliably hold the ±1.8% limit from section 2, so companies such as IBM and Rigetti trim junctions after making them. Silicon spin qubits have the opposite character: their making is close to that of transistors, and wafer-scale tests are good, but those tests mostly count working dots, not working qubits.

[Section 2](02-designing-the-circuit.md) turned a wanted qubit into circuit values, and [section 3](03-layout-simulation-and-tools.md) into shapes. This section turns shapes into chips. Wiring in the package and the refrigerator is in [section 6](06-package-cryostat-control-and-calibration.md), and other kinds of qubit are in [section 5](05-ions-atoms-light-and-majoranas.md).

The sources are research papers, linked to their free arXiv copies. A † marks a paper for which we found no journal version. Results that a company reports about its own chip are named as its claim.

## Making a superconducting chip, step by step

The parts are few: a metal film for capacitors, resonators and ground, and [two overlapping metal layers with an oxide barrier between them](https://arxiv.org/abs/2106.06173) for each Josephson junction. A 2025 Princeton process shows the usual laboratory order:

1. **Clean.** [Hydrofluoric acid strips the native oxide](https://arxiv.org/abs/2503.14798) from a silicon wafer of high resistivity.
2. **Base metal.** [Tantalum is sputtered on the hot wafer](https://arxiv.org/abs/2503.14798). Many others use aluminium or niobium.
3. **Pattern.** [Optical lithography and a chlorine etch](https://arxiv.org/abs/2503.14798) cut out everything except the junctions.
4. **Clean again**, with [strong acid and an oxide etch](https://arxiv.org/abs/2503.14798).
5. **Junctions.** An electron beam writes a resist mask. After an argon-ion clean, [20 nm of aluminium goes down at one angle, oxygen is let in for 15 minutes, and 70 nm goes down at another](https://arxiv.org/abs/2503.14798).
6. **Lift-off.** Dissolving the resist [removes the unwanted aluminium](https://arxiv.org/abs/2503.14798).
7. **Finish.** The chip is [wire-bonded](https://arxiv.org/abs/2503.14798) into its package.

![Three side views of the same place under a blue bridge of resist. First, metal arrives from the upper left and reaches under the bridge. Then oxygen fills the space, and a thin pink oxide covers the metal. Last, metal arrives from the upper right and overlaps the first layer, with the oxide between them.](../visuals/04-lesson-two-angles.svg)

*Step 5, the junction. The bridge is one common type of mask. Metal that lands on it is not drawn, and nothing is to scale. Sources: [Princeton](https://arxiv.org/abs/2503.14798) for thicknesses and time, [a materials review](https://arxiv.org/abs/2106.05919) for the bridge.*

Bigger chips add steps. **Airbridges**, small metal arches, [join ground areas on either side of a line](https://arxiv.org/abs/1310.2325). Google reports that its 2019 processor needed [14 lithography layers, optical and electron-beam, over two chips](https://arxiv.org/abs/1910.11333).

Ordinary chips fill the space between wires with deposited glass. Here, such [insulating layers shorten qubit life](https://arxiv.org/abs/1912.10942), so qubits are left facing vacuum and bare crystal.

## Where the energy goes

Section 2 treated the capacitor as ideal. A real one loses energy, and its **loss tangent**, familiar from board laminates, says how much. At these temperatures and signal levels, much of the loss comes from [**two-level systems**](https://arxiv.org/abs/1705.01108): defects that can absorb the qubit's energy. [Amorphous materials are the main suspects](https://arxiv.org/abs/2106.05919). What these defects are, atom by atom, was [still an open question in a 2019 review](https://arxiv.org/abs/1705.01108).

Each material counts by its loss tangent multiplied by its **participation ratio**, the share of the electric field's energy inside it. For a flat design:

| Place | Share of field energy | Loss tangent |
| --- | --- | --- |
| Bulk substrate | [about 90%](https://arxiv.org/abs/2106.06173) | [about 10⁻⁷ or below, for crystalline sapphire or silicon](https://arxiv.org/abs/2106.06173) |
| Surface layers a few nanometres thick | [a small fraction](https://arxiv.org/abs/2106.06173) | [about 10⁻³ to 10⁻²](https://arxiv.org/abs/2106.06173) |

The thin layers are [often what limits the qubit](https://arxiv.org/abs/2106.06173). The designer's answer is a larger capacitor, because their share [falls as the features grow](https://arxiv.org/abs/2106.06173). The process engineer's answer is better surfaces.

**Metals.** Princeton replaced niobium with tantalum on sapphire and reported in 2020 [an average lifetime of 0.23 ms over its devices, and above 0.3 ms in the best](https://arxiv.org/abs/2003.00024). The authors' hypothesis was that [niobium's mixed surface oxides](https://arxiv.org/abs/2003.00024) add loss. A higher superconducting temperature is probably not the reason: [it seems not to decide quality](https://arxiv.org/abs/2106.05919), and an IBM author's review judged that processing [may matter more than the metal's own properties](https://arxiv.org/abs/2106.05919).

**Substrates.** With the metal improved, the crystal and the surfaces [lost about equally](https://arxiv.org/abs/2503.14798). The sapphire's own loss caps the [quality factor at 7.7 million](https://arxiv.org/abs/2503.14798). For our 5.21 GHz example that is a lifetime of 7.7 × 10⁶ / (2π × 5.21 × 10⁹) ≈ 235 µs, by our own calculation. On high-resistivity silicon the [mean over 45 qubits was 0.45 ms](https://arxiv.org/abs/2503.14798), and the best single measurement [1.68 ms](https://arxiv.org/abs/2503.14798). That best qubit averaged [1.0 ms](https://arxiv.org/abs/2503.14798) over days.

These times cannot be set directly against 235 µs. The silicon qubits ran at [2.4 to 5.0 GHz](https://arxiv.org/abs/2503.14798), the best at 2.4 GHz, and at equal quality factor a lower frequency means a longer life. At 5.21 GHz, by our own calculation, their mean quality factor of [9.7 million](https://arxiv.org/abs/2503.14798) gives about 300 µs, and the best qubit's average of [15 million](https://arxiv.org/abs/2503.14798) about 458 µs. The 235 µs is also a ceiling for sapphire at that one frequency, not an average. The 2020 tantalum qubits ran at [3.1 to 5.5 GHz](https://arxiv.org/abs/2003.00024), so their best of above 0.3 ms need not contradict it.

**What limits it now.** Princeton blames surface defects, [mainly in the tantalum's own oxide](https://arxiv.org/abs/2503.14798). Defects also drift, so one number for a lifetime is never enough. The middle half of each qubit's readings spanned, on average, [36%](https://arxiv.org/abs/2503.14798) of its mean lifetime.

Processing can undo good materials. Ion milling can raise the loss of the substrate [by orders of magnitude](https://arxiv.org/abs/2106.05919), and lift-off with organic resist [can lower the quality of aluminium resonators](https://arxiv.org/abs/2106.05919).

## The junction: making, spread and trimming

Most qubit junctions are [oxidised aluminium](https://arxiv.org/abs/2106.05919). The barrier forms by letting a little oxygen onto fresh metal, then covering it [without breaking vacuum](https://arxiv.org/abs/2403.01312). There are two common mask shapes. The **Dolan** type hangs [a resist bridge](https://arxiv.org/abs/2106.05919) over the gap. The **Manhattan** type uses [two crossing trenches](https://arxiv.org/abs/2106.05919) and no bridge, which makes its area [independent of resist thickness](https://arxiv.org/abs/1909.09165).

Two things set the critical current: [area and barrier thickness](https://arxiv.org/abs/2009.00781). Thickness is the dangerous one, because the resistance [rises exponentially with it](https://arxiv.org/abs/2106.05919), and the oxide is [thicker over the boundaries between metal grains](https://arxiv.org/abs/2106.05919).

At room temperature the junction [behaves as a resistor](https://arxiv.org/abs/2106.06173), and that resistance predicts the critical current when cold, by the [**Ambegaokar–Baratoff** relation](https://arxiv.org/abs/2009.00781). A probe station can therefore grade every junction before any cooling. Critical current goes as one over resistance, so a 1% spread in one is about a 1% spread in the other and in E_J, and half that in frequency.

### Does a process hold ±1.8%?

Section 2 asked for E_J within about ±1.8%, to keep our qubit within ±50 MHz. Published spreads, each one standard deviation, except IBM's, which its paper calls only a "variation":

| Who | What was measured | Spread |
| --- | --- | --- |
| Berkeley, 2020, best process | Critical current, inferred at room temperature, test wafers | [1.8% on average within 1 cm × 1 cm](https://arxiv.org/abs/1909.09165); [under 3.5% across 49 cm²](https://arxiv.org/abs/1909.09165) |
| Berkeley, same recipe, real 8-qubit chips | The same, 64 chips on one wafer | [6.9% across the wafer](https://arxiv.org/abs/1909.09165) |
| SUNY and Maryland, 2019 | Resistance, 48 working junctions over 25 mm × 16 mm, three runs | [2.8 to 3.6%](https://arxiv.org/abs/1902.08501) |
| IBM, 2020 | Resistance, stated as typical | [2 to 4%](https://arxiv.org/abs/2012.08475) |
| Rigetti, 2026 | Resistance before trimming, averages of 14 and of 10 wafers of 150 mm | [3.3% and 3.7%](https://arxiv.org/abs/2608.27789)†; on one wafer, [4.2% as made and 3.2% after unsuitable chips were removed](https://arxiv.org/abs/2608.27789)† |
| imec, 2024 | Frequency across one 300 mm wafer, cold, for each of nine junction sizes; up to 24 qubits a size | [5 to 7%](https://arxiv.org/abs/2403.01312), so about 10 to 14% in E_J |

**The answer is no, not reliably.** The best figure equals our limit, but a standard deviation is not a limit. With a spread of 1.8%, about 68% of junctions fall within ±1.8%. If errors are random and independent, all eight qubits of a small chip do so with probability 0.683⁸, about 5%. At 4% it is about 0.02%. To put 99.7% of junctions inside, the spread would have to be 0.6%. This is our own calculation, and it assumes that nothing else is wrong.

![A bell curve with its peak at the target value. The middle part, from 1.8 per cent below to 1.8 per cent above, is yellow and marked 68 percent fit. The outer parts are pink and marked too low and too high.](../visuals/04-lesson-spread.svg)

*The curve for a standard deviation of 1.8%. The shares are our own calculation, for random and independent errors. Source for the spread: [Berkeley, 2020](https://arxiv.org/abs/1909.09165).*

Three other effects use up the margin:

- **Ageing.** Berkeley's test junctions changed in resistance by [5.5% over about a month in air](https://arxiv.org/abs/1909.09165), and cleaning the chip added [4.3% in critical current](https://arxiv.org/abs/1909.09165). Each is more than twice our limit.
- **Extra steps.** Berkeley suggests that the real wafer's wider spread may come from [a further round of lithography after the junctions, or from a differently treated silicon surface](https://arxiv.org/abs/1909.09165).
- **Prediction.** In two cooled samples the frequency differed from the room-temperature prediction by [−2.6% and +0.4%](https://arxiv.org/abs/1909.09165). The first is about 135 MHz on our example.

### Trimming

The remedy is the one used for thin-film resistors: make every value low, measure it, and trim it up. The comparison is ours, and it breaks down in that nothing is cut away. Annealing changes the barrier itself.

- **Laser.** IBM heats junctions one by one. The resistance [only goes up](https://arxiv.org/abs/2009.00781), so it is made low on purpose. IBM reports that [349 of 390 qubits](https://arxiv.org/abs/2012.08475) reached a target within 0.3% of resistance, at room temperature. On 241 trimmed qubits measured cold, frequencies scattered by [18.5 MHz](https://arxiv.org/abs/2012.08475) about a curve fitted to each chip, which removes any offset common to the chip.
- **Voltage pulses.** Rigetti applies alternating pulses with ordinary test equipment. It reports [18.4 MHz](https://arxiv.org/abs/2407.06425) on three nine-qubit chips, after removing each chip's common offset. Untrimmed chips gave [93.5 MHz](https://arxiv.org/abs/2407.06425).

A spread of 18.5 MHz puts ±50 MHz at 2.7 standard deviations, so about 99.3% of qubits would fit, if the chip's average is exactly on target. By our own calculation an eight-qubit chip then succeeds about 95% of the time, and a 100-qubit chip about half the time.

Trimming fixes the spread, not every error. On a 36-qubit processor of four chips, Rigetti reports that the measured frequencies missed the design by [132 MHz on average, with a spread of 30 MHz](https://arxiv.org/abs/2608.27789)†, although resistance alone had predicted [9 ± 12 MHz](https://arxiv.org/abs/2608.27789)†. The company attributes the common shift to [the capacitance of the bonded chip and the calibration of the resistance formula](https://arxiv.org/abs/2608.27789)†. A small shift shared by all qubits does [little harm to the gaps between neighbours](https://arxiv.org/abs/2407.06425), which are [critical for two-qubit gates](https://arxiv.org/abs/2608.27789)†. On this processor those gaps missed the design by only [1 MHz on average, with a spread of 32 MHz](https://arxiv.org/abs/2608.27789)†.

So the handover to design is this: assume 2 to 4% as made, plan for trimming or a tunable qubit, and specify neighbours by their difference rather than each by its absolute frequency.

## From the laboratory to 300 mm

Angled evaporation and lift-off bring [gradients across the wafer, and resist close to the junction](https://arxiv.org/abs/2505.08424)†. A 2019 study from SUNY and Maryland printed transmons with [193 nm optical lithography on 300 mm wafers](https://arxiv.org/abs/1902.08501), but [cut the wafer into pieces](https://arxiv.org/abs/1902.08501) before evaporating the junctions.

The research centre imec removed both steps. Its **overlap junction** is made like ordinary chip wiring:

| Step | Laboratory | imec, 300 mm |
| --- | --- | --- |
| Writing the junction | [Electron beam](https://arxiv.org/abs/2106.06173) | [193 nm immersion lithography](https://arxiv.org/abs/2403.01312) |
| Shaping the metal | [Evaporation at two angles, then lift-off](https://arxiv.org/abs/2503.14798) | [Sputtering over the whole wafer, then plasma etching](https://arxiv.org/abs/2403.01312) |
| Making the barrier | Oxidation inside the resist mask, [without breaking vacuum](https://arxiv.org/abs/2403.01312) | [Argon milling removes the old oxide, then controlled oxidation](https://arxiv.org/abs/2403.01312), with [no organic material present](https://arxiv.org/abs/2403.01312) |

The price is that the lower electrode meets air and must be cleaned by ion milling. That seems bearable: imec found that [losses at the capacitor's surfaces, not the junction](https://arxiv.org/abs/2403.01312), governed lifetime. The best qubits on each measured die had a [median of 75 µs](https://arxiv.org/abs/2403.01312). A similar etched process at Fraunhofer, on 200 mm wafers, reached a median of [about 100 µs](https://arxiv.org/abs/2505.08424)† in its better group, counting every qubit measured. Both are well below the best laboratory values.

The gains are in numbers and stability. Resistance fell by [3.7% between day 5 and day 146](https://arxiv.org/abs/2403.01312), so any faster change in the first days is not counted. Shadow-evaporated junctions are [reported to rise by as much as tens of per cent](https://arxiv.org/abs/2403.01312) in days to weeks. Uniformity is not yet a gain. About half the resistance spread was [a trend from centre to edge](https://arxiv.org/abs/2403.01312), and imec names [the oxidation step](https://arxiv.org/abs/2403.01312) as a main cause.

## Stacking and joining chips

On one flat chip, control lines must reach inner qubits from the edge, and [they run out of room](https://arxiv.org/abs/1912.10942). The common answer is a **flip chip**: qubits on one chip, wiring and readout on another, face to face, joined by indium bumps. Indium is soft, superconducts, and can be [bonded by pressure at room temperature](https://arxiv.org/abs/2112.02717), which spares the junctions.

A diffusion barrier sits under each bump, because aluminium and indium otherwise [form an alloy](https://arxiv.org/abs/2112.02717). The Chalmers and VTT version uses [niobium nitride](https://arxiv.org/abs/2112.02717), and its chain of 1,200 bump pairs showed [no measurable resistance below about 1.2 K](https://arxiv.org/abs/2112.02717). Superconducting joints cannot be taken for granted: in a Fraunhofer process, about [20 Ω remained at 10 mK](https://arxiv.org/abs/2505.04337)† along the tested path.

![Two grey chips, one above the other, with a dark gap between them. The upper one carries the qubit on its underside: two yellow pads and a junction. The lower one carries the wiring and a readout line. Two indium bumps join them, with a white barrier layer at both ends of each. A lined slot, the through-silicon via, runs down through the lower chip.](../visuals/04-lesson-flip-chip.svg)

*A flip chip from the side. The via is explained at the end of this part. Nothing is to scale, and the arrangement is only an illustration. Sources: [Chalmers and VTT](https://arxiv.org/abs/2112.02717) for bumps, barrier and gap, [MIT Lincoln Laboratory](https://arxiv.org/abs/1912.10942) for the via.*

Does the second chip hurt? Not necessarily. Most of the single-qubit Chalmers devices averaged [over 90 µs](https://arxiv.org/abs/2112.02717), no worse than its flat chips. The same paper notes another group whose lifetime fell from [about 160 to 60 µs](https://arxiv.org/abs/2112.02717).

The new tolerance is the gap. The facing metal is part of the qubit's capacitance, so by simulation a change of 1 µm moved it by [2.6%](https://arxiv.org/abs/2112.02717), and the coupling to the readout resonator by [12%](https://arxiv.org/abs/2112.02717). Over 17 modules the gap was [7.8 ± 0.8 µm](https://arxiv.org/abs/2112.02717). Applied to our example, where 1% of capacitance is worth about 25 MHz, 0.8 µm is worth 0.8 × 2.6 × 25 ≈ 52 MHz. This is our own estimate for a different design, but it shows that assembly alone could use the whole ±50 MHz. We take most of that shift to be shared across a chip. Tilt, measured at [1.7 µm between corners](https://arxiv.org/abs/2112.02717) on average, is not.

**Through-silicon vias** go further and carry signals through a chip. MIT Lincoln Laboratory made [slots 10 by 20 µm across and 200 µm deep](https://arxiv.org/abs/1912.10942), lined with superconducting [titanium nitride](https://arxiv.org/abs/1912.10942). Four qubits built on such a chip averaged [12.5 µs](https://arxiv.org/abs/1912.10942), similar to [others of their design](https://arxiv.org/abs/1912.10942) without vias. These were flux qubits meant for annealing, so the result does not show that vias are safe at 100 µs or more.

## Designing a silicon spin qubit

A spin qubit stores its state in the spin of one electron, held in a **quantum dot**: a pocket about [100 nm](https://arxiv.org/abs/2112.08863) wide, shaped by voltages. Its structure is [close to that of a transistor](https://arxiv.org/abs/2101.12650), but its gates admit electrons singly. The designer has four main choices.

**Where the electron sits.** In a MOS device it is held [against the oxide](https://arxiv.org/abs/2112.08863), as in an ordinary transistor. In Si/SiGe it lies in [a buried layer of strained silicon](https://arxiv.org/abs/2112.08863), away from the oxide's disorder. The first is closer to a standard process. Intel describes the second as [less disordered, but harder to fit into one](https://arxiv.org/abs/2307.04812).

**Gates.** A **plunger** gate above each dot sets [how many electrons it holds](https://arxiv.org/abs/2307.04812). **Barrier** gates beside it [set the coupling to its neighbours](https://arxiv.org/abs/2112.08863). That coupling depends [roughly exponentially on the barrier](https://arxiv.org/abs/2112.08863), which gives a wide range and also great sensitivity. Gates affect each other's dots, so controllers apply [corrected combinations called virtual gates](https://arxiv.org/abs/2112.08863).

![Layers seen from the side. Seven gates stand in a row on a thin insulator: four narrow blue barrier gates with three wide yellow plunger gates between them. Below, a thin silicon layer lies between two layers of silicon-germanium. In it, a dashed outline with one pink electron marks a dot under each plunger gate.](../visuals/04-lesson-spin-dots.svg)

*Three dots of the Si/SiGe kind. Nothing is to scale, and the arrangement is only an illustration. Sources: [a review of spin qubits](https://arxiv.org/abs/2112.08863) for layers and barrier gates, [Intel](https://arxiv.org/abs/2307.04812) for the plunger gates.*

**Valleys.** Silicon's conduction band has [six equal minima, called valleys](https://arxiv.org/abs/2112.08863). Confinement splits the lowest ones by a small energy. If this **valley splitting** is too small, the electron has a second state close by, and spin is no longer a clean two-level system. It is [typically the lowest excitation](https://arxiv.org/abs/2112.08863) in a dot with one electron.

- One review gives [50 to 500 µeV](https://arxiv.org/abs/2112.08863) for MOS, and values [up to 200 to 300 µeV](https://arxiv.org/abs/2112.08863) for good Si/SiGe.
- Intel reports a mean of [78 µeV](https://arxiv.org/abs/2410.16583) in Si/SiGe devices from one wafer.
- A field of 0.67 T splits the spin states by [about 77 µeV](https://arxiv.org/abs/2410.15590), and the splitting grows in proportion to the field. So the spin and valley energies can meet, and where they do the spin [relaxes fast](https://arxiv.org/abs/2101.12650).

In MOS the splitting can be [tuned with a vertical electric field](https://arxiv.org/abs/2112.08863). In Si/SiGe it depends mostly on [the quality of the interface and the width of the well](https://arxiv.org/abs/2112.08863), and even a good interface leaves a spread, which a Delft-led study explains by [the random placing of silicon and germanium atoms](https://arxiv.org/abs/2112.09606).

**Purified silicon.** Natural silicon contains [about 5%](https://arxiv.org/abs/2112.08863) of silicon-29, whose nuclei are magnetic and disturb the spin. Growing a layer enriched in silicon-28 removes most of it. CEA-Leti reported purity [above 99.992% on 300 mm wafers](https://arxiv.org/abs/1912.09807). Intel measured the benefit on its own devices: the time for which a spin kept its phase rose from [0.6 to 5 µs](https://arxiv.org/abs/2307.04812). Even at 400 parts per million of silicon-29, the Diraq and imec team still blames [the remaining magnetic nuclei](https://arxiv.org/abs/2410.15590) for most errors.

The designer also places a drive and a sensor. Spins are turned either by [a metal strip that carries microwave current](https://arxiv.org/abs/2410.15590), or by moving the electron in the field gradient of [a small magnet on top](https://arxiv.org/abs/2202.09252). Readout uses a nearby charge sensor, and its contacts are [many times larger than the dot](https://arxiv.org/abs/2512.07131)†.

## Making and testing spin qubits on wafers

Most devices are still built by [electron-beam writing and lift-off, with overlapping gates](https://arxiv.org/abs/2410.16583). Delft's six-qubit chip has [three metal layers, separated by 5 nm of insulator, on a purified silicon well 8 nm thick](https://arxiv.org/abs/2202.09252). For its gates, Intel instead uses [etching and polishing](https://arxiv.org/abs/2410.16583).

Intel's process for its 12-dot chip runs as follows, in its own account: [grow the SiGe and the thin silicon well](https://arxiv.org/abs/2410.16583); deposit the gate insulator; form buried screening gates; implant the contacts; then print all the fine gates [in one extreme-ultraviolet exposure](https://arxiv.org/abs/2410.16583) and make them by the replacement-metal method used for transistors. A layer of copper wiring and, where needed, cobalt magnets finish it. The company counts [more than 24,000 testable devices](https://arxiv.org/abs/2410.16583) on a wafer.

To test so many, Intel uses a **cryogenic wafer prober**. It cools a whole 300 mm wafer in [about two hours, to an electron temperature of 1.6 K](https://arxiv.org/abs/2307.04812). That is cold enough to count electrons in dots. It is not a test of qubits, which Intel ran on [a 12-dot device in a refrigerator at 20 mK](https://arxiv.org/abs/2410.16583).

Variation is still large. Intel found that gate thresholds within a device varied at random with a standard deviation of [59 mV](https://arxiv.org/abs/2307.04812). By its estimate, one shared voltage could bring a median of [63% of the dots](https://arxiv.org/abs/2307.04812) in a device to one electron. The rest need individual settings, and so individual wires.

Intel and Delft made qubits with [optical lithography only](https://arxiv.org/abs/2101.12650) and found relaxation times [above 1 s at 1 T](https://arxiv.org/abs/2101.12650), similar to other devices. Diraq and imec report one- and two-qubit fidelities [above 99%](https://arxiv.org/abs/2410.15590) for one device, and say that statistics over many are [not yet available](https://arxiv.org/abs/2410.15590).

## Which yields are published, and what they count

"Yield" has no agreed meaning here.

| Who | Yield | What was counted | On how many | Temperature |
| --- | --- | --- | --- | --- |
| imec, 2024 | [98.5%](https://arxiv.org/abs/2403.01312) in the arXiv version; the [first topic](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md) gives 98.25%, from the journal version | Transmons that worked and were fully measured, without preselection | 394 of 400, 56 chips, one wafer | 10 mK |
| Princeton, 2025 | 83%, our own calculation | [Usable qubits](https://arxiv.org/abs/2503.14798); some lost to shorts, others to a poor operating range | 45 of 54, nine chips | 13 mK |
| Fraunhofer, 2025 | 81%, our own calculation | [Qubits seen in two kinds of measurement](https://arxiv.org/abs/2505.04337)†, in flip chips | 29 of 36; five were lost with their resonators | about 10 mK |
| Fraunhofer, 2025 | [99.7%](https://arxiv.org/abs/2505.08424)† | Junctions neither shorted nor open, from 1 to 50 kΩ; wafer edge left out | About 10,000 on eight wafers, 30 failures | Room temperature |
| IBM, 2020, its claim | [89.5%](https://arxiv.org/abs/2012.08475) | Junctions trimmed to within 0.3% of target resistance | 349 of 390 | Room temperature |
| Rigetti, 2026, its claim | [98.8%](https://arxiv.org/abs/2608.27789)† | Qubits not shorted by trimming | 738 of 747, on chips that had passed screening, one wafer | Room temperature |
| Berkeley, 2020 | [3 of 64](https://arxiv.org/abs/1909.09165) | Eight-qubit chips with suitable frequencies, as predicted from resistance | One wafer | Room temperature |
| Intel, 2024, its claim | [99.8%](https://arxiv.org/abs/2307.04812) | Dots that could be formed, sensor dots included | 3,703 of 3,712, one wafer | 1.6 K |
| Intel, 2024, its claim | [96%](https://arxiv.org/abs/2307.04812) | Whole 12-dot arrays with their four sensors | 223 of 232, same wafer | 1.6 K |
| Intel, 2024, its claim | [91%](https://arxiv.org/abs/2307.04812) | Dots with clear one-electron steps, judged by eye; Intel says the measuring routine was the main limit | 696 dots, 58 dies, one wafer | 1.6 K |

**The denominator, and what is left out of it, decide the figure.** Rigetti's 98.8% leaves out the chips rejected before trimming. Of 136 nine-qubit chips on that wafer, [83 passed screening and 74 were trimmed without a short](https://arxiv.org/abs/2608.27789)†. That is 54% of the wafer's chips, by our own calculation. Intel's count leaves out [the outermost ring of dies](https://arxiv.org/abs/2307.04812).

**"Works" is not "on target".** A transmon can function and still sit at the wrong frequency. IBM modelled this for lattices with fixed frequencies. At its untrimmed spread of 132 MHz, only [0.1%](https://arxiv.org/abs/2009.00781) of 23-qubit chips would avoid every collision between frequencies. At 14 MHz the figure was [70%, but 8% for 127 qubits](https://arxiv.org/abs/2009.00781). These are simulations, not counts of chips, and IBM's later 18.5 MHz would do worse.

**Small losses multiply.** If failures are independent, 98.5% per qubit gives 0.985¹⁰⁰ ≈ 22% for a perfect 100-qubit chip. This is our own calculation. The same multiplication is why Rigetti [builds from small tested chips](https://arxiv.org/abs/2608.27789)†. But failures are not always independent: all nine of Intel's lost dots were [on the sensor side, which it puts down to one known fault](https://arxiv.org/abs/2307.04812).

**Dots are not qubits.** We found no published count of how many spin qubits on a wafer reach a stated gate fidelity. Intel itself notes that published spin qubits are mostly [picked out by screening](https://arxiv.org/abs/2307.04812). We conclude that they say little about yield.

Looked up 26 December 2026.
