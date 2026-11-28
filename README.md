# SleepSmooth
A hackathon prototype that helps people notice snore-like sounds at night and prepare for a conversation with a clinician.

**It is not a medical device. It does not detect, diagnose or rule out sleep apnea.**

## What it does
- Optional questionnaire and symptom checklist
- Flags snore-like sounds in audio
- Builds a summary to bring to an appointment

## How the audio model works
- iPhone: Google's pretrained YAMNet plus a logistic regression head (v3)
- Web and fallback: a small neural network on log-mel features (v1)
- Training data: ESC-50 (CC BY-NC 3.0, non-commercial). Only 40 of its 2,000 clips are snoring.

## Limitations
- Not validated on real phone recordings
- On-device iPhone output is not verified
- On the held-out test fold, about 62% of v3 flags were wrong at the head's default threshold. The app uses a stricter threshold, tested only on synthetic nights.

Details: [model card](model/MODEL_CARD.md) and [data attribution](data/ATTRIBUTION.md).

## Run the web version
```bash
npm install
npm run dev
```
