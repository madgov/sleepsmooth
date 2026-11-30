SleepSmooth

**Review the sounds your phone picked up overnight and bring your observations to a conversation about sleep.**

SleepSmooth is a hackathon prototype for people who snore, wake up tired, or want a clearer record of what they’ve noticed about their sleep. The iPhone app shows how much of a night could be assessed and where it found snore-like sounds. The web app lets you try an example or work through your own symptoms and an optional audio file. Both produce an editable summary you can bring to an appointment.

[Run locally](#run-locally) · [How audio analysis works](#how-audio-analysis-works) · [Project documentation](#project-documentation)

<p align="center">
  <img src="docs/screenshots/r3-a11y-dashboard-dark.png" width="225" alt="SleepSmooth dashboard with a labeled sample night" />
  <img src="docs/screenshots/r3-a11y-night-detail-dark.png" width="225" alt="Sample night detail showing recording coverage and assessable audio" />
  <img src="docs/screenshots/r5-summary-edit.png" width="225" alt="Editable appointment summary with questionnaire and recording observations" />
</p>

> SleepSmooth is informational and has not been clinically validated. It cannot detect, diagnose, or rule out sleep apnea. A quiet recording cannot rule it out either.

## What you can do

| | What’s available |
| --- | --- |
| **Web** | Walk through a labeled synthetic case, answer a symptom checklist, or analyze a short audio file in the browser. Optional partner observations and manually entered wearable readings are shown alongside their sources. Download the editable summary as text or use the browser’s print dialog to save it as a PDF. |
| **iPhone** | Explore a labeled sample night or set your sleep hours and record a night of your own. Review the coverage timeline and snore-like stretches in your night history. Short playback clips are optional and off by default. Edit and share your appointment summary as text or PDF. |

A night can have hours of recorded audio but only a few minutes the model can assess. SleepSmooth shows assessable time, quiet or unusable audio, and recording gaps separately. The summary keeps what you reported separate from what the app observed.

## Run locally

### Web

From the repository root, with Node.js 24 and npm installed:

```sh
npm ci
npm run dev
```

Open the local address printed by Vite and choose **Try the illustrative example (synthetic data)** to see the results and summary without sharing any personal information. To try your own audio, use a browser-decodable file between 30 seconds and 20 minutes, up to 100 MB.

### iPhone

Use macOS with Xcode and a connected iPhone set up for development. From the repository root:

```sh
cd mobile
npm ci
npx expo run:ios --device --configuration Release
```

The native build includes the microphone and TensorFlow Lite integrations. See the device protocol for Xcode signing and instructions for testing overnight recording. [iPhone setup and device test protocol](mobile/DEVICE_TEST.md#setup)

### Build and test

Install dependencies in both the root and `mobile/` before running these commands from the root. The TypeScript build and some tests resolve Expo modules from the mobile install.

```sh
npm run build
npm test
npm run lint
```

## How audio analysis works

The browser analyzes files locally with a small classifier trained on log-mel features (**v1**). On iPhone, the native build uses Google’s pretrained YAMNet through TensorFlow Lite with a logistic-regression classifier (**v3**). If the native model fails to initialize, the app falls back to v1. The iPhone night view identifies the model that ran.

At the v3 classifier’s default threshold, 101 of 164 flagged windows were false positives on the held-out ESC-50 fold. The iPhone app uses a stricter rule that requires multiple nearby flags. The project evaluated that rule on synthetic nights. Real-phone model output, locked-screen recording, and overnight battery use remain unverified. [Model card](model/MODEL_CARD.md) · [Error analysis](docs/MODEL_ERROR_REPORT.md)

## Privacy and data

Browser audio is processed locally. If you choose to retain session information, the browser stores it in session storage. The iPhone app is designed around on-device analysis and local night history, with controls to delete individual nights or clear app data. The project tracks device checks for backup exclusion and network behavior separately. [Privacy checks](docs/PRIVACY_CHECKS.md)

The classifiers were trained using **ESC-50**, a dataset by Karol J. Piczak with 40 snoring clips among its 2,000 recordings. Its terms are **CC BY-NC 3.0**. Google’s YAMNet code and weights use **Apache 2.0**. See the attribution file for model provenance and sample-audio sources. [Data and model attribution](data/ATTRIBUTION.md)

## Project documentation

| Area | Where to look |
| --- | --- |
| Browser workflow and report export | [`src/pages/`](src/pages/) · [`src/report/`](src/report/) |
| iPhone screens and microphone capture | [`mobile/app/`](mobile/app/) · [`mobile/src/capture/`](mobile/src/capture/) |
| Night analysis and evidence handling | [`src/night/`](src/night/) · [`src/evidence/`](src/evidence/) |
| Model training and evaluation | [`scripts/`](scripts/) · [Evaluation protocol](docs/EVAL_PROTOCOL.md) |
| Product decisions and sources | [iOS design](docs/IOS_DESIGN_V2.md) · [Research and sources](docs/SOURCES.md) |
