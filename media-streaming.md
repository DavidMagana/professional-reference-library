# Streaming video, media and creative workflows

## Protocols and delivery
- [Apple HTTP Live Streaming](https://developer.apple.com/documentation/http-live-streaming?language=objc) — Authoritative HLS delivery documentation.
- [DASH Industry Forum](https://dashif.org/) — DASH implementation and interoperability resources.
- [DASH-IF Ingest](https://dashif.org/Ingest/) — Media contribution and ingest specifications.
- [hls.js](https://github.com/video-dev/hls.js) — HLS playback in compatible browser environments.
- [Shaka Player](https://github.com/shaka-project/shaka-player) — Browser adaptive media player.
- [FFmpeg](https://github.com/FFmpeg/FFmpeg) — Media probing, processing, encoding, packaging and conversion.
- [dav1d](https://code.videolan.org/videolan/dav1d) — AV1 software decoder.

## Production and advertising
- [OBS Studio](https://github.com/obsproject/obs-studio) — Capture and live production; evaluate a local test workflow.
- [YouTube Live Streaming API](https://developers.google.com/youtube/v3/live/docs) — Broadcast lifecycle and streaming integration reference.
- [IAB VAST](https://iabtechlab.com/standards/vast/) — Video advertising specification.
- [IAB OpenRTB](https://iabtechlab.com/standards/openrtb/) — Programmatic advertising protocol reference.
- [NVIDIA Cosmos](https://github.com/NVIDIA/cosmos) — Public world-model platform and media-generation experiments.
- [Remotion](https://github.com/remotion-dev/remotion) — Code-driven video compositions; check license and rendering costs.

## Reproducible project ideas (proposed, not completed)
- Adaptive playback lab: package rights-cleared sample clips, present multiple renditions, measure startup, rebuffering and quality switching.
- Creative variation lab: generate versioned, rights-cleared motion compositions; measure rendering time, cost per approved asset and visual consistency.
- Playback accessibility: verify captions, keyboard operation, reduced motion and mobile performance.

Use synthetic or explicitly licensed assets. Document tool versions, input rights and actual measurements.


## Programmatic launch-video production

Source: @Nexa_Tech_Ai screenshot (December 23, 2026); seven of eighteen references visible and verified on GitHub. Two new repositories are included here; Remotion, Motion Canvas, GSAP, Anime.js, and Motion are already cataloged in this library.

- [HyperFrames](https://github.com/heygen-com/hyperframes) — HeyGen's HTML-to-video authoring and rendering framework. Evaluate as an alternative to Remotion for templated launch videos, not a second required render engine.
- [ManimGL](https://github.com/3b1b/manim) — Programmatic mathematical and explanatory animations; useful for finance, data and technical explainers.

Suggested comparative lab: create the same 15-second launch-video template with Remotion and HyperFrames, then measure render time, reproducibility, visual quality, revision effort, dependencies and applicable license terms. Choose one renderer. For educational motion, compare Motion Canvas and Manim separately. GSAP, Anime.js and Motion are optional browser animation tools; do not adopt all three. See [web design and creative engineering](web-design.md) for the existing references. Nothing installed or runtime-validated.
