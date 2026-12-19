# mh_Voice_Director v1.0.3

Voice control for edelkrone HeadONE and SliderONE moves on Windows. Shape the
move with spoken commands, pick timelapse, stop motion, real time or focus
stack, then say "go" -- or clap twice. The rig answers with droid sounds, the
screen shows a live waveform with every command captioned, and "stop" halts
all motion at any time. Speech is recognised offline, on this computer: no audio is recorded, stored or sent anywhere.

> mh_Voice_Director is not made or endorsed by edelkrone, but is an example of what's possible with the edelkrone SDK.

## Download

**[Download the latest release](https://github.com/MHeigan/mh_Voice_Director/releases/latest)** -- `mh_Voice_Director_v1_0_3.zip`,
with the User Manual and the Quick Start (every command on one page) inside.
Unzip anywhere and run the exe; no installer is needed.

## Features

- **Set the move by voice** -- jog with "pan left slow" (any word holds it),
  move precisely with "tilt up ten degrees" or "slide forward two
  centimetres", and store keys with "set in point", "set key three", "go to
  key two" and "clear key four".
- **Moves wait for "go"** -- every move is described first and waits a few
  seconds for "go"; settings change at once. "stop" acts while you are still
  saying it, and Esc and the STOP button always work.
- **Pick the mode** -- "mode time lapse", "continuous", "stop motion", "real
  time" or "focus stack", then the settings: "photos three hundred",
  "interval five seconds", "duration one hour", "twenty percent faster",
  "ease", "set near", "step half a millimetre".
- **Run it** -- "preview", "start" (it says what it will do and asks if the
  path is clear), "continue" for the next stop-motion frame, "reshoot" to take
  the last photo again, "how many left", "say again".
- **Clap trigger** -- "on clap start", then two quick claps start the run from
  across the room. It fires once, runs out after five minutes, and "stop"
  disarms it.
- **It answers** -- every reply gets a droid sound (a trill when a move waits
  for "go", a falling one when it can't), with the words on screen, so a
  misheard word gets noticed. Windows' own voice can read them instead.
- **A character** -- tick Character mode and ask by name: "Rigby, are you
  keen to shoot something cool?" gets a nod, "Rigby, are you tired?" a head
  shake, "Rigby, what do you think?" gets excited. Quick gestures, started
  without "go", that end where they began: on a linked rig each one practises
  once per spot, then plays from poses stored on the head. Three sizes.
- **See what it heard** -- a live waveform of the microphone, with each
  command lit up and captioned the way the tool understood it.
- **Offline** -- speech is recognised on the computer by the Vosk recogniser,
  limited to the command words; nothing you say leaves the PC.
- **Built on mh_Motion_Control's motion engine** -- the pan head, slider and
  tilt head linked as one rig, keyframed Bezier moves on the stored positions
  P1-P6, Precision Tuning, tilt limits, and an XMP sidecar per photo with the
  position it was actually taken at. The MOTION and FOCUS STACK tabs work by
  hand too.
- **Any camera** -- Nikon and Canon over USB through digiCamControl or
  mh_Tether (the free companion app, with a histogram, focus peaking and zebra
  on every photo), any brand through its maker's tethering software (watch
  folder), or a shutter release cable from the units' camera port, with File
  -> Import Card Photos afterwards.
- **Help** -- Help -> Voice Commands (F1) lists every command, Help -> How do
  I... gives each kind of shoot in a few steps, a tooltip on every control, a
  log file per day (Help -> Open Log Folder).
- **Update check** -- Help -> Check for Updates reads this repository's
  releases page.

## Distribution

The release zip holds:

| File | |
|---|---|
| `mh_Voice_Director_Win_x64_v1_0_3.exe` | the program -- unzip and double-click |
| `mh_Voice_Director_v1_0_3_User_Manual.pdf` | user manual |
| `mh_Voice_Director_v1_0_3_Quick_Start.pdf` | quick start, with every command |
| `License_Agreement.pdf`, `License.txt` | licence terms |
| `README.txt` | quick start |
| `THIRD_PARTY_NOTICES.txt` | open-source notices |
| `SHA256SUMS.txt`, `release_manifest.cat`, `manifest.json`, `release_info.txt` | checksums and signed catalogue |
| `_internal\` + hidden files | runtime files and the speech model -- do not modify |

No installer, Python or other software is needed.

## Quick start

1. Unzip anywhere and double-click the exe. Close the edelkrone phone app and
   mh_Motion_Control first -- a unit talks to one program at a time.
2. Plug in a microphone (a wireless lapel microphone with a USB receiver works
   well) and choose it on the **VOICE** page.
3. **CONTROL** tab: **SCAN**, tick the units, **CONNECT**, set *Use as* on a
   HeadONE. With a tilt head, set the tilt limits; **PRECISION TUNING**:
   **TUNE MY GEAR** once per set-up. Tuning and limits from mh_Motion_Control
   carry over.
4. Speak: "pan left five degrees" ... "go"; "set in point", move the rig, "set
   out point"; "mode time lapse", "photos three hundred", "duration one hour";
   "start" ... "go". Say "stop" or press Esc to halt all motion.

## System requirements

| Item | Requirement |
|---|---|
| Windows | 10 or 11, 64-bit |
| Bluetooth | Bluetooth LE -- built in, or a USB adapter |
| edelkrone gear | HeadONE and / or SliderONE |
| Microphone | any Windows recording device; a close one (lapel or headset) works best |
| Language | commands are spoken in English |
| Camera (optional) | Nikon / Canon over USB via digiCamControl or mh_Tether (both free), any brand via its own tethering software, or a shutter release cable from a unit's camera port (photos stay on the card) |
| Screen | 1920 x 1080 or larger |

## Supported formats

Photos stay in whatever format the camera saves (JPEG, RAW, TIFF). The tool
writes an XMP sidecar per photo with the measured position, and CSV session
logs.

## Licence

Free software, (C) 2026 Martin P. Heigan, licensed
[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode). See [LICENSE.md](LICENSE.md).

edelkrone, HeadONE and SliderONE are trademarks of their owner. digiCamControl, Canon, Nikon, Windows and other names are the property of their owners and are used only to describe compatibility. Speech recognition by Vosk (Alpha Cephei), used under the Apache 2.0 licence. The droid reply sounds are licensed from AudioJungle (Envato) and are not covered by the program's CC BY-NC-ND licence.

## Security

The exe is signed with a Certum code signing certificate, RFC 3161 timestamped, and was submitted to Microsoft (WDSI) and VirusTotal
before release. Each release carries `SHA256SUMS.txt` and a signed catalogue
(`release_manifest.cat`).

## Keyboard shortcuts

| Key | Action |
|---|---|
| Esc | STOP -- halts all motion on every unit |
| F1 | Voice Commands -- every command, with COPY |
| Ctrl+J | RIG CONTROL -- joysticks, P1-P6 and STOP over every tab |
| Ctrl+Z | undo a key change on the MOTION tab |
| Shift (while dragging a joystick) | keep to the axis you started on |
| Ctrl+Q | exit |

## Safety

The tool moves real equipment, also on spoken commands. Keep the motion path
clear of people and objects. Anything that moves the rig waits for "go" --
apart from character mode's small answers, which end where they began -- but
speech can be misheard: keep Esc or the STOP button within reach.

## Help

The User Manual, the Quick Start, Help -> Voice Commands (F1) and Help -> How
do I... in the program answer most questions, and every control has a
tooltip. Help -> Check for Updates tells you when there is a new version.

## Web page

<https://anti-matter-3d.com/voice-director/> -- the demo video, what it does, and the download.

## More tools

<https://anti-matter-3d.com/tools/>
