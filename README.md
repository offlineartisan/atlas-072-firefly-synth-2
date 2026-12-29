# atlas-072-firefly-synth-2

**Patch current** · Route modulation across oscillators and filters.

![Atlas 072 Patch current CLAP editor with Pulse, Filter, LFO and Echo controls](docs/screenshot.png)

[More in Bass and leads](https://github.com/offlineartisan/gedk-atlas#bass-and-leads) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [sjoerdvankreel/firefly-synth-2](https://github.com/sjoerdvankreel/firefly-synth-2) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Deep semi-modular synth & FX (re-licensed GPL-3.0 → MIT in v2)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-072-firefly-synth-2/releases) page:

- **Linux (`x86_64`)**: `atlas-072-firefly-synth-2-linux-x86_64.clap.tar.gz` — extract `atlas-072-firefly-synth-2.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-072-firefly-synth-2-macos-arm64.clap.tar.gz` — extract `atlas-072-firefly-synth-2.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=72 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_072_firefly_synth_2.so` to `atlas-072-firefly-synth-2.clap`.
On macOS, package `target/release/libatlas_072_firefly_synth_2.dylib` into `atlas-072-firefly-synth-2.clap/Contents/MacOS/atlas-072-firefly-synth-2`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
