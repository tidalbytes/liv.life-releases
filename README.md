# liv.life-releases
Official Android releases for liv.life — a calm, all-in-one personal OS built in Material Design 3 Expressive.
## Download & Auto-Updates

### Option 1: Automatic Updates via Obtainium (Recommended)
1. Install [Obtainium](https://github.com/ImranR98/Obtainium/releases) (`app-release.apk`) on your Android phone.
2. Tap the button below on your phone to add **liv.life** in one tap:

[![Get it on Obtainium](https://img.shields.io/badge/Get_it_on-Obtainium-3A7AFE?style=for-the-badge&logo=android&logoColor=white)](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://add/https://github.com/tidalbytes/liv.life-releases)

*(Or manually open Obtainium → **Add App** → paste `https://github.com/tidalbytes/liv.life-releases` → tap **Add** → **Install**.)*

### Option 2: Direct APK Download
Go to the [Latest Release](https://github.com/tidalbytes/liv.life-releases/releases/latest) page, expand **Assets**, and download `liv.life-v3.6.0.apk`.

> **Samsung One UI Users:** If installation is blocked, briefly toggle off **Settings → Security and privacy → Auto Blocker** before installing.

# liv.life

**liv.life v3.6.1** — a calm, all-in-one Android personal OS built by a physician with the help of AI (Gemini) in pure **Material Design 3 Expressive (`1.5.0+`)**.

> Hi, I'm Varun. I'm a physician who has wanted to build my own apps for a long time, even though I'm not a professional coder. Tired of juggling half a dozen different apps just to keep up with daily tasks, notes, finances, study prep, habits, and trips with friends, I got into vibe coding with AI (Gemini) and built liv.life from scratch. It started as one calm, focused space to simplify my own busy routine, and I hope it makes yours a little easier too.

---

## Feature Tour

- **Today** — Customizable 11-widget Bento command center, tactile `Add` / `Pin` tonal pills, root-level Global Search, Quick Capture FAB, Pending Salary confirmation, Due-for-Revision card, and 1-tap Mood logging.
- **Planner** — 5 swipeable hubs with adaptive **Samsung Galaxy Z Fold 7** split-pane master-detail:
  - **Events:** Smooth vertical month scrolling (`VerticalPager`, ±100 yrs), Month / Week / Day / Schedule views, unlimited M3 Month/Year picker (1970–2100), Indian holidays, and offline natural-language entry.
  - **To-Do:** Smart lists, stars, subtasks, reminders, recurring tasks, real-time `+ Add Friends` sync, and 30-day Soft Trash.
  - **Notes:** Rich text, checklists, photos, voice notes, color/label filters, Obsidian-ready `.md` export, and real-time sharing.
  - **Trips:** Kanban trip boards, live chat, packing checklists, and **Trexpense + Splitwise Trip Budget** (`EQUAL`, `EXACT`, `SHARES`, `POOL` splits, greedy debt simplification, and 1-tap `Log My Share in Money`).
  - **Countdowns:** Live milestones (`Days` or `Days + Hours`), pinned alerts synced to `Today`, and automatic Logbook bridge.
- **Study** — Study tracks, source filters, interactive status filters, inline sub-topic checklists, spaced-repetition intervals (`3d | 7d | 14d | 30d`), `Mark Revised` scheduling, `.md` export, and persistent background + floating-overlay Focus Timer.
- **Money** — Strict **real-cash Safe-to-Spend engine** (never assumes unpaid salary), Finance Hub (`Liquid`, `Cards`, `Locked Assets`, `Commitments`), Quick Bank Balance Reconcile, and consolidated 48h upcoming bill digests.
- **Life** — Dynamic catch-all hub for **Friends** (`@userId`, two-way requests, direct chat, event RSVPs), **Goals**, **Habits** (scheduled rest days + 2/month Freeze passes), **Logbook** (Movies, TV, Books, Games), **Private Locked Journal** (PIN + biometrics), and **Review** (Health Connect + insights).
- **8 Jetpack Glance Widgets** — Daily Hub, Mood, Notes & To-Do, Habits, Focus, Quick Actions, **Next Countdown (`2×2` resizable)**, and **Daily Habits Strip (`4×1` / `4×2` resizable)**.
- **3-Layer Tutorials** — 4-card first-launch Welcome Tour, 14 dismissible per-module coach cards, and replayable `App Guide & Tutorials` in `General Settings`.

---

## Privacy & Strict BYOK-Only AI

- **Offline-First Local Storage:** Core data lives on your device in an encrypted-friendly Room database (`version = 28`).
- **Zero SMS Permissions:** Personal finance tracking never reads or requests SMS access.
- **Optional Firebase Sync:** Google Sign-In + Cloud Firestore are strictly opt-in for Friends, Trips, Shared Lists, and Shared Notes.
- **App-Switcher Privacy Blur:** Optional `FLAG_SECURE` toggle in `Accounts & Privacy` hides **Private Journal** and **Money / Finance Hub** in Android Recents.
- **Strict BYOK-Only Online AI:**
  - **Default on fresh install:** `Offline / Local` deterministic rules — **zero developer API keys** and **zero shared cloud AI quota** are bundled or consumed.
  - **Online AI (`Gemini`, `Claude`, or `ChatGPT`)** activates **only** after you paste and save **your own personal API key** inside `Accounts & Privacy → AI Features` (stored locally in Android Keystore / `EncryptedSharedPreferences`, strictly excluded from JSON backups).
  - 1-tap **Copy / Share Prompt** works offline in every AI card.
- **Local Crash-Log Safety Net:** Uncaught crashes are written locally to `filesDir/last_crash.txt` (never uploaded) with an optional `Copy Last Crash Log` button in `Accounts & Privacy`.

---

## Install & Auto-Update

- **Direct APK:** Download the latest signed APK from **GitHub Releases** and install/update in place (`com.varun.livlife`).
- **Obtainium Auto-Update:** Add the public Releases repository URL in **Obtainium** to check for and install new `liv.life` APK releases automatically.

---

## Credits, Attributions & Disclaimers

- **TMDB:** This product uses the TMDB API but is not endorsed or certified by TMDB.
- **RAWG:** Video game catalog powered by [RAWG Video Games Database (rawg.io)](https://rawg.io).
- **Open Library & Google Books:** Book search and metadata powered by Open Library (with custom `User-Agent: liv.life/3.6.1 (Android)`) and Google Books.
- **Tech Stack:** Kotlin, Jetpack Compose, Material Design 3 Expressive (`1.5.0+`), Material 3 Adaptive, Room, Hilt, Jetpack Glance, WorkManager, Firebase (Auth & Firestore), Android Health Connect, and optional BYOK AI (Gemini, Claude, ChatGPT).

### Disclaimers
- **Personal Budgeting Aid:** Safe-to-Spend, Weekly Allowances, and AI Financial Analyst outputs are personal tracking tools—not financial or investment advice.
- **AI Accuracy:** AI-generated insights can make mistakes—always verify important details.
- **Wellness Tracking:** Health Connect metrics and habit insights are for personal organization only and are not medical advice.

---

## Build Metadata (Maintainer)

- `applicationId`: `com.varun.livlife` *(preserved for in-place updates & Firebase bindings)*
- `versionName`: `3.6.1` · `versionCode`: `29`
- `minSdk`: `26` · `targetSdk`: `35` · `compileSdk`: `37`
- Copy `local.properties.example` → `local.properties` for local builds; signing keystores and `local.properties` are strictly gitignored.
- `app/google-services.json` is kept **strictly in the private source repository** and must **never** be committed to a public releases repository (see `app/google-services.example.json` for a sanitized template).
