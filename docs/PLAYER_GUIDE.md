# Playing GoldenPad

This guide holds the player detail behind the [README](../README.md): setup,
controls, settings and troubleshooting. Version names mark the preview that
introduced a behavior.

<p align="center">
  <img src="images/goldenpad-rt64-bunker-ipad.jpg" width="960" alt="GoldenPad RT64 gameplay on a physical iPad in the Bunker mission">
</p>
<p align="center"><em>Native RT64/Metal gameplay on a physical iPad Pro.</em></p>

## Free Apple ID limits and updates

Apps signed through AltStore Classic with a free Apple ID normally need to be
refreshed every seven days and count toward Apple's three-active-app limit.
AltStore documents the current limits and refresh process in its
[Getting Started guide](https://faq.altstore.io/altstore-classic/your-altstore).
Install future GoldenPad updates through the same sideloading setup. Do not
delete the app merely to update it: uninstalling can remove its generated game
copy, saves, and settings.

## Supported game

| Game | Retail revision | Status |
|---|---|---|
| **GoldenEye 007** | Original US Nintendo 64 release | Supported after exact validation |
| Other regions or revisions | Any other dump | Rejected; not interchangeable with the supported build |
| GoldenEye XBLA | Leaked/unreleased Xbox 360 build | Prohibited and never used |

GoldenPad is a native integration of reconstructed N64 game code, not a general
emulator. Another N64 game or GoldenEye revision cannot be substituted.

## First launch

GoldenPad never downloads or bundles game data.

1. Sign and install the completed personal IPA made with PadMint by following
   [Get GoldenPad](../README.md#play-on-iphone-or-ipad).
2. Launch GoldenPad and choose your own supported original NTSC-U retail ROM
   from Files. The importer accepts `.z64`, `.v64`, `.n64`, and `.rom` byte
   orders and validates the exact retail revision before conversion.
3. Keep GoldenPad open while it privately converts and verifies the runtime
   input. The original logos, front end, file selection and missions follow
   after the native runtime initializes.

The generated TLB-free runtime copy remains in GoldenPad's private Documents
container; the original file stays where you selected it. Neither file is in
the IPA, repository, release checksum, or diagnostics export. Removing the app
can remove its generated copy and saves, so preserve your original ROM and back
up important data before uninstalling.

### ROM import details

On first launch, choose your own original NTSC-U retail ROM from Files.
GoldenPad recognizes `.z64`, `.v64`, `.n64`, and `.rom` byte orders, performs
the required TLB-free transformation privately on the device, verifies the
exact output, and starts the native runtime automatically. A valid Preview 1
`GoldenEye_TLBFREE.z64` is reused unchanged during an in-place update. See the
[Preview 2 ROM import design and acceptance record](PREVIEW_2_ROM_IMPORT.md),
which Preview 9 retains unchanged.

**Mac Preview 9 imports the supported original NTSC-U ROM automatically.**
Choose your own `.z64`, `.v64`, `.n64`, or `.rom`; GoldenPad validates and prepares
its private runtime copy without blocking the interface. Already prepared inputs
remain supported, and failed imports preserve the existing valid stored file.
See [issue #25 implementation and validation](ISSUE_25_MAC_ROM_IMPORT.md).

### Historical manual ROM conversion

<details>
<summary><strong>Historical Mac Preview 7 and iOS Preview 1 manual setup</strong></summary>

> **iPhone/iPad Preview 2 through Preview 10 perform conversion automatically.**
> The older **Mac Preview 7 requires the conversion below**. After conversion,
> select the generated file with the Mac app's **Choose GoldenEye_TLBFREE.z64…**
> button. The IPA installation and Finder file-sharing steps apply only to iOS
> Preview 1.

GoldenPad does not include or download GoldenEye. Preview 1 expects a supported,
user-derived `GoldenEye_TLBFREE.z64` in the app's Documents folder. Use Finder
file sharing after installation to copy that file.

#### Create the required TLB-free file

Generate this file locally from your own legally acquired NTSC-U GoldenEye dump.
Do not download or request a converted ROM. Renaming a normal ROM does not work.

**Why is this necessary?** The statically recompiled runtime was built
around a modified ROM memory layout that keeps the original TLB-mapped game code
resident in Expansion Pak memory and stores the original compressed data segment
uncompressed in the layout expected by the recompiled code. The unmodified retail
ROM has a different layout, so Preview 1 and older Mac Preview 7 cannot read
it directly. This is a technical limitation of those builds, not a DRM check.
iPhone/iPad Preview 2 through Preview 10 perform the conversion inside GoldenPad.
Mac Preview 9 now does the same. Preview 1 and older Mac
Preview 7 still need the manual process below.

These commands require a big-endian `.z64` dump whose SHA-1 is
`abe01e4aeb033b6c0836819f549c791b26cfde83`. If your dump is `.v64` or `.n64`,
first convert its byte order to big-endian `.z64`, then verify the SHA-1:

```sh
shasum "/path/to/your/GoldenEye.z64"
```

On macOS, install `xdelta`, download the ROM-free conversion patch from the
exact [GoldenEye64Recomp revision used by GoldenPad](https://github.com/cblock85/GoldenEye64Recomp/tree/a787fe0d95e8278fcba5ba2d768fa6a606e75f55),
verify it, and apply it to your dump:

```sh
brew install xdelta

curl --fail --location --output vanilla_to_tlbfree.xdelta \
  https://raw.githubusercontent.com/cblock85/GoldenEye64Recomp/a787fe0d95e8278fcba5ba2d768fa6a606e75f55/vanilla_to_tlbfree.xdelta

echo "2942c16049c48a7bdb0ac0288bac21121847059f6f0b4e05343c0c1922a25b90  vanilla_to_tlbfree.xdelta" \
  | shasum -a 256 --check

xdelta3 -d -s "/path/to/your/GoldenEye.z64" \
  vanilla_to_tlbfree.xdelta \
  GoldenEye_TLBFREE.z64

shasum -a 256 GoldenEye_TLBFREE.z64
```

The generated file must report SHA-256
`7ec491ee3164851d0995e3e8ad19999df5e3028be6ba3729c4ac16c31a9c0959`.
The delta patch contains no complete ROM; conversion happens locally and the
retail input and generated output remain yours and must not be redistributed.

</details>

## Touch controls

GoldenPad defaults to its current touch template, combining the original
GoldenEye movement semantics with modern relative look:

| Control | Behavior |
|---|---|
| **MOVE** | Large left virtual stick; forward/back plus the active modern sidestep mapping |
| **LOOK** | Relative right-thumb swipe region; movement stops when the swipe stops |
| **FIRE** | N64 Z / primary fire |
| **AIM** | N64 R; Toggle by default, with Hold available |
| **ACTION** | Contextual N64 B for doors, use, and reload |
| **WEAPON** | N64 A weapon cycle / confirm |
| **DUCK** | C-down crouch |
| **START** | Start / watch and menus |

Open the three-dot menu and choose **Edit Touch Controls** to customize the
actual live overlay. The running game remains full size and the real three-dot
menu stays visible as a placement reference. The same editor is also available
through **Settings → Touch Controls**.

Touch Controls also contains:

- look sensitivity;
- Toggle or Hold aim behavior;
- **Add left-side Fire button**, which is off by default and adds a duplicate
  N64 Z control that can be moved, resized, and faded independently;
- the current iPhone or iPad touch layout.

Both Fire buttons publish the same action safely: if both are held, releasing
one keeps Fire active until the other is released.

Preview 4 completed the modern-semantics repair tracked in
[issue #8](https://github.com/chrissotraidis/goldenpad/issues/8): MOVE horizontal
sidesteps while LOOK horizontal turns. **Original N64 C-buttons** remains a
separate controller mode for the native layout. The accepted iPhone/iPad
placement profiles remain regression controls.

In edit mode, drag a control directly over the running game. The selected
control receives a yellow outline and the always-visible top slider resizes it
from 55–160%; the opacity slider adjusts that selected control from 20–100%.
**Reset** restores the current device-class defaults, **Cancel** discards the
draft, and **Done** saves it. Button labels stay on one line and scale down with
smaller controls. Phone and tablet layouts use separate persisted profiles.

The phone defaults are the physically accepted iPhone 14 layout: MOVE remains
inside the left edge, LOOK clears the action rail, and AIM/FIRE/ACTION plus
WEAPON/DUCK fit above the bottom edge at the established 72% opacity. LOOK
preserves GoldenPad's tuned relative swipe accumulation. iPad keeps its separate
accepted tablet profile.

## Controllers and multiplayer

The primary build automatically uses the first Xbox/MFi extended gamepad for
Player 1 and hides the touch overlay while it is connected. GoldenPad 0.3.2 adds **Show Touch Controls** at the top of the ⋯ menu: it brings the
overlay back as Player 1 beside the controller and turns **Settings → Controller →
Auto-hide Touch Controls with Controller** off until it is turned on again (it is
on by default). Movement, modern
right-stick look, aim, fire, action, weapon, crouch and Start are physically
accepted. **Settings → Controller → Right stick → Original N64 C-buttons**
restores GoldenEye's native C-left/C-right sidestep input, but replaces modern
analog right-stick look with the original C-button behavior. **Settings →
Controller → Button mapping** can reassign the face
buttons, bumpers, and triggers; sticks, D-pad, and Menu/Start retain their
standard roles. For hardware-limited testing, **Cheats & Testing → Two-player input
test** keeps the attached controller as Player 1 and exposes touch controls as
Player 2. Turning it off returns touch to normal play and keeps the controller
as Player 1. The
former multiplayer process crash and large split-screen corruption have
targeted repairs. A physical four-player render test kept all quadrants coherent
without the former black/checkerboard failure, but slight lighting flicker and
real Player 3/4 controller routing remain open. Treat multiplayer as an
experimental Preview 2 path, not a fully accepted feature.

The primary host does not yet support peer-to-peer or online multiplayer. It
binds one real controller; the additional ports above are diagnostics, not a
network or production four-controller layer. The staged local-ownership,
determinism, LAN, and internet gates are documented in the
[multiplayer roadmap](MULTIPLAYER_ROADMAP.md).

## Resolution and performance

Open the three-dot menu and choose **Settings** to select Native N64, 2× or
Automatic high resolution, plus 2× MSAA and N64 three-point filtering. These
settings are saved immediately and apply after quitting and reopening GoldenPad;
the active RT64 session is not rebuilt in place. They alter how the original
ROM assets are rendered; no HD texture pack is bundled. To restore the original
N64 look, select Native N64, disable both 2× anti-aliasing and three-point
filtering, then fully quit and reopen the app.

**Cheats & Testing → Unlock all missions** defaults to **Off** on a clean
install. It is a testing convenience only and any explicit user choice is
preserved during an in-place update.

## If it does not work

First identify the exact step that failed. Installation, ROM validation, and
the game runtime are separate stages with different fixes.

### The IPA will not install or open

- Confirm that you used **AltStore Classic with AltServer**, not AltStore PAL.
- Confirm that the device runs iOS/iPadOS 17 or later, Developer Mode is
  enabled, and the Apple ID profile is trusted when iOS requests it.
- With a free Apple ID, check the three-active-app limit and seven-day expiry in
  AltStore. Refresh or reinstall through the same AltStore setup rather than
  deleting GoldenPad.
- Record the complete AltStore or iOS error. If GoldenPad never launches, the
  failure happened before its ROM importer or game runtime ran.

### GoldenPad rejects the selected ROM

- Use your own original **US/NTSC-U GoldenEye 007** Nintendo 64 retail dump.
  PAL, Japanese, modified, overdumped, and other revisions are rejected.
- `.z64`, `.v64`, `.n64`, and `.rom` are accepted. Renaming another file or ROM
  does not change its contents and will not pass validation.
- Preview 9 performs the TLB-free conversion itself. Do not download, request,
  or manually create a TLB-free ROM for the current release.
- If GoldenPad cannot read a valid file from a cloud or third-party provider,
  copy it into **On My iPhone** or **On My iPad** in Files and try again.
  Keep enough free storage for GoldenPad's private prepared copy.

### Mac Alpha says the file is not the expected NTSC-U TLBFREE input

In the Mac app, choose your supported original NTSC-U dump. It performs conversion automatically.
Older Mac Preview 7 requires the manual conversion described in [Historical manual ROM conversion](#historical-manual-rom-conversion). Renaming a
file does not convert its contents.

If the verified output is still rejected, report the exact Mac Alpha version,
file size, and SHA-256 only; do not attach the ROM.

### The ROM is accepted but the game does not start

In Preview 10, open **••• → Report a Problem → Report on GitHub**. GoldenPad
adds device/build details and recent performance context to a draft you review
and submit. Use **Share Diagnostic Report** in the same screen to save detailed
logs and attach the reviewed file on GitHub. Export before restarting if the
current session contains the problem; previous logs are retained for one session.

When filing a [GitHub issue](https://github.com/chrissotraidis/goldenpad/issues),
include:

- iPhone or iPad model and iOS/iPadOS version;
- GoldenPad release and build number;
- sideloading method and its exact error, if installation failed;
- the precise screen or action where progress stopped;
- the complete on-screen GoldenPad error;
- the ROM extension and stated region/revision, plus a checksum if available;
  and
- GoldenPad's diagnostics text if the app ran far enough to create it.

Never attach or link the ROM, generated game data, saves, Apple ID credentials,
certificates, or provisioning profiles.

## Current screenshots

<table>
  <tr>
    <td width="50%"><img src="images/goldenpad-rt64-jungle-ipad.jpg" alt="GoldenPad RT64 gameplay in Jungle on a physical iPad"></td>
    <td width="50%"><img src="images/goldenpad-rt64-bunker-action-ipad.jpg" alt="GoldenPad RT64 combat in Bunker on a physical iPad"></td>
  </tr>
  <tr>
    <td align="center"><strong>Jungle</strong><br>Automatic high resolution with RT64 Metal.</td>
    <td align="center"><strong>Live gameplay</strong><br>Native ARM64 game code and controller input.</td>
  </tr>
  <tr>
    <td colspan="2"><img src="images/goldenpad-rt64-file-select-ipad.jpg" alt="GoldenEye file-select menu rendered by GoldenPad on a physical iPad"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><strong>Original front end</strong><br>GoldenEye menus, saves, missions, and gameplay run in the primary RT64 build.</td>
  </tr>
</table>

These captures were taken from the signed GoldenPad build on a physical iPad.
They illustrate rendering and controls. The ROM and extracted retail media used
to produce them are not distributed in the repository or app package; the app
includes statically recompiled game code.
