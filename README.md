# PocketBooks V5 — Scan • Listen • Study • Notes

V5 reorganizes PocketBooks around four permanent core tabs:

- **Scan**
- **Listen**
- **Study**
- **Notes**

A fifth learning system, **Review**, works behind Study instead of taking up another navigation tab.

## Home / Scan screen

The Scan screen doubles as the simple home screen:

1. Continue Listening
2. Quick Actions: Scan / Listen / Study / Notes
3. Add Material
4. Search Everything
5. Your Library

## Scan

- mobile camera-backed page capture
- photo import
- PDF / EPUB import entry point
- batch scanning
- page previews
- OCR / vision extraction via `/api/scan`
- automatic important-note extraction
- search across current scans, library entries, and notes
- automatic local saving

## Listen

- read current material aloud
- Study Listen mode
- installed device voices
- speed from 0.5x to 3x
- 15-second-style navigation controls
- remembered text position
- sleep-timer UI
- offline/background playback surfaces ready for native integration

## Study

- chapter summary
- key concepts
- flashcards
- practice quiz
- practice test
- Explain Simply
- Explain in Depth
- AI Tutor
- weak-area Review card
- streak / mastery / needs-review state

The Node server now also exposes `/api/study` for server-generated study content.

## Notes

- Quick Note
- Highlight / Note / Flashcard / Ask AI / Important actions
- automatic Key Notes from scan analysis
- notes linked to the current source
- voice-note workflow represented for the native app

## Review

Review remains behind the four main tabs. The state model includes weak areas and mastered concepts so quizzes can eventually feed spaced repetition.

## Autosave

V5 automatically saves app state to localStorage and restores it when the app is reopened.

For the native iPhone/Android build, large scans/audio should move to file storage + SQLite rather than browser localStorage.

## Run

```bash
npm install
cp .env.example .env
npm start
```

Then open:

```text
http://localhost:3000
```


## V5.1 class pages

PocketBooks now supports a dedicated page for each class.

Each class has:
- a custom class label/name
- its own notes
- its own scans/uploads
- class-specific quick actions
- a clear class badge / source label
- autosaved class data
- links between class notes and the global Notes view

The starter includes example classes:
- Intermediate Microeconomics
- Economic Forecasting
- Applied Econometrics II
- Database Management

Users can add new classes and rename any class.

When a scan or document is added, it is tagged with the currently active class. Notes created from the class page are stored under that class and also appear in the global Notes system.


## V5.2 Home navigation

- Added a permanent Home button to the bottom navigation.
- Added a visible Home return button on Listen, Study, Notes, and Classes pages.
- Home always returns to the main PocketBooks dashboard with Continue Listening, Quick Actions, scanning, search, and the library.


## V6 live / real-time behavior

PocketBooks V6 turns the prototype into a live reactive web app.

### Live updates without refresh
- autosave debounced to ~220 ms
- live Saved timestamp
- BroadcastChannel sync between open tabs/windows
- `storage` event fallback for local state sync
- class notes and class material counts update immediately
- Library updates immediately after a scan/upload
- global search updates while typing
- current class selection updates immediately
- playback speed/voice/position state saves immediately

### Real Study generation
Study cards now call `/api/study` instead of showing placeholder text.
Summary, concepts, flashcards, quizzes, tests, simple/deep explanations, and tutor output are generated from the current source material.

### Real scanning
The existing `/api/scan` route remains the source for image-to-text and smart notes.

### Important platform limitations
A browser can provide camera-backed file capture and live speech synthesis, but true lock-screen media controls, reliable background audio, native document edge detection, and large offline audio libraries should be implemented in the React Native / iOS / Android build.


## V6.1 real-time device/status bar

The top status area is no longer static.

It now updates live with:
- current time every second
- current date
- online/offline status
- network type / effective connection when supported
- approximate downlink when supported
- battery percentage and charging state when supported
- live app-sync indicator
- visibility / paused status when the page goes into the background

### Browser limitations

Web browsers do not consistently expose:
- exact Wi-Fi signal strength / number of bars
- SSID / Wi-Fi network name
- battery information in every browser
- cellular signal strength

PocketBooks therefore shows real available browser data and clearly falls back to "Online", "Offline", or "unavailable" instead of inventing hardware data.

The native iPhone/Android version can integrate deeper operating-system status where platform permissions allow it.


## V6.2 low-traffic performance mode

PocketBooks is now optimized to use less data and feel smoother on slower connections.

### Client optimizations
- scanned images are resized to ~720 px wide
- JPEG quality reduced for uploads
- maximum saved page previews reduced
- duplicate scan analysis is skipped when pages have not changed
- Study results are cached by content + task
- search is more heavily debounced
- autosave writes less frequently
- network status checks happen less often
- live clock pauses expensive work while the page is hidden
- browser Data Saver / 2G signals are detected when available

### Server optimizations
- smaller request-body limit
- 24-hour in-memory cache for repeated scan analysis
- 24-hour in-memory cache for repeated Study requests
- cache is bounded to avoid uncontrolled memory growth

These changes reduce repeated AI/API calls and repeated image uploads, which are the biggest sources of traffic.


## V6.3 PDF / EPUB listen fix

PDF and EPUB imports now extract text locally in the browser and automatically become the active Listen source. The player title, Continue Listening card, class material list, and library update immediately. PDF extraction uses PDF.js and EPUB extraction uses JSZip.

Because extraction happens locally, the document does not need to be uploaded to the server just to read it aloud.
