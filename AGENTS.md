# OctoMiku01's VRChat Tools (VPM Listing)

Zentrale Paketliste für den VRChat Creator Companion (VCC), die alle VRChat-/Unity-Editor-Tools von OctoMiku01 unter `https://vpm.mikubeam.de/index.json` bündelt. Eigenprojekt auf Basis von VRChats `template-package-listing` (öffentliches Repo `OctoMiku01/vpm`).

## Tech-Stack & Architektur

- **Basis**: Statische Listing-Konfiguration + GitHub Actions mit [`vrchat-community/package-list-action`](https://github.com/vrchat-community/package-list-action) (NUKE/.NET-Generator in CI), gehostet über GitHub Pages mit Custom Domain `vpm.mikubeam.de`.
- **Wichtige Dateien**:
  - `source.json` – Listen-Metadaten (`id: "de.mikubeam.vpm"`, `url: "https://vpm.mikubeam.de/index.json"`) und das Array `githubRepos`, aus dem alle gelisteten Releases eingesammelt werden.
  - `.github/workflows/build-listing.yml` – checkt `vrchat-community/package-list-action` aus, führt `BuildMultiPackageListing` aus und deployed das Ergebnis aus `Website/` auf GitHub Pages.
  - `Website/index.html` – Scriban-Template (`{{ ... }}`, `{{~ ... ~}}`) für die generierte Landing-Page (Fluent UI Web Components).
  - `Website/app.js`, `Website/styles.css`, `Website/favicon.ico` – statische Frontend-Assets der Listing-Seite.
  - `README.md` – Übersicht der gelisteten Pakete und Pflegeanleitung.

## Build, Test & Ausführung

- Im Repo selbst gibt es keinen lokalen Build-Schritt; `index.json` und die gerenderte HTML-Seite werden ausschließlich im GitHub-Actions-Workflow erzeugt.
- **Lokale Prüfung vor einem Commit (PowerShell)**:
  ```powershell
  Get-Content source.json -Raw | ConvertFrom-Json | Out-Null
  ```
- **Listing manuell neu bauen** (z. B. direkt nach einem neuen Release eines gelisteten Tools):
  ```powershell
  gh workflow run build-listing.yml -R OctoMiku01/vpm
  ```

## Branches, Versionierung & Deployment

- **Branch**: `main` (keine eigenen Releases oder Tags).
- **Automatisches Deployment** via `.github/workflows/build-listing.yml` auf GitHub Pages (`vpm.mikubeam.de`):
  - bei Push auf `main`, wenn `source.json` oder Dateien unter `Website/**` geändert wurden,
  - zeitgesteuert alle 6 Stunden (`cron: '23 */6 * * *'`), um neue Releases der gelisteten Repos automatisch aufzunehmen,
  - manuell über `workflow_dispatch`.
- **DNS**: Custom Domain `vpm.mikubeam.de` (CNAME auf `octomiku01.github.io`) wird direkt in Cloudflare gepflegt; kein Proxy-Worker davor.

## Wichtige Konventionen & Besonderheiten

- **`AGENTS.md` immer mitpflegen:** Sie ist die geräteübergreifende Erinnerung für dieses Projekt. Bei jeder Änderung an Architektur, Befehlen, Versionen, Branches, Entscheidungen oder Stolperfallen im selben Commit aktualisieren und Veraltetes ersetzen statt nur anzuhängen; keine Secrets oder privaten Daten eintragen. Gepusht wird nur nach Freigabe des Nutzers.
- **Zentrale Liste statt Einzellisten**: Neue VRChat-Tools werden immer hier eingetragen – keine eigene GitHub-Pages-VPM-Liste in einzelnen Tool-Repos anlegen.
- **Neues Tool hinzufügen**:
  1. Das Tool-Repo muss als VCC-kompatibles VPM-Paket (`de.mikubeam.<tool-name>`) aufgebaut sein und an jedem GitHub-Release sowohl das Paket-`.zip` als auch `package.json` anhängen (Vorlage: `OctoMiku01/ProTV-YouTube-Playlist-Sync`).
  2. Repo im Format `"Owner/Repo"` zu `githubRepos` in `source.json` hinzufügen.
  3. Paket-Tabelle in `README.md` synchron aktualisieren.
- **Kein Cloudflare Worker**: Ein Worker-Proxy vor GitHub Pages wurde ausdrücklich abgelehnt – Architektur bei GitHub Pages belassen.
- **Template-Syntax schützen**: Beim Bearbeiten von `Website/index.html` die Scriban-Platzhalter (`listingInfo.*`, `packages`, `{{~ for ... ~}}`) intakt lassen, da sie erst zur CI-Laufzeit gerendert werden.
- **Git-Disziplin**: Änderungen erst lokal prüfen (insb. JSON-Syntax in `source.json`), erst nach ausdrücklicher Nutzerfreigabe pushen.
