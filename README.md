# PayApprove Desktop für Windows

Kostenlose Freeware von **Rainer Ehrens** für die lokale Prüfung von
ADP-Zahlungsvorschlagslisten in Verbindung mit dem DocuBizz-Viewer.

Dieses private Repository ist ausschließlich für die Windows-Downloads und
deren Dokumentation bestimmt. Der Anwendungsquellcode wird hier nicht abgelegt.

## Downloads

- [Alle dauerhaft veröffentlichten Versionen](../../releases)
- [Installationsanleitung als PDF für Version 0.1.0](docs/PayApprove-Desktop-Installationsanleitung-0.1.0.pdf)
- [Installationsanleitung (Markdown)](INSTALLATION.md)
- [Windows-Build 0.1.0 (vorläufiges, zeitlich begrenztes ZIP-Artefakt)](https://github.com/PayApprove/payapprove/actions/runs/50826256396)
- [Verifizierte SHA-256-Prüfsummen für Build 0.1.0](SHA256SUMS-0.1.0.txt)

Jede veröffentlichte Version enthält:

| Datei | Verwendung |
| --- | --- |
| `PayApprove-Desktop-Setup-<Version>-x64.exe` | Installationsversion |
| `PayApprove-Desktop-Portable-<Version>-x64.exe` | Ohne Installation starten |
| `SHA256SUMS.txt` | SHA-256-Prüfsummen beider EXEs |
| `INSTALLATION.md` | Anleitung und Sicherheitshinweise |
| `PayApprove-Desktop-Installationsanleitung-<Version>.pdf` | Kundenanleitung mit Downloadlinks (ab Version 0.1.0) |

Windows 10/11, 64 Bit. Die EXEs sind bewusst **nicht digital signiert**.
Bei SmartScreen-Warnungen bitte die Anleitung beachten und keine
Windows-Schutzfunktionen deaktivieren. Prüfsummen ersetzen keine digitale
Herausgebersignatur.

## Datenhaltung

- Kundeneinstellungen im Windows-Benutzerprofil unter
  `%APPDATA%\PayApprove Desktop\customers.json`.
- DocuBizz-Autorisierungscode (Auto) mit Windows DPAPI verschlüsselt.
- Zahlungsvorschlagslisten und Prüfentscheidungen werden lokal verarbeitet.
- Nur der DocuBizz-Viewer benötigt eine Internetverbindung; das Kennwort
  wird nicht in PayApprove gespeichert.

## Veröffentlichung

Repository und Releases bleiben **privat**. Nur berechtigte GitHub-Nutzer
können sie herunterladen. Der Herausgeber kann die fertigen Dateien
anschließend direkt an seine Kunden weitergeben.

Für die Übernahme eines geprüften Windows-Builds in eine dauerhafte Release-Version
siehe [RELEASE-PROZESS.md](RELEASE-PROZESS.md).
