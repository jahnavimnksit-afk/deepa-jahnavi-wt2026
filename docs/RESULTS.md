# Results in more detail

Every number here was measured on public datasets or on our own bench. None was estimated.
Accuracy is **macro-F1**, the average F1 score over all gestures, so a rare gesture counts as much as a common one.
"Better in k/N" counts how many people improved. p-values come from the Wilcoxon signed-rank test across people.

## Ninapro DB6 (10 people, 7 grasps, 14 electrodes, 5 days)

The decoder is trained on Day 1 and tested on Day 5. Only *past, unlabelled* data is used for the correction. Gestures
are streamed in shuffled order, the protocol of Touko et al.; results in the recorded (blocked) order are given as well.
Chance level is 0.14. The no-shift ceiling (training and testing in the same session) is 0.66.

| Condition | Before → after | People better | p |
|---|---|---|---|
| Trained Day 1, + 60 s of unlabelled wear | 0.18 → 0.38 | 10/10 | 0.002 |
| Trained Days 1–4, + streaming update | 0.39 → 0.51 | 9/10 | 0.006 |
| Designed band: 4 electrodes at 1 kHz, + 120 s | 0.21 → 0.34 | 10/10 | 0.002 |
| 13k-parameter CNN, + label-free adaptation | 0.28 → 0.39 | 10/10 | 0.002 |
| Add accelerometer posture context | 0.39 → 0.37 (worse) | 2/10 | 0.02 |

In the **recorded order**, 60 s of wear gives only +0.02 (not significant); 240 s gives +0.08 (9/10 people).
In that order the first minute holds only one or two gestures, so the correction has less to learn from. We report it openly.

**How many electrodes?** With adaptation, 1 electrode gives 0.25, 2 give 0.31, 4 give
0.35, 6 give 0.37 and all give 0.39. Four electrodes keep about 90% of the accuracy, so the designed band uses 4.

**Why posture context failed:** in DB6 people sit still, so the gravity direction at the forearm moves only about
11°. Free-living data is the real test.

## GRABMyo (43 people, 16 gestures, electrodes re-placed every session)

| Condition | Before → after | People better |
|---|---|---|
| 16 electrodes, day 1 → 29, streaming update | 0.61 → 0.68 | 41/43 |
| 16 electrodes, day 1 → 29, + 60 s of wear | 0.61 → 0.65 | 31/43 |
| 4 electrodes, day 1 → 29, streaming update | 0.48 → 0.54 | 41/43 |
| 16 electrodes, day 1 → 8, streaming update | 0.67 → 0.73 | 42/43 |

The gain is smaller than on DB6 because GRABMyo sessions shift less. Chance level is 0.06.

## Size and speed

| | Value |
|---|---|
| Decoder core, 4 channels, compiled for Cortex-M4F | 3.3 KB flash, 2.4 KB RAM |
| Our CNN, int8 / fp32 model file | 22.0 KB / 45.2 KB |
| Published spiking decoder (Caviglia 2026) / TCN (Touko 2026) | 27 KiB / ~200 kB (as reported) |
| Raspberry Pi 4: our C core / int8 CNN, per decision | 13.8 µs / 169 µs |
| Pi 4, live 12-min 1 kHz stream (band emulated) | p95 latency 2.6 ms; 93% of decisions identical to offline |
| Pi 4, 1 kHz link check | 0 of 120k frames lost |
| C core vs reference implementation | identical on 14,265 windows |
