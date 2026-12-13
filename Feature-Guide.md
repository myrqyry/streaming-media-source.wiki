# Feature guide

### Build a mixed queue
Use **Queue** to append individual links or public collections without interrupting playback. Media sources accept YouTube, Twitch, Kick and initial TikTok video support; audio sources accept YouTube audio, SoundCloud and Bandcamp. YouTube playlists work in either source; SoundCloud sets and Bandcamp albums belong in audio queues. The limit is 100 upcoming entries per source. Drag rows to reorder them.

### Resume and repeat
Enable **Auto advance** to move on at natural endings. Repeat One repeats the completed item; Repeat Queue rotates completed items. Saved VOD position and play/pause state resume when OBS reopens if Resume playback is enabled; stopped sources stay stopped. Live channels reconnect and require manual advancement. Failed resolution shows Retry, not silent deletion.

### Use remote controls
Trusted OBS WebSocket clients can submit queue requests through the existing authenticated OBS server. Playback/queue moderation requires the separate opt-in permission. Do not publish signed media URLs or credentials.

## Detailed references

- [README](https://github.com/myrqyry/streaming-media-source/blob/1c9fb672daf9ff7fecdfce227327ff5f8b221759/README.md)
- [build install](https://github.com/myrqyry/streaming-media-source/blob/1c9fb672daf9ff7fecdfce227327ff5f8b221759/docs/build-install.md)
- [runtime setup](https://github.com/myrqyry/streaming-media-source/blob/1c9fb672daf9ff7fecdfce227327ff5f8b221759/docs/runtime-setup.md)
- [providers](https://github.com/myrqyry/streaming-media-source/blob/1c9fb672daf9ff7fecdfce227327ff5f8b221759/docs/providers.md)
- [playback](https://github.com/myrqyry/streaming-media-source/blob/1c9fb672daf9ff7fecdfce227327ff5f8b221759/docs/playback.md)
- [websocket](https://github.com/myrqyry/streaming-media-source/blob/1c9fb672daf9ff7fecdfce227327ff5f8b221759/docs/websocket.md)

---

Documented against [public source 1c9fb67](https://github.com/myrqyry/streaming-media-source/tree/1c9fb672daf9ff7fecdfce227327ff5f8b221759) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/streaming-media-source/blob/master/README.md).
