# G&W render fix

**Stock Mr. Game & Watch. Less buffer readback. About 2.1× the measured Eden FPS.**

An experimental Rust Skyline plugin for Super Smash Bros. Ultimate. It narrows
one verified shader's writable buffer range, then restores the original binding.
The game keeps its stock geometry and gameplay.

[Download on Forgejo](https://git.syntaxbyexample.com/intpa/gnw-render-fix/releases/tag/v0.1.2-experimental)
· [Download on GitHub](https://github.com/crashbandicode/gnw-render-fix/releases/tag/v0.1.2-experimental)
· [Benchmark & settings](EDEN_BENCHMARK.md)
· [Technical validation](VALIDATION.md)

## Current release

**gnw-render-fix v0.1.2-experimental** (2026-12-29). Maintenance release: rebuilt with a repaired Switch toolchain. It fixes a memory error that could cause crashes; nothing else changed. Tested in Eden, not yet on a Switch. [Download](https://git.syntaxbyexample.com/intpa/gnw-render-fix/releases/tag/v0.1.2-experimental). The measurements below were recorded with v0.1.1.

**gnw-render-fix v0.1.1-experimental** (2026-10-09) for players using stock Mr. Game & Watch. [Download](https://git.syntaxbyexample.com/intpa/gnw-render-fix/releases/tag/v0.1.1-experimental).

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [latest](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Atmosphère | [latest](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [RO cleanup](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up a failed module load. |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Skyline](https://git.syntaxbyexample.com/intpa/skyline) | Protects the log queue when multiple threads write. |
| ARCropolis (tested loader) | [latest](https://github.com/Raytwo/ARCropolis/releases/latest) | [Patched builds](https://git.syntaxbyexample.com/intpa/ARCropolis) | Rebuilds invalid cache entries and limits the rejection log. |

### Install

1. Fully close Smash or Eden. Back up any older plugin outside the active plugins folder.
2. Extract `gnw-render-fix-0.1.2-install.zip` at the SD root (in Eden, use the active profile’s SDMC).
3. The only installed file is `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libgnw_render_probe.nro`. The loose NRO is an alternative download.
4. Keep all other downloads on your computer. They contain documentation, screenshots, benchmark results, source, debugging files and checksums.

**Update** — Replace the old NRO. Keep Skyline, ARCropolis and your saves.

**Uninstall** — Close Smash or Eden and remove the NRO from the plugins folder.

### What changed

| Change | Guide |
| --- | --- |
| Fixes startup on physical Switch. | [Renderer and scope](https://git.syntaxbyexample.com/intpa/gnw-render-fix/src/tag/v0.1.1-experimental/README.md) |
| Four stock fighters in Eden Training reached 59.99 median FPS, up from 28.00. | [Renderer and scope](https://git.syntaxbyexample.com/intpa/gnw-render-fix/src/tag/v0.1.1-experimental/README.md) |

### Tested on

| Feature | Hardware | Eden |
| --- | --- | --- |
| Corrected plugin starts | Yes | Yes |
| Four-fighter FPS comparison | No | Yes |

“No” means the release records no separate test for that feature.

### Known limits

Switch FPS and online synchronization remain unmeasured. Replacement skins fall outside the tested setup. [Renderer and scope](https://git.syntaxbyexample.com/intpa/gnw-render-fix/src/tag/v0.1.1-experimental/README.md).

## What it changes

G&W's stock vertex buffer includes many alternate poses and is 19,518,352 bytes.
The idle skinning shader writes only a small prefix, but Eden's accurate buffer
tracking downloads the entire declared writable range at a fence.

The NRO intercepts NVN compute recording. For one verified shader and stock
layout it temporarily narrows storage slot 2 to contain every written vertex,
dispatches the original command once, and immediately restores the original
address and size. It never changes the allocation, input data or vertex contents
itself. Unknown shader/layout/state/mapping combinations pass through unchanged.

It does not modify models, animations, skeletons, moves, timing, hitboxes,
hurtboxes, physics, RNG, game parameters, scripts or networking. That limited
scope is a design constraint, not proof of online safety.

Identity guards include the known control fingerprint and the full 4,600-byte
shader-code fingerprint, mapped memory validation, the 40 stock skinned objects,
buffer sizes, strides, constants and dispatch dimensions. Command-buffer state
is discarded at recording/lifetime boundaries and nested command streams.
Tracking and logging have fixed limits; exhausted tracking falls back unchanged.

## Build

Rust source, `skyline = 0.6.0`, and a committed `Cargo.lock`. Recorded tooling:
`cargo-skyline` commit `7d45fed93c8a4434bd3d03518fb9f4efcbf88e62`;
Skyline standard-library source `fabcf8e5bebc0d31e33717778a89df97d2b0e443`;
backing `nightly-2026-02-14`, custom toolchain `skyline-v3`.

Install cargo-skyline and its Skyline toolchain following
[the cargo-skyline project](https://github.com/jam1garner/cargo-skyline).
Use isolated `CARGO_HOME` / `RUSTUP_HOME` to preserve an existing development setup.
Run each command separately from the configured project environment:

```powershell
/usr/bin/pwsh -NoLogo -NoProfile -NonInteractive -Command { $env:CARGO_BUILD_JOBS = '2'; cargo skyline build --release --no-default-features --features range-probe }
```

```powershell
/usr/bin/pwsh -NoLogo -NoProfile -NonInteractive -Command { $env:CARGO_BUILD_JOBS = '2'; cargo skyline clippy --no-default-features --features range-probe -- --all-targets -- -D warnings }
```

Output: `target/aarch64-skyline-switch/release/libgnw_render_probe.nro`.

Release builds retain optimized debug information in
`target/aarch64-skyline-switch/release/libgnw_render_probe.so`. Release assets
include that ELF separately, with source and SHA-256 hashes for crash analysis.
Install only `libgnw_render_probe.nro` in the Skyline plugins directory.

For an observation-only build omit `--features range-probe`. Host checks:

```powershell
/usr/bin/pwsh -NoLogo -NoProfile -NonInteractive -Command { cargo +stable test --no-default-features --features host-tests --jobs 2 }
```

```powershell
/usr/bin/pwsh -NoLogo -NoProfile -NonInteractive -Command { cargo +stable clippy --all-targets --no-default-features --features host-tests --jobs 2 -- -D warnings }
```

The corrected binary's build/test evidence is dated October 7. The October 9
refresh re-tested that same binary; it did not rebuild it. Historical builds used
4 GiB, no swap, two jobs and a 900-second watchdog. Current live runs used 8 GiB,
no swap, a 1,800-second limit and background Xwayland.

See [VALIDATION.md](VALIDATION.md) for evidence and limits.

## Repository and evidence

[Forgejo](https://git.syntaxbyexample.com/intpa/gnw-render-fix) is authoritative;
[GitHub](https://github.com/crashbandicode/gnw-render-fix) is the private mirror.
Branches, tags and LFS objects synchronize from Forgejo to GitHub. Release objects
and assets are published separately on each service.

The release includes the install ZIP, exact NRO, matching debug ELF bundle,
source archive, dated benchmark bundle, screenshots, and `SHA256SUMS`.

No game assets, shader binaries, firmware, keys or saves are distributed.
