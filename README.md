# TaoAvatar Flutter — releases

Installable builds of **taoavatar_flutter**, a Flutter port of Alibaba's
[MNN-TaoAvatar](https://github.com/alibaba/MNN/tree/master/apps/Android/MnnTaoAvatar) app —
an on-device audio-driven talking 3D avatar (ASR → LLM → TTS → Audio-to-BlendShape →
Neural Rendering), with a hybrid LLM backend: run fully offline (on-device Qwen2.5), or
use Gemini for the reply text only, or route the whole conversation (speech in, speech
out) through Gemini Live for a much smaller download.

Source code (private): the app is under active development; this repo exists solely
to host installable APKs for testers.

## Install

Download the latest `app-release.apk` from the
[Releases](../../releases) page and sideload it (unknown-sources install required —
this is not a Play Store build, and it's signed with a debug key).

## Requirements

- Android 8.0+ (minSdk 26), **arm64-v8a only**
- Snapdragon 8 Gen 3-class hardware / 8GB+ RAM recommended for the fully-offline mode
  (per upstream MNN-TaoAvatar's own spec); the Gemini Live mode needs far less local
  compute since ASR/LLM/TTS all run in the cloud — only the avatar renderer and
  audio-to-blendshape step stay on-device.
- Internet connection (for model downloads on first run, and for any non-fully-local
  mode).

## Modes (first-run picker)

| Mode | What's local | What's cloud | Download size |
|---|---|---|---|
| Local | Everything (ASR, LLM, TTS, avatar) | — | ~5GB |
| Gemini | ASR, TTS, avatar | LLM replies (text) | ~2GB |
| Gemini Live | Avatar only | ASR, LLM, TTS (one streaming session) | ~530MB |

Gemini/Gemini Live modes require your own Gemini API key, entered in-app (stored
on-device only, via Android's secure storage — never sent anywhere but Google's API).
