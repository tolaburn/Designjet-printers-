# HP DesignJet Care (Android, Kotlin + Jetpack Compose)

Offline app: error-code lookup, maintenance, new-printer setup, and one-tap contact with ORACLE.

## Build and run
1. Install Android Studio (Koala or newer). Open this folder (File > Open).
2. Wait for the Gradle sync to finish (needs internet the first time).
3. Phone: enable Developer options > USB debugging, plug it in, press Run.
4. APK to share: Build > Build Bundle(s) / APK(s) > Build APK(s).

## Data (app/src/main/assets)
- errors.json       787 error codes extracted from the HP service manuals
- maintenance.json  kit limits, kit parts, cleaning tasks per printer group
- setup.json        first-time setup steps

## Contact details
Edit `Oracle` in app/src/main/java/com/tolaburn/designjetcare/UI.kt

## Get the APK without Android Studio (GitHub)
1. Create a free account at github.com and make a new private repository.
2. Upload everything in this folder (on the repo page: Add file > Upload files; include the hidden `.github` folder).
3. Open the Actions tab > "Build APK" > Run workflow (it also runs automatically on upload).
4. When it turns green (about 5 minutes), open the run and download "HPDesignJetCare-APK" at the bottom.
5. Unzip it, send app-debug.apk to your phone and install it (allow "install unknown apps").
If the run turns red, open it and copy the error text.
