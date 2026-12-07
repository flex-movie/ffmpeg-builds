# Maintaining ffmpeg-builds

What this repository is for, and how to change what the Flex apps download. Written for whoever does it next, who
may not have been there when it was set up.

## What the apps do with these files

The Flex apps (the player, and the server inside it) download `ffmpeg` and `ffprobe` after install. They do not ask
anyone "what is the latest": the Flex repository contains a **manifest**,
`crates/flex-ffmpeg-binary/ffmpeg-manifest.json`, with one entry per platform: exact URL, version, SHA-256, size.
The app downloads that URL, checks the SHA-256, extracts it, runs `-version` on both programs, and only then
replaces what it had. A file that differs by one byte, or does not run, is never installed.

So **a release here does nothing until the manifest in the Flex repository points at it.** And a release here must
never change after it has been pointed at: users' apps and CI both check the hash.

| Platform in the manifest | What it points at | Who builds it |
| --- | --- | --- |
| `macos-aarch64`, `macos-x86_64` | `ffmpeg-<version>-r<N>`: one universal binary, **LGPL**, VideoToolbox, no software x264/x265 | We do (Flex repo, workflow `ffmpeg-helper-build.yml`) |
| `windows-x86_64`, `windows-aarch64`, `linux-x86_64`, `linux-aarch64` | `ffmpeg-<version>-btbn-<date>`: unmodified copy of [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds), **GPL** | BtbN |

The Mac build is also bundled inside the Mac App Store, Microsoft Store and Play apps (pinned by
`scripts/ci/ffmpeg-helper.lock` in the Flex repository). Same bytes, a different route.

## Rules that keep it safe

1. **One tag per build, never edited.** Do not replace, rename or re-upload an asset of a release that a manifest
   points at. A fix is a new tag (`-r2`, or a new date).
2. **Never delete an old release** while any shipped app version may still point at it. Old app versions carry their
   manifest. Deleting a release breaks their download.
3. **Mirrors are byte-for-byte.** For BtbN builds, take the files from a dated release (`autobuild-YYYY-MM-DD-HH-MM`,
   never `latest`, which moves), and check each one against BtbN's `checksums.sha256` before and after the upload.
4. **Licence duties travel with the file.** Every release says what it is, what licence it is under and where the
   source is. The Mac build's `BUILDINFO.txt` lists the exact source tarballs and hashes it was built from; the
   build scripts are attached to the release as `build-scripts.tar.gz`. A GPL mirror names the BtbN release and the
   FFmpeg commit.
5. **The repository must stay public.** The app has no login. (The Flex repository is private, which is why these
   files live here.)

## Publish a new Mac build

1. In the Flex repository, run the workflow **ffmpeg-helper-build** (it builds Mac universal, Windows x64 and arm64,
   runs the smoke test against `scripts/ci/ffmpeg-helper.components`, and prints the SHA-256 of each).
2. Download `ffmpeg-helper-macos-universal.tar.gz` from that run. Check `shasum -a 256` equals the printed value.
3. Create the release here with **that file name** and the build scripts:

   ```bash
   tar -czf build-scripts.tar.gz .github/workflows/ffmpeg-helper-build.yml scripts/ci/build-trimmed-ffmpeg.sh \
     scripts/ci/ffmpeg-helper-components.sh scripts/ci/ffmpeg-helper.components scripts/ci/ffmpeg-helper-smoke.sh   # run in the Flex repo
   gh release create ffmpeg-9.2-r1 --repo flex-movie/ffmpeg-builds \
     --title "ffmpeg 9.2 (Mac LGPL build, r1)" \
     --notes "Mac universal LGPL build of ffmpeg 9.2 with VideoToolbox. Sources: BUILDINFO.txt inside the archive. Build scripts: build-scripts.tar.gz." \
     ffmpeg-helper-macos-universal.tar.gz build-scripts.tar.gz
   ```

   Gotcha: `file#text` in `gh release create` sets a **label**, not the file name. The asset keeps the name on disk.
   Name the file before you upload it.
4. Wait until the release is **not a draft** (a big upload can take many minutes on a slow link) and download it from
   a logged-out browser or `curl -L` to prove it is public.
5. Update the Flex repository in one PR: `ffmpeg-manifest.json` (both Mac entries: version, URL, sha256,
   size_bytes), `scripts/ci/ffmpeg-helper.lock` (so the store apps bundle the same one), and
   `MINIMUM_FFMPEG_VERSION` in `crates/flex-ffmpeg-binary/src/constants.rs` plus `minimum_version` in the manifest
   only if you are raising the floor (a test keeps those two equal; raising it makes older installed copies be
   replaced on next start).
6. Run `cargo test -p flex-ffmpeg-binary`; its tests fail on a malformed hash, a rolling URL, an unpinned platform,
   or a pin below the minimum.

## Mirror a new BtbN build (Windows, Linux)

Do this when you need a newer FFmpeg or a fix, not on a schedule.

```bash
# 1. pick a dated release that has the version you want (n9.1, n9.2 ...)
gh release list --repo BtbN/FFmpeg-Builds --limit 10
TAG=autobuild-2026-12-06-12-40
gh release view $TAG --repo BtbN/FFmpeg-Builds --json assets --jq '.assets[].name' | grep -E 'n9\.1-.*(linux64|linuxarm64|win64|winarm64)-gpl-9\.1\.'

# 2. download the four "gpl" (not "gpl-shared", not "lgpl") archives and BtbN's checksums, and compare
gh release download $TAG --repo BtbN/FFmpeg-Builds --pattern 'ffmpeg-n9.1-*-gpl-9.1.*' --pattern checksums.sha256 --dir btbn
cd btbn && shasum -a 256 ffmpeg-n9.1-*  # each must equal its line in checksums.sha256

# 3. one release here, tag = ffmpeg-<version>-btbn-<date>
gh release create ffmpeg-9.1-btbn-2026-12-06 --repo flex-movie/ffmpeg-builds --title "ffmpeg <btbn version> (BtbN GPL mirror, <date>)" \
  --notes "Unmodified copy of BtbN/FFmpeg-Builds release $TAG ... (name the FFmpeg commit and link BtbN)" ffmpeg-n9.1-*-gpl-9.1.*
```

Then update the four entries in the Flex manifest (URL, sha256, size_bytes). The archives contain a top folder with
`bin/ffmpeg(.exe)` and `bin/ffprobe(.exe)`; the manifest's `ffmpeg_path` / `ffprobe_path` are `bin/...` and the
extractor matches by suffix.

## Speed: what to do when downloads are too slow

GitHub release downloads have no speed guarantee and are slow in some regions (measured at about 1 MB/s from
Tunisia). The sizes: Windows x64 205 MB, Windows arm64 145 MB, Linux 55 to 65 MB, Mac 39 MB. The design allows the
fix without changing anything above:

1. **A CDN in front** (Cloudflare R2 behind a domain such as `dl.flex.movie`, free egress). Upload the same files
   and the same names. In the manifest an entry gains a list of URLs: CDN first, GitHub second. The SHA-256 stays the
   same, so a mirror cannot weaken the check. Needs a code change in `crates/flex-ffmpeg-binary` (try the next URL
   when one fails) and a click list for the bucket and domain.
2. **Resume** an interrupted download (check what `flex-downloads` already does before adding it).
3. **A smaller Windows download.** Our own trimmed Windows build is about 20 MB, but it has no software x264/x265
   and no NVENC/QSV/AMF, only Media Foundation. That is a product decision (like the Mac, hardware encoders only), not
   an engineering one.

## Things that already went wrong

- The old Windows pin (`gyan.dev/.../ffmpeg-8.1.2-essentials_build.zip`) was removed upstream and returned 404. That
  is the reason files are mirrored and pinned by hash instead of resolved from the provider.
- BtbN keeps dated builds for about two weeks (month-ends longer). Their `latest` tag moves and has no stable URL.
- The Flex repository is private. A private release cannot be downloaded by an app.
- `gh release create` shows a draft until every asset has uploaded.

## Licence

Mac build: LGPL 2.1 or later, configured without `--enable-gpl` and `--enable-nonfree`. BtbN mirrors: GPL. FFmpeg
is a trademark of Fabrice Bellard; this repository is not affiliated with the FFmpeg project.
