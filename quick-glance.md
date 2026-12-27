# Quick glance: quantum chips and their design

Each block sums up one detailed section. A **qubit** is the [unit of quantum data](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md): it has two usable states and can hold a weighted mix of both.

† marks a paper with no journal version found. "Own calculation" marks a sum worked out in the section, not a measurement.

![Overview: from idea through circuit, layout and making to tuning and error correction, with other kinds of qubit on a separate path](visuals/00-overview.svg)

## 1. From idea to chip

- **Idea:** In May 1981 Richard Feynman proposed [quantum computers for imitating quantum systems](https://arxiv.org/abs/2106.10522).
- **Reason:** In 1994 Peter Shor presented [quantum methods for factoring](https://arxiv.org/abs/quant-ph/9508027). [RSA encryption](https://arxiv.org/abs/quant-ph/9508027) relies on factoring being hard.
- **Specification:** David DiVincenzo's [five requirements](https://arxiv.org/abs/quant-ph/0002077) of 2000 are well-understood qubits in growing numbers, a clean start, lasting states, a universal set of gates, and measurement of one chosen qubit.
- **Transmon, 2007:** [A large added capacitor](https://arxiv.org/abs/cond-mat/0703002) makes sensitivity to charge fall [exponentially](https://arxiv.org/abs/cond-mat/0703002). The uneven spacing of energy levels shrinks [far more gently](https://arxiv.org/abs/cond-mat/0703002).
- **Caution:** Google put its 2019 chip's task of about 200 seconds at [10,000 years](https://arxiv.org/abs/2111.03011) for an ordinary computer. In 2024 a team using 1,432 graphics chips was [seven times faster than the chip](https://arxiv.org/abs/2406.18889).

[Full section](detailed/01-from-idea-to-chip.md)

## 2. Designing the circuit

- **Key part:** A Josephson junction, a thin barrier between superconductors, acts as [a nonlinear inductor](https://arxiv.org/abs/2005.12667). It makes the energy steps unequal, so one step can be driven alone.
- **Example, own calculation:** By [the usual formula](https://arxiv.org/abs/2005.12667), a 30.2 nA junction and 77.5 fF give about 5.23 GHz; a full solution gives 5.21. A 5% junction error moves that by up to 139 MHz.
- **Pulse length:** Too long, and the qubit [decays](https://arxiv.org/abs/0901.0534). Too short, and it [leaks out of levels 0 and 1](https://arxiv.org/abs/2005.12667).
- **Two-qubit gates:** Turning the coupling off is [the hard part](https://arxiv.org/abs/2005.12667). A tunable coupler has [a bias point where two paths cancel](https://arxiv.org/abs/1803.09813), but needs [more wiring](https://arxiv.org/abs/1910.11333).
- **Readout:** The qubit's state [shifts a resonator](https://arxiv.org/abs/1904.06560). A [Purcell filter](https://arxiv.org/abs/1904.06560) lets the resonator's signal out while nearly isolating the qubit.
- **Error budget:** In Google's simulation of its 72-qubit chip, two-qubit gates take [41%](https://arxiv.org/abs/2408.13687), not counting crosstalk and leakage, and readout [11%](https://arxiv.org/abs/2408.13687). The model was [20% too optimistic](https://arxiv.org/abs/2408.13687).

[Full section](detailed/02-designing-the-circuit.md)

## 3. Layout, simulation and tools

- **Drawing:** The layout sets only [the junction's area](https://arxiv.org/abs/2411.16967). The process sets the rest.
- **Simulation:** A field solver turns shapes back into circuit values. One review's rule: refine until results change by [less than 0.05%](https://arxiv.org/abs/2411.16967), then run at least one more pass.
- **Frequency plan:** For one gate type, IBM's model keeps neighbors at least [17 MHz](https://arxiv.org/abs/2009.00781) apart. In the example, a 0.6% junction error uses that up (own calculation).
- **Ground:** Air bridges, small metal arches, tie ground halves together with [about a hundredth of a 1 mm wire bond's inductance](https://arxiv.org/abs/1310.2325). Each adds [a little loss](https://arxiv.org/abs/1310.2325).
- **Accuracy:** One open-tool test on eight transmons was off by [6.0% in qubit frequency](https://arxiv.org/abs/2511.01220)† and [25% in coupling](https://arxiv.org/abs/2511.01220)† (root-mean-square). Its junction energies were [supplied, not predicted](https://arxiv.org/abs/2511.01220)†.
- **Tools, December 2026:** Open options include [Quantum Metal](https://pypi.org/project/quantum-metal/) and [KQCircuits](https://pypi.org/project/kqcircuits/) for layout, and [Palace](https://pypi.org/project/palace-fem/) for fields. One review calls the paid Ansys and COMSOL solvers [the most used](https://arxiv.org/abs/2411.16967).

[Full section](detailed/03-layout-simulation-and-tools.md)

## 4. Materials, process and yield

- **Loss:** Surface layers a few nanometers thick [often limit the qubit](https://arxiv.org/abs/2106.06173). Princeton's best qubit on silicon averaged [1.0 ms](https://arxiv.org/abs/2503.14798), at 2.4 GHz.
- **Spread:** The best process found varies by [1.8%](https://arxiv.org/abs/1909.09165) (one standard deviation) within a square centimeter, on test wafers. Holding the example within ±50 MHz needs every junction within about ±1.8% (own calculation), and even this process does not hold that reliably.
- **Trimming:** After laser heating of junctions, IBM reports frequencies scattered by [18.5 MHz](https://arxiv.org/abs/2012.08475) around a curve fitted to each chip.
- **Stacking:** Qubits and wiring can sit on two facing chips. In one simulation, a 1 µm change in the gap moved the qubit's capacitance by [2.6%](https://arxiv.org/abs/2112.02717).
- **Silicon spins:** Intel says [99.8%](https://arxiv.org/abs/2307.04812) of quantum dots, pockets for single electrons, could be formed on one wafer, [outermost dies excluded](https://arxiv.org/abs/2307.04812). Dots are not yet qubits: no published wafer count of qubits reaching a stated gate accuracy was found.

[Full section](detailed/04-materials-process-and-yield.md)

## 5. Ions, atoms, light and Majoranas

- **Ions:** The chip is [a pattern of electrodes](https://arxiv.org/abs/1904.04178); the qubit is a charged atom floating above. Quantinuum says its Helios machine runs [1,228 electrodes from 273 signals](https://arxiv.org/abs/2511.05465).
- **Neutral atoms:** Light holds the atoms, with no qubit chip. In a 2023 Harvard and QuEra machine, a gate took [270 ns](https://arxiv.org/abs/2312.03982) and a move [roughly 200 µs](https://arxiv.org/abs/2312.03982), without pick-up and set-down.
- **Light:** A lost photon is a lost qubit. PsiQuantum says useful computing needs [better parts than its first version has](https://arxiv.org/abs/2404.17570).
- **Majoranas:** Whether Microsoft's devices hold these states, shared between a wire's two ends, is disputed. Physicist Henry Legg [challenges its test](https://arxiv.org/abs/2502.19560)†; Microsoft says his point [does not shift the results beyond chance](https://arxiv.org/abs/2504.13240)†.
- **Comparing:** Gate time alone misleads. Helios's two-qubit gate takes [about 70 µs](https://arxiv.org/abs/2511.05465), but [any two ions can meet](https://arxiv.org/abs/2511.05465). Google's 2019 chip took [12 ns](https://arxiv.org/abs/1910.11333), but links [nearest neighbors only](https://arxiv.org/abs/1910.11333). These are the companies' figures.

[Full section](detailed/05-ions-atoms-light-and-majoranas.md)

## 6. Package, cryostat, control and calibration

- **Package:** By formula, a 10 by 10 mm silicon chip rings at [6.20 GHz](https://arxiv.org/abs/2012.01438). MIT authors advise keeping such modes [above twice the highest qubit frequency](https://arxiv.org/abs/2012.01438).
- **Attenuators:** They cut noise from warmer stages but add their own, so they must be cold. One guide's usual wiring has [20 dB at 4 K and 20 dB at 20 mK](https://arxiv.org/abs/2106.06173), plus cable loss.
- **Heat:** From [ETH Zurich's measurements](https://arxiv.org/abs/1806.07862), about 500 steel drive cables would fill one cold stage by conduction alone (own calculation; the heat figure is uncertain by about half or more).
- **Reply:** About -117 dBm leaves the chip in an example based on [an ETH Zurich readout](https://arxiv.org/abs/1701.06933) (own calculation). [The first amplifier sets the noise](https://arxiv.org/abs/1904.06560), and later gain cannot repair loss before it.
- **Bring-up:** Simplified from [one guide](https://arxiv.org/abs/2106.06173): find the resonator, then the qubit, then tune pulses, readout and two-qubit gates.
- **Upkeep:** In 2019 Google reported [about 36 hours](https://arxiv.org/abs/1910.11333) of calibration after a new processor's first cooling, then [4 hours a day](https://arxiv.org/abs/1910.11333).

[Full section](detailed/06-package-cryostat-control-and-calibration.md)

## 7. Error correction as a design problem

- **Demand:** The surface code stores one protected (logical) qubit in a grid that needs [only neighbor links](https://arxiv.org/abs/1208.0928). A 2012 paper put its error threshold at [0.57% per step](https://arxiv.org/abs/1208.0928); just meeting it is useless, because [qubit counts climb steeply there](https://arxiv.org/abs/1208.0928).
- **Price:** For one error in a million cycles, Google estimates [1,457 qubits](https://arxiv.org/abs/2408.13687) per logical qubit. With [its 2019 wiring scheme](https://arxiv.org/abs/1910.11333), that means about 5,965 lines (own calculation, storage only).
- **Trade:** IBM estimates [288 qubits](https://arxiv.org/abs/2308.07915) for 12 logical ones in its gross code, against [nearly 3,000](https://arxiv.org/abs/2308.07915) in the surface code. The price is [six couplers per qubit](https://arxiv.org/abs/2308.07915), two of them long.
- **Decoder:** This ordinary computer works out what went wrong. Google says its own kept up with [1.1 µs cycles](https://arxiv.org/abs/2408.13687) at distance 5, but [without feedback into the circuit](https://arxiv.org/abs/2408.13687).
- **Shown, December 2026:** Google reports that each step up in code size (distance), up to 7, cut stored-qubit errors [2.14 times](https://arxiv.org/abs/2408.13687). For gates between logical qubits, only two papers showing a gain were found: [ions](https://arxiv.org/abs/2610.24077)†, by Quantinuum's account, and [atoms](https://arxiv.org/abs/2312.03982), if both blocks are decoded together, whose preparation was [not fault-tolerant beyond distance 3](https://arxiv.org/abs/2312.03982).
- **Planned:** IBM aims for [200 logical qubits in 2029](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling). That is a plan, not evidence.

[Full section](detailed/07-error-correction-as-a-design-problem.md)

Looked up 26 December 2026.
