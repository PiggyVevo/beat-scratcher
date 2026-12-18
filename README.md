# Beat Scratcher

Desktop DAW for macOS, Windows and Linux.

[Download](https://github.com/PiggyVevo/beat-scratcher/releases/latest) · [Website](https://beatscratcher.app/) · [Issues](https://github.com/PiggyVevo/beat-scratcher/issues)

![Beat Scratcher arrangement view](assets/daw-in-action.png)

## Download

| Platform | File |
| --- | --- |
| macOS 11+ | `.dmg`, universal |
| Windows 10/11, x64 | `.exe` installer |
| Linux, x86_64 | `.AppImage`, `.deb` |

The installer contains the app. SoundFont banks and AI models download on first run.

## Requirements

- macOS 11 or later, Apple Silicon or Intel. Stem separation and Audio → MIDI need Apple Silicon.
- Windows 10 or 11, 64-bit.
- Linux: glibc 2.35+, WebKitGTK 4.1.

## Unsigned beta

macOS: right-click the app, choose Open.
Windows: SmartScreen, choose More info, then Run anyway.

## Sound library

Banks and models are in [beat-scratcher-assets](https://github.com/PiggyVevo/beat-scratcher-assets). The app checks each file by SHA-256 and resumes interrupted downloads. Own `.sf2` files can be added to the SoundFonts folder.

## License

Freeware. See [LICENSE](LICENSE).

FFmpeg and LAME are LGPL. See [THIRD-PARTY.md](THIRD-PARTY.md).
