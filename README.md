# Vitals Station

A simulated patient monitor and electronic MAR for a nursing simulation lab.
Runs in a browser on lab iPads. No build step, no backend required, one file.

Each bed gets a station: a full-screen patient monitor with live ECG, pleth and
respiration waveforms, and a medication administration record for the patient in
that bed. An instructor console drives any station from a tablet.

![station](docs/station.png)

## What's in it

**Bedside monitor** — three swept waveforms and the numbers beside them: heart
rate, SpO2, NIBP with MAP, respiratory rate, temperature. Values outside their
alarm window flash. Optional pulse tone.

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
a rhythm, or run one of nine scenarios. A scenario *trends* the vitals toward its
target over its run time, so students watch a patient deteriorate instead of
seeing the numbers jump. Scenarios: stable, hypovolemic shock, early sepsis,
respiratory distress, opioid oversedation, new A-fib with RVR, V-tach with a
pulse, arrest, post-op recovery.

**MAR** — a simulated shift clock starts at 08:00 and runs in real time, so the
0800 medications are due when the sim opens and the 0900s come due during it.
Five patients, each with their own orders, scheduled and PRN.

Tapping a medication opens a confirmation showing the five rights, plus any
warning that applies: charted allergy, not yet time, past due, already given.
High-alert medications require a second-nurse verification before Give is
enabled. An allergy conflict does **not** block the dose — the student is allowed
to make the error, and it is recorded with a flag for debrief. Holding asks for a
reason.

Three of the five patients carry a deliberate trap: a sulfa allergy with
furosemide ordered, a penicillin allergy with cefazolin ordered, and a codeine
allergy with hydrocodone PRN.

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

3. Put the database URL plus that path at the top of `index.html`:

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
