<p align="center">
  <img src="vibe-wire-wordmark.png" alt="Vibe Wire" width="360">
</p>
<p align="center">
  <strong><em>Vibe coded. Vibe driven. Always free.</em></strong>
</p>
<p align="center">
  <a href="https://ko-fi.com/digitallimitations">
    <img src="https://img.shields.io/badge/Support_Vibe_Wire-Ko--fi-8054C8?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support Vibe Wire on Ko-fi">
  </a>
  <br>
<sub><em>Completely optional. Vibe Wire will always remain free.</em></sub>
</p>
<p align="center">
  <strong>Play, organize, download, and edit your media in one Windows app.</strong><br>
  Free to download and use. Built with Avalonia and LibVLC.
</p>
<p align="center">
  <a href="https://github.com/Digital-Limitations/vibewire/releases/latest"><strong>Download Vibe Wire for Windows x64</strong></a><br>
  <a href="https://github.com/Digital-Limitations">Digital Limitations</a> ·
  <a href="https://digital-limitations.github.io/vibewire-website/">Website</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#privacy-and-security">Privacy &amp; security</a> ·
  <a href="https://github.com/Digital-Limitations/vibewire/issues">Get help</a>
</p>

## What you can do

| Workspace | What it does |
| --- | --- |
| **Downloads** | Use Simple Mode for everyday downloads. Switch to Advanced for download previews, queues, quality and audio format choices, and subtitle options on supported sites. |
| **Library & Player** | Browse local music, video, and photos. Browse beside the player or use separate views, manage Continue Watching and Up Next, use resizable picture-in-picture, and choose music visualizers and album artwork. |
| **Clip Editor** | Trim a local video with a timeline, frame controls, and precise in/out points, then export a clip. |
| **Media Converter** | Convert supported audio, video, and image formats and inspect media files. |
| **Task Monitor** | See progress and results for background work such as downloads and conversions. |

Choose from **Dark**, **Light**, **Halloween**, and **Christmas** themes under **Settings → Appearance**. Optional metadata lookups and media tools can be configured in Settings.

## Install and update

![Vibe Wire 1.7.0 Setup showing the free edition and component choices](screenshots/installer-components-1.7.0.jpg)

1. [Download the Windows x64 installer](https://github.com/Digital-Limitations/vibewire/releases/latest). Choose **Complete** for all features, **Lite** for Downloads, Media Converter, Library, and Player, or **Modular** to pick individual features. All three choices are free. Setup downloads the selected components. Choose the Online Setup executable listed on the latest release page. If a saved installer cannot retrieve components after the repository move, download a fresh copy.
2. Run the installer and open Vibe Wire. The Windows package includes its .NET runtime and playback libraries. It targets Windows x64, with an installer minimum of Windows 10 build 17763.
3. Open **Settings → Integrations** to set up tools such as **yt-dlp**, **FFmpeg**, and **FFprobe** for downloads, conversion, and other tool-assisted tasks.
4. Open **Settings → Updates → Check for updates** for new releases. **Stable** is the default public feed.

The installer currently lacks a Windows Authenticode signature. In-app updates verify signed release metadata and check the installer against it. See [release file details](RELEASING.md#release-files) for manual verification.

## Screenshots

Captured in **Vibe Wire 1.7.0 Complete Edition** on Windows with demonstration media. Select an image to see it at full size.

| Simple Mode downloader | Advanced downloads |
| --- | --- |
| [![Simple Mode downloader](screenshots/1.7.0/simple-mode.png)](screenshots/1.7.0/simple-mode.png) | [![Advanced downloads](screenshots/1.7.0/advanced-downloads.png)](screenshots/1.7.0/advanced-downloads.png) |

| Album browsing and the playback bar | Now Playing with the audio Analyzer and album artwork |
| --- | --- |
| [![Album browsing and the playback bar](screenshots/1.7.0/albums.png)](screenshots/1.7.0/albums.png) | [![Now Playing with the audio Analyzer and album artwork](screenshots/1.7.0/now-playing.png)](screenshots/1.7.0/now-playing.png) |

| Video playback with a local demonstration clip | Clip Editor with video preview and thumbnail timeline |
| --- | --- |
| [![Video playback with a local demonstration clip](screenshots/1.7.0/video-player.jpg)](screenshots/1.7.0/video-player.jpg) | [![Clip Editor with video preview and thumbnail timeline](screenshots/1.7.0/clip-editor.jpg)](screenshots/1.7.0/clip-editor.jpg) |

| Media Converter | Light theme |
| --- | --- |
| [![Media Converter](screenshots/1.7.0/converter.png)](screenshots/1.7.0/converter.png) | [![Light theme](screenshots/1.7.0/theme-light.png)](screenshots/1.7.0/theme-light.png) |

| Halloween theme | Christmas theme |
| --- | --- |
| [![Halloween theme](screenshots/1.7.0/theme-halloween.png)](screenshots/1.7.0/theme-halloween.png) | [![Christmas theme](screenshots/1.7.0/theme-christmas.png)](screenshots/1.7.0/theme-christmas.png) |

## Development Transparency

Vibe Wire is a human-directed, AI-assisted passion project.
The name itself originated from vibe coding, which is how
this entire project began.

I develop Vibe Wire because I genuinely enjoy working on
it, experimenting with new ideas, and sharing what I create.

I respect everyone's opinions regarding AI-assisted
development and welcome both positive and negative feedback.

No subscriptions. No paywalls. Just vibes. 💜

## Privacy and security

- **Local library.** Library paths, preferences, playback history, cached artwork, and saved metadata are stored on your device. Listening to or viewing local media does not require an account.
- **Online features are configurable.** Downloads contact the sites you choose. MusicBrainz, YouTube, and TMDB lookups use their respective services when enabled or requested. Stable update checks contact GitHub.
- **Discord sharing is optional.** Rich Presence starts off. When enabled, it shares playback titles, music credits and timing through the installed Discord desktop app. See the privacy details for what is shared.
- **Verified updates.** The app verifies the publisher’s signature on update metadata, then checks the installer size and SHA-256. Windows Authenticode signing is a separate check.
- **Bug reports are opt-in.** Use the bug icon beside **View tasks** to send a report through the project’s Google Apps Script form, or copy it for your own use. Follow-up email and technical details are optional.

[Read the privacy and security details](PRIVACY.md).

## Licensing and credits

Vibe Wire is free to download and use. This repository distributes the Windows installer and public documentation. The application source is private. Open-source components such as Avalonia, .NET, and LibVLC retain their own licenses. See [licensing, dependency notices, and artwork credits](THIRD-PARTY-NOTICES.md).

## Help and releases

- [Report a bug or ask for help](https://github.com/Digital-Limitations/vibewire/issues). Include the app version and steps to reproduce. GitHub issues are public, so leave out access tokens, private paths, and personal details.
- [Browse release notes and installers](https://github.com/Digital-Limitations/vibewire/releases).
- [Understand checksums, signed manifests, and versioning](RELEASING.md).

