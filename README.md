# ChatX — Firebase real-time chat starter

A mobile-friendly, browser-based private chat starter that you can host from GitHub Pages. It includes email/password sign-in, account creation, finding an existing user by email, one-to-one conversations, and live text messages.

## 1. Create Firebase project
1. Open https://console.firebase.google.com/ and create a project.
2. Add a **Web app** and copy its Firebase config.
3. In `index.html`, replace the placeholder values in `firebaseConfig`.
4. In Firebase Authentication → Sign-in method, enable **Email/Password**.
5. In Firestore Database, create a database.

## 2. Add Firestore rules
Open Firestore → Rules and paste the contents of `firestore.rules`, then Publish.

## 3. Run locally
Open `index.html` using a local web server (not a `file://` URL). For a phone-only workflow, upload the files to a GitHub repository and enable GitHub Pages.

## 4. Publish with GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html` and `firestore.rules`.
3. Repository Settings → Pages → Deploy from a branch → `main` → `/root` → Save.
4. Open the published Pages URL.

## Important
- This is a starter project, not a finished Play Store APK.
- Never publish service-account keys. The web config is designed for client apps; protect your database with rules.
- The included rules allow signed-in users to read user profile documents to support email lookup. For a production app, use a trusted backend/Cloud Function for privacy-preserving friend discovery, add abuse reporting, rate limits, blocking, and stronger profile visibility controls.
- The UI currently supports private text chats only. Group chats, friend requests, media, voice notes, push notifications, and APK packaging are future upgrades.
