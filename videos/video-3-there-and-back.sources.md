# Sources of the video "Why weaken a signal on purpose?"

Each fact comes from the checked daily read with the same number, and there from the source named here.

| Part | Starts at | Fact | Source |
| --- | --- | --- | --- |
| 1 | 0:00 | The coldest plate reaches about a hundredth of a degree above absolute zero | [MIT, on packages](https://arxiv.org/abs/2012.01438) |
| 1 | 0:00 | About 60 dB is the typical total loss on the way down, so a millionth of the power arrives | [A practical guide, 2021](https://arxiv.org/abs/2106.06173) |
| 2 | 0:23 | Noise at room temperature averages 1,250 photons at 5 GHz, and 0.004 is left after 20 dB each at 4 K, 100 mK and 20 mK | A calculation for these notes. Loss in the cables is left out. The choice of steps: [ETH Zurich, 2019](https://arxiv.org/abs/1806.07862) |
| 3 | 0:48 | A pulse is sent strong enough to survive the cut | Example with a start of about -6 dBm: [a practical guide, 2021](https://arxiv.org/abs/2106.06173) |
| 3 | 0:48 | An attenuator adds the noise of its own temperature. It works better on a colder plate, but its heat lands there too | The added noise: part of the model behind the calculation for these notes. The colder plate and its heat: [a practical guide, 2021](https://arxiv.org/abs/2106.06173) |
| 3 | 0:48 | The coldest plate can remove the least heat: 19 µW at 20 mK, against 1.5 W at 4.2 K | [ETH Zurich's refrigerator, 2019](https://arxiv.org/abs/1806.07862) |
| 4 | 1:06 | A drive pulse turns the qubit's state | [A 2021 review](https://arxiv.org/abs/2005.12667) |
| 4 | 1:06 | The qubit's state shifts the frequency of the resonator, one way for 0 and the other for 1 | [A guide to superconducting qubits](https://arxiv.org/abs/1904.06560) |
| 5 | 1:28 | The reply carries about 1.9 × 10⁻¹⁵ W | A calculation for these notes, for a steady signal before any loss, from the values of [ETH Zurich's chip, 2017](https://arxiv.org/abs/1701.06933) |
| 5 | 1:28 | Circulators pass a signal one way. The first amplifier adds about 20 dB, or a hundred times | [A practical guide, 2021](https://arxiv.org/abs/2106.06173) |
| 5 | 1:28 | The gain of the first amplifier hides the noise of the next | [A guide to superconducting qubits](https://arxiv.org/abs/1904.06560) |
| 6 | 1:49 | The decoder must keep pace with the checks. A cycle takes 1.1 µs on Google's own chip | [Google, on its own chips](https://arxiv.org/abs/2408.13687) |
| 7 | 2:08 | A louder probe can disturb the qubit | [A 2021 review](https://arxiv.org/abs/2005.12667) |
| 7 | 2:08 | No later amplifier can repair what is lost before the first one | Worked out for these notes with the formula for two amplifiers in [a 2021 review](https://arxiv.org/abs/2005.12667) |

Looked up on December 26, 2026.

Drawings: made for this topic, the same as in the lessons. Written with AI help. The facts come from notes that AI agents checked against quotations
from their sources. The voice is a computer voice: Kokoro v1.0, voice af_heart, [Apache 2.0](https://huggingface.co/hexgrad/Kokoro-82M).
