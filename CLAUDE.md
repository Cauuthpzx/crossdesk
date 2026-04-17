# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

CrossDesk is a cross-platform remote-desktop client (Windows / macOS / Linux) built on top of the
[MiniRTC](https://github.com/kunkundi/minirtc.git) real-time transport library (vendored as a git
submodule). The GUI is a single ImGui + SDL3 application that captures screen/audio, injects
mouse/keyboard input, and streams NV12 video + Opus audio + data/control channels over SRTP.

## Build system

Uses [xmake](https://xmake.io) (Lua). All project configuration is in:

- `xmake.lua` — entry; includes the files below
- `xmake/options.lua` — build options, language (`c++17`), UTF-8 encoding, package requirements
- `xmake/platform.lua` — per-OS links, frameworks, include dirs (dbus, pipewire, libdrm, etc.)
- `xmake/targets.lua` — all object-library targets, final `crossdesk` binary, and Windows
  `wgc_plugin` shared library

### First-time setup

```
git submodule update --init --recursive
```

Linux requires the apt packages listed in `README.md` (X11, xcb, alsa, pulse, sndio headers). For
Wayland/DRM support also install `libpipewire-0.3-dev libdbus-1-dev libdrm-dev`.

### Common commands

```
xmake f --CROSSDESK_VERSION=1.0.0 --USE_CUDA=true     # configure (CUDA optional)
xmake f -m debug                                       # switch to debug mode
xmake b -vy crossdesk                                  # build (verbose, auto-confirm)
xmake r crossdesk                                      # run
xmake r -d crossdesk                                   # run under debugger
xmake b -vy wgc_plugin                                 # Windows-only shared library
```

Build outputs live in `build/<os>/<arch>/<mode>/`. Packaging scripts in
`scripts/{linux,macosx,windows}/` read from those paths and produce `.deb` / `.pkg` / NSIS `.exe`.

### Build options (from `xmake/options.lua`)

- `CROSSDESK_VERSION=<str>` — baked into binary via `CROSSDESK_VERSION` macro (used by
  `version_checker` and `gui`)
- `USE_CUDA=true|false` — enables NVIDIA hardware codec in MiniRTC (default off)
- `USE_WAYLAND=true|false` — enables PipeWire + xdg-desktop-portal screen capture on Linux
- `USE_DRM=true|false` — enables libdrm screen capture on Linux

Each option is exposed to C++ as `USE_CUDA=0|1`, `CROSSDESK_HAS_WAYLAND_CAPTURER=0|1`, etc. Debug
builds additionally define `CROSSDESK_DEBUG`.

### Platform constraints

- Windows uses `/MT` (static CRT) and `/WX` (warnings-as-errors). Be careful when adding warnings.
- The Windows build produces a secondary shared library `wgc_plugin` (Windows Graphics Capture).
  It is built with `CROSSDESK_WGC_PLUGIN_BUILD=1` and loaded at runtime by `screen_capturer_win`.
- macOS links `-Wl,-ld_classic` and frameworks `ScreenCaptureKit`, `AVFoundation`, `IOSurface`,
  `AudioToolbox`, `CoreMedia`, `CoreVideo`. macOS builds include `.mm` files for Objective-C++.
- Linux without CUDA: use the `crossdesk/ubuntu22.04` Docker image documented in README, then
  `export CUDA_PATH=/usr/local/cuda; export XMAKE_GLOBALDIR=/data; xmake f --USE_CUDA=true`.

### Test / lint

There is no test suite, linter, or formatter configured. CI (`.github/workflows/build.yml`) only
runs the build + packaging pipeline; any "does it work" check is the build itself on all three
OSes. When touching a platform-specific file, verify it still compiles for every OS where a
corresponding file exists — the target graph in `xmake/targets.lua` is the source of truth for
which files are compiled where.

## Architecture

### Process model (`src/app/`)

`main.cpp` has three execution modes selected at startup:

1. `--child` argv flag → create a `crossdesk::Render` directly and return. This is how the
   Windows WGC capture out-of-process helper is launched by the parent.
2. Daemon enabled (via `ConfigCenter::IsEnableDaemon()`) → spawn `Daemon` which forks/restarts
   a child process running the render loop (`src/app/daemon.{h,cpp}`).
3. Default → run `Render::Run()` directly in the main process.

`ConfigCenter` (INI via bundled `SimpleIni.h`) and `PathManager` (cross-platform
`%APPDATA%` / `~/Library/Application Support` / `~/.local/share` resolution) are read before
deciding which mode to enter.

### GUI / render loop (`src/gui/render.{h,cpp}`)

`crossdesk::Render` is the entire application controller — ~700-line header, one class that owns
SDL windows, ImGui contexts, MiniRTC peer(s), capturers, controllers, thumbnails, file-transfer
state, and all UI state fields. It is the hub that wires everything else together; treat it as a
god object by design and extend with care.

Key sub-areas inside `Render`:

- **Three SDL windows**: `main_window_` (connection UI), `stream_window_` (remote video tabs),
  `server_window_` (being-controlled indicator). Each has its own `ImGuiContext`. Fonts are
  re-created per context in `SetupFontAndStyle`.
- **Multi-peer map**: `client_properties_` (keyed by remote ID) holds one
  `SubStreamWindowProperties` per active connection, each with its own `PeerPtr`, per-channel
  labels (`mouse`, `keyboard`, `file`, `clipboard`, `control_data`, `control_audio`,
  `file_feedback`), double-buffered NV12 frames, and a `FileTransferState`. Guarded by
  `client_properties_mutex_` (shared_mutex).
- **Video rendering**: decode callbacks fill `back_frame_`, SDL main thread swaps to
  `front_frame_` and uploads to an NV12 `SDL_Texture`. Resize triggers `render_rect_dirty_`.
- **File transfer**: see `FileTransferState` in `render.h` — per-peer queue + a global
  `file_id_to_transfer_state_` map for transfers that aren't tied to an open stream window.
- **Windows/panels/toolbars** under `src/gui/{windows,panels,toolbars,tray}/` are plain ImGui
  free functions or small classes driven from `Render`'s member methods (`MainWindow()`,
  `StreamWindow()`, `ControlBar(props)`, etc.).

UI assets live header-only in `src/gui/assets/`:
- `localization/` — string tables (Chinese / English) accessed through `ConfigCenter::LANGUAGE`
- `fonts/`, `icons/` — embedded bytes + IconsFontAwesome6
- `layouts/` — absolute and DPI-relative layout constants

### Modular subsystems (all built as `object` libraries, depended on by `gui`)

Each of these is a platform-dispatching factory + interface pattern. The factory header is
OS-agnostic; concrete implementations live in `<module>/{windows,linux,macosx}/` and only the
matching directory is compiled in by `xmake/targets.lua`.

| Target | Interface | Implementations |
|---|---|---|
| `screen_capturer` | `screen_capturer_factory.h` | DXGI/GDI/WGC (win), X11/DRM/Wayland-PipeWire (linux), ScreenCaptureKit (macos) |
| `speaker_capturer` | `speaker_capturer_factory.h` | miniaudio (win), ALSA/Pulse (linux), CoreAudio (macos) |
| `device_controller` | `device_controller_factory.h` | mouse + keyboard injection, OS-native APIs; keycode maps in `*_keycode.h` + `keyboard_converter.h` |
| `thumbnail` | `thumbnail.{h,cpp}` | AES-128 encrypted recent-connection preview images via libyuv + openssl |
| `config_center` | `config_center.{h,cpp}` | SimpleIni-backed settings, depends on `autostart` |
| `autostart` | per-OS registry/launchd/.desktop entries |
| `path_manager` | cross-platform app-data / cache / log path resolution |
| `version_checker` | polls `https://version.crossdesk.cn` with cpp-httplib (SSL) |
| `rd_log` | spdlog wrapper used by every target |
| `common` | `platform.{h,cpp}`, `display_info.h`, `rounded_corner_button`, Wayland portal shared helpers, macOS `window_util_mac.mm` |
| `tools` | misc helpers (also `.mm` on macOS) |

### Third-party

- `submodules/minirtc` — git submodule; provides `minirtc.h` API (`PeerPtr`, `Params`,
  `XVideoFrame`, signal/connection-status enums, SRTP, NAT traversal)
- `thirdparty/cpp-httplib` — vendored with patches in `thirdparty/cpp-httplib/patches/`; pulled
  via `xmake` package but local xmake.lua applies the patches
- xmake packages: `spdlog 1.14.1`, `imgui v1.92.1-docking` (with SDL3 + SDL3 renderer backends),
  `openssl3 3.3.2`, `nlohmann_json 3.11.3`, `cpp-httplib v0.26.0`, `tinyfiledialogs 3.15.1`,
  `libyuv`, `miniaudio 0.11.21` (Windows only)

### CI and releases (`.github/workflows/build.yml`)

Tags matching `v*` trigger a release that builds Linux amd64/arm64 (inside
`crossdesk/ubuntu20.04` containers), macOS x64+arm64, and Windows x64, then publishes artifacts
to both the tag release and a force-pushed `latest` release, and rsyncs to `downloads.crossdesk.cn`.
The version embedded in the binary is `v<tag>-<YYYYMMDD>-<shortsha>` — keep this format in mind
if manually invoking `xmake f --CROSSDESK_VERSION=...`.

## Conventions

- C++17, UTF-8 source encoding, `UNICODE` always defined.
- Namespace: `crossdesk::` for new GUI/capture/controller code; `Daemon` (and a few
  app-level helpers) are intentionally in the global namespace.
- Header guards use `_UPPER_SNAKE_` (e.g. `_MAIN_WINDOW_H_`), not `#pragma once`.
- Platform gating: `#if _WIN32`, `#ifdef __APPLE__`, `#ifdef __linux__`, and the
  `CROSSDESK_HAS_WAYLAND_CAPTURER` / `CROSSDESK_HAS_DRM` macros from options.
- All logging goes through `rd_log` (spdlog). Both the main executable and the `wgc_plugin` DLL
  log to separate files resolved by `PathManager`.
- When adding a new screen/audio/input backend, add the source file to the matching block in
  `xmake/targets.lua` — there is no glob for platform directories.
