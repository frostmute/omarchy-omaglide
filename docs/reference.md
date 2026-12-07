# Omaglide Reference

Complete technical specification of Omaglide's plugin manifest, QML components, input parameters, and virtual pointer backend.

## Plugin Manifest (`manifest.json`)

| Field | Value | Notes |
|---|---|---|
| `schemaVersion` | `1` | Omarchy plugin schema version |
| `id` | `io.github.frostmute.onscreen-trackpad` | IPC target for `omarchy-shell shell toggle` and Wayland layer-shell namespace |
| `name` | `Omaglide` | Display name |
| `version` | `1.0.1` | Current plugin version |
| `kinds` | `["panel", "bar-widget"]` | Registers both an overlay panel and a bar widget |
| `keepLoaded` | `true` | Keeps panel state (such as `userMoved` and position) in memory between toggles |
| `entryPoints.panel` | `Panel.qml` | Overlay panel entry point |
| `entryPoints.barWidget` | `BarWidget.qml` | Bar button entry point |
| `barWidget.defaultSection` | `"center"` | Default bar placement (`allowMultiple: false`) |

## Bar Widget (`BarWidget.qml`)

- **Module:** `io.github.frostmute.onscreen-trackpad`
- **Icon / Tooltip:** `"󰟸"` / `"Toggle Omaglide"`
- **Action (`onPressed`):** Executes `omarchy-shell shell toggle io.github.frostmute.onscreen-trackpad` via `root.bar.run(...)`.

## Overlay Panel (`Panel.qml`)

### Window & Layout

- **Layer-shell configuration:** `WlrLayer.Overlay`, `WlrKeyboardFocus.None`, `ExclusionMode.Ignore`, transparent full-screen `PanelWindow` masked to `card`.
- **Card dimensions:** `Style.space(500)` width × `Style.space(380)` height.
- **Header (`dragBar`):** `Style.space(38)` height; draggable via `DragHandler` (`windowDragHandler`), double-tap/double-click resets position.
- **Action row (`buttonRow`):** `Style.space(56)` height with 3 equal-width buttons:

| Label | Button Code | Behavior |
|---|---|---|
| `Left click` | `0xC0` | Calls `root.click("0xC0")` |
| `Right click` | `0xC1` | Calls `root.click("0xC1")` |
| `Close` | `""` | Calls `root.close()` |

### Public Functions

- `open(payloadJson)`: Sets `opened = true` and calls `initPosition()`.
- `close()`: Sets `opened = false`.
- `toggle()`: Toggles between `open()` and `close()`.
- `click(button)`: Dispatches `trackpad-input click <button>` if at least `80` ms have elapsed since `lastClickTime`.
- `clampPosition()`: Clamps `card.x` and `card.y` to `[Style.spacing.xs, screenSize - cardSize - Style.spacing.xs]`.
- `resetPosition()`: Sets `userMoved = false` and places `card` at bottom-right with `Style.spacing.lg` margin.
- `initPosition()`: Calls `clampPosition()` when `userMoved` is `true`, otherwise `resetPosition()`.

### Gesture & Pointer Constants

| Behavior | Input Handler | Threshold / Formula |
|---|---|---|
| Batching interval | `Timer` | `16` ms (`running: root.opened`, `repeat: true`) |
| Click debounce | `root.click()` | `80` ms minimum between clicks |
| Drag-reset grace period | `dragResetTimer` | `60` ms after drag ends before `pad.isDragging = false` |
| Pointer acceleration | `singleDragHandler`, `padMouseArea` | `Math.round(delta * 1.6)` |
| Two-finger vertical scroll | `twoFingerScrollHandler` | `Math.round(dy / 10)` |
| Two-finger tap right-click | `twoFingerScrollHandler` | Passive grab release with `maxMove < 10` px → `0xC1` |
| Single-finger tap left-click | `padTapHandler` | `TapHandler.DragThreshold`, requires `!pad.isDragging` → `0xC0` |
| Mouse click vs. drag | `padMouseArea` | `totalDistance < 8` px → `0xC1` (right) or `0xC0` (left) |
| Mouse wheel scroll | `padMouseArea.onWheel` | `Math.round(wheel.angleDelta.y / 120)` |

## Backend CLI (`trackpad-input`)

`trackpad-input` is an executable Python 3 standard-library script resolved relative to `Panel.qml` via `Qt.resolvedUrl("trackpad-input")`.

### Backend selection

1. Unless `OMAGLIDE_BACKEND=ydotool` is set, connects to `$WAYLAND_DISPLAY` (or `$XDG_RUNTIME_DIR/$WAYLAND_DISPLAY`), binds `zwlr_virtual_pointer_manager_v1` (up to v2), and emits events over `zwlr_virtual_pointer_v1` followed by a `wl_display.sync` roundtrip.
2. If `OMAGLIDE_BACKEND=ydotool` is set, or if `zwlr_virtual_pointer_manager_v1` is unavailable, falls back to `ydotool` via `os.execvp`.

### Subcommands

| Subcommand | Arguments | `zwlr_virtual_pointer_v1` Action | `ydotool` Fallback Command |
|---|---|---|---|
| `move` | `X Y` (integers) | `motion(t, wl_fixed(X), wl_fixed(Y))` + `frame` | `ydotool mousemove -- X Y` |
| `click` | `BUTTON` (`0xC0`/`0xC1`/`0xC2`, `left`/`right`/`middle`, or evdev int) | `button` press (`1`) + `frame` + release (`0`) + `frame` (`0x110`/`0x111`/`0x112`) | `ydotool click BUTTON` |
| `scroll` | `DELTA` (integer) | `axis_source(0)` + `axis_discrete(t, 0, wl_fixed(-DELTA * 15.0), -DELTA)` + `frame` (when `DELTA != 0`) | `ydotool mousemove --wheel -- 0 DELTA` |

Exit codes: `0` on success, `1` when neither `zwlr_virtual_pointer_v1` nor `ydotool` is available, `2` on invalid subcommand or argument count (`Usage: trackpad-input {move X Y|click BUTTON|scroll DELTA}`).

## Optional Fallback Setup Script (`setup.sh`)

Only needed on compositors without `zwlr_virtual_pointer_manager_v1`:

1. Installs `ydotool` via `omarchy pkg add ydotool` if `ydotool` is not on `PATH`.
2. Adds `$USER` to the `input` group (`sudo usermod -aG input "$USER"`).
3. Enables `ydotool.service` (`systemctl --user enable ydotool.service`).

## Related

- [Getting Started with Omaglide](tutorial-getting-started.md)
- [How to Configure and Troubleshoot Omaglide](howto-setup-and-troubleshoot.md)
- [Input & Gesture Architecture](explanation-input-architecture.md)
