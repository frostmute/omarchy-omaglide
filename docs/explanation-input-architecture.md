# Input & Gesture Architecture

Why Omaglide is split into a QML overlay (`Panel.qml`), a `16` ms delta-batching timer, and a minimal Bash wrapper (`trackpad-input`) over `ydotool`.

## The problem

A touch-first virtual trackpad on Wayland has three competing constraints:

1. **Compositor isolation:** A Quickshell `PanelWindow` cannot directly warp or click the global Wayland pointer for other windows.
2. **Process-spawn overhead:** Touchscreens emit move events faster than a shell script can fork `ydotool` per event.
3. **Synthesized mouse events:** Wayland/Qt compositors often mirror touch events as synthesized mouse events, which causes double-clicks or broken two-finger taps if both touch handlers and `MouseArea` react to the same finger.

## The approach

```
Touch / Stylus ──▶ TapHandler / DragHandler (TouchScreen | Stylus) ─┐
                                                                      ├──▶ pendingX/Y/Wheel
Mouse          ──▶ MouseArea (Qt.MouseEventNotSynthesized only) ──────┘         │
                                                                                ▼ (16 ms Timer, if idle)
                                                                       trackpad-input ──▶ ydotool ──▶ /dev/uinput
```

### 1. Separating touch and mouse paths

In `Panel.qml`, `TapHandler` and `DragHandler` explicitly accept `PointerDevice.TouchScreen | PointerDevice.Stylus`, while `MouseArea` checks `mouse.source !== Qt.MouseEventNotSynthesized` and rejects synthesized events (`mouse.accepted = false`). Every physical device therefore flows through a single input path, reinforced by an `80` ms `click()` debounce.

### 2. Passive-grab two-finger tap detection

Qt Quick's `DragHandler` only becomes `active` once finger movement crosses the drag threshold, so a quick two-finger tap never activates `twoFingerScrollHandler`. Instead, `Panel.qml` watches `onGrabChanged` for `PointerDevice.GrabPassive` → `PointerDevice.UngrabPassive` while `!active` and dispatches a right click (`0xC1`) if `maxMove < 10` px.

### 3. Frame-paced delta batching (`16` ms)

Rather than spawning `trackpad-input` on every `onTranslationChanged` or `onPositionChanged`, `Panel.qml` accumulates `pendingX`, `pendingY`, and `pendingWheel` and flushes them on a `16` ms `Timer` only when `moveProcess` / `scrollProcess` is idle. `trackpad-input move` passes `--` before `X` and `Y` so negative deltas (moving left or up) are not parsed as `ydotool` flags.

## Trade-offs

- **External `ydotool` dependency vs. compositor-specific protocols:** Using `ydotool` + `/dev/uinput` works across Wayland compositors without custom Hyprland IPC, at the cost of requiring `input` group membership and `ydotool.service`.
- **Short-lived `Process` spawns vs. a persistent daemon:** Spawning `trackpad-input` per `16` ms batch keeps the backend stateless and ~20 lines of Bash, trading a small per-tick fork cost for zero daemon lifecycle management.
- **Session-only position persistence:** Setting `keepLoaded: true` in `manifest.json` preserves `userMoved` and `card` coordinates across open/close toggles during a session without writing a config file to disk.

## Alternatives considered

- **Unified `MouseArea` for touch and mouse:** Rejected because synthesized mouse events from touchscreens collide with multi-touch gesture handling and cause duplicate clicks.

## Related

- [Omaglide Reference](reference.md)
- [How to Configure and Troubleshoot Omaglide](howto-setup-and-troubleshoot.md)
