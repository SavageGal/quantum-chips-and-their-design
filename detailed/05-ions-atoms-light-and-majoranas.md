# Ions, atoms, light and Majoranas

**In short:** four kinds of quantum machine need very different things from a chip. An ion-trap chip is a set of electrodes that
holds charged atoms tens of micrometres above its surface. A neutral-atom machine has no qubit chip at all: lenses, light
modulators and a glass cell do that job. A photonic chip is an optical circuit in which every joint costs some of the light, and
the light is the data. Microsoft's Majorana device is a cold semiconductor and superconductor chip whose key physical claim is
still disputed. A table near the end sets these four beside superconducting and silicon-spin qubits.

A **qubit** is the unit of quantum data: a system with two usable states that can also hold a weighted mix of both. The first
topic's [section on quantum chips](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md)
explains that from the start. A **two-qubit gate** is an operation that makes the state of one qubit depend on another.

† marks a paper for which we found no journal version.

## The ion-trap chip: a layout of electrodes

An **ion** is an atom with an electric charge, so voltages can hold it. In the common chip form,
[the electrodes are a flat pattern on the surface](https://arxiv.org/abs/1904.04178) and the ions float above it. The qubit is the
ion itself, not anything on the chip. One ion of an isotope is
[exactly like the next](https://arxiv.org/abs/1904.04178), so the qubit has no manufacturing tolerance. The electrodes around
it still do.

Fixed voltages cannot do the job alone: whatever their pattern, the ion
[can escape in some direction](https://arxiv.org/abs/1904.04178). So the designer adds a radio-frequency (rf) field, which on average
pushes the ion towards the line where that field is zero. For ions 30 µm to 1 mm from the metal, the 2019 review from MIT Lincoln
Laboratory gives [10 to 1,000 V at 10 to 100 MHz](https://arxiv.org/abs/1904.04178).

So the drawing has two families of electrodes:

- **Rf rails**, long strips that make the zero-field line above the chip.
- **Control electrodes**, short segments with slowly changing voltages. They place the ions along that line, split groups and move
  them.

![A grey chip with two long yellow strips, the rf rails. Seven blue circles, the ions, float in a row above a dark slot between them. White rectangles, the control electrodes, stand above and below, with dashed lines for wiring under the surface that lead to package connections and to a capacitor. A pink laser beam crosses the row.](../visuals/05-lesson-ion-trap.svg)

*The picture joins features of several traps, explained below. Not to scale, and only an illustration. Sources: [the 2019 review](https://arxiv.org/abs/1904.04178) and [Sandia's trap manual](https://arxiv.org/abs/2009.02398)†.*

### A worked example

The [manual for Sandia's Phoenix and Peregrine traps](https://arxiv.org/abs/2009.02398)† (2020) reads like a data sheet. All of
these are the laboratory's own figures:

| Item | Value |
| --- | --- |
| Central region for quantum operations | [1.54 mm long](https://arxiv.org/abs/2009.02398)† |
| Control electrodes there | [22 inner pairs at 70 µm pitch, 11 outer pairs at 140 µm](https://arxiv.org/abs/2009.02398)† |
| Height of the ion above the top metal, Phoenix | [about 68 µm](https://arxiv.org/abs/2009.02398)† |
| Metal levels | [six: most electrodes on top, routing below; Phoenix's inner control electrodes sit about 10 µm lower](https://arxiv.org/abs/2009.02398)† |
| Control voltages | [94, on a package with 100 signal connections](https://arxiv.org/abs/2009.02398)† |
| Rf voltage for safe long-term use | [about 150 V; rf breakdown near 250 V (amplitude), both for thin gold](https://arxiv.org/abs/2009.02398)† |

Familiar work:

- **Decoupling.** Rf leaks from the rails into the control electrodes. Each control channel therefore has
  [at least one 0.8 nF capacitor to ground, built into the chip](https://arxiv.org/abs/2009.02398)†. At 50 MHz its reactance is about
  4 Ω (our own calculation: 1 / (2π × 50 MHz × 0.8 nF) = 3.98 Ω). [Another 4 Ω of series
  resistance](https://arxiv.org/abs/2009.02398)† brings the total to about 5.6 Ω (ours: √(3.98² + 4²)).
- **Field simulation.** Each electrode's charge comes from [a boundary-element model](https://arxiv.org/abs/2009.02398)†. Electrode
  widths are then chosen so that the ion is [both hard to lose and stiffly held](https://arxiv.org/abs/2009.02398)†. Stiffly held
  means a high **trap frequency**: how fast the ion swings if pushed, like a mass on a spring.
- **Pin count.** The package has too few pins for every electrode, so [some are driven in
  common](https://arxiv.org/abs/2009.02398)†.

The height of the ion is the main trade. It [follows from the width of the electrodes](https://arxiv.org/abs/1904.04178). Bring the
ion lower and the same voltage [holds it more stiffly](https://arxiv.org/abs/1904.04178), but electrical noise from the surface
[heats it far more](https://arxiv.org/abs/1904.04178). By 2019 that had
[kept designers above a few tens of micrometres](https://arxiv.org/abs/1904.04178).

### Bigger traps, fewer wires for each ion

Larger machines [store ions in one part of the chip](https://arxiv.org/abs/1009.2267), run gates in another, and carry them between the two. Quantinuum's papers
show how the wiring changed. These are the company's own figures:

| Machine | Electrodes | Separate signals | Signals for each qubit |
| --- | --- | --- | --- |
| [H1](https://arxiv.org/abs/2511.05465) | 198 | 198 | 9.9 |
| [H2, 2023](https://arxiv.org/abs/2305.03828) | 376 | 268 | 8.4 with the 32 qubits of 2023 (our own calculation: 268 / 32); [4.8](https://arxiv.org/abs/2511.05465) in the 2025 table |
| [Helios, 2025](https://arxiv.org/abs/2511.05465) | 1,228 | 273 | 2.8 |

The 4.8 implies about 56 qubits (ours: 268 / 4.8). So part of the fall comes from loading more ions, not from the wiring.

Some electrodes are wired in
[groups of three that repeat along the track](https://arxiv.org/abs/2511.05465), so in H2
[20 storage places on either side run from three signals](https://arxiv.org/abs/2305.03828).
Helios holds [98 barium ions](https://arxiv.org/abs/2511.05465) and has [eight gate zones](https://arxiv.org/abs/2511.05465).

## How the trap is made, and how signals reach the ions

The base is [silicon, quartz or sapphire](https://arxiv.org/abs/1904.04178). The simplest trap has a single metal layer, a few
micrometres deep, [shaped by ordinary photolithography and etching](https://arxiv.org/abs/1904.04178).
Sandia's traps use a fuller silicon process: [aluminium-copper wiring with tungsten vias](https://arxiv.org/abs/2009.02398)†, and
[gold on top](https://arxiv.org/abs/2009.02398)†. Two details are peculiar to ions:

- **The metal overhangs the insulator.** [The oxide is cut back under each electrode](https://arxiv.org/abs/2009.02398)†. Metal
  from the atom source is then less likely to [bridge neighbouring electrodes](https://arxiv.org/abs/1904.04178).
- **The chip can have holes.** One lets [atoms arrive from the back](https://arxiv.org/abs/2009.02398)†. A long slot lets
  [a laser beam pass straight through](https://arxiv.org/abs/2009.02398)†. It has a cost: ions must cross the join between slotted
  and solid parts, [which is hard, and charge builds up more easily](https://arxiv.org/abs/2009.02398)†.

The trap [does not have to be cold](https://arxiv.org/abs/1904.04178). Cooling reduces the noise that shakes the ions, but going
below [50 to 100 K](https://arxiv.org/abs/1904.04178) adds comparatively little.

### Three ways in

1. **Laser beams through open space.** An ion machine needs
   [about five wavelengths](https://arxiv.org/abs/1904.04178), in beams that usually [skim over the
   chip](https://arxiv.org/abs/1904.04178). Light that hits the chip can [charge its surface](https://arxiv.org/abs/1904.04178) by
   freeing electrons. A focused beam widens again with distance, so [the chip under it cannot be too
   long](https://arxiv.org/abs/1904.04178).
2. **Light guided inside the chip.** Waveguides are strips of one clear material inside another, which [keep light in as a fibre
   does](https://arxiv.org/abs/1904.04178). They lead light under the electrodes, and gratings send it up through
   [holes in the metal](https://arxiv.org/abs/1904.04178). Open problems in 2019 were
   [many wavelengths at once](https://arxiv.org/abs/1904.04178) and loss, which grows
   [steeply towards short wavelengths](https://arxiv.org/abs/1904.04178).
3. **Current in the chip.** Oxford Ionics drives gates with the magnetic field of a current in the trap itself. One shared
   conductor [carries the drive for the whole chip](https://arxiv.org/abs/2407.07694). Small voltages of
   [about 0.1 V](https://arxiv.org/abs/2407.07694) then shift each ion to where the field is weaker or stronger, so local tuning
   needs no local rf source. The company reports [99.97% for the two-qubit gate](https://arxiv.org/abs/2407.07694), over 12 hours in one zone
   and corrected for preparation and reading errors. The [trap has seven zones and runs at about 5
   K](https://arxiv.org/abs/2407.07694). The price is current: [about 0.7 A](https://arxiv.org/abs/2407.07694) for that gate. Lasers
   have not gone: [reading, preparing and cooling the ions still need them](https://arxiv.org/abs/2407.07694).

## The neutral-atom machine: optics in place of a chip

A neutral atom has no charge, so electrodes cannot hold it. Light can. An **optical tweezer** is a tightly focused laser beam that
keeps one atom at its bright centre. The atoms sit in a [glass vacuum cell](https://arxiv.org/abs/2312.03982), and the part of the
chip is shared out:

| Job on a chip | What does it here |
| --- | --- |
| Fixed layout of sites | A [spatial light modulator](https://arxiv.org/abs/2312.03982), a panel of pixels that shapes one laser beam into many spots |
| Wiring between qubits | [Crossed acousto-optic deflectors](https://arxiv.org/abs/2312.03982), crystals in which sound steers light. They carry atoms from place to place |
| Pads and package | [A microscope objective](https://arxiv.org/abs/2312.03982) and the vacuum cell |
| Sense amplifiers | [A camera](https://arxiv.org/abs/2403.12021) that sees which atoms glow |

The pairing of jobs and the short explanations are ours. The designer works to an optical power budget. Caltech's array had [about
12,000 sites, of which over 6,100 held an atom](https://arxiv.org/abs/2403.12021), [7.2 µm apart](https://arxiv.org/abs/2403.12021), in a
[room-temperature vacuum chamber](https://arxiv.org/abs/2403.12021). It started from
[130 W of laser light](https://arxiv.org/abs/2403.12021), of which
[35 to 40 W was left at the objective](https://arxiv.org/abs/2403.12021) and
[about 1.4 mW each trap, by the authors' estimate](https://arxiv.org/abs/2403.12021). That makes about 17 W in the traps, or 13% of the start (our own
calculation: 12,000 × 1.4 mW = 16.8 W; 16.8 / 130 = 0.13).
[The experiment did not show two-qubit gates](https://arxiv.org/abs/2403.12021).

### How gates, movement and reloading shape it

**Gates need neighbours, briefly.** A laser lifts atoms to a **Rydberg state**, in which an atom is
[a dipole strong enough to disturb its neighbours](https://arxiv.org/abs/1009.2267). If two atoms are close enough,
[only one of them can be lifted](https://arxiv.org/abs/1009.2267). That "blockade" makes the gate. In the Harvard group's 2023
processor, made with the company QuEra, a pair sits [2 µm apart or less](https://arxiv.org/abs/2312.03982), and pairs are
[at least 10 µm from one another](https://arxiv.org/abs/2312.03982), a spacing rule against crosstalk. The gate takes
[270 ns](https://arxiv.org/abs/2312.03982).

**One beam serves many gates.** The gate light covers a whole zone, and a related experiment ran the gate at
[99.5% with as many as 60 atoms lit together](https://arxiv.org/abs/2304.05420). The machine is therefore divided into
[zones for storage, gates and reading](https://arxiv.org/abs/2312.03982).

![Three dark boxes side by side. Storage holds a grid of blue dots, the waiting atoms. Gates holds six pairs of blue dots under one pink sheet of light. Reading holds yellow dots, atoms that glow for a camera. Double arrows show atoms being carried between the zones.](../visuals/05-lesson-atom-zones.svg)

*The three zones, after the Harvard and QuEra processor of 2023. The number of atoms and all distances are only an illustration. Source: [its paper](https://arxiv.org/abs/2312.03982).*

**Movement is the wiring, and it is slow.** Two waveforms, [for x and for y](https://arxiv.org/abs/2312.03982), move a whole grid
of atoms at once. That saves channels, but it brings a layout rule: [rows must keep their order, and so must
columns](https://arxiv.org/abs/2312.03982). A move takes [roughly 200 µs](https://arxiv.org/abs/2312.03982), not counting pick-up and
set-down. That is some 740 gate times (our own calculation: 200 / 0.27). Reading a zone needs [another 500 µs of
imaging](https://arxiv.org/abs/2312.03982). Atoms in storage must keep their state through all of this. Caltech measured
[12.6 seconds](https://arxiv.org/abs/2403.12021) for its atoms, with weakened traps and regular correcting pulses.

**Atoms vanish, so the machine must refill.** A tweezer catches an atom only
[about half the time](https://arxiv.org/abs/2608.05010)†, and [no trap keeps its atom for
ever](https://arxiv.org/abs/2608.05010)†. The authors of the 2023 processor expected long computations to need
[a store of spare atoms and a constant supply from it](https://arxiv.org/abs/2312.03982). A 2025 experiment
[kept more than 3,000 places filled for over two hours](https://arxiv.org/abs/2506.20660). Conveyors of light brought up a cloud of
cold atoms, and tweezers took [300,000 a second](https://arxiv.org/abs/2506.20660) from it. About
[30,000 a second became ready qubits](https://arxiv.org/abs/2506.20660), or half that when sorted. It [ran no two-qubit gates](https://arxiv.org/abs/2506.20660). That adds one zone: a place to prepare atoms,
[apart from those in storage](https://arxiv.org/abs/2506.20660).

## The photonic chip: a budget of light

Here the qubit is a **photon**, a single particle of light. Often it is one photon in [one of two
paths](https://arxiv.org/abs/quant-ph/0006088): upper guide for 0, lower guide for 1. Photons hardly disturb one another, which makes gates difficult. [Two weak beams barely interact](https://arxiv.org/abs/quant-ph/0006088).

In 2000 Knill, Laflamme and Milburn showed a way round this. [Detectors, beam splitters and phase shifters can do the work if the light
comes one photon at a time](https://arxiv.org/abs/quant-ph/0006088), and if
[the detector results steer the optics that follow](https://arxiv.org/abs/quant-ph/0006088). The gates succeed only sometimes. Their
first one works [once in sixteen tries on average](https://arxiv.org/abs/quant-ph/0006088). But the detectors tell you [when it
failed](https://arxiv.org/abs/quant-ph/0006088), so [fast switches can work round it](https://arxiv.org/abs/2404.17570).

### The parts, as PsiQuantum builds them

PsiQuantum's 2024 paper describes a flow on [300 mm wafers at GlobalFoundries](https://arxiv.org/abs/2404.17570), with
[more than 20 lithography levels](https://arxiv.org/abs/2404.17570). All results here are the company's own:

- **Sources.** Laser pulses in a ring-shaped guide sometimes make a pair of photons.
  [Seeing one announces the other](https://arxiv.org/abs/2404.17570).
- **Filters.** The pump light must be cut by [about 100 dB](https://arxiv.org/abs/2404.17570) so that single photons can be seen.
- **Detectors.** Superconducting wires [about 5 nm thick and 90 nm wide](https://arxiv.org/abs/2404.17570), run at
  [about 2 K](https://arxiv.org/abs/2404.17570). 
- **Switches.** Sources and gates succeed by chance, so [the design cannot do without fast
  switches](https://arxiv.org/abs/2404.17570). The company adds a new material for them, [barium titanate](https://arxiv.org/abs/2404.17570).

### The loss budget

A radio engineer adds up decibels along a chain. The same sum applies here, with one large difference. Lost radio power can be
amplified again. A lost photon is a lost qubit, and [an unknown quantum state cannot be
copied](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md), so there is no
amplifier.

PsiQuantum writes of schemes that still work when [about one photon in ten is lost on the
way](https://arxiv.org/abs/2404.17570). In decibels that is 0.46 dB, or about 460 mdB (our own calculation: −10 × log10(0.90) =
0.458). Now compare the company's measured parts:

| Part | Loss, measured by the company | Share of a 458 mdB budget (ours) |
| --- | --- | --- |
| [Joint from chip to standard fibre](https://arxiv.org/abs/2404.17570) | 120 mdB | 26% |
| [Joint to a special fibre](https://arxiv.org/abs/2404.17570) | 53 mdB | 12% |
| [Fast phase shifter, the core of a switch](https://arxiv.org/abs/2404.17570) | about 100 mdB | 22% |
| [One metre of the best waveguide](https://arxiv.org/abs/2404.17570) | 390 mdB | 85% |
| [Detector, first version, median 93.4% efficient](https://arxiv.org/abs/2404.17570) | 297 mdB, converted by us | 65% |
| [Detector, newer version, median 98.9%](https://arxiv.org/abs/2404.17570) | 48 mdB, converted by us | 10% |
| [Filter network of the first version](https://arxiv.org/abs/2404.17570) | about 1,000 mdB | 218% |

The joints and detectors are [best designs or selected parts](https://arxiv.org/abs/2404.17570), not typical ones. On average the detectors were
[88.9%](https://arxiv.org/abs/2404.17570) and [96.3%](https://arxiv.org/abs/2404.17570) efficient, or 511 and 164 mdB (converted by
us). The best waveguide carries several modes; the single-mode one loses [1,580 mdB a metre](https://arxiv.org/abs/2404.17570).

An invented path shows how tight the budget is. Take two joints to special fibre, one phase shifter and the newer detector: 106 + 100 +
48 = 254 mdB, a little over half the budget. With the first detector it is 503 mdB, and the budget is gone. Guess: a real photon would
pass more parts than that. The sum is ours and mixes parts from different process flows.

![Three bars. The budget is 458 millidecibels. The path with the newer detector adds up to 254, a little over half of it. The same path with the first detector adds up to 503 and passes the dashed line where the budget ends.](../visuals/05-lesson-light-budget.svg)

*The invented path against the budget. The three bars share one scale. The part losses are PsiQuantum's own figures; the path and the sums are ours. Source: [PsiQuantum, 2024](https://arxiv.org/abs/2404.17570).*

The paper says that [useful computing needs better parts than its first version has](https://arxiv.org/abs/2404.17570). Its
fidelities, such as [99.22% for the two-qubit "fusion" measurement](https://arxiv.org/abs/2404.17570),
[leave loss out](https://arxiv.org/abs/2404.17570).

## Majorana states: the idea, the device and the dispute

### The idea

In 2000 Alexei Kitaev described a superconducting wire with an odd property. One electron's worth of state is
[shared between the two ends](https://arxiv.org/abs/cond-mat/0010440), and each half is called a **Majorana state** (also
"Majorana zero mode"). The data is the **parity**: whether the number of electrons is even or odd. The two answers have almost
the same energy, and the difference [shrinks exponentially as the wire gets longer](https://arxiv.org/abs/cond-mat/0010440).

Our comparison: a secret cut in two and kept on two boards, so noise on one board can neither read nor change it. It breaks down
when a stray electron enters the wire, which [flips the parity directly](https://arxiv.org/abs/2606.03884)†. Kitaev himself noted
that it protects
[stored data, not the gates](https://arxiv.org/abs/cond-mat/0010440).

### The device

Microsoft builds the wire from two materials. In the devices of its *Nature* paper of 2025, by the company's own figures:

- A sheet of indium arsenide, a semiconductor, [9.1 nm thick](https://arxiv.org/abs/2401.09549), carries the electrons.
- A strip of aluminium [60 nm wide and 6.5 nm thick](https://arxiv.org/abs/2401.09549) on top lends it superconductivity.
- Metal gates in [two layers, drawn with an electron beam](https://arxiv.org/abs/2401.09549), clear electrons everywhere else and tune the wire.
- A magnetic field of [about 2 T](https://arxiv.org/abs/2401.09549) lies in the plane of the chip.

Reading works by **quantum capacitance**. A small island of electrons, a **quantum dot**, is joined to both ends of the wire, and
its capacitance changes by [up to 1 fF](https://arxiv.org/abs/2401.09549) with the parity. A
[resonator off the chip](https://arxiv.org/abs/2401.09549) senses that as a shift. A signal equal to the noise took [3.7 µs](https://arxiv.org/abs/2401.09549) to collect.

![A grey chip seen from above. A long white strip of aluminium marks the wire, with a pink circle at each end. A blue oval below, the quantum dot, is joined to both ends. A line leads from it off the chip to a yellow meander line, the resonator.](../visuals/05-lesson-majorana-device.svg)

*The pink circles mark where the company claims that Majorana states are, which is disputed. The metal gates are not drawn, and nothing is to scale. Source: [Microsoft's paper of 2025](https://arxiv.org/abs/2401.09549).*

The planned qubit, the **tetron**, has [four Majorana states](https://arxiv.org/abs/2502.12252)† on wires [joined in an H](https://arxiv.org/abs/2606.03884)†. Their [length of 3 to 5 µm](https://arxiv.org/abs/2502.12252)†, for materials like those above, is a trade. Longer protects better, but
leaves less of the [charging energy that the design needs](https://arxiv.org/abs/2502.12252)†,
the [energy cost of adding an electron](https://arxiv.org/abs/1904.06560). Operations would be
measurements, with [control pulses that are closer to on and off](https://arxiv.org/abs/2502.12252)†. One of the gates, the T gate,
[would not be protected](https://arxiv.org/abs/2502.12252)†.

In June 2026 the company reported a second version,
[with lead in place of aluminium](https://arxiv.org/abs/2606.03884)†. It says that one of the qubit's two parities held for
[about 20 seconds](https://arxiv.org/abs/2606.03884)†, against
[1 to 12 ms in its aluminium devices](https://arxiv.org/abs/2606.03884)†. The company says this carries over directly to the qubit's lifetime. Our reading is narrower: for this version the other parity was left for later. A 2025 preprint had reported [both for an aluminium device, the other lasting only 14.5 µs](https://arxiv.org/abs/2507.08795)†.

### What is disputed

The question is whether these are Majorana states at all. [Disorder in the material](https://arxiv.org/abs/2207.02472) can make
ordinary low-energy states, called **Andreev states**, that [look much the same in a
measurement](https://arxiv.org/abs/2401.09549).

- **Early signs did not settle it.** In 2012 a Delft group saw a peak in conductance at zero voltage that
  [supported the Majorana idea](https://arxiv.org/abs/1204.2792). A later, stronger result, a 2018 *Nature* paper, was
  [withdrawn by its own authors](https://arxiv.org/abs/2101.11456)†. They wrote that such peaks
  [must be there, but do not prove it](https://arxiv.org/abs/2101.11456)†.
- **Microsoft's test is statistical.** Its "topological gap protocol" is a pass or fail test, which the company says [several of its devices passed](https://arxiv.org/abs/2207.02472). By the company's own simulations, a
  device that passes has [less than an 8% chance of being a false one](https://arxiv.org/abs/2207.02472), at 95% confidence. The
  test is [indirect, by the paper's own account](https://arxiv.org/abs/2207.02472).
- **A physicist disputes the test.** Henry Legg took the published data for one device and narrowed the range of magnetic field. With
  that window, which still held the region claimed to be topological, the device [no longer
  passed](https://arxiv.org/abs/2502.19560)†. He also reports [two versions of the code](https://arxiv.org/abs/2502.19560)†, one for
  simulated data and one for measured. Microsoft answered his first version in 2025 that this
  [does not shift the results beyond chance](https://arxiv.org/abs/2504.13240)†, and that such a test
  [naturally reacts somewhat to the window chosen](https://arxiv.org/abs/2504.13240)†.
- **The *Nature* paper of 2025 left it open.** Its data fit a Majorana model well, it reports, but [more evidence than its own readings is
  needed](https://arxiv.org/abs/2401.09549) to call the states topological. The June 2026 preprint calls its own devices topological, though its model of the reading [fits a state of either kind](https://arxiv.org/abs/2606.03884)†.
- **It is not settled.** *Nature* printed a critique by Legg in June 2026, with Microsoft's reply: see the first topic's
  [section](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md).

## All six kinds side by side

Each figure belongs to the device or paper named, not to the whole kind. **M** means measured or set on that device, **D** a dimension, count or fixed feature of a device that was built, **T** a typical value given by a review, and **P** planned.
Figures for a company's device are the company's own.

| Kind, and device | Size | Temperature | Two-qubit gate time | Links between qubits | Wiring (more in [section 6](06-package-cryostat-control-and-calibration.md)) |
| --- | --- | --- | --- | --- | --- |
| **Superconducting:** [Google Sycamore, 2019](https://arxiv.org/abs/1910.11333); newer gate time from [Google's 105-qubit chip, 2024](https://arxiv.org/abs/2408.13687) | [Capacitor of 0.50 × 0.32 mm](https://arxiv.org/abs/2009.00781) in an IBM transmon (D) | [10 mK stage](https://arxiv.org/abs/1910.11333) (D) | [12 ns in 2019](https://arxiv.org/abs/1910.11333), [42 ns in 2024](https://arxiv.org/abs/2408.13687) (M) | [Nearest neighbours only, through couplers that can be switched off](https://arxiv.org/abs/1910.11333) (D) | [196 control lines for 54 qubits](https://arxiv.org/abs/1910.11333), 3.6 each, before reading (D, sum ours) |
| **Silicon spin:** [Diraq and imec, two qubits, 2024](https://arxiv.org/abs/2410.15590) | [Gate pitch under 100 nm](https://arxiv.org/abs/2410.15590) (D); [dot about 100 nm](https://arxiv.org/abs/2112.08863) (T) | [10 mK](https://arxiv.org/abs/2410.15590) (M, refrigerator base) | [212 ns](https://arxiv.org/abs/2410.15590) (M) | [Neighbouring dots, with a gate between them that sets the coupling](https://arxiv.org/abs/2410.15590) (D) | No count found. A UNSW Sydney device of 2014 had [nine gates and one microwave line for two qubits](https://arxiv.org/abs/1411.5760) (D) |
| **Trapped ion, lasers:** [Quantinuum Helios, 2025](https://arxiv.org/abs/2511.05465) | [Gate zones 750 µm apart](https://arxiv.org/abs/2511.05465) (D) | We did not find it in the paper | [About 70 µs](https://arxiv.org/abs/2511.05465) (M) | [Any pair, by moving ions](https://arxiv.org/abs/2511.05465) (D); [about 55 ms for each layer of random pairs](https://arxiv.org/abs/2511.05465) (company estimate) | [273 signals for 98 qubits](https://arxiv.org/abs/2511.05465), 2.8 each, plus lasers (D) |
| **Trapped ion, current in the chip:** [Oxford Ionics, 2024](https://arxiv.org/abs/2407.07694) | [Zones about 350 µm long](https://arxiv.org/abs/2407.07694) (D) | [About 5 K](https://arxiv.org/abs/2407.07694) (M) | [About 120 µs, two pulses of 60](https://arxiv.org/abs/2407.07694) (M) | [Any pair, by moving ions](https://arxiv.org/abs/2407.07694) (P) | [6 to 10 electrodes for each zone](https://arxiv.org/abs/2407.07694) (D) |
| **Neutral atom:** [Harvard and QuEra, 2023](https://arxiv.org/abs/2312.03982) | [Pairs 2 µm apart or less, sites at least 10 µm](https://arxiv.org/abs/2312.03982) (D) | We did not find it for this machine. At Caltech: [room-temperature chamber](https://arxiv.org/abs/2403.12021) (D), [atoms at about 4 µK](https://arxiv.org/abs/2403.12021) (that paper's estimate) | [270 ns](https://arxiv.org/abs/2312.03982) (M) | Any pair within reach, by moving atoms; [about 200 µs a move](https://arxiv.org/abs/2312.03982) (M) | [Two waveforms move a grid](https://arxiv.org/abs/2312.03982), plus lasers (D) |
| **Photonic:** [PsiQuantum, 2024](https://arxiv.org/abs/2404.17570) | No fixed qubit. [Switch section 2 mm long](https://arxiv.org/abs/2404.17570) (D) | [About 2 K](https://arxiv.org/abs/2404.17570) (M) | No like-for-like figure. [Pulses at 125 MHz](https://arxiv.org/abs/2404.17570), one each 8 ns (M) | Guides, and fibre [shown over 42 m](https://arxiv.org/abs/2404.17570) (M) | [Over 1,000 electrical and up to 200 optical connections a package](https://arxiv.org/abs/2404.17570), in its most complex systems (D) |
| **Majorana:** [Microsoft, 2025](https://arxiv.org/abs/2502.12252)† and [2026](https://arxiv.org/abs/2606.03884)† | [Wires 3.5 µm long](https://arxiv.org/abs/2606.03884)† (D); [qubit about 5 × 3 µm](https://arxiv.org/abs/2502.12252)† (P) | [About 50 mK, of the electrons](https://arxiv.org/abs/2401.09549) (M, 2025 device) | [About 1 µs](https://arxiv.org/abs/2606.03884)† for operations in general (P) | [By joint measurements](https://arxiv.org/abs/2502.12252)† (P) | [Three gate layers](https://arxiv.org/abs/2606.03884)† (D) |

### How to read it

- **Gate time alone misleads.** Helios's gate is about 5,800 times slower than Google's of 2019 and 1,670 times slower than that of
  2024 (our own calculation: 70 µs / 12 ns and 70 µs / 42 ns). But transport sets the pace:
  [about 41 ms](https://arxiv.org/abs/2511.05465) of each 55 ms layer (our sum of parts timed on the company's simulator).
- **Slow kinds buy reach.** The superconducting and silicon devices in this table link neighbours only. Movable qubits can meet
  [almost any partner](https://arxiv.org/abs/2608.05010)†. Which is better depends
  on the error-correcting code, the subject of [section 7](07-error-correction-as-a-design-problem.md).

### Plans to keep apart from results

| Plan | Whose | What had been shown in the same paper |
| --- | --- | --- |
| [10,000 ion qubits on about 3.5 × 3.5 cm](https://arxiv.org/abs/2407.07694), with [50 to 100 analogue inputs](https://arxiv.org/abs/2407.07694) for moving them | Oxford Ionics | Seven zones, probed one at a time |
| [Arrays of more than 10,000 atoms](https://arxiv.org/abs/2312.03982), given stronger lasers and finer control | Harvard and QuEra | Up to 280 atoms in use |
| [More than 500 two-atom gates at once](https://arxiv.org/abs/2403.12021) in a large array | Caltech | 6,100 atoms held, no two-qubit gates |
| [A wafer that holds qubits by the million](https://arxiv.org/abs/2502.12252)† | Microsoft | None: the paper is a roadmap |

Looked up 26 December 2026.
