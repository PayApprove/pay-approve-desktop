# PayApprove Desktop für Windows

Kostenlose Freeware von **Rainer Ehrens** für die lokale Prüfung von
ADP-Zahlungsvorschlagslisten in Verbindung mit dem DocuBizz-Viewer.

Dieses öffentliche Repository dient der Bereitstellung der fertigen Windows-Versionen
und ihrer Dokumentation. Ein GitHub-Konto ist für den Download nicht erforderlich.

## Aktuelle Windows-Version herunterladen

**[Hier immer die neueste PayApprove-Desktop-Version herunterladen](https://github.com/PayApprove/pay-approve-desktop/releases/latest)**

Dieser Link führt bei jeder Veröffentlichung automatisch zur neuesten freigegebenen Version. Bitte unter **Assets** die gewünschte Datei auswählen:

| Datei | Verwendung |
| --- | --- |
| `PayApprove-Desktop-Setup-<Version>-x64.exe` | Installationsversion |
| `PayApprove-Desktop-Portable-<Version>-x64.exe` | Ohne Installation starten |
| `SHA256SUMS.txt` | SHA-256-Prüfsummen beider EXEs |
| `PayApprove-Desktop-Installationsanleitung-<Version>.pdf` | Kundenanleitung mit dauerhaftem Downloadlink |

Bitte immer die EXE und die Prüfsummendatei aus **demselben Release** verwenden. Versionsgebundene Links bleiben auf die jeweilige historische Version festgelegt. Die neu gestaltete Kundenanleitung verweist dauerhaft auf das jeweils neueste Release. GitHubs automatisch erzeugte „Source code“-Archive enthalten keine Windows-Installationsdateien.

[Alle veröffentlichten Versionen (Archiv)](https://github.com/PayApprove/pay-approve-desktop/releases) · [Installationsanleitung (aktuelle Fassung)](https://github.com/PayApprove/pay-approve-desktop/blob/main/INSTALLATION.md)

**[Kundenanleitung als PDF](https://github.com/PayApprove/pay-approve-desktop/blob/main/docs/PayApprove-Desktop-Installationsanleitung.pdf)**

PayApprove Desktop unterstützt Crystal-Reports-Zahlungsvorschlagslisten mit Skonto, Gutschriften und separatem Zahlungsbetrag.

Windows 10/11, 64 Bit. Die EXEs sind bewusst **nicht digital signiert**.
Bei SmartScreen-Warnungen bitte die Anleitung beachten und keine
Windows-Schutzfunktionen deaktivieren. Prüfsummen ersetzen keine digitale
Herausgebersignatur.

## Updateprüfung

Ab 0.1.2 erscheint bei einer neuen Version ein gelber Hinweis in der Kopfzeile. Ein Klick öffnet die offizielle Downloadseite. Die automatische Prüfung lässt sich unter Kundeneinstellungen → Software-Updates deaktivieren. Die manuelle Prüfung bleibt möglich. Bei fehlender Verbindung läuft die lokale Prüfung weiter. Laufende Prüfungen vor einem Update abschließen und die Prüfsumme der neuen EXE kontrollieren.

## Datenhaltung

- Kundeneinstellungen im Windows-Benutzerprofil unter
  `%APPDATA%\PayApprove Desktop\customers.json`.
- DocuBizz-Autorisierungscode (Auto) mit Windows DPAPI verschlüsselt.
- Zahlungsvorschlagslisten und Prüfentscheidungen werden lokal verarbeitet.
- Der DocuBizz-Viewer benötigt eine Internetverbindung; das Kennwort
  wird nicht in PayApprove gespeichert.
- Die optionale Updateprüfung fragt öffentliche Release-Metadaten bei GitHub ab,
  ohne Kunden-, Zahlungs- oder Zugangsdaten zu übertragen. Kein GitHub-Konto oder
  Token erforderlich.


## Veröffentlichung

PayApprove Desktop wird als kostenlose Freeware bereitgestellt. Dieses
Download-Repository ist kein Open-Source-Angebot; das Entwicklungsrepository
bleibt privat.

Für die Übernahme eines geprüften Windows-Builds in eine dauerhaft verfügbare
Release-Version siehe [RELEASE-PROZESS.md](RELEASE-PROZESS.md).
