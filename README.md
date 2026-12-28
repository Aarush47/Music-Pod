<div align="center">

# Music Pod

**A local music player for Android with a classic click-wheel-era feel, built to stay smooth with 10,000+ songs.**

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white" alt="Capacitor" />
<img src="https://img.shields.io/badge/Android-34A853?style=flat-square&logo=android&logoColor=white" alt="Android" />

[Download APK](https://github.com/Aarush47/Music-Pod/releases/latest) · [Features](#features) · [Development](#development)

<img src="./screenshots/home.png" width="23%" alt="Home screen" />
<img src="./screenshots/menu.png" width="23%" alt="Menu" />
<img src="./screenshots/now_playing.png" width="23%" alt="Now playing" />
<img src="./screenshots/cover_flow.png" width="23%" alt="Cover Flow" />

</div>

---

## Features

- **Plays your own files.** Scans and plays the audio already on your device.
- **Cover Flow.** Browse albums in a fluid 3D view.
- **Crossfade.** Adjustable blending between tracks, built on the Web Audio API.
- **Full library.** Songs, albums, artists, genres and playlists, with shuffle and repeat.
- **Tag editing.** Change title, artist, album, genre and lyrics.
- **Two themes.** Classic Silver and Space Black.
- **Built for big libraries.** Lists are virtualized, so only visible rows are rendered.

## Install

Download `MusicPod-latest.apk` from the [latest release](https://github.com/Aarush47/Music-Pod/releases/latest) and open it on your Android device. You may need to allow installs from unknown sources.

## Development

You need Node.js, plus Android Studio for device builds.

```bash
git clone https://github.com/Aarush47/Music-Pod.git
cd Music-Pod
npm install
npm run dev        # run in the browser
npm run android    # build, sync and run on Android
```

## Tech stack

| Layer | Technology |
|---|---|
| UI | React, TypeScript, Tailwind CSS, Motion |
| Mobile runtime | Capacitor |
| Audio | Web Audio API, `music-metadata-browser` |
| Performance | TanStack Virtual |

## License

MIT. Third-party credits are in [ATTRIBUTIONS.md](ATTRIBUTIONS.md).

---

<div align="center">

Built by [Aarush Yadav](https://github.com/Aarush47) · [Portfolio](https://aaarushyadav.me)

</div>
