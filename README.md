# omarchy-smpltrckr

An [Omarchy](https://omarchy.org) bar widget for [smpltrckr](https://github.com/jbheren/smpltrckr), the ProTracker-style tracker for the terminal.

![The widget in the Omarchy bar while a song plays](media/widget-titre-defilement.gif)

While smpltrckr is open, the widget shows:

- ▶ or ■, and the song title in a fixed zone, scrolling in a loop while the song plays;
- a thin level bar in the accent colour of the current theme, with a smooth fall;
- a highlight when an AI agent is working in the song over MCP.

It hides itself when smpltrckr is closed. A click opens smpltrckr, or brings its window to the front.

## Install

You need smpltrckr 0.2.0 or later on your `PATH` ([releases](https://github.com/jbheren/smpltrckr/releases)).

```sh
omarchy plugin add https://github.com/jbheren/omarchy-smpltrckr.git --enable
```

The widget goes next to the clock by default. Update with `omarchy plugin update jbheren.smpltrckr`, remove with `omarchy plugin remove jbheren.smpltrckr`.

The title zone is 120 px wide; change it with `maxWidth` in the widget's entry of `~/.config/omarchy/shell.json`.

## How it works

smpltrckr writes a small JSON state file in `$XDG_RUNTIME_DIR` (song, playback, row, levels, agent activity), ten times a second while playing. The widget only reads it: nothing from the file is ever run as a command. The format is documented in the smpltrckr repository (`docs/etat.md`).

The widget is developed in the smpltrckr repository (`omarchy/plugin/`) and copied here so Omarchy can install it from git. `smpltrckr omarchy install-plugin` installs the same files.

## Licence

GPL-3.0-only, like smpltrckr.
