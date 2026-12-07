# How to Configure and Troubleshoot Omaglide

Task-focused instructions for binding Omaglide to a shortcut, verifying the `ydotool` backend, and resolving common input or positioning issues.

## Prerequisites

- Omaglide installed at `~/.config/omarchy/plugins/io.github.frostmute.onscreen-trackpad`
- `ydotool` installed and `setup.sh` already run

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

Run a small relative pointer move from a terminal to confirm `ydotool` and `/dev/uinput` permissions work:

```sh
~/.config/omarchy/plugins/io.github.frostmute.onscreen-trackpad/trackpad-input move 10 10
```

Your cursor should jump 10 pixels right and 10 pixels down.

## Verification

- Press your configured shortcut (or click **󰟸** on the bar) and confirm the Omaglide window toggles open and closed.
- Drag one finger on the pad and confirm the cursor moves smoothly.

## Troubleshooting

### Pad opens, but cursor never moves or clicks

1. Check that your user is in the `input` group:

   ```sh
   id -nG | tr ' ' '\n' | grep -x input
   ```

   If `input` is missing, re-run `setup.sh` and log out and back in.

2. Check that `ydotool.service` is active:

   ```sh
   systemctl --user status ydotool.service
   ```

   If it is inactive, start it with:

   ```sh
   systemctl --user enable --now ydotool.service
   ```

### `trackpad-input` exits with status `2`

`trackpad-input` prints `Usage: trackpad-input {move X Y|click BUTTON|scroll DELTA}` and exits `2` when called without a valid subcommand (`move`, `click`, `scroll`) or missing arguments. Ensure `move` receives both `X` and `Y` (for example, `trackpad-input move -5 0`).

### Window appears in an unexpected spot after screen rotation

Drag the top header bar to reposition, or double-tap/double-click the header bar to call `resetPosition()` and snap the card back to the bottom-right corner. Coordinates are clamped to screen bounds automatically on `PanelWindow` resize.

## Related

- [Getting Started with Omaglide](tutorial-getting-started.md)
- [Omaglide Reference](reference.md)
- [Input & Gesture Architecture](explanation-input-architecture.md)
