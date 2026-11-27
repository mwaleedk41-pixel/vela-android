# WALEED STUDIO for Android

The Vela video editor as an installable Android app (Android 10 and newer).

The editor itself lives in `app/src/main/assets/index.html`. The app adds what a browser can't:
- import from Gallery or Files
- saving exports straight into **Movies/Waleed Studio**, **Pictures/Waleed Studio** or **Music/Waleed Studio**
- microphone access for voiceovers
- the back button
- keeping the screen on while exporting

## Option A: build with Android Studio (about 5 minutes)

1. Unzip this folder.
2. In Android Studio choose **File → Open** and select the `Vela-Android` folder.
3. Wait for Gradle sync to finish (the first sync downloads Gradle and the Android plugin).
4. Plug in your phone with USB debugging on, then press **Run ▶**.
   For an APK file instead, choose **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
   The file appears at `app/build/outputs/apk/debug/app-debug.apk`.

If Android Studio offers to upgrade the Android Gradle Plugin, accept it.

## Option B: let GitHub build the APK (no Android Studio needed)

1. Create a new GitHub repository and upload everything in this folder, including `.github`.
2. Open the repository's **Actions** tab. The **Build WALEED STUDIO APK** workflow runs on every push; you can also start it with **Run workflow**.
3. When it finishes, download **WALEED-STUDIO-APK** from the run's *Artifacts* section and unzip it.

## Installing the APK on your phone

1. Copy the `.apk` to the phone.
2. Tap it and allow **Install unknown apps** for your file manager when Android asks.
3. Open **WALEED STUDIO**.

## Publishing on Google Play

Both builds are signed with the fixed debug keystore in `app/debug.keystore` (standard password `android`), so every new APK installs over the previous one and keeps your projects. Google Play rejects debug keys, so for Play:
1. Choose **Build → Generate Signed App Bundle / APK**.
2. Create your own upload key and build an `.aab`.
3. Change `applicationId` in `app/build.gradle` if you want a different package name.

## Updating the editor

After you change the web app, rebuild it and copy the new `dist/index.html` over `app/src/main/assets/index.html`.

## Notes

- Export uses the phone's hardware video encoder through Android System WebView (Chrome-based). Keep **Android System WebView** / **Chrome** updated from the Play Store.
- Online features need internet: Google Fonts, OpenAI keys you add in AI settings, and the on-device AI cutout model download. Editing and exporting work offline.
- The Claude-powered tools (script writing, caption translation) only work inside claude.ai. In the app, add an OpenAI key under AI settings to use them.
