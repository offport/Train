# Train - notes for Claude Code

Static workout tracker. Sibling of `offport/Macro`: served files live on GitHub (Pages),
user data lives only in the browser. No backend, no account, no authentication.

## Hard rules

- **No training data in this repo.** None of the owner's programme, weights or log in any
  committed file, including examples, tests, screenshots and this file. The app ships with
  three empty splits. Examples use made-up round numbers; screenshots use the placeholder
  data from the test folder's `demo.py`.
- The repo is **public**. Nothing personal goes in it.
- `.gitignore` excludes `train-data*.json`, `train-log*.csv`, `data/`, `*.local.json`.
  Keep it that way.
- Default theme is light (plain white). Dark is opt-in via the top-right button.
- One self-contained `index.html`: inline CSS and JS, no build step, no dependencies.
  It is edited directly; there is no separate source.
- The figures in `ex/` are CC BY-SA 4.0. Keep `NOTICE.txt` and the credit line on the Data
  tab. Do not edit the image files (that would make an adaptation, with its own duties).
- README screenshots: dark theme only, one wide image.

## Files

- `index.html` - the whole app, the exercise list included (`const LIB`, one line per
  exercise: `id|Name|muscle|equipment|kind|commonness|stretch`, the middle three as
  indexes into `MU`, `EQ`, `TY`)
- `sw.js` - service worker. Shell cache `train-shell-v1`: answered from the cache at once
  and refreshed in the background, so a new `index.html` shows on the second launch after
  a push with no version bump. Figures cache `train-ex-v1`: cache-first, never refreshed.
  Bump the shell name only if the list of shell files changes.
- `ex/<id>/1.png`, `3.png` - start and finish figure of each of the 302 exercises, 512 px,
  white line art on transparent. The light theme inverts them with CSS.
- `manifest.webmanifest`, `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` -
  white dumbbell on a dark tile. `icon-180.png` is the iPhone home-screen icon; iOS needs
  PNG. The PNGs have square corners so iOS can apply its own mask.
- `NOTICE.txt` - credit and licence for the figures and the exercise list
- `docs/screenshot.png` - the README image
- `README.md` - user-facing docs, including the file formats
- `.nojekyll` - Pages serves the folder as it is

Kept outside the repo, in the owner's scratch area (`BotPlayground\Train`):

- `tests/run.py <repo>` - the browser suite (Playwright for Python, headless Chromium)
- `tests/sw_update.py`, `webkit_smoke.py`, `a11y.py`, `readme_examples.py` - smaller checks
- `tests/live.py` - the same kind of check against the published site
- `tests/shots.py <repo> <out> <w> <h>` - a screenshot of every view in both themes
- `tests/readme_shot.py <repo> <png>` - rebuilds `docs/screenshot.png`
- `tests/demo.py` - placeholder data; `tests/serve.py` - loopback server
- `tools/make_lib.py` - rebuilds the exercise list from the MuscleDeck project's `data` folder;
  paste its output between the backticks of `const LIB`
- `tools/render_icons.py` - renders the PNG icons from `icon.svg`

## How the app works

- State `S` in localStorage key `train-data-v1`; theme in `train-theme`.
- Shape: `{v, unit, snd, custom[], splits[3], log[], active}`
  - split: `{name, items[]}`; item: `{e, sets, lo, hi, rest, st, note}` - `e` exercise id,
    `lo`-`hi` the rep range (seconds for a timed exercise), `rest` seconds, `st` the
    − / + step in the current unit
  - custom: `{id, n, mu, eq, ty}` as plain words
  - log session: `{id, d, s, sn, t0, t1, note, x[]}`; `x`: `{e, n, sets:[[a, b], ...],
    note?}` plus `ty` and `mu` when the exercise is not in the library, so the log still
    reads right after an own exercise is deleted
  - a set `[a, b]` is `[weight, reps]`; timed: `[weight, seconds]`; distance:
    `[km, minutes]`
  - active (the workout in progress): `{s, sn, t0, note, rest:{end, tot}|null, x[]}` with
    `x`: `{e, n, note, cue, rest, st, tg:[sets, lo, hi], sets:[{w, n, ok}]}`. It is saved,
    so it survives a reload, and it is left out of exports.
- `normalize(o, skip, more)` validates and cleans anything loaded or imported. Any new
  state field must be added to both `blank()` and `normalize()` or it will be dropped on
  load.
- Tabs: three splits, Log, Stats, Library, Data.
- Rendering is full `innerHTML` re-render via `render()`; `commit()` = save + render.
  Events are delegated on `document` (click / input / change / submit) using `data-*`
  attributes. All user text goes through `esc()`.
- Typing does not re-render. The `input` handler updates `S` and saves a moment later
  (`later()`), because iOS does not blur a field when a button is tapped and a re-render
  would destroy the field the user is moving to. Only `#clk`, `#rc` and `#rb` are updated
  by the 500 ms ticker.
- The rest timer is judged by the clock (`rest.end`), not by a timeout, so it is right
  after the phone slept.
- Messages show in the sticky bar under the tabs, so they are seen in a long workout.
- Destructive actions take two taps (`arm`); leaving the tab disarms them.
- Weights are stored in the user's unit. Switching units converts every logged weight.
- Volume is weight × reps, for the kinds `weight_reps` and `bodyweight_reps` only.
- Rotation: `nextUp()` is the split after the last finished one, skipping empty splits.
- Dashboards: inline SVG built by `lineChart` and `weekChart`; periods are whole weeks
  from Monday. Split colours `--sA --sB --sC` were checked with the dataviz palette
  validator in both themes; the dark ones differ from the UI accent on purpose. Text never
  wears a split colour. Every chart has a table under it and one tooltip layer (`#tip`)
  for pointer, touch and keyboard.
- A `<button>` with no `type` is a submit button. The click handler tells the form's
  button apart with `getAttribute('type')`, not `.type`.

## Status

- Published 2026-12-26: https://github.com/offport/Train, live at
  https://offport.github.io/Train/
- **Browser-tested 2026-12-26: 150/150 passed, no console or page errors.** Headless
  Chromium at 393x851 and 360x740. Covered: first paint and empty states, seven tabs with
  no clipping and no sideways scroll, library search and filter, building a split,
  steppers and their clamps, own exercises, a full workout (validation, carry-forward,
  rest timer with +15 and Skip and its own end, notes, add and remove sets and exercises,
  reload mid-workout, finish and discard), the rotation, last-time comparisons, the log
  (open, edit, delete, CSV, clipboard), export, both imports, rejection of broken and
  wrong-shape files with data left intact, unit switch both ways, every dashboard number
  against the log, tooltips by pointer and keyboard, the period filter, themes, escaping
  of imported text, two-tap erase, the service worker, offline launch and logging, and
  saving all 604 figures.
- Also passed: service-worker update flow 7/7, WebKit with iPhone 13 and iPhone SE
  profiles 17/17, control names and focus ring, the README's JSON examples 8/8, and the
  published site 9/9 (opens empty, service worker scoped to `/Train/`, offline launch).
- Still unverified: **a real phone**. WebKit here is emulation. Check on the phone: Add
  to Home Screen icon and name, the keyboard on the set fields, the beep and vibration at
  the end of a rest, and a launch in aeroplane mode.

## Writing an import file by hand

The owner plans to hand over a programme as text and get back a file to import. Traps:

- An exercise is matched by library id, by exact name (any case), or by a name that turns
  into an id (`Pull-up` → `pull-up`). **Anything else is left out.** The app lists what it
  left out in the message after the import; read it.
- Check names against `const LIB` before handing a file over. The library has close
  pairs (for example several bench presses and rows).
- **Import programme** keeps the log. **Restore backup** replaces everything and needs a
  `log` array. Give a programme file to Import programme.
- An exercise the library lacks goes in `custom` with an `id`, and the split refers to
  that `id`.
- `st` is in the file's `unit`. If the file's unit is not the browser's, steps fall back
  to the default.
- Only the first three splits are read; the same exercise twice in a split is kept once.

Check a generated file by importing it in a scratch browser profile and confirming the
exercise count per split, before handing it over.

## Ideas not built

- Effort (RIR) per set, heaviest-set and estimated-1RM charts: the owner chose not to
  have them (2026-12-26)
- More than three splits
- Supersets
- Merge-on-import for the log
