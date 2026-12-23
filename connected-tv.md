# Connected TV / OTT app engineering

A hands-on learning path across Roku, Apple TV, Fire TV, Android/Google TV, Samsung Tizen and LG webOS. Use original, public-domain or explicitly licensed test media. The examples below are references, not deployed applications.

## Platform starting points

| Platform | Development stack | First project |
| --- | --- | --- |
| Roku | BrightScript / SceneGraph | Poster grid, details screen, HLS playback and remote focus |
| Apple TV | Swift / SwiftUI / AVKit | Native content rails and playback |
| Fire TV (Fire OS models) | Kotlin/Java; platform-compatible Android media tooling | Remote navigation and on-demand playback |
| Fire TV (Vega OS models) | React Native / TypeScript; Vega SDK | Video catalog with native focus and playback |
| Android / Google TV | Kotlin / Compose for TV / Media3 | JetStream-style browse and player screens |
| Samsung TV | Tizen web app; HTML/CSS/JavaScript, AVPlay | Remote-controlled player and content browser |
| LG TV | webOS TV web app / HTML/CSS/JavaScript | Catalog with playback and device testing |

### Roku
- [Roku developer sample index](https://developer.roku.com/dev/docs/samples) — Current platform examples and source links.
- [Roku developer courses](https://developer.roku.com/dev/docs/courses) — SceneGraph learner course and app-building exercises.
- [Roku developers on GitLab](https://gitlab.com/rokudev) — Current official source repositories; Roku moved its developer repositories from GitHub. [Migration announcement](https://forum.developer.roku.com/t/roku-developer-repositories-have-moved-to-gitlab/11655).
- [SceneGraph master sample on GitHub](https://github.com/rokudev/scenegraph-master-sample) — Historical archived example; use the current source index for maintained code.
- [BrighterScript](https://github.com/rokucommunity/brighterscript) — Community compiler and developer tooling.
- [BrighterScript template](https://github.com/rokucommunity/brighterscript-template) — Starter application.
- [VS Code BrightScript extension](https://github.com/rokucommunity/vscode-brightscript-language) — Community editor integration.

### Apple TV / tvOS
- [Apple tvOS developer portal](https://developer.apple.com/tvos/) — Official platform and development frameworks.
- [AVKit playback interfaces](https://developer.apple.com/documentation/avkit/avkit-playback-interfaces) — Native player UI and remote controls.
- [AVPlayer](https://developer.apple.com/documentation/avfoundation/avplayer) — Playback engine and state.
- [Apple multiview playback sample](https://developer.apple.com/documentation/avfoundation/creating-a-seamless-multiview-playback-experience) — Advanced official example requiring supported OS/device versions.
- [Pillarbox Apple](https://github.com/SRGSSR/pillarbox-apple) — Public broadcaster's media-player framework for Apple platforms.
- [PlayerControls](https://github.com/halilozel1903/PlayerControls) — Community SwiftUI playback-controls example; review compatibility and license.

### Amazon Fire TV
Confirm which OS the target device actually uses before choosing tooling.
- [Fire TV sample app for integration SDK](https://github.com/amzn/ftv-integration-sdk-sample-app) — Fire OS sample demonstrating platform integration.
- [Live TV sample](https://github.com/amzn/ftv-livetv-sample-tv-app) — Fire OS linear content integration reference.
- [Vega video sample](https://github.com/AmazonAppDev/vega-video-sample) — Official React Native/TypeScript video-app example.
- [Vega getting started](https://developer.amazon.com/apps-and-games/blogs/2026/07/guide-to-building-for-fire-tv-on-vega-os) — Platform-specific development workflow.
- [Vega device and emulator testing](https://developer.amazon.com/docs/vega/latest/run-apps) — Official testing guide.
- [Fire OS to Vega porting guide](https://developer.amazon.com/apps-and-games/blogs/2026/10/port-your-tv-app-to-react-native-with-adbt) — Migration considerations; verify SDK and device support.

### Android TV / Google TV
- [Android TV samples](https://github.com/android/tv-samples) — Official Kotlin examples including JetStreamCompose.
- [JetStream Compose sample](https://github.com/android/tv-samples/tree/main/JetStreamCompose) — Streaming-style UI, catalog and navigation reference.
- [AndroidX Media3 / ExoPlayer](https://github.com/androidx/media) — Current Android media framework, including ExoPlayer.
- [Android TV migration skill](https://github.com/android/skills/tree/main/tv/leanback-to-compose-tv-migration) — Official migration guidance; review before adopting.

### Samsung Tizen
- [Samsung Smart TV media samples](https://developer.samsung.com/smarttv/develop/samples/media-samples.html) — Official latest platform reference and sample downloads.
- [Samsung Tizen TV apps](https://github.com/Samsung/TizenTVApps) — Historical web-platform examples; check current SDK and model compatibility.
- [Samsung AVPlay sample](https://github.com/SamsungDForum/SampleWebApps-PlayerAvplay) — Example of native playback API usage.
- [Tizen Mux example](https://github.com/muxinc/tizen-mux) — Analytics integration and example player; investigate licensing and service requirements.

### LG webOS TV
- [LG webOS TV developer workflow](https://webostv.developer.lge.com/develop/getting-started/developer-workflow) — Device, simulator, tools and app workflow.
- [First webOS TV app](https://webostv.developer.lge.com/develop/getting-started/build-your-first-web-app) — Official starter guide.
- [webOS Open Source Edition samples](https://github.com/webosose/samples) — OSE examples; not interchangeable with consumer LG TV APIs.

## Shared CTV engineering lab

Build the same tiny catalog and rights-cleared playback experience on each platform rather than design six apps simultaneously. Start with one real device where possible; compare with an emulator, not a substitute for the target device.

- Common test feed: content IDs, titles, images, duration, manifest URL, available tracks and accessibility metadata.
- Common feature baseline: browse, detail, play/pause, seek, back navigation, deterministic focus, captions, audio tracks and error states.
- Media: HLS and DASH where supported; platform-specific DRM and codecs; test bitrate changes, live edge and captions.
- Observability: startup time, time to first frame, rebuffering, manifest errors, playback completion, crashes and remote navigation.
- Advanced extensions: EPG/FAST, deep linking, authentication, accessibility, server-side ad insertion, VAST reporting, and multiview.
- Keep a per-device compatibility matrix and published, reproducible test logs; don't publish personal viewer data or licensed feeds.

See [media standards and delivery](media-streaming.md) for underlying streaming and advertising references.
