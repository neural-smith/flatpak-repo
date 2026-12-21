# Neural Smith Flatpak Repository

Self-hosted Flatpak repository for Neural Smith projects, powered by [AetherPak](https://aetherpak.org/). App catalogs show it as **Neural Smith**.

- Landing page: <https://neural-smith.github.io/flatpak-repo/>
- HyTail: <https://neural-smith.github.io/flatpak-repo/refs/org.neural_smith.HyTail-stable.flatpakref>
- Print Creator: <https://neural-smith.github.io/flatpak-repo/refs/org.neural_smith.PrintCreator-stable.flatpakref>

## Install

```bash
# HyTail
flatpak install --user https://neural-smith.github.io/flatpak-repo/refs/org.neural_smith.HyTail-stable.flatpakref

# Print Creator
flatpak install --user https://neural-smith.github.io/flatpak-repo/refs/org.neural_smith.PrintCreator-stable.flatpakref
```

The refs add the repository automatically. To add it once and install by name:

```bash
flatpak remote-add --user --if-not-exists neural-smith \
  https://neural-smith.github.io/flatpak-repo/neural-smith.flatpakrepo
flatpak install --user neural-smith org.neural_smith.HyTail//stable
flatpak update --user org.neural_smith.HyTail
```

## Packages

| App | ID | Branch |
|-----|-----|--------|
| HyTail | `org.neural_smith.HyTail` | `stable` |
| Print Creator | `org.neural_smith.PrintCreator` | `stable` |

Both are built from source by AetherPak from the canonical manifests in their own repositories.

## Publishing

Tag a release in HyTail or Print Creator → its release workflow dispatches `update-aetherpak` here → the manifest is pinned to the release tarball and built for x86_64 and aarch64 → signed OCI layers go to GHCR → the index, landing page and refs deploy to GitHub Pages.

## Secrets

- `AETHERPAK_GPG_KEY` — GPG private key for signing the repository images.
- `FLATPAK_REPO_PAT` (organization secret) — classic PAT with `repo` scope, used by the app repositories to send the dispatch.
