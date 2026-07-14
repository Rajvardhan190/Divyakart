# Setting Up Real Authentication (Firebase)

The login system now does **real** sign-up and sign-in — real password
validation, real sessions that persist across page refresh, real per-user
data stored in a database. It's not the "any input continues" demo anymore.

This uses **Firebase** (a free Google service) instead of a custom backend
server, so you don't have to build or host your own auth server.

## 1. Create a free Firebase project

1. Go to **https://console.firebase.google.com**
2. Click **"Add project"** → give it any name (e.g. `divyakart`) → continue
   through the wizard (you can disable Google Analytics, it's not needed).

## 2. Turn on Email/Password sign-in

1. In your new project, left sidebar → **Build → Authentication**
2. Click **"Get started"**
3. Click **"Email/Password"** in the list of providers → toggle it **on** →
   **Save**

## 3. Create a database

1. Left sidebar → **Build → Firestore Database**
2. Click **"Create database"**
3. Pick any location close to you → start in **test mode** for now (this
   lets the app read/write freely while you're building; we'll lock it down
   with real security rules before going live — see the note at the bottom)

## 4. Get your config values

1. Click the **gear icon** (top-left, next to "Project Overview") →
   **Project settings**
2. Scroll down to **"Your apps"** → click the **`</>`** (web) icon
3. Give the app any nickname → **Register app**
4. Firebase shows you a code block with a `firebaseConfig` object — copy
   each value into `src/firebaseConfig.js` in this project, replacing the
   `"PASTE_YOUR_..._HERE"` placeholders.

## 5. Run it

```bash
npm install
npm run dev
```

Go to the Login page, pick **"Create Account"**, fill in your name/email/
password, and submit. You should land on the matching dashboard. Refresh
the page — you should still be logged in (that's the real session working).
Log out and log back in with the same email/password to confirm sign-in
also works.

## What's real now vs. what's still mock

**Real:**
- Account creation, password validation, sign-in, sign-out
- Sessions persisting across refresh
- Each user's name/email/role stored in Firestore under `users/{uid}`
- Role-based redirect to the correct dashboard (Devotee / Priest / Admin)
- Dashboard routes are now actually protected — typing the URL or clicking
  through without being signed in redirects you to the login page

**Still mock** (separate future work):
- Booking data, earnings charts, priest requests, payment processing — all
  still hardcoded sample data, same as before. Login is the foundation;
  making bookings/payments real is the next layer on top of this.

## Before you go live: lock down your security rules

"Test mode" Firestore rules allow **anyone** to read/write **any** data —
fine while building, not fine once real users sign up. Before launch, go to
Firestore Database → Rules and replace them with something like:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

This says: only signed-in users can read profiles, and you can only ever
write to *your own* profile document — not anyone else's.
