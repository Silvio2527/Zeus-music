# Zeus Music 1.0.0

Zeus Music is a rebrand (fork) of **Melo 1.3.1** by aarush-io
(https://github.com/aarush-io/melo), distributed under the **GNU General Public
License v3.0** — see `LICENSE`. The original Melo credits are kept in `README.md`.

## What changed vs Melo 1.3.1
- App name: Melo → **Zeus Music**; package: `in.melo` → `com.zeus.music`
  (Kotlin package `in.melo` kept internally so imports and R references do not break).
- Version: 1.0.0 (versionCode 1).
- Identity: ZeusFlix colours — background #050A14, primary blue #087BFF,
  secondary #123D7A — and the ZeusFlix play-mark launcher icon. No red.
- No upstream updates or statistics: update repository and stats endpoint are
  empty by default, so the app never offers Melo releases or reports to Melo's server.
- The link to Melo's Discord community was removed (Settings and the update prompt).
- UI language stays English, as in Melo. Spotify/YouTube Music playback logic
  is unchanged: Spotify is metadata only; tracks play through their YouTube
  Music match or local files. No native Spotify engine, no Premium unlock.

## Source
This repository is the full source of Zeus Music 1.0.0, as required by the GPL-3.0.

## Official logo (2026-11-30)
- Main version (circular): `~/workspace/zeus-music/zeus-music-logo-circular.png`
  (953x953, Zeus with headphones, ZEUS MUSIC, equalizer bars, blue circle on black).
- App-icon version (square, rounded): `~/workspace/zeus-music/zeus-music-logo-quadrado.png`
  (675x675). This is the launcher icon: all 25 mipmap foregrounds (5 densities x 5
  variants) and the 5 app-icon previews use it, resized per density.
  It replaces the ZeusFlix play-mark icon used in the first rebrand pass.
- Original upload (both versions side by side): `~/workspace/user/files/1000009096_0_jne7.png`.
- The circular logo is the main brand asset; it is not yet wired into the in-app
  splash (the splash still draws the M vector with the Zeus blue gradient).
