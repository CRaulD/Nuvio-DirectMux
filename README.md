# Nuvio-DirectMux

Custom forks of **NuvioTV** (Android TV) and **NuvioMobile** (Android) with native **Direct (Client) external audio track** support (`behaviorHints.audioUrl`), built to pair with **AIOMux** in Direct (Client) mode.

## What is this for?

Normally, Stremio-compatible players can only play audio tracks embedded inside the video file. If a high-quality 4K/HDR release does not include your preferred dubbed audio language, you either settle for a lower-quality release or rely on heavy server-side HLS remuxing.

**Nuvio-DirectMux** lets the player stream the video directly from one URL and merge an external audio track from a second URL right on your device — **zero server-side transcoding, zero HLS proxy bandwidth**.

It works with **[AIOMux](https://github.com/CRaulD/AIOStreams-AIOMux)** in **Direct (Client)** mode or any addon that returns `behaviorHints.audioUrl` (see [NuvioTV#5000](https://github.com/NuvioMedia/NuvioTV/issues/5000)).

## Downloads

Grab the latest APKs from **[Releases](https://github.com/CRaulD/Nuvio-DirectMux/releases)**:

- **Android TV (NuvioTV):** [`tv-1.2.0-beta.10-direct-audio`](https://github.com/CRaulD/Nuvio-DirectMux/releases/tag/tv-1.2.0-beta.10-direct-audio)
  - `arm64-v8a` for most modern Android TV boxes / Google TV
  - `armeabi-v7a` for older 32-bit sticks (e.g., Fire TV Stick)
  - `universal` if unsure
- **Android Phone / Tablet (NuvioMobile):** [`mobile-1.1.0-beta.11-direct-audio`](https://github.com/CRaulD/Nuvio-DirectMux/releases/tag/mobile-1.1.0-beta.11-direct-audio)
  - `arm64-v8a` for most modern Android phones

## How it works

When an addon returns a stream with `behaviorHints`:

- `audioUrl` — external audio stream URL
- `audioHeaders` *(optional)* — custom HTTP headers for the audio request
- `audioDelayMs` *(optional)* — sync offset in milliseconds
- `audioDelayLanguage` *(optional)* — preferred language tag for automatic track selection

Both built-in players handle it natively:

- **ExoPlayer:** filters the external source to audio tracks only and merges it with the video source (`MergingMediaSource`), with automatic fallback to embedded audio if the external track fails to load.
- **MPV:** attaches the external audio via `audio-add` on file load with temporary headers and selects the matching preferred language track.

## Repository Branches

This repository hosts both forks on separate branches:

| Branch | Target | Upstream |
| :--- | :--- | :--- |
| [`tv/direct-client-audio`](https://github.com/CRaulD/Nuvio-DirectMux/tree/tv/direct-client-audio) | Android TV | [NuvioMedia/NuvioTV](https://github.com/NuvioMedia/NuvioTV) |
| [`mobile/direct-client-audio`](https://github.com/CRaulD/Nuvio-DirectMux/tree/mobile/direct-client-audio) | Android Mobile | [NuvioMedia/NuvioMobile](https://github.com/NuvioMedia/NuvioMobile) |

## Credits

All credit for the original apps goes to [NuvioMedia](https://github.com/NuvioMedia). This repository only adds client-side external audio track playback on top of upstream.
