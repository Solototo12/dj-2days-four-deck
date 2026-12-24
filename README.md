# dj-2days-four-deck 
DJ 2DAYS FOUR DECK — PHONE-ONLY APK BUILD

This project is prepared for a free cloud build using GitHub Actions. No computer or Android SDK is required, but you will need a GitHub account and a browser on your phone.

IMPORTANT: This creates a debug/test APK, not a Play Store-ready signed release.

PHONE STEPS
1. Download and extract this ZIP using your phone's Files app.
2. In Chrome, open https://github.com and create/sign in to your account.
3. Tap +, choose New repository. Name it dj-2days-four-deck. Set it Public, then create it.
4. In the new repository, choose Add file > Upload files. Upload the CONTENTS of the extracted folder (not the outer folder): package.json, capacitor.config.json, the www folder, and the .github folder. Commit the upload to main.
5. Open the Actions tab in the repository. If GitHub asks to enable Actions, enable it.
6. Choose "Build DJ 2DAYS Android APK" and tap Run workflow, then Run workflow again.
7. Wait for the run to finish with a green check. Open the completed run and find Artifacts. Download DJ-2DAYS-Android-APK.
8. Extract the downloaded artifact ZIP. Inside is app-debug.apk. Tap it and allow your phone to install apps from that source if Android asks.

If GitHub mobile layout hides buttons, use Chrome menu ⋮ > Desktop site.

The web app currently includes four playback decks, local audio selection, per-deck pitch and EQ, channel levels, master volume/mute, crossfader control, library search, and basic mix recording where browser support permits.

LIMITATIONS
This is an early prototype, not feature-equivalent to VirtualDJ. BPM analysis, beat-accurate sync, hot cues, true beat loops, advanced effects, proper jog-wheel scratching, headphone cue routing, external controller support and reliable multi-output audio are not implemented yet. The debug APK should be tested on the target Android device.
