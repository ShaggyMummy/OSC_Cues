# OSC_Cues

`OSC_Cues` is an early Unreal Engine 5 prototype for triggering OSC cues in Resolume from SMPTE LTC timecode. It was built for Three Ribbon Studios.

The Unreal project is `OSC_Cues/OSC_CUES.uproject` (engine 5.0, Windows). It opens on the `OSC_Cues_level` map, reads timecode from audio at 29.97 fps, and stores Resolume cue lists in data tables such as `Resolume_OSC_Cues_4-9-24`.

## Superseded by LTC-OSC-Cues

This prototype is superseded by **[LTC-OSC-Cues](https://github.com/ShaggyMummy/LTC-OSC-Cues)**, a standalone Python desktop app that decodes SMPTE LTC timecode from audio and fires confirmed OSC cues to Resolume without needing Unreal Engine.

Use LTC-OSC-Cues for new work. This repository is kept as a reference for the earlier Unreal approach.
