<p align="center">
  <img src="assets/icon-256.png" width="128" height="128" alt="MachOKnife icon">
</p>

<h1 align="center">MachOKnife</h1>

<p align="center">
  A native macOS app for inspecting and editing Mach-O binaries — executables, dylibs, frameworks, object files, universal (fat) binaries, and static libraries (<code>.a</code>).
</p>

<p align="center">
  <a href="https://wangwanjie.github.io/MachOKnife/">Homepage</a> ·
  <a href="https://github.com/wangwanjie/MachOKnife/releases/latest">Download</a> ·
  <a href="https://github.com/wangwanjie/MachOKnife/issues">Feedback</a>
</p>

Open a binary to see what it is, who signed it and whether anything is wrong, then go as deep as the raw bytes. Edit dependencies, change platforms, compare builds and package XCFrameworks — in the app or with the bundled command-line utility, `machoe-cli`.

![MachOKnife overview page with health check and space map](assets/screenshots/main-window.png)

<p align="center"><em>Open a binary and see what it is, whether anything is wrong, and where the space goes.</em></p>

## Download

Grab the latest DMG from [GitHub Releases](https://github.com/wangwanjie/MachOKnife/releases/latest). Each release ships one DMG per architecture:

| Your Mac | Download |
| --- | --- |
| Apple Silicon (M1 and later) | `MachOKnife_V_<version>_arm64.dmg` |
| Intel | `MachOKnife_V_<version>_x86_64.dmg` |

Not sure? Open  > About This Mac: "Chip: Apple M…" means Apple Silicon, "Processor: Intel…" means Intel. Older versions are listed on the [Releases](https://github.com/wangwanjie/MachOKnife/releases) page.

Open the DMG, drag MachOKnife into Applications, then launch it from Applications. Builds are signed with Developer ID and notarized by Apple, and the app keeps itself up to date through Sparkle — the update feed automatically serves the build that matches your Mac.

## Features

### Work on several binaries at once

Every file opens in its own tab. Tabs can be reordered, dragged out into windows and merged again, and opening a file that is already open just switches to it. Drop an app, XCFramework or folder to pick from all the binaries inside; drop a framework to open its main binary directly.

### Understand a binary in seconds

- **Overview** — what the file is, who signed it, a health check (missing libraries, encryption, unsigned or debuggable builds, writable+executable memory, build-machine paths) and a map of where the space goes
- **Dependencies** — every library with its version, how many symbols are actually used, and where it resolves on disk. Change paths, link types, rpaths, install name and platform in place, review the diff, then save with an automatic backup and optional ad-hoc signing
- **Symbols** — demangled Swift and C++ names, sizes, owning library, fast search over hundreds of thousands of entries
- **Strings** — C and UTF-16 literals with address and section
- **Objective-C** — reconstructed headers for classes, categories and protocols, searchable by method name
- **Signature** — certificates, entitlements, and a page-by-page check that the contents still match the signature
- **Hex** — smooth at any file size, with text/byte search, go to address and a value inspector

### Full structure browser

Below the analysis pages the sidebar lists the complete Mach-O structure: headers, load commands, sections, dyld info and chained fixups, export trie, symbol and string tables, code signature, relocations, static library members and dyld shared caches. Selecting a field highlights its bytes in the hex view underneath.

![Structure browser with the matching bytes below](assets/screenshots/structure.png)

![Dependencies: libraries, link types, symbols used and where they resolve](assets/screenshots/dependencies.png)

### Compare

Compare any two open files or architectures: metadata, libraries, sections, entitlements, exported and imported symbols, Objective-C interfaces.

### Toolbox

- **Change platform** — rewrite platform, minimum OS and SDK
- **Merge / split architectures** — build, take apart or slim down universal files and static libraries
- **Build XCFramework** — package device, simulator and Mac Catalyst libraries with headers
- **Contamination check** — find slices or members built for the wrong platform or architecture

| Compare | Change Platform |
| --- | --- |
| ![Compare window](assets/screenshots/compare.png) | ![Change Platform tool](assets/screenshots/retag.png) |

| Build XCFramework | Contamination Check |
| --- | --- |
| ![Build XCFramework tool](assets/screenshots/xcframework.png) | ![Contamination Check tool](assets/screenshots/contamination.png) |

English, 简体中文 and 繁體中文; light and dark.

## Command-line tool

`machoe-cli` ships inside the app. Install it from **Settings › Command Line** (choose a directory on your `PATH`, such as `/usr/local/bin`), then:

```bash
machoe-cli info /path/to/binary                # per-slice overview (add --json for machine-readable output)
machoe-cli summary /path/to/binary --json
machoe-cli list-dylibs /path/to/binary --json
machoe-cli check-contamination /path/to/libSDK.a --mode architecture --target arm64
machoe-cli merge arm64/libSDK.a x86_64/libSDK.a --output /tmp/libSDK.a
machoe-cli split /path/to/FatBinary --output-dir /tmp/slices --arch arm64
machoe-cli remove-arch MyLib.framework/MyLib --arch x86_64 --arch i386 --in-place
machoe-cli set-id libExample.dylib --install-name @rpath/libExample.dylib --output /tmp/libExample.dylib
machoe-cli rewrite-rpath libExample.dylib --from /old/path --to @loader_path/Frameworks --output /tmp/libExample.dylib
machoe-cli retag-platform libExample.dylib --platform macos --min 13.0 --sdk 14.0 --output /tmp/libExample.dylib
machoe-cli build-xcframework --source-library libSDK.a --ios-simulator-source-library libSDK-sim.a --headers-dir Headers --output /tmp/SDK.xcframework
machoe-cli fix-dyld-cache-dylib libCacheStyle.dylib --output /tmp/libCacheStyle.fixed.dylib
machoe-cli strip-signature /path/to/binary --output /tmp/binary
machoe-cli validate /path/to/binary
machoe-cli symbols /path/to/binary --kind exported --filter viewDidLoad
machoe-cli strings /path/to/binary --filter https:// --min-length 8
machoe-cli objc-headers /path/to/binary --filter AppDelegate --addresses
machoe-cli entitlements /path/to/Some.app
machoe-cli compare old/libSDK.dylib new/libSDK.dylib   # exits with 1 when they differ, like diff
```

Run `machoe-cli help <command>` for every option. Conventions:

- reports go to stdout and errors to stderr; usage errors exit with `64`, and failed checks (`validate`, `check-contamination` mismatches, `compare` differences) exit with `1`
- editing commands never overwrite their input implicitly: `--output` must differ from the input, and `remove-arch` needs an explicit `--in-place` to rewrite a file
- a single-value option given twice is rejected instead of silently picking one

## System requirements

- macOS 13.0 or later
- Apple Silicon or Intel Mac (pick the matching DMG)

## Feedback

Found a bug or have a feature request? Please open an [issue](https://github.com/wangwanjie/MachOKnife/issues).
