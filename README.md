# Train

**Live → https://offport.github.io/Train/**

A single-page, static workout tracker. Three splits (A, B, C), each a list of exercises
with sets, a rep range and a rest time. You start a workout, record the weight and reps
of every set, and finish it. Finished workouts go to a log, and the Stats tab charts how
your volume moves over time.

![Train in the dark theme: a split, a workout in progress and the dashboards](docs/screenshot.png)

The numbers in the screenshot are made up.

## Privacy model

The page is static: no backend, no account, no sign-in. This repository holds only the
app and the exercise figures. It ships **no programme and no log** - the three splits
start empty. Everything you enter (splits, your own exercises, workouts) is saved in your
browser's localStorage under `train-data-v1` and never leaves it.

## Splits and the rotation

Each split tab is a plan. **Add exercise** opens the library of 302 exercises (search,
or filter by muscle); every one has a start and a finish figure. Per exercise you set the
number of sets, the rep range, the rest in seconds and the step the − / + buttons use.

The splits rotate A → B → C → A. The app opens on the split after the one you finished
last and says so; you can still start any split by hand. Splits with no exercises are
skipped.

## Set up with an AI chat

**Data → Set up with an AI chat** has a prompt to copy into Claude, ChatGPT, Gemini or
another AI chat. The AI starts by asking which of three people you are: you already have
a programme, you have trained before and want one built, or you are new and want to be
guided. It then asks the questions for that path, a few at a time: your goal, your
training history, how many days and minutes you have, your equipment, a short health
check, and what you like and refuse. It shows the plan, makes your changes and ends with
one block of JSON. Paste that block, or the whole answer, into the box on the same tab
and tap **Import**. It replaces the three splits and keeps your log.

The app builds the prompt, so it always carries the current exercise list. What you type
into the AI chat goes to that service, not to this app.

An AI chat does not always keep to a format, so the import is forgiving:

- It finds the JSON inside the chat text around it, and takes the last block if there
  are several.
- It reads typographic quotes, single quotes, comments, trailing commas and other key
  names (`exercises`, `name`, `rest_seconds`), and values such as `"3x10"` or `"2 min"`.
- A close name is matched to the library (`DB Bench Press`, `Pull Ups`, `Barbell Squat`).
  An exercise the library lacks becomes one of your own exercises. The message after the
  import names both.
- A cut-off answer, an answer shortened with "...", and the prompt's own example are
  refused. The message says what to send back to the AI, and a button copies that
  sentence.

The questions follow what coaches' intake forms and pre-exercise screening ask: the
topics of the PAR-Q+ and of ACSM's 2015 preparticipation screening (current activity,
known disease, symptoms), then goals, training history, equipment, availability and
preferences. None of it is medical advice. The prompt tells the AI to say so and to send
you to a doctor for certain answers.

## A workout

**Start** opens the split as a checklist. Each set row is filled with what you did last
time, so most sets are one tap: adjust the weight or reps with − / +, then tick it. A
ticked set shows whether it was up, down or the same as last time.

- **Rest timer**: starts when you tick a set, with the rest length of that exercise.
  +15 adds time, Skip ends it. It beeps and vibrates at the end (Data tab turns that off).
- **Notes**: a setup note per exercise in the plan (seat, grip, tempo), a note per
  exercise for today, and a note for the whole workout.
- **Hint**: when every set reached the top of the rep range last time, the card says to
  try more weight.
- You can add or remove sets, and add an exercise for today only.
- A workout in progress survives a reload or a closed tab.

**Finish** logs the ticked sets. Unticked sets are left out, after one confirmation.

## Dashboards

The **Stats** tab covers the last 4, 12 or 26 weeks, or all time:

- **Volume per workout**: one chart per split. Volume is weight × reps, added up.
- **Progress by exercise**: every exercise with a sparkline and the change against the
  session before. Tap one for its chart and a table of sessions. Exercises without a
  weight are charted by reps, seconds, distance or minutes.
- **Workouts per week** and **sets per muscle group**.

Every chart has a table view under it, and shows the exact numbers on hover, touch or
keyboard focus.

## Log

The **Log** tab lists every finished workout. Open one to read it, edit its date, split,
sets and notes, or delete it. **Export log (CSV)** downloads `train-log-YYYY-MM-DD.csv`
with one line per set (`date,split,exercise,set,weight_kg,reps,kind`); *Copy as text*
puts the same text on the clipboard.

## Import / export

**Data → Export to file** downloads `train-data-YYYY-MM-DD.json`: your splits, your own
exercises and the whole log. There are two ways back in:

- **Import programme** replaces the three splits and **keeps your log**. It reads a
  file the same forgiving way as the paste box above, so a saved AI answer works too.
- **Restore backup** replaces everything, the log included. It refuses a file with no log.

The file is plain JSON:

```json
{
  "v": 1,
  "unit": "kg",
  "snd": 1,
  "custom": [{ "id": "my-exercise", "n": "name", "mu": "back", "eq": "machine", "ty": "weight_reps" }],
  "splits": [
    { "name": "Split A", "items": [{ "e": "bench-press", "sets": 3, "lo": 8, "hi": 12, "rest": 90, "st": 2.5, "note": "" }] },
    { "name": "Split B", "items": [] },
    { "name": "Split C", "items": [] }
  ],
  "log": [
    { "id": "w1", "d": "2026-01-31", "s": 0, "sn": "Split A", "t0": 0, "t1": 0, "note": "",
      "x": [{ "e": "bench-press", "n": "Bench Press", "sets": [[20, 10], [20, 10]] }] }
  ]
}
```

- `splits`: exactly three are read. In an item, `e` is the exercise, `sets` the number of
  sets (1-12), `lo` and `hi` the rep range, `rest` seconds, `st` the − / + step and `note`
  the setup note.
- `log`: `d` is the date, `s` the split (0, 1 or 2), `sn` its name at the time, `t0` and
  `t1` the start and finish as Unix milliseconds (0 if unknown). Each set is
  `[weight, reps]`. For a timed exercise the second number is seconds; for a distance
  exercise the pair is `[km, minutes]`.
- `custom`: your own exercises. `mu` is one of `chest back lats upper shoulders biceps
  triceps forearms abs glutes quads hamstrings calves lower mobility`; `eq` one of
  `barbell dumbbell machine cable kettlebell bands bodyweight cardio`; `ty` one of
  `weight_reps bodyweight_reps assisted_bodyweight duration distance_duration`.

### Writing a programme by hand

A programme file needs only `splits`. The exercise can be given by its name as shown in
the Library tab, and the rep range as one text:

```json
{
  "splits": [
    { "name": "Split A", "items": [
      { "e": "Bench Press", "sets": 4, "reps": "6-8", "rest": 150 },
      { "e": "Lateral Raise", "sets": 3, "reps": "12-15" },
      "Plank"
    ] },
    { "name": "Split B", "items": [] },
    { "name": "Split C", "items": [] }
  ]
}
```

Anything left out gets a default (3 sets, 8-12 reps, 90 s rest). An exercise the library
does not know becomes one of your own exercises, and the app names it after the import.

`.gitignore` excludes `train-data*.json` and `train-log*.csv`, so an export dropped in
this folder is not committed.

## Units

Kilograms by default. **Data → Switch to lb** converts every logged weight.

## Themes

Light by default; the button in the top-right corner switches to dark and the choice is
remembered in that browser.

## Offline

After the first visit the app opens with no connection. The figures of the exercises in
your splits are saved automatically. **Data → Save all figures** fetches the rest, about
20 MB. On a phone, *Add to Home Screen* gives it its own icon.

## Running it

Serve the folder statically:

```bash
python -m http.server 8898
```

Opening `index.html` straight from disk also works, without the offline part.

## Credits

Exercise figures: [Workout Guide](https://github.com/bryllim/workout-guide) by Bryl Lim,
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), built on artwork from
[Everkinetic](https://github.com/everkinetic/data). They are redistributed unchanged.
Details in [NOTICE.txt](NOTICE.txt).
