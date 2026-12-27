# Materials, process and yield

A superconducting quantum chip has few layers, but it is hard to make well. Its surfaces must lose almost no energy, and a barrier a few nanometers thick must come out the same every time. Silicon spin qubits are made more like transistors and have other problems. This lesson follows both kinds through the factory, then asks what the published yields really count.

The mark † stands for a preprint: no journal version of the paper was found. What a company reports about its own chips or methods is its own claim.

## The order of the work

The main parts are a metal film and the **Josephson junctions**: two metal layers that overlap, [with a thin oxide between them](https://arxiv.org/abs/2106.06173). Steps 1 to 7 and 11 below follow one Princeton laboratory process from 2025. Steps 8 to 10 come from other groups, and their place in the line was chosen for this lesson.

![Timeline](../interactive/04-timeline-order-of-work.json)

Step 6 is the delicate one. The picture shows it with one common type of mask, a small bridge of resist.

![Three pictures: metal from the left, oxygen, then metal from the right, overlapping under a bridge](../visuals/04-lesson-two-angles.svg)

Sources: [thicknesses and time](https://arxiv.org/abs/2503.14798), [bridge mask](https://arxiv.org/abs/2106.05919).

## Where the energy goes

You know the loss tangent from board laminates. Here it is multiplied by the share of the field’s energy inside each material. The crystal holds [about 90%](https://arxiv.org/abs/2106.06173) but loses little. Surface layers a few nanometers thick hold a small share, yet they are [often what limits the qubit](https://arxiv.org/abs/2106.06173).

Better materials have helped. Princeton’s tantalum qubits on silicon had a [mean lifetime of 0.45 ms over 45 qubits](https://arxiv.org/abs/2503.14798). The best one averaged [1.0 ms](https://arxiv.org/abs/2503.14798), at 2.4 GHz. Compare lifetimes only with the frequency beside them: at equal quality, a lower frequency means a longer life.

## Inside a joined pair of chips

On one flat chip, the control lines for the inner qubits [run out of room](https://arxiv.org/abs/1912.10942). So the wiring moves to a second chip, turned face to face with the first. Click each number to see what the part does and what can go wrong there.

![Diagram](../interactive/04-flip-chip.json)

Sources: Substrate, Surface layer and Capacitor pad ([arxiv.org](https://arxiv.org/abs/2106.06173), [metals](https://arxiv.org/abs/2503.14798)); Junction ([resistance](https://arxiv.org/abs/2106.05919), [thickness](https://arxiv.org/abs/2009.00781)); Gap and Diffusion barrier ([arxiv.org](https://arxiv.org/abs/2112.02717)); Indium bump ([bonding](https://arxiv.org/abs/2112.02717), [resistance left over](https://arxiv.org/abs/2505.04337)†); Through-silicon via ([arxiv.org](https://arxiv.org/abs/1912.10942)).

A second chip need not hurt. Most of the single-qubit devices from Chalmers averaged [over 90 µs](https://arxiv.org/abs/2112.02717), no worse than its flat chips.

## Why junctions are trimmed

The example qubit of these notes, at 5.21 GHz, may miss by 50 MHz. That allows its junction energy to be off by about 1.8%. The best process found has a standard deviation of [1.8% within a square centimeter](https://arxiv.org/abs/1909.09165), and IBM calls a variation of [2 to 4%](https://arxiv.org/abs/2012.08475) typical. A standard deviation is not a limit, as the picture shows.

![A bell curve: 68% of junctions fall within 1.8% of the target](../visuals/04-lesson-spread.svg)

Sources: the [spread of 1.8%](https://arxiv.org/abs/1909.09165). The shares were calculated for these notes.

The remedy is like that for a thin-film resistor: make the value low, measure it, trim it up. IBM trimmed with a laser and then measured a scatter of [18.5 MHz on 241 cold qubits](https://arxiv.org/abs/2012.08475), about a curve fitted to each chip. By a calculation made for these notes, an eight-qubit chip would then succeed about 95% of the time, if its average is exactly on target. The chart joins the practice of several groups. It is not the procedure of any one of them.

![Flow chart](../interactive/04-measure-trim-choose.json)

Sources: warm measurement and laser ([arxiv.org](https://arxiv.org/abs/2009.00781)); shorts and opens ([arxiv.org](https://arxiv.org/abs/2505.08424)†); the 0.3% window ([arxiv.org](https://arxiv.org/abs/2012.08475)); voltage pulses and shared shifts ([arxiv.org](https://arxiv.org/abs/2407.06425)); 3 of 64 chips ([arxiv.org](https://arxiv.org/abs/1909.09165)); screening and the 36-qubit processor ([arxiv.org](https://arxiv.org/abs/2608.27789)†); facing chip and tilt ([arxiv.org](https://arxiv.org/abs/2112.02717)). The sums in the first step and the advice on neighbors were made for these notes.

## From the laboratory to 300 mm

Evaporation at an angle leaves [differences across the wafer](https://arxiv.org/abs/2505.08424)†. The research center imec replaced it with [sputtering and plasma etching](https://arxiv.org/abs/2403.01312) on 300 mm wafers. The best qubits on its dies had a [median lifetime of 75 µs](https://arxiv.org/abs/2403.01312), well below the best laboratory values. The junctions aged slowly: resistance fell by [3.7% between day 5 and day 146](https://arxiv.org/abs/2403.01312). Uniformity is not better yet. Frequencies spread by [5 to 7% across the wafer](https://arxiv.org/abs/2403.01312), which is about 10 to 14% in junction energy.

## Silicon spin qubits

A spin qubit stores its state in the spin of one electron, held in a **quantum dot**. Voltages on metal gates shape this pocket. A plunger gate sets [how many electrons](https://arxiv.org/abs/2307.04812) the dot holds, and barrier gates set [the coupling to its neighbors](https://arxiv.org/abs/2112.08863). The structure is [close to that of a transistor](https://arxiv.org/abs/2101.12650).

![Three dots in a buried silicon layer, each under a plunger gate and between two barrier gates](../visuals/04-lesson-spin-dots.svg)

Sources: [layers, barrier gates and size](https://arxiv.org/abs/2112.08863), [plunger gates](https://arxiv.org/abs/2307.04812).

Variation is large here too. Intel estimates that one shared voltage would bring a median of [63% of the dots](https://arxiv.org/abs/2307.04812) in a device to one electron. The rest need their own settings, and so their own wires.

## What a yield counts

“Yield” has no agreed meaning in this field. Read the last two columns before you compare two figures. Warm means at room temperature.

| Who | Yield | What was counted | What to know |
| --- | --- | --- | --- |
| imec, 2024 | [98.5%](https://arxiv.org/abs/2403.01312) | Working transmons, cold, 394 of 400 | One wafer. The journal version gives [98.25%](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md) |
| Princeton, 2025 | 83%, calculated for these notes | [Usable qubits](https://arxiv.org/abs/2503.14798), cold, 45 of 54 | Nine chips |
| Fraunhofer, 2025 | [99.7%](https://arxiv.org/abs/2505.08424)† | Junctions neither shorted nor open, warm, about 10,000 | Wafer edge left out |
| IBM, 2020, its claim | [89.5%](https://arxiv.org/abs/2012.08475) | Junctions trimmed to within 0.3%, warm, 349 of 390 | Resistance, not cold frequency |
| Rigetti, 2026, its claim | [98.8%](https://arxiv.org/abs/2608.27789)† | Qubits not shorted by trimming, warm, 738 of 747 | Chips rejected earlier left out |
| Berkeley, 2020 | [3 of 64](https://arxiv.org/abs/1909.09165) | Eight-qubit chips with suitable frequencies | Predicted from warm resistance |
| Intel, 2024, its claim | [99.8%](https://arxiv.org/abs/2307.04812) | Dots that could be formed, at 1.6 K, 3,703 of 3,712 | Outermost dies left out. Dots, not qubits |

Sources: the papers linked in the table. The 98.25% comes from the first topic’s section on quantum chips.

The Rigetti wafer shows how much the starting number matters.

![Bars: 136 chips on the wafer, 83 passed screening, 74 trimmed without a short](../visuals/04-lesson-screening.svg)

Source: [Rigetti’s counts](https://arxiv.org/abs/2608.27789)†.

Small losses also multiply. If failures are independent, 98.5% for each qubit leaves about 22% of 100-qubit chips perfect, by a calculation made for these notes. For spin qubits, no published count was found of how many on a wafer reach a stated gate quality.

## Flash cards

The cards repeat the main words and ideas. Say your answer aloud before you turn a card. A few facts, such as valleys in silicon and the drift of lifetimes, appear only here.

![Flash cards](../interactive/04-flash-cards.json)

## Check yourself

Seven questions cover losses, junctions, joined chips and yields. Each has one right answer, and a short reason follows. If a reason surprises you, go back to that part of the lesson.

![Quiz](../interactive/04-quiz.json)

## Read more

The [full section](../detailed/04-materials-process-and-yield.md) has the complete tables of spreads and yields, the metals compared, and how spin qubits are designed and tested. The circuit values come from [section 2](../detailed/02-designing-the-circuit.md). Packages and cooling are in [section 6](../detailed/06-package-cryostat-control-and-calibration.md).

Looked up 26 December 2026.
