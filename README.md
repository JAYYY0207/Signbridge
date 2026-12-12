# SignBridge
**Teach your phone your signs. Offline, on-device.**

Track: Open Innovation | iQOO Builders Cup 2026

## Problem
Over 5 million deaf people in India use Indian Sign Language (ISL), but only about
300 certified interpreters are reported (source: iSign paper, citing the
government ISL research centre). At hospitals, banks and police stations, deaf
people often cannot explain what they need. Recognition models trained on fixed
signers fail for real users because ISL varies by region (INCLUDE dataset documentation).

## Who has it
Deaf and hard-of-hearing Indians, especially regional signers, and the front-desk
staff who cannot communicate with them.

## What the app does
- Recognize: converts signs to text and speech, offline.
- Teach it: the user signs a word 3-5 times; the phone stores it and recognizes
  it afterwards, even if the base model never saw it.
- Knows when unsure: asks "please repeat" instead of showing a wrong word.
- Starts with essentials: medical help, money, emergencies.

## What the phone does
- Camera: tracks hands and body in real time.
- On-device AI: MediaPipe keypoints feed a compact encoder trained on the INCLUDE
  dataset (4,292 videos, 263 signs). Signs are matched by embedding similarity,
  entirely on the phone with no internet.
- Voice: text-to-speech speaks the word to the hearing person.
- Local storage: enrolled signs and video stay on the device.

## Why a phone
Camera, model and speaker in one device people already carry: offline, private,
no sign-in.

## What we will measure
- Accuracy on the INCLUDE test split.
- Accuracy for an unseen signer before vs after 3-5-sample enrollment.
- Latency, frame rate and battery use on the phone.

## Scope and limits
Recognizes individual signs only. It is an assistive aid, not a replacement for
interpreters, and not a sentence translator. Results will be reported as measured.

## Data and tools
INCLUDE dataset (AI4Bharat / IIT Madras, Zenodo), MediaPipe, PyTorch, TensorFlow Lite.

## Status
Idea stage. Prototype in progress (Dec 16-20, 2026).
