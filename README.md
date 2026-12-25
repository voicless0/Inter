# Inter

A fast, minimal game launcher for Windows 10 and 11. All your games in one place, no account needed.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/436d8dc9-8226-4be4-b7ae-e813a284cfcf" />


⚠️INTER DOES NOT SHIP ANY GAME FILES, ITS JUST A LAUNCHER FOR GAMES YOU ALREADY OWN

## Features

- Finds games from Steam, Epic and other launchers, and games without any launcher
- Covers, descriptions and playtime
- Full controller support for Xbox, PlayStation and others
- **Big Picture** for the couch: press the Xbox/PS button or F9
- [Themes](themes/README.md) for Big Picture, downloaded right inside the app or made by you
- Updates with one click. Your games and settings stay as they are

## Install

1. Download `Inter.exe` from the [latest release](https://github.com/voicless0/Inter/releases/latest).
2. Put it in a folder you own, for example Documents. In a protected folder like `C:\Program Files` Inter cannot update itself.
3. Start it. There is no installer.

Windows may show a warning at the first start, because the file is not signed.

## Requirements
You shouldn't require any additional files for installation. We do recommend having a Steam & Twitch account ready for your API Keys (This is **entirely optional** and just enhances user experience due to better Covers)

## Is it safe?

The source code is not public, to keep out copies and fakes. You can still check a lot yourself:

- Only download Inter from this page. Files from anywhere else are not from me
- GitHub shows a SHA-256 checksum next to every `Inter.exe`. Compare it with your file: `Get-FileHash Inter.exe` in PowerShell
- Upload the file to [VirusTotal](https://www.virustotal.com) to have it checked by many virus scanners
- Inter runs without administrator rights
- Before an update is installed, Inter compares its checksum with the one from GitHub
- Themes contain only data, never programs

## Your data

Everything is stored on your PC in `%APPDATA%\Inter`. Inter has no account and no tracking.
It goes online to load game info and covers, to look for updates on GitHub, and to load themes when you open the Themes page.

## License

Copyright (c) 2026 voicless0

Inter is free to use, but not open source. In short:

- You may use the official `Inter.exe` for free for personal, noncommercial purposes
- You may not change Inter, take it apart to copy it, or build something new from it
- You may not sell Inter or share copies of it. To share Inter, share the link to this page
- You may create your own themes for Inter and share them however you like

This summary does not replace the [license](LICENSE.md). Fonts, sounds and libraries by others keep their own licenses, see [THIRD-PARTY.md](THIRD-PARTY.md).

Inter is not affiliated with Valve, Epic Games, Microsoft or Sony.
