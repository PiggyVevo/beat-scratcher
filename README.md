# Beat Scratcher

A free DAW for macOS, Windows and Linux.

[**https://beatscratcher.app/**](https://beatscratcher.app/) · **[Download the latest version](https://github.com/PiggyVevo/beat-scratcher/releases/latest)** · [Report an issue](https://github.com/PiggyVevo/beat-scratcher/issues)

![Beat Scratcher arrangement view](assets/daw-in-action.png)

Beat Scratcher is a a full DAW that I made where you can record, arrange,
sound design, mix and export your songs easily. It runs as a native desktop app and supports
VST3 and CLAP plugins, plus it comes along with some neat tools like stem splitting and such.

## Download

| Platform | File | Requirements |
| --- | --- | --- |
| macOS | `.dmg`, universal | macOS 11+, Apple Silicon or Intel |
| Windows | `.exe` installer | Windows 10/11, 64-bit |
| Linux | `.AppImage` / `.deb` | glibc 2.35+, WebKitGTK 4.1 |

The app download is tiny, 57-120mb I'm pretty sure, and on the first download you can choose **Lite** or **Full** to
download the SoundFont library, and optionally the AI models. Nothing is
bundled in the installer, and you can manually drag or remove .sf2 files in your ```assets``` folder if you wish.

### This is an unsigned beta

macOS: right-click the app and choose **Open**, or allow it in System
Settings ```Privacy & Security```.
Windows: on the SmartScreen prompt click **More info** and **Run anyway**.
I will get these things signed in the future
but right now I'm broke :( and can't pay for apple developer ID which is like 99$ a year 
or something like that.

## Sound library

The banks and models are in the public
[beat-scratcher-assets](https://github.com/PiggyVevo/beat-scratcher-assets)
repo. The app downloads them with checksum verification and resumes after a
dropped connection. You can also drop your own `.sf2` files into the
SoundFonts folder from Settings/Libraries.

## License

Beat Scratcher is freeware. See [LICENSE](LICENSE). Third-party SoundFont
banks and AI models keep their own licenses and are not part of the app.

The binary bundles FFmpeg and the LAME MP3 encoder, both LGPL. See
[THIRD-PARTY.md](THIRD-PARTY.md) for licenses and source links.
