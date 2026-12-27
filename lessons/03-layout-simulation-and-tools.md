# Layout, simulation and tools

A circuit has values, and a chip has shapes. This lesson follows the way from one to the other for a superconducting chip, and shows how to test a drawing before it is made. The example is a transmon, a qubit made of a junction with a large capacitor across it. Its values are 10.9 nH, 77.5 fF and 5.21 GHz.

The mark † stands for a preprint: no journal version of the paper was found. What a company reports about its own chips or methods is its own claim.

## The order of the work

Drawing turns values into metal. A field solver, a program that calculates the fields around the metal, turns the shapes back into values. The two sets are compared, and the loop repeats until they agree. The line below adds the steps before and after that loop. No checklist shared by the whole field was found, so the steps are gathered from several sources.

![Four boxes in a ring: circuit values, metal shapes, field solver, values again](../visuals/03-lesson-loop.svg)

![Timeline](../interactive/03-timeline-order-of-work.json)

More sources: Step 4, the compromise ([arxiv.org](https://arxiv.org/abs/2411.16967)).

## What is on the drawing

The nearest thing you may know is a microwave board with printed resonators. Click each number to see what matches and where the comparison breaks down. The size may surprise you: the junction, which sets the frequency together with the capacitor, is a few thousand times smaller than the qubit.

![Diagram](../interactive/03-layout.json)

Sources: Signal line and resonator ([arxiv.org](https://arxiv.org/abs/2106.06173)); Air bridge ([its loss](https://arxiv.org/abs/1310.2325), [the compromise](https://arxiv.org/abs/2411.16967)); Capacitor pads ([IBM](https://arxiv.org/abs/2009.00781)); Junction ([its area](https://arxiv.org/abs/2411.16967), [IBM’s size](https://arxiv.org/abs/2009.00781), [in the solver](https://arxiv.org/abs/2106.06173)); Ground plane ([arxiv.org](https://arxiv.org/abs/1310.2325)); Edge of the chip ([clearances](https://arxiv.org/abs/2604.11379)†, [MIT’s simulation](https://arxiv.org/abs/2012.01438)). The comparisons with a board were made for these notes.

**Ground needs care.** On a chip, a line and its ground share one plane, so each line splits the ground. The halves must be [at the same voltage](https://arxiv.org/abs/1310.2325). Wire bonds tie them badly: a 1 mm bond has [about 1 nH, an air bridge about a hundredth of that](https://arxiv.org/abs/1310.2325).

![Left, two halves of ground tied by bridges; right, halves not tied and a stray wave in the gaps](../visuals/03-lesson-ground-halves.svg)

## Planning the frequencies

Each transmon has its own frequency, and each gate, one small operation, is a microwave tone. A **collision** happens when a tone [also hits a transition it was not meant for](https://arxiv.org/abs/2112.01634). The rules depend on the gate. The picture uses IBM’s numbers for the cross-resonance gate, in which one qubit is driven at its neighbor’s frequency.

![Three frequencies 70 MHz apart, each with a zone of 17 MHz to both sides](../visuals/03-lesson-frequency-plan.svg)

Sources: the [17 MHz limit and the three frequencies](https://arxiv.org/abs/2009.00781), both from IBM.

By a calculation made for these notes, a junction error of only 0.6% uses up the 17 MHz in the example. The price is yield, here the share of chips without a collision. In IBM’s model of one lattice, nearly a third pass with a spread (one standard deviation) of [14 MHz, reached by trimming junctions with a laser](https://arxiv.org/abs/2009.00781). At 10 MHz, which that paper did not reach, the figure is [92%](https://arxiv.org/abs/2009.00781).

## Choosing a simulation and checking it

No simple formula gives [the capacitance between two shapes in one plane](https://arxiv.org/abs/2411.16967), so a solver is needed. It works on a **mesh**, many small cells that fill the space. A coarse mesh gives a wrong answer. The picture shows where one design review says to start.

![A line divided into one cell and into three cells across each strip and gap](../visuals/03-lesson-mesh.svg)

The chart first picks a method and then questions its answer. It uses two new words. A mode is one way in which a structure can ring. A circuit is weakly nonlinear if its energy steps are almost, but not quite, equal.

![Flow chart](../interactive/03-choose-and-check.json)

Sources: the picture and LOM ([arxiv.org](https://arxiv.org/abs/2411.16967)); EPR ([method and check](https://arxiv.org/abs/2010.00620), [its weight](https://arxiv.org/abs/2411.16967)); BBQ ([method](https://arxiv.org/abs/1204.0587), [linked steps](https://arxiv.org/abs/2411.16967)); mesh, refinement, dielectric constant and usual faults ([arxiv.org](https://arxiv.org/abs/2411.16967)); kinetic inductance ([arxiv.org](https://arxiv.org/abs/2106.06173)); the 52.4 fF layout, and agreement between solvers ([arxiv.org](https://arxiv.org/abs/2511.01220)†); tuned settings ([arxiv.org](https://arxiv.org/abs/2312.13483)).

## How close simulation comes

Five published tests compare simulation with real chips. Read the last column first: where something was adjusted to fit, less was truly predicted. The error measures differ, so this is not a ranking. Anharmonicity is the difference between a qubit’s first two energy steps, and linewidth tells how fast a resonance dies away.

| Test | Frequency | Other values | Adjusted first |
| --- | --- | --- | --- |
| Yale, 2021, 15 qubits | [1%](https://arxiv.org/abs/2010.00620) | [5% for large nonlinear terms, 10% for small ones](https://arxiv.org/abs/2010.00620) | [Junction energy, by up to 10%](https://arxiv.org/abs/2010.00620) |
| Yale, 2012, 6 transmons | [Under 1%](https://arxiv.org/abs/1204.0587) | [Within 10%](https://arxiv.org/abs/1204.0587), the authors say. One shift in their table is 41% off, by a calculation made for these notes | [Junction capacitance](https://arxiv.org/abs/1204.0587) |
| Southern California, 2024, 6 qubit-resonator pairs | [3.8%, resonators](https://arxiv.org/abs/2312.13483) | [Anharmonicity 4.1%, coupling 10.4%, linewidth 16.9%](https://arxiv.org/abs/2312.13483) | Solver settings |
| Queensland, 2025, 8 transmons, open tools | [6.0% qubits, 3.5% resonators](https://arxiv.org/abs/2511.01220)† | [Anharmonicity 13%, coupling 25%](https://arxiv.org/abs/2511.01220)† | [Junction energy](https://arxiv.org/abs/2511.01220)†, measured for five qubits and from earlier simulated values for three |
| Tsinghua, 2025, 4 resonators, Palace | [0.3%](https://arxiv.org/abs/2511.09041)† | [3 of 4 line couplings within 16%](https://arxiv.org/abs/2511.09041)†. The fourth is 25% off, by a calculation made for these notes | None noted |

Sources: [Yale 2021](https://arxiv.org/abs/2010.00620); [Yale 2012](https://arxiv.org/abs/1204.0587); [Southern California](https://arxiv.org/abs/2312.13483); [Queensland](https://arxiv.org/abs/2511.01220)†; [Tsinghua](https://arxiv.org/abs/2511.09041)†. Five of Queensland’s eight qubits are on the Southern California device, so those two tests are not independent.

In most of these tests, couplings and linewidths come out worse than frequencies. For the couplings, the Southern California group expects etching to play a part, because it leaves metal [narrower than it was drawn](https://arxiv.org/abs/2312.13483).

## Open tools, as of December 2026

No tool in this table does the whole job. The last column matters most when you plan a project. It joins what the pages and papers state to a reading of what they leave out.

| Tool | What it does | What it does not do |
| --- | --- | --- |
| [Quantum Metal 0.10.2](https://pypi.org/project/quantum-metal/) | Draws layouts from parameters, exports them, starter rule checks | More rule checks and links to Palace are still planned. Runs in HFSS and Q3D need a paid license |
| [KQCircuits 4.9.20](https://pypi.org/project/kqcircuits/) | Layout library from the company IQM | Solve fields. [Mask data](https://arxiv.org/abs/2604.11379)† needs other tools |
| [KLayout 0.30.14](https://pypi.org/project/klayout/) | Reads, draws and scripts layouts | Know what a qubit is, or solve fields |
| [Palace](https://pypi.org/project/palace-fem/), from Amazon, current version unclear | Electrostatic, eigenmode and driven runs, and energy participation | Draw layouts, or give qubit levels directly |
| [pyEPR 1.0.2](https://pypi.org/project/pyEPR-quantum/) | Energy participation, then energy levels | Solve fields. The usual route starts from a paid HFSS run |
| [scqubits 5.0](https://pypi.org/project/scqubits/) | Energy levels from circuit values | Read a layout |
| [SQuADDS 0.5.5](https://pypi.org/project/SQuADDS/) | A database of simulated designs, some checked by measurement | Replace the final simulation |

Sources: the package pages linked in the table, read on 26 December 2026, and [a 2026 preprint](https://arxiv.org/abs/2604.11379)† by the makers of a rival tool.

Paid solvers from Ansys and COMSOL are still [the most used in the community](https://arxiv.org/abs/2411.16967), one review says. Three of the five tests above used Ansys tools.

## Flash cards

The cards repeat the main words and ideas. Say your answer aloud before you turn a card. A few facts, such as Google’s way of choosing frequencies and the ringing of the chip itself, appear only here.

![Flash cards](../interactive/03-flash-cards.json)

More sources: DRC ([arxiv.org](https://arxiv.org/abs/2411.16967)).

## Check yourself

Seven questions cover the runs, the mesh, the frequencies and the tools. Each has one right answer, and a short reason follows. If a reason surprises you, go back to that part of the lesson.

![Quiz](../interactive/03-quiz.json)

## Read more

The [full section](../detailed/03-layout-simulation-and-tools.md) has more collision limits, two further tools, every license, and published rule values. The circuit values come from [section 2](../detailed/02-designing-the-circuit.md). Why junctions vary is in [section 4](../detailed/04-materials-process-and-yield.md).

Looked up 26 December 2026.
