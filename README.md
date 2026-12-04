# StreamPipe — Background YouTube Audio & Video Player for Android

StreamPipe is a lightweight, open-source Android client built with **Kotlin**, **Jetpack Compose**, **AndroidX Media3 (ExoPlayer + MediaSessionService)**, and **NewPipeExtractor**.

## Key Features
- **True Background Playback**: Uses a foreground `MediaSessionService` with lock-screen and notification media controls so audio keeps playing when you switch apps or lock your phone.
- **Audio-Only & Video Mode Toggle**: Streams high-bitrate M4A/WebM audio directly to save battery and mobile data, with a one-tap switch to video playback.
- **Share-to-Background Support**: Tap **Share -> StreamPipe** inside the official YouTube app or any mobile browser to immediately start background playback.
- **Background Queue**: Add multiple tracks to a continuous background queue.
- **Automated GitHub APK Builds**: Includes `.github/workflows/build-apk.yml` so GitHub builds your installable APK automatically on every push.

## How to Build Your APK via GitHub (No Android Studio Required)
1. Create a new repository on your GitHub account (e.g., `StreamPipe`).
2. Extract `StreamPipe-Android-GitHub.zip` and upload all files (including the hidden `.github` folder) to the repository root.
3. Open the **Actions** tab in your GitHub repository.
4. Click **Build StreamPipe Android APK** -> **Run workflow** (or push any commit).
5. Once finished, download **StreamPipe-Debug-APK** from the **Artifacts** section and install `app-debug.apk` on your Android phone.
