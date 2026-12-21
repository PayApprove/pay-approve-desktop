# Release-Prozess – PayApprove Desktop

Dieses öffentliche Download-Repository enthält fertige, geprüfte Windows-Builds
und deren Dokumentation. Die Entwicklung erfolgt getrennt in einem privaten
Repository. Hier sind keine Zugangsdaten zum Entwicklungsrepository erforderlich.

## Veröffentlichung

1. Einen erfolgreichen Windows-Build vorbereiten.
2. Setup- und Portable-EXE sowie die beiden SHA-256-Prüfsummen kontrollieren.
3. Unter [Releases](../../releases) eine neue Version mit eindeutigem Tag
   (z. B. `v0.2.0`) veröffentlichen. Bestehende EXE-Dateien nicht überschreiben.
4. Beide EXEs, `SHA256SUMS.txt`, `INSTALLATION.md` und die versionsbezogene
   PDF-Installationsanleitung bereitstellen.
5. Die öffentlichen Downloadlinks und die Übereinstimmung der Prüfsummen prüfen.

Die automatisierte Veröffentlichung der Binärdateien wird vom privaten
Entwicklungsrepository aus gestartet. Alternativ kann ein berechtigter
Herausgeber die geprüften Dateien manuell als Release-Assets hochladen.

## Kundenanleitung

Die PDF liegt im Ordner `docs` und wird über den Workflow
**Publish installation documentation** den Release-Assets hinzugefügt.
Mit der Datei `documentation-release.json` kann eine entsprechende
Dokumentationsveröffentlichung gezielt ausgelöst werden. Ein Update der
Dokumentation verändert keine EXE-Dateien oder EXE-Prüfsummen.
