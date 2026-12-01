# Changelog

Releases are published under [Releases](https://github.com/negroISO/doax3-fortune-pc/releases). Each entry lists the host build, the source commit, what changed and the commits it contains. Game data is never included in a release.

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
