DRDATTA ANDROID PROJECT — FIRST APK BUILD

This is an Android Studio project with the DrDatta appointment prototype embedded in an Android WebView.
It is NOT an APK yet. The GitHub Actions workflow builds a test/debug APK remotely.

HOW TO BUILD WITHOUT WRITING CODE (using GitHub in a browser)
1. Sign in to GitHub or create a free account.
2. Create a new repository named DrDatta. Keep it Private if you prefer.
3. Upload the CONTENTS of this ZIP (including the .github folder) to the repository.
4. Open the repository's Actions tab.
5. If prompted, enable GitHub Actions. Open "Build DrDatta APK" and press "Run workflow".
6. Wait for the workflow to finish successfully.
7. Open the completed run. Under Artifacts, download "DrDatta-debug-apk".
8. Extract the downloaded artifact ZIP. It contains app-debug.apk.
9. Transfer/open app-debug.apk on your Android phone and install it. Android may ask you to allow installation from that source.

IMPORTANT
- This is a prototype. It stores appointments in the app's WebView browser storage and is not suitable for real patient records.
- No app PIN, encryption, secure medical document storage, or prescription module is implemented.
- The APK built by this workflow is a debug/test APK, not a production signed release.
- The WhatsApp and call links open the phone's installed apps. WhatsApp link targets clinic number 7382498786.
- Keep the .github/workflows/build-apk.yml file in the repository; it is what triggers the remote build.
