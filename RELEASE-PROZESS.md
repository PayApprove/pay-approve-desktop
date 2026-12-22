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

Die versionsunabhängige Kundenanleitung liegt unter `docs/PayApprove-Desktop-Installationsanleitung.pdf`. Für jedes neue Release wird sie zusätzlich mit dem versionsbezogenen Dateinamen im Ordner `docs` hinterlegt und über den Workflow
**Publish installation documentation** den Release-Assets hinzugefügt.
Mit der Datei `documentation-release.json` kann eine entsprechende
Dokumentationsveröffentlichung gezielt ausgelöst werden. Ein Update der
Dokumentation verändert keine EXE-Dateien oder EXE-Prüfsummen.

## Stabile Downloadlinks für Kunden

Für Kunden ausschließlich den versionsunabhängigen Link
https://github.com/PayApprove/pay-approve-desktop/releases/latest verwenden.
Die README auf der Hauptseite verweist dauerhaft auf diesen Link und enthält
keine fest verdrahteten EXE-Downloads. Git-Tags und ältere PDF-Anleitungen sind historische Momentaufnahmen. Die neue Kundenanleitung enthält ausschließlich den stabilen Downloadlink und keine statischen Prüfsummen; verwenden Sie diese Anleitung auch bei künftigen Releases. Bereits veröffentlichte Tags und geprüfte EXEs werden nicht nachträglich umgeschrieben. Nach jeder Veröffentlichung den
Latest-Link auf die neue Release-Version und die fünf erwarteten Assets prüfen.
