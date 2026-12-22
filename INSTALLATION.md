# PayApprove Desktop – Installationsanleitung

**Kostenlose Freeware für Windows 10/11 (64 Bit) · Herausgeber: Rainer Ehrens**

PayApprove Desktop prüft textbasierte ADP-Zahlungsvorschlagslisten lokal und
zeigt die zugehörigen Belege im DocuBizz-Viewer an. Es führt keine Zahlungen aus.
Die Windows-Ausgabe wird bewusst ohne digitale Herausgebersignatur bereitgestellt.
Es ist keine Registrierung bei PayApprove nötig.

## 1. Download und Auswahl

Lade die Dateien nur aus der [offiziellen PayApprove-Veröffentlichung](https://github.com/PayApprove/pay-approve-desktop/releases/latest)
herunter. Der Download ist öffentlich; ein GitHub-Konto ist nicht erforderlich.
Bei einem ZIP-Paket entpacke die Dateien vollständig in einen lokalen Ordner.
Die folgenden Dateien gehören zur jeweiligen Version:

| Datei | Zweck |
|---|---|
| `PayApprove-Desktop-Setup-<Version>-x64.exe` | Installation pro Windows-Benutzer; Desktop-Verknüpfung |
| `PayApprove-Desktop-Portable-<Version>-x64.exe` | Direkter Start ohne Installation |
| `SHA256SUMS.txt` | SHA-256-Prüfsummen für beide EXE-Dateien |
| `INSTALLATION.md` | Diese Anleitung |
| `PayApprove-Desktop-Installationsanleitung-<Version>.pdf` | Kundenanleitung mit Downloadlinks |

Die Setup- und Portable-Version bieten dieselbe Funktionalität. Eine
Node.js-Installation oder ein eigener Server sind nicht erforderlich.

## 2. Integrität der EXE-Dateien überprüfen

Prüfe die SHA-256-Prüfsumme der heruntergeladenen EXE vor dem ersten Start.
Verwende dafür die zur **gleichen Version** gehörende Prüfsummendatei aus
der offiziellen Veröffentlichung.

1. Öffne den entpackten Ordner im Explorer.
2. Klicke in die Adressleiste, tippe `powershell` und drücke die Eingabetaste.
3. Führe diesen Befehl aus, um die Hashwerte beider Dateien anzuzeigen:

   ```powershell
   Get-FileHash -Path .\PayApprove-Desktop-*.exe -Algorithm SHA256
   ```

4. Öffne `SHA256SUMS.txt` und vergleiche den Hashwert neben dem jeweiligen
   Dateinamen mit der PowerShell-Ausgabe. Groß-/Kleinschreibung ist unerheblich;
   alle 64 Hexadezimalzeichen müssen ansonsten übereinstimmen.
5. Bei einer Abweichung die EXE nicht starten, sondern das Paket erneut
   von der offiziellen Quelle beziehen. Bei erneutem Fehler die verantwortliche
   IT bzw. den Herausgeber kontaktieren.

Die Prüfsumme hilft, eine veränderte oder beschädigte Datei zu erkennen. Sie
ersetzt kein Code-Signing-Zertifikat und beweist allein weder die Identität des
Herausgebers noch die Sicherheit der Software. Deshalb muss auch die Herkunft
der Prüfsummendatei vertrauenswürdig sein.

## 3. Windows-Sicherheitshinweise

Windows kann „Unbekannter Herausgeber“, „Der Computer wurde durch Windows
geschützt“ oder eine andere SmartScreen-Warnung anzeigen, da die Dateien
unsigniert sind. Wenn du die offizielle Quelle und die Prüfsumme überprüft
hast und die Ausführung nach den Sicherheitsvorgaben erlaubt ist, kann bei
manchen SmartScreen-Dialogen über „Weitere Informationen“ die Schaltfläche
„Trotzdem ausführen“ angeboten werden.

Falls Windows die Ausführung vollständig blockiert (z. B. aufgrund von
Unternehmensrichtlinien oder Smart App Control), wende dich an deine IT.
Deaktiviere keine Schutzfunktionen und umgehe keine Unternehmensrichtlinien.

## 4. Installation oder direkter Start

- **Setup:** Starte die Setup-EXE und folge dem Installationsassistenten.
  Anschließend öffnest du PayApprove Desktop über die Verknüpfung.
- **Portable:** Speichere die Portable-EXE in einem lokalen Ordner und
  starte sie direkt. Die Anwendung benötigt keinen Installationsassistenten.

Ab Version 0.1.2 prüft PayApprove beim Programmstart im Hintergrund auf neue Versionen. Bei einem verfügbaren Update zeigt die Kopfzeile einen Hinweis, der die offizielle Downloadseite öffnet. Kein automatischer Download und keine automatische Installation. Die automatische Prüfung lässt sich unter Kundeneinstellungen → Software-Updates deaktivieren; eine manuelle Prüfung ist jederzeit möglich. Ohne Internet bleibt die lokale Prüfung nutzbar.

Bei Updates die neue EXE und ihre Prüfsumme erneut prüfen. Die Kundeneinstellungen
bleiben im selben Windows-Benutzerprofil erhalten, auch bei der Portable-Version.

## 5. Ersteinrichtung

1. Öffne „Kundeneinstellungen“ und wähle „+ Kundenzugang“.
2. Hinterlege Kundenname, Kundennummer (Cust), DocuBizz-Benutzer (ERPUId)
   sowie den DocuBizz-Autorisierungscode (Auto / Viewercode).
3. Speichere den Zugang. Bei Bedarf können weitere Kunden eingerichtet werden.
4. Wähle den Kundenzugang aus, kontrolliere den Prüfernamen und öffne eine
   lokale, textbasierte ADP-Zahlungsliste.
5. Melde dich bei Bedarf separat im DocuBizz-Viewer an. Prüfe die Belege,
   genehmige sie oder weise sie ab. Speichere abschließend das Prüfprotokoll
   an einem von dir ausgewählten lokalen Speicherort.

## 6. Wo werden die Daten gespeichert?

- Im Windows-Explorer findest du die lokalen Kundeneinstellungen unter
  `%APPDATA%\PayApprove Desktop\customers.json`. Der Viewercode ist mit
  Windows DPAPI verschlüsselt und an das jeweilige Windows-Benutzerprofil
  gebunden; die übrigen Kundeneinstellungen stehen als Klartext in JSON.
- Das DocuBizz-Kennwort wird ausschließlich im Viewer eingegeben und nicht
  von PayApprove gespeichert.
- Die Zahlungsliste wird nicht an PayApprove-Server hochgeladen. Die
  Originaldatei bleibt unverändert. Prüfentscheidungen werden bis zum
  Protokollexport im Arbeitsspeicher gehalten und gehen ohne Export verloren.
- Neben dem DocuBizz-Viewer ist nur die optionale Versionsprüfung online. Sie fragt öffentliche Release-Metadaten bei GitHub ab und übermittelt keine Kunden-, Zahlungs- oder Zugangsdaten. Wähle für PDFs einen tatsächlich lokalen,
  nicht cloud-synchronisierten Ablageort.

## 7. Vor produktiver Nutzung

Version 0.1.2 unterstützt textbasierte ADP-Listen einschließlich Crystal-Reports-Zahlungsvorschlägen mit separatem Zahlungsbetrag nach Skonto (max. 10 MB,
100 Seiten, 2.000 Belege; kein OCR). Bitte prüfe vor produktivem Einsatz
den Import, den realen DocuBizz-Zugang und das erzeugte Prüfprotokoll
mit einer geeigneten Testliste. Der angegebene Prüfername ist eine lokale
Angabe, kein authentifizierter Genehmigungsnachweis.
