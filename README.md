# SarcoSense

**A muscle-sensing wearable that re-learns its user after every re-wear.**

Research poster at **WT | Wearable Technologies Conference 2026 India**, NIMHANS Convention Centre, Bengaluru (December 2026).

**Deepa N · Jahnavi M N**, B.E. Computer Science & Engineering (3rd year), K. S. Institute of Technology, Bengaluru
Guide: Dr. Krishna Gudi, Chief Coordinator, Entrepreneurship Development Cell, KSIT

📄 **[Download the poster (PDF, 36 × 48 in)](poster/SarcoSense-Poster-WT-36x48in.pdf)**

[![SarcoSense poster](poster/poster-preview.jpg)](poster/SarcoSense-Poster-WT-36x48in.pdf)

---

## The problem

Surface EMG (sEMG) reads *which muscle did the work*, which a camera cannot. That makes it a natural sensor for
home stroke rehabilitation and muscle biofeedback. But every time a band is taken off and put back on, its
electrodes land over different muscle fibres. Signal levels move by about 5 dB, and a decoder trained
yesterday fails today.

![Day 1 vs Day 5 raw sEMG, same person, grasp and electrode](images/problem-trace.png)

## Our approach

- **SarcoSense** is the wearable. **MyoShift** is its decoding method.
- After a re-wear, the *sensor* has changed, not the muscle. MyoShift corrects this from ordinary, unlabelled
  wear (about one minute), so the user never has to repeat calibration gestures.
- The classifier itself is never retrained on the device, so it stays small, fast and predictable.
- The whole decoder is a **3.3 KB** C core, sized for a low-cost microcontroller.

Label-free re-normalisation has been studied before (Du 2017; Touko 2026; Odeyemi & Zhang 2026). We confirm it on two
public datasets and add what a low-cost product needs: a measured 3 KB core, a study of how few electrodes are enough,
a test of posture context (it did not help), and real-time runs on a Raspberry Pi 4.

## Key results

All results are on **public, open datasets**. We have collected no human data.

| What | Result |
|---|---|
| **Ninapro DB6**: 10 people, 7 grasps, Day 1 → Day 5 | macro-F1 **0.18 → 0.38** after 60 s of unlabelled wear; better in **10/10** people (p = 0.002) |
| **GRABMyo**: 43 people, electrodes re-placed, day 1 → day 29 | **0.61 → 0.68** with a streaming update; better in **41/43** people (p < 0.001) |
| Electrodes needed | 4 electrodes keep ~90% of the all-electrode accuracy |
| Small core vs neural network | ties a CNN once both adapt (0.39 vs 0.39, p = 0.85) |
| Posture context (accelerometer) | **made it worse** (−0.016); DB6's seated protocol barely moves the arm |
| Raspberry Pi 4, measured | **13.8 µs** per decision; 12× faster than our int8 CNN on the same Pi |
| Live 1 kHz stream on the Pi (band emulated) | p95 latency 2.6 ms; 0 of 120k frames lost |
| **Our bench prototype, live** (1 EMG channel, one user, rest vs fist) | after 3 re-wears: frozen decoder **45–87%** (chance 50%) → MyoShift **92–95%** after 30 s of unlabelled use |

![DB6 results](images/results-db6.png)
![GRABMyo results and electrode count](images/results-grabmyo.png)
![Raspberry Pi 4 measurements](images/pi-live.png)
![Decoder size compared with published models](images/decoder-size.png)

More detail: **[docs/RESULTS.md](docs/RESULTS.md)**.

## Hardware status

- **Working (7 Dec 2026):** a 1-channel bench prototype. An EMG sensor on the forearm → ESP32-S3 (1 kHz, USB) →
  Raspberry Pi 4 (decodes live) → two vibration motors, one following MyoShift and one following a frozen decoder.
  We moved the electrodes ~2 cm three times without retraining: the frozen decoder fell to 45–87% (chance 50%),
  MyoShift recovered to 92–95% after 30 s of ordinary use. One user (a team member), rest vs fist: a demo, not a study.
- **Measured:** the decoder runs on a real Raspberry Pi 4; on a live 1 kHz stream of *real recorded* EMG (band
  emulated by a PC) the 95th-percentile latency is 2.6 ms.
- **Next:** the designed 4-channel band (₹4,853), and moving the decoder from the Pi onto the band's microcontroller.
- **At the booth:** we re-wear the electrodes live and you can watch it re-learn.

![Hardware path and bench build status](images/hardware.png)

More detail: **[docs/HARDWARE.md](docs/HARDWARE.md)**.

## What we do not claim

- The bench prototype has been tried by **one team member only** (n = 1, rest vs fist). It has **not** been tested
  on patients or volunteers. The main results come from open datasets.
- Any recording from volunteers will go through ethics review first (ICMR National Ethical Guidelines, 2017).
- *Phase 2*, vibration cues timed to the user's muscle intent, is an **untested idea**.
- SarcoSense is a research prototype, not a medical device.

## Roadmap

![Roadmap](images/roadmap.png)

We are looking for a **clinical partner** and a **physiotherapy clinic** for the next step.

## References

1. Palermo F. et al. Repeatability of grasp recognition for robotic hand prosthesis control based on sEMG data (Ninapro DB6). IEEE ICORR 2017.
2. Pradhan A., He J., Jiang N. Multi-day dataset of forearm and wrist electromyogram for hand gesture recognition and biometrics (GRABMyo). *Sci Data* 9:733 (2022).
3. Du Y. et al. Surface EMG-based inter-session gesture recognition enhanced by deep domain adaptation. *Sensors* 17:458 (2017).
4. Touko N., Ellis M.O.A. et al. Lightweight test-time adaptation for EMG-based gesture recognition. arXiv 2601.04181 (2026).
5. Odeyemi J., Zhang W.J. Recognition and label-free adaptation across recording sessions in surface-EMG gesture decoding. arXiv 2607.27568 (2026).
6. Caviglia A. et al. Tiny spiking network for adaptive sEMG gesture recognition. arXiv 2612.03573 (2026).
7. Kaifosh P., Reardon T.R. et al. A generic non-invasive neuromotor interface. *Nature* 645:702 (2025).
8. Hudgins B. et al. A new strategy for multifunction myoelectric control. IEEE TBME 40:82 (1993).
9. GBD 2019 India Neurology Collaborators. *Lancet Glob Health* 9:e1129 (2021).
10. Woodford H. & Price C. Cochrane Database Syst Rev, CD004585.
11. FDA 510(k) K062631. CDSCO risk classes (15 Oct 2025); CDSCO/MD/GD/MDSW/01/2026.
12. DPDP Rules 2025, G.S.R. 846(E). ICMR National Ethical Guidelines 2017.

## About this repository

This is the public project page for the poster. The source code, firmware and full experiment logs are kept
private while the work continues. To discuss them, or to collaborate, please meet us at the poster.

© 2026 Deepa N and Jahnavi M N. All rights reserved. See [LICENSE](LICENSE).
