# Hardware

## What is measured with recorded data

The decoder runs on a **real Raspberry Pi 4**. A PC replays **real recorded EMG** (Ninapro DB6, Day 5, never seen in
training) through exactly the byte stream our ESP32-S3 now sends: 1 kHz frames with a sequence counter and a checksum.
The Pi decodes the stream live.

In short: **real Pi, real recorded EMG, band emulated.**

## Bench prototype (working, 7 Dec 2026)

| Step | Part | Role | Status |
|---|---|---|---|
| 1 | 1 × EMG muscle sensor module | amplified forearm muscle signal, own ±9 V batteries | working |
| 2 | ESP32-S3 development board | samples at 1 kHz, sends checksummed frames over USB | streaming |
| 3 | Raspberry Pi 4 | decodes live, 10 decisions a second | measured |
| 4 | DRV8833 driver + 2 coin vibration motors | motor A follows MyoShift, motor B a frozen decoder | working |

**Live re-wear test** (one team member, rest vs fist, model trained once and never retrained):

| Electrodes moved ~2 cm | Frozen decoder | MyoShift (after 30 s of unlabelled use) |
|---|---|---|
| not moved | 90.0% | 89.6% |
| toward the little finger | 46.0% | 92.8% |
| toward the wrist (along the muscle) | 87.4% | 94.5% |
| toward the thumb | 45.3% | 91.8% |

Chance is 50%. Sideways shifts break the frozen decoder; a shift along the muscle barely does. This is a bench demo
on one person, not a study.

**What we learned building it:** the reference electrode must sit on the elbow bone, and the setup must not touch
mains power (the Pi runs on a power bank, the screen is a laptop on battery), otherwise 100 Hz mains hum buries the
muscle signal.

## Designed band (next)

4 EMG channels, an ESP32-S3 microcontroller, a motion sensor, a haptic driver and a charging circuit. Costed at
**₹4,853** for the parts.

## Safety

The EMG sensors run on their own batteries. Demonstrations are on team members only, with their consent. Any study with volunteers will need ethics review first (ICMR 2017).
