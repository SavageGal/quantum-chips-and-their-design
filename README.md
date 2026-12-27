# Quantum chips and their design

How a quantum chip goes from an idea to a working part: the circuit, the layout, the making, the package and the cold, the tuning, and what error correction asks of all of them. Seven sections run from [the first proposals of the 1980s](detailed/01-from-idea-to-chip.md) to [the state of error correction in December 2026](detailed/07-error-correction-as-a-design-problem.md). Most of them follow superconducting chips. [Section 4](detailed/04-materials-process-and-yield.md) adds silicon spin qubits, and [section 5](detailed/05-ions-atoms-light-and-majoranas.md) covers ions, atoms, light and Majorana devices.

They are for readers who know electronics but not quantum physics. What a qubit is, and which companies build them, is in [the quantum section of an earlier topic](https://github.com/SavageGal/microprocessors-and-microcontrollers/blob/main/detailed/09-quantum-chips.md).

## A short reading order

1. **Quick glance.** [One page](quick-glance.md) with an overview drawing and a block for each section. About 6 minutes.
2. **One story.** [Read 2](daily-reads/day-2.md) is a good start: it follows one number from the first wish to the tuned chip. Each of the four reads makes sense alone and takes a little over 20 minutes.
3. **One lesson.** Pick a [lesson page](#lessons) for its explained diagram, flow chart, flash cards and quiz.
4. **The full section.** Go there for the details, the limits and the source beside each statement. For a worked design with numbers, begin with [section 2](detailed/02-designing-the-circuit.md). For cables, noise and heat, begin with [section 6](detailed/06-package-cryostat-control-and-calibration.md).

## How it was checked, and what is weak

AI agents wrote all of this for Shefalika. No outside expert has reviewed it.

**How it was checked**

- **The seven sections:** a second agent compared the claims with quotations from the sources, and read the words around those quotations in saved copies of the texts, not each paper from start to end. The faults it found were corrected, and the corrections were checked again. A few last wordings were put in as the checker had written them, and nobody checked those again.
- **The other texts:** the quick glance and the lessons were compared with the sections, the reads with the sections they build on, and the video scripts with the reads. None of them was compared with the sources again, except one number in read 1. The corrections to the reads had a second look. Those to the quick glance, the lessons and the scripts did not.

**What is weak**

- **Closed sites:** many sites of publishers, companies and institutes could not be opened, among them those of Nature, NIST, Quantinuum and Google Research. Papers printed in Nature were therefore read in their arXiv versions, which can differ from the printed ones. Two were read as printed, in Europe PMC, on December 27, 2026: the correction named below, and imec's paper on 400 qubits, for one number in read 1.
- **Two later texts in Nature:** [Google's paper on a stored logical qubit](https://arxiv.org/abs/2408.13687), which sections 2 and 7 use a great deal, got [a correction in April 2026](https://doi.org/10.1038/s41586-026-10559-8). It changes only labels in figure 3a, and no number used here (read on December 27, 2026). A critique of Microsoft's Majorana work, printed in June 2026, is mentioned in section 5, but its text could not be read.
- **Preprints:** † marks a paper for which no journal version was found. That rests on arXiv's own records, the reference lists of other papers and web searches, not on the journals' pages.
- **Early history:** the original papers of Feynman, Benioff, Manin and Deutsch were not read. Section 1 reports them through later papers by John Preskill and Peter Shor.
- **The makers' own figures:** many performance figures come from the company or group that built the device. The text says so for companies. Section 7 lists which results on error correction were repeated by others, as far as a search could show.
- **Searches that found nothing:** "not found" describes a search, not a proof.
- **Calculations made for these notes:** the example qubit of section 2, the noise and heat budgets of section 6 and the line count of section 7 are sums on paper. Nobody built or measured them.

"Guess" marks a conclusion that no source states. What a company says about itself is its own claim.

The facts were looked up on December 26, 2026. A few were taken over from the earlier topic, and link to it. These will go out of date first: records in error correction, IBM's dated plans, the dispute over Majorana devices, record lifetimes and gate qualities, the versions of the open tools in section 3, and which papers are still preprints.

## The seven sections

| Full section | Lesson page | Lesson text |
| --- | --- | --- |
| [1. From idea to chip](detailed/01-from-idea-to-chip.md) | [Lesson 1](posts/website-01-lesson.html) | [Text 1](lessons/01-from-idea-to-chip.md) |
| [2. Designing the circuit](detailed/02-designing-the-circuit.md) | [Lesson 2](posts/website-02-lesson.html) | [Text 2](lessons/02-designing-the-circuit.md) |
| [3. Layout, simulation and tools](detailed/03-layout-simulation-and-tools.md) | [Lesson 3](posts/website-03-lesson.html) | [Text 3](lessons/03-layout-simulation-and-tools.md) |
| [4. Materials, process and yield](detailed/04-materials-process-and-yield.md) | [Lesson 4](posts/website-04-lesson.html) | [Text 4](lessons/04-materials-process-and-yield.md) |
| [5. Ions, atoms, light and Majoranas](detailed/05-ions-atoms-light-and-majoranas.md) | [Lesson 5](posts/website-05-lesson.html) | [Text 5](lessons/05-ions-atoms-light-and-majoranas.md) |
| [6. Package, cryostat, control and calibration](detailed/06-package-cryostat-control-and-calibration.md) | [Lesson 6](posts/website-06-lesson.html) | [Text 6](lessons/06-package-cryostat-control-and-calibration.md) |
| [7. Error correction as a design problem](detailed/07-error-correction-as-a-design-problem.md) | [Lesson 7](posts/website-07-lesson.html) | [Text 7](lessons/07-error-correction-as-a-design-problem.md) |

### Lessons

Download a lesson page and open it in your own browser. Its drawings and fonts are inside the file. The lesson texts have gaps where the interactive parts belong, because the data for those parts is in [interactive/](interactive/).

## Four stories, each in two forms

| Read | Builds on | Video |
| --- | --- | --- |
| [1. Found or drawn](daily-reads/day-1.md), 21 min | Sections 1, 4 and 5 | [Video 1](videos/video-1-found-or-drawn.mp4), [captions](videos/video-1-found-or-drawn.srt), [sources](videos/video-1-found-or-drawn.sources.md) |
| [2. One number's journey](daily-reads/day-2.md), 21 min | Sections 2, 3, 4 and 6 | [Video 2](videos/video-2-one-numbers-journey.mp4), [captions](videos/video-2-one-numbers-journey.srt), [sources](videos/video-2-one-numbers-journey.sources.md) |
| [3. There and back](daily-reads/day-3.md), 22 min | Sections 2, 6 and 7 | [Video 3](videos/video-3-there-and-back.mp4), [captions](videos/video-3-there-and-back.srt), [sources](videos/video-3-there-and-back.sources.md) |
| [4. The code draws the chip](daily-reads/day-4.md), 21 min | Sections 3, 5 and 7 | [Video 4](videos/video-4-the-code-draws-the-chip.mp4), [captions](videos/video-4-the-code-draws-the-chip.srt), [sources](videos/video-4-the-code-draws-the-chip.sources.md) |

The videos have a computer voice and burned-in captions. Minutes are counted at 200 words a minute.

All 35 drawings are in [visuals/](visuals/).

## Reuse

You may read this work, watch it and link to it. All other rights are kept, as far as the law gives them. For anything more, please ask Shefalika first, by opening an issue in this repository. The full wording is in [LICENSE](LICENSE). Where the drawings, fonts and voice come from is in [credits.md](credits.md).
