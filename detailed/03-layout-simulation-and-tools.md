# Layout, simulation and tools

**In short:** Layout turns a few circuit values into metal shapes, and a field solver turns the shapes back into values so that the two can be compared. Frequencies come out well, often within a few per cent. Couplings and linewidths come out worse, often by 10% or more. Frequency planning keeps neighbouring qubits out of each other's way, and today's fabrication spread makes that hard for some gate types. Open tools now reach from drawing to field solving. The published checks against real chips still lean mostly on paid solvers, and the last steps before mask-making are the least covered.

[Section 2](02-designing-the-circuit.md) ended with one worked **transmon**, a junction with a large capacitor across it: critical current 30.2 nA, junction inductance 10.9 nH, total capacitance 77.5 fF and a frequency of 5.21 GHz. This section asks what has to be drawn to get those values, and how anyone knows that the drawing is right.

The sources are research papers, linked to their free arXiv copies, and package pages on pypi.org. A † marks a paper for which we found no journal version. Results that a company reports about its own chips or methods are named as its claim.

## What is on the drawing

The nearest thing in board work is a microwave board with printed resonators. The comparisons in this table are ours.

| Item | On the chip | On a microwave board | Where the comparison breaks down |
| --- | --- | --- | --- |
| Line | A **coplanar waveguide**, or CPW: a centre strip with ground on both sides, [matched to the cables outside](https://arxiv.org/abs/2106.06173) | The same structure, larger | Every line cuts the ground in two |
| Resonator | A CPW [about 1 cm long for 5 GHz, folded to fit](https://arxiv.org/abs/2106.06173). Open at both ends it is a half-wave; with one end shorted, a quarter-wave | A printed stub or hairpin | It stores single photons, so tiny losses matter |
| Capacitor | Two metal pads, side by side | A chip capacitor or a patch | Its stray field reaches the neighbours |
| Inductor | A Josephson junction | A wound or printed part | Only the [junction's area](https://arxiv.org/abs/2411.16967) is drawn. The process sets the rest |
| Crossing | An **air bridge**, a small metal arch over a line | A via and a second layer | It adds process steps and some loss |

![A chip seen from above. A white signal line with dark gaps crosses a grey ground plane, and a pale air bridge crosses the line. Below it, a blue resonator is folded into three rows and ends near the qubit: two yellow pads joined by a thin lead with a small pink junction.](../visuals/03-lesson-layout.svg)

*The parts of the table in one picture. Nothing is to scale: the junction is drawn far too large, and the arrangement is only an illustration. Sources: [the practical guide](https://arxiv.org/abs/2106.06173) for line and resonator, [IBM](https://arxiv.org/abs/2009.00781) for the pads, [the design review](https://arxiv.org/abs/2411.16967) for the junction and [the 2013 test](https://arxiv.org/abs/1310.2325) for the bridge.*

IBM has published a transmon close to our example. The company describes a planar capacitor of [500 × 320 µm and a junction of about 0.1 × 0.1 µm](https://arxiv.org/abs/2009.00781), designed for [about 30 nA](https://arxiv.org/abs/2009.00781). So the qubit is roughly half a millimetre across, and the part that sets its frequency is a few thousand times smaller. A practical guide gives usual ranges of [6 to 16 nH and 50 to 125 fF](https://arxiv.org/abs/2106.06173). Our 10.9 nH and 77.5 fF sit inside both.

The junction itself brings [2 to 5 fF](https://arxiv.org/abs/2106.06173) of that capacitance. The pads and the couplings must supply the rest.

Larger processors use more than one surface. Google describes its 2019 chip as [two dies joined by indium bumps, made in 14 lithography layers](https://arxiv.org/abs/1910.11333), with ground-plane shielding against crosstalk.

One design review says that [new devices nearly always reuse parts of earlier ones](https://arxiv.org/abs/2411.16967). Teams combine and resize those parts, then simulate.

## From shapes to numbers

There is no simple formula for [the capacitance between two shapes in one plane](https://arxiv.org/abs/2411.16967). A **field solver** is needed. It splits the space into small cells, the **mesh**, and solves Maxwell's equations on them. Three kinds of run are used, with [three kinds of output](https://arxiv.org/abs/2411.16967):

| Run | What it gives | Board equivalent (ours) |
| --- | --- | --- |
| Electrostatic | A matrix of capacitances between all separate pieces of metal | Extracting trace capacitance |
| **Eigenmode** | The frequencies at which the structure rings by itself, and how fast each dies away | Finding the resonances of an enclosure |
| Driven | S-parameters between ports | A simulated network analyser |

The junction is far too small and too quantum to mesh as a real object. It is entered as [an inductor with a small capacitor](https://arxiv.org/abs/2106.06173), and the metal as [a perfectly conducting sheet](https://arxiv.org/abs/2106.06173).

### A worked capacitance

A 2025 University of Queensland paper prints the [capacitances of a transmon with two floating pads](https://arxiv.org/abs/2511.01220)†, taken from an open solver. Between the pads there are 31.145 fF. The first pad has 30.006 fF to ground and 19.463 fF to the resonator. The second has 35.370 fF and 2.044 fF. What does the junction see? This is our own calculation, treating the resonator as ground:

1. First pad to everything else: 30.006 + 19.463 = 49.469 fF.
2. Second pad to everything else: 35.370 + 2.044 = 37.414 fF.
3. These two are in series: 49.469 × 37.414 / 86.883 = 21.303 fF.
4. Add the direct path: 31.145 + 21.303 = **52.4 fF**.

By the formula of section 2 that gives a charging energy of 19.370 / 52.45 = 0.369 GHz, where 19.370 is our example's 0.25 GHz × 77.48 fF. To reach 77.5 fF, this layout would need about 48% more capacitance in total. The junction's own few femtofarads would supply a small part of it.

### Trusting the run

A coarse mesh gives a wrong answer. The review gives working rules:

- Start with at least [three cells across every strip and gap](https://arxiv.org/abs/2411.16967). For a 10 µm strip with 6 µm gaps, that means cells of no more than 3.3 and 2 µm.
- For energy participation (explained below), start with cells at the junction's stand-in element [under a tenth of its size](https://arxiv.org/abs/2411.16967).
- Refine until the result changes by [less than 0.05%](https://arxiv.org/abs/2411.16967), then run at least one more pass.
- Use the [cold value of the substrate's dielectric constant](https://arxiv.org/abs/2411.16967). The papers here use [11.45](https://arxiv.org/abs/2511.01220)† and [11.49](https://arxiv.org/abs/2511.09041)† for silicon.

![The same line twice, seen from above: a yellow strip with a dark gap on both sides. On the left, one cell spans each gap and one the strip. On the right, three cells span each gap and three the strip.](../visuals/03-lesson-mesh.svg)

*Left, less than the first rule asks; right, where it says to start. The lengths of the cells along the line are only an illustration. Source: [the design review](https://arxiv.org/abs/2411.16967).*

Cost rises steeply with area. On a 16-core workstation, a 2 × 2 mm patch takes [minutes to hours, and a 10 × 10 mm one can take days](https://arxiv.org/abs/2411.16967). Large layouts are therefore better [simulated in pieces](https://arxiv.org/abs/2411.16967), each large enough, or overlapped, so that the cut edges do not matter.

One effect has no counterpart on a copper board. The electron pairs in a superconductor have inertia, which adds **kinetic inductance** to every line. In ordinary planar devices it is [small but not negligible](https://arxiv.org/abs/2106.06173). Commercial solvers [do not include it unaided](https://arxiv.org/abs/2411.16967), so designers add it by hand. The Queensland group's open flow [can include it](https://arxiv.org/abs/2511.01220)†.

## Three routes to the quantum model

The solver gives classical numbers. Three methods turn them into energy levels.

**Lumped oscillator model (LOM).** Cut the device into small cells. Find each cell's capacitance matrix, then join the cells as a [network of capacitors, inductors and junctions](https://arxiv.org/abs/2411.16967). The runs are small and quick. IBM, which described the method, calls it [more efficient than full-wave simulation](https://arxiv.org/abs/2103.10344)†.

**Energy participation (EPR).** Run one eigenmode simulation of the whole device. For each mode, ask [what fraction of its inductive energy sits in each junction](https://arxiv.org/abs/2010.00620). We read a mode with a fraction near 1 as a qubit, and one near 0 as a resonator.

**Black-box quantisation (BBQ).** Find the [impedance that the junction sees](https://arxiv.org/abs/1204.0587) across a band. Replace it by a chain of resonant circuits, then add the junction's curvature as a correction.

| Method | Where it fails |
| --- | --- |
| LOM | It [may miss distributed effects and higher modes](https://arxiv.org/abs/2411.16967). The cuts must fall where [little couples across them, or the pieces must overlap](https://arxiv.org/abs/2411.16967). IBM's own paper says that better agreement needs [a fuller description of distributed effects](https://arxiv.org/abs/2103.10344)† |
| EPR | It is [heavy for large systems](https://arxiv.org/abs/2411.16967), and it depends on [the field at the junction, usually the smallest feature](https://arxiv.org/abs/2411.16967). It is [best for weakly nonlinear circuits](https://arxiv.org/abs/2010.00620), and leaves out whatever modes the simulation leaves out |
| BBQ | It also [assumes weak nonlinearity, and neglects charge drift](https://arxiv.org/abs/1204.0587). It takes [at least two linked simulation steps](https://arxiv.org/abs/2411.16967) |

EPR shows why accuracy at the junction matters. The anharmonicity of a mode goes as [the square of its participation](https://arxiv.org/abs/2010.00620). By our own calculation, a participation of 0.95 instead of 1 lowers it by 1 − 0.95² = 10%, with the other values held fixed. EPR also carries its own check: a junction's participations across all modes [must add up to 1](https://arxiv.org/abs/2010.00620).

## Planning the frequencies

Every transmon has its own frequency, and each gate is a microwave tone. A **frequency collision** happens when a tone meant for one transition also [lands on another one nearby](https://arxiv.org/abs/2112.01634). It resembles two channels sharing a slot. The comparison is ours. It breaks down because no filter can separate them later, and because each qubit brings several transitions to avoid.

The rules depend on the gate. For fixed-frequency qubits with the **cross-resonance** gate, where one qubit is driven at its neighbour's frequency, IBM has published [a table of seven collision types](https://arxiv.org/abs/2009.00781). For neighbours, the limits mark where a model puts the gate error above about 1%, at an anharmonicity near −330 MHz. For qubits two steps apart, IBM assumes similar limits. Four of the seven:

| Do not let | Come within |
| --- | --- |
| Neighbours share a frequency | [17 MHz](https://arxiv.org/abs/2009.00781) |
| One qubit's 0–1 step equal its neighbour's 1–2 step | [30 MHz](https://arxiv.org/abs/2009.00781) |
| Half of a qubit's 0–2 energy equal its neighbour's 0–1 step | [4 MHz](https://arxiv.org/abs/2009.00781), in terms of the 0–2 energy |
| Two neighbours of the same control qubit share a frequency | [17 MHz](https://arxiv.org/abs/2009.00781) |

Another type sets order and distance: the driven qubit must be [higher than its target](https://arxiv.org/abs/2009.00781), but by [less than the anharmonicity](https://arxiv.org/abs/2112.01634). So the plan is a repeating pattern of a few frequencies. IBM's example uses [5.00, 5.07 and 5.14 GHz](https://arxiv.org/abs/2009.00781). A square grid needs [five values](https://arxiv.org/abs/2009.00781). The "heavy" lattices, with fewer links per qubit, need three.

![A line of frequency with three yellow bars at 5.00, 5.07 and 5.14 gigahertz. A pink zone reaches 17 megahertz to each side of every bar.](../visuals/03-lesson-frequency-plan.svg)

*A neighbour whose frequency falls in a pink zone is too close. The distances along the line are to scale. The values are those of IBM's example, and its other limits are not drawn. Source: [IBM](https://arxiv.org/abs/2009.00781).*

Section 2 found that each 1% of junction error moves our transmon by 27 MHz. By our own calculation, the 17 MHz window is then used up by an error of 17 / 27 = 0.6%. An error of 5% moves it by 135 to 139 MHz, about two 70 MHz steps.

The cost shows in **yield**, here the share of chips with no collision. These are IBM's own model results:

| Frequency spread, one standard deviation | Lattice | Collision-free |
| --- | --- | --- |
| 132 MHz, as made | Heavy hexagon, code distance 3 | [0.1%](https://arxiv.org/abs/2009.00781) |
| 14 MHz, after laser trimming | Heavy hexagon, distance 5 | [Nearly a third](https://arxiv.org/abs/2009.00781) |
| 10 MHz, not reached in that paper | Heavy hexagon, distance 5 | [92%](https://arxiv.org/abs/2009.00781) |
| 10 MHz | Square, distance 5 | [0.8%](https://arxiv.org/abs/2009.00781) |

**Distance** measures the size of an error-correcting code ([section 7](07-error-correction-as-a-design-problem.md)). Trimming means heating single junctions with a laser. A later IBM paper reports [18.5 MHz](https://arxiv.org/abs/2012.08475) precision from it in practice.

A Berkeley and Argonne study let an optimiser choose the frequencies, placing each [as far as possible from every collision](https://arxiv.org/abs/2112.01634). Even so, with cross-resonance gates and the best published spread, no lattice it tried reached [a 10% yield at 1,000 qubits](https://arxiv.org/abs/2112.01634). A gate whose drive frequency can be moved did better.

Tunable qubits move the problem from the mask to the control software. Google reports choosing [177 frequencies for 68 qubits](https://arxiv.org/abs/2308.02321) after the chip was made. It claims errors about [3.7 times lower](https://arxiv.org/abs/2308.02321) than with no optimisation. The gain carries over to 1,057 qubits [in simulation only](https://arxiv.org/abs/2308.02321).

## Ground, bridges and stray modes

**Ground must behave as one node.** In a CPW, both ground halves should sit at [the same voltage](https://arxiv.org/abs/1310.2325). Asymmetries and breaks in the line drive them apart, and a [**slotline mode**](https://arxiv.org/abs/1310.2325) then runs along the gap, carrying energy away. The remedy is to tie the halves together often.

![The same line twice, seen from above, with a grey half of the ground plane on each side. On the left, two pale bridges tie the halves together, and both are marked same voltage. On the right there are no bridges, one half is marked higher and the other lower, and pink waves run along the gaps.](../visuals/03-lesson-ground-halves.svg)

*Left, halves tied by air bridges; right, halves not tied, with the slotline mode in pink. Nothing is to scale. Source: [the 2013 air bridge paper](https://arxiv.org/abs/1310.2325).*

Wire bonds do this badly. A 1 mm bond has [about 1 nH, and an air bridge about a hundredth of that](https://arxiv.org/abs/1310.2325). At 5.2 GHz their reactances are 33 Ω and 0.33 Ω, by our own calculation from 2πfL. In a circuit simulation of a 1 mm slot, ten bridges cut the mode by [150 dB](https://arxiv.org/abs/1310.2325).

Bridges are not free. In that 2013 test, each one added [1.2 × 10⁻⁸ to the resonator's loss](https://arxiv.org/abs/1310.2325) at single-photon power. The bare resonator had a quality factor of [700,000](https://arxiv.org/abs/1310.2325), a loss of 1.43 × 10⁻⁶. By our own calculation, 20 bridges would add about 17%. The review therefore reports a compromise: [bridges wherever possible, but few near qubits](https://arxiv.org/abs/2411.16967).

**The chip and its box are cavities.** The substrate can ring as a block. By the formula for an ideal closed box, a 10 × 10 mm silicon chip has its first mode at [6.20 GHz, and a 5 × 5 mm one at 12.41 GHz](https://arxiv.org/abs/2012.01438). The frequency falls in proportion to the side. By our own calculation, a square chip of 10 × 6.20 / 5.21 = 11.9 mm would, by the same formula, ring at about our qubit's frequency. Among the remedies:

- a long, narrow chip: [20 × 5 mm raises the mode to 9.04 GHz](https://arxiv.org/abs/2012.01438) for the same area;
- metal vias through the silicon, which push such modes up. The review says these have [not yet been widely used in public work](https://arxiv.org/abs/2411.16967);
- a metal pillar through the chip that joins lid to base. An Oxford group [built this with four qubits](https://arxiv.org/abs/2107.11140), and predicts from simulation that it can be tiled to any size.

**Crosstalk falls with distance, up to a point.** The plain cure is to [move things apart](https://arxiv.org/abs/2411.16967). Larger pads work against that, because their [stray couplings reach further](https://arxiv.org/abs/2411.16967). A 2026 ETH Zurich study measured two strong causes on flat chips: [drive lines that run close to a qubit they do not serve, and drive lines taken across the coupler between two qubits by an air bridge](https://arxiv.org/abs/2606.02440)†. In its crossing tests, the wrong qubit received [between 2 dB more and 9 dB less power](https://arxiv.org/abs/2606.02440)† than the right one. For passing lines, the direct coupling fades first. At larger distances, [the field in the package dominates](https://arxiv.org/abs/2606.02440)†. A simulation of the chip without its box would miss that.

The edge of the chip counts too. An MIT simulation of a 5 × 5 mm chip gave crosstalk of [−8 dB near 5.5 GHz with no grounding bonds, and below −40 dB up to 8 GHz with four between signal lines](https://arxiv.org/abs/2012.01438).

**A wanted coupling must be kept small as well.** The guide works out that a drive line coupled by 0.1 fF limits a 65 fF, 5 GHz qubit to [132 µs](https://arxiv.org/abs/2106.06173). The same formula, C_Σ / (ω² × 50 Ω × C_c²), gives 144 µs for ours, by our own calculation. A tenth of a femtofarad is a design value here.

[Section 6](06-package-cryostat-control-and-calibration.md) covers the box, bonds and cables.

## Open tools, as of December 2026

We read the pypi.org page of each package on 26 December 2026. The last column joins what the pages and papers state to our own reading of what they leave out.

| Tool and version | Licence | Covers | Does not do |
| --- | --- | --- | --- |
| [Quantum Metal 0.10.2](https://pypi.org/project/quantum-metal/), 25 November 2026 | Apache 2.0 | Parametric layout, export, starter rule checks. Optional installs add a new field solver, and capacitance through Elmer | Palace links and more rule checks are [still on its roadmap](https://pypi.org/project/quantum-metal/). HFSS and Q3D runs need a paid licence |
| [KQCircuits 4.9.20](https://pypi.org/project/kqcircuits/), 2 December 2026 | GPL 3.0 | Layout library from the company IQM, on KLayout, with [basic rule checks](https://arxiv.org/abs/2604.11379)† | Solve fields. [Wafer planning and mask data](https://arxiv.org/abs/2604.11379)† need other tools |
| [KLayout 0.30.14](https://pypi.org/project/klayout/), 22 November 2026 | GPL 3.0 or later | Reading, drawing and scripting layouts, from Python. KLayout itself also takes [rule decks](https://pypi.org/project/quantum-metal/) | Know what a qubit is, or solve fields |
| [gdsfactory 9.51.0](https://pypi.org/project/gdsfactory/), 14 September 2026 | [MIT](https://pypi.org/pypi/gdsfactory/json) | General chip layout in Python, with links to solvers and checkers | [Complete manufacturing data](https://arxiv.org/abs/2604.11379)†. It has no solver of its own |
| [QPDK 0.4.4](https://pypi.org/project/qpdk/), 5 December 2026 | MIT | Qubits, resonators, bumps and vias for gdsfactory | Stand for a real factory's process. It is generic. Full checking is in a [commercial extension](https://pypi.org/project/qpdk/) |
| [Palace](https://pypi.org/project/palace-fem/), from Amazon | Apache 2.0 | Electrostatic, eigenmode and driven runs; energy participation | Draw layouts, or give qubit levels directly |
| [pyEPR 1.0.2](https://pypi.org/project/pyEPR-quantum/), 28 September 2026 | BSD 3-Clause | Energy participation, then energy levels | Solve fields. The usual route starts from a paid HFSS run |
| [scqubits 5.0](https://pypi.org/project/scqubits/), 7 December 2026 | BSD 3-Clause | Energy levels from circuit values | Read a layout |
| [SQuADDS 0.5.5](https://pypi.org/project/SQuADDS/), 18 December 2026 | MIT | A database of simulated designs, some checked by measurement, searchable by target values | Replace the final simulation. One model that suggests transmon shapes misses the target anharmonicity [by a median 14.4%](https://pypi.org/project/SQuADDS/) |

Three notes on upkeep:

- **Qiskit Metal is now Quantum Metal.** IBM began it, and a community runs it. The old package name still installs [version 0.1.5 of June 2023](https://pypi.org/project/qiskit-metal/), so check which one a tutorial uses.
- **Palace's version is unclear on PyPI.** The package there is [0.1.0 of July 2025](https://pypi.org/project/palace-fem/). A web search lists version 0.20.0 on the project's GitHub page, which we could not open.
- **Upkeep is uneven.** pyEPR went from June 2023 to May 2026 [without a release](https://pypi.org/project/pyEPR-quantum/), then had seven in five months. PyPI lists [one maintainer for Quantum Metal](https://pypi.org/project/quantum-metal/), which shows who may upload, not how many contribute. Fix the versions for any project that must be repeatable.

The Queensland group links [Qiskit Metal, a mesher, Palace and a viewer](https://arxiv.org/abs/2511.01220)† in one open flow. A Tsinghua group runs Palace from [a single layout file](https://arxiv.org/abs/2511.09041)†.

## Where paid tools remain

- **Field solving.** The review calls Ansys HFSS and Q3D, and COMSOL, [the most used in the community](https://arxiv.org/abs/2411.16967), with Palace and Elmer gaining. Three of the five accuracy tests in the next part used Ansys tools.
- **Large arrays.** Google's 2026 methods for finding the coupling between qubits and package modes, tried on a 10 × 10 array, are [written for commercial solvers](https://arxiv.org/abs/2609.22442)†.
- **Full physical checking.** For mature manufacturing files, Qiskit Metal is usually [joined to tools from vendors such as Cadence or Siemens](https://arxiv.org/abs/2604.11379)†. A 2026 survey by the makers of a rival tool sums up the field as ["strong front-end, weak back-end"](https://arxiv.org/abs/2604.11379)†.

Guess: the gap in solving is more one of trust and convenience than of physics. In the Queensland tests Palace agreed with COMSOL and HFSS to [about 0.16% in frequency](https://arxiv.org/abs/2511.01220)† and [0.3% in capacitance](https://arxiv.org/abs/2511.01220)†. That shows agreement between solvers, not with a chip.

## How close simulation comes

| Test | Frequency | Coupling, anharmonicity, linewidth | What was adjusted |
| --- | --- | --- | --- |
| Yale, 2021: EPR, [8 devices, 15 qubits](https://arxiv.org/abs/2010.00620) | [1%](https://arxiv.org/abs/2010.00620) | [5% for large nonlinear terms, 10% for small ones](https://arxiv.org/abs/2010.00620) | Junction energy, [by up to 10%](https://arxiv.org/abs/2010.00620) |
| Yale, 2012: BBQ, [6 transmons in metal cavities](https://arxiv.org/abs/1204.0587) | [Under 1%](https://arxiv.org/abs/1204.0587) | [Within 10%](https://arxiv.org/abs/1204.0587), the authors say; one shift in their table is 41% off, by our own calculation | [Junction capacitance](https://arxiv.org/abs/1204.0587) |
| Southern California, 2024: LOM and eigenmode, [6 qubit-resonator pairs](https://arxiv.org/abs/2312.13483) | [3.8%, resonators](https://arxiv.org/abs/2312.13483) | [4.1% anharmonicity, 10.4% coupling, 16.9% linewidth](https://arxiv.org/abs/2312.13483) | Solver settings, tuned until they matched |
| Queensland, 2025: open tools, [8 transmons](https://arxiv.org/abs/2511.01220)† | [6.0% qubits, 3.5% resonators](https://arxiv.org/abs/2511.01220)† | [13% anharmonicity, 25% coupling](https://arxiv.org/abs/2511.01220)† | Junction energy: from measurement for five qubits, from [an earlier paper's simulated values](https://arxiv.org/abs/2511.01220)† for three |
| Tsinghua, 2025: Palace, [4 resonators](https://arxiv.org/abs/2511.09041)† | [0.3%](https://arxiv.org/abs/2511.09041)† | [3 of 4 line couplings within 16%](https://arxiv.org/abs/2511.09041)†; the fourth is 25% off, by our own calculation | We noted none |

The error measures differ: the third and fourth rows are root-mean-square, the rest are limits or typical figures. The third and fourth are not independent: [five of Queensland's eight qubits](https://arxiv.org/abs/2511.01220)† are on the Southern California device. The table is a guide and not a ranking.

Three lessons:

- **Qubit frequency is rarely a true prediction.** In the three tests that report it, the junction was fitted or measured first or, for three Queensland qubits, worked out from an earlier simulation. What is tested is the rest of the circuit.
- **Couplings suffer most.** Etching leaves metal [narrower than drawn](https://arxiv.org/abs/2312.13483), which the Southern California group expects to add about 3% to the simulated coupling. Air bridges left out of the model may add more.
- **Good settings can mislead.** The same group warns of [overfitting a simulation](https://arxiv.org/abs/2312.13483) so that it matches one device and fails on similar ones. It tests one set of settings against several devices.

An accuracy of 1% at 5.21 GHz is 52 MHz, three times IBM's 17 MHz window. But Rigetti reports that on a single chip a shared error of a few per cent does [little harm](https://arxiv.org/abs/2407.06425), because only the differences between neighbours count. [Section 4](04-materials-process-and-yield.md) shows a measured case, where those still scattered by [32 MHz](https://arxiv.org/abs/2608.27789)†. In IBM's model too, [the steps matter and the absolute values do not](https://arxiv.org/abs/2009.00781).

## Before the masks are made

We found no public checklist that the field shares. The steps below are gathered from several sources.

1. **Correct for the process.** Draw features [wider or narrower to offset the etching](https://arxiv.org/abs/2411.16967), then simulate the shape expected on the chip.
2. **Rule check (DRC).** As on boards: [widths, gaps, overlaps](https://arxiv.org/abs/2411.16967). Each violation is fixed or waived with a reason.
3. **Layout against schematic (LVS).** For a quantum chip this means the [number of junctions and what each connects to](https://arxiv.org/abs/2604.11379)†. An IBM patent describes working back from the drawing: [find each line's length, and so its frequency](https://patents.google.com/patent/US10599805B2/en), trace what it joins, and compare the result with the intended schematic.
4. **Ground continuity.** A broken ground plane is an electrical fault here, because it [allows slotline modes](https://arxiv.org/abs/2604.11379)†.
5. **Hidden modes.** The same patent adds [a simulation of the lines to look for unwanted resonances](https://patents.google.com/patent/US10599805B2/en).

Published limits show how far the rules belong to one process. The CMC Microsystems figures are as quoted in the 2026 paper; we did not open the kit itself.

| Rule | One 2026 rule set† | The other source |
| --- | --- | --- |
| Smallest CPW gap | [3 µm](https://arxiv.org/abs/2604.11379)† | [2 µm](https://arxiv.org/abs/2604.11379)†, in the CMC Microsystems design kit |
| Junction alignment | [±50 nm](https://arxiv.org/abs/2604.11379)† | [±100 nm](https://arxiv.org/abs/2604.11379)†, same kit |
| Clearance to chip edge | [200 µm](https://arxiv.org/abs/2604.11379)† | [100 µm](https://arxiv.org/abs/2604.11379)†, same kit |
| Air bridge span | [50 to 100 µm](https://arxiv.org/abs/2604.11379)† | [2 to 50 µm made reliably](https://arxiv.org/abs/1310.2325) in the 2013 process |

The last row barely overlaps. A rule deck copied from another laboratory can reject good designs and pass bad ones.

When a chip misses its targets and fabrication is not to blame, the review lists the usual faults in the simulation: [missing geometry, a loose mesh, and fabrication bias or kinetic inductance left out](https://arxiv.org/abs/2411.16967). Errors in turning the results into energy levels are [the other usual cause](https://arxiv.org/abs/2411.16967). All of these can be examined before the masks are ordered. The junction cannot. That is where [section 4](04-materials-process-and-yield.md) begins.

Looked up 26 December 2026.
