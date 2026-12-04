# Third-party notices

Beat Scratcher is freeware and ships a small number of third-party
components. Everything else — the engine, the editor, the plugin host — is
first-party code.

## FFmpeg (audio export)

MP3 and FLAC export use an FFmpeg build that ships inside the app. FFmpeg is
licensed under the **LGPL v2.1 or later**, and every release build is
configured with `--disable-gpl --disable-nonfree`, so no GPL component is
included.

- Source: <https://ffmpeg.org/download.html>
- License: <https://ffmpeg.org/legal.html>
- Configuration used for release builds: `scripts/build-ffmpeg-lgpl.sh`
  (macOS) and the BtbN LGPL archives (Windows, Linux).

## LAME (MP3 encoder)

The macOS FFmpeg build links the LAME MP3 encoder statically. LAME is
licensed under the **LGPL v2.1**.

- Source: <https://lame.sourceforge.io/>
- License: <https://lame.sourceforge.io/license.txt>

## SoundFont banks and AI models

The instrument banks and the optional ONNX models are **not** part of the
app and are not covered by this license. They are downloaded separately from
[beat-scratcher-assets](https://github.com/PiggyVevo/beat-scratcher-assets)
and each bank keeps the license of its original author. If you redistribute
a bank, check its terms first.

## ONNX Runtime

The optional model worker links ONNX Runtime, licensed under the **MIT
license**.

- Source: <https://github.com/microsoft/onnxruntime>
