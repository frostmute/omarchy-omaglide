# Getting Started with Omaglide

Install Omaglide and move your cursor with touch gestures on Omarchy / Hyprland with zero extra packages.

## What you'll need

- An Omarchy Linux desktop with `omarchy` and `omarchy-shell` (or any Wayland compositor supporting `zwlr_virtual_pointer_manager_v1`)
- A touchscreen or stylus device (or a mouse for fallback testing)

## Step 1: Install the plugin

Install and enable Omaglide from the repository:

```sh
omarchy plugin add https://github.com/frostmute/omarchy-omaglide.git --enable
```

This downloads the plugin into `~/.config/omarchy/plugins/io.github.frostmute.onscreen-trackpad` and registers its bar widget and overlay panel.

## Step 2: Open and test the trackpad

Toggle Omaglide from the Omarchy bar by clicking the **󰟸** icon, or run:

```sh
omarchy-shell shell toggle io.github.frostmute.onscreen-trackpad
```

The floating trackpad opens in the bottom-right corner. Try these gestures right away:

- **Move cursor:** Drag one finger across the pad.
- **Left click:** Tap once with one finger (or tap **Left click**).
- **Right click:** Tap with two fingers (or tap **Right click**).
- **Scroll:** Drag two fingers vertically.
- **Reposition:** Drag the top header bar; double-tap the header bar to snap back to the bottom-right corner.

## Optional: `ydotool` fallback for non-wlroots compositors

If your compositor does not advertise `zwlr_virtual_pointer_manager_v1`, run the bundled setup script and log out and back in:

```sh
~/.config/omarchy/plugins/io.github.frostmute.onscreen-trackpad/setup.sh
```

## What you built

You now have a working Wayland virtual trackpad with zero-dependency pointer injection that persists its dragged position during your session and stays clamped on screen across rotation or resolution changes.

- Next: see [How to Configure and Troubleshoot Omaglide](howto-setup-and-troubleshoot.md) for Hyprland keybindings and common fixes.
- Technical details: see the [Omaglide Reference](reference.md).
