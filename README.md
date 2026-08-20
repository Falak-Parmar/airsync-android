# airsync-android
Android app for AirSync built with Kotlin Jetpack Compose

Min : Android 11

[<img src="https://steverichey.github.io/google-play-badge-svg/img/en_get.svg" width="30%" />](https://play.google.com/store/apps/details?id=com.sameerasw.airsync)


## Features
- QR Code / Google Lens pairing for quick setup
- Real-time notification mirroring and actionable replies
- Media playback and volume control from Mac
- Cross-device clipboard synchronization
- **Cellular Network Monitoring**: View your Android's cellular status (LTE, 5G, No Signal) directly from your Mac's menu bar.
- **Auto-Start Support**: Enhanced background stability with auto-start helpers for various Android OEMs (Xiaomi, OPPO, Vivo, Letv, etc.).

## How to connect?
Use your built-in camera or Google Lens or anything that can scan a QR code. It will prompt you to open the app. Once authorized, the last device will be saved on the mobile for now for easier reconnection.

## [Read Documentation and How-To](https://airsync.notion.site/)


## Thanks!

- To you, seriously…
- To my community mostly known as TIDWIB (Things I Do When I’m Bored ….. see the connection)
- May sound weird but AI, Yeah, without that deep research, assistant in helpless topics, explanations, occasional detonations and all lead to the rapid development of AirSync. Without this, how da hell do I implement a notification listener without weeks of study? Yeah, if you know how to use it efficiently, it is a damn good buddy to do things that you never could imagine.
- All the reddit peeps for showing that this is actually a thing that they wanted.
- All the libraries, apps and tools used for development and their creators. Issue volunteers, reddit community helpers…
- My sleep schedule… the lack of.

## Trust & Transparency notes

- **Source & Attribution**: This repository is a fork of the open-source project [sameerasw/airsync-android](https://github.com/sameerasw/airsync-android) created by Sameer Asaw. All core notification mirroring, clipboard sync protocols, and application architectures are attributed to the original author.
- **Motive**: Forked to implement custom control tweaks—specifically adding a global toggle switch inside the settings dashboard to halt background Bluetooth/WebSocket connection loops, conserving Android battery life when connection to macOS is not required.
- **Modifications**: Added settings screen layouts in Jetpack Compose and modified scanning loops to intercept connection cycles when disabled.
- **Limitations**:
  - The global scanning toggle feature is currently pending as an open pull request ([sameerasw/airsync-android#132](https://github.com/sameerasw/airsync-android/pull/132)) linked to feature request ([sameerasw/airsync-android#131](https://github.com/sameerasw/airsync-android/issues/131)) and is yet to be merged upstream.
  - When the background scanner is disabled, the app will not auto-reconnect, requiring manual settings toggling to resume synchronization.
  - Background processes are subject to aggressive system-level OEM battery management policies.
- **Tooling & AI Usage**: The added features and Kotlin configurations were developed completely using the Antigravity CLI assistant, as I do not have prior experience with Kotlin or Android-level service development. All Compose UI additions and scanning logic interrupts were generated and verified through iterative AI pair-programming.

