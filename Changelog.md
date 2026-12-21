# FFmpeg CC GUI changelog

[Download FFmpeg CC GUI](https://github.com/WaveboSF/FFmpeg-CC-GUI/releases/latest) · [Installation](README.md#installation)

## [0.99](https://github.com/WaveboSF/FFmpeg-CC-GUI/releases/tag/v0.99) · 12 December 2026

- Choose **AV1 (libsvtav1)** to encode MKV, MP4 or WebM on the CPU. This option needs an FFmpeg build with SVT-AV1.
- On Windows and Linux, **AV1 (av1_nvenc)** uses a compatible NVIDIA GPU. Encoder choices take the selected hardware and the encoders available in FFmpeg into account.
- The first universal macOS download joins the Windows x64 and Linux x86-64 packages. The Mac build has been tested on Apple silicon. The Intel build is untested.
- On macOS, **CPU / Apple** offers VideoToolbox for H.264 and HEVC. AV1 encoding runs on the CPU. MP4 and MOV files with VideoToolbox HEVC use the `hvc1` tag.
- Send the current video or batch folder to [Batch Cutter](https://github.com/WaveboSF/Batch-Cutter) for editing.

## [0.95](https://github.com/WaveboSF/FFmpeg-CC-GUI/releases/tag/v0.95) · 9 November 2026

- Scroll through long lists of audio tracks and choose which ones to keep.
- Select individual videos for a batch, move up one folder or reopen the last location.
- After conversion, see the output filename, file size and percentage saved.
