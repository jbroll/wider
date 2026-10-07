# Backlog

- Routing profiles other than walking. `PROFILE` in `src/route.js` is fixed at
  `foot-walking`.
- A second instance. Launching with a different `MAPPER_PORT` while one is
  running hands the URL to the running Chromium, then the second launcher's
  exit trap kills the server behind the new tab.
- Offline tiles and tile caching.
- Geocoding search. Commit 2a6f589 built a typeahead search box on over-coder's
  `/v1/autocomplete` and was reverted: over-coder finds nothing until a whole
  town name is typed, does not complete partial words, ignores `focus.point`,
  and has no named places. It needs a town filled in from the focus point and
  prefix matching on the last word first, or a typeahead geocoder such as
  Photon in its place.
- Reading the wider slot configuration.
- Per-style memory of the Text, Buildings and label color settings. One setting
  shared by all five styles is a statement about the screen, not about Liberty.
  What a style shows at a given zoom is mostly its own zoom-interpolated
  opacity and label collision, which the Buildings floor cannot reach, and
  beneath that the tiles have hard floors: buildings only exist from zoom 13,
  POIs from 11, road labels from 6.
- The vector source ends at zoom 14, so a close-up past that is magnified z14
  data rather than more detail.
- Pin `applyTweaks`'s structural sharing with a test. At the default tweaks it
  returns each unchanged layer by identity, not a copy, but the tests only
  compare by value, so a change that started allocating on every layer would
  still pass. Nothing depends on the identity today; the transform runs on
  every stepper move and every switch, so it is worth keeping.
- Report a source's TileJSON failure. A source that cannot fetch its TileJSON
  fires its error with a `sourceId`, so `main.jsx` treats it as a tile error and
  ignores it, leaving a blank map and a message only in the console. The Liberty
  style loads its vector source by TileJSON `url`, so this is the likeliest way
  to get a blank map with no explanation.
- Route a switch-time style-load failure to the toast instead of the blank-map
  message. A style that fetches successfully but fails to apply - an invalid
  body, or a failed sprite fetch - emits a bare error with no `tile` and no
  `sourceId`, so `main.jsx` classifies it as a style-load failure and blanks
  `#map`, taking the style control down with it. Fixing that means teaching
  the error handler which failures belong to a switch. A failed sprite fetch
  is worse than a blank map with no explanation: MapLibre fires styledata for
  it anyway (from the same chain's `.finally`), so `switchStyle` persists the
  id and moves the style select a tick after the error handler has already
  blanked `#map` - `styledata` is not the event that would prevent that, since
  it fires whether or not the sprite fetch succeeded.
- A switch whose `setStyle` produces no styledata - an invalid style, or a
  diff that yields no operations - leaves `switchStyle`'s wait pending and
  its `map.once('styledata')` listener registered forever. The stored id is
  silently left on whatever style was current before the pick, and the style
  select never snaps back, so it stays on the pick.
- Close the frame between `setStyle` and the styledata that moves the style
  select. A pick of the current style landing in that window takes
  `switchStyle`'s early return, does no `setStyle` of its own, and cancels the
  pending persist, leaving the new style drawn with the select on the old one
  and the old id stored. It is about one frame wide and it is the one case where
  the control does not show the style that is actually displayed.
- `attachRoute`'s refetch effect in `src/route.jsx` reads all of
  `places.value`, so editing or dragging a place that isn't selected still
  schedules a debounced refetch of an unchanged route. Comparing selected ids
  alone won't fix it - a marker drag of a selected place changes its
  coordinates without changing its id, and that case does need a refetch.
  The fix is to key the effect off a signature of the selected places'
  coordinates instead of the raw list.
