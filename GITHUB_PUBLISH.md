# GitHub-Veröffentlichung / Publishing checklist

Vor einem Update: siehe [Medienrevision](MEDIA_REVISION.md). Alte Bilddateien entfernen, `.git/` und eigene Schaltpläne beibehalten.

1. Den Inhalt dieses Repository-Ordners (README.md, README_EN.md, assets, docs, firmware, sdcard_content, release, LICENSE, CREDITS, LICENSE_NOTICES, FONT_LICENSE) in das gewünschte GitHub-Repository kopieren. Die README-Dateien nutzen relative Links, daher keine erfundene Repository-URL.
2. Eigene Schaltpläne und Hardwaredateien in `schematic/` ergänzen. Ein leeres Verzeichnis wird durch Git nicht gespeichert. Keine Schaltplan-Dateien erzeugt.
3. Die neuen GUI- und Gehäusebilder liegen in `assets/gui/` und `assets/hardware/`; die Sound-Demo in `assets/media/`. Die DOCX/PDF und READMEs enthalten die neuen Abbildungen in den zugehörigen Kapiteln.
4. Lizenz im Repository als GNU General Public License v3.0 beibehalten; ursprüngliche Lizenzvermerke nicht entfernen. Autor genkigenki ausdrücklich danken. Die Lizenzdatei liegt vollständig bei.
5. Nach abschließender Final-Hardwareprüfung (USB-PC, vier Stimmen, SD, Touch, Release Mode) Commit erstellen. Auf GitHub **Releases → Draft a new release**, Tag `V1.0.0`, Titel `ORBITRON V1.0.0 FINAL`. Text aus `release/RELEASE_NOTES.md` verwenden. Beide ZIP-Dateien aus `release/` und die MP4-Datei aus `assets/media/` als Assets hochladen; optional die PDFs und XLSX als zusätzliche Assets. SHA256-Werte vergleichen. Veröffentlichen erst nach eigener Prüfung.
6. Die relativen Links auf ZIP-Dateien funktionieren nach Kopieren im Repository. Wenn du stattdessen nur Release-Assets hosten möchtest, ersetze die betreffenden Links durch die tatsächlichen GitHub-Asset-URLs nach Erstellung des Releases. Kein Repositoryname oder Release-URL wurde angenommen.

English: copy the repository contents, add your own schematic files, complete final hardware validation, then create the `V1.0.0` release with the two ZIP assets, the MP4 sound demo and release notes. The package does not publish to GitHub automatically. No precompiled BIN was supplied.
