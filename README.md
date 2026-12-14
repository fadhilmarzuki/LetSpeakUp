# LetSpeakUp

LetSpeakUp is a personal English speaking coach that runs as a web app on your phone (PWA). It has 13 lessons, from first impressions to listening like a leader, and gives live feedback from the phone's camera and microphone.

**App:** https://fadhilmarzuki.github.io/LetSpeakUp/

## Tracks
There are 4 tracks. Each one teaches the same 13 skills with its own phrases, examples and practice scenarios:
- 🏥 Health professional (the original course)
- 🎒 School student
- ✈️ Traveller
- ☕ Daily conversation

Progress is saved separately for each track. The track can be changed in Settings.

## Phase 1 features
- 13 lessons, each with a goal, a Malay summary, key ideas, phrases, a model answer, a drill and a self-check
- Phrase drill: listen to a model voice, repeat the phrase, and get a clarity score from speech-to-text
- Practice Studio with live hints and a full report after each recording:
  - Pace, pauses, sentence-ending tone (falling vs rising), voice variety and volume, all measured on the phone
  - Fillers and key phrases, taken from the speech-to-text transcript
  - Smile, eye contact and steady head, measured with MediaPipe Face Landmarker on the phone
  - Replay and download of each recording
- Benchmark recordings (Day 1 vs Day 28), progress tracking and backup export

## Privacy
Camera and voice are analysed on the phone, and nothing is uploaded. The one exception is speech-to-text: Chrome's built-in recognition sends audio to Google to turn it into text. All progress is stored in the browser.

## Install on Android
Open the app link in Chrome, then tap ⋮ → **Add to Home screen**.
