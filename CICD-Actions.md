<!-- CICD-Actions.md - walkerOS - START -->
# CI/CD

Die Pipeline `.forgejo/workflows/ci.yml` läuft bei jedem Push, bei Pull Requests auf `main` und bei
Release-Tags `vJJJJ-MM-X` auf dem eigenen Forgejo-Runner. Sie nutzt keine externen Actions. Das
Spiegeln nach GitHub übernimmt der Push-Mirror von Forgejo.

| Job | Prüfung |
|---|---|
| `lint` | `yamllint`, verbotene Compose-Optionen, gleiche Version in `.env` und `flow.json` |
| `sicherheit` | Gitleaks (komplette Historie), Trivy (Fehlkonfiguration), Semgrep |
| `docker` | `docker compose config`, Build beider Images, Rauchtests, Trivy (Schwachstellen in beiden Images) |
| `release` | nur bei einem Tag `vJJJJ-MM-X` und erst nach grünen Jobs: Deploy-ZIP und Forgejo-Release mit Änderungsliste |

Der Rauchtest des Collectors prüft `/ready`, ein Event an `/collect` und dass der Container nicht als
root läuft. Der Rauchtest von `walker.js` prüft, dass der Platzhalter durch den aufgerufenen Host ersetzt
wird, dass sonst keine Datei ausgeliefert wird und dass der Container nicht als root läuft. Die
Traefik-Regeln prüft die Pipeline nicht.

## Releases

Ein Tag `vJJJJ-MM-X` (Jahr, Monat, laufende Nummer im Monat) löst den Job `release` aus. Er baut ein
Deploy-ZIP (`docker-compose.yml`, `.env`, `Dockerfile`, `flow.json`, `web/`, `docs/`, `README.md`,
`Projekt.md`, `LICENSE`) und legt ein Forgejo-Release an. Die Release-Notes erzeugt
`.forgejo/scripts/release-notes.sh` aus den Conventional-Commits seit dem vorigen Release-Tag.

```bash
git fetch --tags
git tag --list "v$(date +%Y-%m)-*" --sort=-version:refname
git tag -a v2026-12-7 -m "Release v2026-12-7"
git push origin v2026-12-7
```

### GitHub-Release (zweite Stufe)

Der Push-Mirror überträgt Code und Tags, aber keine Releases. Deshalb legt der Workflow
`.github/workflows/release-checks.yml` bei jedem Tag `vJJJJ-MM-X` auf GitHub zusätzlich das Release an:
Der Job `release` packt mit `git archive` dasselbe ZIP wie Forgejo (`analytics-walkeros-<tag>.zip`, gleiche
Dateien, nur versionierte Dateien, nie `.env.local`) und erzeugt die Notizen mit demselben Skript. Ein erneuter
Lauf aktualisiert das Release, statt ein zweites anzulegen. Nur dieser Job hat Schreibrechte (`contents: write`).

Für einen Tag, der vor diesem Job gesetzt wurde, einmal von Hand starten: GitHub → Actions → Release-Checks →
*Run workflow* mit Eingabe `tag` (z. B. `v2026-12-8`).

## Regeln

- Scanner-Versionen stehen fest im Workflow und sind beim Eintragen mindestens zwei Wochen alt.
- Prüfsummen von Gitleaks und Trivy stehen fest im Workflow. Beim Update die Prüfsummen-Datei des
  Releases einmalig nutzen.
- Die Abhängigkeiten von Semgrep stehen fest in `.forgejo/semgrep-constraints.txt`. Ohne diese Datei hing
  die Installation am 2026-11-04 über 20 Minuten und blockierte den einzigen Runner. Beim Update von Semgrep
  die Datei in einem frischen `python:3.13`-Container mit `pip install semgrep==<version>` und `pip freeze`
  neu erzeugen.
- Fehlalarme nur gezielt und mit Begründung ausnehmen: Trivy über `.trivyignore`, Semgrep über
  `# nosemgrep: <regel-id>`. Keine Werkzeuge oder Verzeichnisse pauschal abschalten.

## Bekannte Grenzen der Scanner

- **Semgrep `p/docker-compose`** meldet einen Dienst mit `privileged: true` und Docker-Socket nicht
  (getestet mit 1.182.0 ohne Semgrep-Login). **Trivy** scannt die Compose-Datei nicht. Deshalb
  verbietet der Job `lint` diese Optionen selbst.
- **Eigene `push`-Funktionen** stehen als Text in `flow.json`. Semgrep prüft sie nicht als JavaScript.

## Lokal nachstellen

```bash
docker compose config -q
yamllint -d "{extends: default, rules: {line-length: disable, document-start: disable, comments-indentation: disable, truthy: {check-keys: false}}}" docker-compose.yml .forgejo/workflows
gitleaks git --redact --no-banner .
trivy fs --quiet --scanners misconfig --severity HIGH,CRITICAL --exit-code 1 --skip-dirs .git .
semgrep scan --metrics off --error --config p/dockerfile --config p/docker-compose --config p/security-audit .
```
<!-- CICD-Actions.md - walkerOS - ENDE -->
