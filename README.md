# Beat Scratcher

Free music production software for macOS, Windows and Linux.

[**https://www.beatscratcher.workers.dev/**](https://www.beatscratcher.workers.dev/) · **[Download the latest version](https://github.com/PiggyVevo/beat-scratcher/releases/latest)** · [Report an issue](https://github.com/PiggyVevo/beat-scratcher/issues)

![Beat Scratcher arrangement view](assets/daw-in-action.png)

Beat Scratcher is a complete music production workspace: record, arrange,
sound design, mix and export. It runs as a native desktop app and supports
VST3 and CLAP plugins in a sandboxed process.

## Download

| Platform | File | Requirements |
| --- | --- | --- |
| macOS | `.dmg`, universal | macOS 11+, Apple Silicon or Intel |
| Windows | `.exe` installer | Windows 10/11, 64-bit |
| Linux | `.AppImage` / `.deb` | glibc 2.35+, WebKitGTK 4.1 |

The app download is small. On first launch, choose **Lite** or **Full** to
download the SoundFont library, and optionally the AI models. Nothing is
bundled in the installer, so updates never touch your instruments.

### This is an unsigned beta

macOS: right-click the app and choose **Open**, or allow it in System
Settings → Privacy & Security.
Windows: on the SmartScreen prompt choose **More info** → **Run anyway**.
Code signing is planned; the beta is free and unsigned.

## Sound library

The banks and models live in the public
[beat-scratcher-assets](https://github.com/PiggyVevo/beat-scratcher-assets)
repo. The app downloads them with checksum verification and resumes after a
dropped connection. You can also drop your own `.sf2` files into the
SoundFonts folder from Settings → Libraries.

## License

Beat Scratcher is freeware. See [LICENSE](LICENSE). Third-party SoundFont
banks and AI models keep their own licenses and are not part of the app.

The binary bundles FFmpeg and the LAME MP3 encoder, both LGPL. See
[THIRD-PARTY.md](THIRD-PARTY.md) for licenses and source links.
