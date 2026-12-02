# Building BarrelPad

## Prerequisites

- macOS with Xcode and command-line tools
- Homebrew packages: `cmake`, `ninja`, `pkgconf`, `make`
- SDL2 (Homebrew `sdl2` / `sdl2-compat`, or Golden Balloon’s release SDL2 build)
- Local DKR ROM (see [ROM_POLICY.md](ROM_POLICY.md)) — **not** a build-time
  input for compile; required only to launch/play

```sh
brew install cmake ninja pkgconf make
```

## Install options

| Option | Status | What to do |
|---|---|---|
| Make your own with PadMint | **Available** | See [Get started](../README.md#get-started). Releases hold the recipe only. |
| Local macOS build | **Available now** | Build with `scripts/build-macos.sh`, then launch with your supported ROM. |
| iPhone / iPad Simulator | **Available now** | Build with `scripts/build-ios.sh --simulator`, then run `scripts/run-ios-sim.sh phone` or `pad`. |
| Physical iPhone / iPad | **Tested locally** | Build an unsigned device app with `scripts/build-ios.sh --device`, then sign it with your Apple development identity and provisioning profile. |
| App Store / TestFlight | **Not announced** | No App Store listing or public TestFlight exists. |

## Quick start

```sh
git clone https://github.com/chrissotraidis/barrelpad.git
cd barrelpad
scripts/clone-refs.sh

# macOS
scripts/build-macos.sh

# iPhone / iPad Simulator
scripts/build-ios.sh --simulator

# Unsigned physical-device app
scripts/build-ios.sh --device

# Audited, ROM-free, re-signable IPA
scripts/package-ios.sh build-ios-device/BarrelPad.app \
  dist/BarrelPad-0.2.1-unsigned.ipa
```

The iOS products are written to `build-ios-sim/BarrelPad.app` and
`build-ios-device/BarrelPad.app`. Physical-device installation requires a
matching bundle identifier, provisioning profile, and local signature.

## One-command paths

### macOS (desktop host)

```sh
scripts/build-macos.sh
# optional: run with ROM
scripts/run-macos.sh --rom "ref/Diddy Kong Racing (U) (M2) (V1.1) [!].v64"
```

### iOS / iPadOS Simulator

```sh
# one Simulator at a time
scripts/build-ios.sh --simulator --device-family phone
scripts/build-ios.sh --simulator --device-family pad
```

### Physical iPhone / iPad

```sh
scripts/build-ios.sh --device
```

This produces an unsigned `build-ios-device/BarrelPad.app`. Sign it with an
Apple development identity and a provisioning profile whose application
identifier matches the app's bundle identifier before installing it. Signing
material is local and must never be committed.

To create the same ROM-free, re-signable IPA shape used for releases:

```sh
scripts/package-ios.sh build-ios-device/BarrelPad.app \
  dist/BarrelPad-0.1.0-preview.3-unsigned.ipa
```

The packager removes local signing, rejects ROMs, saves, profiles, private
keys, non-system runtime dependencies, and build-directory rpaths, embeds the
project and upstream notices, rejects personal build paths, verifies ZIP
integrity, requires a valid privacy manifest, and writes a SHA-256 file beside
the IPA.

See [STATUS.md](STATUS.md) for which targets currently launch playably.

## What the scripts do

1. Ensure pinned Golden Balloon sources are present under `sources/goldenballoon`
   (cloned from the pin in [DEPENDENCIES.md](DEPENDENCIES.md) if missing).
2. Configure CMake (WebGPU ON for macOS when available; iOS uses the
   documented backend for that target).
3. Build the `mdkr64` / BarrelPad app product.
4. Log loudly with `[BarrelPad]` prefixes during smoke runs.

## Manual Golden Balloon build (debug)

```sh
cd ref/goldenballoon   # or sources/goldenballoon
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -G Ninja
cmake --build build -j
./build/mdkr64 --rom "/absolute/path/to/rom.v64"
```

OpenGL-only diagnostic:

```sh
cmake -S . -B build-gl -DMDKR_WEBGPU_BACKEND=OFF -DCMAKE_BUILD_TYPE=Release -G Ninja
```

## ROM at runtime

Pass `--rom <path>` or use the native launcher file picker. BarrelPad’s iOS
shell looks under the app Documents container and known dev paths; it never
embeds the ROM in the bundle.

## Tests

```sh
scripts/test-unit.sh
# or run the checked-in helper directly
scripts/test-unit.sh
```

## iOS game boot

`scripts/run-ios-sim.sh` copies the ROM into the app Documents container and
sets `SIMCTL_CHILD_MDKR_ROM` + `SIMCTL_CHILD_MDKR_APP_AUTOPLAY=1` so the
interactive AppHost boots Diddy Kong Racing with touch controls active.
Bare `--rom` on desktop is the headless engine path; on iOS, BarrelPad
prefers autoplay so the overlay stays live.

## Reproducible and ROM-free

```mermaid
flowchart LR
    A["BarrelPad scripts"] --> B["Pinned Golden Balloon source"]
    B --> C["Maintained Apple patches"]
    C --> D["ROM-free app product"]
    E["Your supported ROM"] --> F["Files-visible app folder"]
    D --> G["Local launch"]
    F --> G
    G --> H["Gameplay and saves stay local"]
```

The compile does not read your ROM. Game data is introduced only after the app
is installed or when the desktop launcher receives a local path.

Before sharing source or a build, run:

```sh
scripts/check-repo-safety.sh
scripts/test-unit.sh
```

The audited ROM-free Preview 5 release carried a privacy manifest, rights, and
third-party notices.

## Project map

| Path | Purpose |
|---|---|
| [`scripts/build-macos.sh`](../scripts/build-macos.sh) | Build the desktop host and unit tests |
| [`scripts/build-ios.sh`](../scripts/build-ios.sh) | Build Simulator or unsigned arm64 device app |
| [`scripts/run-ios-sim.sh`](../scripts/run-ios-sim.sh) | Install, seed local ROM data, and launch one Simulator |
| [`scripts/apply-ios-patches.sh`](../scripts/apply-ios-patches.sh) | Replay maintained host patches and sync Apple sources |
| [`scripts/check-repo-safety.sh`](../scripts/check-repo-safety.sh) | Reject tracked ROMs and extracted assets |
| [`ios/`](../ios/) | UIKit shell, ROM boot, icons, and touch controller |
| [`src/`](../src/) | Pure layout and input helpers |
| [`patches/`](../patches/) | Reviewable Golden Balloon host changes |
| [`docs/`](.) | Build, architecture, status, evidence, and policy details |
