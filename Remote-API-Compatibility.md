# Remote API compatibility

The plugin connects to the HTTP Remote server provided by
[dahjin/kenku-fm](https://github.com/dahjin/kenku-fm). The default base URL is
`http://127.0.0.1:3333`.

| Capability | Version 1 server | Version 2 server |
| --- | --- | --- |
| Play playlist or track | Supported | Supported |
| Playlist playback controls | Supported | Supported, including stop |
| Play soundboard or sound | Supported | Supported |
| Library-backed selectors | Limited | Supported |
| Activate scene tabs | Unavailable | Supported |
| Toggle playlist tags | Unavailable | Supported |
| Start or stop sound groups | Unavailable | Supported |
| Live button updates | Polling | Server-sent events |

Play Playlist, Control Playlist, and Play Soundboard automatically fall back to
the original `/v1` polling API. Scenes, tags, sound groups, playlist stop, and
version 2 selectors require Kenku FM 1.9 or newer.

The full server contract is documented in the
[Kenku FM Remote API wiki](https://github.com/dahjin/kenku-fm/wiki/Remote-API).
