# QNote for Omarchy

A standalone Omarchy shell plugin for the QNote sticky notes panel. It includes
a bar widget for opening and closing the panel. Existing notes remain in
`~/.config/omarchy/qnotes.json`.

## Install

Install the plugin from GitHub and place its widget in the right bar section:

```sh
omarchy plugin add https://github.com/zmata535-dev/qnote-omarchy.git --section right
```

The plugin ID is `io.github.zmata535-dev.qnote`. To place the widget later or move it to another
bar section, run:

```sh
omarchy bar put io.github.zmata535-dev.qnote --section right
```

## Update

Update the installed plugin with:

```sh
omarchy plugin update io.github.zmata535-dev.qnote
```

## Remove

Remove the plugin with:

```sh
omarchy plugin remove io.github.zmata535-dev.qnote
```

Removing the plugin leaves your notes in `~/.config/omarchy/qnotes.json` and
the saved panel side and note view in `~/.config/omarchy/qnote-settings.json`.

## Use QNote

Click the QNote bar widget or toggle the panel from a terminal:

```sh
omarchy-shell io.github.zmata535-dev.qnote toggle
```

To control it with keyboard shortcuts, add these to
`~/.config/hypr/bindings.lua` to open QNote with **Super+N** and switch its
saved side with **Super+Alt+N**:

```lua
o.rebind("SUPER + N", "QNote", "omarchy-shell io.github.zmata535-dev.qnote toggle")
o.bind("SUPER + ALT + N", "Toggle QNote side", "omarchy-shell io.github.zmata535-dev.qnote toggleSide")
```

When QNote is open, use **Up** and **Down** to select a note and **Ctrl+Tab** to
move keyboard focus to the next note's text box. Use **Enter** to edit the
selected note, **Page Up** or **Page Down** to scroll through the list, and
**Escape** to close QNote. Hover over a note to pin it; pinned notes stay at
the top of the list. Use the ↹ button in the panel header to move QNote between
the left and right sides of the screen. The chosen side, selected note, and
list scroll position are saved and restored when QNote opens.
