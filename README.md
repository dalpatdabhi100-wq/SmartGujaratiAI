# Smart Gujarati AI — Android starter project

This is the first Android Studio project for Smart Gujarati AI. It contains a native Android WebView shell, a Gujarati chat UI, and a secure backend starter.

## Important status
- Android source project: included.
- Installable APK: not built in this environment because Android SDK / Gradle build tooling is not installed.
- Live AI: requires deploying the backend and configuring its URL in `app/src/main/assets/index.html`.
- Never put an OpenAI API key in the Android app. Keep it on the backend as `OPENAI_API_KEY`.

## Build APK
1. Open this folder in Android Studio.
2. Install Android SDK Platform 35 and a compatible JDK (17).
3. Let Android Studio sync Gradle.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.

## Configure AI backend
1. In `backend/`, run `npm init -y`.
2. Run `npm install express openai cors`.
3. Set `OPENAI_API_KEY` in the server environment and run `node server.js`.
4. Deploy the backend over HTTPS.
5. Replace `https://YOUR-BACKEND-DOMAIN.example/chat` in `index.html` with your real HTTPS `/chat` endpoint.
6. Rebuild the APK.

Do not share your API key in chat or embed it in the APK.
