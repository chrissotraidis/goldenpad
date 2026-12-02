# Status and known issues

A player-facing summary of what GoldenPad does today and what is still open.
[Status](STATUS.md), [Testing](TESTING.md) and [Technical debt](TECH_DEBT.md)
hold the full engineering record.

## Latest mobile release

GoldenPad 0.3.2 (build 18) is the current recipe release. It retains 0.2.1's easier build: PadMint (0.2.2 or newer) downloads the LLVM compiler for the game-code patches itself, so you no longer install Homebrew's `llvm` and `lld`, and the build no longer needs ripgrep. Earlier previews: [Preview 11 (build 12)](RELEASE_NOTES_0.1.0-preview.11.md). Their hardware test records are history, not new-version acceptance.

## Supported devices

GoldenPad has run on iPhones and iPads with A14, A15 and M2 chips. Devices with
an A12 chip or older, such as the 2018 iPad Pro, are not supported yet: an A12X
iPad Pro crashes on the first frame
([issue #9](https://github.com/chrissotraidis/goldenpad/issues/9)).

## Install status

| Option | Status | What to do |
|---|---|---|
| Local Simulator build | **Verified** | Build with the complete verifier in [Building](BUILDING.md), then run from Xcode or `simctl`. |
| Make your own with PadMint | **Available** | See [Get GoldenPad](../README.md#play-on-iphone-or-ipad). Releases hold the recipe and an app without game code. |
| Local iPhone/iPad build | **Preview 11, build 12** | Updated in place and accepted by the owner on physical iPad; saves/settings preserved. Controller-read, message-queue and invalid-video-region fixes. |
| App Store / TestFlight | **Not announced** | Store distribution requires separate rights, signing, review, and device acceptance. |

The mobile baseline was accepted through normal single-player gameplay on a
physical iPhone and iPad, including the editable touch layout and Xbox/MFi
controller path. Preview 9 retains the bounded in-app ROM importer, frozen
experimental multiplayer render repair, Preview 4 shared control mapping, and
Runway/Streets tank path while correcting player and guard automatic-fire
cadence. It also repairs Mac menu navigation and the iPad utility-menu hit
targets.
Longer thermal/route sweeps
and complete multiplayer acceptance remain open. This developer preview must
not be described as App Store-ready.

The Mac app is a separate alpha artifact, not part of the `.ipa` and not yet a
mobile-parity or notarized Mac release.

## What works

| Area | Current result |
|---|---|
| Native runtime | Statically recompiled game code runs as Apple ARM64; no JIT or emulator wrapper |
| Rendering | RT64 presents high-resolution Metal output on physical iPad hardware |
| Setup | Preview 9 imports the user's original NTSC-U retail dump from Files and converts it privately on device; no ROM image or extracted retail media is bundled |
| Gameplay | Original front end and live Dam/Facility gameplay render and accept normal input |
| Touch | Tuned GoldenPad move and relative-look zones plus aim, fire, action, weapon, duck, and Start controls; an optional second Fire button is available |
| Customization | Separate persisted iPhone/iPad layouts with per-control drag, resize, opacity and reset, plus look sensitivity, hold/toggle aim, and a default-off second Fire toggle |
| Controllers | `GCController` with accepted Player 1 movement, right-stick look, buttons, and automatic touch-overlay hiding |
| Multiplayer | Local split-screen rendering is experimental; online play is unsupported. A research-only LAN v3 build proved discovery/input ordering but failed closed on a globals-only physical desync at frame 30 |
| Audio | Native game PCM feeds `AVAudioEngine` through a bounded stereo ring |
| Saves | GoldenEye's 512-byte EEP4K active and backup files persist in Application Support |
| Display | Native N64, 2× and automatic high-resolution modes, 2× MSAA and N64 three-point filtering |
| macOS | Apple Silicon Alpha; Preview 9 adds automatic original-ROM import. Horizontal mouse sluggishness, edge-rendering and performance debt remain disclosed. |
| Legacy fallback | MGB64/Fast3D remains buildable as `GoldenPad Legacy` |

See [Status](STATUS.md) and [Testing](TESTING.md) for the evidence
ledger and remaining physical-device gates. [Technical debt and upstream
watch](TECH_DEBT.md) records when decompilation, MGB64, and renderer changes
are safe to evaluate or adopt. The focused two-player repair and deferred local/
online enhancements are tracked in the [multiplayer roadmap](MULTIPLAYER_ROADMAP.md).

## Current limitations

- Preview 9 retains Preview 5's native-60-Hz automatic player/guard firing
  cadence repair through
  one shared source-derived interval conversion. It does not change semi-auto
  classifications, first-shot behavior, damage, ammunition, or controls.
- Preview 4 replaced the separate movement adapter with one shared mapping that
  follows GoldenEye's active 1.1 through 1.4 control style. Physical iPad
  testing accepted normal movement, native left-stick Aim, and Runway tank
  controls. Preview 9 retains Preview 6's Mac mission-menu navigation repair
  and the tank mapping. The Mac reporter confirmed both in Preview 6 and closed
  the report
  ([issue #17](https://github.com/chrissotraidis/goldenpad/issues/17)).
- Devices with an A12 chip or older are not supported yet. A deterministic
  first-frame RT64/Metal crash is reported on an A12X iPad Pro, and no later
  build claims a fix ([issue #9](https://github.com/chrissotraidis/goldenpad/issues/9)).
- Preview 9 retains Preview 7's independent issue #19 correction, explicitly targeting
  every embedded Metal library at iOS 17. The diagnostic build passed on the
  affected iPhone 13 mini; the A12X first-draw crash remains separate.
- Multiplayer has a stable experimental render baseline, not final acceptance.
  Slight lighting flicker and real three/four-controller routing remain open.
- Peer-to-peer, LAN, internet, relay, and rollback multiplayer are not
  implemented.
- Preview 9 retains Preview 2's complete, package-audited in-app retail-ROM conversion.
  A clean physical-iPhone installation has reached the empty-container setup
  screen; fresh real-ROM import, wrong-ROM, cancellation and low-storage
  coverage remains open in the focused importer acceptance record.
- Some stage-specific geometry glitches remain to be captured precisely.
- Occasional audio static and multi-controller play remain open quality work.
- Settings/share presentation, controller disconnect-to-none, and mobile UI
  tracking still need explicit neutral-input transition coverage.
- The generated-input pipeline is not independently reproducible from the
  public repository; private retail-derived inputs are never distributed.
- The runtime keeps a second converted-ROM copy under Application Support. It
  remains private and package-audited out of releases, but backup-exclusion and
  explicit file-protection attributes still need to match the Documents copy.
- This source-available developer preview is not an official or commercially
  licensed GoldenEye distribution.

## Mac alpha and Legacy fallback

The same runtime now has a native Apple-Silicon `GoldenPad.app` in alpha. It
reaches authentic gameplay, but its mouse/keyboard experience and performance
are still platform-specific, and a thin blue strip remains at the far-right
render edge. Preview 9 retains Preview 6's menu and keyboard/mouse controls,
including the known sluggish horizontal mouse turning. Those controls received
hands-on acceptance; performance depth and renderer parity remain open. See the
[Mac feasibility and implementation record](MACOS_NATIVE_FEASIBILITY_2026-08-21.md)
and [Technical Debt](TECH_DEBT.md) before treating it as release parity.

The primary RT64 build reaches the original title sequence, menus and multiple
missions on a physical iPad with native audio, the tuned GoldenPad touch layout
and Xbox/MFi controller support. The earlier MGB64/Fast3D app is retained as
`GoldenPad Legacy` for regression comparison and fallback only; it is no longer
the primary development version.

## Performance diagnostics

iPhone/iPad Preview 10
adds bounded performance logs and a GitHub-first Report a Problem flow inspired
by SunPad. See the [measurement guide](PERFORMANCE_DIAGNOSTICS.md) for CPU/GPU,
wait, texture, thermal and audio context, and the [qualification record](DIAGNOSTICS_VALIDATION.md).
This is a diagnostics update, not a confirmed frame-rate or A12X crash fix.
The Mac implementation is merged in source; the published Mac package remains Preview 9.
