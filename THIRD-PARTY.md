# Third-party notices

Beat Scratcher is freeware and ships a small number of third-party
components. The engine, the editor, the plugin host are all mine code.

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

## DeepFilterNet (voice cleanup)

Clean Voice is an offline noise suppressor built on **DeepFilterNet**, by
Hendrik Schröter and the DeepFilterNet contributors. The Rust crate is
vendored at `vendor/deepfilternet/libDF` and is licensed under **MIT or
Apache-2.0**; both texts ship next to it. Inference runs through tract, a
pure-Rust engine, so no ONNX Runtime is bundled for this feature.

- Source: <https://github.com/Rikorose/DeepFilterNet>
- License: MIT / Apache-2.0

The DeepFilterNet3 weights are downloaded separately by the app and are not
part of this repository or the installer.

## MuScriptor (audio transcription)

The optional Audio/MIDI models are an ONNX conversion of **MuScriptor** by
Mirelo and Kyutai (with IRCAM), released under **CC BY-NC 4.0 — non-commercial
use only**, plus the upstream specific conditions of use. Users must have the
rights to the audio they transcribe.

- Paper: <https://arxiv.org/abs/2607.08168>
- Code: <https://github.com/muscriptor/muscriptor> (MIT)
- ONNX conversion: <https://huggingface.co/fpp-ableton/muscriptor-onnx>
- Model page: <https://huggingface.co/MuScriptor/muscriptor-medium>

The weights are downloaded separately by the app and are not part of this
repository or the installer.

## SoundFont banks and AI models

The instrument banks and the optional ONNX models are **not** part of the
app and are not covered by this license. They are downloaded separately from
[beat-scratcher-assets](https://github.com/PiggyVevo/beat-scratcher-assets)
and each bank keeps the license of its original author. If you redistribute
a bank, check its terms first please so you get into legal trouble.

## ONNX Runtime

The optional model worker links ONNX Runtime, licensed under the **MIT
license**.

- Source: <https://github.com/microsoft/onnxruntime>
