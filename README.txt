BANTAY KABAYAN - ANDROID (APK)

DONASYON: buksan ang www/index.html, hanapin ang "const DONATE=" at ilagay ang account number sa account:"...".

PARAAN A - Walang kailangang i-install sa PC (GitHub Actions) [PINAKAMADALI]
 1. Gumawa ng bagong repo sa github.com (private ok) at i-upload ang LAHAT ng laman ng folder na ito
    (kasama ang folder na ".github", pati "www", "assets", package.json, capacitor.config.json).
 2. Pumunta sa tab na "Actions" > "Build Android APK" > "Run workflow" (o hintayin ang auto-run pagka-upload).
 3. Pagkatapos (mga 5-8 minuto) buksan ang run > "Artifacts" > i-download ang "Bantay-Kabayan-APK" (zip) > nasa loob ang app-debug.apk.
 4. Ilipat sa Android phone, i-tap, payagan ang "Install unknown apps", at i-install.

PARAAN B - Sa sariling PC (kailangan: Node 18+, JDK 17, Android Studio/SDK)
   npm install
   npx cap add android
   npx capacitor-assets generate --android --iconBackgroundColor "#0038A8" --iconBackgroundColorDark "#0038A8"
   npx cap sync android
   cd android && ./gradlew assembleDebug        (APK: android/app/build/outputs/apk/debug/app-debug.apk)
   O buksan sa Android Studio: npx cap open android

PARA SA PLAY STORE: kailangan ng signed release (AAB), keystore, at Google Play developer account ($25 one-time).
Sabihin mo sa akin at ihahanda ko ang release workflow.

DATA: naka-save sa phone mismo. Ang shared community reports ay lokal lang sa APK
hanggang magdagdag ng backend (hal. Firebase/Supabase).
