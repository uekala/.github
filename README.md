# uekala/.github

Gemeinsame GitHub-Workflows für alle eigenen Apps. **Muss öffentlich sein**, sonst können öffentliche Repos den Workflow nicht aufrufen.

## Release-Schema (gilt für alle eigenen Repos)

| Was | Tag | Release-Anhang |
|---|---|---|
| Android-App | `mobile-vX.Y.Z` | `<app>-<version>.apk` + `<app>-<version>.apk.sha256` |
| Dienst / Image (ghcr, HA-App) | `vX.Y.Z` | keine APK |

- Repo-Namen und `<app>` klein geschrieben.
- Ein Release wird erst veröffentlicht, wenn die APK dranhängt (Entwurf → Anhang prüfen → veröffentlichen).
- Weitere APKs im selben Release (z. B. Spotlight-Handy-App) heißen `<app>-<teil>-<version>.apk`. Obtainium braucht dann einen APK-Filter auf die Haupt-APK (`^<app>-[0-9]`).
- Test-APKs (`<app>-test-…`) nur als Workflow-Artefakt, nie am Release.
- Paketnamen `de.uekala.<app>`; Ausnahmen bleiben (`io.github.uekala.ladecockpit`, `de.uekala.bildfenster`), weil ein Wechsel eine Neuinstallation erzwingt.

## Workflows

### `apk-release.yml`

Veröffentlicht eine bereits gebaute und signierte APK nach dem Schema. Der Aufrufer baut und signiert selbst und übergibt nur das Artefakt; dieser Workflow sieht keine Signatur-Secrets.

```yaml
  publish:
    needs: android-release
    permissions:
      contents: write
    uses: uekala/.github/.github/workflows/apk-release.yml@main
    with:
      app: kassensturz
      title: Kassensturz Mobile
      tag: ${{ github.ref_name }}
      artifact: kassensturz-android-release
      apk: app-release.apk
      notes-command: python3 tools/changelog_section.py mobile/app/CHANGELOG.md "$VERSION"
```

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| `app` | ja | Kurzname, klein (`[a-z0-9-]`) |
| `title` | ja | Release-Titel ohne Version |
| `tag` | ja | `mobile-vX.Y.Z` (oder `vX.Y.Z`) |
| `artifact` | ja | Artefakt mit der signierten APK |
| `apk` | ja | Pfad der Haupt-APK im Artefakt |
| `extra-files` | nein | weitere Dateien aus dem Artefakt, eine pro Zeile |
| `notes-command` | nein | gibt die Release-Notizen aus; `$VERSION` und `$TAG` sind gesetzt. Leer: ein schon vorhandenes Release (z. B. im Browser angelegt) behält Titel und Text |
| `target` | nein | Commit für einen neuen Tag („Run workflow“ ohne Tag) |
| `latest` | nein | als „Latest“ markieren (Standard `true`) |

## Nutzer

kassensturz, stichtag, jobradar, kehraus, schichtwerk, ladecockpit, spotlight.
