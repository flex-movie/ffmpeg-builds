# ffmpeg-builds

Prebuilt `ffmpeg` and `ffprobe` that the Flex apps download. One release per build; the app checks the SHA-256 it
was built with before it installs anything.

## Changing it

How to publish a new build, mirror BtbN's, and speed downloads up: [MAINTAINING.md](MAINTAINING.md).

## Licence

The Mac build is **LGPL 2.1 or later** (configured without `--enable-gpl` and without `--enable-nonfree`). Windows
and Linux builds are mirrored from BtbN's FFmpeg-Builds and are GPL; their release notes say which.

## Source

Each release lists, in `BUILDINFO.txt` inside the archive, the exact source tarballs the binary was built from with
their SHA-256 (FFmpeg, zlib, zimg, libwebp, freetype, fribidi, harfbuzz, libass). FFmpeg's source is at
<https://ffmpeg.org/releases/>. The build scripts are published with each release as `build-scripts.tar.gz`. For
anything else you need to rebuild or relink, write to the address on <https://flex.movie>.

Not affiliated with the FFmpeg project. FFmpeg is a trademark of Fabrice Bellard.
