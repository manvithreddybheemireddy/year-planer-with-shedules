# 2027 Liquid Glass Planner (PWA + Real-Time Cloud Sync)

A responsive, Apple Liquid Glass–inspired 2027 planner designed for **MacBook (16:9)** and **Android (9:16)**, complete with offline PWA support and optional real-time **Google Sign-In + Firebase Firestore** sync.

## Files Included
- `index.html` — The complete planner app
- `manifest.json` — Web App Manifest for Android & MacBook installation
- `sw.js` — Offline service worker (network-first for instant GitHub Pages updates)
- `icon-192.png` & `icon-512.png` — Liquid Glass app icons

---

## 1. Host Free on GitHub Pages (takes ~2 minutes)
1. Create a new repository on GitHub (e.g., `planner-2027`).
2. Upload all 5 files (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) into the repo root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch** → branch **`main`** / folder **`/(root)`** → **Save**.
5. After ~1 minute, your live app URL will be:
   `https://<your-username>.github.io/planner-2027/`

---

## 2. Install as an App on MacBook & Android

### MacBook
- **Safari:** Open your GitHub Pages URL → menu bar **File → Add to Dock…** → **Add**.
- **Chrome:** Open the URL → click the **Install** icon in the address bar (or **⋮ → Cast, save, and share → Install page as app…**).

### Android
- **Chrome:** Open your GitHub Pages URL → tap **⋮** → **Add to Home screen** / **Install app** (or tap **Install App on This Device** inside **Me → Real-Time Cloud Sync**).

---

## 3. Enable Free Real-Time Cloud Sync (Google Account)
1. Go to [Firebase Console](https://console.firebase.google.com/) and create a free project (e.g., `my-2027-planner`).
2. **Authentication:**
   - Open **Build → Authentication → Get started**.
   - Enable **Google** sign-in provider.
   - Open **Settings → Authorized domains** and add `<your-username>.github.io`.
3. **Firestore Database:**
   - Open **Build → Firestore Database → Create database** (Start in production mode, pick your nearest region).
   - Open the **Rules** tab and paste these rules so **only your signed-in Google account** can read or write your planner:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
   - Click **Publish**.
4. **Get Your Web App Config:**
   - Click the gear icon → **Project settings → Your apps → Web (`</>`)**.
   - Copy the config JSON object:
     ```json
     {
       "apiKey": "...",
       "authDomain": "your-project.firebaseapp.com",
       "projectId": "your-project",
       "storageBucket": "your-project.appspot.com",
       "messagingSenderId": "...",
       "appId": "..."
     }
     ```
5. **Connect in the Planner:**
   - Open the planner on MacBook and Android → go to **Me → Real-Time Cloud Sync → Firebase Config**.
   - Paste your JSON config → **Save & Connect** → **Sign in with Google**.
   - *(Tip: You can also paste your config directly into `DEFAULT_FIREBASE_CONFIG` inside `index.html` before pushing to GitHub so every new device connects automatically!)*

Every edit (tasks, habits, water drops, sleep, workouts, calendar events, mind maps, journal entries, and Year in Pixels) now syncs in real time across your devices.

---

## Backup & Privacy
- Your planner works 100% offline using browser `localStorage`.
- Manual **Sync Code** and **JSON Backup** (for Google Drive) remain available under **Me**.

---

## 4. Optional: True 2-Way Google Calendar Sync
1. Open the [Google Cloud Console](https://console.cloud.google.com/) and select your Firebase project.
2. Go to **APIs & Services → Library** → search **Google Calendar API** → click **Enable**.
3. Inside the planner, tap **Sync Google Calendar** (in the **This Week / Month** tab) or **Connect & Pull Events** / **Push Week to Google** (in **Me → Google Ecosystem Integration**).

---

## 5. Auto-Sync Daily Steps from Phone Health Apps
Because browsers block websites from directly reading Apple Health or Google Health Connect, you can either tap `+500` / `+1k` / `Set` inside the **Workouts** card, or automate it with **Apple Shortcuts** (iPhone/Mac) or **MacroDroid / Tasker** (Android) by opening:
```
https://<your-username>.github.io/planner-2027/?steps=6420
```
The planner immediately saves the step count and syncs it to your other devices via Firebase.
