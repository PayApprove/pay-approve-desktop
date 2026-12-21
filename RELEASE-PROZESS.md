# Release-Prozess – PayApprove Desktop

Der Quellcode bleibt im privaten Repository `PayApprove/payapprove`.
Der Windows-Build im Branch `windows-desktop` erzeugt das Artefakt
`PayApprove-Desktop-Windows-x64` mit beiden unsignierten EXE-Dateien, der
SHA-256-Datei und der Installationsanleitung. Die erfolgreichen Builds
werden hier als dauerhafte private GitHub Releases bereitgestellt.

## Einmalige Einrichtung

GitHub Actions kann mit dem normalen GITHUB_TOKEN nicht auf das andere
private Repository zugreifen. Für die automatisierte Übernahme ist deshalb
ein **Fine-grained Personal Access Token** erforderlich:

1. In GitHub unter Settings → Developer settings → Personal access tokens
   → Fine-grained tokens einen Token erstellen.
2. Resource owner: **PayApprove**.
3. Repository access: **Only select repositories**, ausschließlich
   `payapprove` (nicht alle Repositories).
4. Repository permissions: **Actions: Read-only**. Die automatisch
   erforderlichen Metadata-Leserechte genügen zusätzlich.
   Keine Schreibberechtigungen und kein Contents-Zugriff hinzufügen.
5. Angemessenen Ablaufzeitpunkt wählen; ggf. die Freigabe der Organisation
   abwarten.
6. Im Download-Repository `PayApprove/pay-approve-desktop` unter Settings →
   Secrets and variables → Actions ein **Repository secret** mit dem Namen
   `PAYAPPROVE_BUILD_READ_TOKEN` anlegen und den Token dort hinterlegen.

Token niemals im Quellcode, in der README oder in einem Chat hinterlegen.
Er wird nur für die Leseberechtigung des Quell-Builds verwendet. Die Release-
Erstellung selbst verwendet das auf das Download-Repository beschränkte
GITHUB_TOKEN.

## Veröffentlichung einer Version

1. Im Quellrepository den erfolgreichen Windows-Workflow öffnen. Die numerische
   Run-ID steht in der URL nach `/actions/runs/`. Für Version 0.1.0 lautet sie
   `50826256396`.
2. Im Download-Repository [Actions](../../actions) → **Publish PayApprove Desktop**
   → Run workflow auf dem Branch `main` wählen.
3. Versionsnummer (z. B. `0.1.0`, ohne v) und Run-ID eintragen.
4. Der Workflow akzeptiert nur erfolgreiche Windows-Builds aus dem vorgesehenen
   Repository, Workflow und Branch, lädt das benannte Artefakt herunter,
   kontrolliert die Dateinamen und SHA-256-Prüfsummen erneut und erstellt
   anschließend die private Release-Version mit dem Tag `v<Version>`.
5. Unter [Releases](../../releases) müssen beide EXEs, SHA256SUMS.txt und
   INSTALLATION.md sichtbar sein. Ein bereits vorhandener Versions-Tag
   wird nicht überschrieben; bei einer neuen Version wird eine neue
   eindeutige Versionsnummer benötigt.

Das ursprüngliche Build-Artefakt läuft nach 30 Tagen ab. Deshalb den
Release-Prozess vor dem Ablauf ausführen. Die fertigen Release-Assets
bleiben unabhängig vom ursprünglichen Artefakt verfügbar, bis die
Release-Version bewusst entfernt wird.

Alternativ löst ein Commit der Datei `release-request.json` auf `main`
den gleichen Workflow aus. Beispiel:

```json
{
  "version": "0.1.0",
  "source_run_id": "50826256396"
}
```

Darin stehen nur Versionsnummer und Build-ID, niemals Zugangsdaten.
Damit kann der Release-Prozess nach einmaliger Einrichtung auch durch
eine gezielte Commit-Aktion gestartet werden.

## Manuelle Alternative ohne Token

Das authentifizierte GitHub-Konto des Herausgebers kann das ZIP-Artefakt
auch direkt im Quellworkflow herunterladen und entpacken. Im privaten
Download-Repository anschließend unter Releases → Draft a new release
einen neuen Tag anlegen (z. B. `v0.1.0`), die beiden EXEs, SHA256SUMS.txt
und INSTALLATION.md als Assets hochladen und die Release-Version
veröffentlichen. Vorher anhand der Anleitung die beiden Prüfsummen prüfen.
