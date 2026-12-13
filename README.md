# OctoMiku01's VRChat Tools – VCC listing

Package listing for the VRChat Creator Companion with all of my VRChat tools.

**Listing URL:** `https://vpm.mikubeam.de/index.json`

Open **<https://vpm.mikubeam.de>** and click *Add to VCC*, or add the URL in the Creator Companion under
**Settings → Packages → Add Repository**.

## Packages

| Package | Repository |
|---|---|
| ProTV YouTube Playlist Sync | [OctoMiku01/ProTV-YouTube-Playlist-Sync](https://github.com/OctoMiku01/ProTV-YouTube-Playlist-Sync) |

## How it works

- [`source.json`](source.json) lists the GitHub repositories under `githubRepos`. Every release in those repositories
  that has the package `.zip` and its `package.json` attached becomes a version in the listing.
- [`build-listing.yml`](.github/workflows/build-listing.yml) builds `index.json` and the landing page with VRChat's
  [package-list-action](https://github.com/vrchat-community/package-list-action) and publishes them on GitHub Pages
  under the custom domain `vpm.mikubeam.de`. It runs when `source.json` or `Website/` changes, every 6 hours, and on
  demand.

## Adding a new tool

1. Make the tool a VPM package whose release workflow attaches the `.zip` and `package.json` to each GitHub release
   (see ProTV YouTube Playlist Sync for an example).
2. Add its repository to `githubRepos` in `source.json` and to the table above. Pushing rebuilds the listing.

Based on VRChat's [template-package-listing](https://github.com/vrchat-community/template-package-listing).
