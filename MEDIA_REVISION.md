# ORBITRON V1.0.0 FINAL – documentation/media revision

Documentation-only update, 9 December 2026. All firmware source, tests, license notices and SD data are retained. The firmware archive has been repackaged solely to replace its documentation images and README and to include the original sound demo. Its ZIP checksum changes; the firmware code does not. No new build or hardware test was performed.

Dokumentationsrevision: Bilder in den zugehörigen Kapiteln ersetzt; MP4 unverändert übernommen. Die Startmenü-Aufnahme zeigt UNIVERSE, nicht die Boot-Splash-Grafik. Die in der Firmware eingebetteten Grafikdaten bleiben unverändert.

## Updating an existing repository / Vorhandenes Repository aktualisieren

Replace the prior documentation folders and firmware documentation with this revision; remove the previous `assets/gui/` and `assets/hardware/` contents and obsolete firmware preview PNGs before copying. Preserve `.git/` and user-supplied `schematic/` files. Upload the original MP4 as an additional GitHub release asset. Existing compiled firmware does not need to be rebuilt for this documentation change. Relative video links in the manuals resolve when the repository directory structure is preserved; PDF viewers may block external-file links.

Die alte Dokumentationsfassung bitte nicht lediglich mit der neuen zusammenkopieren: zuvor alte GUI-/Hardwarebilder und Firmware-Vorschau-PNGs entfernen. Eigene Schaltpläne und `.git/` beibehalten. Die MP4 zusätzlich als Release-Asset hochladen. Für relative Videolinks in Word/PDF muss die Ordnerstruktur erhalten bleiben. Manche PDF-Viewer blockieren lokale Dateilinks.
