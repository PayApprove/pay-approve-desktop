# PayApprove Desktop für Windows

Kostenlose Freeware von **Rainer Ehrens** für die lokale Prüfung von
ADP-Zahlungsvorschlagslisten in Verbindung mit dem DocuBizz-Viewer.

Dieses öffentliche Repository dient der Bereitstellung der fertigen Windows-Versionen
und ihrer Dokumentation. Ein GitHub-Konto ist für den Download nicht erforderlich.

## Downloads – Version 0.1.1

Neu: Crystal-Reports-Zahlungsvorschlagslisten mit Skonto, Gutschriften und separatem Zahlungsbetrag. Kontrollsummen werden weiterhin geprüft.

| Datei | Verwendung |
| --- | --- |
| [Setup (64 Bit)](https://github.com/PayApprove/pay-approve-desktop/releases/download/v0.1.1/PayApprove-Desktop-Setup-0.1.1-x64.exe) | Installationsversion |
| [Portable (64 Bit)](https://github.com/PayApprove/pay-approve-desktop/releases/download/v0.1.1/PayApprove-Desktop-Portable-0.1.1-x64.exe) | Ohne Installation starten |
| [SHA256SUMS.txt](https://github.com/PayApprove/pay-approve-desktop/releases/download/v0.1.1/SHA256SUMS.txt) | SHA-256-Prüfsummen beider EXEs |
| [Installationsanleitung als PDF](https://github.com/PayApprove/pay-approve-desktop/releases/download/v0.1.1/PayApprove-Desktop-Installationsanleitung-0.1.1.pdf) | Kundenanleitung mit Downloadlinks |
| [Installationsanleitung (Markdown)](INSTALLATION.md) | Anleitung und Sicherheitshinweise |

[Alle veröffentlichten Versionen](https://github.com/PayApprove/pay-approve-desktop/releases) · [Aktuelles Release](https://github.com/PayApprove/pay-approve-desktop/releases/latest)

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

PayApprove Desktop wird als kostenlose Freeware bereitgestellt. Dieses
Download-Repository ist kein Open-Source-Angebot; das Entwicklungsrepository
bleibt privat.

Für die Übernahme eines geprüften Windows-Builds in eine dauerhaft verfügbare
Release-Version siehe [RELEASE-PROZESS.md](RELEASE-PROZESS.md).
