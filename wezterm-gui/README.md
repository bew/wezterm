# wezterm-gui

The GUI frontend for Wezterm.

This crate builds the `wezterm-gui` executable: the application that manages
1+ terminal windows, translates keyboard/mouse input into terminal protocol,
and provides all UI features (tab bar, scrollback, search, ..) users interact
with.
The top-level `wezterm` CLI execs the sibling `wezterm-gui` executable for GUI
subcommands.

`wezterm-gui` is a *frontend*: it owns the event loop and everything visual and
interactive, while delegating terminal state and multiplexing to sibling crates
(`wezterm-term`, `mux`, `wezterm-mux-server-impl`, `wezterm-client`).
For process management it builds the command and the mux domain itself (using
`portable-pty`), then delegates the actual spawn to a `mux` domain.

The crate's job is to glue the OS window layer (`window`), the multiplexer
(`mux`), and the user's configuration (`config`) together, alongside the other
load-bearing crates it drives (`wezterm-font`, `wezterm-term`, `wezterm-client`,
`mux-lua`, `termwiz`).
It renders the result using OpenGL (via `glium`) or WebGpu (via `wgpu`);
both are cross-platform, with `wgpu` a direct dependency and `glium`
re-exported by the `window` crate.

## What the crate is responsible for

- **CLI entrypoint and process lifecycle**: Parsing command-line arguments and
  the `wezterm-gui` subcommands (`start`, `ssh`, `serial`, `connect`,
  `ls-fonts`, `show-keys`, plus the hidden `BlockingStart` (invoked as `-e`)
  that runs the GUI in blocking mode), bootstrapping the environment, loading
  configuration, and starting the local mux server.
- **Native window management**: Creating OS windows, running the native event
  loop, handling resize/focus/paint cycles, and reconciling on-screen GUI
  windows against the active mux workspace.
- **Single-instance handoff**: Publishing a `gui-sock` socket and, when a
  compatible instance is already running, forwarding new spawn requests to it.
  The socket itself is a Unix-domain socket on every platform (`uds_windows` on
  Windows); only the publish/discovery name differs (a symlink on unix, shared
  memory on Windows).
- **Rendering**: GPU-accelerated, texture-atlas based rendering (OpenGL and
  WebGpu backends) that turns shaped text, images, and cursor/selection state
  into quads submitted to the GPU each frame.
- **Input handling**: Building key and mouse lookup tables from configuration,
  dispatching key tables, leader keys, and mouse gestures, and encoding typed
  input into the kitty, win32, or Xterm/CsiU terminal protocols.
- **Window UI**: The tab bar (classic and box-model "fancy" variants),
  scrollbar, status area, window title integration, and selection model.
- **Interactions**: Copy/search mode, quick-select, launchers, prompts,
  command palette, confirmations, and a Lua REPL — implemented as overlay
  terminals or modal layers.
- **Lua scripting bridge**: Exposing the `window` object (`GuiWin`) to
  Lua-driven window and GUI events, and marshalling calls from Lua onto the GUI
  thread.
- **Housekeeping**: Background update checks, download handling, process-local
  metrics, and per-frame statistics.

## High-level architecture

The GUI process is driven by a main thread that runs the native window message
loop.
Asynchronous work is scheduled through the `promise` crate's spawn helpers:
`spawn` is polled on the main thread, while `spawn_into_new_thread` runs on a
worker.
Other threads reach a window by posting a `TermWindowNotif` onto its event
loop; most variants are fire-and-forget, and a few request-style variants carry
a oneshot reply channel so the caller can await the result.

The central type is `TermWindow`, defined in `termwindow/mod.rs`.
It holds the per-window state (fonts, dimensions, input map, tab/pane state,
caches, scroll state, blink animations, GPU backends) and coordinates every
subsystem.

`TermWindow` selects between glium (OpenGL), wgpu (WebGpu), and a `Software`
fallback at startup based on configuration; the choice is part of
`FrontEndSelection`.

## Module organization

- **Process and window plumbing** (`main.rs`, `frontend.rs`, `spawn.rs`,
  `termwindow/spawn.rs`, `resize_increment_calculator.rs`,
  `termwindow/resize.rs`, `update.rs`, `download.rs`, `stats.rs`): CLI and
  process lifecycle, spawning, resize handling, the message loop,
  mux/workspace reconciliation, and housekeeping.
- **Rendering** (`renderstate.rs`, `quad.rs`, `utilsprites.rs`,
  `glyphcache.rs`, `shapecache.rs`, `customglyph.rs`, `colorease.rs`,
  `uniforms.rs`, `termwindow/render/`, `termwindow/webgpu.rs`,
  `termwindow/background.rs`, `termwindow/prevcursor.rs`): the GPU renderer and
  its caches, geometry, backgrounds, cursor animation, and shaders.
- **Input and actions** (`inputmap.rs`, `commands.rs`,
  `termwindow/keyevent.rs`, `termwindow/mouseevent.rs`,
  `termwindow/clipboard.rs`): key/mouse bindings, the command registry, and
  event encoding.
- **UI chrome and interaction models** (`tabbar.rs`, `scrollbar.rs`,
  `selection.rs`, `termwindow/selection.rs`, `termwindow/box_model.rs`): tab
  bar, scrollbar, selections, and the box-model layout used by the fancy tab
  bar and modals.
- **Overlays and modals** (`overlay/`, `termwindow/palette.rs`,
  `termwindow/paneselect.rs`, `termwindow/charselect.rs`,
  `termwindow/modal.rs`, `unicode_names.rs`): copy/search, quick-select,
  launchers, prompts, confirmations, the character selector with its Unicode
  name table, and other in-window layers.
- **Lua scripting** (`scripting/`): the Lua-visible `window` object (`GuiWin`)
  plus the `wezterm.gui` helper module registration.

## Cargo features

The crate is workspace-internal (`publish = false`).

| Feature | Enables |
|---|---|
| `wayland` (default) | Wayland support via `window/wayland` |
| `vendored-fonts` (default) | Nerd, JetBrains, Roboto, and noto-emoji fonts |
| `distro-defaults` | Packaging-friendly default configuration |
| `vendor-*-font` | Individual vendored font features |
| `dhat-heap`, `dhat-ad-hoc` | Heap and ad-hoc profiling with `dhat` |

Without the `wayland` feature, the `window` crate falls back to X11 on
non-macOS unix platforms.

### Windows-specific deps

Windows builds additionally pull in the `winapi` and `windows`
(`Win32_UI_Shell`) crates, plus `shared_library` for runtime DLL loading.
At build time `build.rs` embeds a resource file (icon, manifest, VERSIONINFO)
and stages bundled DLLs (ConPTY/OpenConsole, ANGLE, Mesa) next to the
executable.
