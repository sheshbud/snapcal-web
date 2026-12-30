# Sylla iOS app: build and upload

The iOS app is the same React/Vite web app, bundled into a native shell with
Capacitor 9. Dependencies come from **Swift Package Manager**: no CocoaPods.

## What's in this branch
- `capacitor.config.json`: app id `com.sheshbud.sylla`, name Sylla, web files from `dist/`, **no `server.url`** (everything is bundled in the app).
- `ios/`: the Xcode project. Version **1.0**, build **1**. Serif-S app icon and launch screen.
- Native plugins: Camera, Local Notifications, Share, Filesystem.
- In the app (not on the website):
  - Scan opens the native camera / photo library sheet.
  - Each event's reminders are scheduled as local notifications (events with no time use 9:00 AM).
  - "Send to my calendar" writes a `.ics` file and opens the iOS share sheet.
  - All Google sign-in and Google Calendar buttons are hidden, and the Google script never loads.
- Consent popup before the first scan: "Your photo is sent to Anthropic's AI to read the dates. It isn't stored. Dates stay on your device."
- Info.plist: camera and photo-library permission text, `ITSAppUsesNonExemptEncryption = NO` (HTTPS only).

## Build (needs a Mac with Xcode 26 or newer)
```bash
git clone https://github.com/sheshbud/snapcal-web.git
cd snapcal-web
git checkout ios
npm ci
npm run build        # builds dist/ using .env.production
npx cap sync ios     # copies dist/ into the app and resolves Swift packages
npx cap open ios     # opens ios/App/App.xcodeproj in Xcode
```

## Upload to App Store Connect
1. In Xcode, select the **App** target > **Signing & Capabilities**. Pick your Team. If `com.sheshbud.sylla` is taken in your account, change the Bundle Identifier there **and** `appId` in `capacitor.config.json`, then run `npx cap sync ios` again.
2. Pick **Any iOS Device (arm64)** as the destination, then **Product > Archive**.
3. In Organizer: **Distribute App > App Store Connect > Upload**.
4. In App Store Connect:
   - Privacy Policy URL: https://getsylla.vercel.app/privacy.html
   - App Privacy: photos are sent to a third-party AI (Anthropic) only to read dates, are not stored, and are not linked to the user. A random device ID is used for rate limiting.

## Before testing scans on a phone
The backend (`snapcal-backend`) only allows requests from the website right now.
`ALLOWED_ORIGIN` must also allow `capacitor://localhost`, or every scan in the app will fail.

## Test on a real iPhone (the simulator can't cover these)
- Take a photo of a real syllabus with the camera, then pick one from the photo library. Check the permission prompts read correctly.
- Scan works end to end over cellular and Wi-Fi.
- Allow notifications, save an event with a reminder a few minutes out, lock the phone, and confirm it fires.
- Delete or edit that event and confirm the old notification no longer fires.
- "Send to my calendar" opens the share sheet. Pick Calendar (or Files), confirm events import with their alerts.
- No Google button anywhere: menu, export chooser, event editor.
- Consent popup shows once before the first scan and not again after agreeing.
- The Privacy Policy link in the popup opens and reads correctly.
- Rotate the phone, try light and dark mode, and an iPad if you have one (the app allows iPad).
- Kill and reopen the app: saved events are still there.
