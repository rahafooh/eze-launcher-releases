<!-- Banner: upload assets/banner.png to this repository, then keep the line below. -->
<p align="center">
  <img src="assets/banner.png" alt="EZE Launcher — Instant replay, recording and streaming for Windows" width="100%">
</p>

<p align="center">
  <a href="https://github.com/rahafooh/eze-launcher-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/rahafooh/eze-launcher-releases?style=flat-square&color=8b4dff&labelColor=0b0816&label=release"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-8b4dff?style=flat-square&labelColor=0b0816">
  <a href="https://discord.gg/ezecore"><img alt="Discord" src="https://img.shields.io/badge/community-Discord-8b4dff?style=flat-square&labelColor=0b0816"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-8b4dff?style=flat-square&labelColor=0b0816"></a>
</p>

<h3 align="center">Save the moment you just played.</h3>
<p align="center">Instant replay, screen recording, a clip editor and live streaming for PC gamers, in one Windows app.</p>

<p align="center">
  <a href="https://github.com/rahafooh/eze-launcher-releases/releases/latest"><b>Download for Windows</b></a>
  &nbsp;·&nbsp; <a href="docs/getting-started.md">Getting started</a>
  &nbsp;·&nbsp; <a href="docs/faq.md">FAQ</a>
  &nbsp;·&nbsp; <a href="https://discord.gg/ezecore">Discord</a>
</p>

---

## What is EZE Launcher?

EZE Launcher (shown inside the app as **EZE Record**) is a Windows app for capturing gameplay. It keeps the last moments of your screen in a rolling buffer, so when something happens you press one key and it becomes a clip. You can also record full sessions, take marked-up screenshots, edit clips for TikTok, Shorts or Discord, move clips to your phone over Wi-Fi, and stream to Twitch.

It captures the screen through Windows' own Desktop Duplication, the same way OBS and the Xbox Game Bar do. It never injects into games or touches anti-cheat files.

<!-- Demo video: replace VIDEO_LINK with a YouTube or GitHub-hosted video link. -->
<p align="center">
  <a href="VIDEO_LINK"><img src="assets/demo-thumbnail.png" alt="Watch the EZE Launcher demo" width="80%"></a>
</p>

## Features

### Capture
- **Instant replay.** Keeps the last 10 seconds to 20 minutes (you choose) and saves them with a hotkey. Saving joins what is already recorded, so it takes a second or two with no quality loss.
- **Screen recording.** Start and stop with a hotkey while the replay keeps running.
- **Bookmarks.** Mark a moment while you play; it shows on the clip's timeline.
- **Screenshots.** Pick a part of the screen, then mark it up before saving: pen, highlighter, boxes, arrows, text and a pixelate blur. Copy the text out of a screenshot (Windows OCR).
- **Graphics card encoding.** NVIDIA NVENC, AMD AMF and Intel Quick Sync, with a processor (x264) fallback. H.264, HEVC or AV1 where the card supports them.
- **Quality settings.** 30, 60, 120 or 144 fps; native, 1440p, 1080p or 720p; four quality levels. HDR screens are converted to normal colours.
- **Sound.** PC sound and microphone, kept on separate tracks as well as mixed. Noise suppression, mic boost and push-to-talk.
- **Hide Mode** <sup>BETA</sup>**.** Keep the EZE window out of recordings, record only the game window, and cut out moments when a private program (for example a chat app) is in front.
- **Camera.** Add a webcam, or your phone's camera, in a corner of the recording.

### Clips
- **Clip library** sorted by game, with thumbnails, a calendar, tags (#win, #funny) and search.
- **Montage:** join favourite clips into one video with transitions and your own music.
- **Editor:** exact trims, vertical 9:16 / 1:1 / 4:5 crops (with a blurred fill), slow motion, separate game and mic volume, privacy blur boxes, your logo on top, a file-size limit for Discord, GIF export, and a 1440p export for YouTube.
- **Send to Discord** through a channel webhook you set.
- **Automatic clean-up** by age or total size, if you want it.

### Phone and PC <sup>BETA</sup>
- Open your clips on your phone by scanning a QR code (same Wi-Fi, no app to install).
- Send videos, pictures or any file from your phone to the PC.
- Use your phone as a camera or a wireless microphone.
- **EZE Remote:** turn your phone into a control pad — save a replay, record, mute, play soundboard sounds, open programs and control music.
- **GIF and sticker maker** from your phone's videos.

### Live to Twitch <sup>BETA</sup>
- Stream to Twitch without OBS, with a private test mode first.
- Scenes for viewers only: *Be right back*, *Starting soon* with a countdown, *Thanks for watching* and *Hide screen*, in built-in animated designs or with your own picture or GIF. They never appear in your clips.
- Your Twitch chat inside EZE, and optionally on stream.
- Hide one program's sound from the stream (for example Discord), or let only the programs you pick be heard.
- Highlights, a full-stream recording, and hotkeys that work inside games.

### More
- **Live wallpapers** <sup>BETA</sup> — videos, EZE scenes or your own clips behind the desktop icons, with a desktop clock you can place and style.
- **Sakinah** — prayer times with adhan, Quran, azkar and qibla.
- **19 languages**, including Arabic and Urdu with a full right-to-left layout.
- **Automatic updates** from this repository's releases.

> Features marked **BETA** are available now but still being tested. Expect rough edges and please report problems.

## Screenshots

<!-- Add the files to assets/screenshots/ with these names, or change the paths. -->
| | |
|:---:|:---:|
| <img src="assets/screenshots/record.png" alt="Record page" width="100%"> | <img src="assets/screenshots/editor.png" alt="Clip editor" width="100%"> |
| Record and instant replay | Clip editor |
| <img src="assets/screenshots/phone.png" alt="Phone and PC" width="100%"> | <img src="assets/screenshots/live.png" alt="Live control room" width="100%"> |
| Phone and PC | Live control room |

## Download

Get the latest version from **[Releases](https://github.com/rahafooh/eze-launcher-releases/releases/latest)**. Each release has two files:

| File | Use it when |
| --- | --- |
| `EZE-LAUNCHER-Setup-<version>.exe` | You want EZE installed, with Start menu and desktop shortcuts and automatic updates. Recommended. |
| `EZE-LAUNCHER-Portable-<version>.exe` | You want to run it without installing (for example from a USB drive). |

The installer installs for your Windows account only and does not ask for administrator rights.

## Installation

1. Download `EZE-LAUNCHER-Setup-<version>.exe` from the latest release.
2. Run it. If Windows SmartScreen says *"Windows protected your PC"*, choose **More info → Run anyway**.
3. Pick the install folder (or keep the default) and finish.
4. Open **EZE LAUNCHER** and sign in with your EZE account, or create one.
5. Follow the short welcome, then turn on **Instant replay** on the Record page.

Full guide: [docs/installation.md](docs/installation.md)

## System requirements

| | |
| --- | --- |
| Operating system | Windows 10 or Windows 11, 64-bit |
| Graphics | Any. An NVIDIA, AMD or Intel GPU with a hardware video encoder is used when present; otherwise the processor encodes. |
| Internet | Needed to sign in, for updates, and for streaming. Recording works on your PC. |
| Disk space | Room for your clips. The replay buffer is written to disk while it runs, and EZE stops recording if less than about 1.5 GB is left. |
| Optional | *Hide program sound* while streaming needs Windows 10 version 2004 or newer. *Record the game only* downloads a capture engine (FFmpeg 8.1, about 190 MB) once. |

## Using instant replay

1. Open the **Record** page and turn on **Instant replay**.
2. Choose how far back it keeps (for example 60 seconds), and whether it runs all the time or only while a game is open.
3. Play. When something happens, press **Alt+F10**.
4. The clip is saved to `Videos\EZE Record\<game name>` and appears in your clip library.

More: [docs/instant-replay.md](docs/instant-replay.md)

## Recording the screen and games

| Action | Default hotkey |
| --- | --- |
| Save replay | `Alt+F10` |
| Start / stop recording | `Alt+F9` |
| Bookmark | `Alt+F6` |
| Screenshot | `Alt+F11` |
| Mute PC sound | `Alt+F7` |
| Mute microphone | `Alt+F8` |

Hotkeys work inside games and can be changed in **Settings → Recording → Hotkeys**.

More: [docs/screen-recording.md](docs/screen-recording.md)

## Settings at a glance

- **Video:** frame rate, resolution, quality, encoder, codec, HDR, screen, second screen (beta).
- **Sound:** PC sound, microphone, volumes, noise suppression, mic boost, push-to-talk, sound engine.
- **Camera:** webcam or phone camera, corner and size.
- **Hide Mode:** hide EZE, record the game only, private programs.
- **Clips:** save folder, clean-up by age or size, storage warning, Discord webhook, logo.
- **App:** language, theme, account, privacy and data, updates.

Full list: [docs/settings.md](docs/settings.md)

## FAQ

**Is EZE Launcher free?** Yes. You need an EZE account to sign in.

**Will it get me banned?** EZE records the screen the way OBS and the Xbox Game Bar do. It does not read or change game memory, inject into games or touch anti-cheat.

**Where are my clips?** `Videos\EZE Record`, in a folder per game. You can change the folder in Settings.

More questions: [docs/faq.md](docs/faq.md)

## Troubleshooting

- **Black or frozen video** — usually Windows took the screen away (a UAC prompt, the lock screen, a game changing display mode). EZE restarts the capture by itself; if it keeps happening, try another encoder in Settings.
- **No sound in clips** — check that PC sound and microphone are on, then try the other sound engine.
- **Hotkey does nothing** — another program may use the same keys; pick different ones in Settings.

Full guide: [docs/troubleshooting.md](docs/troubleshooting.md)

## Privacy and security

- Clips, screenshots and settings stay on your PC. EZE has no analytics or telemetry.
- Your EZE account is used to sign in. Feedback you send from the app goes to the EZE team.
- Phone features work over your own Wi-Fi, use a private access code in the QR link, and only accept connections from your local network.
- Your Twitch stream key is encrypted with your Windows account and never leaves your PC except to Twitch. EZE reads Twitch chat without signing in.
- Electron's security options are on: context isolation, the sandbox, and a locked-down app package.
- EZE does not modify games, Windows security settings or drivers.

## Technology

Electron, React and TypeScript, with SQLite for the local library. Video is captured and encoded by [FFmpeg](https://ffmpeg.org). Windows sound is read by a small helper of ours using WASAPI. Updates use electron-updater with GitHub Releases.

## Roadmap

No dates are promised. The beta features above (Phone and PC, Live, Live wallpapers) are being tested and improved based on your reports. Follow progress and vote on ideas in the [Discord](https://discord.gg/ezecore).

## Support

- **Report a problem:** in the app, open **Problem or idea** and tick *Attach the app's log*. Your clips are not included and your Windows user name is removed.
- **Community:** [discord.gg/ezecore](https://discord.gg/ezecore)

## Credits and license

Made by **EZE**. EZE Launcher is released under the [MIT License](LICENSE).

It ships with FFmpeg (a GPL build, from the ffmpeg-static project) and 7-Zip (7za). Each third-party component keeps its own license; the full list is in `THIRD_PARTY_LICENSES.md`, installed with the app.

This repository hosts the Windows releases and their documentation.
