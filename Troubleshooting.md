# Troubleshooting

- Missing source: check the OBS SDK version, architecture and package install layout, then restart OBS.
- Resolution fails: check runtime availability and extractor version; retry or roll back to a known working extractor.
- Stall: inspect the dock health information and try lower resolution or software decoding.
- TikTok: use a full public post URL; the bounded complete-clip path requires accessible media and sufficient space.
- Scope: public media you have rights to play. No Spotify, account login, cookie import or DRM bypass. Native playback has been exercised on Linux OBS 32.2; builds for other SDK/platform combinations do not establish runtime playback.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/streaming-media-source/issues)

---

Documented against [public source 1c9fb67](https://github.com/myrqyry/streaming-media-source/tree/1c9fb672daf9ff7fecdfce227327ff5f8b221759) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/streaming-media-source/blob/master/README.md).
