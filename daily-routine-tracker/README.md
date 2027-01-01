# Daily Routine Tracker (Phase 1)

A mobile-first React + Vite PWA using Firebase Google Authentication and Cloud Firestore. Data is stored below `users/{uid}/entries/{entryId}`. The same account can use the app on iPhone and laptop.

## Included

- Google sign-in with persistent browser session.
- Firestore local persistent cache for offline reads/writes (browser support permitting).
- Routine items in `src/config.js`.
- Today cards, counts, last timestamps, undo-last-entry, edit and delete.
- Bath product checkboxes; lunch/dinner done entries; cigarette count and elapsed time.
- Date-filtered history, 7/30-day cigarette totals, 30-day bath product totals, forgotten-entry form.
- CSV export for a date range.
- Light/dark mode, installable PWA shell, responsive thumb-friendly layout.
- Firestore rules scoped to the signed-in user's UID.

## 1. Create Firebase project

1. Open the [Firebase Console](https://console.firebase.google.com/) and create a project (the free Spark plan is sufficient for this starter app; check current quotas before heavy use).
2. In **Build → Authentication → Get started → Sign-in method**, enable **Google**. Choose a support email and save.
3. In **Authentication → Settings → Authorized domains**, ensure your local and deployed domains are present. Add your Vercel domain after deployment.
4. In **Build → Firestore Database**, create a database. Choose a location close to your users. Start in production mode.
5. Open **Project settings → General → Your apps**. Add a Web app and copy its Firebase config values.

## 2. Find your Firebase UID

1. Run the app and sign in with Google once.
2. In Firebase Console, open **Authentication → Users**.
3. Find the Google account you signed in with. Copy the value in the **User UID** column.
4. The app automatically writes only under `users/{that UID}/entries`. You do not need to paste the UID into the app.

## 3. Apply Firestore security rules

1. In Firebase Console, open **Firestore Database → Rules**.
2. Replace the editor contents with the contents of `firestore.rules`.
3. Click **Publish**.

Before publishing, replace `YOUR_FIREBASE_UID` in `firestore.rules` with the UID you copied in step 2. The rule then permits reads and writes only for that exact account and only under its matching `users/{uid}` path. To add another user later, expand the allowlist deliberately (for example, with an explicit `in [...]` list). Never use open rules such as `allow read, write: if true`.

## 4. Run locally

Install Node.js (current LTS), then:

```bash
npm install
cp .env.example .env.local
```

Fill `.env.local` with the Web app config from Firebase Project Settings. The values must use the `VITE_` prefix because Vite exposes them to browser code. Firebase web config is not a server secret; access control is enforced by Authentication and Firestore rules. Do not put service-account JSON or private keys in these variables.

```bash
npm run dev
```

Open the local URL Vite prints. Sign in and test creating, editing and deleting entries. To test offline, first load the app while online, then use browser dev tools to switch offline. Firestore writes made offline are queued locally and sync when the connection returns. The sync indicator shows pending or failed states. Browser storage can be cleared by the user or browser, so offline cache is not a backup.

## 5. Push to GitHub

1. Create an empty GitHub repository.
2. From this folder run:

```bash
git init
git add .
git commit -m "Build daily routine tracker PWA"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Do not commit `.env.local`. It is ignored by Vite's default `.gitignore` only if you add one; this project includes a `.gitignore` below.

## 6. Deploy to Vercel

1. Sign in to [Vercel](https://vercel.com/) and choose **Add New → Project**.
2. Import the GitHub repository.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. In Project Settings → Environment Variables, add each variable from `.env.example` for Production (and Preview if desired).
5. Deploy.
6. Copy the Vercel domain and add it to Firebase Authentication → Settings → Authorized domains.
7. Redeploy if needed, then test Google login, create/edit/delete, offline reload, and CSV export on iPhone and laptop.

## 7. Install on iPhone

Open the deployed HTTPS URL in Safari → Share → **Add to Home Screen**. Launch from the new home-screen icon. Sign in with the same Google account used on the laptop. iOS may limit background/service-worker behavior; open the app online occasionally so the shell and Firestore cache can refresh.

## Day grouping rule

All timestamps are stored as epoch milliseconds and displayed in `Asia/Kolkata`. The app first groups entries inside an explicit wake→sleep session, including sleep after midnight. When either boundary is missing, it uses 4:00 AM as the fallback cutoff (events before 4:00 AM belong to the previous calendar date). If you record multiple wake entries before a sleep entry, the newest wake starts the active session. Review unusual/missed boundary taps in History.

## Notes / Phase 2

Phase 2 is intentionally not included. Calendar sync should be added only after Phase 1 is deployed and verified. It will require a Vercel server function, verified Firebase ID tokens, secure OAuth token storage, and explicit per-item opt-in (default off). Never store Google refresh/access tokens in browser Firestore documents or local storage.
