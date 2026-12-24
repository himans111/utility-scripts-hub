# utility-scripts-hub
A collection of handy utility scripts and everyday automation tools.

## Astra AI Android app

This repository also contains **Astra AI**, a personal Gemini-powered assistant available as a hosted web app and an Android APK. The project files are in `site/` and `android/`.

- Website: https://himans111.github.io/utility-scripts-hub/
- Android APK: produced by GitHub Actions and published in GitHub Releases.
- In-app **Check updates**: checks both website assets and the latest Android APK release. Android always asks the user to confirm APK installation.
- Gemini key: enter it inside the app Settings; it is not stored in this repository. Do not commit API keys.
- Current model catalogue: Gemini 4 Hydrogen/Helium, Gemini 4 Neon/Carbon (billing may be required), Gemini 3.8 Flash and Gemini 3.5 Flash-Lite.
- Built-in Google tools: Search grounding, URL context, Python code execution and Maps grounding; Quick/Normal/Research + managed Deep Research Preview modes; configurable thinking levels and optional thought summaries. Deep Research uses a background Interaction and polls until completion.
- Multimodal uploads: images, camera/gallery photos, PDF, supported Office/OpenDocument files, audio, video and YouTube links (inline uploads are kept below the Developer API request-size limit).
- Image generation: Nano Banana 3 (paid tier; 1K/2K/4K/8K, 6 aspect ratios, with Nano Banana 2.1 fallback).
- Read-aloud: browser/device speech plus Gemini 3.8 Flash or Flash-Lite TTS with all 30 prebuilt studio voices.

See [ANDROID-BUILD.md](ANDROID-BUILD.md) for build, update, signing and API-key notes.
