# BarrelPad

<p align="center">
  <img src="ios/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" width="128" height="128" alt="BarrelPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 15+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="Apple Silicon macOS source build" src="https://img.shields.io/badge/macOS-Apple%20Silicon%20source%20build-8E8E93?logo=apple">
  <img alt="WebGPU and Metal" src="https://img.shields.io/badge/renderer-WebGPU%20%2F%20Metal-5E5CE6">
  <img alt="Golden Balloon source port" src="https://img.shields.io/badge/game%20code-Golden%20Balloon%20source%20port-FF9F0A">
  <img alt="Physical iPhone and iPad tested" src="https://img.shields.io/badge/physical%20iPhone%20%2F%20iPad-tested-30D158">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build BarrelPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the BarrelPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Diddy Kong Racing on iPhone, iPad and Mac, through the Golden Balloon source port with WebGPU rendering on Metal.**
BarrelPad brings a racing-focused touch controller, editable phone and tablet
layouts, controller support and Files-based ROM discovery to Diddy Kong Racing.
Supply your own supported copy of the game.

BarrelPad packages the open-source [Golden Balloon](https://github.com/akratch/goldenballoon)
port of the [Diddy Kong Racing decompilation](https://github.com/davidsm64/diddy-kong-racing)
as a native Apple app, and adds iPhone and iPad lifecycle support. Its Apple
shell and grip layout follow patterns proven in
[SpaghettiPad](https://github.com/chrissotraidis/spaghettipad), with mappings
and controls specific to Diddy Kong Racing. This repository holds the Apple
integration, maintained host patches, build scripts and documentation. It
contains no Diddy Kong Racing ROM, extracted Nintendo or Rare assets, or
playable game archive. See the [ROM policy](docs/ROM_POLICY.md).

> [!NOTE]
> **AI disclosure:** BarrelPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns BarrelPad's workflow, not the authorship of its upstream projects.

<a id="get-started"></a>
## Get BarrelPad

Releases publish no app. BarrelPad is compiled from the Diddy Kong Racing
decompilation, so each release holds only a PadMint recipe and checksums, and
[PadMint](https://github.com/chrissotraidis/padmint) makes your own copy.

You need an Apple Silicon Mac with Xcode, [Homebrew](https://brew.sh), your own
supported Diddy Kong Racing ROM, and AltStore Classic, SideStore or Sideloadly.
Once, in Terminal:

```sh
brew install cmake ninja pkgconf
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose BarrelPad. PadMint builds it from this repository's
   [latest release](https://github.com/chrissotraidis/barrelpad/releases/latest)
   and saves an unsigned IPA in your Downloads folder.
3. Install the IPA with your sideloading tool, then add your ROM as described
   under [First launch](#first-launch).

Keep your build to yourself.

**No Mac?** You can build the iPhone and iPad app on GitHub's free Mac from
Windows, Linux or any computer with a web browser. Follow
[PadMint's GitHub Cloud Build steps](https://github.com/chrissotraidis/padmint#github-cloud-build-no-mac-needed).

**Updating:** run PadMint again for the newer release and install the new copy
over the old one with the same tool and Apple ID, and your saves stay.

**Mac:** PadMint makes the iPhone and iPad app. The desktop app builds from
source with `scripts/build-macos.sh` ([build guide](docs/BUILDING.md)).

### First launch

BarrelPad never downloads or bundles game data.

1. Launch BarrelPad once so iOS creates its Files-visible folder.
2. Open **Files → On My iPhone/iPad → BarrelPad**.
3. Copy a supported ROM into that folder as `diddy-kong-racing.v64`.
4. Return to BarrelPad. The app discovers the ROM and starts the native host.

The ROM, preferences, and saves remain inside the app container. They are
ignored by Git and rejected by the repository safety check. On a Mac, run
`scripts/run-macos.sh --rom "/absolute/path/to/your.v64"`.

## Current status

BarrelPad 0.2.3 (build 11) is the current release. On a TV or monitor
connected to an iPad, the game now comes up the right way up and fills the
screen, and music no longer drops out there. In November 2026 it was installed
over the previous build on an iPad Pro, with saves kept, and played on a
1280×720 TV with a controller.

Development builds have been signed, installed, launched and played on an
iPhone 14 and a 12.9-inch iPad Pro. Native landscape rendering, local ROM boot,
touch gameplay, editable controls, settings scrolling, save files and in-place
updates have been exercised on both.

| Area | Current result |
|---|---|
| Native app | Builds for Apple silicon macOS, iOS Simulator, and arm64 iPhone/iPad devices |
| Rendering | WebGPU through Metal, native widescreen landscape on iPhone and iPad, and PAL viewport and minimap alignment normalized for modern displays |
| Game setup | Files-visible, user-supplied ROM discovery and native game boot |
| Touch | Full racing controls, persisted visibility, presets, per-control movement and sizing |
| Controllers | SDL2 stable slots, stale-handle release, Player 1 reclaim after sleep or disconnect, and foreground reconciliation |
| Saves | EEPROM saves and in-place app updates preserving app-container data |

Still open:

- After some collisions with a closed Adventure door on iPad, the kart can stay
  turned sideways. Driving into water recovers it ([KART-01](docs/ISSUES.md#kart-01--sideways-orientation-after-a-closed-door-impact)).
- Physical Bluetooth, wired, natural-sleep, mapping and two-controller
  behavior.
- The European 1.1 ROM is supported by the host but hasn't been tested on a
  device in this repository.

There is no App Store or TestFlight build. See [target status](docs/STATUS.md),
the [evidence ledger](docs/EVIDENCE.md) and [known issues](docs/ISSUES.md).

## Frequently asked questions

<details>
<summary><strong>Where is the IPA?</strong></summary>

There is no public IPA. BarrelPad is compiled from the decompilation, so
PadMint builds your own on an Apple Silicon Mac or on GitHub's free Mac. See
[Get BarrelPad](#get-started).

</details>

<details>
<summary><strong>Does this repository include Diddy Kong Racing?</strong></summary>

No. You must provide your own legally acquired supported ROM. Do not open
issues requesting game data, extracted assets, or download links.

</details>

<details>
<summary><strong>Which ROM do I need?</strong></summary>

Diddy Kong Racing US 1.1 is supported and tested on devices. European 1.1 is
supported by the host and hasn't been validated on a device here. Golden
Balloon accepts `.z64`, `.v64` and `.n64` and checks the revision. BarrelPad
is a native integration of one source port, so other games and revisions can't
be substituted.

</details>

<details>
<summary><strong>How do the touch controls work?</strong></summary>

The iPhone layout keeps steering at bottom-left, L and Z near the left thumb,
and the face, shoulder, Start and camera controls within reach of the right
thumb. The iPad uses a larger rail layout. Hold A for 0.65 seconds during a
race, then lift your finger to keep accelerating, and tap A again to release
it. Z and R stay momentary. The `•••` menu opens **Touch Controls**, with 1x to
4x size presets, **Show gameplay touch controls** and **Move & Resize
Controls** for each control. See [touch controls](docs/TOUCH_CONTROLS.md).

</details>

<details>
<summary><strong>Do physical controllers work?</strong></summary>

Yes, through Golden Balloon's SDL2 layer. A usable controller on Player 1 hides
the touch controls while **Auto-hide Touch Controls with Controller** is on, and
**Show Touch Controls** brings them back. Automated stale-handle and slot tests
pass. Physical Bluetooth, wired, natural-sleep, mapping and two-controller
behavior aren't accepted yet.

</details>

<details>
<summary><strong>Does BarrelPad require JIT or a jailbreak?</strong></summary>

No. It is a native arm64 build of Golden Balloon. A physical-device install
still needs normal Apple code signing.

</details>

<details>
<summary><strong>Is this just SpaghettiPad with a different ROM?</strong></summary>

No. SpaghettiPad integrates SpaghettiKart / Mario Kart 64. BarrelPad integrates
Golden Balloon / Diddy Kong Racing. The Apple-shell and grip-layout patterns
are related, but the host, mappings, controls, and game behavior are DKR-specific.

</details>

## Report a problem

[Open an issue](https://github.com/chrissotraidis/barrelpad/issues/new) with
your device and OS version, the BarrelPad version and build, touch or the
controller you used, and the steps that led to the problem. If the app closed,
attach the reviewed Apple crash report from **Settings → Privacy & Security →
Analytics & Improvements → Analytics Data**.

Never attach or request game data. That includes ROMs, extracted assets, saves,
certificates and provisioning profiles.

## Build and contribute

Development uses a Mac with Xcode, `cmake`, `ninja`, `pkgconf` and `make`.
The compile doesn't read your ROM. In a clean checkout:

```sh
scripts/clone-refs.sh
scripts/build-ios.sh --simulator
scripts/check-repo-safety.sh
scripts/test-unit.sh
```

[Build instructions](docs/BUILDING.md) · [Architecture](docs/ARCHITECTURE.md) ·
[Dependencies](docs/DEPENDENCIES.md) · [Handoff](docs/HANDOFF.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for BarrelPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup, building with PadMint and installing, share how it
runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/barrelpad/issues)
with your device, its OS version and the steps that led to it.

## License

BarrelPad-specific shell code, scripts, patches, and documentation remain
subject to the copyright and license terms stated by their respective authors.
No repository-level license should be read as relicensing separately owned
upstream code or game content. Golden Balloon and the Diddy Kong Racing
decompilation keep their own licenses at the pinned revisions. See the
[rights and licensing boundary](RIGHTS_AND_LICENSES.md) and
[dependencies](docs/DEPENDENCIES.md).

BarrelPad exists because of Golden Balloon, the Diddy Kong Racing
decompilation, and Apple-port interaction patterns proven in SpaghettiPad.

## Legal

BarrelPad is an unofficial, fan-made project. It is not affiliated with,
endorsed by, or sponsored by Nintendo, Rare, Microsoft, or their subsidiaries.
Diddy Kong Racing and related names, characters, artwork and marks are
trademarks of Nintendo (and their respective owners). This repository contains
no game data, ROMs, or extracted assets. To use it, you need your own legally
obtained copy of the game, and you build it yourself on your own machine.
Please don't share game files or builds made from them.
