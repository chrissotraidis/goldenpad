# GoldenPad

<p align="center">
  <img src="Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" width="128" height="128" alt="GoldenPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 17+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-17%2B-0A84FF?logo=apple">
  <img alt="Apple Silicon macOS alpha" src="https://img.shields.io/badge/macOS-Apple%20Silicon%20Alpha-8E8E93?logo=apple">
  <img alt="RT64 on Metal" src="https://img.shields.io/badge/renderer-RT64%20on%20Metal-5E5CE6">
  <img alt="Statically recompiled game code" src="https://img.shields.io/badge/game%20code-static%20recompilation-FF9F0A">
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build GoldenPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the GoldenPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**GoldenEye 007 on iPhone and iPad, running statically recompiled game code as native ARM64 with Metal rendering.**
GoldenPad brings touch controls, Xbox and MFi controller support, saves, audio
and on-device ROM import to GoldenEye 007. Supply your own original US copy of
the game.

GoldenPad builds on [GoldenEye64Recomp](https://github.com/cblock85/GoldenEye64Recomp),
which uses [N64Recomp](https://github.com/N64Recomp/N64Recomp) to turn the
game's code into native code, with
[N64ModernRuntime](https://github.com/N64Recomp/N64ModernRuntime) and the
[RT64](https://github.com/rt64/rt64) renderer on Metal. GoldenPad provides the
Apple host, touch and controller integration and Metal presentation. Its
dependency changes live in pinned [maintained source forks](docs/SOURCE_MAINTENANCE.md).
A native Apple Silicon Mac app is in alpha, and the earlier MGB64/Fast3D app
stays buildable as `GoldenPad Legacy` for comparison. See
[Legal and provenance](docs/LEGAL.md) for the game-code and dependency-license
boundaries.

> **Development boundary:** generated AOT source and retail-derived data are
> never committed. Releases publish the build recipe and an app without game
> code. Everyone builds their own app from their own ROM with PadMint. No
> official, commercial, or App Store clearance is claimed.

> [!NOTE]
> **AI disclosure:** GoldenPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns GoldenPad's workflow, not the authorship of its upstream projects.

<a id="play-on-iphone-or-ipad"></a>
## Get GoldenPad

Releases publish no playable app, because GoldenPad contains code translated
from the game. [PadMint](https://github.com/chrissotraidis/padmint) makes your
own copy from your own ROM.

You need:

- an iPhone or iPad on iOS/iPadOS 17 or later. GoldenPad has run on A14, A15
  and M2 chips. A12 chips and older, such as the 2018 iPad Pro, are not
  supported yet ([issue #9](https://github.com/chrissotraidis/goldenpad/issues/9)).
- your own original US GoldenEye 007 Nintendo 64 ROM as `.z64`, `.v64`, `.n64` or
  `.rom`. No jailbreak or JIT is required. Don't look for a TLB-free ROM: the
  app prepares that copy itself on the device.
- an Apple Silicon Mac with Xcode, or a Windows 11 PC (experimental, below).
- AltStore Classic, SideStore or Sideloadly.

On a Mac, run once in Terminal:

```sh
xcodebuild -downloadComponent MetalToolchain
brew install cmake ninja xdelta sdl2
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose GoldenPad and pick your ROM. PadMint builds GoldenPad from this
   repository's [latest release](https://github.com/chrissotraidis/goldenpad/releases/latest)
   and saves an unsigned IPA in your Downloads folder.
3. Install the IPA with your sideloading tool. Open GoldenPad and choose the
   same ROM from Files. GoldenPad checks it, prepares its private copy and
   starts the game.

The IPA contains code translated from your ROM. Keep it for yourself and never
share it.

**Updating:** install the new copy over the old one with the same tool and
Apple ID, and your saves stay. Don't delete the app to update, because uninstalling
can remove its prepared game copy, saves and settings. With a free Apple ID,
AltStore Classic apps need a refresh every seven days and count toward Apple's
three-active-app limit.

**No Mac? (experimental)** PadMint 0.5.27 or newer builds GoldenPad for iPhone
or iPad on Windows 11 (x64 or ARM64) with Visual Studio 2022 Build Tools
(**Desktop development with C++**). PadMint adds the game code it builds on your
PC to the game-free app attached to the release, and nothing of yours is
uploaded. Builds pass on Windows 11 ARM64, but a Windows-built copy hasn't been
played on a device yet. GitHub's Mac can't build GoldenPad, because that would
mean uploading your game file. See the [Windows module](docs/WINDOWS_MODULE.md).

**On Linux (experimental).** PadMint 0.5.34 or newer builds GoldenPad for iPhone or iPad on Linux (x64 or ARM64) the same way, from your own GoldenEye 007 (US) ROM. Install a C++ compiler first (`sudo apt install build-essential`, or `sudo dnf install gcc-c++`); PadMint checks for it, and for the libxml2 library its linker needs, before downloading anything. On 8 November PadMint 0.5.34 built it from the v0.3.0 release on Debian 12 ARM64 (24 s) and x86-64 (56 s, under Rosetta), in clean containers on a Mac; a Linux-built copy has not yet been played on a device. Installing the IPA still needs a Windows PC or Mac, because Sideloadly has no Linux version.

**Mac app:** the native Apple Silicon `GoldenPad.app` is an alpha that reaches
gameplay with keyboard and mouse. PadMint doesn't make it yet. It builds from
source ([Mac alpha build](docs/BUILDING.md#native-apple-silicon-mac-alpha)).

First launch, the supported ROM, controls, settings and troubleshooting are in
the [player guide](docs/PLAYER_GUIDE.md).

## Current status

GoldenPad 0.3.2 is the current release. When a controller has hidden the touch
controls, **Show Touch Controls** at the top of the ⋯ menu brings them back as
Player 1 beside the controller. **Settings → Controller → Auto-hide Touch
Controls with Controller** turns hiding back on. This fix has not been checked
with a physical controller or on an iPad connected to a TV yet. Its release
checks were builds and tests on a Mac.

The mobile baseline passed normal single-player gameplay on a physical iPhone
and iPad, including the editable touch layout and Xbox/MFi controllers. The
original front end, saves and missions run with native audio and RT64 at
Native N64, 2× or automatic high resolution.

Still open:

- Local split-screen multiplayer is experimental. Slight lighting flicker and
  real Player 3/4 controller routing remain open. LAN and online play are not
  implemented.
- A12 and older devices crash on the first frame.
- Some stage-specific geometry glitches and occasional audio static.
- Longer thermal and route sweeps.
- The Mac alpha turns slowly with horizontal mouse movement, shows a thin blue
  strip at the right edge and needs more performance work.

There is no App Store or TestFlight build. See
[status and known issues](docs/KNOWN_ISSUES.md), [testing](docs/TESTING.md),
[technical debt](docs/TECH_DEBT.md) and the
[multiplayer roadmap](docs/MULTIPLAYER_ROADMAP.md).

## Frequently asked questions

<details>
<summary><strong>Does this repository contain GoldenEye 007?</strong></summary>

No. It contains the Apple integration code, maintained patches, build scripts
and documentation. You supply your own legally acquired supported retail dump.
Don't open issues asking for game data or download links.

</details>

<details>
<summary><strong>Is GoldenPad an N64 emulator?</strong></summary>

No. Statically recompiled GoldenEye code runs as a native Apple ARM64
application, and RT64 renders through Metal. Another N64 game or GoldenEye
revision can't be substituted. The separate MGB64/Fast3D app is kept only as
the deprecated `GoldenPad Legacy` fallback.

</details>

<details>
<summary><strong>Where is the IPA?</strong></summary>

There is no public playable IPA. The app contains code translated from the
game, so PadMint builds your own from your ROM. See
[Get GoldenPad](#play-on-iphone-or-ipad).

</details>

<details>
<summary><strong>Do I need JIT or a TLB-free ROM?</strong></summary>

No. GoldenPad's game code is compiled ahead of time, so it doesn't need JIT.
The app accepts the supported original US retail dump and creates the required
TLB-free copy privately on the device. Manual conversion applies only to iOS
Preview 1 and Mac Preview 7 ([historical steps](docs/PLAYER_GUIDE.md#historical-manual-rom-conversion)).

</details>

<details>
<summary><strong>Why will the IPA not install through AltStore PAL?</strong></summary>

AltStore PAL is a separate notarized marketplace channel and can't install an
arbitrary unsigned IPA. Use AltStore Classic with AltServer on a Mac or Windows
computer, SideStore or Sideloadly.

</details>

<details>
<summary><strong>How do the controls work?</strong></summary>

The touch layout has MOVE, a relative LOOK swipe area, FIRE, AIM, ACTION,
WEAPON, DUCK and START. **••• → Edit Touch Controls** lets you drag, resize and
fade each control, with separate iPhone and iPad layouts. Touch Controls
settings add look sensitivity, Hold or Toggle aim and an optional left-side
Fire button. The first Xbox/MFi controller plays as Player 1 and hides the
touch overlay. See the [player guide](docs/PLAYER_GUIDE.md#touch-controls) and
the [control contract](docs/CONTROLS.md).

</details>

<details>
<summary><strong>Do the high-resolution settings make the game run faster?</strong></summary>

No. Native N64, 2× and Automatic high resolution change render quality, and
game speed stays the same. Higher internal resolution and 2× anti-aliasing can
cost performance. Changes apply after fully quitting and reopening GoldenPad.

</details>

<details>
<summary><strong>Is this legally cleared for the App Store?</strong></summary>

No claim of official, commercial, or App Store clearance is made. User-supplied
retail data keeps ROM media out of the repository and IPA, but it does not erase
the separate rights questions around reconstructed game code. Read the
[Legal and provenance policy](docs/LEGAL.md).

</details>

<details>
<summary><strong>What is the licensing status?</strong></summary>

GoldenPad's own code is released under the [GNU GPL v3](LICENSE). MGB64-authored
port code and third-party libraries keep their respective licenses.
Reconstructed original-game code remains subject to the rights boundary
described in [Source licenses](docs/SOURCE_LICENSES.md) and
[Legal](docs/LEGAL.md). Do not infer commercial or redistribution rights from
the repository being publicly readable.

</details>

## Report a problem

Open **••• → Report a Problem**, describe what happened and where, and choose
**Report on GitHub**. GoldenPad adds device and build details and recent
performance context to a draft you review and submit. **Share Diagnostic
Report** in the same screen saves detailed logs to attach after you review
them. Export before restarting if the current session shows the problem.

In a [GitHub issue](https://github.com/chrissotraidis/goldenpad/issues), include
your device and OS version, the GoldenPad version and build, your sideloading
method and its exact error if installing failed, the screen or action where
things stopped, the full on-screen error, and the ROM extension and region.
The [troubleshooting checklist](docs/PLAYER_GUIDE.md#if-it-does-not-work) covers
common install and ROM problems. Report security issues as described in
[Security](SECURITY.md).

Never attach or link the ROM, generated game data, saves, Apple ID credentials,
certificates, or provisioning profiles.

## Build and contribute

Development uses an Apple Silicon Mac with Xcode, CMake, Ninja and Git. PadMint
runs the same one-command build you can run yourself:

```sh
scripts/build-personal-ipa.sh --rom "/path/to/your/GoldenEye 007 (US).z64" \
  --output "$PWD/build-personal/GoldenPad-personal.ipa"
```

Generated game code and ROM-derived files stay under ignored build folders and
are never committed.

[Build instructions](docs/BUILDING.md) · [Source maintenance](docs/SOURCE_MAINTENANCE.md) ·
[Contribution guidelines](CONTRIBUTING.md) · [Architecture and project map](docs/ARCHITECTURE.md) ·
[Release checklist](docs/RELEASE_CHECKLIST.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for GoldenPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup, building with PadMint and installing, share how it
runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/goldenpad/issues)
with your device, its OS version and the steps that led to it.

## License

GoldenPad's own code is released under the [GNU GPL v3](LICENSE). GoldenPad
builds on GoldenEye64Recomp, N64Recomp, N64ModernRuntime, RT64, MGB64, the
GoldenEye decompilation community, Metal support work, and their contributors.
Each upstream component retains its own copyright and license. See
[Source licenses](docs/SOURCE_LICENSES.md) and [Legal](docs/LEGAL.md).

## Legal

GoldenPad is an unofficial preservation and research project. It is not
affiliated with or endorsed by Nintendo, Rare, Microsoft, MGM, Danjaq, EON
Productions, or any other rights holder. GoldenEye 007 and all related names,
characters, imagery, and game content belong to their respective owners.

No ROM, extracted game media, leaked XBLA material, or proprietary
matching-target SDK implementation source is included here.
