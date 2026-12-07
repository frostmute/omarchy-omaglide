# How to Configure and Troubleshoot Omaglide

Task-focused instructions for binding Omaglide to a shortcut, verifying the `trackpad-input` backend, and resolving common input or positioning issues.

## Prerequisites

- Omaglide installed at `~/.config/omarchy/plugins/io.github.frostmute.onscreen-trackpad`
- A running Hyprland / wlroots Wayland session (or `ydotool` configured via `setup.sh` for fallback)

## Steps

### Bind a Hyprland toggle shortcut

1. Open `~/.config/hypr/hyprland.conf` and add a keybind targeting the plugin ID:

   ```ini
   bind = SUPER, T, exec, omarchy-shell shell toggle io.github.frostmute.onscreen-trackpad
   ```

2. Reload Hyprland without restarting your session:

   ```sh
   hyprctl reload
   ```

### Verify the `trackpad-input` backend directly

Run a small relative pointer move from a terminal to confirm virtual pointer injection works:

```sh
~/.config/omarchy/plugins/io.github.frostmute.onscreen-trackpad/trackpad-input move 10 10
```

Your cursor should jump 10 pixels right and 10 pixels down.

To force the `ydotool` fallback for testing:

```sh
OMAGLIDE_BACKEND=ydotool ~/.config/omarchy/plugins/io.github.frostmute.onscreen-trackpad/trackpad-input move 10 10
```

## Verification

- Press your configured shortcut (or click **󰟸** on the bar) and confirm the Omaglide window toggles open and closed.
- Drag one finger on the pad and confirm the cursor moves smoothly.

## Troubleshooting

### Pad opens, but cursor never moves or clicks

1. Verify `WAYLAND_DISPLAY` and `XDG_RUNTIME_DIR` are set in the shell environment and your compositor exposes `zwlr_virtual_pointer_manager_v1`.
2. If you are on a compositor without `zwlr_virtual_pointer_manager_v1`, ensure `ydotool` is set up:
   - Run `setup.sh`, then log out and back in so the `input` group takes effect:
     ```sh
     id -nG | tr ' ' '\n' | grep -x input
     ```
   - Check that `ydotool.service` is active:
     ```sh
     systemctl --user status ydotool.service
     ```
     If inactive, start it with `systemctl --user enable --now ydotool.service`.

### `trackpad-input` exits with status `1`

`trackpad-input` prints `Omaglide: neither zwlr_virtual_pointer_v1 nor ydotool is available.` to stderr and exits `1` when `zwlr_virtual_pointer_manager_v1` cannot be bound and `ydotool` is not on `PATH` (or when `OMAGLIDE_BACKEND=ydotool` is set without `ydotool` installed).

### `trackpad-input` exits with status `2`

`trackpad-input` prints `Usage: trackpad-input {move X Y|click BUTTON|scroll DELTA}` and exits `2` when called without a valid subcommand (`move`, `click`, `scroll`) or missing arguments.

### Window appears in an unexpected spot after screen rotation

Drag the top header bar to reposition, or double-tap/double-click the header bar to call `resetPosition()` and snap the card back to the bottom-right corner. Coordinates are clamped to screen bounds automatically on `PanelWindow` resize.

## Related

- [Getting Started with Omaglide](tutorial-getting-started.md)
- [Omaglide Reference](reference.md)
- [Input & Gesture Architecture](explanation-input-architecture.md)
