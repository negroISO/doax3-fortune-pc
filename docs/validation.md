# Fortune validation

## Live graphics update, 2026-10-26

Both edition exports build on Windows with Clang 23.1.3 (RelWithDebInfo).
Both ABI 3 NVIDIA adapters build with MSVC. Graphics-settings persistence,
upscaler-support and scene-resolution tests pass in both exports. The portable
launcher's path/version/dependency check passes against the required merged
game data. Native 1080p/30 FPS is the first-run baseline; the saved graphics
choices are no longer overwritten by the NR shortcut or an unchanged diagnostic
preset file.

Windows smoke tests exercised DLAA/DLSS output changes and live NR model,
style, strength and pass controls. The latest shared-renderer Fortune run
completed its planned nine-minute boundary with exit 0 at 4K Quality output,
2560 x 1440 scene rendering and three NR passes. It reached hotel/casino scenes;
this is not a new pool water-entry or whole-game regression pass. Saved settings
and runtime logs also confirm live menu changes without restarting the game.

Validation-layer retesting cleared the motion-varying component-limit and
sRGB image-view usage errors found during development. It still reports
startup swapchain write-after-present hazards and buffer barriers inside dynamic
rendering. Those diagnostics remain unresolved. An earlier, pre-fix high-resolution
transition lost the device; later bounded runs did not reproduce it. High-resolution
and multi-pass modes remain experimental, without a new performance guarantee.
The older gameplay measurements below do not benchmark these new modes.

The shader interface/cache version changed, so incompatible entries compile
again once. These checks cover Windows; the native Linux/Steam Deck release
has not been rebuilt or validated with this graphics update.

## Clean repository export checks, 2026-10-26

The host and optional two-DLL bridge both build from this clean source export.
The portable preparation command reproduces the original edition's linked-image
hash. Normal and NR root CMD launchers each complete a12-second startup with
exit0 using a separate new user directory. These short checks are startup tests,
not new full-scene/NR-quality benchmarks; no successful neural evaluation is
claimed from them. The staged-file audit covers payload exclusions, source
completeness, secret patterns and local README/image links.
See [export-validation.json](export-validation.json) for recorded hashes/checks.

## Earlier gameplay evidence

Recorded2026-10-26, Windows x64, RTX 5090 / driver621.1,1920×1080,30 FPS cap,
60 Hz vblank, async shaders; optional NR without frame generation.
All tests used private saves/cache copies.

- Actual Poolside camera lean/water-entry freeze fixed: fill the reserved opaque
  draw PM4 packet instead of returning success with stale command memory.
- Profiling deadlock fixed by deferring unsubmitted timestamp results.
- Profiling-related black pool scene fixed by excluding DOAX3 lighting from
  inherited1886 float/additive clear heuristics.
- Cold NR and native pool routes render and progress through hotel/save return.
- Roulette/blackjack/poker rounds; beach-flags result/XP; butt-battle and tug
  returns; hopping jumps/falls/retries; volleyball play/pause/resume/forfeit;
  complete rock climb/finish animation/Day4 map return; shops/hotel/day changes.
- All 73 installed DLC labels opened.278 unique SPIR-V modules validate with
  zero failures across 6427 stable captured/cache files.
- Warm run reads 338 metas/restores 254 pipeline binaries with 0 compilation,
  rejection or cache errors at startup. New permutations still compile on demand.

| Window | Mean FPS |p99 interval|Longest|
|---|---:|---:|---:|
|Pool/hotel NR|29.971|34.264ms|99.968ms|
|Pool/hotel native|29.971|34.322ms|133.495ms|
|Beach Flags/result|29.983|34.275ms|66.559ms|
|Butt Battle/result/return|29.978|34.253ms|99.445ms|
|Tug-of-War/return|30.000|34.331ms|34.838ms|
|Rock Climbing QTE gameplay|30.000|34.339ms|35.174ms|

These measure completed guest flips with diagnostic overhead and transitions.
The pool NR+motion/depth scope was~3.45 GPU ms/frame. Finite guides and valid
SPIR-V are necessary checks, not proof of visual correctness in every scene.

The longest activity run completed 3600s normally at its planned test boundary.
The final completed climbing run was closed normally only after map return.
No malformed-PM4 capture occurred in the corrected routes. Early6-second
test10 and pre-fix/invalid diagnostic runs are excluded from gameplay passes.

Unverified/incomplete: full scored volleyball; successful full/partner hopping;
best-time climbing score/payout; every DLC outfit/Photo Paradise/map/character/
angle; complete geometry streamout/COPY_DATA/splash fidelity; every audio
voice/effect path (title, main menu and island audio were verified after the
libSceNgs2/libSceAudiodec implementation; the per-port routing behind the volume
sliders was checked with a headless level run, not by ear; current main also
honours looping waveform blocks for beach ambience, but that fix still needs a
user retest from issue #7); controller motion on motion-capable
hardware; game speed at a 60 FPS presentation; actual Steam Deck gameplay.

The screenshots in this repository are selected original captures from these
tests. Full raw logs, private saves, linked guest images, dumps and caches are
retained locally and intentionally excluded from Git.
