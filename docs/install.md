# Install

Covers wider and shooter. mapper has its own
[install.md](../mapper/docs/install.md).

## Requirements

- Tcl 9.0+, Tk
- The TkX package, which lives in jbr.tcl's `tkx/`. Its own requirements
  (critcl, the X11 libraries) are in that directory's README.
- `xrandr`, for shooter's monitor check
- For the wider GUI only: the `jbr::layout` and `jbr::func` packages from
  jbr.tcl, found through the module path `~/lib/tcl8/site-tcl`, and
  `/home/john/src/jbr.tcl/layout/layoutscroll.tcl`, which `wider.tcl` sources
  by that absolute path. The command-line options do not need them.

Some paths are hardcoded to the author's machine:

| Path | Where |
|---|---|
| `/home/john/bin/wish9.1` | `wider/wider.tcl` shebang and `shooter/shooter` |
| `/home/john/src/jbr.tcl/layout/layoutscroll.tcl` | `wider/wider.tcl` |

## Build

```bash
make -C ~/src/jbr.tcl/tkx install
```

Builds TkX and copies it to `~/lib/TkX/`, which is on the default `auto_path`
of a Tcl installed under `~`. Nothing in wider itself is built. wider and
shooter fail at `package require TkX` until TkX is installed.

## Configuration

| File | Written by |
|---|---|
| `~/.config/wider/slots.tcl` | the GUI's Save button, any edit in its window list, and `--generate` |
| `~/.config/wider/layout.tcl` | `wider.tcl --save` |
| `~/.config/autostart/wider-*.desktop` | `wider.tcl --autostart`, the GUI's Save button, and any edit in its window list |
| `~/.screenshot` | shooter, on exit |

The slot file format is in [wider/README.md](../wider/README.md#slots).

## Upgrade

```bash
git pull
```

Rebuild TkX as above when jbr.tcl's `tkx/` changes.
