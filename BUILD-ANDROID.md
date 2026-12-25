# Build the Android app (with notifications)

Easiest way for beginners: see build-workflow.yml (GitHub builds the APK for you, nothing to install).

You need a computer with Node.js (18 or newer) and Android Studio.
Before you start, change `appId` in `capacitor.config.json` to your own, for example `com.yourname.learnprayer`.
It cannot be changed after the app is on Google Play.

1. Put the web files in a `www` folder:
   mkdir www
   copy index.html, privacy.html, manifest.json, sw.js and the icons folder into www
2. Install:  npm install
3. Add Android:  npx cap add android
4. Copy the files in:  npx cap sync android
5. Open in Android Studio:  npx cap open android
6. In Android Studio: Build > Generate Signed Bundle / APK > Android App Bundle (AAB).
   Create a keystore when asked and keep it safe. You need it for every update.
7. Upload the .aab in Google Play Console.

Notifications
- The reminder settings in the app schedule notifications with the Local Notifications plugin.
- Check android/app/src/main/AndroidManifest.xml has
  <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
  If it is missing, add it. Android 13 and newer asks the user for permission.
- On some phones, reminders can arrive a few minutes late if the phone is saving battery.
- Test on a real phone: set a reminder 2 minutes ahead, close the app, wait.
