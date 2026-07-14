# Packaging Divyakart as a Mobile App (Capacitor)

This turns the website into an installable Android/iOS app using
[Capacitor](https://capacitorjs.com) — it wraps your existing site in a thin
native shell (a "WebView" app). It does **not** make your site backend-driven,
add real payments, or change any functionality — it's the same site, just
installable from a Play Store / App Store listing instead of a browser.

## Before you start

- **Android**: needs [Android Studio](https://developer.android.com/studio)
  (free) installed. Works fine on Windows, Mac, or Linux.
- **iOS**: needs a **Mac** with Xcode installed. There is no way around this —
  Apple only allows building iOS apps on macOS. If you don't have a Mac, you
  can either borrow one, use a cloud Mac service (e.g. MacStadium, GitHub
  Actions macOS runners), or skip iOS for now and launch Android-only.
- **Google Play**: one-time **$25 USD** registration fee for a developer
  account, plus their review process (usually a few days).
- **Apple App Store**: **$99 USD/year** developer account, plus a usually
  stricter review process.

## ⚠️ Read this before submitting to app stores

Apple's App Store guidelines (section 4.2, "Minimum Functionality") routinely
**reject** apps that are just a website wrapped in a WebView with no real
native functionality added — push notifications, offline support, device
integration, etc. Google Play is more lenient about this, but a bare wrapper
app can still get flagged. Treat this as a way to test/demo on a real device,
not as a guaranteed path to App Store approval. If you want a stronger chance
of approval, we should add at least one genuinely native feature (push
notifications for booking reminders is a natural fit here) before submitting.

## Setup steps

```bash
npm install
```

This pulls in the Capacitor packages already added to `package.json`.

### 1. Build the web app and add the Android platform

```bash
npm run build
npx cap add android
```

### 2. Generate app icons & splash screen from the included artwork

```bash
npx capacitor-assets generate
```

This reads `resources/icon.svg` and `resources/splash.svg` (already included
in this project, matching the site's branding) and generates every required
Android icon/splash size automatically.

### 3. Sync your web build into the native project

Run this every time you change `src/App.jsx` and want the app to reflect it:

```bash
npm run build:mobile
```

### 4. Open in Android Studio and run it

```bash
npm run android:open
```

Android Studio will open. Pick a device/emulator and hit ▶ Run. The app will
install and launch with your site inside it.

### 5. Build a release APK/AAB for the Play Store

Inside Android Studio: `Build → Generate Signed Bundle / APK`, follow the
wizard to create a signing key (back this up somewhere safe — you need the
*same* key for every future update), and produce an `.aab` file. That's what
you upload to the [Google Play Console](https://play.google.com/console).

## iOS (Mac only)

```bash
npx cap add ios
npm run build:mobile
npx cap open ios
```

This opens Xcode. You'll need an Apple Developer account to run on a real
device or submit to the App Store; the simulator works without one.

## What this does NOT give you

- No backend, no real login, no real database — same mock data as the website
- No real payments — the "Confirm & Pay" screen is still a visual mock
- No push notifications, offline mode, or other native features (yet)
- No guarantee of app store approval (see the warning above)

This is a real, installable app shell — a solid way to test the experience on
an actual phone and show people something tangible. Treat the backend/payment
work as a separate, follow-up project.
