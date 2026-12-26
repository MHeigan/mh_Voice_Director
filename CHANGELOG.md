# Changelog -- mh_Voice_Director

## 1.0.4 -- December 2026

### Improved -- quicker answers
- A complete command is acted on as soon as you fall silent: "go", "set in
  point", "start", a question to Rigby. A phrase that could go on ("photos
  three hundred ...") still waits to hear the rest.

### Improved -- clap start
- One clap starts the run now, in place of two. It can follow right after you
  speak.
- "start on clap" works as well as "on clap start".
- While the trigger is armed, the log notes the sudden sounds it hears.

### New -- the camera turned round
- The tilt mount has no front. CAMERA TURNED ROUND, in SET LIMITS..., clears
  the level, lowest and highest so they can be set for the camera as it faces
  now; "tilt up", the joystick and Rigby follow. SET LOWEST and SET HIGHEST
  ask when they notice the change by themselves, and these questions are
  answered on the screen. Set keys and P1-P6 again after a turn.

### Improved -- SET LIMITS
- The window now shows when it is reading, when to hold the camera still, when
  each limit is set and which one comes next. If the camera moves during a
  reading, the earlier limit is kept and the window asks for it again.
- Limits are set and cleared while the rig stands still; during a move the
  window asks you to wait.
- SET LEVEL also keeps a lowest or highest that was set on its own. After a
  firmware update of the tilt head that changes how it reports its angle, the
  window asks for all three limits again.

### New -- on the VOICE page
- Pan left / right: the camera's, or as you see it when
  you face the camera.

### Improved -- spoken moves and the log
- A spoken jog moves the axis you name, whichever way the joystick pad's
  PAN ONLY / TILT ONLY is set.
- "hold" now also ends a single move that is under way; "stop" ends anything.
- "tilt down" is recognised in more accents, and a move is still understood
  when its first word is clipped ("up ten degrees"). When a command is not
  caught, the tool says so, and asks when a duration came without its unit.
- The log lists each command it heard, what came of it, and how far a jog
  moved. Ordinary talk is not logged.
- When the chosen microphone is not connected, the VOICE page and the log say
  which one is used instead.

## 1.0.3 -- December 2026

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
  EXCITED buttons to try them. Each one plays at once, chirps on each stroke,
  and comes back to the same frame.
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
