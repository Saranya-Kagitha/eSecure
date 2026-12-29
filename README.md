# eSecure: Your Digital Guardian
DEFENDX 2026, PS 01. Rule-based fraud and phishing detection (not AI).

## Run (no installation)
Open index.html in Chrome or Edge.
For the microphone, serving locally is more reliable:
    python -m http.server 8000
then open http://localhost:8000
Fonts and live speech-to-text need internet.

## Status (not yet run or browser-tested)
- Built: SMS, email, URL checks; S/G/T/P; dashboard; history; guidance; recording, upload, playback
- Partial: speech-to-text (live dictation only); Telugu and Hindi (menu, verdicts, main advice)
- Simulated: call protection
- Not implemented: React/Vite/TypeScript, Vitest, evaluation report, Settings page

## Tests
History page > Run rule tests. 14 hand-written cases; not evidence of real-world accuracy.
