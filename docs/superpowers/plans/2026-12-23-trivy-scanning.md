# Trivy-Scanning Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Trivy scannt Repo und gepushte Images in `build-and-release.yml`; die Ergebnisse landen als Abschnitt „Security scans" + JSON-Assets in der GitHub-Release.

**Architecture:** Alles im bestehenden Workflow-Run: ein neuer `scan-repo`-Job (parallel zum Build), ein Scan-Schritt im `build`-Job nach dem Push, Artefakte werden vom `release`-Job geladen und in die Notes eingebaut. Rein informativ — kein Scan darf Build oder Release blockieren.

**Tech Stack:** GitHub Actions, `aquasecurity/trivy-action` (SHA-Pin), bash + jq (wie im Workflow üblich, inline).

**Spec:** `docs/superpowers/specs/2026-12-23-trivy-scanning-design.md`

## Global Constraints

- **Informativ, nie blockierend:** jeder Trivy-Schritt bekommt `continue-on-error: true` und `exit-code: '0'`; Artefakt-Uploads `if-no-files-found: warn`; fehlende Scan-Dateien → „not available" in den Notes; Dedup-/Signatur-Logik bleibt unverändert (versionsbasiert).
- **Pin (wörtlich übernehmen):** `aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0` — SHA-Pin, weil im März 2026 trivy-action/setup-trivy-Tags in einer Supply-Chain-Attack force-gepusht wurden; der Tag ist SSH-signiert (verifiziert) und die Action pinnt intern `setup-trivy@3fb12ec… # v0.2.6` (erste fixe Version). Trivy-Version `v0.70.0` explizit setzen (Nach dem Vorfall veröffentlicht, Sigstore-Attestationen).
- **Kein `ignore-unfixed`** (Default `false`): auch ungefixte CVEs erscheinen in den Notes; Fix-Spalte zeigt `—` wenn keine Fixversion existiert.
- **Release Notes auf Englisch** (öffentlich), Stil wie der bestehende Workflow: `set -euo pipefail`, jq inline, erklärende Kommentarblöcke.
- **Commits GPG-signiert:** `git commit -S -m "…"`.
- Lokale Tools fehlen (`actionlint`, `jq`): vor Task 1 bzw. Task 2/4 nach `C:\Users\matth\AppData\Local\Temp\opencode\tools\` laden (Windows-Binaries). Bash für lokale Tests: `C:\Program Files\Git\bin\bash.exe`.

## Review Focus

- **Scan-Artefakt fehlt** (Trivy-Absturz/Timeout): Release muss trotzdem erstellt werden, Notes sagen „not available", Asset-Upload überspringt fehlende Dateien → Task 1 Fixture-Test (Missing-File-Fälle) + Task 3 Embedded-Re-Run.
- **Leere `Results`** (Image ohne Funde): jq-Ausdrücke dürfen nicht fehlschlagen (`// empty`, `?`) → Task 1 Fixture `trivy-image-…json` mit `"Results": []`.
- **GHCR-Paket privat:** Scan muss sich authentifizieren → `TRIVY_USERNAME`/`TRIVY_PASSWORD`-Env im Image-Scan-Schritt (Task 2); End-to-End erst im Dry-Run prüfbar.
- **Multi-Arch-Index:** Trivy wählt ohne `--platform` das Manifest der Runner-Plattform (ubuntu-latest = amd64) → Kommentar im YAML (Task 2); End-to-End im Dry-Run.
- **`gh release upload` bei skip/dry-run:** gleicher `if:`-Guard wie der Release-Schritt (Task 3).
- **Trivy-DB-Download dauert:** `timeout: 10m` in beiden Scan-Schritten (Task 2).

---

### Task 1: Notes-Logik gegen Fixtures verifizieren (test-first, Wegwerf-Artefakte in Temp)

**Files:**
- Create (Temp, NICHT committen): `C:\Users\matth\AppData\Local\Temp\opencode\trivy-test\` mit `jq.exe`, Fixtures unter `scans/` und `versions/`, Skript `gen.sh`
- Produziert: die verifizierte bash+jq-Logik, die Task 3 wörtlich ins Workflow einbettet

**Interfaces:**
- Consumes: nichts (Startpunkt)
- Produces: `gen.sh` — liest `versions/*.json` + `scans/trivy-*.json` aus dem CWD, schreibt Markdown nach `security-scans.md`, Exit 0 auch wenn Scan-Dateien fehlen

- [ ] **Step 1: jq besorgen**

Release `jq-1.8.1` (oder neueres Stable) von `jqlang/jq` laden: `jq-windows-amd64.exe` → speichern als `C:\Users\matth\AppData\Local\Temp\opencode\tools\jq.exe`.

Run (git-bash): `"/c/Users/matth/AppData/Local/Temp/opencode/tools/jq.exe" --version`
Expected: `jq-1.8.1` (oder ähnlich, Exit 0)

- [ ] **Step 2: Fixtures anlegen** (`…\trivy-test\`)

`versions/` — vier Dateien `{name}.json` in der Form, die der Build-Job produziert (Inhalt für diesen Test egal, nur `name` zählt):
- `caddy-cloudflare.json`, `caddy-netcup-duckdns.json`, `caddy-netcup-duckdns-dockerproxy.json`, `caddy-netcup-duckdns-dockerproxy-layer4-replace-geoip.json`
- jeweils minimal: `{"name":"<datei-name-ohne-.json>","description":"x","caddy":"v2.11.9","modules":[]}`

`scans/trivy-repo.json` — Schema 2, genau 2 Misconfigurations (eine `CRITICAL` mit `"ID":"DS002","Message":"Switch CMD or RUN to use exec form"`, eine `LOW` mit `"ID":"DS001"`), 0 Vulnerabilities, 0 Secrets:
```json
{"SchemaVersion":2,"Results":[{"Target":"caddy-cloudflare/Dockerfile","Misconfigurations":[{"ID":"DS002","Severity":"CRITICAL","Message":"Switch CMD or RUN to use exec form"},{"ID":"DS001","Severity":"LOW","Message":"Add HEALTHCHECK instruction"}]},{"Target":".","Misconfigurations":[],"Secrets":[]}]}
```

`scans/trivy-image-caddy-cloudflare.json` — `Results` mit zwei Einträgen (`"Class":"os-pkgs"` und `"Class":"go-pkgs"`), zusammen: 1×CRITICAL, 3×HIGH, 3×MEDIUM, 4×LOW Vulnerabilities. Jede Vulnerability: `{"VulnerabilityID":"CVE-2026-000N","PkgName":"pkgN","InstalledVersion":"1.0.N","FixedVersion":<weitere|"null">,"Severity":"…"}` — bei mindestens einer HIGH soll `FixedVersion` auf `null` stehen (testet die `—`-Spalte).

`scans/trivy-image-caddy-netcup-duckdns.json` — `{"SchemaVersion":2,"Results":[]}` (leer).

**Nicht anlegen:** `scans/trivy-image-caddy-netcup-duckdns-dockerproxy.json` und `…-layer4-replace-geoip.json` (Missing-File-Fälle).

- [ ] **Step 3: `gen.sh` schreiben (die Logik, die später ins Workflow kommt)**

Vollständiges Skript — genau dieser Inhalt (Bash, `set -euo pipefail`, ruft `jq` ohne Pfad auf; der jq-PATH wird nur beim Aufruf in Step 4 gesetzt):

````bash
#!/usr/bin/env bash
set -euo pipefail
shopt -s nullglob

{
  echo "## Security scans"
  echo
  echo "Scanned with [Trivy](https://github.com/aquasecurity/trivy) \`v0.70.0\` — informational only; findings do not block this release. Full JSON reports are attached to the release."
  echo

  # --- Repository scan ---
  if [[ -f scans/trivy-repo.json ]]; then
    vuln_count="$(jq '[.Results[]?.Vulnerabilities[]?] | length' scans/trivy-repo.json)"
    misconf_count="$(jq '[.Results[]?.Misconfigurations[]?] | length' scans/trivy-repo.json)"
    secret_count="$(jq '[.Results[]?.Secrets[]?] | length' scans/trivy-repo.json)"

    echo "### Repository"
    echo
    echo "| Scanner | Findings |"
    echo "| --- | --- |"
    echo "| Vulnerabilities | ${vuln_count} |"
    echo "| Misconfigurations | ${misconf_count} |"
    echo "| Secrets | ${secret_count} |"
    echo

    if (( misconf_count > 0 )); then
      jq -r '
        .Results[]?.Misconfigurations[]?
        | "- `\(.Severity)` **\(.ID)**: \(.Message // "no message")"
      ' scans/trivy-repo.json | head -10
      echo
    fi
  else
    echo "### Repository"
    echo
    echo "Repository scan: not available."
    echo
  fi

  # --- Image scans ---
  names=()
  for f in versions/*.json; do
    names+=("$(jq -r '.name' "$f")")
  done

  echo "### Images (\`linux/amd64\`)"
  echo
  echo "| Build | CRITICAL | HIGH | MEDIUM | LOW |"
  echo "| --- | --- | --- | --- | --- |"

  missing=()
  for name in "${names[@]}"; do
    report="scans/trivy-image-${name}.json"
    if [[ -f "$report" ]]; then
      jq -r --arg n "$name" '
        def n($s): [.Results[]?.Vulnerabilities[]? | select(.Severity == $s)] | length;
        "| \($n) | \(n("CRITICAL")) | \(n("HIGH")) | \(n("MEDIUM")) | \(n("LOW")) |"
      ' "$report"
    else
      missing+=("$name")
      echo "| ${name} | – | – | – | – |"
    fi
  done

  if (( ${#missing[@]} > 0 )); then
    echo
    echo "– = scan not available for: ${missing[*]}"
  fi
  echo

  # --- Top CRITICAL/HIGH findings per build ---
  for name in "${names[@]}"; do
    report="scans/trivy-image-${name}.json"
    [[ -f "$report" ]] || continue

    findings="$(jq -r '
      [.Results[]?.Vulnerabilities[]? | select(.Severity == "CRITICAL" or .Severity == "HIGH")]
      | sort_by(if .Severity == "CRITICAL" then 0 else 1 end)
      | .[:10][]
      | "| `\(.VulnerabilityID)` | `\(.PkgName)` | `\(.InstalledVersion)` | \(.FixedVersion // "—") |"
    ' "$report")"

    if [[ -n "$findings" ]]; then
      count="$(jq '[.Results[]?.Vulnerabilities[]? | select(.Severity == "CRITICAL" or .Severity == "HIGH")] | length' "$report")"
      echo "<details>"
      echo "<summary>CRITICAL/HIGH findings — ${name} (${count})</summary>"
      echo
      echo "| CVE | Package | Installed | Fixed |"
      echo "| --- | --- | --- | --- |"
      echo "$findings"
      echo
      echo "</details>"
      echo
    fi
  done
} > security-scans.md

cat security-scans.md
````

- [ ] **Step 4: Test ausführen und Fehler beheben (red-green)**

Run (git-bash; jq-PATH explizit, CWD = `…\trivy-test`):
`"/c/Program Files/Git/bin/bash.exe" -c 'export PATH="/c/Users/matth/AppData/Local/Temp/opencode/tools:$PATH"; cd "/c/Users/matth/AppData/Local/Temp/opencode/trivy-test" && bash gen.sh'`

Expected: Exit 0; `security-scans.md` enthält exakt:
- Repo-Tabelle mit `| Misconfigurations | 2 |`, darunter zwei Bullet-Zeilen (`DS002` CRITICAL, `DS001` LOW)
- Image-Tabelle: Zeile `| caddy-cloudflare | 1 | 3 | 3 | 4 |`, Zeile `| caddy-netcup-duckdns | 0 | 0 | 0 | 0 |`, zwei Zeilen mit `–`
- Note `– = scan not available for: caddy-netcup-duckdns-dockerproxy caddy-netcup-duckdns-dockerproxy-layer4-replace-geoip`
- genau ein `<details>`-Block (nur caddy-cloudflare), Tabellenkopf `| CVE | Package | Installed | Fixed |`, eine Zeile mit `—` in der Fixed-Spalte (die HIGH ohne Fix)
- KEIN `<details>`-Block für `caddy-netcup-duckdns` (leere Results → keine CRITICAL/HIGH)

Prüfen mit grep, z. B.:
`grep -c '<details>' security-scans.md` → `1`; `grep -F '| caddy-cloudflare | 1 | 3 | 3 | 4 |' security-scans.md` → Treffer; `grep -F 'not available for:' security-scans.md` → Treffer.

- [ ] **Step 5: Commit** — keiner (Wegwerf-Artefakte bleiben in Temp). Ergebnis dieses Tasks: die in Step 3 stehende, verifizierte Logik.

---

### Task 2: Scan-Job und Image-Scan-Schritt ins Workflow bauen

**Files:**
- Modify: `.github/workflows/build-and-release.yml` (Header-Kommentar Z. 1–10; neuer Job zwischen `metadata` und `build`; neue Schritte im `build`-Job nach „Build and publish container image", also vor „Collect Caddy and module versions")

**Interfaces:**
- Consumes: nichts aus Task 1
- Produces: Artefakte `trivy-repo` (Datei `trivy-repo.json`) und `trivy-image-<name>` (Datei `trivy-image-<name>.json`) — Task 3 lädt sie mit Pattern `trivy-*`

- [ ] **Step 1: Header-Kommentar ergänzen**

In den Kommentarblock oben (Z. 1–10) einen Satz einfügen, dass jeder Build-Job das gepushte Image zusätzlich mit Trivy scannt (informativ) und ein `scan-repo`-Job das Repo scannt; die Ergebnisse werden der Release angehängt.

- [ ] **Step 2: Job `scan-repo` einfügen** (zwischen dem `metadata`- und dem `build`-Job, YAML-Einzug wie benachbarte Jobs)

```yaml
  scan-repo:
    name: Scan repository with Trivy
    runs-on: ubuntu-latest
    permissions:
      contents: read

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      # Pinned to the commit SHA of the SSH-signed v0.36.0 tag: in March 2026
      # the trivy-action/setup-trivy version tags were force-pushed with malware
      # in a supply chain attack, so this workflow pins SHAs instead of tags.
      # The action itself pins the fixed setup-trivy v0.2.6 internally.
      # Informational only: exit-code 0 and continue-on-error keep releases unblocked.
      - name: Trivy scan (vuln, misconfig, secret)
        continue-on-error: true
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          scan-type: fs
          scan-ref: .
          scanners: vuln,misconfig,secret
          format: json
          output: trivy-repo.json
          exit-code: '0'
          version: v0.70.0
          timeout: 10m

      - name: Upload Trivy repo report
        uses: actions/upload-artifact@v7
        with:
          name: trivy-repo
          path: trivy-repo.json
          retention-days: 1
          if-no-files-found: warn
```

- [ ] **Step 3: Image-Scan-Schritt + Upload im `build`-Job einfügen**

Direkt nach dem Schritt „Build and publish container image" (vor „Collect Caddy and module versions"):

```yaml
      # Scan the image that was just pushed. Trivy resolves the manifest for
      # the runner platform (amd64); all platforms contain the same modules,
      # so amd64 is enough (same reasoning as the version collection below).
      # Informational only — never fails the build.
      - name: Scan image with Trivy
        continue-on-error: true
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          scan-type: image
          image-ref: ghcr.io/${{ github.actor }}/${{ matrix.name }}:${{ needs.metadata.outputs.release_tag }}
          format: json
          output: trivy-image-${{ matrix.name }}.json
          exit-code: '0'
          version: v0.70.0
          timeout: 10m
        env:
          # GHCR packages may be private; Trivy reads these for registry auth.
          TRIVY_USERNAME: ${{ github.actor }}
          TRIVY_PASSWORD: ${{ github.token }}

      - name: Upload Trivy image report
        uses: actions/upload-artifact@v7
        with:
          name: trivy-image-${{ matrix.name }}
          path: trivy-image-${{ matrix.name }}.json
          retention-days: 1
          if-no-files-found: warn
```

- [ ] **Step 4: actionlint lokal ausführen**

actionlint-Windows-Binary (`actionlint_*_windows_amd64.zip` von `rhysd/actionlint` Releases) nach `…\Temp\opencode\tools\` laden und entpacken, dann:

Run: `C:\Users\matth\AppData\Local\Temp\opencode\tools\actionlint.exe .github/workflows/build-and-release.yml` (CWD = Repo-Root)
Expected: Exit 0, keine Meldungen

- [ ] **Step 5: Commit**

```bash
git add .github/workflows/build-and-release.yml
git commit -S -m "Add Trivy repo and image scans to build workflow"
```

---

### Task 3: Scan-Ergebnisse in Release Notes und Assets einbauen

**Files:**
- Modify: `.github/workflows/build-and-release.yml` (`release`-Job: neuer Download-Schritt nach „Download version data"; neuer Schritt „Generate security scan section" VOR „Generate release notes"; Erweiterung des Notes-Generators; neuer Upload-Schritt nach „Create GitHub Release")

**Interfaces:**
- Consumes: Artefakte aus Task 2 (`trivy-repo`, `trivy-image-<name>`), Datei `security-scans.md` aus dem neuen Schritt, `versions/*.json` (bestehend)
- Produces: Abschnitt „Security scans" in `release-notes.md`; JSON-Reports als Release-Assets via `gh release upload`

- [ ] **Step 1: Download-Schritt ergänzen** (nach „Download version data")

```yaml
      # Informational scans: a missing or failed scan must not break the release.
      - name: Download Trivy scan data
        continue-on-error: true
        uses: actions/download-artifact@v7
        with:
          pattern: trivy-*
          path: scans
          merge-multiple: true
```

- [ ] **Step 2: Schritt „Generate security scan section" einfügen** (nach dem Download-Schritt, VOR „Generate release notes")

Der `run:`-Block enthält **wörtlich die aus Task 1 Step 3 verifizierte Logik** (bash+jq, schreibt `security-scans.md` und catet sie), mit `shell: bash`. Kein `continue-on-error` nötig — die Logik ist robust gegen fehlende Dateien (durch Fixtures bewiesen); schlägt sie trotzdem fehl, bricht der Release-Job ab, was bei einem Logik-Bug gewollt ist (sonst würden Notes still ohne Scans veröffentlicht).

- [ ] **Step 3: Notes-Generator erweitern**

Im bestehenden Schritt „Generate release notes", im `{ … } > release-notes.md`-Block, direkt VOR `echo "<!-- versions-signature: ${signature} -->"` einfügen:

```bash
            if [[ -f security-scans.md ]]; then
              cat security-scans.md
            fi
```

Deduup/Signatur (`jq -cS '{name, caddy, modules}'` + sha256) bleibt unverändert — Scan-Daten dürfen die Signatur nicht ändern.

- [ ] **Step 4: Asset-Upload-Schritt ergänzen** (nach „Create GitHub Release", gleicher `if:`-Guard)

```yaml
      - name: Upload Trivy reports to the release
        if: env.DRY_RUN != 'true' && steps.dedup.outputs.result != 'skip'
        shell: bash
        run: |
          set -euo pipefail
          shopt -s nullglob
          reports=(scans/trivy-*.json)
          if (( ${#reports[@]} > 0 )); then
            gh release upload "$RELEASE_TAG" "${reports[@]}" --clobber
          else
            echo "No Trivy reports available to attach"
          fi
```

- [ ] **Step 5: Eingebettete Logik gegen die Fixtures re-validieren**

Den finalen `run:`-Block aus dem Workflow (Step 2) in eine Temp-Datei `…\trivy-test\embedded.sh` extrahieren und mit demselben expliziten jq-PATH-Kommando wie Task 1 Step 4 (nur `bash embedded.sh` statt `bash gen.sh`) in `…\trivy-test` ausführen.
Expected: identisches `security-scans.md` wie in Task 1 Step 4 (gleiche grep-Prüfungen).

- [ ] **Step 6: actionlint ausführen**

Wie Task 2 Step 4. Expected: Exit 0.

- [ ] **Step 7: Commit**

```bash
git add .github/workflows/build-and-release.yml
git commit -S -m "Add Trivy scan results to release notes and assets"
```

---

### Task 4: Abschluss-Verifikation und Übergabe

**Files:**
- Read-only: `.github/workflows/build-and-release.yml`, Spec, Plan

**Interfaces:**
- Consumes: Tasks 1–3
- Produces: Freigabe-Übergabe an den Nutzer (Push + Dry-Run-Anleitung)

- [ ] **Step 1: Komplette Verifikation**

- `actionlint .github/workflows/build-and-release.yml` → Exit 0 (neu ausführen, nicht Task-2/3-Ergebnis abtippen)
- `git log --oneline -3` → beide Commits GPG-signiert (`git log --show-signature` stichprobenartig)
- `git diff main@{u}..main --stat` (bzw. gegen Remote-Stand): nur `build-and-release.yml` + die zwei Docs-Dateien geändert

- [ ] **Step 2: Übergabe an den Nutzer**

Sagen, dass die Änderung auf `main` local liegt (noch nicht gepusht) und:
1. Ein Push nach `main` startet KEINEN Build (Workflow triggert nur bei `caddy-*/Dockerfile`-Änderungen, Schedule oder Dispatch) — Push ist also ungefährlich.
2. Verifikation in CI: **Actions → „Build and release caddy custom builds" → Run workflow → `dry_run: true`**. Erwartung: Job „Scan repository with Trivy" grün, in jedem Build-Job ein „Scan image with Trivy"-Schritt, und im Job-Summary der Dry-Run-Vorschau ein Abschnitt „## Security scans" mit Repo-Tabelle, Image-Tabelle (4 Zeilen) und ggf. Details-Blöcken.
3. Hinweis: erster Scan lädt die Trivy-DB (~1–2 min extra); danach greift der Action-Cache.
