# SHER Display

The native display server, compositor, and window-management subsystem for the SHER OS family.

<!-- badges:start -->
[![License](https://img.shields.io/github/license/Mullassery/SHER-Display)](https://github.com/Mullassery/SHER-Display/blob/main/LICENSE)

[![CI](https://github.com/Mullassery/SHER-Display/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/SHER-Display/actions/workflows/ci.yml)

[![GitHub Stars](https://img.shields.io/github/stars/Mullassery/SHER-Display?style=social)](https://github.com/Mullassery/SHER-Display/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/Mullassery/SHER-Display?style=social)](https://github.com/Mullassery/SHER-Display/forks)
[![Last Commit](https://img.shields.io/github/last-commit/Mullassery/SHER-Display)](https://github.com/Mullassery/SHER-Display/commits/main)
[![Open Issues](https://img.shields.io/github/issues/Mullassery/SHER-Display)](https://github.com/Mullassery/SHER-Display/issues)
<!-- badges:end -->

## What it is

SHER Display is the layer that turns rendered application surfaces and normalized device activity — from [SHER-Graphics](../SHER-Graphics) and [SHER-INPUT](../SHER-INPUT) — into an actual, interactive desktop: a compositor, a scene graph, window and workspace management, focus routing, cursor handling, session state, and a capability-based security boundary.

It is a 14-crate Rust workspace (62 tests, zero failures) built around a native surface/window/compositor model rather than a renamed `wl_display`. Wayland (and X11 via XWayland) compatibility is layered at the edge, where it belongs; underneath, the native model is designed for what a modern desktop needs — structured window operations an AI agent can call directly instead of simulating mouse and keyboard.

## Features / Highlights

- **Native compositor pipeline** — damage tracking and an independent per-output frame scheduler (`compositor`), a z-ordered scene graph (`scene`), application surface lifecycle (`surfaces`), window state/layout/snap (`windows`), and virtual workspaces (`workspaces`). Each output keeps its own refresh interval, next deadline, and tick counter, so mixed-refresh layouts (60 Hz + 144 Hz, etc.) are not paced by one global frame clock; the scheduling logic is a pure, headless-testable `FrameScheduler`.
- **Multi-output display policy** — mirrors SHER-Graphics's connector/mode facts without re-owning the GPU (`outputs`), including per-output refresh-rate changes that leave other outputs' deadlines untouched.
- **Input routing with isolation by construction** — `sher_display_input` drives a real `sher_input_core::InputService` (no local mock), and `RoutedEvent` has no variant that can carry an arbitrary surface id, so an unfocused application has no code path to another application's keystrokes.
- **Focus, shortcuts, cursor, and security** — focus-aware routing and global shortcuts (`input`), hardware/software cursor negotiation (`cursor`), and time-bound permission grants for capture/recording/injection/clipboard (`security`).
- **Explicit session state machine** — login, lock, restart, and multi-seat transitions that reject illegal state changes instead of coercing them (`session`).
- **Fail-closed diagnostics** — frame-time and input-latency telemetry behind a debug gate that defaults to off (`diagnostics`).
- **Wayland and XWayland compatibility seams** — Wayland client lifecycle mapped to the native compositor/window manager with no orphaned surfaces (`compatibility/wayland`); a deliberately thin X11 window ↔ surface-id mapping (`compatibility/xwayland`).
- **One serializable settings model** (`configuration`).

## Who it's for / Use cases

- **Prototyping a compositor and window-management model where AI-agent control is a first-class primitive**, rather than simulated keyboard/mouse input bolted onto an existing display server.
- **Studying cross-repo boundary discipline** in a multi-crate Rust workspace — the `GPUDriver` ownership fix and the documented "confirmed real but deliberately unwired" seam in `VISION.md` are worked examples.
- **Testing an input → compositor → window-routing pipeline** without real hardware, via SHER-INPUT's shipped `SimulatedController`.

## What it is not

- **Not yet a usable desktop.** Clipboard, drag-and-drop, screenshot, recording, animation, headless mode, and AI/agent APIs are not scaffolded. `clipboard/Cargo.toml` exists as a manifest-only stub with no `src/`, and is not yet in the workspace `members` list; the other listed features have no directory or manifest at all.
- **Not a standalone build.** It depends on `SHER-KERNEL`, `SHER-Graphics`, and `SHER-INPUT` via relative path dependencies, so all four must be checked out as sibling directories.
- **Not a reimplementation of Wayland as its native model.** Wayland/X11 are compatibility layers at the edge; the native surface/window/compositor model is its own design.
- **Not its own GPU owner.** `outputs/` consumes SHER-Graphics's value types only and never instantiates `gpu_driver::GPUDriver` — SHER-Graphics's `graphics_runtime` owns and drives the GPU.
- **Not published as crates.** No registry packages; path dependencies only.
- **Not a finished security boundary.** Permission grants are time-bound and fail closed, but this is pre-alpha scaffolding, not a hardened, audited display server.

## Project status

- **Implemented and tested (14 crates, 62 tests):** `compositor`, `scene`, `surfaces`, `windows`, `workspaces`, `outputs`, `input`, `cursor`, `security`, `compatibility/wayland`, `compatibility/xwayland`, `session`, `diagnostics`, `configuration`.
- **Not yet scaffolded:** clipboard (manifest-only stub), drag-and-drop, screenshot, recording, animation, headless mode, AI/agent APIs (see [`ROADMAP.md`](./ROADMAP.md)).
- **Open decision, not executed:** a migration to a leaner `crates/` layout plus a native `sher_display_protocol` and a `sher_display_backend`/`sher_display_linux` split (tracked in `ROADMAP.md` Phase 0).
- **No tagged releases yet** — everything is unreleased, pre-alpha (see [`CHANGELOG.md`](./CHANGELOG.md)).

## Installation

Requires Rust 1.75+, with [`SHER-KERNEL`](../SHER-KERNEL), [`SHER-Graphics`](../SHER-Graphics), and [`SHER-INPUT`](../SHER-INPUT) checked out as **sibling directories** (`../SHER-KERNEL`, `../SHER-Graphics`, `../SHER-INPUT` relative to this repo), because those crates are consumed via relative path dependencies, not published packages:

```bash
git clone ../SHER-KERNEL
git clone ../SHER-Graphics
git clone ../SHER-INPUT
git clone ../SHER-Display
cd SHER-Display
cargo build --workspace
```

## Quick start

```bash
cargo build --workspace
cargo test --workspace
```

## Usage

This is a library workspace with no runnable binary yet; it is exercised through its crates and tests. The most direct entry points are `sher_display_input` (focus-aware routing over a real SHER-INPUT pipeline), `sher_display_session` (session state machine), and `sher_display_security` (time-bound permission grants). See [`docs/architecture/README.md`](./docs/architecture/README.md) for the crate dependency graph.

## Documentation

- [`VISION.md`](./VISION.md) — subsystem ownership boundaries, the display model, and protocol/backend philosophy
- [`ROADMAP.md`](./ROADMAP.md) — the full phased plan with an honest status marker on every line
- [`docs/internal/ROADMAP_HONEST.md`](docs/internal/ROADMAP_HONEST.md) — technical-debt inventory and CI/tooling gaps
- [`docs/architecture/README.md`](./docs/architecture/README.md) — Mermaid diagrams of cross-repo layering and internal crate dependencies
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — setup and the pre-PR checklist
- [`SECURITY.md`](./SECURITY.md) — how to report a security issue privately
- [`CHANGELOG.md`](./CHANGELOG.md) — change history

## Known issues and deferred work

**Blocked / failed:**
- Usable desktop; clipboard/recording/headless scaffolding.
- Hardware validation of per-output VSync: `FrameScheduler` is unit-tested headlessly and the compositor polls it per output, but it is not yet driven by real vblank/presentation-completion events from SHER-Graphics, nor backed by per-output OS timer/render threads. One slow output's *scheduling* is independent; truly independent *rendering* on real hardware remains unvalidated. See `ROADMAP.md` Phase 3.

**Rejected / deferred:**
- Wayland/X11 desktop parity.

Full shipped/blocked/rejected detail: [`docs/internal/QUEUE_STATUS.md`](docs/internal/QUEUE_STATUS.md).

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for setup and the pre-PR checklist, [`SECURITY.md`](./SECURITY.md) to report a security issue privately, and [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md). Change history is in [`CHANGELOG.md`](./CHANGELOG.md) (no tagged releases yet — everything is unreleased, pre-alpha).

## Part of the SHER OS family

SHER-Display is part of the SHER OS family — an AI-native operating system built from scratch in Rust. The subsystems are designed to work together as a coherent OS stack.

| Tool | Role | What it does |
|---|---|---|
| [SHER-KERNEL](../SHER-KERNEL) | Kernel core | Core kernel scaffolding: object model, scheduling, memory, driver-lifecycle concepts, and a Linux Kernel Interface (LKI) compatibility layer. |
| [SHER-Graphics](../SHER-Graphics) | Graphics/GPU | GPU abstraction and rendering — software simulation plus a real, working Vulkan/MoltenVK backend. |
| [SHER-Display](../SHER-Display) | Display/compositor | **This project** — display server, compositor, and window management. |
| [SHER-INPUT](../SHER-INPUT) | Input | Canonical, backend-independent input event stream — real evdev on Linux, simulated backend for hardware-free testing. |
| [SHER-Aurora](../SHER-Aurora) | Design system | GNOME-style design system — tokens, typography, motion, and an automated WCAG contrast audit. |
| [SHER-Process-Explorer](../SHER-Process-Explorer) | Observability | Evidence-based Linux process investigation tool — /proc telemetry, bpftrace integration, daemon + CLI + desktop UI. |

Each works standalone; they're complementary by design. [Browse all projects →](../Mullassery-profile)

## License

This project is licensed under the [Apache License 2.0](./LICENSE).
