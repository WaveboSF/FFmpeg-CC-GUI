# FFmpeg CC GUI 0.99

**Convert videos on macOS, Windows and Linux.** Process a single file or a folder, choose audio tracks and subtitles, preserve Dolby Atmos, or remux MKV to MP4. The app uses FFmpeg and runs without Python.

**[Download FFmpeg CC GUI 0.99](https://github.com/WaveboSF/FFmpeg-CC-GUI/releases/tag/v0.99)** · [Installation](#installation) · [Changelog](Changelog.md)

![FFmpeg CC GUI 0.99 showing AV1 (libsvtav1), MKV and the CPU encoder on Linux](docs/images/ffmpeg-cc-gui-0.99.png)

*FFmpeg CC GUI 0.99 on Linux with the CPU encoder set to AV1 (libsvtav1) and MKV selected as the container.*

| Platform | Download | Checksum |
|---|---|---|
| macOS, Apple silicon and Intel | [Universal ZIP](https://github.com/WaveboSF/FFmpeg-CC-GUI/releases/download/v0.99/FFmpeg-CC-GUI-0.99-macos-universal.zip) | [SHA-256](https://github.com/WaveboSF/FFmpeg-CC-GUI/releases/download/v0.99/FFmpeg-CC-GUI-0.99-macos-universal.zip.sha256) |
| Windows 10/11, x64 | [ZIP](https://github.com/WaveboSF/FFmpeg-CC-GUI/releases/download/v0.99/FFmpeg-CC-GUI-0.99-windows-x64.zip) | [SHA-256](https://github.com/WaveboSF/FFmpeg-CC-GUI/releases/download/v0.99/FFmpeg-CC-GUI-0.99-windows-x64.zip.sha256) |
| Linux, x86-64, glibc 2.43+ | [Archive](https://github.com/WaveboSF/FFmpeg-CC-GUI/releases/download/v0.99/FFmpeg-CC-GUI-0.99-linux-x86_64.tar.gz) | [SHA-256](https://github.com/WaveboSF/FFmpeg-CC-GUI/releases/download/v0.99/FFmpeg-CC-GUI-0.99-linux-x86_64.tar.gz.sha256) |

Each **SHA-256** link provides the checksum for the package on the same row. The GitHub source archives contain documentation and licence files only.

## What's new in 0.99

- For **AV1**, choose MKV, MP4 or WebM. Select **AV1 (libsvtav1)** to encode on the CPU. SVT-AV1 uses the target bitrate without a Strict VBV cap.
- On Linux and Windows, choose **AV1 (av1_nvenc)** on a compatible NVIDIA card. The FFmpeg build must include the encoder. AV1 playback alone does not establish hardware encoding support.
- On macOS, **CPU / Apple** offers software encoders and Apple VideoToolbox for H.264 and H.265. VideoToolbox HEVC uses the `hvc1` tag in MP4 and MOV. AV1 export uses the CPU, including on Macs with hardware AV1 decoding.
- The **Batch Cutter** button passes your current video or batch folder to the installed companion.

## Installation

### Windows and Linux

- **Windows x64** · Extract the ZIP and run `install-ffmpeg-converter.cmd`. The app is unsigned, so SmartScreen may show a warning.
- **Linux x86-64** · Extract the archive and run `sh install-ffmpeg-converter.sh` in the extracted folder. The binary requires glibc 2.43 or newer.

Both installers work for the current user. You can also run the extracted program directly. The archives do not include FFmpeg.

### macOS

1. Extract the universal ZIP and open the support folder.
2. Run `install-ffmpeg-converter.command` to install `FFmpeg Converter.app` in `~/Applications`.
3. Open the app from your Applications folder. The bundle keeps the filename `FFmpeg Converter.app`. With Batch Cutter installed, the window title is **FFmpeg CC GUI**.

You need `ffmpeg` and `ffprobe`. Homebrew users can install FFmpeg with `brew install ffmpeg`. The app also checks `/opt/homebrew/bin` and `/usr/local/bin`.

The universal app includes builds for Apple silicon and Intel. We tested on Apple silicon with FFmpeg 9.1. The Intel build is untested. The installer signs the local copy ad hoc. Apple has not notarized it, so macOS may display a warning.

## What it does

- **Hardware and software encoding.** Choose from the encoders available for your device and container. On macOS, Apple VideoToolbox handles H.264 and H.265. SVT-AV1 runs on the CPU. On Windows and Linux, supported cards can use NVENC, AMF or Quick Sync.
- **Batch Folder** lets you select a whole folder or choose individual videos in the file dialog. Use the up arrow to move to the parent folder.
- **Audio tracks and subtitles.** Choose which tracks to keep and whether to copy or re-encode the audio. The app marks and protects Dolby Atmos tracks.
- **Recommended bitrate and Command Preview.** Review the FFmpeg command before starting. After conversion, check the output filename, file size and percentage saved.
- **Remux** converts MKV to MP4 without re-encoding compatible streams.
- **Several windows.** Start a separate conversion on each graphics card. Each window includes light and dark themes, Help and About.

## Requirements

Install `ffmpeg` and `ffprobe` (8.x or 9.1). On Windows, `winget install Gyan.FFmpeg` provides a full build. The program checks for both tools at startup. Linux needs glibc 2.43 or newer (Ubuntu 26.04 or newer). The Windows file is not code-signed, so SmartScreen may warn on first start. AMD and Intel encoding is less tested than NVIDIA.

## Together with Batch Cutter

The **Batch Cutter** button opens your batch folder or input file in [Batch Cutter](https://github.com/WaveboSF/Batch-Cutter). A cut without rotation copies the selected streams. Use **Open results in Converter** to send the result back.

## The Python version

FFmpeg CC GUI continues the Python program [FFmpeg Converter GUI 3.0.4](https://github.com/WaveboSF/FFmpeg-Converter-GUI), which stays there as it is and is no longer maintained.

## Contributors

FFmpeg CC GUI is built and maintained by [S.F. / WaveboSF](https://github.com/WaveboSF),
with plenty of help from **Anthropic Claude** and [**OpenAI Codex**](https://github.com/codex).
These advanced coding tools are part of the daily toolbox—from turning ideas
into code to tracking down stubborn bugs, testing and writing the docs. The
maintainer sets the direction, decides what ships—and occasionally says,
“No, that’s not what I meant,” because otherwise every video would come out as a perfectly tested, beautifully documented 0-byte file.

Three of us made this one: S.F. (direction and decisions), Claude from Anthropic and Codex from OpenAI.

The public repository contains downloads, documentation and notices. The application source remains private. See the [MIT licence](LICENSE) and [third-party licences](LICENSES/THIRD-PARTY-CRATES.txt).

See also the [licence for the bundled symbol font](LICENSES/FFmpegCCSymbols-DejaVu-subset.txt).
