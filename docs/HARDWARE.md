# Hardware

## What is measured today

The decoder runs on a **real Raspberry Pi 4**. A PC replays **real recorded EMG** (Ninapro DB6, Day 5, never seen in
training) through exactly the byte stream the band will send: 1 kHz frames with a sequence counter and a checksum.
The Pi decodes the stream live.

In short: **real Pi, real recorded EMG, band emulated.**

## Bench prototype (being built)

| Step | Part | Role | Status |
|---|---|---|---|
| 1 | 2 × EMG muscle sensor modules | amplified, smoothed muscle signal | in hand |
| 2 | ESP32-S3 development board | samples the signals at 1 kHz and sends them over USB | bring-up in progress |
| 3 | Raspberry Pi 4 | runs the decoder | set up, measured |
| 4 | DRV8833 driver + 2 coin vibration motors | haptic cue to the user | in hand |

## Designed band (next)

4 EMG channels, an ESP32-S3 microcontroller, a motion sensor, a haptic driver and a charging circuit. Costed at
**₹4,853** for the parts.

## Safety

The EMG sensors run on their own batteries. Demonstrations are on team members only, with their consent. Any study with volunteers will need ethics review first (ICMR 2017).
