# Google Play Console — Data Safety, Health Apps & App Access Cheat Sheet (`liv.life v3.7.0`)

Use this reference directly when filling out the **App content** forms in Google Play Console for `com.varun.livlife`.

---

## 1. Data Safety Overview

- **Does your app collect or share any of the required user data types?** → **Yes** (only when the user voluntarily signs in to optional Firebase social/sync features; offline guest users send zero account/personal data to developer servers).
- **Is all of the user data collected by your app encrypted in transit?** → **Yes** (HTTPS / TLS via Firebase, TMDB, Open Library, Google Books, RAWG, Cloudflare Worker, and user-chosen BYOK AI endpoints).
- **Do you provide a way for users to request that their data is deleted?** → **Yes**
  - **In-app deletion:** `Today → Profile Avatar → Accounts & Privacy → My Account → Delete Account & Data`
  - **External deletion URL:** `https://tidal-bytes.github.io/liv.life-releases/delete-account.html`
- **Privacy Policy URL:** `https://tidal-bytes.github.io/liv.life-releases/privacy-policy.html`

### Data Types Collected (Optional Signed-In Social & Sync Features Only)

| Play Category | Data Type | Collected? | Shared w/ 3rd Parties? | Ephemeral? | Optional? | Purpose |
|---|---|---|---|---|---|---|
| **Personal info** | Name | Yes | No | No | Yes (only on sign-in) | App functionality (profile, chat/group sender name) |
| **Personal info** | Email address | Yes | No | No | Yes (only on sign-in) | Account management, friend lookup |
| **Personal info** | User IDs (`uid`, `@userId`) | Yes | No | No | Yes (only on sign-in) | App functionality, friend discovery, sync |
| **Messages** | Other in-app messages (1:1 chat, group chat, trip chat) | Yes | No | No | Yes (only when sent) | App functionality (real-time messaging) |
| **Photos and videos** | Photos (compressed trip/chat photos if user attaches) | Yes | No | No | Yes | App functionality (shared trip/chat media) |
| **App activity** | Other user-generated content (shared lists/notes/events/trips) | Yes | No | No | Yes | App functionality (real-time collaboration) |
| **Device or other IDs** | FCM registration token | Yes | No | No | Yes | App functionality (push notifications) |
| **Financial info** | Personal ledger / transactions | **No** (on-device only) | **No** | — | — | Stored locally in Room only; never synced to Firestore |
| **Health and fitness** | Health Connect summaries | **No** (on-device only) | **No** | — | — | Read locally on-device for `Life › Review`; never uploaded |
| **Location / Contacts / SMS / Advertising ID** | Any | **No** | **No** | — | — | Not requested or collected |

> **Note on BYOK AI:** When a user pastes their own Gemini / Claude / ChatGPT API key, prompts go **directly from the device** to that user's selected provider. Zero developer API keys or developer AI proxy servers are used.

---

## 2. Health Apps Declaration (Android Health Connect)

- **Does your app access Health Connect?** → **Yes** (strictly optional, read-only).
- **Primary category / use case:** **Activity and Fitness** / **Personal wellness tracking** (displays user's own steps, sleep duration, and activity trends alongside their habits/mood in `Life › Review`).
- **Health Connect permissions compliance:**
  - Read-only, user-initiated via Settings / Review.
  - Zero cloud upload, zero advertising, zero medical diagnosis or clinical claims (explicit disclaimer shown in `Accounts & Privacy → Disclaimers`).

---

## 3. Permissions Justification Summary

- `INTERNET` / `ACCESS_NETWORK_STATE`: Optional Firebase sync, FCM push relay, media catalog lookups (TMDB, Open Library, Google Books, RAWG), optional user-supplied BYOK AI.
- `POST_NOTIFICATIONS`: Local reminders (tasks, events, 48h bills) and FCM push alerts for chat/shared lists.
- `RECORD_AUDIO`: Strictly user-initiated voice notes inside `Planner → Notes`.
- `READ_CALENDAR` / `WRITE_CALENDAR` (if requested): Strictly optional Google Calendar sync inside `Today` / `Planner → Events`.
- `USE_BIOMETRIC`: Optional fingerprint/face unlock for `Life › Journal`.
- `READ_SMS` / `RECEIVE_SMS`: **NOT requested / NOT used.**

---

## 4. App Access (Play Console Reviewer Instructions)

Select: **"All or some functionality is restricted"** (because Firebase Friends, Groups, Chat, and Cloud Sync require signing in; all core local tabs work offline without sign-in).

Provide the reviewer with **both**:
1. **Guest / Offline Mode:** On first launch, tap **`Skip for now (Use Offline)`** to access `Today`, `Planner`, `Study`, `Money`, and local `Life` tabs immediately with zero login required.
2. **Dedicated Test Account (Email/Password):**
   - Pre-create a dedicated test account inside Firebase Console → Authentication → Email/Password (e.g., `reviewer@<yourdomain>` with a strong unique password — **never commit the password to Git!**).
   - Tell the reviewer:
     > *"On the Welcome screen, expand **'Sign in with Email (Reviewer / Test)'** (or go to Today → Profile Avatar → Accounts & Privacy → Sign in with Email) and enter the credentials provided here to test Friends, Groups, Chat, Trips, Push Notifications, and Account Deletion."*

---

## 5. GitHub Pages Setup (5 Minutes)

1. Push `docs/privacy-policy.html` and `docs/delete-account.html` to your public releases repository (`tidal-bytes/liv.life-releases`).
2. In GitHub repo **Settings → Pages → Build and deployment**, set **Source** = `Deploy from a branch`, **Branch** = `main`, **Folder** = `/docs` (or copy the two HTML files into `main/docs/`).
3. Verify both URLs load cleanly over HTTPS on mobile:
   - `https://tidal-bytes.github.io/liv.life-releases/privacy-policy.html`
   - `https://tidal-bytes.github.io/liv.life-releases/delete-account.html`
