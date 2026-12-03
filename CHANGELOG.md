# Changelog

Releases are published under [Releases](https://github.com/negroISO/doax3-fortune-pc/releases). Each entry lists the host build, the source commit, what changed and the commits it contains. Game data is never included in a release.

## Current main after the 2026-12-02.5 releases

Release updates:

- [Native Windows candidate — 2026-12-03.1](https://github.com/negroISO/doax3-fortune-pc/releases/tag/windows-native-2026.12.03.1)
- [Native Steam Deck candidate — 2026-12-03.1](https://github.com/negroISO/doax3-fortune-pc/releases/tag/steamdeck-native-2026.12.03.1)
- [Native Windows candidate — 2026-12-02.1](https://github.com/negroISO/doax3-fortune-pc/releases/tag/windows-native-2026.12.02.1)
- [Native Windows candidate — 2026-12-02.5](https://github.com/negroISO/doax3-fortune-pc/releases/tag/windows-native-2026.12.02.5)
- [Native Steam Deck candidate — 2026-12-02.5](https://github.com/negroISO/doax3-fortune-pc/releases/tag/steamdeck-native-2026.12.02.5)

- **Audio.** NGS2 output-port volume changes are now ramped across the render
  grain instead of stepping from one sample to the next. This targets the click
  and hold-to-adjust crackle in [issue #7](https://github.com/negroISO/doax3-fortune-pc/issues/7).
- **Levels.** The default PCM and ATRAC9 makeup gain is reduced from 1.5 to
  1.25 (about +1.9 dB), lowering overall game loudness without changing the
  in-game Voice/SFX/Music balance.
- **Tests.** The Windows DMA-barrier fixture no longer redefines runtime
  symbols already supplied by the shared GPU test stubs, so the full C/C++ and
  Python test suite builds and runs again.
- **Audio.** `35b582f` honours waveform block repeat counts (including endless
  ambience loops), reapplies skip samples on every pass, and enables
  `THEORDER_NGS2_PARAMS=2` as a real log level. This targets the beach-ambience
  dropout in [issue #7](https://github.com/negroISO/doax3-fortune-pc/issues/7);
  it still needs a reporter retest.
- **Launchers.** Windows and native Linux launchers accept `--fps 30|60|0` and
  `--flip-rate 0|1`, making the 60 FPS route visible instead of requiring manual
  environment edits. The Linux launcher selects the bundled SDL3 PulseAudio
  backend by default (PipeWire compatibility) and accepts `--audio-driver` as
  an override.
- **Diagnostics.** Audio stream failures are counted in the end-of-run report
  and written to stdout as well as stderr.
- **Linux build.** The NGS2 parameter log no longer depends on GCC-rejected
  type-punning, so the native package builds with `-Werror`.
- **Linux package.** `share/patches.bin` now contains the required 24-byte
  `G3PATCH2` header instead of an empty file.
- **NGS2 state.** `sceNgs2VoiceGetState` now fills 48-byte state requests as
  well as 56-byte requests.
- **Standard sampler state.** Rack `0x1000` now uses the documented 48-byte
  sampler layout: flags, envelope, peak, decoded samples, decoded bytes, user
  data, and waveform address.
- **Standard sampler parameters.** The runtime now accepts the standard
  sampler setup, waveform-block, exit-loop, and related parameter IDs
  (`0x10000000`–`0x10000005`) in addition to the custom sampler IDs
  (`0x40010000`–`0x40010005`). This targets game dumps that use the standard
  sampler rack rather than the custom sampler rack.

## Native Steam Deck candidate — 2026-12-02

Release [steamdeck-native-2026.12.02](https://github.com/negroISO/doax3-fortune-pc/releases/tag/steamdeck-native-2026.12.02) · source [75ed1b7](https://github.com/negroISO/doax3-fortune-pc/tree/75ed1b7c0cde73f91e55b3132bb4eb751efc16fb) · host `theorder-probe` (Linux x86-64)

The 2026-12-01 package rebuilt with the audio routing fix (see the Windows candidate above); same layout, bundler and checks (verify-package.py, isolated Vulkan check, GLIBC ≤ 2.34, no build-machine paths). Linux audio was only exercised through the build machine's silent backend; the routing itself was validated on the Windows build.

## Native Steam Deck candidate — 2026-12-01

Release [steamdeck-native-2026.12.01](https://github.com/negroISO/doax3-fortune-pc/releases/tag/steamdeck-native-2026.12.01) · source [0ef6321](https://github.com/negroISO/doax3-fortune-pc/tree/0ef632119becc5eb99df217e7050d598e926eb23) · host `theorder-probe` (Linux x86-64)

Linux native build of the current source, packaged with `source/packaging/steamdeck/bundle.py`: frozen launcher and installer, the stripped host and GPU library, and 71 bundled libraries with their SDK prefixes relocated to `/usr`. `share/source-version.json` in the package records the source revision and included fixes. Needs your own extracted base + 01.19 update and system modules.

Changes since the 2026-10-26 package:

- **Audio, mixer, controller motion and add-on logging** as in the Windows candidate above; the runtime code is shared and identical on both platforms.
- **Headless presentation.** `THEORDER_HEADLESS=1` renders to offscreen images through SDL's dummy video driver, so a display-less machine can run the game for smoke tests and frame-time measurements; `THEORDER_PAD_FILE` scripts the input.
- **Build.** The Linux build script refuses a GPU build tree configured without the path map, which had left absolute build-directory paths in the library's source-location strings; the bundler relocates SDK prefixes inside every bundled library and records the conda-pack version.
- **Validation.** `verify-package.py` and `check-isolated.sh` pass on the package: install to a path with spaces, frozen CPU/Tcl startup, desktop entry, archive integrity, GLIBC at most 2.34, and a Vulkan submit/readback with the build SDK hidden. The packaged host ran headless on a Linux build machine with a Pascal GPU: title scene at a stable 30.0 FPS with the cap and about 585 FPS uncapped, no faults. Not tested on Steam Deck hardware; Linux audio was only exercised through the machine's silent timer backend. Details: [docs/steamdeck-validation.json](docs/steamdeck-validation.json).

Commits: 25cd6bb audio: implement libSceNgs2 + libSceAudiodec (decoder + mixer) · 890ed05 content: log skipped add-ons · 04e6925 ngs2: fix log_lock self-deadlock in Audiodec create; DeleteDecoder NID · 0491fe0 ngs2: Audiodec Decode/Delete receive the ctrl pointer in arg2 · bdab955 pad: implement motion sensor (SDL gyro + accelerometer) for scePad · 92db607 ngs2: honor per-port volume, return the stored matrix, add param diagnostics (#7) · 6ce9936 docs: describe audio, add-on logging and motion sensor changes · 9016e1f gpu: THEORDER_HEADLESS=1 renders to offscreen images without a window · fe4c267 packaging: record the audio, motion and headless fixes in the Steam Deck package manifest · ce6cab6 packaging: refuse a GPU build tree configured without the path map · 0ef6321 Source hygiene: drop tool-name references from the notes, the FSR patch trailer and the ignore list

After the package: 90e53e2 gpu: THEORDER_HEADLESS_DUMP captures presented frames offscreen (creating `<dir>/trigger` writes `<dir>/frame_<n>.bmp`; shows which scene a scripted headless run reached). Build-host tooling only.

## Native Windows candidate — 2026-12-02

Release [windows-native-2026.12.02](https://github.com/negroISO/doax3-fortune-pc/releases/tag/windows-native-2026.12.02) · source [766a3fc](https://github.com/negroISO/doax3-fortune-pc/tree/766a3fc) · host `doax3-fortune.exe`

Same package layout as the 2026-12-01 candidate (prebuilt host, repository source, portable launch tools, MSYS2 CLANG64 runtime DLLs with `SOURCES.txt`), rebuilt with the audio routing fix.

- **Audio routing.** Every sampler voice is routed through its seven output ports like NGS2: port volume × level matrix into the patched bus (submixer, reverb, mastering) or the system mix, busses in dependency order, only the ports the rack has. The previous mixer kept one matrix per voice, multiplied all port volumes together and copied unbound ports to the output at full volume, which is why the Voice and Music sliders did nothing, matrices for different ports overwrote each other (crackles) and several voices came out several times too loud ([Fortune issue #7](https://github.com/negroISO/doax3-fortune-pc/issues/7)).
- **Levels.** Flat +3.5 dB makeup on the game's own gain structure (`THEORDER_NGS2_PCM_GAIN` / `THEORDER_NGS2_AT9_GAIN`, default 1.5) instead of ×3 / ×0.5; a headless scripted run through title and menus peaks at −11 dBFS with no clipping.
- **Diagnostics.** `THEORDER_NGS2_PARAMS=1` logs volume, matrix, port-matrix and patch writes in full; `=2` adds per-grain level and routing lines and lifts the block log bound. `GetPortInfo`/`GetMatrixInfo` return the stored values.
- Still open: beach ambience dropping out after a while (needs a `THEORDER_NGS2_PARAMS=2` log from the moment it stops); quieter voices during beach activities (please confirm with this build).

Commits: cb8933c ngs2: log port matrices, patches, callbacks and unbounded stream blocks · 766a3fc ngs2: route voices through their output ports (volume, matrix, patch) like NGS2

## Native Windows candidate — 2026-12-01

Release [windows-native-2026.12.01](https://github.com/negroISO/doax3-fortune-pc/releases/tag/windows-native-2026.12.01) · source [beac7c4](https://github.com/negroISO/doax3-fortune-pc/tree/beac7c47de5b9f6e37496ce2387af7dcfbc12cb6) · host `doax3-fortune.exe`

Prebuilt Windows x64 host with the repository source, the portable launch tools and the 99 MSYS2 CLANG64 runtime DLLs it imports (`SOURCES.txt` in the archive lists each with package, version, license and upstream). Built with `tools/Package-Windows.py`. Needs Python 3.11+, a Vulkan driver and your own extracted base + 01.19 update and system modules.

Changes since the 2026-10-26 snapshot:

- **Audio.** libSceNgs2 and libSceAudiodec are implemented: ATRAC9 decoding and sampler-voice mixing feed the audio render buffers, so menu effects, voices and streamed music reach `sceAudioOutOutput`. Verified on the title, main menu and island scenes.
- **Audio mixer.** Per-port volume gains apply to every voice and the volume matrix is returned to the game; `THEORDER_NGS2_PARAMS=1` logs volume/matrix changes, queued blocks and stream progress. The voice-volume and ambience reports in [#7](https://github.com/negroISO/doax3-fortune-pc/issues/7) are still open.
- **Controller.** SDL3 gyroscope and accelerometer data drives the `scePad` motion fields (orientation integrated from the gyro, acceleration in g, angular velocity in rad/s, clamped to the console limits; enable, reset, deadband and tilt-correction calls implemented; sensor streams restart on reconnect). Needs a DualShock 4 or DualSense; not yet verified on hardware.
- **Add-on content.** Folders the scanner skips are logged with the reason (category, content id, duplicate label).
- **Tools.** `tools/Package-Windows.py` builds the release archive from the tracked tree, the host and its DLL closure, and refuses any game, save or cache payload.

Game speed at a 60 FPS presentation is unverified, so the launcher stays at 30 FPS.

Commits: 25cd6bb audio: implement libSceNgs2 + libSceAudiodec (decoder + mixer) · 890ed05 content: log skipped add-ons · 04e6925 ngs2: fix log_lock self-deadlock in Audiodec create; DeleteDecoder NID · 0491fe0 ngs2: Audiodec Decode/Delete receive the ctrl pointer in arg2 · bdab955 pad: implement motion sensor (SDL gyro + accelerometer) for scePad · 6ce9936 docs: describe audio, add-on logging and motion sensor changes · 92db607 ngs2: honor per-port volume, return the stored matrix, add param diagnostics (#7) · 05226ee tools: add Package-Windows.py · 21e6dcd tools: match payload scan on file names and directory segments · beac7c4 tools: derive the release asset prefix and adapters from the profile and host directory

## Native Steam Deck candidate — 2026-10-26

Release [steamdeck-native-2026.10.26](https://github.com/negroISO/doax3-fortune-pc/releases/tag/steamdeck-native-2026.10.26) · source [3da97af](https://github.com/negroISO/doax3-fortune-pc/tree/3da97af40051fdda8f7f79ffc848359c127a512a)

Linux native build with the async shader retention/permutation, opaque-draw pool-freeze, profiler submission and lighting-clear fixes, plus the desktop installer that adds the game to Steam. Audio was not implemented in that snapshot. See the release notes and [docs/steamdeck.md](docs/steamdeck.md).
