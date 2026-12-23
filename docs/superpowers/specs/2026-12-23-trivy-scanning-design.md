# Trivy-Scanning für caddy-custom-builds — Design (kurz)

Datum: 2026-12-23 · Status: vom Auftraggeber freigegeben ("passt: informativ")

## Intent

Sichtbarmachen der Sicherheitslage der Builds: Trivy scannt das Repo und die
nach jedem Build gepushten Docker-Images; die Ergebnisse werden Teil der
GitHub-Release-Notes. Der Scan ist **rein informativ** und blockiert niemals
Build oder Release (Begründung: Alpine-Basis-Images haben regelmäßig
Upstream-CVEs ohne Fix; blockierende Scans würden die monatlichen
Auto-Releases stoppen).

## Goals / Non-Goals

- **Goal:** Repo-Scan (Misconfigurations in Dockerfiles/Workflows, Secrets)
  und Image-Scan (OS-Pakete + Go-Module im Caddy-Binary) pro Release.
- **Goal:** Zusammenfassung in den Release-Notes; vollständige JSON-Reports
  als Release-Assets.
- **Non-Goal:** Blockierende Gate-Logik, Fail bei Funden.
- **Non-Goal:** Separater PR-/Push-Scan-Workflow (Scans laufen im bestehenden
  `build-and-release.yml`-Run, damit die Notes vollständig sind).
- **Anti-Goal:** Dedup-Logik anfassen — die Signatur bleibt versionsbasiert,
  Scan-Daten ändern sie nicht.

## Ansatz (freigegeben)

Alles in `build-and-release.yml`, ein Run:

1. **Job `scan-repo`** (parallel zum `build`-Job): `trivy fs` über das Repo
   (`--scanners vuln,misconfig,secret`), JSON als Artefakt `trivy-repo`.
2. **Schritt im `build`-Job** nach dem Push: `trivy image` auf das gerade
   gepushte Image (`--platform linux/amd64`, wie bei der Versionsablesung —
   alle Architer enthalten dieselben Module). Registry-Zugang via
   `TRIVY_USERNAME`/`TRIVY_PASSWORD` (GHCR-Pakete können privat sein).
   JSON als Artefakt `trivy-image-<name>`.
3. **`release`-Job:** lädt beide Scan-Artefakte, hängt einen Abschnitt
   „Security Scans" an die Notes: Repo-Counts + pro Build eine Tabelle
   (CRITICAL/HIGH/MEDIUM/LOW) plus Top-Funde (CVE, Paket, installiert, Fix),
   und hängt die JSON-Reports als Release-Assets an.

## Entscheidungen (Builder-Calls)

- **Alle Schweregrade** werden gescannt (kein `ignore-unfixed`); die Notes
  zeigen die Fix-Version, wo eine existiert — Transparenz vor Rausfilterung.
- **Robustheit:** Scan-Schritte sind `continue-on-error`; Artefakt-Uploads
  tolerieren fehlende Dateien. Fehlt ein Scan, steht in den Notes
   „nicht verfügbar" statt des Results — ein Scanner-Ausfall stoppt kein Release.
- **Trivy-Version/Action:** gepinnt (konkrete Version wird bei der
  Implementierung ermittelt und fest eingetragen).

## Verifikation

- `actionlint` + `yamllint` über die geänderte Workflow-Datei.
- Dry-Run via `workflow_dispatch` (`dry_run: true`): Notes-Vorschau im Job
  Summary/Artefakt enthält den Security-Scan-Abschnitt.
