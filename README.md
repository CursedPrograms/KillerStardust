[![Twitter: @NorowaretaGemu](https://img.shields.io/badge/X-@NorowaretaGemu-blue.svg?style=flat)](https://x.com/NorowaretaGemu)

<br>
<div align="center">
  <a href="https://ko-fi.com/cursedentertainment">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="ko-fi" style="width: 20%;"/>
  </a>
</div>
  <br>

<a href="https://github.com/CursedPrograms/KillerStardust/actions/workflows/proof-html.yml">
    <img class="workflow-badge workflow-success" src="https://github.com/CursedPrograms/KillerStardust/actions/workflows/proof-html.yml/badge.svg" alt="Proof HTML Workflow">
</a>
<br>
<div align="center">
  <img alt="JavaScript" src="https://img.shields.io/badge/javascript%20-%23323330.svg?&style=for-the-badge&logo=javascript&logoColor=white"/>
  <img alt="HTML5" src="https://img.shields.io/badge/html5%20-%23323330.svg?&style=for-the-badge&logo=html5&logoColor=white"/>
  <img alt="CSS3" src="https://img.shields.io/badge/css3%20-%23323330.svg?&style=for-the-badge&logo=css3&logoColor=white"/>
</div>
<div align="center">
  <img alt="Git" src="https://img.shields.io/badge/git%20-%23323330.svg?&style=for-the-badge&logo=git&logoColor=white"/>
  <img alt="PowerShell" src="https://img.shields.io/badge/PowerShell-%23323330.svg?&style=for-the-badge&logo=powershell&logoColor=white"/>
  <img alt="Shell" src="https://img.shields.io/badge/Shell-%23323330.svg?&style=for-the-badge&logo=gnu-bash&logoColor=white"/>
  <img alt="Batch" src="https://img.shields.io/badge/Batch-%23323330.svg?&style=for-the-badge&logo=windows&logoColor=white"/>
  </div>  
  <br>

<p align="center"><img src="images/kdlogo.png" alt="Killer Stardust" width="420"></p>

# Killer Stardust

**Play it:** https://killer-stardust.netlify.app/ · **[Windows exe](https://github.com/CursedPrograms/KillerStardust/releases/latest)** · **An Arcade Phantasm game**

Steer the comet through space, eat the stardust to grow your tail, and dodge the invaders that fall in waves, faster
every time. An invader through your tail **cuts it there**: everything behind the cut is gone, and so are the points it earned. One on your comet's
head, or running into your own tail, and it's over.

![Killer Stardust: the glowing comet, the stardust and a wave of invaders](images/screenshot-play.png)

## Play

| Key | Does |
| --- | --- |
| Arrows or WASD (swipe on a phone) | steer |
| P | pause |
| Space, R or a tap | play again after a game over |

The splash (the Killer Stardust and Cursed logos) waits for a key or a tap, which also starts the music. Your best
score is kept in the browser.

![The splash before the game](images/screenshot-splash.png)

## The coin slot

An Arcade Phantasm cabinet:

- **C** inserts a coin. Coins are free and endless, so honest players pretend they're real money.
- A game costs one coin to start.
- When you run out of lives, **CONTINUE?** counts down from 10. A coin buys a life and you carry on right where
  you were.
- Credits carry over from one Arcade Phantasm cabinet to the next.
- On a phone, tap **COIN**.

## The look

Glowing blocks in the Cursed colours (a pink comet with a white head, blue stardust, acid-green invaders) over a
twinkling starfield. Put a space picture at `images/space-bg.jpg` and it goes behind everything, darkened a little so
the glow reads.

The page is `index.html` with `index.css`; the game is `scripts/gameplay.js`, the theme `scripts/background_music.js`, the sound effects `scripts/sfx.js` (made with Web Audio, no files).

## Versions

| | |
|---|---|
| **Browser** | this folder: [killer-stardust.netlify.app](https://killer-stardust.netlify.app/) |
| **Windows exe** | `cpp/`: download `KillerStardust-win64.zip` from the [latest release](https://github.com/CursedPrograms/KillerStardust/releases/latest), unzip, run `KillerStardust.exe` |
| **Android** | `android/`: the APK is in [`android/apk/`](android/apk/), see [Android](#android) below |
| **PulseAmp** | a version built into [PulseAmp](https://github.com/CursedPrograms/PulseAmp-Media-Player)'s games, moving with your music |

### The Windows exe

C++17 with SDL2, OpenGL 3, [Dear ImGui](https://github.com/ocornut/imgui) and [stb](https://github.com/nothings/stb).
The theme is listened to as it plays: its loudness makes the stars twinkle, its bass makes the arena's edge glow,
and on its beats an extra invader drops in. Arrows / WASD steer, P pause, M music, F11 fullscreen, Esc menu.

![The Windows exe](images/exe-gameplay.png)

To build it: Visual Studio 2022 (C++) and CMake, then `cpp/build.bat` (or `build.ps1`; `build.sh` on Linux with
SDL2 installed). It fetches SDL2 once into `cpp/external/`, builds `cpp/build/Release/KillerStardust.exe` and packs
`cpp/dist/KillerStardust-win64.zip`. The code: `cpp/src/main.cpp` (window, splash, HUD), `game.cpp` (rules, drawing,
sparks), `audio.cpp` (theme, beat listener, sound effects).

### Android

The browser game in an Android app: it plays offline, full screen in landscape, with the sound on from the start
(Android 7.0 or newer).

- **Download**: the APK in [`android/apk/`](android/apk/). Copy it to the phone and open it (allow installs from
  unknown sources when asked).
- **Build it**: the Android SDK and JDK 17, then `android/build.bat` (or `build.ps1`, `build.sh`). It runs
  `gradlew assembleDebug` and leaves the APK in `android/apk/`. The game's web files are copied into the app at build
  time, so the browser game at the repo root stays the only copy.
- **The code**: `android/app/src/main/java/com/synthwomb/killerstardust/MainActivity.kt`, a full-screen WebView that serves the
  game from the app's assets. Press Back twice to leave.

<div align="center">
  <a href="https://www.youtube.com/watch?v=7ybDTxmQgUs" target="_blank">Gameplay video (an earlier version)</a>
</div>
<br>
<div align="center">
© Cursed Entertainment 2026
</div>
<br>
<div align="center">
<a href="https://cursed-entertainment.itch.io/" target="_blank">
    <img src="https://github.com/CursedPrograms/cursedentertainment/raw/main/images/logos/logo-wide-grey.png"
        alt="CursedEntertainment Logo" style="width:250px;">
</a>
</div>
