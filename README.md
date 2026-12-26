# SPECTOR FFmpeg

The source that SPECTOR's users need to rebuild and replace `SpectorFFmpeg.framework`, the FFmpeg component inside the SPECTOR apps for Apple TV and iPhone.

`SpectorFFmpeg.framework` holds libavcodec, libswresample and libavutil from [FFmpeg](https://ffmpeg.org/) 9.0.2, licensed under the GNU Lesser General Public License version 2.1 or later, linked statically together with a small C bridge (`Scripts/ffmpeg-bridge`). The bridge exports only `spector_ffmpeg_*` functions. The app links the framework dynamically. To meet the LGPL (section 6), this repository publishes the bridge's source and the build script, so you can rebuild the framework with a modified FFmpeg and put it in the app in place of the original.

FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project.

## Contents

| Path | What it is |
|---|---|
| `Scripts/ffmpeg-bridge/SpectorFFmpeg.h`, `SpectorFFmpeg.c` | The bridge: the app's only entry points into FFmpeg |
| `Scripts/build-ffmpeg.sh` | Downloads FFmpeg's source, checks its SHA-256, configures it LGPL-only, and builds `Vendor/FFmpeg/SpectorFFmpeg.xcframework` (tvOS, iOS, their simulators, macOS) |
| `BUILD_INFO.txt` | The FFmpeg version, decoders and configure flags of the shipped framework |
| `LICENSES/FFmpeg-LGPL-2.1.txt` | The GNU Lesser General Public License, version 2.1 |

## FFmpeg's source

<https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz>, SHA-256 `8c3850283eb25fa026482078a04051e0be17347b09ef81a0849bec15a96e002e`, built unmodified with the configure flags in `Scripts/build-ffmpeg.sh` and `BUILD_INFO.txt`.

## Rebuilding

On a Mac with Xcode:

```sh
Scripts/build-ffmpeg.sh --clean
```

The result is in `Vendor/FFmpeg/SpectorFFmpeg.xcframework`. From `engine-0.2.1` on, built unmodified with the Xcode named in `BUILD_INFO.txt`, it is byte-identical to the shipped framework from any directory. (`engine-0.2.0`'s framework differs only in FFmpeg's configuration string, which recorded the build directory.) From `engine-0.6.0` on, each slice also has a dSYM (`dSYMs/SpectorFFmpeg.framework.dSYM`), byte-identical as well, with its source paths under `/spector-ffmpeg-build`. To use a modified FFmpeg, change the source the script builds (for example, point it at your own tree), rebuild, and replace `SpectorFFmpeg.framework` in the app bundle with the matching slice. Then re-sign the app for your device.

## Terms for the bridge

The bridge is SPECTOR's own code, published here so that the LGPL's requirements can be met. You may modify it and rebuild it with FFmpeg, for your own use, to make and use a replacement `SpectorFFmpeg.framework` with SPECTOR. You may also reverse-engineer the framework to debug such modifications. FFmpeg's own code stays under the LGPL-2.1-or-later.

## Versions

Each tag matches the SPECTOR Engine release that first shipped its framework:

- `engine-0.2.0`: SPECTOR Engine 0.2.0.
- `engine-0.2.1`: SPECTOR Engine 0.2.1 to 0.5.1, which shipped the same framework.
- `engine-0.6.0`: SPECTOR Engine 0.6.0 and 0.7.0. The framework was rebuilt with Xcode 27.1 and carries dSYMs. FFmpeg, its configuration and the bridge are unchanged.
- `engine-0.8.0`: SPECTOR Engine 0.8.0 and 0.8.1. Adds FFmpeg's DTS decoder and parser (`dca`); the bridge passes a codec's extradata, converts 32-bit samples and reports the channel layout it decodes. FFmpeg 9.0.2 and Xcode 27.1 as before.
- `engine-0.8.2`: SPECTOR Engine 0.8.2 to 0.15.0. Adds iOS and iOS Simulator slices, for the iPhone app. FFmpeg, its configuration, the bridge and the tvOS and macOS slices are unchanged from `engine-0.8.0`.
- `engine-0.16.0`: SPECTOR Engine 0.16.0 and 0.17.0. Adds FFmpeg's Dolby TrueHD (`truehd`), Vorbis (`vorbis`) and Opus (`opus`) decoders, and libswresample, which the Opus decoder needs; the bridge holds TrueHD's access units back until a major sync, takes Vorbis's and Opus's headers as extradata, and decodes Opus's pre-skip rather than dropping it. FFmpeg 9.0.2 and Xcode 27.1 as before.
- `engine-0.18.0`: SPECTOR Engine 0.18.0 to 0.19.0. Adds FFmpeg's MPEG-1 and MPEG-2 video decoders (`mpeg1video`, `mpeg2video`), the engine's first video decoded in software; the bridge gains a video decoder and copies its pictures into two-plane pixel buffers. FFmpeg 9.0.2, its configuration otherwise and Xcode 27.1 as before.
- `engine-0.20.0`: SPECTOR Engine 0.20.0 to 0.22.0. Adds FFmpeg's MPEG-4 Part 2 video decoder (`mpeg4`), for XviD and DivX; FFmpeg's configure enables its H.263 decoder (`h263`) along with it, which the bridge never opens. The bridge's video decoder takes MPEG-4 Part 2. FFmpeg 9.0.2, its configuration otherwise and Xcode 27.1 as before.
- `engine-0.23.0`: SPECTOR Engine 0.23.0 to 0.27.0. Adds FFmpeg's Microsoft MPEG-4 version 3 (`msmpeg4v3`, DivX 3) and Motion JPEG (`mjpeg`) video decoders, for AVI files. Drops the float MPEG audio decoders (`mp1float`, `mp2float`): FFmpeg registers the fixed-point `mp1` and `mp2` first, so the bridge never opened them, and the audio it decodes is unchanged. The bridge's video decoder takes these codecs and opens with the container's FourCC and picture size, and its picture no longer reports `key_frame`. FFmpeg 9.0.2, its configuration otherwise and Xcode 27.1 as before.
- `engine-0.28.0`: SPECTOR Engine 0.28.0 to 0.33.1. Adds FFmpeg's H.264 decoder (`h264`), which the engine uses only for interlaced H.264 on the Apple TV HD, where Apple's decoders are too slow for it. The bridge's video decoder takes H.264, opened with the container's `avcC` record, on frame threads; the other codecs keep slice threads. FFmpeg 9.0.2, its configuration otherwise and Xcode 27.1 as before.
- `engine-0.34.0`: SPECTOR Engine 0.34.0 on. Adds FFmpeg's VP9 decoder (`vp9`), for films in Matroska and WebM. The bridge's video decoder takes VP9, on frame threads as H.264. FFmpeg 9.0.2, its configuration otherwise and Xcode 27.1 as before.
