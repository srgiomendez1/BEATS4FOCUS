# BEATS4FOCUS

A one-page web app that plays binaural beats through headphones for focus and relaxation, times focus sessions, and logs before/after ratings so you can see what actually works for you.

Everything runs in the browser. Sound is generated live with the Web Audio API (no audio files), and the log is stored only on the device (`localStorage`), with JSON/CSV export and JSON import for backup.

## Presets

| Preset | Left / right ear | Beat | Evidence |
|---|---|---|---|
| Focus · 40 Hz | 340 / 380 Hz | 40 Hz (gamma) | Mixed: small positive lab studies, one larger null study |
| Focus · 16 Hz | 440 / 456 Hz | 16 Hz (beta) | Weak |
| Relax · 10 Hz | 220 / 230 Hz | 10 Hz (alpha) | Weak |
| Unwind · 7 Hz | 200 / 207 Hz + pink noise | 7 Hz (theta) | Preliminary (one study, n=21) |
| Control · no beat | 340 / 340 Hz | none | Baseline to compare against |
| Pink noise only | – | – | Helps people with ADHD symptoms slightly, slightly hurts others |
| Custom | your choice | 0–45 Hz | Untested |

Plus: optional breathing guide (5.5 breaths/min), optional warm-up before the timer, and a **blind test** that secretly plays either the beat or the same tone with no beat, revealed after you rate the session.

## What the evidence says (short version)

- A 2019 meta-analysis (Garcia-Argibay et al., 22 studies) found a medium pooled effect (g = 0.45) on cognition, anxiety and pain, with better results when beats play before the task and for longer exposure. Noise masking wasn't needed.
- A 2023 systematic review of EEG studies (Ingendoh et al., 14 studies) found 5 supporting brain entrainment, 8 against, 1 mixed; no beta-band study found entrainment.
- 40 Hz results for attention are split: positive small studies (Reedijk 2015, Ross 2020, Engelbregt 2021) and a null result in 58 people (Leistiko 2023).
- White/pink noise: small benefit for ADHD, small harm otherwise (Nigg et al. 2024 meta-analysis).

Full notes and links are in the app's **Science** tab.

## Safety

Keep the volume low (long exposure above about 85 dB risks hearing damage). Don't use while driving. If you have epilepsy or a seizure history, ask a doctor first. Not medical advice.

## Running it

Open `index.html` in a browser, or host it with GitHub Pages. On iPhone, use Safari and keep the screen awake during a session (the app requests this), because iOS may stop web audio when the phone locks.
