# Manzil — منزل

**Local-first AI study planner and exam coach for Pakistani Matriculation students (Punjab BISE Boards).**

[![Expo SDK 57](https://img.shields.io/badge/Expo-SDK%2057-000020?style=flat-square&logo=expo)](https://expo.dev)
[![React Native](https://img.shields.io/badge/React%20Native-0.86-61DAFB?style=flat-square&logo=react)](https://reactnative.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org)
[![Tests](https://img.shields.io/badge/Offline%20Assertions-989%20passing-1B6B43?style=flat-square)](#verification--testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

---

## Why Manzil?

Every year, hundreds of thousands of Pakistani Matriculation (SSC, Class 9 & 10) students struggle not from a lack of effort, but from a lack of structure—studying without knowing chapter weightages, falling behind after missed days, or memorizing without board-exam feedback.

**Manzil** is a personal AI *ustaad* and deterministic study planner built around the **Punjab Curriculum and Textbook Board (PCTB)** syllabus and **2026 pairing schemes**. It works **100% offline** with no account required—only AI features and opt-in cloud backup use the network.

---

## Features

### 1. Deterministic Study Plan Engine
- **Zero-AI, Instant Scheduling:** Computes a day-by-day schedule from chapter pairing-scheme weightage, student confidence, daily study capacity (`120` / `180` / `240` / `360` / `420` minutes), and days remaining until board exams.
- **Three-Phase Progression:** Automatically balances **First-Pass Study → Revision Cycles → Past-Paper Drills**.
- **Self-Repairing Calendar:** Silently reflows missed days without guilt spirals, enforces subject variety (no more than 2 consecutive blocks of the same subject when alternatives exist), and supports **Study Ahead** (pull forward up to `3` days without breaking streaks).
- **Local-Time Safe:** All date calculations use local calendar dates to prevent UTC midnight rollover bugs.

### 2. Embedded Punjab BISE Syllabus Dataset
- Covers **Class 9** (2025–26 national curriculum) and **Class 10** (current PCTB textbooks) across **Science (Biology)**, **Science (Computer)**, and **Arts / General** groups.
- Supports all **9 Punjab BISE boards** (Lahore, Gujranwala, Faisalabad, Multan, Rawalpindi, Sargodha, Bahawalpur, D.G. Khan, Sahiwal) from a single unified dataset.
- Every chapter carries calibrated `weight` (1–5), `difficulty` (1–5), and `estMinutes` that directly drive time allocation and exam-risk surfacing.

### 3. Ustaad AI & Multimodal Study Tools
Powered by **Google Gemini** with a **2-axis fallback architecture** (model chains + multi-key quota pool) and strict JSON-schema structured outputs:
- **Ustaad AI Tutor:** Bilingual tutor (English, Urdu, and Roman Urdu) with **on-device speech-to-text voice input** (`expo-speech-recognition`) and live audio waveform feedback. Every request injects a personalized `systemInstruction` context block (`APP_CONTEXT` + `profileContext`) carrying the student's **name, class level (SSC Part I/II), study group, Punjab BISE board, full subject list, exam start date, daily study budget, and self-rated weak subjects**, so Ustaad answers in board-exam style without generic prompting.
- **Board-Style MCQ Quizzes:** Chapter-specific objective-paper quizzes whose scores feed directly into the readiness model.
- **Answer Grader:** Photograph a handwritten answer and get BISE-examiner-style marking calibrated to **2, 5, 8, and 10-mark** question bands, showing strengths and where marks were lost.
- **Snap to Study:** Photograph textbook pages or class notes to automatically extract **flashcards**.

### 4. On-Device Focus Guard & Offline Voice Pack
- **Posture-Calibrated Attention Tracking:** Uses `react-native-vision-camera` + ML Kit face detection calibrated to each student's own book-reading angle—looking *down* at a textbook is treated as focus, not distraction.
- **Privacy-First & Load-Shedding Aware:** No video frames are stored or transmitted. Ambient light sensing only classifies missing-face blackouts so power outages don't penalize the student.
- **Smart Timer & Adaptive Sizing:** Auto-pauses when away, tracks median attention span, and feeds it back into recommended session lengths.
- **Bundled Offline Voice Pack:** Ships **106 pre-rendered audio clips** (5 voices—Alice, George, Sarah, Brian, River—× 21 cues + chime) for ~0 ms offline playback with zero runtime TTS cost.

### 5. Theorem Dojo, Spaced Repetition & Wellbeing
- **Theorem Dojo (مسئلہ ڈوجو):** Offline tap-to-arrange geometric proof puzzle covering **10 PCTB theorems** (6 Class 10 compulsory Q9 theorems + 4 Class 9 proof results).
- **FSRS-Lite Spaced Repetition:** Fully local flashcard scheduler that resurfaces cards right before they would be forgotten.
- **Readiness Analytics:** Per-subject readiness rings, predicted grade bands, and an **Exam-Day Risk** list highlighting high-weight chapters with thin preparation.
- **Stress Relief & Motivation:** Interactive **4-4-4-4 Box Breathing** orb with Urdu cues and an **Allama Iqbal Poetry Deck** (81 curated couplets).

### 6. Local-First Storage & Opt-In Cloud Backup
- **No Account Required:** Everything lives on-device in Zustand + `AsyncStorage`.
- **Portable File Backup:** Export and import full study state as JSON files at any time.
- **Optional Cloud Backup:** Opt-in Supabase Auth + Row-Level-Security-protected single-row backup with server-enforced optimistic concurrency (`rev`), pre-restore undo snapshots, and background debounced sync.

---

## Project Structure

```text
├── app/                      # expo-router file-based screens & tab navigation
│   ├── (tabs)/               # Main tabs: today, plan, practice, ustaad, progress
│   ├── focus.tsx             # Focus Guard study timer & camera view
│   ├── dojo.tsx              # Theorem Dojo proof puzzle
│   ├── grader.tsx            # Handwritten answer grader
│   ├── snap.tsx              # Photo-to-flashcard generator
│   ├── quiz.tsx              # Chapter MCQ quiz
│   ├── review.tsx            # FSRS-lite flashcard review
│   ├── breathe.tsx           # Box-breathing stress relief
│   ├── motivation.tsx        # Allama Iqbal poetry deck
│   ├── cloud.tsx             # Opt-in Supabase cloud backup
│   ├── settings.tsx          # Profile, Focus Guard, voice picker, diagnostics
│   └── onboarding.tsx        # 8-step local onboarding flow
├── src/
│   ├── data/                 # Syllabus, BISE boards, theorems, Iqbal poetry
│   ├── lib/                  # Plan engine, Gemini AI layer, FSRS, readiness, backup
│   │   └── focusGuard/       # State machine, calibration, native/web camera, voice
│   ├── store/                # Zustand stores (app state & cloud sync metadata)
│   ├── components/           # Custom SVG icons, rings, session cards, waveforms
│   └── theme/                # Ink & Ivory + Pakistan Green design tokens
├── scripts/                  # 9 standalone tsx verification & utility scripts
├── supabase/                 # PostgreSQL schema & RLS policies for cloud backup
├── docs/                     # Curriculum provenance & project submission docs
└── .github/workflows/        # Local EAS Android APK builder & keepalive cron
```

---

## Getting Started

### Prerequisites
- **Node.js 20+** and **npm** (`.npmrc` sets `legacy-peer-deps=true`)
- **Android Studio / Dev Client** for native features (camera, speech recognition)

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment variables
Create a `.env` file in the project root:

```env
# Required for AI features (Ustaad, Quizzes, Answer Grader, Snap to Study)
# Free key: https://aistudio.google.com/apikey
EXPO_PUBLIC_GEMINI_API_KEY=your_primary_key

# Optional: spare keys from other Google accounts for independent free-tier quota buckets
# Slots _1 through _10 are supported
EXPO_PUBLIC_GEMINI_API_KEY_1=second_account_key
EXPO_PUBLIC_GEMINI_API_KEY_2=third_account_key

# Optional: enables Supabase cloud backup (app works fully offline without these)
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_publishable_anon_key
```

> **Note:** For production/public distribution, Gemini API calls should be proxied through a backend server rather than shipping `EXPO_PUBLIC_*` keys in the client bundle.

### 3. Run the app
- **Web (fastest for UI & non-camera flows):**
  ```bash
  npm run web
  ```
- **Android Development Build (required for Focus Guard camera & Voice input — Expo Go is not supported):**
  ```bash
  npx expo start --dev-client
  ```

---

## Building the Android APK

### Option A: EAS Cloud Build
```bash
npm i -g eas-cli
eas login
eas build -p android --profile preview
```

### Option B: GitHub Actions Local Runner
Trigger the **Build APK (local, no EAS queue)** workflow (`.github/workflows/build-apk.yml`) from the Actions tab. It requires an `EXPO_TOKEN` repository secret and outputs a signed `manzil-apk` artifact.

---

## Verification & Testing

Manzil includes **9 standalone `tsx` verification suites** covering **989 offline assertions** plus live-service checks:

```bash
# Offline suites (989 assertions total)
npx tsx scripts/test-plan-engine.ts     # 152 assertions — plan-engine invariants
npx tsx scripts/test-study-ahead.ts     # 285 assertions — day-by-day study-ahead simulation
npx tsx scripts/test-backup-schema.ts   #  67 assertions — backup validation & hostile inputs
npx tsx scripts/test-focus-guard.ts     # 173 assertions — Focus Guard traces & voice cues
npx tsx scripts/audit-study-engine.ts   # 186 assertions — input responsiveness audit
npx tsx scripts/audit-lifecycle.ts      # 126 assertions — clock jumps, exam passing, stale backups

# Type-check & bundle smoke test
npx tsc --noEmit
npx expo export --platform android
```

Live-service suites (`test-gemini-keypool.ts`, `test-grader-bands.ts`, `test-cloud-backup-live.ts`) are also available in `scripts/` when API keys / Supabase credentials are configured.

---

## Tech Stack

- **Framework:** Expo SDK 57 · React Native 0.86 · TypeScript 6.0 · `expo-router`
- **State & Storage:** Zustand 5 · `AsyncStorage`
- **UI & Motion:** `react-native-reanimated` 4.5 · `react-native-svg` · `expo-haptics` · Space Grotesk & Noto Nastaliq Urdu
- **AI:** Google Gemini (`gemini-3.5-flash`, `gemini-3.6-flash`, `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`) with JSON-mode `responseSchema` & multimodal vision
- **On-Device ML & Media:** `react-native-vision-camera` · `react-native-vision-camera-face-detector` · `expo-speech-recognition` · `expo-audio` · `expo-sensors`
- **Cloud Backup (Opt-In):** Supabase Auth + PostgreSQL (Row Level Security)

---

## License

MIT — see [LICENSE](LICENSE).
