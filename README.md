# Cap Tunes

Cap Tunes is a Spotify-style music player for Android that plays your own music. It plays the songs stored on your phone, or your library on a self-hosted [Navidrome](https://www.navidrome.org/) or other Subsonic-compatible server.

Version 1.16. Built with Kotlin, Jetpack Compose and Media3.

## How it works

Cap Tunes reads music from one of two sources. You choose the source at sign-in.

```
Phone mode:    songs stored on the phone ──────────────────────────> Cap Tunes

Server mode:   music folder ──> Navidrome (or another Subsonic server) ──> Cap Tunes
                                library, cover art, lyrics, play counts    streams or downloads
```

Both modes use the same player. Your listening history stays on the phone in both modes.

## Requirements

- An Android phone with Android 8.0 (API 26) or newer.
- For server mode: a Navidrome or other Subsonic-compatible server that your phone can reach. For access away from home, [Tailscale](https://tailscale.com) works well.
- To build the app: Android Studio (current stable) with JDK 21.

## Quick start

New to this? [Get started with Cap Tunes](docs/getting-started.md) walks through the whole setup, from Tailscale to your first song.

## Install

There is no public download yet. Build the app from source.

1. Open this folder in Android Studio with **File > Open**. Let Gradle sync.
2. Build the debug APK with the Gradle task `app > Tasks > other > assembleDebug`, or connect a phone and select **Run**.
3. The APK is in `app/build/outputs/apk/debug/`. Copy it to your phone and install it.

## Sign in

Choose a source on the sign-in screen.

- **Use music on this phone.** Plays the songs already on your device. No account is needed.
- **Server.** Enter your server address, username and password. To try the app without your own server, use Navidrome's public demo: address `https://demo.navidrome.org`, username `demo`, password `demo`.

### Which server addresses are accepted

Cap Tunes accepts `https` addresses everywhere. It accepts plain `http` only for addresses that are not on the open internet, so that your sign-in token is never sent unencrypted across it.

| Address type | Examples | Plain `http` accepted |
| --- | --- | --- |
| Any `https` address | `https://music.example.com` | Not needed |
| This phone | `http://localhost:4533` | Yes |
| Tailscale | `http://my-pc:4533`, `http://100.x.x.x:4533`, `http://my-pc.tailnet-name.ts.net:4533` | Yes |
| Home network | `http://192.168.x.x`, `http://10.x.x.x`, `http://172.16.x.x` to `http://172.31.x.x` | Yes |
| Anything else | `http://music.example.com` | No |

Cap Tunes does not save your password. After you sign in, it keeps the sign-in token that the Subsonic API issues, encrypted with a key in the Android Keystore. The token works like a password for your server. Signing out removes it, along with downloads and cached cover art.

## Features

- **Home:** quick picks, recently played, new additions, Rediscover, and playlists by decade.
- **Smart mixes:** mixes that learn from what you finish, skip and dislike. Daily Mixes keep adding songs as you near the end. An optional popularity signal from Deezer's public charts helps balance a library that leans toward one era.
- **Playlists:** create, rename and delete playlists, and add or remove songs.
- **Synced lyrics:** shown line by line on the album art or full screen. Lyrics come from your server or, if you turn on online lookups, from [LRCLIB](https://lrclib.net).
- **Wrapped:** a yearly recap built from your on-device play history.
- **Player:** background playback with lock-screen and notification controls, a queue with drag-to-reorder, resume after a restart, and offline downloads in server mode.

## Streaming quality

You set the quality separately for mobile data and for Wi-Fi.

| Setting | Behavior |
| --- | --- |
| Original | Streams the file as stored. |
| 320, 192 or 128 kbps | The server converts the song to an MP3 at that bitrate, so large lossless files do not buffer. |

The default is 192 kbps on mobile data, and Original on Wi-Fi. Cap Tunes treats any metered connection, such as a phone hotspot, as mobile data. Downloads keep the original file, except for formats that Android cannot play, which are saved as MP3.

In server mode, files that Android cannot decode (for example WMA and APE) are converted to MP3 by the server as they play.

## Privacy and security

Cap Tunes has no accounts, analytics or ads. The detailed play history behind mixes and Wrapped stays on your device, and you can erase it from **Account**. In server mode, the app also reports each song you play to your own server, so that its play counts stay current.

Two online lookups are **off until you turn them on**: synced lyrics from [LRCLIB](https://lrclib.net) and world popularity from [Deezer](https://developers.deezer.com/api)'s public search. When they are on, the app sends those services the title, artist, album and length of songs you play. The app asks once after you sign in, and the switch is in **Account**.

The full policy is in [PRIVACY.md](PRIVACY.md).

## Troubleshooting

| What you see | Likely cause | What to do |
| --- | --- | --- |
| "Fill in the server, username and password." | A sign-in field is empty. | Fill in all three fields. |
| "Use https, or your Tailscale / home-network address. Plain http over the internet would expose your login." | The address uses plain `http` and is not a private address. | Use an `https` address, or your Tailscale or home-network address. See the table above. |
| "Couldn't reach your server" | The phone cannot connect to the server. | Check that the server is running and that Tailscale is on, if you use it. Check the address and port. |
| A song does not play in server mode | Android cannot decode the file format. | No action needed for most formats. The server converts WMA, APE and similar files to MP3 as they play. |

## Build and test

Unit tests are in `tests/`. Run them with the Gradle task `app > Tasks > verification > testDebugUnitTest`, or from a terminal:

```
./gradlew testDebugUnitTest
```

GitHub Actions runs the tests and builds the debug app on every push to `main` and on every pull request.

## Project layout

```
code/data/       music sources (server and on-device), play log, taste engine, mixes, lyrics, popularity
code/playback/   background player service, queue, downloads, play logging
code/ui/         Compose screens: home, search, library, album, playlist and artist, player, Wrapped
code/util/       shared helpers (error logging)
tests/           unit tests
app/             Android manifest, resources, Gradle build
```

## Credits

The Bungee font, by David Jonathan Ross, is used under the SIL Open Font License. See `BUNGEE-OFL.txt`.
