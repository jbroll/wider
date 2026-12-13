# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Wider is a Tcl/Tk window arranger for X11 Linux desktops. It manages window positions using named "slots" with WM_WINDOW_ROLE identity, enabling reliable multi-window layouts and position swapping. The project also includes shooter, a screenshot capture tool, and mapper, a chromeless OpenStreetMap window. wider and shooter use TkX, a C extension for X11 features not available in standard Tk, which lives in jbr.tcl.

## Building and Running

```bash
# Install the TkX extension from jbr.tcl (requires critcl)
make -C ~/src/jbr.tcl/tkx install

# Run GUI with slot monitoring (default)
tclsh wider/wider.tcl

# CLI options
tclsh wider/wider.tcl --arrange    # Snap windows to slot positions
tclsh wider/wider.tcl --launch     # Launch missing apps from slots
tclsh wider/wider.tcl --generate   # Generate slots.tcl from layout.tcl
tclsh wider/wider.tcl --autostart  # Generate ~/.config/autostart/*.desktop files
tclsh wider/wider.tcl --save       # Save the current layout
tclsh wider/wider.tcl --restore    # Restore the saved layout

# Screenshot capture tool (requires 32-bit visual)
shooter/shooter

# Run tests
tclsh wider/test_units.tcl         # Unit tests (pure functions)
tclsh wider/test_roundtrip.tcl     # Integration test (window positioning)
```

## wider, TkX and shooter

Slot format, GUI buttons, monitor mode and autostart are documented in
[wider/README.md](wider/README.md). The TkX C extension's full API is in
`~/src/jbr.tcl/tkx/README.md`. The `win::` and `slot::` APIs are listed in
header comments at the top of `wider/windows.tcl` and `wider/slots.tcl`; those
headers are the reference, so update them with the code.

Quirks that bite:

- A slot is keyed by role, not by name, and one role holds a list of positions:
  `role -> {class C command CMD positions {{x X y Y w W h H} ...}}`.
  Two windows sharing a role is the normal case, and it is what makes them
  swappable.
- `wider/wmctrl.tcl` and the `wm::` namespace are gone. The code is split into
  `windows.tcl` (`win::`, X11 operations over TkX), `slots.tcl` (`slot::`,
  configuration and arrangement), `winlist.tcl`, `monitor.tcl` and `ui.tcl`.
- Nothing in `wider/` or `shooter/` runs until TkX is installed to `~/lib/TkX/`
  from jbr.tcl. A missing install surfaces as a `package require TkX` failure.
- shooter needs a 32-bit visual and must be started through the `shooter/shooter`
  wrapper, which passes `-visual "truecolor 32"` to wish.

## mapper

A Node/Preact/MapLibre subproject in an otherwise Tcl repository, with its own
doc set: [user manual](mapper/docs/user-manual.md) for the feature set,
[architecture](mapper/docs/architecture.md) for why it is built this way,
[development](mapper/docs/development.md) for build and test,
[backlog](mapper/docs/backlog.md) for open defects.

Quirks that bite:

- The app serves one built file. Editing `mapper/src/` changes nothing at
  runtime until `npm run build` rewrites `dist/index.html`.
- Never add a route, marker or overlay with `map.addSource`/`map.addLayer`.
  `map.setStyle` runs on every style switch, stepper move and color commit, and
  destroys anything added outside the style body. New map content goes in the
  pure transform chain in `src/styles.jsx` instead.
- A new Playwright spec must be added to `testMatch` in
  `playwright.config.js` or it silently never runs.
- Routing requests go to the relative path `ors/`, which `serve.js` (locally)
  or Apache (at `apps.rkroll.com/mapper/`) proxies to ORS. The deployed page
  must forward its `?token=` on every request; `directionsUrl` does that.
- The routing specs stub `ors/v2/directions/` with `page.route`, and
  `test/pw.js` aborts every non-loopback request, so tests never reach a real
  network service.
- Port 8737 is fixed on purpose: `localStorage` is origin-keyed, and every
  saved setting depends on the origin being stable across launches. Only one
  instance runs at a time.

## External Dependencies

- TkX from jbr.tcl (`tkx/`), which needs `critcl` and libX11, libXext, libXrender to build
- `xrandr` - Monitor enumeration (shooter only)
- Tcl 9.0+, Tk
- Node 22+ and `chromium` (mapper only)
