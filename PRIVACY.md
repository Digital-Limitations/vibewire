# Privacy and security

This page describes the Windows release.

## On your device

Vibe Wire keeps preferences, library paths, playback history, approved tool paths and fingerprints, and media metadata and artwork caches in your Windows user profile, primarily under `%LOCALAPPDATA%\VibeWire.Avalonia`. Downloads and exports go to the location you choose. Local playback works without a Vibe Wire account or an internet connection. Windows protects saved TMDB credentials for the current user when those credentials are kept between sessions.

## When Vibe Wire connects

| Feature | What goes online |
| --- | --- |
| **Updates and tool setup** | Online Setup and the update checker connect to public GitHub Releases. Stable needs no GitHub token. The tool preparation feature downloads selected tools from their configured providers. |
| **Media downloads and previews** | Tools such as yt-dlp contact the media sites for the URLs you submit. Enabling optional download features may contact their configured services, such as SponsorBlock. |
| **Metadata lookup** | MusicBrainz and YouTube default to **Local Only**. If you enable an online mode, lookups send the relevant search terms or media link to the provider. TMDB requests use your API Read Access Token and the movie or show search terms. |
| **Discord Rich Presence** | Off by default. Enabling **Settings → Integrations → Show playback on Discord** sends the current playback title, music artist/album and playback timing or paused state to the installed Discord desktop app through local IPC. If tags are unavailable, the displayed title may come from the filename. Discord can publish this as account activity according to its own settings. Vibe Wire redacts home paths and common sensitive strings; it does not send full file paths, files or credentials. Sharing clears when playback stops, the option is disabled or Vibe Wire closes. No microphone access or Vibe Wire hosting service is used. |
| **Optional Browser Companion** | Native Messaging sends selected links and the preset to the paired desktop app on this computer. Review the request before downloading. Media previews and downloads may contact the source site. Revoke access from Browser Integration settings. |

The site or service you contact has its own privacy terms. Locally approved third-party tools and scripts run with your user account’s permissions. Choose trusted files and approve them through Settings.

## Updates and Windows signing

The in-app updater checks the signature on a release manifest with the public key built into Vibe Wire. It checks the manifest against the expected release and then verifies the size and SHA-256 hash of the downloaded installer before handing it to Windows. The signed metadata is separate from Windows Authenticode.

Neither Stable Windows installer carries an Authenticode signature. Windows may show an unknown publisher or reputation warning. Use the [official GitHub release](https://github.com/Digital-Limitations/vibewire/releases/latest). For a manual download, [check the SHA-256](RELEASING.md#release-files) against the checksum on that release.

## Bug reports

Opening the form lets you draft or copy a report. Choosing **Send report** submits the description, selected area, app version, and OS/architecture to the project’s Google Apps Script reporting service. Steps to reproduce, a follow-up email, and technical details are included if you provide or select them. Choose **Copy report** if you want to review or share the text yourself. Leave credentials, private paths, and personal information out of public GitHub issues.
