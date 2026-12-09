# MIDI Implementation – V1.0.0 FINAL

Same MIDI synthesis semantics as hardware-confirmed FIX3. DIN MIDI IN (31250 baud, RX17) and optional USB-MIDI 1.0 Device IN. Channel 1 fixed. No MIDI output or USB host. Pitch bend 14-bit, Note On/Off (velocity zero treated as Note Off). Program Change: CC32=0 FACTORY P000–031, CC32=1 USER U000–127. Invalid/unpopulated slots ignored. CC32 by itself only selects destination bank. PC loads cached patches, not SD. No external MIDI clock/transport, aftertouch synthesis, SysEx or sustain-pedal implementation. DIN running status accepted, realtime bytes ignored; USB channel voice CIN 8–14 checked; raw single-byte CIN F reconstructed with independent running status. Only cable 0 and channel 1 are accepted; aftertouch is parsed but ignored before queueing. System/SysEx/realtime not synthesized. Other channels ignored. CC120/123 share release-based all-off and reset LIVE override, including during Learn. They do not guarantee instantaneous zero output. Inner note-event ring has finite capacity (see README.md).

## MIDI MAP – Learn and storage

![ORBITRON MIDI MAP](../assets/gui/MIDI_MAP.jpg)

29 default learnable entries + 3 fixed entries (CC32,120,123). MIDI MAP can change CC, input min/max, clear or restore default, SAVE persists global OMC configuration; CC32 and 120–127 reserved. CC14 0–31 A,32–63 B,64–95 C,96–127 D. CC22/26 default input range 4–105, clamped outside range. CC29 0–63 release,64–127 live gate. CC28/52 axes alone do not activate override. Default assignments in `MIDI_DEFAULTS.csv` are unchanged from FIX3. System messages, arpeggiator and vector settings retain established behavior.

Program numbers are MIDI wire values (0-based). GUI loading/recall selects the corresponding bank, as before. PC does not change bank automatically. CC32 selects 0 FACTORY or 1 USER; values 2–127 ignored. Missing USER slots and FACTORY PC >31 do not load a fallback sound. `h` (DEBUG=1) now reports USB RX counters, last CH1 PC/CC32 and shared DIN+USB PC dispatch results. Diagnostics are disabled by default; enable ORB_SERIAL_DEBUG=1 in orbit_release_config.h and rebuild to use h. See README.md for limitations.
