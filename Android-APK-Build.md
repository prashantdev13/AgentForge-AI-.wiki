# Android APK Build

AgentForge uses Capacitor for Android packaging.

## Configuration
- App ID: `com.agentforge.localai`
- App Name: `AgentForge AI`
- Web directory: `dist`

## Build
```bash
npm install
npm run build
npx cap sync android
cd android
chmod +x gradlew
./gradlew assembleDebug --no-daemon
```

## Expected APK
`android/app/build/outputs/apk/debug/app-debug.apk`

A successful APK build does not guarantee that the local AI server is reachable.
