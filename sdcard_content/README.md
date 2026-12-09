# ORBITRON · SD card content | V1.0.0 FINAL

## Deutsch

**Dieses Paket enthält zwei optionale Einzelzyklus-WAV-Dateien. Die 32 FACTORY-Presets befinden sich in der Firmware.** Es enthält keine künstlich erzeugten USER-Presets und keine persönlichen Einstellungen.

1. ORBITRON ausschalten, SD-Karte entnehmen und den kompletten vorhandenen Ordner `RTAL_ORBITRON` sichern.
2. Auf einer neuen FAT-kompatiblen Karte den Ordner `RTAL_ORBITRON` ins Stammverzeichnis kopieren, nicht den Ordner `sdcard_content` selbst.
3. Bestehende Karten unverändert weiterverwenden. Beispieldateien nicht über eigene WAV-Dateien kopieren.
4. Karte einsetzen, starten, FACTORY-Preset laden. USER-Slots sind anfangs leer. SAVE AS im Preset-Browser legt bei Bedarf den PRESETS-Ordner und die OPR-Datei an.
5. WT LAB: USER-Bank U1 oder U2, gewünschten Frame wählen, WAV bestätigen. GEN1/2 ASSIGN, anschließend bei inaktiven Stimmen SAVE. Das WAV-Beispiel importiert genau einen Frame. SAVE erzeugt die vollständige OWT-Bank. Vor Preset-SAVE geänderte referenzierte Bänke sichern.

```text
SD root/
└── RTAL_ORBITRON/
    ├── MIDI_README.txt         (Hinweis)
    ├── MIDI.OMC                (entsteht durch MIDI MAP SAVE)
    ├── LAST.ORL                (entsteht bei Recall-Speicherung)
    ├── PRESETS/                (U000.OPR … U127.OPR, bei Bedarf)
    └── WAVETABLES/
        ├── U01.WAV             (mitgeliefert)
        ├── U02.WAV             (mitgeliefert)
        └── U01.OWT … U08.OWT   (entstehen durch WT LAB SAVE)
```

WAV: RIFF/WAVE PCM signed 16-bit mono, ein Zyklus, 16–4096 Samples; empfohlen 128–1024. Keine Mehrzyklus- oder Stereo-Importe. OPR ist 766 Byte, OMC 99 Byte, ORL 12 Byte, OWT 25.616 Byte. CRC32 prüft die Integrität. Beim Boot werden Hauptdatei, BAK und TMP als Wiederherstellungskandidaten geprüft. Sicherungen und temporäre Dateien nicht voreilig löschen; nie während SD-Schreibvorgängen ausschalten oder die Karte entfernen. Kein Runtime-Remount. Bei SD-Fehlern zunächst ausschalten, Karte und Dateisystem prüfen. Eingebaute Factory-Klänge bleiben als Offline-Fallback verfügbar. Keine vollständige Stromausfallgarantie.

## English

This package contains two optional single-cycle WAV files, not a USER patch library. The 32 FACTORY patches are built into firmware. No personal presets or MIDI mappings are included.

1. Power off, remove the card, and back up the entire existing `RTAL_ORBITRON` directory, including BAK/TMP files.
2. On a new FAT-compatible card copy `RTAL_ORBITRON` into the card root, not its containing `sdcard_content` folder. Reuse an existing working card unchanged; do not overwrite personal WAV files with examples.
3. Insert the card before startup. Select a FACTORY patch; USER slots initially are empty. SAVE AS creates PRESETS and an OPR record as needed.
4. In WT LAB select U1 or U2 and a destination frame, confirm WAV, assign GEN1/2, then release notes and SAVE the complete USER bank as OWT. Save any modified referenced banks before saving the patch.

WAV files must contain one complete cycle, signed 16-bit PCM mono, 16–4096 samples (128–1024 recommended). WAV sample rate is not the oscillator pitch. Multi-cycle and stereo files are not supported. OPR 766 bytes, OMC 99 bytes, ORL 12 bytes, OWT 25,616 bytes; CRC32 integrity checks and primary/BAK/TMP recovery. Files are created by the corresponding save commands. Wait for writes and power off before removing the card. No runtime remount or complete power-loss guarantee. Factory sounds remain available if storage is offline.

## Included WAV examples / Mitgelieferte Beispiele

| File | Channels | Sample width | Samples | WAV rate |
|---|---:|---:|---:|---:|
| U01.WAV | 1 | 16 bit | 256 | 44100 Hz |
| U02.WAV | 1 | 16 bit | 256 | 44100 Hz |

Empty PRESETS directories may not be retained by Git. Firmware creates them when saving. License: GNU General Public License v3.0; see repository LICENSE and original notices.
