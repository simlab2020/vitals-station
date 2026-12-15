# Vitals Station

A simulated patient monitor and electronic MAR for a nursing simulation lab.
Runs in a browser on lab iPads. No build step, no backend required, one file.

Each bed gets a station: a full-screen patient monitor with live ECG, pleth and
respiration waveforms, and a medication administration record for the patient in
that bed. An instructor console drives any station from a tablet.

![station](docs/station.png)

## Where settings live

Patients, the medication library, rooms, scenarios, colours, the shift clock and the
setup sheet are stored **in the database**, under `/config`. Build a patient on a PC in
the office and it is there on the tablet in the lab, and on every other machine. Any
device can edit anything.

Changes propagate live. A console subscribes to `/config`, so editing a patient's orders,
the medication library, the colours or the clock on one machine reaches a running
simulation on another within about a second — the console takes the change on board and
sends it straight to the rooms it is driving, and a station redraws its chart without
losing the doses already recorded. Adding or renaming **rooms** is the exception: a
station's identity comes from its link, so that needs a reload.

Each browser also keeps a copy. If the database is slow or unreachable the page falls
back to that copy and keeps working, and the next save pushes back up. Settings made
before the database was configured are lifted into it automatically on first load.

Three things stay deliberately local to the device, because they describe that device
rather than the lab: which room a console is driving, a station's own shift stamp when
it is running alone, and a station's medication log (which is mirrored to the console
anyway).

## Finding your way around

The home page is the hub, in three zones: **Run a session** (Set up the lab, Control
console), **Bedside monitors** (one tile per room, grouped), and **Build** (Rooms,
Patients, Scenarios, Colours). Every instructor page carries the same navigation bar
with the current page marked, so you can move between them without going back first.

Students only ever need their own station's link.

## What's in it

**Bedside monitor** — three swept waveforms and the numbers beside them: heart
rate, SpO2, NIBP with MAP, respiratory rate, temperature. Values outside their
alarm window flash.

An optional pulse tone sounds on each beat, and its pitch follows saturation the way a
real oximeter does — about a semitone per point below 100%, so 98% sounds at 784 Hz and
86% at 392 Hz. A desaturation is audible before anyone looks up at the screen.

Alarms use the burst pattern real monitors use rather than one long note. Three pulses,
repeating every 26 seconds, for a value outside its window. Five — three, a gap, then
two — repeating every 9 seconds for something urgent: asystole, V-fib, a saturation
below 85, or a rate under 40 or over 150. The burst stops on its own when the value
comes back into range. The same speaker button controls both the pulse tone and the
alarms.

Five rhythms, generated from waveform math rather than looped recordings, so a
rate change stretches the complex correctly:

| Rhythm | Built as |
|---|---|
| Sinus | summed Gaussians for P, Q, R, S and T |
| A-fib | P wave removed, fibrillatory baseline, R-R jittered ±28% per beat |
| V-tach | wide monomorphic complex, no P |
| V-fib | chaotic oscillation, no organised beat |
| Asystole | baseline with fine noise |

**Instructor console** — pick a station, set any value with the steppers, choose
a rhythm, or run a scenario. A scenario *trends* the vitals toward its
target over its run time, so students watch a patient deteriorate instead of
seeing the numbers jump. Scenarios: stable, hypovolemic shock, early sepsis,
respiratory distress, opioid oversedation, new A-fib with RVR, V-tach with a
pulse, arrest, post-op recovery.

**MAR** — a shift clock runs the medication schedule. By default it is simulated and
starts at 08:00, so the 0800 medications are due when the sim opens and the 0900s come
due during it. The start time and date are settable from the Setup page, or the clock
can simply follow real time.
Three worked examples ship with it, one per rotation — med-surg, OB and peds — each
with scheduled and PRN orders. The peds example carries a weight in the history and
weight-based doses, so the student has to check the maths. They are examples to copy or
delete, not fixtures.

Tapping a medication opens a confirmation showing the five rights, plus any
warning that applies: charted allergy, not yet time, past due, already given.
High-alert medications require a second-nurse verification before Give is
enabled. An allergy conflict does **not** block the dose — the student is allowed
to make the error, and it is recorded with a flag for debrief. Holding asks for a
reason.

Each example carries a deliberate trap: a sulfa allergy with furosemide ordered, an
NSAID allergy with ketorolac after a cesarean, and an amoxicillin allergy with
ampicillin after a tonsillectomy.

**Patients** — a built-in editor, reached from the console. Name, age, sex, admitting
diagnosis, medical history, allergies, and a medication list with dose, route and
either a scheduled time or a PRN reason. Two switches per medication mark it high
alert or set it as an allergy trap. Every patient is editable and removable, examples
included — the three that ship are seed data, not fixed entries. Delete all of them and
they stay deleted. The first edit
copies them into your roster, and a button restores any you have since deleted. Duplicate
sits next to Save for building a variant.

Patients travel to the stations inside the state message, so a bedside iPad needs no
roster of its own.

**Setup** — the whole lab on one screen. Turn on the rooms you are using, put a patient
in each bed, and choose whether that bed runs the vitals monitor, the medication chart,
or both. Pick a starting scenario and set the shift clock — a start time,
an optional date, or real time.

Two ways out of the sheet. **Start now** sends it to every room you turned on and starts
the shift clock with a clean medication record. **Save, start later** keeps the sheet
without touching the rooms, so a session can be built in advance and started when the
students arrive. Each room card carries an **Open monitor** link that opens that bed in
a new tab, alongside the link text for bookmarking. Bulk switches set every room to vitals-only, chart-only or
both in one tap.

Modules can also be switched mid-session from the console, which takes effect without
restarting the shift — useful when a scenario needs vitals added partway through.

**Colours** — the colour of each vital and its trace, set once and pushed to every room
the console is driving. Heart rate and the ECG share a colour, as do SpO2 and the pulse
trace, and respiration and its trace. Blood pressure, temperature and the out-of-range
alarm colour are set separately.

**Medications** — a formulary the lab draws from, grouped into IV fluids, IV infusions,
IV push, IV piggyback, oral, injection, inhaled and topical. Around sixty standard
entries ship with it, each with a name, a dose, a route and a high-alert flag. Dose is
free text on purpose, so `40 mg`, `125 mL/hr`, `20 units in 1000 mL LR` and
`per sliding scale` all fit.

When writing a patient's orders you pick from this list and then set the time or make it
PRN, rather than retyping the drug each time. A blank entry is still there for one-offs.

**Rooms** — every monitor is a bed, and beds belong to a room. Give each one a **Room**
(103, Bay 2) and a **Bed** (A, 1), and they group together everywhere: on the home page,
in Setup, in the room editor, and in the console, where the target list offers *all beds
in 103* as well as any single bed or the whole lab. That covers both cases — the same
patient in every bed of a room, or a different patient in each. A bed with no room still
works on its own. Each bed's link is derived from room and bed together.

Every bedside monitor carries an **Instructor** button that opens a console pinned to
that room alone — no room selector, nothing else reachable. The full console, opened
from the launcher, is the one that can target groups.

**Scenarios** — a second editor, same shape as the patient one. Name, a note, how many
minutes to reach the target, the six target values and a rhythm. Zero minutes applies
the numbers at once; anything higher walks them there. Copy a built-in scenario and
change its numbers, or build one from nothing.

**Log** — every dose given or held this shift, with time, reason and flags.

## Running it

Open `index.html`. That's the whole thing.

On GitHub Pages, push the file and turn Pages on under
**Settings → Pages → Deploy from a branch → main → / (root)**.

Then the links are:

```
https://<user>.github.io/<repo>/              launcher
https://<user>.github.io/<repo>/#room=4       bedside monitor for station 4
https://<user>.github.io/<repo>/#control      instructor console
```

Bookmark a station's link on the iPad at that bed and it opens straight back to
the same bed. Set those iPads to never auto-lock — the page asks for a screen
wake lock, but not every browser honours it.

In landscape on a full-size tablet the monitor and the MAR sit side by side. On
anything narrower they become tabs.

## Linking the console to the monitors

Without this, every station still works — the gear icon on a monitor sets its
own numbers and patient at the bedside. It is the remote control that needs a
sync layer.

1. Create a Firebase project and a Realtime Database.
2. Set its rules to allow your own path. Pick an unguessable one:

```json
{
  "rules": {
    "simlab7f3a": { ".read": true, ".write": true }
  }
}
```

3. Put the database URL plus that path at the top of `index.html`. If this repository
   came preconfigured for a lab, the line is already filled in:

```js
var FIREBASE_URL = "https://your-project-default-rtdb.firebaseio.com/simlab7f3a";
```

The console writes station state on change, with a heartbeat every five seconds;
monitors subscribe over server-sent events. No SDK and no API key — the database
REST endpoint is all it uses.

This is a lab-internal toy with a public path. Keep real patient data out of it.

## How the pieces fit

```
console  ──writes──>  /stations/<id>   ──streams──>  monitor
monitor  ──writes──>  /mar/<id>        ──streams──>  console
```

State is absolute, never incremental: every message carries the full picture, so
a station that joins late or drops out catches up on the next write. The shift
clock travels as the timestamp the shift started at, which means changing it
restarts the shift — the med log is keyed to it, so a new start time is a clean
record.

The med log also persists to `localStorage` per station, so an accidental
refresh mid-pass doesn't lose the record.

## Not in this version

- Camera barcode scanning for wristbands and medication labels (administration
  is tap-based here)
- Per-student instances on a shared iPad
- Instructor-set start dates

## Notes

The monitor skin is generic on purpose. It is not modelled on any manufacturer's
display, and the scenarios and patients are fictional.

## License

MIT — see [LICENSE](LICENSE).
