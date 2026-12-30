# BLOODWINGS Core

Pure **Blood (`v0.0.26`)** simulation, deterministic replay verifier, software rasterizer, and procedural audio engine powering **[BLOODWINGS](https://bloodwings.pages.dev)** — a desktop-only, 60 FPS, third-person 3D phoenix evasion game in the browser.

Play live (desktop only, no sign-up): **https://bloodwings.pages.dev**

---

## Highlights

- **~137 KiB WASM binary** (`wasm32-unknown-unknown`, `--emit cdylib --opt 3`, zero host imports, zero `unsafe`)
- **60 FPS, 0 heap allocations/frame** (`@derive(std.SoA)` particle simulation and pre-allocated state)
- **Deterministic input-tape replay & headless verification** — runs at **~0.75 µs/tick** (~2.7 ms for a full 1-minute, 3,600-tick run) by skipping VFX/SFX emission while keeping gameplay simulation bit-for-bit identical
- **5-angle Blood Director replay camera** (`CHASE`, `WINGMAN`, `HERO`, `HIGH FLYBY`, `COUNTER`) with 0.5× bullet time and highlight markers powering the in-browser Replay Cut Studio
- **Procedural audio synthesis in Blood** — real-time in-game SFX (`src/audio.blood`) plus a standalone 120 BPM minimal synth trailer soundtrack generator (`blood-synth/`)

---

## Repository Layout

| Path | Description |
| --- | --- |
| `package.blood` | Blood `v0.0.26` package manifest (`blood_lang`) |
| `src/types.blood` | Game state, `@derive(std.SoA)` particles, obstacle/collectible and replay types |
| `src/engine.blood` | Fixed-60Hz deterministic simulation, RNG split (`rng` vs `vfx_rng`), Director camera, input tape & headless fast-path verifier |
| `src/renderer.blood` | Pure-Blood CPU software 3D rasterizer (toggleable alongside GPU mode in the live game) |
| `src/audio.blood` | Zero-alloc procedural PCM SFX synthesizer |
| `src/wasm.blood` | WASM FFI exports (`bl_*`) using safe in-place `std.hot.try_with_box` borrows |
| `src/effects.blood` | Explicit Blood effect/service helpers |
| `src/engine_tests.blood` | Unit, determinism, property-based, and cross-instance replay verification tests |
| `src/bench.blood` | Microbenchmarks for SoA particle stepping and simulation |
| `blood-synth/` | Standalone native Blood `v0.0.26` 120 BPM D-minor DSP synth (generates 48 kHz stereo WAV for the launch trailer) |

> **Scope note:** This repository publishes the pure-Blood core engine and synth for inspection, testing, and benchmarking. The production web frontend, WebGL2 renderer, Replay Cut Studio UI, and backend services remain private.

---

## Build, Test & Benchmark

Requires the **[Blood `v0.0.26`](https://github.com/anomalyco/blood)** toolchain (`clang` + `wasm-ld` for WASM target).

```bash
# Typecheck, lint, and run all unit + property + replay determinism tests
blood check
blood lint
blood test

# Run Blood microbenchmarks
blood bench --samples 5

# Compile the standalone WASM binary (~137 KiB)
blood build blood_lang \
  --target wasm32-unknown-unknown \
  --emit cdylib \
  --opt 3 \
  -o blood-lang.wasm
```

### Build & Run the Trailer Soundtrack Synth (`blood-synth/`)

```bash
cd blood-synth
blood build -o blood_synth
./blood_synth bloodwings-ost.wav
```

---

## License

Source-Available Noncommercial — see [`LICENSE`](./LICENSE). You are welcome to read, compile, run tests, and benchmark locally. Commercial use, re-hosting, and redistribution of derivative clones are not permitted. The **BLOODWINGS** name and branding remain All Rights Reserved.
