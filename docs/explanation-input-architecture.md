# Input & Gesture Architecture

Why Omaglide splits gesture recognition (`Panel.qml`), `16` ms delta batching, and a zero-dependency Wayland wire helper (`trackpad-input`) with `ydotool` fallback.

## The problem

A touch-first virtual trackpad on Wayland has four competing constraints:

1. **Compositor isolation:** A Quickshell `PanelWindow` cannot directly warp or click the global Wayland pointer for other windows.
2. **Vanilla Omarchy compatibility:** Vanilla Omarchy ships Python 3 and Hyprland, but does not ship `ydotool` or grant users `/dev/uinput` (`input` group) access by default.
3. **Process-spawn overhead:** Touchscreens emit move events faster than a helper process can be spawned per event.
4. **Synthesized mouse events:** Wayland/Qt compositors often mirror touch events as synthesized mouse events, which causes double-clicks or broken two-finger taps if both touch handlers and `MouseArea` react to the same finger.

## The approach

```
Touch / Stylus ──▶ TapHandler / DragHandler (TouchScreen | Stylus) ─┐
                                                                      ├──▶ pendingX/Y/Wheel
Mouse          ──▶ MouseArea (Qt.MouseEventNotSynthesized only) ──────┘         │
                                                                                ▼ (16 ms Timer, if idle)
                                                                       trackpad-input
                                                                         ├── Wayland zwlr_virtual_pointer_v1 (default)
                                                                         └── ydotool fallback (non-wlroots / OMAGLIDE_BACKEND=ydotool)
```

### 1. Separating touch and mouse paths

In `Panel.qml`, `TapHandler` and `DragHandler` explicitly accept `PointerDevice.TouchScreen | PointerDevice.Stylus`, while `MouseArea` checks `mouse.source !== Qt.MouseEventNotSynthesized` and rejects synthesized events (`mouse.accepted = false`). Every physical device therefore flows through a single input path, reinforced by an `80` ms `click()` debounce.

### 2. Passive-grab two-finger tap detection

Qt Quick's `DragHandler` only becomes `active` once finger movement crosses the drag threshold, so a quick two-finger tap never activates `twoFingerScrollHandler`. Instead, `Panel.qml` watches `onGrabChanged` for `PointerDevice.GrabPassive` → `PointerDevice.UngrabPassive` while `!active` and dispatches a right click (`0xC1`) if `maxMove < 10` px.

### 3. Frame-paced delta batching (`16` ms)

Rather than spawning `trackpad-input` on every `onTranslationChanged` or `onPositionChanged`, `Panel.qml` accumulates `pendingX`, `pendingY`, and `pendingWheel` and flushes them on a `16` ms `Timer` only when `moveProcess` / `scrollProcess` is idle.

### 4. Zero-dependency `zwlr_virtual_pointer_v1` with `ydotool` fallback

`trackpad-input` speaks the Wayland wire protocol directly over `$WAYLAND_DISPLAY` using Python's standard library (`socket`, `struct`), binding `zwlr_virtual_pointer_manager_v1` on Hyprland/wlroots compositors without external packages, `/dev/uinput` permissions, or a background daemon. It sends `axis_source` + `axis_discrete` + `frame` for scroll events (matching `ydotool`'s scroll sign) and finishes with `wl_display.sync` so the compositor processes the virtual pointer before the socket closes. If `zwlr_virtual_pointer_manager_v1` is absent (or `OMAGLIDE_BACKEND=ydotool` is set), it falls back to `ydotool`.

## Trade-offs

- **`zwlr_virtual_pointer_v1` default vs. `ydotool` only:** Eliminates `ydotool`, `input` group setup, and logout/reboot for Omarchy/Hyprland users while keeping `ydotool` available as a fallback for non-wlroots compositors.
- **Short-lived `Process` spawns vs. a persistent daemon:** Spawning `trackpad-input` per `16` ms batch keeps the backend stateless with zero daemon lifecycle management, at a small per-batch process spawn cost.
- **Session-only position persistence:** Setting `keepLoaded: true` in `manifest.json` preserves `userMoved` and `card` coordinates across open/close toggles during a session without writing a config file to disk.

## Alternatives considered

- **Unified `MouseArea` for touch and mouse:** Rejected because synthesized mouse events from touchscreens collide with multi-touch gesture handling and cause duplicate clicks.
- **`hyprctl` pointer dispatchers:** Rejected because `hyprctl` supports `movecursor` only and has no mouse click or scroll wheel dispatchers.

## Related

- [Omaglide Reference](reference.md)
- [How to Configure and Troubleshoot Omaglide](howto-setup-and-troubleshoot.md)
