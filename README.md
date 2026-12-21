# Neural Smith Flatpak Repository

Self-hosted Flatpak repository for Neural Smith projects, powered by [AetherPak](https://aetherpak.org/).

App catalogs show it as **Neural Smith** (remote name `neural-smith`, configured by `remote_name` and `repo_title` in `aetherpak.yaml`).

## What this is

A single repository that publishes any number of Flatpak applications. Application blobs live in [GHCR](https://github.com/orgs/neural-smith/packages?repo_name=flatpak-repo) (OCI registry); the index, landing page, and `.flatpakref` files are served from GitHub Pages.

## Current Packages

| App | ID | Branch | Source |
|-----|-----|--------|--------|
| Print Creator | `org.neural_smith.PrintCreator` | `stable` | Built from source by AetherPak (manifest in `apps/org.neural_smith.PrintCreator/`, synced from `neural-smith/print-creator` release tags) |
| HyTail | `org.neural_smith.HyTail` | `stable` | Built from source by AetherPak (manifest in `apps/org.neural_smith.HyTail/`, synced from `neural-smith/HyTail` release tags) |

## Installation

Install Print Creator or HyTail with automatic updates:

```bash
flatpak install --user https://neural-smith.github.io/flatpak-repo/refs/org.neural_smith.PrintCreator-stable.flatpakref
flatpak install --user https://neural-smith.github.io/flatpak-repo/refs/org.neural_smith.HyTail-stable.flatpakref
```

Or add the remote first:

```bash
flatpak remote-add --user --if-not-exists neural-smith \
  https://neural-smith.github.io/flatpak-repo/neural-smith.flatpakrepo
flatpak install --user neural-smith org.neural_smith.PrintCreator//stable
flatpak update --user org.neural_smith.PrintCreator
```

## Adding a New Package

1. Add an entry to `aetherpak.yaml` under `apps`:

   For a prebuilt bundle (recommended when the app is built elsewhere):
   ```yaml
   - id: com.example.NewApp
     branch: stable
     remote_name: neural-smith
     runtime: org.freedesktop.Platform
     runtime-version: "25.08"
     sdk: org.freedesktop.Sdk
     bundles:
       x86_64:
         url: https://example.com/NewApp_x86_64.flatpak
         sha256: <sha256-of-bundle>
       aarch64:
         url: https://example.com/NewApp_aarch64.flatpak
         sha256: <sha256-of-bundle>
   ```

   For building from a Flatpak manifest in CI:
   ```yaml
   - id: com.example.NewApp
     manifest: apps/com.example.NewApp/manifest.json
     runtime: org.freedesktop.Platform
     runtime-version: "25.08"
     sdk: org.freedesktop.Sdk
     arches: [x86_64, aarch64]
     branch: stable
   ```

2. Push to `main` — the `publish.yml` workflow builds (or imports), pushes OCI layers to GHCR, and deploys the index to GitHub Pages automatically.

## Publishing Pipeline

```
Tag release in print-creator or HyTail
    → the app's release workflow sends repository_dispatch
      {app, version, tag} to flatpak-repo
    → update-aetherpak fetches that app's canonical manifest at the tag,
      pins the app source to the release tarball, commits it under apps/
      and adds the aetherpak.yaml entry if it is the first dispatch
    → publish.yml builds from the manifest (x86_64 + aarch64), pushes signed
      OCI layers → GHCR
    → Generates index + landing page + .flatpakref → GitHub Pages
```

## Secrets

- `AETHERPAK_GPG_KEY` — ASCII-armored GPG private key for signing images (set in repository Settings → Secrets and variables → Actions).
- `FLATPAK_REPO_PAT` (organization secret, on `neural-smith/print-creator` and `neural-smith/HyTail`) — classic PAT with `repo` scope on `flatpak-repo`, used to send `repository_dispatch` on new releases.

## Repository metadata

`aetherpak.yaml` holds the published identity and the landing page branding:

| Setting | Value |
|---|---|
| `remote_name` | `neural-smith` (remote, `.flatpakrepo` file name and refs) |
| `repo_title` | `Neural Smith` (the name app catalogs show) |
| `repo_homepage` | `https://neural-smith.github.io/flatpak-repo` |
| `branding.logo_url` / `favicon_url` | the Neural Smith GitHub avatar |
| `branding.accent_color` | `#1e1e2e` |
| `branding.footer_text` | `© Neural Smith · Open-source tools` |

## Links

- [Landing Page](https://neural-smith.github.io/flatpak-repo/)
- [Install .flatpakref](https://neural-smith.github.io/flatpak-repo/refs/org.neural_smith.PrintCreator-stable.flatpakref)
- [AetherPak Documentation](https://aetherpak.org/)
