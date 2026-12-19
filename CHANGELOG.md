# Changelog -- mh_Voice_Director

## 1.0.3 -- release date

The first public release.

### New -- voice control
- Set the move by voice: jog ("pan left slow"; any word holds it, and a jog
  stops by itself after ten seconds), move by an amount ("tilt up ten
  degrees", "slide forward two centimetres"), and store, visit and clear keys
  ("set in point", "set key three", "go to key two", "clear key four").
- Anything that moves the rig is described first and waits a few seconds for
  "go"; settings change at once. Character mode's small answers are the one
  exception.
- "stop" halts all motion at any time, also while you are still saying it,
  and disarms the clap trigger. Esc and the STOP button always work.
- Modes by voice: timelapse, continuous timelapse, stop motion, real time and
  focus stack; photos, interval, duration, faster / slower, ease / smooth /
  linear, set near / far, step.
- Runs by voice: preview, start (with the path-clear question answered by
  "go"), continue, reshoot, how many left, say again, what can I say.
- Clap trigger: "on clap start" or "on clap go to key two"; two quick claps
  fire it once. It runs out after five minutes.
- Character mode: ask a question by name ("Rigby, are you ready?") and the
  rig answers with a nod, a head shake or an excited bounce, then returns to
  where it was. Nine names, smooth or exact style, three sizes, and YES / NO /
  EXCITED buttons to try them. On a linked rig each gesture practises once per
  spot and then plays from poses stored on the head.
- Replies as droid sounds (or Windows' own voice), and the VOICE page: a live waveform
  with every command lit up and captioned, what it heard, the move and the
  mode.
- Speech is recognised offline by Vosk, limited to the command words.
- Help -> Voice Commands (F1): every command, with COPY.

### From mh_Motion_Control
- Built on mh_Motion_Control's motion engine: the linked rig, keyframed
  Bezier moves on the stored positions P1-P6, Precision Tuning, tilt limits,
  RESHOOT LAST, and an XMP sidecar and a log row per photo. Unit names,
  tuning and tilt limits are shared with mh_Motion_Control.
- Cameras: digiCamControl or mh_Tether over USB, a watch folder for any
  brand, or the edelkrone shutter cable with File -> Import Card Photos.
- Help -> How do I..., a tooltip on every control, a log file for each day
  in Documents -> mh_tools -> mh_voice_director_logs (Help -> Open Log
  Folder), and Help -> Check for Updates.

Earlier versions were test builds and were not published.
