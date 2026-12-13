# Development

Covers wider and shooter. mapper has its own
[development.md](../mapper/docs/development.md).

## Layout

```
wider/            window arranger (Tcl/Tk)
  wider.tcl       entry point and command-line dispatch
  windows.tcl     win:: namespace, X11 operations over TkX
  slots.tcl       slot:: namespace, slot file, arrangement, autostart
  winlist.tcl     window list
  monitor.tcl     position polling, snapping, swaps
  ui.tcl          window and layout setup
shooter/          screenshot tool; shooter is the wish wrapper
mapper/           Node sub-project, separate docs
```

`windows.tcl` and `slots.tcl` open with an API listing for their namespace;
keep those headers current with the code.

## Build

Nothing to build. The TkX extension is in jbr.tcl; see
[install.md](install.md#build).

## Test

```bash
tclsh wider/test_units.tcl       # unit tests for windows.tcl and slots.tcl
tclsh wider/test_roundtrip.tcl   # saves the live layout to /tmp/test_layout.tcl and checks window positions round-trip
```

Both need TkX installed. `test_roundtrip.tcl` needs a running X11 session and
moves real windows.

No linter is configured.

## Release

None. Everything runs from the checkout.
