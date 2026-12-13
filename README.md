# wider

X11 window management tools in Tcl/Tk, plus a desktop OpenStreetMap window,
for people who want a fixed multi-window layout on an X11 desktop that puts
every window back in its place.

```bash
wider/wider.tcl --arrange    # move every window to its slot
```

## Install

wider and shooter need the TkX package from
[jbr.tcl](https://github.com/jbroll/jbr.tcl):

```bash
make -C ~/src/jbr.tcl/tkx install
```

## Components

- **[wider/](wider/)** - Window arranger using named slots with WM_WINDOW_ROLE identity
- **[shooter/](shooter/)** - Screenshot capture tool with transparent overlay UI
- **[mapper/](mapper/)** - Chromeless OpenStreetMap window with saved places, style controls, and walking routes. Node, with its own [docs](mapper/docs/).

## Docs

- [Install](docs/install.md)
- [Development](docs/development.md)
